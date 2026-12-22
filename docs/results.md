# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-21 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-21 | 1,246 | 3,964 | 3,879 | 49,144 |
| AMD | 2020-01-06 | 2026-12-21 | 1,243 | 3,959 | 3,872 | 49,114 |
| AMZN | 2020-01-06 | 2026-12-21 | 1,242 | 3,953 | 3,869 | 48,863 |
| DIA | 2020-01-06 | 2026-12-21 | 1,244 | 3,973 | 3,864 | 48,479 |
| GOOGL | 2020-01-06 | 2026-12-21 | 1,237 | 3,940 | 3,854 | 48,703 |
| META | 2022-07-01 | 2026-12-21 | 877 | 2,858 | 2,773 | 34,910 |
| MSFT | 2020-01-06 | 2026-12-21 | 1,232 | 3,919 | 3,833 | 48,368 |
| NVDA | 2020-01-06 | 2026-12-21 | 1,241 | 3,941 | 3,858 | 48,297 |
| SPY | 2020-01-06 | 2026-12-21 | 1,234 | 3,973 | 3,878 | 48,175 |
| TSLA | 2021-01-04 | 2026-12-21 | 1,092 | 3,496 | 3,411 | 43,139 |
| XLF | 2020-01-06 | 2026-12-21 | 1,234 | 3,942 | 3,853 | 48,766 |

In total: 1,923,887 quotes on 550,313 contracts, in 41,918 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,709 | 97.1% | enters the calibration sample |
| `unsettled` | 974 | 2.3% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1282 | 0.1314 | +0.0032 |
| Log loss (nats) | 0.3963 | 0.4026 | +0.0063 |
| Expected calibration error | 0.0272 | 0.0241 | -0.0031 |

Brier change +0.0032 (95% cluster-bootstrap interval -0.0002 to +0.0064, resampling expiration dates; negative means calibration helped) over 468,425 predictions, 36,794 snapshots and 912 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 147,496 | 0.1026 | 0.1054 | 0.0163 | 0.0247 |
| 21-35d | 148,183 | 0.1286 | 0.1323 | 0.0255 | 0.0272 |
| 36-50d | 90,526 | 0.1503 | 0.1532 | 0.0339 | 0.0247 |
| >50d | 82,220 | 0.1487 | 0.1521 | 0.0434 | 0.0200 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 44,158 | 0.1174 | 0.1183 | 0.0412 | 0.0139 |
| AMD | 43,688 | 0.1836 | 0.1892 | 0.0292 | 0.0486 |
| AMZN | 43,501 | 0.1335 | 0.1384 | 0.0283 | 0.0277 |
| DIA | 43,084 | 0.0639 | 0.0648 | 0.0221 | 0.0187 |
| GOOGL | 43,423 | 0.1364 | 0.1375 | 0.0383 | 0.0211 |
| META | 34,910 | 0.1556 | 0.1583 | 0.0382 | 0.0204 |
| MSFT | 43,260 | 0.1215 | 0.1263 | 0.0142 | 0.0370 |
| NVDA | 42,893 | 0.1660 | 0.1676 | 0.0550 | 0.0259 |
| SPY | 42,890 | 0.0711 | 0.0727 | 0.0206 | 0.0134 |
| TSLA | 43,139 | 0.1805 | 0.1900 | 0.0092 | 0.0633 |
| XLF | 43,479 | 0.0851 | 0.0867 | 0.0211 | 0.0224 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 116,832 | 0.1329 | 0.1358 | 0.0054 | 0.0437 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 141,783 | 0.0364 | 0.0213 | 173,561 | 0.0316 | 0.0419 |
| 0.1-0.2 | 58,332 | 0.1468 | 0.1216 | 65,243 | 0.1482 | 0.2012 |
| 0.2-0.3 | 42,091 | 0.2471 | 0.2167 | 40,969 | 0.2569 | 0.2916 |
| 0.3-0.4 | 34,375 | 0.3502 | 0.3085 | 31,851 | 0.3608 | 0.4148 |
| 0.4-0.5 | 36,879 | 0.4515 | 0.4140 | 25,956 | 0.4466 | 0.4804 |
| 0.5-0.6 | 28,820 | 0.5529 | 0.5118 | 29,792 | 0.5470 | 0.5796 |
| 0.6-0.7 | 34,554 | 0.6504 | 0.6069 | 33,856 | 0.6543 | 0.6706 |
| 0.7-0.8 | 32,142 | 0.7481 | 0.7007 | 21,681 | 0.7503 | 0.7588 |
| 0.8-0.9 | 25,724 | 0.8481 | 0.8224 | 17,112 | 0.8509 | 0.8671 |
| 0.9-1.0 | 33,725 | 0.9619 | 0.9574 | 28,404 | 0.9673 | 0.9685 |

