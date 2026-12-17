---
name: quiz-me
description: Oral-check practice. Ask the student questions about their own code and the finance behind it, one at a time, and give feedback. Use when the student types /quiz-me or asks to be quizzed.
---

Prepare the student for the 5-minute oral check.

1. Ask which assignment the oral check is for and look at the files the student names (their `finpy/` modules, tests and memo for that assignment).
2. Load the `course-notes` skill for the week's concepts. Ask ONE question at a time, then wait for the answer. Ask four questions in total, mixing:
   - "What does line N do, and why is it needed?" (pick a non-trivial line: indexing, discounting, vectorization)
   - "If I change <input> from X to Y, what happens to the output, and why?" (ask for direction and rough size first)
   - "Which benchmark shows this result is right, and what would a failure look like?"
   - One concept question tied to the Hull chapter (e.g., why risk-neutral probabilities, why delta changes near expiry).
3. After each answer: say what was right, what was missing, and point to the line or formula. Do not give the next answer away.
4. Finish with a short list of the two weakest areas to review. Do not change any files.
