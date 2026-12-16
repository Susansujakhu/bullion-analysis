# One-week outlook - from 2026-12-15

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,49,300 | NPR 3,100 |
| **Central, 5 sessions** | **NPR 2,49,327** | **NPR 3,055** |
| Change | +0.01% | -1.44% |
| 68% band | NPR 2,41,919 – NPR 2,60,673 | NPR 2,816 – NPR 3,299 |
| Markup now | +21.4% | +31.3% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.514 | -0.65 |
| World daily vol | 1.928% | 3.441% |
| Combined 5-session sd | ±3.75% | ±5.91% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-15) | NPR 2,49,300 | — |
| **Central, 5 sessions out** | **NPR 2,49,327** | +0.01% |
| 68% band | NPR 2,41,919 — NPR 2,60,673 | |
| 95% band | NPR 2,29,683 — NPR 2,74,848 | |

The markup is +21.38% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8555, half-life 4.4 sessions, R²=0.662). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.31% |
| Markup reversion | +0.01pp |
| Spot/markup correlation | -0.514 |
| **Combined sd** | **±3.75%** |
| Same, legs assumed independent | ±5.15% |

Local prices are sticky: the markup absorbs about 0.61pp of every 1% world move in the opposite direction, narrowing the band by 27.2% and leaving the Nepali rate 13.1% less volatile than the world price itself.

**Back-test** (131 tests, refit at each step on data available then): the 68% band held **58.8%**, the 95% band **90.8%**. Median absolute error 2.28%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.7% and 92.5%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 131 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3511.4 | +24.5% | **NPR 2,42,852** | -2.6% |
| -2% | $3622.3 | +22.6% | **NPR 2,46,813** | -1.0% |
| 0% | $3696.2 | +21.4% | **NPR 2,49,327** | +0.0% |
| +2% | $3770.1 | +20.2% | **NPR 2,51,741** | +1.0% |
| +5% | $3881 | +18.3% | **NPR 2,55,172** | +2.4% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-16) | $3,705 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $3,693 / $3,913 / $4,326 |
| Distance from 50 / 200-day | -5.3% / -14.4% |
| RSI(14) | 43 (neutral) |
| Realised vol, 30d / 90d | 1.93% / 1.52% |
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
| Dec | -0.16pp | 7 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-15) | NPR 3,100 | — |
| **Central, 5 sessions out** | **NPR 3,055** | -1.44% |
| 68% band | NPR 2,816 — NPR 3,299 | |
| 95% band | NPR 2,643 — NPR 3,486 | |

The markup is +31.29% against a trailing median of +29.01%; history says about 84% of that gap decays within 5 sessions (AR(1) φ=0.6976, half-life 1.9 sessions, R²=0.365). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.69% |
| Markup reversion | -1.9pp |
| Spot/markup correlation | -0.65 |
| **Combined sd** | **±5.91%** |
| Same, legs assumed independent | ±8.74% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 32.4% and leaving the Nepali rate 23.2% less volatile than the world price itself.

**Back-test** (131 tests, refit at each step on data available then): the 68% band held **58.8%**, the 95% band **93.1%**. Median absolute error 4.92%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 50.9% and 85.7%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 131 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.37 | +33.8% | **NPR 3,001** | -3.2% |
| -2% | $41.64 | +31.1% | **NPR 3,035** | -2.1% |
| 0% | $42.49 | +29.4% | **NPR 3,055** | -1.4% |
| +2% | $43.34 | +27.6% | **NPR 3,074** | -0.8% |
| +5% | $44.62 | +25.0% | **NPR 3,098** | -0.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-16) | $42.75 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.43 / $49.72 / $64.19 |
| Distance from 50 / 200-day | -14.0% / -33.4% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 3.44% / 2.71% |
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
| Dec | +2.90pp | 7 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-16T03:57:24.883Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
