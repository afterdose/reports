# Afterdose Clean Pharmacovigilance Warehouse — Data Dictionary

Generated: `2026-12-30T15:39:06Z` | [afterdose/vsafe-vaers-mzcr](https://huggingface.co/datasets/afterdose/vsafe-vaers-mzcr)

| Table | Rows | Size (MB) | Columns | Description |
|---|---:|---:|---:|---|
| `vsafe_registrants` | `10,094,310` | `107.4` | `7` | v-safe registrant demographics & ZIP3 (ICAN FOIA 22-0128) |
| `vsafe_race_ethnicity` | `8,933,184` | `87.3` | `3` | v-safe multi-label race & ethnicity |
| `vsafe_vaccinations` | `20,140,862` | `117.3` | `6` | v-safe dose records (manufacturer, dose number, date) |
| `vsafe_health_checkins` | `144,856,043` | `1087.7` | `31` | v-safe structured health check-ins (ages 3+, FOIA 22-0128 extract ending 2022-08-01) |
| `vsafe_health_checkins_u3` | `116,294` | `3.1` | `33` | v-safe pediatric under-3 health check-ins (FOIA 22-0128 extract ending 2022-08-01; 116,294 rows) |
| `vsafe_pregnancy_registry` | `79,265` | `2.1` | `8` | v-safe pregnancy registry survey (79,265 responses) |
| `vsafe_call_center_reports` | `1,606,548` | `20.6` | `15` | v-safe call center reports (FOIA 23_00926, lossless cp1252, includes exact integer AGE_AT_VX) |
| `vsafe_call_center_gdit` | `1,605,019` | `23.1` | `28` | v-safe GDIT call center outcomes (FOIA 23_00925, lossless cp1252, shifted rows normalized via *_CLEAN) |
| `vsafe_meddra_202109` | `8,815,237` | `188.8` | `13` | CDC MedDRA coding release 2021-09 (SD/SRO/HCVO, includes ACTIVE flag) |
| `vsafe_meddra_202304` | `8,037,844` | `174.7` | `13` | CDC MedDRA coding release 2023-04 (SD/SRO/HCVO, includes ACTIVE flag) |
| `vsafe_meddra_202411` | `14,134,779` | `289.7` | `13` | CDC MedDRA coding release 2024-11 (SD/SRO/HCVO, includes ACTIVE flag) |
| `vsafe_nlp_symptom_lookup` | `4,365,859` | `103.7` | `12` | 4.37M unique free-text entries mapped to 174-term vocabulary (untruncated) |
| `vsafe_aesi_person_summary` | `20` | `0.0` | `24` | Three-model (including claude-opus-4-6, two-pass + QA) serious AESI person-level summary (19 terms + any_vte + fallback/disagreement sensitivity + auto-rule-only model-reviewer sensitivity) |
| `vsafe_aesi_registrants_by_term` | `67,329` | `1.0` | `12` | Person-level (REGISTRANT_CODE x term) confirmed/uncertain AESI table |
| `vsafe_aesi_adjudication_decisions` | `88,792` | `4.0` | `17` | Compact hash-keyed (full 64-char SHA256(LOWER(TRIM(text))) x term) 3-model adjudication & audit decisions for independent recount (zero raw prose) |
| `vsafe_survivorship_cohorts` | `7,139,267` | `66.6` | `8` | mRNA Dose-1 continued vs dropout survivorship cohorts |
| `vaers_covid_data` | `1,061,454` | `368.8` | `36` | VAERS domestic COVID-19 submission headers (2020-2026; VAX_TYPE IN ('COVID19', 'COVID19-2'); 1,061,454 submission rows across 1,038,298 unique VAERS_IDs; published 2026-12-04, processed as of 2026-11-27, includes bivalent COVID19-2) |
| `vaers_covid_vax` | `1,124,580` | `12.0` | `11` | VAERS domestic COVID-19 vaccine rows (VAX_TYPE IN ('COVID19', 'COVID19-2'); 1,124,580 rows; co-administered non-COVID vaccines excluded; canonical VAX_LOT with Novavax & PFIZER-BIONTECH rescued) |
| `vaers_covid_symptoms` | `1,434,319` | `15.0` | `12` | VAERS domestic COVID-19 MedDRA symptom terms (2020-2026; ORDER preserved) |
| `vaers_lot_analysis_clean` | `12,393` | `0.2` | `12` | Deduplicated patient-lot VAERS stats with unified 1-row-per-VAERS_ID any-submission union serious_count |
| `vaers_lot_deployment_map` | `12,393` | `0.3` | `18` | Lot temporal/geographic deployment profiles (5th-95th pct window; unified VAERS follow-up policy) |
| `us_foia_lot_shipments` | `474` | `0.0` | `9` | US federal CDC FOIA doses shipped per canonical lot (Pfizer 22-01962 + Moderna 23-00086) |
| `us_foia_zip3_lot_shipments` | `260,287` | `1.1` | `9` | US federal CDC FOIA doses shipped by ZIP3 x canonical lot |
| `us_foia_dated_zip3_lot_shipments` | `297,380` | `0.9` | `7` | Moderna dated CDC FOIA shipments by ZIP3 x ship_week x canonical lot |
| `bridge_a_linkage_tiers_summary` | `9` | `0.0` | `6` | De-identified Bridge A v-safe <-> VAERS linkage counts by age-match tier and manufacturer (zero individual IDs) |
| `bridge_a_followup_quartile_summary` | `16` | `0.0` | `6` | De-identified Bridge A 3-12m vax-date-anchored longitudinal check-in rates by age-match tier and LOO VAERS lot seriousness quartile |
| `bridge_a_partial_correlations_summary` | `8` | `0.0` | `16` | De-identified Bridge A confounder-adjusted partial correlations across age-match tiers (anchored 80-400d window, LOO union serious rate) |
| `bridge_b_state_week_cells` | `2,077` | `0.1` | `13` | Leave-One-State-Out unified-VAERS-policy lot exposure vs v-safe Day 0-7 check-in rates |
| `bridge_c_us_lots_with_denominators` | `474` | `0.0` | `17` | US canonical lots joined with CDC FOIA doses_shipped & unified-policy per-100k rates |
| `czech_mzcr_population_2024_01` | `12,597,668` | `60.6` | `16` | Official Czech Ministry of Health / UZIS NR-26-30 (2024-01) registry (12,597,668 rows; filter infection_seq IS NULL OR infection_seq = 1 for 12,125,969 person-level cohort; covid_death_week is ISIN Umrti marker, death_week is LPZ DatumUmrtiLPZ) |
| `vsafe_free_text_scored_redacted/` (13 shards) | `7,096,111` | `308.5` | `5` | Sharded CDC v-safe FOIA free-text narratives (44-row targeted PII redaction per REDACTIONS.md) |

## Provenance, Licensing & MedDRA® Compliance

| Source / Table Group | Upstream Origin | License / Legal Status | Attribution / Notes |
|---|---|---|---|
| CDC v-safe FOIA (`vsafe_*`, `vsafe_free_text_scored_redacted/`) | U.S. CDC v-safe FOIA releases via ICAN litigation (`22-0128`, `23-00925`, `23-00926`, CDC MedDRA releases `2021-09`, `2023-04`, `2024-11`) | Agency-created structured fields & metadata: U.S. Public Domain (`17 U.S.C. § 105`); participant-submitted free-text narratives: third-party factual adverse-event reports released via federal FOIA (see redistribution basis below) | Targeted manual PII redaction on 44 of 7,096,111 free-text rows (0.0006%) documented in [REDACTIONS.md](REDACTIONS.md). |
| VAERS COVID-19 (`vaers_*`) | U.S. CDC / FDA Vaccine Adverse Event Reporting System public downloads (2020–2026) | Agency-created structured fields & metadata: U.S. Public Domain (`17 U.S.C. § 105`); reporter-submitted `SYMPTOM_TEXT` narratives: third-party factual adverse-event reports released via public CDC/FDA VAERS portals (see redistribution basis below) | Passive surveillance system; reports alone do not establish causality. |
| US Federal FOIA Lot Shipments (`us_foia_*`, `bridge_c_*`) | U.S. CDC FOIA lot distribution releases (`Pfizer 22-01962`, `Moderna 23-00086`, 715.5M doses shipped) | U.S. Federal Government Work — Public Domain (`17 U.S.C. § 105`) | Denominators represent federal doses shipped by lot / ZIP3, not exact doses administered. |
| Czech MZCR / ÚZIS Population Registry (`czech_mzcr_population_2024_01`) | Czech Ministry of Health (MZ ČR) & Institute of Health Information and Statistics (ÚZIS ČR), NZIP open dataset `2135-covid-19-prehled-populace` (`Otevrena-data-NR-26-30-COVID-19-prehled-populace-2024-01.csv`) | **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)** (Creative Commons Attribution 4.0 International; Czech Act No. 106/1999 Coll. open data) | Required attribution: *Šanca O., Jarkovský J., Klimeš D. et al., ÚZIS ČR / Ministerstvo zdravotnictví ČR, NZIP (`https://www.nzip.cz/data/2135-covid-19-prehled-populace`)*. Afterdose renamed columns in English and converted the CSV to Parquet. |
| Afterdose Derived Tables (`vsafe_nlp_symptom_lookup`, `vsafe_aesi_*`, `vsafe_survivorship_cohorts`, `vaers_lot_*`, `bridge_*`) | Reproducible transformations of the public datasets above | **MIT License** | All Afterdose-produced tables, code, and documentation are MIT-licensed; upstream source datasets retain their original licenses above. |

