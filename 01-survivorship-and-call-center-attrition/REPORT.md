# Report 1: Dose-1 Selection Bias and Call-Center Reporting Attrition in CDC v-safe Active Surveillance

**Project:** Afterdose Pharmacovigilance Analysis
**Reproducible Code:** `afterdose/analysis` (`pipeline/survivorship_bias.py`, `pipeline/audit_openvsafe_and_bridges.py`, `pipeline/compare_cdc_dqgu_gg5d_national.py`)
**Data Sources:** Public CDC FOIA releases — Consolidated v-safe Registrants/Vaccinations/Health Check-ins (`22-0128`; **downloadable structured check-ins cutoff `2022-08-01`**), 12-Tranche + Under-3 Redacted Free-Text Corpus (`7,096,111` scored non-empty entries across `13` shards through `2022-12-31`), and lossless `cp1252`-parsed GDIT Call-Center Records (`23-00925`, `23-00926`) — plus national-only end-of-program validation against the CDC Open Data Portal v-safe COVID-19 Archive (`dqgu-gg5d`, through **`2023-06-30`**; strictly quarantined from subnational linkage under the CDC Data User Agreement) and domestic VAERS (`2020–2026`, `VAX_TYPE IN ('COVID19', 'COVID19-2')`; HHS published update **`2026-12-04`**, reports processed as of **`2026-11-27`**)

---

## Executive Summary

Active smartphone surveillance via CDC's v-safe program enrolled over 10 million COVID-19 vaccine recipients and was widely cited for multi-dose reactogenicity benchmarks. Analyzing `9,579,370` mRNA Dose-1 recipients (`7,139,267` with Dose-1 Day 0–7 check-ins) alongside `1,605,019` GDIT call-center medical-care cases — and validating the national cohort against CDC's complete June 30, 2023 archive (`dqgu-gg5d`) — reveals two large structural surveillance distortions:

1. **Multi-Dose Healthy-Vaccinee / Survivorship Selection (FOIA `22-0128` Ending `2022-08-01`, Confirmed Through `2023-06-30`):** Among `9,579,370` mRNA Dose-1 recipients in the August 2022 FOIA extract, `23.55%` (`2,256,304`) had **no qualifying Dose-2 record in this extract**. Within an **equalized Day 0–7 post-Dose-1 window** (`N = 7,139,267` with Dose-1 check-ins), registrants without a qualifying Dose-2 record experienced **`2.63x` (`2.626`, `95% CI: 2.41–2.86`) higher hospitalization**, **`2.67x` higher ER/hospital visits (`95% CI: 2.57–2.76`)**, and **`3.38x` higher critical free-text severity (`0.723%` vs `0.214%`)** than those with a recorded Dose 2. Crucially, this gap is **strongest (`RR = 3.16` [`3.158`], `95% CI: 2.84–3.51`)** among **active dropouts** who remained engaged and kept answering v-safe surveys past Day 21 without a recorded second dose. Restricting to Dose-1 vaccinations on or before `2022-05-01` (`>= 90` days before the `2022-08-01` cutoff, removing `12,288` late entrants) yields nearly identical hospitalization RRs (`2.631` overall; `3.165` active past Day 21). **Independent validation on CDC's complete `dqgu-gg5d` national archive through `2023-06-30` (`10,147,001` registrants / `151,847,152` combined check-ins) confirms the finding:** reconstructing the `2022-08-01` cutoff on both vaccination and recording dates yields a Day 0–7 hospitalization RR of **`2.716`** (`3.262` active `> Day 21`), with only **`0.57%` (`12,739 / 2,254,379`)** subsequently appearing as Dose-2 continuers by `2023-06-30` (`0.34%` [`7,638 / 2,249,626`] on vaccination date alone), and the full June 2023 extract yields **`2.718`** (`95% CI: 2.49–2.96`) overall and **`3.267`** (`95% CI: 2.94–3.63`) among active dropouts past Day 21.
2. **Call-Center Outcome Missingness & Phone-Filing Route Share (`cp1252`-Reconciled Complete Census):** Across all **`1,605,019`** GDIT call-center cases (`1,127,849` distinct registrants; exact parity with `openvsafe.org`) opened when participants reported medical care, **`68.04%` (`1,092,087` cases)** have a **blank `AllReportOutcomes` field** (comprising `748,816` `FinalOutcome = 'Unsuccessful'`, `342,036` `'priority 2/3'`, and `1,235` `'Successful'`, with `660,961` showing a recorded call-attempt date). Only **`3.16%` (`50,670` cases; `35,292` distinct people)** resulted in a VAERS report completed over the phone via GDIT — measuring one specific route into VAERS rather than total VAERS capture across all reporting channels.

