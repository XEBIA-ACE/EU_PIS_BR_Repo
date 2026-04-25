# Implementation Tasks: Pharmacy Integration Service (SRV-003)

## Phase 1: Project Scaffolding & Core Domain

- [ ] **T-001: Project setup** — Initialize FastAPI project with Poetry/pip, configure Docker, Kubernetes manifests, and CI/CD pipeline skeleton.
- [ ] **T-002: Configuration module** — Implement `PharmacyIntegrationProperties` / `config.py` with settings for database URLs, Kafka brokers, Redis connection, AWS KMS key ID, external API endpoints, timeouts, and cache TTL.
- [ ] **T-003: Domain model — Pharmacy** — Implement `Pharmacy`, `Address`, `GeoLocation`, `ContactInfo`, `BusinessHours`, `DailyHours`, `TimePeriod`, `IntegrationDetails` entities in `app/domain/models/pharmacy.py` and `value_objects.py`.
- [ ] **T-004: Domain model — Prescription** — Implement `Prescription`, `PrescribedMedication`, `TransmissionRecord`, `EncryptionMetadata` entities in `app/domain/models/prescription.py`.
- [ ] **T-005: Domain model — MedicationItem** — Implement `MedicationItem` entity with `isRefillable()` business logic.
- [ ] **T-006: Domain model — PharmacyInventory** — Implement `PharmacyInventory` entity with `isInStock()` logic.
- [ ] **T-007: Domain model — PriceComparison** — Implement `PriceComparison` entity with `getBestPrice()` logic.
- [ ] **T-008: Domain model — RefillRequest** — Implement `RefillRequest` entity with status transition validation.
- [ ] **T-009: Domain events** — Implement `PrescriptionTransmittedEvent`, `RefillRequestedEvent`, `PharmacyUpdatedEvent` in `app/domain/events/`.
- [ ] **T-010: DTO classes** — Implement all DTOs: `PharmacyDTO`, `PrescriptionDTO`, `MedicationItemDTO`, `PharmacyInventoryDTO`, `PriceComparisonDTO`, `PharmacyPriceDTO`, `RefillStatusDTO`, `PharmacySearchCriteria`, `PrescriptionTransmitRequest`, `PrescriptionTransmitResponse`, `PrescriptionStatus`, `RefillRequestCreate`, `MedicationPriceComparison`, sync DTOs, `ErrorResponse`, `PaginationMetadata`.
- [ ] **T-011: Mappers** — Implement `PharmacyMapper`, `PrescriptionMapper`, `InventoryMapper` for entity↔DTO conversion.

## Phase 2: Data Access Layer

- [ ] **T-012: Repository interfaces** — Define `PharmacyRepository`, `PrescriptionRepository`, `InventoryRepository` abstract interfaces with method signatures.
- [ ] **T-013: MongoPharmacyRepository** — Implement MongoDB repository for pharmacy data with geospatial index on `location` and `findByLocation(lat, lng, radius)` query using `$nearSphere`.
- [ ] **T-014: PostgresPrescriptionRepository** — Implement PostgreSQL repository for prescriptions with `findByPatientId`, `findActivePrescriptions`, `updatePrescriptionStatus`.
- [ ] **T-015: MongoInventoryRepository** — Implement MongoDB repository for pharmacy inventory with `findByMedicationId`, `findByPharmacyAndMedication`.
- [ ] **T-016: PostgresPriceRepository** — Implement PostgreSQL repository for pricing data with `findPricesByMedication`, `findLowestPriceForMedication`.
- [ ] **T-017: Database migrations** — Create PostgreSQL schema migrations (Alembic/Flyway) for prescriptions, pricing, and refill_requests tables. Create MongoDB collection indexes (geospatial 2dsphere on pharmacy.location, compound indexes on inventory).

## Phase 3: Infrastructure Layer

