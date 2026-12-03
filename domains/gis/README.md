# GIS Domain Pack

**Scope**: Agent-assisted geospatial work: collecting remote-sensing and other spatial data, and
running spatial analyses whose numbers feed decisions or publications.
**For**: research groups and agencies whose agents fetch, process and analyse spatial data.
**Status**: seed · independence B0 · portability P0

---

## What this pack covers

- Collecting spatial data from public archives in small, verifiable pulls, with a receipt.
- Spatial analyses that produce defensible numbers (for example, flood exposure of assets under
  sea-level-rise scenarios), with frozen core rules and one-variable-at-a-time sensitivity tests.

Out of scope: building GIS software (see the
[GIS Agent Platform example](../research-engineering/examples/Agent-dev-GIS-Research/README.md)
in research engineering), and map design for publication (the
[scientific visualization](../scientific-visualization/README.md) pack's
[publication map composition](../scientific-visualization/skills/publication-map-composition/SKILL.md)).

## Contents

| File | What it is |
|---|---|
| [governance.md](governance.md) | Where people approve, supervision defaults, exact vs statistical checks, sensitive locations |
| [skills/earth-observation-granule-collection](skills/earth-observation-granule-collection/SKILL.md) | Verify access, discover one granule, download with checksums, write a receipt |
| [skills/dem-bathtub-inundation-analysis](skills/dem-bathtub-inundation-analysis/SKILL.md) | Inundation and exposure from a raw elevation model, with a sensitivity protocol |
| [evaluation/inundation-analysis-review.md](evaluation/inundation-analysis-review.md) | Rubric for reviewing an inundation analysis before its numbers are used |

## Inherited principles

Everything in the [core governance principles](../../core/governance/README.md) applies. This pack
only says where they apply in geospatial work.

## Reference agent

Harvested from **EnviStor / Envita**, a research-data platform for environmental data whose agents
collect satellite and monitoring data and support coastal flood analyses. Both skills ran in
production there in 2026; the inundation method came from a coastal sea-level-rise study the
platform supported.

## Status

- **Independence: B0.** Only the originating deployment uses these skills.
- **Portability: P0.**
- **Looking for**: a second GIS team to run either skill on its own data and report what had to change.
