# System Architecture

**Status update: 21 October 2026.** The owner reports a running server version with completed fine-tuning, local-first inference and automatic OpenRouter fallback. The exact deployed implementation has not been inspected in this review. The domain structures below remain design guidance, not a code/schema certification. See [current status](project-status.md).

## Current inference and identity boundary

The existing Arabic technical dossier describes specialized YOLO, PaddleOCR and local Barcode/QR decoding; optional visual embeddings rank candidates. Inference runs locally on the project server first and automatically routes to OpenRouter when local infrastructure is slow, unavailable or unsuitable. Exact versions, thresholds and trigger traces require deployment evidence.

```mermaid
flowchart TD
  A["Mobile capture"] --> R["Inference router"]
  R --> L["Local processing"]
  R --> O["OpenRouter fallback"]
  L --> I["Excel identity and conflict checks"]
  O --> I
  E["Approved Excel baseline"] --> I
  I --> T["Technician confirmation"]
  T --> H["Inventory evidence and audit history"]
```

Automatic routing does not require technician approval; technician approval concerns the result. Preserve raw identifiers, leading zeroes and unresolved conflicts. Do not use appearance alone or fuzzy decisive identifiers to approve a physical unit. Confidence scores are not automatically calibrated probabilities.

Record the route, model/provider/version, fallback reason, request reference, latency and cost, and link these to matching and confirmation events. These are evidence requirements; no such traces were reviewed in this update. Local processing does not establish phone execution, offline operation, hospital hosting or Saudi data residency.

## 1. Architectural intent

Biomed-AI is designed as a mobile-first biomedical inventory audit platform. The architecture should support an annual campaign that starts from an existing approved Excel asset list, distributes work by department, records physical verification evidence, and produces a traceable reconciliation output.

The architecture below reflects confirmed project direction and intentionally separates confirmed choices from implementation decisions that are still open.

## 2. Confirmed architectural decisions

- **Frontend:** Flutter from the outset.
- **Primary workflow:** mobile-first field audit.
- **Campaign baseline:** annual Excel inventory file.
- **Inventory model:** verify an existing register, do not start from an empty database.
- **Deployment:** backend hosted on the project owner's server/VPS.
- **Validation target:** second-hospital external validation; the earlier ICU-first plan is historical and does not establish completion of an ICU trial.
- **Department access:** department QR codes.
- **Administrative control:** only the owner/admin can upload the Excel baseline and create/replace campaign data.
- **Field participation:** auditors join the active campaign and identify themselves before recording work.

## 3. Logical components

```text
+---------------------------+
| Owner / Admin             |
| - authenticate            |
| - create campaign         |
| - upload Excel            |
| - review progress         |
+-------------+-------------+
              |
              v
+---------------------------+
| Flutter Client            |
| - admin screens           |
| - department workflow     |
| - QR entry                |
| - asset verification      |
| - photo capture           |
| - discrepancy handling    |
+-------------+-------------+
              |
              | HTTPS API
              v
+---------------------------+
| Backend API               |
| - auth / authorization    |
| - campaign service        |
| - Excel import service    |
| - asset service           |
| - audit event service     |
| - report/export service   |
+------+------+-------------+
       |      |
       |      +----------------------+
       v                             v
+----------------------+   +----------------------+
| Relational datastore |   | Object/file storage  |
| campaigns            |   | evidence photos      |
| departments          |   | generated exports    |
| assets               |   +----------------------+
| audit events         |
| users/auditors       |
+----------------------+
```

The exact deployed backend language/framework, database engine and storage provider were **not verified in this review**. The September unfinalized-design account must not be interpreted as proof that the running system lacks these choices.

## 4. Core domain model

### Campaign
Represents one annual or special inventory audit cycle.

Suggested fields:
- campaign ID;
- title/year;
- status: draft, active, locked, completed, archived;
- source Excel file metadata;
- created by;
- created/activated/completed timestamps;
- import validation summary.

### Department
Represents a hospital department/unit included in the campaign.

Suggested fields:
- department ID;
- source name/code;
- Arabic/English display name where available;
- QR token or QR route reference;
- campaign progress counters;
- status: not started, in progress, completed, reopened.

### Asset
Represents a biomedical asset imported from the approved Excel baseline.

Suggested fields:
- internal asset ID;
- original Excel row/reference;
- hospital asset number;
- device category/type;
- manufacturer/model where available;
- serial number where available;
- baseline department/location;
- current verified department/location;
- baseline metadata preserved for audit comparison.

