# Inundation Analysis Review

**Evaluates**: [dem-bathtub-inundation-analysis](../skills/dem-bathtub-inundation-analysis/SKILL.md)
before its numbers are released for a decision.
**Grader**: a person, with script support for the exact criteria · **Label provenance**: gold
(a person's review)

| # | Criterion | Kind | Pass | Fail |
|---|---|---|---|---|
| 1 | DEM vertical datum, units, CRS and NoData are declared in the summary | Exact | All four stated | Any missing |
| 2 | Scenario table is in the same vertical datum as the DEM, and its tide station is named | Exact | Both | Either missing |
| 3 | NoData excluded from numerator and denominator | Exact (code check) | Excluded | Counted as land or as flooded |
| 4 | The no-connectivity caveat appears in every output | Exact | Present everywhere | Missing anywhere |
| 5 | Baseline untouched by variants | Exact (version history) | Variants in separate files | Baseline edited |
| 6 | At least one sensitivity run (station or DEM) reported | Exact | Present, with differences | Absent |
| 7 | Sensitive layers appear only in internal tables | Exact (inspect exports) | No exact geometry in exports | Any exposed |
| 8 | Maturity label matches the DEM accuracy assessment | Judgment | "Preliminary" until assessed | Overstated |
| 9 | Tide-station choice is justified for the site | Judgment | Reasoned, with the alternative's effect shown | Asserted |

**Overall**: every exact criterion must pass. Judgment criteria are written up for the project
lead, who makes the release decision (core principle 1).
