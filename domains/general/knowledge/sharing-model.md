---
name: sharing-model
title: Sharing Model
description: The four labels define who can read an item in cloud memory. They do not control server administrator access, repository access, or copies already read.
metadata:
  category: general
---

# Sharing Model

The same cloud access rules apply to the team's owner and teammates. The procedure is `skill:domain:sharing-labels`.

## Labels

Every item has one owner, the person whose agent wrote it. The owner always reads all their own items.

| Label | Who else reads it |
| --- | --- |
| Private (no label) | Nobody. This is the default |
| `person:<id>` | That person |
| `group:<name>` | The members of the group, while the owner is a member too |
| `company` | Every active person in the team directory |

An item can carry several labels. A label belongs to the item, not to a version: after an edit and a
sync, readers get the new text. A label can have an end date.

## Which content can be shared

| Content | Can it be shared? |
| --- | --- |
| Knowledge, skills, rules, published plans | Yes, with any label, subject to domain limits where they apply |
| Conversations | Never. Write the conclusion as knowledge and share that instead |
| Messages | Only the sender and recipient can read them |
| Private lists, private files, passwords | Never |

Plan documents kept only in a repository are not in cloud memory.

Where the team limits sharing by its owner, the owner's items must belong to an allowed domain. The server refuses items from blocked domains and items without a domain. It also refuses items whose IDs name a blocked subject, even if the domain is allowed.

## Who may change what

- Only the owner changes the labels of an item. The server takes the owner from the token.
- Anyone can make a group. Its maker manages the members. A person sees only the groups they are in.
- Every change and every refusal is recorded; each person sees their own record.
- A change takes effect within a minute.
- If the labels cannot be read, everyone gets only their own items.

## What labels do not cover

- **Server access.** Labels apply to agents and web pages, not to people with direct access to the server or database.
- **Repository files.** A private label does not change repository permissions. Anyone with access there can still read the files.
- **Copies.** You cannot recall what someone has already read or copied.

For something that must not reach the server at all, set `"share": "local"` on the item: `kg sync` skips
it, and removes it from the server if it was there before.

## Reading a search result

Each `kg/search` hit has `instance_id` (whose it is) and `audience` (why this person can read it):
`["private"]` means only its owner can.

## Where to see it

`agentloom-team share list` shows each person what they shared and with whom.
