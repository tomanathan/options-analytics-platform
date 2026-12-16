# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-14 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-14 | 1,241 | 3,944 | 3,849 | 48,757 |
| AMD | 2020-01-06 | 2026-12-14 | 1,238 | 3,939 | 3,843 | 48,749 |
| AMZN | 2020-01-06 | 2026-12-14 | 1,237 | 3,933 | 3,839 | 48,473 |
| DIA | 2020-01-06 | 2026-12-14 | 1,239 | 3,953 | 3,839 | 48,154 |
| GOOGL | 2020-01-06 | 2026-12-14 | 1,232 | 3,920 | 3,825 | 48,328 |
| META | 2022-07-01 | 2026-12-14 | 872 | 2,838 | 2,742 | 34,522 |
| MSFT | 2020-01-06 | 2026-12-14 | 1,227 | 3,899 | 3,804 | 48,004 |
| NVDA | 2020-01-06 | 2026-12-14 | 1,236 | 3,921 | 3,828 | 47,907 |
| SPY | 2020-01-06 | 2026-12-14 | 1,229 | 3,953 | 3,852 | 47,843 |
| TSLA | 2021-01-04 | 2026-12-14 | 1,087 | 3,476 | 3,381 | 42,760 |
| XLF | 2020-01-06 | 2026-12-14 | 1,229 | 3,922 | 3,824 | 48,395 |

In total: 1,913,173 quotes on 547,376 contracts, in 41,698 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,391 | 96.9% | enters the calibration sample |
| `unsettled` | 1,072 | 2.6% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1279 | 0.1310 | +0.0031 |
| Log loss (nats) | 0.3956 | 0.4017 | +0.0061 |
| Expected calibration error | 0.0281 | 0.0232 | -0.0050 |

Brier change +0.0031 (95% cluster-bootstrap interval +0.0007 to +0.0063, resampling expiration dates; negative means calibration helped) over 464,359 predictions, 36,476 snapshots and 908 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 146,823 | 0.1025 | 0.1053 | 0.0165 | 0.0244 |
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
| SPY | 42,558 | 0.0709 | 0.0724 | 0.0215 | 0.0125 |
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
| 2026 | 112,766 | 0.1319 | 0.1345 | 0.0058 | 0.0406 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,824 | 0.0364 | 0.0211 | 172,416 | 0.0316 | 0.0417 |
| 0.1-0.2 | 57,726 | 0.1468 | 0.1200 | 64,455 | 0.1482 | 0.1999 |
| 0.2-0.3 | 41,616 | 0.2471 | 0.2156 | 40,527 | 0.2569 | 0.2909 |
| 0.3-0.4 | 34,019 | 0.3502 | 0.3077 | 31,501 | 0.3607 | 0.4131 |
| 0.4-0.5 | 36,519 | 0.4516 | 0.4125 | 25,665 | 0.4465 | 0.4787 |
| 0.5-0.6 | 28,482 | 0.5529 | 0.5099 | 29,458 | 0.5470 | 0.5775 |
| 0.6-0.7 | 34,197 | 0.6504 | 0.6050 | 33,509 | 0.6543 | 0.6687 |
| 0.7-0.8 | 31,844 | 0.7481 | 0.6991 | 21,549 | 0.7503 | 0.7576 |
| 0.8-0.9 | 25,582 | 0.8481 | 0.8217 | 17,029 | 0.8509 | 0.8665 |
| 0.9-1.0 | 33,550 | 0.9619 | 0.9572 | 28,250 | 0.9673 | 0.9683 |

