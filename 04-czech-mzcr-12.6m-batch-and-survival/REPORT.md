# Report 4: Rollout Confounding, Strict Landmark Dose-1 Survivorship, and Exact-Matched mRNA All-Cause Mortality in the Czech National Registry (`MZCR / ÚZIS NR-26-30`)

**Project:** Afterdose Pharmacovigilance Analysis
**Reproducible Code:** `afterdose/analysis` (`pipeline/ingest_and_analyze_czech_mzcr.py`, `pipeline/analyze_czech_report04.py`)
**Data Source & License:** Official Czech Republic Open Data — *Očkování, pozitivity, hospitalizace pro COVID-19, úmrtí, long covid a komorbidity u osob v ČR* (`Otevrena-data-NR-26-30-COVID-19-prehled-populace-2024-01.csv`, `12,597,668` total rows → **`12,125,969` person-level records** after excluding `471,699` re-infection rows; NZIP dataset `2135-covid-19-prehled-populace`, licensed **CC BY 4.0**; attribution: *Šanca O., Jarkovský J., Klimeš D., Zelinková H., Klika P., Benešová K., Mužík J., Komenda M., Dušek L., ÚZIS ČR / Ministerstvo zdravotnictví ČR*).

---

## Executive Summary

Reports 1–3 analyzed U.S. active surveillance (`v-safe`), passive reporting (`VAERS`), and federal lot-shipment denominators (`715.5M` doses). The Czech Ministry of Health / ÚZIS open-data registry (`NR-26-30`, `2024-01` release) enables an independent European population-scale mortality audit — provided two critical structural rules from the official ÚZIS methodology (`§§1.2–1.3` and fields `1, 2, 5, 51, 53`) are enforced: (a) **`ID` is a random row identifier, not a person identifier**, so multi-infection individuals appear on multiple rows (`Infekce = 1, 2, 3`) and must be filtered to **`Infekce IS NULL OR Infekce = 1`** to recover the true 1-row-per-person cohort (`12,125,969` records; `6,982,399` vaccinated persons; `556,076` all-cause deaths); and (b) **`DCCI` is measured at COVID-19 positivity (`DatumPozitivity`) and is identically `0` for all `3,746,902` never-positive mRNA recipients**, while `56.7%` (`1,341,562`) of positive mRNA recipients tested positive *after* Dose 1. Primary models therefore adjust **exclusively for guaranteed pre-vaccination covariates (`5-yr Birth Cohort × Sex × Exact ISO Vaccination Week`)**, evaluating `DCCI` only in a dedicated pre-vaccination prior-positive sensitivity cohort. We establish four core findings:

