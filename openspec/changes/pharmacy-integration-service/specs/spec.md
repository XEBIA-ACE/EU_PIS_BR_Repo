# Specification: Pharmacy Integration Service (SRV-003)

## Purpose

The Pharmacy Integration Service provides a secure, reliable interface for managing pharmacy interactions within the Swiss Medication Management System. It connects patients with national and hospital pharmacies for prescription transmission, refill management, and medication price comparison while enforcing end-to-end encryption for all sensitive health data.

---

## Technologies & Runtime Stack

| Component | Technology |
|-----------|-----------|
| Language / Framework | Python 3.11, FastAPI |
| Primary Database (Pharmacy data) | MongoDB (flexible schema) |
| Structured Database (Prescriptions, Pricing) | PostgreSQL 15 |
| Cache | Redis 7.0 (cluster mode, 15-minute TTL) |
| Message Broker | Apache Kafka (MSK, 3 brokers) |
| Encryption | AWS KMS (envelope encryption, 30-day key rotation) |
| Authentication | OAuth 2.0 with PKCE (external systems); JWT Bearer (API consumers) |
| External Protocol — National Network | SOAP API |
| External Protocol — Hospital Systems | FHIR API (HL7 FHIR R4) |
| Container / Orchestration | Docker, Kubernetes (EKS), 3 replicas |
| Monitoring | Prometheus, Grafana, ELK Stack |

---

## Internal Components

### API Layer (Controllers)

| Component | Responsibility |
|-----------|---------------|
| `PharmacyController` | Handles pharmacy search, nearby lookup, and pharmacy detail retrieval |
| `PrescriptionController` | Handles prescription CRUD, transmission to pharmacies, and status tracking |
| `PriceComparisonController` | Handles medication price comparison across pharmacies |
| `PharmacyIntegrationController` | Unified facade endpoint for complex integration operations (verify, transmit, refill status, search) |
| `HealthCheckController` | Exposes `/health`, `/health/liveness`, `/health/readiness` endpoints |

### Business Layer (Services)

| Component | Responsibility |
|-----------|---------------|
| `PharmacyService` | Core pharmacy operations: search, nearby, hospital pharmacy lookup, CRUD |
| `PrescriptionService` | Prescription lifecycle: create, retrieve, transmit, refill, status management |
| `PriceComparisonService` | Price aggregation from multiple pharmacy sources, comparison logic |
| `PharmacyIntegrationFacade` | Coordinates across PharmacyService, PrescriptionService, and PriceComparisonService for complex workflows |

### Data Access Layer (Repositories)

| Component | Storage | Responsibility |
|-----------|---------|---------------|
| `PharmacyRepository` (→ `MongoPharmacyRepository`) | MongoDB | Pharmacy data with geospatial queries (`findByLocation`) |
| `PrescriptionRepository` (→ `MongoPrescriptionRepository`) | PostgreSQL | Prescription records with patient-specific queries |
| `InventoryRepository` (→ `MongoInventoryRepository`) | MongoDB | Pharmacy inventory and stock levels |
| `PriceRepository` | PostgreSQL | Medication pricing data |

### Integration Layer (Adapters/Clients)

| Component | Protocol | Responsibility |
|-----------|----------|---------------|
| `NationalPharmacyAdapter` / `PharmacyNetworkClient` | SOAP API (RestTemplate) | Communicates with national pharmacy network for prescription transmission, pricing, verification |
| `HospitalPharmacyAdapter` / `HospitalPharmacyClient` | FHIR API (WebClient + OAuth2) | Communicates with hospital pharmacy systems for prescriptions, formulary, availability |
| `EventPublisher` / `KafkaEventPublisher` | Apache Kafka | Publishes domain events: `PrescriptionTransmittedEvent`, `RefillRequestedEvent`, `PharmacyUpdatedEvent` |

### Infrastructure Layer (Cross-Cutting)

| Component | Responsibility |
|-----------|---------------|
| `EncryptionComponent` / `EncryptionService` | Envelope encryption/decryption using AWS KMS; key rotation |
| `AuthenticationComponent` | OAuth 2.0 with PKCE for external pharmacy system authentication |
| `ValidationComponent` | Input validation for prescriptions, pharmacy data, and API requests |
| `CacheManager` / `PharmacyDataCacheManager` | Redis caching with configurable 15-minute TTL |
| `ConfigurationManager` / `PharmacyIntegrationProperties` | Centralized configuration: URLs, API keys, timeouts, TTLs |
| `SecurityConfig` | Spring Security filter chain, authorization, password encoding |
| `GlobalExceptionHandler` | Centralized exception handling: ResourceNotFound, Validation, Integration, Security exceptions |
| `LoggingAspect` | AOP-based method execution logging and exception capture |
| `MetricsCollector` | Records API call duration, integration performance, cache hit/miss rates |

