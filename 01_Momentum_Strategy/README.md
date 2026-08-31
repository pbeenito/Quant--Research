# Quantitative Momentum Strategy

![Momentum Strategy vs Buy & Hold - 2025](./equity_curve_2025.png)

## Overview

This project investigates a systematic momentum-based equity strategy applied to a portfolio of five large-cap technology stocks:

- Apple (AAPL)
- Microsoft (MSFT)
- NVIDIA (NVDA)
- Amazon (AMZN)
- Meta Platforms (META)

The strategy ranks stocks according to their past 60-day returns and invests equally in the two best-performing stocks.

The objective is to evaluate whether a simple momentum signal can generate attractive risk-adjusted returns and outperform a Buy & Hold benchmark.

## Strategy

The main strategy uses:

- **Momentum window:** 60 trading days
- **Portfolio size:** Top 2 stocks
- **Weighting:** Equal weight (50% per selected stock)
- **Rebalancing:** Daily
- **In-Sample period:** 2020–2024
- **Out-of-Sample period:** 2025

The analysis also evaluates alternative momentum windows and portfolio sizes as part of a robustness analysis.

## Methodology

The project includes:

1. Data collection and exploratory analysis
2. Daily return analysis
3. Statistical analysis of individual stocks
4. Momentum signal construction
5. In-Sample backtesting
6. Out-of-Sample testing
7. Robustness analysis
8. Drawdown analysis
9. Position and holding analysis
10. Portfolio turnover analysis
11. Transaction cost sensitivity
12. Comparison with a Buy & Hold benchmark

## Key Results

During the 2025 out-of-sample period, the 60-day Top-2 momentum strategy achieved:

| Metric | Momentum 60D Top-2 |
|---|---:|
| Annualized Return | 20.47% |
| CAGR | 17.75% |
| Annualized Volatility | 28.86% |
| Sharpe Ratio | 0.71 |
| Maximum Drawdown | -33.79% |
| Final Wealth | 1.1760 |

The Buy & Hold benchmark achieved:

| Metric | Buy & Hold |
|---|---:|
| Annualized Return | 19.38% |
| CAGR | 16.51% |
| Annualized Volatility | 28.87% |
| Sharpe Ratio | 0.67 |
| Maximum Drawdown | -26.16% |
| Final Wealth | 1.1637 |

The momentum strategy therefore produced slightly higher returns and a slightly higher Sharpe ratio than the benchmark, but at the cost of a substantially larger maximum drawdown.

## Robustness Analysis

The strategy was tested across multiple momentum windows:

- 20 trading days
- 60 trading days
- 120 trading days
- 252 trading days

and different portfolio sizes:

- Top 1
- Top 2
- Top 3

This analysis evaluates the sensitivity of strategy performance to parameter selection and helps assess the robustness of the momentum signal.

## Transaction Costs

Transaction costs were incorporated to evaluate the practical impact of portfolio turnover.

The analysis considers transaction costs of:

- 0 basis points
- 5 basis points
- 10 basis points
- 20 basis points

Results show that transaction costs have a meaningful impact on risk-adjusted performance, highlighting the importance of implementation costs in systematic trading strategies.

## Main Conclusion

The results suggest that momentum-based stock selection can generate attractive returns, but the evidence for persistent outperformance is limited.

The strategy slightly outperformed the Buy & Hold benchmark during the 2025 out-of-sample period, but this improvement came with greater downside risk.

The strong in-sample performance was also not fully replicated out-of-sample, highlighting the potential risks of parameter sensitivity and overfitting.

Future research could investigate longer out-of-sample periods, additional assets, alternative momentum definitions, volatility scaling, risk management techniques, and more realistic execution cost models.

## Tools

- Python
- pandas
- NumPy
- Matplotlib
- yfinance
- Jupyter Notebook

## Author

Pablo Benito Candil
