---
name: "a-share-market-analyzer"
description: "Real-time A-share market analysis using AkShare. Provides stock quotes, K-line data, technical indicators (MACD/RSI/KDJ/MA), and market sentiment. Use when user asks for stock prices, trends, or technical analysis."
---

# A-Share Market Analyzer (AkShare Powered)

This skill provides comprehensive A-share market analysis capabilities using the `akshare` library. It focuses on technical analysis and market trends.

## Capabilities

1.  **Real-time Quotes**: Fetch current price, change, volume, and turnover rate.
2.  **Historical Data**: Retrieve daily/weekly/monthly K-line data.
3.  **Technical Indicators**:
    *   **MA (Moving Average)**: MA5, MA10, MA20, MA60 for trend identification.
    *   **MACD**: Trend momentum and reversal signals.
    *   **RSI**: Overbought/Oversold levels.
    *   **KDJ**: Short-term trend analysis.
4.  **Market Sentiment**: (Optional) Northbound funds flow, Dragon & Tiger list.

## Usage Instructions for Trae

When the user asks for market analysis, follow this process:

### 1. Environment Setup (First Run Only)
Check if `akshare` and `pandas` are installed. If not, ask the user to install them or run:
```bash
pip install akshare pandas
```

### 2. Data Retrieval (Python Script Generation)
You should generate and run a Python script to fetch data. Do NOT try to guess data.

**Standard Code Template:**
```python
import akshare as ak
import pandas as pd

# 1. Fetch Real-time Quote
stock_code = "600519"  # Example: Kweichow Moutai
stock_info = ak.stock_zh_a_spot_em()
target_stock = stock_info[stock_info['代码'] == stock_code]

# 2. Fetch Historical Data (Daily)
# Adjust start_date/end_date as needed
hist_data = ak.stock_zh_a_hist(symbol=stock_code, period="daily", start_date="20240101", adjust="qfq")

# 3. Calculate Indicators (Simple Implementation)
# MA
hist_data['MA5'] = hist_data['收盘'].rolling(window=5).mean()
hist_data['MA20'] = hist_data['收盘'].rolling(window=20).mean()

# MACD (Using standard 12, 26, 9)
exp12 = hist_data['收盘'].ewm(span=12, adjust=False).mean()
exp26 = hist_data['收盘'].ewm(span=26, adjust=False).mean()
hist_data['DIF'] = exp12 - exp26
hist_data['DEA'] = hist_data['DIF'].ewm(span=9, adjust=False).mean()
hist_data['MACD'] = 2 * (hist_data['DIF'] - hist_data['DEA'])

# Print latest results
print(target_stock)
print(hist_data.tail(5))
```

### 3. Analysis Framework
Based on the data, provide an analysis in the following format:

#### 📈 [Stock Name] ([Stock Code]) Market Analysis

**1. Price Action**
*   **Current Price**: [Price] ([Change%])
*   **Trend**: [Short-term Trend (MA5 vs MA20)] / [Long-term Trend (MA20 vs MA60)]

**2. Technical Indicators**
*   **MACD**: [Golden Cross/Dead Cross/Divergence status]
*   **RSI**: [Value] - [Overbought/Oversold/Neutral]
*   **Volume**: [Volume Analysis vs Average]

**3. Summary & Key Levels**
*   **Support Level**: [Estimated Price]
*   **Resistance Level**: [Estimated Price]
*   **Outlook**: [Bullish/Bearish/Neutral]

## Language
- **Output Language**: Chinese (Simplified).
