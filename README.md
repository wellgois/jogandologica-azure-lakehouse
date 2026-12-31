# JogandoLógica Azure Lakehouse

[Português](README.pt-BR.md) · [Incident log](TROUBLESHOOTING.md)

A case study of a medallion pipeline on Azure Databricks and Data Factory, fed by a real educational games platform.

> **Status:** the Azure environment ran in June and July 2026 and was then shut down. The notebooks were not saved before the workspace was closed, so this repository documents the design, the incidents and the costs. It does not contain runnable Spark code yet. No student data is published here.

## 1. Project Overview

[JogandoLógica](https://jogandologica.site) is a games platform I built and use with my own middle-school students. Its data feeds two independent pipelines:

| Pipeline | Purpose | Status |
|---|---|---|
| Analytical | Medallion lakehouse on Azure | Ran Jun–Jul 2026, now closed |
| Operational | Daily pseudonymized CSV export from PostgreSQL | Runs on a server; output is private |

## 2. Business Problem

Every game session records scores, answers and time spent, but teachers could not see patterns in the transactional database. The goal was to answer questions such as:

- Which curriculum skill does each class struggle with most?
- On which days of the week are students most engaged?

## 3. Technical Objectives

1. Load only new data windows.
2. Rerun a failed window without reloading history.
3. Trace each Databricks job back to its Data Factory run.
4. Keep credentials out of the code.
5. Remove direct identifiers before data leaves the server.

## 4. Architecture

```mermaid
flowchart LR
  API[Platform API] --> B
  subgraph Azure ["Azure, Jun-Jul 2026"]
    B[(Bronze<br/>Delta)] --> S[(Silver<br/>Delta)] --> G[(Gold<br/>Delta)]
  end
  ADF[Data Factory<br/>tumbling window] -. orchestrates .-> B
  PG[(PostgreSQL)] --> X[Daily export<br/>cron + psql]
  X -->|HMAC-SHA256| CSV[(Private CSV files)]
```

## 5. Technology Stack

| Layer | Technology |
|---|---|
| Orchestration | Azure Data Factory, cron |
| Processing | Azure Databricks, PySpark |
| Table format | Delta Lake |
| Sources | REST API (OAuth2), PostgreSQL |
| Secrets | Databricks Secrets |
| Diagnostics | Azure CLI |
| Operational export | Bash, psql, Git |

## 6. Data Flow

**Analytical pipeline**

1. A tumbling window trigger passes `from_date` and `to_date` to the bronze notebook.
2. **Bronze** reads the API with an explicit schema and stores the raw events.
3. **Silver** removes duplicates and orphan events and standardizes class and student identifiers.
4. **Gold** builds an activity fact table with student, class and date dimensions.
5. `@pipeline().RunId` is passed to each job for traceability.

**Operational pipeline**

1. A daily job at 03:00 (Brasília time) joins four activity tables into one schema.
2. Student and team identifiers are replaced using HMAC-SHA256.
3. A commit is made only if the day's file has changed.

## 7. Repository Structure

```text
README.md                 this document
README.pt-BR.md           Portuguese version
TROUBLESHOOTING.md        three real incidents: diagnosis, cause and fix
TROUBLESHOOTING.pt-BR.md  Portuguese version of the incident log
```

## 8. Installation

There is nothing to install at the moment. For a runnable Spark and Delta pipeline, see [MeuInglês Data Platform](https://github.com/wellgois/meuingles-app/tree/main/data-platform).

## 9. Configuration

The original pipeline used these parameters:

| Item | Where it was set |
|---|---|
| `from_date`, `to_date` | Tumbling window trigger |
| `pipeline_run_id` | `@pipeline().RunId` |
| API credentials | Databricks Secrets |
| Cluster type and size | Data Factory linked service |

## 10. Execution

Data Factory started one run per day and chained bronze, silver and gold. Each pipeline could also run alone for debugging. The commands used to inspect failed runs are in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## 11. Testing

The Azure pipeline had no automated tests, which is its main technical gap. I addressed this in later projects: MeuInglês tests Spark, Delta and dbt in CI.

## 12. Data Quality

- Explicit schema on ingestion.
- Duplicate and orphan events removed in silver.
- In the operational export, school and class stay empty when a reliable link does not exist. I chose missing values over wrong ones.

## 13. Security and Privacy

The source data concerns minors, so:

- The daily files are private and are not part of this repository.
- Names, passwords and tokens are not exported.
- Pseudonymized records are still treated as personal data.
- Any future public sample will be synthetic.

## 14. Results

| Item | Result |
|---|---|
| Azure pipeline | Incremental runs in Jun–Jul 2026 |
| Incidents | 3 diagnosed and documented |
| Total Azure cost | R$ 301.69 |
| Operational export | 160 daily files and 10,954 records, Mar 16 to Dec 9, 2026 |
| Initial backfill | 72 days, 4,929 records |

## 15. Challenges

- **Silent failure for 8 days.** The virtual machine type was unavailable in the region. I changed the cluster type; the real lesson was the missing alert.
- **Empty parameter.** Data Factory sent a blank run ID and the job was rejected. I replaced it with `@pipeline().RunId`.
- **CPU quota.** The subscription allowed only 4 vCPUs. I switched to a single-node cluster.
- **Unexpected cost.** About 80% of the bill was the NAT Gateway, not data processing. Fixed network costs matter more than compute in a small project.
- **Lost code.** Closing the workspace without exporting the notebooks made the work impossible to reproduce. The code of my later pipelines is versioned in Git.

## 16. Future Improvements

- [ ] Rebuild the notebooks and publish them with synthetic data.
- [ ] Add automated tests and failure alerts.
- [ ] Set a budget alert before creating any resource.
- [ ] Publish the operational export script.

---

**Author:** Wellington Gois · [LinkedIn](https://www.linkedin.com/in/wellingtongois) · [GitHub](https://github.com/wellgois)
