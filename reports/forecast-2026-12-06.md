# One-week outlook - from 2026-12-06

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,57,200 | NPR 3,395 |
| **Central, 5 sessions** | **NPR 2,57,388** | **NPR 3,333** |
| Change | +0.07% | -1.83% |
| 68% band | NPR 2,49,275 – NPR 2,69,959 | NPR 3,061 – NPR 3,607 |
| Markup now | +21.2% | +31.0% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.514 | -0.653 |
| World daily vol | 2.026% | 3.538% |
| Combined 5-session sd | ±3.92% | ±6.07% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-06) | NPR 2,57,200 | — |
| **Central, 5 sessions out** | **NPR 2,57,388** | +0.07% |
| 68% band | NPR 2,49,275 — NPR 2,69,959 | |
| 95% band | NPR 2,35,976 — NPR 2,85,008 | |

The markup is +21.24% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8556, half-life 4.4 sessions, R²=0.661). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.53% |
| Markup reversion | +0.09pp |
| Spot/markup correlation | -0.514 |
| **Combined sd** | **±3.92%** |
| Same, legs assumed independent | ±5.34% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 26.7% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (128 tests, refit at each step on data available then): the 68% band held **57.8%**, the 95% band **90.6%**. Median absolute error 2.29%, worst 9.24%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.7% and 92.4%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 128 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3605.4 | +24.4% | **NPR 2,50,726** | -2.5% |
| -2% | $3719.2 | +22.6% | **NPR 2,54,801** | -0.9% |
| 0% | $3795.2 | +21.3% | **NPR 2,57,387** | +0.1% |
| +2% | $3871.1 | +20.1% | **NPR 2,59,869** | +1.0% |
| +5% | $3984.9 | +18.3% | **NPR 2,63,395** | +2.4% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-04) | $3,783 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $3,778 / $3,984 / $4,384 |
| Distance from 50 / 200-day | -5.0% / -13.7% |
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
| Dec | -0.52pp | 4 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-06) | NPR 3,395 | — |
| **Central, 5 sessions out** | **NPR 3,333** | -1.83% |
| 68% band | NPR 3,061 — NPR 3,607 | |
| 95% band | NPR 2,871 — NPR 3,819 | |

The markup is +31.03% against a trailing median of +28.13%; history says about 84% of that gap decays within 5 sessions (AR(1) φ=0.6963, half-life 1.9 sessions, R²=0.366). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.91% |
| Markup reversion | -2.43pp |
| Spot/markup correlation | -0.653 |
| **Combined sd** | **±6.07%** |
| Same, legs assumed independent | ±8.95% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 32.1% and leaving the Nepali rate 23.2% less volatile than the world price itself.

**Back-test** (128 tests, refit at each step on data available then): the 68% band held **57.8%**, the 95% band **93%**. Median absolute error 4.89%, worst 15.01%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.9% and 85.4%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 128 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $44.04 | +33.1% | **NPR 3,275** | -3.5% |
| -2% | $45.43 | +30.4% | **NPR 3,311** | -2.5% |
| 0% | $46.35 | +28.6% | **NPR 3,332** | -1.9% |
| +2% | $47.28 | +26.8% | **NPR 3,352** | -1.3% |
| +5% | $48.67 | +24.1% | **NPR 3,378** | -0.5% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-04) | $46.12 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $46 / $52.51 / $65.93 |
| Distance from 50 / 200-day | -12.2% / -30.0% |
| RSI(14) | 46 (neutral) |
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
| Dec | +2.49pp | 4 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-06T14:00:20.206Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
