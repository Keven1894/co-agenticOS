# FAIR Check Calibration

**Evaluates**: the heuristic part of [fair-compliance-check](../skills/fair-compliance-check/SKILL.md)
**Grader**: a curator (gold) compared with the automated scorer · **Label provenance**: produces the
calibration that lets the scorer's heuristic scores be called *calibrated*

Until this has been done, the scorer's heuristic results are **uncalibrated**: they may order a
curator's queue but may not be reported as quality measurements (core principle 2,
[evidence class](../../../core/governance/02-evidence-class.md)).

## Procedure

1. Draw a sample of datasets that spans the score range (for example 20, stratified by score).
2. A curator rates each heuristic sub-principle (F2, I2, I3, R1, R1.2, R1.3) as *meets*, *partly*
   or *does not meet*, **without seeing the automated scores**.
3. Compare per sub-principle.

| # | Criterion | Kind | Pass | Fail |
|---|---|---|---|---|
| 1 | Sample spans low, middle and high scores | Exact | All three bands present | Missing a band |
| 2 | Curator blind to scores | Process | Recorded as blind | Not blind |
| 3 | Agreement per sub-principle (curator band vs score band) | Measured | Reported with the count of items | Not reported |
| 4 | Disagreements explained | Judgment | Each disagreement has a note (scorer wrong, curator wrong, rule unclear) | Unexplained |

**Overall**: report agreement per sub-principle. A sub-principle whose agreement the team judges too
low keeps its *uncalibrated* label, and its heuristic is revised before the next round.
