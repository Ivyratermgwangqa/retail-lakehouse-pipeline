# SUBMISSION.md

## Tooling choice

I used **plain SQL in Databricks notebooks** for all transformations. This is a complete answer for the assessment because the logic is explicit, readable, and runnable without additional tooling. In production I would use Lakeflow Declarative Pipelines or dbt for version-controlled, incremental pipelines (see below).

## How to run

### Prerequisites

1. A Databricks workspace with a catalog called `workspace`.
2. Schemas: `raw`, `curated_silver`, `domain_silver`, `gold`, `audit`.
3. Upload the four CSV files (`but000.csv`, `adrc.csv`, `mara.csv`, `posdw_tlogf.csv`) to a volume or path accessible to the workspace.

### Execution order

Run the notebooks in this order:

| Step | Notebook | What it does |
|---|---|---|
| 1 | `01_load_raw` | Loads four CSVs into `workspace.raw.*` (all columns as strings). Verify: `SELECT COUNT(*) FROM workspace.raw.pospdw_tlogf` = 116,694. |
| 2 | `02_profile_raw` | Profiles raw data: nulls, casts, leading zeros, distributions, duplicates, address overlaps. |
| 3 | `03_curated_silver` | Cleans and deduplicates into `workspace.curated_silver.*`. |
| 4 | `04_domain_silver` | Builds dimensions and `fact_sales` in `workspace.domain_silver.*`. |
| 5 | `05_gold_site` | Builds `workspace.gold.zrpt_sales_site_m` (144 rows). |
| 6 | `07_parity_validation` | Computes the set digest and checks it against the published digest. |
| 7 | `06_gold_region` | Builds `workspace.gold.zrpt_sales_region_m` (120 rows). |
| 8 | `08_finance_reconciliation` | Builds the bridge and reconciliation tables. |
| 9 | `09_tests` | Runs 13 assertions into `workspace.audit.test_results`. |
| 10 | `10_evidence_export` | Produces concise evidence outputs for submission. |

### Verification

All 13 tests in `workspace.audit.test_results` should show `PASS`.

## Assumptions

1. **Transaction grain**: One row per `RETAILSTOREID + BUSINESSDAYDATE + TRANSINDEX + LINEITEM`.
2. **POSDW_TLOGF deduplication**: ZZSEQ is per-row, not per-delivery-batch. Profiling proved each store/day/sequence combination has exactly one row. Deduplication removes 1,577 duplicate line keys by keeping the highest ZZSEQ per line key (116,694 → 115,117).
3. **BUT000 versioning**: Highest ZZSEQ per partner gives the current record (5,326 → 4,000).
4. **MARA**: No deduplication needed (600 unique materials).
5. **ADRC validity**: Intervals are inclusive (`valid_from_date` ≤ business date ≤ `valid_to_date`) and non-overlapping (0 overlaps confirmed).
6. **Customer region**: Selected at `BUSINESSDAYDATE` using ADRC validity dates. Missing regions mapped to `UNASSIGNED`.
7. **Signed net value**: `S` (debit) → +amount, `H` (credit) → −amount. No other SHKZG values exist in the data.
8. **Rounding**: Transaction precision retained; aggregation first, then represent to two decimals.
9. **Authorised stores**: 12 sites (1001, 1002, 1003, 1007, 1010, 1011, 1015, 1017, 1019, 1020, 1021, 1023).
10. **Finance scope**: 13 stores (1000, 1001, 1002, 1004, 1007, 1008, 1010, 1012, 1013, 1019, 1021, 1022, 1023) — different from the 12 authorised report stores.

## Source surprises

### 1. POSDW_TLOGF ZZSEQ is per-row, not per-delivery-batch

The spec and metadata described ZZSEQ as a delivery-batch sequence, implying a "winning delivery" concept. Profiling proved ZZSEQ is per-row: each store/day/sequence combination has exactly one row. The original curated silver logic kept only 1 row per store per business day (8,749 rows from 116,694 — 92.5% data loss). Fixed by deduplicating only on the actual duplicate line keys (store + date + trans + line), keeping the highest ZZSEQ per key.

### 2. BUT000 and ADRC have duplicates; MARA does not

BUT000 has 5,326 rows with 4,000 distinct partners (highest ZZSEQ dedup). ADRC has 4,714 rows with some addresses having multiple validity periods. MARA has 600 rows, all unique.

### 3. ADRC address intervals do not overlap

