# Tasks — Pharmacy Integration Service (SRV-003)

> Execute in order. Each checkbox is a single, agent-actionable unit of work.

## Phase 1 — Project Bootstrap

- [ ] **T-001** Initialise Python 3.11 FastAPI project with `pyproject.toml` (dependencies: fastapi, uvicorn, motor, asyncpg, redis, aiokafka, boto3, httpx, zeep, pydantic, tenacity, prometheus-fastapi-instrumentator). Create `app/main.py` entry point.
- [ ] **T-002** Create `app/infrastructure/config.py` — Pydantic `Settings` class loading from env vars: `MONGO_URI`, `POSTGRES_DSN`, `REDIS_URL`, `KAFKA_BROKERS`, `KMS_KEY_ID`, `NATIONAL_PHARMACY_URL`, `NATIONAL_PHARMACY_API_KEY`, `HOSPITAL_PHARMACY_URL`, `CACHE_TTL_SECONDS=900`, `CONNECTION_TIMEOUT=5`, `READ_TIMEOUT=30`.
- [ ] **T-003** Create `Dockerfile` (multi-stage, Python 3.11-slim, non-root user) and `k8s/` manifests (Deployment 3 replicas, 0.5 CPU / 1 GB RAM; Service; ConfigMap; HPA on CPU 70 %; PodDisruptionBudget minAvailable=2).

## Phase 2 — Domain Models

- [ ] **T-004** Implement `app/domain/models/value_objects.py` — `Address` (street, city, postalCode, canton, country), `GeoLocation` (latitude, longitude, `distanceTo(other)`), `ContactInfo` (phone, email, website, fax), `BusinessHours`, `DailyHours`, `TimePeriod`, `IntegrationDetails`, `EncryptionMetadata`.
- [ ] **T-005** Implement `app/domain/models/pharmacy.py` — `Pharmacy` entity with `isOpen()` method computing from `BusinessHours` + current time.
- [ ] **T-006** Implement `app/domain/models/prescription.py` — `Prescription` entity with `isValid()` (not expired, status active); `PrescribedMedication` with `isRefillable()` (`refillsUsed < refills`); `TransmissionRecord`.
- [ ] **T-007** Implement `app/domain/models/refill_request.py` — `RefillRequest` entity. Enforce state machine: `pending → approved → completed`, `pending → denied`, `pending → cancelled`. Raise `ValueError` on illegal transitions.
- [ ] **T-008** Implement `app/domain/models/pharmacy_inventory.py` — `PharmacyInventory` with `isInStock()`.
- [ ] **T-009** Implement `app/domain/events/` — `PrescriptionTransmittedEvent`, `RefillRequestedEvent`, `PharmacyUpdatedEvent` as Pydantic models with `prescriptionId`/`pharmacyId`, `patientId`, `timestamp`, `status`.

## Phase 3 — DTOs & Mappers

- [ ] **T-010** Implement `app/api/dto/` — All Pydantic V2 request/response models: `PharmacyDTO`, `PharmacyCollection`, `PrescriptionDTO`, `PrescriptionCollection`, `PrescribedMedicationDTO`, `TransmissionRecordDTO`, `PrescriptionTransmitRequest`, `PrescriptionTransmitResponse`, `PrescriptionStatus`, `RefillRequest`, `RefillRequestCollection`, `RefillRequestCreate`, `MedicationPriceComparison`, `PharmacyPrice`, `PharmacySyncData`, `PrescriptionSyncData`, `EncryptionMetadataDTO`, `PaginationMetadata`, `HealthStatus`, `ErrorResponse`.
- [ ] **T-011** Implement `app/api/mappers/` — `PharmacyMapper`, `PrescriptionMapper`, `InventoryMapper` with `to_dto()` and `to_entity()` methods.

## Phase 4 — Data Access

- [ ] **T-012** Implement `app/repositories/interfaces/` — Abstract base classes: `PharmacyRepository`, `PrescriptionRepository`, `InventoryRepository`, `PriceRepository` with method signatures matching the spec.
- [ ] **T-013** Implement `app/repositories/impl/mongo_pharmacy_repository.py` — Motor async MongoDB. Create `2dsphere` index on `location`. Implement `find_by_location(lat, lng, radius_km)` using `$nearSphere`, `find_by_type(type)`, `find_by_id(id)`, `save(pharmacy)`.
- [ ] **T-014** Implement `app/repositories/impl/postgres_prescription_repository.py` — asyncpg. Implement `find_by_id`, `find_by_patient_id`, `find_active`, `save`, `update_status`. Add `transmission_history` as JSONB column.
- [ ] **T-015** Implement `app/repositories/impl/postgres_price_repository.py` — asyncpg. `find_by_medication_id`, `find_lowest_price`, `save_price_data`.
- [ ] **T-016** Implement `app/repositories/impl/mongo_inventory_repository.py` — Motor. `find_by_medication_id`, `find_by_pharmacy_and_medication`.
- [ ] **T-017** Create Alembic migration for PostgreSQL schema: `prescriptions`, `prescribed_medications`, `transmission_records`, `refill_requests`, `medication_prices` tables.

