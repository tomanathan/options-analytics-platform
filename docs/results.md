# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-07 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-07 | 1,236 | 3,927 | 3,839 | 48,628 |
| AMD | 2020-01-06 | 2026-12-07 | 1,233 | 3,921 | 3,832 | 48,618 |
| AMZN | 2020-01-06 | 2026-12-07 | 1,232 | 3,916 | 3,826 | 48,304 |
| DIA | 2020-01-06 | 2026-12-07 | 1,234 | 3,935 | 3,827 | 48,005 |
| GOOGL | 2020-01-06 | 2026-12-07 | 1,227 | 3,902 | 3,813 | 48,177 |
| META | 2022-07-01 | 2026-12-07 | 867 | 2,820 | 2,731 | 34,387 |
| MSFT | 2020-01-06 | 2026-12-07 | 1,222 | 3,881 | 3,793 | 47,870 |
| NVDA | 2020-01-06 | 2026-12-07 | 1,231 | 3,904 | 3,816 | 47,751 |
| SPY | 2020-01-06 | 2026-12-07 | 1,224 | 3,933 | 3,841 | 47,706 |
| TSLA | 2021-01-04 | 2026-12-07 | 1,082 | 3,458 | 3,370 | 42,621 |
| XLF | 2020-01-06 | 2026-12-07 | 1,224 | 3,904 | 3,813 | 48,262 |

In total: 1,903,778 quotes on 544,451 contracts, in 41,501 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,266 | 97.0% | enters the calibration sample |
| `unsettled` | 1,000 | 2.4% | the expiration is after the last priced session, so there is no outcome yet |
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

Brier change +0.0030 (95% cluster-bootstrap interval +0.0006 to +0.0063, resampling expiration dates; negative means calibration helped) over 462,796 predictions, 36,351 snapshots and 904 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 146,336 | 0.1023 | 0.1051 | 0.0170 | 0.0240 |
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
| SPY | 42,421 | 0.0707 | 0.0721 | 0.0221 | 0.0122 |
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
| 2026 | 111,203 | 0.1312 | 0.1334 | 0.0071 | 0.0378 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,380 | 0.0364 | 0.0209 | 171,890 | 0.0316 | 0.0414 |
| 0.1-0.2 | 57,508 | 0.1468 | 0.1188 | 64,199 | 0.1482 | 0.1984 |
| 0.2-0.3 | 41,464 | 0.2471 | 0.2139 | 40,392 | 0.2569 | 0.2896 |
| 0.3-0.4 | 33,900 | 0.3502 | 0.3064 | 31,382 | 0.3607 | 0.4116 |
| 0.4-0.5 | 36,404 | 0.4516 | 0.4112 | 25,587 | 0.4465 | 0.4779 |
| 0.5-0.6 | 28,387 | 0.5529 | 0.5090 | 29,349 | 0.5470 | 0.5765 |
| 0.6-0.7 | 34,067 | 0.6504 | 0.6040 | 33,371 | 0.6543 | 0.6677 |
| 0.7-0.8 | 31,737 | 0.7481 | 0.6984 | 21,504 | 0.7503 | 0.7572 |
| 0.8-0.9 | 25,510 | 0.8481 | 0.8212 | 16,964 | 0.8509 | 0.8661 |
| 0.9-1.0 | 33,439 | 0.9619 | 0.9571 | 28,158 | 0.9673 | 0.9682 |

