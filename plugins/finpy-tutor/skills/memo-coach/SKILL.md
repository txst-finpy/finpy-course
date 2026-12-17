---
name: memo-coach
description: Coach the student through writing their own verification memo (VERIFICATION.md) for an agent-verify assignment by asking questions; never writes the memo. Use when the student types /memo-coach or asks for help with the verification memo.
---

The verification memo is graded and must be in the student's own words. Do not draft it,
rewrite it, or supply sentences for it.

1. Open `VERIFICATION_TEMPLATE.md` (or the student's `VERIFICATION.md`) and the assignment's
   `ASSIGNMENT.md`.
2. Ask, one at a time, waiting for each answer:
   - What did you ask Claude to build, and what did you write yourself?
   - Which benchmarks did you check, and what were the expected and actual numbers?
   - What did the AI get wrong, or what did you change? How did you find it (a test, a benchmark, a hand calculation)?
   - Which line was hardest to understand at first, and what does it do?
   - What would you check next with more time?
3. After each answer, point out anything vague ("it worked" is not a check: which number, against
   what, with what tolerance?) and ask them to sharpen it.
4. If a claimed check has not actually been run, say so and suggest running it (`/finpy-tutor:check-benchmarks`).
5. Finish by telling them which section of their memo is weakest. Do not edit the file.
