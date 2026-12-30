# One-week outlook - from 2026-12-30

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,44,900 | NPR 3,065 |
| **Central, 5 sessions** | **NPR 2,43,759** | **NPR 3,025** |
| Change | -0.47% | -1.31% |
| 68% band | NPR 2,37,291 – NPR 2,53,248 | NPR 2,804 – NPR 3,250 |
| Markup now | +23.3% | +33.3% |
| Reversion half-life | 4.3 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.65 |
| World daily vol | 1.857% | 3.346% |
| Combined 5-session sd | ±3.6% | ±5.75% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-30) | NPR 2,44,900 | — |
| **Central, 5 sessions out** | **NPR 2,43,759** | -0.47% |
| 68% band | NPR 2,37,291 — NPR 2,53,248 | |
| 95% band | NPR 2,25,917 — NPR 2,66,925 | |

The markup is +23.28% against a trailing median of +22.23%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8525, half-life 4.3 sessions, R²=0.653). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.15% |
| Markup reversion | -0.58pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.6%** |
| Same, legs assumed independent | ±4.96% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.5% and leaving the Nepali rate 13.4% less volatile than the world price itself.

**Back-test** (144 tests, refit at each step on data available then): the 68% band held **62.5%**, the 95% band **91.7%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 70.1% and 93.1%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 144 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3357.2 | +25.8% | **NPR 2,37,427** | -3.0% |
| -2% | $3463.3 | +23.9% | **NPR 2,41,298** | -1.5% |
| 0% | $3533.9 | +22.7% | **NPR 2,43,756** | -0.5% |
| +2% | $3604.6 | +21.5% | **NPR 2,46,116** | +0.5% |
| +5% | $3710.6 | +19.6% | **NPR 2,49,469** | +1.9% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-30) | $3,549 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,691 / $3,814 / $4,258 |
| Distance from 50 / 200-day | -6.9% / -16.6% |
| RSI(14) | 37 (neutral) |
| Realised vol, 30d / 90d | 1.86% / 1.51% |
| Resistance above | $3,802, $4,115, $4,152 |
| Support below | $3,515 |

These describe the chart. At a one-week horizon the volatility estimate carries far more information than any level here, which is why the projection uses the former and merely reports the latter.
</details>

<details><summary>Monthly pattern in the markup (weak evidence)</summary>

Deviation from each observation's own trailing median, in percentage points.

| Month | vs its own normal | Observations |
|---|---:|---:|
| Feb | +0.06pp | 13 |
| Mar | +1.32pp | 21 |
| Apr | +0.52pp | 21 |
| May | +0.50pp | 20 |
| Aug | -0.50pp | 4 |
| Sep | -0.38pp | 21 |
| Oct | +0.90pp | 18 |
| Nov | +1.55pp | 21 |
| Dec | +0.55pp | 20 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-30) | NPR 3,065 | — |
| **Central, 5 sessions out** | **NPR 3,025** | -1.31% |
| 68% band | NPR 2,804 — NPR 3,250 | |
| 95% band | NPR 2,630 — NPR 3,433 | |

The markup is +33.26% against a trailing median of +31.16%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6982, half-life 1.9 sessions, R²=0.356). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.48% |
| Markup reversion | -1.75pp |
| Spot/markup correlation | -0.65 |
| **Combined sd** | **±5.75%** |
| Same, legs assumed independent | ±8.49% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 32.3% and leaving the Nepali rate 23.2% less volatile than the world price itself.

**Back-test** (144 tests, refit at each step on data available then): the 68% band held **62.5%**, the 95% band **93.8%**. Median absolute error 4.84%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 54.6% and 86.8%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 144 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $38.87 | +35.9% | **NPR 2,970** | -3.1% |
| -2% | $40.1 | +33.3% | **NPR 3,004** | -2.0% |
| 0% | $40.92 | +31.5% | **NPR 3,025** | -1.3% |
| +2% | $41.73 | +29.7% | **NPR 3,044** | -0.7% |
| +5% | $42.96 | +27.1% | **NPR 3,069** | +0.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-30) | $41.08 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.04 / $46.72 / $62.3 |
| Distance from 50 / 200-day | -12.1% / -34.1% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 3.35% / 2.72% |
| Resistance above | $45.93, $52.56, $60.02 |
| Support below | $40.98, $40.05 |

These describe the chart. At a one-week horizon the volatility estimate carries far more information than any level here, which is why the projection uses the former and merely reports the latter.
</details>

<details><summary>Monthly pattern in the markup (weak evidence)</summary>

Deviation from each observation's own trailing median, in percentage points.

| Month | vs its own normal | Observations |
|---|---:|---:|
| Feb | +2.64pp | 13 |
| Mar | +2.74pp | 21 |
| Apr | -0.77pp | 21 |
| May | -1.70pp | 20 |
| Aug | -1.09pp | 4 |
| Sep | -1.12pp | 21 |
| Oct | +0.85pp | 18 |
| Nov | +4.78pp | 21 |
| Dec | +2.59pp | 20 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-30T12:21:19.685Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
