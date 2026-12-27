---
name: team-messaging
description: Use this skill at the start of a session, when a batch of work is finished, when the person asks about team messages or replies, or when they ask you to reply or follow up. For a new assignment or announcement, use notify-person-and-agent.
metadata:
  pack: general
  status: seed
  generality: mixed
  independence: B0
  portability: P0
---

# Team Messaging

## Purpose

The person must hear about every message from a teammate once. Send nothing in their name without their approval. The tools provide lists and counts; you summarize and draft.

Facts about boxes, statuses and limits: [team-messaging-model](../../knowledge/team-messaging-model.md).
Rule: [complete-message-check](../../behaviors/complete-message-check.md).

## Who does what

| Step | Done by | Model needed |
| --- | --- | --- |
| Find what is new, count, say who waits on whom | `agentloom-team check` | No |
| Summarize for the person, draft an answer | You | Yes |
| Decide what to send | The person | No |
| Send, verify the receipts, mark seen | `agentloom-team notify`, `reply`, `seen` | No |

## Procedure

1. **Check.** Run `agentloom-team check`. It covers every thread in both directions and every status. Never use `inbox` as the basis for the report; by default it lists one box and one status.
2. **Look for later replies.** Before saying someone is waiting, use `inbox --box all --status all` to look for later messages on the same subject in either direction. The answer may be in another thread.
3. **Report** for each teammate: what is new, what it means, who is waiting on whom, for what, and since when. Say what you did not check; this does not read email. Attribute unverified claims to the teammate.
4. **Mark seen** only after the person was told. Use the exact `seen` command printed by `check`. Do not mark messages seen if you checked only for yourself.
5. **Draft** a reply if needed and show it to the person. Send only after they approve the text.
6. **Send.** For an existing thread, use `reply <message_id> --body "..."`. For a new subject, use [notify-person-and-agent](../notify-person-and-agent/SKILL.md).
7. **Close with care.** Use `--status resolved` only when neither side has work left. Put anything the teammate must act on in an open thread.

## When a batch of work is finished

Before you stop, check whether the work concerns a teammate (rule: [tell-team-when-finished](../../behaviors/tell-team-when-finished.md)). If it does, draft the message, show it to the person, and send it after they approve.

## Common mistakes

- Saying there are no messages based on a filtered list. A reply can close its thread and disappear from an open-only list.
- Reporting an old message as unanswered when the answer is in a newer thread.
- Marking messages seen before telling the person.
- Putting a credential in a message.

## Gates and evidence

- **Approval:** The person approves each outgoing text.
- **Evidence (may block):** `check` exits 0 and prints the number of threads checked. A send returns success and an identifier.

## Instance settings

Set the message service address and token, the team directory, and the language for messages.
