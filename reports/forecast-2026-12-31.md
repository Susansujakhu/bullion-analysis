# One-week outlook - from 2026-12-31

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,46,900 | NPR 3,140 |
| **Central, 5 sessions** | **NPR 2,46,280** | **NPR 3,131** |
| Change | -0.25% | -0.29% |
| 68% band | NPR 2,39,672 – NPR 2,55,923 | NPR 2,890 – NPR 3,377 |
| Markup now | +22.8% | +31.9% |
| Reversion half-life | 4.3 sessions | 1.9 sessions |
| Stickiness (corr) | -0.518 | -0.651 |
| World daily vol | 1.881% | 3.53% |
| Combined 5-session sd | ±3.64% | ±6.09% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-31) | NPR 2,46,900 | — |
| **Central, 5 sessions out** | **NPR 2,46,280** | -0.25% |
| 68% band | NPR 2,39,672 — NPR 2,55,923 | |
| 95% band | NPR 2,28,100 — NPR 2,69,913 | |

The markup is +22.80% against a trailing median of +22.24%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8525, half-life 4.3 sessions, R²=0.654). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.21% |
| Markup reversion | -0.31pp |
| Spot/markup correlation | -0.518 |
| **Combined sd** | **±3.64%** |
| Same, legs assumed independent | ±5.01% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.4% and leaving the Nepali rate 13.5% less volatile than the world price itself.

**Back-test** (145 tests, refit at each step on data available then): the 68% band held **62.8%**, the 95% band **91.7%**. Median absolute error 2.15%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 70.3% and 93.1%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 145 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3395.1 | +25.6% | **NPR 2,39,889** | -2.8% |
| -2% | $3502.3 | +23.7% | **NPR 2,43,798** | -1.3% |
| 0% | $3573.8 | +22.5% | **NPR 2,46,279** | -0.3% |
| +2% | $3645.3 | +21.3% | **NPR 2,48,660** | +0.7% |
| +5% | $3752.5 | +19.4% | **NPR 2,52,044** | +2.1% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-31) | $3,582 |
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
| Dec | +0.56pp | 21 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-31) | NPR 3,140 | — |
| **Central, 5 sessions out** | **NPR 3,131** | -0.29% |
| 68% band | NPR 2,890 — NPR 3,377 | |
| 95% band | NPR 2,699 — NPR 3,579 | |

The markup is +31.87% against a trailing median of +31.41%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6982, half-life 1.9 sessions, R²=0.356). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.89% |
| Markup reversion | -0.38pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±6.09%** |
| Same, legs assumed independent | ±8.87% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.3% and leaving the Nepali rate 22.8% less volatile than the world price itself.

**Back-test** (145 tests, refit at each step on data available then): the 68% band held **62.8%**, the 95% band **93.8%**. Median absolute error 4.81%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 54.9% and 86.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 145 tests carry roughly 29 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.21 | +35.9% | **NPR 3,074** | -2.1% |
| -2% | $41.48 | +33.3% | **NPR 3,110** | -1.0% |
| 0% | $42.33 | +31.5% | **NPR 3,131** | -0.3% |
| +2% | $43.17 | +29.7% | **NPR 3,151** | +0.3% |
| +5% | $44.44 | +27.1% | **NPR 3,177** | +1.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-31) | $42.6 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $42.91 / $46.4 / $62.11 |
| Distance from 50 / 200-day | -8.2% / -31.4% |
| RSI(14) | 47 (neutral) |
| Realised vol, 30d / 90d | 3.53% / 2.80% |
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

Generated 2026-12-31T16:46:33.358Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
