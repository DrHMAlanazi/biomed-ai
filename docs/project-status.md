# Project status

**Deployment review · 24 December 2026, Riyadh**  
[Official website](https://biomed-ai.drhmalanazi.com/) · [Architecture](architecture.md) · [Validation protocol](pilot-protocol.md)

## What was verified

The public web page and its JavaScript bundle matched the files in the running application. The deployed image matched the 23 October 2026 release record. The three server source files recorded in that release also matched their recorded checksums.

| Area | Evidence in the reviewed release | What still needs testing |
| --- | --- | --- |
| Application | React web client, Node.js with Express and a PostgreSQL service | End-to-end behavior on field devices |
| Assignment | Sign-in, assigned work and a department QR step | Role and assignment checks across facilities |
| Label reading | Built-in Tesseract OCR is available and enabled. No separate local inference service was selected. | Exact identifier extraction on independently labeled photos |
| Alternative reading | OpenRouter fallback is configured for an absent serial number, an undetected label or low OCR confidence. | Success, frequency, latency, cost and external processing controls |
| Record selection | The client checks identifiers against the register and stops when a lookup returns multiple candidates. | Independent confirmation of unit identity and ambiguous cases |
| Field observations | The workflow records human confirmation, condition, registered department and observed department. | Attributed campaign evidence and independently adjudicated outcomes |

The review inspected public assets, release metadata, application code and configuration state. It did not sign in to a hospital account, inspect inventory records, submit a label to an external service or run a validation study. The public repository distributes documentation only.

## How earlier descriptions relate to this release

The September 2026 plan proposed Flutter. The deployed web client uses React. The [October evidence review](intilaqa-evidence-review.md) cites a technical dossier and owner reports describing a fine-tuned detector, YOLO, PaddleOCR and barcode processing. Those claims concern earlier work. The active label-reading path examined in December uses Tesseract. The review did not establish the training history of separate models or their use in other builds.

## Evaluation status

Independent testing at a second hospital remains the next documented milestone. **99% is the target precision among automatically accepted identity matches.** A technician-confirmed record and a machine-only acceptance are separate events. If a version makes no automatic acceptances, report that count and leave the precision undefined. Report coverage and referral rates alongside any future precision figure.

The review establishes neither a numerical technology readiness level nor a measured benefit in time, cost or adoption.

## Confirmed product direction

- Verify existing registered assets against an approved Excel baseline.
- Preserve baseline location and observed location separately.
- Separate recognizing a device type from identifying a particular physical unit.
- Preserve raw identifiers and leading zeroes; do not silently repair O/0 or I/1.
- Visual similarity and fuzzy matches can rank candidates, not alone establish unit identity.
- Do not auto-accept duplicate, conflicting or unreadable decisive identifiers.
- Technician confirmation is separate from automatic model acceptance and from automatic routing.
- Keep evidence, changes and accountable user/timestamp records.
- Local means processing on the project server, not necessarily on the phone, inside the hospital, inside Saudi Arabia or fully offline.

## Measurement evidence register

These entries identify evidence that was unavailable for this review. Earlier experiments may exist elsewhere.

| Measurement | Current reviewed value | Evidence needed |
|---|---|---|
| Device / label detection | Not available for this review | Frozen version, annotated held-out devices and task-specific detection results |
| OCR serial / asset-ID exact accuracy | Not available for this review | Raw prediction versus independently reviewed reference |
| Identity precision / coverage / review rate | Not available for this review | Case-level decisions, denominators and adjudication |
| Technician confirmations / corrections | Not available for this review | Attributed events linked to original suggestions and final decisions |
| Imported / verified / moved / missing assets | Not available for this review | Import report and reconciled campaign export |
| Fallback correctness / frequency | Not available for this review | Local and fallback traces including induced failure tests |
| Latency / technician time / cost | Not available for this review | Comparable timed runs and actual operating costs |
| Application failures / recovery | Not available for this review | Error, retry, integrity and restore test records |
| Second-hospital performance | Not available for this review | Locked external dataset, approved scope and signed findings |

No zero values, accuracy percentages or device counts have been substituted for missing evidence.

## Next milestone

Before testing, agree on a second-site scope and freeze the release, identifiers, data split and thresholds. Link each decision to an independent reference and a redacted evaluation report. See the [protocol](pilot-protocol.md) and [historical evidence review](intilaqa-evidence-review.md).

This update changes documentation only. It does not alter deployment, train models, execute a hospital test, submit an application or assign a numeric TRL.
