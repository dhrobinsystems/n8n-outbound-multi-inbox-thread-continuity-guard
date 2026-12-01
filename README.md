# n8n Outbound Multi-Inbox Thread Continuity Guard

Prevents embarrassing double-outreach when two SDRs or two separate Smartlead/Instantly campaigns accidentally target different stakeholders at the same corporate root domain within a 30-day window.

## Architecture Overview

### ASCII Flow

```text
[Webhook Outbound Event] ----+
                             +--> [Normalize Event & Load Config] --> [Validate Corporate Event]
[Scheduled Sweep (15m)] -----+                                                   |
                                                                                 v
[Alert Slack] <-- [Pause Lead (If Live)] <-- [Live Gate?] <-- [Collision?] <-- [Evaluate 30d Domain Continuity]
      |                                                                          ^
      +--------------------------------------------------------------------------+-- [Historical Poll? (Optional)]
      v
[Build Continuity Audit Report]
```

### Mermaid Flow

```mermaid
flowchart LR
    WH["Webhook Outbound Event"] --> NORM["Normalize Event & Load Config"]
    SC["Scheduled Reconciliation Sweep"] --> NORM
    NORM --> VAL["Validate Corporate Outbound Event"]
    VAL --> POLL_Q["Historical Provider Poll Enabled?"]
    POLL_Q -- "Yes" --> POLL["Poll Campaign History (Retry Backoff)"]
    POLL_Q -- "No" --> EVAL["Evaluate 30-Day Domain Continuity"]
    POLL --> EVAL
    EVAL --> COL_Q["Collision Detected?"]
    COL_Q -- "Yes" --> LIVE_Q["Live Enforcement Enabled (Not Dry-Run)?"]
    COL_Q -- "No" --> REP["Build Continuity Audit Report"]
    LIVE_Q -- "Yes" --> PAUSE["Pause Conflicting Lead in Campaign"]
    LIVE_Q -- "No" --> SLACK["Alert Slack on Domain Collision"]
    PAUSE --> SLACK
    SLACK --> REP
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Outbound teams scaling across multiple sending inboxes, SDR seats, and sequencing tools (such as Smartlead and Instantly) frequently collide inside the same buying account. When a VP of Engineering receives a cold sequence from SDR A while a Director of Security receives a separate cold sequence from SDR B at `acme-corp.example` within days of each other, internal silos become visible to the prospect and brand credibility erodes.

| Concern | Problem in Naive Outbound Automation | How This Workflow Solves It |
| --- | --- | --- |
| **Reliability** | Webhook bursts or provider API hiccups drop events or crash execution branches. | Normalized event envelope, bounded batch sizing, and `continueRegularOutput` / retry backoff on HTTP calls keep downstream audit reporting intact. |
| **Idempotency** | Retried webhooks or duplicate campaign dispatches cause false collision alerts or repeated mutations. | Deterministic `event_id` derivation and a 7-day idempotency ledger (`idempotencyLedger`) deduplicate replayed events before mutating state. |
| **Safety Gates** | Immediate lead pausing or aggressive campaign edits on day one can halt valid outreach during testing. | Defaults to `DRY_RUN=true`, gating `Pause Conflicting Lead in Campaign` behind an explicit live-enforcement check. |
| **Observability** | Silent drops or unformatted alerts leave RevOps guessing why a lead was paused or flagged. | Produces structured collision alerts in Slack (`YOUR_SLACK_CHANNEL_NAME`) and a consolidated JSON audit report (`Build Continuity Audit Report`). |
| **Schema & Data Integrity** | Subdomains (`mail.acme.example`), uppercase emails, or free webmail (`gmail.com`) distort domain matching. | Canonicalizes emails/domains to root domains (including common two-part TLDs) and filters free consumer email domains. |
| **Failure Modes** | Stale state accumulation or clock skew across events degrades accuracy over time. | Prunes expired 30-day domain entries and 7-day idempotency keys on every evaluation pass and computes day deltas from event timestamps. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### 1. Triggers
- **`Webhook Outbound Event` (`n8n-nodes-base.webhook`)**: Receives real-time outbound send/dispatch events from Smartlead, Instantly, or an upstream router at `/webhook/outbound-thread-continuity-guard`.
- **`Scheduled Reconciliation Sweep` (`n8n-nodes-base.scheduleTrigger`)**: Runs every 15 minutes to support periodic health/reconciliation runs and keep state maintenance active even during quiet webhook windows.

### 2. Config & Normalization
- **`Normalize Event & Load Config` (`n8n-nodes-base.code`)**: Reads runtime settings from `$env` with safe defaults (`CONTINUITY_WINDOW_DAYS=30`, `DRY_RUN=true`, `MAX_BATCH_SIZE=100`), normalizes sender/prospect emails and root domains, flags free email providers, and initializes workflow static state (`recentOutreachIndex` and `idempotencyLedger`).

### 3. Validation & Data Extraction
- **`Validate Corporate Outbound Event` (`n8n-nodes-base.filter`)**: Filters out `reconcile_only` heartbeats, empty prospect addresses, and free consumer email domains (`is_free_domain === true`) so consumer mailboxes do not trigger corporate domain collisions.
- **`Historical Provider Poll Enabled?` (`n8n-nodes-base.if`)** & **`Poll Campaign History (Retry Backoff)` (`n8n-nodes-base.httpRequest`)**: Optionally queries Smartlead or Instantly campaign endpoints when `ENABLE_HISTORICAL_POLL=true`, configured with bounded timeouts (`10000ms`), retries (`maxTries: 3`, `waitBetweenTries: 2000ms`), and `continueRegularOutput` for non-fatal resilience.

### 4. Matching, Diffing & Safety Gating
- **`Evaluate 30-Day Domain Continuity` (`n8n-nodes-base.code`)**: Prunes entries older than `CONTINUITY_WINDOW_DAYS`, checks for prior touches on the same `root_domain` involving a different `prospect_email` and a different `sender_email` or `campaign_id`, calculates `days_since_prior_touch`, records the new touch, and classifies `guard_action`.
- **`Collision Detected?` (`n8n-nodes-base.if`)**: Routes colliding corporate touches into the enforcement/alerting path while sending non-colliding touches directly to the audit report.
- **`Live Enforcement Enabled (Not Dry-Run)?` (`n8n-nodes-base.if`)**: Enforces the dry-run safety gate (`DRY_RUN=false` required for live lead pause calls).

### 5. Rate Limits, Retries, Mutations & Reporting
- **`Pause Conflicting Lead in Campaign` (`n8n-nodes-base.httpRequest`)**: When `DRY_RUN=false`, sends a pause request to the target platform endpoint with retries (`3` tries, `2000ms` interval) and `continueRegularOutput`.
- **`Alert Slack on Domain Collision` (`n8n-nodes-base.slack`)**: Posts a formatted collision summary to `YOUR_SLACK_CHANNEL_NAME` using credential placeholder `YOUR_SLACK_CREDENTIAL` (`YOUR_SLACK_CREDENTIAL_ID`), prefixed with `[DRY-RUN]` when dry-run mode is active.
- **`Build Continuity Audit Report` (`n8n-nodes-base.code`)**: Aggregates evaluated events into a single summary object containing counts of evaluated events, collisions, allowed touches, and skipped duplicates.

## Prerequisites & Required Scopes / Credentials

- **n8n Runtime**: Self-hosted or cloud n8n instance supporting workflow static data (`$getWorkflowStaticData`), Code nodes (`typeVersion: 2`), Webhook/Schedule triggers, and Slack node (`typeVersion: 2.2`).
- **Slack Credential & Channel**:
  - Credential placeholder in workflow: `YOUR_SLACK_CREDENTIAL` (`YOUR_SLACK_CREDENTIAL_ID`).
  - Required bot/app scopes (when using a Slack Bot token): `chat:write` and `chat:write.public` (or invite the bot to private alert channels).
  - Target channel placeholder: `YOUR_SLACK_CHANNEL_NAME`.
- **Smartlead / Instantly API Access (Optional Live Pause / Poll)**:
  - Outbound campaign read/statistics and lead-pause permissions on your Smartlead or Instantly workspace if enabling `ENABLE_HISTORICAL_POLL=true` or `DRY_RUN=false`.
  - Configure authentication headers/credentials on the HTTP Request nodes before enabling live calls.

### Pre-Run Checklist
- [ ] Confirm `DRY_RUN=true` in your environment before importing or activating the workflow.
- [ ] Replace `YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID` and `YOUR_SLACK_CHANNEL_NAME` with your staging Slack setup.
- [ ] Verify `CONTINUITY_WINDOW_DAYS` (`30` by default) matches your outbound SLA and multi-threading policy.
- [ ] Test with synthetic domains (`example.invalid`) and test prefixes (`zzz_TEST_`) before connecting live Smartlead or Instantly webhooks.

## Quick Start & Staged Go-Live Steps

### Step 1: Import and Inspect in Dry-Run Mode
1. Copy `.env.example` to `.env` and keep `DRY_RUN=true`.
2. Import `workflow.json` into n8n.
3. Keep the workflow **Inactive** initially and bind `YOUR_SLACK_CREDENTIAL` to `Alert Slack on Domain Collision`.

### Step 2: Simulate a First Touch (Expected: No Collision)
Send a synthetic first-touch event to your test webhook URL (`https://your-n8n-instance.example/webhook/outbound-thread-continuity-guard`):

