# Signal backtest — 2026-11

> Automatically generated from the PulsarSignals price database. Every number below is reproducible from the [indicator definitions](../docs/indicator-reference.md).

## Run metadata

| Item | Value |
|---|---|
| Generated | `2026-11-23T07:32:32Z` |
| Sample start | 2024-01-01 |
| Symbols | 7,607 |
| Daily bars | 4,300,544 |
| Horizons | 5d, 10d, 20d |

## Results

### 5 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 51,908 | 48.5% | +0.00% | -0.18% | -3.46% | +3.09% |
| RSI overbought reversal | 66,149 | 50.1% | +0.02% | -0.13% | -2.69% | +2.35% |
| MACD golden cross | 164,635 | 49.2% | +0.00% | -0.12% | -2.73% | +2.49% |
| MACD death cross | 163,634 | 51.8% | +0.12% | +0.15% | -2.49% | +2.62% |
| MA20/MA60 golden cross | 35,846 | 45.9% | -0.12% | -0.51% | -3.10% | +2.09% |
| MA20/MA60 death cross | 37,207 | 49.4% | +0.00% | +0.08% | -2.64% | +2.75% |
| Combined bullish setup | 8,917 | 50.7% | +0.07% | +0.08% | -2.93% | +3.12% |
| Combined bearish setup | 9,679 | 54.1% | +0.26% | +0.34% | -1.99% | +2.49% |

### 10 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 51,198 | 52.7% | +0.35% | +0.42% | -4.25% | +4.91% |
| RSI overbought reversal | 65,681 | 52.0% | +0.17% | +0.02% | -3.83% | +3.49% |
| MACD golden cross | 163,211 | 49.5% | +0.00% | -0.10% | -3.94% | +3.59% |
| MACD death cross | 162,427 | 52.6% | +0.23% | +0.28% | -3.70% | +3.80% |
| MA20/MA60 golden cross | 35,420 | 46.9% | -0.12% | -0.51% | -4.37% | +3.23% |
| MA20/MA60 death cross | 36,879 | 50.5% | +0.08% | +0.28% | -3.80% | +4.13% |
| Combined bullish setup | 8,804 | 51.6% | +0.16% | +0.08% | -4.36% | +4.35% |
| Combined bearish setup | 9,624 | 53.7% | +0.32% | +0.44% | -3.13% | +3.58% |

### 20 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 49,185 | 53.2% | +0.61% | +0.74% | -6.67% | +7.06% |
| RSI overbought reversal | 64,536 | 52.0% | +0.26% | -0.01% | -5.74% | +4.95% |
| MACD golden cross | 160,242 | 49.9% | +0.00% | -0.05% | -6.06% | +5.12% |
| MACD death cross | 159,790 | 53.0% | +0.36% | +0.64% | -5.26% | +5.43% |
| MA20/MA60 golden cross | 34,745 | 47.9% | -0.10% | -0.41% | -6.51% | +4.80% |
| MA20/MA60 death cross | 36,037 | 51.2% | +0.17% | +0.54% | -5.76% | +5.95% |
| Combined bullish setup | 8,629 | 48.5% | -0.08% | -0.50% | -7.02% | +5.55% |
| Combined bearish setup | 9,500 | 53.4% | +0.43% | +0.38% | -4.70% | +4.87% |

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
