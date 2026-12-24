<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg" />
  <img src=".github/assets/logo-light.svg" alt="JomKerja" width="280" />
</picture>

# Group Assignment & Contribution Workspace

**SCST1133 · Data Engineering Ecosystem — Design Thinking Project**
Faculty of Computing, Universiti Teknologi Malaysia (UTM) · Semester 1, 2026/2027

![Course: SCST1133](https://img.shields.io/badge/course-SCST1133-0F766E)
![Group: S03--G7 Tech Titans](https://img.shields.io/badge/group-S03--G7%20Tech%20Titans-111113)
![Section: 03](https://img.shields.io/badge/section-03-57534E)
![Prototype: Figma Interactive](https://img.shields.io/badge/prototype-Figma%20Interactive-0F766E)

[Prototype Docs](docs/04-prototype.md) · [Phase Docs](docs/01-empathize.md) · [Activity Log](LOG_ACTIVITY.md) · [Report](report/README.md) · [Slides](slides/README.md) · [Issues](../../issues)

</div>

---

## Overview

This repository organizes the **Design Thinking** research, documentation, prototype evidence, and final deliverables for **Group S03-G7 (Tech Titans)** under **SCST1133 Data Engineering Ecosystem**, supervised by **Assoc. Prof. Dr. Mohd Shahizan Othman**.

Our project applies the five-stage Design Thinking process (*Empathize, Define, Ideate, Prototype, Test*) to a campus data-engineering problem, designing **JomKerja** as an interactive **Figma** workspace prototype.

| Field | Details |
|---|---|
| **Course** | SCST1133 · Data Engineering Ecosystem |
| **Faculty & University** | Faculty of Computing, Universiti Teknologi Malaysia (UTM) |
| **Semester** | Semester 1, 2026/2027 |
| **Lecturer** | Assoc. Prof. Dr. Mohd Shahizan Othman |
| **Section & Group** | Section 03 · Group S03-G7 (*Tech Titans*) |
| **Registered Project Title** | Group Assignment & Contribution Workspace |
| **Prototype Platform** | Figma Interactive Prototype — *JomKerja* ([High-Fi Prototype](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=6-2&starting-point-node-id=6-2) · [Low-Fi Wireframes](https://www.figma.com/proto/XTq5hgKjSCTvnDoUXtBeXt?node-id=5-2&starting-point-node-id=5-2) · [Editable DFD](assets/diagrams/jomkerja-dfd-level0-level1.drawio) · [Sample Data](assets/data/)) |

## Registered Campus Problem

> "UTM students face uneven workloads and free-riding in group projects because progress is scattered across tools. Without objective contribution data, deadlines slip and peer grading is unfair."

## Team — S03-G7 · Tech Titans

| No | Member Name | Matric Number | Role / Focus |
|---|---|---|---|
| 1 | Muhammad Amir Mujahid Nasrullah bin Imam Sunaryo | A26CS0203 | Leader · Prototype & Data Engineering Lead |
| 2 | Nur Amni Najiha binti Nor Hizam | A26CS0289 | Test & Video Lead |
| 3 | Seah Jia Xuan | A26CS0364 | Project Assistant · Empathize & Slides Lead |
| 4 | Siti Nuraishah binti Mohd Hatta | | Define & Ideate Lead |

## Deliverables & Deadlines

| Deliverable | Platform / Location | Deadline | Status |
|---|---|---|---|
| Title Registration | Course Portal | Fri, 18 Dec 2026 | Done |
| Final Report PDF (`S03-G7.pdf`) | UTM e-Learning · [`report/`](report/README.md) | Thu, 31 Dec 2026, 6.00 pm | In Progress |
| Project Video (4–5 min) | YouTube (link in report & README) | Thu, 31 Dec 2026, 6.00 pm | Pending |
| Pecha Kucha Slides PDF (6–9 slides, 20s each) | GitHub · [`slides/`](slides/README.md) | Mon, 4 Jan 2027, 6.00 pm | Pending |
| In-Class Pecha Kucha Presentation | Section 03 Lecture | Tue, 5 Jan 2027 | Pending |
| Final Report PDF & LinkedIn Post Links | GitHub (`report/S03-G7.pdf`) & LinkedIn | Thu, 7 Jan 2027, 6.00 pm | Pending |

## Design Thinking Documentation

![Design Thinking Process & Assessment Checkpoints](assets/diagrams/design-thinking-process.png)

Each phase template below contains structured headings, rubric prompts, and empty tables to be completed collaboratively by the team with real UTM research and testing evidence.

| Stage | Document | Focus |
|---|---|---|
| 01 | [`docs/01-empathize.md`](docs/01-empathize.md) | User survey & interview summaries, Q&A log, campus observations, composite character |
| 02 | [`docs/02-define.md`](docs/02-define.md) | Re-framed problem statement, user persona, journey map, list of needs (as verbs) |
| 03 | [`docs/03-ideate.md`](docs/03-ideate.md) | Brainstorming notes, 3–5 data-based solution concepts, selected solution rationale |
| 04 | [`docs/04-prototype.md`](docs/04-prototype.md) | Low-fidelity wireframes, Data Flow Diagrams (DFD), interactive Figma prototype walkthrough |
| 05 | [`docs/05-test.md`](docs/05-test.md) | Usability testing protocol, UTM student feedback summary, final refinements |
| 06 | [`docs/06-reflections.md`](docs/06-reflections.md) | Individual SCST1133 reflections (Q1–Q3) for all 4 members & task breakdown |

## Repository Layout

```text
.
├── .github/
│   ├── assets/                        # project logos
│   ├── ISSUE_TEMPLATE/                # Task & user-research issue templates
│   └── PULL_REQUEST_TEMPLATE.md       # PR checklist
├── assets/
│   ├── data/                          # Simulated multi-faculty raw & cleaned CSV datasets
│   ├── diagrams/                      # DFDs, personas, user journey maps, comparison dashboard
│   ├── evidence/                      # Survey charts, interview & observation proof
│   ├── screenshots/                   # Low-fi wireframes & Figma prototype captures
│   └── team/                          # Member portraits for report cover & slides
├── docs/
│   ├── 01-empathize.md                # Phase 1: UTM survey (n = 37), interviews & data sources
│   ├── 02-define.md                   # Phase 2: POV, Jason Lim persona, journey map & needs
│   ├── 03-ideate.md                   # Phase 3: 5-option data comparison table & ideation slot
│   ├── 04-prototype.md                # Phase 4: Wireframes, multi-faculty DFD, CSVs & Figma
│   ├── 05-test.md                     # Phase 5: 5-task test protocol & feedback slot
│   └── 06-reflections.md              # Individual reflections (Q1–Q3) & task summary
├── report/                            # Final report submission guide & S03-G7.pdf slot
├── slides/                            # Pecha Kucha slides guide & PDF slot
├── LOG_ACTIVITY.md                    # Official SCST1133 team activity log
└── README.md                          # Project overview & navigation
```

## Contribution Workflow

1. **Track work with Issues** — Open or claim a task using the [Design Thinking Task](.github/ISSUE_TEMPLATE/design-thinking-task.md) or [User Research Log](.github/ISSUE_TEMPLATE/user-research-log.md) issue template before starting work.
2. **Place files in the right folders** — Write phase notes in [`docs/`](docs/), upload diagrams/photos/screenshots to the matching subfolder in [`assets/`](assets/), and put final PDFs in [`report/`](report/) or [`slides/`](slides/).
3. **Log every contribution** — Add a dated row to the root [`LOG_ACTIVITY.md`](LOG_ACTIVITY.md) table with the phase, member name, task, source/tool used, and GitHub link.
4. **Submit via Pull Request** — Use the [Pull Request template](.github/PULL_REQUEST_TEMPLATE.md) so teammates can review changes against the SCST1133 rubric before merging.
