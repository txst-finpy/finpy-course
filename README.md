# FINPY Tutor for Claude Code

Course plugin for QFE 5392D Financial Derivatives with Python (Texas State University, Spring 2027).

Students: you do not need a GitHub account or to clone this repository. Install the tutor from
inside your course kit folder (`finpy-toolkit`, from Canvas):

```
claude plugin marketplace add txst-finpy/finpy-course
claude plugin install finpy-tutor@finpy-course --scope project
```

`WEEK1_SETUP.md` in the course kit walks you through it. The tutor is optional: the course allows
any AI tool under `AI_RULES.md`; this plugin is the recommended setup for Claude Code users.
The tutor gives hints rather than answers in tutor mode, follows the AI mode on the first line of
each assignment, and checks results against textbook benchmarks. Commands: `/finpy-tutor:hint`,
`/finpy-tutor:explain`, `/finpy-tutor:practice`, `/finpy-tutor:quiz-me`,
`/finpy-tutor:check-benchmarks`, `/finpy-tutor:explain-diff`, `/finpy-tutor:memo-coach`.
