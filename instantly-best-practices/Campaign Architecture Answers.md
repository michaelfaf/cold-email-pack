# Campaign Architecture Answers

Five questions that gate a real build (worked example below: three parallel A/B campaign arms), answered from Instantly's docs. Anything the docs don't state is marked, not guessed. Full mechanics live in the sibling topic files.

## 1. Can Instantly natively chain campaigns (auto-start sequence 2 when sequence 1 completes without reply)?

**Partly — with one unverified gap that must be tested before you build on it.**

- **Not a campaign-settings toggle.** A live feedback-board request for exactly this is Open/unanswered; the requester uses Zapier as a workaround ([feedback board](https://feedback.instantly.ai/p/automatically-move-leads-to-another-campaign-when-a-lead-finishes)).
- **But the native Automation Builder** has trigger **"Campaign finished for lead"** → action **"Add lead to campaign"**, with IF/branch conditions (AND/OR) on lead status ([Automations](https://help.instantly.ai/en/articles/12838955-automations)). This is the closest native mechanism to true campaign 1 → campaign 2 chaining.
- ⚠️ **THE GAP:** docs don't state whether "Campaign finished for lead" distinguishes *completed-all-steps-no-reply* from *completed-early-because-they-replied* (stop-on-reply marks leads "Completed" too). Used naively it could re-enroll repliers. **Mitigation:** wrap the action in an IF/branch checking lead status ≠ Interested/Reply-derived. **[AMBIGUOUS — verify with a live test lead before production.]**
- **Deterministic API path:** `POST /api/v2/leads/move` with `filter: "FILTER_VAL_COMPLETED_NO_REPLY"` — selects *only* completed-without-reply leads by definition, moves them to a new campaign in one call ([API](https://developer.instantly.ai/api-reference/lead/move-leads-to-a-campaign-or-list.md)). If you retire sequence-to-sequence chaining in favor of a simpler architecture, this call still works **as a periodic re-harvest primitive** (e.g. re-enrolling non-repliers into a cycle-2 campaign at a fixed interval like 90 days). See [[API v2 — Lead-Sourcing Integration]].
- **Subsequences are NOT this.** They do have an explicit "Campaign completed without reply" trigger, but a subsequence extends the *same* campaign/thread — it can't carry a new escalating offer as a distinct campaign. See [[Replies, Unibox and Subsequences]].

**Example architecture:** skip Automation Builder chaining entirely and run three parallel A/B campaign arms instead (one campaign per arm × segment; each lead gets one arm, 5 emails over ~9 days in one thread). Use the API move on `FILTER_VAL_COMPLETED_NO_REPLY` purely as a periodic re-harvest step (e.g. re-enrolling non-repliers into a cycle-2 campaign every 90 days).

## 2. Can a follow-up send as a REPLY in the same thread (a "bump")?

**Yes — leave the subject line empty on Step 2+.** Empty subject = threads onto the previous email; typing any subject starts a new thread (applies per variant too — a variant with a changed subject breaks the thread just for that variant). ([Campaign setup guide](https://help.instantly.ai/en/articles/6386134-how-to-create-a-campaign-complete-setup-guide), [A/Z variants](https://help.instantly.ai/en/articles/6661549-a-z-testing-how-to-create-email-variants)) This is the standard way to keep a sequence in one thread (a "bump").

## 3. When a lead replies, what exactly stops?

**Natively: that campaign only.** "Stop sending emails on reply" is a per-campaign Options setting, default ON ([Campaign Options](https://help.instantly.ai/en/articles/6222396-campaign-options)).

Cross-campaign propagation exists only as a side effect: **Global Lead Status Sync** (default ON) shares a lead's *status* across campaigns — so a reply that gets a status label (via AI auto-tagging, default ON) propagates and "may result in leads not being contacted" in other campaigns ([troubleshooting guide](https://help.instantly.ai/en/articles/5975337-campaign-not-sending-complete-troubleshooting-guide)). The docs frame this as a status mechanism, not a guaranteed workspace-wide stop — **[AMBIGUOUS whether a bare reply with no status label triggers it]**.

**To GUARANTEE a replied lead never re-enters at the 90-day re-harvest (belt + suspenders):**
1. **Blocklist** — checked at upload AND ongoing, retroactive, workspace-wide; use **AI Blocklist Triggers** to auto-blocklist on reply-derived status ([stop sending to specific leads](https://help.instantly.ai/en/articles/7913412-how-to-stop-sending-to-specific-leads)).
2. **Filter when building the next audience** — UI status filter, or API `filter: FILTER_VAL_COMPLETED_NO_REPLY` (repliers excluded by definition).
3. **Never move/re-upload a replied lead** — moving resets it to Step 1 and wipes "Reply Received"; documented failure mode, twice over ([why follow-ups still send](https://help.instantly.ai/en/articles/13886841-why-follow-ups-are-still-sending-to-leads-who-replied), [move/copy leads](https://help.instantly.ai/en/articles/6750176-how-to-move-and-copy-leads)).
4. Keep Global Lead Status Sync + AI tagging ON (defaults).

Reply-detection blind spots (reply from a different address, forwarding, unconnected reply-to) are the other half — see [[Replies, Unibox and Subsequences]]. **Example fix:** removing a custom reply-to address so replies land at the sending mailbox (where Instantly detects them natively), forwarded onward, with the sender replying via send-as from their main inbox — closes the undetected-reply failure mode above.

## 4. How do sending limits work across multiple inboxes, and what's safe?

Two independent ceilings: each account's daily limit (recommended 30/day) AND the campaign's daily limit (recommended = accounts × 30 → **120/day for a 4-inbox workspace**); rotation across inboxes is automatic ([limits](https://help.instantly.ai/en/articles/6248612-account-and-campaign-limits)). Warmup emails don't count against campaign limits (30 + 10 warmup = 40 total/inbox/day).

**Example inboxes:** 4 inboxes — {{name1}}@ + {{name2}}@ on {{your-domain1.com}} and {{your-domain2.com}} — **all past warmup** and past Instantly's readiness gate (**≥14 days warmup AND health score >90%**, [readiness](https://help.instantly.ai/en/articles/13938078-when-your-email-account-is-ready-for-campaigns)). Cap: **30/day/inbox = 120/day total**, reached via a per-inbox ramp of 10 → 20 → 25 → 30 ([30-day system](https://instantly.ai/blog/30-day-warmup-hygiene-system-for-primary-inbox/)). Don't push any inbox past 30/day — scale by adding inboxes. Keep warmup running forever (20–30/day maintenance). Full table: [[Inboxes, Limits and Warmup]].

## 5. How do you bulk-add leads with custom variables?

- **CSV:** Leads tab → upload → auto-mapped columns (Email mandatory; unmapped columns become Custom Variables, name = column header, case-sensitive) → workspace dedupe checkbox (default ON) → optional verification → `{{columnName}}` in copy ([import](https://help.instantly.ai/en/articles/6254215), [variables](https://help.instantly.ai/en/articles/6135930)).
- **API (bulk-import path):** `POST /api/v2/leads/add` — up to **1,000 leads/call**, `custom_variables` object per lead (flat values only), `skip_if_in_workspace: true`, optional `verify_leads_on_import`; response reconciles per-row ([API](https://developer.instantly.ai/api-reference/lead/add-leads-in-bulk-to-a-campaign-or-list.md)). Details: [[API v2 — Lead-Sourcing Integration]].

## Pre-launch checklist (campaign 1)

Everything below is doc-sourced in the topic files; this is just the one-place list.

- [ ] DNS verified on all sending domains via "Test domain setup" (SPF + DKIM live ≥48h before DMARC) — [[Deliverability Setup]]
- [ ] Custom Tracking Domain (`inst` CNAME → `prox.itrackly.com`) showing "CNAME Verified" on every account **before** enabling any tracking — [[Deliverability Setup]]
- [ ] Reply-to: if you use a custom reply-to, confirm replies still land where Instantly can detect them (native detection at the sending mailbox is simplest) — [[Replies, Unibox and Subsequences]]
- [ ] Blocklist seeded ({{YOUR_CRM}} Active partners + unsubscribes) via UI or `block-lists-entries/bulk-create` — [[Leads, Import and Suppression]]
- [ ] AI Blocklist Triggers on reply-derived statuses configured; Global Lead Status Sync + AI tagging left ON (defaults)
- [x] All 4 inboxes past the readiness gate: ≥14 days warming AND health >90% (example: all past warmup)
- [ ] Campaign Options: stop-on-reply ON · daily limit = inboxes × 30 (example: 4 inboxes = 120) · Max New Leads set for ramp · first email text-only · unsubscribe header ON · **no end date**
- [ ] Steps 2+ subject lines empty (thread bumps)
- [ ] Inbox Placement automated test running, auto-pause threshold set
- [ ] Before the first 90-day re-harvest: run the replied-lead test on the API move (proves repliers are excluded)

---
*Built from Instantly Help Center + developer docs. Digest backstop: digest-replies-chaining, digest-inboxes-warmup, digest-api-v2, digest-campaign-anatomy, digest-lead-lifecycle (not included in this pack).*
