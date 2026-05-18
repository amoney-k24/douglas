# Douglas - Market Analysis Oracle

A comprehensive technical analysis tool for analyzing financial market data across multiple asset classes (stocks, cryptocurrencies, forex, commodities).

## Features

- **Multiple Technical Indicators**: RSI, MACD, Bollinger Bands, Moving Averages, Volume Analysis
- **Multi-Asset Support**: Stocks, Cryptocurrencies, Forex, Commodities
- **Signal Generation**: Buy/Sell signals based on technical analysis
- **Trend Analysis**: Identify trend changes and momentum
- **Volatility Measurement**: Track market volatility patterns
- **Data Visualization**: Generate charts and analysis reports
- **Real-time Analysis**: Process live market data

## Installation

```bash
git clone https://github.com/amoney-k24/douglas.git
cd douglas
pip install -r requirements.txt
```

## Quick Start

```python
from douglas.analyzer import MarketAnalyzer

# Initialize analyzer
analyzer = MarketAnalyzer()

# Load market data
data = analyzer.load_data('BTC-USD', start_date='2024-01-01')

# Run technical analysis
results = analyzer.analyze(data)

# Generate signals
signals = analyzer.generate_signals(results)

print(signals)
```

## Project Structure

```
douglas/
├── README.md
├── requirements.txt
├── config.yaml
├── douglas/
│   ├── __init__.py
│   ├── analyzer.py
│   ├── indicators.py
│   ├── data_loader.py
│   └── signals.py
├── examples/
│   ├── crypto_analysis.py
│   ├── stock_analysis.py
│   └── forex_analysis.py
└── tests/
    └── test_indicators.py
```

## Technical Indicators

### RSI (Relative Strength Index)
- Measures momentum on a 0-100 scale
- Overbought (>70), Oversold (<30)
- Period: 14 (default)

### MACD (Moving Average Convergence Divergence)
- Trend-following momentum indicator
- Identifies trend changes
- Generates crossover signals

### Bollinger Bands
- Volatility indicator
- Support/Resistance levels
- Mean reversion signals

### Moving Averages
- SMA (Simple Moving Average)
- EMA (Exponential Moving Average)
- Trend confirmation

### Volume Analysis
- Volume trends
- On-Balance Volume (OBV)
- Volume confirmation

## Supported Data Sources

- Yahoo Finance (stocks, ETFs)
- CoinGecko / Binance (cryptocurrencies)
- OANDA (forex)
- Alpha Vantage (multiple assets)

## Configuration

Edit `config.yaml` to customize:
- Data sources and API keys
- Indicator parameters
- Signal thresholds
- Analysis timeframes

## License

MIT License

## Disclaimer

This tool is for educational and informational purposes only. Past performance does not guarantee future results. Always conduct your own research and consult financial professionals before making investment decisions.
