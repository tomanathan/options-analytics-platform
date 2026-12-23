# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-22 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-22 | 1,247 | 3,968 | 3,879 | 49,144 |
| AMD | 2020-01-06 | 2026-12-22 | 1,244 | 3,963 | 3,872 | 49,114 |
| AMZN | 2020-01-06 | 2026-12-22 | 1,243 | 3,957 | 3,869 | 48,863 |
| DIA | 2020-01-06 | 2026-12-22 | 1,245 | 3,977 | 3,864 | 48,479 |
| GOOGL | 2020-01-06 | 2026-12-22 | 1,238 | 3,944 | 3,854 | 48,703 |
| META | 2022-07-01 | 2026-12-22 | 878 | 2,862 | 2,773 | 34,910 |
| MSFT | 2020-01-06 | 2026-12-22 | 1,233 | 3,923 | 3,833 | 48,368 |
| NVDA | 2020-01-06 | 2026-12-22 | 1,242 | 3,945 | 3,858 | 48,297 |
| SPY | 2020-01-06 | 2026-12-22 | 1,235 | 3,977 | 3,878 | 48,175 |
| TSLA | 2021-01-04 | 2026-12-22 | 1,093 | 3,500 | 3,411 | 43,139 |
| XLF | 2020-01-06 | 2026-12-22 | 1,235 | 3,946 | 3,853 | 48,766 |

In total: 1,925,994 quotes on 550,799 contracts, in 41,962 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,709 | 97.0% | enters the calibration sample |
| `unsettled` | 1,018 | 2.4% | the expiration is after the last priced session, so there is no outcome yet |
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

