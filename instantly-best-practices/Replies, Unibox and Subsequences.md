# Replies, Unibox and Subsequences

## What matters
- **Reply detection is mailbox-polling, not magic.** Instantly checks the sending inbox for replies; anything that hides the reply from that inbox breaks stop-on-reply. Detection latency is real: "a few minutes to a couple of hours" ([Unibox troubleshooting](https://help.instantly.ai/en/articles/6248525-why-replies-aren-t-showing-in-unibox)).
- **Unibox folders:** *Primary* = replies matched to a known lead (these trigger stop logic). *Others* = unknown senders, replies from a different address, deleted leads — these DON'T stop anything until manually linked via **Attach Lead** ([Unibox V2](https://help.instantly.ai/en/articles/8797578-unibox-v2)).
- **A reply becomes automation fuel only when it becomes a *status*.** AI auto-tagging ("Automatically tag lead status in replies", default ON: Interested / Not interested / Out of Office) turns reply → status; status then drives Global Lead Status Sync, subsequences, and AI Blocklist Triggers ([AI reply labels](https://help.instantly.ai/en/articles/9712488-ai-custom-reply-labels)).

## Documented causes of "they replied but still got a follow-up"
([why follow-ups still send](https://help.instantly.ai/en/articles/13886841-why-follow-ups-are-still-sending-to-leads-who-replied))
1. Stop-on-reply was off (re-enabling is not retroactive).
2. Lead was moved or re-uploaded after replying → restarts at Step 1.
3. A subsequence fired — that's by design; subsequences deliberately mail repliers.
4. Reply never detected: different sender address / forwarded away without keeping a copy / reply-to address not connected to the workspace / auto-replies not saved / sending account paused / Gmail labels or CRM auto-archive grabbed it first.

**Prevention checklist:** stop-on-reply ON · never move replied leads · know your live subsequences · enable "Save non-Instantly emails in Unibox" and sweep the Others folder, Attach Lead as needed · if using a custom reply-to, confirm it doesn't break native reply detection · no mailbox rules on lead threads · accounts stay connected.

## Subsequences (Hyper Growth+ plans)
([Subsequences](https://help.instantly.ai/en/articles/7251329-subsequences))
- Triggers: **status-based** (Interested, Not Interested, Out of Office, Wrong Person, Meeting Booked… + custom), **activity-based** (Link clicks · Email opened · **Campaign completed without reply**), **keyword/phrase in reply** (semicolon-separated; use exact phrases — "interested" matches inside "not interested").
- A subsequence lives inside its parent campaign: same inboxes, same thread if subject left blank, inherits the daily limit (overridable). It is a *branch*, not a new campaign.
- Only fires for leads that hit the trigger **after** launch; pre-existing leads need a manual "Move to subsequence."
- Good uses: auto-send more info on "Interested"; ask "Wrong Person" for the right contact. Not for the re-harvest — that's a new cycle via the API move.

## Cross-campaign behavior
- **Global Lead Status Sync** (Preferences, default ON): the same lead shares one status across campaigns — a status set in campaign 1 propagates and "may result in leads not being contacted" in campaigns 2/3 ([troubleshooting](https://help.instantly.ai/en/articles/5975337-campaign-not-sending-complete-troubleshooting-guide)). Keep ON. Whether a bare un-labeled reply triggers it: **[AMBIGUOUS — docs don't state]**.
- **Stop Campaign for Company on Reply:** one reply from a domain completes all that domain's leads in the campaign. Whether it reaches other campaigns: **[AMBIGUOUS]**. Relevant if you often have several contacts per target company — decide per campaign whether one reply should silence the whole company.
- Full stop-guarantee stack: [[Campaign Architecture Answers]] §3.

## Rules & gotchas
- One-way sync: Unibox read/delete doesn't touch the real mailbox.
- "Update existing lead labels with AI" is OFF by default — AI won't overwrite a manual label unless you allow it.
- Test AI labeling in the "Test AI" tab before trusting it with blocklist triggers.
- Detection latency + a lead-move = race window. The flat 90-day gap makes this near-zero in practice; keep the completed-no-reply filter as the guard.

## Sources
digest-replies-chaining (not included in this pack)
