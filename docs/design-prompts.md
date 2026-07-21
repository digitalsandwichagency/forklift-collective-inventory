# Claude Design Prompts — Inventory Pages

Working prompts for building the New/Used Equipment Inventory pages in Claude Design,
alongside the rest of each site (built from mockup screenshots via the
`multi-page-website-build` skill / workflow, then ported to WordPress via Novamira).

Design should build ONE representative tile + ONE fully-populated detail page per
section (not the whole curated inventory — that gets imported for real later via WP All
Import, see `architecture.md`). Every field that varies per product should be its own
distinct element (not folded into a sentence) so a developer can bind it to dynamic ACF
data later.

## Kickoff prompt (establishes the design system from existing screenshots)

```
I'm rebuilding the [SITE NAME] website. Attached are screenshots covering the
current site: Home, New Equipment Inventory, Used Equipment Inventory,
Rentals, Parts & Maintenance, About, and FAQ.

Step 1 - establish the design system:
Extract a design system from these screenshots: color palette, typography
(headings + body), spacing/rhythm, button styles, card/section treatments,
nav, and footer. Where the current site is dated or inconsistent across
pages, use your judgment to refine and unify it, not just trace it exactly.

Step 2 - build the site nav and page shells:
Full page list: Home, New Equipment Inventory, Used Equipment Inventory,
Rentals, Parts & Maintenance, About, FAQ, Contact. Build consistent nav and
footer across all pages first.

Step 3 - build these pages to completion, matching the screenshots' content
but in the refined design system: Home, Rentals, Parts & Maintenance, About,
FAQ, Contact.

Step 4 - New Equipment Inventory and Used Equipment Inventory pages:
Build the page shell only for now (nav entry, URL, a placeholder hero/header
area). Do not design the tile grid, filters, or product detail templates yet
- detailed content and layout spec for these two follows in a separate
prompt, since they work differently from the rest of the site (they're
CMS-driven catalog templates, not one-off marketing pages).
```

## New Equipment Inventory prompt

```
Add a New Equipment Inventory page, same design system as the rest of the
site. This is a curated dealer catalog, not a full manufacturer SKU dump -
treat it like a "featured lineup," not an exhaustive database.

Layout:
- Filter bar: Brand (multi-select)
- A distinct "In Stock Now" row/section above the main grid, visually
  prioritized (badge or highlighted card treatment) - units physically at
  this location
- Main tile grid below for "Available to Order" units, same tile format,
  de-emphasized relative to in-stock
- Each tile: photo, Model number, one-line description, and ONLY three
  specs: Capacity, Fuel Type, Brand. No full spec table on the tile.
- Whole tile links to a detail page

Detail page:
- Photo, Model + Brand heading, one-line description
- Summary specs first (Capacity, Fuel Type, Brand, Class) to confirm this
  is the right unit
- "Download Spec Sheet" button below the summary specs (downloadable PDF)
- "Request a Quote" as the one primary CTA - no price, no buy button, no
  online checkout

Sample data (real values, not lorem):
IN STOCK: Bobcat GC25S-9 (IC Cushion, LPG, 5,000 lb); Big Joe LPE70S
(Pneumatic, Electric 80V, 7,000 lb)
AVAILABLE TO ORDER: Bobcat B20X-7 (Pneumatic, Electric 48V, 4,000 lb);
Clark S30 (Solid Pneumatic, LP/Dual Fuel, 6,000 lb)
```

## Used Equipment Inventory prompt

```
Add a Used Equipment Inventory page, same design system, but a much shorter,
rotating list (6-12 units typically), not a full catalog. Feels a notch more
"current inventory," less "product line," than New Equipment - these are
specific individual units, not manufacturer models.

Layout:
- No brand filter needed at this scale
- Each tile: an ACTUAL photo of that specific unit (not stock), Model +
  Brand, minimal specs (Capacity, Fuel Type, Brand), status badge:
  "Available" or "Call for Availability"

Detail page:
- Photo of the specific unit
- Model + Brand heading, status badge
- Visible disclaimer near the photo: "Photo is representative of this model
  and may not be the exact unit available." Style as a small caption, not a
  buried legal footer.
- Minimal specs only
- "Request a Quote" or "Call for Availability" as the one CTA

Sample data (real values, not lorem):
Doosan D25S, used diesel pneumatic forklift (Pneumatic, Diesel, 5,000 lb) -
"Available"
Hyster H50FT, used cushion forklift trade-in (Cushion, LPG, 5,000 lb) -
"Call for Availability"
```

Note: when building all four sites' Used pages, use distinct sample units per site so
nobody copies the "shared across sites" habit that legitimately applies to New Equipment.
