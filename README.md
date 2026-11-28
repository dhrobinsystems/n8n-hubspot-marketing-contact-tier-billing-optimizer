# n8n-hubspot-marketing-contact-tier-billing-optimizer

Audits HubSpot Marketing Contact counts ahead of monthly billing cutoffs—identifying unengaged, bounced, or disqualified contacts to flip to non-marketing status before tier overage charges trigger.

```text
Scheduled / Manual / Webhook Trigger
  └─► Normalize Tier Audit Config (dry_run: true default, tier cap + safety buffer, stale & bounce rules)
        └─► Search Marketable Contacts (POST /crm/v3/objects/contacts/search where hs_marketable_status = true)
              └─► Evaluate Tier Candidates (hard bounce, disqualified status, stale activity, protected domains)
                    ├─► [dry_run = true or 0 eligible] ─► Final Tier Audit Summary
                    └─► [dry_run = false and >0 eligible] ─► Build Update Batches ─► Iterate Update Batches ─► Batch Update Non-Marketing Status (POST /crm/v3/objects/contacts/batch/update) ─► Final Tier Audit Summary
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
- [Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

## Why This Design

HubSpot marketing contact tiers scale in discrete blocks, so a sudden accumulation of dead email addresses, unengaged records, or disqualified leads right before a billing cutoff can push a portal above its tier cap and trigger avoidable overage charges. Conversely, running unguarded bulk scripts against live contacts can flip active prospects, paying customers, or key partner domains to non-marketing status right before campaigns or lifecycle workflows run.

| Engineering Concern | Naive / Manual Approach | How This Architecture Handles It |
| :--- | :--- | :--- |
| **Reliability** | Manual exports or one-off scripts get skipped during busy month-end cycles or fail mid-run on unexpected nulls. | Combines schedule, manual, and webhook triggers with defensive normalization, safe numeric bounds, and `continueOnFail: true` on HubSpot API calls. |
| **Idempotency** | Re-running a cleanup script may re-process contacts or overwrite statuses with inconsistent values. | Queries contacts currently marked `hs_marketable_status = "true"` and sets a deterministic `target_non_marketing_value` (`"false"` by default), making repeated runs converge safely. |
| **Safety Gates** | Scripts that mutate `hs_marketable_status` immediately risk accidental bulk changes to active contacts. | Defaults to `dry_run: true`, excludes `protected_email_domains`, enforces `max_candidates_per_run`, and requires both `dry_run === false` and `eligible_count > 0` at `Is Live Write Enabled?`. |
| **Observability** | Ad-hoc scripts leave RevOps and Finance guessing why counts changed or which batch failed. | Returns structured counters (`current_marketable_count`, `effective_target_cap`, `eligible_count`, `updated_contacts_count`, `succeeded_batches`, `failed_batches_count`), candidate reasons, and a `markdown_report`. |
| **Schema & Data Integrity** | Hardcoded property assumptions or unparsed dates can throw runtime errors on incomplete CRM records. | Checks property existence and types safely, parses timestamps with `Date.parse` and `Number.isNaN` guards, and structures batch updates in standard HubSpot `[{ id, properties: { hs_marketable_status } }]` format. |
| **Failure Modes** | A single 429 or 400 batch response can abort the run before reporting or remaining batches. | Splits updates into `update_batch_size` chunks processed sequentially via `SplitInBatches` (`batchSize: 1`) and captures per-batch errors in `batch_errors`. |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

```mermaid
flowchart TD
    T1["Scheduled Billing Audit Trigger"] --> NC["Normalize Tier Audit Config"]
    T2["Manual Trigger"] --> NC
    T3["Webhook Trigger"] --> NC
    NC --> SC["Search Marketable Contacts"]
    SC --> EC["Evaluate Tier Candidates"]
    EC --> LG["Is Live Write Enabled?"]
    LG -->|No: Dry Run or Zero Candidates| FS["Final Tier Audit Summary"]
    LG -->|Yes: Live Write & Eligible Candidates| BB["Build Update Batches"]
    BB --> IB["Iterate Update Batches"]
    IB -->|Next Batch| BU["Batch Update Non-Marketing Status"]
    BU --> IB
    IB -->|All Batches Complete| FS
