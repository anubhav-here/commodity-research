# Research ideas

Working questions. Novelty and feasibility remain to be established.

## 1. Implied correlation in CSOs
- Infer correlation from CSO prices and the implied volatilities of both futures legs.
- Study its variation across strikes, tenor, season and maturity gap.
- Compare implied and subsequently realized correlation.

## 2. Fundamental drivers of implied correlation
- Start with Henry Hub natural gas.
- Test storage deviations, weather shocks and curve shape as explanatory variables.
- Evaluate whether these variables improve out-of-sample forecasts of spread volatility and realized correlation.

## 3. VaR and expected shortfall
- Simulate joint futures and volatility changes under the physical measure (P).
- Reprice CSOs under the risk-neutral measure (Q) in each scenario.
- Compare historical simulation, Gaussian models and regime-dependent models.
- Backtest VaR and ES against realized P&L.

## 4. CVaR-optimal hedging
- Compare two-leg delta hedging, minimum-variance hedging and CVaR minimization.
- Use futures and vanilla options as hedge instruments.
- Include transaction costs and position limits.
- Compare out-of-sample tail losses, P&L variance and turnover.

## 5. CSO risk attribution
- Separate exposure to each leg's delta, gamma and vega, cross-gamma and implied correlation.
- Compare Greek-based P&L estimates with full repricing.
- Stress curve twists, volatility skew changes and correlation breakdowns.

## Starting point
- Bachelier pricing as a baseline.
- WTI and Henry Hub CSOs, subject to data availability.
- Rolling out-of-sample evaluation; no proprietary data.
