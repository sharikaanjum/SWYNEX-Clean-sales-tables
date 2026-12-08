# Task 01 – Clean Sales Tables (Power BI Internship, Swynex)

**Author:** Sharika Anjum F
**Project:** Management reporting (simulated)
**Date:** 8 December 2026

> All data in this repository is synthetic or supplied practice data. No real customer, student or company records are used.

## 1. Purpose

Clean the sales table in Power Query by setting correct column types and auditing duplicate `sale_id` values, then prove the work with documented validation tests.

## 2. Tools

- Power BI Desktop (Power Query Editor), version 2.160.1233.0 (64-bit, November 2026)
- Microsoft Excel (validation sheet)

## 3. Inputs

| File | Description |
|---|---|
| `practice-data.csv` | Supplied practice input. 160 rows, 7 fields: sale_id, date, region, product, units, price, cost |
| `data-dictionary.csv` | Supplied field descriptions |
| `synthetic-test-data.csv` | **Synthetic** test file created for validation. 10 rows with planted problems: duplicate ID `SALE-9001`, empty `units` for `SALE-9003`, negative price for `SALE-9004` |
| `validation-template.csv` | Supplied validation template |

## 4. Original-to-output workflow

```
practice-data.csv
   -> Power Query: load CSV, promote headers
   -> Set column types (Set_Column_Types)
   -> Clean_Sales (output query, 160 rows)
   -> Audit_DuplicateSaleIDs (reference of Clean_Sales:
        Group By sale_id, Count Rows, keep Count > 1)
   -> Result: 0 duplicate sale IDs

synthetic-test-data.csv
   -> Test_Synthetic (same type steps)
   -> Test_Audit_Duplicates (same audit logic)
   -> Result: SALE-9001 found with Count = 2
```

Queries in `SalesCleaning.pbix`: `Clean_Sales`, `Audit_DuplicateSaleIDs`, `practice-data csv`, `Test_Synthetic`, `Test_Audit_Duplicates`.

## 5. Column types chosen

| Column | Type | Reason |
|---|---|---|
| sale_id | Text | Identifier; the data dictionary says to preserve as text |
| date | Date | Values contain a date only (no time) |
| region | Text | Category name |
| product | Text | Category name |
| units | Whole Number | Quantity sold, no decimals in the data |
| price | Whole Number | All values are whole numbers in this file |
| cost | Whole Number | All values are whole numbers in this file |

## 6. Assumptions

- `sale_id` should be unique; any repeat is treated as a duplicate to report.
- Price and cost are in the same currency and unit.
- The data dictionary describes `date` as "ISO date/time", but the file contains dates only, so the Date type was used.
- Dates display as day/month/year because of my computer's regional settings.

## 7. Decisions

- Duplicates are **audited and reported**, not deleted.
- Missing values are **not filled or removed silently**; they stay as `null`.
- Negative prices are **flagged for review**, not corrected.
- The audit is a separate reference query, so the cleaned table stays unchanged.

## 8. Validation summary

Full details are in `validation-template-completed.xlsx`. Screenshots are in `03_evidence/`.

| Test | Case | Result | Evidence |
|---|---|---|---|
| T01 | Normal input (practice-data.csv) | Pass: 160 rows, types set, audit table empty | `02_types.png`, `03_audit_zero_duplicates.png` |
| T02 | Missing input (empty units, SALE-9003) | Pass: shown as null, row kept | `05_missing_units_null.png` |
| T03 | Duplicate sale_id | Pass: SALE-9001 listed with Count 2 | `04_audit_finds_duplicate.png` |
| T04 | Negative price | Pass: only SALE-9004 returned by the filter | `06_negative_price.png` |

## 9. How to reproduce

1. Open `02_working/SalesCleaning.pbix` in Power BI Desktop.
2. Click **Home > Transform data**.
3. If a `DataSource.NotFound` error appears, click the gear icon next to **Source** in Applied Steps for `Clean_Sales`, `practice-data csv` and `Test_Synthetic`, and browse to the CSV files in `01_original/`.
4. Check the Applied Steps and compare the results with the validation table above.

## 10. Limitations

- The practice file had no duplicate, missing or invalid values, so the audit logic was proven on **synthetic data only**.
- Both datasets are small (160 and 10 rows).
- File paths in Power Query are absolute. If the folder is moved, the Source step must be updated.
- Only column types and duplicate sale IDs were in scope; other quality rules (for example, price must be greater than cost) were not applied.

## 11. Repository structure

```
01_original/    practice-data.csv, data-dictionary.csv, synthetic-test-data.csv, validation-template.csv
02_working/     SalesCleaning.pbix
03_evidence/    screenshots, validation-template-completed.xlsx
README.md
```
