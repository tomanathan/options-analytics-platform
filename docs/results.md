# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-08 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-08 | 1,237 | 3,930 | 3,839 | 48,628 |
| AMD | 2020-01-06 | 2026-12-08 | 1,234 | 3,924 | 3,832 | 48,618 |
| AMZN | 2020-01-06 | 2026-12-08 | 1,233 | 3,919 | 3,826 | 48,304 |
| DIA | 2020-01-06 | 2026-12-08 | 1,235 | 3,938 | 3,827 | 48,005 |
| GOOGL | 2020-01-06 | 2026-12-08 | 1,228 | 3,905 | 3,813 | 48,177 |
| META | 2022-07-01 | 2026-12-08 | 868 | 2,823 | 2,731 | 34,387 |
| MSFT | 2020-01-06 | 2026-12-08 | 1,223 | 3,884 | 3,793 | 47,870 |
| NVDA | 2020-01-06 | 2026-12-08 | 1,232 | 3,907 | 3,816 | 47,751 |
| SPY | 2020-01-06 | 2026-12-08 | 1,225 | 3,937 | 3,842 | 47,719 |
| TSLA | 2021-01-04 | 2026-12-08 | 1,083 | 3,461 | 3,370 | 42,621 |
| XLF | 2020-01-06 | 2026-12-08 | 1,225 | 3,907 | 3,813 | 48,262 |

In total: 1,905,356 quotes on 545,036 contracts, in 41,535 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,267 | 96.9% | enters the calibration sample |
| `unsettled` | 1,033 | 2.5% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1277 | 0.1307 | +0.0030 |
| Log loss (nats) | 0.3951 | 0.4009 | +0.0059 |
| Expected calibration error | 0.0289 | 0.0224 | -0.0065 |

Brier change +0.0030 (95% cluster-bootstrap interval -0.0002 to +0.0065, resampling expiration dates; negative means calibration helped) over 462,809 predictions, 36,352 snapshots and 905 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 146,349 | 0.1023 | 0.1051 | 0.0170 | 0.0240 |
| 21-35d | 146,793 | 0.1283 | 0.1319 | 0.0268 | 0.0261 |
| 36-50d | 89,137 | 0.1499 | 0.1526 | 0.0359 | 0.0231 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,642 | 0.1177 | 0.1185 | 0.0428 | 0.0135 |
| AMD | 43,192 | 0.1836 | 0.1891 | 0.0300 | 0.0485 |
| AMZN | 42,942 | 0.1340 | 0.1390 | 0.0275 | 0.0284 |
| DIA | 42,610 | 0.0634 | 0.0642 | 0.0236 | 0.0172 |
| GOOGL | 42,897 | 0.1360 | 0.1368 | 0.0411 | 0.0205 |
| META | 34,387 | 0.1554 | 0.1587 | 0.0345 | 0.0217 |
| MSFT | 42,762 | 0.1196 | 0.1238 | 0.0162 | 0.0322 |
| NVDA | 42,347 | 0.1635 | 0.1644 | 0.0617 | 0.0229 |
| SPY | 42,434 | 0.0707 | 0.0721 | 0.0221 | 0.0122 |
| TSLA | 42,621 | 0.1807 | 0.1902 | 0.0097 | 0.0631 |
| XLF | 42,975 | 0.0851 | 0.0865 | 0.0224 | 0.0211 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 111,216 | 0.1312 | 0.1334 | 0.0071 | 0.0378 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,386 | 0.0364 | 0.0209 | 171,897 | 0.0316 | 0.0414 |
| 0.1-0.2 | 57,509 | 0.1468 | 0.1188 | 64,200 | 0.1482 | 0.1984 |
| 0.2-0.3 | 41,465 | 0.2471 | 0.2139 | 40,393 | 0.2569 | 0.2896 |
| 0.3-0.4 | 33,901 | 0.3502 | 0.3064 | 31,382 | 0.3607 | 0.4116 |
| 0.4-0.5 | 36,404 | 0.4516 | 0.4112 | 25,587 | 0.4465 | 0.4779 |
| 0.5-0.6 | 28,387 | 0.5529 | 0.5090 | 29,350 | 0.5470 | 0.5765 |
| 0.6-0.7 | 34,068 | 0.6504 | 0.6040 | 33,371 | 0.6543 | 0.6677 |
| 0.7-0.8 | 31,737 | 0.7481 | 0.6984 | 21,504 | 0.7503 | 0.7572 |
| 0.8-0.9 | 25,511 | 0.8481 | 0.8213 | 16,965 | 0.8509 | 0.8661 |
| 0.9-1.0 | 33,441 | 0.9619 | 0.9571 | 28,160 | 0.9673 | 0.9682 |

