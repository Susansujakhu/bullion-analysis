# One-week outlook - from 2026-12-16

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,49,900 | NPR 3,125 |
| **Central, 5 sessions** | **NPR 2,46,648** | **NPR 3,006** |
| Change | -1.30% | -3.80% |
| 68% band | NPR 2,39,277 – NPR 2,57,904 | NPR 2,770 – NPR 3,247 |
| Markup now | +24.4% | +35.3% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.517 | -0.651 |
| World daily vol | 1.962% | 3.449% |
| Combined 5-session sd | ±3.79% | ±5.94% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-16) | NPR 2,49,900 | — |
| **Central, 5 sessions out** | **NPR 2,46,648** | -1.30% |
| 68% band | NPR 2,39,277 — NPR 2,57,904 | |
| 95% band | NPR 2,27,060 — NPR 2,72,128 | |

The markup is +24.41% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8555, half-life 4.4 sessions, R²=0.659). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.39% |
| Markup reversion | -1.63pp |
| Spot/markup correlation | -0.517 |
| **Combined sd** | **±3.79%** |
| Same, legs assumed independent | ±5.18% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 26.9% and leaving the Nepali rate 13.7% less volatile than the world price itself.

**Back-test** (132 tests, refit at each step on data available then): the 68% band held **59.1%**, the 95% band **90.9%**. Median absolute error 2.28%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.9% and 92.6%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 132 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3442.9 | +25.9% | **NPR 2,40,191** | -3.9% |
| -2% | $3551.6 | +24.0% | **NPR 2,44,127** | -2.3% |
| 0% | $3624.1 | +22.8% | **NPR 2,46,627** | -1.3% |
| +2% | $3696.6 | +21.6% | **NPR 2,49,028** | -0.3% |
| +5% | $3805.3 | +19.7% | **NPR 2,52,442** | +1.0% |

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
| **Central, 5 sessions out** | **NPR 3,006** | -3.80% |
| 68% band | NPR 2,770 — NPR 3,247 | |
| 95% band | NPR 2,599 — NPR 3,432 | |

The markup is +35.30% against a trailing median of +29.01%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6993, half-life 1.9 sessions, R²=0.363). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.71% |
| Markup reversion | -5.24pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.94%** |
| Same, legs assumed independent | ±8.7% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.8% and leaving the Nepali rate 23% less volatile than the world price itself.

**Back-test** (132 tests, refit at each step on data available then): the 68% band held **59.1%**, the 95% band **93.2%**. Median absolute error 5.04%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.2% and 85.8%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 132 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.59 | +34.5% | **NPR 2,951** | -5.6% |
| -2% | $40.84 | +31.8% | **NPR 2,984** | -4.5% |
| 0% | $41.67 | +30.1% | **NPR 3,004** | -3.9% |
| +2% | $42.5 | +28.3% | **NPR 3,022** | -3.3% |
| +5% | $43.75 | +25.6% | **NPR 3,047** | -2.5% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-16) | $42.18 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.41 / $49.7 / $64.18 |
| Distance from 50 / 200-day | -15.1% / -34.3% |
| RSI(14) | 39 (neutral) |
| Realised vol, 30d / 90d | 3.45% / 2.71% |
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

Generated 2026-12-16T19:08:43.854Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
