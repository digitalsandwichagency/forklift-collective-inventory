# Client Requirements — Inventory Feature

Source: client meeting notes, forwarded by the agency. Client contacts referenced:
Danielle (inventory data owner), Nate Sherwood.

These are two distinct inventory sections per site, with different rules, not one
generic catalog.

## New Equipment Inventory

**What to show:**
- Both physically on-hand stock AND orderable-but-not-stocked models. On-hand stock is
  shown first / prioritized over orderable models.
- Focus especially on new/recently introduced manufacturer models worth highlighting.
- Curated subset only, not every manufacturer SKU. Exclude commercially irrelevant models
  (e.g. high-dollar lithium electrics over $100K they won't move).
- Komatsu can be deprioritized and done last (long lead times).

**Format / layout:**
- Dynamic, clickable, e-commerce-style tile layout: photo, model number, brief description.
- Minimal specs only: capacity, fuel type, brand. Not a full spec dump on the tile. Goal is
  to spark interest, not close the sale online.
- Do not replicate a full e-commerce buying experience. Visitors aren't purchasing a $40K
  forklift from a website; the site's job is to get them to call sales.
- Inventory data supplied via CSV/spreadsheet, organized by brand then model number, with a
  column indicating which company carries which brand (matches this repo's
  `Sites` column structure).

## Used Equipment Inventory

**What to show:**
- Each location lists roughly 6-12 typical used units normally in stock.
- Used inventory turns frequently (sold, rented, traded in) — needs an "Available" / "Call
  for Availability" flag to handle rental overlap.
- Used units are trade-ins of various brands — brand varies per listing, no manufacturer-
  authorization filtering like New Equipment has.

**Format / layout:**
- Use actual photos of the specific unit (not stock photos) — client supplies these.
- Disclaimer on used listings: the image is representative of that model, not necessarily
  the exact unit available.
- Minimal specs, same logic as New: enough to generate a call, not enough to replace the
  salesperson.
- **Keep used inventory site-exclusive.** Each of the four sites shows only that location's
  used inventory. The client explicitly does not want the same physical unit appearing on
  multiple sites (e.g. the same Doosan diesel on both MMH's site and AJ Gates' site).

## Inventory updates

- The client updates the inventory spreadsheet at least once a week, sometimes daily or
  multiple times a week when units move fast (e.g. a customer buying 8 units at once).
- Uploaded to a shared Google Drive folder; the agency is notified by email/text when an
  update is made.
- This is a meaningfully more frequent cadence than the underlying manufacturer spec
  catalog (which is stable) — see `architecture.md`'s note on the on-hand/orderable status
  feed being separate from the master catalog.

## Spec sheets & brochures (PDFs) — key requirement

Direct quote, Nate Sherwood (May 2026 monthly meeting):

> "I do [want spec sheets] because we had it with the last website but it wasn't as dynamic
> or user-friendly. It is useful for them to be able to get the brochures and the spec
> sheets from us, so they're not going to the manufacturer website, because we could lose
> them there to another competitor. If we point them to the manufacturer's website, we may
> lose them in that journey. This way we can track everything they're touching."

Implications:
- Spec sheet PDFs must be hosted directly on the dealership websites, never link out to
  manufacturer pages.
- PDFs must be downloadable from the product page, not just viewable inline.
- Display summary specs first to confirm the visitor has the right unit, then offer the
  PDF download.
