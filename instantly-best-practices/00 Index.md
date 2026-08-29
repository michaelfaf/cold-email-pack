---
type: concept-pack
domain: Instantly.ai (cold email platform)
mode: field
sources: 54
---

# Instantly Pack

Field reference on Instantly.ai, a cold-email sending platform. Covers platform mechanics, API v2 for bulk lead import, and Instantly-specific deliverability. Deliberately does NOT cover: copywriting, offer strategy, or compliance — pair this pack with your own outreach copy and legal review.

## Start here
- [[Campaign Architecture Answers]] — **five questions that gate a real build (worked example: three parallel A/B campaign arms)**, answered with citations; includes the one must-test ambiguity (chaining-trigger semantics).

## Topics
- [[Campaigns and Sequences]] — anatomy, options, schedules, variants, thread-bumps
- [[Inboxes, Limits and Warmup]] — limit model, warmup mechanics, an example 4-inbox setup (all past warmup; cap 30/day/inbox = 120/day total)
- [[Leads, Import and Suppression]] — CSV + variables, statuses, dedupe, blocklist scopes, BounceShield
- [[Replies, Unibox and Subsequences]] — reply detection + failure modes, stop-on-reply scope, subsequence triggers
- [[API v2 — Lead-Sourcing Integration]] — auth, rate limits, endpoints, webhooks, the push-phase call order
- [[Deliverability Setup]] — DNS order, custom tracking domain, spintax, placement tests, current practitioner layer

Provenance: digests and raw source scrapes are not included in this pack.

## How to load this pack
> Paste this when starting a session that should use this expertise:
>
> "Load the Instantly best-practices pack from this folder. Use it as your expert knowledge on Instantly.ai. Ground your answers in it; if something falls outside it, say so. Start from 00 Index and Campaign Architecture Answers."

## Known limits
- **Chaining-trigger semantics unverified:** whether Automation Builder's "Campaign finished for lead" fires for replied-then-stopped leads is undocumented — test in-app before building on it (API-move chaining sidesteps this entirely).
- `campaign_completed` webhook granularity (per-lead vs per-campaign) undocumented — poll `FILTER_VAL_COMPLETED_NO_REPLY` instead.
- CSV per-upload row limit, exhaustive status taxonomy, Stop-for-Company cross-campaign reach, bare-reply status-sync trigger: all `[AMBIGUOUS]` in the docs.
- Vendor docs + vendor blog are the primary layer — sending-limit recommendations carry Instantly's own bias (they sell the sending); practitioner corpus cross-checks the big numbers.
- This is a snapshot in time; Instantly ships fast — re-verify before major architecture decisions.
