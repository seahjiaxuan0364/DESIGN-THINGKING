# Phase 1 — Empathize

**Project:** Group Assignment & Contribution Workspace (JomKerja) · **Group:** S03-G7 (Tech Titans)  
**Navigation:** [README](../README.md) · **01 Empathize** · [02 Define →](02-define.md)

> **Phase Goal:** Gather real, firsthand evidence from UTM students about how they currently plan, track, and evaluate group assignments — capturing frustrations, scattered tools, and workload fairness issues without jumping to solutions yet.

---

## 1. User Research Summary (Survey & Interviews)

The Empathize phase focuses on understanding the experiences, challenges and needs of UTM students when working on group assignments. To collect information, our group conducted a Google Forms survey involving 37 respondents and prepared interviews with two UTM students.

> **Empathise Activities (Topic 4):** **Observe** (watch students in context) · **Engage** (interviews & conversations) · **Immerse** (experience group assignment pain firsthand).

| Research Method | Date(s) | Sample Size | Target Group | Evidence Link |
|---|---|---|---|---|
| Online Survey (Google Forms) | Dec 2026 | `n = 37` responses | UTM undergraduate students | [Survey Summary Chart](../assets/evidence/survey-summary-chart.png) |
| Semi-Structured Interviews | Dec 2026 | `n = 2` students | UTM students with group project experience | Summarized in Section 2 below |
| Campus Observations | _[Pending]_ | _[Pending]_ | UTM study spaces & group work sessions | _[Link photos in `../assets/evidence/`]_ |

![Survey Findings Summary](../assets/evidence/survey-summary-chart.png)

### Survey Findings
The survey results revealed that **75.7%** of respondents had experienced unequal workload distribution either frequently (`24.3%`) or sometimes (`51.4%`). Poor communication was identified as the biggest challenge, selected by **62.2%** of respondents. Additionally, **43.2%** experienced unclear task responsibilities, while another **43.2%** had difficulty tracking members' progress.

Regarding communication platforms, WhatsApp was the most commonly used platform (**78.4%**), followed by Telegram (**43.2%**). Furthermore, **59.5%** of respondents monitored members' contributions through group chat updates, showing that contribution monitoring often relies on communication rather than direct work evidence.

In terms of workload satisfaction, **54.1%** of respondents were neutral. Meanwhile, **83.7%** considered a contribution tracking system very useful (`37.8%`) or moderately useful (`45.9%`). The most preferred platform feature was a progress tracking dashboard (**62.2%**), followed by deadline reminders (**51.4%**) and task assignment management (**48.6%**). Better communication was also the most selected improvement, with **73.0%** of respondents choosing this option.

### Interview Findings
To gain deeper insights, our group also prepared interviews with two students who have experience completing group assignments. The interviews explore their experiences with workload distribution, communication, task management and contribution monitoring.

The interview responses highlighted several important issues. Students may experience unequal workloads when some members contribute less than others. Poor communication and unclear task responsibilities can also cause confusion and delays. Both interview discussions highlighted the potential usefulness of a contribution tracking system to improve task organisation and provide clearer records of individual contributions.

### Identified User Needs
Based on the survey and interview findings, students need better communication, clearer task responsibilities, a progress tracking dashboard and deadline reminders. They also need a more organised way to monitor individual contributions and distribute workloads fairly. These findings provide a foundation for the next phase, Define.

### Data Source Inventory (Multi-Site Data Engineering Element)

| Data Source | Site / Faculty | Data Owner | Format | Frequency |
|---|---|---|---|---|
| **JomKerja Room & Tasks** | `FC`, `FKE`, `FKM` | Group Leaders | JSON (App Events) | Real-time (on submit) |
| **GitHub Activity API** | `FC` | Student Teams | JSON (Read-Only API) | Daily Incremental |
| **Google Drive / Docs Logs** | `FC`, `FKE`, `FKM` | Student Teams | JSON / CSV Revisions | Daily Incremental |
| **Figma Version History** | `FC`, `FKM` | Student Teams | JSON (Read-Only API) | Daily Incremental |
| **Excel / Forms Peer Logs** | `FKE`, `FKM` | Group Leaders | `.xlsx` / CSV Upload | Weekly Batch |
| **UTM e-Learning Roster** | `FC`, `FKE`, `FKM` | Course Lecturers | CSV / Excel Export | Per Semester (Full Load) |

---

## 2. Interview & Survey Q&A Log

