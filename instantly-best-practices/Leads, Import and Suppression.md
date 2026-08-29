# Leads, Import and Suppression

## What matters
- **A lead sends only while its status is "Lead" (the default).** Any other status halts the sequence for that lead ([stop sending](https://help.instantly.ai/en/articles/7913412-how-to-stop-sending-to-specific-leads)).
- **Suppression has exactly one workspace-wide, retroactive mechanism: the Blocklist** (Settings → Blocklist; emails or whole domains). Checked at upload AND continuously during campaigns. Everything else (status changes, move-time dedupe checkboxes, Google-Sheets blocklists) is campaign-scoped or one-shot ([stop sending](https://help.instantly.ai/en/articles/7913412-how-to-stop-sending-to-specific-leads)).
- **Moving leads is dangerous:** a moved/re-uploaded lead restarts at Step 1, and progression statuses ("Reply Received", "Completed") are never preserved — a replied lead becomes sendable again. Never move replied leads ([move/copy](https://help.instantly.ai/en/articles/6750176-how-to-move-and-copy-leads), [why follow-ups still send](https://help.instantly.ai/en/articles/13886841-why-follow-ups-are-still-sending-to-leads-who-replied)).

## How to do it
- **CSV import:** campaign → Leads → upload → columns auto-detected → map to Predefined (Email mandatory; First/Last name, Job title, Company, Personalization, Phone, Website, Location, LinkedIn) or **Custom Variable** (name = CSV column header, case-sensitive) or Do-Not-Import → dedupe → optional verification → Upload all ([import](https://help.instantly.ai/en/articles/6254215), [variables](https://help.instantly.ai/en/articles/6135930)). Use `{{columnName}}` in subject/body (⚡ icon / Variables button). Per-upload row limit **[AMBIGUOUS — docs don't state]**.
- **Dedupe at import:** in-file duplicate check is automatic and can't be disabled; "Check for duplicates across all Campaigns or Lists" checkbox (default ON) blocks emails that exist anywhere in the workspace ([duplicates](https://help.instantly.ai/en/articles/7891047)). Keep it ON except deliberately re-enrolling at the 90-day re-harvest — and there, prefer the API move (keeps history) over re-upload (resets everything).
- **Verification:** optional at upload (uses credits) → Valid / Invalid / Risky; Invalid + Risky are not contacted by default ([verify](https://help.instantly.ai/en/articles/6514690)). If you run your own email-verification step upstream (e.g. a service like MillionVerifier) before import, skip Instantly's paid verification; otherwise verify on import. Don't pay twice.
- **Blocklist ops:** manual entries (email or domain), or **AI Blocklist Triggers** — auto-add on lead status or reply text ([stop sending](https://help.instantly.ai/en/articles/7913412-how-to-stop-sending-to-specific-leads)). API: `POST /api/v2/block-lists-entries/bulk-create`, ≤1,000 mixed emails/domains per call. Seed it with your own suppression list ({{YOUR_CRM}} partners, past customers, unsubscribes) **before** the first import.
- **BounceShield:** on by default; auto-skips known bounce risks; skipped leads show status "Skipped" ([BounceShield](https://help.instantly.ai/en/articles/8486604)). Leave on.

## Lead statuses (exact names seen in docs)
`Lead` (default, sendable) · `Contacted` · `Interested` · `Meeting Booked` · `Completed` · `Reply received` · `Won` · `Lost` — plus verification (`In verification queue`/`Valid`/`Invalid`/`Risky`) and `Skipped` (BounceShield). Docs give no exhaustive taxonomy **[AMBIGUOUS]**.

## Rules & gotchas
- Custom-variable names are case-sensitive matches to column headers; can't be deleted after upload (bulk fix = export → edit → delete → re-import).
- Google Sheets blocklist ≠ real blocklist — import-time only, no retroactive protection.
- Moves can't be undone; analytics don't follow moved leads.
- "Completed" reverts to "Contacted" on move even with reset unchecked — the lead becomes sendable again. This is exactly why the 90-day re-harvest re-enrollment must filter to completed-no-reply first.

## Sources
digest-lead-lifecycle and digest-api-v2 (not included in this pack)
