---
name: publication-rights-review
description: Review datasets and public pages, before or after publication, against authorship rules, licence validity, upstream providers' terms, owner approvals and sensitivity constraints; grade the findings and write a decision package for the data owner. Use before minting a DOI that includes third-party or sensitive data, and for periodic audits. Not legal advice; changes nothing on its own.
metadata:
  pack: digital-libraries
  status: seed
  generality: mixed
  independence: B0
  portability: P0
---

# Publication Rights Review

## Purpose

Close the gap between *scholarly citation* and *legal or contractual compliance*. A dataset can cite
every source correctly and still breach a provider's terms, grant a licence its depositor does not
hold, or expose a sensitive location.

> **Not legal advice.** The output is an operational review against providers' stated terms and the
> institution's policy. Findings graded **High** go to the institution's counsel and library.

## When to use, and when not

- Use when: before minting a DOI whose sources include vendor APIs, partner data, third-party
  layers or sensitive coordinates; on a schedule for already-published datasets and public pages;
  when someone asks "can we legally redistribute this?".
- Do **not** use to: change any public record. The review only proposes.

## Procedure

1. **Gather live evidence.** Read each published record from the repository API (version state,
   licence or terms, authors and contributors, description, data sources, files). Check every
   other public surface that serves the same data: file servers, download APIs, web maps, project
   web pages.
2. **Trace how each source was obtained**, not just who owns it:
   - *Vendor or agency API*: read the live terms of service. **Owning the sensor does not lift API
     contract terms.**
   - *Local device capture*: check whether local access is outside the remote API's terms.
   - *Partner, agency or legacy archive*: check the source metadata's rights and creator fields,
     agreements, and written release approvals.
   - *Public-sector works*: in the United States, works of federal employees are generally public
     domain (17 U.S.C. §105); state records follow state law; commercial data follow their licence.
   Record each URL and the **date read**.
3. **Audit five groups of rules:**
   1. *Authorship*: creators listed as authors; the pipeline operator not listed as sole author.
   2. *Licence*: the depositor holds the right to grant it; sources with unknown terms are **never
      defaulted to CC0**; the licence sits in the field the repository actually exposes.
   3. *Upstream terms*: required attribution sentences copied verbatim; no-redistribution raw files
      kept out of every public store and download API.
   4. *Approvals and sensitivity*: release approvals filed; private locations and protected species
      or sites flagged and decided.
   5. *Public claims*: every governance or security promise on a public page can be shown true;
      "verified on" dates are current.
4. **Grade each finding:**
   - **High**: active breach or unapproved release of restricted data; third-party layers under
     CC0; unapproved sensitive locations.
   - **Medium**: missing attribution or disclaimer text; empty licence field; missing documented
     owner confirmation; stale verification dates.
   - **Low**: cosmetic errors.
5. **Write the decision package**: a review document with evidence, a findings table and explicit
   **decisions for the data owner**, plus one rights record per dataset with its open items.
6. **Only after the data owner decides**, carry out remediation (new dataset version, file
   withdrawal, access gating) through the normal publication gate.

## Gates and evidence

- **Human gate**: every remediation; every High finding goes to counsel.
- **Exact checks**: field presence, licence identifiers, files present in public stores.
- **Judgment** (stays with people): whether terms permit redistribution; authorship disputes.
- **Sensitive data**: no secrets from the environment are ever written into reports or rights records.

## Generality

This skill is **mixed**. Its core (trace sources, audit the five groups, grade, propose, wait for the
owner) applies to any field that publishes third-party material, and may move to the
[general pack](../../../general/README.md) once a second field uses it. The repository-specific
parts (Dataverse fields, licence placement, DOI versioning) stay here.

## Instance settings

Repository API (by environment-variable name), the list of public surfaces, the institution's policy
and its counsel contact, the register of upstream terms.

## Status and provenance

- **Status line**: *used in production in one deployment; looking for a second.*
- **Harvested from**: the publication pipeline of EnviStor / Envita.
