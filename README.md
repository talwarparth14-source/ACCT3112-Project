# Final_Project
Group project – Internal Control Weaknesses, Restatements, and Analyst Forecasts

# Internal Control Weaknesses, Restatements, and Analyst Forecasts

**ACCT 3112 Accounting Data Management and Analytics**  
**Final Project – Group 14**  
Siu Ka Chun · Tam Pak Cheung · Parth Talwar

## Overview
This project examines how material weaknesses in internal control and financial restatements affect the quality and usefulness of reported earnings. We study four related questions using data from U.S. public firms between 2005 and 2023.

## Research Questions
1. Are firms with material weaknesses in internal control or financial statement restatements associated with higher earnings management?
2. Are analysts less accurate when forecasting the earnings of these firms?
3. Do stock prices react differently to earnings surprises for firms with weak internal controls compared with firms with effective controls?
4. Can a firm’s historical financial and audit-related information be used to predict whether it will subsequently experience a restatement?

## Data Sources
All data are obtained from Wharton Research Data Services (WRDS):

- **Compustat**: Annual financial statement data used to construct earnings management measures, firm-level control variables, and financial predictors.
- **Audit Analytics**: SOX 404 internal control assessments and financial restatement filings used to identify material weaknesses and restatements.
- **I/B/E/S**: Analyst consensus forecasts and actual reported earnings used to measure forecast accuracy and earnings surprises.
- **CRSP**: Daily stock returns used to calculate cumulative abnormal returns around earnings announcements.

The sample covers the period 2005–2023, beginning with the first full year of widespread Section 404 internal control reporting.

## Methods
- **Earnings management**: Absolute discretionary accruals estimated using the Modified Jones model.
- **Analyst forecast accuracy**: Absolute forecast error scaled by the firm’s share price, along with forecast dispersion.
- **Market reaction**: Cumulative abnormal returns (CAR) measured over the [−3, +5] trading-day window surrounding earnings announcements, using market-adjusted returns.
- **Restatement prediction**: Logistic regression models that use historical financial and audit variables to predict serious restatements in the following two years, evaluated with out-of-sample AUC.
- Standard controls include firm size, leverage, market-to-book ratio, analyst coverage, and year and industry fixed effects.

## Main Findings
1. Firms with material weaknesses report significantly higher absolute discretionary accruals, indicating greater earnings management.
2. Analysts produce larger absolute forecast errors and more optimistic forecasts for firms with material weaknesses.
3. The stock market reacts more strongly (not less) to earnings surprises of material weakness firms. These firms earn more negative returns when they miss the consensus and more positive returns when they beat it.
4. Current material weaknesses, prior restatements, receivables growth, and leverage are useful predictors of future serious restatements. The out-of-sample AUC is 0.744.