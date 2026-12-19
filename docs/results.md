# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-18 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-18 | 1,245 | 3,960 | 3,878 | 49,132 |
| AMD | 2020-01-06 | 2026-12-18 | 1,242 | 3,955 | 3,870 | 49,093 |
| AMZN | 2020-01-06 | 2026-12-18 | 1,241 | 3,949 | 3,867 | 48,837 |
| DIA | 2020-01-06 | 2026-12-18 | 1,243 | 3,969 | 3,864 | 48,479 |
| GOOGL | 2020-01-06 | 2026-12-18 | 1,236 | 3,936 | 3,853 | 48,692 |
| META | 2022-07-01 | 2026-12-18 | 876 | 2,854 | 2,771 | 34,889 |
| MSFT | 2020-01-06 | 2026-12-18 | 1,231 | 3,915 | 3,831 | 48,347 |
| NVDA | 2020-01-06 | 2026-12-18 | 1,240 | 3,937 | 3,856 | 48,271 |
| SPY | 2020-01-06 | 2026-12-18 | 1,233 | 3,969 | 3,877 | 48,162 |
| TSLA | 2021-01-04 | 2026-12-18 | 1,091 | 3,492 | 3,410 | 43,131 |
| XLF | 2020-01-06 | 2026-12-18 | 1,233 | 3,938 | 3,851 | 48,742 |

In total: 1,921,757 quotes on 549,765 contracts, in 41,874 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,693 | 97.2% | enters the calibration sample |
| `unsettled` | 946 | 2.3% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1282 | 0.1314 | +0.0032 |
| Log loss (nats) | 0.3963 | 0.4026 | +0.0064 |
| Expected calibration error | 0.0271 | 0.0241 | -0.0030 |

Brier change +0.0032 (95% cluster-bootstrap interval +0.0003 to +0.0070, resampling expiration dates; negative means calibration helped) over 468,242 predictions, 36,778 snapshots and 911 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 147,313 | 0.1026 | 0.1055 | 0.0161 | 0.0248 |
| 21-35d | 148,183 | 0.1286 | 0.1323 | 0.0255 | 0.0272 |
| 36-50d | 90,526 | 0.1503 | 0.1532 | 0.0339 | 0.0247 |
| >50d | 82,220 | 0.1487 | 0.1521 | 0.0434 | 0.0200 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 44,146 | 0.1174 | 0.1183 | 0.0412 | 0.0139 |
| AMD | 43,667 | 0.1836 | 0.1892 | 0.0290 | 0.0487 |
| AMZN | 43,475 | 0.1335 | 0.1385 | 0.0282 | 0.0278 |
| DIA | 43,084 | 0.0639 | 0.0648 | 0.0221 | 0.0187 |
| GOOGL | 43,412 | 0.1364 | 0.1375 | 0.0383 | 0.0211 |
| META | 34,889 | 0.1556 | 0.1584 | 0.0380 | 0.0204 |
| MSFT | 43,239 | 0.1216 | 0.1263 | 0.0143 | 0.0370 |
| NVDA | 42,867 | 0.1660 | 0.1676 | 0.0548 | 0.0260 |
| SPY | 42,877 | 0.0712 | 0.0727 | 0.0206 | 0.0134 |
| TSLA | 43,131 | 0.1805 | 0.1900 | 0.0091 | 0.0634 |
| XLF | 43,455 | 0.0852 | 0.0868 | 0.0212 | 0.0224 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 116,649 | 0.1329 | 0.1358 | 0.0055 | 0.0439 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 141,735 | 0.0364 | 0.0213 | 173,506 | 0.0317 | 0.0419 |
| 0.1-0.2 | 58,311 | 0.1468 | 0.1216 | 65,214 | 0.1482 | 0.2013 |
| 0.2-0.3 | 42,068 | 0.2471 | 0.2168 | 40,952 | 0.2569 | 0.2917 |
| 0.3-0.4 | 34,366 | 0.3502 | 0.3086 | 31,837 | 0.3608 | 0.4149 |
| 0.4-0.5 | 36,864 | 0.4515 | 0.4141 | 25,946 | 0.4466 | 0.4805 |
| 0.5-0.6 | 28,809 | 0.5529 | 0.5119 | 29,779 | 0.5470 | 0.5797 |
| 0.6-0.7 | 34,539 | 0.6504 | 0.6070 | 33,840 | 0.6543 | 0.6707 |
| 0.7-0.8 | 32,128 | 0.7481 | 0.7008 | 21,674 | 0.7503 | 0.7587 |
| 0.8-0.9 | 25,712 | 0.8481 | 0.8224 | 17,104 | 0.8509 | 0.8670 |
| 0.9-1.0 | 33,710 | 0.9619 | 0.9574 | 28,390 | 0.9673 | 0.9685 |

