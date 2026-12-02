This project investigates the impact of board tenure and director turnover on financial reporting quality and future stock returns, using a sample of U.S. S&P 1500 firms from 2010 to 2023.

**Data Source**: All raw data are retrieved from Wharton Research Data Services (WRDS), combining three standard academic databases:

- ISS Directors: for director-level tenure, independence classification and board turnover records
  
- Compustat Fundamentals Annual: for financial statement variables and discretionary accrual estimation
  
- CRSP Monthly Stock File: for monthly stock returns and market capitalization metrics

The analysis applies the modified Jones model to measure earnings quality, and uses fixed-effects panel regressions alongside robustness checks and cross-sectional heterogeneity tests. The core finding is that longer board tenure reliably improves financial reporting quality, but does not generate a robust abnormal stock return premium.

The full report is built in R Markdown and supports both HTML and PDF output.
