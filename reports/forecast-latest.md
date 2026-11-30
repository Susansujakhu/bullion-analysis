# One-week outlook - from 2026-11-30

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,49,100 | NPR 3,250 |
| **Central, 5 sessions** | **NPR 2,48,843** | **NPR 3,127** |
| Change | -0.10% | -3.80% |
| 68% band | NPR 2,41,058 – NPR 2,60,721 | NPR 2,873 – NPR 3,367 |
| Markup now | +21.6% | +34.1% |
| Reversion half-life | 4.5 sessions | 1.9 sessions |
| Stickiness (corr) | -0.514 | -0.656 |
| World daily vol | 1.953% | 3.455% |
| Combined 5-session sd | ±3.79% | ±5.91% |

Silver's markup reverts roughly 2.4× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-11-30) | NPR 2,49,100 | — |
| **Central, 5 sessions out** | **NPR 2,48,843** | -0.10% |
| 68% band | NPR 2,41,058 — NPR 2,60,721 | |
| 95% band | NPR 2,28,479 — NPR 2,74,648 | |

The markup is +21.61% against a trailing median of +21.37%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.857, half-life 4.5 sessions, R²=0.66). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.37% |
| Markup reversion | -0.13pp |
| Spot/markup correlation | -0.514 |
| **Combined sd** | **±3.79%** |
| Same, legs assumed independent | ±5.21% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.2% and leaving the Nepali rate 13.1% less volatile than the world price itself.

**Back-test** (124 tests, refit at each step on data available then): the 68% band held **56.5%**, the 95% band **90.3%**. Median absolute error 2.27%, worst 9.24%. **Miscalibrated — weight this projection accordingly.**

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 66.9% and 92.2%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 124 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3480.9 | +24.6% | **NPR 2,42,427** | -2.7% |
| -2% | $3590.8 | +22.7% | **NPR 2,46,352** | -1.1% |
| 0% | $3664.1 | +21.5% | **NPR 2,48,842** | -0.1% |
| +2% | $3737.4 | +20.2% | **NPR 2,51,231** | +0.9% |
| +5% | $3847.3 | +18.4% | **NPR 2,54,624** | +2.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-11-30) | $3,659 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,840 / $4,034 / $4,409 |
| Distance from 50 / 200-day | -9.3% / -17.0% |
| RSI(14) | 38 (neutral) |
| Realised vol, 30d / 90d | 1.95% / 1.55% |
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

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-11-30) | NPR 3,250 | — |
| **Central, 5 sessions out** | **NPR 3,127** | -3.80% |
| 68% band | NPR 2,873 — NPR 3,367 | |
| 95% band | NPR 2,704 — NPR 3,572 | |

The markup is +34.10% against a trailing median of +27.87%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6992, half-life 1.9 sessions, R²=0.369). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.73% |
| Markup reversion | -5.19pp |
| Spot/markup correlation | -0.656 |
| **Combined sd** | **±5.91%** |
| Same, legs assumed independent | ±8.75% |

Local prices are sticky: the markup absorbs about 0.90pp of every 1% world move in the opposite direction, narrowing the band by 32.5% and leaving the Nepali rate 23.5% less volatile than the world price itself.

**Back-test** (124 tests, refit at each step on data available then): the 68% band held **58.1%**, the 95% band **92.7%**. Median absolute error 4.84%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 52.6% and 85.7%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 124 tests carry roughly 25 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $41.18 | +33.4% | **NPR 3,071** | -5.5% |
| -2% | $42.48 | +30.7% | **NPR 3,104** | -4.5% |
| 0% | $43.35 | +28.9% | **NPR 3,124** | -3.9% |
| +2% | $44.22 | +27.1% | **NPR 3,142** | -3.3% |
| +5% | $45.52 | +24.4% | **NPR 3,166** | -2.6% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-11-30) | $43.24 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $47.29 / $54.13 / $66.57 |
| Distance from 50 / 200-day | -20.1% / -35.0% |
| RSI(14) | 36 (neutral) |
| Realised vol, 30d / 90d | 3.46% / 2.71% |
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

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-11-30T19:45:03.810Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
