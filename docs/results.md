# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-11 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-11 | 1,240 | 3,940 | 3,848 | 48,745 |
| AMD | 2020-01-06 | 2026-12-11 | 1,237 | 3,935 | 3,843 | 48,749 |
| AMZN | 2020-01-06 | 2026-12-11 | 1,236 | 3,929 | 3,838 | 48,460 |
| DIA | 2020-01-06 | 2026-12-11 | 1,238 | 3,949 | 3,839 | 48,154 |
| GOOGL | 2020-01-06 | 2026-12-11 | 1,231 | 3,916 | 3,823 | 48,302 |
| META | 2022-07-01 | 2026-12-11 | 871 | 2,834 | 2,741 | 34,513 |
| MSFT | 2020-01-06 | 2026-12-11 | 1,226 | 3,895 | 3,803 | 47,994 |
| NVDA | 2020-01-06 | 2026-12-11 | 1,235 | 3,917 | 3,827 | 47,894 |
| SPY | 2020-01-06 | 2026-12-11 | 1,228 | 3,949 | 3,851 | 47,836 |
| TSLA | 2021-01-04 | 2026-12-11 | 1,086 | 3,472 | 3,380 | 42,750 |
| XLF | 2020-01-06 | 2026-12-11 | 1,228 | 3,918 | 3,823 | 48,382 |

In total: 1,911,127 quotes on 546,800 contracts, in 41,654 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,381 | 96.9% | enters the calibration sample |
| `unsettled` | 1,038 | 2.5% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1279 | 0.1310 | +0.0031 |
| Log loss (nats) | 0.3955 | 0.4016 | +0.0061 |
| Expected calibration error | 0.0282 | 0.0231 | -0.0051 |

Brier change +0.0031 (95% cluster-bootstrap interval -0.0001 to +0.0062, resampling expiration dates; negative means calibration helped) over 464,246 predictions, 36,466 snapshots and 907 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 146,710 | 0.1024 | 0.1052 | 0.0168 | 0.0242 |
| 21-35d | 147,507 | 0.1287 | 0.1324 | 0.0254 | 0.0273 |
| 36-50d | 89,499 | 0.1501 | 0.1529 | 0.0349 | 0.0239 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,759 | 0.1176 | 0.1184 | 0.0424 | 0.0136 |
| AMD | 43,323 | 0.1838 | 0.1894 | 0.0289 | 0.0492 |
| AMZN | 43,098 | 0.1338 | 0.1389 | 0.0274 | 0.0285 |
| DIA | 42,759 | 0.0636 | 0.0645 | 0.0230 | 0.0175 |
| GOOGL | 43,022 | 0.1359 | 0.1368 | 0.0405 | 0.0205 |
| META | 34,513 | 0.1555 | 0.1586 | 0.0355 | 0.0211 |
| MSFT | 42,886 | 0.1202 | 0.1246 | 0.0151 | 0.0336 |
| NVDA | 42,490 | 0.1643 | 0.1653 | 0.0597 | 0.0237 |
| SPY | 42,551 | 0.0709 | 0.0723 | 0.0216 | 0.0125 |
| TSLA | 42,750 | 0.1809 | 0.1904 | 0.0091 | 0.0641 |
| XLF | 43,095 | 0.0852 | 0.0867 | 0.0219 | 0.0215 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 112,653 | 0.1319 | 0.1344 | 0.0059 | 0.0404 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,784 | 0.0364 | 0.0211 | 172,373 | 0.0316 | 0.0416 |
| 0.1-0.2 | 57,714 | 0.1468 | 0.1198 | 64,438 | 0.1482 | 0.1997 |
| 0.2-0.3 | 41,608 | 0.2471 | 0.2155 | 40,521 | 0.2569 | 0.2908 |
| 0.3-0.4 | 34,012 | 0.3502 | 0.3076 | 31,493 | 0.3607 | 0.4130 |
| 0.4-0.5 | 36,511 | 0.4516 | 0.4124 | 25,661 | 0.4465 | 0.4787 |
| 0.5-0.6 | 28,478 | 0.5529 | 0.5098 | 29,454 | 0.5470 | 0.5775 |
| 0.6-0.7 | 34,192 | 0.6504 | 0.6050 | 33,499 | 0.6543 | 0.6686 |
| 0.7-0.8 | 31,835 | 0.7481 | 0.6990 | 21,547 | 0.7503 | 0.7576 |
| 0.8-0.9 | 25,575 | 0.8481 | 0.8216 | 17,022 | 0.8509 | 0.8665 |
| 0.9-1.0 | 33,537 | 0.9619 | 0.9572 | 28,238 | 0.9673 | 0.9683 |

