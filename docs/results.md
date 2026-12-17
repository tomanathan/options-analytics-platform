# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-16 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-16 | 1,243 | 3,952 | 3,852 | 48,794 |
| AMD | 2020-01-06 | 2026-12-16 | 1,240 | 3,947 | 3,846 | 48,781 |
| AMZN | 2020-01-06 | 2026-12-16 | 1,239 | 3,941 | 3,840 | 48,486 |
| DIA | 2020-01-06 | 2026-12-16 | 1,241 | 3,961 | 3,839 | 48,154 |
| GOOGL | 2020-01-06 | 2026-12-16 | 1,234 | 3,928 | 3,827 | 48,354 |
| META | 2022-07-01 | 2026-12-16 | 874 | 2,846 | 2,744 | 34,538 |
| MSFT | 2020-01-06 | 2026-12-16 | 1,229 | 3,907 | 3,807 | 48,035 |
| NVDA | 2020-01-06 | 2026-12-16 | 1,238 | 3,929 | 3,829 | 47,920 |
| SPY | 2020-01-06 | 2026-12-16 | 1,231 | 3,961 | 3,854 | 47,863 |
| TSLA | 2021-01-04 | 2026-12-16 | 1,089 | 3,484 | 3,384 | 42,793 |
| XLF | 2020-01-06 | 2026-12-16 | 1,231 | 3,930 | 3,826 | 48,417 |

In total: 1,917,444 quotes on 549,074 contracts, in 41,786 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,413 | 96.7% | enters the calibration sample |
| `unsettled` | 1,138 | 2.7% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1279 | 0.1311 | +0.0031 |
| Log loss (nats) | 0.3957 | 0.4018 | +0.0062 |
| Expected calibration error | 0.0280 | 0.0233 | -0.0047 |

Brier change +0.0031 (95% cluster-bootstrap interval +0.0003 to +0.0061, resampling expiration dates; negative means calibration helped) over 464,602 predictions, 36,498 snapshots and 910 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 147,066 | 0.1027 | 0.1055 | 0.0161 | 0.0248 |
| 21-35d | 147,507 | 0.1287 | 0.1324 | 0.0254 | 0.0273 |
| 36-50d | 89,499 | 0.1501 | 0.1529 | 0.0349 | 0.0239 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,808 | 0.1176 | 0.1185 | 0.0421 | 0.0138 |
| AMD | 43,355 | 0.1837 | 0.1894 | 0.0289 | 0.0492 |
| AMZN | 43,124 | 0.1338 | 0.1389 | 0.0273 | 0.0286 |
| DIA | 42,759 | 0.0636 | 0.0645 | 0.0230 | 0.0175 |
| GOOGL | 43,074 | 0.1360 | 0.1369 | 0.0401 | 0.0206 |
| META | 34,538 | 0.1554 | 0.1585 | 0.0356 | 0.0209 |
| MSFT | 42,927 | 0.1204 | 0.1248 | 0.0149 | 0.0340 |
| NVDA | 42,516 | 0.1644 | 0.1655 | 0.0593 | 0.0239 |
| SPY | 42,578 | 0.0710 | 0.0724 | 0.0214 | 0.0125 |
| TSLA | 42,793 | 0.1810 | 0.1906 | 0.0088 | 0.0645 |
| XLF | 43,130 | 0.0853 | 0.0867 | 0.0218 | 0.0215 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 113,009 | 0.1321 | 0.1347 | 0.0056 | 0.0411 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,905 | 0.0364 | 0.0212 | 172,509 | 0.0316 | 0.0417 |
| 0.1-0.2 | 57,758 | 0.1468 | 0.1203 | 64,495 | 0.1482 | 0.2002 |
| 0.2-0.3 | 41,637 | 0.2471 | 0.2158 | 40,547 | 0.2569 | 0.2911 |
| 0.3-0.4 | 34,039 | 0.3502 | 0.3079 | 31,516 | 0.3607 | 0.4133 |
| 0.4-0.5 | 36,535 | 0.4516 | 0.4127 | 25,670 | 0.4465 | 0.4788 |
| 0.5-0.6 | 28,490 | 0.5529 | 0.5100 | 29,473 | 0.5470 | 0.5776 |
| 0.6-0.7 | 34,211 | 0.6504 | 0.6051 | 33,521 | 0.6543 | 0.6688 |
| 0.7-0.8 | 31,854 | 0.7481 | 0.6992 | 21,558 | 0.7503 | 0.7577 |
| 0.8-0.9 | 25,599 | 0.8481 | 0.8218 | 17,039 | 0.8509 | 0.8666 |
| 0.9-1.0 | 33,574 | 0.9619 | 0.9573 | 28,274 | 0.9673 | 0.9683 |