---

## 1. Dose-1 Survivorship Bias Cohort Analysis

### Methodology
- **Cohort definition (`pipeline/survivorship_bias.py`):** Restricted exclusively to mRNA vaccines (`Pfizer-BioNTech` and `Moderna`) to exclude single-dose Janssen recipients. A registrant is classified as `continued` only if a valid `DOSE_NUMBER = 2` record exists with `VACCINATION_DATE > dose1_date` (`7,323,066` continued vs `2,256,304` dropout).
- **Equalized observation window:** Both structured check-ins (`health_checkins.parquet`, `SURVEY_STATIC_ID LIKE '%dose1%' AND DAYS_SINCE BETWEEN 0 AND 7`) and free-text entries (`scored_redacted/*.parquet`, `DATEDIFF('day', dose1_date, STARTED_ON) BETWEEN 0 AND 7`) are strictly bounded to **Days 0–7 after Dose 1**, preventing post-Dose-2/3/4 contamination of the `continued` arm.
- **Disengagement confound test:** Dropouts are split into `active_dropout` (`max DAYS_SINCE > 21` on Dose-1 check-ins, proving continued app engagement without taking/logging Dose 2) vs `disengaged` (`max DAYS_SINCE <= 21`), plus a stricter `> Day 42` tier.

### Structured Day 0–7 Outcomes (Dose-1 Check-In Cohort: `N = 7,139,267`)

| Metric (Days 0–7 Post-Dose-1) | Continued (`N = 5,302,747`) | Dropout (`N = 1,836,520`) | Risk Ratio (95% CI) |
|---|---:|---:|---:|
| Hospitalized | `1,095` (`0.021%`) | `996` (`0.054%`) | **`2.63` (`2.41–2.86`)** |
| ER or Hospitalization | `6,230` (`0.117%`) | `5,754` (`0.313%`) | **`2.67` (`2.57–2.76`)** |
| Any Medical Care | `30,830` (`0.581%`) | `18,673` (`1.017%`) | **`1.75` (`1.72–1.78`)** |
| Severe Solicited Symptom | `234,908` (`4.430%`) | `129,737` (`7.064%`) | `1.59` |
| Unable to Perform Activities | `581,312` (`10.962%`) | `268,823` (`14.638%`) | `1.34` |
| Felt "Poor" | `239,795` (`4.522%`) | `141,080` (`7.682%`) | `1.70` |
| Mean Dose-1 Check-ins | `6.0` | `4.0` | — |

### Engagement Confound Stratification (Hospitalization, Days 0–7)

| Sub-Cohort | N People | Hospitalizations | % Hospitalized | RR vs Continued (95% CI) |
|---|---:|---:|---:|---:|
| `continued` (logged Dose 2) | `5,302,747` | `1,095` | `0.021%` | `1.00` (ref) |
| `disengaged` (stopped `<= Day 21`) | `1,066,670` | `494` | `0.046%` | `2.24` (`2.02–2.49`) |
| **`active_dropout` (active `> Day 21`, no Dose 2)** | **`769,850`** | **`502`** | **`0.065%`** | **`3.16` (`2.84–3.51`)** |
| `active_dropout_42` (active `> Day 42`, no Dose 2) | `701,256` | `413` | `0.059%` | `2.85` (`2.55–3.19`) |