### Participant-Authored Free-Text Redistribution Basis
- U.S. Copyright Act `17 U.S.C. § 105` places works prepared by U.S. federal employees in the public domain, but does **not** automatically extinguish copyright in third-party prose submitted by private citizens (v-safe free-text check-ins and VAERS `SYMPTOM_TEXT` narratives).
- Participant narratives included here consist of short, factual medical adverse-event reports already released publicly by CDC/FDA under the Freedom of Information Act and federal pharmacovigilance portals; they are preserved strictly for transparent scientific verification, reproducible epidemiology, and public-interest safety auditing (`17 U.S.C. § 107` / factual data reporting) with targeted manual PII redaction documented in [REDACTIONS.md](REDACTIONS.md).
- We omit the precomputed Bridge A crosswalk (`bridge_a_linked_registrants.parquet`) so the warehouse does not distribute ready-made cross-system person links. Heuristic matching remains reproducible from published CDC FOIA and VAERS variables.

### Known Upstream Data-Hygiene Notes

- CDC `MEDDRA_VERSION` tags can postdate the release label. `vsafe_meddra_202109` includes 25.1, 26.0 and 26.1, while `vsafe_meddra_202304` includes 25.1 and 26.0. Both also contain 24.0.
- Raw 23-00926 fields preserve column shifts beyond the 32 malformed ZIP3 values, including two registrant codes in HEALTHCARE_VISITS. In 23-00925 two English values are excluded from Manufacturer_CLEAN. The pregnancy registry preserves 428 misencoded PREFERRED_LANGUAGE values (UTF-8 interpreted as Windows-1252). The symptom lookup includes three parse_failed records. Treat these as missing extractions.

