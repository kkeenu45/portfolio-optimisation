# Portfolio Optimisation — Efficient Frontier & Sharpe Ratio Maximisation

A Python-based portfolio optimisation tool that uses **mathematical optimisation (SLSQP)** to find the optimal asset allocation across Bitcoin, S&P 500, Bonds, and Gold using 10 years of monthly historical data (2014–2024).

Built as part of MSc Digital Finance and Data Analytics coursework at Nottingham Trent University.

---

## What It Does

- Downloads 10 years of monthly historical price data using `yfinance`
- Calculates annualised **return, volatility, and Sharpe ratio** for any given portfolio
- Uses **scipy SLSQP optimisation** to mathematically find the portfolio that maximises the Sharpe ratio
- Runs a **Monte Carlo simulation (10,000 portfolios)** to visualise the Efficient Frontier
- Plots the optimal portfolio against the full frontier

---

## Assets Analysed

| Asset | Ticker |
|-------|--------|
| Bitcoin | BTC-USD |
| S&P 500 | ^GSPC |
| Bonds (20yr Treasury) | TLT |
| Gold | GC=F |

---

## Tech Stack

- Python 3
- `numpy` — matrix operations and weight calculations
- `pandas` — data manipulation
- `matplotlib` — Efficient Frontier visualisation
- `yfinance` — historical market data
- `scipy.optimize` — SLSQP constrained optimisation

---

## How to Run

```bash
# Install dependencies
pip install numpy pandas matplotlib yfinance scipy

# Run the notebook
jupyter notebook Op-Visual.ipynb
```

---

## Output

- Scatter plot of the Efficient Frontier (colour-coded by Sharpe ratio)
- Red star = mathematically optimal portfolio (maximum Sharpe ratio)
- Optimal asset weights and performance metrics printed to console

---

## Key Concepts

- **Sharpe Ratio** — measures return per unit of risk
- **SLSQP Optimisation** — constrained mathematical optimisation to find the exact maximum Sharpe ratio portfolio
- **Efficient Frontier** — the set of optimal portfolios offering the highest return for a given level of risk (Markowitz, 1952)
- **Monte Carlo Simulation** — randomly generates 10,000 portfolio combinations to approximate and visualise the frontier
