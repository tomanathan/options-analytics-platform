# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-11-30 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-11-30 | 1,231 | 3,909 | 3,822 | 48,414 |
| AMD | 2020-01-06 | 2026-11-30 | 1,228 | 3,903 | 3,817 | 48,430 |
| AMZN | 2020-01-06 | 2026-11-30 | 1,227 | 3,898 | 3,812 | 48,122 |
| DIA | 2020-01-06 | 2026-11-30 | 1,229 | 3,917 | 3,812 | 47,817 |
| GOOGL | 2020-01-06 | 2026-11-30 | 1,222 | 3,884 | 3,798 | 47,984 |
| META | 2022-07-01 | 2026-11-30 | 862 | 2,802 | 2,716 | 34,204 |
| MSFT | 2020-01-06 | 2026-11-30 | 1,217 | 3,863 | 3,778 | 47,687 |
| NVDA | 2020-01-06 | 2026-11-30 | 1,226 | 3,886 | 3,802 | 47,569 |
| SPY | 2020-01-06 | 2026-11-30 | 1,219 | 3,913 | 3,828 | 47,542 |
| TSLA | 2021-01-04 | 2026-11-30 | 1,077 | 3,441 | 3,354 | 42,419 |
| XLF | 2020-01-06 | 2026-11-30 | 1,219 | 3,886 | 3,798 | 48,073 |

In total: 1,894,383 quotes on 542,268 contracts, in 41,302 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,102 | 97.1% | enters the calibration sample |
| `unsettled` | 965 | 2.3% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1276 | 0.1306 | +0.0030 |
| Log loss (nats) | 0.3949 | 0.4007 | +0.0058 |
| Expected calibration error | 0.0293 | 0.0220 | -0.0074 |

Brier change +0.0030 (95% cluster-bootstrap interval -0.0000 to +0.0057, resampling expiration dates; negative means calibration helped) over 460,728 predictions, 36,187 snapshots and 901 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 145,636 | 0.1023 | 0.1051 | 0.0169 | 0.0241 |
| 21-35d | 146,105 | 0.1283 | 0.1318 | 0.0274 | 0.0256 |
| 36-50d | 88,457 | 0.1497 | 0.1523 | 0.0375 | 0.0217 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,428 | 0.1180 | 0.1188 | 0.0430 | 0.0137 |
| AMD | 43,004 | 0.1835 | 0.1889 | 0.0309 | 0.0480 |
| AMZN | 42,760 | 0.1342 | 0.1393 | 0.0275 | 0.0284 |
| DIA | 42,422 | 0.0634 | 0.0642 | 0.0238 | 0.0169 |
| GOOGL | 42,704 | 0.1361 | 0.1368 | 0.0415 | 0.0206 |
| META | 34,204 | 0.1557 | 0.1590 | 0.0342 | 0.0222 |
| MSFT | 42,579 | 0.1188 | 0.1229 | 0.0180 | 0.0304 |
| NVDA | 42,165 | 0.1627 | 0.1633 | 0.0639 | 0.0218 |
| SPY | 42,257 | 0.0707 | 0.0720 | 0.0224 | 0.0119 |
| TSLA | 42,419 | 0.1809 | 0.1905 | 0.0089 | 0.0641 |
| XLF | 42,786 | 0.0853 | 0.0867 | 0.0224 | 0.0210 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 109,135 | 0.1310 | 0.1330 | 0.0085 | 0.0363 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 139,788 | 0.0364 | 0.0208 | 171,198 | 0.0316 | 0.0413 |
| 0.1-0.2 | 57,231 | 0.1468 | 0.1183 | 63,859 | 0.1481 | 0.1980 |
| 0.2-0.3 | 41,264 | 0.2471 | 0.2133 | 40,212 | 0.2568 | 0.2891 |
| 0.3-0.4 | 33,742 | 0.3502 | 0.3059 | 31,216 | 0.3607 | 0.4108 |
| 0.4-0.5 | 36,240 | 0.4516 | 0.4105 | 25,478 | 0.4465 | 0.4773 |
| 0.5-0.6 | 28,251 | 0.5529 | 0.5082 | 29,195 | 0.5470 | 0.5752 |
| 0.6-0.7 | 33,912 | 0.6504 | 0.6029 | 33,208 | 0.6544 | 0.6667 |
| 0.7-0.8 | 31,582 | 0.7481 | 0.6975 | 21,423 | 0.7503 | 0.7567 |
| 0.8-0.9 | 25,407 | 0.8481 | 0.8208 | 16,895 | 0.8509 | 0.8657 |
| 0.9-1.0 | 33,311 | 0.9619 | 0.9569 | 28,044 | 0.9673 | 0.9681 |

