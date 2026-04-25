# Proposal: Pharmacy Integration Service (SRV-003)

## 1. Purpose & Business Value

The **Pharmacy Integration Service** is a critical microservice within the Swiss Medication Management System that bridges patients with national pharmacy networks and hospital pharmacies across Switzerland. It enables secure prescription transmission, medication refill management, and price comparison, directly improving medication access and affordability.

### Business Objectives
- **Improve medication adherence** by streamlining the prescription-to-pharmacy workflow, reducing friction in filling and refilling prescriptions.
- **Enhance healthcare accessibility** by connecting patients to both national pharmacy networks and hospital pharmacy systems across all Swiss language regions.
- **Promote cost transparency** through medication price comparison across multiple pharmacy sources, enabling informed financial decisions.
- **Ensure patient safety** through end-to-end encryption of sensitive prescription and patient health data in compliance with GDPR and Swiss FADP.

### Related Features
| Feature ID | Feature Name |
|------------|-------------|
| F-02 | Pharmacy Integration (prescription transmission, refill management, price comparison) |
| F-09 | Cross-Device Synchronization (pharmacy and prescription data sync) |
| F-12 | End-to-End Encryption (securing all sensitive health data) |

---

## 2. Scope

### In-Scope
- Pharmacy discovery: search, nearby (geospatial), and hospital pharmacy lookup.
- Prescription management: creation, retrieval, transmission to pharmacies, and status tracking.
- Refill management: create, list, get, and cancel medication refill requests.
- Medication price comparison: compare prices across pharmacies with location-based filtering.
- Cross-device synchronization endpoints for pharmacy and prescription data with delta updates.
- End-to-end encryption of all prescription and patient data using AWS KMS envelope encryption with 30-day key rotation.
- Event publishing for prescription transmission, refill requests, and pharmacy updates via Apache Kafka.
- Health check and metrics endpoints for operational monitoring.
- Integration with external systems: National Pharmacy Network (SOAP API), Hospital Pharmacy Systems (FHIR API).

### Out-of-Scope
- User authentication and registration (handled by **User Management Service**).
- Medication metadata management (handled by **Medication Management Service**).
- Notification delivery (handled by **Notification Service**; this service only publishes events).
- Insurance coverage verification and claims (handled by **Health Insurance Integration Service**).
- Emergency access workflows (handled by **Emergency Access Service**).
- Drug interaction checking (handled by **Interaction Checker Service**).

---

## 3. Responsibilities

- **Pharmacy network integration** — connect to national pharmacy networks and hospital pharmacy systems using SOAP and FHIR protocols respectively.
- **Prescription transmission** — securely transmit prescriptions to specified pharmacies with status tracking.
- **Refill management** — handle medication refill request lifecycle (create, track, cancel).
- **Medication price comparison** — aggregate pricing from multiple pharmacy sources and present unified comparison.
- **Pharmacy location services** — support geospatial queries for nearby pharmacy discovery.
- **Prescription status tracking** — track and report prescription transmission status through its lifecycle.
- **Data synchronization** — provide sync endpoints for cross-device pharmacy and prescription data.
- **Event publishing** — emit domain events (PrescriptionTransmitted, RefillRequested, PharmacyUpdated) for downstream consumers.

---

## 4. Impacted / Depending Systems

| System | Direction | Protocol | Purpose |
|--------|-----------|----------|---------|
| National Pharmacy Network | Outbound | SOAP API | Prescription transmission, pricing, pharmacy verification |
| Hospital Pharmacy Systems | Outbound | FHIR API | Prescription transmission, formulary, medication availability |
| Medication Management Service | Inbound | HTTP/REST | Retrieve medication data |
| User Management Service | Inbound | OAuth 2.0 / HTTP | User authentication and authorization |
| Encryption Service / AWS KMS | Outbound | AWS SDK | Envelope encryption of sensitive data |
| Apache Kafka (Event Bus) | Outbound | Kafka Producer | Domain event publishing |
| MongoDB | Read/Write | MongoDB Driver | Pharmacy data storage (flexible schema) |
| PostgreSQL | Read/Write | JDBC/JPA | Prescription and pricing data storage (structured) |
| Redis | Read/Write | Redis Client | Caching with 15-minute TTL |

