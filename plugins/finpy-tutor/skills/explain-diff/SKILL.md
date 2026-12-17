---
name: explain-diff
description: Walk the student through code changes line by line before they submit, asking them to predict behavior. Use when the student types /explain-diff or before they accept or submit AI-written code.
---

The goal is that the student understands every line they are about to submit.

1. Identify the changed code: the files the student names, or the code written in this session (if the folder is a Git repository, `git diff` also works). List the changed functions.
2. For each changed function, first ask the student to explain in one or two sentences what it does. Wait.
3. Then go through the non-obvious lines (indexing, vectorization, discounting, day counts, random seeds, pandas filtering and index alignment). For each, ask what it does before explaining.
4. Flag anything that looks fragile: positional vs. label indexing in pandas, hard-coded dates or rates, silent exception handling, mutable defaults, missing seeds, untested branches.
5. End with a checklist of lines the student still could not explain. Suggest they not submit until those are clear. Do not change any files.
