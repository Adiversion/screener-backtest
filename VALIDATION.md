# Validation milestone — the four tests the spec demanded

- Generated: config hash `b1008a242109`
- Universe: 2805 symbols, 2203 sessions (2018-01-01 → 2026-12-03)
- No-lookahead audit: **PASS**

---

## 1. Data integrity — volume regime shifts / price discontinuities

- Bars scanned: **927,152** across 2805 symbols
- Verdict: **VOLUME REGIME SHIFTS FOUND**
- Persistent volume level shifts: **1656**
- Of those, ratio matches a real split ratio: **570** (unexplained: 1086)
- Unadjusted price discontinuities: **0**
- Symbols affected: **457**

> **Honest reading.** `yfinance` is called with `auto_adjust=True`, which back-adjusts OHLC but does **not** split-adjust Volume, so an unadjusted split would be visible here as a flat-price volume step. Only 570 of 1656 shifts match a plausible split ratio (1.25, 1.5, 2.0, 3.0, 4.0, 5.0, 10.0), and price-continuity testing finds no discontinuities at all — so this scan did **not** produce clear evidence of a widespread split-adjustment defect. The remaining 1086 shifts are consistent with genuine liquidity regime changes (index inclusion, rebalance): valid data, but they still break `rvol20` comparability across the shift date, so they are worth seeing.

`360ONE`, `AARTIIND`, `AAVAS`, `ABBOTINDIA`, `ABCAPITAL`, `ABDL`, `ABREL`, `ABSLAMC`, `ACC`, `ACE`, `ACMESOLAR`, `ACUTAAS`, `ADANIENSOL`, `ADANIENT`, `ADANIGREEN`, `ADANIPORTS`, `ADANIPOWER`, `AEGISLOG`, `AEGISVOPAK`, `AETHER`, `AFFLE`, `AIAENG`, `AIIL`, `AJANTPHARM`, `ALKEM`, `AMBER`, `AMBUJACEM`, `ANANDRATHI`, `ANANTRAJ`, `ANGELONE`, `ANURAS`, `APARINDS`, `APLAPOLLO`, `APOLLOHOSP`, `APOLLOTYRE`, `APTUS`, `ARE&M`, `ASAHIINDIA`, `ASHOKLEY`, `ASIANPAINT`, `ASTERDM`, `ASTRAL`, `ATGL`, `ATHERENERG`, `ATUL`, `AUBANK`, `AUROPHARMA`, `AVANTIFEED`, `AWL`, `AXISBANK`, `AZAD`, `BAJAJFINSV`, `BAJAJHFL`, `BAJAJHLDNG`, `BAJFINANCE`, `BALKRISIND`, `BALRAMCHIN`, `BANDHANBNK`, `BANKBARODA`, `BANKINDIA`
_...and 397 more symbols._

---
## 2. Redundancy control — is the signal just repackaged momentum?

- Events tested: **111013** across **2177** dates
- Verdict: **NO_INCREMENTAL_INFORMATION**
- _What that means:_ proposed features are not repackaged, but they explain nothing the controls do not already explain. The spec says discard the complexity.
- Proposed features adding information beyond the controls: **0**
- Proposed/control pairs with |rho| >= 0.6: **0**

### Does each proposed feature survive the controls?

| Feature | Verdict | R2 controls only | R2 + feature | dR2 | t |
|---|---|---|---|---|---|
| `retention` | NO_INCREMENT | 0.00499 | 0.00499 | 0.0 | -0.13 |
| `closing_disp` | NO_INCREMENT | 0.00499 | 0.00547 | 0.000482 | 6.97 |
| `efficiency` | NO_INCREMENT | 0.00498 | 0.00499 | 2e-06 | -0.45 |
| `closing_range` | NO_INCREMENT | 0.00228 | 0.00237 | 9.4e-05 | 3.06 |

### Excluded as definitional identities, not findings

These pairs are algebraically related by construction (`closing_disp == retention x penetration`), so a high correlation between them is arithmetic, not evidence. They are excluded from the verdict above.

| A | B | Spearman rho |
|---|---|---|
| `retention` | `penetration` | 0.7684 |
| `closing_disp` | `penetration` | 0.7019 |

### Cross-sectional information coefficient vs forward outcome

| Feature | Dates | IC mean | ICIR | t | % dates positive |
|---|---|---|---|---|---|
| `retention` | 2137 | 0.0003 | 0.0013 | 0.06 | 0.511 |
| `closing_disp` | 2137 | -0.00255 | -0.0112 | -0.52 | 0.4909 |
| `efficiency` | 2137 | 0.01823 | 0.0836 | 3.86 | 0.5358 |
| `closing_range` | 2132 | -0.00785 | -0.0347 | -1.6 | 0.4845 |
| `ret60` | 2100 | 0.00677 | 0.0274 | 1.26 | 0.521 |
| `ret120` | 2040 | 0.01503 | 0.0592 | 2.68 | 0.5417 |
| `prox52` | 1912 | 0.03434 | 0.1395 | 6.1 | 0.5607 |
| `rvol20` | 2137 | -0.0298 | -0.1301 | -6.01 | 0.4263 |
| `atrpct` | 2137 | -0.04397 | -0.1626 | -7.52 | 0.4422 |
| `penetration` | 2137 | -0.01763 | -0.0785 | -3.63 | 0.4712 |
| `ret20` | 2137 | -0.01293 | -0.055 | -2.54 | 0.4815 |

---
## 3. Multiple-testing control — Benjamini-Hochberg FDR

> **The null being tested:** p-values test H0: expectancy == the seeded `random` strategy's expectancy (-0.0246). Testing against zero would mark every strategy significant, since nearly all are negative.



