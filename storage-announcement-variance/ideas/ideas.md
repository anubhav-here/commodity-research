# Storage announcement variance risk premium

## Question
Is EIA storage announcement variance priced differently from ordinary daily variance in Henry Hub options?

## Model
Compare short-dated options on the same futures contract with expiries before and after the EIA announcement.

Use the difference in total implied variance, adjusted for non-event variance. ATM normal implied variance is a proxy; use a strike-based estimate where the option chain supports it.

## Test
- Match the inferred event variance to realized futures variance in a fixed announcement window.
- Condition on inventory tightness, season, forecast uncertainty and storage surprise.
- Compare against non-announcement windows.
- Estimate event variance risk premium out of sample and test robustness to window choice and bid-ask costs.

## Data
EIA report timestamps and releases, pre-release storage expectations, intraday futures and short-dated options. Confirm that suitable expiries reference the same futures contract.

## Starting reference
[Prokopczuk, Simen & Wichmann (2021)](https://doi.org/10.5547/01956574.42.2.mpro): the natural gas announcement day puzzle.