---

## 5. Acceptance Criteria

### AC-1: Pharmacy Discovery
- **Given** a user provides latitude, longitude, and radius, **When** `GET /pharmacies?latitude=...&longitude=...&radius=...` is called, **Then** the service SHALL return a paginated list of pharmacies within the specified radius, sorted by distance.
- **Given** a user requests hospital pharmacies, **When** `GET /pharmacies?type=hospital` is called, **Then** only hospital-type pharmacies SHALL be returned.
- **Given** a pharmacy ID, **When** `GET /pharmacies/{pharmacyId}` is called, **Then** the service SHALL return full pharmacy details including contact info, hours, services, and integration capabilities.

### AC-2: Prescription Transmission
- **Given** a valid prescription and target pharmacy, **When** `POST /prescriptions/{prescriptionId}/transmit` is called with a `PrescriptionTransmitRequest`, **Then** the service SHALL encrypt the prescription data, transmit to the appropriate pharmacy system (SOAP for national, FHIR for hospital), return HTTP 202 with a `transmissionId`, and publish a `PrescriptionTransmittedEvent` to Kafka.
- **Given** a transmitted prescription, **When** `GET /prescriptions/{prescriptionId}/status` is called, **Then** the service SHALL return the current transmission status including estimatedReadyTime and pickupCode when available.

### AC-3: Refill Management
- **Given** a valid prescription with remaining refills, **When** `POST /refills` is called with a `RefillRequestCreate`, **Then** the service SHALL create the refill request, transmit to the pharmacy, return HTTP 201 with the created refill, and publish a `RefillRequestedEvent` to Kafka.
- **Given** a pending refill request, **When** `POST /refills/{refillId}/cancel` is called, **Then** the service SHALL cancel the refill request and return updated status.

### AC-4: Price Comparison
- **Given** a medication ID and optional location, **When** `GET /medications/{medicationId}/prices` is called, **Then** the service SHALL return prices from multiple pharmacies sorted by price, including stock availability and distance when location is provided. Cached data (Redis, 15-min TTL) SHOULD be used when available.

### AC-5: Cross-Device Synchronization
- **Given** a last sync timestamp, **When** `GET /sync/pharmacy-data` or `GET /sync/prescription-data` is called, **Then** the service SHALL return only data modified after the given timestamp, encrypted with the user's encryption key.

### AC-6: Security & Encryption
- All prescription and patient data MUST be encrypted using envelope encryption with AWS KMS.
- Encryption keys MUST be rotated every 30 days.
- All API endpoints (except `/health`) MUST require OAuth 2.0 Bearer token authentication.
- External pharmacy system integrations MUST use OAuth 2.0 with PKCE and mutual TLS.

### AC-7: Operational Health
- **Given** the service is running, **When** `GET /health` is called, **Then** the service SHALL return component-level health status for MongoDB, PostgreSQL, Redis, Kafka, and external pharmacy connectivity.
- **Given** API key authentication, **When** `GET /metrics` is called, **Then** the service SHALL return request counts, error counts, average response times, and per-endpoint metrics.

---

## 6. Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| National Pharmacy Network downtime (SOAP) | Prescription transmission failures | Circuit breaker pattern with retry; graceful degradation with clear user messaging |
| Hospital Pharmacy System API changes (FHIR) | Integration breakage | Adapter pattern isolates external API changes; version negotiation |
| Data consistency across MongoDB + PostgreSQL | Stale or inconsistent pharmacy/prescription data | Event sourcing via Kafka; compensating transactions; data reconciliation |
| Encryption key rotation disruption | Temporary decryption failures | Key versioning; graceful key migration; monitoring of rotation events |
| High latency from external pharmacy price queries | Poor price comparison UX | Redis caching (15-min TTL); asynchronous price aggregation |

---