# Biomed-AI

**[Open Biomed-AI](https://biomed-ai.drhmalanazi.com/)** · [Field audit workflow](docs/audit-workflow.md) · [Validation protocol](docs/pilot-protocol.md)

<div dir="rtl">

**الحصر الذكي للتجهيزات الطبية والتحقق من هويتها**

يساعد المشروع فرق الهندسة الطبية على مطابقة الأجهزة الموجودة في أقسام المستشفى مع سجل الأصول المعتمد. يصوّر الفني ملصق الجهاز، فيقرأ النظام الرقم التسلسلي أو الرمز المطبوع ويعرض السجل المطابق وأي تعارض للمراجعة. يؤكد الفني هوية الجهاز وموقعه وحالته، وتُحفظ التعديلات في سجل الحصر.

**[الموقع الرسمي للمشروع](https://biomed-ai.drhmalanazi.com/)**

يضم هذا المستودع وثائق المشروع وخطة التحقق من دقة المطابقة. تبقى شفرة التطبيق ونماذجه خارج المستودع العام.

</div>

<p align="center">
  <a href="https://biomed-ai.drhmalanazi.com/"><img src="docs/images/inventory-workflow-ar.png" width="650" alt="جرد الأجهزة الطبية من تصوير الملصق وقراءة البيانات إلى المراجعة والتوثيق"></a>
</p>

<p align="center"><a href="https://www.drhmalanazi.com/portfolio#biomedical-inventory">قصة المشروع ورسم سير العمل</a></p>

## How equipment verification works

Biomed-AI helps biomedical engineering teams reconcile equipment found during a hospital audit with an approved Excel asset register. Two devices can share the same model and appearance. The technician needs to know **which physical unit** is in front of them.

1. **Capture evidence.** Photograph the device, its nameplate, a barcode or a QR code.
2. **Read the identifiers.** The documented pipeline uses YOLO for detection, PaddleOCR for optical character recognition (OCR), and barcode and QR decoders. It preserves raw identifiers, including leading zeros.
3. **Check the register.** Compare the identifiers with the approved records. Flag duplicate, unreadable or conflicting identifiers for review. Visual similarity can rank candidates but cannot establish identity on its own.
4. **Confirm the finding.** The technician reviews the evidence and confirms or corrects the device identity, location and condition. The audit trail keeps the original suggestion separate from the final decision.

**Example.** A label reads `000742` and the register lists both `000742` and `742`. Converting the serial numbers to integers would erase the distinction. The workflow keeps the original strings and flags conflicting evidence for review.

## Implementation and validation

The [21 October 2026 status report](docs/project-status.md) records the owner's account of a working deployment and a fine-tuned model. Processing starts locally on the project server. When local processing is slow, unavailable or unsuitable, the workflow routes the request to OpenRouter automatically. Both paths use the same identity checks. Technician confirmation applies to the inventory decision.

The next documented milestone is independent evaluation at a second hospital. **99% is the target precision for automatically accepted identity matches.** The public documentation does not establish an achieved performance figure. Exact model versions, routing thresholds and measured results require separate release and evaluation records.

## Documentation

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

## Reporting results

Calculate precision by dividing the number of correct automatically accepted matches by all automatically accepted matches. Report coverage and the proportion referred for review alongside precision. Report technician-corrected outcomes separately.

For every numerical claim, include the release, sample size, denominators, method and traceable evidence. Distinguish measured results from design goals, owner reports, derived estimates and user feedback. The Arabic Intilaqa form, pitch deck and technical dossier describe the project and its evaluation plan. Missing logs alone cannot establish whether a test took place.

## Repository and ownership

This public repository contains documentation for an owner-controlled project. The deployed application source, model weights, database migrations and release configuration are outside this repository. The September 2026 planning baseline is retained as project history.

No open-source license is granted. Keep credentials, patient information, hospital registers and real equipment photos out of commits and issues. See the [contribution guidelines](CONTRIBUTING.md) and [changelog](CHANGELOG.md).

**Project owner** · [Hamed Mohammed Alanazi](https://github.com/DrHMAlanazi)
