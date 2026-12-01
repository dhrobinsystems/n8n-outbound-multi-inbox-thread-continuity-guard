# Sample Output & Execution Report

Below is a sanitized sample execution output from `Build Continuity Audit Report` and the corresponding Slack notification after running two synthetic events against `acme-corp.example` with `DRY_RUN=true` and `CONTINUITY_WINDOW_DAYS=30`.

## Sample Slack Alert (`DRY_RUN=true`)

```text
[DRY-RUN] Multi-Inbox Domain Continuity Collision on `acme-corp.example` (30d window)
• New Touch: `zzz_TEST_dir.sec@acme-corp.example` via `sdr.jordan@your-agency.example` (instantly / `Security Buyers Sequence` at 2026-12-01T06:30:00.000Z)
• Prior Touch: `zzz_TEST_vp.eng@acme-corp.example` via `sdr.alex@your-agency.example` (smartlead / Enterprise CTO Outbound, 0.02 days ago)
• Guard Action: `DRY_RUN_ALERT_COLLISION`