1. **Pre-Vaccination Age Structure Explains `88%–93%` of Weekly Mortality Variation Across 2021 Rollout Cohorts:** Because `NR-26-30` contains no vial lot identifiers, weekly rollout cohorts test how calendar-rollout demographics alone generate large mortality spreads. Across 2021 Dose-1 rollout weeks (`>= 1,000` doses/week), raw 52-week all-cause mortality varied **`31.8x`** for Pfizer (`CO01`: `63.98` vs `2.01` per `1,000`) and **`21.9x`** for Moderna (`CO02`: `114.58` vs `5.23` per `1,000`). Strictly pre-vaccination recipient age distribution (`mean_age + pct_70_79 + pct_80plus`, capturing Gompertz mortality curvature) explains **`88.69%`** of Pfizer weekly mortality variance (`P90/P10: 21.65x → 3.44x`), **`90.87%`** of Moderna (`11.52x → 2.44x`), **`88.19%`** of AstraZeneca (`2.24x → 1.42x`), and **`93.16%`** of Janssen (`2.42x → 1.23x`) — with linear `mean_age` alone explaining `71.81%` (Pfizer) and `74.35%` (Moderna).
2. **National-Scale Dose-1 Survivorship Selection & Landmark Bias Correction:** Among mRNA Dose-1 recipients surviving past Week 8, a naive future-informed ("ever received Dose 2") definition yields an inflated `MH RR = 4.21 (95% CI: 4.05–4.38)` due to post-landmark immortal-time leakage. Enforcing a **strict zero-lookahead landmark** (`Dose 2 <= Week 8` vs `no Dose 2 by Week 8`, exact-matched on `Birth Cohort × Sex × ISO-Week`) yields a stable **`MH RR = 2.6325 (95% CI: 2.5426–2.7256)`** (consistent across Landmark W6 `2.61x`, W8 `2.63x`, and W12 `2.39x`; Pfizer `2.66x`, Moderna `2.53x`). *(Note: this Czech Week 9–52 all-cause mortality gradient and Report 1's `2.63x` U.S. v-safe Day 0–7 reported hospitalization gradient measure different endpoints over different windows; their similar direction and magnitude provide a qualitative cross-system comparison of Dose-1 selection bias rather than replication of a single estimand.)* Without post-positivity `DCCI` collider bias, both **LPZ deaths with a retained-row ISIN `Umrti` marker (`2.18x, 1.79–2.65`)** and **LPZ deaths without a retained-row `Umrti` marker (`2.65x, 2.56–2.75`, representing `96.3%` of all dropout deaths)** are strongly elevated.
3. **Moderna (`CO02`) vs Pfizer (`CO01`) Exact-Matched All-Cause Mortality (`RR = 1.23`) Persists Across Every Disjoint Post-Vaccination Interval Through Year 2:** Matching `525,504` Moderna and `5,503,227` Pfizer Dose-1 recipients across `2,420` exact pre-vaccination `(Birth Cohort × Sex × ISO-Week)` strata reduces the crude 52-week mortality ratio from `2.0505` to **`MH RR = 1.2273 (95% CI: 1.2016–1.2535)`**. Evaluating **disjoint conditional-survivor intervals** (conditioning on survival to each interval's start) shows persistently elevated risk ratios across all intervals for both **all-cause LPZ deaths** (`W0–W4: 1.2391`, `W5–W12: 1.2678`, `W13–W52: 1.2238`, Year 2 `W53–W104: 1.2649`) and **LPZ deaths without a retained-row `Umrti` marker** (`W0–W4: 1.2963`, `W5–W12: 1.3040`, `W13–W52: 1.2416`, `W53–W104: 1.2660`), alongside slightly **lower mortality with a retained-row `Umrti` marker for Moderna (`0.9051, 95% CI: 0.8198–0.9994`)** and **`1.2495`** 52-week mortality without a retained-row `Umrti` marker.
4. **Wave-Decay & Dose-3 Booster Diagnostics Point Strongly Toward Unmeasured Delivery-Channel Confounding:** Stratifying Dose-1 Moderna vs Pfizer 52-week mortality by rollout wave shows monotonic decay to statistical null: **`Wave 1 Early (2021-W01..W12): RR = 1.3201 (1.2807–1.3606)`**, **`Wave 2 Mass (2021-W13..W26): 1.1896 (1.1504–1.2301)`**, and **`Wave 3 Late (2021-W27..2022-W26): 1.0317 (95% CI: 0.9692–1.0982)` (null)**. Restricting to the true pre-vaccination `DCCI` cohort (`positivity_week < dose1_week`) gives `1.1837 (1.1226–1.2481)`. At **Dose 3** (matched on `Birth Cohort × Sex × Prior Dose-1 Brand × Dose-3 Week`), overall Moderna vs Pfizer 52-week mortality falls to **`1.0560 (1.0317–1.0808)`** (`0–4w: 1.0644`, null) and disappears completely among prior-Moderna primary-series recipients (**`0.9806, 95% CI: 0.9385–1.0246`**).

---

## 1. Registry Unit-of-Observation Audit & `DCCI` Timing Verification

### A. Row-Level vs Person-Level Deduplication (ÚZIS Methodology §§1.2–1.3, Fields 1–2)
In `Otevrena-data-NR-26-30-COVID-19-prehled-populace-2024-01.csv`, ÚZIS assigns a random unique integer (`ID`) to every **row**, and individuals appear once per recorded COVID-19 infection (`Infekce = 1, 2, 3`) or once with `Infekce IS NULL` if never positive. Treating raw row `ID`s as people double-counts re-infected individuals:

| `Infekce` Sequence Value | Total Rows | Vaccinated Rows | All-Cause Death Rows | Inclusion in Person-Level Cohort |
|---|---:|---:|---:|---|
| `NULL` (never recorded positive) | `7,800,263` | `4,335,639` | `396,756` | **Included** (1 row/person) |
| `1` (first recorded infection) | `4,325,706` | `2,646,760` | `159,320` | **Included** (1 row/person) |
| `2` & `3` (duplicate re-infections) | `471,699` | `284,298` | `6,698` | **Excluded** (duplicate persons) |
| **Person-Level Cohort (`NULL` or `1`)** | **`12,125,969`** | **`6,982,399`** | **`556,076`** | **`10,506,165` with known `sex`** (`+1,619,804` unvax missing `sex`) |

### B. Why `DCCI` Cannot Be Used as a Population-Wide Baseline Covariate (Field 53 Audit)
Auditing `DCCI` against `DatumPozitivity` (`positivity_week`) and `Datum_Prvni_davka` (`dose1_week`) across all `6,113,118` mRNA Dose-1 persons (`CO01` + `CO02`) exposes severe post-treatment and structural missingness artifacts:

| `DCCI` Measurement Timing (`mRNA Dose-1 Persons`) | N Persons | Mean `DCCI` | % Ever Died | Covariate Validity |
|---|---:|---:|---:|---|
| Never recorded positive (`positivity_week IS NULL`) | `3,746,902` | **`0.0000`** | `4.18%` | **Invalid** (`DCCI` coded identically `0` for all never-positive persons) |
| Positive **after** Dose 1 (`positivity_week > dose1_week`) | `1,341,562` | `0.7776` | `2.87%` | **Post-treatment / collider** (measured after vaccination & requires survival to positivity) |
| Positive **same week** as Dose 1 | `2,651` | `0.7533` | `7.32%` | Ambiguous timing |
| Positive **before** Dose 1 (`positivity_week < dose1_week`) | `1,022,003` | `0.7204` | `2.80%` | **Valid pre-vaccination `DCCI`** (used in dedicated sensitivity check below) |

Conditioning on `DCCI` across the whole population erroneously collapses `3.75M` never-tested/never-positive individuals (including frail seniors who died without a positive COVID test) into `DCCI = 0` while conditioning on post-vaccination survival/infection for `1.34M` others. **All primary models below therefore adjust strictly for guaranteed pre-vaccination covariates (`Birth Cohort × Sex × ISO-Week`).**

### C. Baseline Demographics by Dose-1 Product & `Umrti` vs `DatumUmrtiLPZ` Field Audit (`N = 12,125,969`)

**Important field distinction (ÚZIS Fields 8 & 51):** `DatumUmrtiLPZ` (Field 51, mapped to `death_week`) records all-cause death week from the official Czech death-certificate registry (LPZ), whereas `Umrti` (Field 8, mapped to `covid_death_week`) is an ISIN infection-surveillance death-with-COVID marker — **not** an ICD-10 underlying cause-of-death classification. Across the `12,125,969` retained person rows (`Infekce IS NULL OR Infekce = 1`), `43,548` rows carry a non-null `Umrti` marker, including **`1,180` rows where `Umrti` disagrees with `DatumUmrtiLPZ`** (`827` with missing `DatumUmrtiLPZ` and `353` with a different week); an additional **`85` `Umrti` markers** sit on the `471,699` excluded re-infection rows (`Infekce >= 2`). All tables below therefore label stratifications descriptively as **LPZ deaths with vs without a retained-row ISIN `Umrti` marker** rather than ICD-10 cause of death.

| Dose-1 Product (`dose1_code`) | Unique Persons | Mean Age (2021) | % Aged `70+` | % Female *(known sex)* | Median Dose-1 Week | All-Cause LPZ Deaths | Retained-Row `Umrti` Marker Rows |
|---|---:|---:|---:|---:|---|---:|---:|
| **Pfizer-BioNTech (`CO01`)** | `5,586,684` | `48.2` | `13.5%` | `51.6%` | `2021-21` | `188,857` | `5,299` |
| **Moderna (`CO02`)** | `526,434` | `55.0` | `24.7%` | `52.7%` | `2021-20` | `35,223` | `827` |
| **AstraZeneca (`CO03`)** | `447,432` | `68.5` | `50.2%` | `55.7%` | `2021-13` | `50,012` | `1,888` |
| **Janssen (`CO04`)** | `412,304` | `46.3` | `8.5%` | `42.4%` | `2021-35` | `13,626` | `414` |
| **Other / Later Products** | `9,545` | `44.7` | `11.6%` | `52.7%` | `2022-23` | `210` | `1` |
| **Unvaccinated Records** | `5,143,570` | `30.5` | `4.6%` | `49.7%` | — | `268,148` | `35,119` |
| **Total Person-Level Cohort** | **`12,125,969`** | — | — | — | — | **`556,076`** | **`43,548`** |

Compared to Pfizer (`CO01`), Moderna (`CO02`) recipients averaged **`+6.8` years older (`55.0` vs `48.2`)** and were nearly **twice as likely to be aged `70+` (`24.7%` vs `13.5%`)**; AstraZeneca (`CO03`) recipients averaged **`68.5` years (`50.2%` aged `70+`)**.

---

## 2. Rollout-Week Mortality Confounding (`2021-W01` to `2021-W40`, Pre-Vaccination Age Only)

Because `NR-26-30` (`2024-01`) records vaccine product (`CO01`–`CO04`) and ISO vaccination week (`YYYY-WW`) rather than individual vial batch numbers (`Šarže`), weekly cohorts quantify the population-wide demographic confounding mechanism underlying raw early-vs-late batch mortality spreads. Because mortality rises exponentially with age (Gompertz curvature) and early 2021 cohorts mixed younger hospital healthcare staff with `80+` nursing-home residents, we report weighted least-squares `R²` on `log(deaths_52w_per_1000 + 0.1)` using both linear `mean_age` alone and full pre-vaccination age-tail structure (`mean_age + pct_70_79 + pct_80plus`):

| Product (`2021-W01..W40`, `>= 1k` doses/wk) | Weeks | Peak / Min 52w Deaths per `1,000` | Raw `Max / Min` | Raw `P90 / P10` | Age-Structure Adjusted `P90 / P10` | `R²` (`mean_age` only) | **`R²` (`Age Structure`)** |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Pfizer-BioNTech (`CO01`)** | `40` | `63.98` / `2.01` | `31.8x` | `21.65x` | **`3.44x`** | `0.7181` | **`0.8869`** |
| **Moderna (`CO02`)** | `39` | `114.58` / `5.23` | `21.9x` | `11.52x` | **`2.44x`** | `0.7435` | **`0.9087`** |
| **AstraZeneca (`CO03`)** | `18` | `75.58` / `20.88` | `3.6x` | `2.24x` | **`1.42x`** | `0.2525` | **`0.8819`** |
| **Janssen (`CO04`)** | `24` | `24.73` / `8.46` | `2.9x` | `2.42x` | **`1.23x`** | `0.7642` | **`0.9316`** |

### Rollout-Phase Demographics & Mortality Trajectory (`CO01` Pfizer vs `CO02` Moderna)

| Product | 2021 Rollout Phase | N Persons | Mean Age | 52w Deaths | 52w Deaths / `1,000` |
|---|---|---:|---:|---:|---:|
| **Pfizer (`CO01`)** | Phase 1A (`2021-W01..W08`) | `352,911` | `66.5` | `16,645` | `47.16` |
| **Pfizer (`CO01`)** | Phase 1B (`2021-W09..W16`) | `993,236` | `64.7` | `17,024` | `17.14` |
| **Pfizer (`CO01`)** | Phase 2 (`2021-W17..W24`) | `2,538,359` | `49.3` | `10,677` | `4.21` |
| **Pfizer (`CO01`)** | Phase 3 (`2021-W25..W40`) | `1,065,186` | `32.8` | `3,612` | `3.39` |
| **Moderna (`CO02`)** | Phase 1A (`2021-W01..W08`) | `31,513` | `71.8` | `2,621` | `83.17` |
| **Moderna (`CO02`)** | Phase 1B (`2021-W09..W16`) | `164,590` | `66.0` | `4,039` | `24.54` |
| **Moderna (`CO02`)** | Phase 2 (`2021-W17..W24`) | `207,799` | `51.6` | `2,273` | `10.94` |
| **Moderna (`CO02`)** | Phase 3 (`2021-W25..W40`) | `67,973` | `41.6` | `580` | `8.53` |

---

## 3. Dose-1 Survivorship Selection & Strict Zero-Lookahead Landmark Audit

We restrict to mRNA Dose-1 persons (`CO01` or `CO02`, `2021-W01` to `2022-W12`) alive past a fixed landmark week `L` and compare subsequent `W(L+1)–W52` mortality via exact Mantel-Haenszel matching on `(5-yr Birth Cohort × Sex × ISO Dose-1 Week)`. Comparing a future-informed ("ever received Dose 2") rule against a **strict zero-lookahead landmark** (`Dose 2 <= Week L` vs `no Dose 2 by Week L`, using only information known at `t <= L`) quantifies and removes post-landmark immortal-time leakage:

| Landmark (`L`) & Follow-Up | Exposure Definition | No-D2 `N` (Deaths) | Continued `N` (Deaths) | Crude RR | **Exact MH RR (95% CI)** |
|---|---|---:|---:|---:|---:|
| **Week 6** (`W7–W52`) | Ever Dose 2 *(future-informed — biased)* | `69,409` (`2,548`) | `5,963,410` (`52,686`) | `4.1551` | `4.7864` (`4.6235–4.9551`) |
| **Week 6** (`W7–W52`) | **Strict Landmark (`D2 <= W6`)** | `235,301` (`4,392`) | `5,835,644` (`51,656`) | `2.1087` | **`2.6124` (`2.5381–2.6890`)** |
| **Week 8** (`W9–W52`) | Ever Dose 2 *(future-informed — biased)* | `68,905` (`2,045`) | `5,959,928` (`51,003`) | `3.4681` | `4.2142` (`4.0507–4.3844`) |
| **Week 8** (`W9–W52`) | **Strict Landmark (`D2 <= W8`)** | `134,677` (`2,946`) | `5,933,159` (`50,942`) | `2.5477` | **`2.6325` (`2.5426–2.7256`)** |
| **Week 12** (`W13–W52`) | Ever Dose 2 *(future-informed — biased)* | `68,348` (`1,488`) | `5,949,853` (`47,162`) | `2.7466` | `3.5565` (`3.3906–3.7306`) |
| **Week 12** (`W13–W52`) | **Strict Landmark (`D2 <= W12`)** | `101,117` (`1,922`) | `5,961,298` (`47,757`) | `2.3726` | **`2.3932` (`2.2919–2.4990`)** |

### Stratified Strict Landmark Week-8 Survivorship (`W9–W52`, Zero Lookahead, Pre-Vaccination Strata Only)

| Stratum (`No D2 <= W8` vs `D2 <= W8`) | No-D2 `N` (Deaths) | Continued `N` (Deaths) | Crude RR | **Exact MH RR (95% CI)** |
|---|---:|---:|---:|---:|
| **All-Cause LPZ Mortality (Overall)** | `134,677` (`2,946`) | `5,933,159` (`50,942`) | `2.5477` | **`2.6325` (`2.5426–2.7256`)** |
| **LPZ Deaths With Retained-Row `Umrti` Marker** | `134,677` (`108`) | `5,933,159` (`2,507`) | `1.8979` | **`2.1799` (`1.7940–2.6489`)** |
| **LPZ Deaths Without Retained-Row `Umrti` Marker (`96.3%` of dropout deaths)** | `134,677` (`2,838`) | `5,933,159` (`48,435`) | `2.5813` | **`2.6535` (`2.5608–2.7495`)** |
| Product: Pfizer (`CO01`) | `121,168` (`2,449`) | `5,423,149` (`42,659`) | `2.5695` | `2.6590` (`2.5594–2.7625`) |
| Product: Moderna (`CO02`) | `13,490` (`496`) | `502,316` (`7,856`) | `2.3510` | `2.5281` (`2.3204–2.7543`) |
| Age `< 50` | `94,188` (`186`) | `3,271,110` (`2,167`) | `2.9809` | `2.9743` (`2.5501–3.4691`) |
| Age `50–69` | `26,133` (`784`) | `1,799,936` (`12,360`) | `4.3688` | `3.5156` (`3.2715–3.7778`) |
| Age `70–79` | `9,233` (`950`) | `625,258` (`16,017`) | `4.0166` | `3.2198` (`3.0253–3.4268`) |
| Age `80+` | `5,123` (`1,026`) | `236,855` (`20,398`) | `2.3255` | `1.8990` (`1.7960–2.0079`) |

**Epidemiological significance:** Removing post-landmark lookahead (`4.21x → 2.63x`) and omitting post-positivity `DCCI` collider conditioning reveals two simultaneous effects: incomplete 1-dose recipients experience `2.18x` higher LPZ mortality with a retained-row `Umrti` marker **and** `2.65x` higher LPZ mortality without a retained-row `Umrti` marker (`2,838` of `2,946` deaths), documenting a substantial healthy-vaccinee / acute-deterioration selection barrier between doses. While Czech Week 9–52 all-cause mortality (`2.63x`) and Report 1's U.S. v-safe Day 0–7 reported hospitalization (`2.63x`) measure distinct outcomes over different time windows, both systems independently demonstrate strong selection separating Dose-1 dropouts from two-dose completers.

---

## 4. Moderna (`CO02`) vs Pfizer (`CO01`) Exact-Matched Mortality & Confounding Diagnostics

We match `525,504` Moderna and `5,503,227` Pfizer Dose-1 persons (`2021-W01` to `2022-W26`) across `2,420` exact pre-vaccination `(5-yr Birth Cohort × Sex × ISO Dose-1 Week)` strata and evaluate **disjoint conditional-survivor intervals**, cumulative windows, rollout waves, true pre-vaccination `DCCI`, and Dose-3 booster switching.

We measure elapsed weeks between ISO Mondays, including week 53. In the Dose-1 comparison window, 208 records place death before vaccination (179 Pfizer and 29 Moderna). We exclude these from the initial risk set. Of these, 205 were in matched strata (176 Pfizer and 29 Moderna). At week 5, one more Pfizer survivor leaves the comparison because the stratum has no surviving Moderna recipient. We require both products to remain represented at each interval start.

### A. Disjoint Conditional-Survivor Intervals & Cumulative Windows (`2,420` Pre-Vaccination Strata)

Each disjoint interval conditions strictly on individuals alive entering that interval (`n_at_w5`, `n_at_w13`, `n_at_w53`), avoiding cumulative-window overlap:

| Interval / Outcome | Moderna `CO02` At-Risk (Deaths) | Pfizer `CO01` At-Risk (Deaths) | Crude RR | **Exact MH RR (95% CI)** |
|---|---:|---:|---:|---:|
| **Disjoint `W0–W4` All-Cause LPZ ACM** | `525,504` (`672`) | `5,503,227` (`3,493`) | `2.0147` | **`1.2391` (`1.1365–1.3509`)** |
| **Disjoint `W5–W12` All-Cause LPZ ACM** *(alive at W5)* | `524,832` (`1,367`) | `5,499,733` (`6,779`) | `2.1131` | **`1.2678` (`1.1939–1.3463`)** |
| **Disjoint `W13–W52` All-Cause LPZ ACM** *(alive at W13)* | `523,465` (`8,123`) | `5,492,929` (`41,617`) | `2.0482` | **`1.2238` (`1.1949–1.2534`)** |
| **Disjoint Year 2 `W53–W104` All-Cause LPZ ACM** *(alive at W53)* | `515,336` (`11,322`) | `5,451,189` (`58,209`) | `2.0575` | **`1.2649` (`1.2399–1.2905`)** |
| **Disjoint `W0–W4` Without Retained `Umrti` Marker** | `525,504` (`557`) | `5,503,227` (`2,733`) | `2.1343` | **`1.2963` (`1.1784–1.4259`)** |
| **Disjoint `W5–W12` Without Retained `Umrti` Marker** *(alive at W5)* | `524,832` (`1,331`) | `5,499,733` (`6,369`) | `2.1899` | **`1.3040` (`1.2268–1.3861`)** |
| **Disjoint `W13–W52` Without Retained `Umrti` Marker** *(alive at W13)* | `523,465` (`7,782`) | `5,492,929` (`39,458`) | `2.0695` | **`1.2416` (`1.2117–1.2723`)** |
| **Disjoint Year 2 `W53–W104` Without Retained `Umrti` Marker** *(alive at W53)* | `515,336` (`11,091`) | `5,451,189` (`56,943`) | `2.0603` | **`1.2660` (`1.2407–1.2919`)** |
| Cumulative `0–52` Weeks All-Cause LPZ ACM | `525,504` (`10,162`) | `5,503,227` (`51,898`) | `2.0505` | `1.2273` (`1.2016–1.2535`) |
| Cumulative `0–104` Weeks All-Cause LPZ ACM | `525,504` (`21,486`) | `5,503,227` (`110,150`) | `2.0427` | `1.2370` (`1.2199–1.2543`) |
| Cumulative `0–52` Weeks **With Retained `Umrti` Marker** | `525,504` (`492`) | `5,503,227` (`3,330`) | `1.5473` | **`0.9051` (`0.8198–0.9994`)** *(lower)* |
| Cumulative `0–52` Weeks **Without Retained `Umrti` Marker** | `525,504` (`9,670`) | `5,503,227` (`48,568`) | `2.0851` | **`1.2495` (`1.2226–1.2770`)** |

### B. Stratification by Age Group, Rollout Wave & True Pre-Vaccination `DCCI` (`0–52` Weeks ACM)

| Subgroup | Moderna `CO02` `N` (Deaths) | Pfizer `CO01` `N` (Deaths) | Crude RR | **Exact MH RR (95% CI)** |
|---|---:|---:|---:|---:|
| Age `< 50` | `228,250` (`288`) | `3,097,155` (`2,393`) | `1.6331` | `1.2840` (`1.1324–1.4558`) |
| Age `50–64` | `116,001` (`1,022`) | `1,245,424` (`6,954`) | `1.5779` | `1.2429` (`1.1619–1.3295`) |
| Age `65–74` | `108,866` (`2,688`) | `736,148` (`13,370`) | `1.3595` | `1.2266` (`1.1761–1.2793`) |
| Age `75–84` | `56,762` (`3,394`) | `338,721` (`16,656`) | `1.2160` | `1.2587` (`1.2134–1.3058`) |
| Age `85+` | `15,625` (`2,770`) | `85,779` (`12,525`) | `1.2141` | `1.1768` (`1.1318–1.2237`) |
| **Wave 1 Early (`2021-W01..W12`)** | `113,645` (`4,747`) | `788,612` (`25,596`) | `1.2869` | **`1.3201` (`1.2807–1.3606`)** |
| **Wave 2 Mass (`2021-W13..W26`)** | `313,359` (`4,390`) | `3,376,769` (`18,983`) | `2.4921` | **`1.1896` (`1.1504–1.2301`)** |
| **Wave 3 Late (`2021-W27..2022-W26`)** | `98,500` (`1,025`) | `1,337,846` (`7,319`) | `1.9021` | **`1.0317` (`0.9692–1.0982`)** *(null)* |
| **Pre-Vax Positive Subset (matched w/ true pre-vax `DCCI`)** | `84,557` (`1,618`) | `903,217` (`6,841`) | `2.5264` | **`1.1837` (`1.1226–1.2481`)** |

### C. Dose-3 Booster Sensitivity Check (`2021-W38` to `2022-W26`, Pre-Booster Covariates Only)

We exclude deaths recorded before the booster and apply exact Mantel-Haenszel matching on `(5-yr Birth Cohort × Sex × Prior Dose-1 Brand × Exact ISO Dose-3 Week)` across `4,417` strata:

| Dose-3 Comparison (`CO02` vs `CO01`) | Moderna `CO02` `N` (Deaths) | Pfizer `CO01` `N` (Deaths) | Crude RR | **Exact MH RR (95% CI)** |
|---|---:|---:|---:|---:|
| **Overall Dose-3 (`0–52` Weeks ACM)** | `560,593` (`9,799`) | `3,673,177` (`50,622`) | `1.2683` | **`1.0560` (`1.0317–1.0808`)** |
| Overall Dose-3 (`0–4` Weeks ACM) | `560,593` (`546`) | `3,673,177` (`2,789`) | `1.2827` | **`1.0644` (`0.9642–1.1750`)** *(null)* |
| Among Prior Pfizer `CO01` Dose-1 Persons (`0–52w`) | `249,846` (`2,627`) | `3,115,231` (`36,964`) | `0.8861` | `1.1371` (`1.0945–1.1813`) |
| **Among Prior Moderna `CO02` Dose-1 Persons (`0–52w`)** | `191,133` (`4,155`) | `148,410` (`3,499`) | `0.9221` | **`0.9806` (`0.9385–1.0246`)** *(null)* |

### Synthesis of the Moderna vs Pfizer Diagnostic Pattern

1. **Persistently elevated disjoint interval risk ratios through Year 2** for both **all-cause LPZ deaths** (`W0–W4: 1.24`, `W5–W12: 1.27`, `W13–W52: 1.22`, `W53–W104: 1.26`) and **LPZ deaths without a retained-row `Umrti` marker** (`W0–W4: 1.30`, `W5–W12: 1.30`, `W13–W52: 1.24`, `W53–W104: 1.27`), paired with slightly **lower mortality with a retained-row `Umrti` marker (`0.91`, 95% CI `0.82–1.00`)** for Moderna. An acute post-vaccination toxicity mechanism would peak early and attenuate, whereas a flat multi-year conditional risk ratio through Weeks `53–104` is the textbook signature of persistent unmeasured baseline frailty differences.
2. **Monotonic wave decay to statistical null:** Within the exact same products, the adjusted ratio declines monotonically from **`1.32`** in Wave 1 (constrained supply; Pfizer deployed heavily to hospital healthcare workers alongside seniors, Moderna channeled to GP/regional/homebound cohorts) to **`1.19`** in Wave 2 and **`1.03` (`95% CI: 0.97–1.10`, null)** in Wave 3 when supply normalized.
3. **Dose-3 attenuation & prior-Moderna null (`0.98`):** Conditioning on individuals who already entered the Moderna primary-series delivery channel eliminates any Moderna booster excess (`RR = 0.9806, 95% CI: 0.9385–1.0246`). (Moderna boosters used a `50 µg` half-dose vs `100 µg` primary dose, so observational data cannot separate reduced channel selection from booster dose reduction.)
4. **Honest scientific boundary:** While disjoint Year-2 persistence, wave decay to null, and prior-Moderna Dose-3 null point strongly toward unmeasured clinic/regional/frailty confounding, `NR-26-30` lacks clinic venue, region, baseline comorbidity for uninfected persons, and ICD-10 cause of death; observational registry data therefore **cannot prove causality nor definitively rule out a small residual product difference** during early high-dose deployment.

---

## 5. Methodological Limitations

1. **No vial-level lot numbers in `NR-26-30`:** The public `2024-01` population table records vaccine product (`CO01`–`CO04`) and ISO week (`YYYY-WW`), not vial batch numbers (`Šarže`).
2. **Unmeasured confounders absent from open data:** `NR-26-30` omits region (`Kraj`), urban/rural residence, vaccination venue (hospital mass clinic vs GP vs mobile nursing-home team), socioeconomic status, baseline comorbidity for never-positive individuals, and ICD-10 cause-of-death codes.
3. **Administrative unvaccinated rows:** `1,619,804` unvaccinated rows lack `sex` (driving `12.13M` person rows above Czechia's `~10.5M` known-sex population). All comparative analyses restrict to **vaccinated-vs-vaccinated** cohorts (`0` missing `sex`).
4. **ISO-week arithmetic precision:** Cohort week differences use `YYYY * 52 + WW` across `2021-W01` to `2022-W26` (plus 52–104 week follow-up through `2024-W26`); because `2021`–`2024` each contain exactly 52 ISO weeks, week-index subtraction is exact across the analytic window.

---

## Reproducibility

From the analysis repository with the dataset downloaded locally, run

```bash
python validate/verify_reports.py --staging-dir /path/to/vsafe-vaers-mzcr
python pipeline/analyze_czech_report04.py --parquet /path/to/vsafe-vaers-mzcr/tables/czech_mzcr_population_2024_01.parquet
python pipeline/ingest_and_analyze_czech_mzcr.py --parquet /path/to/vsafe-vaers-mzcr/tables/czech_mzcr_population_2024_01.parquet
```

Afterdose renamed columns in English and converted the ÚZIS ČR / MZ ČR source CSV to Parquet under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Verified machine-readable outputs are stored in `reports/tables/czech_mzcr_report04_metrics.json` and `reports/tables/czech_mzcr_analysis_summary.json`.
