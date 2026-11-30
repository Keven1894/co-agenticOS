# Principle 1 — Accountable Human Gate

## Rule

No AI-produced or AI-assisted work moves into an **irreversible or consequential state** until a
**named person** takes an **explicit, logged action**.

A step that is missing any of the three parts is a checklist item, not a gate.

## Why

The question behind every gate is: *who is accountable if this turns out to be wrong, and can we
prove it?*

- **Irreversible or consequential**: publishing data, minting a DOI, sending an external email,
  deleting a resource, rotating a credential, shipping code to production, spending money,
  signing a contract. A gate on something trivially reversible (saving a draft) is just a save button.
- **Named person**: not "someone reviewed it at some point", but an identifiable person whose
  approval is attributable afterwards (a user name in a database row, a commit author, a login session).
- **Explicit, logged action**: a click, an approval call, a merged pull request. Something that
  leaves a record, not an assumption that "someone probably looked".

Steps that fail one of the three are skipped silently under time pressure. That is the common
failure mode behind the incidents that led to the gates in the reference implementation.

## What it requires

- The approval is bound to **one actor and one action**, and can be traced afterwards.
- An **automatic check** (a test, a validator, a model acting as judge) may run *before* the
  person and make their job easier. It **never replaces** the person's logged action.
- The agent cannot approve its own action, and cannot change who is allowed to approve.

## When something fails

No approval means no action. The refusal is visible to the agent, so it can report that it is
waiting instead of retrying or finding another route.

## Reference implementation

**EnviStor / Envita** (a research-data platform) places gates in three kinds of step, with one
shared mechanism:

| Placement | Example |
|---|---|
| **Curation**: AI output becomes approved data or canonical knowledge | A manager reviews a processed dataset before it is marked complete |
| **Irreversible public action** | A dataset draft becomes a published record with a DOI only when a person triggers it |
| **Change and infrastructure** | Deleting resources, rotating credentials, DNS or TLS changes, direct edits to a production database, and pushing to a public repository all wait for a person |

The shared mechanism is a **reviewer page**: the agent's proposal and the person's decision are
stored in separate database tables, with an append-only log of every decision, so it is always
clear which part the agent wrote and which part the person decided.

**Maturity, stated honestly.** In the reference implementation most gates are enforced by the
agent's instructions, not by code that intercepts the call. The reviewer pages, which record
decisions in a database, are the exception. An interceptor that refuses the call without a
logged approval is the stronger form, and is the direction of travel.

## Status

- **Support**: experience, plus a direct argument (accountability needs attribution).
- **Independence: B1.** Three sibling agents in the same deployment, including the
  [DIVA case study](../../domains/digital-libraries/examples/dataverse-diva/README.md), have their own
  approval steps. A research-assistant agent derived from Envita has a command-line approval step;
  because it was derived, it does not count as independent.
- **Portability: P0.** Not yet adopted by an agent in another field.
- **Status line**: *implemented in several agents built by one team; looking for an independent
  implementation.*

## What a domain pack decides

- **Where** the gates sit in that field's workflow (for example: before a map is published, before
  a tax return is filed, before a dataset receives a DOI).
- **Who** may approve each kind of step.
- Which steps count as consequential in that field even if they look reversible.

Related: [supervision level](03-supervision-level.md) (irreversible or external actions never
move above "person approves before"), [evidence class](02-evidence-class.md).
