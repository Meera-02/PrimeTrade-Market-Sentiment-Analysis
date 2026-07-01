# PrimeTrade.ai Data Science Assignment

## Crypto Market Sentiment Analysis

## Overview
This project analyzes the relationship between cryptocurrency market sentiment and trading performance. By combining trader transaction data with market sentiment indicators, the analysis identifies how different sentiment conditions influence profitability and trading activity.

## Assignment Objective

The objective of this project is to analyze the relationship between Bitcoin market sentiment and trader performance using historical trading data and the Fear & Greed Index. The analysis aims to identify trends, trading patterns, and profitability under different market conditions.

## Dataset Summary

Historical Trader Data
- 211,224 trading records

Bitcoin Fear & Greed Index
- 2,644 daily sentiment records

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Data Preprocessing
- Loaded trader and sentiment datasets.
- Cleaned missing and duplicate values.
- Merged datasets based on matching timestamps/dates.
- Converted data into analysis-ready format.

## Exploratory Data Analysis

### 1. Number of Trades by Market Sentiment
Analyzed how trading activity varies across sentiment categories.

**Observation:**
- Fear sentiment recorded the highest number of trades.
- Extreme Fear showed the lowest trading activity.

### 2. Average Profit by Market Sentiment
Calculated average Closed PnL for each sentiment category.

**Observation:**
- Extreme Greed generated the highest average profit.
- Neutral and Extreme Fear resulted in comparatively lower profits.

### 3. Top 10 Coins by Profit
Identified the most profitable cryptocurrencies based on total Closed PnL.

**Top Performing Coins:**
- @107
- HYPE
- SOL
- ETH
- BTC
- MELANIA
- ENA
- SUI
- ZRO
- DOGE

## Key Insights

- Fear periods recorded the highest trading activity.
- Extreme Greed showed the highest average trader profitability.
- BTC, ETH, SOL, and HYPE were among the most profitable cryptocurrencies.
- Market sentiment influenced both trading volume and profit generation.
- Sentiment indicators can be useful for understanding market behavior.

## Results
- Market sentiment significantly impacts trader profitability.
- Extreme Greed conditions produced the highest average returns.
- Fear periods experienced the largest trading volume.
- Certain cryptocurrencies consistently generated higher profits.

## Visualizations
The project includes:
- Bar chart of Number of Trades by Sentiment
- Bar chart of Average Profit by Market Sentiment
- Bar chart of Top 10 Coins by Profit

## Project Structure

```text
PrimeTrade-Market-Sentiment-Analysis/
│
├── Market-Sentiment-Analysis.ipynb
├── README.md
├── requirements.txt
├── historical_data.csv
├── fear_greed_index.csv
└── images/
    ├── avg_profit_sentiment.png
    ├── trades_by_sentiment.png
    └── top_coins_profit.png
```

## Installation

```bash
pip install -r requirements.txt
```

## Run the Project

```bash
jupyter notebook
```

Open `Market-Sentiment-Analysis.ipynb` and run all cells.

## Future Improvements
- Build predictive models for profit estimation.
- Implement sentiment-based trading strategies.
- Add interactive dashboards using Streamlit or Power BI.
- Perform real-time sentiment analysis using social media data.

## Author

**Meera**

B.Tech Artificial Intelligence and Data Science

Python | Data Analysis | Machine Learning | AI
