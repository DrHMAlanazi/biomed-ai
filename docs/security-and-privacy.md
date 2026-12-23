# Security and Privacy

## Local processing and external review

**Reviewed 24 December 2026.** The [deployed label reader](architecture.md) uses Tesseract locally and can automatically send a label image and department context to OpenRouter for another reading. A technician confirms the inventory result after extraction. That confirmation is separate from permission to transmit the image externally.

The review checked code and configuration without submitting hospital data. It did not assess retention practices, data residency, institutional authorization or the effectiveness of access controls.

Before second-site use, document permitted payloads, crop/minimize images, exclude patient/clinical-screen content, confirm institutional authorization and actual provider/retention settings, and keep keys server-side. Record route/model/provider and fallback reason without logging secrets. Remote errors must remain visible and must not result in false confirmation. A retention setting alone does not establish data residency or institutional approval. These are review requirements, not verified certifications.

## Scope

Biomed-AI may process operational information about biomedical assets, departments, locations, device identifiers, evidence photos, user identities, and audit history. Even when the system does not contain patient data, that information can still be operationally sensitive and should be handled accordingly.

## Repository rules

Never commit:

- production passwords;
- API keys;
- access tokens;
- database credentials;
- SSH private keys;
- cloud/service credentials;
- real `.env` files;
- unredacted production Excel inventories;
- exports containing sensitive hospital asset data;
- production evidence photos unless explicitly approved and protected.

Use `.env.example` or configuration documentation containing placeholders only.

## Authentication

### Owner/Admin

The owner/admin account controls high-impact actions such as Excel upload, campaign creation, activation, locking, and export. It therefore requires stronger protection than a casual field session.

Recommended controls:
- strong password hashing server-side;
- rate limiting;
- session expiration;
- secure password-reset/recovery path;
- optional MFA when implementation maturity permits;
- keep credentials out of client code.

### Field auditors

The field identity model should balance speed and accountability. At minimum, every material audit action must be attributable to a named user/session.

A future production model may use:
- individual accounts;
- enterprise SSO;
- approved invitation/session mechanism;
- role-based permissions.

Anonymous or shared-attribution edits should be avoided.

## Authorization

Server-side authorization is mandatory. Enforce permissions on every privileged operation, including actions hidden in the web interface.

Example permission boundaries:

| Action | Owner/Admin | Auditor | Reviewer |
|---|---:|---:|---:|
| Upload Excel | Yes | No | No |
| Create/activate campaign | Yes | No | No |
| Audit assets | Yes | Yes | Optional |
| View all campaign results | Yes | Limited | Yes |
| Finalize exceptions | Yes | No | Yes |
| Export final inventory | Yes | No | Optional |
| Change system configuration | Yes | No | No |

Exact roles may change, but authorization must be enforced by the backend.

## QR security

Department QR codes should contain only an opaque identifier or route token.

They should **not** contain:
- admin credentials;
- database identifiers that expose unnecessary internal information;
- permanently privileged bearer tokens;
- sensitive device lists.

Scanning a QR should never bypass required server-side authorization.

## Data transport

Production traffic should use HTTPS/TLS only.

Avoid sending credentials, tokens, or sensitive identifiers through insecure query strings or logs.

## Data at rest

Production design should protect:
- database files/volumes;
- evidence-photo storage;
- backups;
- exported reports.

Access should be limited to required services and administrators.

## Evidence photos

Photos may accidentally capture:
- staff/patients;
- clinical screens;
- labels unrelated to the target asset;
- other sensitive operational details.

The UI and operating procedure should encourage tightly framed asset evidence rather than broad room photography.

Recommended controls:
- capture only when useful;
- compress/resize where appropriate;
- remove unnecessary metadata where possible;
- define retention/deletion policy;
- require authorized access to stored evidence.

## Audit logging

Security-relevant events should include:
- successful/failed admin login;
- campaign creation/activation/locking;
- Excel upload/import;
- administrative corrections;
- department completion/reopening;
- final export generation;
- privilege/role changes when introduced.

Logs should avoid recording secrets.

## Backup and recovery

Before a real pilot:

1. Define what is backed up.
2. Define backup frequency.
3. Encrypt/protect backup access.
4. Test an actual restore.
5. Record the recovery procedure.

A backup that cannot be restored does not materially reduce risk.

## Environment separation

Use separate configuration for development, pilot/staging, and production where practical.

Do not test destructive schema/data operations against the only copy of a live campaign.

## Excel upload safety

The importer should:
- restrict accepted file types;
- enforce file-size limits;
- avoid executing spreadsheet macros;
- parse data rather than trusting workbook behavior;
- validate expected structure;
- quarantine/reject malformed input cleanly.

## Privacy and data minimization

Store only what is needed for the inventory workflow. The project should not collect patient information.

If an image or note accidentally contains patient-identifiable information, it should be treated as sensitive and removed/handled according to institutional policy.

## Incident response baseline

At minimum, production operations should define what happens when:
- credentials are exposed;
- a device is lost/stolen while logged in;
- an unauthorized user accesses a QR/session;
- production data is modified incorrectly;
- a backup fails;
- evidence is uploaded to the wrong asset;
- the server is compromised.

The first response priorities are containment, preservation of audit evidence, credential rotation where applicable, integrity verification, recovery, and documented review.

## Security gate before hospital-wide deployment

Hospital-wide production use should require a dedicated security review covering at least:

- authentication/authorization;
- TLS and domain configuration;
- server hardening;
- dependency vulnerabilities;
- secret handling;
- backup/recovery;
- logging;
- data retention;
- evidence access;
- institutional cybersecurity requirements.