## Top 10 to enter (2026-12-08)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-08 | 2027-01-22 | 45 | 724/703 | 6.25 | 6.38 | 73.4% | 7.95% | 86.0% | 17.2% | 0.13 | 15.6% |
| 2 | SPY | 2026-12-08 | 2027-01-22 | 45 | 724/717 | 2.39 | 2.51 | 69.9% | 10.14% | 118.9% | 17.4% | 0.14 | 15.3% |
| 3 | SPY | 2026-12-08 | 2027-01-29 | 52 | 724/703 | 6.31 | 6.45 | 73.4% | 8.29% | 74.9% | 17.6% | 0.13 | 14.8% |
| 4 | SPY | 2026-12-08 | 2027-01-29 | 52 | 710/703 | 1.71 | 1.83 | 79.2% | 7.54% | 66.6% | 19.8% | 0.13 | 8.9% |
| 5 | SPY | 2026-12-08 | 2027-01-22 | 45 | 724/710 | 4.52 | 4.62 | 69.9% | 8.86% | 99.0% | 17.1% | 0.13 | 8.9% |
| 6 | SPY | 2026-12-08 | 2027-01-29 | 52 | 710/695 | 3.47 | 3.59 | 79.5% | 6.24% | 53.0% | 18.2% | 0.11 | 8.4% |
| 7 | SPY | 2026-12-08 | 2027-01-22 | 45 | 710/695 | 3.38 | 3.46 | 79.6% | 5.80% | 58.0% | 17.9% | 0.11 | 8.2% |
| 8 | SPY | 2026-12-08 | 2027-01-29 | 52 | 724/717 | 2.35 | 2.50 | 69.9% | 10.10% | 96.4% | 17.3% | 0.14 | 7.6% |
| 9 | SPY | 2026-12-08 | 2027-01-22 | 45 | 717/710 | 2.01 | 2.12 | 74.0% | 7.68% | 82.2% | 16.7% | 0.12 | 7.1% |
| 10 | SPY | 2026-12-08 | 2027-01-22 | 45 | 724/695 | 7.99 | 8.09 | 74.0% | 7.17% | 75.4% | 17.4% | 0.13 | 7.0% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-08)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-08 (31d) | long call `+1 C 375`, +324.8% | bull put spread `-1 P 375 / +1 P 355`, +84.6% | iron condor `-1 P 350 / +1 P 335 / -1 C 365 / +1 C 380`, +45.4% | iron condor `-1 P 345 / +1 P 325 / -1 C 355 / +1 C 375`, +65.2% | bear put spread `+1 P 355 / -1 P 320`, +184.8% | long strangle `+1 P 335 / +1 C 380`, +225.1% |
| AMD | 2027-01-08 (31d) | long call `+1 C 505`, +363.5% | bull call spread `+1 C 430 / -1 C 470`, +112.2% | iron condor `-1 P 400 / +1 P 365 / -1 C 470 / +1 C 505`, +68.4% | iron condor `-1 P 355 / +1 P 315 / -1 C 420 / +1 C 460`, +85.0% | long put `+1 P 385`, +191.2% | long strangle `+1 P 365 / +1 C 480`, +230.7% |
| AMZN | 2027-01-08 (31d) | long call `+1 C 280`, +366.8% | bull call spread `+1 C 260 / -1 C 280`, +111.2% | iron condor `-1 P 255 / +1 P 235 / -1 C 270 / +1 C 290`, +51.4% | iron condor `-1 P 245 / +1 P 235 / -1 C 260 / +1 C 270`, +98.1% | bear put spread `+1 P 245 / -1 P 220`, +197.4% | long strangle `+1 P 225 / +1 C 290`, +279.0% |
| DIA | 2027-01-08 (31d) | long call `+1 C 528`, +276.0% | bull call spread `+1 C 502 / -1 C 528`, +69.8% | bull put spread `-1 P 513 / +1 P 492`, +24.0% | iron condor `-1 P 465 / +1 P 445 / -1 C 508 / +1 C 528`, +34.4% | bear put spread `+1 P 502 / -1 P 465`, +155.7% | long call `+1 C 528`, +285.3% |
| GOOGL | 2027-01-08 (31d) | long call `+1 C 305`, +324.2% | bull call spread `+1 C 290 / -1 C 305`, +116.0% | iron condor `-1 P 275 / +1 P 260 / -1 C 300 / +1 C 315`, +61.5% | iron condor `-1 P 265 / +1 P 250 / -1 C 285 / +1 C 300`, +99.2% | bear put spread `+1 P 275 / -1 P 250`, +201.1% | long strangle `+1 P 250 / +1 C 320`, +268.6% |
| META | 2027-01-08 (31d) | long call `+1 C 725`, +347.9% | bull call spread `+1 C 675 / -1 C 715`, +119.1% | iron condor `-1 P 655 / +1 P 610 / -1 C 700 / +1 C 745`, +75.2% | iron condor `-1 P 595 / +1 P 580 / -1 C 665 / +1 C 680`, +96.1% | bear put spread `+1 P 635 / -1 P 580`, +201.9% | long call `+1 C 760`, +414.5% |
| MSFT | 2027-01-08 (31d) | long call `+1 C 505`, +300.3% | bull put spread `-1 P 490 / +1 P 485`, +138.1% | iron condor `-1 P 475 / +1 P 440 / -1 C 490 / +1 C 525`, +69.4% | iron condor `-1 P 440 / +1 P 415 / -1 C 480 / +1 C 505`, +92.3% | bear put spread `+1 P 460 / -1 P 415`, +199.5% | long strangle `+1 P 415 / +1 C 525`, +243.6% |
| NVDA | 2027-01-08 (31d) | bull call spread `+1 C 150 / -1 C 160`, +342.3% | bull call spread `+1 C 135 / -1 C 145`, +120.3% | iron condor `-1 P 125 / +1 P 115 / -1 C 140 / +1 C 150`, +79.4% | iron condor `-1 P 115 / +1 P 105 / -1 C 130 / +1 C 140`, +126.3% | bear put spread `+1 P 120 / -1 P 110`, +207.2% | long call `+1 C 160`, +382.4% |
| SPY | 2027-01-08 (31d) | long call `+1 C 753`, +498.4% | bull call spread `+1 C 739 / -1 C 746`, +136.7% | iron condor `-1 P 724 / +1 P 710 / -1 C 739 / +1 C 753`, +91.0% | iron condor `-1 P 710 / +1 P 703 / -1 C 732 / +1 C 739`, +152.8% | bear put spread `+1 P 717 / -1 P 680`, +221.7% | long call `+1 C 753`, +457.0% |
| TSLA | 2027-01-08 (31d) | long call `+1 C 400`, +342.2% | bull call spread `+1 C 375 / -1 C 400`, +128.0% | iron condor `-1 P 355 / +1 P 335 / -1 C 400 / +1 C 420`, +76.8% | iron condor `-1 P 330 / +1 P 320 / -1 C 365 / +1 C 375`, +132.6% | bear put spread `+1 P 345 / -1 P 310`, +208.9% | long strangle `+1 P 310 / +1 C 410`, +249.7% |
| XLF | 2027-01-08 (31d) | long call `+1 C 57.5`, +228.0% | bull put spread `-1 P 58 / +1 P 55`, +48.1% | iron condor `-1 P 55 / +1 P 52 / -1 C 57 / +1 C 60`, +24.4% | iron condor `-1 P 55 / +1 P 52 / -1 C 57 / +1 C 60`, +33.0% | long put `+1 P 56.5`, +122.0% | long call `+1 C 57.5`, +116.3% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-08)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | AMZN | 2026-12-08 | 2026-12-21 | 13 | 255/250 | 1.88 | 0.15 | 74.0% | 68.9% | 22.94% | 32879.1% |
| 2 | AMD | 2026-12-08 | 2026-12-21 | 13 | 405/400 | 2.33 | 0.05 | 62.0% | 57.2% | 20.30% | 17851.7% |
| 3 | AMD | 2026-12-08 | 2026-12-21 | 13 | 415/410 | 2.38 | 1.10 | 62.0% | 57.2% | 18.52% | 11699.9% |
| 4 | AMZN | 2026-12-08 | 2026-12-21 | 13 | 255/245 | 3.15 | 1.45 | 79.5% | 73.7% | 15.28% | 5321.9% |
| 5 | AMD | 2026-12-08 | 2026-12-21 | 13 | 415/400 | 6.70 | 4.85 | 62.0% | 57.2% | 13.60% | 3491.3% |
| 6 | META | 2026-12-08 | 2026-12-21 | 13 | 647.5/635 | 4.67 | 1.05 | 67.8% | 60.8% | 13.31% | 3235.4% |
| 7 | TSLA | 2026-12-08 | 2026-12-23 | 15 | 345/335 | 2.62 | 1.05 | 83.8% | 79.3% | 15.00% | 2900.4% |
| 8 | NVDA | 2026-12-08 | 2026-12-21 | 13 | 129/127 | 0.92 | 0.70 | 60.2% | 53.6% | 12.45% | 2597.0% |
| 9 | MSFT | 2026-12-08 | 2026-12-21 | 13 | 472.5/467.5 | 2.23 | 0.60 | 60.2% | 55.1% | 11.82% | 2200.4% |
| 10 | AMD | 2026-12-08 | 2026-12-21 | 13 | 410/400 | 4.32 | 2.39 | 62.0% | 57.2% | 11.34% | 1938.7% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-08)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-08 | 580/545 | 0.30 | 0.28 | 0.05 | +0.24 | 82.8% | 99.9% | 98.9% | 99.2% | +0.7 pp | 0.18 |
| 2 | SPY | 2027-01-08 | 600/545 | 0.55 | 0.53 | 0.11 | +0.44 | 80.5% | 99.7% | 98.5% | 99.0% | +0.7 pp | 0.20 |
| 3 | SPY | 2027-01-08 | 615/545 | 0.81 | 0.79 | 0.17 | +0.64 | 79.3% | 99.5% | 97.9% | 98.8% | +0.6 pp | 0.22 |
| 4 | SPY | 2027-01-22 | 580/545 | 0.45 | 0.42 | 0.09 | +0.35 | 78.8% | 99.6% | 98.3% | 98.7% | +0.9 pp | 0.20 |
| 5 | SPY | 2026-12-21 | 635/600 | 0.25 | 0.24 | 0.05 | +0.20 | 78.8% | 99.7% | 98.8% | 99.3% | +0.4 pp | 0.15 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 78 breaches in 54,529, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 897 eligible spreads of the latest session the median annualised return is 1.2% under the risk-neutral CDF and 73.8% after calibration, against a cash rate of 3.6%.

