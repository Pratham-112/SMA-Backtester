# SMA Backtester with Performance & Risk Metrics

A Python backtesting framework for a **Simple Moving Average (SMA) crossover trading strategy**.  
This project demonstrates how to build, test, and evaluate rule-based strategies on historical equity data.

---

## 📌 Features
- Implements SMA crossover logic (e.g., Buy when short-term SMA crosses above long-term SMA)
- Full backtest pipeline on historical price data
- Generates **institutional-style performance metrics**:
  - Cumulative Return, CAGR
  - Sharpe, Sortino, Omega
  - Max Drawdown, Calmar, Recovery Factor
  - Value-at-Risk (VaR), Conditional VaR (cVaR)
- Visualization of **equity curve**, **drawdowns**, and monthly performance
- Results exported using Matplotlib for charts and summary tables

---

## 📈 Sample Performance Metrics
| Metric                  | Value      |
|-------------------------|------------|
| Cumulative Return       | –0.19%     |
| CAGR                    | –0.19%     |
| Sharpe Ratio            | 0.05       |
| Sortino Ratio           | 0.07       |
| Max Drawdown            | –15.8%     |
| Calmar Ratio            | –0.01      |
| Daily VaR (95%)         | –1.35%     |
| Expected Shortfall      | –1.68%     |

> *The strategy currently shows a slightly negative CAGR but demonstrates the **backtesting and risk-reporting workflow**.*

---

## 🛠 Tech Stack
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- [Add any backtesting library you used]

---

## 🚀 How to Run
1. Clone the repository or open the notebook in Google Colab.
2. Install dependencies:
   ```bash
