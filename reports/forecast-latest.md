# One-week outlook - from 2026-12-08

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,54,600 | NPR 3,335 |
| **Central, 5 sessions** | **NPR 2,55,533** | **NPR 3,255** |
| Change | +0.37% | -2.40% |
| 68% band | NPR 2,47,605 – NPR 2,67,733 | NPR 2,991 – NPR 3,524 |
| Markup now | +20.6% | +32.4% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.514 | -0.653 |
| World daily vol | 2.012% | 3.547% |
| Combined 5-session sd | ±3.89% | ±6.1% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-08) | NPR 2,54,600 | — |
| **Central, 5 sessions out** | **NPR 2,55,533** | +0.37% |
| 68% band | NPR 2,47,605 — NPR 2,67,733 | |
| 95% band | NPR 2,34,557 — NPR 2,82,778 | |

The markup is +20.59% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8557, half-life 4.4 sessions, R²=0.662). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.5% |
| Markup reversion | +0.44pp |
| Spot/markup correlation | -0.514 |
| **Combined sd** | **±3.89%** |
| Same, legs assumed independent | ±5.32% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 26.8% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (130 tests, refit at each step on data available then): the 68% band held **58.5%**, the 95% band **90.8%**. Median absolute error 2.29%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.5% and 92.5%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 130 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3588.2 | +24.1% | **NPR 2,48,928** | -2.2% |
| -2% | $3701.5 | +22.3% | **NPR 2,52,968** | -0.6% |
| 0% | $3777.1 | +21.0% | **NPR 2,55,531** | +0.4% |
| +2% | $3852.6 | +19.8% | **NPR 2,57,990** | +1.3% |
| +5% | $3965.9 | +17.9% | **NPR 2,61,484** | +2.7% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-08) | $3,801 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $3,748 / $3,966 / $4,370 |
| Distance from 50 / 200-day | -4.1% / -13.0% |
| RSI(14) | 49 (neutral) |
| Realised vol, 30d / 90d | 2.01% / 1.58% |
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
| Dec | -0.49pp | 6 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-08) | NPR 3,335 | — |
| **Central, 5 sessions out** | **NPR 3,255** | -2.40% |
| 68% band | NPR 2,991 — NPR 3,524 | |
| 95% band | NPR 2,803 — NPR 3,730 | |

The markup is +32.43% against a trailing median of +28.57%; history says about 84% of that gap decays within 5 sessions (AR(1) φ=0.6978, half-life 1.9 sessions, R²=0.365). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.93% |
| Markup reversion | -3.22pp |
| Spot/markup correlation | -0.653 |
| **Combined sd** | **±6.1%** |
| Same, legs assumed independent | ±8.94% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 31.8% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (130 tests, refit at each step on data available then): the 68% band held **58.5%**, the 95% band **93.1%**. Median absolute error 4.92%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.2% and 85.6%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 130 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $42.8 | +33.7% | **NPR 3,198** | -4.1% |
| -2% | $44.15 | +31.0% | **NPR 3,233** | -3.1% |
| 0% | $45.05 | +29.2% | **NPR 3,254** | -2.4% |
| +2% | $45.96 | +27.4% | **NPR 3,273** | -1.9% |
| +5% | $47.31 | +24.8% | **NPR 3,299** | -1.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-08) | $45.21 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $45.25 / $51.79 / $65.53 |
| Distance from 50 / 200-day | -12.7% / -31.0% |
| RSI(14) | 44 (neutral) |
| Realised vol, 30d / 90d | 3.55% / 2.76% |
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
| Dec | +3.38pp | 6 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-08T16:02:02.147Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
