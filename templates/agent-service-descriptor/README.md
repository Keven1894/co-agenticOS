# Agent Service Descriptor — Governance Fields

When an agent is offered as a service (to another agent, another team, or a public catalog), the
descriptor that publishes it usually says **what it can do** and **how to call it**. That is not
enough for the caller to use it responsibly. The caller also needs to know **what the outputs may be
used for, how much to trust them, and where a person must step in**.

This template defines the governance fields every co-agenticOS agent service descriptor carries.
Each field comes from one of the [core governance principles](../../core/governance/README.md). The
fields are format-neutral: they can be placed in an MCP server's metadata, an OpenAPI extension, or
the governance object of a geospatial agent-service descriptor.

See [`governance-fields.example.yaml`](governance-fields.example.yaml) for a filled-in example.

---

## The fields

| Field | What it says | Values | Principle |
|---|---|---|---|
| `release_boundary` | Who may see the outputs and what they may be used for: the audience, whether outputs may be published, whether they may receive a DOI, and what claims they may support | `audience`: `team` · `organization` · `partners` · `public`; `publishable`: yes/no; `doi_eligible`: yes/no; `claims`: free text | [1 human gate](../../core/governance/01-accountable-human-gate.md), sensitivity |
| `human_gates` | Every point where a named person must approve before the output becomes consequential | list of `{placement, approver_role, record}`; `placement` is `curation` · `public_action` · `change` | [1 human gate](../../core/governance/01-accountable-human-gate.md) |
| `supervision_level` | The default level per exposed task | `ai_assistance` · `hitl` · `human_oversight` · `automated` | [3 supervision level](../../core/governance/03-supervision-level.md) |
| `evidence_class` | How far each kind of output can be trusted | `exact` · `calibrated` · `uncalibrated`; for `calibrated`, a reference to the calibration | [2 evidence class](../../core/governance/02-evidence-class.md) |
| `effect_class` | What calling the service can change in the world | `read_only` · `internal_write` · `external_effect` | [1 human gate](../../core/governance/01-accountable-human-gate.md), [4 fail direction](../../core/governance/04-fail-direction.md) |
| `data_sensitivity` | Categories of sensitive data the service may touch, and the rule for each | list of `{category, rule}` | domain pack `governance.md` §6 |
| `source_authority` | Where answers come from, and which source wins on a conflict | list of `{source, authority}`, `authority` is `live_state` · `canon` · `history` | [5 source authority](../../core/governance/05-source-authority.md) |
| `provenance_and_reproducibility` | Whether each output records its inputs, whether a rerun gives the same result, and how outputs are validated | `{provenance, reproducibility, validation}`, each `{supported: yes/no, description}` | 2, 5 |
| `on_failure` | What the service does when a dependency fails | per dependency: `advisor` (fails open, says so) or `authority` (fails closed) | [4 fail direction](../../core/governance/04-fail-direction.md) |

## Rules for filling it in

1. **Declare per task, not per service**, where tasks differ. A service that both searches a catalog
   and mints download links has two effect classes.
2. **`external_effect` implies a gate.** A task with `effect_class: external_effect` must list a
   `human_gates` entry with `placement: public_action` or `change`, and its supervision level is at
   most `hitl`.
3. **Statistical outputs say so.** If an output is a model's judgment, a similarity score or a
   heuristic, its `evidence_class` is `calibrated` (with the calibration cited) or `uncalibrated`.
   Never `exact`.
4. **Reproducibility is claimed only when true.** Outputs of a language model at non-zero
   temperature, or of a service whose upstream data change, are not reproducible; say so.
5. **No secrets and no instance coordinates** in the published descriptor: name credentials by the
   environment variable a caller must set, never by value.

## Mapping to other descriptor formats

- **MCP servers**: the fields go into the server's published metadata, with one entry per tool or
  per capability profile.
- **Geospatial Agentic Services (GAS)** ([GIBD2015/Geospatial-Agentic-Services](https://github.com/GIBD2015/Geospatial-Agentic-Services)):
  its `DescribeAgent` response has an open `governance` object and a free-form `extensions` object,
  and a `provenance_and_reproducibility` object with the same three statements. The fields above fit
  there without a schema change. A worked mapping is planned in the AgentLoom framework.

## Status

- **Independence: B0.** The field set is drawn from one deployment's practice and has not yet been
  used in a published descriptor.
- **Looking for**: a first service published with these fields, ideally in an external descriptor
  format, which would be the first independent binding.
