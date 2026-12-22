# Retail Lakehouse Pipeline

Personal data engineering project: rebuilding two legacy SAP-style retail sales reports as a modern, fully tested lakehouse pipeline on Databricks.

**The scenario:** a retailer needs to retire two legacy reports — `ZRPT_SALES_SITE_M` (monthly net sales per store) and `ZRPT_SALES_REGION_M` (monthly net sales per region) — originally produced by an old SAP system. This project rebuilds them from four raw source extracts with a fully auditable, validated pipeline, and proves the rebuilt numbers are identical to the legacy output.

## Architecture

Medallion architecture with plain SQL in Databricks notebooks, all layers in Unity Catalog:

```
raw CSVs
   -> workspace.raw            (loads, all strings)
   -> workspace.curated_silver (cleaning + deduplication at true grain)
   -> workspace.domain_silver  (dimensions + fact_sales with temporal join)
   -> workspace.gold           (zrpt_sales_site_m, zrpt_sales_region_m)
   -> workspace.audit          (automated tests, reconciliation, evidence)
```

## Highlights

- **Data profiling first**: nulls, type casts, leading zeros, duplicates and address-interval overlaps profiled before any transformation, with load-bearing findings documented in PROJECT_NOTES.md
- **Correct deduplication grain**: profiling proved ZZSEQ is per-row, not per-delivery-batch; naive dedup would have thrown away 92.5% of transactions
- **Temporal join**: customer region resolved at transaction date via ADRC validity intervals (inclusive, proven non-overlapping)
- **Parity validation**: SHA-256 set digest of the rebuilt report matches the legacy report exactly (144 rows, 12 stores x 12 months)
- **Finance reconciliation**: line-level bridge explains a R1.8M gap between finance control totals and report totals to R0.00 unexplained — no manual plugs
- **13 automated tests** covering grain, uniqueness, leakage, join cardinality, parity and reconciliation, all passing

## How to run

Requires a Databricks workspace with Unity Catalog. See PROJECT_NOTES.md for prerequisites, execution order, assumptions and verification.

## Notebooks

| # | Notebook | Purpose |
|---|---|---|
| 00 | 00_setup | Creates schemas and volumes |
| 01 | 01_load_raw | Loads four source CSVs into raw |
| 02 | 02_profile_raw | Profiles raw data quality |
| 03 | 03_curated_silver | Cleans and deduplicates |
| 04 | 04_domain_silver | Builds dimensions and fact_sales |
| 05 | 05_gold_site | Builds the per-store report |
| 06 | 06_gold_region | Builds the per-region report |
| 07 | 07_parity_validation | SHA-256 set digest vs legacy report |
| 08 | 08_finance_reconciliation | Line-level reconciliation bridge |
| 09 | 09_tests | 13 assertions, all PASS |
| 10 | 10_evidence_export | Summary outputs for review |

## Tech

Databricks, Spark SQL, Unity Catalog, Delta Lake
