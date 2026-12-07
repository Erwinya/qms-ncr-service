# qms-ncr-service

REST API for **Nonconformance Reports (NCR)** in a Quality Management System.

Repository: [Erwinya/qms-ncr-service](https://github.com/Erwinya/qms-ncr-service)

## What it does

- Create NCRs with severity, lot/part context, and reporter
- List and filter by status
- Update details while the report is active
- Field-level validation (`VALIDATION_FAILED`); `containmentAction` required for `CONTAINED`
- `note` required when moving to `CLOSED` or `CANCELLED`; same-status transitions rejected
- Lookup by business number via `GET /api/v1/ncrs/by-number/{ncrNumber}`
- Reject empty update payloads (at least one field required)
- Expose `/actuator/health` for local and container probes
- Enforce a clear status workflow:

```text
OPEN → UNDER_REVIEW → CONTAINED → CLOSED
         ↓               ↑
      CANCELLED     UNDER_REVIEW
         ↑               │
         └───────────────┘
  (UNDER_REVIEW may also close directly)
```

This is an intentionally open demo API (no auth) for portfolio / local evaluation.

## CORS / frontend

Local browser requests are allowed from the companion [ncr-console](https://github.com/Erwinya/ncr-console) Vite app at `http://localhost:5174` or `http://127.0.0.1:5174`.

## Requirements

- Java 17+
- Maven 3.9+
- GitHub Actions CI runs Maven tests on Ubuntu and Windows

## Run locally (H2 by default)

```powershell
.\mvnw.cmd spring-boot:run
```

Open:

- Swagger UI: http://localhost:8082/swagger-ui.html
- Health: http://localhost:8082/actuator/health
- API root redirects to Swagger

## Example

```bash
curl -s http://localhost:8082/actuator/health
```

```http
POST /api/v1/ncrs
Content-Type: application/json

{
  "title": "Thickness out of tolerance",
  "description": "Lot exceeded upper thickness limit.",
  "severity": "HIGH",
  "lotNumber": "LOT-4821",
  "partNumber": "WAFER-A",
  "reportedBy": "qa.engineer"
}
```

```http
GET /api/v1/ncrs/by-number/NCR-2026-0001
```

```http
PUT /api/v1/ncrs/{id}/status
Content-Type: application/json

{
  "status": "UNDER_REVIEW",
  "note": "Assigned to process engineering"
}
```

Closing or cancelling requires a note:

```http
PUT /api/v1/ncrs/{id}/status
Content-Type: application/json

{
  "status": "CANCELLED",
  "note": "Duplicate of earlier NCR"
}
```

## Docker (PostgreSQL)

```bash
docker compose up --build
```

Compose sets `SPRING_PROFILES_ACTIVE=docker` so the API uses PostgreSQL (not the default H2 profile).

Published host ports:

| Service | Host port | Notes |
|---------|-----------|--------|
| API | `8082` | Swagger: http://localhost:8082/swagger-ui.html |
| Postgres | `5434` | Maps to container `5432` |

Credentials: database `qms_ncr`, user `qms`, password `qms`.

### Host app + Compose database

If you run the API on the host against the Compose Postgres container:

```powershell
$env:SPRING_PROFILES_ACTIVE="docker"
$env:DB_URL="jdbc:postgresql://localhost:5434/qms_ncr"
$env:DB_USERNAME="qms"
$env:DB_PASSWORD="qms"
.\mvnw.cmd spring-boot:run
```

Use port **5434** (not 5432) when connecting from the host.

## Tests

```powershell
.\mvnw.cmd test
```

## Tech

- Spring Boot 3.5 / Java 17
- Spring Data JPA
- Spring Boot Actuator
- springdoc OpenAPI
- H2 by default (`local` profile) / PostgreSQL via Docker (`docker` profile)

## License

MIT
