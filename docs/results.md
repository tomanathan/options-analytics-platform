# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-02 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-02 | 1,233 | 3,915 | 3,824 | 48,433 |
| AMD | 2020-01-06 | 2026-12-02 | 1,230 | 3,909 | 3,819 | 48,456 |
| AMZN | 2020-01-06 | 2026-12-02 | 1,229 | 3,904 | 3,814 | 48,148 |
| DIA | 2020-01-06 | 2026-12-02 | 1,231 | 3,923 | 3,812 | 47,817 |
| GOOGL | 2020-01-06 | 2026-12-02 | 1,224 | 3,890 | 3,800 | 48,010 |
| META | 2022-07-01 | 2026-12-02 | 864 | 2,808 | 2,717 | 34,215 |
| MSFT | 2020-01-06 | 2026-12-02 | 1,219 | 3,869 | 3,779 | 47,698 |
| NVDA | 2020-01-06 | 2026-12-02 | 1,228 | 3,892 | 3,804 | 47,595 |
| SPY | 2020-01-06 | 2026-12-02 | 1,221 | 3,921 | 3,830 | 47,563 |
| TSLA | 2021-01-04 | 2026-12-02 | 1,079 | 3,447 | 3,357 | 42,455 |
| XLF | 2020-01-06 | 2026-12-02 | 1,221 | 3,892 | 3,799 | 48,086 |

In total: 1,897,519 quotes on 542,938 contracts, in 41,370 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,120 | 97.0% | enters the calibration sample |
| `unsettled` | 1,015 | 2.5% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1276 | 0.1306 | +0.0030 |
| Log loss (nats) | 0.3949 | 0.4006 | +0.0057 |
| Expected calibration error | 0.0294 | 0.0219 | -0.0074 |

Brier change +0.0030 (95% cluster-bootstrap interval +0.0001 to +0.0062, resampling expiration dates; negative means calibration helped) over 460,943 predictions, 36,205 snapshots and 902 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 145,851 | 0.1023 | 0.1051 | 0.0170 | 0.0240 |
| 21-35d | 146,105 | 0.1283 | 0.1318 | 0.0274 | 0.0256 |
| 36-50d | 88,457 | 0.1497 | 0.1523 | 0.0375 | 0.0217 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,447 | 0.1180 | 0.1187 | 0.0430 | 0.0137 |
| AMD | 43,030 | 0.1835 | 0.1890 | 0.0307 | 0.0481 |
| AMZN | 42,786 | 0.1341 | 0.1392 | 0.0275 | 0.0284 |
| DIA | 42,422 | 0.0634 | 0.0642 | 0.0238 | 0.0169 |
| GOOGL | 42,730 | 0.1360 | 0.1368 | 0.0416 | 0.0205 |
| META | 34,215 | 0.1557 | 0.1590 | 0.0342 | 0.0222 |
| MSFT | 42,590 | 0.1188 | 0.1229 | 0.0180 | 0.0304 |
| NVDA | 42,191 | 0.1626 | 0.1632 | 0.0639 | 0.0218 |
| SPY | 42,278 | 0.0706 | 0.0720 | 0.0224 | 0.0119 |
| TSLA | 42,455 | 0.1809 | 0.1905 | 0.0092 | 0.0639 |
| XLF | 42,799 | 0.0852 | 0.0867 | 0.0224 | 0.0209 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 109,350 | 0.1310 | 0.1330 | 0.0086 | 0.0362 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 139,853 | 0.0364 | 0.0208 | 171,272 | 0.0316 | 0.0413 |
| 0.1-0.2 | 57,255 | 0.1468 | 0.1183 | 63,892 | 0.1481 | 0.1980 |
| 0.2-0.3 | 41,287 | 0.2471 | 0.2133 | 40,228 | 0.2568 | 0.2891 |
| 0.3-0.4 | 33,756 | 0.3502 | 0.3059 | 31,237 | 0.3607 | 0.4107 |
| 0.4-0.5 | 36,259 | 0.4516 | 0.4104 | 25,486 | 0.4465 | 0.4772 |
| 0.5-0.6 | 28,261 | 0.5529 | 0.5082 | 29,208 | 0.5470 | 0.5753 |
| 0.6-0.7 | 33,924 | 0.6504 | 0.6029 | 33,225 | 0.6544 | 0.6668 |
| 0.7-0.8 | 31,601 | 0.7481 | 0.6975 | 21,433 | 0.7503 | 0.7566 |
| 0.8-0.9 | 25,421 | 0.8481 | 0.8207 | 16,904 | 0.8509 | 0.8657 |
| 0.9-1.0 | 33,326 | 0.9619 | 0.9569 | 28,058 | 0.9673 | 0.9681 |

