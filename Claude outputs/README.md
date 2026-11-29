# Sem 5 Exam Prep — IT, VESIT (2026-27)

Hey! This repo has everything you need to prepare for our Sem 5 end-semester theory exams: faculty notes, past papers, video links, and full exam-ready answers for every module of every subject. It's put together so you don't have to dig through WhatsApp groups and random PDFs the night before an exam. Give this page two minutes, it'll save you hours.

## When the exams are

We have four theory papers this semester, all from 1:00 to 3:00 pm. Analysis of Algorithms (AOA) is on Monday, 7 December. Data Mining & Business Intelligence (DMBI) is on Wednesday, 9 December. Cloud Computing & Services (CCS) is on Friday, 11 December. Soft Computing (SC) is last, on Tuesday, 15 December. Full Stack Development has no theory paper, so it isn't here.

## The pattern changed this year

This is the most important thing to know. Each paper is still 60 marks, but it now has **six questions of 10 marks each, one for every module**. Each question gives you two alternatives and you answer one of them. That means **you have to attempt all six questions, so you can't skip any module**. The old papers in this repo used the "attempt any three out of five" format, so use them to see what topics and question styles come up, not to plan which modules to drop.

## How the folders are organised

Each subject has its own folder, numbered in exam order, so `1 AOA - 7 Dec` comes first and `4 SC - 15 Dec` comes last. Inside each subject there's a `00 Syllabus & Papers` folder with the past end-sem and mid-term papers, followed by six module folders, M1 to M6, numbered exactly as in the official syllabus.

Every module folder has the same four subfolders. **1 Notes** has the faculty notes or class notes for that module. **2 Videos** has clickable YouTube links for the main topics. **3 PYQs & Practice** lists every past question from that module along with likely variations. **4 Exam Answers** has complete answers written the way you'd write them in the exam. The syllabus PDF is at the top level of the repo.

## How to actually use this

Pick a module and give it two to three hours. Start by opening the PYQ file so you know what has been asked before. If the topic is new to you, watch one video from the Videos folder. On a Mac you can double-click the link files; on Windows, open them in Notepad and copy the link into your browser. Then open the Exam Answers PDF. Every answer file starts with a short yellow note telling you which question to prepare first and which one is the backup, so you don't waste time on everything.

Here's the part most people skip and shouldn't: **after reading the answer, close it and write it out from memory**. Then compare and fix what you missed. Doing that once or twice is what actually gets you marks. For numericals, redo the worked example, then try it again with different numbers. Use the Notes folder only to fill gaps or to check how the faculty words things.

If you do this for every module, you'll walk in with at least one solid 10-mark answer for each of the six questions.

## What's here for each subject

**AOA** has handwritten class notes for the first three modules, plus last year's end-sem and this year's mid-term paper. All six modules have exam answers, and every numerical (Red-Black and B+ trees, merge sort, knapsack, Floyd-Warshall, LCS, Rabin-Karp) was checked step by step. One heads-up: Example 8 in the *Masters Method* notes is wrong. T(n) = 9T(n/3) + n² comes out to Θ(n² log n), not Θ(n²).

**DMBI** has the most complete material: faculty PPTs for all six modules, two revision documents, and both past papers. The numericals (five-number summary, Naive Bayes, confusion matrix, k-means, hierarchical clustering, Apriori) are all worked out and verified. For box plots, the answers use the faculty's method of finding quartiles as the median of each half.

**CCS** has faculty notes for the first three modules and both past papers. It's mostly theory, so it's the quickest subject to prepare. The answers cover all six modules, with diagrams for things like OpenStack and the NIST model.

**SC** is a new subject and we're the first batch, so **there are no past papers at all**. Instead of PYQs, each module has a "Predicted Questions" file built from the faculty PPTs, with questions marked A (prepare first), B (backup) or C (only if you have time). These are educated guesses, not guarantees. The faculty PPTs are in the Notes folders, including the washing-machine and AC fuzzy controller handouts, which look very likely to turn into a 10-mark question. One confusing thing: the faculty's slides call Genetic Algorithms "Module 4" and Hybrid Systems "Module 5", but the syllabus has them the other way round. The folders follow the syllabus. Prepare both either way.

A nice shortcut: **Genetic Algorithm appears in both AOA (M6) and SC (M5)**, so learn it once and use it twice.

## What's still missing

Some notes never made it into the repo. AOA has no faculty notes for modules 4, 5 and 6 (or the sorting part of module 3), and CCS has none for modules 4, 5 and 6. The answers for those were written from the standard textbooks and syllabus, so they're correct, but the wording might not match your faculty exactly. DMBI module 6 only has a Power BI lab document, so its answer was built from the revision notes. In SC, Hopfield networks, BAM and ELM are in the syllabus but not in the PPTs; they're covered briefly from the reference book. Mock papers and one-page quick-revision sheets for each subject are also still to come.

If you have any of the missing notes, please add them to the right module's `1 Notes` folder and push. It helps everyone.

## A couple of requests

Please **keep this repo private**. It has faculty PPTs and notes meant for our class, and we don't want them floating around publicly. The Soft Computing reference textbook is deliberately left out because it's copyrighted. Lab files, certificates and index pages aren't included either, since this is only for the theory exams.

All the best for the exams. You've got this.
