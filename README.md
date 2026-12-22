Value at Risk (VaR) and Portfolio Stress Analysis
📌 Project Overview

This project focuses on measuring financial risk and analyzing portfolio performance using historical stock market data.

It examines three major Indian banking stocks: HDFC Bank, ICICI Bank, and State Bank of India (SBI).

The project applies Value at Risk (VaR), correlation analysis, annualized volatility, portfolio diversification, and stress testing to understand potential losses under different market conditions.

📊 Data Source
Data Provider: Yahoo Finance
Python Library: yfinance
Data Type: Historical Stock Market Data
Period: January 2023 – December 2025
Stock Tickers
Bank	Yahoo Finance Ticker
HDFC Bank	HDFCBANK.NS
ICICI Bank	ICICIBANK.NS
State Bank of India	SBIN.NS
🛠️ Technologies & Libraries Used
Python
Jupyter Notebook
yfinance
Pandas
NumPy
Matplotlib
Seaborn
📊 Project Workflow
Importing Required Libraries
Downloading Historical Stock Data
Calculating Daily Returns
Calculating Cumulative Returns
Annualized Volatility Analysis
Correlation Matrix Analysis
Portfolio Construction
Individual Stock VaR Calculation
Portfolio VaR Calculation
Portfolio Stress Testing
Visualizing Stress Test Scenarios
📈 Annualized Volatility Analysis

Annualized volatility is calculated using daily returns and an assumption of 252 trading days per year.

HDFC Bank Annualized Volatility: 18.48%
🔍 Correlation Analysis

The correlation between daily returns of the banking stocks is calculated.

Bank Stocks	Correlation
HDFC Bank & ICICI Bank	0.4604
HDFC Bank & SBI	0.3544
ICICI Bank & SBI	0.4422
⚠️ Value at Risk (VaR) Analysis

Historical VaR is calculated over a 1-day horizon at 95% and 99% confidence levels.

Individual Stock VaR
Bank	95% VaR	99% VaR
HDFC Bank	1.62%	3.29%
ICICI Bank	1.54%	2.87%
SBI	2.00%	3.54%
Equally Weighted Portfolio VaR
Confidence Level	Portfolio VaR
95%	1.31%
99%	2.06%
📉 Portfolio Stress Testing

Two hypothetical market scenarios are evaluated.

Scenario	Portfolio Value	Portfolio Loss
Initial Portfolio	3,262.27	—
Equity Market Fall (15%)	2,772.93	15%
Banking Sector Fall (10%)	2,936.04	10%

The portfolio is equally weighted across the three banking stocks.

📊 Visualization Techniques
Cumulative Returns Line Chart
Correlation Heatmap
Portfolio Value under Stress Scenarios
Percentage Loss Comparison Chart
📁 Project Structure
text
Value-at-Risk-and-Portfolio-Stress-Analysis/
│
├── Lab_4_2_Value_Risk_Analysis.ipynb
└── README.md

🚀 How to Run the Project
Clone the repository:
bash
git clone YOUR_REPOSITORY_URL

Install the required libraries:
bash
pip install yfinance pandas numpy matplotlib seaborn jupyter

Open Jupyter Notebook:
bash
jupyter notebook

Open the notebook and run all cells.

Note: An active internet connection is required to download historical stock market data from Yahoo Finance. Results may change when the notebook is executed again.

🎯 Project Objective

To understand financial risk measurement, portfolio diversification, downside risk, and stress testing using real-world Indian banking stock market data.

👩‍💻 Author

Misha Hindocha