---

## API Endpoints

### Pharmacies

#### Requirement: Pharmacy Listing and Search
The service SHALL provide pharmacy discovery with support for location-based, name-based, and type-based filtering with pagination.

##### Scenario: Search pharmacies by location
- **Given** the user provides latitude=47.3769, longitude=8.5417, radius=5
- **When** `GET /pharmacies?latitude=47.3769&longitude=8.5417&radius=5&page=1&size=20` is called
- **Then** the service SHALL return a `PharmacyCollection` with pharmacies within 5km, sorted by distance, with pagination metadata
- **And** response status SHALL be 200

##### Scenario: Filter pharmacies by type
- **Given** the user requests hospital pharmacies
- **When** `GET /pharmacies?type=hospital` is called
- **Then** the service SHALL return only pharmacies with `type=hospital`

##### Scenario: Get pharmacy details
- **Given** a valid pharmacy ID
- **When** `GET /pharmacies/{pharmacyId}` is called
- **Then** the service SHALL return full pharmacy details including address, contact info, business hours, services, integration details, and current open status
- **And** if the pharmacy is not found, the service SHALL return 404 with an Error response

---

### Prescriptions

#### Requirement: Prescription Management
The service SHALL support the complete prescription lifecycle including listing, retrieval, transmission, and status tracking.

##### Scenario: List user prescriptions
- **Given** an authenticated user
- **When** `GET /prescriptions?status=active&page=1&size=20` is called
- **Then** the service SHALL return a `PrescriptionCollection` containing only prescriptions belonging to the authenticated user matching the specified status filter
- **And** all prescription data SHALL be decrypted using the user's encryption key before return

##### Scenario: Get prescription details
- **Given** a valid prescription ID belonging to the authenticated user
- **When** `GET /prescriptions/{prescriptionId}` is called
- **Then** the service SHALL return the full prescription including medications, transmission history, and encryption metadata

##### Scenario: Transmit prescription to pharmacy
- **Given** a valid, active prescription and a target pharmacy that supports e-prescription capability
- **When** `POST /prescriptions/{prescriptionId}/transmit` is called with `{ "pharmacyId": "...", "pickupMethod": "in_store" }`
- **Then** the service SHALL:
  1. Validate the prescription is active and not expired
  2. Verify the pharmacy supports e-prescription capability
  3. Encrypt the prescription data using envelope encryption
  4. Authenticate with the pharmacy system (PKCE + mTLS)
  5. Transmit via SOAP (national) or FHIR (hospital) protocol
  6. Create a `TransmissionRecord` with status `pending`
  7. Publish `PrescriptionTransmittedEvent` to Kafka topic `pharmacy.prescriptions.transmitted`
  8. Return HTTP 202 with `PrescriptionTransmitResponse` containing `transmissionId` and `status`
- **And** if the prescription is expired, the service SHALL return 400 with error code `PRESCRIPTION_EXPIRED`
- **And** if the pharmacy does not exist, the service SHALL return 404

##### Scenario: Check prescription transmission status
- **Given** a prescription that has been transmitted
- **When** `GET /prescriptions/{prescriptionId}/status` is called
- **Then** the service SHALL return `PrescriptionStatus` including current status, pharmacy details, estimated ready time, and pickup code when available

---

### Refills

#### Requirement: Refill Request Management
The service SHALL support medication refill request creation, listing, retrieval, and cancellation.

##### Scenario: Create refill request
- **Given** a prescription with `refillsUsed < refills` for the specified medication
- **When** `POST /refills` is called with `{ "prescriptionId": "...", "medicationId": "...", "pharmacyId": "...", "pickupMethod": "delivery" }`
- **Then** the service SHALL:
  1. Validate remaining refills are available
  2. Encrypt refill request data
  3. Transmit refill request to the pharmacy
  4. Create `RefillRequest` with status `pending`
  5. Publish `RefillRequestedEvent` to Kafka topic `pharmacy.refills.requested`
  6. Return HTTP 201 with the created `RefillRequest`
