# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-09 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-09 | 1,238 | 3,933 | 3,840 | 48,641 |
| AMD | 2020-01-06 | 2026-12-09 | 1,235 | 3,927 | 3,833 | 48,631 |
| AMZN | 2020-01-06 | 2026-12-09 | 1,234 | 3,922 | 3,828 | 48,330 |
| DIA | 2020-01-06 | 2026-12-09 | 1,236 | 3,941 | 3,827 | 48,005 |
| GOOGL | 2020-01-06 | 2026-12-09 | 1,229 | 3,908 | 3,814 | 48,190 |
| META | 2022-07-01 | 2026-12-09 | 869 | 2,826 | 2,732 | 34,400 |
| MSFT | 2020-01-06 | 2026-12-09 | 1,224 | 3,887 | 3,794 | 47,880 |
| NVDA | 2020-01-06 | 2026-12-09 | 1,233 | 3,910 | 3,817 | 47,764 |
| SPY | 2020-01-06 | 2026-12-09 | 1,226 | 3,941 | 3,842 | 47,719 |
| TSLA | 2021-01-04 | 2026-12-09 | 1,084 | 3,464 | 3,371 | 42,634 |
| XLF | 2020-01-06 | 2026-12-09 | 1,226 | 3,910 | 3,814 | 48,275 |

In total: 1,907,038 quotes on 545,543 contracts, in 41,569 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,277 | 96.9% | enters the calibration sample |
| `unsettled` | 1,057 | 2.5% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1277 | 0.1307 | +0.0030 |
| Log loss (nats) | 0.3950 | 0.4009 | +0.0059 |
| Expected calibration error | 0.0289 | 0.0224 | -0.0065 |

Brier change +0.0030 (95% cluster-bootstrap interval +0.0000 to +0.0059, resampling expiration dates; negative means calibration helped) over 462,936 predictions, 36,362 snapshots and 906 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 146,476 | 0.1024 | 0.1051 | 0.0170 | 0.0240 |
| 21-35d | 146,793 | 0.1283 | 0.1319 | 0.0268 | 0.0261 |
| 36-50d | 89,137 | 0.1499 | 0.1526 | 0.0359 | 0.0231 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,655 | 0.1177 | 0.1184 | 0.0428 | 0.0135 |
| AMD | 43,205 | 0.1836 | 0.1891 | 0.0300 | 0.0484 |
| AMZN | 42,968 | 0.1339 | 0.1390 | 0.0275 | 0.0284 |
| DIA | 42,610 | 0.0634 | 0.0642 | 0.0236 | 0.0172 |
| GOOGL | 42,910 | 0.1359 | 0.1368 | 0.0411 | 0.0204 |
| META | 34,400 | 0.1554 | 0.1587 | 0.0346 | 0.0216 |
| MSFT | 42,772 | 0.1196 | 0.1238 | 0.0161 | 0.0323 |
| NVDA | 42,360 | 0.1635 | 0.1644 | 0.0616 | 0.0229 |
| SPY | 42,434 | 0.0707 | 0.0721 | 0.0221 | 0.0122 |
| TSLA | 42,634 | 0.1807 | 0.1902 | 0.0097 | 0.0632 |
| XLF | 42,988 | 0.0851 | 0.0865 | 0.0224 | 0.0211 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 111,343 | 0.1311 | 0.1333 | 0.0071 | 0.0378 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,420 | 0.0364 | 0.0209 | 171,936 | 0.0316 | 0.0414 |
| 0.1-0.2 | 57,530 | 0.1468 | 0.1188 | 64,225 | 0.1482 | 0.1984 |
| 0.2-0.3 | 41,477 | 0.2471 | 0.2140 | 40,406 | 0.2569 | 0.2896 |
| 0.3-0.4 | 33,911 | 0.3502 | 0.3064 | 31,386 | 0.3607 | 0.4116 |
| 0.4-0.5 | 36,408 | 0.4516 | 0.4111 | 25,596 | 0.4465 | 0.4778 |
| 0.5-0.6 | 28,399 | 0.5529 | 0.5090 | 29,361 | 0.5470 | 0.5765 |
| 0.6-0.7 | 34,076 | 0.6504 | 0.6040 | 33,380 | 0.6543 | 0.6678 |
| 0.7-0.8 | 31,748 | 0.7481 | 0.6985 | 21,508 | 0.7503 | 0.7573 |
| 0.8-0.9 | 25,516 | 0.8481 | 0.8213 | 16,971 | 0.8509 | 0.8661 |
| 0.9-1.0 | 33,451 | 0.9619 | 0.9571 | 28,167 | 0.9673 | 0.9682 |

