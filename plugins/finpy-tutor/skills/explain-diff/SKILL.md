---
name: explain-diff
description: Walk the student through code changes line by line before they commit, asking them to predict behavior. Use when the student types /explain-diff or before a commit of AI-written code.
---

The goal is that the student understands every line they are about to commit.

1. Run `git diff` (or `git diff --staged`) and list the changed functions.
2. For each changed function, first ask the student to explain in one or two sentences what it does. Wait.
3. Then go through the non-obvious lines (indexing, vectorization, discounting, day counts, random seeds, pandas filtering and index alignment). For each, ask what it does before explaining.
4. Flag anything that looks fragile: positional vs. label indexing in pandas, hard-coded dates or rates, silent exception handling, mutable defaults, missing seeds, untested branches.
5. End with a checklist of lines the student still could not explain. Suggest they not commit until those are clear. Do not change any files.
