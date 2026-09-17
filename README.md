# Biomed-AI

**Biomedical Inventory Audit Automation**

Biomed-AI is a mobile-first system for automating and controlling the annual biomedical equipment inventory audit in hospitals.

The project is designed around a practical constraint: the hospital already has an Excel inventory and does **not** need to rediscover every device from an empty database. The annual Excel file is imported as the source of truth for a new audit campaign, and the system verifies what exists in the field, where it is now, and what condition it is in.

> Current status: **MVP / pilot preparation**. The first operational pilot is planned for the ICU before hospital-wide rollout.

## Problem

Biomedical equipment inventories are commonly maintained in spreadsheets, while devices move between departments during daily operations. During annual inventory, teams must reconcile the spreadsheet against physical reality, often over several weeks, with repeated manual checking, location uncertainty, missing devices, and fragmented evidence.

Biomed-AI is intended to reduce that friction by turning the inventory campaign into a controlled digital workflow.

## Core objectives

- Import the hospital's existing annual Excel inventory as the campaign baseline.
- Group and present assets by department.
- Generate department-level QR entry points for audit teams.
- Verify each registered asset in the field.
- Record current department/location and operational condition.
- Capture supporting photos when required.
- Identify moved, missing, duplicated, or otherwise discrepant assets.
- Maintain a traceable audit history by user, department, asset, and timestamp.
- Produce a clean post-audit reconciliation report.
- Scale from one ICU pilot to a full hospital inventory campaign.

## Operating model

1. The project owner/admin starts a new inventory campaign.
2. The owner/admin uploads the approved Excel inventory file.
3. The system validates and normalizes the imported asset data.
4. Assets are organized by department.
5. A QR code is generated for each department.
6. Audit staff enter the active campaign, identify themselves, and begin the assigned department.
7. Each asset is confirmed, relocated, flagged, or documented as appropriate.
8. The system records evidence and discrepancies.
9. Progress dashboards show completion by department and campaign.
10. Final reconciliation produces verified inventory data and exception lists.

## Design principles

- **Excel-first, not empty-database-first.** Existing hospital inventory remains the baseline at the start of each annual campaign.
- **Verification over discovery.** The system verifies registered assets rather than pretending the hospital has no existing asset register.
- **Mobile-first.** Flutter is the frontend foundation from the outset to support web/mobile workflows and rapid iOS/Android delivery later.
- **Human-in-the-loop.** Field staff confirm what physically exists; automation organizes, validates, tracks, and reports.
- **Auditability.** Every relevant action should be attributable and time-stamped.
- **Minimal friction.** The annual audit should become easier for technicians, not another bureaucratic ceremony with a prettier login screen.

## Expected MVP scope

- Owner/admin authentication.
- Admin-only Excel upload.
- Inventory campaign/session creation.
- Department list and progress status.
- Department QR generation.
- Auditor identification when joining a campaign.
- Asset verification workflow.
- Asset status and location correction.
- Photo evidence.
- Missing/moved/discrepancy handling.
- Campaign progress dashboard.
- Exportable reconciliation results.

## Initial deployment assumptions

| Item | Planning assumption |
|---|---:|
| Hospital size | 50–300 beds |
| Working design reference | ~200 beds |
| Existing biomedical inventory | ~1,000 registered devices |
| Departments | 10–15 |
| Maintenance/audit team | 10–12 technicians |
| Current annual audit duration | 30–60 days |

These are planning assumptions, not claimed pilot results.

## Pilot strategy

The first pilot is intentionally limited to the **ICU**. The purpose is to validate the workflow, data model, QR approach, evidence capture, and reconciliation logic before scaling to the entire hospital.

Success in the ICU pilot should be followed by workflow refinement, documentation of measured outcomes, intellectual-property review/registration as appropriate, production hardening, and hospital-wide rollout.

## Technology direction

| Layer | Direction |
|---|---|
| Frontend | Flutter, mobile-first |
| Backend | Hosted on the project owner's server/VPS |
| Data intake | Excel import |
| Identification | Department QR + asset verification workflow |
| Evidence | Structured status/location data + photos |
| Reporting | Campaign progress + reconciliation/export |
| Temporary deployment target | `biomed-ai.drhmalanazi.com` |

Backend framework, database engine, storage architecture, and production hosting topology remain implementation decisions and should not be treated as finalized until the MVP codebase is reviewed.

## Repository documentation

- [`docs/architecture.md`](docs/architecture.md) — proposed system architecture and data boundaries.
- [`docs/audit-workflow.md`](docs/audit-workflow.md) — end-to-end annual inventory workflow.
- [`docs/project-status.md`](docs/project-status.md) — current state, confirmed decisions, unknowns, risks, and measurable outcomes still required.
- [`docs/roadmap.md`](docs/roadmap.md) — phased roadmap from pilot to production.
- [`docs/limitations-and-risks.md`](docs/limitations-and-risks.md) — known weaknesses and operational risks.
- [`docs/future-vision.md`](docs/future-vision.md) — long-term product direction.
- [`docs/security-and-privacy.md`](docs/security-and-privacy.md) — security, credential, and data-handling principles.
- [`docs/ip-and-governance.md`](docs/ip-and-governance.md) — ownership, documentation, and IP strategy.

## Results policy

This repository distinguishes between **confirmed design decisions**, **planning assumptions**, and **measured pilot results**.

No performance percentage, time saving, accuracy figure, or financial impact should be presented as a result until it has been measured during a real pilot and documented with its method.

## Ownership and use

This is a private development repository. No open-source license is granted at this stage. Project materials should not be redistributed or reused outside authorized collaboration without the owner's approval.

---

**Project owner:** Hamed Alanazi  
**Repository:** `DrHMAlanazi/biomed-ai`
