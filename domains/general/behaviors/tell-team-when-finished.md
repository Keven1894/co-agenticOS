---
name: tell-team-when-finished
title: Tell the Team When Work Is Finished
description: A teammate may miss finished work if it is only published or logged. When a batch that concerns a teammate is finished, draft a message in the same session. Send it once the owner approves the text.
metadata:
  category: communication
  priority: medium
  related:
  - skill:domain:team-messaging
  - skill:domain:notify-person-and-agent
---

# Tell the Team When Work Is Finished

## Rule statement

Publishing work is not a message. When a batch of work that concerns a teammate is finished, draft a message to them in the same session. Send it once the owner approves the text.

- Say what changed and where to find it, what was tested and with what result, what was not tested, and what you need from them (or "nothing needed").
- Send one message per batch, not per change.
- Reply in the existing thread. For a new subject, notify the teammate and their agent using `notify-person-and-agent`.
- If the owner decides not to send, do not ask again about that batch.

## When this applies

- Work a teammate asked for, is waiting on, or needs to review
- Tools, skills or documents the team could reuse, even if nobody asked for them
- Not private work, or small fixes nobody depends on

## Failure mode

If finished work is only published or logged, a teammate may find it too late to catch a problem they could have spotted early.

## Related

- `skill:domain:team-messaging`, `skill:domain:notify-person-and-agent`
