# Inboxes, Limits and Warmup

## What matters
- **Two independent ceilings:** per-account daily limit (each inbox, across all its campaigns; recommended 30/day) and per-campaign daily limit (all assigned inboxes combined; recommended = accounts × 30). Neither apportions the other — both are hard caps ([limits](https://help.instantly.ai/en/articles/6248612-account-and-campaign-limits)).
- **Rotation is automatic** — assign inboxes to the campaign and Instantly distributes sends within both ceilings.
- **Warmup doesn't count against campaign limits:** 30 campaign + 10 warmup = 40/inbox/day is the recommended steady state ([Campaign Options](https://help.instantly.ai/en/articles/6222396-campaign-options)).
- **Warmup mechanics:** peer network of 4.2M+ accounts; auto-opened, ~30% auto-replied, filtered under a "Warmup" label. **Health score** = % of warmup mail landing in inbox over the last 7 days; target >90% ([health score](https://help.instantly.ai/en/articles/13939939-warmup-health-score)).
- **Readiness gate (both required):** ≥14 days warming (21 for DFY AirMail) AND health score >90% ([readiness](https://help.instantly.ai/en/articles/13938078-when-your-email-account-is-ready-for-campaigns)).

## Example: a 4-inbox setup

**4 inboxes: {{name1}}@ + {{name2}}@ on {{your-domain1.com}} and {{your-domain2.com}} — all past warmup.** Cap: **30/day/inbox = 120/day total**, reached via a per-inbox ramp of **10 → 20 → 25 → 30**.

*Historical ramp table (planning artifact from the original 3-inbox warmup, dates now past — kept for the ramp-shape reference only):*

| Date | Day (day 1 = 07-24) | Warmup volume | Cold sends per inbox | Total cold (3 inboxes) |
|---|---|---|---|---|
| now–08-06 | 9–14 | 10–20/day (auto-ramp) | **0 — don't launch** | 0 |
| 08-07–08-13 | 15–21 | 20–40/day | earliest launch, 10–20/day, only if health >90% | 30–60 |
| 08-14–08-21 | 22–29 | 40–60/day | 20–30/day | 60–90 |
| 08-22+ | 30+ | 20–30/day maintenance, forever | 30/day full | **~90/day** |

(Ramp: [30-day system](https://instantly.ai/blog/30-day-warmup-hygiene-system-for-primary-inbox/), [warmup process](https://instantly.ai/blog/email-warmup-process/); advance only while bounces <1%, complaints ~0, opens >40%.)

Example campaign settings for a 4-inbox workspace: campaign Daily Limit 120; per-inbox limit 30; use *Max New Leads* to hold Step-1 volume down during the ramp weeks. Treat 30/day/inbox as a hard cap — don't exceed it.

## How to do it
- **Warmup settings (per account):** defaults are right — increase 1/day, daily limit 10, reply rate 30%, "Disable slow warmup" UNCHECKED. Never check it on a new account ([warmup settings](https://help.instantly.ai/en/articles/7988514-warmup-settings)).
- **Slow Ramp (campaign-level, separate thing):** raises the campaign limit +2/day up to the set max — extra protection on young accounts; real-world skip-the-ramp failure = Gmail 550-5.4.5 quota errors ([GitHub issue](https://github.com/shamanic-technologies/instantly-service/issues/511)).
- **Check readiness:** Email Accounts → account → Warmup tab → "Started on" + Health Score column.
- **SISR** (Server & IP Sharding and Rotation): automatic IP-reputation rotation, Light Speed plans / large workspaces only, no toggle ([SISR](https://help.instantly.ai/en/articles/10391901-sisr-system-server-ip-sharding-and-rotation-system)).

## Rules & gotchas
- **Scale by adding inboxes, never by pushing one past 30/day** — practitioner consensus too (Jordan Platten's 3k/day = inbox fleet).
- Keep warmup running permanently after launch (20–30/day maintenance).
- Health score 0 is normal on day 1 (starts after 00:00 UTC) or after 7 idle days.
- Early health-score dips are normal and self-correct — don't react.
- Watch daily during ramp: hard bounces <1%, complaints <0.1%, opens 30–40%+.

## Sources
digest-inboxes-warmup and digest-deliverability-2026 (not included in this pack)
