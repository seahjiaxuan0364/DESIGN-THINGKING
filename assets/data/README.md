# Sample Multi-Faculty Datasets (`assets/data/`)

Simulated multi-faculty sample datasets across three UTM Johor Bahru faculties (**FC**, **FKE**, and **FKM**) demonstrating JomKerja's standardized `site_id` data contract, deterministic cleaning rules, and Malaysia PDPA 2010 anonymization.

| File | Description |
|---|---|
| [`sample-contributions-raw.csv`](sample-contributions-raw.csv) | 12 raw multi-site records containing inconsistent faculty spellings, mixed date formats, a duplicate submission, a negative mark anomaly, and a missing matric number. |
| [`sample-contributions-clean.csv`](sample-contributions-clean.csv) | 11 cleaned, deduplicated records standardized to official `site_id` codes (`FC`, `FKE`, `FKM`), ISO-8601 dates (`YYYY-MM-DD`), SHA-256 hashed `member_hash`, and explicit `quality_flag` statuses. |

> **Note:** `FKE` and `FKM` entries are simulated sample data created to demonstrate cross-faculty consolidation and data quality cleaning in line with the SCST1133 Data Engineering project guide.
