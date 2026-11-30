# Digital Libraries and Research Data Management Domain Pack

**Scope**: Agent-assisted work in institutional repositories and research data management (RDM):
running a repository platform, preparing metadata, checking datasets against the FAIR principles,
and clearing rights before publication.
**For**: library and research-data teams whose agents help curate and publish datasets.
**Status**: in use (repository operations) · seed (RDM / FAIR publication) · independence B0 · portability P0

---

## Contents

| File | What it is |
|---|---|
| [abstract.md](abstract.md) | Domain definition, challenges, and the DIVA case study summary |
| [knowledge-management.md](knowledge-management.md) | Rules-as-memory for repository agents (from DIVA) |
| [workflow-patterns.md](workflow-patterns.md) | Plan-first discipline and other workflow rules (from DIVA) |
| [governance.md](governance.md) | Where people approve, supervision defaults, exact vs statistical checks, sensitive data |
| [skills/fair-compliance-check](skills/fair-compliance-check/SKILL.md) | Contract: score a dataset's metadata against the 15 FAIR sub-principles; flag, never approve |
| [skills/publication-rights-review](skills/publication-rights-review/SKILL.md) | Check authorship, licence, upstream terms, approvals and sensitivity before and after publication |
| [skills/eml-to-dataverse-mapping](skills/eml-to-dataverse-mapping/SKILL.md) | Contract: field mapping from Ecological Metadata Language (EML) to a Dataverse citation block |
| [evaluation/fair-check-calibration.md](evaluation/fair-check-calibration.md) | How to calibrate an automated FAIR score against a curator's judgment |
| [examples/dataverse-diva/](examples/dataverse-diva/README.md) | DIVA: a repository-operations agent, full rule set |

**RDM / FAIR publication** (governance, the three skills and the rubric) was added in 2026 as an
extension of the original digital-libraries pack.

## Inherited principles

Everything in the [core governance principles](../../core/governance/README.md) applies.

## Reference agents

- **DIVA**, a repository-operations agent for a university's Dataverse installation (see the case
  study; its figures are the operating team's own reports).
- **EnviStor / Envita**, a research-data platform whose publication pipeline supplied the RDM / FAIR
  skills. The rights review is in production there; the FAIR check and the EML mapping ran on one
  batch of 68 datasets and their scripts were later retired, so they are published as contracts.

## Status

- **Independence: B0** for the RDM / FAIR skills (one deployment). DIVA's rules are a separate
  lineage in the same organization.
- **Portability: P0.**
- **Looking for**: a second repository team to run the FAIR check or the rights review and report
  what had to change.
