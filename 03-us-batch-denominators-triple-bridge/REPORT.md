# Report 3: Triple-Bridge Evaluation of U.S. COVID-19 Vaccine Lot Variation Across 715.5 Million Federal Doses Shipped, VAERS, Active v-safe Surveillance, and a Czech National Population Cross-Check

**Project:** Afterdose Pharmacovigilance Analysis
**Reproducible Code:** `afterdose/analysis` (`ingest/vaers_raw/ingest.py`, `batch/lot_analysis.py`, `pipeline/audit_openvsafe_and_bridges.py`, `pipeline/build_public_bridge_a_summary.py`, `pipeline/ingest_foia_lot_shipments.py`, `pipeline/bridge_c_and_diagnosis_clustering.py`, `pipeline/ingest_and_analyze_czech_mzcr.py`)
**Data Sources:** Domestic VAERS (`2020–2026`, `VAX_TYPE IN ('COVID19', 'COVID19-2')`; HHS published update **`2026-12-04`**, reports processed as of **`2026-11-27`**; `1,061,454` submission rows across `1,038,298` unique `VAERS_ID`s, excluding `27,320` co-administered non-COVID vaccine rows from VAX/lot counts), CDC FOIA Federal Lot Shipments (`Pfizer 22-01962`: `410.3M` doses; `Moderna 23-00086`: `305.2M` dated ZIP-level doses through `2022-10-13`), CDC v-safe FOIA `22-0128` (`10.09M` registrants / `144.9M` downloadable structured check-ins ending **`2022-08-01`** / `3.21M` lossless `cp1252` call-center records; separate quarantined national CDC `dqgu-gg5d` validation through **`2023-06-30`** reported in Report 1 only), and Czech Ministry of Health / ÚZIS Open Population Registry (`NR-26-30`, `12,125,969` person-level records; CC BY 4.0)

---

## Executive Summary

Claims of extreme batch-dependent vaccine toxicity ("top 1% of lots account for 77% of adverse events") have persisted since 2021 due to two missing analytical layers: (1) un-normalized VAERS string typos, multi-submission follow-up duplicates, and missing U.S. lot shipment denominators, and (2) unadjusted confounding by rollout calendar wave and recipient age/frailty. Applying a **single unified VAERS per-`VAERS_ID` follow-up policy**, **`715.5 million` U.S. federal CDC FOIA doses shipped**, **three independent v-safe active-surveillance bridges**, and a **person-level Czech national registry cross-check (`12.13M` person records)**, we establish four principal findings:

