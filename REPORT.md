# Screener Backtest — Strategy Comparison

> DEGRADED-DATA RUN: no delivery/surveillance/calendar data, adjusted OHLCV only.

- **Config hash:** `f4b4e3f7a20e4a4de94970b4d9ad378c03686e60e75893306737484f02b2dcee`  
- **Window:** [None, None]  
- **Universe:** 2839 symbols, 2219 sessions (2018-01-01 → 2026-12-25)  
- **Benchmark (equal-weight B&H):** 0.6491

## Comparison at capital ₹1000

| Strategy | N | WinRate | SafeRate | TailBreach | Expectancy | PF | MaxDD | CAGR | Trades/yr |
|---|---|---|---|---|---|---|---|---|---|
| recovered_after_rej | 1152 | 0.1988 | 0.8507 | 0.1832 | 0.0113 | 1.3880 | - | - | - |
| trend | 159526 | 0.1195 | 0.7819 | 0.2760 | -0.0153 | 0.6190 | - | - | - |
| momentum_top | 6327 | 0.1710 | 0.6362 | 0.4119 | -0.0165 | 0.6580 | - | - | - |
| high_52w | 4796 | 0.1070 | 0.7663 | 0.2823 | -0.0177 | 0.5660 | - | - | - |
| high_effort_low_result | 10553 | 0.1155 | 0.7574 | 0.3097 | -0.0186 | 0.5660 | - | - | - |
| breakout_day | 9004 | 0.1351 | 0.7018 | 0.3608 | -0.0193 | 0.5800 | - | - | - |
| fip_proxy | 11297 | 0.0921 | 0.7889 | 0.2715 | -0.0198 | 0.5120 | - | - | - |
| vol_breakout | 20630 | 0.1232 | 0.7203 | 0.3443 | -0.0204 | 0.5490 | - | - | - |
| aae_acceptance | 881 | 0.0749 | 0.5278 | 0.1419 | -0.0221 | 0.4400 | - | - | - |
| random | 1610 | 0.0230 | 0.9273 | 0.0957 | -0.0250 | 0.2040 | - | - | - |
| trap | 2425 | 0.1930 | 0.4520 | 0.5876 | -0.0275 | 0.5420 | - | - | - |

## Capital sensitivity (₹1000 / ₹10,000 / ₹1,00,000)

| Strategy | Capital | N | Expectancy | WinRate | SafeRate |
|---|---|---|---|---|---|
| aae_acceptance | 1000 | 881 | -0.0221 | 0.0749 | 0.5278 |
| trap | 1000 | 2425 | -0.0275 | 0.1930 | 0.4520 |
| breakout_day | 1000 | 9004 | -0.0193 | 0.1351 | 0.7018 |
| vol_breakout | 1000 | 20630 | -0.0204 | 0.1232 | 0.7203 |
| momentum_top | 1000 | 6327 | -0.0165 | 0.1710 | 0.6362 |
| high_52w | 1000 | 4796 | -0.0177 | 0.1070 | 0.7663 |
| trend | 1000 | 159526 | -0.0153 | 0.1195 | 0.7819 |
| fip_proxy | 1000 | 11297 | -0.0198 | 0.0921 | 0.7889 |
| high_effort_low_result | 1000 | 10553 | -0.0186 | 0.1155 | 0.7574 |
| recovered_after_rej | 1000 | 1152 | 0.0113 | 0.1988 | 0.8507 |
| random | 1000 | 1610 | -0.0250 | 0.0230 | 0.9273 |

## How to read this

- **SafeRate** = fraction of trades that did NOT stop out first (target/time exits).
- **TailBreach** = fraction of trades with a realised net loss worse than −7%.
- **Trap (B1)** is the honest benchmark for the fear: buying stocks already up ≥15%.
- Adjusted OHLCV only; delivery/band/circuit filters are reported as NA, not guessed.
