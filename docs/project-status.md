# Project Status

**Last documentation baseline:** 17 September 2026

## Current stage

Biomed-AI is in **MVP / pilot preparation**. The product concept, operating model, core audit workflow, and frontend direction are defined. The first real operational validation is intended to be an ICU pilot before hospital-wide rollout.

## Confirmed project decisions

| Area | Confirmed decision |
|---|---|
| Product purpose | Automate annual biomedical equipment inventory verification and reconciliation |
| Starting dataset | Existing approved annual Excel inventory |
| Inventory philosophy | Verification of an existing asset register, not blind discovery from an empty database |
| Frontend | Flutter from the outset |
| Delivery approach | Mobile-first and ready for later iOS/Android release |
| Pilot | ICU first |
| QR strategy | Generate QR per department for campaign access/workflow |
| Excel control | Only owner/admin uploads the campaign Excel baseline |
| Participants | Audit staff join the active campaign and identify themselves before recording work |
| Hosting | Backend on project owner's server/VPS |
| Temporary target | `biomed-ai.drhmalanazi.com` |
| Scale reference | Medium hospital, working model around 200 beds and ~1,000 biomedical devices |
| Expansion | Pilot → refine → IP review/registration → production → full hospital |

## Operational assumptions

These values are design references from the project definition, not measured software results:

- hospital size range: 50–300 beds;
- working design model: ~200 beds;
- existing inventory: ~1,000 devices;
- departments: 10–15;
- maintenance/audit team: ~10–12 technicians;
- current annual audit cycle: approximately 30–60 days;
- devices may move between departments without immediate inventory-record updates.

## MVP capabilities intended

### Administration
- protected owner/admin login;
- create a campaign;
- upload the Excel baseline;
- validate import;
- activate/lock/complete campaign;
- monitor department progress;
- export reconciliation outputs.

### Field audit
- enter department by QR or campaign navigation;
- identify auditor;
- see expected device list;
- verify device;
- correct current location;
- record condition;
- flag moved/missing/conflicting assets;
- capture notes/photos where needed;
- maintain audit trail.

### Reporting
- department completion status;
- campaign completion status;
- moved devices;
- missing devices;
- condition issues;
- duplicates/conflicts;
- final reconciled export.

## Items deliberately not claimed as complete

Until code and deployment evidence exist in this repository, the following must **not** be represented as implemented merely because they are planned:

- production-grade backend;
- finalized database schema;
- offline-first synchronization;
- native iOS/Android builds;
- hospital ERP/CMMS integration;
- automated AI device recognition;
- production SSO;
- push notifications;
- analytics/forecasting;
- measured time savings;
- measured error reduction;
- measured financial benefit.

## Decisions still required

1. Final backend framework and API stack.
2. Database engine and migration strategy.
3. Photo/object storage method.
4. Exact authentication model for field auditors.
5. Excel schema mapping and required column rules.
6. Condition-status vocabulary.
7. Formal criteria for declaring an asset missing.
8. Department completion approval rules.
9. Pilot acceptance thresholds.
10. Backup, retention, and disaster-recovery policy.
11. Production hosting topology.
12. Whether/when to integrate with existing hospital enterprise systems.

## Pilot evidence register

The table below should be populated only with measured data.

| Metric | Baseline | Pilot result | Method / evidence | Status |
|---|---:|---:|---|---|
| ICU expected assets | TBD | TBD | Approved inventory import | Not measured |
| ICU verified assets | TBD | TBD | Campaign audit | Not measured |
| Moved devices detected | TBD | TBD | Audit events | Not measured |
| Missing devices | TBD | TBD | Final exception review | Not measured |
| Average time per asset | TBD | TBD | Timestamp analysis | Not measured |
| Total ICU audit time | TBD | TBD | Campaign timestamps | Not measured |
| Import errors | TBD | TBD | Import validation report | Not measured |
| Manual corrections | TBD | TBD | Reconciliation log | Not measured |
| App failures | TBD | TBD | Error log | Not measured |

## Current definition of done for the pilot-ready MVP

The MVP is pilot-ready when:

- approved Excel data can be imported safely;
- import problems are visible before activation;
- ICU devices are grouped correctly;
- ICU QR opens the correct campaign/department;
- auditors can identify themselves;
- each asset can receive a resolved audit status;
- moved devices preserve baseline and verified locations;
- evidence can be captured without data loss;
- every material action has user/time traceability;
- department progress is accurate;
- results can be exported for reconciliation;
- backup/recovery for the pilot dataset has been tested;
- no critical known defect can silently corrupt audit data.

## Documentation rule

Whenever implementation changes a confirmed assumption or workflow, update the relevant document in the same change/commit. Documentation should describe the product that exists, not the product everyone vaguely remembers from three meetings ago.