1. **Lot Exclusions, Spelling Consolidation & Eligibility-Threshold Sensitivity of "Top 1% Concentration":** Filtering `44,583` raw VAERS lot strings across domestic `COVID19` + `COVID19-2` reports (`38,976` usable non-placeholder strings across `769,670` report–lot pairs) to lots that receive a canonical value (`19,006` raw spellings across `707,848` pairs; rescuing Novavax and `PFIZER-BIONTECH`), consolidating spellings into `12,393` canonical lots (`707,471` unique patient–lot reports and `104,192` union serious reports under one unified per-`VAERS_ID` follow-up policy across `1,061,454` rows / `1,038,298` unique `VAERS_ID`s), separates exclusions from spelling consolidation directly (with the top-1% lot count recalculated at each step as the number of lots changes): at `>= 1` report, top-1% share drops **`79.75% → 61.83%` (`-17.92 pp`)** from excluding records without a canonical lot value and **`61.83% → 47.97%` (`-13.86 pp`)** from spelling consolidation on that same retained set. Holding higher thresholds fixed gives `11.93% → 7.48%` at **`>= 10`** reports (`Top-5%: 42.06% → 26.89%`) and `5.68% → 5.23%` at **`>= 50`** reports (`Top-5%: 21.43% → 19.02%`), and restricting product/calendar scope to match CDC FOIA shipments (`Pfizer + Moderna`, `2020-12-14` to `2022-10-13`) yields nearly identical patterns (`82.65% → 63.77% → 48.69%` at `>= 1`; `10.48% → 6.56%` at `>= 10`; `5.14% → 4.51%` at `>= 50`).
2. **In-Sample VAERS Reporter Characteristics & Deployment Timing Explain `83%–95%` of U.S. Lot Rate Variance Across `715.1M` Doses (`Bridge C`):** Joining `457` large canonical U.S. lots (`>= 50,000` doses shipped; primary staged policy joins on canonical `VAX_LOT` string) to CDC FOIA federal denominators shows an in-sample weighted regression on **VAERS reporter `mean_age`, `pct_female`, and lot `median_month`** accounts for **`94.6%` (`R² = 0.9461`) of Pfizer `log(serious/100k + 0.1)` variance** (shrinking `P90/P10` with the `+0.1/100k` model offset from **`9.76x → 1.84x`**; unshifted raw `P90/P10 = 9.99x`) and **`83.0%` (`R² = 0.8298`) of Moderna `log(serious/100k + 0.1)` variance** (shrinking `P90/P10` with the `+0.1/100k` offset from **`13.26x → 2.58x`**; unshifted raw `P90/P10 = 13.81x`). On the `305`-lot Moderna headline cohort (`>= 50k` doses), the `COVID19 + COVID19-2` extract adds **`+6,918` report–lot pairs and `+764` serious pairs** relative to the `COVID19`-only extract (`+6,907` / `+759` from adding `COVID19-2` bivalent rows at the fixed December 2026 snapshot plus `+11` / `+5` from snapshot updates; across all `319` Moderna FOIA lots: `+7,083` / `+789`; across all `27` Moderna lots first shipped September–October 2022: `+5,882` / `+664`), eliminating the artificial P10 trough that had inflated raw `+0.1`-offset Moderna `P90/P10` to `34.55x` under `COVID19`-only. Requiring exact VAERS–FOIA manufacturer agreement (removing `213` Janssen-labeled pairs across `111` Moderna lots; `0` on Pfizer) leaves all headline rates and ratios virtually unchanged (`Moderna R² = 0.8299`, `+0.1`-offset `P90/P10: 13.24x → 2.57x`, unshifted `13.78x`). *(Note: federal shipment records supply no recipient demographics; these regressions measure in-sample association with VAERS reporter characteristics and rollout timing.)*
3. **Triple-Bridge Evaluation in Active v-safe Surveillance Finds Only Weak, Statistically Non-Significant Adjusted Lot Associations (No Formal Equivalence Bound):**
   - **Bridge A (Age-Tiered 1:1 v-safe ↔ VAERS Linkage; `13,015` registrants with check-ins strictly anchored `80–400` days after the linked `vax_date` & lots `>= 50` reports, using true leave-one-out (`LOO`) VAERS union serious rates):** Raw Q4 vs Q1 lot seriousness shows `+14.56 pp` higher 3–12m health impact (`72.24%` vs `57.68%`) and `+12.21 pp` medical care (`57.02%` vs `44.81%`). Controlling for `AGE_AT_VX + Age² + Sex + VaxMonth + Manufacturer` collapses the partial correlation to **`r = -0.0005 (p = 0.954)`** (impact) and **`r = -0.0018 (p = 0.851)`** (care) across all exact-age links (`N = 11,367`), and **`r = -0.0067 (p = 0.560)`** (impact) / **`r = -0.0018 (p = 0.873)`** (care) in the **strict 0-year exact-age subset (`N = 7,662`)**.
   - **Bridge B (`6,711,277` active v-safe Dose-1 users across `2,077` State×Week cells using Leave-One-State-Out unified-VAERS-policy lot severity):** Raw hospitalization correlates positively (Pfizer `rho = +0.1470, p = 1e-6`; Moderna `rho = +0.0665, p = 0.039`), while `State + Calendar-Week` two-way fixed effects reduce it to **`r = -0.0110 (p = 0.726)`** (Pfizer) and **`r = +0.0005 (p = 0.987)`** (Moderna).
   - **Bridge C (`3,128,311` v-safe Moderna Dose-1 users matched directly to CDC FOIA dated `ZIP3 × Week` federal shipments across `10,637` cells):** `ZIP3 + Week` fixed effects yield **`ER+ r = -0.0092 (p = 0.365)`** and **`Hosp r = -0.0194 (p = 0.055)`**.
4. **Unified 1-Row-Per-ID VAERS AESI Clustering & Person-Level Czech National Cross-Check:**
   - Within VAERS, seven of eight global tests reject homogeneous proportional reporting. One tinnitus lot crosses the individual Bonferroni threshold. In Bridge A, only anaphylaxis has nominal Poisson Monte Carlo p < 0.05. Manufacturer-conditioned permutations also flag blood clots. Neither survives correction across 13 terms.
   - In the deduplicated **person-level** Czech national registry (`12,125,969` records; `6,982,399` vaccinated; `556,076` deaths; see **Report 4**), strictly pre-vaccination recipient age structure (`mean_age + pct_70_79 + pct_80plus`) explains **`88.7%` (Pfizer)** and **`90.9%` (Moderna)** of week-to-week 1-year mortality variation (`mean_age` alone: `71.8%` / `74.4%`), while **strict zero-lookahead Landmark Week-8** Dose-1 survivorship shows a **`2.63x` (`95% CI: 2.54–2.73`)** exact-matched (`Birth Cohort × Sex × ISO-Week`) Week 9–52 all-cause mortality gradient — qualitatively consistent in direction and magnitude with Report 1's `2.63x` U.S. v-safe Day 0–7 hospitalization selection gradient *(note: these measure different endpoints over different windows rather than one identical estimand)*.

---

## 1. Unified VAERS Follow-Up Policy & U.S. Federal FOIA Denominators (`Bridge C`: `715.5M` Doses Shipped)