### MedDRA® Non-Redistribution Confirmation
- **Zero** proprietary MedDRA® master dictionary tables, numeric MedDRA codes, SOC/HLGT/HLT hierarchy tables, SMQ definitions, or MSSO `.asc` distribution files are included or redistributed in this bundle.
- Tables `vsafe_meddra_202109`, `vsafe_meddra_202304`, `vsafe_meddra_202411`, and `vaers_covid_symptoms` preserve only the verbatim public symptom strings (`PT_NAME`, `LLT_NAME`, `SYMPTOM1..5`) already published by CDC/FDA in public FOIA / VAERS downloads, while `vsafe_nlp_symptom_lookup` uses Afterdose's own open 174-term NLP vocabulary.
- MedDRA® terminology is the international medical terminology developed under the auspices of the International Council for Harmonisation (ICH); MedDRA® trademark is registered by ICH.


## Table Schemas

### `vsafe_registrants` (`10,094,310` rows)
v-safe registrant demographics & ZIP3 (ICAN FOIA 22-0128)

| Column | DuckDB Type |
|---|---|
| `REGISTRANT_CODE` | `VARCHAR` |
| `ZIP_CODE` | `VARCHAR` |
| `SEX` | `VARCHAR` |
| `REGISTERED_DATE` | `VARCHAR` |
| `TIME_ZONE` | `VARCHAR` |
| `RELATIONSHIP` | `VARCHAR` |
| `GUARDIAN_REGISTRANT_CODE` | `VARCHAR` |

### `vsafe_race_ethnicity` (`8,933,184` rows)
v-safe multi-label race & ethnicity

| Column | DuckDB Type |
|---|---|
| `REGISTRANT_CODE` | `VARCHAR` |
| `RACE` | `VARCHAR` |
| `ETHNICITY` | `VARCHAR` |

### `vsafe_vaccinations` (`20,140,862` rows)
v-safe dose records (manufacturer, dose number, date)

| Column | DuckDB Type |
|---|---|
| `REGISTRANT_CODE` | `VARCHAR` |
| `MANUFACTURER` | `VARCHAR` |
| `DOSE_NUMBER` | `INTEGER` |
| `VACCINATION_DATE` | `DATE` |
| `COADMINISTERED` | `VARCHAR` |
| `COADMINISTERED_VAX` | `VARCHAR` |

### `vsafe_health_checkins` (`144,856,043` rows)
v-safe structured health check-ins (ages 3+, FOIA 22-0128 extract ending 2022-08-01)

| Column | DuckDB Type |
|---|---|
| `SURVEY_STATIC_ID` | `VARCHAR` |
| `REGISTRANT_CODE` | `VARCHAR` |
| `STARTED_ON` | `VARCHAR` |
| `DAYS_SINCE` | `VARCHAR` |
| `ABDOMINAL_PAIN` | `VARCHAR` |
| `CHILLS` | `VARCHAR` |
| `DIARRHEA` | `VARCHAR` |
| `FATIGUE` | `VARCHAR` |
| `FEELING_TODAY` | `VARCHAR` |
| `FEVER` | `VARCHAR` |
| `HAD_SYMPTOMS` | `VARCHAR` |
| `HEADACHE` | `VARCHAR` |
| `HEALTH_IMPACT` | `VARCHAR` |
| `HEALTH_NOW` | `VARCHAR` |
| `VACCINE_CAUSED_HEALTH_ISSUES` | `VARCHAR` |
| `HEALTHCARE_VISITS` | `VARCHAR` |
| `ITCHING` | `VARCHAR` |
| `JOINT_PAINS` | `VARCHAR` |
| `MUSCLE_OR_BODY_ACHES` | `VARCHAR` |
| `NAUSEA` | `VARCHAR` |
| `PAIN` | `VARCHAR` |
| `PREGNANT` | `VARCHAR` |
| `RASH_OUTSIDE_INJECTION_SITE` | `VARCHAR` |
| `REDNESS` | `VARCHAR` |
| `SITE_REACTION` | `VARCHAR` |
| `SWELLING` | `VARCHAR` |
| `SYSTEMIC_REACTION` | `VARCHAR` |
| `TEMPERATURE_FAHRENHEIT` | `VARCHAR` |
| `TESTED_POSITIVE` | `VARCHAR` |
| `TESTED_POSITIVE_DATE` | `VARCHAR` |
| `VOMITING` | `VARCHAR` |

### `vsafe_health_checkins_u3` (`116,294` rows)
v-safe pediatric under-3 health check-ins (FOIA 22-0128 extract ending 2022-08-01; 116,294 rows)

