# Changelog

All notable project changes should be recorded here as the implementation develops.

## 2026-12-24 — Verified deployment and label-reading workflow

- Match the public web client to the 23 October release and describe the deployed React, Express and PostgreSQL stack.
- Document the sign-in and department QR sequence, built-in Tesseract reading, conditional OpenRouter routing and technician confirmation.
- Separate the earlier model descriptions, the OCR routing threshold and the 99% validation target. No performance result or production change accompanies this update.

## 2026-12-23 — Official website and public documentation

- Link the [official project website](https://biomed-ai.drhmalanazi.com/) from the README and architecture guide.
- Add an Arabic overview and a worked example of why leading zeros matter in device identification.
- Clarify the scope of the public documentation and retain the existing ownership and licensing terms.

## 2026-10-21 — Reconcile operational account and Intilaqa evidence

- Replace the stale MVP-only status with the owner's current server-deployment, completed fine-tuning and local-first automatic OpenRouter account, explicitly distinguished from runtime verification.
- Reuse the existing Arabic form, pitch and technical dossier; add a claims/evidence/submission gap review.
- Update external validation, identity precision, coverage, independent ground truth and separate technician-confirmation evidence requirements.
- Reconcile README, architecture, workflow, roadmap, security and AI risk descriptions.
- Do not infer that newer tests never occurred from the absence of logs in this documentation repository.
- No runtime code, deployed configuration, model weights, hospital data or application submission changed. No live-server or hospital test was executed.

## 2026-09-17 — Documentation baseline

### Added
- Comprehensive project README.
- System architecture and core domain model.
- End-to-end annual biomedical inventory audit workflow.
- Current project status and confirmed decisions.
- ICU pilot protocol and measurement plan.
- Product roadmap from MVP to productization.
- Limitations and risk register.
- Security and privacy principles.
- Intellectual-property and governance strategy.
- Long-term product vision.
- Repository `.gitignore` protecting secrets, real inventory files, evidence uploads, and local build artifacts.

### Clarified
- Excel is the source of truth at the beginning of each annual campaign.
- The system verifies an existing asset register rather than discovering assets from an empty database.
- Flutter is the frontend direction from the outset.
- The first operational pilot is the ICU.
- Department-level QR is the MVP entry mechanism.
- Only owner/admin controls Excel campaign upload.
- Performance claims remain unverified until measured in a real pilot.

### Not yet added
- Application source code.
- Production backend implementation.
- Final database schema/migrations.
- Real hospital inventory data.
- Production credentials/secrets.

The repository documentation baseline intentionally avoids representing planned features as implemented code.
