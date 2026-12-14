# Change map: /blog/ archive grid

Date: 2026-12-14
Page: https://billedright.com/blog/
Files: `pages/blog.html` (grid CSS), `build.py` (`render_blog_archive`)

## Problem
Blog cards on the archive were uneven: the first column was wider (`1.4fr 1fr 1fr`),
the first card had a taller image (240px vs 180px), and card heights varied with
title and description length.

## RETAIN
Card design, colours, image, category badge, overlay title, description, date and
"Read" link; filter buttons and filter script; card order (newest first).

## REPOSITION / CHANGE
- Grid: `repeat(3, minmax(0, 1fr))` with `grid-auto-rows: 1fr`, so every card in
  every row is the same width and height.
- Tablet (769-1024px): 2 equal columns. Mobile (<=768px): 1 column, unchanged.
- All cards use the standard 180px image (no featured/tall first card).
- Overlay title and description clamp at 3 lines; date/Read row pinned to the bottom.

## ADD / REMOVE
Nothing added or removed. No copy, URL, schema or SEO change.

## VALIDATE
- Built locally with `python3 build.py`; card sizes checked at 1440, 900 and 390px
  (all equal per breakpoint).
- Filter buttons still show/hide cards (script sets `display:flex`, unchanged).

## SEO / conversion / AI-search impact
None on content or markup. Cleaner, scannable archive layout.

## Noted, not changed
Most featured images already contain the post title as text, which shows behind
the overlay title (doubled text). Fix separately: use images without text, or hide
the overlay title for those posts.
