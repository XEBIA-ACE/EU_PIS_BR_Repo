# Design: Pharmacy Integration Service (SRV-003)

## 1. Technical Approach

The Pharmacy Integration Service follows a **layered architecture** with clear separation of concerns:

```
┌─────────────────────────────────────────────────┐
│                 API Layer                         │
│  PharmacyController · PrescriptionController     │
│  PriceComparisonController · HealthCheckController│
│  PharmacyIntegrationController                   │
├─────────────────────────────────────────────────┤
│                Business Layer                     │
│  PharmacyService · PrescriptionService           │
│  PriceComparisonService                          │
│  PharmacyIntegrationFacade                       │
├─────────────────────────────────────────────────┤
│              Data Access Layer                    │
│  PharmacyRepository (Mongo)                      │
│  PrescriptionRepository (PostgreSQL)             │
│  PriceRepository (PostgreSQL)                    │
│  InventoryRepository (Mongo)                     │
├─────────────────────────────────────────────────┤
│             Integration Layer                     │
│  NationalPharmacyAdapter (SOAP)                  │
│  HospitalPharmacyAdapter (FHIR)                  │
│  KafkaEventPublisher                             │
├─────────────────────────────────────────────────┤
│            Infrastructure Layer                   │
│  EncryptionService · AuthenticationComponent     │
│  ValidationComponent · CacheManager              │
│  ConfigurationManager · MetricsCollector         │
│  SecurityConfig · GlobalExceptionHandler         │
│  LoggingAspect                                   │
└─────────────────────────────────────────────────┘
```

## 2. Architecture Decisions

### ADR-1: Polyglot Persistence (MongoDB + PostgreSQL)
- **Decision:** Use MongoDB for pharmacy data (flexible schema, geospatial indexes) and PostgreSQL for prescriptions/pricing (structured, relational, transactional integrity).
- **Rationale:** Pharmacy data varies significantly in structure (different services, hours, integration capabilities). Prescription data requires ACID transactions and relational integrity. Each database type optimizes for its respective access patterns.
- **Consequences:** Requires managing two database technologies; data consistency ensured via Kafka event sourcing.

### ADR-2: Adapter Pattern for External Pharmacy Systems
- **Decision:** Implement separate adapters (`NationalPharmacyAdapter` using SOAP, `HospitalPharmacyAdapter` using FHIR) behind a common interface.
- **Rationale:** National pharmacy networks use legacy SOAP APIs while hospital systems use modern FHIR. The adapter pattern isolates protocol differences from business logic.
- **Consequences:** Adding a new pharmacy system type requires only a new adapter implementation.

### ADR-3: Envelope Encryption with AWS KMS
- **Decision:** Use envelope encryption where a data key encrypts the payload and AWS KMS encrypts the data key.
- **Rationale:** Minimizes calls to AWS KMS (only for key encrypt/decrypt, not data encrypt/decrypt), supports per-user keys, and enables efficient 30-day key rotation.
- **Consequences:** `EncryptionMetadata` must be stored alongside encrypted data; key versioning required during rotation.

### ADR-4: Circuit Breaker for External Integrations
- **Decision:** Apply circuit breaker pattern (implied in adapters) for all calls to National Pharmacy Network and Hospital Pharmacy Systems.
- **Rationale:** External pharmacy systems may be slow or unavailable. Circuit breakers prevent cascading failures and allow the service to degrade gracefully.
- **Consequences:** Some operations may return partial results or cached data when circuits are open.

### ADR-5: Event-Driven Communication via Kafka
- **Decision:** Publish domain events (PrescriptionTransmitted, RefillRequested, PharmacyUpdated) to Kafka rather than direct service calls.
- **Rationale:** Decouples the Pharmacy Integration Service from downstream consumers (Notification Service, Reporting Service). Enables at-least-once delivery with replay capability.
- **Consequences:** Eventual consistency for downstream consumers; DLQ needed for failed event processing.

### ADR-6: Redis Caching Strategy
- **Decision:** Cache pharmacy data and medication pricing in Redis with 15-minute TTL.
- **Rationale:** Pharmacy hours, locations, and pricing change infrequently. Caching reduces load on MongoDB, PostgreSQL, and external pharmacy APIs.
- **Consequences:** Users may see pricing data up to 15 minutes stale; cache invalidation on `PharmacyUpdatedEvent` can reduce staleness.

## 3. Data Flow

### Inbound Data Flow
```
Client App → API Gateway (Kong) → [JWT validation] → PharmacyIntegrationService API Layer
  → Business Layer (validation, encryption, business rules)
  → Data Access Layer (MongoDB/PostgreSQL) + Integration Layer (SOAP/FHIR)
  → Response (encrypted where applicable)
```

### Event Flow
```
Business Layer → KafkaEventPublisher → Kafka Topics
  → [Notification Service, Reporting Service, etc.]
```

### Encryption Flow
```
Plaintext Prescription → EncryptionService.encrypt()
  → AWS KMS: GenerateDataKey → (plaintext data key + encrypted data key)
  → AES-256-GCM encrypt payload with plaintext data key
  → Store: encrypted payload + EncryptionMetadata (encrypted data key, keyId, algorithm, version)
```

## 4. API Design Summary

