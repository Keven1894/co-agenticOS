# Digital Libraries and RDM — Governance Placements

Where the [core governance principles](../../core/governance/README.md) apply in repository and
research-data work.

## 1. Where a named person must approve

| Step | Why it is consequential | Who approves |
|---|---|---|
| Publishing a dataset version or minting a DOI | Version history is permanent; a DOI is cited before a correction can follow | The data owner (and, where the repository requires it, a curator) |
| Choosing or changing a licence | The depositor must hold the right to grant it; it binds every later user | The data owner; unclear cases go to the institution's counsel and library |
| Releasing data obtained from a third party (vendor API, partner, agency) | Provider terms may forbid redistribution even of data you collected | The data owner, with a written release from the provider where needed |
| Editing a published record | Creates a new public version | The data owner, after the review that found the problem |
| Deleting or withdrawing a public file | Breaks citations and downstream copies | The data owner |

## 2. Default supervision levels

| Task | Default level | Evidence to move up |
|---|---|---|
| Convert metadata between schemas | Human oversight (review after, before publication) | Conversions validated against the repository API without errors over several batches |
| Run the FAIR check and write reports | Automated (reports only) | — (it changes nothing) |
| Draft a rights review | AI assistance for the findings; HITL for any remediation | Not promoted for remediation: it changes public records |
| Publish or edit a public record | HITL, never higher | Never promoted (irreversible public action) |

**Professional judgment in this field** (stays at AI assistance): whether data are fit to release,
whether a licence is legally sound, who counts as an author.

## 3. Exact and statistical checks

| Check | Kind | May it block or approve? |
|---|---|---|
| Persistent identifier exists and resolves | Exact | Yes |
| Required metadata fields present; values in the controlled vocabulary | Exact | Yes (blocks publication until fixed) |
| Licence field populated with a recognised licence | Exact | Yes |
| Overall automated FAIR score | Statistical (a heuristic over many signals) | **No**: it flags for a curator; it never approves publication |
| "Metadata are rich enough" judged by a model | Statistical | No |

## 4. Advisors and authorities

| Component | Kind | On failure |
|---|---|---|
| FAIR scorer | Advisor | Report that the score is missing; the curator reviews without it |
| Repository API permission check | Authority | Refuse the write |
| Licence of an upstream source unknown | Authority | Treated as **not** open: never defaulted to CC0 |

## 5. Where live state and canon live

- **Live state**: the repository itself (read through its API: version state, licence, files),
  never a local draft of the metadata.
- **Canon**: the dataset's rights record (`rights.md` or equivalent) and the team's register of
  upstream providers' terms, each with the date it was read.

## 6. Sensitive data

| Category | Rule |
|---|---|
| Locations of protected species or sites | Decided and recorded per dataset before publication; generalize or withhold |
| Private home locations (for example, citizen-science sensor hosts) | Aggregate or offset |
| Student and staff personal data in public pages | Follow the institution's education-privacy rules |
| Provider-restricted raw data | Never in public stores or public download APIs |
