# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-10 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-10 | 1,239 | 3,936 | 3,840 | 48,641 |
| AMD | 2020-01-06 | 2026-12-10 | 1,236 | 3,931 | 3,833 | 48,631 |
| AMZN | 2020-01-06 | 2026-12-10 | 1,235 | 3,925 | 3,828 | 48,330 |
| DIA | 2020-01-06 | 2026-12-10 | 1,237 | 3,945 | 3,827 | 48,005 |
| GOOGL | 2020-01-06 | 2026-12-10 | 1,230 | 3,912 | 3,814 | 48,190 |
| META | 2022-07-01 | 2026-12-10 | 870 | 2,830 | 2,732 | 34,400 |
| MSFT | 2020-01-06 | 2026-12-10 | 1,225 | 3,891 | 3,794 | 47,880 |
| NVDA | 2020-01-06 | 2026-12-10 | 1,234 | 3,913 | 3,817 | 47,764 |
| SPY | 2020-01-06 | 2026-12-10 | 1,227 | 3,945 | 3,842 | 47,719 |
| TSLA | 2021-01-04 | 2026-12-10 | 1,085 | 3,468 | 3,371 | 42,634 |
| XLF | 2020-01-06 | 2026-12-10 | 1,227 | 3,914 | 3,814 | 48,275 |

In total: 1,908,966 quotes on 546,191 contracts, in 41,610 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,277 | 96.8% | enters the calibration sample |
| `unsettled` | 1,098 | 2.6% | the expiration is after the last priced session, so there is no outcome yet |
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