## Top 10 to enter (2026-12-11)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-11 | 2027-01-29 | 49 | 705/684 | 6.29 | 6.45 | 73.2% | 8.05% | 78.0% | 17.1% | 0.13 | 13.7% |
| 2 | SPY | 2026-12-11 | 2027-01-29 | 49 | 691/677 | 3.29 | 3.42 | 79.3% | 5.99% | 54.2% | 17.1% | 0.11 | 9.8% |
| 3 | SPY | 2026-12-11 | 2027-01-29 | 49 | 705/677 | 7.88 | 8.03 | 73.9% | 7.19% | 67.8% | 16.7% | 0.12 | 8.2% |
| 4 | SPY | 2026-12-11 | 2027-01-29 | 49 | 691/684 | 1.70 | 1.83 | 79.1% | 7.14% | 67.2% | 18.8% | 0.12 | 7.7% |
| 5 | SPY | 2026-12-11 | 2027-01-29 | 49 | 705/691 | 4.46 | 4.61 | 70.2% | 8.55% | 84.3% | 16.4% | 0.13 | 5.2% |
| 6 | SPY | 2026-12-11 | 2027-01-29 | 49 | 698/691 | 2.01 | 2.15 | 73.9% | 7.74% | 74.3% | 16.4% | 0.12 | 3.3% |
| 7 | SPY | 2026-12-11 | 2027-01-29 | 49 | 698/684 | 3.84 | 3.98 | 73.9% | 7.43% | 70.6% | 17.5% | 0.12 | 1.8% |
| 8 | SPY | 2026-12-11 | 2027-01-29 | 49 | 705/698 | 2.30 | 2.46 | 69.7% | 9.42% | 95.5% | 16.5% | 0.13 | 1.4% |
| 9 | SPY | 2026-12-11 | 2027-01-29 | 49 | 677/665 | 2.12 | 2.24 | 83.6% | 4.93% | 43.1% | 19.4% | 0.10 | 1.3% |
| 10 | SPY | 2026-12-11 | 2027-01-29 | 49 | 691/665 | 5.53 | 5.66 | 79.5% | 5.48% | 48.8% | 18.0% | 0.11 | 1.2% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-11)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-08 (28d) | long call `+1 C 360`, +346.6% | bull call spread `+1 C 345 / -1 C 360`, +104.1% | iron condor `-1 P 335 / +1 P 325 / -1 C 350 / +1 C 360`, +62.4% | iron condor `-1 P 330 / +1 P 320 / -1 C 340 / +1 C 350`, +108.4% | bear put spread `+1 P 335 / -1 P 305`, +202.1% | long strangle `+1 P 295 / +1 C 365`, +258.4% |
| AMD | 2027-01-08 (28d) | long call `+1 C 525`, +422.8% | bull call spread `+1 C 430 / -1 C 460`, +104.2% | iron condor `-1 P 420 / +1 P 380 / -1 C 455 / +1 C 495`, +60.9% | iron condor `-1 P 370 / +1 P 345 / -1 C 430 / +1 C 455`, +82.9% | bear put spread `+1 P 385 / -1 P 345`, +191.5% | long strangle `+1 P 370 / +1 C 475`, +236.4% |
| AMZN | 2027-01-08 (28d) | long call `+1 C 275`, +354.6% | bull call spread `+1 C 255 / -1 C 275`, +113.9% | iron condor `-1 P 250 / +1 P 235 / -1 C 260 / +1 C 275`, +68.5% | iron condor `-1 P 240 / +1 P 225 / -1 C 255 / +1 C 270`, +93.6% | bear put spread `+1 P 240 / -1 P 225`, +204.9% | long call `+1 C 280`, +393.7% |
| DIA | 2027-01-08 (28d) | long call `+1 C 510`, +361.6% | bull call spread `+1 C 495 / -1 C 510`, +75.3% | iron condor `-1 P 490 / +1 P 475 / -1 C 505 / +1 C 520`, +34.1% | iron condor `-1 P 475 / +1 P 460 / -1 C 495 / +1 C 510`, +51.7% | bear put spread `+1 P 490 / -1 P 450`, +166.4% | long strangle `+1 P 430 / +1 C 510`, +242.5% |
| GOOGL | 2027-01-08 (28d) | bull call spread `+1 C 300 / -1 C 315`, +342.7% | bull call spread `+1 C 270 / -1 C 280`, +105.5% | iron condor `-1 P 265 / +1 P 245 / -1 C 280 / +1 C 300`, +56.7% | iron condor `-1 P 245 / +1 P 235 / -1 C 270 / +1 C 280`, +89.4% | bear put spread `+1 P 260 / -1 P 235`, +172.0% | bull call spread `+1 C 300 / -1 C 315`, +376.4% |
| META | 2027-01-08 (28d) | long call `+1 C 755`, +355.3% | bull call spread `+1 C 700 / -1 C 730`, +125.9% | iron condor `-1 P 685 / +1 P 645 / -1 C 715 / +1 C 755`, +76.1% | iron condor `-1 P 630 / +1 P 600 / -1 C 700 / +1 C 730`, +95.9% | bear put spread `+1 P 660 / -1 P 600`, +206.1% | long call `+1 C 790`, +420.4% |
| MSFT | 2027-01-08 (28d) | long call `+1 C 465`, +322.8% | bull call spread `+1 C 445 / -1 C 475`, +120.1% | iron condor `-1 P 430 / +1 P 405 / -1 C 460 / +1 C 485`, +56.0% | iron condor `-1 P 420 / +1 P 395 / -1 C 440 / +1 C 465`, +83.1% | bear put spread `+1 P 425 / -1 P 385`, +182.2% | long strangle `+1 P 375 / +1 C 485`, +252.1% |
| NVDA | 2027-01-08 (28d) | bull call spread `+1 C 145 / -1 C 155`, +340.8% | bull call spread `+1 C 130 / -1 C 140`, +116.3% | iron condor `-1 P 125 / +1 P 115 / -1 C 135 / +1 C 145`, +77.5% | iron condor `-1 P 110 / +1 P 105 / -1 C 130 / +1 C 135`, +96.1% | bear put spread `+1 P 120 / -1 P 110`, +201.3% | long strangle `+1 P 110 / +1 C 145`, +249.5% |
| SPY | 2027-01-08 (28d) | long call `+1 C 748`, +661.8% | bull call spread `+1 C 719 / -1 C 734`, +127.9% | iron condor `-1 P 705 / +1 P 691 / -1 C 734 / +1 C 748`, +81.0% | iron condor `-1 P 705 / +1 P 691 / -1 C 712 / +1 C 726`, +121.6% | bear put spread `+1 P 691 / -1 P 665`, +221.7% | long strangle `+1 P 600 / +1 C 748`, +399.0% |
| TSLA | 2027-01-08 (28d) | bull call spread `+1 C 395 / -1 C 420`, +345.4% | bull call spread `+1 C 360 / -1 C 375`, +126.2% | iron condor `-1 P 345 / +1 P 320 / -1 C 370 / +1 C 395`, +81.7% | iron condor `-1 P 320 / +1 P 305 / -1 C 350 / +1 C 365`, +118.8% | bear put spread `+1 P 330 / -1 P 305`, +194.3% | long call `+1 C 410`, +361.3% |
| XLF | 2027-01-08 (28d) | long call `+1 C 56`, +96.2% | bull call spread `+1 C 53 / -1 C 57.5`, +54.9% | bull call spread `+1 C 53 / -1 C 56`, +53.0% | bull put spread `-1 P 52 / +1 P 48`, +4.7% | long put `+1 P 53`, +353.0% | long strangle `+1 P 48 / +1 C 56`, +379.0% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-11)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | AMD | 2026-12-11 | 2026-12-24 | 13 | 420/415 | 2.52 | 0.25 | 56.1% | 50.3% | 15.93% | 6245.7% |
| 2 | MSFT | 2026-12-11 | 2026-12-24 | 13 | 435/430 | 2.18 | 0.85 | 60.3% | 56.7% | 14.05% | 3911.1% |
| 3 | AMD | 2026-12-11 | 2026-12-24 | 13 | 402.5/395 | 2.65 | 0.45 | 73.2% | 66.2% | 13.69% | 3569.5% |
| 4 | META | 2026-12-11 | 2026-12-24 | 13 | 672.5/667.5 | 1.97 | 0.90 | 68.1% | 60.9% | 13.58% | 3467.3% |
| 5 | GOOGL | 2026-12-11 | 2026-12-24 | 13 | 265/262.5 | 0.98 | 0.10 | 68.7% | 61.3% | 13.22% | 3169.8% |
| 6 | AMD | 2026-12-11 | 2026-12-24 | 13 | 420/407.5 | 5.93 | 3.60 | 60.0% | 54.2% | 13.12% | 3089.6% |
| 7 | DIA | 2026-12-11 | 2026-12-24 | 13 | 490/485 | 1.85 | 0.40 | 68.9% | 62.6% | 11.74% | 2156.7% |
| 8 | AMD | 2026-12-11 | 2026-12-24 | 13 | 412.5/395 | 6.63 | 4.35 | 69.7% | 64.1% | 11.72% | 2143.7% |
| 9 | AMD | 2026-12-11 | 2026-12-24 | 13 | 415/407.5 | 3.41 | 0.90 | 60.0% | 54.5% | 11.43% | 1987.2% |
| 10 | AMD | 2026-12-11 | 2026-12-24 | 13 | 420/395 | 10.15 | 8.05 | 60.0% | 54.9% | 11.26% | 1898.2% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-11)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | DIA | 2027-01-22 | 405/370 | 0.30 | 0.16 | 0.06 | +0.25 | 81.7% | 99.7% | 98.7% | 99.1% | +0.6 pp | 0.19 |
| 2 | DIA | 2027-01-22 | 415/370 | 0.45 | 0.31 | 0.09 | +0.36 | 81.0% | 99.6% | 98.3% | 99.0% | +0.6 pp | 0.20 |
| 3 | DIA | 2027-01-22 | 415/390 | 0.29 | 0.16 | 0.06 | +0.23 | 80.5% | 99.6% | 98.2% | 98.8% | +0.8 pp | 0.22 |
| 4 | SPY | 2027-01-08 | 580/530 | 0.42 | 0.40 | 0.08 | +0.34 | 80.1% | 99.7% | 98.7% | 99.2% | +0.6 pp | 0.18 |
| 5 | SPY | 2027-01-08 | 565/530 | 0.26 | 0.23 | 0.05 | +0.20 | 80.1% | 99.9% | 99.0% | 99.3% | +0.6 pp | 0.15 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 78 breaches in 54,664, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,347 eligible spreads of the latest session the median annualised return is 1.5% under the risk-neutral CDF and 75.0% after calibration, against a cash rate of 3.6%.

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
