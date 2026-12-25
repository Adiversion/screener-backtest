# Validation milestone — the four tests the spec demanded

- Generated: config hash `b1008a242109`
- Universe: 2839 symbols, 2219 sessions (2018-01-01 → 2026-12-25)
- No-lookahead audit: **PASS**

---

## 1. Data integrity — volume regime shifts / price discontinuities

- Bars scanned: **937,547** across 2839 symbols
- Verdict: **VOLUME REGIME SHIFTS FOUND**
- Persistent volume level shifts: **1661**
- Of those, ratio matches a real split ratio: **572** (unexplained: 1089)
- Unadjusted price discontinuities: **0**
- Symbols affected: **457**

> **Honest reading.** `yfinance` is called with `auto_adjust=True`, which back-adjusts OHLC but does **not** split-adjust Volume, so an unadjusted split would be visible here as a flat-price volume step. Only 572 of 1661 shifts match a plausible split ratio (1.25, 1.5, 2.0, 3.0, 4.0, 5.0, 10.0), and price-continuity testing finds no discontinuities at all — so this scan did **not** produce clear evidence of a widespread split-adjustment defect. The remaining 1089 shifts are consistent with genuine liquidity regime changes (index inclusion, rebalance): valid data, but they still break `rvol20` comparability across the shift date, so they are worth seeing.

`360ONE`, `AARTIIND`, `AAVAS`, `ABBOTINDIA`, `ABCAPITAL`, `ABDL`, `ABREL`, `ABSLAMC`, `ACC`, `ACE`, `ACMESOLAR`, `ACUTAAS`, `ADANIENSOL`, `ADANIENT`, `ADANIGREEN`, `ADANIPORTS`, `ADANIPOWER`, `AEGISLOG`, `AEGISVOPAK`, `AETHER`, `AFFLE`, `AIAENG`, `AIIL`, `AJANTPHARM`, `ALKEM`, `AMBER`, `AMBUJACEM`, `ANANDRATHI`, `ANANTRAJ`, `ANGELONE`, `ANURAS`, `APARINDS`, `APLAPOLLO`, `APOLLOHOSP`, `APOLLOTYRE`, `APTUS`, `ARE&M`, `ASAHIINDIA`, `ASHOKLEY`, `ASIANPAINT`, `ASTERDM`, `ASTRAL`, `ATGL`, `ATHERENERG`, `ATUL`, `AUBANK`, `AUROPHARMA`, `AVANTIFEED`, `AWL`, `AXISBANK`, `AZAD`, `BAJAJFINSV`, `BAJAJHFL`, `BAJAJHLDNG`, `BAJFINANCE`, `BALKRISIND`, `BALRAMCHIN`, `BANDHANBNK`, `BANKBARODA`, `BANKINDIA`
_...and 397 more symbols._

---
## 2. Redundancy control — is the signal just repackaged momentum?

- Events tested: **111634** across **2191** dates
- Verdict: **NO_INCREMENTAL_INFORMATION**
- _What that means:_ proposed features are not repackaged, but they explain nothing the controls do not already explain. The spec says discard the complexity.
- Proposed features adding information beyond the controls: **0**
- Proposed/control pairs with |rho| >= 0.6: **0**

### Does each proposed feature survive the controls?

| Feature | Verdict | R2 controls only | R2 + feature | dR2 | t |
|---|---|---|---|---|---|
| `retention` | NO_INCREMENT | 0.00254 | 0.00255 | 7e-06 | -0.83 |
| `closing_disp` | NO_INCREMENT | 0.00254 | 0.0027 | 0.000158 | 4.0 |
| `efficiency` | NO_INCREMENT | 0.00254 | 0.00254 | 1e-06 | -0.31 |
| `closing_range` | NO_INCREMENT | 0.00119 | 0.00121 | 1.5e-05 | 1.23 |

### Excluded as definitional identities, not findings

These pairs are algebraically related by construction (`closing_disp == retention x penetration`), so a high correlation between them is arithmetic, not evidence. They are excluded from the verdict above.

| A | B | Spearman rho |
|---|---|---|
| `retention` | `penetration` | 0.7682 |
| `closing_disp` | `penetration` | 0.7019 |

### Cross-sectional information coefficient vs forward outcome

