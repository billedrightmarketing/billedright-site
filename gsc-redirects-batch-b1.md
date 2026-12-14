# Change map: GSC fix batch B1 – redirects for old WordPress URLs

Date: 2026-12-14
Source: Google Search Console Page indexing exports (14 Dec 2026), 330 URLs across 8 issue types.
Files: `static/_redirects` (new; build.py copies it to `dist/_redirects`), `content/blog/the-benefits-of-cultural-competence-in-healthcare.md`

Note: Netlify processes `_redirects` before the `[[redirects]]` rules in `netlify.toml`. The 213 existing
rules stay in `netlify.toml`; this batch lives in `_redirects`. Keep any future GSC cleanup rules here too.

## Problem
Search Console reports 141 "Not found (404)" URLs plus related "Crawled/Discovered – not indexed",
"Alternate canonical", "noindex" and "Blocked 403/4xx" URLs. Most are old WordPress root-level
blog URLs (e.g. `/do-you-want-to-get-paid-faster/`) whose posts now live under `/blog/`, with no redirect.

## RETAIN
All 213 existing redirect rules and their order; all page content and URLs.

## ADD
- 89 exact 301s (old root blog URLs, truncated backlink URLs, retired pages → closest live page).
  `/sitemap.html` wins over the `/*.html` rule because `_redirects` is read first.
- 1 query-string 301: `/?taxonomy=testimonial_category&term=…` → `/testimonials/`.
- 11 pattern rules, placed after all exact rules: `/blog/page/*`, `/category/*`, `/tag/*` → `/blog/`;
  old service feeds → matching service page; `/wp-admin/*`, `/wp-includes/*`,
  `/wp-content/plugins/*`, `/wp-content/themes/*` → 410 Gone (served with `/404.html`).
  These patterns do not overlap the existing `/wp-content/uploads/...` rules in `netlify.toml`.

## REMOVE
Empty markdown link to a deleted AHA PDF in the Cultural Competence post; sentence reworded so it
no longer promises a download.

## VALIDATE
- Every 301 target returns 200 on the local build (no chains, no loops).
- After deploy: spot-check 10 URLs, confirm 410 rules return 410 (some Netlify setups serve 404 instead;
  either is acceptable to Google), then run Validate Fix in Search Console.

## SEO / conversion / AI-search impact
Recovers link equity from old backlinks to retired URLs, removes crawl waste on WordPress paths,
clears GSC errors. No claims, copy or positioning changes.
