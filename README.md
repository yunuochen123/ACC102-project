S&P 500 Stock Performance Data Analysis

1. Problem & Target User

This project explores the performance difference of selected S&P 500 stocks and analyzes the relationship between core financial indicators and annual stock return. It is designed for individual retail investors without professional financial tools and database access, providing clear visualized reference for evaluating US large-cap stock performance and valuation.

2. Data

Data Source: Sorted S&P 500 stock tickers manually; all stock price and financial data are obtained officially from yfinance public API

Time Range: 2023-01-01 — 2024-01-01

Key Fields: Ticker, Industry Sector, Daily Closing Price, Annual Return Rate, Trailing P/E Ratio, Market Capitalization

Sample Overview: 60 selected enterprises, 56 valid samples after data cleaning

3. Methods

a. Acquire batch stock price and financial data via yfinance API

b. Data cleaning by removing missing values and filtering unreasonable P/E ratio outliers

c. Unify market capitalization unit and divide stocks into large / mid / small cap groups

d. Conduct grouping analysis by industry and market cap to compare average return

e. Calculate correlation between annual return, P/E ratio and market capitalization

f. Adopt Pandas, Matplotlib and Seaborn to finish all analysis and visualization


4. Key Findings

a. Communication Services and Technology sectors hold the highest average annual return among all industries.

b. Market capitalization shows moderate positive correlation with stock annual return.

c. P/E ratio has weak correlation with short-term stock performance.

d. Large-cap stocks deliver more stable returns and better performance than mid-cap and small-cap stocks.

e. Representative large-cap stocks show obvious periodic price volatility during the research period.

5. How to Run

a. Install required dependencies

b. Open sp500_analysis.ipynb in Jupyter Notebook

c. Run all cells in sequence to reproduce complete analysis and visual results

6. Product Link & Demo

GitHub Repository: https://github.com/yunuochen123/ACC102-project.git

Demo Video: A short video demonstrates full code running process, data output and result interpretation

7. Limitations & Future Improvements

Limitations: Only short-term one-year data is used; macroeconomic factors and dividend factors are not included; the sample does not cover all full S&P 500 constituents.

Future Improvements: Extend long-term time range, add more financial indicators and expand sample size for deeper analysis