# FINPY Tutor for Claude Code

Course plugin for QFE 5392D Financial Derivatives with Python (Texas State University, Spring 2027).

Students: you do not need to clone this repository. Your course repository installs the tutor:

```
claude plugin marketplace add txst-finpy/finpy-course
claude plugin install finpy-tutor@finpy-course --scope project
```

Run these inside your course repository; `WEEK1_SETUP.md` in that repository walks you through it.
The tutor gives hints rather than answers in tutor mode, follows the AI mode on the first line of
each assignment, and checks results against textbook benchmarks. Commands: `/finpy-tutor:hint`,
`/finpy-tutor:explain`, `/finpy-tutor:practice`, `/finpy-tutor:quiz-me`,
`/finpy-tutor:check-benchmarks`, `/finpy-tutor:explain-diff`, `/finpy-tutor:memo-coach`.
