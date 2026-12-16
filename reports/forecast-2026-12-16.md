# One-week outlook - from 2026-12-16

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,49,900 | NPR 3,125 |
| **Central, 5 sessions** | **NPR 2,46,843** | **NPR 3,009** |
| Change | -1.22% | -3.71% |
| 68% band | NPR 2,39,464 – NPR 2,58,110 | NPR 2,773 – NPR 3,251 |
| Markup now | +24.2% | +35.1% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.516 | -0.65 |
| World daily vol | 1.962% | 3.452% |
| Combined 5-session sd | ±3.79% | ±5.94% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-16) | NPR 2,49,900 | — |
| **Central, 5 sessions out** | **NPR 2,46,843** | -1.22% |
| 68% band | NPR 2,39,464 — NPR 2,58,110 | |
| 95% band | NPR 2,27,234 — NPR 2,72,349 | |

The markup is +24.23% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8555, half-life 4.4 sessions, R²=0.659). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.39% |
| Markup reversion | -1.53pp |
| Spot/markup correlation | -0.516 |
| **Combined sd** | **±3.79%** |
| Same, legs assumed independent | ±5.18% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 26.8% and leaving the Nepali rate 13.6% less volatile than the world price itself.

**Back-test** (132 tests, refit at each step on data available then): the 68% band held **59.1%**, the 95% band **90.9%**. Median absolute error 2.28%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.9% and 92.6%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 132 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3448 | +25.8% | **NPR 2,40,383** | -3.8% |
| -2% | $3556.9 | +23.9% | **NPR 2,44,322** | -2.2% |
| 0% | $3629.5 | +22.7% | **NPR 2,46,824** | -1.2% |
| +2% | $3702.1 | +21.5% | **NPR 2,49,227** | -0.3% |
| +5% | $3811 | +19.6% | **NPR 2,52,645** | +1.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-16) | $3,654 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,691 / $3,912 / $4,326 |
| Distance from 50 / 200-day | -6.6% / -15.5% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 1.96% / 1.53% |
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
| Dec | -0.13pp | 8 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-16) | NPR 3,125 | — |
| **Central, 5 sessions out** | **NPR 3,009** | -3.71% |
| 68% band | NPR 2,773 — NPR 3,251 | |
| 95% band | NPR 2,601 — NPR 3,436 | |

The markup is +35.14% against a trailing median of +29.01%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6992, half-life 1.9 sessions, R²=0.363). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.72% |
| Markup reversion | -5.1pp |
| Spot/markup correlation | -0.65 |
| **Combined sd** | **±5.94%** |
| Same, legs assumed independent | ±8.71% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.8% and leaving the Nepali rate 23% less volatile than the world price itself.

**Back-test** (132 tests, refit at each step on data available then): the 68% band held **59.1%**, the 95% band **93.2%**. Median absolute error 5.04%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.2% and 85.8%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 132 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.64 | +34.5% | **NPR 2,954** | -5.5% |
| -2% | $40.89 | +31.8% | **NPR 2,987** | -4.4% |
| 0% | $41.72 | +30.0% | **NPR 3,007** | -3.8% |
| +2% | $42.56 | +28.3% | **NPR 3,025** | -3.2% |
| +5% | $43.81 | +25.6% | **NPR 3,050** | -2.4% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-16) | $42.06 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.4 / $49.7 / $64.18 |
| Distance from 50 / 200-day | -15.4% / -34.5% |
| RSI(14) | 38 (neutral) |
| Realised vol, 30d / 90d | 3.45% / 2.72% |
| Resistance above | $45.93, $52.56, $60.02 |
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
| Dec | +3.41pp | 8 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-16T15:40:46.889Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
