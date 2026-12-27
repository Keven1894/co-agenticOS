---
name: sharing-labels
description: Share knowledge and plans the person owns in the team's cloud memory, revoke access, and check who can read what. Use this when the person asks to share, create a group, make an item private, or review what they or a teammate shared.
metadata:
  pack: general
  status: seed
  generality: mixed
  independence: B0
  portability: P0
---

# Sharing Labels

## Purpose

Items start private in cloud memory. The server checks every request. Find the items, show who would get access, and wait for the owner to say yes before sharing.

What the labels mean and what they do not cover: [sharing-model](../../knowledge/sharing-model.md).
Rule: [share-only-on-their-word](../../behaviors/share-only-on-their-word.md).

## Who does what

| Step | Done by | Model needed |
| --- | --- | --- |
| Find the items the person means | `kg/search`, you | Yes |
| Show titles and readers, write, refuse, keep the log | `agentloom-team share` | No |
| Say yes to a share | The person | No |

## Procedure

1. **Find the items.** `kg/search` returns `node_id` and `audience` for each hit. Use only the person's own items. For a plan document, use its path and `--plan`.
2. **Pick the narrowest audience** that meets the request: `person:<id>`, then `group:<name>`, then `company`. If the right group does not exist, offer to create it: `agentloom-team share group-create "<name>" --with <id>`.
3. **Preview.** `agentloom-team share give <ids> --to <audience>` shows the titles and proposed readers without saving changes. Use `--days N` when the person gives an end date. Read the items for anything those readers should not see.
4. **Show the preview and wait for a yes.** Then run the same command with `--yes`.
5. **Report** what is now shared, with whom, and until when.

Other requests:

- **"Who can see my things?"** `agentloom-team share list` shows your outgoing shares. Items not listed are private in cloud memory.
- **"Take it back."** Use `agentloom-team share take <ids> --from <audience>` for one audience or `agentloom-team share private <ids>` for all. No extra confirmation is needed. Access changes within a minute; you cannot recall copies already read.
- **"Add X to the group."** `agentloom-team share group-members "<name>" --add <id>` previews what the new member would gain access to. Show the preview and wait for a yes before adding `--yes`. Removing a member is immediate.
- **"Never upload this."** Set `"share": "local"` through a graph proposal. The item stays in the repository and is not uploaded. If upload requires the owner's approval to publish, the owner withholds it. Never approve publication on their behalf.
- **Where domain limits apply to the team's owner's items:** Before the first share, use `agentloom-team share domain <ids> --to <domain>` with an allowed domain. Show the preview and wait for a yes before adding `--yes`. The server refuses items from blocked domains.

## Common mistakes

- Sharing with the company because it is quicker than asking who needs it.
- Treating a teammate's request for access as permission. Pass it on; the owner decides.
- Adding private details to an item that is already shared. The label stays on the item, so readers
  get the new text. Check `agentloom-team share list` first, or write a separate item.
- Passing on what someone shared with this person. Only its owner can widen the audience.

## Gates and evidence

- **Human gate:** The person says yes to the exact preview.
- **Server check:** The server refuses items owned by others, unknown items, items in owner-only domains, and unknown readers. `agentloom-team share log` shows changes and refusals.

## Instance settings

The service address and token, the team directory, and any limits on which domains the team's owner may share.