### Audit Event
Immutable or append-only record of a field action.

Suggested fields:
- event ID;
- campaign ID;
- asset ID;
- auditor identity;
- event type;
- old value/new value where applicable;
- department context;
- notes;
- evidence references;
- timestamp.

### Evidence
Photo or supporting item linked to an asset/event.

Suggested fields:
- evidence ID;
- asset/event ID;
- storage reference;
- file type;
- capture/upload time;
- uploader identity.

## 5. Suggested asset verification states

A useful MVP state model is:

- `pending` — imported but not yet audited;
- `verified` — found in expected department and accepted;
- `moved` — found, but current department/location differs from baseline;
- `condition_issue` — found, but condition requires attention;
- `missing` — not found after the defined search process;
- `duplicate_or_conflict` — identifier conflicts with another record/device;
- `needs_review` — unresolved discrepancy requiring supervisor review;
- `excluded` — intentionally removed from this campaign with documented reason.

Final terminology should match biomedical engineering and hospital inventory policy used by the deployment site.

## 6. Excel ingestion boundary

Excel import is a critical boundary and should be treated as a controlled data-ingestion process, not as a raw spreadsheet dump.

Recommended import stages:

1. Upload by authorized admin only.
2. Preserve original file metadata and a checksum/hash.
3. Read configured worksheet(s).
4. Normalize headers.
5. Validate required columns.
6. Normalize whitespace, identifiers, and department names.
7. Detect missing identifiers and duplicate asset numbers.
8. Produce an import preview and validation report.
9. Require explicit confirmation before campaign activation.
10. Preserve original row references for traceability.

The original source file should remain immutable after campaign activation. Corrections should be recorded as audit events or controlled amendments.

## 7. QR design

The MVP uses **department-level QR codes**, not an assumption that every asset already has a new QR label.

A department QR should identify a route/token for the active campaign and department. It should not embed sensitive asset data or credentials directly in the QR payload.

Recommended behavior:

- QR opens the relevant department audit view.
- User still identifies/authenticates as required.
- Expired/archived campaign QR links are rejected or shown read-only.
- Tokens should be opaque and revocable.

The current dossier describes Barcode/QR decoding from images. Department QR entry is a separate mechanism. Asset-level relabeling and NFC remain unverified extensions.

## 8. Authentication and roles

### Owner/Admin
- authenticate with protected credentials;
- upload/replace draft Excel source;
- create and activate campaigns;
- view all departments;
- reopen/lock sections;
- export results;
- manage configuration.

### Auditor/Technician
- enter or authenticate into an active campaign;
- identify themselves;
- audit assigned/accessible departments;
- record verification and discrepancies;
- attach evidence.

### Reviewer/Supervisor (future or optional MVP role)
- resolve exceptions;
- approve final department completion;
- review missing/moved assets.

**Credentials must never be committed to this repository.** Production secrets belong in environment variables or a managed secret store.

## 9. Offline and weak-connectivity consideration

Hospital environments can have inconsistent mobile connectivity. The Flutter architecture should therefore avoid making the UI unusable whenever a request is briefly delayed.

A later production-ready design should consider:

- local queued actions;
- retry with idempotency keys;
- visible sync status;
- conflict detection;
- controlled photo upload retries;
- prevention of silent data loss.

Full offline mode is useful but should not be claimed as implemented until it is actually built and tested.

## 10. Data integrity controls

Recommended controls:

- unique campaign-scoped asset identifiers;
- duplicate asset-number detection;
- append-only audit history for important changes;
- server-generated timestamps;
- idempotent write operations where practical;
- explicit department completion rules;
- no destructive overwrite of the original baseline;
- export versioning;
- backup and recovery procedures.

## 11. Deployment direction

Official project website · [biomed-ai.drhmalanazi.com](https://biomed-ai.drhmalanazi.com/)

Production deployment should use TLS/HTTPS, restricted administrative access, routine backups, server logging, and separated development/test/production configuration.

## 12. Architecture decisions still open

The following need reconciliation against deployment evidence. Some may already be implemented; their absence from this documentation is not proof they remain undecided:

- backend framework;
- database engine;
- object/photo storage solution;
- exact authentication mechanism for auditors;
- whether the first deployment is Flutter Web, native mobile, or both;
- full offline strategy;
- exact Excel schema mapping;
- image retention period;
- notification system;
- integration with hospital ERP/CMMS/asset-management systems;
- production hosting and disaster-recovery topology.

These decisions should be captured as Architecture Decision Records (ADRs) as the codebase matures.