```json
{
  "event_id": "zzz_TEST_ev_001",
  "platform": "smartlead",
  "campaign_id": "cmp_alpha_01",
  "campaign_name": "Enterprise CTO Outbound",
  "sender_email": "sdr.alex@your-agency.example",
  "prospect_email": "zzz_TEST_vp.eng@acme-corp.example",
  "company_domain": "mail.acme-corp.example",
  "sent_at": "2026-12-01T06:00:00.000Z"
}
```

Expected `guard_action`: `ALLOW_CONTINUITY_OK` (`collision_detected: false`).

### Step 3: Simulate a Second Stakeholder Within 30 Days (Expected: Collision)
Send a second synthetic event targeting a different contact at `acme-corp.example` from another SDR or campaign within 30 days:

```json
{
  "event_id": "zzz_TEST_ev_002",
  "platform": "instantly",
  "campaign_id": "cmp_beta_02",
  "campaign_name": "Security Buyers Sequence",
  "sender_email": "sdr.jordan@your-agency.example",
  "prospect_email": "zzz_TEST_dir.sec@acme-corp.example",
  "company_domain": "acme-corp.example",
  "sent_at": "2026-12-01T06:30:00.000Z"
}
```

Expected `guard_action`: `DRY_RUN_ALERT_COLLISION` (`collision_detected: true`), with a `[DRY-RUN]` Slack message and no lead pause mutation.

