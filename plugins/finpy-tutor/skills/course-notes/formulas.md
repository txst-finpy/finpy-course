# FINPY formulas and notation

Notation: S0 stock price today, K strike, T time to maturity (years), r risk-free rate and q
dividend yield (continuous), sigma volatility, c and p European call and put, C and P American,
N(.) standard normal CDF, N'(.) its density.

## Payoffs, bounds, parity (Hull ch. 10-11)
- Call payoff max(S_T - K, 0); put payoff max(K - S_T, 0).
- No-dividend bounds: max(S0 - K e^{-rT}, 0) <= c <= S0 and max(K e^{-rT} - S0, 0) <= p <= K e^{-rT}.
- Put-call parity: c + K e^{-rT} = p + S0 e^{-qT} (q = 0 without dividends; with known cash
  dividends with present value D: c + D + K e^{-rT} = p + S0).
- American, no dividends: S0 - K <= C - P <= S0 - K e^{-rT}. An American call on a
  non-dividend-paying stock should never be exercised early.

## Trees (Hull ch. 13, 21)
- One step: risk-neutral probability p = (e^{(r-q)dt} - d) / (u - d); value
  f = e^{-r dt} [p f_u + (1 - p) f_d].
- CRR: dt = T/M, u = e^{sigma sqrt(dt)}, d = 1/u. Node (i down-moves after j steps):
  S0 u^{j-i} d^{i}. Backward induction from the payoff at step M.
- American option: at each node take max(intrinsic value, discounted continuation value).
- Trinomial (course handout, Boyle 1986 form): u = e^{sigma sqrt(2 dt)}, m = 1, d = 1/u;
  with a = e^{(r-q)dt/2}, b = e^{sigma sqrt(dt/2)}:
  p_u = ((a - 1/b) / (b - 1/b))^2, p_d = ((b - a) / (b - 1/b))^2, p_m = 1 - p_u - p_d.
- A claim paying S_T^2 is worth S0^2 e^{(r + sigma^2) T} today (no dividends), because
  E[S_T^2] = S0^2 e^{(2r + sigma^2) T} under the risk-neutral measure.

## Stochastic processes (Hull ch. 14)
- Wiener increment: dz = epsilon sqrt(dt), epsilon ~ N(0, 1).
- Generalized Wiener: dx = a dt + b dz.
- GBM: dS = mu S dt + sigma S dz; ln S_T ~ N(ln S0 + (mu - sigma^2/2) T, sigma^2 T).
- Exact simulation step: S_{t+dt} = S_t exp((mu - sigma^2/2) dt + sigma sqrt(dt) epsilon);
  use r - q in place of mu for risk-neutral pricing.
- Itô's lemma: for G(S, t), dG = (G_S mu S + G_t + 1/2 G_SS sigma^2 S^2) dt + G_S sigma S dz.

## Black-Scholes-Merton (Hull ch. 15, 17)
- d1 = [ln(S0/K) + (r - q + sigma^2/2) T] / (sigma sqrt(T)), d2 = d1 - sigma sqrt(T).
- c = S0 e^{-qT} N(d1) - K e^{-rT} N(d2); p = K e^{-rT} N(-d2) - S0 e^{-qT} N(-d1).
- PDE (q = 0): f_t + r S f_S + 1/2 sigma^2 S^2 f_SS = r f.

## Greeks (Hull ch. 19), with dividend yield q
- Delta: call e^{-qT} N(d1); put e^{-qT} [N(d1) - 1].
- Gamma (call and put): N'(d1) e^{-qT} / (S0 sigma sqrt(T)).
- Vega (call and put): S0 sqrt(T) N'(d1) e^{-qT}.
- Theta, call: -S0 N'(d1) sigma e^{-qT} / (2 sqrt(T)) + q S0 N(d1) e^{-qT} - r K e^{-rT} N(d2).
- Rho, call: K T e^{-rT} N(d2); put: -K T e^{-rT} N(-d2).
- Finite-difference check: delta ~ [f(S+h) - f(S-h)] / (2h), gamma ~ [f(S+h) - 2 f(S) + f(S-h)] / h^2.
- Delta-neutral, gamma-neutral and vega-neutral hedges solve a small linear system in the
  positions of the traded options, then the stock position fixes delta last.
- Delta-hedging simulation (Hull's example): track cumulative cost of shares bought, plus
  interest; at expiry the writer receives K if S_T > K. Hedge performance = standard deviation of
  the hedging cost divided by the BSM price, which falls as rebalancing becomes more frequent.

## Implied volatility (Hull ch. 15, 20)
- Solve BSM(sigma) = market price. Newton: sigma_{n+1} = sigma_n - (BSM(sigma_n) - price) / vega(sigma_n).
- Brent (`scipy.optimize.brentq`) needs a bracket [lo, hi] with a sign change; check the price
  is inside the no-arbitrage bounds first.
- Equity options usually show a skew: implied volatility falls as the strike rises.

## Monte Carlo (Hull ch. 21)
- Estimate = e^{-rT} * mean(payoffs); standard error = e^{-rT} * std(payoffs) / sqrt(n).
- A European payoff depends only on S_T, so simulate S_T in one step.
- Antithetic variates: pair each epsilon with -epsilon and average the pair's payoffs.

## Implied risk-neutral density (Hull ch. 20)
- g(K) = e^{rT} d^2c/dK^2, approximated by e^{rT} [c(K - dK) - 2 c(K) + c(K + dK)] / dK^2.

## Volatility and correlation (Hull ch. 23)
- EWMA: sigma_n^2 = lambda sigma_{n-1}^2 + (1 - lambda) u_{n-1}^2 (RiskMetrics lambda = 0.94).
- GARCH(1,1): sigma_n^2 = omega + alpha u_{n-1}^2 + beta sigma_{n-1}^2, with alpha + beta < 1.
  Long-run variance V_L = omega / (1 - alpha - beta).
- Forecast: E[sigma_{n+t}^2] = V_L + (alpha + beta)^t (sigma_n^2 - V_L).
- Volatility for an option lasting T days: with a = ln(1 / (alpha + beta)),
  sigma(T)^2 = 252 [V_L + (1 - e^{-aT}) / (aT) (V(0) - V_L)], with daily variances.

## VaR and ES (Hull ch. 22)
- Historical simulation: apply each past day's percentage changes to today's values, sort the
  losses, read the X-percentile. Course convention (as in the capstone tests and the final):
  with n scenarios and m = n(1 - X), VaR is the m-th worst loss and ES is the mean of the m worst
  losses (VaR included).
- Normal model (loss mean mu, sd sigma, confidence X, Y = N^{-1}(X)):
  VaR = mu + sigma Y; ES = mu + sigma e^{-Y^2/2} / (sqrt(2 pi) (1 - X)).
- Square-root-of-time scaling for T-day VaR applies only under its usual assumptions
  (independent, identically distributed, normal changes).