| Column | DuckDB Type |
|---|---|
| `SURVEY_STATIC_ID` | `VARCHAR` |
| `REGISTRANT_CODE` | `VARCHAR` |
| `RESPONSE_ID` | `VARCHAR` |
| `STARTED_ON` | `VARCHAR` |
| `STARTED_ON_TIME` | `VARCHAR` |
| `DAYS_SINCE` | `VARCHAR` |
| `DIARRHEA` | `VARCHAR` |
| `GROIN_UNDERARM_SWELLING` | `VARCHAR` |
| `IRRITABILITY` | `VARCHAR` |
| `LOSS_OF_APPETITE` | `VARCHAR` |
| `SLEEPINESS` | `VARCHAR` |
| `FEELING_TODAY` | `VARCHAR` |
| `FEVER` | `VARCHAR` |
| `HAD_SYMPTOMS` | `VARCHAR` |
| `HEALTH_IMPACT` | `VARCHAR` |
| `HEALTH_NOW` | `VARCHAR` |
| `HEALTH_NOW_COMPARISON` | `VARCHAR` |
| `VACCINE_CAUSED_HEALTH_ISSUES` | `VARCHAR` |
| `HEALTHCARE_VISITS` | `VARCHAR` |
| `PAIN` | `VARCHAR` |
| `RASH_OUTSIDE_INJECTION_SITE` | `VARCHAR` |
| `REDNESS` | `VARCHAR` |
| `SITE_REACTION` | `VARCHAR` |
| `SWELLING` | `VARCHAR` |
| `SYSTEMIC_REACTION` | `VARCHAR` |
| `TEMPERATURE_CELSIUS` | `VARCHAR` |
| `TEMPERATURE_FAHRENHEIT` | `VARCHAR` |
| `TEMPERATURE_READING` | `VARCHAR` |
| `TESTED_POSITIVE` | `VARCHAR` |
| `TESTED_POSITIVE_DATE` | `VARCHAR` |
| `VOMITING` | `VARCHAR` |
| `DURATION_MINS` | `VARCHAR` |
| `PREFERRED_LANGUAGE` | `VARCHAR` |

### `vsafe_pregnancy_registry` (`79,265` rows)
v-safe pregnancy registry survey (79,265 responses)

| Column | DuckDB Type |
|---|---|
| `REGISTRANT_CODE` | `VARCHAR` |
| `RESPONSE_ID` | `VARCHAR` |
| `STARTED_ON` | `VARCHAR` |
| `PREFERRED_LANGUAGE` | `VARCHAR` |
| `PREGNANCY_STATUS` | `VARCHAR` |
| `CONTACT_CHOICE` | `VARCHAR` |
| `CONTACT_TIMEFRAME` | `VARCHAR` |
| `EXPIRED_DATE` | `VARCHAR` |

### `vsafe_call_center_reports` (`1,606,548` rows)
v-safe call center reports (FOIA 23_00926, lossless cp1252, includes exact integer AGE_AT_VX)

| Column | DuckDB Type |
|---|---|
| `REGISTRANT_CODE` | `VARCHAR` |
| `RELATIONSHIP` | `VARCHAR` |
| `SEX` | `VARCHAR` |
| `HEALTH_IMPACT` | `VARCHAR` |
| `DOSE_NUMBER` | `VARCHAR` |
| `DAYS_SINCE` | `VARCHAR` |
| `TIME_ZONE` | `VARCHAR` |
| `REPORTED_DATE` | `VARCHAR` |
| `SURVEY_STATIC_ID` | `VARCHAR` |
| `MANUFACTURER` | `VARCHAR` |
| `PREFERRED_LANGUAGE` | `VARCHAR` |
| `CONSOLIDATED_PREGNANCY` | `VARCHAR` |
| `AGE_AT_VX` | `VARCHAR` |
| `HEALTHCARE_VISITS` | `VARCHAR` |
| `ZIP_CODE` | `VARCHAR` |

### `vsafe_call_center_gdit` (`1,605,019` rows)
v-safe GDIT call center outcomes (FOIA 23_00925, lossless cp1252, shifted rows normalized via *_CLEAN)

| Column | DuckDB Type |
|---|---|
| `RegistrantCode` | `VARCHAR` |
| `SurveyStaticID` | `VARCHAR` |
| `Manufacturer` | `VARCHAR` |
| `IsVaccineValid` | `VARCHAR` |
| `UpdatedVaccine` | `VARCHAR` |
| `DoseNbr` | `VARCHAR` |
| `DaysSinceVaccination` | `VARCHAR` |
| `ReportedDate` | `VARCHAR` |
| `FinalOutcome` | `VARCHAR` |
| `SuccessDate` | `VARCHAR` |
| `Call1Date` | `VARCHAR` |
| `Call1Outcome` | `VARCHAR` |
| `Call2Date` | `VARCHAR` |
| `Call2Outcome` | `VARCHAR` |
| `Call3Date` | `VARCHAR` |
| `Call3Outcome` | `VARCHAR` |
| `CallXDate` | `VARCHAR` |
| `CallXOutcome` | `VARCHAR` |
| `CallBackDate` | `VARCHAR` |
| `CallBackTime` | `VARCHAR` |
| `AllReportOutcomes` | `VARCHAR` |
| `DoNotContactRegistrant` | `VARCHAR` |
| `UpdatedPregnancy` | `VARCHAR` |
| `PossibleIssues` | `VARCHAR` |
| `AGE_AT_VX` | `VARCHAR` |
| `SurveyStaticID_CLEAN` | `VARCHAR` |
| `Manufacturer_CLEAN` | `VARCHAR` |
| `Language_SHIFTED` | `VARCHAR` |

### `vsafe_meddra_202109` (`8,815,237` rows)
CDC MedDRA coding release 2021-09 (SD/SRO/HCVO, includes ACTIVE flag)

| Column | DuckDB Type |
|---|---|
| `RELEASE_TAG` | `VARCHAR` |
| `FIELD_TYPE` | `VARCHAR` |
| `SURVEY_STATIC_ID` | `VARCHAR` |
| `REGISTRANT_CODE` | `VARCHAR` |
| `RESPONSE_ID` | `VARCHAR` |
| `STARTED_ON` | `VARCHAR` |
| `PT_NAME` | `VARCHAR` |
| `LLT_NAME` | `VARCHAR` |
| `MEDDRA_VERSION` | `VARCHAR` |
| `ACTIVE` | `VARCHAR` |
| `NEWCODE` | `VARCHAR` |
| `DATEUPDATED` | `VARCHAR` |
| `DATECODED` | `VARCHAR` |

