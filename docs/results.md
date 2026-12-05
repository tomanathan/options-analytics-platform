# Results

Source: the `gold` schema of the DuckDB file built by dbt; spreads are scored as of the 2026-12-04 session.

## Data coverage

| Underlying | First session | Last session | Sessions | Chain snapshots | Settled snapshots | Predictions |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AAPL | 2020-01-06 | 2026-12-04 | 1,235 | 3,923 | 3,837 | 48,602 |
| AMD | 2020-01-06 | 2026-12-04 | 1,232 | 3,917 | 3,830 | 48,592 |
| AMZN | 2020-01-06 | 2026-12-04 | 1,231 | 3,912 | 3,825 | 48,291 |
| DIA | 2020-01-06 | 2026-12-04 | 1,233 | 3,931 | 3,827 | 48,005 |
| GOOGL | 2020-01-06 | 2026-12-04 | 1,226 | 3,898 | 3,811 | 48,151 |
| META | 2022-07-01 | 2026-12-04 | 866 | 2,816 | 2,729 | 34,363 |
| MSFT | 2020-01-06 | 2026-12-04 | 1,221 | 3,877 | 3,791 | 47,850 |
| NVDA | 2020-01-06 | 2026-12-04 | 1,230 | 3,900 | 3,814 | 47,725 |
| SPY | 2020-01-06 | 2026-12-04 | 1,223 | 3,929 | 3,840 | 47,693 |
| TSLA | 2021-01-04 | 2026-12-04 | 1,081 | 3,454 | 3,368 | 42,596 |
| XLF | 2020-01-06 | 2026-12-04 | 1,223 | 3,900 | 3,811 | 48,236 |

In total: 1,901,752 quotes on 543,872 contracts, in 41,457 chain snapshots (an underlying, a trade date and an expiration).

## Snapshot exclusions

Every chain snapshot is classified; only `ok` snapshots produce predictions. Snapshot exclusions are counted here. Row-level filters (crossed quotes, inconsistent OHLC bars, staging filters) are logged by the loaders and are not counted in this report.

| Status | Snapshots | Share | Meaning |
| --- | ---: | ---: | --- |
| `ok` | 40,248 | 97.1% | enters the calibration sample |
| `unsettled` | 974 | 2.3% | the expiration is after the last priced session, so there is no outcome yet |
| `too_few_puts` | 6 | 0.0% | fewer than 4 usable puts (a positive bid and an ask at or above the bid) |
| `no_close` | 15 | 0.0% | no official close of the underlying on the trade date |
| `split_in_window` | 214 | 0.5% | a split between the trade date and settlement (closes are unadjusted) |

## Calibration: risk-neutral vs calibrated

Each year's map is fitted only on predictions that had expired before 1 January of that year and applied to that year's predictions (walk-forward, refit annually); years before 2021 are burn-in and the metrics use out-of-sample rows only.

| Metric | Risk-neutral | Calibrated | Change |
| --- | ---: | ---: | ---: |
| Brier score | 0.1277 | 0.1307 | +0.0030 |
| Log loss (nats) | 0.3951 | 0.4009 | +0.0059 |
| Expected calibration error | 0.0289 | 0.0224 | -0.0065 |

Brier change +0.0030 (95% cluster-bootstrap interval +0.0001 to +0.0063, resampling expiration dates; negative means calibration helped) over 462,571 predictions, 36,333 snapshots and 903 expiration clusters. Predictions that resolve on the same date share one market move, so the effective sample is closer to the number of clusters than to the number of predictions.

### By days to expiration

| DTE bucket | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| <=20d | 146,111 | 0.1023 | 0.1050 | 0.0171 | 0.0239 |
| 21-35d | 146,793 | 0.1283 | 0.1319 | 0.0268 | 0.0261 |
| 36-50d | 89,137 | 0.1499 | 0.1526 | 0.0359 | 0.0231 |
| >50d | 80,530 | 0.1480 | 0.1510 | 0.0474 | 0.0173 |

### By underlying

