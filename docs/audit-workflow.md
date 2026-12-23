# Annual Biomedical Inventory Audit Workflow

**Reviewed 24 December 2026.** The opening steps describe the running release. The campaign phases below define the intended audit process. See the [deployment review](project-status.md) for its limits.

## Image-assisted identity and human confirmation

Sign in, select the assigned work and scan the department QR code. Capture the equipment label or enter the identifier manually. For a photo, local Tesseract OCR proposes a reading. The server can request a second reading through OpenRouter under the [routing rules](architecture.md). A reading is a suggestion for review.

The lookup compares the entered value with the serial number, equipment ID and company number in the campaign register. It uppercases Latin letters and ignores punctuation and spacing. If several records match, use a unique identifier or request administrator review. Confirm the physical unit, location and condition before saving.

Preserve raw identifiers and leading zeroes. Device/model recognition and visual candidate ranking do not identify the physical unit. Duplicate, conflicting or unreadable identifiers require review; fuzzy matching alone cannot approve a decisive identifier.

Keep the system decision before technician intervention separate from the final technician-confirmed identity, location and condition. Link suggestion, evidence, user, timestamp, correction/reason and export. No attributed confirmation logs were reviewed here; documented workflow is not proof of observed confirmation. Automatic fallback is separate from technician approval.

## Purpose

This document defines the intended operational workflow for a Biomed-AI inventory campaign. The central rule is simple: **the approved annual Excel inventory is the starting baseline, and the field audit verifies reality against that baseline.**

## Phase 0 — Prepare the campaign

**Owner/Admin responsibilities**

1. Confirm the official Excel inventory file for the audit cycle.
2. Create a new campaign in draft state.
3. Upload the Excel file.
4. Run import validation.
5. Review missing identifiers, duplicate asset numbers, unknown departments, and malformed rows.
6. Confirm the import only after the validation summary is acceptable.
7. Activate the campaign.

### Import validation should surface

- total imported rows;
- total accepted assets;
- rejected rows;
- duplicate identifiers;
- missing asset numbers;
- missing/unknown departments;
- records requiring manual review.

The project should preserve the original import reference for traceability.

## Phase 1 — Generate department workspaces

After activation:

1. The system groups imported assets by department.
2. Each department receives a campaign workspace.
3. The system calculates the initial expected asset count.
4. A department QR code is generated.
5. QR codes can be printed and placed/used by the audit team.

### Department status

Recommended states:

- Not started
- In progress
- Completed
- Reopened

Progress should be calculated from the imported baseline plus explicitly documented exceptions.

## Phase 2 — Auditor enters a department

1. The auditor signs in and selects an assigned task.
2. The auditor scans the QR code for that department. The application checks the assignment and campaign before opening the session.
3. Review the expected asset list and progress counters.
4. Begin physical verification.

Link each material action to the auditor and session so reviewers can trace later corrections.

## Phase 3 — Verify each asset

For each baseline asset, the auditor should determine:

### A. Found in expected location

Record:
- status = verified;
- current department/location;
- condition;
- optional notes/evidence;
- auditor and timestamp.

### B. Found in another department/location

Record:
- status = relocated (found outside the registered department);
- baseline location;
- verified current location;
- optional transfer/context note;
- evidence where required;
- auditor and timestamp.

Preserve the baseline location and the new observation together so the movement remains traceable.

### C. Found with a condition/problem

Record:
- asset found;
- condition status;
- issue category;
- note;
- photo when relevant;
- reviewer action if required.

### D. Not found

Do **not** immediately convert absence during one pass into an irreversible final missing status.

Recommended workflow:

1. Mark as not found / pending search.
2. Search likely transfer areas and related departments.
3. Check whether another auditor has already found the same identifier elsewhere.
4. Escalate unresolved record for review.
5. Only then finalize as missing according to local policy.

### E. Identifier conflict or duplicate

Record:
- scanned/entered identifier;
- conflicting baseline records;
- photo/serial number if useful;
- status = duplicate_or_conflict;
- route to reviewer.

## Phase 4 — Handle devices discovered in a different department

A key problem the project must solve is biomedical device movement between departments without immediate spreadsheet updates.

When a registered device is found outside its baseline department:

1. Match it to the baseline record using the strongest available identifier.
2. Preserve the original department.
3. Store the verified current department.
4. Create an audit event describing the change.
5. Update campaign progress so the asset is not counted as both missing and found.
6. Flag it for reconciliation if the transfer needs formal administrative correction.

## Phase 5 — Evidence capture

Photos are supporting evidence, not a substitute for structured data.

Evidence may be useful for:

- serial/asset label confirmation;
- device condition;
- duplicate/conflicting identifiers;
- unusual location;
- unresolved discrepancy.

The MVP should avoid forcing unnecessary photographs for every routine verification unless the pilot demonstrates that the benefit justifies the storage/time cost.

## Phase 6 — Department completion

A department should only be eligible for completion when:

- all baseline assets have a resolved campaign status;
- unresolved conflicts are explicitly identified;
- missing assets have passed the defined search/review step;
- moved assets have a verified current location where possible;
- required evidence is present;
- the department completion action is attributable to a user.

Recommended completion summary:

- baseline total;
- verified in expected location;
- moved;
- condition issues;
- missing;
- conflicts/duplicates;
- needs review;
- completion percentage.

## Phase 7 — Campaign review

After departments are completed:

1. Review all exceptions centrally.
2. Resolve cross-department movements.
3. Check duplicate/conflicting asset identifiers.
4. Review missing-device evidence and search history.
5. Lock finalized departments.
6. Produce reconciliation/export outputs.

## Phase 8 — Final outputs

The system should be able to produce at least:

### Verified inventory export
A cleaned record of the audit result suitable for comparison with or update of the official asset register.

### Movement report
Assets whose verified department/location differs from the baseline.

### Missing asset report
Only finalized missing records, not every item temporarily unseen during field work.

### Condition/maintenance attention report
Assets found with a condition requiring follow-up.

### Conflict report
Duplicate identifiers, ambiguous matches, or records requiring administrative correction.

### Audit trail
Who performed which action, on what asset, in which department, and when.

## ICU pilot workflow

The first pilot should be intentionally narrow:

1. Import the current approved inventory.
2. Scope the active pilot to ICU assets.
3. Generate the ICU department QR.
4. Run the real field audit with a small team.
5. Measure friction, errors, missing steps, and time per asset/department.
6. Reconcile against the manual/official process.
7. Fix workflow defects before adding more departments.

## Pilot measurements to collect

No benefit should be claimed without measurement. The pilot should collect:

- expected asset count;
- assets successfully verified;
- moved devices detected;
- unresolved/missing devices;
- duplicate/conflict records;
- average verification time per asset;
- total department audit time;
- number of manual corrections required;
- import validation errors;
- app errors/crashes;
- failed photo uploads;
- auditor feedback;
- comparison with the existing manual process where a fair baseline is available.

## Definition of pilot success

Pilot success should not be reduced to “the app opened.” A useful success decision should consider:

- data integrity;
- traceability;
- usability for technicians;
- correct reconciliation of moved/missing assets;
- stability during a real department audit;
- measurable reduction in avoidable manual work;
- absence of critical data-loss defects.

The exact numerical acceptance thresholds should be agreed before the formal pilot and recorded in `docs/project-status.md` or a dedicated pilot protocol.
