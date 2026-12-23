# Intellectual Property and Governance

## Purpose

Biomed-AI is being developed as a private biomedical inventory-audit project. The project owner intends to validate the concept through an ICU pilot, then consider formal registration/protection and broader production deployment.

This document records practical governance steps for preserving project history, authorship, ownership, and decision traceability. It is not a substitute for formal legal advice on patentability, copyright, employment ownership, institutional IP policy, or commercialization rights.

## Current repository posture

- The [documentation repository](https://github.com/DrHMAlanazi/biomed-ai) is public. The deployed application source and model weights remain outside it.
- No open-source license is granted at this stage.
- Source code and project documentation remain controlled by the repository owner unless separate written terms state otherwise.
- External contributors should not assume that access creates ownership rights.

## Why Git history matters

Git history can help establish a dated technical development record, including:

- when architecture decisions were documented;
- when workflows changed;
- who contributed changes;
- how the project evolved before and after the pilot;
- which features existed at a given point in time.

Git history is useful evidence of development chronology, but it is not by itself a patent, registration, ownership agreement, or complete IP strategy.

## Documentation to preserve

Maintain dated versions of:

- project vision;
- problem statement;
- architecture;
- audit workflow;
- data model;
- QR workflow;
- Excel reconciliation method;
- discrepancy/movement logic;
- screenshots/prototypes;
- pilot protocol;
- measured pilot results;
- change log;
- contributor history;
- deployment architecture.

## Novelty record

Before formal IP review, create a concise record describing what is believed to be distinctive about the system, for example:

- the way an existing biomedical Excel asset register becomes a controlled annual campaign baseline;
- department-level QR entry linked to an imported campaign structure;
- reconciliation logic for assets found outside their baseline department;
- audit-trail model combining baseline data, current verified state, user action, and supporting evidence;
- workflow for staging not-found devices before final missing classification;
- any later AI-supported reconciliation that remains human-reviewed.

These points should be evaluated against existing prior art before any claim of novelty is made.

## Pilot and disclosure discipline

Before public demonstrations, publications, competitions, investor sharing, or open-source release:

1. Decide what information may be disclosed.
2. Preserve a private technical baseline.
3. Review whether disclosure timing affects any planned IP filing strategy.
4. Use written confidentiality terms when appropriate for external evaluators/vendors.
5. Avoid publishing production credentials or sensitive hospital data under any circumstance.

## Contributors

Before accepting substantial external development work, define in writing:

- scope of work;
- ownership of deliverables;
- confidentiality obligations;
- right to modify/reuse code;
- third-party dependencies;
- open-source components and their licenses;
- whether the contributor may reuse project-specific code elsewhere.

Casual collaboration becomes surprisingly less casual once something starts working.

## Third-party software governance

All dependencies should be reviewed for license compatibility before production/commercial distribution.

Recommended practice:
- maintain dependency lockfiles;
- avoid copying code without a clear license;
- record major third-party libraries/services;
- review restrictive/copyleft obligations before distribution;
- keep proprietary project logic clearly separated from third-party components.

## Hospital data versus project IP

The software/project and the hospital's operational data are different assets.

The repository should not treat access to hospital data as ownership of that data. Real asset inventories, device identifiers, evidence photos, and internal operational information should remain governed by the healthcare organization's applicable policies and permissions.

## Decision governance

Major technical/product decisions should be recorded through:

- Git commits;
- Architecture Decision Records (ADRs) for high-impact choices;
- issues for planned work/known problems;
- pull requests for reviewed changes when multiple contributors are involved.

Suggested ADR topics:
- backend framework selection;
- database selection;
- auditor authentication model;
- storage architecture;
- offline-sync design;
- enterprise integration strategy.

## Post-pilot IP checkpoint

After the ICU pilot and before broad external disclosure:

1. Freeze/tag the validated pilot version.
2. Document measured results and limitations.
3. Record the implemented architecture and workflow.
4. Identify features that may merit formal protection.
5. Review prior art and ownership constraints.
6. Determine the appropriate Saudi/international IP or innovation pathway.
7. Decide whether the project remains proprietary, becomes licensed, or later exposes selected open-source components.

## Release policy

Until the owner intentionally changes this policy:

- do not add an open-source license;
- do not make the repository public as a substitute for controlled sharing;
- do not publish production datasets;
- do not merge third-party code without license review;
- do not represent planned features as implemented or validated.
