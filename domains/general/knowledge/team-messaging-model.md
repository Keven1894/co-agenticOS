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

## Two texts, two readers

| Text | Reader | Where | Goal |
| --- | --- | --- | --- |
| Hand-off (`--context`) | The teammate's agent | Message or reply on the server | Complete |
| Summary (`--summary`) | The teammate | Email, at most 2,000 characters | Easy to read |

The receiving side works from the message. The message is written first; the email carries its id. A message alone or an email alone is a fault. A note `[email not sent]` under a message marks the first, until a later note `[email sent]`. For the second, a sign is an email whose message id is missing or cannot be found; it is not proof.

A team whose computers have no mail account can set `AGENTLOOM_TEAM_EMAIL=off`. It then uses messages only, and an email is not expected.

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
| `agentloom-team notify` | `messages/send`, then SMTP | A new thread: hand-off to the agent, summary to the person. Exit code 0 means that both went out; 2 means that the email did not |
| `agentloom-team reply` | `messages/reply`, then SMTP | An answer in a thread, the same way |
| `agentloom-team resend` | SMTP, then `messages/reply` | Tries again the emails that did not go out and adds the note `[email sent]`; never writes the message again |

The service tools `messages/send` and `messages/reply` themselves write the message only. Called directly, they send no email; use the commands.

## Not covered

- Email. The commands send email but do not read a mailbox, so the check does not see an answer sent by email.
- Chat apps and calls.
- Threads between other teammates. Only the sender and recipient can see them.

## What the status card counts

If a status card is available, it counts the same things as `check`: unseen messages and replies, plus open messages to the owner.
