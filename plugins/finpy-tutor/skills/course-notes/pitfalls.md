# Common mistakes in FINPY

Use these for hints, "most common mistake" notes, and planted bugs in practice snippets.
During a graded bug hunt, do not tell the student which bug is in the assignment's notebook;
use the hint ladder instead.

## Finance
- **Using last trade prices.** Stale quotes break parity checks and implied volatility. Use the
  bid-ask mid, and drop options with zero open interest or no bid.
- **Mixing units.** Yields in percent vs. decimals; T in days vs. years; daily vs. annual
  volatility (sqrt(252)).
- **Compounding.** Treasury note and bond yields are quoted on a bond-equivalent (semiannual) basis;
  the course models use continuous compounding. Say which you use and convert if needed.
- **Interpolating the curve.** A maturity outside the quoted range needs an explicit rule
  (flat extrapolation from the nearest end point), not the maximum yield.
- **Implied volatility that does not solve.** If the price is below intrinsic value or above
  the upper bound, no volatility works. Check the bounds before calling the root finder.
- **American options in trees.** Forgetting to compare early exercise with continuation at
  every node, or doing it only at the last step. The two-step American put was the most-missed
  question on the 2024 midterm.
- **Spreads and payoffs.** Confusing payoff with profit (forgetting the premium); sign errors
  on short legs; contract size (one contract = 100 shares).
- **Delta hedging.** Check every step of the hedge against Hull's Tables 19.2 and 19.3: the
  exercise condition at maturity, interest on the cumulative cost, and which stock price each
  quantity is evaluated at.
- **GARCH units.** The `arch` package works best with returns in percent (100 x returns), so its
  omega is in percent squared; convert back before computing V_L or annualizing.
- **VaR signs.** Write losses as positive numbers; a 99% VaR is a high percentile of losses, not a
  low percentile of returns.

## Python and pandas
- **Positional vs. label indexing.** After filtering a DataFrame, its index keeps the original
  labels. Looping `for i in range(len(df))` with `df.loc[i, ...]` breaks or picks the wrong rows.
  Use `.iloc`, `reset_index(drop=True)`, or a vectorized operation.
- **Off-by-one in trees.** M steps give M + 1 terminal nodes; arrays need shape (M + 1, M + 1).
- **Modifying a slice.** `SettingWithCopyWarning` means you may be writing to a copy; use
  `.loc` on the original or `.copy()` deliberately.
- **Missing seeds.** Unseeded simulations cannot be reproduced or graded; use
  `numpy.random.default_rng(seed)`.
- **Python loops where NumPy works.** Pure-Python loops over 10^5 paths are slow; vectorize, and
  time both.
- **Copy-pasted functions.** Redefining `bsm_call` in every notebook lets versions drift; import
  it from the `finpy` package.
- **Silent failures.** A bare `try/except: pass` around a root finder hides options that failed;
  record and report them.
- **Plots that mislabel the data.** Titles and legends must name the right underlying and expiry.
