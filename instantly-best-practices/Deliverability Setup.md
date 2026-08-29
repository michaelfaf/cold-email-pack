# Deliverability Setup (Instantly-specific)

Platform-specific setup only. Fundamentals (domain architecture, auth theory, metrics targets) already live in "Deliverability and Domains" and "What Good Looks Like" (not included in this pack) — this file doesn't repeat them.

## What matters
- **Instantly doesn't send your mail — your provider does.** DNS lives at the registrar, not in Instantly. All four records required: MX, SPF, DKIM, DMARC. Sequence matters: SPF + DKIM first, **let them authenticate ~48h, then add DMARC** (`v=DMARC1; p=none; rua=mailto:…` at `_dmarc.domain`) ([DNS setup](https://help.instantly.ai/en/articles/6222192-how-to-set-up-dns-records-mx-spf-dkim-dmarc-and-domain-forwarding)). Verify with "Test domain setup" in the Email Accounts dashboard.
- **Custom Tracking Domain (CTD) before any tracking is enabled.** Default tracking URLs are shared across all Instantly customers — pooled reputation, one bad actor hurts everyone. CNAME: host **exactly `inst`** → `prox.itrackly.com`, wait for propagation (24–72h), enable per account with `inst.yourdomain.com`, confirm "CNAME Verified" ([CTD](https://help.instantly.ai/en/articles/6984188-custom-tracking-domain-ctd)). New/experimental domains → separate CTD per sending domain to contain spillover.
- **Tracking is a trade.** Open tracking = HTML pixel; text-only kills it. 2026 practitioner lean: judge on positive-reply rate, not opens. Reasonable default: "Send first email as text-only" ON, open tracking on follow-ups only, always behind the CTD — unless you're running a subject-line A/B test, in which case turn opens ON for the test window and revisit after.

## How to do it
- **Spintax:** `{{RANDOM |option1 | option2 | option3}}`, composable with variables; AI Spintax Writer generates it (AI Tools in the sequence editor) — always preview ([AI Spintax Writer](https://help.instantly.ai/en/articles/9728272-ai-spintax-writer)). Light-touch use in bumps keeps volume templates from looking identical; don't let it mangle your brand voice.
- **Inbox Placement tests:** automated recurring tests across providers/regions; spam-filter score >5 = landing in spam; 94-blacklist monitor; can auto-pause a mailbox if placement drops below a threshold — set that automation up before launch ([inbox placement](https://help.instantly.ai/en/articles/10258482-inbox-placement-automated-tests)). Note: spintax/variables unsupported inside tests.
- **Deliverability AI Agent** (Hyper Growth+): 24h-cycle audit of DNS, blocklists, warmup momentum, copy health, complaints; use it if your plan tier includes it ([AI agent](https://help.instantly.ai/en/articles/15549574-deliverability-ai-agent)).
- **Low-open diagnostic order** (Instantly's): tracking actually on → DNS verified → no generic sender names → domain resolves to a live site → ≥2 weeks warmup → CTD → list verified → simple subject, no images/links in Step 1 → ≤30/day/account, default 9+5-min gaps ([low open rate](https://help.instantly.ai/en/articles/6207293-what-to-do-if-your-open-rate-is-low)).

## Current practitioner layer (last-30-days corpus, attributed)
- Volume comes from inbox fleets, never from pushing per-inbox limits — Jordan Platten (YouTube) runs 3,000+/day that way.
- Skipping slow ramp on fresh Google inboxes → hard Gmail 550-5.4.5 quota bounces; fixed in production by forcing `enable_slow_ramp:true` — KevinLourd ([GitHub #511](https://github.com/shamanic-technologies/instantly-service/issues/511)).
- Same-thread bumps for the first 2–3 touches, new thread later — ReviewMyEmails; a reasonable default bump design.
- AI-written subject lines "all sounded the same and lost" vs. human-written — r/Emailmarketing test. Human-written voice wins; keep AI out of subjects.
- Cold email is "a distribution game now" — MichLieben (X); consistent with a many-inboxes, quality-list posture.

## The 3 steps most setups miss (doc-backed)
1. CTD not enabled before launch (pooled reputation).
2. DMARC added same-day instead of after the 48h SPF/DKIM window.
3. Slow ramp disabled/skipped on fresh accounts.

## Sources
digest-deliverability-2026 and digest-inboxes-warmup (not included in this pack)
