# Indian-Market-Risk-Analysis
Market risk analysis using VaR, Expected Shortfall, backtesting and stress testing for an Indian multi-asset portfolio

**About the project**

I built this project to understand how market risk can be measured for a portfolio that has exposure to different asset classes.

The portfolio is based on five market instruments: NIFTY 50, BANK NIFTY, USD/INR, gold and a gilt ETF. I used historical market data and calculated portfolio risk using different methods. I also checked how the VaR models performed on past observations and looked at how the portfolio could react to a few market stress scenarios.

What I have covered

- Downloading and preparing historical market data using Yahoo Finance.
- Calculating daily log returns for the assets.
- Creating a portfolio with fixed weights.
- Calculating Historical VaR and Parametric VaR at 95% and 99% confidence levels.
- Calculating Expected Shortfall using both methods.
- Backtesting VaR using a rolling window.
- Applying Kupiec, Christoffersen Independence and Conditional Coverage tests.
- Testing the portfolio under different stress scenarios.
- Calculating how much each asset contributes to the overall portfolio risk.
  
Portfolio details

The portfolio value used in the notebook is ₹100 crore.

| Asset | Ticker Symbol | Portfolio Weight |
|---|---|---:|
| NIFTY 50 | `^NSEI` | 30% |
| BANK NIFTY | `^NSEBANK` | 20% |
| USD/INR | `INR=X` | 15% |
| Gold futures | `GC=F` | 15% |
| Gilt ETF | `GILT5YBEES.NS` | 20% |
| **Total** | | **100%** |


For gold, I converted the USD price into INR using the USD/INR exchange rate before calculating the return.

The gilt ETF is used as a market proxy for the bond exposure.

Methods used:

**Value at Risk (VaR)**

I calculated one-day VaR using two methods:
- Historical VaR: based on the actual distribution of past portfolio returns.
- Parametric VaR: based on the assumption that portfolio returns follow a normal distribution.
  
Both methods are calculated at 95% and 99% confidence levels.

**Expected Shortfall (ES)**

VaR gives an estimate of the loss threshold. Expected Shortfall looks at the average loss beyond that threshold.

I calculated ES using both the historical returns and the normal distribution.

**VaR backtesting**

I used a 250-day rolling window to calculate VaR forecasts and then compared those forecasts with the actual portfolio returns.

The tests used are:
- Kupiec test: checks whether the number of VaR exceptions is in line with the expected number.
- Christoffersen Independence test: checks whether exceptions are occurring independently or clustering together.
- Conditional Coverage test: looks at both the number of exceptions and their independence.
  
A p-value below 0.05 means the null hypothesis is rejected at the 5% significance level. A higher p-value means there is not enough evidence to reject it. It does not mean that the model is automatically correct.

**Stress testing**

I applied six hypothetical scenarios to see how the portfolio may behave under different market conditions:
- COVID-style shock
- Equity market correction
- INR depreciation
- Gold sell-off
- Bond-market sell-off
- Severe combined shock
  
I also calculated the contribution of each asset to the portfolio loss in these scenarios.

Risk contribution

I used the portfolio covariance matrix to calculate marginal risk contribution, component risk contribution and percentage contribution to total portfolio volatility. 

This helps show that an asset's contribution to risk may be different from its portfolio weight.

Results from my notebook

The following are the results saved in the notebook. If the notebook is run again with updated market data, the numbers may change.

Portfolio value	₹100 crore

### Portfolio Volatility

| Metric | Result |
|---|---:|
| Daily portfolio volatility | 0.5190% |
| Annualised portfolio volatility | 8.2395% |

### VaR and Expected Shortfall Results

| Confidence Level | Historical VaR | Parametric VaR | Historical ES | Parametric ES |
|---|---:|---:|---:|---:|
| 95% | ₹76.93 lakh | ₹81.62 lakh | ₹1.19 crore | ₹1.03 crore |
| 99% | ₹1.48 crore | ₹1.17 crore | ₹1.97 crore | ₹1.35 crore |


**Backtesting results**

The backtesting results below are from the saved notebook output. There are 983 observations after the initial 250-day window.

| Confidence | Model | Exceptions | Exception Rate | Kupiec p-value | Independence p-value | Conditional Coverage p-value |
|---|---|---:|---:|---:|---:|---:|
| 95% | Historical | 54 | 5.49% | 0.4845 | 0.2510 | 0.4052 |
| 95% | Parametric | 42 | 4.27% | 0.2837 | 0.3883 | 0.3880 |
| 99% | Historical | 12 | 1.22% | 0.5014 | 0.1328 | 0.2577 |
| 99% | Parametric | 18 | 1.83% | 0.0189 | 0.0405 | 0.0078 |

At the 99% confidence level, the Parametric VaR model has p-values below 0.05 for all three tests. 
This means the null hypotheses are rejected for this sample.
The Historical VaR model does not show the same result in the saved backtest.


### Stress Testing Results

| Scenario | Portfolio Return | Portfolio Loss |
|---|---:|---:|
| Severe combined shock | -14.35% | ₹14.35 crore |
| COVID-style shock | -7.25% | ₹7.25 crore |
| Equity market correction | -5.20% | ₹5.20 crore |
| Bond-market sell-off | -2.70% | ₹2.70 crore |
| Gold sell-off | -2.35% | ₹2.35 crore |
| INR depreciation | +0.05% | -₹0.05 crore (gain) |



The severe combined shock resulted in the largest loss in the scenarios I tested. 
The USD/INR position provided an offset in this scenario, while the equity positions contributed most to the loss.
