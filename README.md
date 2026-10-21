# Biomed-AI

**الحصر الذكي للتجهيزات الطبية والتحقق من هويتها**  
Biomedical equipment inventory verification and reconciliation.

> **Status reviewed 21 October 2026:** the owner reports a working server deployment, completed specialized-model fine-tuning, local-first inference and automatic OpenRouter fallback. The next target is external validation in a second hospital. This repository holds documentation; runtime and model artifacts were not inspected in this review. **99% is a target, not an established result.**

## Product

Biomed-AI connects an approved Excel asset register with physical devices observed by biomedical engineering staff. Mobile capture supports device/label/code reading; an identity engine matches extracted fields to the register, surfaces conflicts and presents evidence. The technician confirms identity, location and condition, and the workflow preserves changes and audit history.

Recognizing a device category does not identify a specific unit. Decisive identifiers require uniqueness/conflict checks; unclear or conflicting cases require review.

## Current processing account

1. Capture device, nameplate or barcode/QR evidence.
2. Route to local processing on the project server: specialized YOLO, PaddleOCR and Barcode/QR decoding as described in the existing technical dossier.
3. Automatically route to OpenRouter if local processing is slow, unavailable or unsuitable.
4. Apply the same Excel identity/conflict rules to either inference path.
5. Obtain technician confirmation and record the inventory action.

Fallback is automatic; technician confirmation concerns the inventory result. Visual embeddings, such as MobileNetV3, are described as optional candidate ranking, not proof of unit identity. The exact deployed versions and routing thresholds still need a release manifest.

## Evidence and submission

The existing Arabic Intilaqa form, pitch deck and technical dossier are reused. They describe the implementation and planned validation; they do not establish measured performance.

- [Current status and evidence limits](docs/project-status.md)
- [Intilaqa claims, existing files and essential gaps](docs/intilaqa-evidence-review.md)
- [Architecture and evidence boundaries](docs/architecture.md)
- [Second-hospital validation protocol](docs/pilot-protocol.md)
- [Field audit workflow](docs/audit-workflow.md)
- [Roadmap](docs/roadmap.md)
- [Risks](docs/limitations-and-risks.md)
- [Security and privacy](docs/security-and-privacy.md)
- [IP and governance](docs/ip-and-governance.md)
- [Future vision](docs/future-vision.md)

## Results policy

Separate owner-reported implementation, documented design, measured outcomes, derived calculations, user feedback and targets. Unavailable logs do not prove that tests never happened. Publish numerical claims only with versions, sample size, denominators, method and traceable evidence.

The 99% target refers to correct automatically accepted identity matches divided by all automatically accepted identity matches. Report coverage and referral rate alongside it. Technician-corrected outcomes are a separate measure.

## Repository and ownership

The September 2026 MVP/ICU preparation baseline is historical. It must not override the current owner-reported operational status. The deployed source, model weights, database migrations and release configuration are not present in the reviewed tree; this documentation update does not synchronize those assets.

Private, owner-controlled project. No open-source license is granted. Keep secrets, patient information and real hospital inventory/evidence out of commits.

**Project owner:** Hamed Mohammed Alanazi  
**Repository:** DrHMAlanazi/biomed-ai
