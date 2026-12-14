# End-to-End Data Engineering ETL Pipeline

**Datheon | Python Data Engineering & Automation Internship**

An end-to-end data engineering project that demonstrates how to extract data from a website, clean and transform raw records, load structured data into a relational database, and orchestrate an ETL workflow.

The project uses **Books to Scrape** as its data source and Python-based technologies to demonstrate the core stages of a practical data engineering pipeline.

---

## Project Overview

The objective of this project is to develop a structured ETL (Extract, Transform, Load) solution across four stages:

1. **Autonomous Web Scraping** – Extract structured book information from a paginated website.
2. **Data Cleaning & Transformation** – Validate, standardise and prepare extracted records for downstream processing.
3. **Relational Database Ingestion & Upsert** – Load structured records into a relational database and handle existing records.
4. **Automated ETL Orchestration** – Coordinate the extraction, transformation and loading stages through an automated workflow.

The project focuses on data quality, structured ingestion, database integrity, error handling, repeatable execution and pipeline monitoring.

## Architecture

```text
              BOOKS TO SCRAPE
                     |
                     v
          TASK 1: DATA EXTRACTION
          Requests + BeautifulSoup
                     |
                     v
              RAW DATASET
               CSV / JSON
                     |
                     v
       TASK 2: DATA CLEANING & ETL
          Python + Pandas
                     |
             Data Validation
                     |
              Quality Checks
                     |
                     v
             CLEAN DATASET
                     |
                     v
       TASK 3: DATABASE INGESTION
           SQLAlchemy + SQLite
                     |
              Database Upsert
                     |
                     v
             PRODUCTS TABLE
                     |
                     v
       TASK 4: ETL ORCHESTRATION
       Logging / Error Handling /
       Pipeline Monitoring / Testing
                     |
                     v
             EXECUTION REPORT
```

*Note: The architecture represents the intended end-to-end workflow. Full integration of Task 4 with the real Task 1–3 implementations remains a verification requirement.*

## Technology Stack

| Category | Technologies |
|---|---|
| Programming language | Python |
| Web scraping | Requests, BeautifulSoup |
| Data manipulation | Pandas |
| Data validation | Python validation and quality checks |
| Database | SQLite |
| Database integration | SQLAlchemy |
| Data formats | CSV, JSON |
| Development environment | Jupyter Notebook / Google Colab |
| Version control | Git and GitHub |

## Project Tasks

### Task 1 – Autonomous Web Scraping

**Objective:** Build a Python web scraper that extracts structured information from a paginated website.