## Top 10 to enter (2026-12-14)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-14 | 2027-01-29 | 46 | 697/677 | 5.98 | 6.18 | 73.9% | 7.88% | 82.6% | 16.7% | 0.12 | 17.1% |
| 2 | SPY | 2026-12-14 | 2027-01-29 | 46 | 697/670 | 7.61 | 7.80 | 73.9% | 7.06% | 71.8% | 16.3% | 0.12 | 7.9% |
| 3 | SPY | 2026-12-14 | 2027-01-29 | 46 | 697/683 | 4.13 | 4.46 | 73.9% | 7.96% | 83.6% | 16.1% | 0.12 | 6.2% |
| 4 | SPY | 2026-12-14 | 2027-01-29 | 46 | 670/640 | 4.63 | 4.77 | 85.4% | 4.00% | 36.5% | 18.8% | 0.09 | 1.9% |
| 5 | SPY | 2026-12-14 | 2027-01-29 | 46 | 670/630 | 5.64 | 5.77 | 85.4% | 3.82% | 34.6% | 20.0% | 0.10 | -3.6% |
| 6 | SPY | 2026-12-14 | 2027-01-29 | 46 | 677/640 | 6.25 | 6.39 | 81.9% | 4.16% | 38.2% | 17.8% | 0.10 | -7.2% |
| 7 | SPY | 2026-12-14 | 2027-01-29 | 46 | 690/677 | 3.53 | 3.86 | 73.9% | 7.41% | 76.4% | 16.5% | 0.12 | -7.6% |
| 8 | SPY | 2026-12-14 | 2027-01-29 | 46 | 677/630 | 7.26 | 7.40 | 83.1% | 3.97% | 36.2% | 18.9% | 0.10 | -7.9% |
| 9 | SPY | 2026-12-14 | 2027-01-29 | 46 | 690/670 | 5.16 | 5.48 | 74.1% | 6.50% | 64.8% | 16.0% | 0.11 | -8.5% |
| 10 | SPY | 2026-12-14 | 2027-01-29 | 46 | 670/655 | 2.40 | 2.66 | 83.6% | 4.28% | 39.5% | 17.8% | 0.09 | -9.7% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-14)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-22 (39d) | long call `+1 C 360`, +364.6% | bull call spread `+1 C 340 / -1 C 360`, +98.1% | iron condor `-1 P 330 / +1 P 320 / -1 C 355 / +1 C 365`, +49.8% | iron condor `-1 P 325 / +1 P 305 / -1 C 335 / +1 C 355`, +81.6% | bear put spread `+1 P 330 / -1 P 300`, +186.0% | long strangle `+1 P 305 / +1 C 365`, +239.5% |
| AMD | 2027-01-22 (39d) | long call `+1 C 510`, +324.9% | bull put spread `-1 P 440 / +1 P 400`, +91.8% | iron condor `-1 P 395 / +1 P 355 / -1 C 470 / +1 C 510`, +73.8% | iron condor `-1 P 355 / +1 P 325 / -1 C 410 / +1 C 440`, +90.2% | long put `+1 P 370`, +208.5% | long put `+1 P 310`, +265.1% |
| AMZN | 2027-01-22 (39d) | long call `+1 C 280`, +332.2% | bull call spread `+1 C 255 / -1 C 280`, +107.2% | iron condor `-1 P 250 / +1 P 230 / -1 C 265 / +1 C 285`, +59.3% | iron condor `-1 P 230 / +1 P 215 / -1 C 255 / +1 C 270`, +91.9% | bear put spread `+1 P 230 / -1 P 205`, +193.9% | long strangle `+1 P 230 / +1 C 285`, +246.0% |
| DIA | 2027-01-22 (39d) | long call `+1 C 505`, +328.0% | bull call spread `+1 C 490 / -1 C 505`, +79.4% | iron condor `-1 P 485 / +1 P 445 / -1 C 505 / +1 C 545`, +25.4% | iron condor `-1 P 470 / +1 P 455 / -1 C 490 / +1 C 505`, +52.9% | bear put spread `+1 P 480 / -1 P 435`, +170.5% | long strangle `+1 P 415 / +1 C 514`, +211.1% |
| GOOGL | 2027-01-22 (39d) | long call `+1 C 295`, +293.3% | bull put spread `-1 P 295 / +1 P 270`, +105.7% | iron condor `-1 P 265 / +1 P 245 / -1 C 295 / +1 C 315`, +44.9% | iron condor `-1 P 255 / +1 P 235 / -1 C 270 / +1 C 290`, +58.4% | long put `+1 P 260`, +161.3% | long call `+1 C 315`, +338.5% |
| META | 2027-01-22 (39d) | long call `+1 C 740`, +352.4% | bull call spread `+1 C 665 / -1 C 725`, +107.1% | iron condor `-1 P 655 / +1 P 605 / -1 C 710 / +1 C 760`, +73.7% | iron condor `-1 P 595 / +1 P 560 / -1 C 665 / +1 C 700`, +104.2% | bear put spread `+1 P 620 / -1 P 560`, +201.7% | long strangle `+1 P 575 / +1 C 740`, +269.2% |
| MSFT | 2027-01-22 (39d) | long call `+1 C 470`, +333.1% | bull call spread `+1 C 435 / -1 C 470`, +114.7% | iron condor `-1 P 425 / +1 P 400 / -1 C 455 / +1 C 480`, +61.7% | iron condor `-1 P 400 / +1 P 375 / -1 C 430 / +1 C 455`, +105.8% | bear put spread `+1 P 410 / -1 P 375`, +189.5% | long strangle `+1 P 375 / +1 C 480`, +264.7% |
| NVDA | 2027-01-22 (39d) | bull call spread `+1 C 145 / -1 C 150`, +345.7% | bull call spread `+1 C 130 / -1 C 135`, +124.4% | iron condor `-1 P 120 / +1 P 110 / -1 C 135 / +1 C 145`, +78.2% | iron condor `-1 P 105 / +1 P 100 / -1 C 125 / +1 C 130`, +117.5% | bear put spread `+1 P 115 / -1 P 105`, +204.4% | long call `+1 C 150`, +373.6% |
| SPY | 2027-01-22 (39d) | long call `+1 C 739`, +480.8% | bull call spread `+1 C 718 / -1 C 725`, +135.9% | iron condor `-1 P 697 / +1 P 683 / -1 C 725 / +1 C 739`, +90.3% | iron condor `-1 P 697 / +1 P 683 / -1 C 704 / +1 C 718`, +153.5% | bear put spread `+1 P 690 / -1 P 655`, +222.7% | long strangle `+1 P 595 / +1 C 739`, +272.7% |
| TSLA | 2027-01-22 (39d) | long call `+1 C 400`, +340.9% | bull call spread `+1 C 370 / -1 C 400`, +110.8% | iron condor `-1 P 350 / +1 P 325 / -1 C 390 / +1 C 415`, +68.8% | iron condor `-1 P 335 / +1 P 310 / -1 C 365 / +1 C 390`, +94.3% | bear put spread `+1 P 340 / -1 P 310`, +197.8% | long strangle `+1 P 310 / +1 C 415`, +256.4% |
| XLF | 2027-01-22 (39d) | long call `+1 C 54.5`, +222.9% | bull call spread `+1 C 52.5 / -1 C 57`, +57.1% | iron condor `-1 P 53.5 / +1 P 50.5 / -1 C 54 / +1 C 57`, +28.5% | iron condor `-1 P 52 / +1 P 49 / -1 C 54 / +1 C 57`, +50.8% | bear put spread `+1 P 52 / -1 P 48`, +141.8% | long strangle `+1 P 52 / +1 C 57`, +200.0% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-14)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | NVDA | 2026-12-14 | 2026-12-31 | 17 | 120/119 | 0.43 | 0.25 | 68.8% | 62.2% | 21.28% | 6192.1% |
| 2 | MSFT | 2026-12-14 | 2026-12-28 | 14 | 415/410 | 1.75 | 0.10 | 74.1% | 69.4% | 15.98% | 4669.4% |
| 3 | AMD | 2026-12-14 | 2027-01-22 | 39 | 395/390 | 3.00 | 1.00 | 60.0% | 54.7% | 50.49% | 4484.3% |
| 4 | GOOGL | 2026-12-14 | 2027-01-08 | 25 | 265/260 | 2.50 | 0.95 | 60.0% | 56.1% | 23.88% | 2179.2% |
| 5 | AAPL | 2026-12-14 | 2026-12-28 | 14 | 325/320 | 1.52 | 0.30 | 75.2% | 71.2% | 11.60% | 1649.0% |
| 6 | TSLA | 2026-12-14 | 2026-12-28 | 14 | 350/340 | 2.90 | 1.35 | 79.1% | 72.7% | 11.51% | 1613.6% |
| 7 | TSLA | 2026-12-14 | 2026-12-28 | 14 | 350/335 | 4.32 | 2.65 | 79.1% | 72.7% | 11.24% | 1507.5% |
| 8 | MSFT | 2026-12-14 | 2026-12-28 | 14 | 425/420 | 2.05 | 0.80 | 62.9% | 58.6% | 10.67% | 1305.1% |
| 9 | MSFT | 2026-12-14 | 2027-01-08 | 25 | 425/420 | 2.18 | 0.40 | 66.9% | 59.9% | 19.67% | 1275.8% |
| 10 | AMD | 2026-12-14 | 2026-12-28 | 14 | 400/390 | 4.15 | 1.00 | 61.9% | 57.4% | 10.04% | 1111.3% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-14)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-01-08 | 560/525 | 0.26 | 0.24 | 0.05 | +0.21 | 80.1% | 99.9% | 99.0% | 99.3% | +0.6 pp | 0.16 |
| 2 | SPY | 2026-12-31 | 593/560 | 0.27 | 0.25 | 0.05 | +0.21 | 80.1% | 99.7% | 98.8% | 99.2% | +0.5 pp | 0.17 |
| 3 | SPY | 2027-01-08 | 575/525 | 0.43 | 0.41 | 0.09 | +0.34 | 80.1% | 99.7% | 98.7% | 99.1% | +0.6 pp | 0.18 |
| 4 | SPY | 2026-12-31 | 610/575 | 0.41 | 0.39 | 0.09 | +0.33 | 79.3% | 99.5% | 98.0% | 98.8% | +0.7 pp | 0.21 |
| 5 | SPY | 2026-12-31 | 610/560 | 0.51 | 0.49 | 0.11 | +0.40 | 78.8% | 99.5% | 98.0% | 99.0% | +0.5 pp | 0.20 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 54,682, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,201 eligible spreads of the latest session the median annualised return is 1.2% under the risk-neutral CDF and 69.4% after calibration, against a cash rate of 3.6%.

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
