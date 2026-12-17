# Work log: plagiarism guide for the college report

Thread: "Write plagiarism reduction guide for college report" (started 2026-12-17 04:18 UTC).

## Goal

San asked for a plain-text guide to hand to the thread that will write or revise the MarginGraph college report, so the report has minimal plagiarism through honest original writing and correct citation.

## What was done

1. Read the project's existing text: `paper/main.tex` / `paper/PAPER.md`, `docs/PROJECT_REPORT.md`, `README.md`, the launch kit and `paper/references.bib` (37 entries).
2. Checked how Turnitin builds its similarity report and what instructors can exclude, and the Indian UGC 2018 plagiarism regulations (Level 0 is up to 10% similarity).
3. Wrote the guide. It is kept in the project's shared files, not in this repo: `margingraph/report/plagiarism_guide.txt` (391 lines).

## What the guide covers

- How checkers work (matching runs of words against the web, publications and stored student papers) and what they flag.
- The biggest risk for this project: self-plagiarism against San's own public text (preprint PDF on GitHub, README, docs, website, demo Space). Fix: write fresh, cite the preprint, add a disclosure sentence, agree any reuse with the guide.
- Passages in the existing text that are likely to match other sources: dataset descriptions, metric definitions, algorithm descriptions, related-work summaries, generic intro lines, tool descriptions, code, figures.
- Ten writing rules, an eight-step workflow for the writing thread, and a pre-submission checklist.

## Finding

`docs/PROJECT_REPORT.md` (2026-10-26) still has older numbers (Hit@10 35.6%, +17% profit) than the current paper (38.1%, +14%). The guide tells the report writer to use the latest numbers from `paper/main.tex` and `docs/RESULTS_PUBLIC.md`.

## Status

Guide delivered to San in the thread. No code or results changed.

## Follow-up: general version (2026-12-17)

San asked for a second version that works for any report. Written as `margingraph/report/plagiarism_guide_general.txt` in the project's shared files, next to the first guide. Same structure (how checkers work, 12 kinds of flagged passages with fixes, 10 rules, 8-step workflow, checklist), with nothing specific to MarginGraph.