The gradient holds identically across both mRNA manufacturers (`Moderna` ER+: `0.306%` dropout vs `0.116%` continued; `Pfizer-BioNTech` ER+: `0.320%` dropout vs `0.119%` continued).

### Equalized Day 0–7 Free-Text Severity (`N = 1,002,940` Registrants / `1,482,786` Entries)

| Cohort | Entries (Days 0–7) | Unique People | Mean Severity Score | % Critical | % Severe+ | % Moderate+ |
|---|---:|---:|---:|---:|---:|---:|
| `continued` | `1,160,255` | `778,610` | `0.1301` | `0.214%` | `1.804%` | `10.996%` |
| **`dropout`** | **`322,531`** | **`224,330`** | **`0.1805`** | **`0.723%` (`3.38x`)** | **`3.166%` (`1.75x`)** | **`14.158%`** |

### National Archive Validation Through June 30, 2023 (CDC `dqgu-gg5d`, Quarantined National Aggregate)

To test directly whether eleven additional months of post-cutoff follow-up (`2022-08-02` through `2023-06-30`) reclassify earlier participants or attenuate the selection gradient, we streamed CDC's complete end-of-program national v-safe archive (`vsafe_covid19_data_20230630.zip` from `data.cdc.gov/api/views/dqgu-gg5d`; `6,404,841,391` bytes, `ZIP_CODE` and `TIME_ZONE` dropped on ingest) into a quarantined national-only directory (`pipeline/compare_cdc_dqgu_gg5d_national.py`; summary in `reports/tables/cdc_dqgu_gg5d_national_comparison.json`). All six official CDC national benchmarks reproduced to the exact record: **`10,147,001`** registrants (`2020-12-13` to `2023-05-19`), **`21,066,361`** vaccination records, **`151,581,805`** standard check-ins (`144,889,806 <= 2022-08-01`; `6,691,999` post-cutoff; reconciled month-by-month against `144,856,043` frozen FOIA standard check-ins across `31` months with `0` unparsed dates), **`265,347`** under-3 check-ins (`118,622 <= 2022-08-01`; `146,725` post-cutoff), **`151,847,152`** combined check-ins, and **`9,609,282`** distinct check-in participants.

Because CDC's June 2023 archive contains **`54,004` second-dose rows** with a vaccination date on or before `2022-08-01` (`VACCINATION_DATE <= 2022-08-01`) but a recording date after that cutoff (`DATE_RECORDED > 2022-08-01`), we report **both** reconstructions of the August 1, 2022 cutoff from the June 2023 extract alongside the frozen FOIA extract and the full June 2023 archive:

| National Cohort Comparison | mRNA D1 Analytic `N` (Days 0–7) | No Recorded Dose 2 (`N`) | Recorded Dose 2 (`N`) | Day 0–7 Hospitalization RR (95% CI) | Active `> Day 21` Hosp RR (95% CI) | Day 0–7 ER or Hosp RR (95% CI) |
|---|---:|---:|---:|---:|---:|---:|
| **1. Frozen FOIA `22-0128` (`<= 2022-08-01`)** | `7,139,267` | `1,836,520` (`996` hosp) | `5,302,747` (`1,095` hosp) | **`2.626`** (`2.410–2.862`) | **`3.158`** (`2.841–3.510`) | **`2.667`** (`2.573–2.764`) |
| **2a. CDC `dqgu-gg5d` Aug 2022 reconstruction *(vax date `<= 2022-08-01` alone)*** | `7,111,708` | `1,829,882` (`991` hosp) | `5,281,826` (`1,057` hosp) | **`2.706`** (`2.482–2.951`) | **`3.246`** (`2.918–3.612`) | **`2.703`** (`2.607–2.802`) |
| **2b. CDC `dqgu-gg5d` Aug 2022 reconstruction *(vax & recording dates `<= 2022-08-01`)*** | `7,111,699` | `1,835,597` (`995` hosp) | `5,276,102` (`1,053` hosp) | **`2.716`** (`2.491–2.962`) | **`3.262`** (`2.933–3.628`) | **`2.709`** (`2.614–2.809`) |
| **3. Full CDC `dqgu-gg5d` through `2023-06-30`** | `7,114,153` | `1,828,884` (`994` hosp) | `5,285,269` (`1,057` hosp) | **`2.718`** (`2.492–2.963`) | **`3.267`** (`2.937–3.633`) | **`2.699`** (`2.603–2.798`) |