```

### Detailed Stage Breakdown

1. **Triggers (`Scheduled Billing Audit Trigger`, `Manual Trigger`, `Webhook Trigger`)**
   - **Scheduled Billing Audit Trigger:** Runs on a 24-hour interval by default so teams can schedule recurring pre-cutoff audits in n8n.
   - **Manual Trigger:** Allows operators to execute an on-demand audit and inspect every node's input/output directly inside the n8n workflow canvas.
   - **Webhook Trigger:** Listens on `POST /webhook/hubspot-marketing-contact-tier-optimizer` (`responseMode: "lastNode"`) so external schedulers, monitoring jobs, or RevOps tools can pass custom run parameters via JSON body.

2. **Configuration & Normalization (`Normalize Tier Audit Config`)**
   - Extracts configuration from `$input.first().json.body || $input.first().json || {}`.
   - Applies safe defaults (`dry_run: true`, `marketing_contact_tier_limit: 10000`, `overage_safety_buffer_pct: 5`, `inactive_days_threshold: 180`, `update_batch_size: 25`, `max_candidates_per_run: 250`, `target_non_marketing_value: "false"`).
   - Clamps numeric parameters to safe operational bounds (`tierLimit >= 100`, `overageBufferPct` between `0` and `50`, `inactiveDaysThreshold >= 7`, `update_batch_size` between `1` and `100`, `max_candidates_per_run` between `1` and `2000`).
   - Normalizes `disqualified_lead_statuses` to uppercase strings and `protected_email_domains` to lowercase domains without a leading `@`.
   - Computes `effective_target_cap` and `stale_cutoff_ms` relative to `billing_cutoff_iso`.

3. **Data Fetching & Extraction (`Search Marketable Contacts`)**
   - Sends `POST https://api.hubapi.com/crm/v3/objects/contacts/search` using `YOUR_HUBSPOT_CREDENTIAL`.
   - Filters for contacts where `hs_marketable_status` equals `"true"` and requests `email`, `firstname`, `lastname`, `hs_marketable_status`, `hs_email_bounce`, `hs_email_hard_bounce_reason`, `hs_lead_status`, `notes_last_updated`, `lastmodifieddate`, and `createdate`.
   - Uses `continueOnFail: true` so API errors flow into evaluation for structured error reporting.

4. **Validation, Diffing & Candidate Matching (`Evaluate Tier Candidates`)**
   - If `Search Marketable Contacts` returned an `error`, emits `audit_error: true` with a diagnostic `markdown_report`.
   - Otherwise, calculates `current_marketable_count` and `estimated_overage_above_target`.
   - Iterates through returned contacts, skips any contact whose email domain is in `protected_email_domains` (incrementing `skipped_protected_count`), and evaluates three candidate rules:
     - Hard bounce (`HARD_BOUNCE`)
     - Disqualified lead status (`DISQUALIFIED_STATUS:<STATUS>`)
     - Inactivity beyond `inactive_days_threshold` (`UNENGAGED_OVER_<N>D`)
   - Truncates matched candidates to `max_candidates_per_run`, computes `projected_marketable_count`, and formats a Markdown report (`markdown_report`).

5. **Safety Gate, Batching & Rate-Limit Control (`Is Live Write Enabled?`, `Build Update Batches`, `Iterate Update Batches`, `Batch Update Non-Marketing Status`)**
   - **Is Live Write Enabled?:** Checks that `dry_run === false` AND `eligible_count > 0`. If either condition is false, routes directly to `Final Tier Audit Summary` without calling the batch update endpoint.
   - **Build Update Batches:** Groups `eligible_contacts` into chunks of `update_batch_size`, formatting each item as `{ id, properties: { hs_marketable_status: target_hs_marketable_status } }`.
   - **Iterate Update Batches & Batch Update Non-Marketing Status:** Uses `SplitInBatches` (`batchSize: 1`) to send one batch at a time to `POST https://api.hubapi.com/crm/v3/objects/contacts/batch/update` with `continueOnFail: true`.

6. **Reporting & Final Output (`Final Tier Audit Summary`)**
   - Merges the audit payload with batch execution metrics (`mode`, `updated_contacts_count`, `succeeded_batches`, `failed_batches_count`, and `batch_errors`).

## Prerequisites & Required Scopes / Credentials

- **n8n Instance:** Self-hosted or cloud n8n instance with `executionOrder: "v1"` and built-in nodes (`Schedule Trigger`, `Manual Trigger`, `Webhook`, `Code`, `HTTP Request`, `If`, `SplitInBatches`).
- **HubSpot Private App Credential (`YOUR_HUBSPOT_CREDENTIAL`):** Configure a HubSpot App Token credential in n8n with:
  - `crm.objects.contacts.read` (required to search marketable contacts and read bounce, status, and activity properties)
  - `crm.objects.contacts.write` (required when `dry_run: false` to batch-update `hs_marketable_status`)
