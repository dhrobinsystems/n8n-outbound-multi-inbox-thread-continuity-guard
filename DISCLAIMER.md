# Disclaimer & Liability Limitation

**Repository:** `n8n-outbound-multi-inbox-thread-continuity-guard`  
**Provider:** dhRobin Systems

## Educational & Architectural Demonstration Purpose

Use at your own risk. The workflows, code snippets, configuration templates, and documentation provided in this repository (`n8n-outbound-multi-inbox-thread-continuity-guard`) are provided for educational and architectural demonstration purposes only.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages (including, without limitation, lost revenue, lost prospects, damaged sender reputation, paused or misrouted outbound campaigns, data loss, or service interruption) resulting from the use, misuse, modification, or deployment of these workflows, scripts, or templates.

## Outbound Automation, Campaign Mutation, Lead Routing & Alerting Risks

Outbound sales automation, multi-inbox sequencing, and webhook-driven state guards carry inherent operational risks:

- **Unintended Campaign Pauses or Routing Changes:** Misconfigured environment flags (such as disabling `DRY_RUN` prematurely), malformed payloads, or incorrect endpoint URLs can pause active prospects unintentionally, skip valid outreach, or alter campaign state across Smartlead, Instantly, or connected CRM/sequencer tools.
- **False Positives or False Negatives:** Domain normalization edge cases, missing timestamps, clock skew, or non-standard email routing can cause legitimate multi-threaded outreach to be flagged or cause overlapping touches to be missed.
- **Rate Limits & Alert Fatigue:** High-volume webhook bursts, unthrottled polling, or misrouted alert channels can hit provider rate limits or flood Slack channels with notifications.

Always inspect execution outputs, verify write/mutation behavior, and test thoroughly in a non-production/staging environment using synthetic test data before connecting to live outbound campaigns, live CRM records, or production alerting channels.

## User Responsibility & Compliance

You are solely responsible for:

1. **Legal, Regulatory & Contractual Compliance:** Ensuring your outbound messaging, prospect processing, data retention, and team reporting comply with all applicable laws, regulations, and contracts, including data-protection and privacy frameworks (such as GDPR, CCPA, and CASL), anti-spam/electronic-communications laws, and workplace/employment rules where applicable.
2. **Platform Terms & Rate Limits:** Adhering to the terms of service, API rate limits, webhook specifications, and security requirements of n8n, Smartlead, Instantly, Slack, HubSpot, and any third-party services integrated with this workflow.
3. **Staged Testing & Operational Oversight:** Validating workflows in safe/staging environments prior to live execution and maintaining human oversight over outbound campaign actions.

## Warranty Disclaimer

All materials in this repository are provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement.