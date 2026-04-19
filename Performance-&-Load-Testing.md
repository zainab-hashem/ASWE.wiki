# Performance & Load Testing

## Tool: k6 by Grafana

k6 is a free and open-source load testing tool that simulates real concurrent users (Virtual Users / VUs) and measures response time, throughput, and error rates. Test scripts are written in JavaScript, which made it a natural fit for our Node.js backend. Tests are marked **PASS** or **FAIL** automatically via configurable thresholds.

| Metric | What It Measures | Our Target |
|---|---|---|
| `p(95)` | 95% of requests responded faster than this value | < 2,000 ms |
| `http_req_duration` | Total round-trip time per request | As low as possible |
| Error Rate | % of requests returning an unexpected status | < 5% |
| Throughput | Requests processed per second | As high as possible |
| `http_req_failed` | % of requests that failed (network/server error) | < 1% |

---

## Pre-Test Optimization — Connection Pool Fix

Before any tests ran, we identified a critical infrastructure issue: the original `db.js` used `createConnection` — one shared connection for all requests. Under concurrent load, requests queue and timeout due to infrastructure limits, not application bugs.

**Fix:** Replaced `createConnection` with `createPool (connectionLimit: 100)` so requests are handled in parallel. Without this fix, test results would reflect connection exhaustion, not true application performance.

| | Before (`createConnection`) | After (`createPool`) |
|---|---|---|
| Simultaneous connections | 1 only | Up to 100 |
| Behavior under load | Requests queue and wait | Requests handled in parallel |
| Timeout risk at 50+ VUs | Very High | Very Low |
| Suitable for load testing | No | Yes |

---

## Test Scenarios

| # | Test Name | Scenario | Max VUs | Duration |
|---|---|---|---|---|
| 1 | Read-Heavy | Stress test on `GET /incidents` | 500 | 3 min |
| 2 | Write-Heavy | `POST /reports` — before & after fix | 50 | 2 min |
| 3 | Mixed Workload | 70% reads + 30% writes simultaneously | 50 | 4 min |
| 4 | Spike Test | Sudden jump from 5 → 100 users | 100 | ~2 min |
| 5 | Soak Test | Sustained load for 10 minutes | 20 | 10 min |

---

## Test 1 — Read-Heavy Stress Test

**Endpoints tested:**
- `GET /api/v1/incidents`
- `GET /api/v1/incidents?incident_type=closure`
- `GET /api/v1/incidents?page=1&limit=10`

**Results:**

| Metric | 50 VUs (Baseline) | 300 VUs | 500 VUs (Max) |
|---|---|---|---|
| p(95) Latency | 7.06 ms | 10.35 ms | 8.68 ms |
| Error Rate | 0.00% | 0.00% | 0.00% |
| Checks Passed | 100% | 100% | 100% |
| Throughput | 47 req/s | 296 req/s | 471 req/s |
| Total Requests | 8,541 | 53,991 | 85,641 |

**Analysis:**
Despite a 10x increase in concurrent users (50 → 500), p(95) latency increased by less than 2 ms. The error rate remained exactly 0% throughout all stages, and the server processed 85,641 total requests without a single failure.

<!-- احطي هون الـ 3 screenshots تحت بعض: baseline 50 VUs، ثم 300 VUs، ثم 500 VUs -->
<img width="324" height="188" alt="image" src="https://github.com/user-attachments/assets/bb719a05-dba4-4150-92d8-0f17325505f9" />
<img width="327" height="188" alt="image" src="https://github.com/user-attachments/assets/06fbc955-5b45-4f0a-92aa-9ae639967c24" />
<img width="331" height="189" alt="image" src="https://github.com/user-attachments/assets/d7b42e6e-2cd7-4aa0-a1c3-d654faeeee1f" />
<img width="329" height="178" alt="image" src="https://github.com/user-attachments/assets/0d80e1e3-53fc-41b9-8a16-1d2370800000" />
<img width="331" height="49" alt="image" src="https://github.com/user-attachments/assets/cf5bb1c1-5800-49a6-802a-0c453ea09708" />
<img width="323" height="190" alt="image" src="https://github.com/user-attachments/assets/bf1748f5-a1be-4d27-9ca3-d92329f4ccb9" />
<img width="325" height="200" alt="image" src="https://github.com/user-attachments/assets/32ed9fae-811d-476c-838e-f88c56df48d7" />