## Top 10 to enter (2026-12-02)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-02 | 2027-01-29 | 58 | 731/717 | 3.62 | 3.75 | 79.3% | 7.88% | 61.2% | 20.0% | 0.13 | 19.1% |
| 2 | SPY | 2026-12-02 | 2027-01-29 | 58 | 731/709 | 5.05 | 5.28 | 79.3% | 6.62% | 49.7% | 19.2% | 0.12 | 5.0% |
| 3 | SPY | 2026-12-02 | 2027-01-29 | 58 | 717/695 | 3.50 | 3.69 | 84.9% | 4.22% | 29.7% | 18.2% | 0.09 | -0.3% |
| 4 | SPY | 2026-12-02 | 2027-01-29 | 58 | 717/680 | 5.31 | 5.40 | 85.6% | 4.03% | 28.2% | 20.3% | 0.10 | -1.1% |
| 5 | SPY | 2026-12-02 | 2027-01-29 | 58 | 709/680 | 3.69 | 3.87 | 87.2% | 3.88% | 27.0% | 21.5% | 0.10 | -2.6% |
| 6 | SPY | 2026-12-02 | 2027-01-29 | 58 | 731/695 | 7.24 | 7.44 | 79.3% | 5.53% | 40.4% | 19.1% | 0.12 | -4.5% |
| 7 | SPY | 2026-12-02 | 2027-01-29 | 58 | 709/665 | 4.86 | 5.05 | 87.4% | 3.57% | 24.7% | 23.2% | 0.11 | -6.9% |
| 8 | SPY | 2026-12-02 | 2027-01-29 | 58 | 717/665 | 6.48 | 6.58 | 85.6% | 3.72% | 25.9% | 21.8% | 0.11 | -7.4% |
| 9 | SPY | 2026-12-02 | 2027-01-29 | 58 | 709/695 | 1.88 | 2.16 | 86.2% | 4.00% | 28.0% | 18.8% | 0.09 | -8.2% |
| 10 | SPY | 2026-12-02 | 2027-01-29 | 58 | 724/717 | 1.57 | 1.89 | 79.3% | 9.45% | 76.5% | 23.9% | 0.16 | -11.3% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-02)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2026-12-31 (29d) | long call `+1 C 370`, +387.9% | bull call spread `+1 C 355 / -1 C 365`, +118.4% | iron condor `-1 P 350 / +1 P 340 / -1 C 360 / +1 C 370`, +68.8% | iron condor `-1 P 345 / +1 P 335 / -1 C 355 / +1 C 365`, +99.0% | bear put spread `+1 P 345 / -1 P 315`, +200.9% | long strangle `+1 P 300 / +1 C 370`, +291.6% |
| AMD | 2026-12-31 (29d) | long call `+1 C 505`, +337.0% | bull call spread `+1 C 465 / -1 C 505`, +109.9% | iron condor `-1 P 455 / +1 P 410 / -1 C 505 / +1 C 550`, +64.8% | iron condor `-1 P 410 / +1 P 365 / -1 C 460 / +1 C 505`, +74.1% | bear put spread `+1 P 410 / -1 P 365`, +174.2% | long strangle `+1 P 390 / +1 C 525`, +238.8% |
| AMZN | 2026-12-31 (29d) | long call `+1 C 285`, +350.2% | bull call spread `+1 C 270 / -1 C 275`, +123.9% | iron condor `-1 P 260 / +1 P 250 / -1 C 275 / +1 C 285`, +73.7% | iron condor `-1 P 245 / +1 P 240 / -1 C 265 / +1 C 270`, +106.7% | bear put spread `+1 P 255 / -1 P 230`, +197.8% | long strangle `+1 P 225 / +1 C 295`, +293.2% |
| DIA | 2026-12-31 (29d) | long call `+1 C 528`, +366.7% | bull call spread `+1 C 513 / -1 C 528`, +66.5% | iron condor `-1 P 507 / +1 P 482 / -1 C 518 / +1 C 543`, +17.1% | bear call spread `-1 C 507 / +1 C 528`, +41.7% | bear put spread `+1 P 507 / -1 P 472`, +147.5% | long strangle `+1 P 436 / +1 C 528`, +349.1% |
| GOOGL | 2026-12-31 (29d) | bull call spread `+1 C 310 / -1 C 330`, +341.0% | bull call spread `+1 C 300 / -1 C 310`, +114.3% | iron condor `-1 P 290 / +1 P 275 / -1 C 305 / +1 C 320`, +67.3% | bear call spread `-1 C 285 / +1 C 300`, +79.7% | bear put spread `+1 P 285 / -1 P 270`, +178.1% | long strangle `+1 P 250 / +1 C 320`, +276.0% |
| META | 2026-12-31 (29d) | long call `+1 C 700`, +335.3% | bull call spread `+1 C 660 / -1 C 700`, +113.5% | iron condor `-1 P 635 / +1 P 595 / -1 C 670 / +1 C 710`, +65.2% | iron condor `-1 P 610 / +1 P 580 / -1 C 655 / +1 C 685`, +89.9% | bear put spread `+1 P 610 / -1 P 550`, +194.8% | long call `+1 C 725`, +368.7% |
| MSFT | 2026-12-31 (29d) | long call `+1 C 515`, +356.4% | bull call spread `+1 C 485 / -1 C 505`, +114.3% | iron condor `-1 P 475 / +1 P 440 / -1 C 490 / +1 C 525`, +59.4% | iron condor `-1 P 455 / +1 P 430 / -1 C 480 / +1 C 505`, +92.3% | bear put spread `+1 P 465 / -1 P 430`, +197.2% | long strangle `+1 P 415 / +1 C 525`, +314.2% |
| NVDA | 2026-12-31 (29d) | bull call spread `+1 C 170 / -1 C 180`, +359.3% | bull call spread `+1 C 155 / -1 C 160`, +127.8% | iron condor `-1 P 150 / +1 P 140 / -1 C 160 / +1 C 170`, +89.0% | iron condor `-1 P 135 / +1 P 130 / -1 C 155 / +1 C 160`, +111.4% | bear put spread `+1 P 140 / -1 P 130`, +214.6% | long strangle `+1 P 130 / +1 C 170`, +265.6% |
| SPY | 2026-12-31 (29d) | long call `+1 C 768`, +629.7% | bull call spread `+1 C 746 / -1 C 761`, +122.4% | iron condor `-1 P 731 / +1 P 724 / -1 C 761 / +1 C 768`, +70.1% | iron condor `-1 P 724 / +1 P 717 / -1 C 739 / +1 C 746`, +169.0% | bear put spread `+1 P 731 / -1 P 709`, +219.2% | long strangle `+1 P 647 / +1 C 768`, +471.4% |
| TSLA | 2026-12-31 (29d) | bull call spread `+1 C 460 / -1 C 500`, +352.1% | bull call spread `+1 C 430 / -1 C 450`, +124.4% | iron condor `-1 P 420 / +1 P 390 / -1 C 450 / +1 C 480`, +72.7% | iron condor `-1 P 400 / +1 P 380 / -1 C 430 / +1 C 450`, +102.4% | bear put spread `+1 P 400 / -1 P 360`, +207.4% | bull call spread `+1 C 490 / -1 C 530`, +380.8% |
| XLF | 2026-12-31 (29d) | long call `+1 C 58`, +167.5% | bull put spread `-1 P 58.5 / +1 P 57`, +54.6% | bull put spread `-1 P 58.5 / +1 P 55.5`, +35.2% | iron condor `-1 P 56.5 / +1 P 52.5 / -1 C 58 / +1 C 62`, +9.0% | long put `+1 P 57`, +196.9% | long strangle `+1 P 55 / +1 C 59.5`, +284.0% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-02)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | MSFT | 2026-12-02 | 2026-12-16 | 14 | 470/465 | 2.33 | 0.90 | 67.1% | 59.7% | 27.18% | 52635.3% |
| 2 | MSFT | 2026-12-02 | 2026-12-16 | 14 | 470/460 | 3.83 | 2.30 | 69.0% | 62.4% | 16.19% | 4902.5% |
| 3 | MSFT | 2026-12-02 | 2026-12-16 | 14 | 455/450 | 1.41 | 0.30 | 82.2% | 78.1% | 16.02% | 4714.5% |
| 4 | AMD | 2026-12-02 | 2026-12-16 | 14 | 455/445 | 4.75 | 0.56 | 60.3% | 53.8% | 15.46% | 4141.8% |
| 5 | AMD | 2026-12-02 | 2026-12-16 | 14 | 420/410 | 2.98 | 0.16 | 79.6% | 75.1% | 14.90% | 3635.7% |
| 6 | AMD | 2026-12-02 | 2026-12-16 | 14 | 455/430 | 10.60 | 6.25 | 63.3% | 58.7% | 13.74% | 2766.1% |
| 7 | AMD | 2026-12-02 | 2026-12-16 | 14 | 445/430 | 5.85 | 1.30 | 68.4% | 61.0% | 12.75% | 2183.3% |
| 8 | META | 2026-12-02 | 2026-12-16 | 14 | 640/625 | 6.10 | 0.60 | 63.3% | 58.7% | 12.66% | 2136.3% |
| 9 | AMD | 2026-12-02 | 2026-12-16 | 14 | 450/430 | 8.10 | 3.69 | 68.4% | 61.0% | 12.23% | 1925.1% |
| 10 | TSLA | 2026-12-02 | 2026-12-16 | 14 | 415/410 | 1.85 | 0.20 | 69.9% | 63.2% | 11.96% | 1801.0% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-02)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-15 | 590/555 | 0.28 | 0.25 | 0.05 | +0.22 | 81.5% | 99.9% | 99.0% | 99.2% | +0.6 pp | 0.17 |
| 2 | SPY | 2026-12-31 | 628/591 | 0.27 | 0.25 | 0.05 | +0.22 | 80.4% | 99.9% | 98.9% | 99.3% | +0.6 pp | 0.16 |
| 3 | SPY | 2027-01-15 | 610/555 | 0.51 | 0.49 | 0.10 | +0.41 | 80.4% | 99.7% | 98.6% | 99.1% | +0.6 pp | 0.19 |
| 4 | SPY | 2027-01-29 | 590/555 | 0.40 | 0.37 | 0.08 | +0.32 | 80.1% | 99.7% | 98.5% | 98.9% | +0.9 pp | 0.21 |
| 5 | SPY | 2026-12-31 | 647/610 | 0.41 | 0.39 | 0.08 | +0.33 | 79.8% | 99.5% | 98.2% | 98.9% | +0.7 pp | 0.21 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 76 breaches in 54,341, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 967 eligible spreads of the latest session the median annualised return is 1.1% under the risk-neutral CDF and 67.5% after calibration, against a cash rate of 3.6%.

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
