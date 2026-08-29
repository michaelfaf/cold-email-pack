# API v2 — Lead-Sourcing Integration

Instantly API v2 essentials for pushing leads from your own lead-sourcing pipeline (example: a Python + SQLite scraper) into Instantly. All from developer.instantly.ai. v2 only.

## What matters
- **Auth:** `Authorization: Bearer <API_KEY>`; granular scopes per resource (`leads:create`, `campaigns:read`, workspace `all:*`) ([auth](https://developer.instantly.ai/getting-started/authorization.md)).
- **Rate limits (workspace-wide, shared across keys):** 100 req/s, 6,000 req/min → 429. Instantly's own guidance: ~100-lead batches with ~2s between calls, a few runs/day rather than one burst ([rate limit](https://developer.instantly.ai/getting-started/rate-limit.md)).
- **Pagination:** cursor-based everywhere (`limit` ≤100 + `starting_after` from `next_starting_after`). Errors: 400/401/402/404/429.

## Core endpoints
- **Bulk add (primary write path):** `POST /api/v2/leads/add` — `campaign_id` XOR `list_id`, `leads[]` ≤**1,000/call**, per-lead `custom_variables` (flat string/number/bool/null only), `skip_if_in_workspace: true` (overrides the narrower skip flags), optional `verify_leads_on_import`, `blocklist_id` defaults to workspace blocklist. Response reconciles per row: `leads_uploaded`, `in_blocklist`, `duplicated_leads`, `skipped_count`, `invalid_email_count`, `created_leads[]` (`index` + `id`) ([bulk add](https://developer.instantly.ai/api-reference/lead/add-leads-in-bulk-to-a-campaign-or-list.md)).
- **List/search:** `POST /api/v2/leads/list` — filter by `campaign`, `contacts` (emails), and **`filter` enum**: `FILTER_VAL_COMPLETED_NO_REPLY`, `FILTER_VAL_REPLIED`, `FILTER_VAL_OPENED_NO_REPLY`, `FILTER_VAL_NO_OPENS`, `FILTER_LEAD_INTERESTED`, … ([list leads](https://developer.instantly.ai/api-reference/lead/list-leads.md)).
- **Move (the 90-day re-harvest primitive):** `POST /api/v2/leads/move` — `{campaign: <src>, filter: "FILTER_VAL_COMPLETED_NO_REPLY", to_campaign_id: <dst>, reset_interest_status: false}` → async BackgroundJob; poll `GET /api/v2/background-jobs/:id`; `job.data.moved_lead_emails` lists up to 10k moved ([move](https://developer.instantly.ai/api-reference/lead/move-leads-to-a-campaign-or-list.md)).
- **Blocklist:** `POST /api/v2/block-lists-entries/bulk-create` — `bl_values[]` ≤1,000, emails and domains mixed; `leads/add` checks the blocklist automatically ([blocklist](https://developer.instantly.ai/api-reference/blocklistentry/bulk-create-block-list-entry.md)).
- **Campaigns:** `GET /api/v2/campaigns` (status enum: 0 Draft, 1 Active, 2 Paused, 3 Completed, 4 Running Subsequences, -1 Accounts Unhealthy, -2 Bounce Protect, -99 Suspended); `POST /api/v2/campaigns` (requires `name` + `campaign_schedule`; sequences/steps/variants definable in-body); `POST /api/v2/campaigns/{id}/activate`. Pause endpoint exists per index but path unconfirmed **[AMBIGUOUS]** ([campaigns](https://developer.instantly.ai/api-reference/campaign/list-campaign.md)).
- **Interest status enum** (`lt_interest_status`, subsequence `crm_status`, webhooks): 1 Interested · 2 Meeting Booked · 3 Meeting Completed · 4 Won · 0 Out of Office · -1 Not Interested · -2 Wrong Person · -3 Lost · -4 No Show.
- **Subsequences are first-class:** `POST /api/v2/subsequences` — `conditions.lead_activity` code **91 = Campaign Completed Without Reply**, `crm_status`, `reply_contains` ([subsequences](https://developer.instantly.ai/api-reference/campaignsubsequence/create-campaign-subsequence.md)).

## Webhooks
Confirmed event names: `email_sent`, `email_opened`, **`reply_received`**, `auto_reply_received`, `link_clicked`, `email_bounced`, `lead_unsubscribed`, `account_error`, `campaign_completed`, `lead_interested`, `lead_not_interested`, `lead_neutral`, `lead_meeting_booked`, `lead_meeting_completed`, `lead_closed`, `lead_out_of_office`, `lead_wrong_person`, + custom labels verbatim ([webhook events](https://developer.instantly.ai/guides/webhook-events.md)).
⚠️ **No per-lead "finished sequence" event exists.** `campaign_completed` isn't confirmed per-lead **[AMBIGUOUS]** → poll with `FILTER_VAL_COMPLETED_NO_REPLY` for that signal instead. Webhook-create payload fields not deep-fetched **[AMBIGUOUS]**.

## Integration call order (example push phase from your own pipeline)
1. `GET /campaigns` — resolve target `campaign_id` (cache it).
2. `POST /block-lists-entries/bulk-create` — seed suppression ({{YOUR_CRM}} partners, unsubscribes) BEFORE first import.
3. `POST /leads/add` — batches ≤1,000 (practically ~100 + 2s sleep), `custom_variables` = scraped personalization fields, `skip_if_in_workspace: true`.
4. Store `created_leads[].id` ↔ your own source rows (whatever DB you use).
5. Scheduled sync job: `POST /leads/list` with `FILTER_VAL_REPLIED` (flag in your own DB) and `FILTER_VAL_COMPLETED_NO_REPLY` (re-harvest candidates).
6. Re-harvest move: `POST /leads/move` with `FILTER_VAL_COMPLETED_NO_REPLY` → cycle-2 campaign, run at whatever re-harvest interval you choose (e.g. 90 days); poll the background job.
7. Optional real-time: webhook on `reply_received`.

## Rules & gotchas
- `custom_variables` rejects nested objects/arrays — flatten before push.
- `skip_if_in_workspace` beats re-import dedupe headaches; rely on it, not on hope.
- Move with `reset_interest_status: false` so Interested/Won survive; progression status resets regardless (documented platform behavior).
- Endpoints known only from the docs index (patch/delete lead, analytics response shapes, single blocklist CRUD, webhook CRUD bodies) are marked in the digest — fetch before coding against them.

## Sources
digest-api-v2 (not included in this pack)