## Top 10 to enter (2026-12-21)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-21 | 2027-02-19 | 60 | 725/715 | 2.44 | 2.53 | 78.9% | 5.84% | 41.2% | 15.6% | 0.10 | 10.4% |
| 2 | SPY | 2026-12-21 | 2027-02-19 | 60 | 730/725 | 1.49 | 1.56 | 73.8% | 8.10% | 60.6% | 16.6% | 0.12 | 10.1% |
| 3 | AMZN | 2026-12-21 | 2027-02-19 | 60 | 260/250 | 3.04 | 3.24 | 73.1% | 8.58% | 65.0% | 16.7% | 0.13 | 6.8% |
| 4 | SPY | 2026-12-21 | 2027-02-19 | 60 | 725/710 | 3.48 | 3.56 | 78.9% | 5.61% | 39.3% | 16.1% | 0.10 | 6.5% |
| 5 | MSFT | 2026-12-21 | 2027-02-19 | 60 | 450/415 | 10.49 | 11.16 | 73.1% | 9.81% | 76.7% | 19.7% | 0.15 | 5.1% |
| 6 | AMZN | 2026-12-21 | 2027-02-19 | 60 | 260/245 | 4.29 | 4.49 | 73.8% | 7.67% | 56.7% | 16.6% | 0.12 | 4.8% |
| 7 | SPY | 2026-12-21 | 2027-02-19 | 60 | 710/700 | 1.66 | 1.72 | 85.3% | 4.51% | 30.8% | 18.9% | 0.10 | 4.8% |
| 8 | AMZN | 2026-12-21 | 2027-02-19 | 60 | 265/250 | 5.00 | 5.23 | 68.8% | 8.83% | 67.3% | 15.4% | 0.13 | 2.9% |
| 9 | SPY | 2026-12-21 | 2027-02-19 | 60 | 730/715 | 4.02 | 4.09 | 74.1% | 6.55% | 47.1% | 15.9% | 0.11 | 1.9% |
| 10 | SPY | 2026-12-21 | 2027-02-19 | 60 | 715/700 | 2.69 | 2.76 | 83.0% | 4.73% | 32.4% | 18.4% | 0.10 | 1.7% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-21)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-29 (39d) | long call `+1 C 365`, +380.6% | bull call spread `+1 C 345 / -1 C 365`, +108.2% | iron condor `-1 P 340 / +1 P 320 / -1 C 350 / +1 C 370`, +66.6% | iron condor `-1 P 330 / +1 P 320 / -1 C 345 / +1 C 355`, +91.9% | bear put spread `+1 P 335 / -1 P 320`, +208.8% | long call `+1 C 375`, +465.0% |
| AMD | 2027-01-29 (39d) | long call `+1 C 595`, +362.0% | bull call spread `+1 C 500 / -1 C 535`, +106.2% | iron condor `-1 P 485 / +1 P 440 / -1 C 535 / +1 C 580`, +56.5% | iron condor `-1 P 455 / +1 P 405 / -1 C 505 / +1 C 555`, +63.3% | long put `+1 P 465`, +188.8% | long strangle `+1 P 430 / +1 C 580`, +263.9% |
| AMZN | 2027-01-29 (39d) | long call `+1 C 290`, +344.9% | bull call spread `+1 C 275 / -1 C 285`, +116.9% | iron condor `-1 P 265 / +1 P 250 / -1 C 280 / +1 C 295`, +49.7% | iron condor `-1 P 255 / +1 P 245 / -1 C 270 / +1 C 280`, +114.7% | bear put spread `+1 P 255 / -1 P 230`, +191.9% | long call `+1 C 305`, +370.6% |
| DIA | 2027-01-29 (39d) | long call `+1 C 512.5`, +353.6% | bull call spread `+1 C 502.5 / -1 C 512.5`, +90.5% | iron condor `-1 P 492.5 / +1 P 468 / -1 C 502.5 / +1 C 527`, +32.3% | iron condor `-1 P 487 / +1 P 477 / -1 C 497.5 / +1 C 507.5`, +95.4% | bear put spread `+1 P 492.5 / -1 P 460`, +198.7% | long strangle `+1 P 425 / +1 C 517.5`, +295.4% |
| GOOGL | 2027-01-29 (39d) | long call `+1 C 310`, +338.5% | bull call spread `+1 C 295 / -1 C 310`, +105.4% | iron condor `-1 P 290 / +1 P 265 / -1 C 300 / +1 C 325`, +58.3% | iron condor `-1 P 275 / +1 P 260 / -1 C 295 / +1 C 310`, +72.8% | bear put spread `+1 P 275 / -1 P 255`, +193.8% | long call `+1 C 325`, +350.6% |
| META | 2027-01-29 (39d) | long call `+1 C 795`, +343.3% | bull call spread `+1 C 735 / -1 C 795`, +115.9% | iron condor `-1 P 715 / +1 P 650 / -1 C 765 / +1 C 830`, +73.6% | iron condor `-1 P 650 / +1 P 615 / -1 C 730 / +1 C 765`, +98.7% | bear put spread `+1 P 680 / -1 P 615`, +198.1% | long strangle `+1 P 615 / +1 C 830`, +284.9% |
| MSFT | 2027-01-29 (39d) | long call `+1 C 515`, +316.0% | bull call spread `+1 C 465 / -1 C 505`, +103.8% | iron condor `-1 P 455 / +1 P 415 / -1 C 475 / +1 C 515`, +68.9% | iron condor `-1 P 415 / +1 P 390 / -1 C 460 / +1 C 485`, +100.8% | bear put spread `+1 P 430 / -1 P 390`, +215.1% | long strangle `+1 P 390 / +1 C 515`, +259.8% |
| NVDA | 2027-01-29 (39d) | bull call spread `+1 C 160 / -1 C 170`, +350.5% | bull call spread `+1 C 145 / -1 C 155`, +119.8% | iron condor `-1 P 140 / +1 P 130 / -1 C 150 / +1 C 160`, +79.4% | iron condor `-1 P 125 / +1 P 120 / -1 C 145 / +1 C 150`, +100.0% | bear put spread `+1 P 130 / -1 P 120`, +207.4% | long strangle `+1 P 125 / +1 C 160`, +264.6% |
| SPY | 2027-01-29 (39d) | long call `+1 C 761`, +495.3% | bull call spread `+1 C 746 / -1 C 753`, +136.5% | iron condor `-1 P 731 / +1 P 724 / -1 C 746 / +1 C 753`, +81.1% | iron condor `-1 P 717 / +1 P 710 / -1 C 739 / +1 C 746`, +179.0% | bear put spread `+1 P 724 / -1 P 702`, +226.4% | long strangle `+1 P 640 / +1 C 761`, +316.9% |
| TSLA | 2027-01-29 (39d) | long call `+1 C 440`, +340.0% | bull call spread `+1 C 405 / -1 C 425`, +122.4% | iron condor `-1 P 380 / +1 P 345 / -1 C 405 / +1 C 440`, +66.7% | iron condor `-1 P 360 / +1 P 335 / -1 C 400 / +1 C 425`, +89.2% | bear put spread `+1 P 360 / -1 P 325`, +196.0% | long call `+1 C 460`, +345.5% |
| XLF | 2027-01-29 (39d) | long call `+1 C 57`, +183.8% | bull call spread `+1 C 55 / -1 C 57`, +74.3% | iron condor `-1 P 54.5 / +1 P 53 / -1 C 56.5 / +1 C 58`, +19.1% | iron condor `-1 P 53.5 / +1 P 50.5 / -1 C 55 / +1 C 58`, +42.1% | long put `+1 P 55`, +153.7% | long strangle `+1 P 53 / +1 C 57`, +128.4% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-21)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | META | 2026-12-21 | 2026-12-31 | 10 | 715/707.5 | 2.80 | 1.80 | 68.6% | 61.9% | 11.09% | 4551.2% |
| 2 | AMZN | 2026-12-21 | 2026-12-31 | 10 | 267.5/265 | 0.93 | 0.71 | 68.6% | 61.6% | 9.83% | 2961.9% |
| 3 | TSLA | 2026-12-21 | 2027-01-04 | 14 | 370/360 | 2.65 | 0.10 | 80.8% | 77.7% | 12.72% | 2169.4% |
| 4 | TSLA | 2026-12-21 | 2027-01-15 | 25 | 382.5/380 | 1.18 | 0.55 | 62.7% | 59.5% | 23.16% | 1993.7% |
| 5 | META | 2026-12-21 | 2026-12-31 | 10 | 715/700 | 4.90 | 4.05 | 70.0% | 64.1% | 8.67% | 1977.6% |
| 6 | XLF | 2026-12-21 | 2027-01-08 | 18 | 54.5/54 | 0.17 | 0.02 | 73.8% | 69.4% | 15.82% | 1865.6% |
| 7 | META | 2026-12-21 | 2027-01-15 | 25 | 707.5/700 | 3.35 | 2.50 | 66.7% | 59.9% | 22.44% | 1821.9% |
| 8 | AMZN | 2026-12-21 | 2026-12-31 | 10 | 267.5/262.5 | 1.60 | 1.38 | 69.6% | 64.2% | 7.66% | 1379.8% |
| 9 | NVDA | 2026-12-21 | 2027-01-15 | 25 | 140/139 | 0.50 | 0.30 | 59.9% | 53.6% | 20.05% | 1341.7% |
| 10 | META | 2026-12-21 | 2026-12-31 | 10 | 715/692.5 | 6.65 | 5.75 | 73.1% | 66.2% | 7.42% | 1265.1% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-21)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-29 | 620/585 | 0.38 | 0.36 | 0.07 | +0.30 | 80.8% | 99.7% | 98.5% | 98.9% | +0.8 pp | 0.21 |
| 2 | SPY | 2027-02-19 | 585/550 | 0.40 | 0.38 | 0.08 | +0.32 | 80.3% | 99.7% | 98.5% | 98.9% | +0.9 pp | 0.21 |
| 3 | MSFT | 2027-01-15 | 380/365 | 0.26 | 0.16 | 0.05 | +0.21 | 80.2% | 99.6% | 98.3% | 98.3% | +1.3 pp | 0.25 |
| 4 | SPY | 2027-01-29 | 605/550 | 0.39 | 0.37 | 0.08 | +0.31 | 79.1% | 99.8% | 98.9% | 99.3% | +0.5 pp | 0.15 |
| 5 | SPY | 2027-01-15 | 640/605 | 0.27 | 0.26 | 0.06 | +0.21 | 78.9% | 99.7% | 98.7% | 99.2% | +0.5 pp | 0.16 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 54,926, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,305 eligible spreads of the latest session the median annualised return is 1.0% under the risk-neutral CDF and 54.6% after calibration, against a cash rate of 3.6%.