| Underlying | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| AAPL | 43,616 | 0.1178 | 0.1185 | 0.0428 | 0.0135 |
| AMD | 43,166 | 0.1836 | 0.1891 | 0.0300 | 0.0485 |
| AMZN | 42,929 | 0.1340 | 0.1391 | 0.0275 | 0.0284 |
| DIA | 42,610 | 0.0634 | 0.0642 | 0.0236 | 0.0172 |
| GOOGL | 42,871 | 0.1360 | 0.1368 | 0.0411 | 0.0206 |
| META | 34,363 | 0.1554 | 0.1587 | 0.0343 | 0.0217 |
| MSFT | 42,742 | 0.1196 | 0.1238 | 0.0163 | 0.0320 |
| NVDA | 42,321 | 0.1634 | 0.1642 | 0.0621 | 0.0227 |
| SPY | 42,408 | 0.0707 | 0.0721 | 0.0221 | 0.0122 |
| TSLA | 42,596 | 0.1808 | 0.1902 | 0.0098 | 0.0630 |
| XLF | 42,949 | 0.0851 | 0.0865 | 0.0224 | 0.0211 |

### By fold year

| Fold | Predictions | Brier raw | Brier calibrated | ECE raw | ECE calibrated |
| --- | ---: | ---: | ---: | ---: | ---: |
| 2021 | 55,189 | 0.1123 | 0.1103 | 0.0619 | 0.0385 |
| 2022 | 57,023 | 0.1663 | 0.2010 | 0.0752 | 0.1776 |
| 2023 | 61,525 | 0.1181 | 0.1135 | 0.0964 | 0.0768 |
| 2024 | 70,651 | 0.1158 | 0.1123 | 0.0534 | 0.0163 |
| 2025 | 107,205 | 0.1248 | 0.1232 | 0.0371 | 0.0118 |
| 2026 | 110,978 | 0.1312 | 0.1334 | 0.0073 | 0.0377 |

## Reliability

![Reliability diagram](img/calibration.png)

| Bin | n raw | Predicted raw | Realised raw | n calibrated | Predicted calibrated | Realised calibrated |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.0-0.1 | 140,313 | 0.0364 | 0.0209 | 171,816 | 0.0316 | 0.0414 |
| 0.1-0.2 | 57,478 | 0.1468 | 0.1187 | 64,161 | 0.1482 | 0.1984 |
| 0.2-0.3 | 41,440 | 0.2471 | 0.2139 | 40,368 | 0.2569 | 0.2895 |
| 0.3-0.4 | 33,885 | 0.3502 | 0.3063 | 31,367 | 0.3607 | 0.4115 |
| 0.4-0.5 | 36,389 | 0.4516 | 0.4111 | 25,578 | 0.4465 | 0.4778 |
| 0.5-0.6 | 28,376 | 0.5529 | 0.5089 | 29,334 | 0.5470 | 0.5764 |
| 0.6-0.7 | 34,050 | 0.6504 | 0.6038 | 33,354 | 0.6543 | 0.6676 |
| 0.7-0.8 | 31,721 | 0.7481 | 0.6983 | 21,496 | 0.7503 | 0.7572 |
| 0.8-0.9 | 25,499 | 0.8481 | 0.8212 | 16,955 | 0.8509 | 0.8661 |
| 0.9-1.0 | 33,420 | 0.9619 | 0.9571 | 28,142 | 0.9673 | 0.9682 |

## Top 10 to enter (2026-12-04)

Passes every guard (eligible, calibrated POP ≥ 65%, credit ≥ $0.25, natural credit ≥ 50% of mid with positive natural edge, inside quoted strikes, no tail flags), 45 to 69 days to expiry, short strike 95% to below 100% of the close, ranked by annualised natural return with the POP shrunk halfway toward the market-implied POP, then annualised return on max loss and reward/risk.

On the rule lab's 2025-2026 hold-out, measured on 2026-10-19, this rule made 4,053 trades that won 73.0% of the time against 74.9% predicted, with a mean return on max loss of +7.53% per trade (95% interval -7.29% to +21.10%, so not shown to be above zero), +3.02% in total on capital at risk, a Sharpe per trade of 0.129 and 18.8% of trades at the maximum loss (docs/rule-lab.md), and over the full 2021-2026 out-of-sample backtest +10.3% per trade (0.9% to 19.0%) but -3.05% in total on capital at risk, because a few wide spreads with large maximum losses dominate the dollar total, so the per-trade figure holds only with equal risk per trade (docs/backtest-entry-rule.md).

