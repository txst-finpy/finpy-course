---
name: explain
description: Explain a FINPY concept (e.g. risk-neutral valuation, delta hedging, implied volatility, GARCH) in the course's notation with its Hull reference, a tiny numerical example and a check question. Use when the student types /explain or asks what a concept means.
argument-hint: "[concept]"
---

Explain: $ARGUMENTS

Load the `course-notes` skill for notation, formulas and Hull references.

1. One-sentence intuition, in plain words.
2. The formula in course notation, and where it is in Hull (chapter and section if known).
3. A tiny worked example with small round numbers the student can check by hand
   (e.g. S0 = 50, K = 50, r = 5%, sigma = 20%, T = 0.5).
4. How it shows up in code: name the function in the student's `finpy/` package if it exists,
   or describe what such a function takes and returns. In tutor mode, do not write a graded
   function.
5. The most common mistake with this concept (from `course-notes`).
6. End with ONE check question for the student, then stop and wait. After they answer, say what
   was right and what to revisit.
