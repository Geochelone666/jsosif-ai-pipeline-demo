# J Intelligence Report

- ticker: **J**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/J/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/J/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:02:17.208632+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 5, 'ai': 13, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/J** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 11 named publishers; 1 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 150.1500 |
| Return 1D (%) | 3.7951 |
| Return 1W (%) | -1.2041 |
| Return 1M (%) | -2.8910 |
| Return YTD (%) | 14.2867 |
| Return 1Y (%) | 14.2349 |
| Annualized volatility (%) | 32.9323 |
| Beta vs SPY | 0.7946 |
| Max drawdown (%) | -28.8516 |
| Sharpe (rf=0) | 0.5707 |
| Downside deviation (rf=0, %) | 23.3901 |
| Sortino (rf=0) | 0.8035 |
| Historical VaR 95% (1D, %) | 3.0531 |
| Historical ES 95% (1D, %) | 4.9389 |
| Correlation vs SPY | 0.3623 |
| Tracking error vs SPY (%) | 30.8492 |
| P/E (trailing) | 44.61 |
| P/B | 5.28 |
| EV/EBITDA | 13.69 |
| Revenue growth (%) | 49.40 |
| Forward P/E (estimate) | 16.09 |
| Gross margin (%) | 20.84 |
| Operating margin (%) | 7.96 |
| Return on equity (%) | 8.75 |
| Free cash flow yield (%) | 4.25 |
| MA50 | 147.0314 |
| Close vs MA50 (%) | 2.1210 |
| MA200 | 135.0304 |
| Close vs MA200 (%) | 11.1972 |
| RSI (14, Wilder) | 48.7908 |
| MACD (12,26) | -0.1126 |
| MACD signal (9) | 1.4615 |
| MACD histogram | -1.5741 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'J': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 150.1500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.7951 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.2041 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.8910 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.2867 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 14.2349 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 32.9323 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.3901 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8035 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0531 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9389 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3623 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.8492 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7946 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8516 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5707 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.0939 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 20.8420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 7.9570 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7460 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2526 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 44.6088 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.7908 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.5741 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.1210 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.1972 -> Clearly above the moving-average trend level.

## TAILWINDS

### Jacobs Wins Eight-Year Wastewater Upgrade Agreement in Denmark
- Summary: Jacobs Wins Eight-Year Wastewater Upgrade Agreement in Denmark
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQN0tTUWZ6WVUzdXdTRkl3T2lmeHUtOFF6dExCLVR4b3JPTUEwZzZYdzA1RnlpNzhnZjYzYk9kWWFkWkFjZ0xTbGZDN2xoeWFaNEM0VkZ5eXBKMkJjcHk2R3dkcWtqdk02bzhJQmZoRDVUTmFHUEtldmFESkExWVhIYS1KNDM4Y196T2F4YUxYcXdiSWhIRHpqZ1BDWElWVkFIRTFEX2E4MHJzenZrZWdERmtUWUcyQlQ2Qnc?oc=5>

### Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Summary: Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQejhzOXVPUUU3VUpKc01VbmQtd1dOM1hTaTFyUDVYSEhWaUI2VDEyVklMa25ySXFveXRRbzZSeXd1MDJBaURXXzVJX3d3NVp3RmpoYkUweF9pUFlhelc0Mk1USkw5c0k3bS1VeWZKUElVTGNhdWd2dlZYeEt2Nk05dFZkNHVtMWtqZnVHRTJIcldBc0hxMlpCeUhsY25wNEUxcmUtWHJaNTJrb1E?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Jacobs secures eight-year wastewater design deal in Denmark (J:NYSE)
- Summary: Jacobs secures eight-year wastewater design deal in Denmark (J:NYSE)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQZWtsQjdYTjdZcEh0MEFIbElLS1UybUF5dzJlQkJ1VTkxNGQ0X09vV3BBQlNsYnpZQ1BBVlBZWk5Zam5pQzlRRk5VbEp6akhYTUFaeVJwZWhNYzFmNHRSYXQ3R3UzNDR1b0thU3B0enNmZVUzWEFOdEREQVAwYzZqYnN3cDJ2X1BBV3NuWVBnN1AzRXh1NkpyckEybGpMZw?oc=5>