### Step 4: Controlled Live Cutover
1. Review dry-run Slack alerts and audit reports to verify zero false positives on legitimate follow-ups.
2. Point Smartlead and Instantly outbound webhooks to `https://your-n8n-instance.example/webhook/outbound-thread-continuity-guard`.
3. Set `DRY_RUN=false` only after validating live API URLs and auth headers on `Pause Conflicting Lead in Campaign`.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `CONTINUITY_WINDOW_DAYS` | Integer | `30` | Rolling lookback window in days for detecting prior outreach to a different contact at the same root domain. |
| `DRY_RUN` | Boolean (`"true"` / `"false"`) | `"true"` | When `"true"`, flags collisions as `DRY_RUN_ALERT_COLLISION` and skips `Pause Conflicting Lead in Campaign`. |
| `ALLOW_SAME_SENDER_SAME_CAMPAIGN` | Boolean (`"true"` / `"false"`) | `"false"` | Controls whether a new prospect on the same domain from the exact same sender and campaign is exempted from collision flagging. |
| `MAX_BATCH_SIZE` | Integer | `100` | Caps the maximum number of items processed per execution batch to protect memory and runtime latency. |
| `ENABLE_HISTORICAL_POLL` | Boolean (`"true"` / `"false"`) | `"false"` | When `"true"`, calls `Poll Campaign History (Retry Backoff)` prior to continuity evaluation. |
| `SMARTLEAD_API_BASE_URL` | String (URL) | `https://api.smartlead.example/api/v1` | Base API URL used for Smartlead campaign history/pause requests. |
| `INSTANTLY_API_BASE_URL` | String (URL) | `https://api.instantly.example/api/v2` | Base API URL used for Instantly campaign analytics/pause requests. |
| `SLACK_ALERT_CHANNEL` | String | `YOUR_SLACK_CHANNEL_NAME` | Target Slack channel name or ID receiving collision notifications. |

## Data / Payload / Field / Assertion Reference

### Inbound Webhook Payload Fields

