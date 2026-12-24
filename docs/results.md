# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-23 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-23 | 1,248 | 3,972 | 3,881 | 49,169 |
| AMD | 2020-01-06 | 2026-12-23 | 1,245 | 3,967 | 3,873 | 49,127 |
| AMZN | 2020-01-06 | 2026-12-23 | 1,244 | 3,961 | 3,870 | 48,876 |
| DIA | 2020-01-06 | 2026-12-23 | 1,246 | 3,981 | 3,864 | 48,479 |
| GOOGL | 2020-01-06 | 2026-12-23 | 1,239 | 3,948 | 3,856 | 48,727 |
| META | 2022-07-01 | 2026-12-23 | 879 | 2,866 | 2,774 | 34,923 |
| MSFT | 2020-01-06 | 2026-12-23 | 1,234 | 3,927 | 3,834 | 48,381 |
| NVDA | 2020-01-06 | 2026-12-23 | 1,243 | 3,949 | 3,859 | 48,310 |
| SPY | 2020-01-06 | 2026-12-23 | 1,236 | 3,981 | 3,878 | 48,175 |
| TSLA | 2021-01-04 | 2026-12-23 | 1,094 | 3,504 | 3,413 | 43,161 |
| XLF | 2020-01-06 | 2026-12-23 | 1,236 | 3,950 | 3,854 | 48,779 |

In total: 1,928,159 quotes on 551,353 contracts, in 42,006 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,721 | 96.9% | enters the calibration sample |
| `unsettled` | 1,050 | 2.5% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1282 | 0.1314 | +0.0032 |
| Log loss (nats) | 0.3963 | 0.4026 | +0.0063 |
| Expected calibration error | 0.0272 | 0.0240 | -0.0032 |

Brier change +0.0032 (95% cluster-bootstrap interval +0.0002 to +0.0065, resampling expiration dates; negative means calibration helped) over 468,574 predictions, 36,806 snapshots and 913 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 147,645 | 0.1027 | 0.1054 | 0.0164 | 0.0245 |
| 21-35d | 148,183 | 0.1286 | 0.1323 | 0.0255 | 0.0272 |
| 36-50d | 90,526 | 0.1503 | 0.1532 | 0.0339 | 0.0247 |
| >50d | 82,220 | 0.1487 | 0.1521 | 0.0434 | 0.0200 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 44,183 | 0.1173 | 0.1183 | 0.0411 | 0.0139 |
| AMD | 43,701 | 0.1836 | 0.1891 | 0.0294 | 0.0486 |
| AMZN | 43,514 | 0.1335 | 0.1384 | 0.0284 | 0.0277 |
| DIA | 43,084 | 0.0639 | 0.0648 | 0.0221 | 0.0187 |
| GOOGL | 43,447 | 0.1363 | 0.1375 | 0.0383 | 0.0209 |
| META | 34,923 | 0.1557 | 0.1584 | 0.0383 | 0.0204 |
| MSFT | 43,273 | 0.1215 | 0.1262 | 0.0142 | 0.0370 |
| NVDA | 42,906 | 0.1660 | 0.1676 | 0.0550 | 0.0259 |
| SPY | 42,890 | 0.0711 | 0.0727 | 0.0206 | 0.0134 |
| TSLA | 43,161 | 0.1805 | 0.1899 | 0.0093 | 0.0632 |
| XLF | 43,492 | 0.0851 | 0.0867 | 0.0211 | 0.0224 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 116,981 | 0.1329 | 0.1357 | 0.0054 | 0.0435 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 141,827 | 0.0364 | 0.0213 | 173,610 | 0.0316 | 0.0419 |
| 0.1-0.2 | 58,351 | 0.1468 | 0.1215 | 65,269 | 0.1482 | 0.2012 |
| 0.2-0.3 | 42,105 | 0.2471 | 0.2167 | 40,979 | 0.2569 | 0.2915 |
| 0.3-0.4 | 34,383 | 0.3502 | 0.3085 | 31,860 | 0.3608 | 0.4147 |
| 0.4-0.5 | 36,890 | 0.4515 | 0.4139 | 25,964 | 0.4466 | 0.4803 |
| 0.5-0.6 | 28,827 | 0.5529 | 0.5118 | 29,801 | 0.5470 | 0.5795 |
| 0.6-0.7 | 34,568 | 0.6504 | 0.6067 | 33,872 | 0.6543 | 0.6705 |
| 0.7-0.8 | 32,152 | 0.7481 | 0.7006 | 21,685 | 0.7503 | 0.7588 |
| 0.8-0.9 | 25,735 | 0.8481 | 0.8224 | 17,121 | 0.8509 | 0.8670 |
| 0.9-1.0 | 33,736 | 0.9619 | 0.9575 | 28,413 | 0.9673 | 0.9685 |