- **And** if no refills remain, the service SHALL return 400 with error code `NO_REFILLS_REMAINING`

##### Scenario: Cancel refill request
- **Given** a refill request with status `pending`
- **When** `POST /refills/{refillId}/cancel` is called
- **Then** the service SHALL update the refill status to `cancelled` and return the updated `RefillRequest`
- **And** if the refill is already `completed` or `cancelled`, the service SHALL return 400 with error code `REFILL_CANNOT_BE_CANCELLED`

---

### Price Comparison

#### Requirement: Medication Price Comparison
The service SHALL compare medication prices across multiple pharmacies, supporting location-based filtering.

##### Scenario: Compare medication prices
- **Given** a valid medication ID and optional location coordinates
- **When** `GET /medications/{medicationId}/prices?latitude=47.3769&longitude=8.5417&radius=10&limit=10` is called
- **Then** the service SHALL:
  1. Check Redis cache for recent pricing data (TTL: 15 minutes)
  2. If cache miss, query both NationalPharmacyAdapter and HospitalPharmacyAdapter for pricing
  3. Aggregate and sort results by price (ascending)
  4. Include stock availability and distance from user location
  5. Cache the result in Redis
  6. Return `MedicationPriceComparison` with sorted `PharmacyPrice` entries
- **And** prices SHALL be in CHF

---

### Synchronization

#### Requirement: Cross-Device Data Synchronization
The service SHALL support efficient cross-device synchronization with delta updates.

##### Scenario: Sync pharmacy data
- **Given** a `lastSyncTimestamp`
- **When** `GET /sync/pharmacy-data?lastSyncTimestamp=2024-01-01T00:00:00Z` is called
- **Then** the service SHALL return `PharmacySyncData` containing only favorites and recently-used pharmacies modified after the given timestamp, with encryption metadata

##### Scenario: Sync prescription data
- **Given** a `lastSyncTimestamp`
- **When** `GET /sync/prescription-data?lastSyncTimestamp=2024-01-01T00:00:00Z` is called
- **Then** the service SHALL return `PrescriptionSyncData` containing only prescriptions and refill requests modified after the given timestamp, encrypted with the user's key

---

### Health & Metrics

#### Requirement: Operational Monitoring
The service SHALL expose health and metrics endpoints for operational monitoring.

##### Scenario: Health check
- **Given** the service is running
- **When** `GET /health` is called (no authentication required)
- **Then** the service SHALL return `HealthStatus` with component-level status for: MongoDB, PostgreSQL, Redis, Kafka, National Pharmacy Network, Hospital Pharmacy Systems
- **And** overall status SHALL be `UP` only if all critical components are healthy; `DEGRADED` if non-critical components are down; `DOWN` if critical components are down

##### Scenario: Service metrics
- **Given** API key authentication
- **When** `GET /metrics` is called
- **Then** the service SHALL return request counts, error counts, average response times, and per-endpoint breakdowns

---

## Data Models

### Domain Entities

#### Pharmacy
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | Yes | Unique pharmacy identifier |
| name | string | Yes | Pharmacy name |
| type | enum: `national`, `hospital` | Yes | Pharmacy type classification |
| address | Address | Yes | Physical address with canton |
| location | GeoLocation | Yes | Geographic coordinates for geospatial queries |
| contactInfo | ContactInfo | Yes | Phone (required), email, website |
| hours | BusinessHours | Yes | Weekly schedule with daily time periods |
| services | string[] | Yes | Services offered (e.g., e-prescription, refill-requests) |
| isOpen | boolean | Yes | Current open status |
| networkId | string | Yes | Pharmacy network identifier |
| integrationDetails | IntegrationDetails | No | API endpoint, protocol version, capabilities |

**Invariants:**
- `location.latitude` MUST be between -90 and 90
- `location.longitude` MUST be between -180 and 180
- `type` MUST be one of `national` or `hospital`

