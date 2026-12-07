# Signal backtest — 2026-12

> Automatically generated from the PulsarSignals price database. Every number below is reproducible from the [indicator definitions](../docs/indicator-reference.md).

## Run metadata

| Item | Value |
|---|---|
| Generated | `2026-12-07T07:32:33Z` |
| Sample start | 2024-01-01 |
| Symbols | 7,644 |
| Daily bars | 4,373,605 |
| Horizons | 5d, 10d, 20d |

## Results

### 5 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 53,719 | 49.0% | +0.00% | -0.06% | -3.41% | +3.21% |
| RSI overbought reversal | 66,898 | 50.1% | +0.02% | -0.13% | -2.69% | +2.36% |
| MACD golden cross | 167,379 | 49.1% | +0.00% | -0.11% | -2.75% | +2.51% |
| MACD death cross | 167,156 | 51.8% | +0.12% | +0.16% | -2.50% | +2.65% |
| MA20/MA60 golden cross | 36,448 | 45.9% | -0.12% | -0.52% | -3.12% | +2.11% |
| MA20/MA60 death cross | 37,824 | 49.5% | +0.00% | +0.10% | -2.64% | +2.77% |
| Combined bullish setup | 9,081 | 50.6% | +0.07% | +0.07% | -2.94% | +3.13% |
| Combined bearish setup | 9,824 | 54.0% | +0.26% | +0.33% | -2.02% | +2.48% |

### 10 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 52,224 | 52.5% | +0.32% | +0.37% | -4.38% | +4.91% |
| RSI overbought reversal | 66,661 | 52.0% | +0.17% | +0.01% | -3.85% | +3.49% |
| MACD golden cross | 165,533 | 49.2% | +0.00% | -0.16% | -4.03% | +3.58% |
| MACD death cross | 166,122 | 52.5% | +0.22% | +0.28% | -3.71% | +3.80% |
| MA20/MA60 golden cross | 36,210 | 46.7% | -0.14% | -0.56% | -4.43% | +3.22% |
| MA20/MA60 death cross | 37,450 | 50.4% | +0.06% | +0.27% | -3.84% | +4.13% |
| Combined bullish setup | 8,962 | 51.1% | +0.12% | -0.06% | -4.54% | +4.30% |
| Combined bearish setup | 9,797 | 53.6% | +0.30% | +0.41% | -3.17% | +3.55% |

### 20 trading-day horizon

| Signal | Occurrences | Win rate | Median | Trimmed mean | P25 | P75 |
|---|---:|---:|---:|---:|---:|---:|
| RSI oversold recovery | 50,665 | 52.5% | +0.50% | +0.56% | -6.97% | +6.99% |
| RSI overbought reversal | 65,745 | 51.9% | +0.25% | -0.02% | -5.78% | +4.96% |
| MACD golden cross | 163,129 | 49.6% | +0.00% | -0.14% | -6.20% | +5.09% |
| MACD death cross | 162,408 | 52.9% | +0.35% | +0.61% | -5.34% | +5.45% |
| MA20/MA60 golden cross | 35,430 | 47.8% | -0.13% | -0.47% | -6.58% | +4.78% |
| MA20/MA60 death cross | 36,743 | 51.0% | +0.14% | +0.43% | -5.90% | +5.91% |
| Combined bullish setup | 8,797 | 48.2% | -0.12% | -0.56% | -7.08% | +5.52% |
| Combined bearish setup | 9,627 | 53.2% | +0.40% | +0.32% | -4.77% | +4.85% |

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
