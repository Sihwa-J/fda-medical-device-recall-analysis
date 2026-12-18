# FDA Medical Device Safety & Recall Analysis

**Tech Stack:** Python, Pandas, SQLite, SQL (CTE, JOIN, Aggregations), Power BI  
**Domain:** Medical Devices & Regulatory Safety  
**Pipeline:** Python (Pandas) -> SQLite (`fda_supply_chain.db`) -> SQL Aggregation -> BI Dashboard

---

## 1. Executive Summary & Project Scope

Medical device recalls affect patient safety and supply chain stability. However, manufacturer records and safety metadata remain fragmented across public databases. This project examines how data quality impacts healthcare risk monitoring. It builds an end-to-end data pipeline for FDA medical device master records and recall events. Raw records were cleaned, standardized, and loaded into a SQLite database (`fda_supply_chain.db`). SQL queries then transformed these records into three summary tables for BI dashboards.

* **Data Source & Scope:** Public FDA (openFDA) recall records and NLM AccessGUDID device registry datasets, downloaded as bulk ZIP files. The pipeline joins the full recall dataset (60,008 events) with a 100,000-device master sample.
* **Data Cleaning:** Normalized manufacturer names by standardizing letter casing and stripping legal suffixes (`Corp.`, `LLC`, `Inc.`). This step aligns recall counts across inconsistent entries.
* **Core Objective:** This project identifies manufacturers with high recall volumes, tracks historical recall categories, and measures missing safety information rates across device classes. These findings support regulatory and supply chain risk monitoring.

---

## 2. Data Pipeline Architecture

1. **Data Ingestion & Cleaning (`Python` / `Pandas`)**
   * Standardized manufacturer names (`clean_manufacturer`).
   * Grouped device classes (`category_clean`).
   * Created a binary flag for missing safety fields (`has_missing_safety_info`).
   * Parsed recall years and root-cause categories.
2. **Relational Modeling (`SQLite`)**
   * Loaded normalized data into two core tables: `dim_devices` (master device dimension) and `fact_recalls` (recall enforcement fact table).
3. **Analytical Aggregation (`SQL`)**
   * Used `WITH` (CTEs), `LEFT JOIN`, `GROUP BY`, and `COALESCE` to export three BI-ready CSV files:
     * `summary_manufacturer_risk.csv`
     * `summary_yearly_recalls.csv`
     * `summary_device_category.csv`

---

## 3. Key Findings: Manufacturer Risk Summary (Top 5)

The table lists the top 5 manufacturers by total recall count, along with their device counts and missing safety information rates in the master sample.

**Table 1: Top 5 Manufacturers by Total Recalls**

| Manufacturer (Standardized) | Total Devices (Sample) | Missing Safety Info (%) | Total Recalls |
| :--- | ---: | ---: | ---: |
| BAXTER HEALTHCARE | 5 | 40.00% | 761 |
| BIOMET | 6 | 16.67% | 547 |
| B BRAUN | 2 | 0.00% | 511 |
| SMITH NEPHEW | 999 | 52.75% | 452 |
| HOWMEDICA OSTEONICS | 14,997 | 59.65% | 251 |

* **High Recall Concentration:** `BAXTER HEALTHCARE` (761), `BIOMET` (547), and `B BRAUN` (511) recorded the highest recall volumes.
* **Key Takeaway:** High recall counts cluster in a few manufacturers. This supports focused vendor monitoring and targeted quality audits.

---

## 4. Safety Information Completeness by Device Category

Analysis of the 100,000-row master device table shows wide gaps in safety information across categories.

**Table 2: Device Counts and Missing Safety Information Rates by Category (n = 100,000)**

| Device Category | Total Devices | Missing Safety Info (%) |
| :--- | ---: | ---: |
| Prescription (Rx) Device | 77,037 | 67.41% |
| General / Other Device | 19,791 | 92.32% |
| Procedure Kit / Tray | 2,678 | 41.41% |
| Over-The-Counter (OTC) Device | 435 | 97.24% |
| Combination Product | 59 | 45.76% |

* **Highest Missing Rates:** `Over-The-Counter (OTC)` devices (97.24%) and `General / Other` devices (92.32%) show the largest gaps.
* **Gaps in Regulated Devices:** `Prescription (Rx)` devices still show a 67.41% missing rate, higher than `Combination Products` (45.76%) and `Procedure Kits / Trays` (41.41%).
* **Key Takeaway:** Safety metadata documentation varies by regulatory classification. Standardizing reporting requirements can help close these gaps, especially in OTC and general-use categories.

---

## 5. Historical Recall Trends & Limitations

* **Reporting Window:** Earliest records begin in 1997-2000 and cover categories such as `Component & Structural Failure`, `Other / Operational`, and `Sterility & Contamination`. The dashboard filters to 2012 onward to show recent recall volume.
* **Data Sampling Limitation:** `fact_recalls` contains the full 60,008-row dataset, while `dim_devices` uses a 100,000-row sample. High-recall manufacturers such as `BAXTER HEALTHCARE` and `B BRAUN` show low device counts in the joined table. Future runs should load the full master registry before computing per-device recall rates.

---

## 6. BI Dashboard Overview & Future Improvements

![FDA Medical Device Recall & Safety Metadata Analysis Dashboard](dashboard.png)

*Figure 1: Interactive BI dashboard covering 60,008 recalls, 100,000 sampled devices, and a 71.76% overall missing safety rate (2012-2026).*

* **Recall Volume (2012-2026):** Annual recalls stayed between 2,200 and 3,300+ events, with peaks in 2017 and 2024.
* **Top Root Causes:** `Other / Operational` accounts for the largest share each year, followed by `Sterility & Contamination` and `Component & Structural Failure`.
* **Key Takeaway:** Tracking yearly category shifts alongside missing safety data helps teams spot recurring risks and plan preventive checks.
* **Future Improvement (Entity Resolution):** In the Top 10 chart, `STRYKER` (127 recalls) and `STRYKER GMBH` (75 recalls) appear as separate entries. Automated entity resolution can merge legal subsidiaries for cleaner manufacturer-level aggregation.