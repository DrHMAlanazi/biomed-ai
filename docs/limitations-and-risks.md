# Limitations and Risks

**Status reconciled 21 October 2026:** server operation, completed fine-tuning and local-first automatic fallback are owner-reported. Below are risk controls, not evidence that deployed controls passed testing. The next evaluation target is a second hospital; earlier ICU/MVP language is historical.

Biomed-AI solves a real operational problem, but it does not abolish physics, human error, or bad source data. This document records the main limitations and failure modes that should remain visible during design and deployment.

## 1. Source-data quality

The system begins from an Excel inventory. If the baseline contains duplicate asset numbers, misspelled departments, missing serials, or obsolete records, software cannot magically convert those into truth without review.

**Mitigation:** import validation, normalization, duplicate detection, preserved source-row references, and an explicit review step before activation.

## 2. A QR code proves entry, not physical presence

A department QR can route a user into the correct workflow, but it does not prove that every device was physically inspected.

**Mitigation:** asset-level audit actions, timestamps, evidence where appropriate, and reviewer checks for suspicious or bulk-completed patterns.

## 3. Human verification remains essential

The MVP depends on technicians physically checking devices. Incorrect identification, rushed auditing, or shared identities can corrupt results.

**Mitigation:** strong identifiers, clear UI, attributable actions, conflict handling, and supervisor review.

## 4. Device movement creates reconciliation complexity

A device may move after one department is audited but before the overall campaign closes. A static “found/not found” model can therefore become misleading.

**Mitigation:** preserve baseline location, current verified location, timestamps, movement events, and reopen/review procedures.

## 5. Missing does not equal lost

An asset unseen during one visit may be in maintenance, transferred, loaned, used in another department, or temporarily unavailable.

**Mitigation:** use a staged not-found → search/review → finalized-missing workflow.

## 6. Shared or weak authentication

A frictionless workflow can tempt teams to share credentials or record work under the wrong name.

**Mitigation:** owner credentials remain protected; field identity model must balance speed with accountability; shared anonymous edits should be avoided.

## 7. Connectivity and photo uploads

Hospital Wi-Fi/mobile coverage can be inconsistent. Photo-heavy workflows are especially vulnerable to failed uploads and apparent success without server confirmation.

**Mitigation:** visible sync state, retry logic, idempotent writes, local queues where appropriate, and no silent deletion of unsent evidence.

## 8. Browser/mobile camera differences

Flutter Web and native Flutter can behave differently for camera, file permissions, scanning, background behavior, and storage.

**Mitigation:** decide the pilot target platform early and test on the actual devices/network intended for field use.

## 9. Excel schema drift

The official spreadsheet format may change between years or facilities.

**Mitigation:** configurable mapping, required-column validation, versioned import profiles, and import previews.

## 10. False sense of completion

A dashboard can show 100% while unresolved records have simply been given convenient statuses.

**Mitigation:** completion rules must require resolution of exceptions, not merely interaction with every row.

## 11. Evidence storage growth

Photos can rapidly dominate storage and backup size.

**Mitigation:** capture photos selectively, compress appropriately, define retention, and separate object storage from core transactional data.

## 12. Privacy and institutional data

Asset inventories may expose hospital layout, department structure, device models, serial numbers, and operational information.

**Mitigation:** least-privilege access, private repositories, protected deployment, encrypted transport, controlled exports, and no real hospital datasets committed to source control.

## 13. Security of QR links

If a QR contains a reusable privileged token, anyone who photographs it may gain unintended access.

**Mitigation:** QR payloads should be opaque routing/session references, not passwords; authorization must still be enforced server-side; tokens should be revocable/expirable where appropriate.

## 14. Single-owner operational dependency

An MVP controlled by one owner/admin can become a bottleneck or recovery risk.

**Mitigation:** document recovery procedures, backups, credential recovery, and eventually define a secondary authorized admin/reviewer role.

## 15. Backup is not recovery

A backup that has never been restored is mostly optimism in compressed form.

**Mitigation:** test restore procedures before real pilot use and before each production campaign.

## 16. Scope creep

It is easy to turn the MVP into a CMMS, procurement platform, maintenance scheduler, AI vision system, RFID project, and enterprise ERP integration before the first ICU device has even been audited.

**Mitigation:** protect the pilot scope. Prove the core annual-audit workflow first.

## 17. AI-specific risks in the current reported architecture

The current described extraction and matching functions may misread labels, confuse visually identical units, accept an outside-register device or overstate confidence. Automatic external fallback also changes the data-processing boundary. No case-level results were reviewed to quantify these risks.

**Mitigation:** AI remains assistive; inventory-changing actions require visible human confirmation and traceability.

## 18. Regulatory and organizational fit

A technically functional system may still conflict with local hospital policies, cybersecurity requirements, data-hosting rules, or official asset-management procedures.

**Mitigation:** complete institutional approval/security review before production deployment and integration.

## Risk priority before external validation

The highest-priority risks to close before real use are:

1. silent data loss;
2. incorrect Excel import/mapping;
3. duplicate or ambiguous asset identification;
4. missing audit attribution;
5. unreliable backup/restore;
6. insecure credentials or QR behavior;
7. inaccurate progress/completion calculation;
8. failed evidence upload presented as successful.

These should be treated as pilot blockers if unresolved.
