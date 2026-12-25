# Decision trail — which stocks, why, and on what evidence

- As of: **2026-12-25**  |  config hash `f4b4e3f7a20e`
- Universe: 2952 symbols, 1496 sessions (2020-10-05 → 2026-12-25)
- No-lookahead audit: **PASS**

> [!CAUTION]
> **MARKET REGIME: DEFENSIVE (CASH)**
> Market is in DEFENSIVE regime: Universe index is below 20-day SMA and breadth is weak (20.0% above SMA20). Capital protection (CASH) recommended.
> *Universe Index: 774.79 (SMA20: 921.32) | Breadth: 20.0% above 20d SMA*

## 1. The one-line answer

**MARKET REGIME DEFENSIVE (CASH): Market is in DEFENSIVE regime: Universe index is below 20-day SMA and breadth is weak (20.0% above SMA20). Capital protection (CASH) recommended. Top defensive candidate is MOREPENLAB (score 0.695). Capital protection (CASH) advised.**

## 2. What you would buy today

| Rank | Stock | Score | Close | 52w high | ATR% | 120d | RVOL20 | Turnover (20d) | Why |
|---|---|---|---|---|---|---|---|---|---|
| 1 | **MOREPENLAB** | 0.695 | 146.97 | 1.01184165232358 | 0.04969814310158844 | 2.5218713351075253 | 1.1270484382938433 | 2,198,137,276 | MOREPENLAB scored 0.69/1.00 against 2952 candidates (top: near the 52-week high 100%, slow trend, no recent chase 100%, effort per result 97%). Close INR 146.97, 52w-high 1.01, ATR% 4.97%, RVOL20 1.13, turnover INR 2,198,137,276. |

## 2.1 Multi-Framework Confluence Leaders (Top 10+ Setups)

> [!TIP]
> Evaluated across **12 Institutional Frameworks** (Minervini SEPA, Kristjan Qullamaggie HTF/EP, CANSLIM, PKScreener VCP, Turtle, Darvas Box, Oliver Kell, Weinstein Stage 2, RS Leaders, etc.).

| Rank | Stock | Sector | Confluence | Frameworks Passed | Close (INR) | 52w Proximity | RVOL20 | Delivery % |
|---|---|---|---|---|---|---|---|---|
| 1 | **REGAAL** | Unknown | **2/12** | Relative Strength Leader, Minervini Template | 105.68 | 100.0% | 125.81x | 3.6% |
| 2 | **AETHER** | Chemicals | **2/12** | Relative Strength Leader, Minervini Template | 2084.80 | 100.0% | 2.52x | 34.7% |
| 3 | **TCPLPACK** | Unknown | **2/12** | Relative Strength Leader, Minervini Template | 4835.90 | 100.0% | 6.61x | 33.6% |
| 4 | **BELRISE** | Automobile and Auto Components | **2/12** | Relative Strength Leader, Minervini Template | 294.64 | 100.0% | 7.05x | 16.9% |
| 5 | **ENGINERSIN** | Construction | **2/12** | Relative Strength Leader, Minervini Template | 333.65 | 100.0% | 3.09x | 18.3% |
| 6 | **AARTIDRUGS** | Unknown | **2/12** | Relative Strength Leader, Minervini Template | 539.50 | 100.0% | 1.55x | 48.6% |
| 7 | **AKUMS** | Healthcare | **2/12** | Relative Strength Leader, Minervini Template | 960.80 | 100.0% | 1.44x | 44.4% |
| 8 | **BEML** | Capital Goods | **2/12** | Relative Strength Leader, Minervini Template | 2383.50 | 100.0% | 1.10x | 34.9% |
| 9 | **RPEL** | Unknown | **2/12** | Relative Strength Leader, Minervini Template | 1995.40 | 100.0% | 1.70x | 38.4% |
| 10 | **HARSHA** | Unknown | **2/12** | Relative Strength Leader, Minervini Template | 509.80 | 100.0% | 7.75x | 24.8% |

## 3. What each name is made of

