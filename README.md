# Monte Carlo Simulation in Finance

### Modeling Risk and Market Uncertainty Using Python

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Project Overview

This project implements Monte Carlo simulation using Geometric Brownian Motion (GBM) to model potential future Nifty 50 price movements and quantify financial risk.

The model uses historical market data to estimate return distributions, volatility and potential investment outcomes.

## Project Objectives

- Analyse historical Nifty 50 market data.
- Calculate daily logarithmic returns and annualized volatility.
- Simulate 1,000 potential price paths over 252 trading days.
- Estimate the probability of investment profit and loss.
- Calculate Value at Risk (VaR) and Conditional Value at Risk (CVaR).
- Validate simulation results using Python assertions.

## Methodology

1. Historical data collection using Yahoo Finance.
2. Statistical analysis of logarithmic returns.
3. Estimation of historical mean and volatility.
4. Random return generation using normal distributions.
5. Price path simulation using Geometric Brownian Motion.
6. Investment risk estimation and visualization.
7. Model validation.

## Simulation Parameters

| Parameter | Value |
|---|---|
| Market Index | Nifty 50 |
| Initial Investment | INR 100,000 |
| Simulations | 1,000 |
| Trading Days | 252 |
| Confidence Level | 95% |
| Random Seed | 42 |

## Financial Risk Metrics

- Expected terminal portfolio value
- Probability of profit and loss
- Annualized volatility
- 95% Value at Risk
- 95% Conditional Value at Risk

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- yfinance
- SciPy
- Jupyter Notebook

## How to Run

Install the required dependencies:

`pip install -r requirements.txt`

Launch Jupyter Notebook, open `Monte_Carlo_Simulation.ipynb` and execute all cells sequentially.
## Project Visualizations

### Monte Carlo Price Simulation

![Monte Carlo Simulation](monte_carlo_paths.png)

### Portfolio Risk Distribution

![Risk Distribution](risk_distribution.png)
## Model Limitations

- Assumes normally distributed and independent logarithmic returns.
- Assumes constant volatility.
- Historical market behaviour may not represent future conditions.
- Extreme market events may be underestimated.
- Transaction costs and taxes are excluded.

## Future Improvements

- Multi-asset portfolio simulation.
- Historical bootstrapping.
- GARCH volatility modeling.
- Portfolio optimization.

## Disclaimer

This project is intended for educational and quantitative finance research purposes. Simulation results are not guaranteed market predictions or investment recommendations.
