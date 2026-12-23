# Phase 4 — Prototype & Data Engineering Pipeline

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [← 03 Ideate](03-ideate.md) · **04 Prototype** · [05 Test →](05-test.md)

> **Phase Goal:** Translate the selected solution from low-fidelity wireframes into a multi-faculty **Data Engineering Pipeline** (`FC`, `FKE`, `FKM` — Generation → Ingestion → Storage → Transformation → Serving + Governance & PDPA), sample before/after datasets, a **Multi-Faculty Comparison Dashboard**, and a clickable **Figma** interactive prototype ready for UTM student testing.

## Prototype & Data Engineering Quick Links

| Deliverable | Direct Link | Notes |
|---|---|---|
| **Interactive High-Fi Prototype (Figma)** | [Launch High-Fi Prototype](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2) | 10 clickable workspace screens, 92 interactive links |
| **Low-Fidelity Wireframes (Figma)** | [Launch Low-Fi Wireframes](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2) | 4 grayscale blueprints with user-need questions |
| **Figma Design File (View)** | [Open Figma File](https://www.figma.com/design/XTq5hgKjSCTvnDoUXtBeXt) | Both Low-Fi and High-Fi pages |
| **Editable Data Flow Diagram (draw.io)** | [Source `.drawio`](../assets/diagrams/jomkerja-dfd-level0-level1.drawio) · [View in Browser](https://viewer.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio) | 2 tabs: Multi-Faculty Level 0 & Lifecycle Level 1 DFD |
| **Sample Datasets (Before → After)** | [Raw CSV](../assets/data/sample-contributions-raw.csv) · [Clean CSV](../assets/data/sample-contributions-clean.csv) | Simulated multi-faculty data (`FC`, `FKE`, `FKM`) |

---

## 1. Low-Fidelity Wireframes

Four grayscale wireframes were created in Figma to test core user flows cheaply. Each wireframe explicitly states the target user need (`N1–N7`) and the specific question it answers.

| # | Screen / Flow | Target Need | Question Answered | Wireframe |
|---|---|---|---|---|
| 1 | **Room & Brief Split** | `N2` (Decompose) | Can a group leader split an assignment brief into equal mark-weighted tasks cleanly? | ![Wireframe 1 — Room & Brief Split](../assets/screenshots/wireframe-01-brief-split.png) |
| 2 | **Deliverable Review & Leader Gate** | `N6` (Verify) | Do rubric checks paired with leader sign-off clarify when a task is truly "done"? | ![Wireframe 2 — Deliverable Review & Leader Gate](../assets/screenshots/wireframe-02-review-gate.png) |
| 3 | **Team Fairness & Contribution Ledger** | `N5` (Quantify) | Does a deterministic weighted share feel fairer and clearer than chat-based tracking? | ![Wireframe 3 — Team Fairness & Contribution Ledger](../assets/screenshots/wireframe-03-team-fairness.png) |
| 4 | **Bila Free? & Lecturer Report** | `N1` & `N7` (Communicate & Audit) | Can teams identify peak meeting overlap and export an audit-ready lecturer report quickly? | ![Wireframe 4 — Bila Free? & Lecturer Report](../assets/screenshots/wireframe-04-schedule-report.png) |

---

## 2. Data Flow Diagrams (Generation → Ingestion → Storage → Transformation → Serving)

Treating the JomKerja workspace as the **Generation** layer of a multi-faculty data pipeline across **FC** (Faculty of Computing), **FKE** (Faculty of Electrical Engineering), and **FKM** (Faculty of Mechanical Engineering), the pipeline separates mutable planning (`D1`), cleaned external snapshots (`D2`), and the append-only contribution ledger (`D3`) under cross-cutting **Governance & PDPA** controls.

- **Editable Source:** [`assets/diagrams/jomkerja-dfd-level0-level1.drawio`](../assets/diagrams/jomkerja-dfd-level0-level1.drawio) ([Open interactive 2-tab viewer](https://viewer.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio))

### Level 0 — Multi-Faculty Context Diagram

![DFD Level 0 — Multi-Faculty Context Diagram](../assets/diagrams/dfd-level-0.png)

- **Summary:** Process `0 (JomKerja Data Platform)` consolidates group assignment data across `FC`, `FKE`, and `FKM` via eight balanced boundary flows connecting **Group Leaders**, **UTM Students**, **External Tools & e-Learning** (`GitHub`, `Google Docs`, `Figma`, `Excel/CSV`), **Course Lecturers** (receiving per-group **A4 Contribution Dossiers**), and **Faculty Coordinators / Academic Office** (receiving the **Cross-Faculty Fairness Comparison Dashboard**).

### Level 1 — Detailed Data Engineering Lifecycle DFD

![DFD Level 1 — Detailed Data Engineering Lifecycle DFD](../assets/diagrams/dfd-level-1.png)

| Process / Store | Lifecycle Stage & Name | Inputs / Writes | Outputs / Reads | Multi-Site Data Pipeline Role |
|---|---|---|---|---|
| **Process 1.0** | Generation & Ingestion · Parse Brief & Split Tasks | Assignment briefs & rubrics (`Group Leaders`) | Assigned task plans (`Group Leaders`); Standardized tasks & `site_id` (`→ D1`) | Event-driven ingestion of rubrics and equal mark-weighted tasks tagged by `site_id` |
| **Process 2.0** | Generation & Ingestion · Aggregate Team Availability | Weekly free slots (`UTM Students`); Team availability slots (`← D1`) | Updated availability slots (`→ D1`); Best meeting slots (`UTM Students`) | Event-driven ingestion of *Bila Free?* slots and overlap ranking |
| **Process 3.0** | Ingestion & Cleaning · Ingest, Clean & Verify Evidence | Deliverable links (`UTM Students`); Approval decisions (`Group Leaders`); Commits, revisions, versions & roster CSVs (`External Tools & e-Learning`); Rubric criteria (`← D1`) | Read-only sync & export requests (`External Tools`); Rubric feedback (`UTM Students`); Approved task status (`→ D1`); Cleaned work snapshots (`→ D2`) | Daily incremental API/CSV sync, enforces 6 quality rules, SHA-256 hashes identifiers, and stores cleaned snapshots |
| **Process 4.0** | Transformation · Compute Contribution Share | Approved task weights (`← D1`); Cleaned work snapshots (`← D2`) | Verified share % & audit log (`→ D3`) | Joins `D1` and `D2` to compute deterministic mark share % per member and `site_id` |
| **Process 5.0** | Serving · Serve Dashboards & A4 Dossier | Tasks & `site_id` metadata (`← D1`); Verified snapshot refs (`← D2`); Verified ledger records (`← D3`) | Fairness dashboards (`Group Leaders`); Tasks & fairness share (`UTM Students`); A4 Contribution Dossier PDF (`Course Lecturers`); Cross-Faculty Comparison Dashboard (`Faculty Coordinators`) | Serves role-based views per group and compares fairness side-by-side across faculties |
| **Store D1** | Storage · Rooms & Tasks | Written by `1.0`, `2.0`, `3.0` | Read by `2.0`, `3.0`, `4.0`, `5.0` | Central multi-faculty store keyed by `site_id` for rooms, rubrics, weights, and slots |
| **Store D2** | Storage · Clean Work Snapshots | Written by `3.0` | Read by `4.0`, `5.0` | Immutable standardized, deduplicated snapshots from GitHub, Docs, Figma, and CSVs |
| **Store D3** | Storage · Contribution Ledger | Written by `4.0` | Read by `5.0` | Append-only verified contribution share records for audit and cross-faculty comparison |

---

## 3. Standard Data Contract, Ingestion Plan & Data Quality Rules

### Standard Data Template (Multi-Site Data Contract)
Every faculty (`FC`, `FKE`, `FKM`) maps into one shared schema so new faculties, campuses (`UTM-KL`, `UTM-Pagoh`), or external universities can onboard by registering a new `site_id` with **zero schema redesign**:

| `site_id` | `course_code` | `group_id` | `member_hash` | `source_type` | `source_ref` | `task_weight_pct` | `verified_marks` | `status` | `submitted_at` | `quality_flag` |
|---|---|---|---|---|---|---|---|---|---|---|
| `FC` | `SCST1133` | `S03-G7` | `USR-1147B62C` | `GITHUB_API` | `PR #14` | `25` | `24` | `Approved` | `2026-12-22` | `VALID` |

### Ingestion Plan

| Data Source | Site(s) | Ingestion Mode | Frequency | Load Type | Mover / Trigger |
|---|---|---|---|---|---|
| JomKerja Room Tasks & Availability | `FC`, `FKE`, `FKM` | Event-driven (near real-time) | On submit / save | Incremental | JomKerja web application |
| GitHub, Google Docs & Figma APIs | `FC`, `FKE`, `FKM` | Scheduled batch (read-only API) | Daily (00:00 MYT) + on review | Incremental (by timestamp) | Automated connector job |
| Excel / Forms Peer Logs | `FKE`, `FKM` | Scheduled batch upload | Weekly (end of week) | Incremental (by date) | Group leader CSV/Excel upload |
| UTM e-Learning Rosters & Rubrics | `FC`, `FKE`, `FKM` | Batch export import | Per semester (Week 1) | Full load | Course lecturer / coordinator |

### Data Quality Rules & Before → After Cleaning Sample
Full simulated sample files: [`sample-contributions-raw.csv`](../assets/data/sample-contributions-raw.csv) (`12` raw rows) → [`sample-contributions-clean.csv`](../assets/data/sample-contributions-clean.csv) (`11` clean rows: `1` duplicate removed, `2` anomalies flagged).

| Quality Rule | Before Cleaning (Raw Sample) | After Cleaning (Standardized) |
|---|---|---|
| **Standard `site_id` codes** | `"Comp Science"`, `"fc"`, `"F.K.E"`, `"Mech Eng"` | `FC`, `FKE`, `FKM` |
| **Matric format & PDPA hash** | `"a26cs0203 "`, `" a25ke0114"`, blank matric | Trimmed uppercase `A26CS0203` → `USR-1147B62C` (SHA-256); blank → `FLAG_MISSING_OR_BAD_MATRIC` |
| **ISO-8601 dates** | `"22/12/2026"`, `"Dec 21, 2026"`, `"20-12-2026"` | `2026-12-22`, `2026-12-21`, `2026-12-20` |
| **Deduplication** | Two identical `PR #14` rows on `2026-12-22` (`FC`, `S03-G7`) | Collapsed to `1` unique record |
| **Mark & weight bounds** | `verified_marks = -5` (`FKE`, `E01-G3`) | Flagged `FLAG_INVALID_MARK_RANGE` before ledger commit |
| **Shared definitions** | Subjective chat claims of "done" | *Verified Contribution* = linked snapshot + leader approval; *Free-Riding Risk* = `< 15%` verified share |

---

## 4. Multi-Faculty Serving Output & Governance (PDPA 2010)

### Cross-Faculty Fairness Comparison Dashboard (Simulated Multi-Site Sample)

![Multi-Faculty Contribution & Fairness Comparison Dashboard](../assets/diagrams/faculty-comparison-dashboard.png)

> **Simulated Sample Notice:** The 31-group comparison (`12 FC`, `10 FKE`, `9 FKM`) uses clearly labeled simulated multi-faculty data to demonstrate cross-site consolidation and comparison alongside our real `n = 37` UTM survey insights.

### Governance, Role-Based Access & PDPA 2010 Matrix

| Governance Pillar | Role / Scope | Enforced Control |
|---|---|---|
| **Data Owners** | Course Lecturers (`FC`, `FKE`, `FKM`) | Own course assignment records, rubrics, and final grade verification |
| **Data Stewards** | Faculty Academic Coordinators | Maintain standard `site_id` template, shared fairness definitions, and quality flags |
| **Data Custodian** | UTM Digital / IT Unit | Operates central storage, encrypted backups, and OAuth token security |
| **Role-Based Access** | Student · Lecturer · Coordinator · Academic Office | Students see own group; Lecturers see own course/section; Coordinators see own `site_id`; Academic Office sees anonymized cross-faculty metrics |
| **Malaysia PDPA 2010** | Personal identifiers (`name`, `matric_no`, tool handles) | Explicit consent notice on room join; read-only OAuth scopes (zero credentials stored); SHA-256 hashing before cross-faculty aggregation; end-of-semester retention purge |

---

## 5. Interactive Figma Prototype Walkthrough — JomKerja

- **High-Fi Prototype Play URL:** https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2
- **Low-Fi Wireframes Play URL:** https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2

| Step | Screen / Feature | User Need Addressed | What the User Does & Data Produced | Screen Export |
|---|---|---|---|---|
| 1 | **Brief Split & Task Weights** | `N2` (Decompose) | Leader pastes assignment brief & rubric; system generates equal mark-weighted tasks tagged by `site_id` (`D1`). | ![Brief Split & Task Weights](../assets/screenshots/jomkerja-01-brief-split.png) |
| 2 | **Deliverable Review & Approval** | `N6` (Verify) | Member submits deliverable link; Sifu checks rubric match (`82/100 PASS`) and leader records approval (`D1`, `D2`). | ![Deliverable Review & Approval](../assets/screenshots/jomkerja-02-deliverable-review.png) |
| 3 | **Team Contribution Ledger** | `N3` & `N5` (Track & Quantify) | Team inspects deterministic share percentages computed from verified marks alongside read-only GitHub, Google Drive, and Figma snapshots (`D3`). | ![Team Contribution Ledger](../assets/screenshots/jomkerja-03-team-fairness.png) |
| 4 | **Pre-Submission Rubric Check** | `N6` (Verify) | Students run Sifu grade audit to surface missing rubric criteria and prioritized fixes before deadline. | ![Pre-Submission Rubric Check](../assets/screenshots/jomkerja-04-rubric-check.png) |
| 5 | **Bila Free? Team Schedule** | `N1` & `N4` (Communicate & Remind) | Teammates paint free weekly hours to surface peak `4/4` overlap slots with direct WhatsApp and Calendar hand-off (`D1`). | ![Bila Free? Team Schedule](../assets/screenshots/jomkerja-05-bila-free-schedule.png) |
| 6 | **Printable A4 Lecturer Report** | `N7` (Audit) | Team exports a clean A4 Contribution Dossier summarizing verified scores, completion ratio, and linked evidence for lecturer peer grading. | ![Printable A4 Lecturer Report](../assets/screenshots/jomkerja-06-lecturer-report.png) |

---

## 6. Phase Transition Assessment (Prototype → Test)

- **Readiness Checklist:**
  - [x] 4 low-fidelity wireframes built in Figma, each labelled with target user need (`N1–N7`) and question tested.
  - [x] Balanced Multi-Faculty Level-0 & Level-1 Data Flow Diagrams covering all 5 lifecycle stages (`Generation → Ingestion → Storage → Transformation → Serving`) + Governance & PDPA, with editable `.drawio` source archived.
  - [x] Standard `site_id` data contract, ingestion plan, 6 data quality rules, simulated raw→clean CSV datasets, Governance/PDPA matrix, and 4K Multi-Faculty Comparison Dashboard completed.
  - [x] 10-screen clickable High-Fi Figma prototype verified end-to-end (`92` active links, `0` broken routes) and ready for multi-faculty UTM student testing in Phase 5.
- **Logged in [`Log activity`](../Log%20activity):** [x] Yes
