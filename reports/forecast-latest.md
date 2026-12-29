# One-week outlook - from 2026-12-29

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,48,700 | NPR 3,155 |
| **Central, 5 sessions** | **NPR 2,46,872** | **NPR 3,104** |
| Change | -0.73% | -1.63% |
| 68% band | NPR 2,40,335 – NPR 2,56,515 | NPR 2,868 – NPR 3,345 |
| Markup now | +23.9% | +33.5% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.519 | -0.651 |
| World daily vol | 1.854% | 3.471% |
| Combined 5-session sd | ±3.59% | ±5.98% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-29) | NPR 2,48,700 | — |
| **Central, 5 sessions out** | **NPR 2,46,872** | -0.73% |
| 68% band | NPR 2,40,335 — NPR 2,56,515 | |
| 95% band | NPR 2,28,797 — NPR 2,70,331 | |

The markup is +23.91% against a trailing median of +22.23%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8536, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.15% |
| Markup reversion | -0.91pp |
| Spot/markup correlation | -0.519 |
| **Combined sd** | **±3.59%** |
| Same, legs assumed independent | ±4.95% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.5% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (143 tests, refit at each step on data available then): the 68% band held **62.2%**, the 95% band **91.6%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 69.9% and 93.1%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 143 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3412.6 | +26.1% | **NPR 2,40,437** | -3.3% |
| -2% | $3520.4 | +24.2% | **NPR 2,44,369** | -1.7% |
| 0% | $3592.2 | +23.0% | **NPR 2,46,865** | -0.7% |
| +2% | $3664.1 | +21.8% | **NPR 2,49,263** | +0.2% |
| +5% | $3771.9 | +19.9% | **NPR 2,52,672** | +1.6% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-29) | $3,604 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,696 / $3,827 / $4,266 |
| Distance from 50 / 200-day | -5.8% / -15.5% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 1.85% / 1.53% |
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
| Dec | +0.51pp | 19 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-29) | NPR 3,155 | — |
| **Central, 5 sessions out** | **NPR 3,104** | -1.63% |
| 68% band | NPR 2,868 — NPR 3,345 | |
| 95% band | NPR 2,683 — NPR 3,541 | |

The markup is +33.51% against a trailing median of +30.88%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6987, half-life 1.9 sessions, R²=0.358). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.76% |
| Markup reversion | -2.19pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.98%** |
| Same, legs assumed independent | ±8.73% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.5% and leaving the Nepali rate 22.9% less volatile than the world price itself.

**Back-test** (143 tests, refit at each step on data available then): the 68% band held **62.2%**, the 95% band **93.7%**. Median absolute error 4.84%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 54.3% and 86.7%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 143 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.18 | +35.7% | **NPR 3,047** | -3.4% |
| -2% | $41.45 | +33.1% | **NPR 3,082** | -2.3% |
| 0% | $42.29 | +31.3% | **NPR 3,103** | -1.6% |
| +2% | $43.14 | +29.6% | **NPR 3,123** | -1.0% |
| +5% | $44.41 | +26.9% | **NPR 3,149** | -0.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-29) | $42.49 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.19 / $47.06 / $62.51 |
| Distance from 50 / 200-day | -9.7% / -32.0% |
| RSI(14) | 45 (neutral) |
| Realised vol, 30d / 90d | 3.47% / 2.75% |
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
| Dec | +2.63pp | 19 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-29T13:55:31.931Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
