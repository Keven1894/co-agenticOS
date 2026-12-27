# General Domain Pack

**Scope**: Work practices every field shares when people and their agents collaborate:
communicating with stakeholders, and passing instructions to a person and to the agent that works
with them.
**For**: any team whose members each work with an agent.
**Status**: seed · independence B0 · portability P0

---

## Why a "general" pack

Some practices are not principles (they are procedures, with steps) and do not belong to one field.
A tax team and a GIS lab both need to tell a colleague *and* that colleague's agent about a new task.
Such practices live here, so field packs do not each reinvent them.

What does **not** belong here: skills for building and operating agents themselves (engineering,
evaluation, model selection, software-engineering practice). Those live in the
[AgentLoom](https://github.com/Keven1894/AgentLoom) general skill set.

## Contents

| File | What it is |
|---|---|
| [governance.md](governance.md) | Gates and supervision defaults for communication |
| [skills/notify-person-and-agent](skills/notify-person-and-agent/SKILL.md) | Two-step notice: the person first, then their agent; both verified |
| [skills/cite-source-between-agents](skills/cite-source-between-agents/SKILL.md) | When one agent tells another what a rule says, send the source; the receiver checks it |
| [skills/stakeholder-update](skills/stakeholder-update/SKILL.md) | A periodic progress update for people outside the team |

## Inherited principles

Everything in the [core governance principles](../../core/governance/README.md) applies.

## Reference agent

Harvested from **EnviStor / Envita**, whose builder agent coordinates a team of people who each work
with their own agent. The two-step notice and the cite-the-source rule are in daily use there; the
stakeholder update is a written manual procedure.

## Status

- **Independence: B0.**
- **Portability: P0.**
- **Looking for**: any team in another field that uses one of these practices, or found a better one.
| [skills/team-messaging](skills/team-messaging/SKILL.md) | Use this skill at the start of a session, when the person asks about team messages or replies, or when they ask you to reply or follow up. |
| [behaviors/complete-message-check](behaviors/complete-message-check.md) | An open-only list can hide replies and make it look as if a teammate is still waiting. |
| [knowledge/team-messaging-model](knowledge/team-messaging-model.md) | A reply can close its thread. |
| [skills/sharing-labels](skills/sharing-labels/SKILL.md) | Share knowledge and plans the person owns in the team's cloud memory, revoke access, and check who can read what. |
| [behaviors/share-only-on-their-word](behaviors/share-only-on-their-word.md) | Everyone must be able to tell whether an item is private, shared with a person or group, or company-wide. |
| [knowledge/sharing-model](knowledge/sharing-model.md) | The four labels define who can read an item in cloud memory. |
