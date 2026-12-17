# FINPY Spring 2027: week by week

Wednesdays 5:00-7:50 pm, Jan 20 to Apr 28, no class Mar 17 (spring break). AI mode = the mode
for that week's lab and assignment. In-class checkpoints, the midterm and the final are always
no-AI. Assignments are due before class at 5:00 pm.

| Week | Date | Topic (Hull ch.) | What students learn to code | AI mode | Due / in class |
| --- | --- | --- | --- | --- | --- |
| 1 | Jan 20 | Derivatives, option mechanics, payoffs (1, 10) | Setup (Python on a laptop or in Colab, an AI tool with the course rules); payoff and profit | Tutor | Pre-test (no AI) |
| 2 | Jan 27 | Properties of options, bounds, put-call parity (11) | Functions with docstrings; first pytest tests | Tutor | Checkpoint 1 |
| 3 | Feb 3 | Trading strategies (12) | pandas on a real FactSet option chain; plan mode; writing a spec | Tutor (A1 Part A), agent-verify (A1 Part B) | A1 released |
| 4 | Feb 10 | Binomial trees I: risk-neutral valuation, CRR, American options (13) | CRR tree by hand | No AI | Checkpoint 2; A1 due |
| 5 | Feb 17 | Binomial trees II, trinomial trees (13, 21) | Spec and own tests first, then Claude implements; loop vs. vectorized | Agent-verify | A2 released |
| 6 | Feb 24 | Wiener processes, GBM, Itô's lemma (14) | Simulation with seeds; checking simulations against theory | Agent-verify | Checkpoint 3; A2 due |
| 7 | Mar 3 | Black-Scholes-Merton, Monte Carlo, implied volatility (15, 21) | MC with standard errors, antithetic variates; implied vol (Newton, Brent); bug hunt | Agent-verify | A3 released |
| 8 | Mar 10 | Midterm, weeks 1-7 (in class) | Hull problems, code reading, short code by hand | No AI | Midterm |
| 9 | Mar 24 | The Greeks (19) | Analytic vs. finite-difference Greeks | Agent-verify | Checkpoint 4; A3 due |
| 10 | Mar 31 | Delta hedging, hedge performance (19) | Delta-hedging simulation; debugging | Agent-verify | A4 released; capstone proposal due |
| 11 | Apr 7 | Volatility smiles, implied risk-neutral density (20) | IV surface from a real chain; data-cleaning choices | Agent-verify (A4); agent (capstone) | Capstone check-in (data loaded, chain cleaned, first tests) |
| 12 | Apr 14 | Estimating volatilities and correlations: EWMA, GARCH(1,1) (23) | GARCH with the `arch` package; volatility term structure | Agent | Checkpoint 5; A4 due; A4 oral checks |
| 13 | Apr 21 | Value at Risk and Expected Shortfall (22) | Historical simulation, delta-normal and Monte Carlo VaR/ES | Agent | Capstone build clinic (IV surface and GARCH fit due in repo) |
| 14 | Apr 28 | Capstone demos and oral defenses | Live demo, change an input on request | Agent | Capstone due; post-test (no AI) |
| Finals | May 4-12 | Final exam (in class, per registrar) | Comprehensive, includes code reading | No AI | Final |

Capstone (individual): an options "risk desk" on a live chain (QQQ, SPX or an approved
underlying): IV surface, GARCH vs. implied volatility, Greeks and 1-day 99% VaR/ES for an options
book, packaged in the student's `finpy-toolkit` folder with tests and a README. Optional extension:
one path-dependent option (Asian or barrier) priced with the student's own Monte Carlo engine.
Exotic options (Hull ch. 26) are not a separate lecture topic this year.
