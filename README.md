# Forklift Collective — Inventory Data

Master inventory data and build notes for the four dealer-site rebuild: **AJG** (AJ Gates),
**MMH** (Mid-Ohio Material Handling), **MOF** (Mid-Ohio Forklift), **COF** (Central Ohio Forklift).

This repo holds the durable data artifacts for the New/Used equipment inventory feature —
not photography (that lives in the client's Drive / each site's WP media library) and not
the raw client source spreadsheet (some tabs contain confidential dealer cost data — see
`.gitignore`).

## Contents

- `data/Forklift_Group_Master_Catalog_Cleaned.csv` — 771-row cleaned manufacturer catalog.
  One row per model, columns: `Manufacturer, Sites, Category, UnitType, Series, Model, Class,
  TireType, FuelType, VoltageEngine, Capacity, Description, ReferenceLink, Notes, Source`.
  `Sites` is a `;`-joined list of which of AJG/COF/MMH/MOF carry that manufacturer, so it can
  be filtered per site at import time.

## Key context

- This catalog is the **candidate pool**, not what ships as-is. Per client direction (see
  project memory / meeting notes), the live New Equipment pages show a **curated subset**
  (exclude commercially irrelevant SKUs, e.g. lithium electrics over $100K) split into
  **on-hand** (physically in stock, prioritized) vs **orderable** — on-hand status comes from
  a separate, frequently-updated client spreadsheet, not this catalog.
- **Used Equipment** is a completely separate, site-exclusive feed (real per-unit photos,
  "Available"/"Call for Availability" flag) — never share a used unit across more than one
  of the four sites.
- Spec sheet PDFs must be **downloaded and re-hosted** on each dealer site's own WP media
  library, not linked out to the manufacturer (client requirement — see quote from Nate
  Sherwood in project notes).
- Planned WordPress architecture: one `equipment` Custom Post Type per site, a `Condition`
  taxonomy (New/Used), ACF fields for specs, Elementor Pro Loop Grid (archive) + Single
  templates (Theme Builder), populated via WP All Import.

## Known data quality issues (flag to client before final import)

- Advance/Nilfisk/Viper rows (264 of them) were extracted from raw confidential cost-sheet
  tabs, not a clean spec catalog — shallower data (no Class/Tire/Fuel/Voltage/Capacity).
- Genie (~112 rows) and Clark (~10 rows) had incomplete template rows with no Model — dropped
  from this cleaned catalog.

## Repo layout

- `data/` — shared master catalog. All four sites pull from this; it is never edited
  per-site (see "Branching" below).
- `docs/architecture.md` — WordPress data model (CPT/taxonomy/ACF), Elementor Theme
  Builder plan, import workflow, spec-sheet hosting requirement, product photo status.
- `docs/client-requirements.md` — New vs. Used Equipment requirements from client meeting
  notes, including the direct Nate Sherwood quote on spec sheets and the site-exclusivity
  rule for used units.
- `docs/design-prompts.md` — working Claude Design prompts for the inventory pages
  (kickoff + New Equipment + Used Equipment), with the real sample data used to build them.
- `sites/{ajg,cof,mmh,mof}/` — per-site artifacts once built: curated/filtered import
  CSVs, ACF field group exports, Elementor template exports.

## Branching

All four sites read from the same `data/` and `docs/` on `main` — there's no per-site
fork of the shared master catalog. Site-specific build artifacts live in each site's own
`sites/{site}/` folder on `main` rather than on separate long-lived branches, since
there's no competing/conflicting work here that needs git-level isolation (these are data
exports and reference docs, not application code under parallel development). This also
means anyone can browse "what does AJG have" and "what's in the master catalog" side by
side without switching branches. Use a short-lived feature branch + PR for any one-off
change you want reviewed before it lands on `main`, same as any other repo — just don't
make a permanent branch per site.
