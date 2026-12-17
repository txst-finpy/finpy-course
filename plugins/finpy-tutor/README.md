# FINPY Tutor

Course tutor for QFE 5392D Financial Derivatives with Python (Texas State University, Spring 2027).

When this plugin is enabled, Claude Code works as a tutor rather than a solver. It reads the mode
on the first line of each assignment's `ASSIGNMENT.md`. In **tutor** mode it explains and gives
hints but does not write the graded functions. In **agent-verify** mode it writes code only after
you have written the spec and your own tests. In **agent** mode (capstone) it helps fully, to a
professional standard.

## Commands

| Command | What it does |
| --- | --- |
| `/finpy-tutor:hint [what you're stuck on]` | The next hint on a 4-step ladder, never the solution |
| `/finpy-tutor:explain [concept]` | A concept in course notation, with the Hull reference, a tiny example and a check question |
| `/finpy-tutor:practice [week or topic]` | A 15-minute checkpoint-style practice set; answer first, then get feedback |
| `/finpy-tutor:quiz-me` | Practice for the oral check on your own code |
| `/finpy-tutor:check-benchmarks` | Reconcile a result against parity, BSM, convergence, Hull examples, finite-difference Greeks |
| `/finpy-tutor:explain-diff` | Walk through your changes line by line before you submit |
| `/finpy-tutor:memo-coach` | Questions that help you write your own verification memo |

The short forms (`/hint`, `/explain`, ...) also work when no other command has that name.

## Setup

Open your course kit folder (`finpy-toolkit`, from Canvas) in Claude Code and accept the
folder-trust prompt; its settings register this plugin. Install it once per computer:

    claude plugin marketplace add txst-finpy/finpy-course
    claude plugin install finpy-tutor@finpy-course --scope project

The tutor is guidance, not a guarantee. You are responsible for every line you submit, and you
will be asked to explain it.
