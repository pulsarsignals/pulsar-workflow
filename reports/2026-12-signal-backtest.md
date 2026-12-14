# Signal backtest — 2026-12

> Automatically generated from the PulsarSignals price database. Every number below is reproducible from the [indicator definitions](../docs/indicator-reference.md).

## Run metadata

| Item | Value |
|---|---|
| Generated | `2026-12-14T07:32:41Z` |
| Sample start | 2024-01-01 |
| Symbols | 7,682 |
| Daily bars | 4,424,321 |
| Horizons | 5d, 10d, 20d |

## Results

### 5 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 54,335 | 48.9% | +0.00% | -0.09% | -3.45% | +3.21% |
| RSI overbought reversal | 67,492 | 50.1% | +0.02% | -0.14% | -2.71% | +2.36% |
| MACD golden cross | 170,139 | 48.9% | +0.00% | -0.14% | -2.80% | +2.50% |
| MACD death cross | 168,733 | 51.8% | +0.11% | +0.15% | -2.52% | +2.65% |
| MA20/MA60 golden cross | 36,807 | 45.8% | -0.13% | -0.55% | -3.15% | +2.11% |
| MA20/MA60 death cross | 38,209 | 49.4% | +0.00% | +0.10% | -2.66% | +2.77% |
| Combined bullish setup | 9,256 | 50.3% | +0.04% | +0.03% | -3.02% | +3.11% |
| Combined bearish setup | 9,918 | 53.9% | +0.25% | +0.33% | -2.03% | +2.48% |

### 10 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 53,771 | 52.4% | +0.32% | +0.38% | -4.42% | +4.93% |
| RSI overbought reversal | 67,175 | 51.9% | +0.17% | +0.01% | -3.86% | +3.50% |
| MACD golden cross | 167,884 | 49.1% | +0.00% | -0.17% | -4.08% | +3.58% |
| MACD death cross | 167,783 | 52.6% | +0.23% | +0.30% | -3.71% | +3.84% |
| MA20/MA60 golden cross | 36,587 | 46.7% | -0.14% | -0.58% | -4.44% | +3.23% |
| MA20/MA60 death cross | 37,886 | 50.4% | +0.06% | +0.27% | -3.87% | +4.15% |
| Combined bullish setup | 9,105 | 50.9% | +0.11% | -0.08% | -4.57% | +4.30% |
| Combined bearish setup | 9,851 | 53.6% | +0.31% | +0.43% | -3.17% | +3.57% |

### 20 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 51,695 | 52.2% | +0.43% | +0.44% | -7.14% | +6.95% |
| RSI overbought reversal | 66,530 | 51.9% | +0.24% | -0.05% | -5.81% | +4.95% |
| MACD golden cross | 165,061 | 49.5% | +0.00% | -0.20% | -6.30% | +5.07% |
| MACD death cross | 164,140 | 52.8% | +0.34% | +0.58% | -5.39% | +5.44% |
| MA20/MA60 golden cross | 35,989 | 47.5% | -0.17% | -0.52% | -6.67% | +4.76% |
| MA20/MA60 death cross | 37,146 | 50.9% | +0.12% | +0.41% | -5.94% | +5.91% |
| Combined bullish setup | 8,932 | 47.8% | -0.18% | -0.68% | -7.22% | +5.45% |
| Combined bearish setup | 9,707 | 53.2% | +0.39% | +0.30% | -4.81% | +4.85% |

## How to read this

- **Win rate** is the share of occurrences with a positive forward return.
- **Median** is the middle observation; it is the primary statistic here because small-cap price history contains extreme outliers that make an arithmetic mean meaningless.
- **Trimmed mean** discards the top and bottom 1% before averaging.
- A high win rate with a small median means many tiny gains and a few large losses.

## Limitations

1. The sample spans roughly two years and does not cover a full market cycle.
2. Returns are **gross** — no commission, spread or slippage. At a 0.1% round trip, most medians here fall to zero or below.
3. Exits are time-based only; no stop-loss or take-profit is applied.
4. Illiquid small caps are over-represented and could not realistically be filled at the closing print.
5. Signal parameters are conventional but arbitrary; other periods give different numbers.
6. No survivorship correction for delisted names.
7. These are **absolute** returns, not excess returns over a market benchmark. A positive median may simply reflect the market rising.

## Data

- Machine-readable: [`data/signal-results-2026-12.csv`](../data/signal-results-2026-12.csv)
- Live version: <https://pulsarsignals.com/backtest.php>

## Disclaimer

Descriptive statistics about historical price behaviour. Not investment advice, not a trading strategy, and not a forecast.