## Phase 5 — Infrastructure

- [ ] **T-018** Implement `app/infrastructure/encryption_service.py` — `encrypt(data, user_id)`, `decrypt(ciphertext, user_id)`, `rotate_user_key(user_id)` using `boto3` KMS `generate_data_key` + AES-256-GCM. Support key versioning.
- [ ] **T-019** Implement `app/infrastructure/authentication_component.py` — Manage OAuth 2.0 PKCE tokens for National Pharmacy Network and Hospital Pharmacy Systems. Token caching + refresh.
- [ ] **T-020** Implement `app/infrastructure/cache_manager.py` — `get_pharmacy(id)`, `set_pharmacy(id, data, ttl=900)`, `get_price_data(med_id)`, `set_price_data(med_id, data, ttl=900)`, `invalidate(key)`. Redis async client; gracefully return `None` on connection failure (never block requests).
- [ ] **T-021** Implement `app/infrastructure/validation_component.py` — `validate_prescription_transmit(prescription, pharmacy)` (active, not expired, pharmacy supports `e-prescription`), `validate_refill_request(prescription, medication)` (refills remaining).
- [ ] **T-022** Implement `app/infrastructure/security_config.py` — FastAPI dependency for JWT Bearer validation (decode, verify signature, check scopes). API key check for `/metrics`.
- [ ] **T-023** Implement `app/infrastructure/exception_handler.py` — FastAPI exception handlers mapping `ResourceNotFoundException` → 404, `ValidationException` → 400, `IntegrationException` → 502, `RateLimitException` → 429 (with `Retry-After`), generic → 500. All emit `ErrorResponse` with `traceId`.
- [ ] **T-024** Implement `app/infrastructure/logging_aspect.py` — Middleware capturing request/response timing, correlation ID propagation, structured JSON output.
- [ ] **T-025** Implement `app/infrastructure/metrics_collector.py` — Prometheus instrumentator: request count/latency histograms per endpoint, `integration_call_duration_seconds` gauge, `cache_hit_total` / `cache_miss_total` counters, `circuit_breaker_state` gauge.

## Phase 6 — Integration Layer

- [ ] **T-026** Implement `app/integrations/national_pharmacy_adapter.py` — SOAP client (`zeep` + `httpx` transport) for `transmitPrescription`, `checkPrescriptionStatus`, `requestRefill`, `verifyPharmacy`, `getMedicationPricing`. Uses `AuthenticationComponent` for OAuth token, `EncryptionService` for payload encryption.
- [ ] **T-027** Implement `app/integrations/hospital_pharmacy_adapter.py` — FHIR R4 client (`httpx`) for `transmitPrescription` (FHIR Bundle), `checkPrescriptionStatus`, `verifyHospitalPharmacy`, `getHospitalFormulary`, `checkMedicationAvailability`. OAuth 2.0 via `AuthenticationComponent`.
- [ ] **T-028** Add circuit breaker to both adapters using `tenacity` — 5-failure threshold, 30-second open duration, exponential backoff (base=1 s, max=3 retries). Log state transitions at WARN level.
- [ ] **T-029** Configure mutual TLS on both adapters — load client cert/key from env vars or AWS Secrets Manager.
- [ ] **T-030** Implement `app/integrations/kafka_event_publisher.py` — `aiokafka` producer. Methods: `publish_prescription_transmitted(event)`, `publish_refill_requested(event)`, `publish_pharmacy_updated(event)`. Partition by `patientId`/`pharmacyId`. DLQ routing on serialization/delivery failure.

## Phase 7 — Business Services

- [ ] **T-031** Implement `app/services/pharmacy_service.py` — `get_all(page, size)`, `get_by_id(id)`, `find_nearby(lat, lng, radius, page, size)`, `find_hospital_pharmacies(page, size)`, `create(dto)`, `update(id, dto)`. Cache-first reads via `CacheManager`.
- [ ] **T-032** Implement `app/services/prescription_service.py` — `get_by_id(id)`, `get_by_patient(patientId, status, page, size)`, `transmit(prescriptionId, request)` (full orchestration: validate → encrypt → adapter → save TransmissionRecord → publish event → return 202), `request_refill(request)` (validate remaining → encrypt → adapter → save RefillRequest → publish event → return 201), `cancel_refill(refillId)`.
- [ ] **T-033** Implement `app/services/price_comparison_service.py` — `compare_prices(medicationId, lat, lng, radius, limit)` (cache-first → concurrent adapter queries → aggregate → sort by price → cache result → return), `compare_for_prescription(prescriptionId)`, `find_in_stock(medicationId)`.
- [ ] **T-034** Implement `app/services/pharmacy_integration_facade.py` — `verify_prescription(dto)`, `transmit(prescriptionId, pharmacyId)`, `check_refill_status(prescriptionId, pharmacyId)`, `search(criteria)`, `get_medication_prices(medicationId)`. Coordinates across the three services.