| Feature | Dates | IC mean | ICIR | t | % dates positive |
|---|---|---|---|---|---|
| `retention` | 2153 | 6e-05 | 0.0003 | 0.01 | 0.51 |
| `closing_disp` | 2153 | -0.00269 | -0.0119 | -0.55 | 0.4928 |
| `efficiency` | 2153 | 0.01789 | 0.0818 | 3.79 | 0.5365 |
| `closing_range` | 2148 | -0.00868 | -0.0382 | -1.77 | 0.4842 |
| `ret60` | 2116 | 0.0073 | 0.0296 | 1.36 | 0.518 |
| `ret120` | 2056 | 0.01621 | 0.0637 | 2.89 | 0.5418 |
| `prox52` | 1928 | 0.03565 | 0.145 | 6.37 | 0.5633 |
| `rvol20` | 2153 | -0.03057 | -0.1344 | -6.23 | 0.4259 |
| `atrpct` | 2153 | -0.04395 | -0.1628 | -7.56 | 0.4403 |
| `penetration` | 2153 | -0.01759 | -0.0789 | -3.66 | 0.4696 |
| `ret20` | 2153 | -0.01281 | -0.0544 | -2.52 | 0.4812 |

---
## 3. Multiple-testing control — Benjamini-Hochberg FDR

> **The null being tested:** p-values test H0: expectancy == the seeded `random` strategy's expectancy (-0.025). Testing against zero would mark every strategy significant, since nearly all are negative.



- Hypotheses tested: **10** (0 untestable and carried through unreported)
- Expected false positives at alpha=0.05: **~0.5**
- Survive Benjamini-Hochberg FDR: **8**
- Survive Bonferroni (reference): **8**

| Strategy | N | Expectancy | p | q (BH) | BH | Bonferroni |
|:---|---:|---:|---:|---:|:---|:---|
| aae_acceptance | 881 | -0.0221 | 0.2116 | 0.2116 | no | no |
| trap | 2425 | -0.0275 | 0.2044 | 0.2116 | no | no |
| breakout_day | 9004 | -0.0193 | 1.033e-10 | 0 | **yes** | **yes** |
| vol_breakout | 20630 | -0.0204 | 2.458e-16 | 0 | **yes** | **yes** |
| momentum_top | 6327 | -0.0165 | 1.023e-13 | 0 | **yes** | **yes** |
| high_52w | 4796 | -0.0177 | 5.81e-11 | 0 | **yes** | **yes** |
| trend | 159526 | -0.0153 | 0 | 0 | **yes** | **yes** |
| fip_proxy | 11297 | -0.0198 | 4.694e-14 | 0 | **yes** | **yes** |
| high_effort_low_result | 10553 | -0.0186 | 5.032e-17 | 0 | **yes** | **yes** |
| recovered_after_rej | 1152 | 0.0113 | 4.682e-44 | 0 | **yes** | **yes** |

_10 hypotheses tested at FDR alpha=0.05. 8 survive Benjamini-Hochberg control; roughly 0.5 would be expected to survive by chance alone._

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
| `breakout` | 10 | 98 | 0.03337 | **0.02782** | 0.00555 | 0.00755 | 0.9551 | 0.03835 |
| `breakout` | 20 | 98 | 0.02631 | **0.02088** | 0.00543 | 0.00061 | 0.9342 | 0.02756 |
| `acceptance` | 5 | 67 | 0.02583 | **0.02012** | 0.00571 | -0.00015 | 0.9821 | 0.01734 |
| `acceptance` | 10 | 67 | 0.0359 | **0.03027** | 0.00562 | 0.01001 | 0.9672 | 0.02992 |
| `acceptance` | 20 | 67 | 0.03464 | **0.0292** | 0.00545 | 0.00893 | 0.9366 | 0.02774 |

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

- Data integrity: 1661 bars sit on a persistent volume level shift, of which 572 match a real split ratio; 0 unadjusted price discontinuities. Any shift breaks rvol20 comparability across that date.
- Redundancy: **no proposed feature adds information beyond the simple momentum/volume controls.** They are not repackaged — they are simply not predictive. The spec says discard the complexity.
- Multiple testing: 10 strategies tested against the seeded random null (-0.025); 8 survive FDR control versus an expected ~0.5 false positives.
- Cross-sectional: the best basket (`momentum120` top 5) beat the equal-weight universe by 0.0 per rebalance (gross, before costs). Ranking did NOT add value.

> These are research results, not investment advice. Candidates are `HISTORICAL_CANDIDATE`, never "BUY".