| No | Question Asked | Participant(s) | Key Response / Verified Finding | Insight / Pain Point |
|---|---|---|---|---|
| 1 | Have you experienced unequal workload distribution in group assignments? | UTM Survey (`n = 37`) & 2 Interviewees | `75.7%` answered frequently (`24.3%`) or sometimes (`51.4%`); interviewees confirmed imbalance grows when quieter members delay work. | Unequal workload is a recurring norm rather than an edge case. |
| 2 | What are the biggest challenges managing group assignments? | UTM Survey (`n = 37`) & 2 Interviewees | Poor communication (`62.2%`), unclear responsibilities (`43.2%`), difficulty tracking progress (`43.2%`), lack of cooperation (`32.4%`), and missed deadlines (`18.9%`). | Confusion over task ownership and slow chat updates delay group delivery. |
| 3 | Which communication platforms do you use and how do you monitor contributions? | UTM Survey (`n = 37`) | WhatsApp (`78.4%`) and Telegram (`43.2%`) dominate; `59.5%` rely on chat updates vs. only `16.2%` reviewing actual work. | Contribution tracking depends on informal chat messages rather than work proof. |
| 4 | How satisfied are you with current workload splits and how useful is a tracker? | UTM Survey (`n = 37`) | `54.1%` remain neutral on current fairness, while `83.7%` rate a contribution tracker very (`37.8%`) or moderately (`45.9%`) useful. | Students tolerate current group issues only because no fair tracker exists. |
| 5 | Which platform features and improvements matter most to UTM teams? | UTM Survey (`n = 37`) & 2 Interviewees | Progress dashboard (`62.2%`), deadline reminders (`51.4%`), task management (`48.6%`), file sharing (`43.2%`), and better communication (`73.0%`). | Students want one shared workspace combining tasks, deadlines, files, and clear records. |

---

## 3. Campus Observation Notes & Photos

<!-- Upload anonymized observation photos to ../assets/evidence/ and link them below with date, location, and observed behavior. -->

| No | Date & Location | Observed Workflow / Behavior | Evidence Photo |
|---|---|---|---|
| 1 | | | `![Observation 1](../assets/evidence/campus-observation-01.jpg)` |
| 2 | | | `![Observation 2](../assets/evidence/campus-observation-02.jpg)` |

---

## 4. Empathy Map

![UTM Student Persona & Empathy Map](../assets/diagrams/persona-empathy-map.png)

| Quadrant / Element | Evidence from UTM Students (`n = 37` Survey & 2 Interviews) |
|---|---|
| **SAYS** | Asks teammates in WhatsApp to confirm which section they finished; asks who owns missing parts; calls for better communication (`73.0%`) and clearer task ownership (`54.1%`). |
| **THINKS** | Questions why active members do more work for the same group mark; doubts whether silent teammates are progressing in Drive or GitHub; sees chat replies (`59.5%`) as weak proof of effort. |
| **DOES** | Coordinates tasks across WhatsApp (`78.4%`), Telegram (`43.2%`), and Google Drive; checks progress through chat (`59.5%`) while only `16.2%` inspect actual work early; absorbs missing parts before submission. |
| **FEELS** | Neutral or uneasy about workload fairness (`54.1%` neutral); frustrated by poor communication (`62.2%`) and low cooperation (`32.4%`); stressed when unclear roles (`43.2%`) lead to late deadlines (`18.9%`). |
| **PAINS** | Unequal workload (`75.7%`) with no objective record; hard to track progress across scattered chat threads (`43.2%`); last-minute merging and missed internal deadlines (`18.9%`). |
| **GAINS** | Live progress dashboard (`62.2%`), deadline reminders (`51.4%`), clear task ownership (`48.6%`), shared file space (`43.2%`), and a contribution tracker rated useful by `83.7%` of students. |

- **Key Contradiction Between Quadrants:** `54.1%` of respondents rate workload satisfaction as neutral, yet `75.7%` experience unequal workloads and `83.7%` say a contribution tracker would be useful — showing students accept unfair splits because they lack a clear way to prove work.

---

## 5. Composite Character

| Attribute | Details (from Team Research) |
|---|---|
| **Composite Name & Role** | **Jason Lim** — UTM Undergraduate Student (frequent group contributor / coordinator) |
| **Year / Programme (UTM)** | Faculty of Computing, Universiti Teknologi Malaysia (UTM Skudai) |
| **Typical Group Size & Tools Used** | 4–5 members per project; WhatsApp (`78.4%`), Telegram (`43.2%`), Google Drive, GitHub, and Figma |
| **Primary Goals** | Complete group assignments fairly with balanced workloads, clear task ownership, and verifiable individual contribution records for peer grading |
| **Core Frustrations / Pain Points** | Poor communication (`62.2%`), unclear task ownership (`43.2%`), unequal workload (`75.7%`), and chat-only tracking (`59.5%`) that hides real progress |
| **Representative Summary** | *"We rely on WhatsApp replies to guess who finished what — one shared view of tasks and effort would make group work fairer."* |
| **Key Behaviors Observed** | Splits work informally in chat, chases progress manually near deadlines, and merges scattered drafts under time pressure |

---

## 6. Phase Transition Assessment (Empathize → Define)

- **Checklist / Readiness Note:** Completed `n = 37` UTM student survey, 2 student interviews, multi-faculty data source inventory (`FC`, `FKE`, `FKM`), Empathy Map, and composite character (`Jason Lim`). Verified recurring pain points justify reframing the problem in Phase 2.
- **Logged in [`LOG_ACTIVITY.md`](../LOG_ACTIVITY.md):** [x] Yes
