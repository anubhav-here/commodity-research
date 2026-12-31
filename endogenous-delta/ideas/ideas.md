# Endogenous delta from futures-volatility dependence

## Question
Can a conditional futures-volatility hedge reduce the residual risk of a conventional Black-76 delta hedge?

## Model
For an option marked with implied volatility $\sigma$:

$$
\Delta_{\mathrm{eff}} = \Delta_{\mathrm{Black}} +
\nu\frac{\operatorname{Cov}(\Delta\sigma,\Delta F)}{\operatorname{Var}(\Delta F)}
$$

Use consistent volatility units. This is a first-order approximation to the minimum-variance hedge, not a new pricing Greek.

## Test
- Estimate the conditional volatility-price relationship at fixed strike across maturities, moneyness and market regimes.
- Compare Black-76 delta, smile-aware delta and the covariance-adjusted hedge.
- Use full repricing and empirical P&L regression to account for nonlinear moves.
- Measure hedging error, expected shortfall and turnover after transaction costs.
- Estimate hedge ratios using only information available before each rebalance.

## Data
Henry Hub vanilla options and matched futures. Use reliable settlement or synchronized intraday quotes.

## Starting reference
[Minimal variance hedging of natural gas derivatives in exponential Lévy models](https://www.sciencedirect.com/science/article/pii/S0140988312003295) — compare against prior minimum-variance methods.
