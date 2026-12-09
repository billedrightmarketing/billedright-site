# Change Map: Holiday Campaign Landing Page

## Page
- Current URL: none (new)
- Proposed URL: `/holidays/` (source `pages/holidays.html`, registered in `build.py` as `holidays`)
- Primary audience: PROSPECTS (healthcare organizations that are not clients yet). No wording thanks the reader or implies they are a client.
- Primary conversion goal: "Let's Connect" form submission (campaign value `holiday-2026`)
- Approved H1: Happy holidays from the people behind the claims.
- Title tag: Happy Holidays | Billed Right

## RETAIN
- Site header/nav and footer (via `{{NAV}}` / `{{FOOTER}}`), fonts, colors, spacing, buttons (`br-btn*`), cards (`br-card`), form card and field styles (`br-form-card`, `br-field`), `br-hipaa-note`, `br-final-cta` CTA band, hero (`br-hero`), reveal animations.
- Shared lead handler `assets/js/br-lead-form.js` (includes the honeypot and time check) and the GA4/GTM `form_submit` event from `br-analytics-events.js`.

## ADD
- Holiday hero illustration (SVG lights between two clocks, brand colors only, twinkle disabled under `prefers-reduced-motion`).
- One responsive 16:9 video slot ("The 12 Days of Claims-mas") driven by `VIDEO_IDS.claimsmas` at the top of the file (placeholder "Video coming soon" until IDs are pasted; no third-party request until Play is pressed; `youtube-nocookie.com`).
- Prospect-facing "Who's covering your revenue cycle over the holidays?" section: three points (Two time zones, Deadlines first, No January pile-up) and a "Let's Connect" button to `#talk`. Replaced the earlier dated coverage schedule (`COVERAGE_SCHEDULE` removed). Code comment: confirm coverage claims with operations before launch.
- Interactive checklist with progress bar, saved in localStorage key `br-hol-check` (try/catch).
- Hidden form fields `campaign`, `utm_source` (default `direct`), `utm_medium`, `utm_campaign`, `utm_content`, plus `organization_type`.
- `netlify/functions/zoho-lead.js`: campaign, UTM and organization type are written into the Zoho lead Description. No effect on other forms.
- Sitemap entry. NOT added to nav. Excluded from `llms.txt` / `okf/` as a time-limited campaign page.

## REMOVE / NOT DONE
- No patient data fields; privacy note shown under the fields on the form.
- No tool-use analytics (that belongs to the `/year-end` page, built separately). No visitor-entered values are sent to analytics.

## VALIDATE
- All items in `docs/claims-register.md` marked NEEDS VERIFICATION for `/holidays/` (coverage claims, 2027 Medicare figures, MIPS dates, timely filing wording).
- `/year-end/` link on the bridge band 404s until that page ships.
- Video IDs to be pasted into `VIDEO_IDS`.
- `og-image.jpg` is referenced by every page but is not in the repo; add the file or update the meta tags.

## SEO
- Title / meta description / Open Graph / Twitter: set per brief. Canonical `https://billedright.com/holidays/`. Robots `index, follow`.
- Sitemap status: included. Schema: none.

## MOBILE CONVERSION
- Primary mobile CTA: "Let's Connect" form (anchor `#talk`); hero buttons scroll to `#videos` and `#checklist`. Checked at 360px: no horizontal scroll, tap targets 44px or larger.
