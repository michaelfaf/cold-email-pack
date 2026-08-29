# Cold Email Pack

Two reference packs on B2B cold email — one on strategy/copy, one on the Instantly.ai sending platform. Cleaned up so you can hand it to your own AI and adapt it to your business.

## What's in here

**`expertise/The Cold Email Manifesto/`** — a distilled knowledge pack built from Alex Berman & Robert Indries' book *The Cold Email Manifesto*. Covers targeting underserved niches, the "3 C's" email structure (Compliment, Case study, CTA), the 4-touch sequence, and deliverability/domain setup. It's honest about where it came from: quotes and claims are sourced to specific chapters, and it flags where popular blog/YouTube claims about the book (like "50 words or less") don't actually match the text. The full raw book text is NOT included here — that stays with whoever owns a copy of the book, for copyright reasons. Start at `00 Index.md`.

**`instantly-best-practices/`** — a reference pack on Instantly.ai (a cold-email sending platform), built from their Help Center and developer docs. Covers campaign architecture, sequencing, inbox/warmup limits, lead import and suppression, reply handling, and deliverability setup (DNS, tracking domains, spintax). Where the docs don't say something outright, it's marked `[AMBIGUOUS]` rather than guessed. Start at `00 Index.md`.

Both packs use `{{PLACEHOLDER}}` style tags (like `{{YOUR_COMPANY}}`, `{{your-domain.com}}`, `{{YOUR_CRM}}`) wherever a real example was swapped out — replace those with your own details as you go, or just read past them.

## How to use it

Drop this whole folder into whatever AI tool you're using — a Claude Project, Claude Code, Cursor, or an Obsidian vault — and point your AI at the `00 Index.md` file in whichever pack you want to use first. Tell it to ground its answers in the pack and flag anything that falls outside it. Both index files have a ready-to-paste "how to load this pack" prompt if you want the exact wording.

These aren't templates to copy-paste. They're reference material — the mechanics and the tested claims, with the sourcing intact — for your AI to apply to your own business, your own list, your own voice.

## The lead-scraper kit

If you also want the pipeline that *feeds* a cold-email tool with leads, there's a separate public kit here: **https://github.com/michaelfaf/asteroid-miner-kit**

It's the outbound lead-sourcing pipeline: start from a base list (something like Apollo), scrape each company's website for real signal, cross-check against Google Maps for local businesses, guess the likely email pattern for each contact, run those guesses through a verification waterfall (checking multiple providers so you're not paying for one that's down or rate-limited) to weed out bad addresses, and hand the survivors off to whatever you're using to send — Instantly or otherwise.

It's built as a kit, not a locked-in tool — the repo has an implementation folder meant to be adapted to whatever you're actually running (different scraper, different verification service, different sending platform), not a copy of one specific stack. Point your AI at it the same way as this pack: read the index first, then adapt the pieces that fit your setup.
