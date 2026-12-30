# Redaction Log

## Background

The CDC v-safe free-text data released under FOIA was partially
redacted by CDC using `(b)(6)` markers. That redaction was incomplete.
A manual review of all pattern-matched entries found personal
information that CDC missed.

Afterdose minimizes direct identifiers in public FOIA releases. This targeted
process does not guarantee anonymity or remove every date.

## Process

1. Pattern matching identified 220 candidate entries containing
   phone numbers, email addresses, names, dates of birth, or
   street addresses. Of 7,096,111 total free-text rows, these
   220 entries (0.003%) were flagged for review.

2. Every candidate was reviewed by hand. Each entry received one
   of two decisions:
   - **keep**: not PII, or already redacted by CDC, or public info
   - **delete**: contains unredacted personal identifier(s)

3. Redacted entries have only the identifier portion replaced
   with a typed placeholder (XXX-XXX-XXXX, [NAME], [DOB], etc.).
   Surrounding medical text is preserved. 44 rows across
   7,096,111 total (0.0006%) were modified (matching the 44
   row-scoped entries in `pii_redactions.json` and the summary
   table below).

4. An additional insurance and Medicare screen identified one further
   row with two sensitive references. Both were masked in the narrative
   and its normalized lookup key. Counts below include this row.

5. The decision log contains original text and is withheld.

## What was removed and why

| Category | Patterns | Rows | Replacement | Reason |
|----------|----------|------|-------------|--------|
| Personal phone numbers | 35 | 35 | XXX-XXX-XXXX | Callback requests, personal numbers embedded in symptom text |
| Personal email addresses | 3 | 3 | [REDACTED EMAIL] | Personal email addresses |
| Full names | 7 | 6 | [NAME] | Self-identified or named third parties (some rows have multiple names) |
| First name only | 2 | 2 | [FIRST NAME] | First name in self-identification or alongside an exact death date |
| Date of birth | 1 | 1 | [DOB] | Full DOB typed into free text |
| Street address | 1 | 1 | [STREET ADDRESS] | Residential address typed into free text |
| Death date | 2 | 2 | [DATE] | Exact death date in entries where a name was not CDC-redacted |
| Twins birth date | 1 | 1 | [DATE] | Specific birth date of preterm twins |
| Death time | 1 | 1 | [TIME] | Exact time of death in the same entry as the death date |
| Prescription reference | 1 | 1 | [PRESCRIPTION REFERENCE] | Personal health-plan reference |
| Medicare appeal reference | 1 | 1 | [APPEAL REFERENCE] | Individual appeal identifier |
| **Total** | **55** | **44** | | 43 initial redactions and one additional row (rows with multiple identifiers counted once) |

Most removed entries are people asking CDC to call them back,
paired with their medical complaints (e.g. "I have Bell's Palsy.
please call [phone]"). These entries pair a direct identifier
with health information.

## What was NOT removed

- CDC `(b)(6)` redacted entries — already handled
- Public/institutional contact info (CDC email, pharmacy numbers,
  government hotlines, provider offices named by the patient)
- URLs (links to medical articles, news stories)
- First names without other identifiers
- General insurance and Medicare mentions without personal identifiers
- Blood pressure readings that matched email regex (false positive)
- Medical shorthand that matched patterns (false positive)

## Partial CDC redactions

- **Repeated identifiers:** Where CDC redacted one mention of a personal name in a free-text entry but missed a second mention alongside an exact date, both the missed name and date were replaced with typed placeholders (`[FIRST NAME]`, `[DATE]`).

## Kept vs. Redacted Policy Notes

- **Dates in general narrative:** Dates appearing in entries where all personal identifiers are already CDC-redacted with `(b)(6)` are retained because the date alone does not identify the registrant. Where a personal name was NOT CDC-redacted, both the name and associated exact date are redacted.
- **High-specificity birth/delivery circumstances:** Exact birth or delivery dates paired with rare, identifying family/clinical circumstances (such as preterm multiple-gestation details) are redacted to `[DATE]` even when no personal name is present.
- **First names:** Standalone first names are redacted only in self-identification contexts or alongside other quasi-identifiers, and retained when referring to public figures or appearing without other identifying details.
