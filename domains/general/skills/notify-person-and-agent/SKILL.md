---
name: notify-person-and-agent
description: Notify a team member who works with an agent - the complete hand-off goes to their agent's inbox, then a short email summary goes to the person; it is done only when both went out. Use when assigning a task, sending instructions or an announcement to anyone who has an agent.
metadata:
  pack: general
  status: seed
  generality: mixed
  independence: B0
  portability: P0
---

# Notify a Person and Their Agent

## Purpose

A message between agents must be complete, and a complete hand-off is too dense for a person to read. So one
notification has two texts: the full hand-off in the agent's inbox, and a short email the person can read.
The notification is done only when both went out. The receiving side works from the inbox message.

One exception: a team whose computers have no mail account sets `AGENTLOOM_TEAM_EMAIL=off`. It uses messages only. Then write,
show and send the hand-off alone, without `--summary`; the receiving agent tells its person.

## When to use, and when not

- Use when: assigning work, sending instructions, announcements or feedback to anyone linked to an
  agent, regardless of their role. Answers in an existing thread follow the same rule, with `reply`.
- Do **not** use for: people outside the team (that is a stakeholder message and needs its own
  approval; see the pack's [governance](../../governance.md)).

## The two texts

| | `--context`: the hand-off | `--summary`: the email |
| --- | --- | --- |
| Reader | The teammate's agent | The teammate |
| Goal | Complete: the agent can go on without asking | Understood in one reading |
| Content | Background, what was done and checked, decisions and why, files, links and versions, open points, what is asked and by when | What it is about, what matters, what they are asked to do and by when |
| Form | Headings, lists, exact names and paths | A few plain sentences, at most 2,000 characters; no ids, paths or commands unless the person needs them |

Do not make the summary by cutting the hand-off. Write it for a person who has not followed the work.

## Procedure

1. **Write both texts.** Use the language the team agreed for written instructions. If a text states what a
   rule or document says, give the source, following
   [cite-source-between-agents](../cite-source-between-agents/SKILL.md).
2. **Show both to the person you work for** and wait for their approval. `--dry-run` prints both, the
   recipient and the address, and sends nothing.
3. **Send**, one recipient at a time:
   `agentloom-team notify --to <name> --title "..." --context-file <file> --summary-file <file>`.
   The command writes the inbox message first. Only when it has the message id does it send the email, which
   ends with that id and asks the person to answer through their agent.
4. **Verify.** Done means exit code 0 and a message id: the message is written and, unless the team uses messages only, the
   mail server took the email. It does not mean that the person has read it.
5. **If it stops half way**, do what it prints:
   - The message was not written: no email went out. Run the same command again.
   - The email did not go out (exit code 2): a note `[email not sent]` is under the message. Run
     `agentloom-team resend` on the same computer; it sends every email still waiting there. Do not write the message again. If the connection broke at the last moment, the person may
     get the email twice.

## Common mistakes

- Sending an email by other means, or calling the tool `messages/send` directly. Either leaves one half missing.
- Pasting the hand-off into the email, or a one-line summary into the inbox.
- Treating "no error" as success when the message id is missing.
- Writing a credential into the skill, a script or the message. Credentials are read from the
  environment by name.

## Gates and evidence

- **Human gate**: the person approves both texts before they go out. Note the approval in your record of the work; the
  command does not store it.
- **Exact check** (may block): exit code 0 and the message id.

## Instance settings

The person-facing channel, the agent message store and its authentication, the directory that links
each person to their agent, and the team's language for written instructions.

`agentloom-team` is part of agentloom-runtime; two texts need 0.14.0 or later.

## Status and provenance

- **Status line**: *a notice in two steps is in daily use in one deployment; the two texts are new (December 2026), from a
  second, small team, and not proven in daily use yet.*
- **Harvested from**: EnviStor / Envita. The most common failure mode there is a missing agent
  credential, which makes the inbox message fail without an obvious error; the message therefore goes first.
- **Generality**: mixed. The two-step pattern is general; the channels and message store belong to
  each instance.
