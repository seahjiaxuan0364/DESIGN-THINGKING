# Phase 4 — Prototype & Data Engineering Pipeline

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [← 03 Ideate](03-ideate.md) · **04 Prototype** · [05 Test →](05-test.md)

> **Phase Goal:** Turn the chosen idea into low-fidelity wireframes, a multi-faculty Data Engineering pipeline (`FC`, `FKE`, `FKM`), before/after sample data, a cross-faculty comparison dashboard, and a clickable Figma prototype ready for UTM student testing.

## Quick Links

| Deliverable | Link | Details |
|---|---|---|
| **High-Fi Prototype (Figma)** | [Open High-Fi Prototype](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2) | 10 clickable workspace screens, 92 active links |
| **Low-Fi Wireframes (Figma)** | [Open Low-Fi Wireframes](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2) | 4 grayscale wireframes with user questions |
| **Figma Design File** | [View Figma File](https://www.figma.com/design/XTq5hgKjSCTvnDoUXtBeXt) | Both Low-Fi and High-Fi pages |
| **Editable Data Flow Diagram (draw.io)** | [Source `.drawio`](../assets/diagrams/jomkerja-dfd-level0-level1.drawio) · [View in Browser](https://viewer.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio) | 2 tabs: Level 0 Context & Level 1 Detailed DFD |
| **Sample Data (Before & After)** | [Raw CSV](../assets/data/sample-contributions-raw.csv) · [Clean CSV](../assets/data/sample-contributions-clean.csv) | Simulated sample data across `FC`, `FKE`, and `FKM` |

---

## 1. Low-Fidelity Wireframes

We first drew four simple grayscale wireframes in Figma to test the layout cheaply before building full screens. Each wireframe lists the user need (`N1–N7`) and the exact question it tests.

| # | Screen / Flow | Target Need | Question Tested | Wireframe |
|---|---|---|---|---|
| 1 | **Room & Brief Split** | `N2` (Decompose) | Can a group leader split an assignment brief into equal mark-weighted tasks? | ![Wireframe 1 — Room & Brief Split](../assets/screenshots/wireframe-01-brief-split.png) |
| 2 | **Work Review & Leader Approval** | `N6` (Verify) | Do rubric checks and leader approval make it clear when a task is truly done? | ![Wireframe 2 — Work Review & Leader Approval](../assets/screenshots/wireframe-02-review-gate.png) |
| 3 | **Team Fairness & Contribution Record** | `N5` (Quantify) | Does a mark-weighted share feel fairer and clearer than tracking via chat? | ![Wireframe 3 — Team Fairness & Contribution Record](../assets/screenshots/wireframe-03-team-fairness.png) |
| 4 | **Bila Free? & Lecturer Report** | `N1` & `N7` (Communicate & Audit) | Can teams find the best meeting time and export a clear lecturer report quickly? | ![Wireframe 4 — Bila Free? & Lecturer Report](../assets/screenshots/wireframe-04-schedule-report.png) |

---

## 2. Data Flow Diagrams (Generation → Ingestion → Storage → Transformation → Serving)

JomKerja acts as the **Generation** stage of a multi-faculty data pipeline across **FC** (Faculty of Computing), **FKE** (Faculty of Electrical Engineering), and **FKM** (Faculty of Mechanical Engineering). The pipeline separates editable project plans (`D1`), clean work logs (`D2`), and the locked contribution record (`D3`), with Governance and Malaysia PDPA 2010 rules applied at every step.

- **Editable Source:** [`assets/diagrams/jomkerja-dfd-level0-level1.drawio`](../assets/diagrams/jomkerja-dfd-level0-level1.drawio) ([Open in draw.io viewer](https://viewer.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio))

### Level 0 — Multi-Faculty Context Diagram

![DFD Level 0 — Multi-Faculty Context Diagram](../assets/diagrams/dfd-level-0.png)

- **Summary:** Process `0 (JomKerja Data Platform)` links five external groups across `FC`, `FKE`, and `FKM`: **Group Leaders** submit briefs, rubrics, and approvals and view task plans and fairness dashboards; **UTM Students** submit free hours and work links and receive tasks, best meeting slots, rubric feedback, and their share; **External Tools & e-Learning** (`GitHub`, `Google Docs`, `Figma`, `Excel/CSV`) send read-only work activity and roster files; **Course Lecturers** receive the printable **A4 Contribution Report (PDF)**; and **Faculty Coordinators** view the **Cross-Faculty Comparison Dashboard**.

### Level 1 — Detailed Data Engineering Lifecycle DFD

![DFD Level 1 — Detailed Data Engineering Lifecycle DFD](../assets/diagrams/dfd-level-1.png)

| Process / Store | Lifecycle Stage & Name | Inputs / Writes | Outputs / Reads | Role in Pipeline |
|---|---|---|---|---|
| **Process 1.0** | Generation & Ingestion · Parse Brief & Split Tasks | Assignment briefs & rubrics (`Group Leaders`) | Assigned task plans (`Group Leaders`); Tasks & faculty code (`→ D1`) | Saves tasks with faculty code (`site_id`) and equal mark weights on submit |
| **Process 2.0** | Generation & Ingestion · Aggregate Team Availability | Weekly free slots (`UTM Students`); Team availability slots (`← D1`) | Updated availability slots (`→ D1`); Best meeting slots (`UTM Students`) | Saves weekly free hours (*Bila Free?*) and ranks the best group meeting times |
| **Process 3.0** | Ingestion & Cleaning · Ingest, Clean & Verify Evidence | Deliverable links (`UTM Students`); Approval decisions (`Group Leaders`); Commits, revisions, versions & roster CSVs (`External Tools & e-Learning`); Rubric criteria (`← D1`) | Read-only sync & export requests (`External Tools`); Rubric feedback (`UTM Students`); Approved task status (`→ D1`); Verified work logs (`→ D2`) | Runs daily sync, cleans and checks records against quality rules, hides student IDs under PDPA, and saves clean logs |
| **Process 4.0** | Transformation · Compute Contribution Share | Approved task weights (`← D1`); Verified work logs (`← D2`) | Verified share % & log (`→ D3`) | Combines `D1` and `D2` to calculate each member's verified mark share by faculty |
| **Process 5.0** | Serving · Serve Dashboards & A4 Report | Tasks & room details (`← D1`); Work log links (`← D2`); Verified share records (`← D3`) | Fairness dashboards (`Group Leaders`); Tasks & fairness share (`UTM Students`); A4 Contribution Report PDF (`Course Lecturers`); Cross-Faculty Comparison Dashboard (`Faculty Coordinators`) | Produces per-group A4 reports for lecturers and side-by-side faculty comparisons |
| **Store D1** | Storage · Rooms & Tasks | Written by `1.0`, `2.0`, `3.0` | Read by `2.0`, `3.0`, `4.0`, `5.0` | Stores room details, faculty code (`site_id`), rubrics, task weights, and schedules |
| **Store D2** | Storage · Clean Work Logs | Written by `3.0` | Read by `4.0`, `5.0` | Stores clean, deduplicated activity logs from GitHub, Docs, Figma, and uploaded CSVs |
| **Store D3** | Storage · Contribution Record | Written by `4.0` | Read by `5.0` | Locked record of verified contribution percentages for fair grading and faculty reports |

---

## 3. Standard Data Template, Ingestion Plan & Data Quality Rules

### Standard Data Template (Works Across Many Faculties)
Every faculty (`FC`, `FKE`, `FKM`) maps into the same table columns. Adding `UTM-KL`, `UTM-Pagoh`, or another Malaysian university only needs a new faculty code (`site_id`), with no redesign needed:

| `site_id` | `course_code` | `group_id` | `member_hash` | `source_type` | `source_ref` | `task_weight_pct` | `verified_marks` | `status` | `submitted_at` | `quality_flag` |
|---|---|---|---|---|---|---|---|---|---|---|
| `FC` | `SCST1133` | `S03-G7` | `USR-1147B62C` | `GITHUB_API` | `PR #14` | `25` | `24` | `Approved` | `2026-12-22` | `VALID` |

### Ingestion Plan

| Data Source | Site(s) | Method | Frequency | Load Type | Trigger |
|---|---|---|---|---|---|
| JomKerja Room Tasks & Schedules | `FC`, `FKE`, `FKM` | Real-time (saved on submit) | Immediate | Incremental | Student or leader action in workspace |
| GitHub, Google Docs & Figma APIs | `FC`, `FKE`, `FKM` | Scheduled batch (read-only API) | Daily (00:00 MYT) + on review | Incremental (new records only) | Automated daily sync |
| Excel / Forms Peer Logs | `FKE`, `FKM` | Scheduled batch upload | Weekly | Incremental (by date) | Group leader file upload |
| UTM e-Learning Rosters & Rubrics | `FC`, `FKE`, `FKM` | Batch file import | Once per semester (Week 1) | Full load | Course lecturer upload |

### Data Quality Rules (Before → After Cleaning)
Sample files: [`sample-contributions-raw.csv`](../assets/data/sample-contributions-raw.csv) (`12` raw rows) → [`sample-contributions-clean.csv`](../assets/data/sample-contributions-clean.csv) (`11` clean rows: `1` duplicate removed, `2` errors flagged).

| Cleaning Rule | Before Cleaning (Raw Sample) | After Cleaning (Standardized) |
|---|---|---|
| **Standard faculty codes (`site_id`)** | `"Comp Science"`, `"fc"`, `"F.K.E"`, `"Mech Eng"` | `FC`, `FKE`, `FKM` |
| **Matric check & PDPA privacy** | `"a26cs0203 "`, `" a25ke0114"`, blank matric | Checked against UTM format (e.g., `A26CS0203`), replaced with hidden ID `USR-1147B62C`; blank flagged (`FLAG_MISSING_OR_BAD_MATRIC`) |
| **Standard date format** | `"22/12/2026"`, `"Dec 21, 2026"`, `"20-12-2026"` | `2026-12-22`, `2026-12-21`, `2026-12-20` |
| **Remove duplicates** | Two identical `PR #14` entries on `2026-12-22` (`FC`, `S03-G7`) | Kept as `1` unique row |
| **Check mark & weight limits** | `verified_marks = -5` (`FKE`, `E01-G3`) | Flagged (`FLAG_INVALID_MARK_RANGE`) for review before saving |
| **Shared definitions** | Guesswork from chat replies | *Verified Contribution* = linked work log + leader approval; *Free-Riding Risk* = `< 15%` verified share |

---

## 4. Cross-Faculty Serving Output & Governance (PDPA 2010)

### Multi-Faculty Comparison Dashboard (Simulated Sample)

![Multi-Faculty Contribution & Fairness Comparison Dashboard](../assets/diagrams/faculty-comparison-dashboard.png)

> **Simulated Sample Notice:** This 31-group view (`12 FC`, `10 FKE`, `9 FKM`) uses clearly labeled simulated data to demonstrate cross-faculty comparison and cleaning alongside our real `n = 37` UTM survey results.

### Governance, Access Control & PDPA 2010

| Area | Responsible Party | Policy & Safeguards |
|---|---|---|
| **Data Owners** | Course Lecturers (`FC`, `FKE`, `FKM`) | Own course assignment records, rubrics, and final mark checks |
| **Data Stewards** | Faculty Coordinators | Maintain the shared faculty template (`site_id`), common definitions, and error flags |
| **Data Custodian** | UTM IT Unit | Manages central storage, backups, and secure read-only access tokens |
| **Role-Based Access** | Student · Lecturer · Coordinator · Academic Office | Students see own group; Lecturers see own classes; Coordinators see own faculty (`FC`/`FKE`/`FKM`); Academic Office sees anonymized summaries across faculties |
| **Malaysia PDPA 2010** | Student names, matric numbers & tool handles | Consent notice on room join; read-only access (no passwords stored); personal IDs hidden before faculty comparison; old data cleared after semester |

---

## 5. Interactive Figma Prototype Walkthrough — JomKerja

- **High-Fi Prototype:** https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2
- **Low-Fi Wireframes:** https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2

| Step | Screen / Feature | User Need | What the User Does & Data Saved | Screenshot |
|---|---|---|---|---|
| 1 | **Brief Split & Task Weights** | `N2` (Decompose) | Leader pastes the brief and rubric; JomKerja splits tasks evenly by mark weight with a faculty code (`D1`). | ![Brief Split & Task Weights](../assets/screenshots/jomkerja-01-brief-split.png) |
| 2 | **Work Review & Approval** | `N6` (Verify) | Student submits a work link; Sifu checks it against the rubric (`82/100 PASS`) and the leader approves it (`D1`, `D2`). | ![Work Review & Approval](../assets/screenshots/jomkerja-02-deliverable-review.png) |
| 3 | **Team Contribution Record** | `N3` & `N5` (Track & Quantify) | Team sees each member's verified percentage alongside read-only GitHub, Google Drive, and Figma activity logs (`D3`). | ![Team Contribution Record](../assets/screenshots/jomkerja-03-team-fairness.png) |
| 4 | **Pre-Submission Rubric Check** | `N6` (Verify) | Students run a quick rubric check before submitting to spot missing sections early. | ![Pre-Submission Rubric Check](../assets/screenshots/jomkerja-04-rubric-check.png) |
| 5 | **Bila Free? Team Schedule** | `N1` & `N4` (Communicate & Remind) | Teammates mark weekly free hours to highlight the top `4/4` overlap slot with WhatsApp and Calendar links (`D1`). | ![Bila Free? Team Schedule](../assets/screenshots/jomkerja-05-bila-free-schedule.png) |
| 6 | **Printable A4 Lecturer Report** | `N7` (Audit) | Team exports a printable A4 report showing verified marks, on-time rate, and linked work proof for fair grading. | ![Printable A4 Lecturer Report](../assets/screenshots/jomkerja-06-lecturer-report.png) |

---

## 6. Phase Transition Check (Prototype → Test)

- **Readiness Checklist:**
  - [x] 4 low-fidelity wireframes built in Figma, each labelled with its target user need (`N1–N7`) and question tested.
  - [x] Balanced Multi-Faculty Level-0 and Level-1 Data Flow Diagrams covering all 5 lifecycle stages (`Generation → Ingestion → Storage → Transformation → Serving`) plus Governance and PDPA, with editable `.drawio` source saved.
  - [x] Standard `site_id` template, ingestion plan, 6 data cleaning rules, raw/clean sample CSVs, Governance/PDPA table, and 4K Multi-Faculty Comparison Dashboard completed.
  - [x] 10-screen clickable High-Fi Figma prototype verified (`92` active links, `0` broken links) and ready for Phase 5 testing with UTM students across faculties.
- **Logged in [`LOG_ACTIVITY.md`](../LOG_ACTIVITY.md):** [x] Yes
