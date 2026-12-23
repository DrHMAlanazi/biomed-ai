# Validation Protocol — Second Hospital

**Protocol dated 21 October 2026 · Scope note updated 24 December 2026**  
**Status:** evaluation protocol, not a results report.

## Scope and provenance

The original ICU plan and October model descriptions are historical. The [24 December deployment review](project-status.md) identified Tesseract with conditional OpenRouter fallback in the active release. Freeze the build used for the second-hospital evaluation and document any differences. Deployment evidence cannot establish that a previous ICU study was completed.

Reuse the method in `06_Technical_Validation_and_Evidence_AR.docx` (12 October 2026). Before execution, agree the second site's scope, reviewer roles, coverage requirement, sample size and acceptance rules.

## Freeze and prevent leakage

- Record application release, model/checkpoint hashes, dependencies, inference configuration, routing triggers and matching thresholds.
- Freeze an approved Excel baseline and record its version/hash without committing real hospital data.
- Split by physical_device_id; keep every image/crop/session for a unit in the same partition.
- Exclude second-site test units from training and threshold tuning before evaluation. Check duplicates and near-duplicates across partitions.
- Existing Excel rows are legitimate matching input; ground-truth answers and reviewers' notes must not leak into extraction.
- Record actual counts of sites, units, models and images; planning collection targets are not dataset counts.
- Choose thresholds on development validation data. Changes after test inspection require a separate later evaluation.

## Reference and comparisons

An authorized biomedical reviewer establishes physical unit identity from the device and approved register; a second reviewer adjudicates conflicts. Ground truth must be recorded independently of the model proposal. Technician acceptance alone is not an independent correctness reference.

Compare equivalent cases under A manual work, B local processing and C OpenRouter. Also evaluate the actual routed end-to-end system, including automatic fallback. Counterbalance or randomize task order to limit learning effects. Record hardware, phone, conditions, operator and network.

Include similar units of the same model, moved devices, duplicate identifiers, unreadable/reflective labels, leading zeroes, O/0 and I/1 ambiguity, conflicting serial/asset IDs and devices outside the register.

## Case-level record

For each attempt retain, under institutional access controls:

- case_id, physical_device_id, site_id, session_id and timestamps;
- release/model/checkpoint, split and image/evidence reference;
- raw and parsed fields, candidates, matching/conflict reasons and threshold;
- route, fallback reason, model_id/provider/request_id when available, latency and cost;
- system decision **before** technician intervention: auto-accept, review or no-match;
- independent reference and adjudication, with disagreement reasons;
- technician user/event ID, confirmation or correction, final identity/location/condition;
- save status, retries, idempotency/conflict outcome and export linkage.

Retain failed and referred cases; do not report only successful examples. Redact identifiers in submission samples and keep controlled originals outside Git.

## Metrics

| Metric | Definition / reporting rule |
|---|---|
| Device recognition | Report detection/category performance separately; does not establish unit identity |
| OCR exact field accuracy | Exact correct serial or asset-ID fields / declared eligible reference fields; disclose unreadable/missing policy |
| Identity precision | Independently correct auto-accepted identities / all auto-accepted identities, before technician correction |
| Coverage | Auto-accepted cases / all eligible cases |
| Review rate | Referred cases / all eligible cases; report no-match separately and define mutually exclusive decisions |
| Out-of-register false acceptance | Outside-register units wrongly matched / tested outside-register units |
| Technician confirmation | Attributed confirmed actions / actions requiring confirmation; disclose pending and correction counts |
| Final identity accuracy | Correct final identities after human review / declared evaluated final decisions; never substitute for automatic precision |
| Latency / work time | p50/p95 inference and end-to-end latency; measure active technician work separately from session duration |
| Cost | Actual inference, hosting and review costs / approved assets, with period and included costs declared |
| Integrity | Failures, retries, duplicate writes, lost actions, conflicting updates and export reconciliation |

The **99% precision target** must be paired with a pre-agreed useful coverage requirement, sample size and confidence interval. No coverage threshold has been supplied in the reviewed evidence. Do not treat multiple images of a unit as independent successes. For illustration only, 299 independent accepted cases with zero errors yield an exact one-sided 95% binomial lower bound of 0.05^(1/299), about 99.00%; this is neither observed evidence nor a universal sample-size rule.

## Functional and fallback checks

Record observed pass/fail, run time, release and redacted evidence for:

1. Local success through matching and attributed technician confirmation.
2. Forced local timeout/failure causing automatic fallback without manual authorization.
3. Unsuitable local-request handling under the actual configured rule.
4. OpenRouter failure, retry and safe unresolved state; no false successful save.
5. Duplicate/conflicting identifiers blocked from automatic acceptance.
6. Repeated submission and concurrent edits preserving a single attributable outcome.
7. Export reconciled to events, preserved baseline and current location.
8. Access control, evidence handling and tested backup restore.

These are required evidence checks, not claims that the deployed system passed them.

## Readiness and stop rules

Agree site access, reference register, authorized reviewers, image-use permissions, data routing, support and recovery before external execution. Pause on silent data loss, corrupted baseline, untraceable approvals, unauthorized access or unsafe matching. Document defects and retesting.

The second hospital is a requested next step. This review has not established site authorization, frozen test readiness or successful completion.

## Deliverables and classifications

Produce a release-linked case export, analysis with denominators/uncertainty, defect log, redacted workflow examples and a signed expand/retest/pause recommendation.

Classify every claim as owner-reported implementation, documented design, measured result, derived result, user feedback or target/hypothesis. Do not backfill missing results with zeroes. Retain the initial external results separately from subsequent retraining.
