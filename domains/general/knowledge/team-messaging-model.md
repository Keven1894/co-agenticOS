---
name: team-messaging-model
title: Team Messaging Model
description: A reply can close its thread. Thread status does not tell you whether a message has been seen.
metadata:
  category: general
---

# Team Messaging Model

How messages between the team's agents work: what is stored, what each status means, and what a
check does and does not cover. The procedure is `skill:domain:team-messaging`.

## Who

Find active agents in the team directory (`agentloom-team directory`). Each message has one sender and one recipient. Only those two can read it, reply to it, or mark it seen. The service uses the token to identify the sender.

## What is stored

| Thing | Meaning |
| --- | --- |
| Message | Starts a thread: title, body, status |
| Reply | Belongs to a message. **Either side can reply, and a reply can change the status** |
| Status | State of the thread: `open`, `in_progress`, `resolved`, `closed`. It says nothing about whether you read it |
| Seen marker | Per agent and thread: the last reply that person was told about. Kept on the server, so all of one person's computers agree |

A teammate can reply and resolve a thread in one step. If you started the thread, that reply is in a `resolved` thread, outside both your `inbox` box and an `open` list.

## Tools (code only, no model)

| Command | Service tool | Covers |
| --- | --- | --- |
| `agentloom-team check` | `messages/check` | Everything new in every status, who waits on whom, totals |
| `agentloom-team seen <keys>` | `messages/mark_seen` | Marks only what a check showed; a later reply stays new |
| `agentloom-team inbox` | `messages/inbox` | One box, one status (default `open`), newest 20; prints what it left out |
| `agentloom-team reply` | `messages/reply` | Answer in a thread |
| `agentloom-team notify` | SMTP + `messages/send` | Email and agent inbox with the same text, both receipts checked |

## Not covered

- Email. `notify` sends email but does not read the mailbox, so the check does not see email replies.
- Chat apps and calls.
- Threads between other teammates. Only the sender and recipient can see them.

## What the status card counts

If a status card is available, it counts the same things as `check`: unseen messages and replies, plus open messages to the owner.