#### Prescription
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | Yes | Unique prescription identifier |
| patientId | string | Yes | Owning patient identifier |
| prescriberId | string | Yes | Issuing healthcare provider ID |
| prescriberName | string | Yes | Provider display name |
| issueDate | datetime | Yes | Issuance timestamp |
| expiryDate | datetime | Yes | Expiration timestamp |
| medications | PrescribedMedication[] | Yes | List of prescribed medications |
| status | enum: `active`, `filled`, `partially_filled`, `expired`, `cancelled` | Yes | Current lifecycle status |
| encryptionMetadata | EncryptionMetadata | Yes | Encryption key ID, algorithm, encrypted data keys, version |
| transmissionHistory | TransmissionRecord[] | No | History of pharmacy transmissions |

**Invariants:**
- `expiryDate` MUST be after `issueDate`
- `medications` MUST contain at least one item
- `status` transitions: `active` → `partially_filled` → `filled`; `active` → `cancelled`; `active` → `expired` (system-managed)

#### PrescribedMedication
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| medicationId | string | Yes | Medication reference ID |
| name | string | Yes | Medication name |
| dosage | string | Yes | Dosage specification |
| form | string | Yes | Form (tablet, liquid, etc.) |
| quantity | number | Yes | Quantity prescribed |
| unit | string | Yes | Unit of measurement |
| instructions | string | Yes | Intake instructions |
| refills | integer | Yes | Total refills allowed |
| refillsUsed | integer | Yes | Refills already consumed |
| substitutionAllowed | boolean | Yes | Generic substitution flag |

**Invariants:**
- `refillsUsed` MUST be <= `refills`
- `quantity` MUST be > 0

#### RefillRequest
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | Yes | Unique refill request ID |
| patientId | string | Yes | Patient identifier |
| prescriptionId | string | Yes | Originating prescription |
| medicationId | string | Yes | Medication being refilled |
| medicationName | string | Yes | Medication display name |
| pharmacyId | string | Yes | Target pharmacy |
| pharmacyName | string | Yes | Pharmacy display name |
| requestDate | datetime | Yes | Request timestamp |
| status | enum: `pending`, `approved`, `denied`, `completed`, `cancelled` | Yes | Current status |
| pickupMethod | enum: `in_store`, `delivery`, `drive_through` | Yes | Pickup method |
| encryptionMetadata | EncryptionMetadata | Yes | Encryption details |
| statusReason | string | No | Reason for denial or current status |
| notes | string | No | Additional notes |

**Invariants:**
- `status` transitions: `pending` → `approved` → `completed`; `pending` → `denied`; `pending` → `cancelled`

#### EncryptionMetadata
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| keyId | string | Yes | AWS KMS key identifier |
| algorithm | string | Yes | Encryption algorithm (e.g., AES-256-GCM) |
| encryptedDataKeys | map<string, string> | Yes | Per-user encrypted data keys |
| version | string | Yes | Encryption protocol version |

---

## Interactions with Dependencies

### National Pharmacy Network (SOAP API)
- **Protocol:** SOAP over HTTPS with mutual TLS
- **Authentication:** OAuth 2.0 with PKCE; tokens managed by `AuthenticationComponent`
- **Operations:** `transmitPrescription`, `checkPrescriptionStatus`, `requestRefill`, `verifyPharmacy`, `getMedicationPricing`
- **Error Handling:** Circuit breaker with 5-failure threshold, 30-second timeout, exponential backoff retry (max 3 attempts)
- **Payload:** SOAP XML envelope with encrypted prescription data

### Hospital Pharmacy Systems (FHIR API)
- **Protocol:** FHIR R4 over HTTPS with mutual TLS
- **Authentication:** OAuth 2.0 with PKCE via `WebClient` + `OAuth2AuthorizedClientManager`
- **Operations:** `transmitPrescription`, `checkPrescriptionStatus`, `verifyHospitalPharmacy`, `getHospitalFormulary`, `checkMedicationAvailability`
- **Error Handling:** Circuit breaker; graceful degradation when hospital systems are unavailable
- **Payload:** FHIR Bundle resources (JSON)

### Apache Kafka (Event Bus)
- **Protocol:** Kafka Producer API
- **Topics:**
  - `pharmacy.prescriptions.transmitted` → `PrescriptionTransmittedEvent`
  - `pharmacy.refills.requested` → `RefillRequestedEvent`
  - `pharmacy.pharmacies.updated` → `PharmacyUpdatedEvent`
- **Delivery Guarantee:** At-least-once
- **Error Handling:** Retry with DLQ (Dead Letter Queue) for failed publishes

### Medication Management Service
- **Protocol:** HTTP/REST
- **Purpose:** Retrieve medication data for prescription validation and price comparison
- **Error Handling:** Circuit breaker; cached medication data as fallback

