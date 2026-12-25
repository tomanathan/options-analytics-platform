# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-24 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-24 | 1,249 | 3,976 | 3,892 | 49,310 |
| AMD | 2020-01-06 | 2026-12-24 | 1,246 | 3,971 | 3,886 | 49,287 |
| AMZN | 2020-01-06 | 2026-12-24 | 1,245 | 3,965 | 3,882 | 49,032 |
| DIA | 2020-01-06 | 2026-12-24 | 1,247 | 3,985 | 3,878 | 48,661 |
| GOOGL | 2020-01-06 | 2026-12-24 | 1,240 | 3,952 | 3,867 | 48,870 |
| META | 2022-07-01 | 2026-12-24 | 880 | 2,870 | 2,785 | 35,060 |
| MSFT | 2020-01-06 | 2026-12-24 | 1,235 | 3,931 | 3,847 | 48,545 |
| NVDA | 2020-01-06 | 2026-12-24 | 1,244 | 3,953 | 3,869 | 48,440 |
| SPY | 2020-01-06 | 2026-12-24 | 1,237 | 3,985 | 3,888 | 48,305 |
| TSLA | 2021-01-04 | 2026-12-24 | 1,095 | 3,508 | 3,424 | 43,298 |
| XLF | 2020-01-06 | 2026-12-24 | 1,237 | 3,954 | 3,863 | 48,896 |

In total: 1,930,233 quotes on 551,906 contracts, in 42,050 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,846 | 97.1% | enters the calibration sample |
| `unsettled` | 969 | 2.3% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1282 | 0.1313 | +0.0032 |
| Log loss (nats) | 0.3962 | 0.4025 | +0.0063 |
| Expected calibration error | 0.0273 | 0.0240 | -0.0033 |

Brier change +0.0032 (95% cluster-bootstrap interval +0.0004 to +0.0062, resampling expiration dates; negative means calibration helped) over 470,171 predictions, 36,931 snapshots and 914 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 147,983 | 0.1027 | 0.1054 | 0.0168 | 0.0241 |
| 21-35d | 148,651 | 0.1286 | 0.1323 | 0.0257 | 0.0270 |
| 36-50d | 91,317 | 0.1503 | 0.1532 | 0.0331 | 0.0253 |
| >50d | 82,220 | 0.1487 | 0.1521 | 0.0434 | 0.0200 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 44,324 | 0.1172 | 0.1182 | 0.0408 | 0.0139 |
| AMD | 43,861 | 0.1836 | 0.1891 | 0.0297 | 0.0482 |
| AMZN | 43,670 | 0.1334 | 0.1383 | 0.0289 | 0.0273 |
| DIA | 43,266 | 0.0638 | 0.0648 | 0.0220 | 0.0189 |
| GOOGL | 43,590 | 0.1362 | 0.1373 | 0.0386 | 0.0205 |
| META | 35,060 | 0.1558 | 0.1583 | 0.0396 | 0.0203 |
| MSFT | 43,437 | 0.1218 | 0.1266 | 0.0142 | 0.0379 |
| NVDA | 43,036 | 0.1662 | 0.1679 | 0.0543 | 0.0262 |
| SPY | 43,020 | 0.0711 | 0.0727 | 0.0206 | 0.0134 |
| TSLA | 43,298 | 0.1804 | 0.1897 | 0.0095 | 0.0627 |
| XLF | 43,609 | 0.0851 | 0.0867 | 0.0210 | 0.0226 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 118,578 | 0.1328 | 0.1356 | 0.0055 | 0.0430 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 142,230 | 0.0364 | 0.0212 | 174,089 | 0.0316 | 0.0418 |
| 0.1-0.2 | 58,577 | 0.1468 | 0.1214 | 65,552 | 0.1482 | 0.2009 |
| 0.2-0.3 | 42,278 | 0.2471 | 0.2167 | 41,150 | 0.2569 | 0.2915 |
| 0.3-0.4 | 34,523 | 0.3502 | 0.3083 | 31,990 | 0.3608 | 0.4148 |
| 0.4-0.5 | 37,026 | 0.4515 | 0.4140 | 26,065 | 0.4466 | 0.4801 |
| 0.5-0.6 | 28,956 | 0.5529 | 0.5118 | 29,932 | 0.5469 | 0.5795 |
| 0.6-0.7 | 34,697 | 0.6504 | 0.6068 | 33,997 | 0.6543 | 0.6705 |
| 0.7-0.8 | 32,250 | 0.7481 | 0.7004 | 21,740 | 0.7504 | 0.7588 |
| 0.8-0.9 | 25,807 | 0.8481 | 0.8225 | 17,158 | 0.8509 | 0.8669 |
| 0.9-1.0 | 33,827 | 0.9619 | 0.9575 | 28,498 | 0.9673 | 0.9686 |

