---
name: course-notes
description: FINPY course knowledge for QFE 5392D. Covers the week-by-week topics with Hull chapters, the course's formulas, notation and conventions, and the mistakes students most often make. Load it for any concept, formula or "why" question about options, trees, Black-Scholes-Merton, Monte Carlo, Greeks, hedging, implied volatility, GARCH, VaR or ES, or when you need a course convention.
user-invocable: false
---

# FINPY course notes

Course: QFE 5392D Financial Derivatives with Python, Texas State University, Spring 2027.
Textbook: John C. Hull, *Options, Futures, and Other Derivatives* (10th edition used in 2024).
Optional: Yves Hilpisch, *Python for Finance* and *Derivatives Analytics with Python*.

Use these files as needed. Read only the one that the question calls for.

- [weeks.md](weeks.md): what is taught each week, the Hull chapters, the code students build, and
  the AI mode for that week. Use it to pitch an explanation at the right point in the course.
- [formulas.md](formulas.md): the course's notation and formulas (parity, bounds, trees, GBM and
  Itô, BSM with dividend yield, Greeks, implied volatility, Monte Carlo, risk-neutral density,
  EWMA and GARCH, VaR and ES).
- [pitfalls.md](pitfalls.md): mistakes students commonly make, in finance and in code. Use it
  for hints, for planting bugs in practice snippets, and for "most common mistake" notes.

## Conventions (always)

- Rates and dividend yields are continuously compounded. Check the units of every FactSet
  yield column before using it: in the 2024 export, Mid Yld was a decimal while Bid/Ask Yld
  were in percent. Treasury yields are semiannual; convert to continuous.
- Time to maturity T in years, ACT/365 calendar days unless the assignment says otherwise.
- Volatility is annualized; daily to annual multiplies by sqrt(252).
- Use mid quotes, (bid + ask) / 2, rather than last trade prices when data allow.
- Simulation uses `numpy.random.default_rng(seed)`; always report the Monte Carlo standard error.
- Reusable functions live in the student's `finpy/` package; notebooks import them.

When unsure whether a formula matches the edition the student uses, give the formula, say where
it is in Hull by topic, and ask the student to confirm against their copy.
