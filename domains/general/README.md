# General Domain Pack

**Scope**: Work practices every field shares when people and their agents collaborate:
communicating with stakeholders, passing instructions to a person and to the agent that works
with them, answering team messages, and sharing what a person owns.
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
| [skills/notify-person-and-agent](skills/notify-person-and-agent/SKILL.md) | One notice, two texts: the complete hand-off for the agent, then a short email summary for the person |
| [skills/cite-source-between-agents](skills/cite-source-between-agents/SKILL.md) | When one agent tells another what a rule says, send the source; the receiver checks it |
| [skills/stakeholder-update](skills/stakeholder-update/SKILL.md) | A periodic progress update for people outside the team |
| [skills/team-messaging](skills/team-messaging/SKILL.md) | Check messages between the team's agents, report them to the person, and answer once the person approves the text |
| [skills/sharing-labels](skills/sharing-labels/SKILL.md) | Share what a person owns in the team's cloud memory, take it back, and see who can read what |
| [behaviors/complete-message-check](behaviors/complete-message-check.md) | Rule: say "nothing new" only after a check of every thread, in both directions and every status |
| [behaviors/tell-team-when-finished](behaviors/tell-team-when-finished.md) | Rule: when work that concerns a teammate is finished, draft a message to them; publishing it is not a message |
| [behaviors/share-only-on-their-word](behaviors/share-only-on-their-word.md) | Rule: an item stays private until its owner has seen what would be shared, and with whom, and said yes |
| [knowledge/team-messaging-model](knowledge/team-messaging-model.md) | What is stored for a message, what each status means, and what a check does not cover |
| [knowledge/sharing-model](knowledge/sharing-model.md) | The four labels, which content can be shared, and what a label does not protect |

## Inherited principles

Everything in the [core governance principles](../../core/governance/README.md) applies.

## Reference agent

Harvested from **EnviStor / Envita**, whose builder agent coordinates a team of people who each work
with their own agent. A notice in two steps and the cite-the-source rule are in daily use there; the
stakeholder update is a written manual procedure.

Team messaging and sharing labels come from another AgentLoom instance, a small team whose agents share
one cloud memory. They call `agentloom-team`, which is part of
[agentloom-runtime](https://github.com/Keven1894/agentloom-runtime) 0.12.0 and later. A notice in two texts, the hand-off and
the summary, comes from there too and needs 0.14.0.

## Status

- **Independence: B0.**
- **Portability: P0.**
- **Looking for**: any team in another field that uses one of these practices, or found a better one.
