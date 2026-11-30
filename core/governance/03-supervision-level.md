# Principle 3 — Supervision Level

## Rule

How closely a person supervises an agent is set **per agent, per task and per environment**, not
for the agent as a whole. There are four levels:

| Level | Who acts | Where the person is |
|---|---|---|
| **AI assistance** | A person | The person does the work and is accountable; the agent drafts, retrieves, suggests |
| **Human-in-the-loop (HITL)** | The agent prepares a specific action | A named person approves it **before** it takes effect |
| **Human oversight** | The agent acts on its own within an approved task | A person reviews **after**, with the power to veto and roll back |
| **Automated** | Code or an agent | No item-by-item review; rules, validators, audit logs and sampling |

"Human-in-the-loop" and "human oversight" are **different levels**: approval before versus review
after. Writing "human oversight at every step" blurs them.

A level moves **up only on evidence** and **down after an incident**.

## Why

- The same agent can be trustworthy on one task and not on another. Pulling public data for one
  station and one period is not the same task as publishing a dataset.
- Trust that grows with time alone ("it has been fine for three months") drifts. Evidence that
  the agent handles ordinary cases, stays within its task and stops on errors is what justifies
  less supervision.
- Some kinds of work stay supervised regardless of evidence, because the cost of an error is set
  by its consequence, not by how often it happens.

## What it requires

**Promotion needs evidence.** Typical evidence for each step up:

| Step | Evidence |
|---|---|
| AI assistance → HITL | It gets ordinary cases right (otherwise approving each item means redoing each item) |
| HITL → human oversight | It stays within its task, stops safely on errors, and its errors can be undone before release |
| Human oversight → automated | Measured reliability over repeated runs, plus a check with a measured detection rate and a sampling plan |

**Two kinds of work are never promoted on evidence:**
- **Irreversible or external actions** (publishing or minting a DOI, external email, deleting
  resources, credentials, direct changes to a production database): never above HITL. This is
  where the [accountable human gate](01-accountable-human-gate.md) applies.
- **Scientific or professional judgment** (whether a conclusion holds, whether data are fit to
  release, whether advice is sound): stays at AI assistance. An agent cannot be accountable for
  a conclusion.

**Demotion.** An incident on a task drops it one level until the evidence is rebuilt.
A new model, a new skill version or a new upstream data source counts as a new version and is
re-checked.

## When something fails

The level is lowered, never silently raised. If the evidence for a level is missing or out of
date, the task runs at the level the evidence supports.

## Reconciling with action-category levels

Many teams, including the [DIVA case study](../../domains/digital-libraries/examples/dataverse-diva/.cursor/rules/workflows/autonomy.md),
define levels **by kind of action**. DIVA's four levels map onto this principle as follows:

| DIVA level | What it covers | Supervision level |
|---|---|---|
| 1 Autonomous | Read-only work: answering, searching, explaining, drafting plans | Automated (no side effects) |
| 2 Supervised: propose, approve, execute | Implementing features, fixing bugs, deploying | HITL |
| 3 Collaborative: discuss, decide, execute | Architecture, schema and security-policy changes | AI assistance (the person decides) |
| 4 Prohibited unless asked | Unrequested refactoring, deleting files, changing its own authority | Outside the agent's permitted actions; becomes HITL only on an explicit request |

The two approaches agree on the shape. This principle adds three things DIVA's version lacks:
- the **unit is the task**, so one agent can be at different levels for different tasks;
- **movement is driven by evidence and incidents**, not by elapsed months or a felt trust score;
- an explicit **human oversight** level (act now, review after with rollback), which DIVA does not have.

An action-category table remains a good **default placement** for a new agent. Domain packs should
publish theirs in the four-level vocabulary above.

## Reference implementation

**EnviStor / Envita** keeps a **task card** for each agent × task × environment, holding the current
level, the evidence behind it, the gate, and the triggers for demotion. A build step refuses a card
whose level is higher than its evidence supports, unless an override names the person and the reason.
Readiness evidence is graded with the *Agentic Product Maturity Ladder* v0.1 from the MLCommons AI
Risk & Reliability Working Group (2025); that ladder does not itself assign supervision levels, so
using it as a promotion gate is this implementation's own adaptation.

**Maturity, stated honestly**: in the reference implementation this scheme is a proposal under
discussion, and its thresholds are examples.

## Status

- **Support**: experience and argument. The idea of graded autonomy, chosen separately from
  capability, has **independent support in the literature**: Feng, McDonald and Zhang, *Levels of
  Autonomy for AI Agents* (2025, [arXiv:2506.12469](https://arxiv.org/abs/2506.12469)); Morris et
  al., *Levels of AGI* (ICML 2024, [arXiv:2311.02462](https://arxiv.org/abs/2311.02462)); and
  Singapore IMDA's *Model AI Governance Framework for Agentic AI* (2026), which also asks for human
  approval at high-stakes or irreversible actions.
- **Independence: B1, with a conflict now reconciled** (DIVA's category-based levels, above).
  The specifics here (rating per task, promotion on evidence, demotion after incidents, the two
  never-promoted kinds of work) are implemented in one system.
- **Portability: P0.**
- **Status line**: *the general idea is independently supported; the per-task, evidence-driven form
  is a proposal implemented in one system; looking for a second implementation.*

## What a domain pack decides

- The default level for each common task in that field.
- What counts as "irreversible or external" in that field, beyond the general list.
- What counts as professional judgment in that field (for example: a legal opinion, a diagnosis,
  a hydrological conclusion), which stays at AI assistance.
