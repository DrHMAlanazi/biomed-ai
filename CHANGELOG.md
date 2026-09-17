# Changelog

All notable project changes should be recorded here as the implementation develops.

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
