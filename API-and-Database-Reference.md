# API & Database Reference

## PostgreSQL / Supabase Entity-Relationship Diagram

```mermaid
erDiagram
    USERS ||--|| USER_PROFILES : has
    USERS ||--o{ VEHICLES : owns
    USERS ||--o{ EMERGENCY_CONTACTS : configures
    USERS ||--o{ IOT_DEVICES : pairs
    IOT_DEVICES ||--o{ SENSOR_READINGS : emits
    USERS ||--o{ SAFETY_CHECKS : completes
    SAFETY_CHECKS ||--o{ DETECTION_RESULTS : records
    USERS ||--o{ RIDES : tracks
    RIDES ||--o{ EMERGENCY_EVENTS : triggers
    FLEETS ||--o{ FLEET_MEMBERS : manages
    USERS ||--o{ FLEET_MEMBERS : joins
    LEARNING_MODULES ||--o{ QUIZ_RESULTS : evaluates
    USERS ||--o{ QUIZ_RESULTS : earns
    USERS ||--o{ AUDIT_LOGS : audited_in
```

## REST & WebSocket Endpoints

| Group | Endpoint | Method | Role Access |
|---|---|---|---|
| **Auth** | `/api/auth/register`, `/login`, `/google`, `/refresh` | `POST` | Public |
| **Users** | `/api/users/me` | `GET`, `PATCH`, `DELETE` | Authenticated |
| **Safety** | `/api/safety/scan`, `/verify`, `/history` | `POST`, `GET` | Authenticated |
| **Rides** | `/api/rides/start`, `/end`, `/history`, `/{id}/report` | `POST`, `GET` | Authenticated |
| **IoT** | `/api/devices/pair`, `/status`, `/{id}/telemetry` | `POST`, `GET` | Authenticated |
| **Emergency** | `/api/emergency/sos`, `/{id}/cancel`, `/{id}/confirm` | `POST`, `GET` | Authenticated |
| **Analytics** | `/api/analytics/summary`, `/export` | `GET` | Authenticated |
| **Fleet** | `/api/fleet/riders`, `/export` | `GET`, `POST` | `fleet_manager`, `admin` |
| **Academy** | `/api/academy/modules`, `/{id}/quiz`, `/progress` | `GET`, `POST` | Authenticated |
| **Admin** | `/api/admin/system-health`, `/users`, `/audit-logs`, `/feedback` | `GET`, `PATCH` | `admin` |
| **Real-Time** | `/ws/telemetry/{user_id}` | `WS` | Authenticated |