| Component | Weight | Measures | Why it matters |
|---|---|---|---|
| Low volatility | 0.25 | ATR as a % of price | IC -0.0434, t -7.35 - the strongest measured effect |
| Near the 52-week high | 0.2 | close vs the prior 252-session high | IC +0.0344, t +6.03 - momentum, in its cleanest form |
| Effort per result | 0.2 | result divided by relative volume | IC +0.0178, t +3.73 - the surviving piece of the framework |
| Slow trend, no recent chase | 0.15 | 120d return minus half the last 20d | ret120 +0.0147 but ret20 -0.0128: slow trend, recent burst reverses |
| Not extended | 0.1 | push past the reference, in ATR | IC -0.0174, t -3.57 - deep penetration is exhaustion |
| Liquidity | 0.05 | 20-session average rupee turnover | tradability, not a return signal |
| Stop room | 0.05 | distance from the close back to the structural reference | MEASURED: stops narrower than 1x ATR were the WORST bucket (+0.23% fwd20) against +1.02% for 1-2 ATR, so tightness is not a virtue -- a stop inside one day's noise gets taken out |
| Reclaimed-reference pattern | 0.05 | the recovered_after_rej pattern fired recently | the only registered rule that ever beat the random null, but never independently validated, so the weight is held small |

### Hard gates — a stock must clear all of these to be ranked

| Gate | Threshold | Why |
|---|---|---|
| 20-day average turnover | `>= INR 50,000,000` | large enough to trade |
| Closing price | `>= INR 20.0` | not a sub-penny lottery ticket |
| 120-day return | `> 0.0` | the slow trend is working |
| Close above the prior 20-session high | `Close > R20` | at its structural high right now |
| Stop width | `1.0x to 5.0x ATR` | wide enough to survive normal noise, not absurdly wide |
| History available | `>= 252 sessions` | enough data to compute the features |
| Data coverage | `= 100% of components computable` | every component had the data it needed |

Excluded for **lack of data**: 651 symbols; **partial data** (ranked, flagged THIN): 2296; full data: 5. Excluded for lack of data is NOT the same as rejected on merit. These names are unknown to the ranking, not judged bad by it.

## 4. Strategies in this engine

| Strategy | Family | Baseline | Rule |
|---|---|---|---|
| `recovered_after_rej` | AAE | B9 | A breakout was rejected (close back under the prior 20-day high), then the level was reclaimed within 3 sessions. Enter on the reclaim. |
| `pa_state_a` | PA | State A | Closed above the prior 20-day high with retention >= 0.60 and closing range >= 0.50 — the accepted-expansion state. |
| `pa_state_b` | PA | State B | Closed above the prior 20-day high but retention or closing range not yet confirmed — pending acceptance. |
| `pa_state_c` | PA | State C | Broke the level intraday, closed slightly below it — rejection, recovery pending. |
| `pa_state_d` | PA | State D | Broke the level, surrendered it and closed near the low — failed acceptance (control: expected to lose). |
| `momentum_top` | rank | B4 | Weekly top-20 by 60-day return. |
| `high_52w` | rank | B5 | Weekly top-20 by proximity to the 252-day high. |
| `vol_breakout` | rank | B3 | Close above the prior 20-day high with RVOL20 >= 1.5. |
| `trend` | rank | B6 | Close > SMA50 > SMA200, 20-day return positive, RSI14 > 50. |
| `trap` | AAE | B1 | Buys anything already up >= 15% over two sessions. The fear being tested. |
| `cash` | AAE | B0 | Never trades. The no-risk reference. |
| `random` | AAE | B0 null | Seeded random (stock, session). Anything at or below this row is noise. |

## 5. The historical evidence behind the rules

| Strategy | N | Hit +15% | No stop | Worse than -7% | Avg net/trade | 95% CI | PF | vs null |
|---|---|---|---|---|---|---|---|---|
| `recovered_after_rej` | 3426 | 0.2709 | 0.7913 | 0.2452 | 0.0175 | 0.0143 to 0.0207 | 1.538 | **beats** |
| `pa_state_a` | 11681 | 0.1351 | 0.6711 | 0.3947 | -0.0228 | -0.0243 to -0.0212 | 0.535 | below null |
| `trap` | 13019 | 0.1787 | 0.391 | 0.6422 | -0.0345 | -0.0361 to -0.0329 | 0.465 | below null |
| `random` | 1642 | 0.1163 | 0.7473 | 0.3069 | -0.0207 | -0.0246 to -0.0166 | 0.532 | below null |

## 6. What this does and does not prove

- Prices are adjusted OHLCV only; no delivery % in the main price file.
- No price-band / ASM / GSM surveillance lists, no corporate-action calendar, so trap filters F4/F6/F9/F10 are unavailable and flagged, never zero-filled.
- History starts 2018, so the protocol's 2015-2020 discovery window is not covered.
- The universe is today's Nifty-500 constituents, so this is a current-constituent backtest, not a survivorship-controlled historical one.
- Event-level results allow many simultaneous trades, so no single-account CAGR/MaxDD is reported unless trades genuinely do not overlap.

Nothing here is investment advice. Candidates are labelled `RESEARCH_CANDIDATE`, never "BUY".