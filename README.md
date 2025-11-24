# SPY Momentum vs. Mean Reversion Backtest (2010–2025)

## Overview
This project compares a momentum-based trading strategy and a mean-reversion strategy on the SPDR S&P 500 ETF (SPY) from 2010–2025. Results are evaluated against a buy-and-hold benchmark.

## Strategies
### Momentum Strategy
- Long SPY when price > 50-day moving average
- Otherwise in cash
- Trend-following behavior
- Lower volatility than buy-and-hold

### Mean Reversion Strategy
- Long SPY when price is 2% below the 10-day moving average
- Otherwise in cash
- Lowest volatility but lowest return

## Performance Summary
| Strategy | Annualized Return | Annualized Vol | Sharpe Ratio |
|---------|--------------------|----------------|--------------|
| Buy & Hold | ~15.3% | ~17.0% | ~0.9 |
| Momentum (MA50) | ~6.8% | ~10.5% | ~0.65 |
| Mean Reversion | ~1.7% | ~9.7% | ~0.17 |

## Technologies Used
- Python  
- pandas  
- NumPy  
- matplotlib  
- yfinance

## Key Skills Demonstrated
- Historical financial data analysis  
- Vectorized trading signal construction  
- Backtesting and performance evaluation  
- Sharpe ratio & volatility computation  
- Real quant workflow in Python
