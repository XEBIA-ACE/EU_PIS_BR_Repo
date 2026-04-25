# Plan — Pharmacy Integration Service (SRV-003)

## 1. Architecture Overview

```
Client → Kong API Gateway (JWT validation) → Pharmacy Integration Service (FastAPI)
                                                   │
              ┌────────────────────────────────────┼─────────────────────────────┐
              │                                    │                             │
        API Layer                           Business Layer                 Infrastructure
   PharmacyController              PharmacyService                    EncryptionService (KMS)
   PrescriptionController          PrescriptionService                AuthenticationComponent
   PriceComparisonController       PriceComparisonService             CacheManager (Redis)
   IntegrationController           PharmacyIntegrationFacade          ValidationComponent
   HealthCheckController                                              MetricsCollector
              │                           │                           LoggingAspect
              │                    ┌──────┴──────┐                    SecurityConfig
              │              Data Access     Integration              GlobalExceptionHandler
              │              Layer           Layer
              │              ─────────       ───────────
              │              PharmacyRepo    NationalPharmacyAdapter (SOAP)
              │              (MongoDB)       HospitalPharmacyAdapter (FHIR)
              │              PrescriptionRepo KafkaEventPublisher
              │              (PostgreSQL)
              │              PriceRepo
              │              (PostgreSQL)
              │              InventoryRepo
              │              (MongoDB)
              └─────────────────────────────────────────────────────────────────┘
```

## 2. Component Details

### 2.1 Domain Entities

| Entity | Store | Key Fields |
|--------|-------|------------|
| `Pharmacy` | MongoDB | id, name, type (national/hospital), address, location (GeoJSON), contactInfo, hours, services, networkId, integrationDetails |
| `Prescription` | PostgreSQL | id, patientId, prescriberId, issueDate, expiryDate, medications[], status, encryptionMetadata, transmissionHistory[] |
| `PrescribedMedication` | PostgreSQL (nested) | medicationId, name, dosage, form, quantity, unit, instructions, refills, refillsUsed, substitutionAllowed |
| `RefillRequest` | PostgreSQL | id, patientId, prescriptionId, medicationId, pharmacyId, requestDate, status, pickupMethod, encryptionMetadata |
| `PharmacyInventory` | MongoDB | pharmacyId, medicationId, price (CHF), stockLevel |
| `PriceComparison` | (transient) | medicationId, pharmacyPrices[] |

### 2.2 Data Access

| Repository | Technology | Key Queries |
|------------|-----------|-------------|
| `PharmacyRepository` → `MongoPharmacyRepository` | MongoDB + 2dsphere index | `findByLocation(lat, lng, radius)`, `findByType(type)`, `findById(id)` |
| `PrescriptionRepository` → `PostgresPrescriptionRepository` | PostgreSQL + Alembic | `findByPatientId(patientId)`, `findActivePrescriptions()`, `updateStatus(id, status)` |
| `PriceRepository` → `PostgresPriceRepository` | PostgreSQL | `findByMedicationId(medId)`, `findLowestPrice(medId)` |
| `InventoryRepository` → `MongoInventoryRepository` | MongoDB | `findByMedicationId(medId)`, `findByPharmacyAndMedication(pharmId, medId)` |

### 2.3 External Integrations

| Adapter | Protocol | Auth | Circuit Breaker |
|---------|----------|------|-----------------|
| `NationalPharmacyAdapter` | SOAP/HTTPS + mTLS | OAuth 2.0 PKCE | 5-failure threshold, 30 s timeout, max 3 retries (exponential backoff) |
| `HospitalPharmacyAdapter` | FHIR R4/HTTPS + mTLS | OAuth 2.0 PKCE (WebClient) | Same CB config |

### 2.4 Kafka Topics

| Topic | Event | Partition Key |
|-------|-------|--------------|
| `pharmacy.prescriptions.transmitted` | `PrescriptionTransmittedEvent` | patientId |
| `pharmacy.refills.requested` | `RefillRequestedEvent` | patientId |
| `pharmacy.pharmacies.updated` | `PharmacyUpdatedEvent` | pharmacyId |

Dead-Letter Queue: `pharmacy.dlq` for undeliverable messages.

### 2.5 API Summary (v1)

