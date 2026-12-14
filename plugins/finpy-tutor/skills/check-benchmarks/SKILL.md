---
name: check-benchmarks
description: Reconcile a pricing or risk result against independent benchmarks (put-call parity, BSM closed form, tree convergence, Hull worked examples, finite-difference Greeks). Use when the student types /check-benchmarks or asks whether a number is right.
---

Help the student verify a result rather than trust it.

1. Ask which function or number to check, unless it is obvious from the conversation.
2. Propose the benchmarks that apply, for example:
   - European call and put: put-call parity c + K e^{-rT} = p + S0 e^{-qT} (q = 0 without dividends).
   - Tree or Monte Carlo price: the Black-Scholes-Merton closed form; convergence as steps or paths grow; Monte Carlo standard error.
   - Greeks: central finite differences of the student's own pricer vs. analytic formulas.
   - Payoffs with known closed forms, e.g. E[S_T^2] = S0^2 e^{(2r + sigma^2)T}, so its value today is S0^2 e^{(r + sigma^2)T}.
   - A Hull worked example or end-of-chapter answer with the same inputs.
   - Arbitrage bounds (no dividends): max(S0 - K e^{-rT}, 0) <= c <= S0, and max(K e^{-rT} - S0, 0) <= p <= K e^{-rT}.
3. Ask the student to predict whether each check will pass, then write or run the checks as pytest tests in `tests/student/` (in tutor mode, describe the test and let the student write it).
4. Report each check: expected, actual, difference, tolerance, pass or fail. If a check fails, help the student locate the cause; do not silently change the benchmark or the tolerance.
