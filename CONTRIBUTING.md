# Contributing to Biomed-AI

Biomed-AI is currently a private, owner-controlled project. Access to the repository does not imply permission to redistribute, relicense, publish, or reuse project-specific material elsewhere.

## Before contributing

- Do not commit production secrets or credentials.
- Do not commit real hospital Excel files, exports, or evidence photos unless explicitly approved for this repository.
- Do not add an open-source license without owner approval.
- Do not represent planned features as implemented.
- Preserve the original audit baseline and traceability principles described in the project documentation.

## Change expectations

For a meaningful feature change, include:

1. the implementation;
2. tests where applicable;
3. migration/configuration changes if required;
4. documentation updates when workflow or architecture changes;
5. a concise commit/PR description of the problem and solution.

## Architecture decisions

High-impact choices should be documented as an Architecture Decision Record (ADR), especially:

- backend framework;
- database selection;
- authentication model;
- offline/synchronization model;
- evidence storage;
- enterprise integrations.

Suggested path: `docs/adr/NNNN-short-title.md`.

## Data handling

Use synthetic/redacted test data for development whenever possible.

Real biomedical inventory data may expose device identifiers, locations, operational structure, and other institutional information. Treat it as controlled data, not sample content for convenient debugging.

## Commit style

Preferred prefixes:

- `feat:` new product capability
- `fix:` bug fix
- `docs:` documentation
- `test:` tests
- `refactor:` internal restructuring
- `chore:` maintenance/configuration
- `security:` security-related change

## Definition of acceptable change

A change should not silently weaken:

- audit attribution;
- preservation of the imported baseline;
- discrepancy visibility;
- authorization boundaries;
- data integrity;
- backup/recovery expectations.

If a design trades one of these away for speed or convenience, the trade-off must be explicit and reviewed.
