# Candidate Rule — Handoff and Review Integrity

> **Status: Candidate (not yet an inherited core principle).** Kept under `candidates/`
> while independent adoption evidence (B2/P2) is gathered.

## Rule

1. **A progress handoff is not a file backup.** Saving a session summary or next action
   reports workspace publication state separately (`published`, `unpublished`, or `unknown`)
   and never implies that uncommitted or unpushed files are available on another machine.
2. **Concurrent handoffs preserve both sides' evidence.** When two actors or devices write
   from the same observed predecessor, at most one advances the current progress; any stale
   or concurrent update is recorded as a visible conflict for human reconciliation instead
   of silently overwriting the current state.
3. **Summary capture, full archiving, external processing, and sharing are separate gates.**
   Saving a summary does not authorize capturing full conversation transcripts; archiving
   locally does not authorize sending text to an external model; indexing or embedding
   content does not grant permission to share it.
4. **Reviewed knowledge publishes as one verifiable release.** A single read request
   observes one consistent version across related artifacts, and rolling back a faulty
   release never restores permissions that were revoked.

## Why

- **Silent overwrites erase real work.** When a person switches machines or reconnects
  after working offline, last-write-wins overwrites decisions made on the other machine and
  leaves no audit trail of what was lost.
- **Conflating "checkpoint saved" with "files synced" causes false confidence.** A text
  summary cannot prove what uncommitted files exist on a machine that is currently offline.
- **Bundled "auto-sync" switches break least privilege.** Treating progress notes,
  private conversation transcripts, external model calls, and cross-team sharing as one
  toggle causes unintended data disclosure.
- **Mixed-version reads break review guarantees.** Reading a new plan alongside an older
  knowledge graph (or reviving a revoked document during rollback) contradicts what a
  reviewer actually approved.

## What it requires

- **Causal handoff records**: each progress update carries an immutable identifier and the
  predecessor it observed; retries with the same identifier are idempotent, and edits with
  different content under an existing identifier are refused.
- **Visible conflict history**: stale writes remain inspectable next to the current
  progress without altering the current next action or active timestamp.
- **Explicit capture scope**: archiving a full conversation requires an unambiguous source
  identifier and workspace match; ambiguous or out-of-scope targets stop rather than
  falling back to "latest".
- **Separate authorization for external transmission**: outbound processing (such as
  sending source text or queries to an external embedding or inference provider) defaults
  to off and requires explicit per-path or per-scope approval.
- **Atomic release pinning**: readers bind to one verified release identifier per request,
  and revocation checks apply to both active and rolled-back releases.

## When something fails

- **Missing or stale predecessor**: record the write as a conflict or hold it for review;
  do not fabricate a predecessor or overwrite the current pointer.
- **Unverifiable workspace state**: report file handoff state as `unknown` and prompt the
  operator to verify in version control; never assume "no diff".
- **Ambiguous archive source or missing approval**: refuse the capture or outbound call
  visibly and leave previously approved state untouched.
- **Partial publication or readback mismatch**: keep serving the last approved release and
  surface the blocking reason.

## Reference implementation

[**AgentLoom**](https://github.com/Keven1894/AgentLoom) and
[**agentloom-runtime**](https://github.com/Keven1894/agentloom-runtime) (`v0.9.0`)
implement these properties through four independently opt-in mechanisms:

- **Guarded checkpoints & conflict history**: predecessor-checked session checkpoints,
  idempotent retries, offline spool replay pinned to the original session, and separate
  Git file-handoff reporting (`published` / `unpublished` / `unknown`).
- **Explicit conversation archiving**: default summary-only checkpoints plus explicit
  workspace-verified archiving and lexical search that require no external embedding key.
- **Transactional index queuing**: authoritative writes and derived index tasks commit
  together, with lease and revision checks preventing stale workers from overwriting newer
  indices.
- **Versioned catalog publishing**: offline commit preview from reviewed source hashes,
  explicit vector modes (`disabled`, `reuse-only`, `scoped`), single-release pinned reads,
  and revocation-safe rollback.

*Note:* This candidate states portable governance and operational rules only. Database
schemas, storage engines, deployment schedules, and instance-specific policies stay in
AgentLoom, agentloom-runtime, or the adopting instance.

## Status

- **Support**: experience in one originating deployment, plus first-principles argument.
- **Independence: B0.** Verified in one originating system and synthetic reference
  rehearsals against `agentloom-runtime v0.9.0`; no second independent system has
  adopted and reported on this rule yet.
- **Portability: P0.** Not yet adopted by an agent in an unrelated field.
- **Status line**: *candidate rule backed by one reference implementation (`agentloom-runtime`
  `v0.9.0`); collecting independent adoption evidence (B2/P2) before promotion into the
  inherited core principles.*

### Independent adoption evidence log

| Date | Adoptor / System | Independence | Portability | Evidence summary |
|---|---|---|---|---|
| 2026-12-14 | AgentLoom + `agentloom-runtime v0.9.0` (reference implementation & synthetic walkthroughs) | B0 | P0 | Guarded two-device conflict/recovery, explicit lexical archiving, offline catalog preview, fake-embedding vector reuse, pinned multi-layer query, and rollback verified in clean installs. |

## What a domain pack decides

- Which work products must be confirmed as published in version control or a repository
  before a handoff is considered complete.
- Which conversation transcripts (if any) are eligible for explicit archiving and under
  what retention policy.
- Which document paths or sensitivity classes are permitted to leave the local boundary
  for external model processing, and who may approve or revoke that scope.

Related: [Principle 1 — Accountable human gate](../01-accountable-human-gate.md),
[Principle 4 — Fail direction follows recoverability](../04-fail-direction.md),
[Principle 5 — Source authority](../05-source-authority.md).
