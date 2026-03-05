# Oil & Gas Asset Tracking System

> **Note:** This repository contains no application code. It is an architecture reference document describing the system design, technical decisions, and infrastructure of a production SaaS platform I built as Lead Full-Stack Engineer.

---

**Frontend**

![Angular](https://img.shields.io/badge/Angular-15.1-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Angular Material](https://img.shields.io/badge/Angular_Material-15.1-757575?style=for-the-badge&logo=material-design&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-3.x-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![RxJS](https://img.shields.io/badge/RxJS-7.8-B7178C?style=for-the-badge&logo=reactivex&logoColor=white)

**Backend**

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Tornado](https://img.shields.io/badge/Tornado-Async_Web_Framework-FF6F00?style=for-the-badge)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-ORM-D71F00?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![AWS S3](https://img.shields.io/badge/AWS_S3-File_Storage-FF9900?style=for-the-badge&logo=amazons3&logoColor=white)

---

## Business Problem

Decommissioning offshore oil and gas infrastructure generates hundreds of RFID-tagged assets — subsea structures, flexible pipes, rigid pipes, containers, and hazardous waste — that must be tracked across an intricate multi-stage lifecycle: from offshore fields through transport vessels, quayside reception, cleaning, decontamination, and final disposal.

Managing this entirely on spreadsheets leads to traceability gaps, compliance risk, and missed audit trails. This platform replaces that with a full-stack, role-gated web application that tracks every asset from the moment it leaves an offshore field (Griffin, Enfield, Stybarrow, Echo Yodel) to the moment it is confirmed disposed — with signed manifests, automated Excel/PDF reports, WebSocket real-time updates, and searchable audit logs at every step.

---

## Tech Stack

### Frontend

| Layer | Technology |
|---|---|
| Framework | Angular 15.1 |
| UI Library | Angular Material 15 + Fuse Admin Theme |
| Styling | TailwindCSS 3 |
| Reactive State | RxJS 7.8 — BehaviorSubject service pattern |
| Charts | ApexCharts via ng-apexcharts |
| Auth (client) | Phone/OTP login with custom country-code picker |
| Data Export | PapaParse (CSV), xlsx |
| Rich Text | Quill editor (ngx-quill) |
| i18n | Transloco |
| HTTP | Angular HttpClient with REST proxy |

### Backend

| Layer | Technology |
|---|---|
| Runtime | Python 3 |
| Web Framework | Tornado (async, non-blocking HTTP + WebSocket) |
| ORM | SQLAlchemy (async via aiomysql) |
| Database | MySQL 8 (InnoDB, UTF-8) |
| Auth | JWT (HS256) + MD5 password hashing + pyotp (TOTP) |
| PDF Generation | ReportLab, svglib, pdfrw, PyPDF2 |
| Excel Reports | openpyxl + pandas |
| File Storage | Local filesystem + AWS S3 (boto3) |
| Email | SMTP background email sender |
| WebSocket | Tornado WebSocket broker |
| Deployment | Three-server architecture (Admin API, WebSocket, Service) |

---

## Architecture Overview

The backend runs as three independent Tornado processes:

```
┌──────────────────────────────────────────────────────────────┐
│                     Angular SPA (Frontend)                   │
└──────────────┬───────────────────────────┬───────────────────┘
               │ REST API                  │ WebSocket
               ▼                           ▼
┌──────────────────────┐     ┌─────────────────────────┐
│  unit_admin_server   │     │   unit_ws_server         │
│  (Tornado REST API)  │     │   (WebSocket Broker)     │
│  /api/*  handlers    │     │   /broker  SocketHandler │
└──────────┬───────────┘     └─────────────────────────┘
           │
           ▼
┌──────────────────────┐
│  unit_service        │
│  (Background Tasks)  │
└──────────────────────┘
           │
           ▼
      MySQL Database (SQLAlchemy ORM)
      AWS S3 (file/document storage)
```

Every request goes through `BaseHandler`, which handles JWT decode, DB session lifecycle (commit on success, rollback on error), and structured JSON error responses.

---

## Backend: API Design

All handlers inherit from `BaseHandler(tornado.web.RequestHandler)` and override `get_api`, `post_api`, `patch_api`, `delete_api`. The `prepare()` hook decodes the JWT from the `Authorization: Bearer` header and opens a SQLAlchemy session.

The `GDBHelper` class wraps the async session with typed query helpers:

```python
await gdb.one_or_none(query)   # Returns single record or None
await gdb.all(query)           # Returns list of records
await gdb.count(Model, query)  # Returns scalar count
await gdb.get(Model, pk)       # Fetch by primary key
await gdb.add(instance)        # Stage a new row
```

### REST API Endpoints

| Endpoint | Handler | Purpose |
|---|---|---|
| `/api/auth/*` | `AuthHandler` | Sign in, sign up, forgot/reset password, JWT token refresh |
| `/api/users/*` | `UserApiHandler` | User CRUD |
| `/api/roles/*` | `RoleApiHandler` | Role + permission management |
| `/api/products/*` | `ProductApiHandler` | Product (TFMC ID) registry |
| `/api/assets/*` | `AssetApiHandler` | RFID asset tracking |
| `/api/voyages/*` | `VoyageApiHandler` | Voyage creation, manifests, file uploads |
| `/api/operating_locations/*` | `OperatingLocationApiHandler` | Yards, quaysides, fields |
| `/api/container_types/*` | `ContainerTypeApiHandler` | Container classifications |
| `/api/vessels/*` | `VesselApiHandler` | Transport vessel registry |
| `/api/clearance/*` | `ClearanceDataApiHandler` | Clearance certificate data |
| `/api/asset_logs/*` | `AssetLogApiHandler` | Movement audit log + CSV export |
| `/api/reporting/*` | `ReportingApiHandler` | Excel report generation |
| `/api/batch_process/*` | `BatchProcessHandler` | Multi-asset stage transitions |
| `/api/single_process/*` | `SingleProcessApiHandler` | Single-asset stage transitions |
| `/api/batch_clearance/*` | `BatchClearanceApiHandler` | Batch clearance certificates |
| `/api/direct_disposal/*` | `DirectDisposalApiHandler` | Direct disposal pathway |
| `/api/batch_reverse/*` | `BatchReverseProcessHandler` | Reverse batch transitions |
| `/api/single_reverse/*` | `SingleReverseProcessHandler` | Reverse single transitions |
| `/api/instrument/*` | `InstrumentApiHandler` | Calibration instrument tracking |
| `/api/webhook/*` | `WebhookApiHandler` | External RFID reader webhooks |
| `/api/sync/*` | `SyncApiHandler` | Mobile app data sync |
| `/files/*` | `SecureFileHandler` | Auth-gated static file serving |

---

## Backend: Key Technical Highlights

### Async Tornado with SQLAlchemy

The entire backend is non-blocking. Tornado's `IOLoop` runs all handlers as coroutines (`async def`), and `aiomysql` provides non-blocking MySQL queries. Connection pooling is configured at `pool_size=50` with hourly recycle (`pool_recycle=3600`).

### State Machine for Asset Transitions

`BatchProcessHandler` enforces valid stage transitions via a `PRE_STAGES_LIST` dictionary — each target status maps to the set of statuses from which the transition is permitted. Attempting a transition from an invalid state raises `GeneralException` before any DB write occurs:

```python
PRE_STAGES_LIST = {
    AssetStatus.IN_CLEARANCE: [
        AssetStatus.TAGGED,
        AssetStatus.MOVED_TO_YARD_STORAGE,
        AssetStatus.ARRIVED_AT_YARD,
    ],
    AssetStatus.DISPOSED: [
        AssetStatus.IN_DISPOSAL,
        AssetStatus.ARRIVED_AT_DISPOSAL_YARD,
    ],
    ...
}
```

This prevents data corruption from out-of-order or concurrent status updates.

### Excel Report Generation with openpyxl

Reports are generated by loading pre-styled `.xlsx` templates, appending data rows, applying borders/alignment via openpyxl's `NamedStyle` + `Alignment` + `Border`, converting epoch date columns to `datetime` objects formatted as `DD-MMM-YYYY`, and saving to `uploads/reporting/`. The frontend receives a file URL and opens it in a new tab — no binary is transferred through the API.

The decontamination report populates 33 columns (A–AG) including pre-screening and post-screening hazardous gas readings (Benzene, VOC, H2S, LEL, Surface Contamination, etc.).

### Crane Weight Auto-Calculation

For Bundles, Batches, Flexibles, and Rigid Pipes, crane weight is computed server-side using the product's `air_weight` field:

```python
# Bundle / Batch
crane_weight = round(((no_of_joints * air_weight * 11.5) / 1000), 2)
# Flexible / Rigid Pipe
crane_weight = round(((air_weight * 11.5) / 1000), 2)
```

### JWT Authentication with Session Store

On login, the server creates a `UserSession` row, encodes its ID in a HS256 JWT with a 24-hour expiry, and returns the token. On each request, `BaseHandler.decode_session()` decodes and validates the JWT. The session store allows server-side invalidation without token blacklisting.

The login response also pre-computes dashboard badge counts:
- Pending voyage manifests
- Assets pending clearance
- Assets disposed 30+ days ago (pending archival)
- Overdue calibration instruments
- Pending batch clearances

### Webhook Integration for RFID Readers

`WebhookApiHandler` on `/api/webhook/*` accepts pushes from physical RFID scanning hardware, enabling automated asset status updates when scanners read tags at field or yard locations.

### WebSocket Real-Time Broker

`unit_ws_server.py` runs a dedicated Tornado WebSocket server (`SocketHandler` on `/broker`). Clients connect to receive live push notifications — e.g., when an RFID scan triggers a status change, the WebSocket broadcasts the update so the Angular frontend reflects it without a page refresh.

### Secure File Serving

`SecureFileHandler` wraps Tornado's static file handler and requires a valid JWT session before serving any file under `/files/*`. Voyage documents and asset images are stored in `uploads/` and returned only to authenticated users.

---

## Frontend Module Breakdown

### 1. Authentication

A full auth flow built without a third-party auth UI library.

- **Sign In** — phone number + password with an inline searchable country-code picker (keyboard-navigable, scroll-synced list)
- **OTP Verification** — secondary OTP step post login
- **Sign Up / Forgot Password / Reset Password** — complete self-service flows
- **Email Verification** — token-based email confirmation on new accounts
- **Unlock Session** — re-authenticate without a full sign out

The country picker is custom-built: filters by name, dial code, and prefix, responds to keyboard arrows, auto-scrolls the list, and locks body scroll when open.

---

### 2. Asset Management

The core module. Assets are physical items tagged with RFID identifiers and classified into one of the following types:

| Asset Type | Description |
|---|---|
| Container | RFID-tagged shipping containers |
| Subsea Structure | Manifolds, trees, and similar structures |
| Ancillary Equipment | Support hardware |
| Flexibles | Flexible risers and jumpers |
| Rigid Pipe | Steel pipework |
| Bundle | Grouped flexible/rigid assemblies |
| Batch | Grouped smaller items |
| HazMat Waste | Hazardous material waste streams |

**Key screens:**

- **Asset Table** — paginated list with multi-filter (container type, location, user, product type, status, asset type) and live search
- **Asset Detail** — RFID, product, operating location, asset type, status, plus two embedded tables: contained items and a full movement log (from location → to location, previous status → current status)
- **Active Assets** — filtered view of in-progress assets
- **Assets to Archive** — queue of assets pending archival confirmation
- **Archived Assets** — completed records with CSV export (PapaParse) containing RFID, TFMC ID, disposal location, archived-by user, and dates

---

### 3. Product Registry

"Products" are the catalogued line items (e.g. a specific length of flexible riser identified by a TFMC ID) that get assigned to assets.

**Form fields include:**

- TFMC ID, Product Name, Product Number
- Product Type (Subsea Structure, Ancillary Equipment, Flexibles, Rigid Pipe)
- Operating Location + Line End 1 / Line End 2
- Fluid Contact Status (`Not Contaminated` / `Potentially Contaminated`)
- Air Weight (unit switches between MT and kg/m based on product type)
- Dimensions, ID Inch, Length, Quantity
- Status (Pending / In Progress / Completed)

---

### 4. Voyage & Manifest Management

- Create and manage voyages with vessel, from/to locations, destination well
- Upload supporting documents per voyage
- Generate manifests — server builds and returns a signed PDF URL
- Manifest revision system with full revision count, last-revision lookup, and signature upload
- Embedded table of voyage assets with weight update capability

---

### 5. Asset Lifecycle Tracking (Statuses & Roles)

The platform enforces a strict ordered workflow. Every role permission maps to a lifecycle stage:

| Stage | Role Permission |
|---|---|
| Create Process | `create_process` |
| Load Container | `load_container` |
| Quayside Arrival | `quayside_arrival` |
| Asset Receipt & Offload | `asset_receipt` |
| Individual Asset Form | `individual_asset_form` |
| Cleaning | `cleaning` |
| Clearance Form | `clearance_form` |
| Waste Package | `waste_package` |
| Disposal & Transport | `disposal_and_transport_form` |
| Waste Transform | `waste_transform` |
| Disposed | `disposed` |

Asset statuses mirror this pipeline:

`Packed / Ready To Load` → `Loaded / To Be Shipped` → `Shipped / In Transit` → `Arrived at Quayside` → `Arrived at Yard` → `Asset Receipt And Offloaded` → `Container Released` → `Unbundled` → `Tagged` → `In Cleaning` → `In Clearance` → `Ready For Disposal` → `In Disposal` → `Arrived at Disposal Yard` → `Disposed`

---

### 6. Reporting

Server-generated Excel reports with pre-styled templates:

- **Decontamination / Cleaning Report** — 33-column report including pre/post hazardous gas screening readings (Benzene, VOC, H2S, LEL, Surface Contamination), clearance certificates, and disposal dates
- **Deconstruction Report** — asset disposal summary with clearance reference numbers and disposal pathway (direct vs. through decontam yard)

Filterable by TFMC ID, date range, asset type, and starting field. Permission-gated on the server (`generate_activity_reports`).

---

### 7. Shared Frontend Infrastructure

#### Reusable Table Component (`TableViewMat`)

```typescript
tableConfig: TableConfig = {
    selection: 'none' | 'single' | 'multi',
    columns: [{ name, title, type, sort }],
    rowActions: [{ tooltip, action, icon }],
    data: Observable<any>,
    actions: BehaviorSubject<TableAction>,
    events: BehaviorSubject<TableEvent>,
    per_page: 30
}
```

Event types: `loadData`, `rowSelection`, `rowClick`, `rowAction`. Fully decoupled — parent components only react to events and emit actions.

#### SelectPicker Component

Reusable async dropdown that fetches options from any API endpoint on demand, with configurable display keys and value key.

#### Service Pattern

Every module has a service with `BehaviorSubject` state stores. All methods return `Observable<any>` and use `tap()` to push responses into subjects. Route resolvers use `forkJoin` to pre-fetch data before route activation.

---

### 8. Reference Data, Users, and Roles

- **Reference Tables**: Container Types, Drum Types, Waste Types, Product Types, Operating Locations, Locations, Vessels, Categories, Asset Types — each with table + CRUD form
- **Users**: Full CRUD, with designation, licence number, and per-user boolean permissions
- **Roles**: 11-permission role templates that gate each workflow stage
- **User Permissions**: Additional per-user flags — `generate_manifest`, `generate_clearance`, `generate_activity_reports`, `disposal_processing`, `decontam_processing`, `direct_disposal`, `clearance_certificate_signatory`

---

## Application Workflow (End-to-End)

```
Offshore Field (Griffin / Enfield / Stybarrow / Echo Yodel)
        |
        v
  Asset Registered (RFID + Product linked)
        |
        v
  Packed & Loaded into Container --> Voyage Created & Manifest Signed
        |
        v
  Shipped --> Arrived at Quayside --> Offloaded at Yard
        |
        v
  RFID Screening (Benzene, VOC, H2S, LEL readings captured)
        |
        v
  Cleaning / Decontamination --> Post-Screening --> Clearance Certificate Issued
        |
        v
  Waste Packaging --> Disposal & Transport --> Disposed
        |
        v
  Asset Archived (CSV exportable, full movement log retained)
```

---

## Results & Outcomes

- Replaced manual spreadsheet tracking for a multi-field offshore decommissioning program with a structured, auditable full-stack platform
- Full end-to-end traceability: every status change, location move, and user action captured in the `AssetTrackLog` table with timestamps
- State machine on the backend prevents illegal stage transitions — data integrity is enforced at the API level, not just the UI
- Manifest revision system ensures legal/compliance documents are versioned, signed, and stored
- Auto-calculated crane weights for Bundles, Batches, Flexibles, and Rigid Pipes eliminate manual computation errors
- Server-generated Excel reports with pre-styled templates require zero client-side processing
- WebSocket broker enables real-time status updates when RFID scanners push data via webhooks
- Role-based access control across 11 workflow stages, plus 7 additional per-user permission flags
- Reusable `TableViewMat` and `SelectPicker` components standardized CRUD across 20+ modules

---

## Contact

**Usama Ali** — Full Stack Developer

| | |
|---|---|
| GitHub | [github.com/usamaali012](https://github.com/usamaali012) |
| LinkedIn | [linkedin.com/in/usamaali012](https://linkedin.com/in/usamaali012) |
| Email | [usamaali012@gmail.com](mailto:usamaali012@gmail.com) |