| Method | Path | Auth | Purpose |
|--------|------|------|---------|
| GET | `/pharmacies` | Bearer | List/search pharmacies (location, name, type) |
| GET | `/pharmacies/{pharmacyId}` | Bearer | Get pharmacy details |
| GET | `/prescriptions` | Bearer | List user prescriptions |
| GET | `/prescriptions/{prescriptionId}` | Bearer | Get prescription details |
| POST | `/prescriptions/{prescriptionId}/transmit` | Bearer | Transmit prescription to pharmacy |
| GET | `/prescriptions/{prescriptionId}/status` | Bearer | Check transmission status |
| GET | `/refills` | Bearer | List refill requests |
| GET | `/refills/{refillId}` | Bearer | Get refill details |
| POST | `/refills` | Bearer | Create refill request |
| POST | `/refills/{refillId}/cancel` | Bearer | Cancel refill request |
| GET | `/medications/{medicationId}/prices` | Bearer | Compare medication prices |
| GET | `/sync/pharmacy-data` | Bearer | Sync pharmacy data (delta) |
| GET | `/sync/prescription-data` | Bearer | Sync prescription data (delta) |
| GET | `/health` | None | Health check |
| GET | `/metrics` | API Key | Service metrics |

## 5. File / Component Organization

```
pharmacy-integration-service/
├── app/
│   ├── api/                          # API Layer
│   │   ├── controllers/
│   │   │   ├── pharmacy_controller.py
│   │   │   ├── prescription_controller.py
│   │   │   ├── price_comparison_controller.py
│   │   │   ├── integration_controller.py
│   │   │   └── health_controller.py
│   │   ├── dto/
│   │   │   ├── pharmacy_dto.py
│   │   │   ├── prescription_dto.py
│   │   │   ├── price_dto.py
│   │   │   ├── refill_dto.py
│   │   │   ├── sync_dto.py
│   │   │   └── common_dto.py          # Pagination, Error, GeoLocation
│   │   └── mappers/
│   │       ├── pharmacy_mapper.py
│   │       ├── prescription_mapper.py
│   │       └── inventory_mapper.py
│   ├── domain/                        # Domain Layer
│   │   ├── models/
│   │   │   ├── pharmacy.py
│   │   │   ├── prescription.py
│   │   │   ├── medication_item.py
│   │   │   ├── pharmacy_inventory.py
│   │   │   ├── price_comparison.py
│   │   │   ├── refill_request.py
│   │   │   └── value_objects.py        # Address, GeoLocation, ContactInfo
│   │   └── events/
│   │       ├── prescription_transmitted_event.py
│   │       ├── refill_requested_event.py
│   │       └── pharmacy_updated_event.py
│   ├── services/                      # Business Layer
│   │   ├── pharmacy_service.py
│   │   ├── prescription_service.py
│   │   ├── price_comparison_service.py
│   │   └── pharmacy_integration_facade.py
│   ├── repositories/                  # Data Access Layer
│   │   ├── interfaces/
│   │   │   ├── pharmacy_repository.py
│   │   │   ├── prescription_repository.py
│   │   │   └── inventory_repository.py
│   │   └── implementations/
│   │       ├── mongo_pharmacy_repository.py
│   │       ├── postgres_prescription_repository.py
│   │       ├── mongo_inventory_repository.py
│   │       └── postgres_price_repository.py
│   ├── integrations/                  # Integration Layer
│   │   ├── national_pharmacy_adapter.py
│   │   ├── hospital_pharmacy_adapter.py
│   │   └── kafka_event_publisher.py
│   ├── infrastructure/                # Infrastructure Layer
│   │   ├── encryption_service.py
│   │   ├── authentication_component.py
│   │   ├── validation_component.py
│   │   ├── cache_manager.py
│   │   ├── config.py
│   │   ├── security_config.py
│   │   ├── exception_handler.py
│   │   ├── logging_aspect.py
│   │   └── metrics_collector.py
│   └── main.py                        # FastAPI application entry point
├── tests/
├── migrations/
├── Dockerfile
├── requirements.txt
└── openapi.yaml
```

## 6. Security Architecture

```
┌─────────────┐    TLS 1.3    ┌──────────────┐   JWT Validation   ┌──────────────────┐
│  API Client  │ ────────────→ │  Kong Gateway │ ──────────────────→ │ SecurityConfig   │
└─────────────┘               └──────────────┘                     │ (Auth + AuthZ)   │
                                                                    └────────┬─────────┘
                                                                             │
                                                              ┌──────────────┴──────────────┐
                                                              │   Business Layer             │
                                                              │   EncryptionService          │
                                                              │   (Envelope Encrypt/Decrypt) │
                                                              └──────────────┬──────────────┘
                                                                             │
                                   ┌──────────────────────────────────────────┤
                                   │                                          │
                           ┌───────┴───────┐                         ┌────────┴────────┐
                           │  AWS KMS       │                         │ External APIs    │
                           │  (Key Mgmt)    │                         │ OAuth2+PKCE+mTLS│
                           └───────────────┘                         └─────────────────┘
```

- **Transport:** TLS 1.3 for all traffic; mTLS for pharmacy system integrations.
- **Authentication:** JWT Bearer (15-min expiry) for API consumers; OAuth 2.0 + PKCE for external systems.
- **Authorization Scopes:** `pharmacy:read`, `pharmacy:write`, `prescription:read`, `prescription:write`, `refill:read`, `refill:write`, `sync:read`, `sync:write`.
- **Rate Limiting:** 100 req/min (read operations), 10 req/min (write operations) per user.
- **Data Protection:** AES-256-GCM envelope encryption for all prescription/patient data; 30-day automatic key rotation.

---