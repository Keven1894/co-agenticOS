# Principle 5 — Source Authority and Conflict Resolution

## Rule

1. **Live state is read, never searched.** Questions about current status (who is doing what, is
   this task done, what was decided last week) are answered by reading the system that holds
   that state, not by similarity search over documents that mention it.
2. **A fixed precedence decides between sources:**
   - for **status**, structured state outranks narrative text;
   - for **design**, the curated canonical documents outrank plans;
   - **plans are history** (provenance) until something in them is explicitly promoted into the canon.
3. **When sources disagree, apply the precedence and show the disagreement.** Never merge
   conflicting sources silently.

## Why

- A document that says "task X is in progress" was true when it was written. A similarity search
  will happily return it months later. The task table knows the current answer.
- Plans describe intentions. If a plan is treated as the design, abandoned ideas resurface as
  facts. Promotion into the canon is the moment a team says "this is now how it works".
- A silent merge hides the evidence a person needs to notice that something is out of date.
  Showing the conflict costs one sentence and often surfaces a stale document.

## What it requires

- Every cited source carries a **stable identifier**, so a person can check it.
- Promotion of plan content into canonical documents is an **explicit act**, recorded like any
  other change.
- The answer says which source it relied on for status and which for design.

## When something fails

If the structured state cannot be read, the answer says so and labels any document-based answer
as narrative (possibly out of date) rather than presenting it as current.

## Reference implementation

**EnviStor / Envita** routes questions by kind. Status questions go to structured reads of its
task, project and message records. Design questions go to its curated knowledge graph and
architecture documents. Plans are retrieved as history. Retrieved items carry their source, how
authoritative it is, the date it reflects, and its successor if it has been superseded; superseded
items stay visible next to their successor instead of being dropped.

**Gap, stated honestly**: the implementation records when an item was written, not separately the
period during which it was true (no "bi-temporal" validity).

## Status

- **Support**: experience and argument.
- **Independence: B1, partial.** A sibling agent in the same deployment orders its sources by
  authority, but only within a single knowledge graph.
- **Portability: P0.**
- **Status line**: *implemented in one system, partially in one sibling agent; looking for a second
  implementation.*

## What a domain pack decides

- Which systems hold live state in that field (a case-management system, a data catalog, an issue
  tracker).
- What the canonical documents are, and who may promote content into them.
