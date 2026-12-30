# Report 05 — What v-safe recorded about diagnoses, repeated health concerns and medical care

[Aggregate results](../tables/report05_complements_summary.json) · [Analysis script](https://github.com/afterdose/analysis/blob/main/pipeline/analyze_report05_complements.py) · [Dataset](https://huggingface.co/datasets/afterdose/vsafe-vaers-mzcr)

## Findings

- **Coding.** Of 5,315 person–term pairs without an exact active MedDRA match, 5,295 had an active code on a survey containing the strict mention. The data cannot establish which phrase a coder was responding to.
- **Follow-up.** At three months after Dose 2, 48,371 people said they believed their health problems might be related to vaccination. Of the 34,633 with an eligible six-month survey, 14,613 answered Yes again and 18,685 had a blank response field. At all three waves, 4,930 answered Yes, including 851 who also reported being unable to work, attend school or perform normal activities at every wave.
- **Care.** Of 10,094,310 registrants, 797,396 (7.90%) reported seeking care at least once in the main structured file. Among those reporting care, 679,277 (85.19% of care reporters, 6.73% of all registrants) specified a visit type. The remaining 118,119 never specified one.

These are descriptive counts from self-reports. They cannot establish clinical diagnoses, incidence or vaccine causality. Each section uses a different denominator.

## 1. What else was coded on the same survey?

[Report 02, Table 2](../02-meddra-gaps-and-multi-model-aesi-verification/REPORT.md) compares strict mentions of 13 adverse events of special interest (AESIs) with active MedDRA preferred terms (PTs). We use the same exact PT lists and the `strict_confirmed` flags in `vsafe_aesi_registrants_by_term`. A **gap** means that the person had no active target PT on **any** survey in the November 2024 coding release.

The venous thromboembolism (VTE) hierarchy applies within each text (`vte_dedup_demoted`). The 29 people who described deep vein thrombosis (DVT) and pulmonary embolism (PE) in separate narratives count in both rows, giving 1,636 for DVT and 3,267 for PE. Only `vte_hierarchy_dedup_people` applies the hierarchy across texts for each person, reducing DVT to 1,607.

We match the full SHA-256 digest of lowercased, trimmed narrative text to a confirmed or promoted decision for its effective term. We retain only strict person–term pairs. We then match on person, survey form and calendar date, normalizing the two date formats. Multiple matching entries contribute at most one count per person and PT within an AESI. Several responses can share a survey key. A PT attached to that key could describe another response.

### Exact gaps and alternative active terms

**Same** counts people with any active PT on at least one matched survey. **Any** expands the search to every survey for that person. **Inactive target** counts gap cases with an inactive exact PT anywhere. It can overlap both columns. The last column gives the two most frequent active PTs on matching surveys. The JSON gives the top five in both scopes, breaking count ties alphabetically.

| AESI | Strict | Gap | Same | Zero on same | Any | Inactive target | Leading alternatives (people) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Myocarditis | 782 | 253 | 253 | 0 | 253 | 0 | Carditis (117), Chest pain (51) |
| Pericarditis | 1,571 | 486 | 485 | 1 | 485 | 1 | Pericardial effusion (298), Pre-existing disease (81) |
| Guillain–Barré | 323 | 88 | 88 | 0 | 88 | 2 | Pre-existing disease (68), Condition aggravated (18) |
| Deep vein thrombosis | 1,636 | 422 | 421 | 1 | 421 | 4 | Thrombosis (248), Office visit (72) |
| Seizure | 3,423 | 480 | 479 | 1 | 479 | 14 | Pre-existing disease (159), Seizure like phenomena (68) |
| Stroke | 6,092 | 856 | 852 | 4 | 853 | 18 | Pre-existing disease (180), Neurological symptom (130) |
| Anaphylaxis | 1,625 | 192 | 192 | 0 | 192 | 6 | Pre-existing disease (40), Unevaluable event (30) |
| Pulmonary embolism | 3,267 | 352 | 351 | 1 | 352 | 1 | Thrombosis (162), Pre-existing disease (67) |
| Facial paralysis | 3,537 | 313 | 310 | 3 | 312 | 13 | Pre-existing disease (96), Hypoaesthesia (54) |
| Syncope | 12,798 | 1,270 | 1,261 | 9 | 1,267 | 43 | Presyncope (670), Dizziness (497) |
| Heart attack | 3,644 | 323 | 323 | 0 | 323 | 4 | Cardiovascular symptom (89), Chest pain (74) |
| Miscarriage | 4,154 | 224 | 224 | 0 | 224 | 4 | Stillbirth (76), Pregnancy (38) |
| Death | 1,383 | 56 | 56 | 0 | 56 | 0 | Unevaluable event (28), Pre-existing disease (5) |

Across 44,235 strict person–term pairs there were 5,315 gaps. Of the 20 without active coding on the matching survey, 10 had an active PT elsewhere, bringing the any-survey count to 5,305. These totals count pairs. A person can contribute to multiple AESIs. The 110 inactive target matches use the November 2024 flags. Determining whether a term changed across releases is a separate comparison in Report 02.

### Overlapping markers and a mutually exclusive partition

We used three limited PT lists to describe the alternative codes. **Adjacent** uses a term-specific list, such as Carditis and Myopericarditis for myocarditis. **History** includes Pre-existing disease and Condition aggravated. **Symptom** covers selected symptom PTs such as Chest pain and Dizziness. The full lists are `ADJACENT`, `HISTORY` and `SYMPTOMS` in the script. The lists are exploratory and incomplete. Group membership does not establish diagnostic equivalence.

The first three numeric columns count overlapping markers on matching surveys. The remaining columns assign each gap to the first group present in the order adjacent, history, symptom, other active PT, inactive coding only, no matching code. A symptom marker can coexist with more specific coding.

| AESI | Any adjacent | Any history | Any symptom | Adjacent first | History next | Symptom next | Other active | Inactive only | None |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Myocarditis | 138 | 22 | 81 | 138 | 21 | 41 | 53 | 0 | 0 |
| Pericarditis | 324 | 81 | 112 | 324 | 67 | 39 | 55 | 0 | 1 |
| Guillain–Barré | 5 | 68 | 27 | 5 | 63 | 5 | 15 | 0 | 0 |
| Deep vein thrombosis | 248 | 71 | 47 | 248 | 62 | 14 | 97 | 0 | 1 |
| Seizure | 24 | 160 | 82 | 24 | 160 | 65 | 230 | 0 | 1 |
| Stroke | 7 | 180 | 204 | 7 | 180 | 172 | 493 | 0 | 4 |
| Anaphylaxis | 27 | 40 | 32 | 27 | 36 | 24 | 105 | 0 | 0 |
| Pulmonary embolism | 163 | 68 | 69 | 163 | 65 | 29 | 94 | 0 | 1 |
| Facial paralysis | 7 | 96 | 108 | 7 | 96 | 85 | 122 | 0 | 3 |
| Syncope | 670 | 66 | 683 | 670 | 42 | 361 | 188 | 0 | 9 |
| Heart attack | 1 | 67 | 116 | 1 | 67 | 107 | 148 | 0 | 0 |
| Miscarriage | 29 | 20 | 8 | 29 | 20 | 7 | 168 | 0 | 0 |
| Death | 0 | 5 | 3 | 0 | 5 | 1 | 50 | 0 | 0 |

Stillbirth in miscarriage, Seizure like phenomena in seizure, and broad terms such as Neurological symptom and Cardiovascular symptom fall outside the narrow `ADJACENT` and `SYMPTOMS` lists and count as **Other active** when no higher-priority marker is present.

For example, 117 of the 253 myocarditis gaps included Carditis and 21 included Myopericarditis. For Guillain–Barré, 68 of 88 gaps included Pre-existing disease. These patterns warrant different interpretations. A broader code may capture related information, and a historical condition may be unrelated to a new event. The model can also misclassify the mention. Neither a coding omission nor a new diagnosis can be inferred from disagreement alone.

## 2. How often did people report a possible link to vaccination after Dose 2?

We use the exact standard `vsafe-3-month-dose2`, `vsafe-6-month-dose2` and `vsafe-12-month-dose2` forms. We exclude separate dependent and under-three forms. Eligibility requires numeric days since vaccination in the inclusive ranges 80–120, 160–210 and 330–400 respectively. We exclude a person's wave if there is more than one in-window row. This affects 30 people at three months, 56 at six and 14 at twelve before restricting to the baseline cohort. We require an eligible three-month baseline and strictly increasing survey dates. People can return at twelve months after missing six months.

The CDC v-safe questionnaire asks respondents who report worse health at the three-, six- and twelve-month check-ins whether they believe their health problems might be related to their COVID-19 vaccination ([CDC v-safe protocol v3, pp. 52–53](https://www.cdc.gov/vaccine-safety-systems/media/pdfs/v-safe-protocol-v3-508.pdf)). The field `VACCINE_CAUSED_HEALTH_ISSUES` records their answer.

**Yes** and **No** are recorded responses. **Blank** means the survey exists but this field is empty, potentially because of questionnaire branching. **Missing** means there is no unique eligible survey in sequence. Neither absence establishes recovery. We can follow the recorded answers over time, but the released forms do not let us verify who reported worse health or who saw the question.

### What can we see about branching?

The `step1_structured.py` script selected 31 columns for the published `vsafe_health_checkins.parquet`, omitting `HEALTH_NOW_COMPARISON`. The separate under-three file includes that field and covers different forms. Before timing and uniqueness exclusions, `HEALTH_NOW` was populated on 0% of standard Dose-2 rows at three, six and twelve months. These data cannot distinguish skipped questions from routing or missing data.

| Form | Rows | Attribution blank | Health now populated | Health now populated among blanks |
| --- | ---: | ---: | ---: | ---: |
| 3 months | 4,509,746 | 4,427,887 | 0 | 0 |
| 6 months | 4,603,784 | 4,506,497 | 0 | 0 |
| 12 months | 2,803,504 | 2,711,635 | 0 | 0 |

### Three to six months

The first three response columns form the paired matrix. Adding Missing accounts for the complete baseline denominator.

| 3-month answer | 6m Yes | 6m No | 6m Blank | 6m Missing | Baseline |
| --- | ---: | ---: | ---: | ---: | ---: |
| Yes | 14,613 | 1,335 | 18,685 | 13,738 | 48,371 |
| No | 1,545 | 3,396 | 20,895 | 7,636 | 33,472 |
| Blank | 22,699 | 32,733 | 3,709,980 | 662,237 | 4,427,649 |

Among baseline Yes respondents with an eligible six-month survey, 14,613/34,633 (42.19%) repeated Yes, 1,335 answered No and 18,685 had a blank field. Among baseline No respondents, 1,545/25,836 (5.98%) answered Yes at six months. These percentages retain observed blanks in the denominator. The groups may differ in health status and in which questions they were shown.

### Follow-up available at each wave

The twelve-month column includes returners. The final column counts people with an eligible six-month survey who lack an eligible twelve-month survey.

| 3-month answer | Baseline | At 6m | Missing 6m | At 12m | Returned after missing 6m | All three | Lost after 6m |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Yes | 48,371 | 34,633 | 13,738 | 20,856 | 2,880 | 17,976 | 16,657 |
| No | 33,472 | 25,836 | 7,636 | 14,689 | 1,655 | 13,034 | 12,802 |
| Blank | 4,427,649 | 3,765,412 | 662,237 | 2,231,109 | 156,193 | 2,074,916 | 1,690,496 |
| All | 4,509,492 | 3,825,881 | 683,611 | 2,266,654 | 160,728 | 2,105,926 | 1,719,955 |

### Complete three-wave transition matrix

Each row identifies the three- and six-month answers. The first three numeric columns count people with complete survey follow-up, including blank answers. The last column shows attrition from each paired group. All paths, including returns after a missed wave, are available in the JSON.

| 3m → 6m | 12m Yes | 12m No | 12m Blank | 12m Missing |
| --- | ---: | ---: | ---: | ---: |
| Yes → Yes | 4,930 | 262 | 2,543 | 6,878 |
| Yes → No | 167 | 105 | 379 | 684 |
| Yes → Blank | 1,796 | 450 | 7,344 | 9,095 |
| No → Yes | 335 | 95 | 364 | 751 |
| No → No | 162 | 411 | 1,075 | 1,748 |
| No → Blank | 412 | 817 | 9,363 | 10,303 |
| Blank → Yes | 3,855 | 624 | 7,065 | 11,155 |
| Blank → No | 985 | 1,897 | 14,152 | 15,699 |
| Blank → Blank | 18,910 | 26,544 | 2,000,884 | 1,663,642 |

Of the 14,613 repeat-Yes respondents at six months, 7,735 had an eligible twelve-month form. The 4,930 third Yes answers represent 63.74% of those retained and 33.74% of the original repeat-Yes group. The first percentage conditions on return. The second keeps people with no eligible twelve-month form in the denominator.

### Window and observation-time sensitivity

The wider windows use days 75–135, 150–225 and 300–420. To separate the administrative cutoff from other sources of loss, the last row restricts the primary cohort to people whose implied vaccination date plus 400 days fell on or before August 1, 2022. We subtract the reported elapsed days from the three-month survey date to estimate that vaccination date. Timing errors and differences between early and late enrollees remain possible.

| Definition | Baseline (people) | 3m + 6m | All three | 3m Yes | Yes twice | Yes three times |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Primary | 4,509,492 | 3,825,881 | 2,105,926 | 48,371 | 14,613 | 4,930 |
| Wider | 4,509,493 | 3,825,892 | 2,105,962 | 48,371 | 14,613 | 4,930 |
| Full 400-day opportunity | 4,372,429 | 3,737,855 | 2,099,054 | 44,023 | 13,358 | 4,864 |

The wider windows leave both repeat-Yes counts unchanged. Even with the full 400 days of possible observation, only 2,099,054 of 4,372,429 baseline respondents supplied all three eligible surveys. The cutoff alone cannot explain the missing follow-up.

### Repeated functional impact and care

Each measure requires a positive report at **every** included wave among people answering Yes at every wave. The three-month and six-month comparison includes everyone with two Yes answers, regardless of what happened at twelve months. We count anyone who reported being unable to work, attend school or perform normal daily activities. The combined work-or-school response does not distinguish between the two. Care uses the Get care selection in `HEALTH_IMPACT`. A specified visit requires a populated `HEALTHCARE_VISITS` field. The measures can overlap and empty fields contribute no positive report.

| Yes at every wave | People | Unable every time | Care every time | Visit type every time |
| --- | ---: | ---: | ---: | ---: |
| 3 + 6 months | 14,613 | 3,517 (24.07%) | 2,662 (18.22%) | 1,972 (13.49%) |
| 3 + 6 + 12 months | 4,930 | 851 (17.26%) | 571 (11.58%) | 401 (8.13%) |

Below, denominators are repeat-Yes people within each group. Each stratification is separate. The JSON also includes specified visits for each group.

| Group | Yes twice | Unable twice | Care twice | Yes three times | Unable three times | Care three times |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Janssen | 54 | 17 | 10 | 7 | 1 | 0 |
| Moderna | 7,283 | 1,716 | 1,367 | 2,431 | 399 | 278 |
| Pfizer | 7,276 | 1,784 | 1,285 | 2,492 | 451 | 293 |
| Female | 11,129 | 2,752 | 2,139 | 3,812 | 670 | 475 |
| Male | 3,337 | 735 | 499 | 1,073 | 174 | 94 |
| Other/unknown | 147 | 30 | 24 | 45 | 7 | 2 |
| 18-44 | 2,660 | 789 | 728 | 910 | 188 | 143 |
| 45-64 | 4,946 | 1,444 | 1,270 | 1,858 | 403 | 293 |
| 65+ | 2,220 | 610 | 657 | 769 | 143 | 134 |
| <18 | 15 | 6 | 6 | 5 | 1 | 1 |
| Unknown/mixed | 4,772 | 668 | 1 | 1,388 | 116 | 0 |

Manufacturer is the recorded Dose-2 product. Sex comes from registration. The registrant file has no general age field. We use vaccination ages from the two published call-center files, accepting integers 0–115 only when all valid ages for a person fall in one band. Missing and conflicting bands stay together. This selected subset is strongly associated with reporting care. Age comparisons cannot represent all enrollees. Small groups, particularly Janssen, are unstable.

Each Yes answer records a belief at the time of that survey. Symptoms could have resolved and recurred, and different events could underlie different responses. Retention and survey routing can select respondents. This analysis does not measure continuous illness or establish its cause.

## 3. What does the medical-care percentage count?

We count each registered person once across doses and survey forms. The primary file covers structured check-ins through August 1, 2022. The sensitivity analysis appends the separate under-three file and deduplicates people again. Both columns use the same registration base. Someone without a check-in had no opportunity to report care in these files.

### Person-level waterfall

The broadest measure is a Get care selection in `HEALTH_IMPACT`. A visit type is any nonempty `HEALTHCARE_VISITS` response. In each analysis zero rows specified a visit type without also selecting care. A recorded selection alone does not establish an encounter from medical records.

| Measure | Main file | Main + under-three |
| --- | ---: | ---: |
| All registrants | 10,094,310 | 10,094,310 |
| At least one check-in | 9,552,126 | 9,565,928 |
| Selected care / registered | 797,396 (7.90%) | 798,405 (7.91%) |
| Selected care / respondents | 797,396 (8.35%) | 798,405 (8.35%) |
| Specified visit / registered | 679,277 (6.73%) | 680,210 (6.74%) |
| Specified visit / respondents | 679,277 (7.11%) | 680,210 (7.11%) |
| No type anywhere / registered | 118,119 (1.17%) | 118,195 (1.17%) |
| No type anywhere / respondents | 118,119 (1.24%) | 118,195 (1.24%) |

*Denominator note.* Of the 9,565,929 distinct non-null check-in IDs across both files in `VALIDATION.md`, one has no match in `vsafe_registrants`, leaving 9,565,928 registered respondents.

### Highest recorded care level versus inclusive counts

The first two columns assign each person to the highest level ever selected, reading down the table. The other columns count each type independently in the main file. A person can report several types on one form and repeat a type on different forms. The hierarchy ranks reported service types. It cannot measure clinical severity.

| Level | Highest, main | Highest, combined | Inclusive people, main | Inclusive rows, main |
| --- | ---: | ---: | ---: | ---: |
| Hospitalization | 71,911 | 71,928 | 71,911 | 83,690 |
| Emergency department | 107,112 | 107,199 | 155,362 | 179,393 |
| Outpatient or urgent care | 336,947 | 337,572 | 397,745 | 476,200 |
| Telehealth, virtual or email | 163,307 | 163,511 | 264,324 | 314,193 |
| Care with no type anywhere | 118,119 | 118,195 | — | — |
| Partition total | 797,396 | 798,405 | — | — |

For example, 264,324 people ever reported telehealth. Of these, 163,307 reported no higher tier. In all, 515,970 people (5.11% of registrants) selected outpatient, emergency or hospital care. The 118,119 people without any specified type cannot be assigned a setting.

### When was care reported?

The timing percentages use **1,060,209 care-positive check-ins** as the denominator. We use scheduled forms across doses. The first week includes day 0, daily days 1–6 and day 7. Weekly forms are days 14, 21, 28, 35 and 42. A form's scheduled horizon can differ from its recorded elapsed day. Counting actual `DAYS_SINCE` values of 0–7 instead gives 170,703 care-positive rows. The reported timing does not identify the visit date.

| Scheduled horizon | Care-positive check-ins | Share of care rows | People within horizon |
| --- | ---: | ---: | ---: |
| First week | 187,212 | 17.66% | 152,134 |
| Weeks 2–6 | 326,970 | 30.84% | 264,806 |
| Month 3 | 167,173 | 15.77% | 163,574 |
| Month 6 | 221,806 | 20.92% | 217,742 |
| Month 12 | 157,048 | 14.81% | 157,029 |

The monthly forms account for 546,027 (51.50%) of all care rows. Counts of people overlap across horizons. Longer recall intervals and different numbers of available forms preclude interpreting these shares as time-specific risks.

### How many people reported care more than once?

Of the 797,396 people reporting care, 625,204 selected it on one check-in and 172,192 (21.59%) on at least two. Multiple types on a single check-in count once. Repeat responses may describe the same visit. Removing 35 duplicate care-positive rows that match exactly across all 31 released columns reduces the repeat count from 172,192 to 172,175 (still 21.59%).

The manufacturer breakdown uses a single recorded Dose-1 manufacturer to classify the person across all later surveys. Other products and ambiguous or absent labels are pooled. This does not assign individual encounters to a vaccine. Age bands use the selected call-center subset described above.

| Group | Care reporters | One check-in | Two or more (% of group) |
| --- | ---: | ---: | ---: |
| Janssen | 39,634 | 31,061 | 8,573 (21.63%) |
| Moderna | 374,358 | 292,459 | 81,899 (21.88%) |
| Other/unknown | 79 | 69 | 10 (12.66%) |
| Pfizer | 383,325 | 301,615 | 81,710 (21.32%) |
| 18-44 | 209,963 | 167,727 | 42,236 (20.12%) |
| 45-64 | 274,893 | 213,633 | 61,260 (22.29%) |
| 65+ | 187,134 | 143,024 | 44,110 (23.57%) |
| <18 | 11,536 | 9,932 | 1,604 (13.90%) |
| Unknown/mixed | 113,870 | 90,888 | 22,982 (20.18%) |

### Why the historical 7.7% and this 7.90% can differ

The [OpenVSafe analysis index](https://openvsafe.org/analysis) describes an earlier estimate of about 7.7% among roughly ten million registrants. We cannot identify the exact historical extraction and inclusion rules from that headline. Holding the 10,094,310-person registration denominator fixed, the main file shows 584,970 distinct reporters through December 2021, 782,444 through June 2022 and 797,396 through August 1, 2022. The last interval adds 14,952 people, about 0.15 percentage points. This demonstrates sensitivity to the observation cutoff. It does not reconstruct the earlier release or establish the reason for the entire difference. Later 2022 narrative submissions do not extend the structured observation period.

## Reproduce the results

Use the downloaded dataset root containing `tables/`. From the [analysis repository](https://github.com/afterdose/analysis), with Python 3.12 or 3.13 and the dependencies in `requirements.txt` installed, run the following. Substitute the local download directory for the example path. Keep outputs outside the dataset.

```bash
DATA="./vsafe-vaers-mzcr"
python pipeline/analyze_report05_complements.py --staging-dir "$DATA" --output-dir ./report05-output
python validate/verify_reports.py --staging-dir "$DATA"
```

The script also accepts `--data-dir "$DATA/tables"`. It writes one aggregate JSON file. Place the reports checkout beside analysis for comparisons against the [published summary](../tables/report05_complements_summary.json). The verifier recounts the tables independently. For a byte comparison, run `cmp report05-output/report05_complements_summary.json ../reports/tables/report05_complements_summary.json`.

Inputs are the released `vsafe_` Parquets. The crosswalk uses `aesi_adjudication_decisions`, `aesi_registrants_by_term`, `meddra_202411` and all 13 `free_text_scored_redacted/` shards. Follow-up and care use `health_checkins`, with `health_checkins_u3` added only for the combined care analysis. `registrants`, `vaccinations`, `call_center_reports` and `call_center_gdit` supply denominators or group labels. No new model judgments are required.
