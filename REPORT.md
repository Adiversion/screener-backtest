# Screener Backtest — Strategy Comparison

> DEGRADED-DATA RUN: no delivery/surveillance/calendar data, adjusted OHLCV only.

- **Config hash:** `f4b4e3f7a20e4a4de94970b4d9ad378c03686e60e75893306737484f02b2dcee`  
- **Window:** [None, None]  
- **Universe:** 2816 symbols, 2212 sessions (2018-01-01 → 2026-12-16)  
- **Benchmark (equal-weight B&H):** 0.6820

## Comparison at capital ₹1000

| Strategy | N | WinRate | SafeRate | TailBreach | Expectancy | PF | MaxDD | CAGR | Trades/yr |
|---|---|---|---|---|---|---|---|---|---|
| recovered_after_rej | 1149 | 0.2010 | 0.8503 | 0.1828 | 0.0117 | 1.4030 | - | - | - |
| trend | 158824 | 0.1198 | 0.7814 | 0.2765 | -0.0152 | 0.6200 | - | - | - |
| momentum_top | 6321 | 0.1712 | 0.6364 | 0.4113 | -0.0165 | 0.6590 | - | - | - |
| high_52w | 4783 | 0.1073 | 0.7654 | 0.2831 | -0.0178 | 0.5650 | - | - | - |
| high_effort_low_result | 10483 | 0.1159 | 0.7570 | 0.3099 | -0.0185 | 0.5680 | - | - | - |
| breakout_day | 8961 | 0.1355 | 0.7016 | 0.3611 | -0.0192 | 0.5820 | - | - | - |
| fip_proxy | 11245 | 0.0924 | 0.7888 | 0.2713 | -0.0198 | 0.5130 | - | - | - |
| vol_breakout | 20555 | 0.1234 | 0.7199 | 0.3447 | -0.0203 | 0.5490 | - | - | - |
| aae_acceptance | 879 | 0.0717 | 0.5256 | 0.1433 | -0.0226 | 0.4290 | - | - | - |
| random | 1653 | 0.0157 | 0.9510 | 0.0738 | -0.0275 | 0.1470 | - | - | - |
| trap | 2412 | 0.1940 | 0.4507 | 0.5879 | -0.0276 | 0.5420 | - | - | - |

## Capital sensitivity (₹1000 / ₹10,000 / ₹1,00,000)

| Strategy | Capital | N | Expectancy | WinRate | SafeRate |
|---|---|---|---|---|---|
| aae_acceptance | 1000 | 879 | -0.0226 | 0.0717 | 0.5256 |
| trap | 1000 | 2412 | -0.0276 | 0.1940 | 0.4507 |
| breakout_day | 1000 | 8961 | -0.0192 | 0.1355 | 0.7016 |
| vol_breakout | 1000 | 20555 | -0.0203 | 0.1234 | 0.7199 |
| momentum_top | 1000 | 6321 | -0.0165 | 0.1712 | 0.6364 |
| high_52w | 1000 | 4783 | -0.0178 | 0.1073 | 0.7654 |
| trend | 1000 | 158824 | -0.0152 | 0.1198 | 0.7814 |
| fip_proxy | 1000 | 11245 | -0.0198 | 0.0924 | 0.7888 |
| high_effort_low_result | 1000 | 10483 | -0.0185 | 0.1159 | 0.7570 |
| recovered_after_rej | 1000 | 1149 | 0.0117 | 0.2010 | 0.8503 |
| random | 1000 | 1653 | -0.0275 | 0.0157 | 0.9510 |

## How to read this

- **SafeRate** = fraction of trades that did NOT stop out first (target/time exits).
- **TailBreach** = fraction of trades with a realised net loss worse than −7%.
- **Trap (B1)** is the honest benchmark for the fear: buying stocks already up ≥15%.
- Adjusted OHLCV only; delivery/band/circuit filters are reported as NA, not guessed.
