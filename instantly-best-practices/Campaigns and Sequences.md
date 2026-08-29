# Campaigns and Sequences

## What matters
- **Hierarchy:** Campaign → one sequence → steps (emails) → variants (A/Z, up to 26 per step). Each lead advances on its own timeline.
- **Threading is subject-line-driven:** Step 1 needs a subject; leaving Step 2+ blank sends as a reply in the same thread (a "bump"). Any typed subject — including on a single variant — breaks the thread for that path. ([setup guide](https://help.instantly.ai/en/articles/6386134-how-to-create-a-campaign-complete-setup-guide))
- **Campaign statuses:** Draft → Active → Paused / Completed. An end date force-completes ALL remaining leads on that date, even mid-sequence ([start/end date](https://help.instantly.ai/en/articles/6756707-campaign-start-end-date)).

## How to do it
- **Step delays:** "Send next message in X days/hours/minutes," counted per lead from the previous step's send; calendar days include weekends, and sends outside the schedule window queue to the next window ([wait time](https://help.instantly.ai/en/articles/7916860-time-to-wait-between-steps)). Minimum 1 minute — never 0. Example cadence: 5 touches per burst — E1 → +5h → D3 → D5 → D8.
- **Schedule tab:** sending days + time window, in the lead's timezone; applies campaign-wide. **Example: Monday–Friday only, 7am–3pm in the recipient timezone.**
- **Key Options (Options tab):**
  - *Stop sending emails on reply* — default ON, keep ON. Not retroactive if it was ever off.
  - *Daily Limit* — campaign-wide cap across all assigned inboxes; set = accounts × 30.
  - *Max New Leads* — caps Step-1 sends/day, decoupling new prospecting from follow-up volume (useful for a controlled ramp).
  - *Delivery Optimization* — "Send first email as text-only" (Step 1 text-only, follow-ups keep HTML) or full text-only (kills open tracking entirely).
  - *Time gaps* — default 9 min minimum + 5 min random between sends per account; leave defaults.
  - *Stop Campaign for Company on Reply* — one reply at a domain marks all that domain's leads in the campaign Completed (auto-replies don't trigger it). Cross-campaign reach **[AMBIGUOUS — docs don't state]**.
  - *Insert Unsubscribe Link Header* — one-click list-unsubscribe header for compliance.
  - *Provider Matching / ESP Routing* — Gmail→Gmail etc.; needs ≥1 account per provider, so irrelevant if you're sending from a small, same-provider inbox pool.
  ([Campaign Options](https://help.instantly.ai/en/articles/6222396-campaign-options))
- **A/Z variants:** random assignment per step (no A-to-A matching across steps); keep subjects identical across variants to preserve threading; *Auto optimize* can kill underperformers by reply/open/click rate; judge on ≥3 months of data ([A/Z testing](https://help.instantly.ai/en/articles/6661549-a-z-testing-how-to-create-email-variants)).

## Rules & gotchas
- Open rate = opens ÷ *sequences started* (Step-1 sends only), not total sends.
- Global Advanced Deliverability settings silently override campaign-level tracking options.
- Don't set an end date on your sequences — it would mark unfinished leads Completed and pollute the "completed without reply" pool that feeds the 90-day re-harvest.
- Max steps / lead-count / body-length limits: **[AMBIGUOUS — docs don't state]**.

## Sources
digest-campaign-anatomy and digest-replies-chaining (not included in this pack)
