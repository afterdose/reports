# Report 2: Person-Level Free-Text Adjudication of Serious Adverse Event Mentions, CDC MedDRA Coding Gaps, and Record-Linkage Audit in v-safe

**Project:** Afterdose Pharmacovigilance Analysis
**Reproducible Code:** `afterdose/analysis` (`pipeline/finalize_aesi_adjudication.py`, `pipeline/reextract_truncated_500.py`, `pipeline/audit_openvsafe_and_bridges.py`)
**Data Sources:** Public CDC FOIA releases — `7,096,111` Redacted Free-Text Entries (`4,365,859` distinct lower-trimmed texts), All 3 CDC MedDRA Coding Releases (`2021-09`, `2023-04`, `2024-11` = `30,987,860` codes), Call Center (`23-00925`, `23-00926`), and VAERS (`covid_data.parquet`)

---

## Executive Summary

Public v-safe dashboards such as `openvsafe.org` (`v1.15.0`) provide valuable public access to FOIA releases, but rely heavily on CDC's `ACTIVE = 'YES'` MedDRA coding for Adverse Events of Special Interest (AESIs) and use 5-year age bands with tie-break-only state matching for VAERS linkage. Using an audited, untruncated 3-model free-text adjudication pipeline (`gpt-6-luna`, `deepseek-v4.1-flash`, `claude-opus-4-6`) joined back to `REGISTRANT_CODE`, we establish four empirical findings:

