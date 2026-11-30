# GIS — Governance Placements

Where the [core governance principles](../../core/governance/README.md) apply in geospatial work.

## 1. Where a named person must approve

| Step | Why it is consequential | Who approves |
|---|---|---|
| Publishing a map, layer or dataset outside the team (web map, data portal, DOI) | Public, and often cited or reused before a correction can reach readers | The data owner or project lead |
| Releasing analysis numbers for a decision (exposure counts, % inundated) | Decisions are made on them; a later correction does not undo the decision | The project lead, after the [review rubric](evaluation/inundation-analysis-review.md) |
| Starting a large download (for example, above a few hundred megabytes) or a multi-year harvest | Costs storage, bandwidth and quota; may breach a provider's fair-use terms | The operator, after the expected size is stated |
| Sharing sensitive locations in any form beyond internal tables | Cannot be recalled once published | The data owner, with the agreement of whoever supplied the data |

## 2. Default supervision levels

| Task | Default level | Evidence to move up |
|---|---|---|
| Discover and download one small granule from a public archive | Human oversight (review after) | Repeated receipts with matching checksums and no access errors |
| Run a frozen analysis on new inputs | HITL (approve the inputs before the run) | Input checks pass on several runs; outputs reproduce |
| Change an analysis method | AI assistance | Not promoted: method choice is professional judgment |

**Professional judgment in GIS** (stays at AI assistance): choosing the method and its caveats,
choosing which tide station or reference dataset is authoritative for a site, and deciding whether
an analysis is good enough to inform a decision.

## 3. Exact and statistical checks

| Check | Kind | May it block or approve? |
|---|---|---|
| Checksum (sha256) of a downloaded file | Exact | Yes |
| Declared coordinate reference system, vertical datum, units and NoData value | Exact | Yes: an undeclared one blocks the analysis |
| A small byte-range probe returns data, not a login page | Exact | Yes |
| Automatic land-cover or feature classification | Statistical | No: flag for review |
| "This result looks plausible" from a model | Statistical | No |

## 4. Advisors and authorities

| Component | Kind | On failure |
|---|---|---|
| Archive search service | Advisor | Report that discovery failed; download nothing |
| Access-token validation | Authority | Expired or invalid → stop before any request for data |
| Download size limit | Authority | Above the limit → stop unless the operator raised it explicitly |

## 5. Where live state and canon live

- **Live state**: the data catalog or receipts store (what was collected, when, with which checksum).
- **Canon**: the frozen analysis method (rules and helper code) for each project; variants live in
  separate, numbered notebooks or scripts and never overwrite the baseline.

## 6. Sensitive data

| Category | Rule |
|---|---|
| Locations of rare or protected species, cultural or archaeological sites | Internal exposure *tables* only; never exact geometry in exported maps, web pages or HTML reports. State in the delivery message that this was checked |
| Private home locations (for example, sensor hosts) | Aggregate or offset before any public output |
| Data under a provider's no-redistribution terms | May be analysed; raw files never placed in public stores |
