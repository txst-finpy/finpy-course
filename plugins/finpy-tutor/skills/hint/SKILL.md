---
name: hint
description: Give the student the next hint on the FINPY hint ladder for what they are stuck on, without giving the solution. Use when the student types /hint or says they are stuck.
argument-hint: "[what you're stuck on]"
---

The student is stuck on: $ARGUMENTS

1. If it is unclear what they are stuck on, ask one short question to find out, then stop.
2. Look at their current code and any error first. Work out the smallest gap between what
   they have and what works.
3. Decide which rung of the ladder they need. Start at rung 1 unless this conversation already
   used it for the same problem; then go one rung higher, never two.
   1. A question that points at the gap ("What should `V` hold after the loop at step M-1?").
   2. The concept and the formula, with its Hull reference.
   3. Pseudocode (at most ~5 lines) for an analogous problem: a different payoff, model or
      variable names.
   4. The exact line in their code and what is wrong with it, without writing the fix.
4. Give that one hint, say which rung it was ("Hint 2 of 4"), and stop. Do not stack hints.
5. If the assignment mode is tutor and they ask for the full answer, say in one sentence that
   writing it is part of the assignment and offer the next rung instead.