## Top 10 to enter (2026-12-18)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | MSFT | 2026-12-18 | 2027-02-19 | 63 | 440/405 | 10.44 | 11.05 | 73.8% | 8.02% | 56.4% | 16.1% | 0.12 | 8.3% |
| 2 | SPY | 2026-12-18 | 2027-02-19 | 63 | 720/705 | 3.56 | 3.66 | 78.9% | 5.91% | 39.4% | 16.4% | 0.10 | 7.8% |
| 3 | SPY | 2026-12-18 | 2027-02-19 | 63 | 720/700 | 4.51 | 4.62 | 79.0% | 5.72% | 38.1% | 17.0% | 0.11 | 4.0% |
| 4 | SPY | 2026-12-18 | 2027-02-19 | 63 | 725/715 | 2.81 | 2.93 | 73.8% | 7.79% | 54.4% | 17.3% | 0.12 | 3.0% |
| 5 | SPY | 2026-12-18 | 2027-02-19 | 63 | 705/685 | 3.17 | 3.25 | 85.3% | 4.00% | 25.5% | 17.5% | 0.09 | 2.8% |
| 6 | AMZN | 2026-12-18 | 2027-02-19 | 63 | 260/245 | 5.00 | 5.25 | 68.8% | 8.91% | 63.9% | 15.4% | 0.12 | 2.0% |
| 7 | SPY | 2026-12-18 | 2027-02-19 | 63 | 715/705 | 2.21 | 2.30 | 79.2% | 5.25% | 34.5% | 15.5% | 0.09 | 1.7% |
| 8 | AMZN | 2026-12-18 | 2027-02-19 | 63 | 260/250 | 3.45 | 3.72 | 68.6% | 9.57% | 69.8% | 15.1% | 0.13 | 1.5% |
| 9 | SPY | 2026-12-18 | 2027-02-19 | 63 | 725/705 | 5.13 | 5.23 | 75.1% | 6.47% | 43.8% | 16.5% | 0.11 | 0.9% |
| 10 | SPY | 2026-12-18 | 2027-02-19 | 63 | 700/685 | 2.21 | 2.29 | 86.0% | 3.61% | 22.8% | 16.6% | 0.08 | 0.7% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-18)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-15 (28d) | long call `+1 C 360`, +417.7% | bull call spread `+1 C 340 / -1 C 350`, +112.7% | iron condor `-1 P 335 / +1 P 325 / -1 C 350 / +1 C 360`, +65.5% | iron condor `-1 P 325 / +1 P 315 / -1 C 340 / +1 C 350`, +107.3% | bear put spread `+1 P 330 / -1 P 310`, +206.1% | long strangle `+1 P 295 / +1 C 360`, +354.7% |
| AMD | 2027-01-15 (28d) | long call `+1 C 580`, +354.8% | bull call spread `+1 C 530 / -1 C 550`, +124.8% | iron condor `-1 P 510 / +1 P 470 / -1 C 550 / +1 C 590`, +87.2% | iron condor `-1 P 450 / +1 P 420 / -1 C 520 / +1 C 550`, +104.3% | bear put spread `+1 P 470 / -1 P 420`, +217.6% | long strangle `+1 P 440 / +1 C 580`, +274.9% |
| AMZN | 2027-01-15 (28d) | long call `+1 C 285`, +366.7% | bull call spread `+1 C 270 / -1 C 275`, +120.4% | iron condor `-1 P 260 / +1 P 250 / -1 C 275 / +1 C 285`, +76.1% | iron condor `-1 P 255 / +1 P 245 / -1 C 265 / +1 C 275`, +117.0% | bear put spread `+1 P 255 / -1 P 230`, +211.3% | long strangle `+1 P 225 / +1 C 290`, +302.8% |
| DIA | 2027-01-15 (28d) | long call `+1 C 515`, +494.6% | bull call spread `+1 C 500 / -1 C 510`, +98.3% | iron condor `-1 P 495 / +1 P 485 / -1 C 505 / +1 C 515`, +52.2% | iron condor `-1 P 485 / +1 P 475 / -1 C 500 / +1 C 510`, +67.6% | bear put spread `+1 P 495 / -1 P 465`, +199.7% | long call `+1 C 515`, +577.2% |
| GOOGL | 2027-01-15 (28d) | bull call spread `+1 C 300 / -1 C 325`, +360.5% | bull call spread `+1 C 285 / -1 C 300`, +115.9% | iron condor `-1 P 280 / +1 P 265 / -1 C 295 / +1 C 310`, +76.1% | iron condor `-1 P 265 / +1 P 260 / -1 C 285 / +1 C 290`, +107.2% | bear put spread `+1 P 270 / -1 P 245`, +213.0% | long call `+1 C 310`, +375.0% |
| META | 2027-01-15 (28d) | bull call spread `+1 C 770 / -1 C 820`, +346.9% | bull call spread `+1 C 725 / -1 C 755`, +122.2% | iron condor `-1 P 700 / +1 P 670 / -1 C 755 / +1 C 785`, +76.7% | iron condor `-1 P 655 / +1 P 640 / -1 C 720 / +1 C 735`, +96.9% | bear put spread `+1 P 690 / -1 P 625`, +210.3% | long call `+1 C 800`, +413.1% |
| MSFT | 2027-01-15 (28d) | long call `+1 C 490`, +347.9% | bull call spread `+1 C 455 / -1 C 480`, +105.0% | iron condor `-1 P 450 / +1 P 425 / -1 C 465 / +1 C 490`, +72.5% | iron condor `-1 P 425 / +1 P 415 / -1 C 455 / +1 C 465`, +130.9% | bear put spread `+1 P 435 / -1 P 405`, +212.3% | long strangle `+1 P 385 / +1 C 495`, +291.8% |
| NVDA | 2027-01-15 (28d) | bull call spread `+1 C 160 / -1 C 165`, +375.2% | bull call spread `+1 C 140 / -1 C 145`, +112.7% | iron condor `-1 P 140 / +1 P 130 / -1 C 145 / +1 C 155`, +108.3% | iron condor `-1 P 130 / +1 P 120 / -1 C 145 / +1 C 155`, +87.8% | bear put spread `+1 P 125 / -1 P 120`, +221.2% | long strangle `+1 P 125 / +1 C 160`, +261.1% |
| SPY | 2027-01-15 (28d) | long call `+1 C 755`, +598.5% | bull call spread `+1 C 735 / -1 C 749`, +121.1% | iron condor `-1 P 727 / +1 P 720 / -1 C 742 / +1 C 749`, +87.1% | iron condor `-1 P 713 / +1 P 706 / -1 C 735 / +1 C 742`, +149.7% | bear put spread `+1 P 720 / -1 P 698`, +226.6% | long call `+1 C 755`, +649.0% |
| TSLA | 2027-01-15 (28d) | bull call spread `+1 C 425 / -1 C 460`, +347.6% | bull call spread `+1 C 400 / -1 C 415`, +126.2% | iron condor `-1 P 390 / +1 P 370 / -1 C 415 / +1 C 435`, +79.7% | iron condor `-1 P 370 / +1 P 360 / -1 C 395 / +1 C 405`, +119.8% | bear put spread `+1 P 380 / -1 P 345`, +214.6% | long strangle `+1 P 345 / +1 C 440`, +256.4% |
| XLF | 2027-01-15 (28d) | long call `+1 C 57`, +382.5% | bull call spread `+1 C 55 / -1 C 57`, +95.5% | iron condor `-1 P 54 / +1 P 52 / -1 C 56 / +1 C 58`, +35.2% | iron condor `-1 P 53 / +1 P 52 / -1 C 55 / +1 C 56`, +71.9% | bear put spread `+1 P 53 / -1 P 51`, +179.5% | long strangle `+1 P 47 / +1 C 58`, +378.0% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-18)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | NVDA | 2026-12-18 | 2026-12-31 | 13 | 138/137 | 0.56 | 0.10 | 59.9% | 56.0% | 40.56% | 1417880.9% |
| 2 | MSFT | 2026-12-18 | 2026-12-31 | 13 | 447.5/442.5 | 2.20 | 0.95 | 68.6% | 61.9% | 24.48% | 46635.9% |
| 3 | NVDA | 2026-12-18 | 2026-12-31 | 13 | 141/140 | 0.55 | 0.30 | 54.1% | 46.0% | 21.65% | 24434.2% |
| 4 | NVDA | 2026-12-18 | 2026-12-31 | 13 | 138/136 | 0.80 | 0.51 | 67.4% | 60.7% | 16.33% | 6895.9% |
| 5 | META | 2026-12-18 | 2026-12-31 | 13 | 705/697.5 | 3.30 | 2.45 | 61.8% | 56.8% | 14.50% | 4378.7% |
| 6 | META | 2026-12-18 | 2026-12-31 | 13 | 690/685 | 1.53 | 0.80 | 78.9% | 72.6% | 13.78% | 3649.5% |
| 7 | MSFT | 2026-12-18 | 2026-12-31 | 13 | 447.5/437.5 | 3.55 | 2.30 | 69.6% | 64.2% | 13.77% | 3643.5% |
| 8 | MSFT | 2026-12-18 | 2026-12-31 | 13 | 447.5/435 | 4.25 | 3.10 | 73.1% | 65.7% | 12.91% | 2922.4% |
| 9 | AMD | 2026-12-18 | 2026-12-31 | 13 | 512.5/502.5 | 4.55 | 2.16 | 59.9% | 55.3% | 12.44% | 2588.2% |
| 10 | NVDA | 2026-12-18 | 2026-12-31 | 13 | 141/137 | 1.91 | 1.45 | 59.9% | 54.3% | 12.06% | 2345.1% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-18)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | META | 2026-12-31 | 605/570 | 0.30 | 0.16 | 0.05 | +0.25 | 82.8% | 99.9% | 98.9% | 99.1% | +0.7 pp | 0.19 |
| 2 | SPY | 2027-01-15 | 635/600 | 0.32 | 0.30 | 0.06 | +0.25 | 80.6% | 99.7% | 98.6% | 99.1% | +0.6 pp | 0.19 |
| 3 | META | 2026-12-31 | 622.5/570 | 0.50 | 0.39 | 0.10 | +0.40 | 79.9% | 99.5% | 97.9% | 99.0% | +0.5 pp | 0.19 |
| 4 | SPY | 2027-01-29 | 620/580 | 0.50 | 0.47 | 0.10 | +0.40 | 79.8% | 99.5% | 98.1% | 98.8% | +0.8 pp | 0.22 |
| 5 | SPY | 2027-02-19 | 580/545 | 0.43 | 0.39 | 0.09 | +0.34 | 79.8% | 99.7% | 98.4% | 98.8% | +0.9 pp | 0.21 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 54,902, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,428 eligible spreads of the latest session the median annualised return is 1.0% under the risk-neutral CDF and 55.1% after calibration, against a cash rate of 3.6%.

