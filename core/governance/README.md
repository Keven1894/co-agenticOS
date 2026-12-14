# Governance Principles
### What every co-agenticOS domain inherits

The [manifesto](../manifesto/00-principles.md) sets the culture. This folder states the
**governance principles** that turn that culture into rules a team can check. Every domain
pack (`domains/<domain>/`) inherits them and decides *where* they apply in its own work.

The list is kept short on purpose. A principle belongs here only if it holds in any field
(law, tax, GIS, digital libraries, software) without changing its logic.

| # | Principle | One line |
|---|---|---|
| 1 | [Accountable human gate](01-accountable-human-gate.md) | Nothing irreversible happens until a named person takes an explicit, logged action |
| 2 | [Evidence class](02-evidence-class.md) | Only exact evidence may block or auto-approve; statistical evidence may only annotate, recommend or hold back |
| 3 | [Supervision level](03-supervision-level.md) | How closely a person supervises is set per agent, task and environment, and moves only on evidence |
| 4 | [Fail direction follows recoverability](04-fail-direction.md) | Advisors fail open; authorities fail closed |
| 5 | [Source authority](05-source-authority.md) | Live state is read, not searched; when sources disagree, a fixed precedence applies and the disagreement is shown |

### Candidates gathering independent evidence

Candidate rules live under `candidates/` until they have independent adoption evidence and review:

| Candidate | One line | Status |
|---|---|---|
| [Handoff and review integrity](candidates/06-handoff-and-review-integrity.md) | Separate progress handoff from file backup, preserve conflict evidence, gate capture/outbound calls independently, and publish reviewed catalogs atomically | B0 / P0 (candidate) |

---

## How each principle is written

Every file has the same parts:

1. **Rule**: the principle in one or two sentences.
2. **Why**: the reasoning.
3. **What it requires**: the properties that must hold.
4. **When something fails**: what the system does on an outage or a missing input.
5. **Reference implementation**: one system that implements it, described without its private details.
6. **Status**: how much evidence stands behind the principle (see below).
7. **What a domain pack decides**: the parts left to each field.

## How to read the status line

A principle that one team invented in one system may be that team's habit rather than a
general need. So each principle says how far it has been confirmed outside the system it
came from, on two separate scales.

**Independence** (did someone else arrive at the same thing on their own?):

| Level | Meaning |
|---|---|
| **B0** | Only the originating system has it |
| **B1** | A sibling agent in the same deployment has it (same team and infrastructure, so not independent) |
| **B2** | A separate system built by the same team has it |
| **B3** | An independent outside party or standard has it |

**Portability** (did an agent in another field adopt it, and did it hold up?):

| Level | Meaning |
|---|---|
| **P0** | Not yet adopted outside the originating system |
| **P1** | Adopted by one agent in another field |
| **P2** | Adopted and working in two or more other fields |

**Kind of support.** Some principles rest on **argument** (a first-principles reason that does not
depend on how many systems use it). Others rest on **experience** (they worked where they were
tried). The status line says which.

**The rule for this folder.** A principle may be called *established practice* only at B2 or
higher, or P2 or higher. Below that it is published as **rule + reason + one reference
implementation + an honest status line**, for example "implemented in one deployment so far;
looking for a second implementation". Today **none of the five has reached that bar**, and each
says so. Status lines are upgraded as new implementations are reported.

**Help wanted.** If your system implements one of these principles, or deliberately does the
opposite and it works, open an issue or a pull request with a short description. A second
implementation is the most valuable contribution this folder can receive.

---

## What is *not* here

- **Execution mechanisms** (effect gating across several machines, idempotency for agents that
  rewrite their own requests, memory-boundary enforcement, published contract surfaces) are
  specified in [AgentLoom](https://github.com/Keven1894/AgentLoom) and implemented in
  [agentloom-runtime](https://github.com/Keven1894/agentloom-runtime). A principle here may point to
  one of them as the place where it is enforced.
- **Field-specific placements** (which steps in a GIS pipeline need a human gate, which data are
  sensitive in a tax workflow) belong to the domain packs.
- **Instance details** (host names, table names, thresholds) belong to the instance.

**When an agent is offered as a service**, its descriptor carries one governance field per principle
(release boundary, human gates, supervision level, evidence class, effect class, sensitivity, source
authority, provenance): see the [agent service descriptor template](../../templates/agent-service-descriptor/README.md).

**Origin.** These five principles were extracted from the EnviStor / Envita research-data
platform and its sibling agents during the 2026 AgentLoom framework review, then screened for
generality: each was judged able to work unchanged in an unrelated field before it was
published here.