| Field | Required | Type | Description |
| --- | --- | --- | --- |
| `event_id` | Recommended | String | Unique event/message identifier; falls back to a deterministic composite key if omitted. |
| `platform` | Recommended | String | Outbound provider identifier (`"smartlead"` or `"instantly"`). |
| `campaign_id` | Recommended | String | Provider campaign or sequence identifier. |
| `campaign_name` | Optional | String | Human-readable campaign name for Slack alerts and reports. |
| `sender_email` | Recommended | String | Sending SDR inbox or `from_email` address. |
| `prospect_email` | Yes | String | Recipient prospect email address. |
| `company_domain` / `domain` | Optional | String | Optional company domain or subdomain; derived from `prospect_email` if omitted. |
| `sent_at` | Recommended | ISO-8601 String | Timestamp of outbound touch; defaults to current execution time if missing or invalid. |

### Evaluated Continuity Output Fields & Assertions

- `root_domain` (`string`): Lowercased registrable domain stripped of `www.` and subdomains (e.g., `mail.acme-corp.example` -> `acme-corp.example`).
- `is_free_domain` (`boolean`): `true` for consumer webmail providers (`gmail.com`, `outlook.com`, `yahoo.com`, etc.); filtered out before collision evaluation.
- `duplicate_event` (`boolean`): `true` when `event_id` already exists in the 7-day idempotency ledger.
- `collision_detected` (`boolean`): `true` when `!duplicate_event` and at least one prior touch within `CONTINUITY_WINDOW_DAYS` targeted a different `prospect_email` on the same `root_domain`.
- `guard_action` (`string`): One of `ALLOW_CONTINUITY_OK`, `DRY_RUN_ALERT_COLLISION`, `BLOCK_AND_ALERT_COLLISION`, or `SKIP_DUPLICATE_EVENT`.
- `days_since_prior_touch` (`number | null`): Elapsed days between `sent_at_ms` and the most recent conflicting prior touch in the window.

## Error Handling, Rate Limits & Edge Cases

- **HTTP Timeouts & 429/5xx Responses**: `Poll Campaign History (Retry Backoff)` and `Pause Conflicting Lead in Campaign` configure a `10000ms` timeout, up to `3` retries with `2000ms` wait intervals, and `onError: "continueRegularOutput"` so upstream/downstream API errors do not abort the rest of the batch.
- **Duplicate / Replayed Webhooks**: Re-sending the same `event_id` within 7 days sets `duplicate_event: true` and `guard_action: "SKIP_DUPLICATE_EVENT"`, preventing duplicate Slack spam or duplicate lead pauses.
- **Empty or Malformed Payloads**: Missing `prospect_email` or unparseable `sent_at` values are handled safely (`sent_at` falls back to current time; missing prospect emails are filtered out in `Validate Corporate Outbound Event`).
- **Free Email Domains**: Consumer addresses (`@gmail.com`, `@outlook.com`, etc.) are marked `is_free_domain: true` and excluded so unrelated individuals on shared webmail domains never trigger false corporate collisions.
- **State Retention & Bounded Growth**: `recentOutreachIndex` prunes records older than `CONTINUITY_WINDOW_DAYS` and caps stored entries per domain at `250` to prevent unbounded static-data growth.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Events are not reaching collision evaluation | `prospect_email` is empty or uses a free email domain (`gmail.com`, `yahoo.com`, etc.). | Send a corporate email address (`prospect@acme-corp.example`) and include `prospect_email` in the payload. |
| Collisions are detected in logs, but no lead is paused | `DRY_RUN` is still set to `"true"` (the safe default). | Confirm test accuracy first, then set `DRY_RUN=false` and configure valid API credentials/endpoints. |
| Slack alert node fails or skips posting | `YOUR_SLACK_CREDENTIAL` or `YOUR_SLACK_CHANNEL_NAME` has not been configured or bot lacks channel access. | Bind a valid Slack credential, verify `SLACK_ALERT_CHANNEL`, and invite the bot if posting to a private channel. |
| Repeated webhook retries create duplicate alerts | Upstream sender retries delivery without a unique `event_id` or clock drift altered fallback keys. | Pass a stable provider `event_id` / `message_id` on every outbound webhook event. |
| Historical campaign poll errors during testing | Placeholder API base URL (`https://api.smartlead.example/...`) is unreachable or `ENABLE_HISTORICAL_POLL=true` is set without auth. | Keep `ENABLE_HISTORICAL_POLL=false` for local/dry-run testing or supply a real endpoint and credentials. |

## Repository Layout

```text
n8n-outbound-multi-inbox-thread-continuity-guard/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── examples/
│   └── sample-output.md
└── workflow.json
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-outbound-multi-inbox-thread-continuity-guard`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
