# One-week outlook - from 2026-12-29

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,48,700 | NPR 3,155 |
| **Central, 5 sessions** | **NPR 2,45,759** | **NPR 3,073** |
| Change | -1.18% | -2.58% |
| 68% band | NPR 2,39,262 – NPR 2,55,343 | NPR 2,841 – NPR 3,312 |
| Markup now | +25.0% | +35.1% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.52 | -0.651 |
| World daily vol | 1.854% | 3.452% |
| Combined 5-session sd | ±3.58% | ±5.95% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-29) | NPR 2,48,700 | — |
| **Central, 5 sessions out** | **NPR 2,45,759** | -1.18% |
| 68% band | NPR 2,39,262 — NPR 2,55,343 | |
| 95% band | NPR 2,27,792 — NPR 2,69,073 | |

The markup is +24.96% against a trailing median of +22.23%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8538, half-life 4.4 sessions, R²=0.655). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.15% |
| Markup reversion | -1.49pp |
| Spot/markup correlation | -0.52 |
| **Combined sd** | **±3.58%** |
| Same, legs assumed independent | ±4.94% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.5% and leaving the Nepali rate 13.6% less volatile than the world price itself.

**Back-test** (143 tests, refit at each step on data available then): the 68% band held **62.2%**, the 95% band **91.6%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 69.9% and 93.1%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 143 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3384 | +26.6% | **NPR 2,39,333** | -3.8% |
| -2% | $3490.8 | +24.7% | **NPR 2,43,252** | -2.2% |
| 0% | $3562.1 | +23.5% | **NPR 2,45,741** | -1.2% |
| +2% | $3633.3 | +22.2% | **NPR 2,48,131** | -0.2% |
| +5% | $3740.2 | +20.4% | **NPR 2,51,531** | +1.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-29) | $3,587 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,696 / $3,827 / $4,266 |
| Distance from 50 / 200-day | -6.3% / -15.9% |
| RSI(14) | 39 (neutral) |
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
| **Central, 5 sessions out** | **NPR 3,073** | -2.58% |
| 68% band | NPR 2,841 — NPR 3,312 | |
| 95% band | NPR 2,658 — NPR 3,504 | |

The markup is +35.13% against a trailing median of +30.88%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6992, half-life 1.9 sessions, R²=0.357). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.72% |
| Markup reversion | -3.54pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.95%** |
| Same, legs assumed independent | ±8.67% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.4% and leaving the Nepali rate 22.9% less volatile than the world price itself.

**Back-test** (143 tests, refit at each step on data available then): the 68% band held **62.2%**, the 95% band **93.7%**. Median absolute error 4.84%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 54.3% and 86.7%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 143 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.7 | +36.0% | **NPR 3,017** | -4.4% |
| -2% | $40.95 | +33.4% | **NPR 3,051** | -3.3% |
| 0% | $41.79 | +31.6% | **NPR 3,072** | -2.6% |
| +2% | $42.62 | +29.8% | **NPR 3,092** | -2.0% |
| +5% | $43.88 | +27.2% | **NPR 3,118** | -1.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-29) | $42.14 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.17 / $47.05 / $62.5 |
| Distance from 50 / 200-day | -10.4% / -32.6% |
| RSI(14) | 43 (neutral) |
| Realised vol, 30d / 90d | 3.45% / 2.74% |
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
| Dec | +2.90pp | 19 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-29T15:28:06.374Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
