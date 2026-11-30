# Change Map — Client NPS Survey

## Page
- Current URL: none (new)
- Proposed URL: `/client/nps/{year}-q{n}` (e.g. `/client/nps/2026-q4`)
- Source: `static/client/nps/index.html` (copied to `dist/client/nps/index.html`)
- Primary audience: existing Billed Right clients, opening a link from a text message (mobile-first)
- Primary conversion goal: completed NPS response (no SEO/lead goal)
- Approved H1: "Billed Right client survey"

## RETAIN
- Site brand colors, Inter font, logo, honeypot pattern (sent as `hp`).

## ADD
- One static page; the quarter slug is read from the URL and the quarter is loaded from the Marketing Pulse API (`GET /quarters/{slug}`); responses go to `POST /submit`.
- Netlify rewrite `/client/nps/:slug` -> `/client/nps/index.html` (200) in `netlify.toml`.
- `X-Robots-Tag: noindex, nofollow` header for `/client/*`; `Disallow: /client/` in `robots.txt`; page carries `meta noindex,nofollow`.
- `build.py` injects the `NPS_API_URL` Netlify env var into the page at build time (falls back to the Marketing Pulse endpoint if unset; the API takes no auth).

## REMOVE / NOT DONE (by design)
- No nav, footer, GTM or analytics on this page; respondent details are not logged or stored on this side.
- Not in `sitemap.xml`, `llms.txt`, `okf/` or any navigation (static/ is outside the page registry).
- No matching/lookup of the respondent; Marketing Pulse owns that.

## VALIDATE
- API is CORS-locked to `https://www.billedright.com` and `https://billedright.com`: deploy previews and localhost cannot call it. Test on the live site (or ask Marketing Pulse to add an origin).
- Score question uses the standard NPS wording; do not rephrase or change the 0-10 scale.
- No capability, SOC 2 or performance claims are made on this page.
