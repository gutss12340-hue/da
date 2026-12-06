# Assignment 3 — TGF Resource Allocation Analysis

**Student:** Bardan Tamang  
**Project:** Data Detectives  
**Dataset:** `Resource_Allocation_Records_Original.csv`  
**Scope:** TGF resource authorizations, 1 January–31 December 2075  
**Tool:** [Open the TGF Data Detectives tool](../../tgf-resource-analysis.html)

## Project access

- [GitHub portfolio](https://gutss12340-hue.github.io/da/)
- [TGF analysis tool](https://gutss12340-hue.github.io/da/tgf-resource-analysis.html)
- [Data Detectives Google Drive folder](https://drive.google.com/drive/folders/1E7k_uIBdw2sGuROZoWoKdrvDEeXOY62s?usp=drive_link)
- [Parent Data Detectives project folder](https://github.com/gutss12340-hue/da/tree/main/data-detective)

## Dataset inspection

The supplied original CSV contains **1,008 records and 16 columns**. The original file is kept unchanged; upload it into the browser tool and export a separate cleaned copy only after reviewing proposed changes.

Initial checks of the original dataset found:

- 8 exact duplicate rows, corresponding to 8 repeated TransactionID groups.
- No conflicting TransactionID groups in which the repeated ID has different record details.
- 99 blank `Amount` values; 97 are Pending records and 2 are Approved records. These must not be filled with guessed values.
- 251 blank `ProjectCode` values occur on Operations records; this may be structurally expected and should not be treated as a confirmed error without further evidence.
- 3 negative `Amount` values (TransactionIDs P-0050, P-0190 and P-0466). These are flagged for investigation, not automatically changed.
- Dates span 2075-01-01 through 2075-12-31.

These are initial observations from the original file, not a claim that every issue has been resolved. Verify them in the tool before using them in the final report.

## Tool functions

The HTML tool supports:

1. CSV upload, row/column counts, type suggestions and a record preview.
2. Search, sorting, filtering, complete field viewing and direct manual edits.
3. Data-quality checks, a preview-before-apply whitespace cleanup rule, duplicate-row review and a change log.
4. Count, total, mean, median, mode, minimum, maximum, range and population standard deviation.
5. Charts and inclusive-quartile 1.5×IQR outlier detection, with a comparison of summaries before and after excluding outliers using the same original fences.
6. Separate cleaned CSV and change-log exports.

## Submission checklist

- [ ] Upload the original CSV and inspect all 1,008 records.
- [ ] Review the duplicate, missing, invalid and conflicting-ID checks.
- [ ] Decide which flagged values can be corrected from evidence; leave unresolved values documented.
- [ ] Preview and apply only justified corrections.
- [ ] Recalculate statistics and outlier analysis after changes.
- [ ] Export the cleaned CSV and change log.
- [ ] Complete the R1–R4 report with screenshots, tables and evidence from the tool.
- [ ] Save the original CSV, cleaned CSV, change log, report and assignment copy in the Assignment 3 Google Drive folder.

## Important data-handling note

Do not overwrite the original CSV. Missing values, negative amounts and duplicate records require contextual review. The tool deliberately flags suspicious values instead of silently inventing replacements.
