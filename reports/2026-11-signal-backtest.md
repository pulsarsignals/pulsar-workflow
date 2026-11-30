# Signal backtest — 2026-11

> Automatically generated from the PulsarSignals price database. Every number below is reproducible from the [indicator definitions](../docs/indicator-reference.md).

## Run metadata

| Item | Value |
|---|---|
| Generated | `2026-11-30T07:32:43Z` |
| Sample start | 2024-01-01 |
| Symbols | 7,607 |
| Daily bars | 4,308,013 |
| Horizons | 5d, 10d, 20d |

## Results

### 5 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 51,948 | 48.5% | +0.00% | -0.19% | -3.46% | +3.08% |
| RSI overbought reversal | 66,273 | 50.1% | +0.02% | -0.13% | -2.69% | +2.35% |
| MACD golden cross | 164,732 | 49.1% | +0.00% | -0.12% | -2.74% | +2.48% |
| MACD death cross | 164,409 | 51.7% | +0.11% | +0.13% | -2.51% | +2.61% |
| MA20/MA60 golden cross | 35,943 | 45.8% | -0.13% | -0.52% | -3.11% | +2.09% |
| MA20/MA60 death cross | 37,252 | 49.4% | +0.00% | +0.08% | -2.64% | +2.75% |
| Combined bullish setup | 8,923 | 50.7% | +0.07% | +0.07% | -2.93% | +3.12% |
| Combined bearish setup | 9,716 | 54.0% | +0.26% | +0.33% | -2.01% | +2.47% |

### 10 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 51,422 | 52.5% | +0.34% | +0.39% | -4.31% | +4.90% |
| RSI overbought reversal | 65,756 | 52.0% | +0.17% | +0.02% | -3.83% | +3.49% |
| MACD golden cross | 163,552 | 49.4% | +0.00% | -0.12% | -3.96% | +3.58% |
| MACD death cross | 162,560 | 52.6% | +0.23% | +0.28% | -3.70% | +3.79% |
| MA20/MA60 golden cross | 35,543 | 46.8% | -0.13% | -0.53% | -4.38% | +3.22% |
| MA20/MA60 death cross | 36,933 | 50.5% | +0.07% | +0.27% | -3.81% | +4.11% |
| Combined bullish setup | 8,842 | 51.4% | +0.15% | +0.01% | -4.42% | +4.33% |
| Combined bearish setup | 9,629 | 53.7% | +0.32% | +0.44% | -3.13% | +3.58% |

### 20 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 49,400 | 53.1% | +0.59% | +0.71% | -6.72% | +7.04% |
| RSI overbought reversal | 64,661 | 52.0% | +0.26% | -0.02% | -5.76% | +4.95% |
| MACD golden cross | 160,501 | 49.9% | +0.00% | -0.06% | -6.08% | +5.11% |
| MACD death cross | 159,989 | 53.0% | +0.36% | +0.63% | -5.28% | +5.43% |
| MA20/MA60 golden cross | 34,809 | 47.9% | -0.10% | -0.42% | -6.52% | +4.80% |
| MA20/MA60 death cross | 36,124 | 51.2% | +0.16% | +0.51% | -5.79% | +5.94% |
| Combined bullish setup | 8,641 | 48.4% | -0.09% | -0.51% | -7.03% | +5.54% |
| Combined bearish setup | 9,503 | 53.4% | +0.43% | +0.38% | -4.70% | +4.88% |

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

- Machine-readable: [`data/signal-results-2026-11.csv`](../data/signal-results-2026-11.csv)
- Live version: <https://pulsarsignals.com/backtest.php>

## Disclaimer

Descriptive statistics about historical price behaviour. Not investment advice, not a trading strategy, and not a forecast.
