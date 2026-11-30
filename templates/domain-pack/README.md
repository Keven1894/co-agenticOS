# Domain Pack Template
### How to build the rules and harnessing for one field

A **domain pack** is what a field adds on top of the co-agenticOS core. The core
([manifesto](../../core/manifesto/00-principles.md) and
[governance principles](../../core/governance/README.md)) holds what is true in every field.
A pack holds what only that field knows: where its people must approve, which of its checks are
exact, which of its data are sensitive, and the skills its agents use.

Copy this folder to `domains/<your-field>/` and fill in the files.

---

## What a pack contains

```
domains/<field>/
├── README.md                 ← from pack-README.template.md: scope, reference agent, status
├── governance.md             ← from governance.template.md: what the core leaves to this field
├── skills/
│   └── <skill-name>/
│       └── SKILL.md          ← from skill-contract.template.md, one folder per skill
└── evaluation/
    └── <rubric-name>.md      ← from evaluation-rubric.template.md
```

| File | What it answers | Core principle it serves |
|---|---|---|
| `README.md` | What the field covers, who uses the pack, which agent it was harvested from, how far it has been confirmed | All |
| `governance.md` | Where people approve; default supervision levels; what counts as professional judgment; which checks are exact; where live state lives; which data are sensitive | [1](../../core/governance/01-accountable-human-gate.md) to [5](../../core/governance/05-source-authority.md) |
| `skills/*/SKILL.md` | One repeatable procedure: when to use it, inputs and their checks, steps, outputs, gates | 1, 2, 4 |
| `evaluation/*.md` | How to tell whether an agent did the field's work well | 2, 3 |

Skills use the open **Agent Skills** layout (a folder with a `SKILL.md` whose front matter has
`name` and `description`), so a skill can be installed into any coding assistant that reads that
layout.

## What goes into a pack, and what does not

Before a skill or rule enters a pack, judge whether it can be abstracted at all (the
**generality screening** used for this framework):

| Verdict | Meaning | Where it goes |
|---|---|---|
| **General** | Works unchanged in an unrelated field (law, tax, HR) | `domains/general/`, or the core if it is a principle |
| **Mixed** | A general mechanism plus field or instance settings | Split: the mechanism to `general/` or the core; the settings to the pack or the instance |
| **Domain** | Its inputs or logic belong to one field | **This pack** |
| **Instance** | Tied to one organization's hosts, accounts or people | Stays in the instance; may appear here only as a generalized example |

**Usage does not change the verdict.** A hydrology data tool stays a hydrology tool even if a
lawyer's agent happens to use it once.

**Strip the coordinates.** A pack publishes the *method*. Host names, accounts, tokens, internal
paths, people's names, site coordinates and thresholds belong to the instance. Put placeholders
where the instance supplies a value (`<bbox>`, `<archive-url>`).

## Checklist before publishing a pack

- [ ] `governance.md` answers every "what a domain pack decides" item of the five core principles.
- [ ] Every skill names its gates, says which of its checks are exact and which are statistical,
      and says what happens when a dependency fails.
- [ ] Every skill and the pack README carry a status line (independence B0 to B3, portability
      P0 to P2; see the [governance index](../../core/governance/README.md#how-to-read-the-status-line)).
- [ ] No host names, credentials, internal paths, or people's names; the release scan passes.
- [ ] Figures that were not measured under a published evaluation are labelled as self-reports.
