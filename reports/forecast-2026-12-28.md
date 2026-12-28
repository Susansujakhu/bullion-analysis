# One-week outlook - from 2026-12-28

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,46,200 | NPR 3,095 |
| **Central, 5 sessions** | **NPR 2,45,484** | **NPR 3,057** |
| Change | -0.29% | -1.24% |
| 68% band | NPR 2,38,970 – NPR 2,55,146 | NPR 2,827 – NPR 3,293 |
| Markup now | +22.9% | +32.6% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.519 | -0.651 |
| World daily vol | 1.856% | 3.433% |
| Combined 5-session sd | ±3.59% | ±5.9% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-28) | NPR 2,46,200 | — |
| **Central, 5 sessions out** | **NPR 2,45,484** | -0.29% |
| 68% band | NPR 2,38,970 — NPR 2,55,146 | |
| 95% band | NPR 2,27,432 — NPR 2,68,910 | |

The markup is +22.88% against a trailing median of +22.22%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8534, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.15% |
| Markup reversion | -0.36pp |
| Spot/markup correlation | -0.519 |
| **Combined sd** | **±3.59%** |
| Same, legs assumed independent | ±4.97% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.6% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (142 tests, refit at each step on data available then): the 68% band held **62%**, the 95% band **91.5%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 69.8% and 93%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 142 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3406.6 | +25.6% | **NPR 2,39,115** | -2.9% |
| -2% | $3514.2 | +23.8% | **NPR 2,43,010** | -1.3% |
| 0% | $3585.9 | +22.5% | **NPR 2,45,483** | -0.3% |
| +2% | $3657.6 | +21.3% | **NPR 2,47,856** | +0.7% |
| +5% | $3765.2 | +19.4% | **NPR 2,51,229** | +2.0% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-28) | $3,599 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,699 / $3,838 / $4,273 |
| Distance from 50 / 200-day | -6.2% / -15.8% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 1.86% / 1.54% |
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
| Dec | +0.45pp | 18 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-28) | NPR 3,095 | — |
| **Central, 5 sessions out** | **NPR 3,057** | -1.24% |
| 68% band | NPR 2,827 — NPR 3,293 | |
| 95% band | NPR 2,647 — NPR 3,482 | |

The markup is +32.65% against a trailing median of +30.67%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6984, half-life 1.9 sessions, R²=0.359). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.68% |
| Markup reversion | -1.65pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.9%** |
| Same, legs assumed independent | ±8.67% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.9% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (142 tests, refit at each step on data available then): the 68% band held **62%**, the 95% band **93.7%**. Median absolute error 4.84%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 54.1% and 86.6%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 142 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.67 | +35.4% | **NPR 3,002** | -3.0% |
| -2% | $40.92 | +32.8% | **NPR 3,036** | -1.9% |
| 0% | $41.76 | +31.0% | **NPR 3,056** | -1.2% |
| +2% | $42.59 | +29.2% | **NPR 3,076** | -0.6% |
| +5% | $43.85 | +26.6% | **NPR 3,101** | +0.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-28) | $41.9 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.23 / $47.36 / $62.7 |
| Distance from 50 / 200-day | -11.5% / -33.2% |
| RSI(14) | 42 (neutral) |
| Realised vol, 30d / 90d | 3.43% / 2.76% |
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
| Dec | +2.59pp | 18 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-28T14:47:15.911Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
