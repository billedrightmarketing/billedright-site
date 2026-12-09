# Change Map: Client Year-End Page

## Page
- Proposed URL: `/client-year-end/` (source `pages/client-year-end.html`, registered in `build.py`)
- Audience: existing clients only, reached from client emails. `noindex, nofollow`, NOT in `sitemap.xml`, NOT in nav, excluded from `llms.txt` / `okf/`.
- Campaign value: `year-end-2026-clients`. Title: Closing 2026 Together | Billed Right. H1: Closing 2026 together. Opening 2027 ready.

## RETAIN / REUSE
- From `/year-end/`: hero with live countdown and calendar illustration, the four-tab planning tools (same math, same deep links), Four Changes cards and sources line, video slots, disclaimer.
- Components shared with `/client-holidays/`: account manager block, static check list, interactive checklist, client form.

## ADD
- "What we're finishing on your accounts" static check list (5 items).
- "What We're doing:" line under each Four Changes card.
- "What we need from you" interactive checklist (6 items, localStorage `br-client-eoy-check`; the tools' own checklist keeps `br-eoy-check`).
- Tools intro "The same planning tools we use, for your front desk and managers." Second video "Your revenue cycle's 2026, wrapped" (`VIDEO_IDS.wrapped`).

## REMOVE
- Prospect-only content: "new billing partner" section, guarantee flag, "Schedule a Conversation" CTAs.

## VALIDATE (confirm with operations)
- "What we're finishing on your accounts" items.
- Each "What we're doing" line.
- Existing figure claims already in the claims register for `/year-end/`.
