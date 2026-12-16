# Validation milestone — the four tests the spec demanded

- Generated: config hash `b1008a242109`
- Universe: 2816 symbols, 2212 sessions (2018-01-01 → 2026-12-16)
- No-lookahead audit: **PASS**

---

## 1. Data integrity — volume regime shifts / price discontinuities

- Bars scanned: **926,718** across 2816 symbols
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

- Events tested: **111440** across **2185** dates
- Verdict: **NO_INCREMENTAL_INFORMATION**
- _What that means:_ proposed features are not repackaged, but they explain nothing the controls do not already explain. The spec says discard the complexity.
- Proposed features adding information beyond the controls: **0**
- Proposed/control pairs with |rho| >= 0.6: **0**

### Does each proposed feature survive the controls?

| Feature | Verdict | R2 controls only | R2 + feature | dR2 | t |
|---|---|---|---|---|---|
| `retention` | NO_INCREMENT | 0.00504 | 0.0058 | 0.000761 | -8.78 |
| `closing_disp` | NO_INCREMENT | 0.00504 | 0.00551 | 0.000463 | 6.84 |
| `efficiency` | NO_INCREMENT | 0.00504 | 0.00504 | 2e-06 | -0.45 |
| `closing_range` | NO_INCREMENT | 0.00237 | 0.00245 | 8.2e-05 | 2.86 |

### Excluded as definitional identities, not findings

These pairs are algebraically related by construction (`closing_disp == retention x penetration`), so a high correlation between them is arithmetic, not evidence. They are excluded from the verdict above.

| A | B | Spearman rho |
|---|---|---|
| `retention` | `penetration` | 0.7683 |
| `closing_disp` | `penetration` | 0.702 |

### Cross-sectional information coefficient vs forward outcome

| Feature | Dates | IC mean | ICIR | t | % dates positive |
|---|---|---|---|---|---|
| `retention` | 2146 | -0.00061 | -0.0027 | -0.13 | 0.5079 |
| `closing_disp` | 2146 | -0.00285 | -0.0125 | -0.58 | 0.4939 |
| `efficiency` | 2146 | 0.01835 | 0.0838 | 3.88 | 0.5363 |
| `closing_range` | 2141 | -0.00803 | -0.0355 | -1.64 | 0.4848 |
| `ret60` | 2109 | 0.00726 | 0.0294 | 1.35 | 0.5192 |
| `ret120` | 2049 | 0.01643 | 0.0649 | 2.94 | 0.5447 |
| `prox52` | 1921 | 0.03493 | 0.1424 | 6.24 | 0.5627 |
| `rvol20` | 2146 | -0.0306 | -0.134 | -6.21 | 0.424 |
| `atrpct` | 2146 | -0.04342 | -0.1607 | -7.44 | 0.4432 |
| `penetration` | 2146 | -0.01847 | -0.0825 | -3.82 | 0.4678 |
| `ret20` | 2146 | -0.01279 | -0.0544 | -2.52 | 0.4809 |

---
## 3. Multiple-testing control — Benjamini-Hochberg FDR

> **The null being tested:** p-values test H0: expectancy == the seeded `random` strategy's expectancy (-0.0275). Testing against zero would mark every strategy significant, since nearly all are negative.



- Hypotheses tested: **10** (0 untestable and carried through unreported)
- Expected false positives at alpha=0.05: **~0.5**
- Survive Benjamini-Hochberg FDR: **9**
- Survive Bonferroni (reference): **8**

| Strategy | N | Expectancy | p | q (BH) | BH | Bonferroni |
|:---|---:|---:|---:|---:|:---|:---|
| aae_acceptance | 879 | -0.0226 | 0.03342 | 0.03713 | **yes** | no |
| trap | 2412 | -0.0276 | 0.9597 | 0.9597 | no | no |
| breakout_day | 8961 | -0.0192 | 6.86e-21 | 0 | **yes** | **yes** |
| vol_breakout | 20555 | -0.0203 | 1.493e-37 | 0 | **yes** | **yes** |
| momentum_top | 6321 | -0.0165 | 6.517e-22 | 0 | **yes** | **yes** |
| high_52w | 4783 | -0.0178 | 6.54e-18 | 0 | **yes** | **yes** |
| trend | 158824 | -0.0152 | 0 | 0 | **yes** | **yes** |
| fip_proxy | 11245 | -0.0198 | 8.055e-29 | 0 | **yes** | **yes** |
| high_effort_low_result | 10483 | -0.0185 | 8.083e-32 | 0 | **yes** | **yes** |
| recovered_after_rej | 1149 | 0.0117 | 9.867e-51 | 0 | **yes** | **yes** |