### `vsafe_meddra_202304` (`8,037,844` rows)
CDC MedDRA coding release 2023-04 (SD/SRO/HCVO, includes ACTIVE flag)

| Column | DuckDB Type |
|---|---|
| `RELEASE_TAG` | `VARCHAR` |
| `FIELD_TYPE` | `VARCHAR` |
| `SURVEY_STATIC_ID` | `VARCHAR` |
| `REGISTRANT_CODE` | `VARCHAR` |
| `RESPONSE_ID` | `VARCHAR` |
| `STARTED_ON` | `VARCHAR` |
| `PT_NAME` | `VARCHAR` |
| `LLT_NAME` | `VARCHAR` |
| `MEDDRA_VERSION` | `VARCHAR` |
| `ACTIVE` | `VARCHAR` |
| `NEWCODE` | `VARCHAR` |
| `DATEUPDATED` | `VARCHAR` |
| `DATECODED` | `VARCHAR` |

### `vsafe_meddra_202411` (`14,134,779` rows)
CDC MedDRA coding release 2024-11 (SD/SRO/HCVO, includes ACTIVE flag)

| Column | DuckDB Type |
|---|---|
| `RELEASE_TAG` | `VARCHAR` |
| `FIELD_TYPE` | `VARCHAR` |
| `SURVEY_STATIC_ID` | `VARCHAR` |
| `REGISTRANT_CODE` | `VARCHAR` |
| `RESPONSE_ID` | `VARCHAR` |
| `STARTED_ON` | `VARCHAR` |
| `PT_NAME` | `VARCHAR` |
| `LLT_NAME` | `VARCHAR` |
| `MEDDRA_VERSION` | `VARCHAR` |
| `ACTIVE` | `VARCHAR` |
| `NEWCODE` | `VARCHAR` |
| `DATEUPDATED` | `VARCHAR` |
| `DATECODED` | `VARCHAR` |

### `vsafe_nlp_symptom_lookup` (`4,365,859` rows)
4.37M unique free-text entries mapped to 174-term vocabulary (untruncated)

| Column | DuckDB Type |
|---|---|
| `text` | `VARCHAR` |
| `symptoms_json` | `VARCHAR` |
| `covid_infection` | `BOOLEAN` |
| `pregnant` | `BOOLEAN` |
| `breastfeeding` | `BOOLEAN` |
| `healthcare_event` | `VARCHAR` |
| `conditions` | `VARCHAR` |
| `other_cause` | `BOOLEAN` |
| `error` | `VARCHAR` |
| `source` | `VARCHAR` |
| `count` | `INTEGER` |
| `n_registrants` | `INTEGER` |

### `vsafe_aesi_person_summary` (`20` rows)
Three-model (including claude-opus-4-6, two-pass + QA) serious AESI person-level summary (19 terms + any_vte + fallback/disagreement sensitivity + auto-rule-only model-reviewer sensitivity)

| Column | DuckDB Type |
|---|---|
| `term` | `VARCHAR` |
| `confirmed_people_strict` | `BIGINT` |
| `confirmed_people_excl_fallback_disagreement` | `BIGINT` |
| `confirmed_plus_uncertain_people` | `BIGINT` |
| `confirmed_people_excl_other_cause` | `BIGINT` |
| `auto_rule_only_people` | `BIGINT` |
| `ppv_calibrated_people` | `BIGINT` |
| `vte_hierarchy_dedup_people` | `BIGINT` |
| `confirmed_texts_strict` | `BIGINT` |
| `uncertain_texts` | `BIGINT` |
| `deadlocked_texts` | `BIGINT` |
| `confirmed_entries_strict` | `BIGINT` |
| `auto_confirm_audit_n` | `BIGINT` |
| `auto_confirm_ppv` | `DOUBLE` |
| `auto_confirm_ppv_ci95_low` | `DOUBLE` |
| `auto_confirm_ppv_ci95_high` | `DOUBLE` |
| `source_auto_rule` | `BIGINT` |
| `source_dual_llm_consensus` | `BIGINT` |
| `source_single_llm_fallback` | `BIGINT` |
| `source_dual_llm_disagreement_nonconfirmed` | `BIGINT` |
| `source_opus_4_6_tiebreak` | `BIGINT` |
| `source_opus_4_6_death_consensus` | `BIGINT` |
| `source_opus_4_6_audit` | `BIGINT` |
| `source_three_way_split` | `BIGINT` |

### `vsafe_aesi_registrants_by_term` (`67,329` rows)
Person-level (REGISTRANT_CODE x term) confirmed/uncertain AESI table

| Column | DuckDB Type |
|---|---|
| `term` | `VARCHAR` |
| `REGISTRANT_CODE` | `VARCHAR` |
| `n_entries` | `BIGINT` |
| `n_strict_entries` | `BIGINT` |
| `first_started_on` | `VARCHAR` |
| `last_started_on` | `VARCHAR` |
| `strict_confirmed` | `BOOLEAN` |
| `strict_excl_fallback_disagreement` | `BOOLEAN` |
| `strict_excl_other_cause` | `BOOLEAN` |
| `has_uncalibrated_auto_rule` | `BOOLEAN` |
| `strictly_auto_rule_only` | `BOOLEAN` |
| `verdict_sources` | `VARCHAR` |