## Top 10 to enter (2026-12-10)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-10 | 2027-01-29 | 50 | 703/682 | 6.37 | 6.69 | 73.3% | 8.69% | 83.8% | 17.6% | 0.13 | 11.9% |
| 2 | SPY | 2026-12-10 | 2027-01-29 | 50 | 703/675 | 8.12 | 8.41 | 74.0% | 7.98% | 75.2% | 17.5% | 0.13 | 10.5% |
| 3 | SPY | 2026-12-10 | 2027-01-29 | 50 | 689/660 | 6.34 | 6.57 | 79.2% | 5.75% | 50.5% | 18.0% | 0.11 | 1.3% |
| 4 | SPY | 2026-12-10 | 2027-01-29 | 50 | 703/689 | 4.43 | 4.74 | 70.3% | 9.29% | 91.3% | 17.2% | 0.13 | -1.5% |
| 5 | SPY | 2026-12-10 | 2027-01-29 | 50 | 675/645 | 4.91 | 5.14 | 83.8% | 4.38% | 36.7% | 18.8% | 0.10 | -2.6% |
| 6 | SPY | 2026-12-10 | 2027-01-29 | 50 | 689/675 | 3.39 | 3.67 | 77.1% | 6.81% | 61.7% | 17.8% | 0.12 | -3.3% |
| 7 | SPY | 2026-12-10 | 2027-01-29 | 50 | 696/675 | 5.57 | 5.87 | 74.2% | 7.30% | 67.3% | 17.6% | 0.12 | -3.4% |
| 8 | SPY | 2026-12-10 | 2027-01-29 | 50 | 703/660 | 11.07 | 11.31 | 74.0% | 6.79% | 61.5% | 17.7% | 0.12 | -4.0% |
| 9 | SPY | 2026-12-10 | 2027-01-29 | 50 | 675/635 | 6.07 | 6.27 | 84.1% | 4.18% | 34.8% | 19.9% | 0.10 | -4.9% |
| 10 | SPY | 2026-12-10 | 2027-01-29 | 50 | 696/682 | 3.82 | 4.15 | 74.0% | 7.97% | 75.1% | 17.8% | 0.13 | -5.3% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-10)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-08 (29d) | long call `+1 C 370`, +378.3% | bull call spread `+1 C 350 / -1 C 360`, +106.2% | iron condor `-1 P 340 / +1 P 330 / -1 C 360 / +1 C 370`, +65.4% | iron condor `-1 P 330 / +1 P 320 / -1 C 345 / +1 C 355`, +105.2% | bear put spread `+1 P 335 / -1 P 315`, +201.8% | long call `+1 C 370`, +460.3% |
| AMD | 2027-01-08 (29d) | long call `+1 C 480`, +356.9% | bull call spread `+1 C 420 / -1 C 460`, +100.0% | iron condor `-1 P 395 / +1 P 355 / -1 C 450 / +1 C 490`, +62.3% | iron condor `-1 P 355 / +1 P 325 / -1 C 410 / +1 C 440`, +85.3% | long put `+1 P 375`, +194.6% | long strangle `+1 P 355 / +1 C 460`, +220.3% |
| AMZN | 2027-01-08 (29d) | long call `+1 C 275`, +331.0% | bull call spread `+1 C 255 / -1 C 265`, +117.2% | iron condor `-1 P 245 / +1 P 235 / -1 C 265 / +1 C 275`, +65.4% | iron condor `-1 P 235 / +1 P 225 / -1 C 250 / +1 C 260`, +107.0% | bear put spread `+1 P 240 / -1 P 225`, +191.8% | long call `+1 C 280`, +376.1% |
| DIA | 2027-01-08 (29d) | long call `+1 C 521`, +468.6% | bull call spread `+1 C 487 / -1 C 521`, +70.6% | bull put spread `-1 P 501 / +1 P 470`, +23.9% | iron condor `-1 P 475 / +1 P 450 / -1 C 496 / +1 C 521`, +40.5% | bear put spread `+1 P 487 / -1 P 440`, +169.6% | long strangle `+1 P 420 / +1 C 521`, +259.0% |
| GOOGL | 2027-01-08 (29d) | bull call spread `+1 C 295 / -1 C 315`, +322.6% | bull call spread `+1 C 275 / -1 C 290`, +115.7% | iron condor `-1 P 270 / +1 P 250 / -1 C 280 / +1 C 300`, +66.0% | iron condor `-1 P 255 / +1 P 245 / -1 C 275 / +1 C 285`, +93.4% | bear put spread `+1 P 260 / -1 P 240`, +199.6% | long strangle `+1 P 240 / +1 C 305`, +259.9% |
| META | 2027-01-08 (29d) | long call `+1 C 700`, +344.1% | bull call spread `+1 C 660 / -1 C 700`, +116.6% | iron condor `-1 P 645 / +1 P 585 / -1 C 670 / +1 C 730`, +70.6% | iron condor `-1 P 595 / +1 P 570 / -1 C 650 / +1 C 675`, +105.0% | bear put spread `+1 P 610 / -1 P 550`, +192.6% | long call `+1 C 745`, +398.4% |
| MSFT | 2027-01-08 (29d) | long call `+1 C 470`, +332.7% | bull call spread `+1 C 440 / -1 C 470`, +85.9% | iron condor `-1 P 440 / +1 P 415 / -1 C 470 / +1 C 495`, +55.8% | iron condor `-1 P 415 / +1 P 385 / -1 C 445 / +1 C 475`, +62.8% | bear put spread `+1 P 415 / -1 P 375`, +191.1% | long strangle `+1 P 385 / +1 C 495`, +191.5% |
| NVDA | 2027-01-08 (29d) | long call `+1 C 145`, +341.8% | bull call spread `+1 C 130 / -1 C 140`, +116.5% | iron condor `-1 P 120 / +1 P 110 / -1 C 135 / +1 C 145`, +79.0% | iron condor `-1 P 110 / +1 P 105 / -1 C 130 / +1 C 135`, +84.0% | bear put spread `+1 P 115 / -1 P 105`, +200.1% | long strangle `+1 P 110 / +1 C 140`, +226.5% |
| SPY | 2027-01-08 (29d) | long call `+1 C 746`, +556.9% | bull call spread `+1 C 718 / -1 C 732`, +128.2% | iron condor `-1 P 703 / +1 P 689 / -1 C 732 / +1 C 746`, +82.1% | iron condor `-1 P 689 / +1 P 675 / -1 C 711 / +1 C 725`, +143.5% | bear put spread `+1 P 696 / -1 P 660`, +213.6% | long call `+1 C 746`, +657.2% |
| TSLA | 2027-01-08 (29d) | bull call spread `+1 C 385 / -1 C 415`, +333.7% | bull call spread `+1 C 355 / -1 C 385`, +121.9% | iron condor `-1 P 345 / +1 P 315 / -1 C 370 / +1 C 400`, +75.4% | iron condor `-1 P 320 / +1 P 295 / -1 C 350 / +1 C 375`, +103.0% | bear put spread `+1 P 320 / -1 P 295`, +202.2% | bull call spread `+1 C 410 / -1 C 435`, +385.4% |
| XLF | 2027-01-08 (29d) | long call `+1 C 56.5`, +254.4% | bull call spread `+1 C 55 / -1 C 57`, +87.9% | iron condor `-1 P 54 / +1 P 53 / -1 C 57 / +1 C 58`, +40.8% | iron condor `-1 P 53 / +1 P 51.5 / -1 C 55 / +1 C 56.5`, +50.4% | long put `+1 P 53`, +244.0% | long strangle `+1 P 50.5 / +1 C 58`, +310.3% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-10)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | MSFT | 2026-12-10 | 2026-12-24 | 14 | 437.5/432.5 | 2.85 | 0.55 | 67.0% | 59.7% | 52.12% | 5622746.6% |
| 2 | MSFT | 2026-12-10 | 2026-12-24 | 14 | 437.5/427.5 | 4.52 | 2.05 | 69.0% | 62.1% | 25.88% | 40236.9% |
| 3 | GOOGL | 2026-12-10 | 2026-12-24 | 14 | 260/255 | 1.80 | 0.90 | 79.5% | 74.0% | 24.92% | 32978.2% |
| 4 | NVDA | 2026-12-10 | 2026-12-24 | 14 | 124/123 | 0.53 | 0.20 | 58.6% | 51.7% | 24.82% | 32281.4% |
| 5 | MSFT | 2026-12-10 | 2026-12-24 | 14 | 437.5/425 | 5.25 | 3.45 | 69.9% | 63.2% | 21.11% | 14646.0% |
| 6 | TSLA | 2026-12-10 | 2026-12-24 | 14 | 347.5/345 | 1.28 | 0.30 | 57.0% | 50.7% | 18.63% | 8504.8% |
| 7 | NVDA | 2026-12-10 | 2026-12-24 | 14 | 124/122 | 0.95 | 0.65 | 60.2% | 54.2% | 15.36% | 4051.6% |
| 8 | AMD | 2026-12-10 | 2026-12-24 | 14 | 400/395 | 2.25 | 0.15 | 63.1% | 58.5% | 14.95% | 3683.7% |
| 9 | NVDA | 2026-12-10 | 2026-12-24 | 14 | 124/121 | 1.35 | 1.05 | 60.5% | 56.6% | 13.47% | 2594.5% |
| 10 | MSFT | 2026-12-10 | 2026-12-24 | 14 | 437.5/415 | 7.72 | 6.20 | 73.4% | 66.7% | 13.23% | 2450.3% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-10)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-24 | 600/565 | 0.33 | 0.31 | 0.06 | +0.27 | 80.9% | 99.7% | 98.6% | 99.1% | +0.7 pp | 0.19 |
| 2 | DIA | 2026-12-24 | 430/395 | 0.29 | 0.15 | 0.06 | +0.23 | 79.9% | 99.7% | 98.6% | 99.2% | +0.5 pp | 0.17 |
| 3 | SPY | 2027-01-08 | 565/530 | 0.44 | 0.41 | 0.09 | +0.35 | 79.8% | 99.7% | 98.4% | 98.7% | +1.0 pp | 0.21 |
| 4 | DIA | 2026-12-24 | 440/395 | 0.46 | 0.32 | 0.10 | +0.36 | 79.0% | 99.5% | 97.9% | 99.0% | +0.5 pp | 0.20 |
| 5 | DIA | 2026-12-24 | 440/405 | 0.39 | 0.24 | 0.08 | +0.30 | 79.0% | 99.5% | 97.9% | 98.9% | +0.6 pp | 0.21 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 78 breaches in 54,542, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,162 eligible spreads of the latest session the median annualised return is 1.1% under the risk-neutral CDF and 83.8% after calibration, against a cash rate of 3.6%.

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
