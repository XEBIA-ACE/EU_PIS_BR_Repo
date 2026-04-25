# Spec — Pharmacy Integration Service (SRV-003)

> Feature slug: `pharmacy-integration`
> Related features: F-02 (Pharmacy Integration), F-09 (Cross-Device Sync), F-12 (End-to-End Encryption)

## 1. Purpose

Enable Swiss patients to discover pharmacies, transmit prescriptions securely, manage medication refills, compare medication prices, and synchronise pharmacy/prescription data across devices—all through a single, encrypted REST API that integrates with the National Pharmacy Network (SOAP) and Hospital Pharmacy Systems (FHIR).

## 2. User Stories

### US-1 Pharmacy Discovery

> **As a** patient,
> **I want** to find pharmacies near me filtered by type (national / hospital),
> **so that** I can choose where to fill my prescription.

**Acceptance criteria:**
- `GET /pharmacies?latitude=X&longitude=Y&radius=Z` returns pharmacies within Z km sorted by distance.
- `GET /pharmacies?type=hospital` filters to hospital pharmacies only.
- `GET /pharmacies/{pharmacyId}` returns full details: address (with canton), contact info, business hours, services, integration capabilities, current open status.
- Results are paginated; default page size = 20, max = 100.
- Pharmacy data is served from Redis cache (15-min TTL) when available.

### US-2 Prescription Transmission

> **As a** patient,
> **I want** to send my prescription to a chosen pharmacy,
> **so that** my medication is prepared before I arrive.

**Acceptance criteria:**
- `POST /prescriptions/{id}/transmit` with `{ pharmacyId, pickupMethod }` validates the prescription is active + not expired, verifies pharmacy supports `e-prescription` capability, encrypts data via AWS KMS, transmits via SOAP (national) or FHIR (hospital), publishes `PrescriptionTransmittedEvent` to Kafka, returns HTTP **202** with `transmissionId` and `status: pending`.
- If prescription is expired → 400 `PRESCRIPTION_EXPIRED`.
- If pharmacy not found → 404.
- `GET /prescriptions/{id}/status` returns latest `PrescriptionStatus` including `estimatedReadyTime` and `pickupCode` when available.

### US-3 Refill Management

> **As a** patient,
> **I want** to request a medication refill from my pharmacy,
> **so that** I can continue my treatment without a new prescription.

**Acceptance criteria:**
- `POST /refills` with `{ prescriptionId, medicationId, pharmacyId, pickupMethod }` validates `refillsUsed < refills`, encrypts, transmits, publishes `RefillRequestedEvent`, returns HTTP **201** with `RefillRequest`.
- If no refills remain → 400 `NO_REFILLS_REMAINING`.
- `POST /refills/{id}/cancel` cancels a `pending` refill. If already `completed` or `cancelled` → 400 `REFILL_CANNOT_BE_CANCELLED`.
- `GET /refills?status=pending&page=1&size=20` lists the user's refill requests.

### US-4 Price Comparison

> **As a** patient,
> **I want** to compare medication prices across pharmacies,
> **so that** I can find the most affordable option.

**Acceptance criteria:**
- `GET /medications/{medicationId}/prices?latitude=X&longitude=Y&radius=Z&limit=N` returns `MedicationPriceComparison` sorted by price (ascending), in CHF, with stock availability and distance.
- Cached pricing (Redis, 15-min TTL) used when available; on cache miss, both national and hospital adapters are queried concurrently.

### US-5 Cross-Device Synchronisation

> **As a** patient using multiple devices,
> **I want** my pharmacy favourites and prescription data to stay in sync,
> **so that** I always see up-to-date information.

**Acceptance criteria:**
- `GET /sync/pharmacy-data?lastSyncTimestamp=T` returns only favourites and recently-used pharmacies modified after T, encrypted with user's key.
- `GET /sync/prescription-data?lastSyncTimestamp=T` returns only prescriptions and refill requests modified after T, encrypted.
- Both endpoints include `lastSyncTimestamp` in the response for the next delta call.

### US-6 Operational Health

> **As a** platform operator,
> **I want** health and metrics endpoints,
> **so that** I can monitor service availability.

**Acceptance criteria:**
- `GET /health` (unauthenticated) returns per-component status: MongoDB, PostgreSQL, Redis, Kafka, National Pharmacy Network, Hospital Pharmacy Systems. Overall = `UP` if all critical healthy, `DEGRADED` if non-critical down, `DOWN` if critical down.
- `GET /metrics` (API-key auth) returns Prometheus-compatible metrics.

## 3. Constraints

| Constraint | Detail |
|------------|--------|
| Encryption | All prescription/patient data encrypted at rest and in transit. AWS KMS envelope encryption, 30-day rotation. |
| Auth | OAuth 2.0 with PKCE for external pharmacy systems; JWT Bearer for API consumers; mTLS for pharmacy network connections. |
| Compliance | GDPR, Swiss FADP, HL7 FHIR R4, IHE PHARM profiles. |
| Availability | 99.9% uptime target. RPO 5 min, RTO 15 min (per HLD). |
| Rate limits | 100 read / 10 write per user per minute. |
| Language | Multi-language support (de, fr, it, en) for pharmacy-facing data fields delegated to Localization Service. |

## 4. Out of Scope

- User authentication/registration → User Management Service.
- Medication metadata CRUD → Medication Management Service.
- Notification delivery → Notification Service (this service only publishes events).
- Insurance coverage → Health Insurance Integration Service.
- Emergency access → Emergency Access Service.
- Drug interaction checks → Interaction Checker Service.

---