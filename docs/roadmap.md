# Product Roadmap

This roadmap separates immediate MVP work from longer-term capabilities. Dates are intentionally omitted until implementation velocity and pilot access are known.

## Phase 1 — Repository and product baseline

**Goal:** establish a controlled technical and documentation baseline.

- Maintain project documentation in GitHub.
- Define core entities: campaign, department, asset, audit event, evidence.
- Define Excel import contract.
- Define asset verification states.
- Define role boundaries.
- Define pilot measurement plan.
- Keep secrets and real sensitive hospital data out of source control.

**Exit condition:** team can describe the same system consistently and implementation requirements are traceable.

## Phase 2 — MVP foundation

**Goal:** create the smallest system that can support a real ICU audit.

### Frontend
- Flutter project structure.
- Owner/admin login.
- Campaign dashboard.
- Department list.
- QR-based department entry.
- Auditor identification.
- Asset list and asset-detail workflow.
- Verification/discrepancy forms.
- Photo capture/upload.
- Progress indicators.

### Backend
- API foundation.
- Authentication/authorization.
- Campaign service.
- Excel import/validation.
- Department service.
- Asset service.
- Audit-event service.
- Evidence storage.
- Reporting/export.
- structured error logging.

### Data integrity
- duplicate checks;
- import validation summary;
- baseline preservation;
- append-only or traceable audit events;
- backup process.

**Exit condition:** test data can complete a full campaign workflow without silent data loss.

## Phase 3 — ICU pilot readiness

**Goal:** make the MVP safe enough for a real department audit.

- Map the approved real Excel schema.
- Import ICU assets.
- Confirm department naming/mapping.
- Generate and print ICU QR.
- Validate field workflow on representative devices.
- Test camera/photo flow.
- Test weak-connectivity behavior.
- Test backup and restore.
- Define support/escalation plan during pilot.
- Freeze pilot acceptance metrics before the pilot begins.

**Exit condition:** owner approves controlled live use in ICU.

## Phase 4 — ICU operational pilot

**Goal:** generate evidence, not marketing adjectives.

- Run the real inventory workflow.
- Capture time and completion metrics.
- Log workflow defects.
- Log technical failures.
- Record auditor feedback.
- Compare reconciled results with the existing process.
- Review moved/missing/conflicting asset handling.
- Record lessons learned.

**Exit condition:** pilot report identifies what worked, what failed, and whether the workflow should scale.

## Phase 5 — Pilot hardening

**Goal:** correct what the pilot exposes.

- Fix critical and high-priority defects.
- Simplify unnecessary steps.
- Improve import mapping.
- Improve search/filtering.
- Improve progress/reconciliation rules.
- Harden photo upload and retries.
- Add missing audit-trail details.
- Update security controls.
- Formalize data retention and backup policy.

**Exit condition:** no unresolved critical issue blocks broader rollout.

## Phase 6 — Intellectual-property and governance review

**Goal:** preserve ownership and prepare for controlled expansion.

- Freeze a documented post-pilot product baseline.
- Preserve dated architecture/workflow documents and commits.
- Document novel workflow/technical elements.
- Evaluate appropriate Saudi IP/innovation registration path.
- Clarify ownership of code, data, and deployment assets.
- Define contributor and external vendor terms before broader collaboration.

**Exit condition:** expansion does not casually surrender project ownership because somebody clicked an open-source license checkbox on a Friday afternoon.

## Phase 7 — Hospital-wide rollout

**Goal:** expand department by department without losing control.

Suggested sequence:

1. ICU validated production use.
2. One additional high-device-density department.
3. Several mixed-complexity departments.
4. Remaining clinical departments.
5. Whole-hospital reconciliation.

During expansion:
- monitor load/performance;
- track department completion;
- monitor support burden;
- validate cross-department movements;
- monitor duplicate identifiers;
- keep rollback/reopen procedures available.

**Exit condition:** complete hospital campaign can be closed and exported reliably.

## Phase 8 — Production maturity

Potential capabilities:

- robust offline queue/sync;
- role-based reviewer workflow;
- native mobile distribution;
- push notifications;
- configurable hospital/site structure;
- multi-hospital tenancy;
- advanced dashboards;
- scheduled backups and tested disaster recovery;
- SSO/enterprise identity integration;
- CMMS/ERP/EAM integration;
- API interoperability;
- asset-level barcode/QR support;
- NFC/RFID support where infrastructure exists.

## Phase 9 — Intelligence layer

AI should be added only where it reduces real audit effort or improves data quality.

Candidate capabilities:

- automated Excel column mapping;
- anomaly detection for suspicious asset records;
- likely-location suggestions for missing/moved devices;
- duplicate-record detection using multiple fields;
- image-assisted reading of device labels/serials;
- device-category recognition as a secondary aid;
- prioritization of unresolved discrepancies;
- forecasting departments/assets likely to generate reconciliation problems.

Any AI suggestion that changes inventory data should remain reviewable by a human.

## Phase 10 — Productization

If the hospital pilot demonstrates value, Biomed-AI could evolve from an internal audit tool into a configurable biomedical asset-audit platform.

Potential product direction:
- multi-facility deployment;
- configurable workflows;
- Arabic/English interface;
- deployment packages for Saudi healthcare environments;
- implementation and support model;
- analytics benchmarking across campaigns;
- integrations with common maintenance/asset-management platforms.

Productization should follow measured operational value, not precede it.
