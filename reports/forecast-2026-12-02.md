# One-week outlook - from 2026-12-02

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,44,300 | NPR 3,170 |
| **Central, 5 sessions** | **NPR 2,43,393** | **NPR 3,083** |
| Change | -0.37% | -2.75% |
| 68% band | NPR 2,35,806 – NPR 2,55,031 | NPR 2,835 – NPR 3,325 |
| Markup now | +22.3% | +32.5% |
| Reversion half-life | 4.5 sessions | 1.9 sessions |
| Stickiness (corr) | -0.514 | -0.655 |
| World daily vol | 1.961% | 3.445% |
| Combined 5-session sd | ±3.8% | ±5.89% |

Silver's markup reverts roughly 2.4× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-02) | NPR 2,44,300 | — |
| **Central, 5 sessions out** | **NPR 2,43,393** | -0.37% |
| 68% band | NPR 2,35,806 — NPR 2,55,031 | |
| 95% band | NPR 2,23,494 — NPR 2,68,710 | |

The markup is +22.25% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.857, half-life 4.5 sessions, R²=0.66). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.39% |
| Markup reversion | -0.45pp |
| Spot/markup correlation | -0.514 |
| **Combined sd** | **±3.8%** |
| Same, legs assumed independent | ±5.22% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.1% and leaving the Nepali rate 13.3% less volatile than the world price itself.

**Back-test** (125 tests, refit at each step on data available then): the 68% band held **56.8%**, the 95% band **90.4%**. Median absolute error 2.27%, worst 9.24%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.1% and 92.3%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 125 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3420.9 | +24.9% | **NPR 2,37,093** | -3.0% |
| -2% | $3528.9 | +23.0% | **NPR 2,40,946** | -1.4% |
| 0% | $3600.9 | +21.8% | **NPR 2,43,392** | -0.4% |
| +2% | $3672.9 | +20.6% | **NPR 2,45,738** | +0.6% |
| +5% | $3781 | +18.7% | **NPR 2,49,072** | +1.9% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-02) | $3,628 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,807 / $4,004 / $4,396 |
| Distance from 50 / 200-day | -9.4% / -17.5% |
| RSI(14) | 37 (neutral) |
| Realised vol, 30d / 90d | 1.96% / 1.56% |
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
| Dec | +0.85pp | 1 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-02) | NPR 3,170 | — |
| **Central, 5 sessions out** | **NPR 3,083** | -2.75% |
| 68% band | NPR 2,835 — NPR 3,325 | |
| 95% band | NPR 2,668 — NPR 3,519 | |

The markup is +32.45% against a trailing median of +28.01%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6993, half-life 1.9 sessions, R²=0.37). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.7% |
| Markup reversion | -3.7pp |
| Spot/markup correlation | -0.655 |
| **Combined sd** | **±5.89%** |
| Same, legs assumed independent | ±8.75% |

Local prices are sticky: the markup absorbs about 0.90pp of every 1% world move in the opposite direction, narrowing the band by 32.8% and leaving the Nepali rate 23.6% less volatile than the world price itself.

**Back-test** (125 tests, refit at each step on data available then): the 68% band held **57.6%**, the 95% band **92.8%**. Median absolute error 4.84%, worst 15.01%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 52.3% and 85.8%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 125 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.97 | +33.2% | **NPR 3,029** | -4.4% |
| -2% | $42.26 | +30.5% | **NPR 3,062** | -3.4% |
| 0% | $43.13 | +28.8% | **NPR 3,081** | -2.8% |
| +2% | $43.99 | +27.0% | **NPR 3,099** | -2.2% |
| +5% | $45.28 | +24.3% | **NPR 3,123** | -1.5% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-02) | $43.29 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $46.56 / $53.21 / $66.24 |
| Distance from 50 / 200-day | -18.6% / -34.6% |
| RSI(14) | 37 (neutral) |
| Realised vol, 30d / 90d | 3.44% / 2.71% |
| Resistance above | $52.56, $60.02, $61.17 |
| Support below | **none** — at or below every swing low in the lookback |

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
| Dec | +4.44pp | 1 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-02T06:10:14.765Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
