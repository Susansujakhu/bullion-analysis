# One-week outlook - from 2026-12-04

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,51,000 | NPR 3,275 |
| **Central, 5 sessions** | **NPR 2,49,451** | **NPR 3,178** |
| Change | -0.62% | -2.97% |
| 68% band | NPR 2,41,480 – NPR 2,61,820 | NPR 2,915 – NPR 3,444 |
| Markup now | +22.8% | +33.0% |
| Reversion half-life | 4.5 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.654 |
| World daily vol | 2.054% | 3.58% |
| Combined 5-session sd | ±3.95% | ±6.15% |

Silver's markup reverts roughly 2.4× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-04) | NPR 2,51,000 | — |
| **Central, 5 sessions out** | **NPR 2,49,451** | -0.62% |
| 68% band | NPR 2,41,480 — NPR 2,61,820 | |
| 95% band | NPR 2,28,453 — NPR 2,76,459 | |

The markup is +22.81% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8559, half-life 4.5 sessions, R²=0.658). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.59% |
| Markup reversion | -0.76pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.95%** |
| Same, legs assumed independent | ±5.38% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 26.6% and leaving the Nepali rate 14% less volatile than the world price itself.

**Back-test** (127 tests, refit at each step on data available then): the 68% band held **57.5%**, the 95% band **90.6%**. Median absolute error 2.28%, worst 9.24%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.5% and 92.4%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 127 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3473 | +25.1% | **NPR 2,42,986** | -3.2% |
| -2% | $3582.7 | +23.3% | **NPR 2,46,938** | -1.6% |
| 0% | $3655.8 | +22.1% | **NPR 2,49,446** | -0.6% |
| +2% | $3728.9 | +20.8% | **NPR 2,51,852** | +0.3% |
| +5% | $3838.6 | +18.9% | **NPR 2,55,272** | +1.7% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-04) | $3,690 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,774 / $3,982 / $4,383 |
| Distance from 50 / 200-day | -7.3% / -15.8% |
| RSI(14) | 43 (neutral) |
| Realised vol, 30d / 90d | 2.05% / 1.60% |
| Resistance above | $4,115, $4,152, $4,168 |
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
| Dec | +0.85pp | 3 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-04) | NPR 3,275 | — |
| **Central, 5 sessions out** | **NPR 3,178** | -2.97% |
| 68% band | NPR 2,915 — NPR 3,444 | |
| 95% band | NPR 2,732 — NPR 3,648 | |

The markup is +32.95% against a trailing median of +28.13%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6996, half-life 1.9 sessions, R²=0.368). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±8.01% |
| Markup reversion | -4.01pp |
| Spot/markup correlation | -0.654 |
| **Combined sd** | **±6.15%** |
| Same, legs assumed independent | ±9.01% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 31.7% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (127 tests, refit at each step on data available then): the 68% band held **57.5%**, the 95% band **92.9%**. Median absolute error 4.86%, worst 15.01%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 52.2% and 85.4%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 127 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $41.86 | +33.4% | **NPR 3,121** | -4.7% |
| -2% | $43.18 | +30.7% | **NPR 3,156** | -3.6% |
| 0% | $44.06 | +28.9% | **NPR 3,176** | -3.0% |
| +2% | $44.95 | +27.2% | **NPR 3,195** | -2.4% |
| +5% | $46.27 | +24.5% | **NPR 3,220** | -1.7% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-04) | $44.22 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $45.9 / $52.47 / $65.92 |
| Distance from 50 / 200-day | -15.7% / -32.9% |
| RSI(14) | 42 (neutral) |
| Realised vol, 30d / 90d | 3.58% / 2.78% |
| Resistance above | $52.56, $60.02, $61.17 |
| Support below | $40.05 |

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
| Dec | +4.44pp | 3 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-04T05:37:28.276Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