**VAERS product scope, join grain & submission-deduplication policy:** Across all 7 domestic annual VAERS ZIPs (`2020–2026`, published **`2026-12-04`**, processed as of **`2026-11-27`**; `1,456,585` unfiltered `VAERSVAX` rows across `87` `VAX_TYPE` codes), `ingest.py` retains **`VAX_TYPE IN ('COVID19', 'COVID19-2')`** (`997,437` `COVID19` + `41,851` `COVID19-2` bivalent minus `990` overlapping `VAERS_ID`s = **`1,038,298`** unique `VAERS_ID`s; `1,124,580` COVID vaccine rows; `27,320` co-administered non-COVID vaccine rows excluded from VAX/lot counts). All three annual files (`DATA`, `VAX`, `SYMPTOMS`) carry the `ORDER` column across `2020–2026`, and `(VAERS_ID, ORDER)` is 100% unique in `DATA` (`1,061,454` rows, `0` duplicates; `0` orphaned COVID `VAX` or `SYMPTOMS` pairs). Report eligibility is defined at the `VAERS_ID` level (`>= 1` `COVID19` or `COVID19-2` vaccine row on any submission of that `VAERS_ID`). Across the `361` eligible `DATA` `(VAERS_ID, ORDER)` rows lacking a COVID `VAX` row at that exact `ORDER`, **`203` are primary (`ORDER = 1`, of which `56` carry a serious outcome flag), `141` are `ORDER = 2`, `16` are `ORDER = 3`, and `1` is `ORDER = 4`**; across the `7` eligible `DATA` rows lacking a matching `SYMPTOMS` row at that exact `ORDER`, **`5` are primary (`ORDER = 1`), `1` is `ORDER = 2`, and `1` is `ORDER = 3`**. Published primary-only (`ORDER = 1`) counts below therefore describe **primary headers (`ORDER = 1`) for COVID-eligible `VAERS_ID`s**, while cross-file aggregation operates at the `VAERS_ID` report-ID level and `ORDER` preserves submission provenance. Following CDC/FDA's May 2025 secondary-submission expansion, **`21,266` `VAERS_ID`s repeat** (`21,010` in the earlier `COVID19`-only baseline), and **`77` `VAERS_ID`s lack an `ORDER = 1` row** (`18` repeated IDs and `59` singletons; frozen baseline: `76` = `18` repeated + `58` singletons). Lot summaries (`ingest.py`, `lot_analysis.py`), Bridges A & B (`audit_openvsafe_and_bridges.py`, `build_public_bridge_a_summary.py`), and diagnosis clustering (`bridge_c_and_diagnosis_clustering.py`) collapse to **one row per `VAERS_ID`**, taking the **logical union (`any`) across all submissions** for serious outcomes (`DIED`, `L_THREAT`, `HOSPITAL`, `DISABLE` -> `104,192` union serious reports across `707,471` patient–lot pairs) and the latest submission for demographic/date fields.

**VAERS primary-header (`ORDER = 1` on COVID-eligible IDs) vs any-submission union (`ORDER >= 1`) & cross-submission flag conflicts (`2026-12-04`, `COVID19` + `COVID19-2`):**

| Outcome / Tag | Primary Header (`ORDER = 1` on COVID-Eligible IDs, `1,038,221` IDs) | Any-Submission Union (`1,038,298` IDs) | Follow-Up-Only Delta (`ORDER > 1`) | Conflicting-Flag IDs (`Y` on some `ORDER`, blank on others) |
|---|---:|---:|---:|---:|
| **Any Serious (`DIED \| HOSP \| LT \| DIS`)** | `121,347` | `122,853` | **`+1,506`** | `2,420` (`933` `O1=Y/later blank`; `1,484` `O1 blank/later Y`) |
| `DIED = 'Y'` | `19,798` | `20,084` | **`+286`** | `308` (`30` `O1=Y/later blank`; `278` `O1 blank/later Y`) |
| `HOSPITAL = 'Y'` | `92,234` | `93,300` | **`+1,066`** | `1,725` (`668` `O1=Y/later blank`; `1,054` `O1 blank/later Y`) |
| `L_THREAT = 'Y'` | `16,074` | `16,868` | **`+794`** | `1,508` |
| `DISABLE = 'Y'` | `19,983` | `20,811` | **`+828`** | `1,448` |
| `SPLTTYPE ILIKE '%vsafe%'` | `40,178` | `40,652` | **`+474`** | `703` |

*(Sequential 3-input v-safe tag comparison & OpenVSafe `40,209` bound: earlier `COVID19`-only `33,389` [`32,921` `ORDER=1`] → refreshed `2026-12-04` `COVID19`-only `33,389` [`+0` snapshot change] → refreshed `COVID19 + COVID19-2` **`40,652`** any-order [`+7,263` net from `7,291` `COVID19-2` minus `28` overlap; `40,670` rows] / **`40,178`** primary `ORDER = 1` headers on COVID-eligible IDs; all domestic vaccine types on `ORDER = 1` yield `40,212` through `2026` [`40,207` through `2025` + `5` in `2026`], plus `1,008` distinct `SYMPTOM_TEXT`-only mentions on COVID-eligible IDs. The exact residual versus OpenVSafe's published `40,209` [`+443` vs `COVID19+COVID19-2` any-order; `-31` vs `COVID19+COVID19-2` `ORDER=1`; `+3` vs all domestic `ORDER=1` through `2026`; `-2` through `2025`] remains **unresolved** because OpenVSafe's published FAQ [`https://openvsafe.org/faq`] does not specify the exact VAERS snapshot date, product filter, or submission-order rule; see `tables/vaers_order_and_lot_sensitivity.json`.)*