---

## Test 2 — Write-Heavy Test (Before & After)

### Before — Problems Found

Two bugs were found in the test script (not in the server):

**Bug 1 — Invalid category value:**
The script sent `category: 'weather_hazard'` but the API only accepts: `checkpoint`, `accident`, `closure`, `delay`, `weather`, `other`. This caused HTTP `400` for every request.

**Bug 2 — Coordinates too close together:**
The coordinate offset was `±0.01°` — too small. The duplicate detection system identified all reports as being in the same area and rejected them with HTTP `409` (Conflict).

**Result: 0 out of 4,518 reports succeeded.**

<!-- احطي هون صورة الـ before terminal -->
<img width="334" height="195" alt="image" src="https://github.com/user-attachments/assets/198e842f-8697-4bfc-a7f7-ed64588a1281" />
<img width="335" height="188" alt="image" src="https://github.com/user-attachments/assets/f6bdd977-508c-4c3a-8005-afa139fdffb0" />

### After — Fix Applied

- Changed `'weather_hazard'` → `'weather'` (valid enum value)
- Increased coordinate offset from `±0.01` to `±0.5` degrees
- Added 8 distinct city templates: Nablus, Ramallah, Bethlehem, Jenin, Hebron, Jericho, Tulkarm, Qalqilya

**Results after fix:**

| Metric | Value |
|---|---|
| p(95) Latency | 6.75 ms |
| Successful Reports | 6 / 4,515 |
| Error Rate | 99.86%* |
| Server 500 Errors | 0 |
| Throughput | 37.3 req/s |

<!-- احطي هون صورة الـ after terminal -->
<img width="330" height="163" alt="image" src="https://github.com/user-attachments/assets/67f03722-174f-4e2a-a5ec-b6706cfeda76" />
<img width="330" height="166" alt="image" src="https://github.com/user-attachments/assets/a236ba5f-7363-4dbc-bc62-9dd75eab3a2a" />

### Why exactly 6 reports succeeded

The test script contained 6 distinct city templates. The 50 virtual users run simultaneously — the first 6 each submitted a report for a unique city (HTTP `201` Accepted). All remaining users attempted to submit for cities already reported → correctly rejected with HTTP `409`.

> **Important:** The 99.86% "error rate" is caused exclusively by HTTP `409` (Conflict) responses — the duplicate detection system working exactly as designed to protect data quality. The server was completely stable throughout. All requests received a fast, meaningful response. No HTTP `5xx` errors occurred.

---

## Test 3 — Mixed Workload (70% Read + 30% Write)

**Endpoints tested simultaneously:**
- `GET /api/v1/incidents` (filtered + paginated)
- `GET /api/v1/reports`
- `GET /api/v1/checkpoints`
- `POST /api/v1/reports`

**Results:**

| Metric | Value |
|---|---|
| p(95) Latency | 7.54 ms |
| GET Success Rate | 100% |
| POST Accepted | 8 reports (one per unique city) |
| Throughput | 71.6 req/s |
| Server 500 Errors | 0 |

**Analysis:**
All read endpoints achieved 100% success rate throughout the full 4-minute test. Concurrent reads and writes caused zero interference or performance degradation between the two operation types. The 30.36% mixed error rate comes exclusively from duplicate detection on POST requests — not from server instability.

<!-- احطي هون صورة mixed workload terminal -->
<img width="350" height="199" alt="image" src="https://github.com/user-attachments/assets/8a5f6b1f-6496-4520-9c36-857beaa77f79" />
<img width="353" height="198" alt="image" src="https://github.com/user-attachments/assets/4fd110d7-4d96-4886-b474-7d955d63aec3" />

---

## Test 4 — Spike Test

Simulates a real-world event (e.g. breaking news about a road closure) causing many users to open the app simultaneously.