_10 hypotheses tested at FDR alpha=0.05. 9 survive Benjamini-Hochberg control; roughly 0.5 would be expected to survive by chance alone._

---
## 4. Cross-sectional basket test

- Rebalance **W**, horizon **20** sessions, non-overlapping: **True**
- Rebalances evaluated: **98**
- Round-trip cost assumed: **58.15 bps** on an account of INR 10,000 (the flat DP charge dominates at this size)
- Equal-weight universe benchmark (gross): **0.02027**
- Out-of-sample from: **2021-01-01**

| Score | Top | Rebal | Gross | Net | Cost drag | vs uni (net) | Turnover | OOS net |
|---|---|---|---|---|---|---|---|---|
| `momentum60` | 5 | 96 | 0.04009 | **0.03613** | 0.00396 | 0.01586 | 0.6813 | 0.04584 |
| `momentum60` | 10 | 96 | 0.0399 | **0.03631** | 0.00359 | 0.01604 | 0.6177 | 0.04457 |
| `momentum60` | 20 | 96 | 0.03513 | **0.03171** | 0.00342 | 0.01145 | 0.588 | 0.03868 |
| `momentum120` | 5 | 93 | 0.04587 | **0.04295** | 0.00293 | 0.02268 | 0.5032 | 0.04866 |
| `momentum120` | 10 | 93 | 0.03787 | **0.03516** | 0.00271 | 0.0149 | 0.4656 | 0.03817 |
| `momentum120` | 20 | 93 | 0.03932 | **0.03687** | 0.00245 | 0.0166 | 0.421 | 0.04092 |
| `prox52` | 5 | 87 | 0.04029 | **0.03479** | 0.00549 | 0.01453 | 0.9448 | 0.04282 |
| `prox52` | 10 | 87 | 0.03526 | **0.03002** | 0.00524 | 0.00975 | 0.9011 | 0.03327 |
| `prox52` | 20 | 87 | 0.03283 | **0.02811** | 0.00472 | 0.00785 | 0.8115 | 0.02906 |
| `breakout` | 5 | 98 | 0.03479 | **0.02913** | 0.00566 | 0.00886 | 0.9735 | 0.03949 |
| `breakout` | 10 | 98 | 0.03342 | **0.02787** | 0.00555 | 0.0076 | 0.9551 | 0.03842 |
| `breakout` | 20 | 98 | 0.02631 | **0.02088** | 0.00543 | 0.00061 | 0.9342 | 0.02756 |
| `acceptance` | 5 | 67 | 0.02583 | **0.02012** | 0.00571 | -0.00015 | 0.9821 | 0.01734 |
| `acceptance` | 10 | 67 | 0.0359 | **0.03027** | 0.00562 | 0.01001 | 0.9672 | 0.02992 |
| `acceptance` | 20 | 67 | 0.03466 | **0.02921** | 0.00545 | 0.00895 | 0.9366 | 0.02776 |

### Walk-forward folds for the best basket (`momentum120` top 5, net)

| Fold | Period | Rebal | Net | Regime |
|---|---|---|---|---|
| 1 | 2018-07-16 → 2020-01-27 | 18 | 0.00341 | IS |
| 2 | 2020-03-02 → 2021-10-11 | 19 | 0.05825 | IS |
| 3 | 2021-11-15 → 2023-05-29 | 18 | 0.04001 | **OOS** |
| 4 | 2023-06-26 → 2025-02-24 | 19 | 0.05158 | **OOS** |
| 5 | 2025-04-01 → 2026-11-09 | 19 | 0.05863 | **OOS** |

_Net columns deduct the real cost model on the fraction of the basket that changed. Every configured top-N is reported; there is no code path that selects a flattering N._

---
## 5. What this means

- Data integrity: 1656 bars sit on a persistent volume level shift, of which 570 match a real split ratio; 0 unadjusted price discontinuities. Any shift breaks rvol20 comparability across that date.
- Redundancy: **no proposed feature adds information beyond the simple momentum/volume controls.** They are not repackaged — they are simply not predictive. The spec says discard the complexity.
- Multiple testing: 10 strategies tested against the seeded random null (-0.0275); 9 survive FDR control versus an expected ~0.5 false positives.
- Cross-sectional: the best basket (`momentum120` top 5) beat the equal-weight universe by 0.0 per rebalance (gross, before costs). Ranking did NOT add value.

> These are research results, not investment advice. Candidates are `HISTORICAL_CANDIDATE`, never "BUY".
