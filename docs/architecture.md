# WordPress Architecture

Each of the four sites (AJG, COF, MMH, MOF) is an independent WordPress install. There is
no shared backend or multisite network — each site imports its own copy of the data it
needs from this repo's shared master catalog.

## Data model

One Custom Post Type per site: `equipment` (label "Inventory").

**Taxonomies:**
- `manufacturer`
- `category` (from the catalog's `Category` column)
- `condition` — New / Used. One CPT with this taxonomy, not two separate CPTs, so
  Elementor Theme Builder can assign different Archive/Single templates by taxonomy
  condition while keeping one admin list and one import pipeline.

**ACF field group `Equipment Specs`:**

| Field | Source | Notes |
|---|---|---|
| Photo | new field | Real per-model (New) or per-unit (Used) photo. No stock photos for Used. |
| Series | catalog `Series` | |
| Class | catalog `Class` | |
| Tire Type | catalog `TireType` | |
| Fuel Type | catalog `FuelType` | |
| Voltage / Engine | catalog `VoltageEngine` | |
| Capacity (lbs) | catalog `Capacity` | Number field |
| Description | catalog `Description` | |
| Spec Sheet PDF | catalog `ReferenceLink`, re-hosted | See "Spec sheet hosting" below — never link the manufacturer's URL directly |
| Status (New items) | new field | On-Hand / Orderable. On-Hand sorts/highlights first. |
| Availability (Used items) | new field | Available / Call for Availability |

Post title = Model. `UnitType` is a subline under Category on the tile, not its own
taxonomy, to keep filtering to two clean facets (Manufacturer, Category).

## Two pages, Elementor Pro Theme Builder

**Archive (tile grid):** Loop Grid + Loop Item template. Tile shows photo, Model, Category/
UnitType subline, and ONLY three specs: Capacity, Fuel Type, Brand (not the full spec
table — that's the detail page's job). Taxonomy filter widgets for Manufacturer and
Category above the grid. New Equipment page groups On-Hand above Orderable (see
`client-requirements.md`).

**Single (product detail):** Full photo, Model + Manufacturer heading, full spec table,
description, "Download Spec Sheet" button, "Request a Quote" CTA (no price, no checkout).
Used-item single template additionally needs the representative-photo disclaimer (see
`client-requirements.md`).

## Import workflow

1. Filter the master catalog (`data/Forklift_Group_Master_Catalog_Cleaned.csv`) by the
   `Sites` column to get each site's candidate list, then curate down further per the
   client's exclusion rules (see `client-requirements.md`) before it becomes what's
   actually imported.
2. **WP All Import + ACF Add-on**, one job per site, mapping CSV columns to post title,
   taxonomies, and ACF fields.
3. New Equipment's On-Hand/Orderable status is a *separate, frequently-changing* feed from
   the client (updated weekly, sometimes daily) — not part of this master catalog. Match
   on Model + Site as the unique key so re-imports update status without recreating posts.
   A scheduled WP All Import job pointed at a stable published-sheet URL reduces the manual
   re-trigger burden given that cadence.
4. Used Equipment is a completely separate import feed per site (not derived from the
   manufacturer catalog at all) — see `client-requirements.md` for the site-exclusivity rule.

## Spec sheet hosting (hard requirement)

Spec sheet PDFs must be **downloaded from the manufacturer and re-hosted in each site's own
WP media library** — never link out to the manufacturer's URL. The master catalog's
`ReferenceLink` column currently points at manufacturer-hosted URLs (e.g. Bobcat's Cloudinary
CDN) and cannot be used as-is; each one needs fetching and re-uploading at import time. See
`client-requirements.md` for why (client wants to track engagement, not lose visitors to a
manufacturer site).

## Product photos

As of this writing, the client's Drive folder (`Forklift Collective > Website Projects >
[Site] > Vendor Brands`) contains only **manufacturer logos**, not per-model or per-unit
product photos. Real photos are a separate deliverable from the client:
- **New Equipment**: needs photos named/organized by Model number to be matched automatically.
- **Used Equipment**: needs a clear filename-to-listing link (Danielle supplies these per
  the client's own unit photos, not stock photos).

Until real photos land, New Equipment tiles fall back to a generic category photo, not a
stretched manufacturer logo.

## Repo layout

- `data/` — the shared master catalog (all sites pull from this)
- `sites/{ajg,cof,mmh,mof}/` — per-site artifacts once built: filtered/curated import CSVs,
  ACF field group JSON exports, Elementor Loop Item/Archive/Single template JSON exports
- `docs/` — this file, `client-requirements.md`, `design-prompts.md`
