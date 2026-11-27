# Python & SQL - End-to-End Data Pipeline

> *An end-to-end data engineering pipeline that automates data ingestion from Google Drive via **Python** and transforms raw operational files into an analytics-ready **PostgreSQL** data warehouse using **SQL** and the **Medallion Architecture**.*

---

### I. Overview

### Objective
* **Context:** Distribution business operations generate fragmented data across multiple CSV and Excel files stored on cloud drives. Manual consolidation slows down reporting and introduces data inconsistencies.
* **Key Objectives:**
  * Automate raw file extraction from Google Drive using Python and Google Service Account authentication.
  * Ingest, parse, and load multi-format files (`.csv`, `.xlsx`) into a centralized PostgreSQL database.
  * Clean, standardize, and validate datasets using modular SQL transformations.
  * Design a scalable **Medallion Architecture** (Bronze, Silver, Gold) with Star Schema views (`dim`, `fact`, `mart`) ready for BI reporting.
* **Project Outcome:** A reproducible, end-to-end ETL/ELT pipeline that turns raw operational files into validated, analysis-ready data marts.

### Data & Business Domains

* **Data Source:** **10 raw source files** (`.csv` and `.xlsx`) retrieved from Google Drive, covering core distribution operations across **9 business domains**:

| Data Domain | Description |
|---|---|
| Sales Transactions | Sales transaction records |
| Sales Targets | Sales plans and target adjustments |
| Customer | Customer information |
| Product | Product master data |
| Distributor | Distributor information and orders |
| Employee | Employee information |
| Territory | Sales territory mapping |
| Promotion | Promotional program information |
| Returns | Product return transactions |


### Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=databricks&logoColor=white)
![Google Drive API](https://img.shields.io/badge/Google_Drive_API-4285F4?style=flat&logo=googledrive&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-333333?style=flat&logo=github&logoColor=white)

| Technology | Purpose |
|---|---|
| Python | Data ingestion and file processing |
| SQL | Data transformation, modeling, and quality testing |
| PostgreSQL | Data storage and data warehouse |
| Google Drive API | Accessing and retrieving source files |
| Visual Studio Code | Development environment |
| Git & GitHub | Version control and project management |

---

### II. Pipeline Architecture & Repository Structure

### Processing Workflow & Medallion Layers
![Data Workflow](workflow.png)

1. **🥉 Bronze Layer (`raw`):** Ingests raw data as-is from Google Drive CSV/XLSX files into PostgreSQL staging tables via Python loaders.
2. **🥈 Silver Layer (`stg`):** Cleans, standardizes data types, resolves anomalies, and runs automated SQL data quality tests (`test_after_transform.sql`).
3. **🥇 Gold Layer (`gold`):** Models business-ready SQL views organized into **Dimensions (`dim`)**, **Facts (`fact`)**, and **Analytical Marts (`mart`)** for downstream BI tools.

### Project Structure
```text
Structure/
│
├── 01_ingestion/
│   ├── connectors/       # Google Drive API & Service Account authentication
│   ├── loaders/          # Python scripts to extract & load CSV/XLSX to PostgreSQL
│   └── utils/            # File parsing and database utilities
│
├── 02_sql_analytics/
│   ├── raw/              # Bronze layer SQL scripts
│   ├── stg/              # Silver layer SQL scripts and data quality tests
│   └── gold/
│       ├── dim/          # Dimension views (Customer, Product, Territory, etc.)
│       ├── fact/         # Fact views (Sales, Targets, Returns, etc.)
│       └── mart/         # Aggregated analytical marts for BI reporting
│
└── .gitignore
```

---

### III. Setup & Execution

### 1️⃣ Clone & Set Up Environment
```bash
git clone <repository-url>
cd End-to-End-Pipeline

# Create and activate virtual environment (Windows)
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2️⃣ Configure Credentials
* **Google Drive API:** Enable the Drive API in Google Cloud Console, generate a Service Account JSON key, place it in `credentials/`, and share the target Google Drive folder with the service account email.
* **PostgreSQL:** Create a local/cloud PostgreSQL database and configure your database credentials (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`) inside a `.env` file.

### 3️⃣ Run the Pipeline
1. **Ingest Raw Data (Python):** Run the loader scripts inside `01_ingestion/loaders/` to fetch files from Google Drive and populate raw tables.
2. **Build Bronze & Silver Layers (SQL):** Execute scripts in `02_sql_analytics/raw/` followed by `02_sql_analytics/stg/`.
3. **Validate Data Quality (SQL):** Run `test_after_transform.sql` to verify row counts, null constraints, and referential integrity (see `data_issues.md` for logged anomalies).
4. **Build Gold Data Marts (SQL):** Execute views inside `02_sql_analytics/gold/` (`dim` → `fact` → `mart`) to expose clean analytical tables.

---

### IV. Conclusion

This project demonstrates a complete, production-style **ETL/ELT data engineering workflow**—bridging automated Python API ingestion with structured SQL data warehousing. By implementing the **Medallion Architecture** alongside explicit data quality testing, the pipeline ensures reliable, single-source-of-truth datasets ready for business intelligence and executive reporting.
