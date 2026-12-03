# Screener Backtest — Strategy Comparison

> DEGRADED-DATA RUN: no delivery/surveillance/calendar data, adjusted OHLCV only.

- **Config hash:** `f4b4e3f7a20e4a4de94970b4d9ad378c03686e60e75893306737484f02b2dcee`  
- **Window:** [None, None]  
- **Universe:** 2805 symbols, 2203 sessions (2018-01-01 → 2026-12-03)  
- **Benchmark (equal-weight B&H):** 0.6868

## Comparison at capital ₹1000

| Strategy | N | WinRate | SafeRate | TailBreach | Expectancy | PF | MaxDD | CAGR | Trades/yr |
|---|---|---|---|---|---|---|---|---|---|
| recovered_after_rej | 1146 | 0.1998 | 0.8508 | 0.1824 | 0.0114 | 1.3910 | - | - | - |
| trend | 158425 | 0.1200 | 0.7813 | 0.2765 | -0.0152 | 0.6210 | - | - | - |
| momentum_top | 6304 | 0.1715 | 0.6361 | 0.4112 | -0.0163 | 0.6620 | - | - | - |
| high_52w | 4773 | 0.1075 | 0.7653 | 0.2835 | -0.0177 | 0.5670 | - | - | - |
| high_effort_low_result | 10456 | 0.1161 | 0.7563 | 0.3106 | -0.0185 | 0.5690 | - | - | - |
| breakout_day | 8954 | 0.1357 | 0.7019 | 0.3610 | -0.0192 | 0.5830 | - | - | - |
| fip_proxy | 11210 | 0.0925 | 0.7881 | 0.2722 | -0.0198 | 0.5140 | - | - | - |
| vol_breakout | 20513 | 0.1238 | 0.7202 | 0.3448 | -0.0203 | 0.5510 | - | - | - |
| aae_acceptance | 879 | 0.0739 | 0.5267 | 0.1399 | -0.0222 | 0.4380 | - | - | - |
| random | 1666 | 0.0204 | 0.9352 | 0.0876 | -0.0246 | 0.2210 | - | - | - |
| trap | 2416 | 0.1937 | 0.4516 | 0.5873 | -0.0276 | 0.5420 | - | - | - |

## Capital sensitivity (₹1000 / ₹10,000 / ₹1,00,000)

| Strategy | Capital | N | Expectancy | WinRate | SafeRate |
|---|---|---|---|---|---|
| aae_acceptance | 1000 | 879 | -0.0222 | 0.0739 | 0.5267 |
| trap | 1000 | 2416 | -0.0276 | 0.1937 | 0.4516 |
| breakout_day | 1000 | 8954 | -0.0192 | 0.1357 | 0.7019 |
| vol_breakout | 1000 | 20513 | -0.0203 | 0.1238 | 0.7202 |
| momentum_top | 1000 | 6304 | -0.0163 | 0.1715 | 0.6361 |
| high_52w | 1000 | 4773 | -0.0177 | 0.1075 | 0.7653 |
| trend | 1000 | 158425 | -0.0152 | 0.1200 | 0.7813 |
| fip_proxy | 1000 | 11210 | -0.0198 | 0.0925 | 0.7881 |
| high_effort_low_result | 1000 | 10456 | -0.0185 | 0.1161 | 0.7563 |
| recovered_after_rej | 1000 | 1146 | 0.0114 | 0.1998 | 0.8508 |
| random | 1000 | 1666 | -0.0246 | 0.0204 | 0.9352 |

## How to read this

- **SafeRate** = fraction of trades that did NOT stop out first (target/time exits).
- **TailBreach** = fraction of trades with a realised net loss worse than −7%.
- **Trap (B1)** is the honest benchmark for the fear: buying stocks already up ≥15%.
- Adjusted OHLCV only; delivery/band/circuit filters are reported as NA, not guessed.
