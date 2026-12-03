# One-week outlook - from 2026-12-03

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,49,700 | NPR 3,355 |
| **Central, 5 sessions** | **NPR 2,50,684** | **NPR 3,311** |
| Change | +0.39% | -1.32% |
| 68% band | NPR 2,42,695 – NPR 2,63,015 | NPR 3,028 – NPR 3,597 |
| Markup now | +20.5% | +30.1% |
| Reversion half-life | 4.5 sessions | 1.9 sessions |
| Stickiness (corr) | -0.516 | -0.654 |
| World daily vol | 2.026% | 3.679% |
| Combined 5-session sd | ±3.92% | ±6.33% |

Silver's markup reverts roughly 2.4× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-03) | NPR 2,49,700 | — |
| **Central, 5 sessions out** | **NPR 2,50,684** | +0.39% |
| 68% band | NPR 2,42,695 — NPR 2,63,015 | |
| 95% band | NPR 2,29,690 — NPR 2,77,566 | |

The markup is +20.52% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8566, half-life 4.5 sessions, R²=0.66). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.53% |
| Markup reversion | +0.47pp |
| Spot/markup correlation | -0.516 |
| **Combined sd** | **±3.92%** |
| Same, legs assumed independent | ±5.36% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 26.9% and leaving the Nepali rate 13.6% less volatile than the world price itself.

**Back-test** (126 tests, refit at each step on data available then): the 68% band held **57.1%**, the 95% band **90.5%**. Median absolute error 2.28%, worst 9.24%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.3% and 92.3%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 126 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3538.9 | +24.1% | **NPR 2,44,221** | -2.2% |
| -2% | $3650.6 | +22.2% | **NPR 2,48,175** | -0.6% |
| 0% | $3725.1 | +21.0% | **NPR 2,50,683** | +0.4% |
| +2% | $3799.6 | +19.8% | **NPR 2,53,088** | +1.4% |
| +5% | $3911.4 | +17.9% | **NPR 2,56,504** | +2.7% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-03) | $3,745 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,794 / $3,993 / $4,390 |
| Distance from 50 / 200-day | -6.2% / -14.7% |
| RSI(14) | 45 (neutral) |
| Realised vol, 30d / 90d | 2.03% / 1.58% |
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
| Dec | -0.02pp | 2 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-03) | NPR 3,355 | — |
| **Central, 5 sessions out** | **NPR 3,311** | -1.32% |
| 68% band | NPR 3,028 — NPR 3,597 | |
| 95% band | NPR 2,834 — NPR 3,816 | |

The markup is +30.08% against a trailing median of +28.01%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6986, half-life 1.9 sessions, R²=0.37). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±8.23% |
| Markup reversion | -1.73pp |
| Spot/markup correlation | -0.654 |
| **Combined sd** | **±6.33%** |
| Same, legs assumed independent | ±9.25% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 31.6% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (126 tests, refit at each step on data available then): the 68% band held **57.1%**, the 95% band **92.9%**. Median absolute error 4.86%, worst 15.01%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.9% and 85.3%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 126 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $44.06 | +32.8% | **NPR 3,254** | -3.0% |
| -2% | $45.45 | +30.1% | **NPR 3,289** | -2.0% |
| 0% | $46.38 | +28.4% | **NPR 3,310** | -1.3% |
| +2% | $47.3 | +26.6% | **NPR 3,330** | -0.8% |
| +5% | $48.69 | +23.9% | **NPR 3,355** | +0.0% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-03) | $46.56 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $46.33 / $52.87 / $66.09 |
| Distance from 50 / 200-day | -11.9% / -29.6% |
| RSI(14) | 47 (neutral) |
| Realised vol, 30d / 90d | 3.68% / 2.79% |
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
| Dec | +3.26pp | 2 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-03T10:40:10.733Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
