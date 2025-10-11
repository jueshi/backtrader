# Backtrader Start Guide

Welcome to `backtrader`! This guide will help you get started with the platform, from installation to running your first strategy.

## What is `backtrader`?

`backtrader` is a feature-rich Python library for backtesting and live trading. It allows you to focus on writing reusable trading strategies, indicators, and analyzers instead of spending time building infrastructure.

Key features include:

*   **Live Trading and Backtesting:** Supports both, with integrations for Interactive Brokers, Visual Chart, and Oanda.
*   **Data Feeds:** Easily load data from CSV files, online sources (like Yahoo Finance), pandas DataFrames, and more.
*   **Multiple Timeframes:** Work with multiple timeframes simultaneously.
*   **Indicators:** A comprehensive library of built-in indicators, with support for `TA-Lib`.
*   **Analyzers:** Evaluate your strategies with built-in analyzers for metrics like Sharpe Ratio and TimeReturn.
*   **Flexible Broker Simulation:** Simulate various order types, commission schemes, and slippage.
*   **Plotting:** Visualize your results with `matplotlib`.

## Installation

You can install `backtrader` using `pip` or directly from the source.

### Using `pip`

The easiest way to install `backtrader` is with `pip`:

```bash
pip install backtrader
```

If you want to use the plotting features, you'll need to install `matplotlib` as well. You can do this with:

```bash
pip install backtrader[plotting]
```

### From Source

You can also install `backtrader` from the source by cloning the repository and placing the `backtrader` directory in your project.

## Your First `backtrader` Script

Let's create a simple "Hello World" script that implements a moving average crossover strategy. This example is based on the `sigsmacross2.py` sample.

```python
from datetime import datetime
import backtrader as bt

# Create a Strategy
class SmaCross(bt.SignalStrategy):
    def __init__(self):
        sma1 = bt.ind.SMA(period=10)
        sma2 = bt.ind.SMA(period=30)
        crossover = bt.ind.CrossOver(sma1, sma2)
        self.signal_add(bt.SIGNAL_LONG, crossover)

# Create a Cerebro entity
cerebro = bt.Cerebro()

# Add a strategy
cerebro.addstrategy(SmaCross)

# Create a Data Feed
data = bt.feeds.YahooFinanceData(
    dataname='YHOO',
    fromdate=datetime(2011, 1, 1),
    todate=datetime(2012, 12, 31)
)

# Add the Data Feed to Cerebro
cerebro.adddata(data)

# Set our starting cash
cerebro.broker.setcash(100000.0)

# Print out the starting conditions
print('Starting Portfolio Value: %.2f' % cerebro.broker.getvalue())

# Run over everything
cerebro.run()

# Print out the final result
print('Final Portfolio Value: %.2f' % cerebro.broker.getvalue())

# Plot the result
cerebro.plot()
```

### Understanding the Code

*   **`SmaCross(bt.SignalStrategy)`:** We define a strategy that inherits from `bt.SignalStrategy`. This is a convenient way to create strategies based on signals.
*   **`__init__(self)`:** In the constructor, we define our indicators. We create two Simple Moving Averages (`SMA`) with periods of 10 and 30. Then, we create a `CrossOver` signal that triggers when the short-term SMA crosses above the long-term SMA. `signal_add(bt.SIGNAL_LONG, crossover)` tells `backtrader` to go long when the signal is triggered.
*   **`cerebro = bt.Cerebro()`:** `Cerebro` is the brain of `backtrader`. It brings together the data, strategy, broker, and other components.
*   **`cerebro.addstrategy(SmaCross)`:** We add our strategy to `Cerebro`.
*   **`bt.feeds.YahooFinanceData(...)`:** We create a data feed using Yahoo Finance data for the ticker `YHOO`.
*   **`cerebro.adddata(data)`:** We add the data feed to `Cerebro`.
*   **`cerebro.broker.setcash(...)`:** We set our initial portfolio value.
*   **`cerebro.run()`:** This runs the backtest.
*   **`cerebro.plot()`:** This plots the results, showing the price, moving averages, and trades.

To run this script, save it as a Python file (e.g., `hello_world.py`) and run it from your terminal:

```bash
python hello_world.py
```

## Running the Samples

`backtrader` comes with a wide variety of samples to help you learn the platform. You can find them in the `samples` directory.

To run a sample, simply execute the Python script from your terminal. For example, to run the `sigsmacross.py` sample, which is a more advanced version of our "Hello World" script, you would run:

```bash
python samples/sigsmacross/sigsmacross.py
```

Many of the samples accept command-line arguments. You can usually find out what they are by running the script with the `-h` or `--help` flag:

```bash
python samples/sigsmacross/sigsmacross.py --help
```

## Documentation and Community

For more in-depth information, check out the official `backtrader` documentation and community resources:

*   **Documentation:** [https://www.backtrader.com/docu](https://www.backtrader.com/docu)
*   **Blog:** [https://www.backtrader.com/blog](https://www.backtrader.com/blog)
*   **Community:** [https://community.backtrader.com](https://community.backtrader.com)