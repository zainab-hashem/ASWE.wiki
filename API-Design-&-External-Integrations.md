# API Design & External Integrations

## API Design Rationale

The API was designed to support a smart mobility and incident reporting system focused on checkpoints and road conditions. It enables communication between client applications (web/mobile) and backend services in a structured, scalable, and maintainable way.

---

### Design Principles

#### RESTful Architecture
The API follows REST principles, where resources are exposed through clear and meaningful endpoints such as:
- `/incidents`
- `/checkpoints`
- `/reports`
- `/users`

#### Resource-Based Structure
Each core entity is modeled as a separate resource:
- **Users** → authentication and role management
- **Checkpoints** → locations and status tracking
- **Incidents** → real-time events
- **Reports** → user-generated data

#### Stateless Communication
Each request contains all required information (e.g., JWT token, parameters), ensuring scalability and simplicity in request handling.

#### Consistent HTTP Methods
| Method | Purpose |
|---|---|
| `GET` | Retrieve data |
| `POST` | Create resources |
| `PATCH` / `PUT` | Update resources |
| `DELETE` | Remove resources |

---

### Authentication & Authorization

JWT-based authentication is implemented using:
- `/auth/login`
- `/auth/refresh`

**Role-Based Access Control (RBAC):**
| Role | Permissions |
|---|---|
| Admin | Full system control |
| Moderator | Verify and manage content |
| Citizen | Create reports and subscriptions |

This ensures secure and controlled access to system functionality.

---

### Endpoint Design Decisions

#### Clear and Predictable Naming
- `/incidents/:id/status`
- `/reports/:id/vote`
- `/checkpoints/:id/status`

#### Separation of Concerns
- Status updates are handled through dedicated endpoints
- Voting is isolated from report management

These decisions improve readability, maintainability, and scalability.

---

### Filtering, Pagination, and Querying

To enhance performance and usability, the API supports:

**Filtering:**
- `/incidents?severity=high`
- `/reports?category=closure`

**Pagination:**
- `/incidents?page=1&limit=20`

This reduces payload size and improves response efficiency.

---

### Event-Driven Design (Alerts System)

The system follows an event-driven approach:
- When an incident is marked as verified, alerts are triggered
- Users receive notifications based on their subscriptions (area and incident type)

This enables real-time responsiveness and improves user experience.

---

### Data Integrity & Validation

- Duplicate report detection based on location and category
- Status history tracking for: Incidents, Checkpoints, Reports

These mechanisms ensure data consistency, reliability, and traceability.

---

### Hybrid API (REST + GraphQL)

In addition to RESTful endpoints, the system provides a GraphQL interface:

**Endpoint:** `/graphql`

**Example query:**
```graphql
{
  incidents {
    id
    title
    severity
    status
  }
}
```

GraphQL was introduced to allow flexible and efficient data retrieval, enabling clients to request only the fields they need.

---

## External API Integration Details

The system integrates with two external APIs to enhance functionality and data accuracy.

---

### 1. Route Estimation API (OpenStreetMap / OSRM)

**Purpose:**
Used to estimate travel routes between locations, considering checkpoints and geographical data.

**Endpoint used:**
```
/mobility/estimate-route?origin=...&destination=...
```

**Functionality:**
- Accepts flexible inputs: checkpoint names, cities, landmarks
- Returns estimated route details (distance, duration, path)

**Integration Process:**
The backend sends HTTP requests to the external mapping/geolocation API. The response is processed and formatted before being returned to the client.

**Authentication:**
- OpenStreetMap-based APIs (e.g., OSRM) are open and do not require an API key
- Requests are sent directly via HTTP from the backend

**Rate Limiting:**
- The system limits outgoing requests to avoid overloading the external service
- Results are cached to reduce the number of repeated calls for the same route

**Timeouts:**
- A timeout of 5 seconds is configured per request
- If the external API fails to respond, a fallback error response is returned to the client

**Caching:**
- Route results are cached in memory for repeated origin/destination pairs
- Cache TTL (Time To Live): 10 minutes
- This reduces latency and external API load significantly

**Error Handling:**
| Scenario | Response |
|---|---|
| Invalid locations | Appropriate error response returned to client |
| Missing parameters | Validation error before request is sent |
| External API timeout | Timeout error with retry suggestion |
| External API down | Graceful degradation with error message |

---

### 2. Weather API (OpenWeatherMap)

**Purpose:**
Used to provide contextual weather data that affects road conditions and mobility decisions (e.g., fog, rain, storms near checkpoints).

**Endpoint used:**
```
GET https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={API_KEY}
```

**Functionality:**
- Fetches current weather conditions for a given location (latitude/longitude)
- Weather data is attached to incident and route responses as contextual metadata
- Helps users understand environmental factors affecting their route

**Integration Process:**
The backend calls the OpenWeatherMap API when a route is estimated or an incident is reported. The weather data is merged with the response before being sent to the client.

**Authentication:**
- Requires an API key (`appid`) passed as a query parameter
- The API key is stored securely in environment variables (`.env` file), never hardcoded

**Rate Limiting:**
- OpenWeatherMap free tier allows 60 calls/minute
- The system tracks request frequency and avoids exceeding this limit
- Non-critical weather requests are queued rather than dropped

**Timeouts:**
- A timeout of 4 seconds is configured per request
- If the weather API is unavailable, the route/incident response is still returned without weather data (graceful degradation)

**Caching:**
- Weather results are cached per location coordinate pair
- Cache TTL: 15 minutes (weather data does not change frequently)
- This dramatically reduces API calls and stays within the free tier limit

**Error Handling:**
| Scenario | Response |
|---|---|
| Invalid API key | Logged server-side, weather field omitted from response |
| Location not found | Weather field omitted, rest of response unaffected |
| API rate limit exceeded | Cached result served if available, otherwise omitted |
| API timeout | Graceful degradation — response returned without weather data |