### `vsafe_aesi_adjudication_decisions` (`88,792` rows)
Compact hash-keyed (full 64-char SHA256(LOWER(TRIM(text))) x term) 3-model adjudication & audit decisions for independent recount (zero raw prose)

| Column | DuckDB Type |
|---|---|
| `text_sha256` | `VARCHAR` |
| `text_sha256_16` | `VARCHAR` |
| `term` | `VARCHAR` |
| `effective_term` | `VARCHAR` |
| `count` | `BIGINT` |
| `n_registrants` | `BIGINT` |
| `base_verdict` | `VARCHAR` |
| `luna_verdict` | `VARCHAR` |
| `deepseek_verdict` | `VARCHAR` |
| `opus_verdict` | `VARCHAR` |
| `in_audit_sample` | `BOOLEAN` |
| `opus_audit_verdict` | `VARCHAR` |
| `evidence_span_verified` | `BOOLEAN` |
| `reclassify_vte_target` | `VARCHAR` |
| `llm_other_cause` | `BOOLEAN` |
| `final_verdict` | `VARCHAR` |
| `verdict_source` | `VARCHAR` |

For `dual_llm_disagreement_nonconfirmed`, `gpt-6-luna` breaks VTE ties. Of 423 `blood_clots` disagreements with a Luna `reclassify` vote and a DeepSeek `not_event` or `uncertain` vote, 42 with structured PE/DVT targets were promoted. Zero of 439 in the reverse direction were promoted. Report 02 excludes these promotions in `Excl. Fallback / Disagr.`.

`llm_other_cause` is false on all 88,792 rows because the three-model reason-code taxonomy omitted `other_cause`. All explicit other-cause exclusions use `vsafe_nlp_symptom_lookup.other_cause`.

### `vsafe_survivorship_cohorts` (`7,139,267` rows)
mRNA Dose-1 continued vs dropout survivorship cohorts

| Column | DuckDB Type |
|---|---|
| `REGISTRANT_CODE` | `VARCHAR` |
| `MANUFACTURER` | `VARCHAR` |
| `cohort` | `VARCHAR` |
| `max_care_level` | `INTEGER` |
| `had_severe_symptom` | `INTEGER` |
| `max_health_impact` | `INTEGER` |
| `worst_feeling` | `INTEGER` |
| `n_checkins` | `BIGINT` |

### `vaers_covid_data` (`1,061,454` rows)
VAERS domestic COVID-19 submission headers (2020-2026; VAX_TYPE IN ('COVID19', 'COVID19-2'); 1,061,454 submission rows across 1,038,298 unique VAERS_IDs; published 2026-12-04, processed as of 2026-11-27, includes bivalent COVID19-2)

| Column | DuckDB Type |
|---|---|
| `VAERS_ID` | `BIGINT` |
| `RECVDATE` | `VARCHAR` |
| `STATE` | `VARCHAR` |
| `AGE_YRS` | `DOUBLE` |
| `CAGE_YR` | `DOUBLE` |
| `CAGE_MO` | `DOUBLE` |
| `SEX` | `VARCHAR` |
| `RPT_DATE` | `VARCHAR` |
| `SYMPTOM_TEXT` | `VARCHAR` |
| `DIED` | `VARCHAR` |
| `DATEDIED` | `VARCHAR` |
| `L_THREAT` | `VARCHAR` |
| `ER_VISIT` | `VARCHAR` |
| `HOSPITAL` | `VARCHAR` |
| `HOSPDAYS` | `DOUBLE` |
| `X_STAY` | `VARCHAR` |
| `DISABLE` | `VARCHAR` |
| `RECOVD` | `VARCHAR` |
| `VAX_DATE` | `VARCHAR` |
| `ONSET_DATE` | `VARCHAR` |
| `NUMDAYS` | `DOUBLE` |
| `LAB_DATA` | `VARCHAR` |
| `V_ADMINBY` | `VARCHAR` |
| `V_FUNDBY` | `VARCHAR` |
| `OTHER_MEDS` | `VARCHAR` |
| `CUR_ILL` | `VARCHAR` |
| `HISTORY` | `VARCHAR` |
| `PRIOR_VAX` | `VARCHAR` |
| `SPLTTYPE` | `VARCHAR` |
| `FORM_VERS` | `BIGINT` |
| `TODAYS_DATE` | `VARCHAR` |
| `BIRTH_DEFECT` | `VARCHAR` |
| `OFC_VISIT` | `VARCHAR` |
| `ER_ED_VISIT` | `VARCHAR` |
| `ALLERGIES` | `VARCHAR` |
| `ORDER` | `BIGINT` |

### `vaers_covid_vax` (`1,124,580` rows)
VAERS domestic COVID-19 vaccine rows (VAX_TYPE IN ('COVID19', 'COVID19-2'); 1,124,580 rows; co-administered non-COVID vaccines excluded; canonical VAX_LOT with Novavax & PFIZER-BIONTECH rescued)

| Column | DuckDB Type |
|---|---|
| `VAERS_ID` | `BIGINT` |
| `VAX_TYPE` | `VARCHAR` |
| `VAX_MANU` | `VARCHAR` |
| `VAX_LOT` | `VARCHAR` |
| `VAX_DOSE_SERIES` | `VARCHAR` |
| `VAX_ROUTE` | `VARCHAR` |
| `VAX_SITE` | `VARCHAR` |
| `VAX_NAME` | `VARCHAR` |
| `ORDER` | `BIGINT` |
| `VAX_LOT_RAW` | `VARCHAR` |
| `VAX_LOT_NORM` | `VARCHAR` |

