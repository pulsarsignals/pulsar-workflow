# Signal backtest — 2026-11

> Automatically generated from the PulsarSignals price database. Every number below is reproducible from the [indicator definitions](../docs/indicator-reference.md).

## Run metadata

| Item | Value |
|---|---|
| Generated | `2026-11-16T07:32:08Z` |
| Sample start | 2024-01-01 |
| Symbols | 7,572 |
| Daily bars | 4,253,876 |
| Horizons | 5d, 10d, 20d |

## Results

### 5 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 51,178 | 48.8% | +0.00% | -0.11% | -3.38% | +3.11% |
| RSI overbought reversal | 65,480 | 50.3% | +0.04% | -0.11% | -2.66% | +2.36% |
| MACD golden cross | 162,905 | 49.4% | +0.00% | -0.07% | -2.68% | +2.50% |
| MACD death cross | 162,015 | 52.0% | +0.13% | +0.18% | -2.45% | +2.63% |
| MA20/MA60 golden cross | 35,307 | 46.2% | -0.10% | -0.45% | -3.02% | +2.11% |
| MA20/MA60 death cross | 36,841 | 49.5% | +0.00% | +0.10% | -2.60% | +2.76% |
| Combined bullish setup | 8,793 | 51.2% | +0.09% | +0.18% | -2.83% | +3.16% |
| Combined bearish setup | 9,601 | 54.3% | +0.27% | +0.36% | -1.95% | +2.49% |

### 10 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 50,104 | 53.3% | +0.42% | +0.62% | -4.00% | +4.99% |
| RSI overbought reversal | 64,776 | 52.2% | +0.18% | +0.05% | -3.79% | +3.51% |
| MACD golden cross | 161,582 | 49.6% | +0.00% | -0.06% | -3.88% | +3.61% |
| MACD death cross | 160,571 | 52.8% | +0.24% | +0.32% | -3.64% | +3.81% |
| MA20/MA60 golden cross | 34,947 | 47.1% | -0.10% | -0.47% | -4.32% | +3.25% |
| MA20/MA60 death cross | 36,467 | 50.7% | +0.08% | +0.31% | -3.75% | +4.13% |
| Combined bullish setup | 8,713 | 51.8% | +0.18% | +0.13% | -4.30% | +4.36% |
| Combined bearish setup | 9,534 | 53.9% | +0.34% | +0.48% | -3.05% | +3.61% |

### 20 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 48,242 | 53.6% | +0.68% | +0.89% | -6.48% | +7.12% |
| RSI overbought reversal | 63,924 | 52.0% | +0.26% | +0.01% | -5.72% | +4.94% |
| MACD golden cross | 158,473 | 50.0% | +0.01% | -0.01% | -6.00% | +5.12% |
| MACD death cross | 158,406 | 53.1% | +0.38% | +0.68% | -5.21% | +5.44% |
| MA20/MA60 golden cross | 34,416 | 48.0% | -0.09% | -0.36% | -6.47% | +4.81% |
| MA20/MA60 death cross | 35,558 | 51.5% | +0.19% | +0.60% | -5.64% | +5.96% |
| Combined bullish setup | 8,541 | 48.6% | -0.06% | -0.45% | -6.95% | +5.56% |
| Combined bearish setup | 9,445 | 53.5% | +0.43% | +0.38% | -4.67% | +4.87% |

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
