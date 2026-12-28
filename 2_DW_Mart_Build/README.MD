# Data Warehouse & Mart Build: SQL ETL Pipeline

![Overview diagram of the data pipeline](../images/1_2_Project2_Data_Pipeline.png)

A SQL pipeline that loads **1.6M+ job postings** from cloud-hosted CSV files into a **star schema data warehouse**, then builds **three data marts** for analysts and BI tools. It demonstrates my ability to **model data, build repeatable ETL pipelines, and apply incremental updates with `MERGE`**.

## 🧾 Executive Summary (For Hiring Managers)

- ✅ **Pipeline scope:** Built a **6-step ETL pipeline** that runs from raw CSVs to finished marts with **one command**

- ✅ **Data modeling:** Designed a **star schema** with fact, dimension, and bridge tables, plus **3 marts** at different grains

- ✅ **Incremental processing:** Used `MERGE` to **update, insert, and delete** only the rows that changed

- ✅ **Data quality:** Enforced **primary and foreign keys** on the warehouse and added row counts and sample checks to the build

- ✅ **Analytics-ready output:** Condensed **7.2M job-skill records** into a **52K-row** monthly table for trend analysis

If you only have a minute, review these:

1. [`build_dw_marts.sql`](./build_dw_marts.sql) – master script that runs the full pipeline in order

2. [`04_create_skills_mart.sql`](./04_create_skills_mart.sql) – dimensional mart with a monthly aggregated fact table

3. [`06_update_priority_mart.sql`](./06_update_priority_mart.sql) – incremental update using `MERGE`

## 🧩 Problem & Context

Raw job posting files are hard to analyze directly: the data is split across several CSVs, relationships aren't enforced, and every question needs the same joins again. This project addresses that by answering three data engineering questions:

- 🏛️ **Source of truth:** _How do I turn raw files into a structured, reliable warehouse?_

- 📊 **Usability:** _How do I give analysts tables they can query without rebuilding the same joins?_

- 🔄 **Change:** _How do I apply new business rules without rebuilding the whole table?_

## 🧰 Tech Stack

- 🐤 **Database:** DuckDB for OLAP-style storage and processing

- 🧮 **Language:** SQL (DDL, DML, and analytical queries)

- 🦆 **Cloud Warehouse:** MotherDuck for hosting the warehouse and marts

- ☁️ **Source Storage:** Google Cloud Storage for the hosted CSV files

- 📊 **Data Model:** Star schema warehouse with downstream data marts

- 🛠️ **Development:** VS Code for SQL editing and Terminal for the DuckDB CLI

- 📦 **Version Control:** Git/GitHub for versioned SQL scripts

## 📂 Repository Structure

```text
2_DW_Mart_Build/
├── 01_create_tables_dw.sql         # Create star schema tables
├── 02_load_schema_dw.sql           # Load CSVs from cloud storage
├── 03_create_flat_mart.sql         # Build denormalized flat mart
├── 04_create_skills_mart.sql       # Build monthly skill demand mart
├── 05_create_priority_mart.sql     # Build priority roles mart
├── 06_update_priority_mart.sql     # Update priority mart with MERGE
├── build_dw_marts.sql              # Master script (runs steps 1-6)
└── README.MD                       # You are here
```

## ▶️ Run the Pipeline

