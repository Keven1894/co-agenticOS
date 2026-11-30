---
name: fair-compliance-check
description: Assess a dataset's metadata against the 15 FAIR sub-principles (Findable, Accessible, Interoperable, Reusable), separate the exact checks from the heuristic ones, and write a report that flags problems for a curator. Use before publication and when auditing published datasets. The score never approves publication on its own.
metadata:
  pack: digital-libraries
  status: seed
  generality: domain
  independence: B0
  portability: P0
---

# FAIR Compliance Check

## Purpose

Give a curator a consistent, per-principle view of how FAIR a dataset's metadata are, with concrete
recommendations, before the dataset is published or when published datasets are audited.

## When to use, and when not

- Use when: preparing a dataset for publication; auditing a collection; comparing metadata quality
  across batches.
- Do **not** use as: the publication decision. The check informs a curator; it does not replace one.

## What is checked

The 15 sub-principles of the FAIR Guiding Principles (Wilkinson et al., *Scientific Data*, 2016),
each marked **exact** (a script can decide it) or **heuristic** (a script can only estimate it):

| Sub-principle | Example check | Kind |
|---|---|---|
| F1 globally unique, persistent identifier | A DOI or other PID is present and resolves | Exact |
| F2 rich metadata | Number and completeness of descriptive fields | Heuristic |
| F3 metadata include the data's identifier | PID appears in the metadata record | Exact |
| F4 registered in a searchable resource | Record is indexed by the repository search | Exact |
| A1 retrievable by identifier over a standard protocol | PID resolves over HTTPS | Exact |
| A1.1 open, free protocol | HTTPS | Exact |
| A1.2 authentication where needed | Restricted files declare an access route | Exact |
| A2 metadata outlive the data | Repository policy keeps metadata after withdrawal | Exact (policy lookup) |
| I1 formal, shared representation | Standard schema (for example, a Dataverse metadata block, DataCite, EML) | Exact |
| I2 FAIR vocabularies | Subjects and keywords drawn from controlled vocabularies | Heuristic |
| I3 qualified references | Related publications and datasets linked with relation types | Heuristic |
| R1 rich, accurate attributes | Description, methods and coverage present | Heuristic |
| R1.1 clear licence | Recognised licence in the licence or terms field | Exact |
| R1.2 provenance | Sources and processing described | Heuristic |
| R1.3 community standards | Field-appropriate standard used | Heuristic |

## Procedure

1. Read the metadata **from the repository API**, not from a local draft.
2. Run every exact check; record pass or fail with the evidence (field and value).
3. Run the heuristic checks; record a score per sub-principle and the signals behind it.
4. Write a JSON report and a readable Markdown summary per dataset, plus a collection summary.
   Keep exact failures and heuristic scores in separate sections.
5. Archive the report with the dataset version it describes.

## Outputs

Per-dataset JSON and Markdown reports; a collection summary; recommendations ordered by impact
(licence first: a missing or unclear licence blocks reuse regardless of everything else).

## Gates and evidence

- **Exact failures** (missing PID, missing licence, required field empty, value outside the
  vocabulary) **block publication** until fixed.
- **Heuristic scores** only flag. A low score sends the dataset to a curator; a high score approves
  nothing.
- **Calibration**: before heuristic scores are used to prioritize work at scale, compare them with
  a curator's judgment on a sample ([rubric](../../evaluation/fair-check-calibration.md)).
- **On failure**: if the repository API is unreachable, report "not assessed"; never score a local draft as if it were the record.

## Instance settings

Repository API base URL and token (by environment-variable name, never by value), the metadata
schema in use, controlled vocabularies, and where reports are archived.

## Status and provenance

- **Status line**: *ran on one batch of 68 datasets in one deployment; that implementation was retired
  in 2026 when its pipeline was replaced; looking for a new implementation and a second user.*
- **Harvested from**: the curation pipeline of EnviStor / Envita. This contract adds the split between
  exact checks (which may block) and heuristic ones (which may only flag).

**Status note**: like the EML mapping, this is kept as a contract for new implementations; it is not a
ready-to-run tool.