### Jacobs Solutions Analysts Boost Their Forecasts Following Upbeat Q4 Earnings
- Summary: Jacobs Solutions Analysts Boost Their Forecasts Following Upbeat Q4 Earnings
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5gFBVV95cUxONFpwMlUwUV91cjl3Z1QteVZCMTZRbEpQY2RXank0N1FENFJ1RUI3cWhhN3pLdEs5cVVWZ05tTWJsQlBSa2Myc2NNRThRS1VxN1NzZ1c2dG8wNHltUnl1Q3I3T2JjazNxMkZUYnl4bUFGaVJkZ2lXU2M3ZkVQVW44OTk1NDlEZDJvbG92STIxTl9wMXUyRlFkZmpCVGJkZEFFMzE5WFZvZi1MOUNpY2tCdy1rWTh6WmhSeGpSdWsxSlNZMVNrWldZNmYyWlZrT1lSZGtQRlRGTHZyc2VGakY0Z1pXQmZEUQ?oc=5>

### Jacobs Solutions Inc. Stock 12‑Month Price Target Raised to $173.21, Implies 10% Upside
- Summary: Jacobs Solutions Inc. Stock 12‑Month Price Target Raised to $173.21, Implies 10% Upside
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOY0ZycXJfLUxaanhoOEI2cTBqemlORGlvYi1ucEZGTlZhVUY3XzctNDVFaEdIRnRMUnM4Wmp6ZEVBZHJyYXpadlJtSWp2QVkxcXl6NmpxZDJJUnBWdzJxLXQ1bmkxT2JnWEl3ZzkxYmV4SFdfUWlzVWJOOWw1NDA1emhyeHBLQk9CSXIwdjUxU3ItMjRVUE5jeHdMNnU1QmFiTUhfbWNsNHkxMHVJemgwVTBCaXR1Y2xwOGZwdGNmQkRGVW9ZQjVDTTN3enFTNEQ1Ukxqa2dKeG5SZWh1Z0E?oc=5>

### Jacobs Solutions Gears Up For Q4 Print; Here Are The Recent Forecast Changes From Wall Street's Most Accurate Analysts
- Summary: Updated analyst forecasts for Jacobs Solutions Q4 earnings.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5uaDZaVWVBZmZ5dDZxbDRDd2RLZUI5Q1hFTmJ4dGs2SGkyUnN1WkpVMXNEdXFqdF8yZFRpdWRfMEU0RTRFWW4xdFVEVnNNODY2UlIyMENxZEI?oc=5>

### Jacobs Solutions (NYSE:J) Stock Forecast & Analyst Predictions
- Summary: Analyst predictions for Jacobs Solutions stock performance.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5>

### Analysts Conflicted on These Industrial Goods Names: Dycom (DY), Amentum Holdings, Inc. (AMTM) and Jacobs Solutions (J)
- Summary: Analyst opinions on Jacobs Solutions are mixed, reflecting uncertainty in the industrial goods sector.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingJBVV95cUxPWUh4VzBuQXpBdDlvYkp6b1dBVU4tUDluTmRGQ19SZkZoeWJtVnRwVktYRVdKZXhLVTh0ZUNuckIyNURiMHJCdmlwb2dIWHk1bkdoZTVnYno1RGJlejRNV3VucnpaTUZFWkRkMnFxRmRBTjZLNUtPaFl4SjN2VVY5SjVqajFzcTVpc180aHFOVFZTLW5LTldYZWZ2bktZdmQ3bGl0ZTBkdUdaS2FBS2p0LXpXNDV0VEROOEpnRE9mSERTeWVKd3RXcDh2Ymd4ZDl1TUw5RktSVjVfdlMwaExCa2xsMDJpbVdNUFJxVF9Mb3dXSHkxTjd5ZjRfWHh6aU5xaHNFbFpuUGVUaW1Oa3VBY0pSd2NxdXFDTGZLM2F3?oc=5>

