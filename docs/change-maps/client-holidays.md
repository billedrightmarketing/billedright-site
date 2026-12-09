# Change Map: Client Holiday Page

## Page
- Proposed URL: `/client-holidays/` (source `pages/client-holidays.html`, registered in `build.py`)
- Audience: existing clients only, reached from client emails. `noindex, nofollow`, NOT in `sitemap.xml`, NOT in nav, excluded from `llms.txt` / `okf/`.
- Campaign value: `holiday-2026-clients`. Title: Season's Thanks | Billed Right. H1: Season's thanks, from the people behind the claims.

## RETAIN / REUSE
- Original thank-you hero, two video slots (`VIDEO_IDS.thankYou`, `VIDEO_IDS.claimsmas`), the editable `COVERAGE_SCHEDULE`, Dates to know, bridge band layout and form card from the holiday work. Shared `br-lead-form.js` honeypot and `zoho-lead.js`.

## ADD
- "Your account manager" block driven by the `ACCOUNT_MANAGER` config object (name, email, phone). Empty shows "Questions? Reply to any email from your account manager."
- "Already on our list for your accounts" static check list (5 items).
- "A few things we need from you before the break" interactive checklist (localStorage `br-client-hol-check`).
- Bridge band to `/client-year-end/`. Client form: Name, Work email, Organization (required), "What can we help with?" select, optional Message, client privacy note. Button "Talk to Our Team". `zoho-lead.js` now records `help_topic` in the Zoho Description.

## VALIDATE (confirm with operations)
- Coverage dates in `COVERAGE_SCHEDULE`.
- Each "Already on our list" item matches the client's service scope.
