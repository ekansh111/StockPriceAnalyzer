# StockPriceAnalyzer

An early Python project that turns a daily price series into buy and sell signals with a
moving-average crossover.

1. `EMACalculatorAndStuff.py` reads daily prices from `price_data.csv`, builds a 70-day and a
   140-day average (simple averages while warming up, exponential after that) and writes
   `DataWithEMA.csv`.
2. `BuyDollal.py` reads `DataWithEMA.csv`, prints a buy date when the 70-day average is above
   the 140-day average, then a sell date on the first day the price falls 0.7% or more.

`stock/StockPriceAnalyzer-master/` holds an earlier copy of the same scripts.

## Run

```bash
pip install pandas
python EMACalculatorAndStuff.py
python BuyDollal.py
```

Built with Python and pandas. Not investment advice.