## Top 10 to enter (2026-12-16)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-16 | 2027-02-19 | 65 | 695/670 | 7.60 | 7.82 | 73.2% | 8.68% | 59.6% | 17.7% | 0.13 | 11.4% |
| 2 | SPY | 2026-12-16 | 2027-02-19 | 65 | 690/680 | 3.06 | 3.27 | 73.2% | 8.90% | 61.4% | 17.0% | 0.13 | 6.8% |
| 3 | SPY | 2026-12-16 | 2027-02-19 | 65 | 690/670 | 5.76 | 5.97 | 73.9% | 8.27% | 56.3% | 18.0% | 0.13 | 6.6% |
| 4 | SPY | 2026-12-16 | 2027-02-19 | 65 | 680/655 | 5.76 | 5.90 | 79.1% | 6.05% | 39.0% | 17.5% | 0.11 | 5.8% |
| 5 | SPY | 2026-12-16 | 2027-02-19 | 65 | 680/670 | 2.57 | 2.70 | 76.9% | 7.70% | 51.6% | 19.2% | 0.13 | 5.2% |
| 6 | SPY | 2026-12-16 | 2027-02-19 | 65 | 690/675 | 4.42 | 4.66 | 73.2% | 8.35% | 56.9% | 17.2% | 0.13 | 4.4% |
| 7 | SPY | 2026-12-16 | 2027-02-19 | 65 | 695/680 | 4.90 | 5.12 | 69.7% | 9.40% | 65.6% | 16.9% | 0.13 | 3.9% |
| 8 | SPY | 2026-12-16 | 2027-02-19 | 65 | 695/655 | 10.79 | 11.02 | 73.9% | 7.19% | 47.7% | 17.2% | 0.12 | 1.0% |
| 9 | SPY | 2026-12-16 | 2027-02-19 | 65 | 675/655 | 4.36 | 4.52 | 79.3% | 5.75% | 36.9% | 17.5% | 0.11 | 1.0% |
| 10 | SPY | 2026-12-16 | 2027-02-19 | 65 | 695/675 | 6.26 | 6.50 | 69.9% | 8.85% | 61.0% | 17.0% | 0.13 | -0.3% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-16)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-15 (30d) | long call `+1 C 355`, +380.9% | bull call spread `+1 C 335 / -1 C 340`, +123.4% | iron condor `-1 P 325 / +1 P 315 / -1 C 335 / +1 C 345`, +70.6% | iron condor `-1 P 315 / +1 P 305 / -1 C 330 / +1 C 340`, +110.8% | bear put spread `+1 P 320 / -1 P 300`, +210.4% | long strangle `+1 P 280 / +1 C 355`, +307.0% |
| AMD | 2027-01-15 (30d) | long call `+1 C 550`, +391.7% | bull call spread `+1 C 460 / -1 C 500`, +122.7% | iron condor `-1 P 430 / +1 P 400 / -1 C 500 / +1 C 530`, +78.8% | iron condor `-1 P 400 / +1 P 360 / -1 C 460 / +1 C 500`, +116.4% | bear put spread `+1 P 400 / -1 P 360`, +209.2% | long strangle `+1 P 390 / +1 C 520`, +272.8% |
| AMZN | 2027-01-15 (30d) | bull call spread `+1 C 275 / -1 C 300`, +360.7% | bull call spread `+1 C 255 / -1 C 265`, +128.7% | iron condor `-1 P 250 / +1 P 235 / -1 C 260 / +1 C 275`, +84.1% | iron condor `-1 P 230 / +1 P 225 / -1 C 255 / +1 C 260`, +110.9% | bear put spread `+1 P 240 / -1 P 215`, +210.2% | long call `+1 C 280`, +411.8% |
| DIA | 2027-01-15 (30d) | long call `+1 C 500`, +412.7% | bull call spread `+1 C 480 / -1 C 500`, +89.7% | iron condor `-1 P 475 / +1 P 460 / -1 C 495 / +1 C 510`, +39.4% | iron condor `-1 P 465 / +1 P 450 / -1 C 480 / +1 C 495`, +76.5% | bear put spread `+1 P 475 / -1 P 440`, +184.3% | long call `+1 C 500`, +402.6% |
| GOOGL | 2027-01-15 (30d) | bull call spread `+1 C 300 / -1 C 315`, +357.9% | bull call spread `+1 C 270 / -1 C 280`, +130.3% | iron condor `-1 P 265 / +1 P 250 / -1 C 280 / +1 C 295`, +86.8% | iron condor `-1 P 250 / +1 P 240 / -1 C 270 / +1 C 280`, +114.6% | bear put spread `+1 P 250 / -1 P 225`, +214.1% | long strangle `+1 P 235 / +1 C 300`, +279.5% |
| META | 2027-01-15 (30d) | long call `+1 C 745`, +352.3% | bull call spread `+1 C 685 / -1 C 720`, +126.7% | iron condor `-1 P 665 / +1 P 625 / -1 C 690 / +1 C 730`, +79.9% | iron condor `-1 P 635 / +1 P 595 / -1 C 680 / +1 C 720`, +121.8% | bear put spread `+1 P 650 / -1 P 610`, +212.7% | long strangle `+1 P 595 / +1 C 765`, +274.5% |
| MSFT | 2027-01-15 (30d) | long call `+1 C 450`, +328.0% | bull call spread `+1 C 435 / -1 C 450`, +107.8% | iron condor `-1 P 420 / +1 P 395 / -1 C 450 / +1 C 475`, +73.1% | iron condor `-1 P 395 / +1 P 380 / -1 C 425 / +1 C 440`, +95.1% | bear put spread `+1 P 405 / -1 P 370`, +203.1% | long call `+1 C 475`, +388.1% |
| NVDA | 2027-01-15 (30d) | bull call spread `+1 C 140 / -1 C 145`, +377.3% | bull put spread `-1 P 135 / +1 P 125`, +129.3% | iron condor `-1 P 120 / +1 P 110 / -1 C 130 / +1 C 140`, +88.8% | iron condor `-1 P 110 / +1 P 105 / -1 C 125 / +1 C 130`, +125.4% | bear put spread `+1 P 115 / -1 P 105`, +223.1% | long strangle `+1 P 105 / +1 C 140`, +265.9% |
| SPY | 2027-01-15 (30d) | long call `+1 C 738`, +548.5% | bull call spread `+1 C 710 / -1 C 717`, +137.4% | iron condor `-1 P 696 / +1 P 682 / -1 C 710 / +1 C 724`, +90.9% | iron condor `-1 P 682 / +1 P 675 / -1 C 703 / +1 C 710`, +157.9% | bear put spread `+1 P 682 / -1 P 655`, +221.9% | long strangle `+1 P 610 / +1 C 738`, +332.9% |
| TSLA | 2027-01-15 (30d) | bull call spread `+1 C 400 / -1 C 435`, +355.5% | bull put spread `-1 P 400 / +1 P 370`, +126.4% | iron condor `-1 P 360 / +1 P 335 / -1 C 385 / +1 C 410`, +80.1% | iron condor `-1 P 340 / +1 P 320 / -1 C 365 / +1 C 385`, +115.3% | bear put spread `+1 P 335 / -1 P 300`, +202.2% | long strangle `+1 P 310 / +1 C 410`, +255.4% |
| XLF | 2027-01-15 (30d) | long call `+1 C 56`, +612.8% | bull call spread `+1 C 53 / -1 C 56`, +97.4% | iron condor `-1 P 53 / +1 P 51 / -1 C 55 / +1 C 57`, +55.8% | bear call spread `-1 C 53 / +1 C 55`, +51.0% | bear put spread `+1 P 53 / -1 P 50`, +188.4% | long call `+1 C 57`, +1018.8% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-16)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | NVDA | 2026-12-16 | 2026-12-30 | 14 | 116/113 | 1.20 | 0.22 | 75.0% | 70.6% | 27.82% | 60065.6% |
| 2 | NVDA | 2026-12-16 | 2026-12-30 | 14 | 120/118 | 0.82 | 0.35 | 73.2% | 66.6% | 25.22% | 35108.5% |
| 3 | NVDA | 2026-12-16 | 2026-12-30 | 14 | 116/111 | 1.60 | 0.69 | 75.2% | 70.9% | 16.80% | 5636.4% |
| 4 | GOOGL | 2026-12-16 | 2026-12-30 | 14 | 260/255 | 1.85 | 0.95 | 73.2% | 66.6% | 16.67% | 5466.2% |
| 5 | NVDA | 2026-12-16 | 2026-12-30 | 14 | 122/118 | 1.57 | 0.75 | 73.2% | 66.6% | 14.60% | 3390.0% |
| 6 | NVDA | 2026-12-16 | 2026-12-30 | 14 | 123/121 | 0.97 | 0.20 | 58.5% | 51.2% | 13.87% | 2855.8% |
| 7 | MSFT | 2026-12-16 | 2026-12-30 | 14 | 410/405 | 1.70 | 0.35 | 73.9% | 67.9% | 13.43% | 2573.2% |
| 8 | META | 2026-12-16 | 2027-01-29 | 44 | 670/660 | 5.93 | 1.80 | 60.0% | 54.7% | 48.30% | 2529.0% |
| 9 | AMD | 2026-12-16 | 2026-12-30 | 14 | 450/440 | 4.51 | 1.21 | 61.9% | 57.3% | 12.84% | 2231.5% |
| 10 | AMD | 2026-12-16 | 2026-12-30 | 14 | 450/437.5 | 5.62 | 1.65 | 61.9% | 57.3% | 12.73% | 2172.0% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-16)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-15 | 555/520 | 0.27 | 0.25 | 0.05 | +0.21 | 80.5% | 99.9% | 99.0% | 99.2% | +0.6 pp | 0.16 |
| 2 | SPY | 2027-01-15 | 575/520 | 0.49 | 0.48 | 0.10 | +0.40 | 80.2% | 99.7% | 98.5% | 99.1% | +0.6 pp | 0.18 |
| 3 | SPY | 2027-01-29 | 555/520 | 0.42 | 0.40 | 0.08 | +0.34 | 79.9% | 99.7% | 98.3% | 98.8% | +0.9 pp | 0.21 |
| 4 | DIA | 2027-01-15 | 420/385 | 0.40 | 0.23 | 0.08 | +0.32 | 79.0% | 99.3% | 97.8% | 98.9% | +0.5 pp | 0.21 |
| 5 | SPY | 2026-12-31 | 609/575 | 0.26 | 0.25 | 0.06 | +0.20 | 78.6% | 99.7% | 98.7% | 99.2% | +0.5 pp | 0.16 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 54,717, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,392 eligible spreads of the latest session the median annualised return is 1.4% under the risk-neutral CDF and 62.8% after calibration, against a cash rate of 3.6%.