## Caveats

- **Correlated samples.** Each snapshot contributes up to 13 nested targets, on average 38.0 snapshots share an expiration, and the market moves together on an expiration date. The interval above resamples expiration dates for that reason.
- **Sparse chains and zero bids.** Only quotes with a positive bid and an ask at or above the bid are used; 6 snapshots with fewer than 4 usable puts are excluded and counted above.
- **Tail extrapolation.** Targets outside the strikes of a CDF are never predicted, and a spread whose long strike lies below the lowest knot is ineligible. Share of snapshots with a flagged tail: left tail uncovered 12.0%, right tail uncovered 15.1%.
- **Splits and unadjusted closes.** Closes are as traded. 214 snapshots whose window contains a daily move beyond 0.4 in log terms are excluded.
- **Ticker reuse.** 0 snapshots predate the current company behind a reused symbol.
- **Hindsight in the universe.** The watchlist is today's large caps, which biases the realised downside frequency low and makes the calibrated map optimistic. This is the most important caveat here.
- **Prices.** Mids are indicative end-of-day values, so credits are mid credits; the natural credit is shown and must be positive. Quote and close times can differ. American-style puts carry an early-exercise premium that slightly overstates P(S < K) deep in the money, and the risk-free rate is the constant 4.5%.
- **Coverage gaps.** The vendor history misses some sessions, which affects sampling, not labels. One pooled map serves every underlying and expiry; the segment tables show the differences.
- **Derived data only.** This report holds derived statistics and a few derived spread rows, never raw vendor quotes.
