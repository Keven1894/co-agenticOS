# Principle 4 — Fail Direction Follows Recoverability

## Rule

When a component fails or an input is missing, decide which way the system fails by asking what
the component **is**:

- An **advisor** adds information: it annotates, ranks, suggests or enriches. **Advisors fail open**:
  the work continues without the advice.
- An **authority** decides what is allowed: who may act, what may be seen, what may be sent.
  **Authorities fail closed**: when in doubt, the answer is the most restrictive one.

## Why

The rule follows from recoverability.

- If an advisor is down and the work continues without it, the result is a little worse and the
  loss is visible and recoverable (results in a plainer order, a message without an annotation).
  Stopping all work because an advisor is down turns a small degradation into an outage.
- If an authority is down and the system guesses permissively, it may expose data or perform an
  action no one was allowed to perform. That may not be recoverable. Refusing is recoverable:
  the person retries once the authority is back.

Getting this backwards in either direction is a common design error: an optional ranking service
that blocks searches, or a permission check that grants access when its lookup times out.

## What it requires

- Every component that can fail is labelled **advisor** or **authority** in its design.
- An advisor never holds the power to block what it advises on (see [evidence class](02-evidence-class.md)).
- An authority's unknown or missing value maps to its **most restrictive** value, explicitly, in code.
- A fail-open path leaves a trace that the advice was missing, so the gap is visible.

## When something fails

That is the whole principle: advisors degrade gracefully and say so; authorities refuse and say so.

## Reference implementation

**EnviStor / Envita** applies it across its retrieval and messaging layers:

| Component | Kind | On failure |
|---|---|---|
| Result reranker | Advisor | Results are returned in their merged order |
| Annotators on outgoing messages | Advisor | The message is sent without the annotation |
| One knowledge store during a search across several stores | Advisor | If it times out, results come from the other stores and the missing store is named in the response |
| A machine's role (may this machine send external messages?) | Authority | If the role registry is unreachable, the machine acts as a read-only follower |
| Security tier of a knowledge item | Authority | An item with no tier gets the most restrictive tier |
| The set of stores a caller may search | Authority | A request outside the set is refused before any store is touched |
| An unknown duplicate-check mode | Authority | Falls back to observe-only, the mode that changes nothing |

## Status

- **Support**: argument first; the recoverability reasoning holds in any field.
- **Independence: B0** as a stated, labelled rule. Fail-safe defaults for permission checks are
  long-standing security practice; the explicit advisor/authority split is this framework's
  formulation.
- **Portability: P0.**
- **Status line**: *the argument holds; applied systematically in one system so far; looking for a
  second implementation.*

## What a domain pack decides

- Which components in that field's agents are advisors and which are authorities.
- For each authority, what its most restrictive value is.
