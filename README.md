# Biomed-AI

**[Open Biomed-AI](https://biomed-ai.drhmalanazi.com/)** · [Field audit workflow](docs/audit-workflow.md) · [Validation protocol](docs/pilot-protocol.md)

<div dir="rtl">

**الحصر الذكي للتجهيزات الطبية والتحقق من هويتها**

يطابق فريق الهندسة الطبية الأجهزة الموجودة في كل قسم مع سجل الأصول المعتمد. يسجّل الفني الدخول، ويختار المهمة المسندة إليه، ثم يمسح رمز القسم ويصوّر ملصق الجهاز. يقترح النظام معرّفًا يراجعه الفني قبل تثبيت المطابقة وتسجيل موقع الجهاز وحالته.

إذا طابق المعرّف أكثر من جهاز، يطلب التطبيق معرّفًا فريدًا أو مراجعة المسؤول. وإذا وُجد الجهاز في قسم آخر، يُسجّل الموقع الفعلي إلى جانب القسم الأصلي.

**[الموقع الرسمي للمشروع](https://biomed-ai.drhmalanazi.com/)**

يضم هذا المستودع وثائق المشروع وخطة التحقق من دقة المطابقة. تبقى شفرة التطبيق ونماذجه خارج المستودع العام.

</div>

<p align="center">
  <a href="https://biomed-ai.drhmalanazi.com/"><img src="docs/images/inventory-workflow-ar.png" width="650" alt="جرد الأجهزة الطبية من تصوير الملصق وقراءة البيانات إلى المراجعة والتوثيق"></a>
</p>

<p align="center"><a href="https://www.drhmalanazi.com/portfolio#biomedical-inventory">قصة المشروع ورسم سير العمل</a></p>

## How equipment verification works

Biomed-AI helps biomedical engineering teams reconcile equipment found during a hospital audit with an approved Excel asset register. Two devices can share the same model and appearance. The technician needs to know **which physical unit** is in front of them.

1. **Open the assigned department.** Sign in, choose the assigned work and scan the department QR code. The code identifies the audit context.
2. **Read the equipment label.** Photograph the nameplate. The app suggests a serial number, equipment ID or company number. The technician can review the suggestion or enter an identifier manually.
3. **Compare with the register.** A unique match links the physical unit to a record. If several records match, the app asks for a unique identifier or an administrator's review.
4. **Record the finding.** An authorized technician confirms the unit and its condition. The workflow distinguishes a device found in its expected department from one found elsewhere, a repeat scan or an unregistered identifier.

**Why leading zeros matter**  
Two identical pumps carry serial numbers `000742` and `742`. The lookup preserves those zeros when they arrive as text. Keep identifier cells as text in Excel so the distinction survives import.

## How the deployed version reads a label

The web app uses React, a Node.js and Express backend, and PostgreSQL. The server first attempts local optical character recognition (OCR) with Tesseract. If the serial number is missing, the label is undetected or confidence falls below the routing threshold, the app can send the label image and department context to OpenRouter for another reading.

**The technician makes the inventory decision.** OCR confidence describes the text reading. It does not establish which physical device is present. See [how routing works](docs/architecture.md) and [what to review before sharing evidence](docs/security-and-privacy.md).

## Implementation and validation

The [24 December 2026 deployment review](docs/project-status.md) matched the public web assets and running application to the 23 October release. The review covered the deployed configuration and code. It did not process hospital photos or measure identification performance.

The next documented milestone is an independent evaluation at a second hospital. **99% is a target for the precision of automatically accepted matches.** The current technician-confirmed workflow alone cannot demonstrate that target.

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
