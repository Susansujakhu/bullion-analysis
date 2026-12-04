# One-week outlook - from 2026-12-04

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,51,000 | NPR 3,275 |
| **Central, 5 sessions** | **NPR 2,53,646** | **NPR 3,316** |
| Change | +1.05% | +1.24% |
| 68% band | NPR 2,45,604 – NPR 2,66,123 | NPR 3,046 – NPR 3,589 |
| Markup now | +19.1% | +26.3% |
| Reversion half-life | 4.5 sessions | 1.9 sessions |
| Stickiness (corr) | -0.517 | -0.654 |
| World daily vol | 2.028% | 3.542% |
| Combined 5-session sd | ±3.92% | ±6.05% |

Silver's markup reverts roughly 2.4× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-04) | NPR 2,51,000 | — |
| **Central, 5 sessions out** | **NPR 2,53,646** | +1.05% |
| 68% band | NPR 2,45,604 — NPR 2,66,123 | |
| 95% band | NPR 2,32,455 — NPR 2,80,884 | |

The markup is +19.08% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.857, half-life 4.5 sessions, R²=0.661). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.53% |
| Markup reversion | +1.25pp |
| Spot/markup correlation | -0.517 |
| **Combined sd** | **±3.92%** |
| Same, legs assumed independent | ±5.38% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.1% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (127 tests, refit at each step on data available then): the 68% band held **57.5%**, the 95% band **90.6%**. Median absolute error 2.28%, worst 9.24%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.5% and 92.4%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 127 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3581.8 | +23.4% | **NPR 2,47,139** | -1.5% |
| -2% | $3694.9 | +21.6% | **NPR 2,51,113** | +0.1% |
| 0% | $3770.3 | +20.3% | **NPR 2,53,633** | +1.1% |
| +2% | $3845.7 | +19.1% | **NPR 2,56,047** | +2.0% |
| +5% | $3958.8 | +17.2% | **NPR 2,59,474** | +3.4% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-04) | $3,788 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $3,779 / $3,984 / $4,384 |
| Distance from 50 / 200-day | -4.9% / -13.6% |
| RSI(14) | 48 (neutral) |
| Realised vol, 30d / 90d | 2.03% / 1.59% |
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
| Dec | -0.88pp | 3 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-04) | NPR 3,275 | — |
| **Central, 5 sessions out** | **NPR 3,316** | +1.24% |
| 68% band | NPR 3,046 — NPR 3,589 | |
| 95% band | NPR 2,858 — NPR 3,798 | |

The markup is +26.26% against a trailing median of +28.13%; history says about 84% of that gap decays within 5 sessions (AR(1) φ=0.6975, half-life 1.9 sessions, R²=0.37). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.92% |
| Markup reversion | +1.56pp |
| Spot/markup correlation | -0.654 |
| **Combined sd** | **±6.05%** |
| Same, legs assumed independent | ±9.03% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 33% and leaving the Nepali rate 23.6% less volatile than the world price itself.

**Back-test** (127 tests, refit at each step on data available then): the 68% band held **57.5%**, the 95% band **92.9%**. Median absolute error 4.86%, worst 15.01%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 52.2% and 85.4%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 127 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $44.08 | +32.3% | **NPR 3,259** | -0.5% |
| -2% | $45.47 | +29.6% | **NPR 3,294** | +0.6% |
| 0% | $46.4 | +27.8% | **NPR 3,315** | +1.2% |
| +2% | $47.32 | +26.0% | **NPR 3,335** | +1.8% |
| +5% | $48.72 | +23.4% | **NPR 3,360** | +2.6% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-04) | $46.29 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $46 / $52.51 / $65.93 |
| Distance from 50 / 200-day | -11.8% / -29.8% |
| RSI(14) | 47 (neutral) |
| Realised vol, 30d / 90d | 3.54% / 2.76% |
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
| Dec | +2.07pp | 3 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-04T17:26:28.634Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