- **Person-level reclassification (`2022-08-01` reconstruction → full `2023-06-30`):**
  - Under the **two-date August reconstruction** (`VACCINATION_DATE <= 2022-08-01` and `DATE_RECORDED <= 2022-08-01`, still reconstructed from the later June 2023 archive), **`12,739` of `2,254,379` (`0.57%`)** participants classified as dropouts subsequently appear as Dose-2 continuers by `2023-06-30` (`2,241,640` = `99.43%` remain without a recorded Dose 2).
  - Under the **vaccination-date-only August reconstruction**, **`7,638` of `2,249,626` (`0.34%`)** subsequently appear as Dose-2 continuers (`2,241,988` = `99.66%` unchanged).
  - Cross-checking the **frozen FOIA Day 0–7 analytic cohort** (`1,836,520` dropouts) directly against full June 2023 `dqgu-gg5d` shows **`1,827,239` (`99.49%`)** remained without a recorded Dose 2 (`991` hospitalizations), **`8,344` (`0.45%`)** appeared as Dose-2 continuers (**`4`** hospitalizations), and `937` (`0.05%`) were absent in the June 2023 extract (`1` hospitalization).
- **FOIA vs `dqgu-gg5d` Day 0–7 hospitalization count audit (`2.626 → 2.716`):** Across all manufacturers, `43` registrants with a Day 0–7 Dose-1 hospitalization in the August 2022 FOIA pull are not in the `dqgu-gg5d` Day 0–7 window (`38` in the mRNA continued arm). Record-level inspection confirms all **`43 / 43`** have a Dose-1 hospitalization in `dqgu-gg5d`: **`42`** have a recorded minimum `DAYS_SINCE` from `9` to `367`, and the remaining **`1` participant has no numeric `DAYS_SINCE` on any qualifying record (timing unknown)**. Notably, `UPDATED_DATE` is empty across all `21,066,361` vaccination rows, and among the `42` participants with a comparable first-dose date in both extracts, all **`42 / 42` dates agree** (`38 / 43` also share identical earliest `STARTED_ON`); the upstream reason for the `DAYS_SINCE` difference between the two CDC releases is not established in the released tables.
- **CDC Data User Agreement quarantine:** In compliance with the CDC `dqgu-gg5d` User Agreement, `dqgu-gg5d` is used strictly for national aggregate validation above; raw `dqgu-gg5d` files are excluded from all subnational state/ZIP3 analyses (Bridges A/B/C in Report 3) and are not redistributed in the public warehouse.

### Methodological Limitations
- **Structured observation cutoff (`2022-08-01`) & June 2023 replication:** Both structured check-in tables in the staged FOIA `22-0128` snapshot end on **`2022-08-01`**. Restricting the FOIA snapshot to `dose1_date <= 2022-05-01` (`2.626 -> 2.631`; active `> Day 21`: `3.158 -> 3.165`) and independently validating on CDC's full `2023-06-30` national archive (`2.718` overall; `3.267` active `> Day 21`) both confirm that right-censoring after August 2022 does not drive the finding.
- These estimates measure observational association, not proof of causation. Unlogged second doses (registrants who received Dose 2 outside v-safe without entering it in the app) cannot be ruled out without linkage to state Immunization Information Systems (IIS); however, the stronger `3.16x` (`3.27x` in `dqgu-gg5d`) RR among `active_dropout` users who continued answering v-safe surveys past Day 21 demonstrates that mere app abandonment does not explain the selection gradient.

