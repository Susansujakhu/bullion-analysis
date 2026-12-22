# One-week outlook - from 2026-12-22

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,45,100 | NPR 3,060 |
| **Central, 5 sessions** | **NPR 2,44,163** | **NPR 2,999** |
| Change | -0.38% | -1.98% |
| 68% band | NPR 2,37,290 – NPR 2,54,540 | NPR 2,769 – NPR 3,237 |
| Markup now | +22.6% | +33.2% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.651 |
| World daily vol | 1.92% | 3.451% |
| Combined 5-session sd | ±3.71% | ±5.94% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-22) | NPR 2,45,100 | — |
| **Central, 5 sessions out** | **NPR 2,44,163** | -0.38% |
| 68% band | NPR 2,37,290 — NPR 2,54,540 | |
| 95% band | NPR 2,25,393 — NPR 2,68,560 | |

The markup is +22.65% against a trailing median of +21.79%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8538, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.29% |
| Markup reversion | -0.47pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.71%** |
| Same, legs assumed independent | ±5.1% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.3% and leaving the Nepali rate 13.6% less volatile than the world price itself.

**Back-test** (137 tests, refit at each step on data available then): the 68% band held **60.6%**, the 95% band **91.2%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 68.9% and 92.8%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 137 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3420.5 | +25.3% | **NPR 2,37,839** | -3.0% |
| -2% | $3528.5 | +23.4% | **NPR 2,41,707** | -1.4% |
| 0% | $3600.5 | +22.2% | **NPR 2,44,161** | -0.4% |
| +2% | $3672.6 | +20.9% | **NPR 2,46,517** | +0.6% |
| +5% | $3780.6 | +19.1% | **NPR 2,49,864** | +1.9% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-22) | $3,621 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,694 / $3,871 / $4,297 |
| Distance from 50 / 200-day | -6.4% / -15.7% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 1.92% / 1.57% |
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
| Dec | +0.59pp | 13 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-22) | NPR 3,060 | — |
| **Central, 5 sessions out** | **NPR 2,999** | -1.98% |
| 68% band | NPR 2,769 — NPR 3,237 | |
| 95% band | NPR 2,594 — NPR 3,421 | |

The markup is +33.18% against a trailing median of +29.99%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6984, half-life 1.9 sessions, R²=0.359). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.72% |
| Markup reversion | -2.66pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.94%** |
| Same, legs assumed independent | ±8.72% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.9% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (137 tests, refit at each step on data available then): the 68% band held **60.6%**, the 95% band **93.4%**. Median absolute error 4.89%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 52.7% and 86.2%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 137 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.33 | +34.9% | **NPR 2,945** | -3.7% |
| -2% | $40.57 | +32.3% | **NPR 2,979** | -2.7% |
| 0% | $41.4 | +30.5% | **NPR 2,999** | -2.0% |
| +2% | $42.23 | +28.8% | **NPR 3,017** | -1.4% |
| +5% | $43.47 | +26.1% | **NPR 3,042** | -0.6% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-22) | $41.72 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.18 / $48.29 / $63.37 |
| Distance from 50 / 200-day | -13.6% / -34.2% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 3.45% / 2.78% |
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
| Dec | +3.19pp | 13 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-22T16:10:40.461Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