### Truist Financial Forecasts Strong Price Appreciation for Jacobs Solutions (NYSE:J) Stock
- Summary: Truist Financial forecasts strong price appreciation for Jacobs Solutions stock.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNT3hMZFBBSGUwOE1PN09kbTdvTW1YUFJ0VUtCRlE4MVVxQ242QTBxaFFVUk1waFhQR2RFcXZZOGtxQk11eGIzREVfc2VLRTNsNlQwellhcENBdUJJcjBuZ1dGdUVmR3BhVE9XOFF3M1huanVoclBHUGRXQVRnNFRJT0hGTkRCb19YTEVLOURnWGR5eElHNV9QM29vMGtaWHRQMkVRQ0twVmxBQ1B6WW43VDdPU3owa0U2SU1WSEdXRTJkajU0a2xXNUFtNE45bjJ6OU1wamhKeVFIVnBhZFZWZlBB?oc=5>

### Argus Forecasts Strong Price Appreciation for Jacobs Solutions (NYSE:J) Stock
- Summary: Argus predicts significant price appreciation for Jacobs Solutions stock.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxQcXZmTXktUkt0VlpyU3VtZGdDOHpFWmZSbXFYSWo0dERkRVVIZ2hXY0YxbHhHRWR2Tk9hVWpkVGhzT0E0YzI1VTBFdE54SFlEUmdvRHJrWElmT3Y0ZjBNNGpnam5ScENfa0t0LVQyVlhkeXIxRDFWYnBJb0hwR2p6VWhYd2ZvclhsNUhKU012VTZyR050dEY2TUlUMC1iODFidjFZUWZ2dlByVW1vOUVVMUVaSGhrT0ZNbFlEcHdPM2laR3UzN1NyUVZOZW1BLUxLOEU4?oc=5>

### Do Wall Street Analysts Like Jacobs Solutions Stock?
- Summary: Wall Street analysts are evaluating Jacobs Solutions, potentially influencing investor perception.
- Date: 2026-11-25 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPZHJMeml2a2xCWFRaVFBBU1MyYnh3ZkdxWmZGRFVDUFROZVpLWHE3a240RnhLendoZnl1RGZBdW52LU1JZ0FldjJ0QWpqNGMtSzZrZ0w0RkRsWFhBTHlieE9FNnFSME9mSUVpd3pFenFmUDZ2aWdRLXM2YnBYenJ2VHlxQ2xjQnZxTmxKSF90ZmpBS3VxTTRIRXRxRQ?oc=5>

### Wrapped Jacobs Solutions Tokenized Stock (xStock): Funding, Investors, Team and Key Events
- Summary: Jacobs Solutions launched tokenized stock, offering new investment avenues and highlighting key team members.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOZ2Rfcmx3cS1DVFdWU2ZqeEtIS0Ewa1J3ZTBHQzdaVk1lb3FfMkFId0pHMWFoQzJPSzNuWXRhRDFoMDJzSmJxRUtaT1dqMndpZG42OThpRWNFbjdJZG41cEY0VnpQS2t6eUZvanVCcmM2QWNka25XNUk4bjI5b0JtUQ?oc=5>

### J: Jacobs Solutions Inc. filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Jacobs Solutions filed an 8-K detailing leadership changes and financial statements.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPbzRwdFg2SzdaNWx2OU1VZTdLR2NkYVFzRDRqT2RuT1FtY0R5dlhhanh6X0g5NzRUaDBTenpTd3FCeUd3UkdDdFB1YkZ0VDBKdnRhb1N5MDZqZWNIeS1pR1FpSlBlVE1BUmRFNjluV21IVE9GempscHVfN3NsWldPcWV0dUtnSnpySDB1OENCc2RGMFJremdDWDJFZ0k4aldMV21FTUdhUlVNVDNmTk1V?oc=5>