**Three-step decomposition of lot-processing changes at the fixed `>= 1`-report threshold (`2020–2026`, `COVID19` + `COVID19-2`; nearest-integer top-1% lot count recalculated at each step):**

| Processing Step (`>= 1` Report per Lot) | Lots | Top-1% Lot Count | Report–Lot Pairs | Share Held by Top 1% of Lots | Step Change |
|---|---:|---:|---:|---:|---:|
| 1. Raw usable lot strings *(excl. `UNKNOWN`/`NA` placeholders)* | `38,976` | `390` | `769,670` | **`79.75%`** | — |
| 2. Raw spellings retained *(restricted to rows receiving a canonical lot)* | `19,006` | `190` | `707,848` | **`61.83%`** | **`-17.92 pp`** *(exclusions)* |
| 3. Canonical spellings consolidated *(same retained row set)* | `12,393` | `124` | `707,471` | **`47.97%`** | **`-13.86 pp`** *(spelling consolidation)* |

**Raw vs canonical `VAX_LOT` concentration across eligibility thresholds (`2020–2026`, `COVID19` + `COVID19-2`, plus shipment-aligned `Pfizer + Moderna` through `2022-10-13`):**

| Min Reports / Lot | Raw Lot Strings (`N` lots) | Raw Top-1% / Top-5% / Gini | Canonical Lots (`N` lots) | Canonical Top-1% / Top-5% / Gini | Canonical Top-1% Share of Deaths |
|---|---:|---:|---:|---:|---:|
| `>= 1` *(all `2020–2026`)* | `38,976` (`769,670` pairs) | **`79.75%`** / `92.34%` / `0.9327` | `12,393` (`707,471` pairs) | **`47.97%`** / `95.62%` / `0.9518` | `58.99%` |
| `>= 10` *(all `2020–2026`)* | `2,147` (`712,778` pairs) | **`11.93%`** / `42.06%` / `0.7980` | `1,053` (`687,233` pairs) | **`7.48%`** / `26.89%` / `0.6817` | `7.41%` |
| `>= 50` *(all `2020–2026`)* | `827` (`685,636` pairs) | **`5.68%`** / `21.43%` / `0.5800` | `676` (`680,559` pairs) | **`5.23%`** / `19.02%` / `0.5229` | `3.56%` |
| `>= 1` *(FOIA-aligned `Pfizer+Moderna <= 2022-10-13`)* | `33,354` (`664,162` pairs) | **`82.65%`** / `92.71%` / `0.9346` | `10,645` (`617,625` pairs) | **`48.69%`** / `96.63%` / `0.9539` | `59.10%` |
| `>= 10` *(FOIA-aligned)* | `1,545` (`614,616` pairs) | **`10.48%`** / `38.15%` / `0.7902` | `753` (`599,651` pairs) | **`6.56%`** / `23.49%` / `0.6442` | `4.13%` |
| `>= 50` *(FOIA-aligned)* | `581` (`596,472` pairs) | **`5.14%`** / `18.49%` / `0.5233` | `474` (`595,214` pairs) | **`4.51%`** / `16.20%` / `0.4489` | `3.02%` |

*(At `>= 1` across `2020–2026`, excluding rows that do not map to a canonical lot accounts for `-17.92 pp` and consolidating spelling variants on the retained set accounts for `-13.86 pp` [`390 → 190 → 124` top-1% lots]; on the shipment-aligned `Pfizer + Moderna <= 2022-10-13` subset, the split is `-18.88 pp` exclusions and `-15.08 pp` consolidation. At `>= 10` and `>= 50`, canonicalization lowers Top-1%, Top-5%, and Gini across substantial production lots in both full and shipment-aligned scopes.)*

**Bridge C U.S. Federal FOIA Denominators (`>= 50,000` doses/lot; primary staged table joins on canonical `VAX_LOT` string, shown alongside manufacturer-matched sensitivity):**