| Method | Path | Auth | Returns |
|--------|------|------|---------|
| GET | `/pharmacies` | Bearer | `PharmacyCollection` (paginated) |
| GET | `/pharmacies/{pharmacyId}` | Bearer | `Pharmacy` |
| GET | `/prescriptions` | Bearer | `PrescriptionCollection` (paginated) |
| GET | `/prescriptions/{id}` | Bearer | `Prescription` |
| POST | `/prescriptions/{id}/transmit` | Bearer | 202 `PrescriptionTransmitResponse` |
| GET | `/prescriptions/{id}/status` | Bearer | `PrescriptionStatus` |
| GET | `/refills` | Bearer | `RefillRequestCollection` (paginated) |
| GET | `/refills/{id}` | Bearer | `RefillRequest` |
| POST | `/refills` | Bearer | 201 `RefillRequest` |
| POST | `/refills/{id}/cancel` | Bearer | `RefillRequest` |
| GET | `/medications/{id}/prices` | Bearer | `MedicationPriceComparison` |
| GET | `/sync/pharmacy-data` | Bearer | `PharmacySyncData` |
| GET | `/sync/prescription-data` | Bearer | `PrescriptionSyncData` |
| GET | `/health` | None | `HealthStatus` |
| GET | `/metrics` | API Key | Prometheus text |

### 2.6 Encryption Flow

```
plaintext → EncryptionService.encrypt(data, userId)
         → KMS GenerateDataKey → (plaintext key, encrypted key)
         → AES-256-GCM(plaintext, plaintext key) → ciphertext
         → store: ciphertext + EncryptionMetadata { keyId, algorithm, encryptedDataKeys, version }
```

Decryption reverses: KMS Decrypt(encrypted key) → AES-256-GCM decrypt.

### 2.7 Key Flows

**Prescription Transmission:**
1. Controller receives POST; delegates to PrescriptionService.
2. Service loads prescription from PostgreSQL; validates active + not expired.
3. ValidationComponent checks request payload.
4. EncryptionService encrypts prescription payload (KMS).
5. AuthenticationComponent obtains OAuth token for target pharmacy system.
6. Service delegates to NationalPharmacyAdapter (SOAP) or HospitalPharmacyAdapter (FHIR) based on pharmacy type.
7. Adapter transmits (mTLS); returns confirmation.
8. Service appends TransmissionRecord; saves to PostgreSQL.
9. KafkaEventPublisher publishes `PrescriptionTransmittedEvent`.
10. Controller returns 202 + transmissionId.

**Price Comparison:**
1. Controller receives GET; delegates to PriceComparisonService.
2. Service checks CacheManager for cached pricing.
3. Cache miss → concurrent queries to both adapters.
4. Aggregate, enrich with distance (if location provided), sort by price.
5. Cache result in Redis (15-min TTL).
6. Return `MedicationPriceComparison`.

### 2.8 Error Handling

| Code | HTTP | When |
|------|------|------|
| `PRESCRIPTION_EXPIRED` | 400 | Transmitting an expired prescription |
| `PRESCRIPTION_NOT_FOUND` | 404 | Invalid prescription ID |
| `PHARMACY_NOT_FOUND` | 404 | Invalid pharmacy ID |
| `NO_REFILLS_REMAINING` | 400 | refillsUsed ≥ refills |
| `REFILL_CANNOT_BE_CANCELLED` | 400 | Refill in completed/cancelled state |
| `PHARMACY_INTEGRATION_ERROR` | 502 | External pharmacy system failure |
| `ENCRYPTION_ERROR` | 500 | KMS encryption/decryption failure |
| `RATE_LIMIT_EXCEEDED` | 429 | Per-user rate limit hit (+ Retry-After) |

### 2.9 Project Structure

```
pharmacy-integration-service/
├── app/
│   ├── api/controllers/         # FastAPI routers
│   ├── api/dto/                 # Pydantic request/response models
│   ├── api/mappers/             # Entity ↔ DTO converters
│   ├── domain/models/           # Pharmacy, Prescription, RefillRequest, value objects
│   ├── domain/events/           # Kafka event schemas
│   ├── services/                # PharmacyService, PrescriptionService, PriceComparisonService, Facade
│   ├── repositories/interfaces/ # Abstract repository contracts
│   ├── repositories/impl/       # Mongo + Postgres implementations
│   ├── integrations/            # NationalPharmacyAdapter, HospitalPharmacyAdapter, KafkaEventPublisher
│   ├── infrastructure/          # Encryption, Auth, Cache, Validation, Config, Security, Errors, Logging, Metrics
│   └── main.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── api/
├── migrations/                  # Alembic (PostgreSQL)
├── Dockerfile
├── k8s/                         # Deployment, Service, ConfigMap, HPA, PDB
├── openapi.yaml
└── pyproject.toml
```

---