## Caveats

- **Correlated samples.** Each snapshot contributes up to 13 nested targets, on average 37.8 snapshots share an expiration, and the market moves together on an expiration date. The interval above resamples expiration dates for that reason.
- **Sparse chains and zero bids.** Only quotes with a positive bid and an ask at or above the bid are used; 6 snapshots with fewer than 4 usable puts are excluded and counted above.
- **Tail extrapolation.** Targets outside the strikes of a CDF are never predicted, and a spread whose long strike lies below the lowest knot is ineligible. Share of snapshots with a flagged tail: left tail uncovered 12.0%, right tail uncovered 15.1%.
- **Splits and unadjusted closes.** Closes are as traded. 214 snapshots whose window contains a daily move beyond 0.4 in log terms are excluded.
- **Ticker reuse.** 0 snapshots predate the current company behind a reused symbol.
- **Hindsight in the universe.** The watchlist is today's large caps, which biases the realised downside frequency low and makes the calibrated map optimistic. This is the most important caveat here.
- **Prices.** Mids are indicative end-of-day values, so credits are mid credits; the natural credit is shown and must be positive. Quote and close times can differ. American-style puts carry an early-exercise premium that slightly overstates P(S < K) deep in the money, and the risk-free rate is the constant 4.5%.
- **Coverage gaps.** The vendor history misses some sessions, which affects sampling, not labels. One pooled map serves every underlying and expiry; the segment tables show the differences.
- **Derived data only.** This report holds derived statistics and a few derived spread rows, never raw vendor quotes.
