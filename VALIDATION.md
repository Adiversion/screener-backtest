# Validation milestone — the four tests the spec demanded

- Generated: config hash `b1008a242109`
- Universe: 2813 symbols, 2209 sessions (2018-01-01 → 2026-12-11)
- No-lookahead audit: **PASS**

---

## 1. Data integrity — volume regime shifts / price discontinuities

- Bars scanned: **927,938** across 2813 symbols
- Verdict: **VOLUME REGIME SHIFTS FOUND**
- Persistent volume level shifts: **1653**
- Of those, ratio matches a real split ratio: **569** (unexplained: 1084)
- Unadjusted price discontinuities: **0**
- Symbols affected: **456**

> **Honest reading.** `yfinance` is called with `auto_adjust=True`, which back-adjusts OHLC but does **not** split-adjust Volume, so an unadjusted split would be visible here as a flat-price volume step. Only 569 of 1653 shifts match a plausible split ratio (1.25, 1.5, 2.0, 3.0, 4.0, 5.0, 10.0), and price-continuity testing finds no discontinuities at all — so this scan did **not** produce clear evidence of a widespread split-adjustment defect. The remaining 1084 shifts are consistent with genuine liquidity regime changes (index inclusion, rebalance): valid data, but they still break `rvol20` comparability across the shift date, so they are worth seeing.

`360ONE`, `AARTIIND`, `AAVAS`, `ABBOTINDIA`, `ABCAPITAL`, `ABDL`, `ABREL`, `ABSLAMC`, `ACC`, `ACE`, `ACMESOLAR`, `ACUTAAS`, `ADANIENSOL`, `ADANIENT`, `ADANIGREEN`, `ADANIPORTS`, `ADANIPOWER`, `AEGISLOG`, `AEGISVOPAK`, `AETHER`, `AFFLE`, `AIAENG`, `AIIL`, `AJANTPHARM`, `ALKEM`, `AMBER`, `AMBUJACEM`, `ANANDRATHI`, `ANANTRAJ`, `ANGELONE`, `ANURAS`, `APARINDS`, `APOLLOHOSP`, `APOLLOTYRE`, `APTUS`, `ARE&M`, `ASAHIINDIA`, `ASHOKLEY`, `ASIANPAINT`, `ASTERDM`, `ASTRAL`, `ATGL`, `ATHERENERG`, `ATUL`, `AUBANK`, `AUROPHARMA`, `AVANTIFEED`, `AWL`, `AXISBANK`, `AZAD`, `BAJAJFINSV`, `BAJAJHFL`, `BAJAJHLDNG`, `BAJFINANCE`, `BALKRISIND`, `BALRAMCHIN`, `BANDHANBNK`, `BANKBARODA`, `BANKINDIA`, `BATAINDIA`
_...and 396 more symbols._

---
## 2. Redundancy control — is the signal just repackaged momentum?

- Events tested: **111032** across **2183** dates
- Verdict: **NO_INCREMENTAL_INFORMATION**
- _What that means:_ proposed features are not repackaged, but they explain nothing the controls do not already explain. The spec says discard the complexity.
- Proposed features adding information beyond the controls: **0**
- Proposed/control pairs with |rho| >= 0.6: **0**

### Does each proposed feature survive the controls?

| Feature | Verdict | R2 controls only | R2 + feature | dR2 | t |
|---|---|---|---|---|---|
| `retention` | NO_INCREMENT | 0.00509 | 0.00509 | 0.0 | 0.2 |
| `closing_disp` | NO_INCREMENT | 0.00509 | 0.00557 | 0.000488 | 7.01 |
| `efficiency` | NO_INCREMENT | 0.00508 | 0.00509 | 2e-06 | -0.46 |
| `closing_range` | NO_INCREMENT | 0.00236 | 0.00245 | 9.1e-05 | 3.01 |

### Excluded as definitional identities, not findings

