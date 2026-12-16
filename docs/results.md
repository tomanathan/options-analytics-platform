# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-15 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-15 | 1,242 | 3,948 | 3,849 | 48,757 |
| AMD | 2020-01-06 | 2026-12-15 | 1,239 | 3,943 | 3,843 | 48,749 |
| AMZN | 2020-01-06 | 2026-12-15 | 1,238 | 3,937 | 3,839 | 48,473 |
| DIA | 2020-01-06 | 2026-12-15 | 1,240 | 3,957 | 3,839 | 48,154 |
| GOOGL | 2020-01-06 | 2026-12-15 | 1,233 | 3,924 | 3,825 | 48,328 |
| META | 2022-07-01 | 2026-12-15 | 873 | 2,842 | 2,742 | 34,522 |
| MSFT | 2020-01-06 | 2026-12-15 | 1,228 | 3,903 | 3,804 | 48,004 |
| NVDA | 2020-01-06 | 2026-12-15 | 1,237 | 3,925 | 3,828 | 47,907 |
| SPY | 2020-01-06 | 2026-12-15 | 1,230 | 3,957 | 3,853 | 47,850 |
| TSLA | 2021-01-04 | 2026-12-15 | 1,088 | 3,480 | 3,381 | 42,760 |
| XLF | 2020-01-06 | 2026-12-15 | 1,230 | 3,926 | 3,824 | 48,395 |

In total: 1,915,286 quotes on 548,392 contracts, in 41,742 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,392 | 96.8% | enters the calibration sample |
| `unsettled` | 1,115 | 2.7% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1279 | 0.1310 | +0.0031 |
| Log loss (nats) | 0.3956 | 0.4017 | +0.0061 |
| Expected calibration error | 0.0281 | 0.0232 | -0.0049 |

Brier change +0.0031 (95% cluster-bootstrap interval +0.0002 to +0.0062, resampling expiration dates; negative means calibration helped) over 464,366 predictions, 36,477 snapshots and 909 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 146,830 | 0.1025 | 0.1053 | 0.0165 | 0.0245 |
| 21-35d | 147,507 | 0.1287 | 0.1324 | 0.0254 | 0.0273 |
| 36-50d | 89,499 | 0.1501 | 0.1529 | 0.0349 | 0.0239 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,771 | 0.1176 | 0.1184 | 0.0423 | 0.0136 |
| AMD | 43,323 | 0.1838 | 0.1894 | 0.0289 | 0.0492 |
| AMZN | 43,111 | 0.1338 | 0.1389 | 0.0273 | 0.0286 |
| DIA | 42,759 | 0.0636 | 0.0645 | 0.0230 | 0.0175 |
| GOOGL | 43,048 | 0.1360 | 0.1369 | 0.0403 | 0.0206 |
| META | 34,522 | 0.1555 | 0.1586 | 0.0355 | 0.0211 |
| MSFT | 42,896 | 0.1203 | 0.1246 | 0.0151 | 0.0337 |
| NVDA | 42,503 | 0.1643 | 0.1654 | 0.0595 | 0.0238 |
| SPY | 42,565 | 0.0709 | 0.0724 | 0.0215 | 0.0125 |
| TSLA | 42,760 | 0.1809 | 0.1905 | 0.0090 | 0.0642 |
| XLF | 43,108 | 0.0852 | 0.0867 | 0.0219 | 0.0215 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 112,773 | 0.1320 | 0.1345 | 0.0058 | 0.0407 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,827 | 0.0364 | 0.0211 | 172,419 | 0.0316 | 0.0417 |
| 0.1-0.2 | 57,727 | 0.1468 | 0.1200 | 64,456 | 0.1482 | 0.1999 |
| 0.2-0.3 | 41,616 | 0.2471 | 0.2156 | 40,527 | 0.2569 | 0.2909 |
| 0.3-0.4 | 34,019 | 0.3502 | 0.3077 | 31,502 | 0.3607 | 0.4131 |
| 0.4-0.5 | 36,520 | 0.4516 | 0.4125 | 25,665 | 0.4465 | 0.4787 |
| 0.5-0.6 | 28,482 | 0.5529 | 0.5099 | 29,458 | 0.5470 | 0.5775 |
| 0.6-0.7 | 34,197 | 0.6504 | 0.6050 | 33,509 | 0.6543 | 0.6687 |
| 0.7-0.8 | 31,844 | 0.7481 | 0.6991 | 21,550 | 0.7503 | 0.7576 |
| 0.8-0.9 | 25,583 | 0.8481 | 0.8217 | 17,029 | 0.8509 | 0.8665 |
| 0.9-1.0 | 33,551 | 0.9619 | 0.9572 | 28,251 | 0.9673 | 0.9683 |