| Manufacturer & Join Policy (`>= 50k` doses/lot) | Lots | Total Doses | Reports / 100k | Serious / 100k | Deaths / 100k | In-Sample `R²` (`log(serious/100k + 0.1)`) | Raw `P90/P10` (Unshifted / `+0.1` Offset) | Adjusted `P90/P10` (`+0.1` Offset) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Pfizer-BioNTech** (`FOIA 22-01962`; **Primary lot-string**) | `152` | `410.2M` | `70.42` | `12.22` | `1.84` | **`0.9461`** | `9.99x` / `9.76x` | **`1.84x`** |
| **Pfizer-BioNTech** *(Manufacturer-matched sensitivity; `0` mismatches)* | `152` | `410.2M` | `70.42` | `12.22` | `1.84` | `0.9461` | `9.99x` / `9.76x` | `1.84x` |
| **Moderna** (`FOIA 23-00086`, through `2022-10-13`; **Primary lot-string**) | `305` | `304.9M` | `98.35` | `12.84` | `2.48` | **`0.8298`** | `13.81x` / `13.26x` | **`2.58x`** |
| **Moderna** *(Manufacturer-matched sensitivity; excl. `213` Janssen pairs)* | `305` | `304.9M` | `98.28` | `12.83` | `2.48` | `0.8299` | `13.78x` / `13.24x` | `2.57x` |

The table weights each lot equally for the serious-report `P90/P10` quantiles. Weighting the quantiles by doses shipped changes the offset-adjusted comparisons from `9.76x → 1.84x` to `26.42x → 1.78x` for Pfizer and from `13.26x → 2.58x` to `10.40x → 2.27x` for Moderna.

For `log(deaths/100k + 0.05)`, in-sample VAERS reporter `mean_age + pct_female + median_month` accounts for **`93.90%`** (Pfizer; unshifted raw `P90/P10 = 40.08x`, `+0.05`-offset `33.03x → 2.44x`; manufacturer-matched identical) and **`83.27%`** (Moderna; unshifted raw `P90/P10 = 47.55x`, `+0.05`-offset `35.21x → 4.37x`; manufacturer-matched `83.33%`, `+0.05`-offset `35.21x → 4.36x`).

- **Primary policy vs manufacturer-matched sensitivity:** The staged table `bridge_c_us_lots_with_denominators.parquet` (reproduced by `validate/verify_reports.py`) joins CDC FOIA lot shipments to `vaers_lot_analysis_clean.parquet` on canonical `VAX_LOT` string alone. Auditing VAERS manufacturer labels across the `305` large Moderna lots identifies **`213` report–lot pairs across `111` lots (`39` serious, `6` deaths)** where every matching VAERS vaccine row names `JANSSEN` (`0` mismatches on Pfizer). Requiring exact VAERS–FOIA manufacturer agreement (`tables/bridge_c_and_clustering_summary.json`) moves Moderna by `<= 0.07` reports/100k and `<= 0.01x` on adjusted `P90/P10`.
- **Moderna cohort, product-scope & snapshot decomposition (the `COVID19 + COVID19-2` extract vs the `COVID19`-only extract):** Across all `319` Moderna FOIA lots, the `COVID19 + COVID19-2` extract adds **`+7,083` report–lot pairs (`+789` serious)** over the `COVID19`-only extract. Restricted to the **`305` large Moderna headline lots (`>= 50k` doses)**, the `COVID19 + COVID19-2` extract adds **`+6,918` pairs (`+764` serious)**, decomposing into **`+6,907` pairs (`+759` serious)** from adding `COVID19-2` bivalent vaccine rows at the fixed December 2026 snapshot (under the report-ID outcome policy) and `+11` pairs (`+5` serious) from snapshot updates on `COVID19`-only. Across all `27` Moderna FOIA lots first shipped in September–October 2022, the `COVID19 + COVID19-2` extract adds **`+5,882` pairs (`+664` serious)** (`25` lots in the `305`-lot `>= 50k` cohort: `+5,725` / `+640`), eliminating the artificial P10 trough that had inflated raw `+0.1`-offset Moderna `P90/P10` to `34.55x` under `COVID19`-only. Because CDC FOIA lot shipments supply only doses shipped (not recipient demographics), these `R²` figures quantify in-sample variance explained by VAERS reporter demographics and deployment timing rather than direct recipient-population standardization.

---

For the serious-report models the unadjusted and adjusted R² are 0.9461 and 0.9379 for Pfizer, and 0.8298 and 0.8132 for Moderna. Adjustment uses the weighted design rank including month indicators. The `pct_female` denominator includes unknown sex. The symptom lookup retains three `parse_failed` rows as missing extractions.

## 2. Triple-Bridge Active v-safe Surveillance Summary

