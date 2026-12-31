# One-week outlook - from 2026-12-31

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,46,900 | NPR 3,140 |
| **Central, 5 sessions** | **NPR 2,46,389** | **NPR 3,158** |
| Change | -0.21% | +0.57% |
| 68% band | NPR 2,39,774 – NPR 2,56,044 | NPR 2,913 – NPR 3,408 |
| Markup now | +22.7% | +30.5% |
| Reversion half-life | 4.3 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.651 |
| World daily vol | 1.883% | 3.561% |
| Combined 5-session sd | ±3.64% | ±6.14% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-31) | NPR 2,46,900 | — |
| **Central, 5 sessions out** | **NPR 2,46,389** | -0.21% |
| 68% band | NPR 2,39,774 — NPR 2,56,044 | |
| 95% band | NPR 2,28,189 — NPR 2,70,051 | |

The markup is +22.70% against a trailing median of +22.24%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8524, half-life 4.3 sessions, R²=0.654). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.21% |
| Markup reversion | -0.25pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.64%** |
| Same, legs assumed independent | ±5.01% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.4% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (145 tests, refit at each step on data available then): the 68% band held **62.8%**, the 95% band **91.7%**. Median absolute error 2.15%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 70.3% and 93.1%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 145 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3397.9 | +25.6% | **NPR 2,39,999** | -2.8% |
| -2% | $3505.2 | +23.7% | **NPR 2,43,908** | -1.2% |
| 0% | $3576.7 | +22.4% | **NPR 2,46,389** | -0.2% |
| +2% | $3648.2 | +21.2% | **NPR 2,48,770** | +0.8% |
| +5% | $3755.5 | +19.4% | **NPR 2,52,154** | +2.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-31) | $3,584 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,685 / $3,802 / $4,251 |
| Distance from 50 / 200-day | -5.8% / -15.7% |
| RSI(14) | 41 (neutral) |
| Realised vol, 30d / 90d | 1.88% / 1.52% |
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
| Dec | +0.51pp | 21 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-31) | NPR 3,140 | — |
| **Central, 5 sessions out** | **NPR 3,158** | +0.57% |
| 68% band | NPR 2,913 — NPR 3,408 | |
| 95% band | NPR 2,719 — NPR 3,614 | |

The markup is +30.52% against a trailing median of +31.41%; history says about 84% of that gap decays within 5 sessions (AR(1) φ=0.6975, half-life 1.9 sessions, R²=0.356). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.96% |
| Markup reversion | +0.75pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±6.14%** |
| Same, legs assumed independent | ±8.95% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.4% and leaving the Nepali rate 22.9% less volatile than the world price itself.

**Back-test** (145 tests, refit at each step on data available then): the 68% band held **62.8%**, the 95% band **93.8%**. Median absolute error 4.81%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 54.9% and 86.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 145 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.63 | +35.7% | **NPR 3,101** | -1.3% |
| -2% | $41.91 | +33.0% | **NPR 3,136** | -0.1% |
| 0% | $42.76 | +31.3% | **NPR 3,158** | +0.6% |
| +2% | $43.62 | +29.5% | **NPR 3,178** | +1.2% |
| +5% | $44.9 | +26.9% | **NPR 3,205** | +2.0% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-31) | $42.81 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $42.93 / $46.4 / $62.12 |
| Distance from 50 / 200-day | -7.7% / -31.1% |
| RSI(14) | 47 (neutral) |
| Realised vol, 30d / 90d | 3.56% / 2.81% |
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

Generated 2026-12-31T14:55:08.857Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