## Top 10 to enter (2026-12-07)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-07 | 2027-01-29 | 53 | 721/700 | 6.30 | 6.45 | 73.4% | 8.47% | 75.0% | 18.0% | 0.14 | 13.9% |
| 2 | SPY | 2026-12-07 | 2027-01-29 | 53 | 707/692 | 3.46 | 3.60 | 79.5% | 6.23% | 51.6% | 18.1% | 0.11 | 7.2% |
| 3 | SPY | 2026-12-07 | 2027-01-29 | 53 | 721/692 | 8.09 | 8.24 | 74.0% | 7.49% | 64.4% | 17.6% | 0.13 | 6.8% |
| 4 | SPY | 2026-12-07 | 2027-01-29 | 53 | 707/700 | 1.67 | 1.81 | 79.2% | 7.49% | 64.5% | 20.0% | 0.13 | 4.9% |
| 5 | SPY | 2026-12-07 | 2027-01-29 | 53 | 721/707 | 4.46 | 4.64 | 70.3% | 9.01% | 81.2% | 17.2% | 0.13 | 4.5% |
| 6 | SPY | 2026-12-07 | 2027-01-29 | 53 | 692/678 | 2.41 | 2.51 | 84.1% | 4.86% | 38.7% | 19.9% | 0.10 | 2.6% |
| 7 | SPY | 2026-12-07 | 2027-01-29 | 53 | 692/665 | 4.17 | 4.28 | 85.5% | 4.16% | 32.4% | 19.4% | 0.10 | 2.5% |
| 8 | SPY | 2026-12-07 | 2027-01-29 | 53 | 707/678 | 5.99 | 6.11 | 79.6% | 5.54% | 45.0% | 18.8% | 0.11 | -1.0% |
| 9 | SPY | 2026-12-07 | 2027-01-29 | 53 | 700/678 | 4.21 | 4.30 | 81.0% | 4.97% | 39.7% | 18.3% | 0.10 | -1.2% |
| 10 | SPY | 2026-12-07 | 2027-01-29 | 53 | 721/678 | 10.62 | 10.75 | 75.2% | 6.55% | 54.8% | 18.1% | 0.13 | -2.0% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-07)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-15 (39d) | long call `+1 C 375`, +420.3% | bull call spread `+1 C 360 / -1 C 370`, +118.3% | iron condor `-1 P 345 / +1 P 335 / -1 C 365 / +1 C 375`, +70.5% | iron condor `-1 P 340 / +1 P 330 / -1 C 350 / +1 C 360`, +138.3% | bear put spread `+1 P 345 / -1 P 320`, +212.5% | long strangle `+1 P 305 / +1 C 375`, +284.2% |
| AMD | 2027-01-15 (39d) | long call `+1 C 510`, +352.6% | bull call spread `+1 C 440 / -1 C 480`, +121.6% | iron condor `-1 P 420 / +1 P 380 / -1 C 470 / +1 C 510`, +77.7% | iron condor `-1 P 350 / +1 P 320 / -1 C 430 / +1 C 460`, +120.2% | bear put spread `+1 P 380 / -1 P 350`, +207.6% | long strangle `+1 P 380 / +1 C 490`, +210.4% |
| AMZN | 2027-01-15 (39d) | bull call spread `+1 C 280 / -1 C 300`, +366.5% | bull call spread `+1 C 260 / -1 C 270`, +128.4% | iron condor `-1 P 255 / +1 P 240 / -1 C 270 / +1 C 285`, +83.3% | iron condor `-1 P 240 / +1 P 230 / -1 C 260 / +1 C 270`, +112.5% | bear put spread `+1 P 245 / -1 P 225`, +213.4% | bull call spread `+1 C 295 / -1 C 300`, +380.9% |
| DIA | 2027-01-15 (39d) | long call `+1 C 535`, +517.9% | bull put spread `-1 P 525 / +1 P 510`, +109.0% | iron condor `-1 P 500 / +1 P 485 / -1 C 520 / +1 C 535`, +48.8% | iron condor `-1 P 490 / +1 P 475 / -1 C 505 / +1 C 520`, +95.9% | bear put spread `+1 P 500 / -1 P 455`, +191.4% | long call `+1 C 535`, +651.2% |
| GOOGL | 2027-01-15 (39d) | bull call spread `+1 C 315 / -1 C 340`, +354.5% | bull put spread `-1 P 315 / +1 P 295`, +123.2% | iron condor `-1 P 285 / +1 P 260 / -1 C 300 / +1 C 325`, +68.1% | iron condor `-1 P 260 / +1 P 250 / -1 C 290 / +1 C 300`, +122.2% | bear put spread `+1 P 270 / -1 P 250`, +200.9% | long strangle `+1 P 250 / +1 C 330`, +274.5% |
| META | 2027-01-15 (39d) | long call `+1 C 730`, +363.5% | bull call spread `+1 C 665 / -1 C 690`, +122.7% | iron condor `-1 P 650 / +1 P 610 / -1 C 690 / +1 C 730`, +85.0% | iron condor `-1 P 585 / +1 P 570 / -1 C 655 / +1 C 670`, +133.4% | bear put spread `+1 P 610 / -1 P 555`, +213.6% | long strangle `+1 P 555 / +1 C 730`, +285.6% |
| MSFT | 2027-01-15 (39d) | bull call spread `+1 C 505 / -1 C 540`, +352.8% | bull call spread `+1 C 465 / -1 C 495`, +123.9% | iron condor `-1 P 455 / +1 P 415 / -1 C 475 / +1 C 515`, +71.0% | iron condor `-1 P 415 / +1 P 400 / -1 C 460 / +1 C 475`, +106.7% | bear put spread `+1 P 440 / -1 P 400`, +211.0% | long strangle `+1 P 390 / +1 C 515`, +276.0% |
| NVDA | 2027-01-15 (39d) | bull call spread `+1 C 150 / -1 C 155`, +338.7% | bull put spread `-1 P 140 / +1 P 130`, +129.9% | iron condor `-1 P 130 / +1 P 120 / -1 C 140 / +1 C 150`, +95.8% | bear call spread `-1 C 130 / +1 C 140`, +78.6% | bear call spread `-1 C 110 / +1 C 115`, +233.2% | long call `+1 C 155`, +245.8% |
| SPY | 2027-01-15 (39d) | long call `+1 C 765`, +541.4% | bull call spread `+1 C 735 / -1 C 745`, +131.5% | iron condor `-1 P 720 / +1 P 705 / -1 C 750 / +1 C 765`, +86.6% | iron condor `-1 P 705 / +1 P 700 / -1 C 730 / +1 C 735`, +170.2% | bear put spread `+1 P 705 / -1 P 680`, +221.0% | long strangle `+1 P 615 / +1 C 765`, +291.8% |
| TSLA | 2027-01-15 (39d) | bull call spread `+1 C 405 / -1 C 440`, +329.9% | bull call spread `+1 C 375 / -1 C 400`, +122.0% | iron condor `-1 P 365 / +1 P 340 / -1 C 400 / +1 C 425`, +83.3% | iron condor `-1 P 340 / +1 P 320 / -1 C 370 / +1 C 390`, +117.5% | bear put spread `+1 P 345 / -1 P 315`, +203.9% | long call `+1 C 435`, +368.3% |
| XLF | 2027-01-08 (32d) | long call `+1 C 57`, +127.0% | bull call spread `+1 C 55 / -1 C 58.5`, +71.6% | bull put spread `-1 P 58 / +1 P 53`, +7.8% | bear call spread `-1 C 54.5 / +1 C 58.5`, +51.0% | long put `+1 P 56.5`, +105.7% | long strangle `+1 P 54.5 / +1 C 58.5`, +102.3% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-07)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | TSLA | 2026-12-07 | 2026-12-21 | 14 | 360/355 | 2.73 | 0.30 | 69.9% | 64.4% | 55.48% | 9941786.3% |
| 2 | AMD | 2026-12-07 | 2026-12-31 | 24 | 425/420 | 3.12 | 0.75 | 58.6% | 51.5% | 55.94% | 85890.0% |
| 3 | AMD | 2026-12-07 | 2026-12-21 | 14 | 425/415 | 5.30 | 2.00 | 58.6% | 52.0% | 26.70% | 47673.4% |
| 4 | TSLA | 2026-12-07 | 2026-12-21 | 14 | 360/345 | 5.70 | 3.50 | 73.4% | 66.8% | 20.07% | 11678.0% |
| 5 | TSLA | 2026-12-07 | 2026-12-21 | 14 | 365/355 | 3.96 | 2.00 | 69.9% | 64.2% | 16.29% | 5009.0% |
| 6 | AMD | 2026-12-07 | 2026-12-31 | 24 | 425/415 | 5.32 | 3.35 | 60.2% | 53.7% | 27.91% | 4126.5% |
| 7 | TSLA | 2026-12-07 | 2026-12-21 | 14 | 360/340 | 6.53 | 4.00 | 74.0% | 67.5% | 14.22% | 3099.2% |
| 8 | XLF | 2026-12-07 | 2027-01-22 | 46 | 55/54 | 0.51 | 0.01 | 73.4% | 65.8% | 52.16% | 2695.1% |
| 9 | AMD | 2026-12-07 | 2026-12-21 | 14 | 425/410 | 6.51 | 2.91 | 58.6% | 52.0% | 13.41% | 2557.5% |
| 10 | SPY | 2026-12-07 | 2026-12-18 | 11 | 721/714 | 2.67 | 2.56 | 68.3% | 61.0% | 10.16% | 2377.5% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-07)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-31 | 613/575 | 0.45 | 0.43 | 0.09 | +0.36 | 80.1% | 99.6% | 98.2% | 98.8% | +0.8 pp | 0.22 |
| 2 | SPY | 2026-12-31 | 595/540 | 0.43 | 0.41 | 0.09 | +0.34 | 79.9% | 99.7% | 98.8% | 99.2% | +0.5 pp | 0.16 |
| 3 | SPY | 2027-01-15 | 575/540 | 0.42 | 0.40 | 0.08 | +0.34 | 79.8% | 99.7% | 98.4% | 98.8% | +0.9 pp | 0.21 |
| 4 | DIA | 2027-01-15 | 430/380 | 0.45 | 0.29 | 0.09 | +0.35 | 79.6% | 99.6% | 98.3% | 99.1% | +0.5 pp | 0.18 |
| 5 | DIA | 2027-01-22 | 430/380 | 0.54 | 0.35 | 0.11 | +0.43 | 79.5% | 99.5% | 98.0% | 98.9% | +0.6 pp | 0.21 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 78 breaches in 54,526, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,222 eligible spreads of the latest session the median annualised return is 1.6% under the risk-neutral CDF and 72.3% after calibration, against a cash rate of 3.6%.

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
