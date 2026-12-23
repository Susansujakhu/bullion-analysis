# One-week outlook - from 2026-12-23

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,45,600 | NPR 3,045 |
| **Central, 5 sessions** | **NPR 2,44,650** | **NPR 3,000** |
| Change | -0.39% | -1.48% |
| 68% band | NPR 2,37,893 – NPR 2,54,834 | NPR 2,770 – NPR 3,237 |
| Markup now | +22.7% | +32.5% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.651 |
| World daily vol | 1.9% | 3.461% |
| Combined 5-session sd | ±3.68% | ±5.95% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-23) | NPR 2,45,600 | — |
| **Central, 5 sessions out** | **NPR 2,44,650** | -0.39% |
| 68% band | NPR 2,37,893 — NPR 2,54,834 | |
| 95% band | NPR 2,26,064 — NPR 2,68,793 | |

The markup is +22.74% against a trailing median of +21.87%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8539, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.25% |
| Markup reversion | -0.48pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.68%** |
| Same, legs assumed independent | ±5.06% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.4% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (138 tests, refit at each step on data available then): the 68% band held **60.9%**, the 95% band **91.3%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 69% and 92.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 138 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3422.9 | +25.4% | **NPR 2,38,310** | -3.0% |
| -2% | $3531 | +23.5% | **NPR 2,42,187** | -1.4% |
| 0% | $3603 | +22.3% | **NPR 2,44,648** | -0.4% |
| +2% | $3675.1 | +21.0% | **NPR 2,47,010** | +0.6% |
| +5% | $3783.2 | +19.2% | **NPR 2,50,366** | +1.9% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-23) | $3,617 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,696 / $3,859 / $4,288 |
| Distance from 50 / 200-day | -6.3% / -15.6% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 1.90% / 1.56% |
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
| Dec | +0.72pp | 14 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-23) | NPR 3,045 | — |
| **Central, 5 sessions out** | **NPR 3,000** | -1.48% |
| 68% band | NPR 2,770 — NPR 3,237 | |
| 95% band | NPR 2,594 — NPR 3,423 | |

The markup is +32.48% against a trailing median of +30.11%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6984, half-life 1.9 sessions, R²=0.359). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.74% |
| Markup reversion | -1.97pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.95%** |
| Same, legs assumed independent | ±8.75% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.9% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (138 tests, refit at each step on data available then): the 68% band held **60.9%**, the 95% band **93.5%**. Median absolute error 4.89%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 53% and 86.3%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 138 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.32 | +34.9% | **NPR 2,946** | -3.2% |
| -2% | $40.56 | +32.3% | **NPR 2,979** | -2.1% |
| 0% | $41.39 | +30.5% | **NPR 3,000** | -1.5% |
| +2% | $42.21 | +28.7% | **NPR 3,018** | -0.9% |
| +5% | $43.46 | +26.1% | **NPR 3,043** | -0.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-23) | $41.5 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.18 / $47.92 / $63.13 |
| Distance from 50 / 200-day | -13.4% / -34.3% |
| RSI(14) | 40 (neutral) |
| Realised vol, 30d / 90d | 3.46% / 2.78% |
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
| Dec | +3.05pp | 14 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-23T11:53:02.361Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
