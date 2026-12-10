# Change Map: Location pages (Florida hub, Orlando, Miami, Jacksonville, St. Petersburg, Ohio)

Source: leadership ticket (URL, target query, H1, H2s, old URL). Built Dec 2026 from `pages/services.html` styling; one page per file in `pages/locations/`.

| Page | URL | H1 | Old URL (301 added) |
|---|---|---|---|
| Florida hub | /locations/florida/ | Medical Billing Company in Florida for Physician Practices | none |
| Orlando | /locations/orlando-fl/ | Orlando Medical Billing Services From a Longwood-Based Team | /billed-right-orlando/ (was to /locations/) |
| Miami | /locations/miami-fl/ | Medical Billing Services for Miami Practices | /billed-right-miami/ (was to /locations/) |
| Jacksonville | /locations/jacksonville-fl/ | Jacksonville Medical Billing and Coding Support | /medical-billing-services-jacksonville-florida/ (new) |
| St. Petersburg | /locations/st-petersburg-fl/ | Medical Billing for St. Petersburg and Tampa Bay Practices | /medical-billing-services-in-st-petersburg-florida-billed-right/ (new) |
| Ohio | /locations/ohio/ | Medical Billing Services for Ohio Practices | /medical-billing-in-ohio/ (was to /welcome-cbs/) |

## RETAIN
Existing /locations/ page (added a "by location" link row); site CSS and components.

## ADD
6 pages, sitemap entries, FAQPage + BreadcrumbList schema, lead form (formSource `location-<slug>`), RCM Health Check offer line, 301s.

## DEVIATIONS FROM TICKET H2s (claims not verifiable on the site)
- Florida: "Florida Client Results" -> "Client Results From Published Case Studies" (no case study is confirmed as a Florida client).
- Orlando: "Local Team, 15 Minutes From Orlando" -> "Local Team in Longwood, Near Orlando" (distance unverified).
- Miami: "Bilingual Patient Statements and Support" and "RSI Acquisition and Miami Clients" omitted (no source). Replaced by "Our Miami Office".
- Jacksonville / St. Petersburg: no office exists; copy says supported by the Florida team (Longwood and Miami). "Tampa Bay Practices We Support" -> "Supporting Tampa Bay Practices".
- Ohio: "Customer Billing Service" corrected to "Custom Billing Services".

## VALIDATE (before relying on these pages)
- Florida and Ohio Medicaid managed care / payer statements are general and unsourced by Billed Right; marketing to review.
- Confirm whether the Ohio 301 should replace the earlier /welcome-cbs/ target.
- Confirm Orlando/Florida status ("Needs Decision" in ticket) before pushing.

## UPDATE: Internal linking pass (Dec 2026)
- Footer: Private Practices and Physician Groups added under Who We Serve; new "Locations" list (Florida, Orlando, Miami, Jacksonville, St. Petersburg, Ohio) on every page.
- "Related resources" block (case studies, free tools, FAQ, who we serve, where we work) added to 18 service-type pages and all 13 specialty pages; a related-links block added to all 8 new location and Who We Serve pages.
- Welcome CBS: 7 old URLs replaced with current /services/ URLs.