- [ ] **T-018: EncryptionService** — Implement envelope encryption using `boto3` AWS KMS client: `encrypt(data, userId)`, `decrypt(encryptedData, userId)`, `rotateUserKey(userId)`. Support key versioning for rotation.
- [ ] **T-019: AuthenticationComponent** — Implement OAuth 2.0 with PKCE token management for external pharmacy system authentication: `authenticateWithNationalNetwork()`, `authenticateWithHospitalSystem()`, `refreshAuthToken()`, `validateAuthToken()`.
- [ ] **T-020: ValidationComponent** — Implement request validation logic for prescriptions (expiry check, medication count), pharmacy requests (geo bounds), and refill requests (remaining refills).
- [ ] **T-021: CacheManager / PharmacyDataCacheManager** — Implement Redis caching with configurable TTL (default 15 min): `cachePharmacy()`, `getCachedPharmacy()`, `cachePharmacies()`, `getPriceData()`, `setPriceData()`, `invalidateCache()`. Handle Redis connection failures gracefully (fall through to DB).
- [ ] **T-022: SecurityConfig** — Implement FastAPI security middleware: JWT Bearer token validation, scope-based authorization, API key validation for metrics endpoint.
- [ ] **T-023: GlobalExceptionHandler** — Implement centralized exception handlers for `ResourceNotFoundException` (404), `ValidationException` (400), `IntegrationException` (502/503), `SecurityException` (401/403) with consistent `Error` response format including traceId.
- [ ] **T-024: LoggingAspect** — Implement structured logging middleware/decorator for method execution tracking and exception capture. Include request correlation IDs.
- [ ] **T-025: MetricsCollector** — Implement Prometheus metrics: `recordApiCall(endpoint, duration)`, `recordIntegrationCall(service, duration, success)`, `recordCacheHit(type)`, `recordCacheMiss(type)`. Expose `/metrics` endpoint.

## Phase 4: Integration Layer

- [ ] **T-026: NationalPharmacyAdapter** — Implement SOAP client for national pharmacy network: `transmitPrescription()`, `checkPrescriptionStatus()`, `requestRefill()`, `verifyPharmacy()`, `getMedicationPricing()`. Use `RestTemplate`/`httpx` with SOAP XML serialization.
- [ ] **T-027: HospitalPharmacyAdapter** — Implement FHIR R4 client for hospital pharmacy systems: `transmitPrescription()`, `checkPrescriptionStatus()`, `verifyHospitalPharmacy()`, `getHospitalFormulary()`, `checkMedicationAvailability()`. Use `WebClient`/`httpx` with OAuth2 token management.
- [ ] **T-028: Circuit breaker** — Implement circuit breaker pattern for both `NationalPharmacyAdapter` and `HospitalPharmacyAdapter` (5-failure threshold, 30s timeout, exponential backoff, max 3 retries). Use `circuitbreaker` or `tenacity` library.
- [ ] **T-029: Mutual TLS configuration** — Configure mTLS for outbound connections to national pharmacy network and hospital pharmacy systems. Load client certificates from secrets manager.
- [ ] **T-030: KafkaEventPublisher** — Implement Kafka producer for domain events with topics `pharmacy.prescriptions.transmitted`, `pharmacy.refills.requested`, `pharmacy.pharmacies.updated`. Configure serialization, partitioning by patientId, and DLQ for failed publishes.

## Phase 5: Business Layer (Services)

- [ ] **T-031: PharmacyService** — Implement `getAllPharmacies()`, `getPharmacyById()`, `findNearbyPharmacies(lat, lng, radius)`, `findHospitalPharmacies()`, `createPharmacy()`, `updatePharmacy()` with caching integration and mapper usage.
- [ ] **T-032: PrescriptionService** — Implement `getPrescriptionById()`, `getPrescriptionsByPatientId()`, `createPrescription()`, `transmitPrescriptionToPharmacy(prescriptionId, pharmacyId)`, `requestRefill(prescriptionId, pharmacyId)`. Orchestrate validation → encryption → adapter call → repository save → event publish.
- [ ] **T-033: PriceComparisonService** — Implement `comparePrices(medicationId, location)`, `comparePricesForPrescription(prescriptionId)`, `findPharmaciesWithMedicationInStock(medicationId)`. Integrate cache-first strategy with concurrent adapter queries on cache miss.
- [ ] **T-034: PharmacyIntegrationFacade** — Implement `verifyPrescription()`, `transmitPrescription()`, `checkRefillStatus()`, `searchPharmacies(criteria)`, `getMedicationPrices()` coordinating across PharmacyService, PrescriptionService, and PriceComparisonService.

## Phase 6: API Layer (Controllers)

- [ ] **T-035: PharmacyController** — Implement `GET /pharmacies` (with query params: latitude, longitude, radius, name, type, page, size), `GET /pharmacies/{pharmacyId}`. Wire to `PharmacyService`.
- [ ] **T-036: PrescriptionController** — Implement `GET /prescriptions`, `GET /prescriptions/{prescriptionId}`, `POST /prescriptions/{prescriptionId}/transmit`, `GET /prescriptions/{prescriptionId}/status`. Wire to `PrescriptionService`.
- [ ] **T-037: Refill endpoints** — Implement `GET /refills`, `GET /refills/{refillId}`, `POST /refills`, `POST /refills/{refillId}/cancel`. Wire to `PrescriptionService.requestRefill()`.
- [ ] **T-038: PriceComparisonController** — Implement `GET /medications/{medicationId}/prices` (with query params: latitude, longitude, radius, limit). Wire to `PriceComparisonService`.
- [ ] **T-039: Synchronization endpoints** — Implement `GET /sync/pharmacy-data` and `GET /sync/prescription-data` with `lastSyncTimestamp` delta filtering and encryption.
- [ ] **T-040: PharmacyIntegrationController** — Implement unified integration endpoints delegating to `PharmacyIntegrationFacade`.
- [ ] **T-041: HealthCheckController** — Implement `GET /health`, `GET /health/liveness`, `GET /health/readiness` with component-level checks for MongoDB, PostgreSQL, Redis, Kafka, and external pharmacy system connectivity.