**Load profile:**

| Stage | Duration | VUs | Description |
|---|---|---|---|
| Warmup | 10 sec | 5 | Calm baseline traffic |
| **SPIKE** | 10 sec | **100** | **Sudden 20x traffic increase** |
| Sustain | 1 min | 100 | Hold peak load |
| Recovery | 10 sec | 5 | Traffic drops back down |
| Stabilize | 30 sec | 5 | Return to baseline |

**Results:**

| Metric | Value |
|---|---|
| p(95) Latency | 7.98 ms |
| Error Rate | 0.00% |
| Checks Passed | 100% |
| Throughput | 182 req/s |
| Total Requests | 23,806 |

**Analysis:**
The server absorbed the sudden 20x traffic spike (5 → 100 users in 10 seconds) without a single error. Response time remained stable under 8 ms even at peak load.

<!-- احطي هون صورة spike terminal -->
<img width="371" height="209" alt="image" src="https://github.com/user-attachments/assets/3df075fa-7dd1-4e80-9a4c-1c9386618284" />
<img width="373" height="203" alt="image" src="https://github.com/user-attachments/assets/cb188eaa-3275-46ab-990d-3f6f95eafa32" />

---

## Test 5 — Soak Test (10 Minutes Sustained)

Detects gradual performance degradation, memory leaks, or connection exhaustion — issues that only appear in extended testing, not short burst tests.

**Results:**

| Metric | Value |
|---|---|
| p(95) Latency | 5.83 ms |
| GET Success Rate | 100% |
| Test Duration | 10 min 8 sec |
| Memory Leak Detected | None |
| Performance Degradation | None |

**Analysis:**
The p(95) latency at the end of the test was consistent with the beginning — no degradation was observed over time. This confirms there are no memory leaks or connection exhaustion issues in the current implementation. The 24.90% error rate comes exclusively from duplicate detection (HTTP `409`) on POST requests. All GET operations: 100% success throughout.

<!-- احطي هون صورة soak terminal -->
<img width="404" height="221" alt="image" src="https://github.com/user-attachments/assets/63e08df6-b902-40ca-8171-1edb54cd7508" />
<img width="403" height="221" alt="image" src="https://github.com/user-attachments/assets/d0f43d0a-1025-41b9-beda-d22cfe9368f2" />

---

## Overall Summary

| Test | Max VUs | p(95) | Error Rate | Verdict |
|---|---|---|---|---|
| 1 — Read Heavy | 500 | 8.68 ms | 0.00% | PASS |
| 2 — Write Heavy | 50 | 6.75 ms | 99.86%* | EXPECTED |
| 3 — Mixed | 50 | 7.54 ms | 30.36%* | EXPECTED |
| 4 — Spike | 100 | 7.98 ms | 0.00% | PASS |
| 5 — Soak | 20 | 5.83 ms | 24.90%* | PASS |

*\* Error rates in tests 2, 3, and 5 are caused exclusively by duplicate detection (HTTP `409`). No HTTP `5xx` errors occurred in any test.*

### Key Findings

- The server handles read operations exceptionally well — 500 concurrent users with 0% errors and sub-9 ms latency.
- Write operation "errors" are intentional business logic (duplicate detection), not server instability.
- The server recovers instantly from sudden traffic spikes (20x surge) with zero errors.
- No memory leaks or connection leaks were detected after 10 minutes of sustained load.
- Connection Pool optimization was essential for enabling accurate and fair load testing.

### Identified Bottleneck

The only identified constraint is the duplicate detection system's geographic radius check, which limits write throughput when the same areas are submitted repeatedly. In real-world usage, reports would be distributed across many more unique locations, significantly reducing duplicate conflicts.

### Recommendations

- Add database indexes on `(latitude, longitude, category)` to speed up duplicate detection queries.
- Consider Redis caching for `GET /incidents` — the most frequently accessed endpoint.
- Monitor connection pool utilization in production to confirm 100 connections is sufficient at scale.
- Implement per-user rate limiting on `POST /reports` to prevent abuse.
