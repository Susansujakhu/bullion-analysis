# One-week outlook - from 2026-12-18

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,49,200 | NPR 3,130 |
| **Central, 5 sessions** | **NPR 2,47,338** | **NPR 3,071** |
| Change | -0.75% | -1.88% |
| 68% band | NPR 2,40,106 – NPR 2,58,310 | NPR 2,831 – NPR 3,317 |
| Markup now | +23.3% | +32.7% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.651 |
| World daily vol | 1.941% | 3.467% |
| Combined 5-session sd | ±3.75% | ±5.96% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-18) | NPR 2,49,200 | — |
| **Central, 5 sessions out** | **NPR 2,47,338** | -0.75% |
| 68% band | NPR 2,40,106 — NPR 2,58,310 | |
| 95% band | NPR 2,27,983 — NPR 2,72,500 | |

The markup is +23.25% against a trailing median of +21.55%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8547, half-life 4.4 sessions, R²=0.658). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.34% |
| Markup reversion | -0.92pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.75%** |
| Same, legs assumed independent | ±5.14% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.1% and leaving the Nepali rate 13.6% less volatile than the world price itself.

**Back-test** (134 tests, refit at each step on data available then): the 68% band held **59.7%**, the 95% band **91%**. Median absolute error 2.28%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 68.3% and 92.7%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 134 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3469.2 | +25.4% | **NPR 2,40,907** | -3.3% |
| -2% | $3578.8 | +23.6% | **NPR 2,44,836** | -1.8% |
| 0% | $3651.8 | +22.3% | **NPR 2,47,331** | -0.8% |
| +2% | $3724.8 | +21.1% | **NPR 2,49,725** | +0.2% |
| +5% | $3834.4 | +19.2% | **NPR 2,53,129** | +1.6% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-18) | $3,668 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,689 / $3,893 / $4,311 |
| Distance from 50 / 200-day | -5.8% / -14.9% |
| RSI(14) | 43 (neutral) |
| Realised vol, 30d / 90d | 1.94% / 1.57% |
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
| Dec | -0.06pp | 10 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-18) | NPR 3,130 | — |
| **Central, 5 sessions out** | **NPR 3,071** | -1.88% |
| 68% band | NPR 2,831 — NPR 3,317 | |
| 95% band | NPR 2,654 — NPR 3,507 | |

The markup is +32.70% against a trailing median of +29.68%; history says about 84% of that gap decays within 5 sessions (AR(1) φ=0.6977, half-life 1.9 sessions, R²=0.362). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.75% |
| Markup reversion | -2.52pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.96%** |
| Same, legs assumed independent | ±8.77% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 32% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (134 tests, refit at each step on data available then): the 68% band held **59.7%**, the 95% band **93.3%**. Median absolute error 5.04%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.8% and 86%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 134 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.47 | +34.6% | **NPR 3,016** | -3.6% |
| -2% | $41.75 | +31.9% | **NPR 3,050** | -2.6% |
| 0% | $42.6 | +30.2% | **NPR 3,070** | -1.9% |
| +2% | $43.45 | +28.4% | **NPR 3,089** | -1.3% |
| +5% | $44.73 | +25.8% | **NPR 3,114** | -0.5% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-18) | $42.75 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.2 / $49.03 / $63.79 |
| Distance from 50 / 200-day | -12.8% / -33.0% |
| RSI(14) | 42 (neutral) |
| Realised vol, 30d / 90d | 3.47% / 2.78% |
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
| Dec | +2.96pp | 10 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-18T11:35:03.425Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
