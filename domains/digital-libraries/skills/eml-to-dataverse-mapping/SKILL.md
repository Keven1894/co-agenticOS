---
name: eml-to-dataverse-mapping
description: Field-mapping contract for converting Ecological Metadata Language (EML) records into a Dataverse citation metadata block, including the structural variants of EML and the controlled-vocabulary rules. Use when preparing ecological or environmental datasets for a Dataverse repository. A contract, not a script.
metadata:
  pack: digital-libraries
  status: seed
  generality: domain
  independence: B0
  portability: P0
---

# EML to Dataverse Mapping (contract)

## Purpose

Ecological and environmental datasets often arrive with EML metadata; Dataverse expects its own
citation block in JSON. This contract fixes the mapping so any implementation converts the same way.

**Status note**: the script that implemented this mapping in the reference deployment was retired
in 2026 when its pipeline was replaced. The mapping below is kept as a contract for new
implementations; it is not a ready-to-run tool.

## Inputs and their checks

| Input | Check | If it fails |
|---|---|---|
| EML file | Parses; root is `eml:eml` with either a `<dataset>` or a `<citation>` child (both occur) | Report and skip the dataset |
| Dataset ↔ EML link | Taken from an explicit mapping file, not inferred from file names | Stop: file-name matching mislinks datasets |

## Mapping

| EML element | Dataverse field | Rule |
|---|---|---|
| `title` | `title` | Required |
| `creator` (each) | `author` (compound, multiple) | Keep order; keep affiliations and identifiers (for example ORCID) |
| `abstract` | `dsDescription` | Required |
| `keywordSet/keyword` | `keyword` (multiple) | Keep the thesaurus name when given |
| `contact` | `datasetContact` | Name and email |
| `geographicCoverage` | `geographicCoverage` (and the geospatial block's bounding box, if enabled) | Keep the description and the bounding box |
| `temporalCoverage` | `timePeriodCovered` | Date ranges as ISO 8601 |
| `intellectualRights` | Licence or terms of use | **Never** map to subject. If the rights text does not name a recognised licence, carry it as custom terms and flag for the [rights review](../publication-rights-review/SKILL.md); never default to CC0 |
| keywords → `subject` | `subject` (controlled vocabulary) | Choose from Dataverse's subject list by explicit keyword rules; an unmapped dataset gets a reviewer flag, not a silent default |
| `language` | `language` | Map to the repository's ISO 639 codes; omit rather than guess |

Respect Dataverse's field properties: `multiple` (array versus single value), `typeClass`
(primitive, compound, controlled vocabulary) and required fields.

## Procedure

1. Resolve each dataset's EML through the mapping file.
2. Convert per the table; record every warning (missing required field, unmapped subject, rights
   text not matching a licence).
3. Validate each result against the repository API's metadata validation before any upload.
4. Never edit the generated JSON by hand; fix the source or the mapping and regenerate.
5. Keep the original EML alongside the generated metadata.

## Gates and evidence

- **Exact checks** (may block): parse success, required fields present, vocabulary membership,
  API validation result.
- **Human gate**: publication itself (see the pack's [governance](../../governance.md)); rights text
  that does not match a recognised licence.

## Status and provenance

- **Status line**: *a mapping used for one batch of 68 datasets in one deployment; the implementation
  was retired; looking for a new implementation and a second user.*
- **Harvested from**: EnviStor / Envita. The original implementation mapped `intellectualRights` to
  `subject`; this contract corrects that to licence or terms.