These pairs are algebraically related by construction (`closing_disp == retention x penetration`), so a high correlation between them is arithmetic, not evidence. They are excluded from the verdict above.

| A | B | Spearman rho |
|---|---|---|
| `retention` | `penetration` | 0.7683 |
| `closing_disp` | `penetration` | 0.7017 |

### Cross-sectional information coefficient vs forward outcome

| Feature | Dates | IC mean | ICIR | t | % dates positive |
|---|---|---|---|---|---|
| `retention` | 2143 | 0.00063 | 0.0028 | 0.13 | 0.5133 |
| `closing_disp` | 2143 | -0.00256 | -0.0112 | -0.52 | 0.4932 |
| `efficiency` | 2143 | 0.01787 | 0.0821 | 3.8 | 0.5362 |
| `closing_range` | 2138 | -0.00768 | -0.0338 | -1.56 | 0.4864 |
| `ret60` | 2106 | 0.00768 | 0.0311 | 1.43 | 0.5157 |
| `ret120` | 2046 | 0.01657 | 0.0651 | 2.94 | 0.5455 |
| `prox52` | 1918 | 0.03512 | 0.143 | 6.26 | 0.562 |
| `rvol20` | 2143 | -0.03025 | -0.1328 | -6.15 | 0.4251 |
| `atrpct` | 2143 | -0.04424 | -0.1634 | -7.56 | 0.4405 |
| `penetration` | 2143 | -0.01761 | -0.0791 | -3.66 | 0.4685 |
| `ret20` | 2143 | -0.01246 | -0.0527 | -2.44 | 0.4802 |

---
## 3. Multiple-testing control — Benjamini-Hochberg FDR

> **The null being tested:** p-values test H0: expectancy == the seeded `random` strategy's expectancy (-0.0279). Testing against zero would mark every strategy significant, since nearly all are negative.



- Hypotheses tested: **10** (0 untestable and carried through unreported)
- Expected false positives at alpha=0.05: **~0.5**
- Survive Benjamini-Hochberg FDR: **9**
- Survive Bonferroni (reference): **8**

| Strategy | N | Expectancy | p | q (BH) | BH | Bonferroni |
|:---|---:|---:|---:|---:|:---|:---|
| aae_acceptance | 875 | -0.0223 | 0.01575 | 0.0175 | **yes** | no |
| trap | 2415 | -0.0276 | 0.8792 | 0.8792 | no | no |
| breakout_day | 8952 | -0.0192 | 8.981e-23 | 0 | **yes** | **yes** |
| vol_breakout | 20496 | -0.0203 | 1.577e-41 | 0 | **yes** | **yes** |
| momentum_top | 6310 | -0.0164 | 1.032e-23 | 0 | **yes** | **yes** |
| high_52w | 4779 | -0.0177 | 7.376e-20 | 0 | **yes** | **yes** |
| trend | 158362 | -0.0152 | 0 | 0 | **yes** | **yes** |
| fip_proxy | 11234 | -0.0198 | 1.328e-31 | 0 | **yes** | **yes** |
| high_effort_low_result | 10442 | -0.0185 | 2.409e-34 | 0 | **yes** | **yes** |
| recovered_after_rej | 1147 | 0.0116 | 1.647e-51 | 0 | **yes** | **yes** |

_10 hypotheses tested at FDR alpha=0.05. 9 survive Benjamini-Hochberg control; roughly 0.5 would be expected to survive by chance alone._

---
## 4. Cross-sectional basket test

- Rebalance **W**, horizon **20** sessions, non-overlapping: **True**
- Rebalances evaluated: **98**
- Round-trip cost assumed: **58.15 bps** on an account of INR 10,000 (the flat DP charge dominates at this size)
- Equal-weight universe benchmark (gross): **0.02025**
- Out-of-sample from: **2021-01-01**