| Rank | Underlying | Session | Expiration | DTE | Short/long | Natural credit | Mid credit | POP calibrated | Expected return on max loss | Annualised return on max loss | Edge (% of mid) | Reward/risk | Entry score (annualised) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-04 | 2027-01-29 | 56 | 728/706 | 6.17 | 6.47 | 74.0% | 7.74% | 62.6% | 17.3% | 0.13 | 3.2% |
| 2 | SPY | 2026-12-04 | 2027-01-29 | 56 | 728/714 | 4.16 | 4.50 | 73.4% | 8.76% | 72.8% | 17.3% | 0.13 | 3.2% |
| 3 | SPY | 2026-12-04 | 2027-01-29 | 56 | 721/699 | 5.27 | 5.53 | 77.1% | 6.29% | 48.9% | 17.1% | 0.11 | -0.5% |
| 4 | SPY | 2026-12-04 | 2027-01-29 | 56 | 721/684 | 7.78 | 8.04 | 79.2% | 5.51% | 41.9% | 17.9% | 0.11 | -1.9% |
| 5 | SPY | 2026-12-04 | 2027-01-29 | 56 | 699/684 | 2.30 | 2.51 | 85.6% | 4.48% | 33.1% | 19.6% | 0.10 | -1.9% |
| 6 | SPY | 2026-12-04 | 2027-01-29 | 56 | 706/684 | 3.78 | 4.00 | 83.3% | 4.78% | 35.6% | 19.1% | 0.10 | -2.1% |
| 7 | SPY | 2026-12-04 | 2027-01-29 | 56 | 728/699 | 7.66 | 7.96 | 74.0% | 7.14% | 56.8% | 17.5% | 0.12 | -2.6% |
| 8 | SPY | 2026-12-04 | 2027-01-29 | 56 | 714/699 | 3.20 | 3.45 | 79.6% | 5.81% | 44.5% | 17.6% | 0.11 | -3.3% |
| 9 | SPY | 2026-12-04 | 2027-01-29 | 56 | 699/670 | 4.07 | 4.27 | 85.6% | 4.05% | 29.5% | 20.3% | 0.10 | -3.8% |
| 10 | SPY | 2026-12-04 | 2027-01-29 | 56 | 706/670 | 5.55 | 5.75 | 83.8% | 4.30% | 31.6% | 19.8% | 0.10 | -4.9% |

This is a ranking of a historical calibration, not trade advice: it orders spreads by what one pooled calibration map says happened on average, pulled halfway toward the probability the price implies, and that map is optimistic (see the caveats). Credits are dollars per share; the edge is the mid credit minus the calibrated fair credit, as a share of the mid credit; reward/risk is per trade; the entry score is the annualised return on max loss at the natural credit with that shrunk probability of profit, the number the rule ranks by.

## Which structure serves each outcome (2026-12-04)

