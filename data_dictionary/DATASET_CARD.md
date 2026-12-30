---
license:
  - mit
  - cc-by-4.0
pretty_name: Afterdose COVID-19 Vaccine Safety Open Research Warehouse (vsafe-vaers-mzcr)
tags:
  - pharmacovigilance
  - covid-19
  - vaccine-safety
  - public-health
  - parquet
  - duckdb
---

# Afterdose COVID-19 Vaccine Safety Open Research Warehouse (vsafe-vaers-mzcr)

[afterdose/vsafe-vaers-mzcr](https://huggingface.co/datasets/afterdose/vsafe-vaers-mzcr) · [Data dictionary](DATA_DICTIONARY.md) · [Redactions](REDACTIONS.md)

**Generated:** `2026-12-30T15:39:06Z`
**Table size:** `2.55 GiB` across `30` validated ZSTD/SNAPPY Parquet tables (`2.84 GiB` including the `7,096,111`-row, `13`-shard `vsafe_free_text_scored_redacted/` directory).

## Provenance, Licensing & Attribution

This warehouse combines U.S. federal public-domain pharmacovigilance releases with the Czech Republic's official open-data population vaccination and mortality registry:

| Source | Tables | License / Legal Status | Attribution & Notes |
|---|---|---|---|
| **CDC v-safe FOIA** | `vsafe_registrants`, `vsafe_race_ethnicity`, `vsafe_vaccinations`, `vsafe_health_checkins*`, `vsafe_pregnancy_registry`, `vsafe_call_center_*`, `vsafe_meddra_*`, `vsafe_free_text_scored_redacted/` | Agency-created structured fields & metadata: **U.S. Public Domain** (`17 U.S.C. § 105`); participant-submitted free-text narratives: third-party factual adverse-event reports released via federal FOIA (see note below) | CDC FOIA releases via ICAN litigation (`22-0128`, `23-00925`, `23-00926`, MedDRA `2021-09` / `2023-04` / `2024-11`). Targeted manual PII redaction on 44 of 7,096,111 free-text rows (`0.0006%`) per [REDACTIONS.md](REDACTIONS.md). |
| **CDC / FDA VAERS COVID-19** | `vaers_covid_data`, `vaers_covid_vax`, `vaers_covid_symptoms` | Agency-created structured fields & metadata: **U.S. Public Domain** (`17 U.S.C. § 105`); reporter-submitted `SYMPTOM_TEXT` narratives: third-party factual adverse-event reports released via public CDC/FDA VAERS portals (see note below) | Domestic annual VAERS ZIPs (2020–2026; VAX_TYPE IN ('COVID19', 'COVID19-2'); 1,061,454 submission rows across 1,038,298 unique VAERS_IDs; published 2026-12-04, processed as of 2026-11-27, includes bivalent COVID19-2). Passive surveillance; reports alone do not establish causality. |
| **CDC FOIA US Federal Lot Shipments** | `us_foia_lot_shipments`, `us_foia_zip3_lot_shipments`, `us_foia_dated_zip3_lot_shipments` | U.S. Federal Government Work — **Public Domain** (`17 U.S.C. § 105`) | CDC FOIA releases `Pfizer 22-01962` (`410.3M` doses) & `Moderna 23-00086` (`305.2M` doses; `715.5M` total across `474` canonical lots). |
| **Czech MZCR / ÚZIS National Population Registry** | `czech_mzcr_population_2024_01` (`12,597,668` rows) | **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** (Creative Commons Attribution 4.0 International; Czech Act No. 106/1999 Coll. open data) | Source: *Očkování, pozitivity, hospitalizace pro COVID-19, úmrtí, long covid a komorbidity u osob v ČR* (`Otevrena-data-NR-26-30-COVID-19-prehled-populace-2024-01.csv`), NZIP dataset `2135-covid-19-prehled-populace`. **Required attribution:** *Šanca O., Jarkovský J., Klimeš D. et al., Institute of Health Information and Statistics of the Czech Republic (ÚZIS ČR) & Ministry of Health of the Czech Republic (MZ ČR), NZIP (`https://www.nzip.cz/data/2135-covid-19-prehled-populace`)*. Afterdose renamed columns in English and converted the CSV to Parquet. |
| **Afterdose Derived Tables & Docs** | `vsafe_nlp_symptom_lookup`, `vsafe_aesi_*`, `vsafe_survivorship_cohorts`, `vaers_lot_*`, `bridge_*` | **MIT License** | Everything produced by Afterdose (code, reports, derived tables, docs) is MIT-licensed; upstream source datasets retain their original licenses above. |

### Participant-Authored Prose & Disclosure Boundary
- While U.S. federal agency records are public domain under `17 U.S.C. § 105`, short participant-authored adverse-event narratives in CDC v-safe FOIA releases and VAERS `SYMPTOM_TEXT` are submitted by private individuals. They are redistributed here strictly as factual public-health records already published under federal FOIA / FDA portals for reproducible scientific research and public-interest pharmacovigilance auditing, with targeted 44-row PII redaction documented in [REDACTIONS.md](REDACTIONS.md).
- We omit the precomputed Bridge A crosswalk (`bridge_a_linked_registrants.parquet`) so the warehouse does not distribute ready-made cross-system person links. Heuristic matching remains reproducible from published CDC FOIA and VAERS variables.

### MedDRA® Non-Redistribution Notice
- **Zero** proprietary MedDRA® master dictionary tables, numeric codes, SOC/HLGT/HLT hierarchies, SMQs, or MSSO distribution files are redistributed in this warehouse.
- `vsafe_meddra_*` and `vaers_covid_symptoms` contain only the verbatim public symptom strings (`PT_NAME`, `LLT_NAME`, `SYMPTOM1..5`) already published by CDC/FDA in public FOIA and VAERS releases. `vsafe_nlp_symptom_lookup` maps narratives to Afterdose's own open 174-term vocabulary. MedDRA® is a registered trademark of ICH.

## Explicit Data Coverage Dates
| Source Layer | Coverage Cutoff / Snapshot Date | Inclusion Scope |
|---|---|---|
| **Downloadable FOIA v-safe structured check-ins (`22-0128`)** | **August 1, 2022** (`2022-08-01`) | Standard (`144,856,043`) + under-3 (`116,294`) structured check-ins in this bundle |
| **Separate national CDC `dqgu-gg5d` validation** | **June 30, 2023** (`2023-06-30`) | Quarantined national-only aggregate validation reported in Report 01 (raw rows excluded from bundle & subnational bridges) |
| **Domestic VAERS (`2020–2026`, 'COVID19', 'COVID19-2')** | Published **December 4, 2026** (`2026-12-04`; reports processed through **November 27, 2026**) | `1,061,454` submission rows across `1,038,298` distinct `VAERS_ID`s (co-administered non-COVID vaccine rows excluded from VAX/lots) |

## Methods and coverage
1. **Multi-Table v-safe FOIA Warehouse (Structured Core Ending `2022-08-01`):** Structured check-ins from ICAN FOIA `22-0128` (`144.86M` ages 3+ and `116,294` under-3, both ending **August 1, 2022**, prior to CDC's **June 30, 2023** end-of-program archive), `7,096,111` (`7.10M`) redacted scored free-text narratives across 13 Parquet shards (`2020-12-14` to `2022-12-31`), all 3 CDC MedDRA releases (`30.99M` rows with `ACTIVE` flag preserved), `3.21M` lossless `cp1252`-parsed Call Center records (`1,606,548` + `1,605,019`, including digit-only integer `AGE_AT_VX` for `795,381` unique registrants and GDIT `*_CLEAN` shift columns), `8.93M` race/ethnicity rows, and `79,265` pregnancy registry survey responses. *(Quarantined national-only validation against CDC `dqgu-gg5d` through **June 30, 2023** is reported in aggregate in Report 01; raw `dqgu-gg5d` rows are not included in this bundle.)*
2. **Untruncated NLP, 3-Model AESI Adjudication & Independent Recount Table:** Full untruncated extraction (`2,633` previously `[:500]`-truncated narratives re-extracted), 3-model adjudication (`gpt-6-luna`, `deepseek-v4.1-flash`, `claude-opus-4-6` two-pass + QA) with explicit labeling of exact 2-model consensus vs single-model fallback and non-confirmed disagreements, auto-only text-level model-reviewer sensitivity estimates, true `COUNT(DISTINCT REGISTRANT_CODE)` person-level rollups, and compact hash-keyed `vsafe_aesi_adjudication_decisions.parquet` (`88,792` candidate pairs keyed by full 64-char `SHA256(LOWER(TRIM(text)))`, zero raw prose) for independent recounting.
3. **Unified-Policy Domestic VAERS ('COVID19', 'COVID19-2') + US Federal FOIA Lot Denominators (`Bridge A / B / C`):** `1,061,454` submission rows / `1,038,298` unique `VAERS_ID`s (co-administered non-COVID vaccine rows excluded; Novavax & `PFIZER-BIONTECH` rescued), unified 1-row-per-`VAERS_ID` any-submission serious union across May-2025 `ORDER` submissions (`104,192` serious across `707,471` patient-lot pairs and `12,393` canonical lots), joined to `715.5M` US federal doses shipped (`Pfizer 22-01962` + `Moderna 23-00086`) and de-identified Bridge A/B/C active-surveillance tables.
4. **Independent European National Registry Cross-Check (`Czech MZCR NR-26-30`):** Official Czech Ministry of Health / ÚZIS vaccination and all-cause mortality registry preserving `infection_seq` (`Infekce`) and `positivity_week` (`DatumPozitivity`) so analyses filter strictly to the `12,125,969` 1-row-per-person cohort (`6,982,399` vaccinated) using guaranteed pre-vaccination baseline covariates (`birth_cohort × sex × ISO-week`).

## Quickstart (DuckDB)
```bash
duckdb -c "SELECT * FROM read_parquet('tables/vsafe_aesi_person_summary.parquet') ORDER BY confirmed_people_strict DESC;"
```
See `starter_queries.sql` for reproducible epidemiology & batch-linkage queries.
