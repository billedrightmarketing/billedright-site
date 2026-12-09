# Change Map: Year-End Campaign and Planning Tools

## Page
- Current URL: none (new)
- Proposed URL: `/year-end/` (source `pages/year-end.html`, registered in `build.py` as `year-end`)
- Primary audience: PROSPECTS (healthcare organization finance, billing and revenue cycle leaders who are not clients yet)
- Primary conversion goal: "Schedule a Conversation" form submission (campaign value `year-end-2026`); secondary: tool use
- Approved H1: Close 2026 clean. Open 2027 ready.
- Title tag: Year-End Planning Tools | Billed Right

## RETAIN
- Site nav/footer, tokens, fonts, colors, buttons, cards, form card and field styles, `br-hipaa-note`, hero (`br-hero`), reveal animations.
- Shared lead handler `assets/js/br-lead-form.js` (honeypot + time check) and `zoho-lead.js`.

## ADD
- Live countdown to January 1, 2027 from the visitor's local date (whole calendar days; message after Jan 1).
- Tear-off calendar illustration with a check-mark badge (brand colors only).
- Four ARIA tabs (arrow keys, Home/End), deep links `#timely-filing`, `#rate-impact`, `#deductible`, `#checklist`:
  1. Timely Filing Deadline Calculator with an in-memory, date-only list, sorted by days left, and Copy list.
  2. 2027 Medicare Rate Impact Estimator.
  3. January Deductible Estimator.
  4. Year-End Close Checklist (15 steps, localStorage key `br-eoy-check`, Copy / Print / Clear).
- "Thinking about a new billing partner for 2027?" section (id `partner`, between Four Changes and Videos): four numbered steps using the site's existing `br-impl-timeline` component, a Schedule a Conversation button to `#talk`, and an optional guarantee line behind `SHOW_GUARANTEE_LINE` (OFF). Code comment: confirm onboarding steps with sales before launch.
- Four Changes cards, two video slots (`VIDEO_IDS`), lead form with hidden `campaign`, `utm_*` fields.
- Config constants at the top of the page file (video IDs, campaign, countdown target, rate and deductible figures).
- `zoho-lead.js` writes `priority_2027` into the Zoho Description (in addition to campaign / UTM from the /holidays work).
- Sitemap entry; NOT in nav; excluded from `llms.txt` / `okf/`.

## REMOVE / NOT DONE
- No patient data fields. Tool inputs are never stored, sent or tracked. Analytics records only `tool_used` with a tool name (once per tool per page load). Checklist ticks are the one thing saved, in this browser only.

## VALIDATE
- All `/year-end/` rows in `docs/claims-register.md` (NEEDS VERIFICATION).
- QP rate figure: -1.83% in the brief vs about -1.85% implied by $33.57 to $32.95.
- Video IDs; `og-image.jpg` is referenced but missing from the repo.

## SEO
- Title / meta description / Open Graph / Twitter set per brief. Canonical `https://billedright.com/year-end/`. Robots `index, follow`. Sitemap: included. Schema: none.

## MOBILE CONVERSION
- Primary mobile CTA: "Schedule a Conversation" (hero, anchors to `#talk`) and the form. Checked at 360px on every tab: no horizontal scroll, controls 44px or larger; the claims list becomes stacked cards.