| Bridge | Design & Sample Size | Unadjusted Association | Confounder-Adjusted Association |
|---|---|---|---|
| **Bridge A** *(All exact-age tiers)* | 1:1 State + Age-compatible v-safe ↔ VAERS linkage (`19,716` pairs / `15,951` people w/ canonical lot; `13,015` w/ anchored `80–400d` post-`vax_date` check-ins & lot `>= 50` rpts; `11,367` w/ v-safe `AGE_AT_VX`; true **LOO** union serious rate) | Q4 vs Q1 LOO lot seriousness (`N = 13,015`): `+14.56 pp` 3–12m impact (`72.24%` vs `57.68%`), `+12.21 pp` care (`57.02%` vs `44.81%`); raw impact `r = +0.1118` (`N = 13,015` all tiers, `p < 1e-36`) / `r = +0.0571` (`N = 11,367` w/ measured v-safe `AGE_AT_VX`, `p ≈ 1.1e-9`) | Controlling for `AGE_AT_VX + Age² + Sex + Month + Mfr` (`N = 11,367`): Impact **`r = -0.0005 (p = 0.954)`**, Care **`r = -0.0018 (p = 0.851)`** |
| **Bridge A** *(Strict `exact_0yr` subset)* | Subset with exact `0`-year match between v-safe `AGE_AT_VX` and VAERS `AGE_YRS` (`10,493` pairs; `7,662` w/ anchored `80–400d` follow-up & lot `>= 50` rpts) | Raw impact `r = +0.0264 (p = 0.021)`, care `r = +0.0169 (p = 0.140)` | Adjusted (`N = 7,662`): Impact **`r = -0.0067 (p = 0.560)`**, Care **`r = -0.0018 (p = 0.873)`** *(also non-significant in `within_1yr` `N = 3,705`, model `p > 0.30` (care CR1 `p = 0.263`), and `age_missing` `N = 1,639`, `p > 0.64`)* |
| **Bridge B** | Leave-One-State-Out (`LOSO`) unified-VAERS-policy lot hosp rate vs v-safe Dose-1 Day 0–7 check-ins (`6,711,277` people, `2,077` State×Week cells) | Pfizer Hosp `rho = +0.1470 (p = 1e-6)`; Moderna Hosp `rho = +0.0665 (p = 0.039)` | `State + Calendar-Week` FE: Pfizer Hosp **`r = -0.0110 (p = 0.726)`**, ER+ `r = +0.0162 (p = 0.606)`; Moderna Hosp **`r = +0.0005 (p = 0.987)`**, ER+ `r = +0.0171 (p = 0.612)` |
| **Bridge C** | CDC FOIA dated Moderna `ZIP3 × Week` lot shipments vs v-safe Dose-1 Day 0–7 check-ins (`3,128,311` people, `10,637` cells, 0–14d shelf lag) | Raw ER+ `rho = +0.0275 (p = 0.0046)`, Hosp `rho = +0.0351 (p = 0.0003)` | `ZIP3 + Calendar-Week` FE: ER+ **`r = -0.0092 (p = 0.365)`**, Hosp **`r = -0.0194 (p = 0.055)`** |

The adjusted columns use Frisch–Waugh–Lovell projections with equal weights for Bridge A and cell population weights for B and C. We correlate residuals after multiplying each by the square root of its weight, using their normalized inner product. The two-sided model test uses `N − rank(Z) − 1` degrees of freedom. The table below reports CR1 standard errors for the slope in outcome units per exposure unit. Each clustered test uses a t reference with one fewer degree of freedom than the number of clusters.

| Sample | Outcome | Model df | Clusters | Slope | Cluster SE | Cluster p |
|---|---|---:|---:|---:|---:|---:|
| A · all_with_exact_age_0_and_1yr (lot) | impact | 11342 | 434 | -0.0048876 | 0.087906 | 0.9557 |
| A · all_with_exact_age_0_and_1yr (lot) | care | 11342 | 434 | -0.018187 | 0.097577 | 0.8522 |
| A · strict_exact_0yr_only (lot) | impact | 7638 | 404 | -0.059065 | 0.11823 | 0.6177 |
| A · strict_exact_0yr_only (lot) | care | 7638 | 404 | -0.01964 | 0.1323 | 0.8821 |
| A · within_1yr_only (lot) | impact | 3681 | 373 | -0.005849 | 0.15565 | 0.9700 |
| A · within_1yr_only (lot) | care | 3681 | 373 | -0.17498 | 0.15621 | 0.2634 |
| A · age_missing_using_vaers_age (lot) | impact | 1626 | 160 | 0.024391 | 0.24522 | 0.9209 |
| A · age_missing_using_vaers_age (lot) | care | 1626 | 160 | -0.064813 | 0.16097 | 0.6877 |
| B · Pfizer-BioNTech (state) | er_plus | 1016 | 51 | 0.001643 | 0.0027935 | 0.5591 |
| B · Pfizer-BioNTech (state) | hosp | 1016 | 51 | -0.00042688 | 0.0010856 | 0.6958 |
| B · Moderna (state) | er_plus | 879 | 52 | 0.0026575 | 0.0047069 | 0.5748 |
| B · Moderna (state) | hosp | 879 | 52 | 3.6685e-05 | 0.0019231 | 0.9849 |
| C · Moderna (ZIP3) | er | 9794 | 814 | -7.4608e-06 | 8.8936e-06 | 0.4018 |
| C · Moderna (ZIP3) | hosp | 9794 | 814 | -6.8199e-06 | 3.4902e-06 | 0.0510 |

The 13,015 follow-up records include 11,367 age matches within one year, 1,639 missing v-safe age and 9 missing VAERS age (`age_missing_in_vaers`). The aggregate JSON retains full raw p-values. The Parquet summary rounds them to six decimals.