You need the [DuckDB CLI](https://duckdb.org/docs/installation/) and an internet connection. From the repository root:

```bash
cd 2_DW_Mart_Build
duckdb dw_marts.duckdb -c ".read build_dw_marts.sql"
```

To build in MotherDuck instead, use an account with a `dw_marts` database:

```bash
duckdb md:dw_marts -c ".read build_dw_marts.sql"
```

Run it from inside `2_DW_Mart_Build/`, because the script paths are relative. Each run rebuilds the warehouse and marts from the source files, so it can be repeated without creating duplicate rows.

---

## 🏗 Pipeline Overview

### 1. Data Warehouse

![Star schema diagram of the data warehouse](../images/1_2_Data_Warehouse.png)

[Step 1](./01_create_tables_dw.sql) creates the tables and [Step 2](./02_load_schema_dw.sql) loads them. Dimensions load before the tables that reference them, so foreign keys are checked as rows arrive.

| Table | Type | Rows |
|---|---|---|
| `job_postings_fact` | Fact | 1,615,930 |
| `company_dim` | Dimension | 215,940 |
| `skills_dim` | Dimension | 262 |
| `skills_job_dim` | Bridge | 7,193,426 |

The bridge table resolves the many-to-many relationship between jobs and skills. Postings cover January 2023 to June 2025.

### 2. Flat Mart

![Diagram of the flat mart table](../images/1_2_Flat_Mart.png)

- **Purpose:** Explore job postings without writing joins

- **Grain:** One row per job posting (1,615,930 rows)

- **Design choice:** Skills are nested in an array of structs (`skills_and_types`), which keeps one row per job even when a job lists many skills

[View the script](./03_create_flat_mart.sql)

### 3. Skills Mart

![Star schema diagram of the skills mart](../images/1_2_Skills_Mart.png)

- **Purpose:** Track skill demand over time

- **Grain:** One row per skill, month, and job title (52,520 rows)

- **Design choice:** The fact table stores counts instead of percentages, so analysts can sum them across months or job titles and still calculate correct rates

[View the script](./04_create_skills_mart.sql)

### 4. Priority Mart

![Diagram of the priority mart and its MERGE process](../images/1_2_Priority_Mart.png)

- **Purpose:** Track postings for high-priority roles as priorities change

- **Grain:** One row per job posting in a priority role (906,525 rows)

- **Design choice:** `MERGE` changes only the affected rows, so `updated_at` shows when each row last changed

[Step 5](./05_create_priority_mart.sql) builds the first snapshot. [Step 6](./06_update_priority_mart.sql) then changes the business rules and merges the result:

| Change | `MERGE` action | Rows affected |
|---|---|---|
| Data Engineer moved from priority 2 to 1 | `UPDATE` | 391,957 |
| Data Scientist added at priority 3 | `INSERT` | 331,002 |
| Other roles unchanged | None | 0 |

The merge also deletes jobs from the snapshot when their role is no longer a priority.

## 📈 Example: Using the Marts for Analysis

_Which skills are most requested for data engineers, and how often are those jobs remote?_

```sql
SELECT
    s.skills,
    SUM(f.postings_count) AS postings,
    ROUND(100.0 * SUM(f.remote_postings_count) / SUM(f.postings_count), 1) AS remote_pct
FROM skills_mart.fact_skill_demand_monthly AS f
INNER JOIN skills_mart.dim_skills AS s
    ON f.skill_id = s.skill_id
WHERE f.job_title_short = 'Data Engineer'
GROUP BY s.skills
ORDER BY postings DESC
LIMIT 5;
```

![Bar chart of the top five skills in data engineer postings: SQL 233,132, Python 224,102, AWS 130,205, Azure 128,822, Spark 106,904](../images/1_2_Skills_Demand_Chart.png)

SQL and Python lead by a wide margin, and AWS and Azure are nearly tied. Remote share is similar across all five skills, from 11.0% (Azure) to 13.7% (AWS). The mart answers this from 52K summary rows instead of joining millions of job-skill records.

## 💻 SQL Skills Demonstrated

### ETL Pipeline Development

- **Extract:** `read_csv()` to read CSV files directly from Google Cloud Storage

- **Transform:** Joins, aggregations, and flag conversions that turn warehouse tables into analytics-ready marts

- **Load:** `INSERT INTO ... SELECT` into typed tables, in an order that respects foreign keys

- **Incremental Updates:** `MERGE INTO` with a temporary source table to update, insert, and delete rows in one statement

- **Orchestration:** A master script that runs all six steps in dependency order

### Data Modeling

- **Dimensional Modeling:** Fact, dimension, and bridge tables with a defined grain for each mart

- **DDL & Constraints:** `CREATE TABLE`, `CREATE TABLE AS`, primary keys, composite keys, and foreign keys

- **Schema Organization:** A separate schema for each mart, so marts can be rebuilt without touching the warehouse

- **Nested Data:** `ARRAY_AGG()` and `STRUCT_PACK()` to store one-to-many data in a single row

### Data Quality & Production Practices

- **Data Integrity:** Primary and foreign keys that reject duplicate IDs and references to missing records

- **Validation Checks:** Row counts and sample queries built into the scripts for reviewing each load

- **Repeatable Builds:** Drop-and-recreate scripts that let the full pipeline be rerun without creating duplicate rows

- **NULL-Safe Change Detection:** `IS DISTINCT FROM` so changes to or from `NULL` aren't missed

- **Change Tracking:** An `updated_at` timestamp that shows when each priority mart row last changed

- **Build Logging:** Labeled progress messages that show which table is loading

- **Version Control:** Numbered SQL scripts developed on Git feature branches

### Data Analysis

- **Aggregations:** `COUNT()` and `SUM()` with `GROUP BY` for monthly demand metrics

- **Conditional Logic:** `CASE WHEN` to turn boolean flags into countable measures

- **Date Functions:** `DATE_TRUNC()` and `EXTRACT()` for month, quarter, and year reporting

- **CTEs:** `WITH` clauses to separate data preparation from aggregation