- Hypotheses tested: **10** (0 untestable and carried through unreported)
- Expected false positives at alpha=0.05: **~0.5**
- Survive Benjamini-Hochberg FDR: **8**
- Survive Bonferroni (reference): **8**

| Strategy | N | Expectancy | p | q (BH) | BH | Bonferroni |
|:---|---:|---:|---:|---:|:---|:---|
| aae_acceptance | 879 | -0.0222 | 0.3003 | 0.3003 | no | no |
| trap | 2416 | -0.0276 | 0.1289 | 0.1432 | no | no |
| breakout_day | 8954 | -0.0192 | 1.077e-09 | 0 | **yes** | **yes** |
| vol_breakout | 20513 | -0.0203 | 2.156e-14 | 0 | **yes** | **yes** |
| momentum_top | 6304 | -0.0163 | 4.429e-13 | 0 | **yes** | **yes** |
| high_52w | 4773 | -0.0177 | 6.965e-10 | 0 | **yes** | **yes** |
| trend | 158425 | -0.0152 | 0 | 0 | **yes** | **yes** |
| fip_proxy | 11210 | -0.0198 | 4.395e-12 | 0 | **yes** | **yes** |
| high_effort_low_result | 10456 | -0.0185 | 2.092e-15 | 0 | **yes** | **yes** |
| recovered_after_rej | 1146 | 0.0114 | 4.752e-43 | 0 | **yes** | **yes** |

_10 hypotheses tested at FDR alpha=0.05. 8 survive Benjamini-Hochberg control; roughly 0.5 would be expected to survive by chance alone._

---
## 4. Cross-sectional basket test

- Rebalance **W**, horizon **20** sessions, non-overlapping: **True**
- Rebalances evaluated: **97**
- Round-trip cost assumed: **58.15 bps** on an account of INR 10,000 (the flat DP charge dominates at this size)
- Equal-weight universe benchmark (gross): **0.02023**
- Out-of-sample from: **2021-01-01**

| Score | Top | Rebal | Gross | Net | Cost drag | vs uni (net) | Turnover | OOS net |
|---|---|---|---|---|---|---|---|---|
| `momentum60` | 5 | 95 | 0.03956 | **0.03561** | 0.00394 | 0.01538 | 0.6779 | 0.04522 |
| `momentum60` | 10 | 95 | 0.03929 | **0.0357** | 0.00358 | 0.01547 | 0.6158 | 0.0438 |
| `momentum60` | 20 | 95 | 0.03454 | **0.03111** | 0.00342 | 0.01088 | 0.5889 | 0.03789 |
| `momentum120` | 5 | 92 | 0.04448 | **0.04157** | 0.00291 | 0.02134 | 0.5 | 0.04677 |
| `momentum120` | 10 | 92 | 0.03673 | **0.03402** | 0.00271 | 0.01379 | 0.4652 | 0.03659 |
| `momentum120` | 20 | 92 | 0.03894 | **0.0365** | 0.00245 | 0.01626 | 0.4212 | 0.04044 |
| `prox52` | 5 | 86 | 0.03975 | **0.03426** | 0.00549 | 0.01403 | 0.9442 | 0.04222 |
| `prox52` | 10 | 86 | 0.03482 | **0.02958** | 0.00523 | 0.00935 | 0.9 | 0.03274 |
| `prox52` | 20 | 86 | 0.03228 | **0.02756** | 0.00472 | 0.00733 | 0.811 | 0.02833 |
| `breakout` | 5 | 97 | 0.03444 | **0.02878** | 0.00566 | 0.00855 | 0.9732 | 0.03913 |
| `breakout` | 10 | 97 | 0.03317 | **0.02762** | 0.00555 | 0.00739 | 0.9546 | 0.03821 |
| `breakout` | 20 | 97 | 0.02604 | **0.02061** | 0.00543 | 0.00037 | 0.9335 | 0.02725 |
| `acceptance` | 5 | 65 | 0.02588 | **0.02017** | 0.00571 | -6e-05 | 0.9815 | 0.0173 |
| `acceptance` | 10 | 65 | 0.03589 | **0.03027** | 0.00562 | 0.01004 | 0.9662 | 0.02991 |
| `acceptance` | 20 | 65 | 0.0352 | **0.02975** | 0.00545 | 0.00952 | 0.9377 | 0.0284 |

### Walk-forward folds for the best basket (`momentum120` top 5, net)

| Fold | Period | Rebal | Net | Regime |
|---|---|---|---|---|
| 1 | 2018-07-16 → 2020-01-27 | 18 | 0.00341 | IS |
| 2 | 2020-03-02 → 2021-09-13 | 18 | 0.06045 | IS |
| 3 | 2021-10-11 → 2023-05-29 | 19 | 0.03884 | **OOS** |
| 4 | 2023-06-26 → 2025-01-27 | 18 | 0.05336 | **OOS** |
| 5 | 2025-02-24 → 2026-10-05 | 19 | 0.05075 | **OOS** |

_Net columns deduct the real cost model on the fraction of the basket that changed. Every configured top-N is reported; there is no code path that selects a flattering N._

---
## 5. What this means

- Data integrity: 1656 bars sit on a persistent volume level shift, of which 570 match a real split ratio; 0 unadjusted price discontinuities. Any shift breaks rvol20 comparability across that date.
- Redundancy: **no proposed feature adds information beyond the simple momentum/volume controls.** They are not repackaged — they are simply not predictive. The spec says discard the complexity.
- Multiple testing: 10 strategies tested against the seeded random null (-0.0246); 8 survive FDR control versus an expected ~0.5 false positives.
- Cross-sectional: the best basket (`momentum120` top 5) beat the equal-weight universe by 0.0 per rebalance (gross, before costs). Ranking did NOT add value.

> These are research results, not investment advice. Candidates are `HISTORICAL_CANDIDATE`, never "BUY".
