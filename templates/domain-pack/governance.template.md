# <Field> — Governance Placements

The [core governance principles](../../core/governance/README.md) say what must hold in every
field. This file says where they apply in <field>. Each section answers the
"what a domain pack decides" part of one principle.

## 1. Where a named person must approve

*(Core principle 1: [accountable human gate](../../core/governance/01-accountable-human-gate.md))*

| Step | Why it is irreversible or consequential | Who approves | How the approval is recorded |
|---|---|---|---|
| <e.g. publish a dataset with a DOI> | <a DOI is permanent> | <data owner> | <reviewer page / signed commit / …> |

Steps that look reversible but count as consequential in this field: <…>

## 2. Default supervision levels

*(Core principle 3: [supervision level](../../core/governance/03-supervision-level.md).
Levels: AI assistance · HITL (approve before) · human oversight (review after) · automated.)*

| Task | Default level | Evidence needed to move up |
|---|---|---|
| <e.g. download public data for one site and period> | <human oversight> | <…> |

**Professional judgment in this field** (stays at AI assistance): <e.g. whether a conclusion
holds; whether data are fit to release; a diagnosis; a legal opinion>.

## 3. Exact and statistical checks

*(Core principle 2: [evidence class](../../core/governance/02-evidence-class.md))*

| Check | Exact or statistical | May it block or auto-approve? |
|---|---|---|
| <e.g. checksum matches the archive> | Exact | Yes |
| <e.g. automated quality score> | Statistical | No: it may only flag for review |

## 4. Advisors and authorities

*(Core principle 4: [fail direction](../../core/governance/04-fail-direction.md))*

| Component | Advisor or authority | On failure |
|---|---|---|
| <…> | <…> | <fail open / fail closed: …> |

## 5. Where live state and canon live

*(Core principle 5: [source authority](../../core/governance/05-source-authority.md))*

- **Live state** (read, never searched): <systems>
- **Canonical documents** (outrank plans for design questions): <documents>; promoted by <who>

## 6. Sensitive data

| Category | Example | Rule |
|---|---|---|
| <e.g. locations of protected species> | <…> | <internal tables only; never exact geometry in public outputs> |