**Data source:** [Books to Scrape](https://books.toscrape.com/)

**Implementation includes:**
- HTTP requests to retrieve website content.
- HTML parsing using BeautifulSoup.
- Pagination handling.
- Extraction of book information.
- Structured data collection.
- CSV and JSON exports.
- Request retry configuration.

**Recorded notebook results:**
- 1,000 book records extracted.
- 50 pages processed.

**Further validation:** Confirm that pagination terminates correctly and that failed page requests cannot silently produce an incomplete dataset presented as a successful extraction.

### Task 2 – Data Cleaning & Transformation

**Objective:** Transform raw scraped records into a consistent, validated dataset suitable for database ingestion.

**Implementation includes:**
- Data cleaning using Pandas.
- Data type standardisation.
- Price and currency handling.
- Availability standardisation.
- Rating validation.
- URL and product identifier validation.
- Missing and invalid value checks.
- Duplicate checks.
- Quarantine handling for rejected records.
- Data quality reporting.

**Recorded notebook results:**
- 1,000 raw records processed.
- 1,000 cleaned records recorded.
- 0 quarantined records recorded.

**Further validation:** Strengthen the quality report so that its final status is based on actual schema, data type, uniqueness and field-level validation results.

### Task 3 – Relational Database Ingestion & Upsert

**Objective:** Persist cleaned records in a relational database and support repeatable ingestion.

**Implementation includes:**
- SQLite database creation.
- SQLAlchemy database integration.
- Products table creation.
- Primary key and uniqueness constraints.
- Database indexes.
- Record ingestion.
- Upsert logic.
- Transaction handling and rollback.
- Duplicate ingestion testing.
- SQL-based data verification and analytical queries.

**Recorded notebook results:**
- 1,000 records ingested.
- Repeated ingestion and update scenarios tested.
- Transaction rollback scenario tested.

**Further validation:** Perform record-level reconciliation across all eight fields, rather than relying only on matching row counts and basic database checks. Confirm one authoritative database file for the final project.

### Task 4 – Automated ETL Orchestration

**Objective:** Coordinate the ETL stages and provide visibility into pipeline execution.

The intended orchestration layer brings together:
- Data extraction.
- Data transformation.
- Data quality gates.
- Database ingestion.
- Reconciliation.
- Execution logging.
- Error handling.
- Failure notifications.
- Pipeline execution reporting.
- Repeatable and idempotent processing.

**Current implementation status:** An orchestration notebook has been developed with runner logic, simulated stage adapters, logging, alerts/history and integration-test scenarios.

However, the adapters still require replacement with the actual Task 1, Task 2 and Task 3 implementations. The recorded simulated tests do not establish that the complete real-data pipeline works end to end. Persistent scheduling and email delivery also require implementation and verification.

## Standard Data Schema

The project uses a consistent eight-column structure across its ETL stages:

| Column | Description |
|---|---|
| `product_id` | Unique identifier for a book |
| `title` | Book title |
| `price` | Numeric book price |
| `currency` | Currency associated with the price |
| `availability` | Product availability information |
| `rating` | Book rating |
| `url` | Product webpage URL |
| `page_scraped` | Source pagination page |

Maintaining a consistent schema supports data integrity and reduces incompatibilities between extraction, transformation and database ingestion.

## Repository Structure

The recommended repository structure is:

```text
Datheon_Data_Engineering_Internship/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── Task_1_Web_Scraping/
│   ├── 01_Autonomous_Web_Scraper.ipynb
│   ├── books_raw.csv
│   └── books_raw.json
│
├── Task_2_Data_Cleaning/
│   ├── 02_Data_Cleaning_Transformation.ipynb
│   ├── books_clean.csv
│   ├── books_quarantine.csv
│   └── data_quality_report.json
│
├── Task_3_Database_Ingestion/
│   ├── 03_Relational_Database_Ingestion.ipynb
│   └── database/
│
├── Task_4_ETL_Orchestration/
│   └── 04_Scheduled_End_to_End_ETL_Pipeline.ipynb
│
└── reports/
    ├── execution_logs/
    └── pipeline_reports/
```

*This is a suggested structure. Adjust filenames and folders to match the actual files committed to the repository.*

## Installation

Clone the repository:

```bash
git clone https://github.com/MassEgo88/Datheon_Data_Engineering_Internship.git
```

Navigate into the project:

```bash
cd Datheon_Data_Engineering_Internship
```

Install dependencies:

```bash
pip install -r requirements.txt
```

If a requirements file is not yet available, the core dependencies include:

```bash
pip install requests beautifulsoup4 pandas sqlalchemy
```

## Execution Workflow

Run the notebooks in the following order:

| Order | Notebook | Purpose |
|---|---|---|
| 1 | Task 1 – Autonomous Web Scraper | Extract raw book records |
| 2 | Task 2 – Data Cleaning & Transformation | Clean and validate extracted records |
| 3 | Task 3 – Relational Database Ingestion | Load and verify database records |
| 4 | Task 4 – ETL Orchestration | Coordinate the complete ETL workflow |

Run each notebook from a clean environment and verify its outputs before proceeding to the next stage.

## Data Engineering Concepts Demonstrated

- Web data extraction.
- Pagination and HTTP request handling.
- ETL pipeline development.
- Data cleaning and standardisation.
- Schema validation.
- Data quality checks.
- Relational database design.
- SQLAlchemy database integration.
- Upsert and duplicate handling.
- Transaction management.
- Error handling and logging.
- Pipeline orchestration.
- Data reconciliation.
- Repeatable ingestion.

## Current Project Status

| Task | Current position |
|---|---|
| Task 1 – Web Scraping | Core extraction implemented; completeness verification remains |
| Task 2 – Data Transformation | Cleaning and validation implemented; quality certification needs strengthening |
| Task 3 – Database Ingestion | Database ingestion and upsert logic implemented; full record-level reconciliation remains |
| Task 4 – Orchestration | Orchestration framework developed; real component integration and operational scheduling remain |

**Important:** Notebook outputs and recorded test results are development evidence, not a substitute for independently rerunning and validating the complete pipeline.

## Future Improvements

- Integrate the real extraction, transformation and database functions into one orchestration workflow.
- Implement record-level source-to-database reconciliation.
- Add automated pipeline recovery and failure handling.
- Prevent overlapping pipeline executions.
- Implement persistent scheduling outside temporary notebook sessions.
- Configure operational email notifications.
- Add automated testing in a repeatable environment.
- Introduce PostgreSQL as a deployment database where appropriate.
- Add CI/CD and deployment automation.

## Learning Outcomes

This project develops practical experience in building data engineering workflows, from acquiring raw data to transforming, validating and persisting it in a relational database.

It also demonstrates the importance of reliable orchestration, data quality controls, database integrity and transparent pipeline monitoring.

---

**Project:** Datheon – Python Data Engineering & Automation Internship  
**Developer:** Masego Serote  
**GitHub:** [MassEgo88](https://github.com/MassEgo88)  
**Data Source:** [Books to Scrape](https://books.toscrape.com/)
