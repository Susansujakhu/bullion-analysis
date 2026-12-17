# One-week outlook - from 2026-12-17

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,49,900 | NPR 3,150 |
| **Central, 5 sessions** | **NPR 2,48,220** | **NPR 3,099** |
| Change | -0.67% | -1.61% |
| 68% band | NPR 2,41,066 – NPR 2,59,093 | NPR 2,855 – NPR 3,349 |
| Markup now | +23.0% | +32.0% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.651 |
| World daily vol | 1.893% | 3.48% |
| Combined 5-session sd | ±3.67% | ±5.98% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-17) | NPR 2,49,900 | — |
| **Central, 5 sessions out** | **NPR 2,48,220** | -0.67% |
| 68% band | NPR 2,41,066 — NPR 2,59,093 | |
| 95% band | NPR 2,29,147 — NPR 2,72,963 | |

The markup is +22.97% against a trailing median of +21.45%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8545, half-life 4.4 sessions, R²=0.658). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.23% |
| Markup reversion | -0.83pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.67%** |
| Same, legs assumed independent | ±5.06% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.5% and leaving the Nepali rate 13.3% less volatile than the world price itself.

**Back-test** (133 tests, refit at each step on data available then): the 68% band held **59.4%**, the 95% band **91%**. Median absolute error 2.28%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 68.1% and 92.6%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 133 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3490.6 | +25.2% | **NPR 2,41,778** | -3.3% |
| -2% | $3600.8 | +23.4% | **NPR 2,45,715** | -1.7% |
| 0% | $3674.3 | +22.1% | **NPR 2,48,214** | -0.7% |
| +2% | $3747.8 | +20.9% | **NPR 2,50,613** | +0.3% |
| +5% | $3858 | +19.1% | **NPR 2,54,022** | +1.6% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-17) | $3,697 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $3,688 / $3,902 / $4,318 |
| Distance from 50 / 200-day | -5.3% / -14.4% |
| RSI(14) | 44 (neutral) |
| Realised vol, 30d / 90d | 1.89% / 1.55% |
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
| Dec | -0.10pp | 9 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-17) | NPR 3,150 | — |
| **Central, 5 sessions out** | **NPR 3,099** | -1.61% |
| 68% band | NPR 2,855 — NPR 3,349 | |
| 95% band | NPR 2,677 — NPR 3,541 | |

The markup is +31.98% against a trailing median of +29.42%; history says about 84% of that gap decays within 5 sessions (AR(1) φ=0.6975, half-life 1.9 sessions, R²=0.362). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.78% |
| Markup reversion | -2.14pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.98%** |
| Same, legs assumed independent | ±8.81% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 32.1% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (133 tests, refit at each step on data available then): the 68% band held **59.4%**, the 95% band **93.2%**. Median absolute error 5.04%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.5% and 85.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 133 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.99 | +34.3% | **NPR 3,044** | -3.4% |
| -2% | $42.29 | +31.6% | **NPR 3,078** | -2.3% |
| 0% | $43.15 | +29.8% | **NPR 3,099** | -1.6% |
| +2% | $44.02 | +28.1% | **NPR 3,118** | -1.0% |
| +5% | $45.31 | +25.4% | **NPR 3,143** | -0.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-17) | $43.42 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $43.29 / $49.36 / $63.98 |
| Distance from 50 / 200-day | -12.0% / -32.1% |
| RSI(14) | 44 (neutral) |
| Realised vol, 30d / 90d | 3.48% / 2.79% |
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
| Dec | +2.90pp | 9 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-17T11:18:19.126Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
