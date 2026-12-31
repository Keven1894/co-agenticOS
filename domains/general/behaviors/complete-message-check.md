---
name: complete-message-check
title: Complete Message Check Before Reporting Nothing New
description: An open-only list can hide replies and make it look as if a teammate is still waiting. Report nothing new only after checking every thread in both directions and every status. Mark messages seen only after telling the person.
metadata:
  category: communication
  priority: high
  related:
  - skill:domain:team-messaging
  - skill:domain:notify-person-and-agent
---

# Complete Message Check Before Reporting Nothing New

## Rule statement

Say "no new messages", "no reply" or "they are waiting for you" only from a check that covered every
thread, in both directions, in every status. A filtered list proves only what is in it.

- Use `agentloom-team check` (`messages/check`), not `inbox`.
- If a result names a filter you did not ask for, or says something was not shown, the check is not
  complete. Widen it before you answer.
- Say what the check did not cover (email, chat apps, calls).
- If the owner got an email that the check does not show, do not say the teammate did not write. The check shows only what
  is new: first look for the message id from the email in both directions and every status. If it is not there, say that you
  cannot find the message that belongs to the email, and how far back you looked.
- Mark messages seen only after the owner was told about them.
- Send nothing to a teammate until the owner has agreed to the text: the hand-off and, where the team uses email, the summary.

## When this applies

- Any question about messages or replies, and the "needs your attention" part of a first reply
- The same habit holds for other filtered queries (tasks, plans, merge requests): report the filter

## Failure mode

An empty status filter can default to `open`. In one check, that default hid replies and led the agent to say a teammate was waiting for feedback that had already been sent.

## Related

- `skill:domain:team-messaging`, `skill:domain:notify-person-and-agent`
- `knowledge:domain:team-messaging-model`