### Jacobs Solutions Inc. (J) Stock Forecasts
- Summary: Analysts provided stock price forecasts for Jacobs Solutions.
- Date: 2026-11-25 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOS05CUDVldHR1N2c0VnRsb3dOUUh2UnloYXNrVzlpZzh4MFFMbDBpNFVMMVMwVFpadG5zNTNydXFxcFlVeHFDY1R2Z2Y5aXZVcUdTQzZxVXJ4SUlQU2dwb05DSG0tVGloUEg0TUw3ZVFGREZvVVpLT0NnWnYybm1TR3RkajJvdXBt?oc=5>

### Analysts’ Top Industrial Goods Picks: Symbotic (SYM), Jacobs Solutions (J)
- Summary: Jacobs Solutions ranked among top industrial goods picks by analysts.
- Date: 2026-11-25 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxPeXh0V3hKVzlOU2RSYzk3eE1LdGMtbjRaNGh5Vm91S19FaVZnNGVmNG53dXJaR2I5RFVQcG1PaC1Dc2Nhdnl5U19Ta2VhTEVFQVhQaDY1NzJrU3gxZURXOTFKX3Y1NmV2YUNqaWVzcVR2alYtT1BuTjBwVWpMMVZBYnNTZlhRNldtZjI3a2FuXzYxRjdmanZfNmdEblBKU1lUTXFqYXBhVExoYmNHM29tdjRKVmVRQS1QcW1GUm1QSXk0M3RBTnlXaHk3NjVBLTh5WG5WalFyX2tMQ2MzUk5KLUFSdw?oc=5>

### Jacobs Solutions Q3 CY2026 deep dive: Backlog growth and segment mix support margin expansion
- Summary: Backlog growth and favorable segment mix support margin expansion in Q3 CY2026.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6AFBVV95cUxPQklsT1RXVGowLUZHdWdhQXBaOG5YQ1lFUXBpMHc3aHpOTUl2ak5Vc2lsSHZfTHdQTm9sWXdKdGhLaEY2a3pMQXBtbTZ1cVdzT1dHRzQ0OGtDa1VGSklrZzQwcjFrRlhtc2VKVkxId2czMG1lTHJlTWY4RHAxZnctek5FcWMwMzQ5SmhjQndGUGFDbHk4ZUloY2pFYmxiM0FWVHRkVGtNWVE0TEVBazN3NU9zQjBtaUN3c2Y2T283azZ3UDBFN21fUEZUQTZEUjVybmtLeG1nb1JFNEU1c05DSWx2NlZfOXAy?oc=5>

## RISKS

### Jacobs Solutions: A Burgeoning Backlog Could Lead To Slowing Growth (Rating Downgrade)
- Summary: Credit rating downgrade signals potential slowdown in growth due to backlog concerns.
- Date: 2026-11-25 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQc2dYNkFmUkl0TTYzLVlXLVBpNlB3b3A0eEI1bHhzQ1ZvdWZSc0VnNkkxM0xQbWl4eWdPbmVkaWVMYkZuLXFzN3drcEFnZkc5WjVuNDlCeG13M2ZnM21GVlppUHZpTWJJcHBxbGt3ZjBqM0ZrLVlCOXVHVjN1WWtDRUhQUW01Q3YtZU9ZM3BTcEE3dGoyVlM3RHVYRGkzZUJmeE0tTU5hdjFmZTZrV1ZKVw?oc=5>

