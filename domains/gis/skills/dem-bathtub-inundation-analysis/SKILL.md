---
name: dem-bathtub-inundation-analysis
description: Build a sea-level-rise inundation and asset-exposure analysis yourself from a raw digital elevation model (DEM) and tide-gauge scenario tables, using a plain bathtub model with frozen rules and a one-variable-at-a-time sensitivity protocol. Use when someone needs defensible numbers, not just an illustrative map.
metadata:
  pack: gis
  status: seed
  generality: domain
  independence: B0
  portability: P0
---

# DEM Bathtub Inundation and Exposure Analysis

## Purpose

Produce numbers a decision can rest on (percentage of land inundated, count of exposed features,
change over decades) from a raw elevation model, with a documented method, instead of reading
values off pre-computed screening maps.

## When to use, and when not

| | Screening (not this skill) | This skill |
|---|---|---|
| Data | Pre-computed inundation layers from a public service | Raw DEM + tide-gauge sea-level-rise tables |
| Good for | One illustrative figure, quickly | Asset-level exposure numbers, decisions, a methods section a reviewer can check |
| Cost | Hours | Days, including finding and checking the DEM |

Do **not** use when hydrologic connectivity matters to the question (for example, storm-surge
routing behind barriers): a bathtub model cannot answer that.

## Inputs and their checks

| Input | Check before use | If the check fails |
|---|---|---|
| **DEM** | Vertical datum and units declared (for example NAVD88 metres, or convertible to it); known CRS, resolution and NoData value; can represent terrain at or below 0 m | Reject it and record why. Example: an unsigned-integer product with NoData = 0 silently discards all low-lying land |
| **Sea-level-rise scenario table** | Decadal water-surface elevations relative to the same vertical datum, per tidal datum (for example MHHW, MSL, MLLW) and scenario, from the **right tide station** | Station choice is professional judgment: check the regulatory station list for your jurisdiction for the nearest gauges. If a supplied table is from the wrong station, do not silently accept or reject it: **run both and report the difference** |
| **Boundary and asset layers** | Reprojected to the DEM's CRS and clipped to the analysis frame; coverage checked | Stop and report gaps |

## Core rules (frozen across every variant)

1. Clip the DEM and all vectors to the analysis boundary first.
2. For each scenario, decade and tidal datum there is one water surface `W` in the DEM's datum and
   units. Per pixel: `inundated = DEM <= W`. No unit or datum conversion at comparison time.
3. **Plain bathtub, no hydrologic connectivity.** State this caveat in every output.
4. **NoData is treated as open water today and excluded** from numerator and denominator: the
   analysis measures inundation of land that is dry now.
5. Optional depth: `depth = W − DEM` where inundated.
6. Exposure: rasterize polygons to the DEM grid and count pixels over valid cells
   (`% = inundated area / valid land area in the polygon`); sample the DEM at points and lines and
   count exposed features; report features sited on NoData separately.
7. Compute cell area exactly; do not assume square pixels.

## Sensitivity protocol (what makes the numbers defensible)

Hold the core rules fixed and vary **one input at a time**, each in its own numbered notebook or
script that never overwrites the baseline:

- **Scenario-table source**: run with two candidate tide stations; report the difference in
  inundated percentage per scenario and decade, and whether it changes the conclusion.
- **DEM source or resolution**: re-run on an alternative DEM; report side by side, with coverage gaps.
- **Scenario or datum subset for stakeholders**: when a lead asks for different scenarios, add a
  new numbered notebook with a thin wrapper. Reuse the bathtub code; never rewrite it.

## Outputs

- One numbered notebook or script per question; the bathtub code lives in one helper module.
- Executed HTML renders and key CSV tables in a tracked `deliverables/` folder; large rasters stay
  local and untracked.
- A `SUMMARY.md` that states maturity honestly. Until the DEM's vertical accuracy has been
  assessed, label the results **preliminary**, because every bathtub number inherits that accuracy.

## Gates and evidence

- **Human gate**: the project lead approves releasing numbers for a decision, after the
  [review rubric](../../evaluation/inundation-analysis-review.md).
- **Exact checks** (may block): declared datum, units, CRS and NoData; layer coverage.
- **Professional judgment** (stays with a person): tide-station choice, the caveats, and whether
  the result is fit for the decision at hand.
- **Sensitive data**: rare-species, cultural-site and similar layers appear in internal exposure
  tables only, never as exact geometry in exported maps or HTML; say so in the delivery message.

## Instance settings

Analysis boundary, DEM source, candidate tide stations, scenario set and decades, asset layers,
the jurisdiction's regulatory station list, and where deliverables are filed.

## Status and provenance

- **Status line**: *used in production in one deployment; looking for a second.*
- **Harvested from**: a coastal sea-level-rise exposure study supported by EnviStor / Envita in
  2026 (eight notebooks: baseline plus source, resolution and scenario variants). In that study the
  choice of tide station moved the inundated share by at most about two percentage points, without
  changing the conclusion;
  that is one site's result, not a general bound.