---

## 2. GDIT Call-Center Outcome Distribution & Phone-Filing Route

Whenever a v-safe participant indicated receiving medical care, CDC's system generated a call-center report (`23-00926`, **`1,606,548`** rows across `1,129,874` distinct registrants) and opened a follow-up case with contractor GDIT (`23-00925`, **`1,605,019`** rows across **`1,127,849`** distinct registrants) tasked with calling the registrant and assisting with a VAERS filing. Both tables match `openvsafe.org`'s published case and person totals to the single record after lossless `cp1252` RFC-4180 ingestion (`pipeline/ingest_supplementary.py`).

| GDIT `AllReportOutcomes` Category *(Mutually Exclusive)* | Cases (`23-00925`) | Share of All Opened Cases |
|---|---:|---:|
| **Blank / `NULL` `AllReportOutcomes` field** *(see `FinalOutcome` breakdown below)* | **`1,092,087`** | **`68.04%`** |
| Dismissed: *"Not applicable..."* *(incl. `101,081` "does not believe related and does not wish to fill")* | `261,296` | `16.28%` |
| Referred to self-file: *"Participant prefers to complete VAERS report online"* | `109,535` | `6.82%` |
| Direct declined: *"Does not wish to fill out VAERS report"* *(excl. `Not applicable` rows)* | `67,913` | `4.23%` |
| **VAERS completed by phone (`"Completed over the phone"`)** | **`50,670`** (`35,292` people) | **`3.16%`** |
| Already self-reported to VAERS prior to GDIT contact | `17,053` | `1.06%` |
| Reported during previous GDIT contact / Other | `6,465` | `0.40%` |
| **Total GDIT Opened Cases** | **`1,605,019`** | **`100.00%`** |

*(Encoding reconciliation note: naive UTF-8 loading with DuckDB `read_csv(..., ignore_errors=true)`, which silently dropped `101,081` `23-00925` lines containing the Windows-1252 en-dash `0x96` in `"Not applicable – Participant does not believe symptoms are related to vaccine and does not wish to fill"`, `19` net rows with RFC-4180 quoted commas in `AllReportOutcomes`, and `15` `23-00926` lines containing `Español` [`0xf1`]. Replacing that loader with strict `cp1252` RFC-4180 parsing — independently verified by both Python `csv.reader` and `pandas.read_csv` — recovered all `101,100` GDIT rows and `15` report rows, shifting `FinalOutcome = 'Successful'` from `408,112` [`27.14%`] to `508,938` [`31.71%`], blank `AllReportOutcomes` share from `72.62%` to `68.04%` [`1,092,087` unchanged], and phone-completed VAERS share from `3.37%` [`50,663`] to `3.16%` [`50,670`].)*

### Decomposition of Blank `AllReportOutcomes` Rows (`N = 1,092,087`)

A blank `AllReportOutcomes` value does **not** imply zero outreach activity. Cross-tabulating `FinalOutcome` and call-attempt date fields (`Call1Date`, `Call2Date`, `Call3Date`, `CallXDate`) within the `1,092,087` blank rows shows:

| `FinalOutcome` Within Blank `AllReportOutcomes` | Cases | Share of Blank Rows |
|---|---:|---:|
| `Unsuccessful` | `748,816` | `68.57%` |
| `priority 2/3` | `342,036` | `31.32%` |
| `Successful` | `1,235` | `0.11%` |
| **Subset with >= 1 recorded call-attempt date (`Call1`–`CallX`)** | **`660,961`** | **`60.52%`** |

### Implications & Limitations for VAERS Capture

