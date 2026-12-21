# One-week outlook - from 2026-12-21

> At five sessions, world metal prices are close to a random walk. This projection therefore gives them **no drift** — the central case is where they are now. What is actually forecast is the Nepali markup, which mean-reverts measurably. Read the band, not the mid-point.

## Gold and silver at a glance

| | Gold | Silver |
|---|---:|---:|
| Now | NPR 2,48,100 | NPR 3,150 |
| **Central, 5 sessions** | **NPR 2,46,046** | **NPR 3,051** |
| Change | -0.83% | -3.13% |
| 68% band | NPR 2,39,011 – NPR 2,56,687 | NPR 2,814 – NPR 3,295 |
| Markup now | +23.6% | +35.0% |
| Reversion half-life | 4.4 sessions | 1.9 sessions |
| Stickiness (corr) | -0.519 | -0.652 |
| World daily vol | 1.936% | 3.468% |
| Combined 5-session sd | ±3.74% | ±5.97% |

Silver's markup reverts roughly 2.3× faster than gold's, and silver is the more volatile metal by a wide margin. The two are not one asset with different price tags.

## Gold

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-21) | NPR 2,48,100 | — |
| **Central, 5 sessions out** | **NPR 2,46,046** | -0.83% |
| 68% band | NPR 2,39,011 — NPR 2,56,687 | |
| 95% band | NPR 2,26,964 — NPR 2,70,857 | |

The markup is +23.65% against a trailing median of +21.76%; history says about 54% of that gap decays within 5 sessions (AR(1) φ=0.8543, half-life 4.4 sessions, R²=0.656). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±4.33% |
| Markup reversion | -1.03pp |
| Spot/markup correlation | -0.519 |
| **Combined sd** | **±3.74%** |
| Same, legs assumed independent | ±5.13% |

Local prices are sticky: the markup absorbs about 0.62pp of every 1% world move in the opposite direction, narrowing the band by 27.1% and leaving the Nepali rate 13.7% less volatile than the world price itself.

**Back-test** (136 tests, refit at each step on data available then): the 68% band held **60.3%**, the 95% band **91.2%**. Median absolute error 2.28%, worst 9.24%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 68.7% and 92.8%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 136 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world gold does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $3434.6 | +25.7% | **NPR 2,39,651** | -3.4% |
| -2% | $3543.1 | +23.9% | **NPR 2,43,557** | -1.8% |
| 0% | $3615.4 | +22.6% | **NPR 2,46,037** | -0.8% |
| +2% | $3687.7 | +21.4% | **NPR 2,48,418** | +0.1% |
| +5% | $3796.1 | +19.5% | **NPR 2,51,802** | +1.5% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-21) | $3,638 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $3,695 / $3,882 / $4,304 |
| Distance from 50 / 200-day | -6.3% / -15.5% |
| RSI(14) | 41 (neutral) |
| Realised vol, 30d / 90d | 1.94% / 1.57% |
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
| Dec | +0.28pp | 12 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Silver

| | NPR / tola | vs now |
|---|---:|---:|
| Now (2026-12-21) | NPR 3,150 | — |
| **Central, 5 sessions out** | **NPR 3,051** | -3.13% |
| 68% band | NPR 2,814 — NPR 3,295 | |
| 95% band | NPR 2,636 — NPR 3,484 | |

The markup is +35.05% against a trailing median of +29.89%; history says about 83% of that gap decays within 5 sessions (AR(1) φ=0.6987, half-life 1.9 sessions, R²=0.359). That decay is why the central case is not simply today's price.

| Band composition | |
|---|---|
| World price, 5-session sd | ±7.75% |
| Markup reversion | -4.3pp |
| Spot/markup correlation | -0.652 |
| **Combined sd** | **±5.97%** |
| Same, legs assumed independent | ±8.73% |

Local prices are sticky: the markup absorbs about 0.89pp of every 1% world move in the opposite direction, narrowing the band by 31.6% and leaving the Nepali rate 23% less volatile than the world price itself.

**Back-test** (136 tests, refit at each step on data available then): the 68% band held **60.3%**, the 95% band **93.4%**. Median absolute error 4.92%, worst 15.01%. Both bands are close to honest.

The band uses empirical quantiles of this model's own past errors rather than a normal distribution. A plain Gaussian band would have covered 52.4% and 86.1%. Coverage above is scored out-of-sample, using only errors seen before each test.

<sub>Consecutive tests overlap by 4 of 5 sessions, so 136 tests carry roughly 27 independent observations — about ±9pp of standard error on a coverage figure. Differences smaller than that are noise.</sub>

| If world silver does | Spot | Markup then | Nepali rate | vs now |
|---|---:|---:|---:|---:|
| -5% | $39.92 | +35.2% | **NPR 2,995** | -4.9% |
| -2% | $41.18 | +32.5% | **NPR 3,029** | -3.8% |
| 0% | $42.02 | +30.8% | **NPR 3,050** | -3.2% |
| +2% | $42.87 | +29.0% | **NPR 3,069** | -2.6% |
| +5% | $44.13 | +26.3% | **NPR 3,094** | -1.8% |

<details><summary>Technical state</summary>

| | |
|---|---|
| Last (2026-12-21) | $42.28 |
| Trend | downtrend |
| 20 / 50 / 200-day average | $43.26 / $48.66 / $63.58 |
| Distance from 50 / 200-day | -13.1% / -33.5% |
| RSI(14) | 41 (neutral) |
| Realised vol, 30d / 90d | 3.47% / 2.78% |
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
| Dec | +3.37pp | 12 |

60 observations after the 2026-06-01 duty step were excluded — until the trailing median absorbs a regime change, every deviation in that window is a tax change wearing a season's clothes. One year of history is one observation of each month and the windows overlap. A hint at most.
</details>

## Fundamentals that are structural, not guessed

- **The rupee leg is an Indian story.** NPR is pegged to INR at 1.60, so USD/NPR moves only when USD/INR moves. Nepali bullion cannot decouple from Indian bullion while that peg holds, and the peg is policy, not a market rate.
- **Duty and VAT are fixed until the next Finance Act.** Nepal's budget lands in late Jestha (late May). This repo caught the last one in both metals independently: gold's markup stepped +9.4pp and silver's +11.4pp around 2026-06-01. Until the next budget, markup moves are market behaviour rather than tax changes — which is what makes the reversion model valid at all.
- **Physical-only market.** Nepal has no gold ETF and no sovereign gold bond, so every rupee of demand runs through imported physical metal and a dealer spread. That spread is why the markup exists and why it is sticky.
- **Silver is the more volatile metal, locally as well as internationally.** Its markup swings wider, reverts faster, and its dealer spread is proportionally larger. Treating it as "cheap gold" is a mistake the numbers above contradict.

---

Generated 2026-12-21T18:13:32.490Z · horizon 5 sessions

**Information only. Not investment advice.** This is a statistical description of published prices, not a recommendation to buy or sell anything. Dealer buy/sell spreads alone exceed most of the moves projected here, and bullion in Nepal is a hold-for-years asset rather than a weekly trade.