| Underlying | Expiry (DTE) | Up, above the 75th percentile | Up, moderately (55th to 85th) | Flat (25th to 75th) | Down, moderately (15th to 45th) | Down, below the 25th percentile | Big move, outside the 10th to 90th |
| --- | --- | --- | --- | --- | --- | --- | --- |
| AAPL | 2027-01-15 (42d) | long call `+1 C 375`, +377.3% | bull call spread `+1 C 355 / -1 C 360`, +113.6% | iron condor `-1 P 345 / +1 P 330 / -1 C 360 / +1 C 375`, +75.0% | iron condor `-1 P 335 / +1 P 325 / -1 C 350 / +1 C 360`, +134.5% | bear put spread `+1 P 340 / -1 P 310`, +209.3% | long call `+1 C 380`, +517.2% |
| AMD | 2027-01-15 (42d) | long call `+1 C 530`, +361.6% | bull call spread `+1 C 460 / -1 C 500`, +135.7% | iron condor `-1 P 430 / +1 P 390 / -1 C 500 / +1 C 540`, +83.3% | iron condor `-1 P 390 / +1 P 360 / -1 C 460 / +1 C 490`, +108.3% | bear put spread `+1 P 380 / -1 P 340`, +205.7% | long strangle `+1 P 390 / +1 C 510`, +221.5% |
| AMZN | 2027-01-15 (42d) | bull call spread `+1 C 280 / -1 C 300`, +374.3% | bull call spread `+1 C 260 / -1 C 270`, +125.1% | iron condor `-1 P 250 / +1 P 240 / -1 C 270 / +1 C 280`, +81.4% | iron condor `-1 P 240 / +1 P 230 / -1 C 255 / +1 C 265`, +134.2% | bear put spread `+1 P 245 / -1 P 225`, +213.6% | long strangle `+1 P 225 / +1 C 285`, +267.4% |
| DIA | 2027-01-15 (42d) | long call `+1 C 530`, +398.0% | bull call spread `+1 C 515 / -1 C 530`, +93.0% | iron condor `-1 P 500 / +1 P 485 / -1 C 525 / +1 C 540`, +38.9% | iron condor `-1 P 500 / +1 P 485 / -1 C 510 / +1 C 525`, +76.6% | bear put spread `+1 P 500 / -1 P 475`, +190.9% | long call `+1 C 530`, +397.6% |
| GOOGL | 2027-01-15 (42d) | bull call spread `+1 C 315 / -1 C 330`, +354.4% | bull call spread `+1 C 290 / -1 C 305`, +127.2% | iron condor `-1 P 285 / +1 P 270 / -1 C 305 / +1 C 320`, +80.3% | iron condor `-1 P 265 / +1 P 250 / -1 C 290 / +1 C 305`, +102.5% | bear put spread `+1 P 270 / -1 P 250`, +209.8% | long strangle `+1 P 250 / +1 C 320`, +262.8% |
| META | 2027-01-15 (42d) | long call `+1 C 690`, +358.8% | bull put spread `-1 P 690 / +1 P 640`, +119.8% | iron condor `-1 P 615 / +1 P 575 / -1 C 665 / +1 C 705`, +79.1% | iron condor `-1 P 565 / +1 P 545 / -1 C 630 / +1 C 650`, +129.2% | bear put spread `+1 P 590 / -1 P 530`, +208.6% | long strangle `+1 P 545 / +1 C 705`, +280.5% |
| MSFT | 2027-01-15 (42d) | bull call spread `+1 C 495 / -1 C 540`, +353.2% | bull call spread `+1 C 465 / -1 C 485`, +116.5% | iron condor `-1 P 445 / +1 P 425 / -1 C 485 / +1 C 505`, +73.6% | iron condor `-1 P 425 / +1 P 405 / -1 C 455 / +1 C 475`, +114.3% | bear put spread `+1 P 430 / -1 P 395`, +210.2% | long call `+1 C 505`, +367.5% |
| NVDA | 2027-01-15 (42d) | bull call spread `+1 C 165 / -1 C 175`, +356.8% | bull call spread `+1 C 140 / -1 C 150`, +136.4% | iron condor `-1 P 135 / +1 P 125 / -1 C 155 / +1 C 165`, +81.8% | iron condor `-1 P 120 / +1 P 110 / -1 C 140 / +1 C 150`, +113.6% | bear put spread `+1 P 125 / -1 P 115`, +203.5% | long call `+1 C 175`, +428.7% |
| SPY | 2027-01-15 (42d) | long call `+1 C 770`, +569.8% | bull call spread `+1 C 745 / -1 C 755`, +136.4% | iron condor `-1 P 720 / +1 P 705 / -1 C 755 / +1 C 770`, +71.1% | iron condor `-1 P 715 / +1 P 700 / -1 C 730 / +1 C 745`, +171.9% | bear put spread `+1 P 720 / -1 P 685`, +218.3% | long strangle `+1 P 620 / +1 C 770`, +297.5% |
| TSLA | 2027-01-15 (42d) | long call `+1 C 460`, +359.4% | bull call spread `+1 C 420 / -1 C 450`, +122.4% | iron condor `-1 P 410 / +1 P 370 / -1 C 420 / +1 C 460`, +80.0% | iron condor `-1 P 360 / +1 P 350 / -1 C 415 / +1 C 425`, +126.1% | bear put spread `+1 P 380 / -1 P 340`, +211.9% | long call `+1 C 495`, +434.4% |
| XLF | 2027-01-15 (42d) | long call `+1 C 59`, +250.1% | bull put spread `-1 P 58 / +1 P 55`, +52.3% | iron condor `-1 P 56 / +1 P 51 / -1 C 59 / +1 C 64`, +10.7% | bear call spread `-1 C 55 / +1 C 59`, +33.5% | long put `+1 P 55`, +141.3% | long strangle `+1 P 55 / +1 C 60`, +174.0% |

Fill: natural (long legs at the ask, short legs at the bid); target 35 days to expiry, using each underlying's expiry with a distribution nearest to it; calibration map `production`. Each cell is the structure kind with the highest return if right among those whose probability of profit given the outcome is at least 50%, its legs (signed quantity, right, strike) and its return if right: the expected profit and loss on max loss when the price at expiry lands in the outcome's range. The outcomes are quantile ranges of the calibrated distribution. This is a measurement of how each structure pays under each outcome, not advice; the same numbers are on the Structures tab (`/api/structures/map`).

## Top put credit spreads (2026-12-04)

