# Project Status

**Reviewed:** 21 October 2026 (Asia/Riyadh)  
**Previous documentation baseline:** 17 September 2026  
**Evidence review:** [Intilaqa evidence review](intilaqa-evidence-review.md)

## Current stage and source of knowledge

The owner reports a working version on the project server, completed fine-tuning of the specialized model, local-first inference, and automatic direct fallback to OpenRouter when needed. The next intended milestone is external validation in a second hospital. These statements supersede the September description of the project as merely preparing an MVP.

The same operational account appears in the existing Arabic pitch, technical dossier and completed Intilaqa form. Those documents reuse the owner's account; they are not three independent runtime verifications. This review did not inspect the live server, application source, model checkpoints or operational logs.

This repository currently contains documentation, not a synchronized copy of the deployed application. Absence of newer results here does **not** establish that newer tests have not occurred. No numerical performance result can be established from the evidence reviewed in this update.

## Evidence-backed status

| Area | Current account | Evidence classification / limit |
|---|---|---|
| Server operation | Working on the project server | Owner-reported; repeated in submission documents; no runtime inspection |
| Fine-tuning | Completed for the specialized model | Owner-reported; checkpoint, training configuration, data counts and evaluation logs not reviewed |
| Inference | Local first; automatic direct OpenRouter fallback on local slowness, failure or unsuitable infrastructure | Owner-reported architecture; routing traces and thresholds not reviewed |
| Device recognition / OCR | YOLO, PaddleOCR and local Barcode/QR decoding described in technical dossier | Documented component account; recognition and field-level accuracy not established |
| Identity matching | Extracted identifiers matched to approved Excel; conflicts reviewed | Documented workflow; no adjudicated case-level test export reviewed |
| Technician confirmation | Technician confirms identity, location and condition after matching | Documented workflow; no attributed confirmation/correction events reviewed |
| External validation | Second hospital is the next target | No second-site agreement, frozen test manifest or results reviewed |
| 99% | Target for precision among automatically accepted matches | Not an achieved result; must be reported with coverage, sample size and uncertainty |
| Time / cost / adoption | Intended evaluation outcomes | No comparable measured baseline or outcome reviewed |
| TRL | Numeric level left unselected in current form | Do not infer a level from server availability alone |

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

Flutter remains the September frontend direction. The deployed frontend/backend, database, authentication and storage versions have not been verified in this review and must not be guessed.

## Measurement evidence register

The September table marked all metrics “Not measured” **as of that document**. It is superseded by this evidence-availability register; it is not a finding about every later test.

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

Reuse the existing application package. Add a redacted evidence bundle for the deployed release and a case-level validation report if available; secure a second-site evaluation scope and freeze the version, identifiers, split and thresholds before external testing. See [protocol](pilot-protocol.md) and [submission review](intilaqa-evidence-review.md).

This update changes documentation only. It does not alter deployment, train models, execute a hospital test, submit an application or assign a numeric TRL.