- **Pre-Run Checklist:**
  - Verify your HubSpot portal uses `hs_marketable_status` and that your plan/tier supports programmatic updates to `hs_marketable_status`.
  - Confirm `disqualified_lead_statuses` matches your internal `hs_lead_status` values.
  - Add internal, partner, or critical customer domains to `protected_email_domains` before running live updates.
  - Start with `dry_run: true` in a non-production or staging environment first.

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Configure Credentials
1. Import `workflow.json` into your n8n instance.
2. Open **Search Marketable Contacts** and **Batch Update Non-Marketing Status**, and select your HubSpot credential (`YOUR_HUBSPOT_CREDENTIAL`).

### Stage 2: Dry-Run Audit (`dry_run: true`)
Run **Manual Trigger** or send a `POST` request to `https://your-n8n-instance.example/webhook/hubspot-marketing-contact-tier-optimizer` with `dry_run: true` (the default):

```json
{
  "dry_run": true,
  "marketing_contact_tier_limit": 10000,
  "overage_safety_buffer_pct": 5,
  "inactive_days_threshold": 180,
  "disqualified_lead_statuses": ["UNQUALIFIED", "BAD_DATA", "DISQUALIFIED", "CHURNED"],
  "protected_email_domains": ["example.org"],
  "update_batch_size": 25,
  "max_candidates_per_run": 100
}
```

Inspect `Evaluate Tier Candidates` and `Final Tier Audit Summary` to review `current_marketable_count`, `effective_target_cap`, `eligible_count`, `eligible_contacts`, and `markdown_report` before any writes occur.

### Stage 3: Controlled Small-Batch Live Test (`dry_run: false`)
Once dry-run results match expectations, run a small bounded live batch against a limited number of candidates:

```json
{
  "dry_run": false,
  "update_batch_size": 10,
  "max_candidates_per_run": 10
}
```

Verify in HubSpot that the targeted contacts were updated to non-marketing status and check `succeeded_batches` and `failed_batches_count`.

### Stage 4: Pre-Cutoff Scheduled Automation
Adjust `update_batch_size`, `max_candidates_per_run`, and **Scheduled Billing Audit Trigger** timing to fit your monthly billing cutoff window, then activate the workflow.

## Configuration / Environment Variables & Parameters

| Parameter / Env Var | Type | Default | Range / Behavior |
| :--- | :--- | :--- | :--- |
| `dry_run` / `DRY_RUN` | `boolean` | `true` | Prevents HubSpot writes when `true`; must be `false` (and `eligible_count > 0`) to trigger batch updates. |
| `marketing_contact_tier_limit` / `MARKETING_CONTACT_TIER_LIMIT` | `number` | `10000` | Contracted HubSpot marketing contact tier limit (clamped to `>= 100`). |
| `overage_safety_buffer_pct` / `OVERAGE_SAFETY_BUFFER_PCT` | `number` | `5` | Safety margin percentage below tier limit (clamped to `0`–`50`). |
| `inactive_days_threshold` / `INACTIVE_DAYS_THRESHOLD` | `number` | `180` | Days of inactivity before `billing_cutoff_iso` that flags a contact as stale (clamped to `>= 7`). |
| `disqualified_lead_statuses` | `string[]` | `["UNQUALIFIED", "BAD_DATA", "DISQUALIFIED", "CHURNED"]` | Uppercase `hs_lead_status` values that mark a contact as disqualified. |
| `protected_email_domains` | `string[]` | `["example.org"]` | Lowercase domains excluded from candidate selection (leading `@` is stripped). |
| `update_batch_size` / `UPDATE_BATCH_SIZE` | `number` | `25` | Contacts per HubSpot `/batch/update` request (clamped to `1`–`100`). |
| `max_candidates_per_run` / `MAX_CANDIDATES_PER_RUN` | `number` | `250` | Maximum eligible contacts included per run (clamped to `1`–`2000`). |
| `billing_cutoff_iso` | `string` | Current ISO date | Reference timestamp used to compute `stale_cutoff_ms` (`billingCutoff - inactiveDaysThreshold * 86400000`). |
| `target_non_marketing_value` | `string` | `"false"` | Value written to `hs_marketable_status` when updating eligible contacts. |

## Data / Payload / Field / Assertion Reference

### HubSpot Contact Search Request
`Search Marketable Contacts` posts to `https://api.hubapi.com/crm/v3/objects/contacts/search`:

```json
{
  "filterGroups": [
    {
      "filters": [
        {
          "propertyName": "hs_marketable_status",
          "operator": "EQ",
          "value": "true"
        }
      ]
    }
  ],
  "properties": [
    "email",
    "firstname",
    "lastname",
    "hs_marketable_status",
    "hs_email_bounce",
    "hs_email_hard_bounce_reason",
    "hs_lead_status",
    "notes_last_updated",
    "lastmodifieddate",
    "createdate"
  ],
  "limit": 200
}
```