## Top 10 to enter (2026-12-22)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | AMZN | 2026-12-22 | 2027-02-19 | 59 | 270/250 | 6.70 | 6.90 | 68.8% | 8.44% | 65.1% | 14.9% | 0.12 | 6.1% |
| 2 | AMZN | 2026-12-22 | 2027-02-19 | 59 | 270/255 | 5.20 | 5.50 | 68.6% | 8.81% | 68.6% | 14.2% | 0.12 | 6.1% |
| 3 | SPY | 2026-12-22 | 2027-02-19 | 59 | 720/705 | 3.33 | 3.42 | 79.2% | 5.54% | 39.6% | 16.8% | 0.10 | 3.4% |
| 4 | SPY | 2026-12-22 | 2027-02-19 | 59 | 720/715 | 1.19 | 1.29 | 78.9% | 6.99% | 51.9% | 18.5% | 0.12 | 3.0% |
| 5 | SPY | 2026-12-22 | 2027-02-19 | 59 | 700/685 | 2.05 | 2.12 | 87.2% | 3.35% | 22.6% | 16.9% | 0.08 | 1.6% |
| 6 | SPY | 2026-12-22 | 2027-02-19 | 59 | 705/700 | 0.82 | 0.89 | 85.3% | 4.61% | 32.1% | 18.6% | 0.09 | 1.2% |
| 7 | AMZN | 2026-12-22 | 2027-02-19 | 59 | 265/245 | 5.70 | 5.97 | 73.1% | 7.49% | 56.4% | 16.2% | 0.12 | 1.0% |
| 8 | AMZN | 2026-12-22 | 2027-02-19 | 59 | 265/240 | 6.75 | 6.97 | 73.8% | 7.05% | 52.4% | 16.7% | 0.12 | -0.3% |
| 9 | SPY | 2026-12-22 | 2027-02-19 | 59 | 720/700 | 4.22 | 4.31 | 79.2% | 5.29% | 37.6% | 17.2% | 0.10 | -0.4% |
| 10 | SPY | 2026-12-22 | 2027-02-19 | 59 | 715/700 | 2.94 | 3.02 | 80.8% | 4.77% | 33.4% | 16.6% | 0.09 | -0.5% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-22)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-29 (38d) | long call `+1 C 360`, +340.3% | bull call spread `+1 C 350 / -1 C 360`, +109.4% | iron condor `-1 P 340 / +1 P 320 / -1 C 350 / +1 C 370`, +57.5% | iron condor `-1 P 330 / +1 P 315 / -1 C 345 / +1 C 360`, +87.8% | bear put spread `+1 P 330 / -1 P 305`, +192.9% | long strangle `+1 P 305 / +1 C 370`, +263.6% |
| AMD | 2027-01-29 (38d) | long call `+1 C 560`, +356.4% | bull call spread `+1 C 475 / -1 C 505`, +101.3% | iron condor `-1 P 460 / +1 P 415 / -1 C 525 / +1 C 570`, +48.9% | iron condor `-1 P 415 / +1 P 380 / -1 C 480 / +1 C 515`, +85.3% | long put `+1 P 430`, +189.3% | long strangle `+1 P 405 / +1 C 545`, +247.7% |
| AMZN | 2027-01-29 (38d) | bull call spread `+1 C 295 / -1 C 315`, +335.1% | bull call spread `+1 C 280 / -1 C 290`, +113.5% | iron condor `-1 P 270 / +1 P 255 / -1 C 285 / +1 C 300`, +67.1% | iron condor `-1 P 260 / +1 P 250 / -1 C 275 / +1 C 285`, +102.7% | bear put spread `+1 P 265 / -1 P 240`, +198.5% | long strangle `+1 P 250 / +1 C 305`, +254.5% |
| DIA | 2027-01-29 (38d) | long call `+1 C 517`, +414.7% | bull call spread `+1 C 502 / -1 C 517`, +84.0% | iron condor `-1 P 497 / +1 P 477 / -1 C 507 / +1 C 527`, +40.2% | iron condor `-1 P 492 / +1 P 477 / -1 C 502 / +1 C 517`, +57.7% | bear put spread `+1 P 492 / -1 P 455`, +190.0% | long strangle `+1 P 455 / +1 C 527`, +339.7% |
| GOOGL | 2027-01-29 (38d) | long call `+1 C 315`, +331.5% | bull call spread `+1 C 300 / -1 C 315`, +107.5% | iron condor `-1 P 285 / +1 P 265 / -1 C 300 / +1 C 320`, +59.6% | iron condor `-1 P 265 / +1 P 255 / -1 C 290 / +1 C 300`, +98.0% | long put `+1 P 285`, +182.9% | long strangle `+1 P 260 / +1 C 325`, +248.3% |
| META | 2027-01-29 (38d) | bull call spread `+1 C 825 / -1 C 880`, +332.4% | bull call spread `+1 C 745 / -1 C 790`, +121.0% | iron condor `-1 P 730 / +1 P 660 / -1 C 755 / +1 C 825`, +72.6% | iron condor `-1 P 675 / +1 P 640 / -1 C 740 / +1 C 775`, +99.5% | bear put spread `+1 P 675 / -1 P 605`, +206.6% | bull call spread `+1 C 860 / -1 C 920`, +373.2% |
| MSFT | 2027-01-29 (38d) | long call `+1 C 505`, +357.1% | bull call spread `+1 C 460 / -1 C 495`, +113.7% | iron condor `-1 P 450 / +1 P 420 / -1 C 475 / +1 C 505`, +72.1% | iron condor `-1 P 415 / +1 P 390 / -1 C 460 / +1 C 485`, +81.1% | bear put spread `+1 P 445 / -1 P 400`, +198.5% | long strangle `+1 P 400 / +1 C 515`, +275.3% |
| NVDA | 2027-01-29 (38d) | bull call spread `+1 C 150 / -1 C 160`, +350.7% | bull call spread `+1 C 140 / -1 C 145`, +138.2% | iron condor `-1 P 130 / +1 P 125 / -1 C 145 / +1 C 150`, +88.3% | iron condor `-1 P 120 / +1 P 115 / -1 C 135 / +1 C 140`, +142.6% | bear put spread `+1 P 120 / -1 P 110`, +212.7% | long strangle `+1 P 115 / +1 C 155`, +282.8% |
| SPY | 2027-01-29 (38d) | long call `+1 C 758`, +501.0% | bull call spread `+1 C 743 / -1 C 751`, +135.4% | iron condor `-1 P 721 / +1 P 714 / -1 C 751 / +1 C 758`, +68.6% | iron condor `-1 P 721 / +1 P 707 / -1 C 729 / +1 C 743`, +179.8% | bear put spread `+1 P 721 / -1 P 700`, +224.1% | long strangle `+1 P 620 / +1 C 758`, +342.0% |
| TSLA | 2027-01-29 (38d) | bull call spread `+1 C 440 / -1 C 470`, +352.1% | bull call spread `+1 C 400 / -1 C 430`, +120.4% | iron condor `-1 P 380 / +1 P 360 / -1 C 430 / +1 C 450`, +75.8% | iron condor `-1 P 355 / +1 P 335 / -1 C 395 / +1 C 415`, +106.7% | bear put spread `+1 P 360 / -1 P 325`, +193.9% | long strangle `+1 P 335 / +1 C 450`, +280.1% |
| XLF | 2027-01-29 (38d) | long call `+1 C 57`, +547.5% | long call `+1 C 55`, +76.5% | bull put spread `-1 P 56.5 / +1 P 51`, +13.6% | bear call spread `-1 C 55 / +1 C 57`, +44.7% | bear put spread `+1 P 56 / -1 P 51`, +129.5% | long call `+1 C 57`, +337.3% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-22)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | TSLA | 2026-12-22 | 2027-01-04 | 13 | 385/380 | 2.24 | 1.30 | 66.7% | 59.9% | 26.62% | 75427.2% |
| 2 | TSLA | 2026-12-22 | 2027-01-04 | 13 | 387.5/380 | 3.07 | 1.85 | 66.7% | 59.9% | 16.58% | 7323.1% |
| 3 | TSLA | 2026-12-22 | 2027-01-04 | 13 | 385/377.5 | 2.69 | 1.40 | 68.6% | 61.0% | 15.98% | 6321.6% |
| 4 | NVDA | 2026-12-22 | 2027-01-04 | 13 | 131/127 | 1.35 | 0.55 | 73.8% | 68.4% | 13.45% | 3360.5% |
| 5 | AMD | 2026-12-22 | 2027-01-04 | 13 | 475/462.5 | 5.16 | 0.74 | 66.7% | 60.4% | 12.95% | 2952.2% |
| 6 | TSLA | 2026-12-22 | 2027-01-04 | 13 | 387.5/377.5 | 3.52 | 1.95 | 66.7% | 59.9% | 11.86% | 2227.3% |
| 7 | AMD | 2026-12-22 | 2027-01-04 | 13 | 475/457.5 | 6.71 | 2.64 | 68.8% | 62.8% | 11.03% | 1786.7% |
| 8 | NVDA | 2026-12-22 | 2027-01-04 | 13 | 132/127 | 1.62 | 0.70 | 73.8% | 68.0% | 10.99% | 1768.5% |
| 9 | AMD | 2026-12-22 | 2027-01-04 | 13 | 465/445 | 6.40 | 2.60 | 73.8% | 69.2% | 9.90% | 1316.8% |
| 10 | NVDA | 2026-12-22 | 2027-01-04 | 13 | 130/127 | 0.93 | 0.54 | 73.8% | 68.7% | 9.81% | 1284.2% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-22)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-29 | 620/585 | 0.39 | 0.37 | 0.07 | +0.31 | 80.8% | 99.7% | 98.4% | 98.9% | +0.8 pp | 0.21 |
| 2 | SPY | 2027-02-19 | 585/545 | 0.45 | 0.43 | 0.09 | +0.36 | 80.6% | 99.7% | 98.4% | 98.9% | +0.8 pp | 0.21 |
| 3 | SPY | 2027-01-22 | 620/585 | 0.26 | 0.25 | 0.05 | +0.21 | 80.5% | 99.8% | 98.9% | 99.2% | +0.6 pp | 0.16 |
| 4 | MSFT | 2027-01-22 | 380/345 | 0.53 | 0.28 | 0.10 | +0.43 | 80.5% | 99.5% | 98.0% | 98.5% | +1.0 pp | 0.26 |
| 5 | SPY | 2027-01-22 | 640/600 | 0.44 | 0.43 | 0.09 | +0.35 | 79.8% | 99.5% | 98.2% | 98.9% | +0.6 pp | 0.21 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 54,926, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,281 eligible spreads of the latest session the median annualised return is 1.2% under the risk-neutral CDF and 54.8% after calibration, against a cash rate of 3.6%.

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