### Jacobs Solutions (NYSE:J) Stock Price Crosses Below 50 Day Moving Average - Here's Why
- Summary: Stock falls below 50‑day moving average, indicating potential downside pressure.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOQ29UR1FUYUZSX19CZlNRcDhRS3VXWEdVMjZlU3RoMDIzZHRmbHRJeXBvUW8xaExlQ3NibDFvaEpvQTc3bEZSMm84bXRlaXkzcG5Sdzh4bFpRTlBveWxrTVJldVhuQXVyX0g1RzZJSVJWX1JLWThBYWRKWkhkaW1NRzh5SXEzNTdXOFZRbzFJRVRxR0wzU1FqdXV4ZmFBN19hNkJfTDZCNmpTMHRxYlpIU1BLQ3ppYTZWaks5bHdUVXQ3TG9oY0pJeEV0eHhqcjZBU2hMbHZUcFo?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **J** | **44.61** | **5.28** | **13.69** | **49.40** | **17,616,734,208.00 USD** | **14.23** |
| ACM | 29.66 | 4.72 | 13.84 | -7.10 | 10,849,671,168.00 USD | -14.79 |
| FLR | N/A | 2.56 | 11.37 | 10.50 | 6,515,451,904.00 USD | 17.90 |
| KBR | 10.35 | 2.56 | 9.60 | 5.00 | 4,515,962,880.00 USD | -16.27 |