### Candidate Assertion Rules
A contact currently returned with `hs_marketable_status = "true"` is evaluated in order:
1. **Protected Domain Check:** If the email domain (lowercase, after `@`) is in `protected_email_domains`, the contact is skipped and `skipped_protected_count` increments.
2. **Hard Bounce Rule (`HARD_BOUNCE`):** Matches if `hs_email_bounce` (lowercased) is `"true"` or `"1"`, or `hs_email_hard_bounce_reason` is non-empty after trimming.
3. **Disqualified Status Rule (`DISQUALIFIED_STATUS:<STATUS>`):** Matches if trimmed uppercase `hs_lead_status` is present in `disqualified_lead_statuses`.
4. **Stale Activity Rule (`UNENGAGED_OVER_<N>D`):** Inspects `notes_last_updated`, `lastmodifieddate`, or `createdate` (first non-empty value), parses via `Date.parse`, and matches if valid and `< stale_cutoff_ms`.

### Final Summary Output Schema
```json
{
  "audit_error": false,
  "mode": "DRY_RUN",
  "dry_run": true,
  "marketing_contact_tier_limit": 10000,
  "overage_safety_buffer_pct": 5,
  "effective_target_cap": 9500,
  "current_marketable_count": 9640,
  "estimated_overage_above_target": 140,
  "eligible_count": 3,
  "eligible_contacts": [
    {
      "id": "YOUR_SAMPLE_CONTACT_ID_1",
      "email": "zzz_test_bounced_001@example.invalid",
      "reasons": ["HARD_BOUNCE"],
      "current_hs_marketable_status": "true",
      "target_hs_marketable_status": "false"
    }
  ],
  "skipped_protected_count": 1,
  "projected_marketable_count": 9640,
  "updated_contacts_count": 0,
  "succeeded_batches": 0,
  "failed_batches_count": 0,
  "batch_errors": [],
  "markdown_report": "# HubSpot Marketing Tier Billing Audit (DRY_RUN)..."
}
```

## Error Handling, Rate Limits & Edge Cases

- **Search API Failures:** When `Search Marketable Contacts` returns an error payload, `Evaluate Tier Candidates` sets `audit_error: true` and populates `error_message` and `markdown_report` cleanly.
- **Partial Batch Failures:** `Batch Update Non-Marketing Status` sets `continueOnFail: true`. If one batch fails, remaining batches still execute, `failed_batches_count` and `batch_errors` record the failure, and `updated_contacts_count` adjusts downward based on `failed_batches_count * update_batch_size` (clamped at `0`).
- **Rate Limits & Concurrency:** `SplitInBatches` with `batchSize: 1` executes batch updates sequentially rather than in parallel bursts, while `update_batch_size` (default `25`, max `100`) keeps each payload compact.
- **Missing or Unparseable Timestamps:** If `notes_last_updated`, `lastmodifieddate`, and `createdate` are missing or unparseable (`Number.isNaN(activityMs)`), the inactivity rule is safely skipped without throwing an error.
- **Zero Eligible Candidates:** When `eligible_count === 0`, `Is Live Write Enabled?` bypasses batch creation and outputs a clean zero-change summary.

## Troubleshooting

| Symptom | Cause / Fix |
| :--- | :--- |
| `mode` is `"DRY_RUN"` and no records are updated | `dry_run` defaults to `true`. Set `"dry_run": false` in the webhook/manual payload once you have verified the dry-run report. |
| `audit_error` is `true` on contact search | Verify `YOUR_HUBSPOT_CREDENTIAL` is valid and has the `crm.objects.contacts.read` scope enabled. |
| `Batch Update Non-Marketing Status` fails with `403` | Confirm `YOUR_HUBSPOT_CREDENTIAL` has `crm.objects.contacts.write` and your portal permits updating `hs_marketable_status`. |
| Expected inactive contacts are not flagged | Verify `inactive_days_threshold` and confirm `notes_last_updated`, `lastmodifieddate`, or `createdate` are populated on those contacts. |
| Important contacts were marked eligible | Add their domain to `protected_email_domains` or adjust `disqualified_lead_statuses` and `inactive_days_threshold`. |

## Repository Layout

```text
n8n-hubspot-marketing-contact-tier-billing-optimizer/
├── workflow.json
├── README.md
├── DISCLAIMER.md
├── LICENSE
├── CHANGELOG.md
├── .env.example
├── .gitignore
└── examples/
    └── sample-output.md
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-marketing-contact-tier-billing-optimizer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
