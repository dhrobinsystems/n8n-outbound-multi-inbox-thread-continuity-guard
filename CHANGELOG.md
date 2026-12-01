# Changelog

All notable changes to `n8n-outbound-multi-inbox-thread-continuity-guard` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- Initial production-ready n8n workflow (`workflow.json`) with Webhook and 15-minute Scheduled Reconciliation triggers.
- Root-domain normalization and free webmail domain filtering (`gmail.com`, `outlook.com`, `yahoo.com`, etc.) in `Normalize Event & Load Config` and `Validate Corporate Outbound Event`.
- Rolling 30-day (`CONTINUITY_WINDOW_DAYS`) domain collision detection and 7-day idempotency deduplication in `Evaluate 30-Day Domain Continuity`.
- Safe dry-run default (`DRY_RUN=true`) gating live lead pause mutations (`Pause Conflicting Lead in Campaign`) behind explicit live-enforcement checks.
- Retry/backoff handling (`3` tries, `2000ms` wait, `10000ms` timeout) with `continueRegularOutput` on HTTP request nodes, Slack collision notifications, and a consolidated `Build Continuity Audit Report` node.
- Complete documentation suite including `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.