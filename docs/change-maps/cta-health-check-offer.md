# Change Map: Lower-friction offer (T37)

## Decision
The lower-friction offer is the free RCM Health Check quiz (`/resources/rcm-health-check-quiz/`; seven questions, no email required, as stated on the quiz page). The Financial Assessment is NOT used as the offer because it is a scoped, paid engagement and must not be described as free.

## RETAIN
- "Schedule an Executive Conversation" on the nav, homepage, hubs, PE, CPA and the primary button on specialty pages.
- "Schedule a Conversation" primary buttons on service pages and the blog.

## ADD
- One text line under the primary CTA: "Not ready to talk yet? Take the free RCM Health Check. Seven questions, no email required."
  - 19 service-type pages (final CTA block): 14 service pages, AR Rescue, eClinicalWorks, EMR platforms, Pulmonary and the services hub.
  - 12 specialty pages (under "Prefer to talk?").
  - Blog: once, in `templates/blog-post-template.html` (sidebar CTA card), so all 187 posts get it.
- Analytics: links with `data-br-offer` push a `cta_click` event with `cta_style: "offer"` (assets/js/br-analytics-events.js; script version bumped to `?v=2` in the nav template so cached copies update).

## NOT CHANGED
- Credentialing and Financial Assessment pages (different offers), client, holiday and year-end campaign pages, home and contact.

## VALIDATE
- "No email required" and "seven questions" match the quiz page today; re-check if the quiz changes.