For Bridge C hospitalization, the OLS CR1 correction counts all fitted fixed effects (residual df 9,794, cluster p = 0.0510). Treating ZIP3 effects as nested within clusters gives df 10,607 and p = 0.0423. The shipping window uses national lot rates and includes three Monday-truncated weeks at lags of 0, 7 and 14 days.

Bridge A starts with phone-assisted VAERS filings that could be linked to v-safe. The follow-up analysis further conditions on retention through at least one check-in on days 80–400. Severity and reporting behavior may both influence filing and retention. Conditioning on these shared consequences can induce collider bias. The estimates apply to the selected cohort and cannot establish population equivalence. We omit the precomputed Bridge A crosswalk so the warehouse does not distribute ready-made cross-system person links. Heuristic matching remains reproducible from the published CDC FOIA and VAERS variables.

---

## 3. Within-VAERS proportional reporting shares and exact-lot dispersion

We use reports from December 2020 through June 2022 (`2020-12`–`2022-06`). The 100,000 shipped-dose cutoff selects eligible lots. Expected counts sum the within-VAERS reporting share for each report's manufacturer, age band, sex and vaccination month. These shares describe the composition of submitted reports. They cannot estimate per-dose incidence.

| Narrow VAERS AESI (`Exp >= 1.5`) | Lots Tested | Observed Cases | Dispersion (`χ²/df`) | Homogeneity `p` | Bonferroni Outliers (`p < 0.01 & SMR >= 2.0`) |
|---|---:|---:|---:|---:|---:|
| `myo_pericarditis` | `337` | `2,989` | `1.36` | `1.20e-05` | **`0`** |
| `pulmonary_embolism` | `347` | `2,997` | `1.46` | `3.67e-08` | **`0`** |
| `deep_vein_thrombosis` | `306` | `1,819` | `1.44` | `6.24e-07` | **`0`** |
| `stroke_tia` | `369` | `4,075` | `1.39` | `8.44e-07` | **`0`** |
| `guillain_barre` | `149` | `317` | `1.03` | `0.396` | **`0`** |
| `bells_palsy` | `339` | `3,635` | `1.19` | `0.0086` | **`0`** |
| `anaphylaxis` | `264` | `1,599` | `1.19` | `0.0200` | **`0`** |
| `tinnitus` | `386` | `10,165` | `1.90` | `1.11e-23` | **`1`** (Moderna `078C21A`, `14` vs `3.32`, `SMR=4.22`, `p_bonf=0.004`) |

Seven of eight global tests reject homogeneity at 0.05 (χ²/df 1.19–1.90). The global test combines deviations across lots. A single-lot upper-tail Poisson test must clear a Bonferroni threshold across all tested lots for that term. Only the tinnitus lot above qualifies. Removing the SMR ≥ 2.0 cutoff adds **zero** lots with `p_bonf < 0.01`. Overdispersion can make nominal Poisson tails too small.

### Bridge A exact-lot cohort

We assign each of the 15,951 registrants one canonical lot, taking the earliest linked vaccination date and breaking ties by VAERS ID. People counts include all strict cases for each term. We test terms with at least 40 cases and at least five lots with expected count ≥ 0.5. Observed counts cover those lots only. Expected counts sum the manufacturer-specific case probabilities of their registrants, without adjustment for age, sex or month.

| Term | People | Lots tested | Observed | χ²/df | Asymptotic p | Poisson MC p | Conditional permutation p |
|---|---:|---:|---:|---:|---:|---:|---:|
| `syncope` | 223 | 165 | 130 | 1.074 | 0.2443 | 0.29547 | 0.20836 |
| `stroke` | 168 | 107 | 74 | 1.162 | 0.1224 | 0.19169 | 0.13376 |
| `blood_clots` | 154 | 95 | 63 | 1.345 | 0.0144 | 0.05726 | 0.02619 |
| `throat_swelling` | 154 | 88 | 61 | 0.983 | 0.5245 | 0.51312 | 0.46579 |
| `hearing_loss` | 124 | 50 | 25 | 0.681 | 0.9571 | 0.92647 | 0.93081 |
| `pulmonary_embolism` | 124 | 52 | 31 | 0.852 | 0.7637 | 0.70847 | 0.69930 |
| `miscarriage` | 90 | 25 | 11 | 1.010 | 0.4479 | 0.44803 | 0.42278 |
| `facial_paralysis` | 89 | 19 | 8 | 0.790 | 0.7141 | 0.67787 | 0.66579 |
| `heart_attack` | 76 | 7 | 1 | 0.626 | 0.7099 | 0.69959 | 0.69504 |
| `seizure` | 76 | 11 | 2 | 0.649 | 0.7727 | 0.75420 | 0.75414 |
| `anaphylaxis` | 65 | 5 | 5 | 4.126 | 0.0024 | 0.02716 | 0.02179 |
| `deep_vein_thrombosis` | 63 | 14 | 8 | 0.615 | 0.8443 | 0.84714 | 0.84433 |
| `vision_loss` | 61 | 9 | 5 | 1.077 | 0.3758 | 0.33220 | 0.30322 |

