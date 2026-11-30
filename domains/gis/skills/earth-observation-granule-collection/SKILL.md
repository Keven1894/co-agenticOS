---
name: earth-observation-granule-collection
description: Pull one small granule of a satellite product from a public earth-observation archive over an area of interest, after verifying access, and write a receipt with checksums. Use for a first pull, a smoke test of a new product, or a demonstration; not for multi-year harvests.
metadata:
  pack: gis
  status: seed
  generality: domain
  independence: B0
  portability: P0
---

# Earth-Observation Granule Collection (smoke size)

## Purpose

Before an analysis depends on a satellite product, prove that the team can reach it: the access
token works, the archive can be searched over the area of interest, one file arrives intact, and
there is a record of exactly what was fetched. This is discovery plus **one** granule, not an
ingest.

## When to use, and when not

- Use when: pulling one granule of a product (for example SWOT, PACE or NISAR from NASA Earthdata)
  over an area; checking that a new product or credential works; refreshing a demonstration.
- Do **not** use for: year-scale pulls, landing data in long-term storage, radar processing, or
  debugging a token by printing it.

## Inputs and their checks

| Input | Check before use | If the check fails |
|---|---|---|
| Access token (from the environment, by name) | Present; if it is a JWT, decode its expiry locally | Missing or expired → stop. Never print it. Never call a token-renewal endpoint from the agent |
| Product and area of interest (`<bbox>` in lon,lat order) and time window | Product name valid for the archive; bbox order as the archive expects | Stop and ask |
| Download size limit (`<max-mb>`) | Set | Use a conservative default (for example 200 MB) |

## Procedure

1. **Probe access.** Find one download URL for the product and request the first 1 KB with the
   token. If the archive returns a login page instead of bytes, the operator must authorize the
   application in the provider's login service; no agent step fixes that. Stop.
2. **Discover one granule** over the area and time window through the archive's search API
   (for NASA: CMR for most products, the ASF search API for NISAR). Save the discovery record
   (id, name, time, URL) as JSON. It is part of the receipt.
3. **Announce the size.** If the smallest matching granule exceeds the limit, state its size and
   wait for the operator to raise the limit explicitly.
4. **Download** with the token and resumable range requests (`Range: bytes=<existing>-`; HTTP 416
   means the local copy is already complete). Record the byte count and sha256.
5. **Write the receipt** (`collect_receipt.json`): source, query (product, bbox, time window,
   granule id), and artifacts (discovery JSON, granule file) with media types, sizes and checksums.

Raw granules stay in a local, untracked folder; only the discovery record and the receipt are
committed.

## Outputs

- `collect_receipt.json` and the discovery JSON (committed).
- The granule file (local, untracked).

## Gates and evidence

- **Human gate**: raising the download limit; starting any multi-granule harvest.
- **Exact checks** (may block): token expiry, byte probe, sha256, HTTP status.
- **On dependency failure**: search unavailable → report and stop (nothing is downloaded on a
  guess); token invalid → stop before any data request.
- **Sensitive data**: the token. It is read by name from the environment and never written to
  logs, receipts or messages.

## Instance settings

`<token-env-name>`, default `<bbox>` and time window, `<max-mb>`, local download folder, and
where receipts are filed.

## Status and provenance

- **Status line**: *used in production in one deployment; looking for a second.*
- **Harvested from**: the data-collection skills of EnviStor / Envita, part of a family of
  "directed collection" skills that share one receipt format.
