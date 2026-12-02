# Beta
Beta versions and attempts - Updating on a rolling basis

**File 1** Title: Buy and Hold (NYSE)

Description: This is a long only strategy which rebalances the 
    portfolio weights every month at month start.

Style tags: Systematic

Asset class: Equities, Futures, ETFs, Currencies and Commodities

Broker: US Equities

**File 2** Title: Bollinger Band Strategy (NSE)

Description: This is a long short strategy based on bollinger bands
    and SMA dual signals

Style tags: Systematic Fundamental

Asset class: Equities, Futures, ETFs and Currencies

Broker: NSE

Strategy:  Bollinger Bands mean reversion

Middle band:	20-day simple moving average (SMA) of the close

Upper and lower bands:	SMA ± 2 × the 20-day standard deviation of the close

Buy (long):	Close at or below the lower band, so the position is long for the next day only

Sell (short): Close at or above the upper band, so the position is short for the next day only

Execution:	Close-to-close return on the following day, so there is no look-ahead bias


Performance statistics

Cumulative return: Daily strategy returns compounded

Mean return:  Average daily strategy return, including the flat days with zero return

Standard deviation:  Standard deviation of daily strategy returns

Sharpe ratio: Mean / std of daily returns; not annualised (no × √252) and no risk-free rate

Maximum drawdown: Measured against a 20-day rolling peak, so it understates the drawdown

Buy and sell signal counts: Counts days with a signal, not round-trip trades