## Top 10 to enter (2026-12-09)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-09 | 2027-01-29 | 51 | 696/635 | 5.48 | 6.58 | 86.2% | 3.42% | 27.2% | 24.2% | 0.11 | -23.4% |
| 2 | SPY | 2026-12-09 | 2027-01-29 | 51 | 703/635 | 6.72 | 8.08 | 84.7% | 3.59% | 28.7% | 23.0% | 0.11 | -25.9% |
| 3 | SPY | 2026-12-09 | 2027-01-29 | 51 | 710/668 | 6.19 | 7.33 | 80.4% | 4.55% | 37.5% | 19.2% | 0.11 | -27.9% |
| 4 | SPY | 2026-12-09 | 2027-01-29 | 51 | 718/668 | 8.17 | 9.87 | 79.2% | 5.16% | 43.4% | 19.0% | 0.12 | -29.1% |
| 5 | SPY | 2026-12-09 | 2027-01-29 | 51 | 710/650 | 7.67 | 9.03 | 81.0% | 4.21% | 34.4% | 21.0% | 0.11 | -29.9% |
| 6 | SPY | 2026-12-09 | 2027-01-29 | 51 | 718/650 | 9.65 | 11.56 | 79.5% | 4.68% | 38.8% | 20.5% | 0.12 | -32.5% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-09)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-08 (30d) | long call `+1 C 375`, +328.5% | bull call spread `+1 C 355 / -1 C 375`, +91.7% | iron condor `-1 P 350 / +1 P 330 / -1 C 360 / +1 C 380`, +46.3% | iron condor `-1 P 340 / +1 P 330 / -1 C 355 / +1 C 365`, +86.5% | bear put spread `+1 P 350 / -1 P 325`, +194.9% | long call `+1 C 380`, +449.8% |
| AMD | 2027-01-08 (30d) | long call `+1 C 495`, +303.2% | bull put spread `-1 P 480 / +1 P 440`, +108.3% | iron condor `-1 P 410 / +1 P 370 / -1 C 475 / +1 C 515`, +53.3% | iron condor `-1 P 370 / +1 P 330 / -1 C 440 / +1 C 480`, +73.9% | long put `+1 P 420`, +188.7% | long call `+1 C 545`, +310.2% |
| AMZN | 2027-01-08 (30d) | long call `+1 C 280`, +343.3% | bull call spread `+1 C 260 / -1 C 275`, +109.3% | iron condor `-1 P 255 / +1 P 240 / -1 C 275 / +1 C 290`, +58.4% | iron condor `-1 P 240 / +1 P 230 / -1 C 260 / +1 C 270`, +85.0% | bear call spread `-1 C 230 / +1 C 255`, +188.1% | long call `+1 C 290`, +430.9% |
| DIA | 2027-01-08 (30d) | long call `+1 C 518`, +194.7% | bull put spread `-1 P 523 / +1 P 503`, +46.5% | bull put spread `-1 P 513 / +1 P 465`, +14.0% | bear call spread `-1 C 503 / +1 C 538`, +27.8% | bear put spread `+1 P 503 / -1 P 465`, +134.3% | long strangle `+1 P 497 / +1 C 538`, +143.0% |
| GOOGL | 2027-01-08 (30d) | long call `+1 C 305`, +320.4% | bull call spread `+1 C 285 / -1 C 300`, +101.3% | iron condor `-1 P 280 / +1 P 255 / -1 C 300 / +1 C 325`, +48.0% | iron condor `-1 P 260 / +1 P 245 / -1 C 285 / +1 C 300`, +87.0% | long put `+1 P 275`, +168.2% | long strangle `+1 P 245 / +1 C 310`, +235.8% |
| META | 2027-01-08 (30d) | long call `+1 C 715`, +346.7% | bull call spread `+1 C 660 / -1 C 715`, +112.2% | iron condor `-1 P 645 / +1 P 600 / -1 C 690 / +1 C 735`, +72.4% | iron condor `-1 P 600 / +1 P 570 / -1 C 660 / +1 C 690`, +98.9% | bear put spread `+1 P 625 / -1 P 570`, +198.5% | long call `+1 C 750`, +422.4% |
| MSFT | 2027-01-08 (30d) | bull call spread `+1 C 495 / -1 C 540`, +335.3% | bull call spread `+1 C 460 / -1 C 495`, +105.1% | iron condor `-1 P 450 / +1 P 430 / -1 C 485 / +1 C 505`, +65.5% | iron condor `-1 P 430 / +1 P 420 / -1 C 460 / +1 C 470`, +91.2% | bear put spread `+1 P 430 / -1 P 400`, +197.7% | bull call spread `+1 C 515 / -1 C 550`, +389.7% |
| NVDA | 2027-01-08 (30d) | bull call spread `+1 C 150 / -1 C 160`, +350.8% | bull call spread `+1 C 140 / -1 C 150`, +119.9% | iron condor `-1 P 130 / +1 P 120 / -1 C 140 / +1 C 150`, +82.4% | iron condor `-1 P 115 / +1 P 110 / -1 C 135 / +1 C 140`, +110.4% | bear put spread `+1 P 120 / -1 P 110`, +190.2% | long call `+1 C 165`, +381.2% |
| SPY | 2027-01-08 (30d) | long call `+1 C 754`, +509.7% | bull call spread `+1 C 732 / -1 C 754`, +98.1% | iron condor `-1 P 718 / +1 P 696 / -1 C 746 / +1 C 768`, +31.4% | iron condor `-1 P 718 / +1 P 696 / -1 C 732 / +1 C 754`, +48.5% | bear put spread `+1 P 710 / -1 P 650`, +175.9% | long strangle `+1 P 635 / +1 C 754`, +316.4% |
| TSLA | 2027-01-08 (30d) | long call `+1 C 400`, +315.8% | bull call spread `+1 C 360 / -1 C 370`, +122.0% | iron condor `-1 P 345 / +1 P 320 / -1 C 360 / +1 C 385`, +82.8% | iron condor `-1 P 320 / +1 P 305 / -1 C 350 / +1 C 365`, +126.4% | bear put spread `+1 P 330 / -1 P 305`, +204.8% | long strangle `+1 P 305 / +1 C 400`, +285.6% |
| XLF | 2027-01-08 (30d) | long call `+1 C 57.5`, +288.5% | bull put spread `-1 P 58 / +1 P 56`, +70.6% | iron condor `-1 P 55 / +1 P 53 / -1 C 57.5 / +1 C 59.5`, +30.1% | bear call spread `-1 C 56 / +1 C 57.5`, +36.4% | bear put spread `+1 P 56 / -1 P 51.5`, +120.2% | long call `+1 C 57.5`, +173.2% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-09)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | AMD | 2026-12-09 | 2026-12-23 | 14 | 432.5/420 | 6.02 | 1.95 | 68.3% | 60.9% | 22.62% | 20275.4% |
| 2 | AMD | 2026-12-09 | 2026-12-23 | 14 | 432.5/410 | 10.17 | 6.45 | 68.3% | 60.9% | 21.14% | 14736.1% |
| 3 | AMD | 2026-12-09 | 2026-12-23 | 14 | 437.5/425 | 6.68 | 2.40 | 54.4% | 45.8% | 20.31% | 12304.9% |
| 4 | NVDA | 2026-12-09 | 2026-12-23 | 14 | 130/129 | 0.42 | 0.10 | 68.8% | 61.6% | 19.83% | 11071.3% |
| 5 | AMZN | 2026-12-09 | 2026-12-23 | 14 | 255/250 | 2.08 | 0.70 | 69.9% | 63.6% | 19.65% | 10637.5% |
| 6 | AMD | 2026-12-09 | 2026-12-23 | 14 | 420/410 | 4.15 | 1.55 | 68.3% | 60.9% | 19.50% | 10295.2% |
| 7 | NVDA | 2026-12-09 | 2026-12-23 | 14 | 130/128 | 0.82 | 0.50 | 68.8% | 61.6% | 17.31% | 6322.0% |
| 8 | XLF | 2026-12-09 | 2026-12-23 | 14 | 55.5/54.5 | 0.33 | 0.07 | 74.0% | 68.0% | 17.28% | 6274.0% |
| 9 | AMD | 2026-12-09 | 2026-12-23 | 14 | 432.5/405 | 11.42 | 7.20 | 68.3% | 60.9% | 17.05% | 5955.8% |
| 10 | AMD | 2026-12-09 | 2026-12-23 | 14 | 437.5/410 | 12.57 | 8.90 | 68.3% | 60.9% | 16.69% | 5495.4% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-09)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-22 | 580/545 | 0.37 | 0.29 | 0.07 | +0.30 | 80.7% | 99.7% | 98.6% | 98.9% | +0.8 pp | 0.21 |
| 2 | SPY | 2027-01-08 | 615/580 | 0.43 | 0.35 | 0.08 | +0.34 | 80.2% | 99.6% | 98.3% | 98.8% | +0.8 pp | 0.22 |
| 3 | SPY | 2027-01-08 | 600/545 | 0.45 | 0.39 | 0.09 | +0.35 | 79.6% | 99.7% | 98.7% | 99.2% | +0.5 pp | 0.17 |
| 4 | SPY | 2027-01-22 | 600/545 | 0.70 | 0.62 | 0.14 | +0.56 | 79.5% | 99.5% | 98.0% | 98.7% | +0.8 pp | 0.22 |
| 5 | SPY | 2027-01-08 | 615/545 | 0.66 | 0.59 | 0.13 | +0.52 | 79.4% | 99.6% | 98.3% | 99.1% | +0.5 pp | 0.19 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 78 breaches in 54,542, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 954 eligible spreads of the latest session the median annualised return is 1.7% under the risk-neutral CDF and 78.9% after calibration, against a cash rate of 3.6%.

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