Peers fetched as_of: 2026-12-01; J reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-23
- Revenue (latest available single quarter): 4,142,644,000.00 USD; period 2018-06-30/2018-09-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 136,553,000.00 USD; period 2026-03-28/2026-06-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/52988/000162828026075495/jec-20261002.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiugFBVV95cUxQN0tTUWZ6WVUzdXdTRkl3T2lmeHUtOFF6dExCLVR4b3JPTUEwZzZYdzA1RnlpNzhnZjYzYk9kWWFkWkFjZ0xTbGZDN2xoeWFaNEM0VkZ5eXBKMkJjcHk2R3dkcWtqdk02bzhJQmZoRDVUTmFHUEtldmFESkExWVhIYS1KNDM4Y196T2F4YUxYcXdiSWhIRHpqZ1BDWElWVkFIRTFEX2E4MHJzenZrZWdERmtUWUcyQlQ2Qnc?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQejhzOXVPUUU3VUpKc01VbmQtd1dOM1hTaTFyUDVYSEhWaUI2VDEyVklMa25ySXFveXRRbzZSeXd1MDJBaURXXzVJX3d3NVp3RmpoYkUweF9pUFlhelc0Mk1USkw5c0k3bS1VeWZKUElVTGNhdWd2dlZYeEt2Nk05dFZkNHVtMWtqZnVHRTJIcldBc0hxMlpCeUhsY25wNEUxcmUtWHJaNTJrb1E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQZWtsQjdYTjdZcEh0MEFIbElLS1UybUF5dzJlQkJ1VTkxNGQ0X09vV3BBQlNsYnpZQ1BBVlBZWk5Zam5pQzlRRk5VbEp6akhYTUFaeVJwZWhNYzFmNHRSYXQ3R3UzNDR1b0thU3B0enNmZVUzWEFOdEREQVAwYzZqYnN3cDJ2X1BBV3NuWVBnN1AzRXh1NkpyckEybGpMZw?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxONFpwMlUwUV91cjl3Z1QteVZCMTZRbEpQY2RXank0N1FENFJ1RUI3cWhhN3pLdEs5cVVWZ05tTWJsQlBSa2Myc2NNRThRS1VxN1NzZ1c2dG8wNHltUnl1Q3I3T2JjazNxMkZUYnl4bUFGaVJkZ2lXU2M3ZkVQVW44OTk1NDlEZDJvbG92STIxTl9wMXUyRlFkZmpCVGJkZEFFMzE5WFZvZi1MOUNpY2tCdy1rWTh6WmhSeGpSdWsxSlNZMVNrWldZNmYyWlZrT1lSZGtQRlRGTHZyc2VGakY0Z1pXQmZEUQ?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOY0ZycXJfLUxaanhoOEI2cTBqemlORGlvYi1ucEZGTlZhVUY3XzctNDVFaEdIRnRMUnM4Wmp6ZEVBZHJyYXpadlJtSWp2QVkxcXl6NmpxZDJJUnBWdzJxLXQ1bmkxT2JnWEl3ZzkxYmV4SFdfUWlzVWJOOWw1NDA1emhyeHBLQk9CSXIwdjUxU3ItMjRVUE5jeHdMNnU1QmFiTUhfbWNsNHkxMHVJemgwVTBCaXR1Y2xwOGZwdGNmQkRGVW9ZQjVDTTN3enFTNEQ1Ukxqa2dKeG5SZWh1Z0E?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5uaDZaVWVBZmZ5dDZxbDRDd2RLZUI5Q1hFTmJ4dGs2SGkyUnN1WkpVMXNEdXFqdF8yZFRpdWRfMEU0RTRFWW4xdFVEVnNNODY2UlIyMENxZEI?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5
- https://news.google.com/rss/articles/CBMingJBVV95cUxPWUh4VzBuQXpBdDlvYkp6b1dBVU4tUDluTmRGQ19SZkZoeWJtVnRwVktYRVdKZXhLVTh0ZUNuckIyNURiMHJCdmlwb2dIWHk1bkdoZTVnYno1RGJlejRNV3VucnpaTUZFWkRkMnFxRmRBTjZLNUtPaFl4SjN2VVY5SjVqajFzcTVpc180aHFOVFZTLW5LTldYZWZ2bktZdmQ3bGl0ZTBkdUdaS2FBS2p0LXpXNDV0VEROOEpnRE9mSERTeWVKd3RXcDh2Ymd4ZDl1TUw5RktSVjVfdlMwaExCa2xsMDJpbVdNUFJxVF9Mb3dXSHkxTjd5ZjRfWHh6aU5xaHNFbFpuUGVUaW1Oa3VBY0pSd2NxdXFDTGZLM2F3?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNT3hMZFBBSGUwOE1PN09kbTdvTW1YUFJ0VUtCRlE4MVVxQ242QTBxaFFVUk1waFhQR2RFcXZZOGtxQk11eGIzREVfc2VLRTNsNlQwellhcENBdUJJcjBuZ1dGdUVmR3BhVE9XOFF3M1huanVoclBHUGRXQVRnNFRJT0hGTkRCb19YTEVLOURnWGR5eElHNV9QM29vMGtaWHRQMkVRQ0twVmxBQ1B6WW43VDdPU3owa0U2SU1WSEdXRTJkajU0a2xXNUFtNE45bjJ6OU1wamhKeVFIVnBhZFZWZlBB?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxQcXZmTXktUkt0VlpyU3VtZGdDOHpFWmZSbXFYSWo0dERkRVVIZ2hXY0YxbHhHRWR2Tk9hVWpkVGhzT0E0YzI1VTBFdE54SFlEUmdvRHJrWElmT3Y0ZjBNNGpnam5ScENfa0t0LVQyVlhkeXIxRDFWYnBJb0hwR2p6VWhYd2ZvclhsNUhKU012VTZyR050dEY2TUlUMC1iODFidjFZUWZ2dlByVW1vOUVVMUVaSGhrT0ZNbFlEcHdPM2laR3UzN1NyUVZOZW1BLUxLOEU4?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPZHJMeml2a2xCWFRaVFBBU1MyYnh3ZkdxWmZGRFVDUFROZVpLWHE3a240RnhLendoZnl1RGZBdW52LU1JZ0FldjJ0QWpqNGMtSzZrZ0w0RkRsWFhBTHlieE9FNnFSME9mSUVpd3pFenFmUDZ2aWdRLXM2YnBYenJ2VHlxQ2xjQnZxTmxKSF90ZmpBS3VxTTRIRXRxRQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOZ2Rfcmx3cS1DVFdWU2ZqeEtIS0Ewa1J3ZTBHQzdaVk1lb3FfMkFId0pHMWFoQzJPSzNuWXRhRDFoMDJzSmJxRUtaT1dqMndpZG42OThpRWNFbjdJZG41cEY0VnpQS2t6eUZvanVCcmM2QWNka25XNUk4bjI5b0JtUQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPbzRwdFg2SzdaNWx2OU1VZTdLR2NkYVFzRDRqT2RuT1FtY0R5dlhhanh6X0g5NzRUaDBTenpTd3FCeUd3UkdDdFB1YkZ0VDBKdnRhb1N5MDZqZWNIeS1pR1FpSlBlVE1BUmRFNjluV21IVE9GempscHVfN3NsWldPcWV0dUtnSnpySDB1OENCc2RGMFJremdDWDJFZ0k4aldMV21FTUdhUlVNVDNmTk1V?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOS05CUDVldHR1N2c0VnRsb3dOUUh2UnloYXNrVzlpZzh4MFFMbDBpNFVMMVMwVFpadG5zNTNydXFxcFlVeHFDY1R2Z2Y5aXZVcUdTQzZxVXJ4SUlQU2dwb05DSG0tVGloUEg0TUw3ZVFGREZvVVpLT0NnWnYybm1TR3RkajJvdXBt?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNQndhZHhZZXdyazdiVGgzWkl4SHEtdzBjZTM5c01rRmRxRDdtWVRJZ2RoSnE1ZXBkZml1bEVpODVjaFYxVmFWZm9mQy0zUUQ5b2FteGh4M2RGNzhkVDV3YlJVdm9iNlEwcndiVEtDS0pOSkp4QmowcElfNlgyUzlEa0k4ZncyWlZIYVZuZHJB?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPeXh0V3hKVzlOU2RSYzk3eE1LdGMtbjRaNGh5Vm91S19FaVZnNGVmNG53dXJaR2I5RFVQcG1PaC1Dc2Nhdnl5U19Ta2VhTEVFQVhQaDY1NzJrU3gxZURXOTFKX3Y1NmV2YUNqaWVzcVR2alYtT1BuTjBwVWpMMVZBYnNTZlhRNldtZjI3a2FuXzYxRjdmanZfNmdEblBKU1lUTXFqYXBhVExoYmNHM29tdjRKVmVRQS1QcW1GUm1QSXk0M3RBTnlXaHk3NjVBLTh5WG5WalFyX2tMQ2MzUk5KLUFSdw?oc=5
- https://news.google.com/rss/articles/CBMi6AFBVV95cUxPQklsT1RXVGowLUZHdWdhQXBaOG5YQ1lFUXBpMHc3aHpOTUl2ak5Vc2lsSHZfTHdQTm9sWXdKdGhLaEY2a3pMQXBtbTZ1cVdzT1dHRzQ0OGtDa1VGSklrZzQwcjFrRlhtc2VKVkxId2czMG1lTHJlTWY4RHAxZnctek5FcWMwMzQ5SmhjQndGUGFDbHk4ZUloY2pFYmxiM0FWVHRkVGtNWVE0TEVBazN3NU9zQjBtaUN3c2Y2T283azZ3UDBFN21fUEZUQTZEUjVybmtLeG1nb1JFNEU1c05DSWx2NlZfOXAy?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQc2dYNkFmUkl0TTYzLVlXLVBpNlB3b3A0eEI1bHhzQ1ZvdWZSc0VnNkkxM0xQbWl4eWdPbmVkaWVMYkZuLXFzN3drcEFnZkc5WjVuNDlCeG13M2ZnM21GVlppUHZpTWJJcHBxbGt3ZjBqM0ZrLVlCOXVHVjN1WWtDRUhQUW01Q3YtZU9ZM3BTcEE3dGoyVlM3RHVYRGkzZUJmeE0tTU5hdjFmZTZrV1ZKVw?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOQ29UR1FUYUZSX19CZlNRcDhRS3VXWEdVMjZlU3RoMDIzZHRmbHRJeXBvUW8xaExlQ3NibDFvaEpvQTc3bEZSMm84bXRlaXkzcG5Sdzh4bFpRTlBveWxrTVJldVhuQXVyX0g1RzZJSVJWX1JLWThBYWRKWkhkaW1NRzh5SXEzNTdXOFZRbzFJRVRxR0wzU1FqdXV4ZmFBN19hNkJfTDZCNmpTMHRxYlpIU1BLQ3ppYTZWaks5bHdUVXQ3TG9oY0pJeEV0eHhqcjZBU2hMbHZUcFo?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
