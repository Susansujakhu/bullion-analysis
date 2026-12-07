# One-week outlook - from 2026-12-07

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,54,500 | NPR 3,350 |
| **Central, 5 sessions** | **NPR 2,54,614** | **NPR 3,234** |
| Change | +0.04% | -3.45% |
| 68% band | NPR 2,46,652 – NPR 2,66,909 | NPR 2,973 – NPR 3,499 |
| Markup now | +21.3% | +34.0% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.514 | -0.653 |
| World daily vol | 2.019% | 3.524% |
| Combined 5-session sd | ±3.91% | ±6.06% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-07) | NPR 2,54,500 | — |
| **Central, 5 sessions out** | **NPR 2,54,614** | +0.04% |
| 68% band | NPR 2,46,652 — NPR 2,66,909 | |
| 95% band | NPR 2,33,574 — NPR 2,81,848 | |

The markup is +21.30% against a trailing median of +21.40%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8556, half-life 4.4 sessions, R²=0.661). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.52% |
| Markup reversion | +0.05pp |
| Spot/markup correlation | -0.514 |
| **Combined sd** | **±3.91%** |
| Same, legs assumed independent | ±5.33% |

Local prices are sticky: the markup absorbs about 0.61pp of every 1% world move in the opposite direction, narrowing the band by 26.7% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (129 tests, refit at each step on data available then): the 68% band held **58.1%**, the 95% band **90.7%**. Median absolute error 2.28%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 67.9% and 92.5%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 129 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3565.7 | +24.4% | **NPR 2,48,016** | -2.5% |
| -2% | $3678.3 | +22.6% | **NPR 2,52,052** | -1.0% |
| 0% | $3753.4 | +21.4% | **NPR 2,54,614** | +0.0% |
| +2% | $3828.4 | +20.1% | **NPR 2,57,072** | +1.0% |
| +5% | $3941 | +18.3% | **NPR 2,60,567** | +2.4% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-07) | $3,800 |
| Trend | below its long-term average, short-term choppy |
| 20 / 50 / 200-day average | $3,765 / $3,973 / $4,377 |
| Distance from 50 / 200-day | -4.4% / -13.2% |
| RSI(14) | 49 (neutral) |
| Realised vol, 30d / 90d | 2.02% / 1.58% |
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
| Dec | -0.16pp | 5 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-07) | NPR 3,350 | — |
| **Central, 5 sessions out** | **NPR 3,234** | -3.45% |
| 68% band | NPR 2,973 — NPR 3,499 | |
| 95% band | NPR 2,787 — NPR 3,704 | |

The markup is +33.95% against a trailing median of +28.31%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6979, half-life 1.9 sessions, R²=0.365). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.88% |
| Markup reversion | -4.71pp |
| Spot/markup correlation | -0.653 |
| **Combined sd** | **±6.06%** |
| Same, legs assumed independent | ±8.88% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 31.8% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (129 tests, refit at each step on data available then): the 68% band held **58.1%**, the 95% band **93%**. Median absolute error 4.89%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 51.6% and 85.5%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 129 tests carry roughly 26 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $42.5 | +33.7% | **NPR 3,176** | -5.2% |
| -2% | $43.85 | +31.0% | **NPR 3,211** | -4.1% |
| 0% | $44.74 | +29.2% | **NPR 3,232** | -3.5% |
| +2% | $45.64 | +27.5% | **NPR 3,251** | -2.9% |
| +5% | $46.98 | +24.8% | **NPR 3,277** | -2.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-07) | $45.29 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $45.65 / $52.12 / $65.74 |
| Distance from 50 / 200-day | -13.1% / -31.1% |
| RSI(14) | 44 (neutral) |
| Realised vol, 30d / 90d | 3.52% / 2.75% |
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
| Dec | +2.90pp | 5 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-07T20:14:51.918Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