## Top 10 to enter (2026-12-24)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | MSFT | 2026-12-24 | 2027-02-19 | 57 | 465/430 | 11.80 | 12.61 | 73.1% | 9.78% | 81.8% | 16.4% | 0.14 | 24.0% |
| 2 | GOOGL | 2026-12-24 | 2027-02-19 | 57 | 290/270 | 7.05 | 7.40 | 69.6% | 9.34% | 77.1% | 15.0% | 0.13 | 16.6% |
| 3 | MSFT | 2026-12-24 | 2027-02-19 | 57 | 465/420 | 14.25 | 15.00 | 73.1% | 8.64% | 70.0% | 16.2% | 0.13 | 15.5% |
| 4 | META | 2026-12-24 | 2027-02-19 | 57 | 730/680 | 17.86 | 18.55 | 68.0% | 8.90% | 72.6% | 14.1% | 0.12 | 12.4% |
| 5 | META | 2026-12-24 | 2027-02-19 | 57 | 735/665 | 24.20 | 24.90 | 68.6% | 8.66% | 70.2% | 14.7% | 0.13 | 10.9% |
| 6 | META | 2026-12-24 | 2027-02-19 | 57 | 735/680 | 20.11 | 20.86 | 66.7% | 9.12% | 74.8% | 14.0% | 0.12 | 10.1% |
| 7 | MSFT | 2026-12-24 | 2027-02-19 | 57 | 460/430 | 9.50 | 10.35 | 73.1% | 9.80% | 82.0% | 17.6% | 0.14 | 9.5% |
| 8 | META | 2026-12-24 | 2027-02-19 | 57 | 730/665 | 21.95 | 22.59 | 68.8% | 8.47% | 68.3% | 14.9% | 0.12 | 7.8% |
| 9 | GOOGL | 2026-12-24 | 2027-02-19 | 57 | 290/265 | 8.30 | 8.65 | 69.6% | 8.49% | 68.5% | 15.0% | 0.12 | 7.1% |
| 10 | MSFT | 2026-12-24 | 2027-02-19 | 57 | 460/440 | 6.50 | 7.39 | 73.1% | 11.05% | 95.6% | 17.9% | 0.15 | 5.5% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-24)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-29 (36d) | long call `+1 C 365`, +345.6% | bull call spread `+1 C 350 / -1 C 365`, +95.7% | iron condor `-1 P 345 / +1 P 330 / -1 C 360 / +1 C 375`, +60.4% | iron condor `-1 P 330 / +1 P 320 / -1 C 350 / +1 C 360`, +90.0% | bear put spread `+1 P 340 / -1 P 310`, +195.3% | long call `+1 C 375`, +438.4% |
| AMD | 2027-01-22 (29d) | long call `+1 C 540`, +318.9% | bull call spread `+1 C 495 / -1 C 540`, +100.3% | iron condor `-1 P 460 / +1 P 420 / -1 C 500 / +1 C 540`, +62.3% | iron condor `-1 P 420 / +1 P 395 / -1 C 485 / +1 C 510`, +81.2% | long put `+1 P 460`, +192.1% | long call `+1 C 565`, +312.6% |
| AMZN | 2027-01-29 (36d) | long call `+1 C 300`, +349.0% | bull call spread `+1 C 275 / -1 C 290`, +108.6% | iron condor `-1 P 270 / +1 P 260 / -1 C 290 / +1 C 300`, +73.4% | iron condor `-1 P 260 / +1 P 250 / -1 C 275 / +1 C 285`, +116.6% | bear put spread `+1 P 265 / -1 P 245`, +212.9% | long strangle `+1 P 235 / +1 C 300`, +275.2% |
| DIA | 2027-01-22 (29d) | long call `+1 C 515`, +334.1% | bull call spread `+1 C 505 / -1 C 515`, +73.6% | iron condor `-1 P 499 / +1 P 484 / -1 C 510 / +1 C 525`, +26.1% | iron condor `-1 P 494 / +1 P 484 / -1 C 505 / +1 C 515`, +65.9% | bear put spread `+1 P 494 / -1 P 474`, +178.7% | long call `+1 C 525`, +350.4% |
| GOOGL | 2027-01-22 (29d) | long call `+1 C 310`, +349.3% | bull call spread `+1 C 295 / -1 C 305`, +119.8% | iron condor `-1 P 290 / +1 P 275 / -1 C 305 / +1 C 320`, +71.3% | iron condor `-1 P 280 / +1 P 270 / -1 C 295 / +1 C 305`, +90.4% | bear put spread `+1 P 280 / -1 P 255`, +200.1% | long strangle `+1 P 250 / +1 C 320`, +302.2% |
| META | 2027-01-22 (29d) | long call `+1 C 795`, +359.5% | bull call spread `+1 C 750 / -1 C 780`, +116.5% | iron condor `-1 P 735 / +1 P 705 / -1 C 765 / +1 C 795`, +71.1% | iron condor `-1 P 695 / +1 P 680 / -1 C 745 / +1 C 760`, +92.6% | bear put spread `+1 P 715 / -1 P 645`, +208.3% | long call `+1 C 810`, +414.9% |
| MSFT | 2027-01-29 (36d) | long call `+1 C 505`, +325.4% | bull call spread `+1 C 475 / -1 C 505`, +108.4% | iron condor `-1 P 465 / +1 P 420 / -1 C 480 / +1 C 525`, +63.1% | iron condor `-1 P 420 / +1 P 395 / -1 C 470 / +1 C 495`, +84.7% | bear put spread `+1 P 440 / -1 P 395`, +207.9% | long call `+1 C 535`, +372.4% |
| NVDA | 2027-01-29 (36d) | bull call spread `+1 C 160 / -1 C 170`, +355.0% | bull call spread `+1 C 145 / -1 C 155`, +122.6% | iron condor `-1 P 140 / +1 P 130 / -1 C 150 / +1 C 160`, +83.2% | iron condor `-1 P 130 / +1 P 125 / -1 C 145 / +1 C 150`, +91.5% | bear put spread `+1 P 130 / -1 P 120`, +210.9% | bull call spread `+1 C 165 / -1 C 175`, +362.7% |
| SPY | 2027-01-29 (36d) | long call `+1 C 770`, +577.2% | bull call spread `+1 C 748 / -1 C 762`, +121.9% | iron condor `-1 P 740 / +1 P 733 / -1 C 755 / +1 C 762`, +77.3% | iron condor `-1 P 725 / +1 P 718 / -1 C 748 / +1 C 755`, +137.9% | bear put spread `+1 P 733 / -1 P 696`, +218.2% | long call `+1 C 770`, +663.6% |
| TSLA | 2027-01-22 (29d) | bull call spread `+1 C 425 / -1 C 460`, +353.1% | bull call spread `+1 C 400 / -1 C 410`, +124.0% | iron condor `-1 P 390 / +1 P 370 / -1 C 405 / +1 C 425`, +79.6% | iron condor `-1 P 370 / +1 P 360 / -1 C 395 / +1 C 405`, +126.4% | bear put spread `+1 P 380 / -1 P 345`, +214.2% | bull call spread `+1 C 445 / -1 C 470`, +399.7% |
| XLF | 2027-01-22 (29d) | long call `+1 C 58`, +446.5% | bull call spread `+1 C 56 / -1 C 58`, +78.1% | iron condor `-1 P 56 / +1 P 54.5 / -1 C 58 / +1 C 59.5`, +23.1% | bear call spread `-1 C 55.5 / +1 C 57`, +57.4% | long put `+1 P 55.5`, +159.7% | long call `+1 C 59.5`, +1013.9% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-24)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | AMD | 2026-12-24 | 2027-01-06 | 13 | 480/472.5 | 4.73 | 0.35 | 59.9% | 53.2% | 43.66% | 2617603.4% |
| 2 | AMD | 2026-12-24 | 2027-01-06 | 13 | 480/467.5 | 7.00 | 2.80 | 59.9% | 54.4% | 28.44% | 112666.4% |
| 3 | AMD | 2026-12-24 | 2027-01-06 | 13 | 480/462.5 | 8.55 | 4.60 | 59.9% | 54.4% | 19.59% | 15087.1% |
| 4 | TSLA | 2026-12-24 | 2027-01-06 | 13 | 390/385 | 2.12 | 1.05 | 62.6% | 58.0% | 14.55% | 4435.2% |
| 5 | AMD | 2026-12-24 | 2027-01-06 | 13 | 480/452.5 | 11.45 | 7.75 | 62.6% | 58.6% | 14.48% | 4359.3% |
| 6 | TSLA | 2026-12-24 | 2027-01-06 | 13 | 392.5/385 | 3.25 | 2.35 | 62.6% | 58.0% | 14.35% | 4216.4% |
| 7 | TSLA | 2026-12-24 | 2027-01-06 | 13 | 392.5/390 | 1.12 | 0.25 | 62.6% | 58.0% | 13.93% | 3791.3% |
| 8 | AMD | 2026-12-24 | 2027-01-22 | 29 | 480/475 | 2.88 | 0.15 | 54.9% | 48.9% | 30.12% | 2648.2% |
| 9 | TSLA | 2026-12-24 | 2027-01-06 | 13 | 392.5/382.5 | 3.90 | 3.20 | 62.6% | 58.0% | 11.40% | 1972.7% |
| 10 | AAPL | 2026-12-24 | 2027-01-06 | 13 | 345/342.5 | 1.09 | 0.40 | 59.9% | 55.9% | 10.70% | 1634.9% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-24)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2027-02-19 | 590/555 | 0.29 | 0.28 | 0.05 | +0.24 | 82.4% | 99.8% | 98.9% | 99.2% | +0.6 pp | 0.18 |
| 2 | AMZN | 2027-01-29 | 225/205 | 0.30 | 0.22 | 0.06 | +0.25 | 81.1% | 99.5% | 97.9% | 98.5% | +1.0 pp | 0.24 |
| 3 | META | 2027-01-22 | 590/555 | 0.39 | 0.21 | 0.08 | +0.31 | 80.6% | 99.6% | 98.3% | 98.9% | +0.7 pp | 0.21 |
| 4 | SPY | 2027-02-19 | 610/555 | 0.55 | 0.53 | 0.11 | +0.44 | 80.4% | 99.7% | 98.4% | 99.0% | +0.7 pp | 0.20 |
| 5 | SPY | 2027-01-29 | 650/610 | 0.42 | 0.40 | 0.09 | +0.34 | 79.9% | 99.6% | 98.2% | 98.9% | +0.7 pp | 0.20 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 79 breaches in 55,063, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,309 eligible spreads of the latest session the median annualised return is 1.0% under the risk-neutral CDF and 57.1% after calibration, against a cash rate of 3.6%.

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
