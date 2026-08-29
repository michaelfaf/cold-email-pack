# Deliverability & Setup

## What matters
Inbox placement is won at setup, before the first send. Get the domain, warmup, and signature wrong and the best copy still hits spam.

## How to do it
**Sending domain** — never send cold from your main domain. Buy lookalike domains (Company.co, Company.io) and redirect them to your main site. Start with one; add more as you scale. Set up **DMARC** on every sending domain — he calls it "the equivalent of SSL for a website."

**Warmup** — warm a new domain **at least 2 weeks** before the first real send, using automated warmup tools (they simulate back-and-forth to build reputation). Skipping warmup is "a cast-iron way to get marked as spam immediately."

**Signature** — name, title, company, address, phone, email, website. **One link, no images, no avatar** ("images lead to higher manual spam complaints").

**List-building** — three methods: manual scraping (cheap, not recommended), lead databases (Apollo etc.), or Upwork freelancers (his pick — hire 3–4, test, keep the best). Capture per lead: First, Last, Title, Company, Website, Email. **Verify every email before sending.**

## Rules & gotchas
- **Bounce under 8%** — above it, spam risk spikes. Verify the whole list first.
- **Volume limits:** Gmail free ~500/day, trial ~2,000/day — count follow-ups toward the cap.
- **Compliance gap:** the book does **not** cover CAN-SPAM, GDPR, or unsubscribe mechanics — it just argues that highly targeted, relevant email isn't spam. Get legal guidance elsewhere.

## Sources
[[_sources/digests/digest-cold-email-manifesto]]
