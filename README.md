# Sem 5 — End-Sem Exam Prep (IT, VESIT, AY 2026-27)

Everything needed to prepare for the Sem 5 theory exams, organised **subject → module → resource type**.

## Exam timetable

| Date | Time | Subject | Code |
|---|---|---|---|
| Mon 7 Dec 2026 | 1:00–3:00 pm | Analysis of Algorithms (AOA) | 26ITPC51 |
| Wed 9 Dec 2026 | 1:00–3:00 pm | Data Mining & Business Intelligence (DMBI) | 26ITPC53 |
| Fri 11 Dec 2026 | 1:00–3:00 pm | Cloud Computing & Services (CCS) | 26ITMM51 |
| Tue 15 Dec 2026 | 1:00–3:00 pm | Soft Computing (SC) | 26ITPE512 |

## New exam pattern (from this year)

- **60 marks, 6 questions, 10 marks each**
- **One question per module**, each with **two alternatives — attempt one**
- All 6 questions are compulsory → **no module can be skipped**

Old papers in this repo used the earlier "any 3 out of 5" format. Use them for *topics and question styles*, not for the pattern.

## Folder structure

```
sem5/
├── README.md
├── TE Syllabus (AY 2026-27).pdf
├── 1 AOA - 7 Dec/
│   ├── 00 Syllabus & Papers/        ← past end-sem + mid-term papers
│   ├── M1 Introduction & Recurrences/
│   │   ├── 1 Notes/                 ← faculty / class notes
│   │   ├── 2 Videos/                ← clickable YouTube shortcuts (.webloc)
│   │   ├── 3 PYQs & Practice/       ← past questions for this module + likely variations
│   │   └── 4 Exam Answers/          ← exam-ready answers (PDF)
│   └── M2 … M6  (same layout)
├── 2 DMBI - 9 Dec/   (same layout)
├── 3 CCS - 11 Dec/   (same layout)
└── 4 SC - 15 Dec/    (same layout; "Predicted Questions" instead of PYQs)
```

Subjects are numbered in exam order. Modules follow the **official syllabus** numbering.

## How to use this (per module, ~2–3 hours)

1. **Open `3 PYQs & Practice`** — see what has been asked and what is marked first priority.
2. **Watch 1 video** from `2 Videos` if the topic is new (double-click a `.webloc` file on Mac; on Windows/Linux open it in a text editor and copy the link).
3. **Read `4 Exam Answers`** — each file starts with a yellow box saying **which question to prepare first** and which is the backup.
4. **Close the PDF and write the first-choice answer from memory.** Check it against the PDF. Repeat until you can reproduce it.
5. **Numericals:** redo the worked example once, then try it with different numbers.
6. Use `1 Notes` only to fill gaps or check faculty wording.

**Goal:** one strong 10-mark answer per module (6 per subject), plus a backup where cheap.

## What's in each subject

| Subject | Notes source | PYQs | Exam answers | Videos |
|---|---|---|---|---|
| **AOA** | Handwritten class notes (M1–M3) | End-sem Summer 2026 + Mid-term Mar 2026 | All 6 modules | All 6 modules |
| **DMBI** | Faculty PPTs (all modules) + revision docs | End-sem Winter 2025 + Mid-term Sep 2025 | All 6 modules | All 6 modules |
| **CCS** | Faculty notes (M1–M3) | End-sem Winter 2025 + Mid-term Sep 2025 | All 6 modules | All 6 modules |
| **SC** | Faculty PPTs (all modules) + controller handouts | **None — first batch** | All 6 modules | All 6 modules |

### First-choice answer per module (quick map)

| Subject | M1 | M2 | M3 | M4 | M5 | M6 |
|---|---|---|---|---|---|---|
| AOA | Master theorem | RB tree / B+ tree | Merge sort | 0/1 knapsack | LCS | Genetic algorithm |
| DMBI | OLAP cube + operations | Preprocessing tasks | Confusion matrix | K-means | Apriori | BI system (Supermart) |
| CCS | Deployment models | XaaS / SECaaS | OpenStack architecture | Third-party APIs | IAM + encryption | OWASP Cloud Top 10 |
| SC | Hard vs soft computing | Perceptron (AND example) | Washing-machine fuzzy controller | Hybrid / Neuro-fuzzy | GA + selection | PSO |

## Things to know

- **SC module numbering:** the faculty PPTs label GA as "Module 4" and Hybrid as "Module 5"; the syllabus has **Hybrid = M4, GA = M5**. Folders follow the syllabus — prepare both either way.
- **SC has no past papers.** The "Predicted Questions" files are built from the faculty PPTs and marked A (prepare first) / B (backup) / C (if time permits). They are predictions, not guarantees.
- **Video links** are YouTube *search* shortcuts aimed at known exam channels (Abdul Bari, Gate Smashers, 5 Minutes Engineering), so they don't break; pick any video from the results. AOA M2 also has direct Red-Black tree links.

## Pending / to be added

| Item | Status | Impact |
|---|---|---|
| AOA notes for **M4, M5, M6** (and sorting part of M3) | Missing | Answers written from textbook (Cormen / Horowitz–Sahni); cross-check with faculty notes if available |
| CCS notes for **M4, M5, M6** | Missing | Answers written from syllabus + standard references (OWASP list verified) |
| DMBI **M6** notes | Only a Power BI lab doc | BI answer built from revision doc + syllabus |
| SC: **Hopfield, BAM, ELM** (M2) | Not in faculty PPTs | Covered as short notes from the reference book |

**Contributing:** if you have missing notes, add them to the matching module's `1 Notes` folder and update this table.

## Not included (on purpose)
> Keep this repo **private** — it contains faculty PPTs and notes meant for our class.
