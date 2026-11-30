# Scientific Visualization — Governance Placements

Where the [core governance principles](../../core/governance/README.md) apply to figures and
presentations. **Derived from the principles, not yet from practice**: this file will be revised
when the pack's seed skills arrive.

## 1. Where a named person must approve

| Step | Why it is consequential | Who approves |
|---|---|---|
| A figure that states a result leaves the team (paper, poster, public site, press) | It is cited and reused; a correction rarely reaches everyone who saw it | The author responsible for the result |
| Use of a third-party logo, map base layer or image | Licence and brand rules apply | The person responsible for the publication, with the source's terms at hand |

## 2. Default supervision levels

| Task | Default level |
|---|---|
| Restyle a figure without changing its data (fonts, colours, layout) | Human oversight (review after) |
| Produce a figure from data | HITL (the author approves before it is used) |
| Decide what a figure should show and what it claims | AI assistance (the author decides) |

**Professional judgment** (stays at AI assistance): which comparison makes the point honestly, what
the axes and scales imply, and whether a figure overstates its result.

## 3. Exact and statistical checks

| Check | Kind | May it block? |
|---|---|---|
| The plotted values reproduce from the cited data and script | Exact | Yes |
| Colour palette passes a contrast or colour-vision check | Exact (computed) | Yes, for public outputs |
| Every figure has a provenance record (data version, script, date) | Exact | Yes |
| "This figure is clear" from a model | Statistical | No |

## 4. Sensitive content

| Category | Rule |
|---|---|
| Sensitive locations (protected species, private homes) | Same rules as the [GIS pack](../gis/governance.md): no exact geometry in public figures |
| People in images | Consent or the institution's media rules |
| Unpublished results | Not in public drafts or shared slides before the author releases them |
