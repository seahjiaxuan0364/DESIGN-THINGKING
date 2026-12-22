# Phase 4 — Prototype

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [← 03 Ideate](03-ideate.md) · **04 Prototype** · [05 Test →](05-test.md)

> **Phase Goal:** Translate the selected solution from low-fidelity wireframes and balanced **Data Flow Diagrams (DFD)** into a clickable **Figma** interactive prototype (**JomKerja**) ready for UTM student usability testing.

## Prototype Quick Links

| Deliverable | Direct Link | Notes |
|---|---|---|
| **Interactive High-Fi Prototype (Figma)** | [Launch High-Fi Prototype](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2) | 10 clickable workspace screens, 92 interactive links |
| **Low-Fidelity Wireframes (Figma)** | [Launch Low-Fi Wireframes](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2) | 4 grayscale blueprints with user-need questions |
| **Figma Design File (View)** | [Open Figma File](https://www.figma.com/design/XTq5hgKjSCTvnDoUXtBeXt) | Both Low-Fi and High-Fi pages |
| **Editable Data Flow Diagram (draw.io)** | [Source `.drawio`](../assets/diagrams/jomkerja-dfd-level0-level1.drawio) · [View in Browser](https://viewer.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio) | 2 tabs: Level 0 Context & Level 1 Detailed DFD |

---

## 1. Low-Fidelity Wireframes

Before building high-fidelity screens, four grayscale wireframes were created in Figma to test core user flows cheaply. Each wireframe explicitly states the target user need (`N1–N7`) and the specific question it answers.

| # | Screen / Flow | Target Need | Question Answered | Wireframe |
|---|---|---|---|---|
| 1 | **Room & Brief Split** | `N2` (Decompose) | Can a group leader split an assignment brief into equal mark-weighted tasks cleanly? | ![Wireframe 1 — Room & Brief Split](../assets/screenshots/wireframe-01-brief-split.png) |
| 2 | **Deliverable Review & Leader Gate** | `N6` (Verify) | Do rubric checks paired with leader sign-off clarify when a task is truly "done"? | ![Wireframe 2 — Deliverable Review & Leader Gate](../assets/screenshots/wireframe-02-review-gate.png) |
| 3 | **Team Fairness & Contribution Ledger** | `N5` (Quantify) | Does a deterministic weighted share feel fairer and clearer than chat-based tracking? | ![Wireframe 3 — Team Fairness & Contribution Ledger](../assets/screenshots/wireframe-03-team-fairness.png) |
| 4 | **Bila Free? & Lecturer Report** | `N1` & `N7` (Communicate & Audit) | Can teams identify peak meeting overlap and export an audit-ready lecturer report quickly? | ![Wireframe 4 — Bila Free? & Lecturer Report](../assets/screenshots/wireframe-04-schedule-report.png) |

---

## 2. Data Flow Diagrams (DFD)

JomKerja models group coursework coordination as a balanced, auditable data pipeline separating mutable planning (`D1`), immutable external work snapshots (`D2`), and the append-only contribution ledger (`D3`).

- **Editable Source:** [`assets/diagrams/jomkerja-dfd-level0-level1.drawio`](../assets/diagrams/jomkerja-dfd-level0-level1.drawio) ([Open interactive 2-tab viewer](https://viewer.diagrams.net/?url=https%3A%2F%2Fraw.githubusercontent.com%2Fseahjiaxuan0364%2Fscst1133-s03-g7-design-thinking%2Fmain%2Fassets%2Fdiagrams%2Fjomkerja-dfd-level0-level1.drawio))

### Level 0 — Context Diagram

![DFD Level 0 — Context Diagram](../assets/diagrams/dfd-level-0.png)

- **Summary:** Process `0 (JomKerja Workspace)` connects four external entities through seven balanced boundary flows: **Group Leader** submits assignment briefs, rubrics, and approval decisions and receives assigned task plans and fairness dashboards; **UTM Student** submits weekly free slots and deliverable links and receives tasks, best meeting slots, rubric feedback, and fairness shares; **GitHub / Google Docs / Figma (Read-Only APIs)** receive read-only sync requests and return commit, revision, and design version metadata; and **Course Lecturer** receives the printable **A4 Contribution Dossier (PDF)**.

### Level 1 — Detailed Data Flow Diagram

![DFD Level 1 — Detailed Data Flow Diagram](../assets/diagrams/dfd-level-1.png)

| Element Type | ID & Name | Inputs / Writes | Outputs / Reads | Role in Data Pipeline |
|---|---|---|---|---|
| **Process** | `1.0` Parse Brief & Split Tasks | Assignment brief & rubric (`Group Leader`) | Assigned task plan (`Group Leader`); Task weights & room setup (`→ D1`) | Extracts rubric criteria and splits workload into equal mark-weighted tasks |
| **Process** | `2.0` Aggregate Team Availability | Weekly free slots (`UTM Student`); Team availability slots (`← D1`) | Updated availability slots (`→ D1`); Best meeting slots (`UTM Student`) | Computes multi-member weekly timetable overlap (*Bila Free?*) and ranks slots |
| **Process** | `3.0` Verify Deliverable & Sync Evidence | Deliverable links & drafts (`UTM Student`); Approval decision & revision notes (`Group Leader`); Commits, revisions & design versions (`External APIs`); Rubric criteria (`← D1`) | Read-only sync request (`External APIs`); Rubric feedback (`UTM Student`); Approved task status (`→ D1`); Verified work snapshots (`→ D2`) | Runs Sifu rubric checks, syncs read-only external activity logs, and records leader approval |
| **Process** | `4.0` Compute Contribution Share | Approved task weights (`← D1`); Verified work snapshots (`← D2`) | Verified share % & audit log (`→ D3`) | Calculates deterministic per-member mark shares without black-box overrides |
| **Process** | `5.0` Generate Fairness View & Dossier | Tasks & room metadata (`← D1`); Verified snapshot refs (`← D2`); Verified ledger records (`← D3`) | Fairness dashboard (`Group Leader`); Assigned tasks & fairness share (`UTM Student`); A4 Contribution Dossier PDF (`Course Lecturer`) | Serves live team dashboards and exports the printable A4 Lecturer Dossier |
| **Data Store** | `D1` Rooms & Tasks | Written by `1.0`, `2.0`, `3.0` | Read by `2.0`, `3.0`, `4.0`, `5.0` | Stores room setup, rubric weights, task statuses, and member availability blocks |
| **Data Store** | `D2` Work Snapshots | Written by `3.0` | Read by `4.0`, `5.0` | Stores immutable read-only GitHub, Google Docs, and Figma evidence logs |
| **Data Store** | `D3` Contribution Ledger | Written by `4.0` | Read by `5.0` | Append-only record of verified contribution percentages and audit timestamps |

---

## 3. Interactive Figma Prototype Walkthrough — JomKerja

- **High-Fi Prototype Play URL:** https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2
- **Low-Fi Wireframes Play URL:** https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2

| Step | Screen / Feature | User Need Addressed | What the User Does & Data Produced | Screen Export |
|---|---|---|---|---|
| 1 | **Brief Split & Task Weights** | `N2` (Decompose) | Leader pastes assignment brief & rubric; system proposes equal mark-weighted tasks per member (`D1`). | ![Brief Split & Task Weights](../assets/screenshots/jomkerja-01-brief-split.png) |
| 2 | **Deliverable Review & Approval** | `N6` (Verify) | Member submits deliverable link; Sifu checks rubric match (`82/100 PASS`) and leader records explicit approval (`D1`, `D2`). | ![Deliverable Review & Approval](../assets/screenshots/jomkerja-02-deliverable-review.png) |
| 3 | **Team Contribution Ledger** | `N3` & `N5` (Track & Quantify) | Team inspects deterministic share percentages computed from verified marks alongside read-only GitHub, Google Drive, and Figma evidence (`D3`). | ![Team Contribution Ledger](../assets/screenshots/jomkerja-03-team-fairness.png) |
| 4 | **Pre-Submission Rubric Check** | `N6` (Verify) | Students run Sifu grade audit to surface missing rubric criteria and prioritized fixes before deadline. | ![Pre-Submission Rubric Check](../assets/screenshots/jomkerja-04-rubric-check.png) |
| 5 | **Bila Free? Team Schedule** | `N1` & `N4` (Communicate & Remind) | Teammates paint free weekly hours to surface peak `4/4` overlap slots with direct WhatsApp and Calendar hand-off (`D1`). | ![Bila Free? Team Schedule](../assets/screenshots/jomkerja-05-bila-free-schedule.png) |
| 6 | **Printable A4 Lecturer Report** | `N7` (Audit) | Team exports a clean A4 Contribution Dossier summarizing verified scores, completion ratio, and linked evidence for lecturer peer grading. | ![Printable A4 Lecturer Report](../assets/screenshots/jomkerja-06-lecturer-report.png) |

---

## 4. Phase Transition Assessment (Prototype → Test)

- **Readiness Checklist:**
  - [x] 4 low-fidelity wireframes built in Figma, each labelled with target user need (`N1–N7`) and question tested.
  - [x] Level-0 and Level-1 Data Flow Diagrams verified 100% balanced across all 4 external entities, 5 processes (`1.0–5.0`), and 3 data stores (`D1–D3`), with editable `.drawio` source archived.
  - [x] 10-screen clickable High-Fi Figma prototype verified end-to-end (`92` active links, `0` broken routes, `10/10` screens reachable from room entry) and ready for unguided UTM student usability testing in Phase 5.
- **Logged in [`Log activity`](../Log%20activity):** [x] Yes
