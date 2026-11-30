# Principle 2 — Evidence Class and Asymmetric Authority

## Rule

Only **exact** evidence may block an action or approve it automatically.
**Statistical** evidence may annotate, recommend, or hold an item back for a person to look at.
It may never be the thing that deletes, suppresses or approves.

- **Exact evidence** can be checked mechanically and gives the same answer every time:
  a key that was already used, a byte-identical file, a checksum match, a record that exists.
- **Statistical evidence** is a claim about meaning or likelihood: a similarity score, a
  classifier label, a language model's judgment, a pattern match on free text.

## Why

The two kinds of error do not cost the same.

Take duplicate detection on outgoing messages. If an exact check says "this exact message was
already sent", suppressing it is safe. If a similarity score says "this looks like the earlier
message", it may be a retry, or it may be a second, legitimate message on the same topic.
Suppressing it on that basis can **destroy a real message without a trace**. Letting it through
sends one message twice, which is **visible and fixed in seconds**. Costs that unequal must not
get equal treatment.

Two further points:

- **Reproducible is not the same as accurate.** A frozen embedding model gives the same score
  every time, so it is a good *trigger* for a review queue. That does not make it right about
  the distinction that matters.
- **An advisor must not be able to block what it advises on.** If the advisor is down, the work
  goes ahead without its annotation (see [fail direction](04-fail-direction.md)).

## What it requires

- Every automatic block or automatic approval can name the **exact** evidence it acted on.
- Statistical signals are recorded as annotations (for example "suspected duplicate of X") and
  routed to a person or a later check.
- Every evaluation report says where its labels came from:
  - **gold**: labelled by a person against a stated standard;
  - **calibrated**: produced by a model whose agreement with gold labels has been measured;
  - **uncalibrated**: produced by a model whose agreement has not been measured.
  Uncalibrated evidence may inform a decision but may not promote anything (a model, a rule,
  a claim in this framework) on its own.

## When something fails

If the statistical advisor is unavailable, the work proceeds without the annotation. It does not
stop, and it does not fall back to blocking.

## Reference implementation

**EnviStor / Envita**:
- On its **outgoing-message path**, only an exact repeat key or a byte-identical content
  fingerprint may suppress a message. A similarity score may only mark a message as a suspected
  duplicate for later review. A language model is kept off this path altogether: it adds delay
  and a second way to fail, and its label is not reproducible.
- In its **evaluation method**, reports must declare their label provenance (gold, calibrated,
  uncalibrated). A model used as a grader counts as calibrated only after its grades have been
  compared with human grades on the same items.

**Maturity, stated honestly**: the duplicate check on the message path currently runs in
observe-only mode (it records what it would have done) while evidence is collected.

## Status

- **Support**: argument first. The reasoning about unequal error costs holds regardless of how
  many systems apply it.
- **Independence: B0.** No other agent in the deployment has this rule yet.
- **Portability: P0.**
- **Status line**: *the argument holds; implemented in one system so far; looking for a second
  implementation.*

## What a domain pack decides

- Which checks in that field count as exact (a checksum, a registry lookup, a signed document)
  and which are statistical (a classifier, an extraction model, a similarity search).
- Where statistical flags are sent for review, and who reviews them.

Related: [accountable human gate](01-accountable-human-gate.md), [fail direction](04-fail-direction.md).
The manifesto's own figures are an example of this rule applied to ourselves: numbers that were
not measured under a published evaluation are labelled as self-reports.