Self-join test confirmed 0 overlapping intervals per customer. The temporal join in fact_sales cannot multiply rows.

### 4. LTRIM returns empty string in Databricks SQL

`LTRIM('000123')` returns an empty string instead of `'123'` in Databricks SQL. Used `REGEXP_REPLACE` instead for ALPHA normalisation and leading-zero analysis.

### 5. No NULL transaction types or material types

All transaction_type values are `SALE` or `VOID`. All material_type values are `ZFSH`, `ZOTC`, `ZBTY`, or `ZDIS`. No NULLs to handle.

### 6. Finance uses 13 stores, not the 12 authorised report stores

##### The Finance control total of R22,666,422.76 is SALE non-VOID non-ZDIS at 13 specific stores, which differ from the 12 authorised report stores. 6 stores are Finance-only (1000, 1004, 1008, 1012, 1013, 1022), 5 are report-only (1003, 1011, 1015, 1017, 1020). This fully explains the R1,837,972.96 gap.
##### 
## Finance reconciliation

| Line | Reason | Value |
|---|---|---|
| 1 | Finance control total | R22,666,422.76 |
| 2 | Less: Finance-only store transactions (6 stores) | −R10,590,459.69 |
| 3 | Plus: Report-only store transactions (5 stores) | +R8,752,486.73 |
| 999 | Rebuilt legacy report total | R20,828,449.80 |
| | **Unexplained difference** | **R0.00** |

The reconciliation is built on `workspace.gold.finance_transaction_bridge`, which has one row per transaction line with a mutually exclusive `difference_reason` and a signed adjustment. All reasons come from line-level evidence; none are manually invented to balance.

## Parity evidence

| Metric | Actual | Expected |
|---|---|---|
| Row count | 144 | 144 |
| Set digest | `05824090946394a35cb3466aeba7ac64702d4befdad576e91227af65528cd220` | `05824090946394a35cb3466aeba7ac64702d4befdad576e91227af65528cd220` |
| Status | **PASS** | |

The digest is computed as: SHA-256 per canonical row (`site|month|net_sales` with 2-decimal formatting), sort row hashes ascending, concatenate without separator, SHA-256 the result.

## Region reasoning

The region report has 120 rows (10 regions × 12 months). The customer region is selected at `BUSINESSDAYDATE` using the ADRC validity interval (inclusive). Missing regions are mapped to `UNASSIGNED`. The 10 regions are: EC, FS, GP, KZN, LP, MP, NC, NW, UNASSIGNED, WC.

## Tests

13 tests in `workspace.audit.test_results`, all PASS:

| Test | Name |
|---|---|
| T01 | Raw POS row count (116,694) |
| T02 | Transaction key uniqueness (115,117 distinct) |
| T03 | Customer key uniqueness (4,000) |
| T04 | Product key uniqueness (600) |
| T05 | Address interval overlap (0) |
| T06 | Date cast failures (0) |
| T07 | Accepted SHKZG values (only S and H) |
| T08 | Join cardinality (115,117 = 115,117) |
| T09 | Authorisation leakage (0 unauthorised) |
| T10 | VOID and ZDIS leakage (0) |
| T11 | Gold grain and counts (144 site, 120 region) |
| T12 | Site digest parity (PASS) |
| T13 | Finance bridge equality (R0.00) |

## What I would build differently in production

1. **Lakeflow Declarative Pipelines**: Replace manual notebook execution with declarative pipelines for incremental processing, automatic retry, and data quality expectations at each layer.
2. **Version control**: Use a Git repository with Declarative Automation Bundles for reproducible deployments.
3. **SCD Type 2**: Implement proper slowly-changing dimensions for customer and address, rather than keeping only the current record.
4. **Unity Catalog grants**: Apply fine-grained access control on each schema and table.
5. **Monitoring and alerting**: Schedule the test suite to run after each pipeline update and alert on failures.
6. **Data quality expectations**: Add row-level expectations (e.g., `EXPECT signed_net_value IS NOT NULL WHEN amount IS NOT NULL`) in the pipeline.
7. **Separate Finance reconciliation**: Run the finance bridge as a separate pipeline triggered after the gold layer completes, with its own quality gates.
8. **Column-level lineage**: Use Unity Catalog lineage to trace which raw columns feed each gold metric.

## Screen recording

[[3 Minutes Recording Demonstration](https://www.loom.com/share/e4be1126e31f4682ac12c8c54196cdf5)]