Sparse lots make the asymptotic χ² approximation unreliable, particularly for anaphylaxis. Each simulation uses 99,999 draws, seed 20261230 and a plus-one upper-tail estimate. The unconditional simulation draws independent Poisson counts at fixed fitted means. The conditional test permutes case labels within each manufacturer across all lots, preserving manufacturer totals and lot sizes. In the aggregate JSON, the last column of each manufacturer size vector pools the untested lots.

Only anaphylaxis crosses 0.05 under the Poisson model. For blood clots the 63 cases in 95 tested lots yield Poisson p = 0.05726. The conditional test gives nominal p < 0.05 for both terms. Neither test yields a result below the Bonferroni threshold of 0.05/13. These exploratory results cannot establish causation.

---

## 4. Czech Republic Person-Level National Registry Cross-Check (`NR-26-30`; Full Analysis in Report 4)

Filtering the `2024-01` Czech ÚZIS open registry strictly to **1 row per person** (`Infekce IS NULL OR Infekce = 1`, excluding `471,699` duplicate re-infection rows) yields `12,125,969` person records (`6,982,399` vaccinated: `5,586,684` Pfizer `CO01`, `526,434` Moderna `CO02`, `447,432` AstraZeneca `CO03`, `412,304` Janssen `CO04`; `556,076` all-cause deaths) and restricts primary models strictly to guaranteed **pre-vaccination covariates (`Birth Cohort × Sex × ISO-Week`)** (excluding post-positivity `DCCI`; see **Report 4** for full diagnostics):

1. **Rollout-Week Mortality Confounding:** Across 2021 rollout weeks (`>= 1,000` doses/wk), raw 52-week mortality per `1,000` ranged **`31.8x`** for Pfizer (`63.98` → `2.01`) and **`21.9x`** for Moderna (`114.58` → `5.23`). Strictly pre-vaccination recipient age structure (`mean_age + pct_70_79 + pct_80plus`) explains **`88.69%`** (Pfizer, `P90/P10: 21.65x → 3.44x`) and **`90.87%`** (Moderna, `11.52x → 2.44x`) of weekly mortality variance (`mean_age` alone: `71.81%` and `74.35%`).
2. **Strict Zero-Lookahead Landmark Week-8 Dose-1 Survivorship (`W9–W52` ACM):** Among mRNA Dose-1 recipients surviving past Week 8, comparing those with no Dose 2 by Week 8 against those who completed Dose 2 by Week 8 (`Birth Cohort × Sex × ISO-Week` matched) yields **`MH RR = 2.6325 (95% CI: 2.5426–2.7256)`** (`crude RR = 2.5477`) — a large selection gradient qualitatively consistent in direction and magnitude with Report 1's `2.63x` U.S. v-safe Day 0–7 hospitalization gradient *(across different endpoints and follow-up windows)*.
3. **Moderna (`CO02`) vs Pfizer (`CO01`) Exact-Matched All-Cause Mortality (`Birth Cohort × Sex × ISO-Week`):**
   - **52-week cumulative ACM:** Crude `RR = 2.0505` drops to Mantel-Haenszel adjusted **`RR = 1.2273 (95% CI: 1.2016–1.2535)`** (`525,504` Moderna / `5,503,227` Pfizer matched across `2,420` strata); **4-week ACM:** **`RR = 1.2391 (95% CI: 1.1365–1.3509)`**.
   - **Report 4 diagnostics:** This ratio decays monotonically by rollout wave to null (`Wave 1: 1.32x → Wave 2: 1.19x → Wave 3: 1.03x [0.97–1.10]`), sits in LPZ deaths without a retained-row ISIN `Umrti` marker (`1.25x` vs `0.91x` with a retained-row `Umrti` marker) across disjoint intervals through Year 2 (`W53–W104: 1.26x` all-cause / `1.27x` without `Umrti` marker), and disappears among prior-Moderna Dose-3 booster recipients (`0.98x [0.94–1.02]`), pointing strongly toward unmeasured delivery-channel/frailty confounding beyond age and sex.

---

## Reproducibility

From the [analysis repository](https://github.com/afterdose/analysis), run the following against a local copy of the [dataset](https://huggingface.co/datasets/afterdose/vsafe-vaers-mzcr).

```bash
python -m pip install -r requirements.txt
python validate/verify_reports.py --staging-dir /path/to/vsafe-vaers-mzcr
```

Place the reports repository beside analysis for the JSON checks and Monte Carlo replay. The verifier uses the aggregate Bridge A tables. The individual linkage
crosswalk is withheld. For the product-scope comparison, see the
[VAERS source inventory and sensitivity results](../tables/vaers_order_and_lot_sensitivity.json)
and [upstream instructions](https://github.com/afterdose/analysis/blob/main/PIPELINE.md).
