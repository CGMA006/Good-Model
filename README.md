# Stock prediction with XGBoost

Predicting Apple's (AAPL) next-day return from recent prices. This is the improved version of my first attempt, [Trash-Model](https://github.com/S-Pranjal1111/Trash-Model).

## Approach

1. Download daily AAPL prices since 2020 with [yfinance](https://pypi.org/project/yfinance/).
2. Features: yesterday's close and today's close.
3. Target: tomorrow's percentage change in price, instead of the raw price used in the first model.
4. Split the data by time: the first 80% for training, the last 20% for testing, so the model never sees the future.
5. Train an XGBoost regressor and plot predictions against real returns.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook good.ipynb
```

## Why returns instead of prices

A model that predicts tomorrow's price can look accurate just by copying today's price. Predicting the percentage change is a harder, more honest test.

This is a learning project, not financial advice.

## Built with

Python, pandas, yfinance, XGBoost, Matplotlib, Jupyter
