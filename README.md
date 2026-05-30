# Monte Carlo Stock Price Simulator

This project implements a Monte Carlo–based simulation framework to model future stock price behavior using real historical market data.

Instead of producing a single price forecast, the simulator generates thousands of possible future price paths, helping visualize uncertainty and variability in stock price movements.

---

## Features

- Accepts any stock ticker (US and Indian markets)
- Automatically fetches historical price data
- Estimates return and volatility from past prices
- Simulates thousands of future price paths
- Visualizes uncertainty through multi-path graphs

---

## By the Numbers

- ~252 trading days per simulation year
- 10,000 simulated price paths per stock
- ~2.5 million data points generated per run  
  (252 days × 10,000 simulations)
- Tested on Reliance Industries, Apple (AAPL), and Tesla (TSLA)

---

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Yahoo Finance (yfinance)

---

## Example Output

The project includes Monte Carlo simulation graphs showing multiple possible future price paths for different stocks, highlighting how volatility affects uncertainty over time.

---

## Use Cases

- Understanding uncertainty in stock price movements
- Practicing financial modeling techniques
- Exploratory data analysis for market behavior