### `vaers_covid_symptoms` (`1,434,319` rows)
VAERS domestic COVID-19 MedDRA symptom terms (2020-2026; ORDER preserved)

| Column | DuckDB Type |
|---|---|
| `VAERS_ID` | `BIGINT` |
| `SYMPTOM1` | `VARCHAR` |
| `SYMPTOMVERSION1` | `DOUBLE` |
| `SYMPTOM2` | `VARCHAR` |
| `SYMPTOMVERSION2` | `DOUBLE` |
| `SYMPTOM3` | `VARCHAR` |
| `SYMPTOMVERSION3` | `DOUBLE` |
| `SYMPTOM4` | `VARCHAR` |
| `SYMPTOMVERSION4` | `DOUBLE` |
| `SYMPTOM5` | `VARCHAR` |
| `SYMPTOMVERSION5` | `DOUBLE` |
| `ORDER` | `BIGINT` |

### `vaers_lot_analysis_clean` (`12,393` rows)
Deduplicated patient-lot VAERS stats with unified 1-row-per-VAERS_ID any-submission union serious_count

| Column | DuckDB Type |
|---|---|
| `VAX_LOT` | `VARCHAR` |
| `total_reports` | `BIGINT` |
| `death_count` | `BIGINT` |
| `l_threat_count` | `BIGINT` |
| `hospitalized_count` | `BIGINT` |
| `disabled_count` | `BIGINT` |
| `serious_count` | `BIGINT` |
| `earliest_date` | `TIMESTAMP` |
| `latest_date` | `TIMESTAMP` |
| `mean_age` | `DOUBLE` |
| `n_raw_variants` | `BIGINT` |
| `VAX_MANU` | `VARCHAR` |

### `vaers_lot_deployment_map` (`12,393` rows)
Lot temporal/geographic deployment profiles (5th-95th pct window; unified VAERS follow-up policy)

| Column | DuckDB Type |
|---|---|
| `VAX_LOT` | `VARCHAR` |
| `VAX_MANU` | `VARCHAR` |
| `report_count` | `BIGINT` |
| `deaths` | `BIGINT` |
| `l_threat` | `BIGINT` |
| `hospitalizations` | `BIGINT` |
| `disabilities` | `BIGINT` |
| `serious` | `BIGINT` |
| `earliest_date` | `TIMESTAMP` |
| `latest_date` | `TIMESTAMP` |
| `median_date` | `TIMESTAMP` |
| `mean_age` | `DOUBLE` |
| `pct_female` | `DOUBLE` |
| `states_count` | `BIGINT` |
| `top_state` | `VARCHAR` |
| `top_state_pct` | `DOUBLE` |
| `deployment_days` | `BIGINT` |
| `death_rate_pct` | `DOUBLE` |

### `us_foia_lot_shipments` (`474` rows)
US federal CDC FOIA doses shipped per canonical lot (Pfizer 22-01962 + Moderna 23-00086)

| Column | DuckDB Type |
|---|---|
| `VAX_LOT` | `VARCHAR` |
| `VAX_MANU` | `VARCHAR` |
| `foia_source` | `VARCHAR` |
| `doses_shipped` | `DOUBLE` |
| `n_shipments` | `BIGINT` |
| `n_zip3s` | `BIGINT` |
| `n_states` | `BIGINT` |
| `min_ship_date` | `VARCHAR` |
| `max_ship_date` | `VARCHAR` |

### `us_foia_zip3_lot_shipments` (`260,287` rows)
US federal CDC FOIA doses shipped by ZIP3 x canonical lot

| Column | DuckDB Type |
|---|---|
| `ZIP3` | `VARCHAR` |
| `VAX_LOT` | `VARCHAR` |
| `VAX_MANU` | `VARCHAR` |
| `foia_source` | `VARCHAR` |
| `doses_shipped` | `DOUBLE` |
| `n_shipments` | `BIGINT` |
| `state_hint` | `VARCHAR` |
| `min_ship_date` | `VARCHAR` |
| `max_ship_date` | `VARCHAR` |

### `us_foia_dated_zip3_lot_shipments` (`297,380` rows)
Moderna dated CDC FOIA shipments by ZIP3 x ship_week x canonical lot

| Column | DuckDB Type |
|---|---|
| `ZIP3` | `VARCHAR` |
| `STATE` | `VARCHAR` |
| `ship_week` | `VARCHAR` |
| `VAX_LOT` | `VARCHAR` |
| `VAX_MANU` | `VARCHAR` |
| `doses_shipped` | `DOUBLE` |
| `n_shipments` | `BIGINT` |

### `bridge_a_linkage_tiers_summary` (`9` rows)
De-identified Bridge A v-safe <-> VAERS linkage counts by age-match tier and manufacturer (zero individual IDs)

| Column | DuckDB Type |
|---|---|
| `age_tier` | `VARCHAR` |
| `mfr_norm` | `VARCHAR` |
| `linked_pairs` | `BIGINT` |
| `linked_people` | `BIGINT` |
| `linked_people_with_lot` | `BIGINT` |
| `distinct_lots` | `BIGINT` |

### `bridge_a_followup_quartile_summary` (`16` rows)
De-identified Bridge A 3-12m vax-date-anchored longitudinal check-in rates by age-match tier and LOO VAERS lot seriousness quartile

| Column | DuckDB Type |
|---|---|
| `age_tier` | `VARCHAR` |
| `quartile` | `BIGINT` |
| `n_people` | `BIGINT` |
| `mean_lot_serious_rate` | `DOUBLE` |
| `pct_3_12m_health_impact` | `DOUBLE` |
| `pct_3_12m_medical_care` | `DOUBLE` |

