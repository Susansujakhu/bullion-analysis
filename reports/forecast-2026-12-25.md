# One-week outlook - from 2026-12-25

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,48,400 | NPR 3,140 |
| **Central, 5 sessions** | **NPR 2,48,186** | **NPR 3,105** |
| Change | -0.09% | -1.10% |
| 68% band | NPR 2,41,420 – NPR 2,58,340 | NPR 2,868 – NPR 3,351 |
| Markup now | +22.4% | +32.0% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.519 | -0.651 |
| World daily vol | 1.91% | 3.48% |
| Combined 5-session sd | ±3.69% | ±5.99% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-25) | NPR 2,48,400 | — |
| **Central, 5 sessions out** | **NPR 2,48,186** | -0.09% |
| 68% band | NPR 2,41,420 — NPR 2,58,340 | |
| 95% band | NPR 2,29,364 — NPR 2,72,654 | |

The markup is +22.35% against a trailing median of +22.16%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8534, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.27% |
| Markup reversion | -0.11pp |
| Spot/markup correlation | -0.519 |
| **Combined sd** | **±3.69%** |
| Same, legs assumed independent | ±5.08% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.4% and leaving the Nepali rate 13.6% less volatile than the world price itself.

**Back-test** (140 tests, refit at each step on data available then): the 68% band held **61.4%**, the 95% band **91.4%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 69.4% and 92.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 140 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3455.1 | +25.4% | **NPR 2,41,764** | -2.7% |
| -2% | $3564.3 | +23.5% | **NPR 2,45,693** | -1.1% |
| 0% | $3637 | +22.2% | **NPR 2,48,185** | -0.1% |
| +2% | $3709.7 | +21.0% | **NPR 2,50,577** | +0.9% |
| +5% | $3818.8 | +19.1% | **NPR 2,53,976** | +2.2% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-24) | $3,647 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,701 / $3,850 / $4,281 |
| Distance from 50 / 200-day | -5.3% / -14.8% |
| RSI(14) | 43 (neutral) |
| Realised vol, 30d / 90d | 1.91% / 1.57% |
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
| Dec | +0.45pp | 16 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-25) | NPR 3,140 | — |
| **Central, 5 sessions out** | **NPR 3,105** | -1.10% |
| 68% band | NPR 2,868 — NPR 3,351 | |
| 95% band | NPR 2,683 — NPR 3,545 | |

The markup is +31.97% against a trailing median of +30.22%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6981, half-life 1.9 sessions, R²=0.359). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.78% |
| Markup reversion | -1.46pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±5.99%** |
| Same, legs assumed independent | ±8.78% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.8% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (140 tests, refit at each step on data available then): the 68% band held **61.4%**, the 95% band **93.6%**. Median absolute error 4.86%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 53.5% and 86.5%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 140 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.49 | +34.9% | **NPR 3,050** | -2.9% |
| -2% | $41.77 | +32.3% | **NPR 3,084** | -1.8% |
| 0% | $42.62 | +30.5% | **NPR 3,105** | -1.1% |
| +2% | $43.47 | +28.7% | **NPR 3,124** | -0.5% |
| +5% | $44.75 | +26.1% | **NPR 3,150** | +0.3% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-24) | $42.42 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.29 / $47.66 / $62.91 |
| Distance from 50 / 200-day | -11.0% / -32.6% |
| RSI(14) | 43 (neutral) |
| Realised vol, 30d / 90d | 3.48% / 2.78% |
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
| Dec | +3.05pp | 16 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-26T13:45:07.763Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
