backtrader
==========

.. image:: https://img.shields.io/pypi/v/backtrader.svg
   :alt: PyPi Version
   :scale: 100%
   :target: https://pypi.python.org/pypi/backtrader/

..  .. image:: https://img.shields.io/pypi/dm/backtrader.svg
       :alt: PyPi Monthly Donwloads
       :scale: 100%
       :target: https://pypi.python.org/pypi/backtrader/

.. image:: https://img.shields.io/pypi/l/backtrader.svg
   :alt: License
   :scale: 100%
   :target: https://github.com/backtrader/backtrader/blob/master/LICENSE
.. image:: https://travis-ci.org/backtrader/backtrader.png?branch=master
   :alt: Travis-ci Build Status
   :scale: 100%
   :target: https://travis-ci.org/backtrader/backtrader
.. image:: https://img.shields.io/pypi/pyversions/backtrader.svg
   :alt: Python versions
   :scale: 100%
   :target: https://pypi.python.org/pypi/backtrader/

**backtrader** is a feature-rich, Python-based framework for backtesting and live trading. It allows strategy development to focus on the trading logic rather than infrastructure details.

Overview
========

Backtrader allows you to focus on writing reusable trading strategies, indicators, and analyzers. It provides a clean and robust framework for:

*   **Backtesting**: Run your strategies against historical data.
*   **Live Trading**: Trade directly with brokers like Interactive Brokers, Oanda, and others.
*   **Optimization**: Optimize strategy parameters using multicore processing.
*   **Plotting**: Visualize your strategy's performance with built-in plotting capabilities (requires `matplotlib`).

Installation
============

You can install `backtrader` using `pip`.

To install the core package:

.. code-block:: bash

    pip install backtrader

To install with plotting support (requires `matplotlib`):

.. code-block:: bash

    pip install backtrader[plotting]

Features
========

*   **Easy-to-Use API**: Define strategies as Python classes with `next()` method.
*   **Live Data & Trading**:
    *   Interactive Brokers (requires `IbPy` and `pytz`)
    *   Oanda (requires `oandapy`)
    *   Visual Chart
*   **Data Feeds**: Support for CSV, Pandas DataFrames, Blaze, and online sources (Yahoo Finance, etc.).
*   **Indicators**: Over 120 built-in indicators (SMA, EMA, RSI, MACD, etc.) and easy custom indicator creation.
*   **Analyzers**: Built-in analyzers for Sharpe Ratio, Drawdown, TimeReturn, SQN, and more.
*   **Sizers**: Automated position sizing strategies (FixedSize, PercentSizer, etc.).
*   **Commission Schemes**: Flexible commission schemes for different asset classes.
*   **Optimization**: Multi-core optimization of strategy parameters.
*   **Plotting**: Easy-to-use plotting using `matplotlib`.

Quick Start
===========

Here is a simple example of a Moving Average Crossover strategy:

.. code-block:: python

    from datetime import datetime
    import backtrader as bt

    # Create a Strategy
    class SmaCross(bt.SignalStrategy):
        def __init__(self):
            sma1, sma2 = bt.ind.SMA(period=10), bt.ind.SMA(period=30)
            crossover = bt.ind.CrossOver(sma1, sma2)
            self.signal_add(bt.SIGNAL_LONG, crossover)

    # Initialize Cerebro engine
    cerebro = bt.Cerebro()

    # Add Strategy
    cerebro.addstrategy(SmaCross)

    # Load Data
    data0 = bt.feeds.YahooFinanceData(dataname='MSFT', fromdate=datetime(2011, 1, 1),
                                      todate=datetime(2012, 12, 31))
    cerebro.adddata(data0)

    # Run
    cerebro.run()

    # Plot
    cerebro.plot()


Usage Guide
===========

Strategies
----------
Strategies are classes that inherit from `bt.Strategy`. You override the `__init__` method to define indicators and the `next` method to implement your trading logic per bar.

.. code-block:: python

    class MyStrategy(bt.Strategy):
        def __init__(self):
            self.sma = bt.indicators.SimpleMovingAverage(self.data.close, period=20)

        def next(self):
            if self.data.close[0] > self.sma[0]:
                self.buy()
            elif self.data.close[0] < self.sma[0]:
                self.sell()

Cerebro
-------
`Cerebro` is the brain of the system. It manages datas, strategies, observers, and analyzers.

.. code-block:: python

    cerebro = bt.Cerebro()
    cerebro.addstrategy(MyStrategy)
    cerebro.adddata(data)
    cerebro.run()

Data Feeds
----------
Data feeds provide the data for backtesting. Backtrader supports many formats.

.. code-block:: python

    data = bt.feeds.YahooFinanceCSVData(dataname='ticker.csv')
    cerebro.adddata(data)

Documentation
=============

Full documentation is available at `backtrader.com/docu <https://www.backtrader.com/docu/>`_.

Contributing
============

Contributions are welcome! Please feel free to submit a Pull Request.

License
=======

This project is licensed under the MIT License - see the `LICENSE <LICENSE>`_ file for details.
