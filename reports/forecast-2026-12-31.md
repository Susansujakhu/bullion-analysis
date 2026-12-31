# One-week outlook - from 2026-12-31

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,46,900 | NPR 3,140 |
| **Central, 5 sessions** | **NPR 2,45,629** | **NPR 3,108** |
| Change | -0.51% | -1.01% |
| 68% band | NPR 2,39,074 – NPR 2,55,195 | NPR 2,872 – NPR 3,349 |
| Markup now | +23.4% | +33.0% |
| Reversion half-life | 4.3 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.65 |
| World daily vol | 1.87% | 3.485% |
| Combined 5-session sd | ±3.62% | ±6.01% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-31) | NPR 2,46,900 | — |
| **Central, 5 sessions out** | **NPR 2,45,629** | -0.51% |
| 68% band | NPR 2,39,074 — NPR 2,55,195 | |
| 95% band | NPR 2,27,589 — NPR 2,69,070 | |

The markup is +23.40% against a trailing median of +22.24%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8527, half-life 4.3 sessions, R²=0.654). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.18% |
| Markup reversion | -0.64pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.62%** |
| Same, legs assumed independent | ±4.98% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.3% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (145 tests, refit at each step on data available then): the 68% band held **62.8%**, the 95% band **91.7%**. Median absolute error 2.15%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 70.3% and 93.1%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 145 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3378.6 | +25.9% | **NPR 2,39,238** | -3.1% |
| -2% | $3485.3 | +24.0% | **NPR 2,43,145** | -1.5% |
| 0% | $3556.5 | +22.8% | **NPR 2,45,626** | -0.5% |
| +2% | $3627.6 | +21.5% | **NPR 2,48,007** | +0.5% |
| +5% | $3734.3 | +19.7% | **NPR 2,51,392** | +1.8% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-31) | $3,567 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,684 / $3,802 / $4,251 |
| Distance from 50 / 200-day | -6.2% / -16.1% |
| RSI(14) | 39 (neutral) |
| Realised vol, 30d / 90d | 1.87% / 1.51% |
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
| Dec | +0.59pp | 21 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-31) | NPR 3,140 | — |
| **Central, 5 sessions out** | **NPR 3,108** | -1.01% |
| 68% band | NPR 2,872 — NPR 3,349 | |
| 95% band | NPR 2,685 — NPR 3,547 | |

The markup is +33.04% against a trailing median of +31.41%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6988, half-life 1.9 sessions, R²=0.357). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.79% |
| Markup reversion | -1.35pp |
| Spot/markup correlation | -0.65 |
| **Combined sd** | **±6.01%** |
| Same, legs assumed independent | ±8.76% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.4% and leaving the Nepali rate 22.8% less volatile than the world price itself.

**Back-test** (145 tests, refit at each step on data available then): the 68% band held **62.8%**, the 95% band **93.8%**. Median absolute error 4.81%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 54.9% and 86.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 145 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.86 | +36.1% | **NPR 3,051** | -2.8% |
| -2% | $41.11 | +33.5% | **NPR 3,087** | -1.7% |
| 0% | $41.95 | +31.7% | **NPR 3,108** | -1.0% |
| +2% | $42.79 | +29.9% | **NPR 3,128** | -0.4% |
| +5% | $44.05 | +27.3% | **NPR 3,154** | +0.5% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-31) | $42.24 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $42.9 / $46.39 / $62.11 |
| Distance from 50 / 200-day | -8.9% / -32.0% |
| RSI(14) | 45 (neutral) |
| Realised vol, 30d / 90d | 3.48% / 2.78% |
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
| Dec | +2.90pp | 21 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-31T12:45:39.571Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