| Score | Top | Rebal | Gross | Net | Cost drag | vs uni (net) | Turnover | OOS net |
|---|---|---|---|---|---|---|---|---|
| `momentum60` | 5 | 96 | 0.04023 | **0.03627** | 0.00396 | 0.01602 | 0.6813 | 0.04584 |
| `momentum60` | 10 | 96 | 0.03964 | **0.03605** | 0.00359 | 0.0158 | 0.6177 | 0.04457 |
| `momentum60` | 20 | 96 | 0.03497 | **0.03156** | 0.00341 | 0.01131 | 0.587 | 0.03878 |
| `momentum120` | 5 | 93 | 0.04599 | **0.04306** | 0.00293 | 0.02281 | 0.5032 | 0.04866 |
| `momentum120` | 10 | 93 | 0.03847 | **0.03576** | 0.00271 | 0.01552 | 0.4656 | 0.03863 |
| `momentum120` | 20 | 93 | 0.03916 | **0.03671** | 0.00244 | 0.01647 | 0.4204 | 0.041 |
| `prox52` | 5 | 87 | 0.04029 | **0.03479** | 0.00549 | 0.01455 | 0.9448 | 0.04282 |
| `prox52` | 10 | 87 | 0.03527 | **0.03002** | 0.00524 | 0.00978 | 0.9011 | 0.03347 |
| `prox52` | 20 | 87 | 0.03293 | **0.02822** | 0.00471 | 0.00797 | 0.8103 | 0.02933 |
| `breakout` | 5 | 98 | 0.03479 | **0.02913** | 0.00566 | 0.00888 | 0.9735 | 0.03949 |
| `breakout` | 10 | 98 | 0.03337 | **0.02782** | 0.00555 | 0.00757 | 0.9551 | 0.03835 |
| `breakout` | 20 | 98 | 0.02636 | **0.02093** | 0.00543 | 0.00068 | 0.9342 | 0.02763 |
| `acceptance` | 5 | 67 | 0.02583 | **0.02012** | 0.00571 | -0.00013 | 0.9821 | 0.01734 |
| `acceptance` | 10 | 67 | 0.0359 | **0.03027** | 0.00562 | 0.01002 | 0.9672 | 0.02992 |
| `acceptance` | 20 | 67 | 0.03464 | **0.0292** | 0.00545 | 0.00895 | 0.9366 | 0.02774 |

### Walk-forward folds for the best basket (`momentum120` top 5, net)

| Fold | Period | Rebal | Net | Regime |
|---|---|---|---|---|
| 1 | 2018-07-16 → 2020-01-27 | 18 | 0.00399 | IS |
| 2 | 2020-03-02 → 2021-10-11 | 19 | 0.05825 | IS |
| 3 | 2021-11-15 → 2023-05-29 | 18 | 0.04001 | **OOS** |
| 4 | 2023-06-26 → 2025-02-24 | 19 | 0.05158 | **OOS** |
| 5 | 2025-04-01 → 2026-11-09 | 19 | 0.05863 | **OOS** |

_Net columns deduct the real cost model on the fraction of the basket that changed. Every configured top-N is reported; there is no code path that selects a flattering N._

---
## 5. What this means

- Data integrity: 1653 bars sit on a persistent volume level shift, of which 569 match a real split ratio; 0 unadjusted price discontinuities. Any shift breaks rvol20 comparability across that date.
- Redundancy: **no proposed feature adds information beyond the simple momentum/volume controls.** They are not repackaged — they are simply not predictive. The spec says discard the complexity.
- Multiple testing: 10 strategies tested against the seeded random null (-0.0279); 9 survive FDR control versus an expected ~0.5 false positives.
- Cross-sectional: the best basket (`momentum120` top 5) beat the equal-weight universe by 0.0 per rebalance (gross, before costs). Ranking did NOT add value.

> These are research results, not investment advice. Candidates are `HISTORICAL_CANDIDATE`, never "BUY".