## Top 10 to enter (2026-11-30)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | GOOGL | 2026-11-30 | 2027-01-15 | 46 | 295/270 | 8.05 | 8.53 | 73.2% | 10.04% | 113.6% | 18.5% | 0.15 | 22.6% |
| 2 | GOOGL | 2026-11-30 | 2027-01-15 | 46 | 295/275 | 6.90 | 7.38 | 70.5% | 11.74% | 141.3% | 19.3% | 0.17 | 17.4% |
| 3 | TSLA | 2026-11-30 | 2027-01-15 | 46 | 410/380 | 10.45 | 10.90 | 68.8% | 9.22% | 101.4% | 15.4% | 0.13 | 13.5% |
| 4 | TSLA | 2026-11-30 | 2027-01-15 | 46 | 400/370 | 8.84 | 9.09 | 73.5% | 7.98% | 83.9% | 17.3% | 0.13 | 12.5% |
| 5 | META | 2026-11-30 | 2027-01-15 | 46 | 620/570 | 15.20 | 16.10 | 73.5% | 7.88% | 82.6% | 15.7% | 0.12 | 12.5% |
| 6 | TSLA | 2026-11-30 | 2027-01-15 | 46 | 410/370 | 13.05 | 13.32 | 69.0% | 8.19% | 86.8% | 15.5% | 0.13 | 5.6% |
| 7 | TSLA | 2026-11-30 | 2027-01-15 | 46 | 395/370 | 6.95 | 7.20 | 74.1% | 7.40% | 76.1% | 17.2% | 0.12 | 5.0% |
| 8 | META | 2026-11-30 | 2027-01-15 | 46 | 615/570 | 13.15 | 14.25 | 74.1% | 8.65% | 93.2% | 17.7% | 0.14 | 5.0% |
| 9 | TSLA | 2026-11-30 | 2027-01-15 | 46 | 405/370 | 10.84 | 11.12 | 70.4% | 8.10% | 85.5% | 16.4% | 0.13 | 3.2% |
| 10 | GOOGL | 2026-11-30 | 2027-01-15 | 46 | 290/275 | 4.60 | 5.12 | 73.2% | 11.68% | 140.3% | 21.7% | 0.17 | 2.3% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-11-30)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2026-12-31 (31d) | long call `+1 C 380`, +377.9% | bull call spread `+1 C 360 / -1 C 370`, +96.4% | iron condor `-1 P 350 / +1 P 335 / -1 C 365 / +1 C 380`, +56.5% | iron condor `-1 P 340 / +1 P 325 / -1 C 355 / +1 C 370`, +74.7% | bear put spread `+1 P 350 / -1 P 320`, +187.2% | long strangle `+1 P 310 / +1 C 380`, +272.5% |
| AMD | 2026-12-31 (31d) | long call `+1 C 505`, +371.0% | bull call spread `+1 C 435 / -1 C 470`, +109.1% | iron condor `-1 P 400 / +1 P 365 / -1 C 470 / +1 C 505`, +51.9% | iron condor `-1 P 375 / +1 P 340 / -1 C 435 / +1 C 470`, +77.6% | long put `+1 P 400`, +175.9% | long call `+1 C 535`, +440.1% |
| AMZN | 2026-12-31 (31d) | long call `+1 C 285`, +320.8% | bull call spread `+1 C 260 / -1 C 280`, +107.4% | iron condor `-1 P 255 / +1 P 240 / -1 C 270 / +1 C 285`, +67.6% | iron condor `-1 P 240 / +1 P 225 / -1 C 260 / +1 C 275`, +79.6% | bear put spread `+1 P 250 / -1 P 225`, +190.9% | long strangle `+1 P 235 / +1 C 285`, +247.6% |
| DIA | 2026-12-31 (31d) | long call `+1 C 528`, +368.6% | bull call spread `+1 C 502 / -1 C 528`, +66.5% | iron condor `-1 P 507 / +1 P 477 / -1 C 518 / +1 C 548`, +31.2% | iron condor `-1 P 492 / +1 P 477 / -1 C 513 / +1 C 528`, +47.3% | bear put spread `+1 P 502 / -1 P 467`, +163.6% | long call `+1 C 528`, +361.2% |
| GOOGL | 2026-12-31 (31d) | long call `+1 C 325`, +356.5% | bull call spread `+1 C 300 / -1 C 315`, +113.6% | iron condor `-1 P 295 / +1 P 275 / -1 C 305 / +1 C 325`, +61.7% | iron condor `-1 P 275 / +1 P 260 / -1 C 300 / +1 C 315`, +74.4% | long put `+1 P 295`, +164.5% | long strangle `+1 P 260 / +1 C 330`, +275.9% |
| META | 2026-12-31 (31d) | long call `+1 C 695`, +320.3% | bull call spread `+1 C 640 / -1 C 695`, +102.2% | iron condor `-1 P 625 / +1 P 570 / -1 C 660 / +1 C 715`, +62.2% | iron condor `-1 P 570 / +1 P 540 / -1 C 640 / +1 C 670`, +80.0% | bear put spread `+1 P 610 / -1 P 555`, +191.3% | long strangle `+1 P 540 / +1 C 715`, +256.9% |
| MSFT | 2026-12-31 (31d) | long call `+1 C 525`, +356.4% | bull call spread `+1 C 495 / -1 C 515`, +111.8% | iron condor `-1 P 485 / +1 P 450 / -1 C 500 / +1 C 535`, +58.2% | iron condor `-1 P 475 / +1 P 450 / -1 C 490 / +1 C 515`, +86.1% | bear put spread `+1 P 460 / -1 P 425`, +187.4% | long strangle `+1 P 415 / +1 C 535`, +262.8% |
| NVDA | 2026-12-31 (31d) | long call `+1 C 170`, +343.1% | bull call spread `+1 C 155 / -1 C 165`, +115.7% | iron condor `-1 P 150 / +1 P 135 / -1 C 160 / +1 C 175`, +73.3% | iron condor `-1 P 135 / +1 P 125 / -1 C 155 / +1 C 165`, +81.6% | bear put spread `+1 P 140 / -1 P 125`, +199.2% | long strangle `+1 P 130 / +1 C 175`, +266.3% |
| SPY | 2026-12-31 (31d) | long call `+1 C 762`, +469.1% | bull call spread `+1 C 740 / -1 C 762`, +109.5% | iron condor `-1 P 726 / +1 P 704 / -1 C 755 / +1 C 777`, +58.2% | iron condor `-1 P 726 / +1 P 704 / -1 C 733 / +1 C 755`, +127.7% | bear put spread `+1 P 726 / -1 P 674`, +209.6% | long strangle `+1 P 623 / +1 C 762`, +310.8% |
| TSLA | 2026-12-31 (31d) | long call `+1 C 465`, +321.3% | bull call spread `+1 C 415 / -1 C 445`, +125.7% | iron condor `-1 P 405 / +1 P 380 / -1 C 440 / +1 C 465`, +74.0% | iron condor `-1 P 395 / +1 P 370 / -1 C 415 / +1 C 440`, +112.1% | bear put spread `+1 P 380 / -1 P 350`, +199.2% | long strangle `+1 P 360 / +1 C 465`, +250.4% |
| XLF | 2026-12-31 (31d) | long call `+1 C 61`, +789.8% | bull call spread `+1 C 55 / -1 C 59`, +53.3% | iron condor `-1 P 56.5 / +1 P 54.5 / -1 C 59 / +1 C 61`, +35.5% | iron condor `-1 P 55.5 / +1 P 53.5 / -1 C 57 / +1 C 59`, +36.5% | long put `+1 P 57`, +229.9% | long strangle `+1 P 51 / +1 C 61`, +698.2% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-11-30)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | NVDA | 2026-11-30 | 2026-12-11 | 11 | 150/149 | 0.67 | 0.20 | 60.3% | 53.0% | 80.24% | 30870343038.4% |
| 2 | NVDA | 2026-11-30 | 2026-12-11 | 11 | 150/148 | 1.00 | 0.45 | 62.2% | 57.4% | 27.01% | 279194.2% |
| 3 | TSLA | 2026-11-30 | 2026-12-14 | 14 | 400/395 | 2.22 | 0.05 | 69.0% | 62.1% | 27.66% | 58094.1% |
| 4 | NVDA | 2026-11-30 | 2026-12-11 | 11 | 150/146 | 1.75 | 1.25 | 69.9% | 64.1% | 18.66% | 29131.3% |
| 5 | TSLA | 2026-11-30 | 2026-12-14 | 14 | 405/395 | 4.28 | 1.30 | 69.0% | 62.1% | 22.20% | 18540.3% |
| 6 | AMD | 2026-11-30 | 2026-12-11 | 11 | 410/402.5 | 3.08 | 1.85 | 67.5% | 60.8% | 16.21% | 14528.8% |
| 7 | GOOGL | 2026-11-30 | 2026-12-14 | 14 | 290/285 | 2.15 | 0.05 | 67.0% | 60.4% | 20.91% | 14031.5% |
| 8 | AMD | 2026-11-30 | 2026-12-11 | 11 | 415/402.5 | 5.12 | 3.09 | 67.5% | 60.8% | 15.38% | 11426.8% |
| 9 | NVDA | 2026-11-30 | 2026-12-11 | 11 | 150/143 | 2.83 | 2.35 | 69.9% | 64.1% | 14.87% | 9845.3% |
| 10 | MSFT | 2026-11-30 | 2026-12-14 | 14 | 485/480 | 2.53 | 0.55 | 57.1% | 50.6% | 19.01% | 9234.6% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-11-30)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-08 | 585/550 | 0.33 | 0.30 | 0.06 | +0.26 | 80.8% | 99.7% | 98.7% | 99.1% | +0.6 pp | 0.19 |
| 2 | SPY | 2027-01-08 | 605/550 | 0.62 | 0.59 | 0.12 | +0.50 | 79.9% | 99.5% | 98.1% | 98.9% | +0.7 pp | 0.21 |
| 3 | SPY | 2026-12-31 | 623/586 | 0.49 | 0.47 | 0.10 | +0.39 | 79.5% | 99.5% | 97.9% | 98.7% | +0.9 pp | 0.23 |
| 4 | SPY | 2026-12-31 | 605/550 | 0.45 | 0.42 | 0.09 | +0.35 | 79.4% | 99.7% | 98.7% | 99.2% | +0.5 pp | 0.17 |
| 5 | SPY | 2026-12-31 | 623/550 | 0.73 | 0.71 | 0.15 | +0.58 | 79.1% | 99.5% | 98.0% | 99.0% | +0.5 pp | 0.20 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 76 breaches in 54,320, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,275 eligible spreads of the latest session the median annualised return is 1.6% under the risk-neutral CDF and 70.0% after calibration, against a cash rate of 3.6%.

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
