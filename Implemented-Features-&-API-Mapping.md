# 🚀 Implemented Features & API Mapping

This page provides a detailed description of the features implemented in **Wasel Palestine**, mapped to their respective API endpoints. For interactive testing, please refer to our **Swagger UI** using the reference IDs provided below.

---

## 🟢 [F1] Road Incidents & Checkpoint Management
*This module serves as the core registry for movement intelligence in Palestine.*

### Feature Description:
*   **Centralized Registry:** Management of all checkpoints, road closures, and hazardous conditions.
*   **Status History:** Every checkpoint maintains a comprehensive history log to track operational changes over time.
*   **Incident Categorization:** Incidents are classified by type (closure, delay, accident, weather) and severity (low to critical).
*   **Administrative Control:** Authorized moderators can create, verify, and resolve incidents.

### Linked API Endpoints:
| ID | Endpoint | Description |
|:---|:---|:---|
| **F1.1** | `GET /checkpoints` | List all checkpoints with area filtering and pagination. |
| **F1.2** | `GET /checkpoints/:id` | Retrieve detailed checkpoint data including status history. |
| **F1.3** | `POST /checkpoints` | Register a new checkpoint (Admin only). |
| **F1.4** | `PATCH /checkpoints/:id/status` | Update operational status (Open/Closed/Hazard). |
| **F1.5** | `GET /incidents` | Fetch all active road incidents with multi-criteria filtering. |
| **F1.6** | `GET /incidents/:id` | View specific incident details. |
| **F1.7** | `POST /incidents` | Log a new incident with geo-coordinates and severity. |
| **F1.8** | `PATCH /incidents/:id` | Modify existing incident metadata. |
| **F1.9** | `PATCH /incidents/:id/status` | Verify or close incidents (triggers subscriber alerts). |
| **F1.10**| `DELETE /incidents/:id` | Permanent removal of incident records. |

---

## 🔵 [F2] Crowdsourced Reporting System
*Empowering citizens to contribute real-time data with built-in validation mechanisms.*

### Feature Description:
*   **Citizen Participation:** Users can submit reports regarding mobility disruptions.
*   **Abuse Prevention:** Implemented **Duplicate Detection** logic to prevent spam for reports in the same vicinity within 24 hours.
*   **Credibility Scoring:** A community-driven voting system (Upvote/Downvote) determines the reliability of each report.
*   **Auditability:** Every moderation action (status change from Pending to Resolved) is logged for transparency.

### Linked API Endpoints:
| ID | Endpoint | Description |
|:---|:---|:---|
| **F2.1** | `GET /reports` | Browse all citizen-submitted reports. |
| **F2.2** | `GET /reports/:id` | View report details and current credibility score. |
| **F2.3** | `POST /reports` | Submit a report (Includes Duplicate Detection logic). |
| **F2.4** | `POST /reports/:id/vote` | Cast an upvote/downvote to affect credibility. |
| **F2.5** | `GET /reports/:id/votes` | Retrieve total vote counts and analysis. |
| **F2.6** | `PUT /reports/:id/status` | Update report status (Admin/Moderator). |
| **F2.7** | `GET /reports/:id/history` | View audit log of report moderation history. |
| **F2.8** | `DELETE /reports/:id` | Remove a report from the system. |

---

## 🟡 [F3] Route Estimation & Mobility Intelligence
*Advanced routing logic that factors in real-world delays.*

### Feature Description:
*   **Smart Estimation:** Provides travel distance and duration between locations using **OpenStreetMap (OSM)**.
*   **Dynamic Delays:** The system automatically injects current checkpoint delays into the total estimated travel time.
*   **Constraint Support:** Logic to handle specific constraints such as avoiding certain areas or checkpoints.

### Linked API Endpoints:
| ID | Endpoint | Description |
|:---|:---|:---|
| **F3.1** | `GET /mobility/estimate-route` | Calculate route with real-time delay analysis. |

---

## 🔴 [F4] Alerts & Regional Notifications
*Proactive notification system to keep users informed.*

### Feature Description:
*   **Subscription Logic:** Users can subscribe to alerts based on geographic areas (e.g., Nablus) or incident categories.
*   **Triggered Alerts:** Verified incident records automatically generate personalized alerts for matching subscribers.

### Linked API Endpoints:
| ID | Endpoint | Description |
|:---|:---|:---|
| **F4.1** | `GET /alerts` | Retrieve user-specific notification inbox. |
| **F4.2** | `PUT /alerts/:id/read` | Mark a specific alert as read. |
| **F4.3** | `POST /subscriptions` | Subscribe to area-based incident alerts. |
| **F4.4** | `DELETE /subscriptions` | Revoke alert subscriptions. |

---

## 🔐 [A] Authentication & Security
*Secure session management using industry standards.*

### Feature Description:
*   **JWT Implementation:** Stateless authentication using Access and Refresh tokens.
*   **Role-Based Access (RBAC):** Strict separation between Citizens, Moderators, and Admins.

### Linked API Endpoints:
| ID | Endpoint | Description |
|:---|:---|:---|
| **A1.1** | `POST /auth/register` | Create a new user profile. |
| **A1.2** | `POST /auth/login` | Authenticate and receive JWT tokens. |
| **A1.3** | `POST /auth/refresh` | Obtain new access token using refresh token. |
| **A1.4** | `POST /auth/logout` | Revoke tokens and end session. |

---

## ⛅ [EXT] External API Integrations
*Enriching system data with authoritative external sources.*

| ID | Endpoint | Description |
|:---|:---|:---|
| **E1.1** | `GET /weather` | Contextual weather data via OpenWeatherMap API. |
| **E1.2** | `GET /weather/checkpoint/:id` | Location-specific weather for checkpoints. |
| **E1.3** | `GET /weather/incident/:id` | Location-specific weather for incidents. |

---

## 🔮 [G] GraphQL Bonus Endpoints
*Flexible, read-only data fetching for optimized performance.*

| ID | Endpoint | Description |
|:---|:---|:---|
| **G1.1** | `POST /graphql` | Execute complex queries for incidents and checkpoints. |

---67