## Top 10 to enter (2026-12-15)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-15 | 2027-01-29 | 45 | 682/668 | 4.17 | 4.32 | 73.9% | 8.25% | 90.2% | 17.5% | 0.13 | 16.1% |
| 2 | SPY | 2026-12-15 | 2027-01-29 | 45 | 682/675 | 2.16 | 2.31 | 73.2% | 9.02% | 101.4% | 17.4% | 0.13 | 11.8% |
| 3 | SPY | 2026-12-15 | 2027-02-19 | 66 | 670/660 | 2.51 | 2.62 | 78.6% | 7.21% | 47.0% | 18.4% | 0.12 | 10.0% |
| 4 | SPY | 2026-12-15 | 2027-02-19 | 66 | 680/670 | 2.97 | 3.10 | 73.9% | 8.07% | 53.6% | 16.5% | 0.12 | 9.4% |
| 5 | SPY | 2026-12-15 | 2027-01-29 | 45 | 675/645 | 6.74 | 6.86 | 79.3% | 5.85% | 58.6% | 18.3% | 0.11 | 7.4% |
| 6 | SPY | 2026-12-15 | 2027-02-19 | 66 | 680/660 | 5.60 | 5.72 | 73.9% | 7.62% | 50.1% | 17.4% | 0.12 | 5.0% |
| 7 | SPY | 2026-12-15 | 2027-01-29 | 45 | 668/645 | 4.73 | 4.85 | 80.9% | 5.40% | 53.2% | 18.6% | 0.11 | 4.9% |
| 8 | SPY | 2026-12-15 | 2027-02-19 | 66 | 675/660 | 3.99 | 4.12 | 75.2% | 7.08% | 46.0% | 17.0% | 0.12 | 3.8% |
| 9 | AAPL | 2026-12-15 | 2027-02-19 | 66 | 315/300 | 3.55 | 3.82 | 79.1% | 6.45% | 41.3% | 17.0% | 0.11 | 3.3% |
| 10 | AAPL | 2026-12-15 | 2027-02-19 | 66 | 315/295 | 4.60 | 4.85 | 79.1% | 6.28% | 40.0% | 17.6% | 0.11 | 3.0% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-15)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-15 (31d) | long call `+1 C 355`, +396.2% | bull call spread `+1 C 335 / -1 C 345`, +120.5% | iron condor `-1 P 325 / +1 P 315 / -1 C 345 / +1 C 355`, +77.7% | iron condor `-1 P 310 / +1 P 300 / -1 C 330 / +1 C 340`, +131.0% | bear put spread `+1 P 320 / -1 P 300`, +218.0% | long strangle `+1 P 280 / +1 C 355`, +297.6% |
| AMD | 2027-01-15 (31d) | long call `+1 C 500`, +386.4% | bull call spread `+1 C 420 / -1 C 460`, +110.2% | iron condor `-1 P 410 / +1 P 370 / -1 C 460 / +1 C 500`, +80.4% | iron condor `-1 P 350 / +1 P 330 / -1 C 420 / +1 C 440`, +111.2% | bear put spread `+1 P 380 / -1 P 340`, +205.3% | long strangle `+1 P 360 / +1 C 470`, +234.2% |
| AMZN | 2027-01-15 (31d) | bull call spread `+1 C 275 / -1 C 290`, +362.3% | bull call spread `+1 C 255 / -1 C 265`, +121.7% | iron condor `-1 P 250 / +1 P 240 / -1 C 265 / +1 C 275`, +86.3% | iron condor `-1 P 235 / +1 P 230 / -1 C 255 / +1 C 260`, +121.1% | bear put spread `+1 P 230 / -1 P 220`, +223.4% | long call `+1 C 280`, +393.0% |
| DIA | 2027-01-15 (31d) | long call `+1 C 505`, +424.3% | bull call spread `+1 C 480 / -1 C 495`, +91.3% | iron condor `-1 P 475 / +1 P 460 / -1 C 490 / +1 C 505`, +53.3% | iron condor `-1 P 465 / +1 P 450 / -1 C 480 / +1 C 495`, +86.8% | bear put spread `+1 P 465 / -1 P 440`, +192.1% | long strangle `+1 P 420 / +1 C 505`, +280.7% |
| GOOGL | 2027-01-15 (31d) | bull call spread `+1 C 285 / -1 C 310`, +353.7% | bull call spread `+1 C 270 / -1 C 280`, +126.5% | iron condor `-1 P 260 / +1 P 245 / -1 C 275 / +1 C 290`, +80.9% | iron condor `-1 P 240 / +1 P 235 / -1 C 265 / +1 C 270`, +125.5% | bear put spread `+1 P 250 / -1 P 240`, +215.0% | bull call spread `+1 C 300 / -1 C 315`, +427.2% |
| META | 2027-01-15 (31d) | bull call spread `+1 C 725 / -1 C 775`, +374.5% | bull put spread `-1 P 685 / +1 P 675`, +137.9% | iron condor `-1 P 645 / +1 P 620 / -1 C 685 / +1 C 710`, +94.8% | iron condor `-1 P 605 / +1 P 590 / -1 C 660 / +1 C 675`, +164.6% | bear put spread `+1 P 605 / -1 P 590`, +226.7% | long strangle `+1 P 560 / +1 C 755`, +293.7% |
| MSFT | 2027-01-15 (31d) | long call `+1 C 465`, +346.0% | bull call spread `+1 C 430 / -1 C 455`, +109.1% | iron condor `-1 P 420 / +1 P 395 / -1 C 440 / +1 C 465`, +83.1% | iron condor `-1 P 395 / +1 P 380 / -1 C 425 / +1 C 440`, +115.0% | bear put spread `+1 P 410 / -1 P 380`, +209.0% | long call `+1 C 475`, +386.8% |
| NVDA | 2027-01-15 (31d) | bull call spread `+1 C 145 / -1 C 150`, +380.4% | bull call spread `+1 C 125 / -1 C 130`, +143.1% | iron condor `-1 P 115 / +1 P 105 / -1 C 125 / +1 C 135`, +90.7% | iron condor `-1 P 105 / +1 P 95 / -1 C 120 / +1 C 130`, +130.4% | bear put spread `+1 P 115 / -1 P 105`, +215.4% | bull call spread `+1 C 145 / -1 C 150`, +432.5% |
| SPY | 2027-01-15 (31d) | long call `+1 C 730`, +492.5% | bull call spread `+1 C 702 / -1 C 716`, +133.6% | iron condor `-1 P 682 / +1 P 668 / -1 C 716 / +1 C 730`, +84.8% | iron condor `-1 P 675 / +1 P 668 / -1 C 695 / +1 C 702`, +159.4% | bear put spread `+1 P 675 / -1 P 635`, +220.6% | long call `+1 C 730`, +526.0% |
| TSLA | 2027-01-15 (31d) | bull call spread `+1 C 405 / -1 C 430`, +366.7% | bull call spread `+1 C 375 / -1 C 390`, +129.2% | iron condor `-1 P 365 / +1 P 345 / -1 C 390 / +1 C 410`, +83.3% | iron condor `-1 P 330 / +1 P 320 / -1 C 370 / +1 C 380`, +137.2% | bear put spread `+1 P 345 / -1 P 310`, +212.9% | bull call spread `+1 C 430 / -1 C 460`, +429.9% |
| XLF | 2027-01-15 (31d) | long call `+1 C 56`, +384.7% | bull call spread `+1 C 53 / -1 C 56`, +86.0% | iron condor `-1 P 52 / +1 P 50 / -1 C 54 / +1 C 56`, +41.9% | bear call spread `-1 C 52 / +1 C 55`, +50.2% | long put `+1 P 52`, +183.2% | long strangle `+1 P 45 / +1 C 56`, +365.0% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-15)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | NVDA | 2026-12-15 | 2026-12-28 | 13 | 119/118 | 0.80 | 0.05 | 54.3% | 47.7% | 149.78% | 14534710837292.4% |
| 2 | NVDA | 2026-12-15 | 2026-12-28 | 13 | 119/116 | 1.60 | 0.85 | 66.9% | 59.9% | 29.70% | 148029.9% |
| 3 | AMD | 2026-12-15 | 2026-12-30 | 15 | 415/410 | 2.90 | 0.20 | 54.3% | 45.9% | 29.39% | 52716.5% |
| 4 | NVDA | 2026-12-15 | 2026-12-28 | 13 | 119/117 | 1.08 | 0.30 | 60.0% | 52.5% | 23.20% | 34938.8% |
| 5 | GOOGL | 2026-12-15 | 2026-12-28 | 13 | 252.5/247.5 | 1.71 | 0.32 | 79.1% | 73.5% | 22.54% | 29988.0% |
| 6 | AMD | 2026-12-15 | 2026-12-30 | 15 | 415/405 | 5.65 | 1.85 | 54.3% | 45.9% | 25.02% | 22814.0% |
| 7 | NVDA | 2026-12-15 | 2026-12-28 | 13 | 110/107 | 0.80 | 0.30 | 85.4% | 81.6% | 17.15% | 8411.8% |
| 8 | AMD | 2026-12-15 | 2026-12-30 | 15 | 415/400 | 8.00 | 4.16 | 54.3% | 46.6% | 19.88% | 8149.1% |
| 9 | TSLA | 2026-12-15 | 2026-12-28 | 13 | 365/360 | 2.47 | 0.69 | 60.0% | 52.4% | 16.23% | 6714.3% |
| 10 | NVDA | 2026-12-15 | 2026-12-28 | 13 | 119/114 | 2.17 | 1.60 | 66.9% | 59.9% | 15.84% | 6105.9% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-15)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-15 | 550/515 | 0.35 | 0.34 | 0.07 | +0.29 | 80.5% | 99.7% | 98.6% | 99.0% | +0.7 pp | 0.20 |
| 2 | SPY | 2027-01-15 | 570/515 | 0.68 | 0.66 | 0.14 | +0.54 | 79.4% | 99.5% | 98.0% | 98.8% | +0.8 pp | 0.22 |
| 3 | DIA | 2026-12-31 | 420/380 | 0.29 | 0.17 | 0.06 | +0.23 | 78.4% | 99.7% | 98.8% | 99.3% | +0.4 pp | 0.15 |
| 4 | SPY | 2027-01-15 | 570/550 | 0.32 | 0.30 | 0.07 | +0.25 | 78.3% | 99.5% | 98.0% | 98.4% | +1.1 pp | 0.23 |
| 5 | SPY | 2027-01-29 | 550/515 | 0.56 | 0.53 | 0.13 | +0.43 | 76.8% | 99.3% | 97.8% | 98.4% | +0.9 pp | 0.22 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 54,683, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,311 eligible spreads of the latest session the median annualised return is 1.8% under the risk-neutral CDF and 60.8% after calibration, against a cash rate of 3.6%.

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