The risk ratios are crude comparisons. Age, sex and vaccination month can differ between groups, and the estimates do not adjust for these differences.

1. **Phone-assisted filing is one route, not total capture:** Only `3.16%` (`50,670` of `1,605,019` cases; `35,292` distinct registrants) recorded a GDIT phone-completed VAERS filing. Independently, our refreshed domestic VAERS extract (`2020–2026`, published `2026-12-04` / processed through `2026-11-27`, `VAX_TYPE IN ('COVID19', 'COVID19-2')`) contains **`40,652`** distinct domestic reports (`40,670` submission rows; **`40,178`** primary `ORDER = 1` headers on COVID-eligible `VAERS_ID`s) tagged `SPLTTYPE ILIKE '%vsafe%'` (comprising `33,389` `COVID19` + `7,291` `COVID19-2` bivalent minus `28` overlap; plus **`1,008`** additional distinct reports—`1,010` raw rows—mentioning `v-safe`/`vsafe` only in `SYMPTOM_TEXT` with no `vsafe` `SPLTTYPE` tag on any submission). Reconciling our historical `COVID19`-only figure (`33,389`) against OpenVSafe's published `40,209` shows **`+0`** change from snapshot updates on `COVID19`-only (`33,389 -> 33,389`), **`+7,263`** net distinct IDs from adding `COVID19-2` bivalent reports (`-> 40,652` any-order / `40,178` primary `ORDER = 1`), and `40,212` across all domestic vaccine types on `ORDER = 1` through `2026` (`40,207` through `2025` plus `5` in `2026`); the remaining difference versus `40,209` (`+443` any-order `COVID19+COVID19-2`, `-31` `ORDER = 1` `COVID19+COVID19-2`, `+3` all domestic `ORDER = 1` through `2026`, `-2` through `2025`) remains **unresolved** because OpenVSafe's published FAQ (`https://openvsafe.org/faq`) does not specify the exact VAERS snapshot date, product filter, or submission-order rule (see `tables/vaers_order_and_lot_sensitivity.json`). Because participants referred online (`109,535` cases), those who self-filed independently, and clinician-submitted VAERS reports without a `vsafe` `SPLTTYPE` tag cannot be linked without individual identifiers, **total VAERS capture among v-safe medical-care cases remains unknown**.
2. **Disclosure-safe linkage boundary:** To protect participant privacy, this public report presents only aggregate call-center and cross-system linkage diagnostics rather than individual inferred `REGISTRANT_CODE ↔ VAERS_ID` record pairs.
3. **Raw CDC FOIA data hygiene defects discovered:** `23-00925` contains `4` non-report cases where CDC shifted `Manufacturer` into `SurveyStaticID` and `PreferredLanguage` into `Manufacturer` (normalized via `*_CLEAN` columns in `pipeline/ingest_supplementary.py`); `23-00926` contains `32` malformed/shifted `ZIP_CODE` rows (flagged at audit/analysis time; `call_center_reports.parquet` retains the single raw `ZIP_CODE` column). Shifts also affect fields outside ZIP3, including two registrant codes in `HEALTHCARE_VISITS`. Two `23-00925` cases with valid survey IDs have a language in `Manufacturer`. The clean field excludes these values. The pregnancy registry retains 428 misencoded `PREFERRED_LANGUAGE` values from UTF-8 interpreted as Windows-1252.

---

## Reproducibility

From the analysis repository with the dataset downloaded locally, run

```bash
python validate/verify_reports.py --staging-dir /path/to/vsafe-vaers-mzcr
python pipeline/reconcile_call_center_cp1252.py --staging-dir /path/to/vsafe-vaers-mzcr --output counts.json
```

The national comparison uses separate CDC aggregate data. See [the comparison table](../tables/cdc_dqgu_gg5d_national_comparison.json) and the [upstream pipeline](https://github.com/afterdose/analysis/blob/main/PIPELINE.md).
