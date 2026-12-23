# System architecture

**Deployment review · 24 December 2026**  
[Release evidence and limits](project-status.md) · [Field workflow](audit-workflow.md)

## Label reading and identity review

The deployed label reader starts with Tesseract on the application server. The server also supports a separate local inference service, but the inspected configuration selected the built-in reader. The October dossier describes a different model pipeline. See the [historical evidence review](intilaqa-evidence-review.md).

The server can automatically request a second reading through OpenRouter when **any** of these conditions holds.

- No serial number is available, including when the local reading fails.
- The reader does not detect a label.
- Local OCR confidence is below **0.90**.

The threshold controls routing. Local confidence is derived from recognized word scores. A score of 0.90 does not mean that the equipment match has a 90% probability of being correct.

```mermaid
flowchart TD
  A["Label photo"] --> B["Tesseract OCR"]
  B --> C{"Serial present, label detected and confidence at least 0.90?"}
  C -->|Yes| D["Proposed identifier"]
  C -->|No| E["Request OpenRouter reading when available"]
  E -->|Reading available| D
  E -->|No usable reading| F["Review local result, retry or enter manually"]
  F --> D
  D --> G["Compare with the approved register"]
  G --> H{"Matching records"}
  H -->|One| I["Technician checks unit, location and condition"]
  H -->|More than one| J["Request a unique identifier or supervisor review"]
  H -->|None| K["Review as unregistered"]
```

A usable remote reading can replace the local suggestion. If the remote attempt fails, the application can retain an available local result. If neither reader produces a result, the technician can retry or enter an identifier manually. Each path still requires an authorized human decision.

For evaluation, record the processing route, fallback reason, release and model identification, latency and cost separately from the operator's final decision. The deployment review did not inspect individual requests or establish provider performance. See [privacy considerations](security-and-privacy.md).

## 1. Architectural intent

A hospital imports an approved Excel register, assigns the field audit by department and reconciles physical observations with the baseline. The sections below distinguish the reviewed software from recommended controls and future design work.

## 2. Deployed application

- **Client** — React web interface with an Excel import and export workflow.
- **Server** — Node.js and Express with PostgreSQL.
- **Scope** — facility, campaign, department and operator assignment.
- **Field entry** — sign in, choose assigned work and scan the department QR code.
- **Review** — read the label, check the proposed identifier and record the technician's decision.
- **Reporting** — track departmental progress and distinguish the registered location from the observed location.

## 3. Logical components

```mermaid
flowchart TD
  A["Campaign administrator"] --> C["React web client"]
  B["Field technician"] --> C
  C --> D["Express API"]
  D --> E["PostgreSQL"]
  D --> F["Label reading"]
  D --> G["Evidence handling"]
  E --> H["Campaign and department reports"]
```

The domain model below is a design reference. Storage policies, authorization controls and complete offline operation require separate verification.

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
- `relocated` — found in a different department from the baseline;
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

- An authenticated operator selects an assigned task before scanning the department QR.
- The application verifies the assignment before opening the audit view.
- Expired/archived campaign QR links are rejected or shown read-only.
- Tokens should be opaque and revocable.

The department QR code opens an assigned audit context. It does not establish equipment identity. General barcode recognition on equipment labels and NFC-based workflows were outside the verified scope.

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
- sign in and choose assigned work;
- scan the assigned department QR;
- audit assigned/accessible departments;
- record verification and discrepancies;
- attach evidence.

### Reviewer/Supervisor (future or optional MVP role)
- resolve exceptions;
- approve final department completion;
- review missing/moved assets.

**Credentials must never be committed to this repository.** Production secrets belong in environment variables or a managed secret store.

## 9. Offline and weak-connectivity consideration

Hospital environments can have inconsistent mobile connectivity. The web client includes pending-photo and retry logic. Test recovery on the actual browsers and devices used in the audit.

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

## 12. Items for further verification

The following items require separate operational evidence.

- object/photo storage solution;
- exact authentication mechanism for auditors;
- supported web browsers and availability of any separate native clients;
- full offline strategy;
- exact Excel schema mapping;
- image retention period;
- notification system;
- integration with hospital ERP/CMMS/asset-management systems;
- production hosting and disaster-recovery topology.

These decisions should be captured as Architecture Decision Records (ADRs) as the codebase matures.
