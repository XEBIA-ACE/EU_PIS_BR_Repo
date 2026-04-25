# Constitution — Pharmacy Integration Service (SRV-003)

> Project: Swiss Medication Management System
> Service: Pharmacy Integration Service
> Last updated: auto-generated

## 1. Mission

The Pharmacy Integration Service exists to securely connect Swiss patients with national pharmacy networks and hospital pharmacies for prescription transmission, refill management, and medication price comparison. Every design decision must improve medication access, affordability, and patient safety.

## 2. Quality Principles

| Principle | Guardrail |
|-----------|-----------|
| **Security-first** | All prescription and patient data MUST be end-to-end encrypted with AWS KMS envelope encryption (AES-256-GCM). Keys MUST rotate every 30 days. No plaintext health data in logs or caches. |
| **Resilient integrations** | Every outbound call to National Pharmacy Network (SOAP) or Hospital Pharmacy Systems (FHIR) MUST use a circuit breaker. The service MUST degrade gracefully—never crash—when externals are down. |
| **Performance** | 95th percentile API latency ≤ 500 ms. Redis cache (15-min TTL) MUST front all pharmacy and pricing reads. Geospatial queries on MongoDB MUST use 2dsphere indexes. |
| **Data integrity** | Prescription state machine (`active → partially_filled → filled`, `active → expired`, `active → cancelled`) MUST be enforced in the domain layer. Refill counts MUST never exceed the prescription's allowed refills. |
| **Observability** | Structured JSON logs with correlation IDs on every request. Prometheus metrics for endpoint latency, cache hit ratio, integration health, and circuit-breaker state. Health endpoint MUST report per-component status. |

## 3. Technology Guardrails

| Decision | Rationale |
|----------|-----------|
| Runtime: **Python 3.11 + FastAPI** | Aligned with HLD container architecture. Async-first for high-concurrency external calls. |
| Pharmacy data store: **MongoDB** | Flexible schema for varying pharmacy structures; geospatial index support for `findNearbyPharmacies`. |
| Prescription & pricing store: **PostgreSQL 15** | ACID transactions for prescription state, referential integrity for pricing. |
| Cache: **Redis 7 cluster, 15-min TTL** | Per HLD. All pharmacy and pricing reads go through cache. Cache failures MUST fall through to DB silently. |
| Event bus: **Apache Kafka (MSK)** | Domain events (`PrescriptionTransmitted`, `RefillRequested`, `PharmacyUpdated`) published at-least-once. DLQ for poison messages. |
| External — National Network: **SOAP API** | Legacy system; adapter uses `zeep`/`httpx` with mTLS + OAuth 2.0 PKCE. |
| External — Hospital Pharmacies: **FHIR R4 API** | Healthcare standard; adapter uses `httpx` with OAuth 2.0 PKCE. |
| Encryption: **AWS KMS envelope encryption** | Per-user data keys; 30-day automatic rotation; key versioning during rotation windows. |
| Deployment: **Docker → EKS, 3 replicas, 0.5 CPU / 1 GB RAM** | Per HLD deployment architecture. |

## 4. Testing Expectations

- Domain model invariants: **unit tests** (pytest).
- Service layer: **unit tests** with mocked repositories and adapters.
- Repositories: **integration tests** against Testcontainers (MongoDB + PostgreSQL).
- Kafka publisher: **integration test** with embedded Kafka.
- API layer: **FastAPI TestClient** for all endpoints, including auth, pagination, and error codes.
- External adapters: **contract tests** for SOAP WSDL and FHIR Bundle schemas.
- Minimum coverage target: **80 %** line coverage on business + integration layers.

## 5. UX & API Contract Rules

- All collection endpoints MUST support pagination (`page`, `size`) with `PaginationMetadata`.
- Error responses MUST follow the `Error` schema: `code`, `message`, `timestamp`, `traceId`, optional `details[]` and `path`.
- Prices MUST be in **CHF**.
- Prescription transmission is **asynchronous** — return HTTP 202, not 200.
- Auth: OAuth 2.0 Bearer JWT (15-min expiry) on all endpoints except `/health`. API key for `/metrics`. Scopes: `pharmacy:read`, `pharmacy:write`, `prescription:read`, `prescription:write`, `refill:read`, `refill:write`, `sync:read`, `sync:write`.
- Rate limits: 100 req/min read, 10 req/min write per user. Return 429 + `Retry-After`.

---