1. **Aggregate Death-Total Proximity (`0.76%` Difference in Totals):** Without accessing OpenVSafe's internal case list, our blinded `claude-opus-4-6` free-text review identifies **`1,564` unique registrants (`1,965` entries)** with death mentions — within `12` people (`0.76%`) of OpenVSafe's published manual-review total (`1,576` people / `1,986` entries), bracketed by our 3-model strict-to-inclusive consensus range (`1,383–1,650` people). *(Note: `0.76%` compares aggregate totals only; person-level overlap with OpenVSafe's internal list was not measured.)*
2. **Model-Identified Free-Text AESI Mentions Absent from CDC `2024-11` Active MedDRA:** Comparing our strict 3-model confirmed registrant sets against CDC's newest `2024-11` `ACTIVE = 'YES'` MedDRA release identifies substantial sets of **model-identified free-text mentions** not captured under the corresponding active MedDRA Preferred Terms — including **`253` myocarditis mentions (`+43.4%` vs `583` active MedDRA; applying the `61.5%` text-level model-reviewer agreement rate strictly to the `534` `auto_rule`-only registrants yields a sensitivity estimate of `577` people overall)**, **`486` pericarditis (`+42.2%`)**, **`88` Guillain-Barré syndrome (`+29.4%`)**, **`422` DVT (`+20.8%`)**, **`480` seizure (`+14.8%`)**, **`856` stroke/TIA (`+13.4%`)**, and **`352` pulmonary embolism (`+11.0%`)**. Because free-text entries are self-reported and adjudicated by LLMs rather than clinical chart review, these represent **model-identified mentions**, not clinically confirmed diagnoses.
3. **CDC MedDRA deactivations.** Across three releases CDC recorded 460,944 inactive codes. For the 13 AESIs in Table 2, **110 distinct registrants** had a strict free-text mention, an inactive preferred term and no active term in the same group in November 2024. The breakdown is `syncope` 43, `stroke` 18, `seizure` 14, `facial_paralysis` 13, `anaphylaxis` 6, `deep_vein_thrombosis` 4, `heart_attack` 4, `miscarriage` 4, `guillain_barre` 2, `pulmonary_embolism` 1, `pericarditis` 1, `myocarditis` 0 and `death` 0.
4. **Exact Integer Ages in Call-Center FOIA Files (`795,381` People) & VAERS Matcher Collision Audit:** While v-safe's consolidated vaccination file reports 5-year age bands, the union of both lossless `cp1252`-parsed Call Center FOIA tables (`23-00926` & `23-00925`) contains digit-only integer `AGE_AT_VX` (`0–108`) across `1,907,685` rows (`795,381` distinct registrants). Auditing naive VAERS matching (`VaxDate + Manufacturer + Dose + Sex + 5-yr AgeBand + 0–3d CallLag`, using State only as a tie-breaker under the unified 1-row-per-`VAERS_ID` policy on the refreshed `2026-12-04` `COVID19` + `COVID19-2` VAERS snapshot) reveals **`13.43%` (`2,289 / 17,040`) of "unique" matches disagree on US State** and **`6.00%` (`901 / 15,028`) disagree on exact `AGE_AT_VX` by `>= 2` years**.

---

## 1. Decision Rubric, Model Versions, Audit Sampling & Independent Recount Basis

### Adjudication Architecture (`pipeline/finalize_aesi_adjudication.py`)
- **Candidate pool:** `88,792` `(text_sha256, term)` candidate pairs across `19` serious AESI target terms from the normalized free-text corpus (`adjudications.jsonl`), evaluated by deterministic regex rules (`auto_confirm`, `auto_reclassify`, `hierarchy_demoted`) or routed (`adjudicate`) to a three-model panel:
  - Panel models: `openai/gpt-6-luna` (`48,042` verdicts), `deepseek/deepseek-v4.1-flash` (`47,708` valid verdicts from `48,035` raw responses, with `327` API or parse errors mapped to `NULL`), and `claude-opus-4-6` (two-pass + QA, `3,190` death reviews, `3,390` disagreement tie-breaks, `1,050` stratified auto-confirm audit reviews).
- **Decision provenance (`verdict_source`):** Model verdicts are never stored in a `human_verdict` column. Every one of the `88,792` candidate pairs carries its exact decision source:
  - `auto_rule` (`39,700` rows; `39,211` strict): deterministic regex rules (`auto_confirm`, `auto_reclassify`, `hierarchy_demoted`).
  - `dual_llm_consensus` (`35,921` rows; `18,436` strict): **exact 2-model agreement** between `gpt-6-luna` and `deepseek-v4.1-flash` (both models voted and returned identical verdicts; `0` non-matching rows).
  - `opus_4_6_tiebreak` (`3,090` rows; `2,088` strict): 2-of-3 panel consensus resolved by `claude-opus-4-6` on held Luna-vs-DeepSeek disagreements.
  - `opus_4_6_death_consensus` (`3,059` rows; `1,623` strict): death reviews requiring `claude-opus-4-6` plus `>= 1` independent model.
  - `opus_4_6_audit` (`1,050` rows; `931` strict): stratified auto-confirm audit reviews (`931/931` confirmed reviews have verified substring evidence spans in `evidence_span_verified = true`).
  - `single_llm_fallback` (`301` rows; **`89` strict**): rows where only one of Luna/DeepSeek recorded a vote (`89` span-verified confirmations).
  - `dual_llm_disagreement_nonconfirmed` (`5,240` rows; **`42` strict**): neither model voted `confirmed`. Here `gpt-6-luna` is the primary tie-breaker. Among 423 `blood_clots` pairs where Luna voted `reclassify` and DeepSeek voted `not_event` or `uncertain`, 42 had structured PE/DVT targets and were promoted (39 and 3, respectively). In the reverse direction, 0 of 439 were promoted. The `Excl. Fallback / Disagr.` column removes these promotions while retaining any independent qualifying decisions.
  - `three_way_split` (`431` rows; `0` strict): deadlocked 1-1-1 splits, 1-vs-2 death disagreements, or missing-span confirmations routed conservatively to `uncertain`.
- **Primary strict rule & excluding-fallback/disagreement sensitivity:** Primary `People (Strict)` counts all `final_verdict IN ('confirmed', 'reclassify_promoted')` pairs (which includes the `89` span-verified `single_llm_fallback` confirmations and `42` `dual_llm_disagreement_nonconfirmed` VTE subtype promotions = `131` rows). Table 1 also publishes the exact **`Excl. Fallback / Disagr.`** sensitivity excluding all `131` fallback/disagreement rows (note this sensitivity retains the `39,211` strict `auto_rule` decisions; e.g., `vision_loss`: `1,552 -> 1,532`; `myocarditis`: `782 -> 781`; `any_vte`: `8,634 -> 8,609`).
- **Evidence-span verification & VTE hierarchy:** Every LLM confirmation requires an exact case-insensitive substring `evidence_span` present in the narrative (populated in `evidence_span_verified` across `dual_llm_consensus`, `single_llm_fallback`, `opus_4_6_tiebreak`, `opus_4_6_death_consensus`, and all `931` confirmed `opus_4_6_audit` rows). `1,875` `blood_clots` reclassifications targeting PE/DVT are promoted (`PE > DVT > blood_clots` enforced at both text and strict registrant level; `487` post-LLM text-level demotions).
- **Model-reviewer agreement sensitivity (`audit_results.jsonl`, `N = 1,050` stratified text–term auto-confirms across 17 non-death/non-blood-clot terms):** Overall strict agreement between deterministic `auto_confirm` rules and the **`claude-opus-4-6` model reviewer** is **`88.67%` (`931 / 1,050`)**. To avoid discounting registrants who already hold an independent reviewed confirmation (`dual_llm_consensus`, `opus_4_6_tiebreak`, `opus_4_6_audit`, etc. — e.g., `37` myocarditis registrants), the sensitivity estimate (`ppv_calibrated_people`) applies each term's text-level model-reviewer agreement rate **strictly to registrants who depend exclusively on unreviewed `auto_rule` confirmations (`auto_rule_only_people`)**. *Important limitations:* (1) `88.67%` measures **model-reviewer agreement**, not clinical physician chart validation; and (2) because the audit sampled text–term pairs rather than registrants, `ppv_calibrated_people` is a **sensitivity estimate**, not a direct person-level clinical predictive value.
- **Independent recount.** The dataset includes **`tables/vsafe_aesi_adjudication_decisions.parquet`** (`88,792` rows, keyed strictly by full 64-character lowercase `text_sha256` = `SHA256(LOWER(TRIM(text)))` with zero raw prose), containing `term`, `effective_term`, `base_verdict`, `luna_verdict`, `deepseek_verdict`, `opus_verdict`, `in_audit_sample`, `opus_audit_verdict`, `evidence_span_verified`, `reclassify_vte_target`, `llm_other_cause`, `final_verdict`, and `verdict_source`. Joining on `SHA256(LOWER(TRIM(text))) = text_sha256` against `vsafe_free_text_scored_redacted/` reproduces all `88,792` candidate pairs, all strict person counts, all strict entry counts, and the strict person-level VTE hierarchy deterministically. Of 1,875 non-null `reclassify_vte_target` values, 1,863 remain promoted and 12 retain their target after text-level VTE demotion.
- **Other-cause sensitivity.** Because the three-model reason-code taxonomy omitted `other_cause`, `llm_other_cause` is false on all 88,792 released rows and every `Excl. Explicit Other Cause` exclusion comes from `vsafe_nlp_symptom_lookup.other_cause`. Group strict decisions by effective term and text hash and OR their `llm_other_cause` flags. Join `vsafe_nlp_symptom_lookup` by `SHA256(LOWER(TRIM(text)))`. Exclude a text for that term when either the grouped flag or `vsafe_nlp_symptom_lookup.other_cause` is true. Count each person with at least one remaining text, taking the union across the three VTE terms for `any_vte`. The separate Opus death totals are in [the aggregate counts](../tables/opus_death_counts.json).

### Long-narrative extraction, 13-Workbook Source Reconciliation & 32 Unresolved Long-Narrative Pairs
- **Exact 13-workbook source reconciliation (`24-01322-FOIA`, `pipeline/reconcile_freetext_24_01322.py`):** Streaming all 13 updated ICAN FOIA free-text workbooks (`--prepare-xlsx-dir` / `--download-xlsx`; `1st–11th Interim` + `12th Final` = `7,538,511` rows; `12th Under-3 Final` = `16,418` rows through `2022-12-31`; combined **`7,554,929`** raw rows) achieves **exact row-count and bidirectional key agreement** with our `7,096,111`-row released corpus (`7,096,111 / 7,096,111` keys matched in both directions on `(source_workbook, REGISTRANT_CODE, SURVEY_STATIC_ID, STARTED_ON)`, all unique on the 4-tuple `(REGISTRANT_CODE, SURVEY_STATIC_ID, STARTED_ON, text)`). Accounting: `17,557` genuinely blank rows + `133,511` pandas default-NA and Excel spreadsheet-error cells (`None`, `N/A`, `#NAME?`, and `1` `#VALUE!` cell in `01st_interim`) = `151,068` empty after NA/error handling; `307,467` short strings (`len 1–3`, mostly `"No"`); `7,096,394` rows with `len > 3`; minus `283` intra-shard duplicates = **`7,096,111`** (`7,229,650` before NA/error handling). Among all `7,096,111` paired records, **`7,096,016`** match character-for-character and all **`95` text differences** fall into four categories: **`44`** documented targeted PII redactions (`REDACTIONS.md`), **`47`** Excel serial vs formatted date/time equivalents, **`3`** leading/trailing whitespace differences, and **`1`** equal-length tie (where historical `build_scored.py`'s length-only sort vs the comparator's lexical tie-break selected the other candidate among `3` keys with distinct max-length texts).
- **Existing lookup coverage (`vsafe_nlp_symptom_lookup.parquet`, no paid model run required for reconciliation):** Among the **`7,229,935`** raw source rows whose combined text is longer than 3 characters (prior to pandas NA/error stripping), **`99.9775%` (`7,228,307 / 7,229,935` row occurrences)** match `vsafe_nlp_symptom_lookup.parquet`. The remaining **`1,628` unmatched row occurrences** represent **`849` distinct strings**: **`799` occurrences (`70` distinct strings)** contain the `#NAME?` spreadsheet-error marker (including **`3` occurrences in `12th_u3_final`** sharing the literal `#NAME?` string); **`714` occurrences (`672` distinct strings)** contain literal `none` without `#NAME?`; and **`115` row occurrences representing `107` distinct strings** contain neither marker. These include one additional masked health-plan narrative whose normalized key also changed.
- Re-extracted all `2,633` long narratives (`>500` chars, avg `692`, max `3,598`) previously truncated by an upstream `[:500]` slice (`pipeline/reextract_truncated_500.py`, `0` errors). **`49.11%` (`1,293 / 2,633`) recovered previously truncated symptoms** (`2,511` total symptom mentions, `161` healthcare events, `39` COVID infections), and `vsafe_nlp_symptom_lookup.parquet` (`4,365,859` distinct texts) was atomically patched.
- **Reconciliation of 32 newly recovered target-term pairs:** Cross-checking the repaired long-narrative extractions against the frozen `88,792`-pair AESI candidate file (`adjudications.jsonl`) identifies **`32` `(text, target_term)` pairs** present in `reextracted_gt500.jsonl` but absent from `adjudications.jsonl`: **`12` `throat_swelling`, `6` `vision_loss`, `6` `facial_paralysis`, `6` `syncope`, `1` `hearing_loss`, and `1` `blood_clots`** (`0` for myocarditis, pericarditis, death, PE, DVT, GBS, stroke, heart attack, seizure, miscarriage, or anaphylaxis). Their clinical status remains unresolved under the frozen adjudication panel and represents an upper-bound sensitivity of `<= 0.39%` on any affected term (`6 / 1,552` for `vision_loss`; `<= 0.17%` for all others).

### Verified Person-Level Serious AESI Mention Counts (`COUNT(DISTINCT REGISTRANT_CODE)`)

| Term | People (Strict) | Excl. Fallback / Disagr. | People (+ Uncertain) | Excl. Explicit Other Cause | Model-Reviewer Sensitivity *(Auto-Only)* | Text-Level Model Agreement (95% CI) | Strict Entries |
|---|---:|---:|---:|---:|---:|---:|---:|
| `syncope` | `12,798` | `12,793` | `13,077` | `12,260` | `11,410` | `83.5%` (`74.2–89.9%`) | `13,758` |
| `any_vte` *(PE ∪ DVT ∪ clots)* | `8,634` | `8,609` | `9,267` | `8,295` | — | — | `10,399` |
| `throat_swelling` | `7,799` | `7,795` | `7,863` | `7,619` | `7,115` | `83.3%` (`73.5–90.0%`) | `9,338` |
| `stroke` | `6,092` | `6,091` | `6,625` | `5,889` | `5,800` | `91.4%` (`82.5–96.0%`) | `7,224` |
| `hearing_loss` | `5,799` | `5,798` | `6,233` | `5,649` | `5,799` | `100.0%` (`94.7–100%`) | `7,630` |
| `miscarriage` | `4,154` | `4,151` | `4,215` | `4,075` | `4,126` | `98.7%` (`92.9–99.8%`) | `4,706` |
| `blood_clots` *(non-PE/DVT)* | `4,036` | `4,016` | `4,621` | `3,876` | `4,036` | — | `4,703` |
| `heart_attack` | `3,644` | `3,644` | `3,712` | `3,466` | `3,254` | `83.6%` (`72.4–90.8%`) | `4,126` |
| `facial_paralysis` | `3,537` | `3,530` | `3,694` | `3,491` | `3,381` | `90.9%` (`81.6–95.8%`) | `5,399` |
| `seizure` | `3,423` | `3,419` | `3,620` | `3,279` | `2,996` | `81.0%` (`69.2–89.1%`) | `4,335` |
| `pulmonary_embolism` | `3,267` | `3,266` | `3,315` | `3,152` | `3,239` | `96.9%` (`89.5–99.2%`) | `3,804` |
| `anaphylaxis` | `1,625` | `1,623` | `1,666` | `1,534` | `1,459` | `87.0%` (`75.6–93.6%`) | `1,931` |
| `deep_vein_thrombosis` | `1,636` | `1,629` | `1,715` | `1,555` | `1,583` | `93.0%` (`83.3–97.2%`) | `1,892` |
| `pericarditis` | `1,571` | `1,568` | `1,622` | `1,539` | `1,487` | `90.7%` (`80.1–96.0%`) | `1,891` |
| `vision_loss` | `1,552` | `1,532` | `1,812` | `1,507` | `1,524` | `92.2%` (`81.5–96.9%`) | `1,752` |
| `death` *(3-model strict)* | `1,383` *(Opus: `1,564`)* | `1,383` | `1,650` | `1,344` | `1,383` | — | `1,712` |
| `myocarditis` | `782` | `781` | `884` | `777` | `577` | `61.5%` (`48.0–73.5%`) | `908` |
| `subconjunctival_hemorrhage` | `481` | `481` | `485` | `442` | `476` | `98.1%` (`90.1–99.7%`) | `577` |
| `guillain_barre` | `323` | `322` | `374` | `323` | `294` | `70.6%` (`57.0–81.3%`) | `407` |
| `foot_drop` | `145` | `145` | `146` | `133` | `145` | `100.0%` (`93.0–100%`) | `164` |

*(Note on `myocarditis` text-level model-reviewer audit: `16 / 52` audited auto-confirms were marked `uncertain` by `claude-opus-4-6`—typically `"possible/suspected myocarditis"`—with `4 / 52` (`7.7%`) rejected outright and `32 / 52` (`61.5%`) strictly confirmed. Applying `61.5%` strictly to the `534` `auto_rule`-only myocarditis registrants—leaving untouched the `248` registrants with an independent LLM/audit confirmation, including `37` who also had an auto-rule entry—gives the sensitivity estimate `248 + 534 × 0.6154 ≈ 577`.)*

---

## 2. Head-to-Head Registrant Overlap: Model-Identified Free-Text Mentions vs CDC `2024-11` Active MedDRA

| AESI | AESI Strict People | MedDRA `2024-11` Active People | Overlap (`Both`) | **Model-Identified Mentions Absent from Active MedDRA (`AESI-Only`)** | **CDC `ACTIVE='NO'` Flagged by AESI** |
|---|---:|---:|---:|---:|---:|
| `myocarditis` | `782` *(sens: `577`)* | `583` | `529` | **`253` (`+43.4%`)** | `0` |
| `pericarditis` | `1,571` *(sens: `1,487`)* | `1,152` | `1,085` | **`486` (`+42.2%`)** | `1` |
| `guillain_barre` | `323` *(sens: `294`)* | `299` | `235` | **`88` (`+29.4%`)** | `2` |
| `deep_vein_thrombosis` | `1,636` | `2,025` | `1,214` | **`422` (`+20.8%`)** | `4` |
| `seizure` | `3,423` | `3,243` | `2,943` | **`480` (`+14.8%`)** | `14` |
| `stroke` | `6,092` | `6,402` | `5,236` | **`856` (`+13.4%`)** | `18` |
| `anaphylaxis` | `1,625` | `1,493` | `1,433` | **`192` (`+12.9%`)** | `6` |
| `pulmonary_embolism` | `3,267` | `3,202` | `2,915` | **`352` (`+11.0%`)** | `1` |
| `facial_paralysis` | `3,537` | `3,547` | `3,224` | **`313` (`+8.8%`)** | `13` |
| `syncope` | `12,798` | `14,360` | `11,528` | **`1,270` (`+8.8%`)** | `43` |
| `heart_attack` | `3,644` | `3,952` | `3,321` | **`323` (`+8.2%`)** | `4` |
| `miscarriage` | `4,154` | `4,150` | `3,930` | **`224` (`+5.4%`)** | `4` |
| `death` | `1,383` | `1,739` | `1,327` | **`56` (`+3.2%`)** | `0` |

### Cross-Release CDC MedDRA Erasures (`2021-09` / `2023-04` → `2024-11`)
Tracking registrants who held an `ACTIVE = 'YES'` serious MedDRA code in `2021-09` or `2023-04` but had **no** `ACTIVE = 'YES'` instance of that PT remaining in `2024-11` identifies `99` Thrombosis, `37` Cerebrovascular accident, `37` Seizure, `16` DVT, `12` PE, `11` Bell's palsy, `10` GBS, `8` Abortion spontaneous, `7` Anaphylactic reaction, `7` Myocardial infarction, and `7` Death registrants removed from active counts.

---

## 3. Exact Age (`AGE_AT_VX`) & VAERS Record-Linkage Collision Audit

- **Exact Age Discovery:** Combining lossless `cp1252`-parsed `call_center_reports.parquet` (`23-00926`, `1,606,548` rows) and `call_center_gdit.parquet` (`23-00925`, `1,605,019` rows) recovers exact integer `AGE_AT_VX` (`0–108`) for **`795,381` distinct registrants (`1,907,685` rows)**.
- **Collision Risk in Naive VAERS Matching:** Among `17,040` "unique" matches produced by matching GDIT phone-completed cases to deduplicated 1-row-per-`VAERS_ID` `SPLTTYPE ILIKE '%vsafe%'` VAERS reports on `(VaxDate, Manufacturer, Dose, Sex, 5-year AgeBand, 0–3d Call-to-VAERS Lag)` without enforcing State or exact `AGE_AT_VX`:
  - **`2,289` (`13.43%`) disagree on US State** (derived from v-safe `ZIP3` vs VAERS `STATE`).
  - **`901 / 15,028` (`6.00%`) disagree on exact `AGE_AT_VX` by `>= 2` years**.
- **Bridge A 1:1 Linkage Tiers (Aggregate Summary Published; Crosswalk Withheld):** Enforcing exact `STATE` agreement (`ZIP3 -> STATE`), age compatibility (`±1 yr` when exact `AGE_AT_VX` is present, or fallback when missing), unique best `0–7` day lag, and unique `1:1` `VAERS_ID` assignment under the unified VAERS policy yields **`19,716` linked dose pairs (`19,488` unique registrants; `15,951` with canonical `VAX_LOT` across `1,333` batches)** across three explicit age-match tiers:
  - **Strict 0-year exact age (`exact_0yr`):** `10,493` pairs (`10,425` people; `8,714` with canonical lot).
  - **Within ±1 year (`within_1yr`, birthday-boundary tolerance):** `6,187` pairs (`6,176` people; `5,214` with canonical lot).
  - **Missing v-safe exact age (`age_missing_in_vsafe`, matched on State + VaxDate + Mfr + Dose + Sex + Lag):** `3,036` pairs (`3,012` people; `2,122` with canonical lot).
  - We omit the precomputed Bridge A crosswalk so the warehouse does not distribute ready-made cross-system person links. Heuristic matching remains reproducible from the published CDC FOIA and VAERS variables.

---

## Reproducibility & Verification Limits

From the [analysis repository](https://github.com/afterdose/analysis), run the verifier against a local copy of the [dataset](https://huggingface.co/datasets/afterdose/vsafe-vaers-mzcr). No API key is required.

```bash
python validate/verify_reports.py --staging-dir /path/to/vsafe-vaers-mzcr
```

External researchers can independently recount all strict person counts, excluding-fallback/disagreement sensitivities, strict entry counts, VTE hierarchy rollups, and auto-only model-reviewer sensitivity estimates directly from `tables/vsafe_aesi_adjudication_decisions.parquet` joined on `SHA256(LOWER(TRIM(text))) = text_sha256` against `tables/vsafe_free_text_scored_redacted/*.parquet`.

The original model judgments and row-level linkage files are withheld. The [pipeline guide](https://github.com/afterdose/analysis/blob/main/PIPELINE.md) describes the additional inputs for upstream reconstruction.

**Limits on independent verification:** Because v-safe FOIA narratives are self-reported and lack linked medical charts, neither our LLM panel nor CDC MedDRA coding establishes clinical diagnostic confirmation or causality.
