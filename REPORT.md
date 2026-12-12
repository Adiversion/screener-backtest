# Screener Backtest — Strategy Comparison

> DEGRADED-DATA RUN: no delivery/surveillance/calendar data, adjusted OHLCV only.

- **Config hash:** `f4b4e3f7a20e4a4de94970b4d9ad378c03686e60e75893306737484f02b2dcee`  
- **Window:** [None, None]  
- **Universe:** 2813 symbols, 2209 sessions (2018-01-01 → 2026-12-11)  
- **Benchmark (equal-weight B&H):** 0.6804

## Comparison at capital ₹1000

| Strategy | N | WinRate | SafeRate | TailBreach | Expectancy | PF | MaxDD | CAGR | Trades/yr |
|---|---|---|---|---|---|---|---|---|---|
| recovered_after_rej | 1147 | 0.1997 | 0.8500 | 0.1831 | 0.0116 | 1.3970 | - | - | - |
| trend | 158362 | 0.1197 | 0.7816 | 0.2762 | -0.0152 | 0.6200 | - | - | - |
| momentum_top | 6310 | 0.1718 | 0.6353 | 0.4116 | -0.0164 | 0.6610 | - | - | - |
| high_52w | 4779 | 0.1071 | 0.7654 | 0.2831 | -0.0177 | 0.5660 | - | - | - |
| high_effort_low_result | 10442 | 0.1161 | 0.7568 | 0.3103 | -0.0185 | 0.5680 | - | - | - |
| breakout_day | 8952 | 0.1355 | 0.7017 | 0.3608 | -0.0192 | 0.5810 | - | - | - |
| fip_proxy | 11234 | 0.0925 | 0.7886 | 0.2719 | -0.0198 | 0.5130 | - | - | - |
| vol_breakout | 20496 | 0.1235 | 0.7200 | 0.3446 | -0.0203 | 0.5490 | - | - | - |
| aae_acceptance | 875 | 0.0731 | 0.5291 | 0.1417 | -0.0223 | 0.4350 | - | - | - |
| trap | 2415 | 0.1934 | 0.4530 | 0.5855 | -0.0276 | 0.5420 | - | - | - |
| random | 1667 | 0.0234 | 0.9196 | 0.1140 | -0.0279 | 0.1810 | - | - | - |

## Capital sensitivity (₹1000 / ₹10,000 / ₹1,00,000)

| Strategy | Capital | N | Expectancy | WinRate | SafeRate |
|---|---|---|---|---|---|
| aae_acceptance | 1000 | 875 | -0.0223 | 0.0731 | 0.5291 |
| trap | 1000 | 2415 | -0.0276 | 0.1934 | 0.4530 |
| breakout_day | 1000 | 8952 | -0.0192 | 0.1355 | 0.7017 |
| vol_breakout | 1000 | 20496 | -0.0203 | 0.1235 | 0.7200 |
| momentum_top | 1000 | 6310 | -0.0164 | 0.1718 | 0.6353 |
| high_52w | 1000 | 4779 | -0.0177 | 0.1071 | 0.7654 |
| trend | 1000 | 158362 | -0.0152 | 0.1197 | 0.7816 |
| fip_proxy | 1000 | 11234 | -0.0198 | 0.0925 | 0.7886 |
| high_effort_low_result | 1000 | 10442 | -0.0185 | 0.1161 | 0.7568 |
| recovered_after_rej | 1000 | 1147 | 0.0116 | 0.1997 | 0.8500 |
| random | 1000 | 1667 | -0.0279 | 0.0234 | 0.9196 |

## How to read this

- **SafeRate** = fraction of trades that did NOT stop out first (target/time exits).
- **TailBreach** = fraction of trades with a realised net loss worse than −7%.
- **Trap (B1)** is the honest benchmark for the fear: buying stocks already up ≥15%.
- Adjusted OHLCV only; delivery/band/circuit filters are reported as NA, not guessed.
