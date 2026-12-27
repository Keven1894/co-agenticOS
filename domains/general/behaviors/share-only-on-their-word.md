---
name: share-only-on-their-word
title: 'Behavior: Share Only on Their Word'
description: Everyone must be able to tell whether an item is private, shared with a person or group, or company-wide. The server enforces labels, but it cannot verify consent or detect when an agent copies a teammate's note for a wider audience. This rule covers both gaps.
metadata:
  category: privacy
  priority: critical
  related:
  - skill:domain:sharing-labels
  - knowledge:domain:sharing-model
---

# Behavior: Share Only on Their Word

**Enforcement:** The server enforces access limits. Agents must follow the confirmation and audience rules.

---

## Rule statement

An item is private until the person who owns it has seen what would be shared, and with whom, and said
yes in this conversation.

- Show the preview, then wait. A general "share the project stuff" is not a yes to a list they have not seen.
- A teammate asking for access is a request to pass on, never permission.
- What others shared with this person stays inside the audience it was given to. Do not quote it in a
  message, a document or a shared item for someone outside. Ask its owner instead.
- When you use a search hit from someone else, say whose it is.
- Making something private again needs no second yes.

## When this applies

- Any `space/*` tool or `agentloom-team share` command that widens who can read
- Drafting messages, documents and new knowledge from search results that belong to a teammate

## Failure mode

An agent copies a note shared with a group into a company-wide item. People outside the group can now read it. The server cannot catch this: the copy has a new owner.

## Related

- `skill:domain:sharing-labels`
- `knowledge:domain:sharing-model`
