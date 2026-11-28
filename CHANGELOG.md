# Changelog

All notable changes to `n8n-hubspot-marketing-contact-tier-billing-optimizer` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-28

### Added
- Initial release of `n8n-hubspot-marketing-contact-tier-billing-optimizer`.
- Scheduled, manual, and webhook triggers with safe `dry_run: true` default mode.
- HubSpot CRM v3 contact search for active marketing contacts (`hs_marketable_status = true`) and candidate evaluation for hard bounces, disqualified lead statuses, and stale activity.
- Protected email domain exclusions, tier cap/safety buffer calculations, and batched `hs_marketable_status` updates via `/crm/v3/objects/contacts/batch/update`.
- Repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).