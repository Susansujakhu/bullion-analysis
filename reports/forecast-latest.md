# One-week outlook - from 2026-12-23

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,45,600 | NPR 3,045 |
| **Central, 5 sessions** | **NPR 2,44,453** | **NPR 2,990** |
| Change | -0.47% | -1.81% |
| 68% band | NPR 2,37,702 – NPR 2,54,626 | NPR 2,760 – NPR 3,227 |
| Markup now | +22.9% | +33.0% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.651 |
| World daily vol | 1.9% | 3.462% |
| Combined 5-session sd | ±3.67% | ±5.96% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-23) | NPR 2,45,600 | — |
| **Central, 5 sessions out** | **NPR 2,44,453** | -0.47% |
| 68% band | NPR 2,37,702 — NPR 2,54,626 | |
| 95% band | NPR 2,25,886 — NPR 2,68,570 | |

The markup is +22.92% against a trailing median of +21.87%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8539, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.25% |
| Markup reversion | -0.58pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.67%** |
| Same, legs assumed independent | ±5.06% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.4% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (138 tests, refit at each step on data available then): the 68% band held **60.9%**, the 95% band **91.3%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 69% and 92.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 138 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3417.8 | +25.4% | **NPR 2,38,113** | -3.0% |
| -2% | $3525.7 | +23.6% | **NPR 2,41,989** | -1.5% |
| 0% | $3597.6 | +22.3% | **NPR 2,44,450** | -0.5% |
| +2% | $3669.6 | +21.1% | **NPR 2,46,811** | +0.5% |
| +5% | $3777.5 | +19.2% | **NPR 2,50,167** | +1.9% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-23) | $3,617 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,696 / $3,859 / $4,288 |
| Distance from 50 / 200-day | -6.3% / -15.7% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 1.90% / 1.56% |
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
| Dec | +0.72pp | 14 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-23) | NPR 3,045 | — |
| **Central, 5 sessions out** | **NPR 2,990** | -1.81% |
| 68% band | NPR 2,760 — NPR 3,227 | |
| 95% band | NPR 2,585 — NPR 3,412 | |

The markup is +33.02% against a trailing median of +30.11%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6987, half-life 1.9 sessions, R²=0.359). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.74% |
| Markup reversion | -2.43pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.96%** |
| Same, legs assumed independent | ±8.74% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.8% and leaving the Nepali rate 23% less volatile than the world price itself.

**Back-test** (138 tests, refit at each step on data available then): the 68% band held **60.9%**, the 95% band **93.5%**. Median absolute error 4.89%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 53% and 86.3%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 138 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.16 | +35.0% | **NPR 2,936** | -3.6% |
| -2% | $40.39 | +32.4% | **NPR 2,969** | -2.5% |
| 0% | $41.22 | +30.6% | **NPR 2,989** | -1.8% |
| +2% | $42.04 | +28.8% | **NPR 3,008** | -1.2% |
| +5% | $43.28 | +26.2% | **NPR 3,033** | -0.4% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-23) | $41.52 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.18 / $47.92 / $63.13 |
| Distance from 50 / 200-day | -13.4% / -34.2% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 3.46% / 2.79% |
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
| Dec | +3.05pp | 14 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-23T12:38:40.714Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
