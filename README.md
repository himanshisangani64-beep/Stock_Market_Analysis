# Stock Market Analysis


##  Project Overview

This project performs **Stock Market Data Analysis using Python** to understand stock prices, trading activity, company performance, sector distribution, daily returns, volatility, and short-term price trends.

The project uses **Pandas, NumPy, Matplotlib, and Seaborn** for data cleaning, analysis, calculations, and visualization.

---

##  Objectives

- Analyze stock price movements.
- Analyze trading volume and market activity.
- Identify positive and negative daily returns.
- Analyze monthly and yearly stock-price trends.
- Compare companies based on Market Capitalization and EPS.
- Analyze company distribution across different sectors.
- Compare stock performance using Close, High, Low, and 52-Week High.
- Identify negative-return days.
- Analyze stock and sector volatility.
- Analyze short-term trends using the 20-Day Moving Average (MA20).

---

##  Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

##  Dataset

**Dataset Name:** `Stock_Market.csv`

The dataset contains stock-market information such as:

- Date
- Stock Symbol
- Company Name
- Sector
- Open
- High
- Low
- Close
- Volume
- Market Cap
- EPS
- Daily Return (%)
- Volatility
- 52 Week High
- Moving Average 20

---

##  Data Understanding

The dataset was explored using:

```python
df.shape
df.columns
df.dtypes
df.info()
df.describe()
df.duplicated().sum()