## Top 10 to enter (2026-12-23)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | META | 2026-12-23 | 2027-02-19 | 58 | 725/670 | 19.74 | 20.49 | 68.8% | 9.05% | 72.5% | 14.3% | 0.12 | 17.4% |
| 2 | META | 2026-12-23 | 2027-02-19 | 58 | 725/655 | 23.59 | 24.39 | 69.7% | 8.40% | 66.2% | 14.7% | 0.12 | 11.2% |
| 3 | AMZN | 2026-12-23 | 2027-02-19 | 58 | 270/250 | 6.50 | 6.70 | 70.0% | 8.38% | 65.9% | 15.5% | 0.13 | 7.4% |
| 4 | AMZN | 2026-12-23 | 2027-02-19 | 58 | 270/255 | 5.15 | 5.40 | 68.8% | 9.11% | 73.1% | 15.2% | 0.13 | 7.2% |
| 5 | META | 2026-12-23 | 2027-02-19 | 58 | 730/670 | 21.95 | 23.10 | 66.7% | 9.79% | 80.0% | 14.7% | 0.13 | 7.1% |
| 6 | META | 2026-12-23 | 2027-02-19 | 58 | 715/670 | 15.15 | 16.08 | 69.8% | 9.28% | 74.8% | 15.7% | 0.13 | 7.1% |
| 7 | AMZN | 2026-12-23 | 2027-02-19 | 58 | 265/250 | 4.40 | 4.62 | 73.1% | 8.17% | 64.0% | 17.1% | 0.13 | 4.3% |
| 8 | SPY | 2026-12-23 | 2027-02-19 | 58 | 720/710 | 1.92 | 1.96 | 82.2% | 4.85% | 34.7% | 17.6% | 0.10 | 4.1% |
| 9 | AMZN | 2026-12-23 | 2027-02-19 | 58 | 265/255 | 3.05 | 3.33 | 73.1% | 9.11% | 73.1% | 17.2% | 0.13 | 3.9% |
| 10 | META | 2026-12-23 | 2027-02-19 | 58 | 710/640 | 20.30 | 21.20 | 73.1% | 7.60% | 58.6% | 16.2% | 0.12 | 3.7% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-23)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-29 (37d) | long call `+1 C 365`, +358.9% | bull call spread `+1 C 350 / -1 C 365`, +104.0% | iron condor `-1 P 340 / +1 P 320 / -1 C 350 / +1 C 370`, +49.9% | iron condor `-1 P 330 / +1 P 320 / -1 C 345 / +1 C 355`, +97.1% | bear put spread `+1 P 335 / -1 P 310`, +207.9% | long call `+1 C 375`, +440.1% |
| AMD | 2027-01-29 (37d) | long call `+1 C 560`, +336.8% | bull call spread `+1 C 485 / -1 C 525`, +95.5% | iron condor `-1 P 475 / +1 P 440 / -1 C 525 / +1 C 560`, +53.4% | iron condor `-1 P 425 / +1 P 390 / -1 C 500 / +1 C 535`, +60.7% | long put `+1 P 475`, +189.4% | long call `+1 C 610`, +370.9% |
| AMZN | 2027-01-29 (37d) | bull call spread `+1 C 295 / -1 C 320`, +339.5% | bull call spread `+1 C 275 / -1 C 290`, +113.0% | iron condor `-1 P 270 / +1 P 255 / -1 C 285 / +1 C 300`, +66.1% | iron condor `-1 P 255 / +1 P 245 / -1 C 275 / +1 C 285`, +115.6% | bear put spread `+1 P 270 / -1 P 245`, +192.5% | long call `+1 C 300`, +365.1% |
| DIA | 2027-01-29 (37d) | long call `+1 C 515`, +326.5% | bull put spread `-1 P 515 / +1 P 500`, +76.2% | iron condor `-1 P 500 / +1 P 485 / -1 C 515 / +1 C 530`, +35.7% | iron condor `-1 P 480 / +1 P 470 / -1 C 505 / +1 C 515`, +54.3% | bear put spread `+1 P 500 / -1 P 470`, +198.4% | long call `+1 C 520`, +345.3% |
| GOOGL | 2027-01-29 (37d) | long call `+1 C 315`, +338.2% | bull call spread `+1 C 290 / -1 C 315`, +108.2% | iron condor `-1 P 285 / +1 P 265 / -1 C 300 / +1 C 320`, +58.0% | iron condor `-1 P 270 / +1 P 260 / -1 C 290 / +1 C 300`, +85.4% | bear put spread `+1 P 270 / -1 P 245`, +182.1% | long call `+1 C 325`, +380.8% |
| META | 2027-01-29 (37d) | long call `+1 C 805`, +327.0% | bull call spread `+1 C 745 / -1 C 790`, +118.6% | iron condor `-1 P 715 / +1 P 670 / -1 C 775 / +1 C 820`, +72.4% | iron condor `-1 P 655 / +1 P 620 / -1 C 740 / +1 C 775`, +93.0% | bear put spread `+1 P 685 / -1 P 620`, +206.3% | long call `+1 C 840`, +345.4% |
| MSFT | 2027-01-29 (37d) | long call `+1 C 505`, +339.3% | bull call spread `+1 C 470 / -1 C 505`, +114.6% | iron condor `-1 P 460 / +1 P 435 / -1 C 480 / +1 C 505`, +72.7% | iron condor `-1 P 435 / +1 P 405 / -1 C 465 / +1 C 495`, +78.6% | bear put spread `+1 P 435 / -1 P 390`, +211.0% | long call `+1 C 520`, +363.2% |
| NVDA | 2027-01-29 (37d) | bull call spread `+1 C 160 / -1 C 170`, +343.0% | bull call spread `+1 C 140 / -1 C 150`, +125.2% | iron condor `-1 P 140 / +1 P 130 / -1 C 150 / +1 C 160`, +85.4% | iron condor `-1 P 125 / +1 P 120 / -1 C 145 / +1 C 150`, +100.4% | bear put spread `+1 P 130 / -1 P 120`, +217.9% | long call `+1 C 165`, +380.1% |
| SPY | 2027-01-29 (37d) | long call `+1 C 764`, +543.9% | bull call spread `+1 C 749 / -1 C 756`, +133.7% | iron condor `-1 P 734 / +1 P 727 / -1 C 749 / +1 C 756`, +80.8% | iron condor `-1 P 727 / +1 P 720 / -1 C 742 / +1 C 749`, +165.6% | bear put spread `+1 P 727 / -1 P 705`, +228.4% | long call `+1 C 764`, +564.5% |
| TSLA | 2027-01-29 (37d) | long call `+1 C 435`, +343.5% | bull call spread `+1 C 405 / -1 C 420`, +121.0% | iron condor `-1 P 385 / +1 P 360 / -1 C 420 / +1 C 445`, +70.1% | iron condor `-1 P 360 / +1 P 335 / -1 C 395 / +1 C 420`, +103.7% | bear put spread `+1 P 370 / -1 P 335`, +219.7% | long call `+1 C 465`, +402.1% |
| XLF | 2027-01-29 (37d) | long call `+1 C 60`, +519.1% | bull put spread `-1 P 57.5 / +1 P 54.5`, +66.2% | bull put spread `-1 P 57 / +1 P 54.5`, +19.7% | bear call spread `-1 C 55 / +1 C 57.5`, +39.3% | long put `+1 P 56`, +169.4% | long strangle `+1 P 50 / +1 C 60`, +648.0% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-23)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | NVDA | 2026-12-23 | 2027-01-06 | 14 | 139/138 | 0.74 | 0.15 | 56.8% | 50.7% | 99.29% | 6423703903.9% |
| 2 | XLF | 2026-12-23 | 2027-01-22 | 30 | 55/54.5 | 0.32 | 0.01 | 69.8% | 63.4% | 92.49% | 288591.7% |
| 3 | AMZN | 2026-12-23 | 2027-01-06 | 14 | 272.5/270 | 1.00 | 0.40 | 73.1% | 66.6% | 21.98% | 17659.9% |
| 4 | AMZN | 2026-12-23 | 2027-01-06 | 14 | 272.5/267.5 | 1.97 | 1.47 | 73.1% | 66.6% | 21.44% | 15723.5% |
| 5 | AMZN | 2026-12-23 | 2027-01-06 | 14 | 270/267.5 | 0.97 | 0.42 | 73.1% | 66.6% | 20.91% | 14023.1% |
| 6 | TSLA | 2026-12-23 | 2027-01-06 | 14 | 390/385 | 2.33 | 0.50 | 59.9% | 55.4% | 19.51% | 10330.4% |
| 7 | NVDA | 2026-12-23 | 2027-01-06 | 14 | 139/137 | 0.89 | 0.50 | 59.9% | 55.8% | 15.93% | 4621.4% |
| 8 | META | 2026-12-23 | 2027-01-06 | 14 | 730/722.5 | 3.57 | 1.25 | 59.9% | 53.0% | 15.61% | 4291.1% |
| 9 | AMZN | 2026-12-23 | 2027-01-06 | 14 | 272.5/265 | 2.50 | 2.08 | 73.1% | 66.6% | 13.99% | 2934.8% |
| 10 | MSFT | 2026-12-23 | 2027-01-06 | 14 | 460/455 | 2.35 | 0.80 | 59.9% | 52.8% | 13.87% | 2854.0% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-23)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-02-19 | 605/550 | 0.60 | 0.59 | 0.12 | +0.48 | 80.6% | 99.7% | 98.3% | 98.9% | +0.8 pp | 0.21 |
| 2 | SPY | 2027-02-19 | 590/550 | 0.38 | 0.37 | 0.07 | +0.31 | 80.5% | 99.7% | 98.7% | 99.0% | +0.7 pp | 0.19 |
| 3 | SPY | 2027-01-29 | 625/590 | 0.30 | 0.28 | 0.06 | +0.24 | 80.3% | 99.7% | 98.8% | 99.2% | +0.6 pp | 0.18 |
| 4 | SPY | 2027-01-22 | 645/605 | 0.33 | 0.31 | 0.07 | +0.26 | 79.5% | 99.7% | 98.7% | 99.2% | +0.5 pp | 0.17 |
| 5 | SPY | 2027-01-29 | 645/605 | 0.50 | 0.48 | 0.10 | +0.40 | 79.3% | 99.5% | 98.0% | 98.8% | +0.8 pp | 0.22 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 54,938, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,336 eligible spreads of the latest session the median annualised return is 1.1% under the risk-neutral CDF and 52.3% after calibration, against a cash rate of 3.6%.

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