## Phase 7: Error Handling & Resilience

- [ ] **T-042: Error code mapping** — Define error codes: `PRESCRIPTION_EXPIRED`, `PRESCRIPTION_NOT_FOUND`, `PHARMACY_NOT_FOUND`, `NO_REFILLS_REMAINING`, `REFILL_CANNOT_BE_CANCELLED`, `PHARMACY_INTEGRATION_ERROR`, `ENCRYPTION_ERROR`, `RATE_LIMIT_EXCEEDED`. Map to HTTP status codes.
- [ ] **T-043: Graceful degradation** — Implement fallback behaviors: return cached data when external pharmacy systems are unavailable; return partial results with degradation notice; queue transmission requests for retry.
- [ ] **T-044: Rate limiting** — Configure rate limiting: 100 req/min for read operations, 10 req/min for write operations per user. Return 429 with `Retry-After` header.

## Phase 8: Testing

- [ ] **T-045: Unit tests — Domain models** — Test `Prescription.isValid()`, `MedicationItem.isRefillable()`, `PharmacyInventory.isInStock()`, status transition validations, encryption metadata invariants.
- [ ] **T-046: Unit tests — Services** — Test PharmacyService, PrescriptionService, PriceComparisonService with mocked repositories and adapters. Verify business logic, validation, and event publishing.
- [ ] **T-047: Unit tests — Adapters** — Test NationalPharmacyAdapter and HospitalPharmacyAdapter with mocked HTTP clients. Verify SOAP/FHIR serialization, error handling, and circuit breaker behavior.
- [ ] **T-048: Integration tests — Repositories** — Test MongoDB and PostgreSQL repositories against real database instances (testcontainers). Verify geospatial queries, pagination, and CRUD operations.
- [ ] **T-049: Integration tests — Kafka** — Test KafkaEventPublisher with embedded Kafka. Verify event serialization, topic routing, and DLQ behavior.
- [ ] **T-050: Integration tests — Redis** — Test CacheManager with embedded Redis. Verify TTL behavior, cache invalidation, and fallback on connection failure.
- [ ] **T-051: API tests** — Test all controller endpoints with FastAPI TestClient. Verify request validation, authentication, response schemas, pagination, and error responses.
- [ ] **T-052: End-to-end tests** — Test key flows (prescription transmission, price comparison, refill creation) end-to-end with mocked external systems.

## Phase 9: Deployment & Observability

- [ ] **T-053: Dockerfile** — Create multi-stage Dockerfile for Python 3.11 + FastAPI with minimal image size and non-root user.
- [ ] **T-054: Kubernetes manifests** — Create Deployment (3 replicas, 0.5 CPU / 1GB RAM), Service, ConfigMap, Secrets references, HPA (auto-scaling on CPU/custom metrics), PodDisruptionBudget.
- [ ] **T-055: Prometheus metrics** — Verify Prometheus scrape endpoint at `/metrics` exposes: request count, error count, latency histograms, cache hit/miss ratio, integration call duration, circuit breaker state.
- [ ] **T-056: Structured logging** — Verify all log output is JSON-structured with fields: timestamp, level, service, correlationId, method, duration, error.
- [ ] **T-057: Grafana dashboard** — Create dashboard with panels: request rate, error rate, p50/p95/p99 latency, cache hit ratio, external integration health, circuit breaker state.

## Phase 10: Documentation & OpenAPI

- [ ] **T-058: OpenAPI spec** — Validate auto-generated OpenAPI 3.0 spec matches all endpoint definitions, request/response schemas, and authentication requirements. Publish to API Gateway.
- [ ] **T-059: README** — Write service README with setup instructions, environment variables, local development guide, and architecture overview.
- [ ] **T-060: Clarification TODO** — Clarify with domain experts: exact SOAP WSDL contract for national pharmacy network; FHIR resource profiles for hospital pharmacy integration; specific pharmacy network SLAs and rate limits; exact error code mappings from external systems.

---

*Generated for Pharmacy Integration Service (SRV-003) | Swiss Medication Management System*
*OpenSpec: https://github.com/Fission-AI/OpenSpec*