### `bridge_a_partial_correlations_summary` (`8` rows)
De-identified Bridge A confounder-adjusted partial correlations across age-match tiers (anchored 80-400d window, LOO union serious rate)

| Column | DuckDB Type |
|---|---|
| `tier` | `VARCHAR` |
| `outcome` | `VARCHAR` |
| `n` | `BIGINT` |
| `raw_r` | `DOUBLE` |
| `raw_p` | `DOUBLE` |
| `adj_r` | `DOUBLE` |
| `adj_p` | `DOUBLE` |
| `df` | `BIGINT` |
| `rank` | `BIGINT` |
| `beta` | `DOUBLE` |
| `n_clusters` | `BIGINT` |
| `cluster_se` | `DOUBLE` |
| `cluster_p` | `DOUBLE` |
| `age_control_source` | `VARCHAR` |
| `lot_rate_definition` | `VARCHAR` |
| `followup_window_definition` | `VARCHAR` |

### `bridge_b_state_week_cells` (`2,077` rows)
Leave-One-State-Out unified-VAERS-policy lot exposure vs v-safe Day 0-7 check-in rates

| Column | DuckDB Type |
|---|---|
| `state` | `VARCHAR` |
| `vax_week` | `TIMESTAMP` |
| `mfr` | `VARCHAR` |
| `n_vsafe_people` | `BIGINT` |
| `n_vsafe_hosp` | `DOUBLE` |
| `n_vsafe_er_plus` | `DOUBLE` |
| `n_vsafe_impact` | `DOUBLE` |
| `vsafe_hosp_rate` | `DOUBLE` |
| `vsafe_er_plus_rate` | `DOUBLE` |
| `vsafe_impact_rate` | `DOUBLE` |
| `n_vaers_cell_reports` | `DOUBLE` |
| `n_lots_in_cell` | `BIGINT` |
| `loso_lot_hosp_rate` | `DOUBLE` |

### `bridge_c_us_lots_with_denominators` (`474` rows)
US canonical lots joined with CDC FOIA doses_shipped & unified-policy per-100k rates

| Column | DuckDB Type |
|---|---|
| `VAX_LOT` | `VARCHAR` |
| `VAX_MANU` | `VARCHAR` |
| `foia_source` | `VARCHAR` |
| `doses_shipped` | `DOUBLE` |
| `n_zip3s` | `BIGINT` |
| `min_ship_date` | `VARCHAR` |
| `max_ship_date` | `VARCHAR` |
| `total_reports` | `BIGINT` |
| `serious_count` | `BIGINT` |
| `death_count` | `BIGINT` |
| `hospitalized_count` | `BIGINT` |
| `mean_age` | `DOUBLE` |
| `pct_female` | `DOUBLE` |
| `median_month` | `VARCHAR` |
| `reports_per_100k` | `DOUBLE` |
| `serious_per_100k` | `DOUBLE` |
| `deaths_per_100k` | `DOUBLE` |

### `czech_mzcr_population_2024_01` (`12,597,668` rows)
Official Czech Ministry of Health / UZIS NR-26-30 (2024-01) registry (12,597,668 rows; filter infection_seq IS NULL OR infection_seq = 1 for 12,125,969 person-level cohort; covid_death_week is ISIN Umrti marker, death_week is LPZ DatumUmrtiLPZ)

| Column | DuckDB Type |
|---|---|
| `row_id` | `VARCHAR` |
| `infection_seq` | `INTEGER` |
| `sex` | `VARCHAR` |
| `birth_cohort` | `VARCHAR` |
| `positivity_week` | `VARCHAR` |
| `dcci` | `INTEGER` |
| `dose1_week` | `VARCHAR` |
| `dose2_week` | `VARCHAR` |
| `dose3_week` | `VARCHAR` |
| `dose1_code` | `VARCHAR` |
| `dose2_code` | `VARCHAR` |
| `dose3_code` | `VARCHAR` |
| `death_week` | `VARCHAR` |
| `covid_death_week` | `VARCHAR` |
| `any_covid_hosp` | `VARCHAR` |
| `long_covid` | `VARCHAR` |

> **Field note (`death_week` vs legacy `covid_death_week`):** `death_week` maps to ÚZIS Field 51 (`DatumUmrtiLPZ`, all-cause death week from the LPZ death-certificate registry). Legacy column name `covid_death_week` maps to ÚZIS Field 8 (`Umrti`), an ISIN infection-surveillance death-with-COVID marker — **not** an ICD-10 underlying cause-of-death classification (`1,180` retained person rows have `Umrti` where `DatumUmrtiLPZ` is missing [`827`] or differs by week [`353`], and `85` `Umrti` markers appear on excluded `infection_seq >= 2` re-infection rows). Filter `infection_seq IS NULL OR infection_seq = 1` for the `12,125,969` 1-row-per-person cohort.

### `vsafe_free_text_scored_redacted/` (`7,096,111` rows across `13` Parquet shards)
All shards use SNAPPY compression and the same nullable Arrow schema (`large_string` for text fields, `int64` for severity). Targeted manual PII redaction (44 of 7,096,111 rows modified, 0.0006%, documented in [REDACTIONS.md](REDACTIONS.md)).

| Column | DuckDB Type |
|---|---|
| `REGISTRANT_CODE` | `VARCHAR` |
| `STARTED_ON` | `VARCHAR` |
| `SURVEY_STATIC_ID` | `VARCHAR` |
| `text` | `VARCHAR` |
| `severity` | `BIGINT` |
