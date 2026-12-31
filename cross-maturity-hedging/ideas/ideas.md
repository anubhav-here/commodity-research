# Cross-maturity gamma and vega hedging

## Question
How effectively can liquid front-month options hedge deferred-month option risk?

## Model
Let $\Delta F_b = \beta \Delta F_f + \epsilon$, with beta estimated from absolute futures price changes.

At fixed implied volatility, the deferred option's gamma projected onto the front-month factor is $\Gamma_b\beta^2$. This does not hedge the residual $\epsilon$.

Extend the projection to multiple curve factors, volatility betas, vanna and volga.

## Test
- Estimate price and volatility betas by delivery month, maturity gap and regime.
- Compare raw Greek matching, beta-adjusted matching and multi-factor hedging.
- Hedge deferred-month options with liquid front-month options and futures.
- Measure residual P&L variance, expected shortfall and turnover, net of costs.
- Use rolling out-of-sample estimates.

## Data
Henry Hub futures and vanilla option histories. Confirm availability of deferred-month quotes and bid-ask spreads.

## Starting reference
[Johansen, Lange & Skovmand (2026)](https://arxiv.org/abs/2610.28071): multi-factor commodity option pricing and hedging.