## Phase 8 — API Controllers

- [ ] **T-035** Implement `app/api/controllers/pharmacy_controller.py` — `GET /pharmacies` (query params: latitude, longitude, radius, name, type, page, size), `GET /pharmacies/{pharmacyId}`. Depends on `PharmacyService`. Apply `pharmacy:read` scope.
- [ ] **T-036** Implement `app/api/controllers/prescription_controller.py` — `GET /prescriptions`, `GET /prescriptions/{id}`, `POST /prescriptions/{id}/transmit`, `GET /prescriptions/{id}/status`. Apply `prescription:read` / `prescription:write` scopes.
- [ ] **T-037** Implement `app/api/controllers/refill_controller.py` — `GET /refills`, `GET /refills/{id}`, `POST /refills`, `POST /refills/{id}/cancel`. Apply `refill:read` / `refill:write` scopes.
- [ ] **T-038** Implement `app/api/controllers/price_comparison_controller.py` — `GET /medications/{id}/prices` (query: latitude, longitude, radius, limit). Apply `pharmacy:read` scope.
- [ ] **T-039** Implement `app/api/controllers/sync_controller.py` — `GET /sync/pharmacy-data`, `GET /sync/prescription-data` (query: lastSyncTimestamp). Apply `sync:read` scope.
- [ ] **T-040** Implement `app/api/controllers/health_controller.py` — `GET /health` (no auth, checks all components), `GET /health/liveness` (returns 200), `GET /health/readiness` (checks DB + cache). `GET /metrics` (API key auth, Prometheus format).

## Phase 9 — Testing

- [ ] **T-041** Unit tests for domain models — `Prescription.isValid()`, `PrescribedMedication.isRefillable()`, `RefillRequest` state transitions, `PharmacyInventory.isInStock()`, `GeoLocation.distanceTo()`.
- [ ] **T-042** Unit tests for services — Mock repositories + adapters. Verify transmission flow (validate → encrypt → transmit → save → publish), refill flow, price comparison cache logic.
- [ ] **T-043** Unit tests for adapters — Mock `httpx`/`zeep` clients. Verify SOAP XML serialisation, FHIR Bundle construction, circuit breaker behaviour (open after 5 failures, half-open after 30 s).
- [ ] **T-044** Integration tests — Testcontainers for MongoDB (geospatial queries), PostgreSQL (schema + CRUD), Redis (TTL + fallback), Kafka (event publish + consume).
- [ ] **T-045** API tests — FastAPI `TestClient` for every endpoint: valid requests, auth failures, validation errors, 404s, pagination, rate limiting.
- [ ] **T-046** Contract tests — Validate SOAP WSDL compatibility for `NationalPharmacyAdapter`; validate FHIR Bundle schema for `HospitalPharmacyAdapter`.

## Phase 10 — Deployment & Observability

- [ ] **T-047** Validate Prometheus `/metrics` endpoint: request_count, latency_histogram, cache_hit_total, cache_miss_total, integration_duration, circuit_breaker_state.
- [ ] **T-048** Verify structured JSON logging: every log line has `timestamp`, `level`, `service=pharmacy-integration`, `correlationId`, `method`, `duration_ms`, `error` (if present).
- [ ] **T-049** Create Grafana dashboard JSON: panels for request rate, error rate, p50/p95/p99 latency, cache hit ratio, external integration health, circuit breaker state.
- [ ] **T-050** Validate OpenAPI spec auto-generation matches all endpoint definitions, request/response schemas, and auth requirements. Ensure Kong Gateway can import it.

## Phase 11 — Documentation & Open Items

- [ ] **T-051** Write `README.md` with setup instructions, env var reference, local dev guide (`docker-compose` for Mongo + Postgres + Redis + Kafka), and architecture overview.
- [ ] **T-052** **TODO — Clarify with domain experts:** (a) exact SOAP WSDL contract for National Pharmacy Network; (b) FHIR R4 resource profiles for Hospital Pharmacy integration; (c) pharmacy network SLA commitments and rate limits; (d) exact error code mappings from external systems.

---

*Generated for Pharmacy Integration Service (SRV-003) — Swiss Medication Management System*