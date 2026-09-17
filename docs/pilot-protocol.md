# ICU Pilot Protocol

## Objective

Validate whether Biomed-AI can safely and usefully support a real biomedical inventory audit in one department before hospital-wide deployment.

The ICU pilot is intended to test workflow, data integrity, traceability, usability, and reconciliation quality. It is not a demonstration staged only to produce attractive screenshots.

## Pilot scope

- One active inventory campaign.
- ICU department only.
- Approved annual Excel inventory as baseline.
- Real field verification by authorized biomedical staff.
- Department QR used as the entry point.
- Asset status/location/condition recorded through Biomed-AI.
- Evidence photos used selectively where they improve reconciliation.

## Preconditions

The pilot should not begin until:

- Excel import validation is working;
- ICU baseline asset count is known;
- duplicate identifiers are surfaced;
- admin access is protected;
- auditor attribution is working;
- department progress calculation is tested;
- evidence upload failures are visible;
- backup and restore have been tested;
- final export can be generated;
- critical defects are resolved.

## Data collected before pilot

Record the baseline:

- source Excel filename/version/date;
- number of ICU asset records;
- known duplicate/invalid records;
- known devices already believed to be outside ICU;
- existing manual audit procedure;
- typical personnel involved;
- any available historical duration for comparable ICU inventory work.

## Measurements during pilot

For each asset where feasible:

- start/verification timestamps;
- final audit status;
- baseline department;
- verified department;
- condition category;
- whether evidence was required;
- whether manual correction/review was required.

System-level measurements:

- total ICU audit duration;
- number of participating auditors;
- import errors;
- application errors/crashes;
- failed/retried API operations;
- failed photo uploads;
- unresolved conflicts;
- number of reopened records;
- number of records requiring supervisor review.

## Outcome categories

At close of pilot, report at least:

- baseline assets;
- verified at expected location;
- moved assets;
- condition issues;
- final missing assets;
- duplicate/conflicting records;
- unresolved items;
- total completed records;
- total audit time;
- average recorded verification time where measurement quality permits it.

## User feedback

Collect structured feedback from participating technicians:

1. Which step was slowest?
2. Which step was confusing?
3. Did the device list match the field reality?
4. Was finding/matching moved assets easier or harder than the existing process?
5. Were any required fields unnecessary?
6. Was any important field missing?
7. Did photo capture help or obstruct?
8. Did connectivity cause lost/repeated work?
9. Would the workflow remain practical in a larger department?
10. What single change would most improve the next audit?

## Comparison with existing process

Where a defensible comparison is possible, document:

- total time;
- number of reconciliation corrections;
- ability to identify moved devices;
- quality of audit trail;
- number of unresolved records;
- manual spreadsheet handling required after field work.

Do not claim superiority where the baseline method was not measured comparably.

## Preliminary acceptance criteria

Exact numerical thresholds should be approved before the formal pilot. Regardless of thresholds, the following are mandatory qualitative gates:

- no silent loss of confirmed audit actions;
- no corruption/overwrite of the original Excel baseline;
- every material record change is attributable;
- moved assets preserve both baseline and verified location;
- unresolved conflicts remain visible;
- final export matches the campaign state;
- backup restore succeeds;
- no critical security defect permits unauthorized administrative control.

## Stop conditions

Pause the pilot if any of the following occurs:

- evidence of data corruption;
- repeated silent save failures;
- incorrect asset-to-record matching at scale;
- inability to restore from backup after a serious failure;
- unauthorized access to admin functionality;
- progress counters materially disagree with record state;
- a defect could cause real inventory decisions to be based on false data.

## Post-pilot deliverables

- completed metrics table in `docs/project-status.md`;
- pilot findings summary;
- defect list prioritized by severity;
- workflow changes required before expansion;
- screenshots/examples with sensitive data redacted;
- decision: repeat ICU pilot, expand to another department, or pause for redesign;
- IP/governance checkpoint before broad disclosure where appropriate.

## Result classification

Every post-pilot claim should be labeled as one of:

- **Measured result** — directly observed and supported by recorded evidence.
- **Derived result** — calculated from measured data, with formula/method documented.
- **User feedback** — subjective participant observation.
- **Hypothesis** — proposed benefit not yet established.

That classification should follow the project into presentations, reports, innovation submissions, and future product materials.
