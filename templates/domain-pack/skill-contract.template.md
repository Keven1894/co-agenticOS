---
name: <skill-name>
description: <One or two sentences: what the skill does and when to use it. This is what an agent reads to decide whether to load the skill.>
metadata:
  pack: <field>
  status: <seed | in use | established>
  generality: <domain | mixed>
  independence: B<n>
  portability: P<n>
---

# <Skill title>

## Purpose

<What the skill produces, and why a team needs it.>

## When to use, and when not

- Use when: <…>
- Do **not** use for: <neighbouring tasks this skill must not be stretched to cover>

## Inputs and their checks

| Input | Check before use | If the check fails |
|---|---|---|
| <…> | <…> | <stop / ask / record and continue> |

## Procedure

1. <…>
2. <…>

## Outputs

<Files, records or messages produced. Name the receipt or log that proves what was done.>

## Gates and evidence

- **Human gate**: <which step waits for a named person, if any>
- **Exact checks** (may block): <…>
- **Statistical checks** (may only flag): <…>
- **On dependency failure**: <advisor fails open / authority fails closed: …>
- **Sensitive data**: <how it is handled>

## Instance settings

<The values each deployment supplies: endpoints, credentials (by name, never by value), default
areas, thresholds. Written as placeholders.>

## Status and provenance

- **Status line**: <e.g. "used in production in one deployment; looking for a second">
- **Harvested from**: <the reference agent, described without private details>