| Rank | Underlying | Session | Expiration | DTE | Short/long | Mid credit | Natural credit | POP calibrated | POP risk-neutral | Expected return on max loss | Annualised return on max loss |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | AMD | 2026-12-04 | 2026-12-18 | 14 | 442.5/437.5 | 2.55 | 1.10 | 60.2% | 54.8% | 24.71% | 31547.9% |
| 2 | AMD | 2026-12-04 | 2026-12-18 | 14 | 447.5/437.5 | 5.05 | 3.40 | 60.2% | 54.7% | 22.59% | 20120.3% |
| 3 | AMD | 2026-12-04 | 2026-12-18 | 14 | 447.5/442.5 | 2.50 | 0.45 | 60.2% | 54.7% | 20.51% | 12848.5% |
| 4 | AMD | 2026-12-04 | 2026-12-18 | 14 | 447.5/432.5 | 6.85 | 5.10 | 60.2% | 54.7% | 16.91% | 5768.8% |
| 5 | TSLA | 2026-12-04 | 2026-12-18 | 14 | 400/395 | 2.00 | 1.35 | 68.8% | 61.4% | 15.61% | 4293.7% |
| 6 | AMD | 2026-12-04 | 2026-12-18 | 14 | 442.5/432.5 | 4.35 | 2.80 | 63.2% | 58.1% | 15.31% | 4002.8% |
| 7 | MSFT | 2026-12-04 | 2026-12-31 | 27 | 445/440 | 2.53 | 0.90 | 62.0% | 57.2% | 29.08% | 3053.8% |
| 8 | AMD | 2026-12-04 | 2026-12-18 | 14 | 425/415 | 3.52 | 2.15 | 73.3% | 65.7% | 13.75% | 2776.6% |
| 9 | AMD | 2026-12-04 | 2026-12-18 | 14 | 447.5/415 | 12.85 | 11.20 | 70.0% | 64.1% | 13.50% | 2615.4% |
| 10 | AMD | 2026-12-04 | 2026-12-18 | 14 | 447.5/425 | 9.33 | 7.35 | 63.2% | 58.1% | 13.38% | 2539.4% |

Credits are dollars per share. POP is the probability the underlying settles above the breakeven; return on max loss is the expected return over the trade as a share of the maximum loss, which is the collateral held, annualised in the last column.

![Eligible spreads](img/spread_scores.png)

## Top spreads by edge (2026-12-04)

| Rank (edge) | Underlying | Expiration | Short/long | Mid credit | Natural credit | Fair credit | Edge | Edge (% of mid) | POP calibrated | POP risk-neutral | Price-implied POP | POP gap | Reward/risk |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | SPY | 2026-12-31 | 601/545 | 0.46 | 0.43 | 0.09 | +0.37 | 80.6% | 99.7% | 98.8% | 99.2% | +0.5 pp | 0.17 |
| 2 | SPY | 2026-12-31 | 619/580 | 0.46 | 0.44 | 0.09 | +0.37 | 80.5% | 99.6% | 98.2% | 98.8% | +0.8 pp | 0.22 |
| 3 | SPY | 2026-12-18 | 635/600 | 0.29 | 0.27 | 0.06 | +0.23 | 80.3% | 99.7% | 98.7% | 99.2% | +0.5 pp | 0.17 |
| 4 | SPY | 2027-01-15 | 580/545 | 0.41 | 0.38 | 0.08 | +0.32 | 80.1% | 99.7% | 98.5% | 98.8% | +0.9 pp | 0.21 |
| 5 | SPY | 2027-01-15 | 600/545 | 0.74 | 0.72 | 0.15 | +0.59 | 79.2% | 99.5% | 97.9% | 98.6% | +0.9 pp | 0.22 |

Edge measures the mid credit against one pooled calibration map, so it is the historical variance risk premium applied to this chain, not a contract-specific mispricing; it is correlated across strikes, concentrated in the far tail, and partly the half-spread the natural credit gives up. Price-implied POP is the maximum loss over the width, the probability of profit at which the price breaks even, and the POP gap is the calibrated POP minus it: the same information as the edge in probability units. Out of sample, predictions with a raw probability under 2% saw 77 breaches in 54,502, which is how thin the evidence for the far tail is.

## How to read this

Under the risk-neutral CDF built from the same mid quotes, a spread's expected return on max loss is roughly the cash rate by construction, so any edge comes from the calibration map, which is an estimate of the variance risk premium: the gap between the probabilities the option market implies and the frequencies that followed. Across the 1,392 eligible spreads of the latest session the median annualised return is 1.2% under the risk-neutral CDF and 77.1% after calibration, against a cash rate of 3.6%.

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
