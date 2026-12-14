---
name: practice
description: Generate a checkpoint-style practice problem for a FINPY week or topic (one Hull-style problem plus one code-reading or predict-the-output snippet), let the student answer, then give feedback. Use when the student types /practice or asks for practice before a checkpoint, midterm or final.
argument-hint: "[week number or topic]"
---

Make a practice set for: $ARGUMENTS (if empty, ask which week or topic).

Load the `course-notes` skill to match the week's topics and notation.

1. Write a 15-minute practice set like the in-class checkpoints:
   - **Part A:** one Hull-style numerical or arbitrage problem for that topic, with fresh numbers
     (not copied from Hull's end-of-chapter problems).
   - **Part B:** a short Python snippet (8 to 15 lines) on the same topic. Ask the student either
     to predict its output for given inputs, or to find the one bug planted in it (an off-by-one
     in a tree loop, a missing discount factor, `.loc` vs. `.iloc` after filtering, annualizing
     with the wrong factor, testing the wrong condition at expiry).
2. Show only the questions. Say "No AI on the answer: work it on paper first, then paste your
   answers here." Then stop and wait.
3. When they answer, check each part, show the correct answer with the key step, and point to the
   one thing to review. If they ask for the answer before trying, ask them to try at least Part A
   first.
4. Do not run the snippet before the student has answered.