## Caveats

- **Correlated samples.** Each snapshot contributes up to 13 nested targets, on average 37.9 snapshots share an expiration, and the market moves together on an expiration date. The interval above resamples expiration dates for that reason.
- **Sparse chains and zero bids.** Only quotes with a positive bid and an ask at or above the bid are used; 6 snapshots with fewer than 4 usable puts are excluded and counted above.
- **Tail extrapolation.** Targets outside the strikes of a CDF are never predicted, and a spread whose long strike lies below the lowest knot is ineligible. Share of snapshots with a flagged tail: left tail uncovered 12.0%, right tail uncovered 15.1%.
- **Splits and unadjusted closes.** Closes are as traded. 214 snapshots whose window contains a daily move beyond 0.4 in log terms are excluded.
- **Ticker reuse.** 0 snapshots predate the current company behind a reused symbol.
- **Hindsight in the universe.** The watchlist is today's large caps, which biases the realised downside frequency low and makes the calibrated map optimistic. This is the most important caveat here.
- **Prices.** Mids are indicative end-of-day values, so credits are mid credits; the natural credit is shown and must be positive. Quote and close times can differ. American-style puts carry an early-exercise premium that slightly overstates P(S < K) deep in the money, and the risk-free rate is the constant 4.5%.
- **Coverage gaps.** The vendor history misses some sessions, which affects sampling, not labels. One pooled map serves every underlying and expiry; the segment tables show the differences.
- **Derived data only.** This report holds derived statistics and a few derived spread rows, never raw vendor quotes.
