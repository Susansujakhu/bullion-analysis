# One-week outlook - from 2026-12-24

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,48,100 | NPR 3,110 |
| **Central, 5 sessions** | **NPR 2,47,916** | **NPR 3,088** |
| Change | -0.07% | -0.71% |
| 68% band | NPR 2,41,093 – NPR 2,58,184 | NPR 2,850 – NPR 3,334 |
| Markup now | +22.2% | +31.3% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.519 | -0.651 |
| World daily vol | 1.915% | 3.494% |
| Combined 5-session sd | ±3.7% | ±6.01% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-24) | NPR 2,48,100 | — |
| **Central, 5 sessions out** | **NPR 2,47,916** | -0.07% |
| 68% band | NPR 2,41,093 — NPR 2,58,184 | |
| 95% band | NPR 2,29,023 — NPR 2,72,476 | |

The markup is +22.19% against a trailing median of +22.02%; history says about 55% of that gap decays within 5 sessions (AR(1) φ=0.8534, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.28% |
| Markup reversion | -0.09pp |
| Spot/markup correlation | -0.519 |
| **Combined sd** | **±3.7%** |
| Same, legs assumed independent | ±5.09% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.4% and leaving the Nepali rate 13.6% less volatile than the world price itself.

**Back-test** (139 tests, refit at each step on data available then): the 68% band held **61.2%**, the 95% band **91.4%**. Median absolute error 2.27%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 69.2% and 92.9%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 139 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3457.6 | +25.2% | **NPR 2,41,511** | -2.7% |
| -2% | $3566.8 | +23.3% | **NPR 2,45,430** | -1.1% |
| 0% | $3639.6 | +22.1% | **NPR 2,47,916** | -0.1% |
| +2% | $3712.4 | +20.9% | **NPR 2,50,302** | +0.9% |
| +5% | $3821.6 | +19.0% | **NPR 2,53,691** | +2.3% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-24) | $3,654 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,702 / $3,850 / $4,281 |
| Distance from 50 / 200-day | -5.1% / -14.6% |
| RSI(14) | 44 (neutral) |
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
| Dec | +0.59pp | 15 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-24) | NPR 3,110 | — |
| **Central, 5 sessions out** | **NPR 3,088** | -0.71% |
| 68% band | NPR 2,850 — NPR 3,334 | |
| 95% band | NPR 2,666 — NPR 3,527 | |

The markup is +31.29% against a trailing median of +30.17%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6983, half-life 1.9 sessions, R²=0.359). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.81% |
| Markup reversion | -0.94pp |
| Spot/markup correlation | -0.651 |
| **Combined sd** | **±6.01%** |
| Same, legs assumed independent | ±8.82% |

Local prices are sticky: the markup absorbs about 0.88pp of every 1% world move in the opposite direction, narrowing the band by 31.9% and leaving the Nepali rate 23.1% less volatile than the world price itself.

**Back-test** (139 tests, refit at each step on data available then): the 68% band held **61.2%**, the 95% band **93.5%**. Median absolute error 4.86%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 53.3% and 86.4%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 139 tests carry roughly 28 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $40.34 | +34.8% | **NPR 3,033** | -2.5% |
| -2% | $41.61 | +32.1% | **NPR 3,067** | -1.4% |
| 0% | $42.46 | +30.4% | **NPR 3,088** | -0.7% |
| +2% | $43.31 | +28.6% | **NPR 3,107** | -0.1% |
| +5% | $44.58 | +25.9% | **NPR 3,132** | +0.7% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-24) | $42.62 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.3 / $47.66 / $62.91 |
| Distance from 50 / 200-day | -10.6% / -32.3% |
| RSI(14) | 44 (neutral) |
| Realised vol, 30d / 90d | 3.49% / 2.79% |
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
| Dec | +3.19pp | 15 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-24T12:45:34.014Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