### User Management Service
- **Protocol:** OAuth 2.0 JWT validation
- **Purpose:** Authenticate and authorize API requests; validate user identity for data access

### AWS KMS
- **Protocol:** AWS SDK (HTTPS)
- **Purpose:** Generate/rotate encryption keys; envelope encrypt/decrypt sensitive data
- **Key Rotation:** Automatic every 30 days
- **Error Handling:** Key caching with graceful fallback to previous key version during rotation

### Redis Cache
- **Protocol:** Redis Client
- **Purpose:** Cache pharmacy data, pricing data, session tokens
- **TTL:** 15 minutes for pharmacy and pricing data
- **Error Handling:** Cache miss falls through to database/external system; cache failure does not block requests

---

## Key Flows

### Flow 1: Prescription Transmission
1. User calls `POST /prescriptions/{id}/transmit` with pharmacy ID and pickup method.
2. `PrescriptionController` delegates to `PrescriptionService`.
3. `PrescriptionService` retrieves prescription from `PrescriptionRepository` and validates it is active and not expired.
4. `ValidationComponent` validates the request payload and prescription data.
5. `PrescriptionService` calls `EncryptionComponent.encryptPrescriptionData()` to encrypt the prescription.
6. Based on pharmacy type, `PrescriptionService` delegates to `NationalPharmacyAdapter` (SOAP) or `HospitalPharmacyAdapter` (FHIR).
7. The adapter authenticates via `AuthenticationComponent` (OAuth 2.0 with PKCE), encrypts outbound data via `EncryptionComponent`, and transmits.
8. The adapter returns transmission confirmation with status.
9. `PrescriptionService` creates a `TransmissionRecord` and updates the prescription via `PrescriptionRepository`.
10. `EventPublisher` publishes `PrescriptionTransmittedEvent` to Kafka.
11. HTTP 202 response is returned with `transmissionId` and `status: pending`.

### Flow 2: Medication Price Comparison
1. User calls `GET /medications/{medicationId}/prices` with optional location parameters.
2. `PriceComparisonController` delegates to `PriceComparisonService`.
3. `PriceComparisonService` checks `CacheManager` for cached pricing data.
4. On cache miss, `PriceComparisonService` concurrently queries `NationalPharmacyAdapter.getMedicationPricing()` and `HospitalPharmacyAdapter.checkMedicationAvailability()`.
5. Results are aggregated, enriched with pharmacy distance (if location provided), and sorted by price.
6. `PriceComparisonService` stores results in `PriceRepository` and caches them in Redis (TTL: 15 min).
7. `MedicationPriceComparison` response is returned with sorted `PharmacyPrice` entries.

### Flow 3: Refill Request Creation
1. User calls `POST /refills` with prescription ID, medication ID, pharmacy ID, and pickup method.
2. `PrescriptionController` (or `PharmacyIntegrationController`) delegates to `PrescriptionService.requestRefill()`.
3. `PrescriptionService` retrieves the prescription and validates `refillsUsed < refills` for the medication.
4. `EncryptionComponent` encrypts the refill request data.
5. The appropriate pharmacy adapter transmits the refill request.
6. `PrescriptionService` creates a `RefillRequest` record via repository.
7. `EventPublisher` publishes `RefillRequestedEvent` to Kafka.
8. HTTP 201 response is returned with the created `RefillRequest`.

### Flow 4: Pharmacy Search (Nearby)
1. User calls `GET /pharmacies?latitude=...&longitude=...&radius=...`.
2. `PharmacyController` delegates to `PharmacyService.findNearbyPharmacies()`.
3. `PharmacyService` checks `CacheManager` for cached pharmacy data.
4. On cache miss, `PharmacyRepository.findByLocation()` performs a geospatial query in MongoDB.
5. Results are mapped via `PharmacyMapper` and cached in Redis.
6. Paginated `PharmacyCollection` is returned.

### Flow 5: Cross-Device Prescription Sync
1. User calls `GET /sync/prescription-data?lastSyncTimestamp=...`.
2. The service queries prescriptions and refill requests modified after the timestamp for the authenticated user.
3. All data is encrypted with the user's encryption key via `EncryptionComponent`.
4. `PrescriptionSyncData` is returned with encrypted prescriptions, refill requests, and current sync timestamp.

---