## Caveats

- **Correlated samples.** Each snapshot contributes up to 13 nested targets, on average 38.1 snapshots share an expiration, and the market moves together on an expiration date. The interval above resamples expiration dates for that reason.
- **Sparse chains and zero bids.** Only quotes with a positive bid and an ask at or above the bid are used; 6 snapshots with fewer than 4 usable puts are excluded and counted above.
- **Tail extrapolation.** Targets outside the strikes of a CDF are never predicted, and a spread whose long strike lies below the lowest knot is ineligible. Share of snapshots with a flagged tail: left tail uncovered 12.0%, right tail uncovered 15.1%.
- **Splits and unadjusted closes.** Closes are as traded. 214 snapshots whose window contains a daily move beyond 0.4 in log terms are excluded.
- **Ticker reuse.** 0 snapshots predate the current company behind a reused symbol.
- **Hindsight in the universe.** The watchlist is today's large caps, which biases the realised downside frequency low and makes the calibrated map optimistic. This is the most important caveat here.
- **Prices.** Mids are indicative end-of-day values, so credits are mid credits; the natural credit is shown and must be positive. Quote and close times can differ. American-style puts carry an early-exercise premium that slightly overstates P(S < K) deep in the money, and the risk-free rate is the constant 4.5%.
- **Coverage gaps.** The vendor history misses some sessions, which affects sampling, not labels. One pooled map serves every underlying and expiry; the segment tables show the differences.
- **Derived data only.** This report holds derived statistics and a few derived spread rows, never raw vendor quotes.
