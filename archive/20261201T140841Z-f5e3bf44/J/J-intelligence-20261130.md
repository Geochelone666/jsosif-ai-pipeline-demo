# J Intelligence Report

- ticker: **J**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/J/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/J/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:23:49.137133+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 6, 'ai': 15, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/J** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 10 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 144.6600 |
| Return 1D (%) | -1.3031 |
| Return 1W (%) | -8.1699 |
| Return 1M (%) | -6.4416 |
| Return YTD (%) | 10.1080 |
| Return 1Y (%) | 8.4498 |
| Annualized volatility (%) | 32.7846 |
| Beta vs SPY | 0.7835 |
| Max drawdown (%) | -28.8516 |
| Sharpe (rf=0) | 0.4589 |
| Downside deviation (rf=0, %) | 23.4368 |
| Sortino (rf=0) | 0.6419 |
| Historical VaR 95% (1D, %) | 3.0536 |
| Historical ES 95% (1D, %) | 4.9389 |
| Correlation vs SPY | 0.3591 |
| Tracking error vs SPY (%) | 30.7700 |
| P/E (trailing) | 48.06 |
| P/B | 5.19 |
| EV/EBITDA | 13.26 |
| Revenue growth (%) | 49.40 |
| Forward P/E (estimate) | 15.37 |
| Gross margin (%) | 20.84 |
| Operating margin (%) | 7.96 |
| Return on equity (%) | 8.75 |
| Free cash flow yield (%) | 4.46 |
| MA50 | 146.9036 |
| Close vs MA50 (%) | -1.5273 |
| MA200 | 134.9382 |
| Close vs MA200 (%) | 7.2046 |
| RSI (14, Wilder) | 41.2495 |
| MACD (12,26) | -0.0270 |
| MACD signal (9) | 1.8550 |
| MACD histogram | -1.8820 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'J': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 144.6600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3031 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -8.1699 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.4416 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.1080 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 8.4498 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 32.7846 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.4368 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6419 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0536 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9389 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3591 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.7700 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7835 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8516 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4589 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.3691 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 20.8420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 7.9570 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7460 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4587 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 48.0598 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.2495 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.8820 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.5273 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.2046 -> Clearly above the moving-average trend level.

## TAILWINDS

### Jacobs Solutions (J) Tops Q4 Earnings and Revenue Estimates
- Summary: Jacobs Solutions (J) Tops Q4 Earnings and Revenue Estimates
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNTllTWXF0RXl5VHozUHJ4TlZBbkFkZFdZZFRsRHI0NU02M201ZTNvdHBZdFhWd1R0WVhTS2t4eDBmUk9GX2FPY0lkdzg2TDRKWU1WVjlmTmFHelYzUk1yREp5VUxsRm5MLURLWE4wWkcwRnZzOVlPUm1ZX19RbnZucXhlUFJCcVlCQzRVeWo0NzByTlhnY3c?oc=5>

### Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Summary: Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQejhzOXVPUUU3VUpKc01VbmQtd1dOM1hTaTFyUDVYSEhWaUI2VDEyVklMa25ySXFveXRRbzZSeXd1MDJBaURXXzVJX3d3NVp3RmpoYkUweF9pUFlhelc0Mk1USkw5c0k3bS1VeWZKUElVTGNhdWd2dlZYeEt2Nk05dFZkNHVtMWtqZnVHRTJIcldBc0hxMlpCeUhsY25wNEUxcmUtWHJaNTJrb1E?oc=5>

### Jacobs Solutions (NYSE:J) Stock Price Expected to Rise, KeyCorp Analyst Says
- Summary: Analyst forecasts a price increase, signaling positive market sentiment.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxPSENUQkRaNm5yUzY4YzZrZmZHU1ptY2xaZmJNb3VGakxKTzBLQVlPU2pQM1RwRmpVUkRCeTJJQl9MR0JkRWFlUzB4ekVQQ0dSUnBDYkNXbU5WcFN1UUcxZ05sSUhoa1JTbnZEUHlGRWRvY2V5azc4M1hnbXQyaVNnSHJXdHBPMFJxV1lvb1RoZFd6amwxMF9KbXBTZnI2QVV6emtmT1RvQnU5WVVfd09ZdEZRSXNIU1F6VjYtR3BhdEVNX1B6S09IVFlaU1h4S2JR?oc=5>

### Do Wall Street Analysts Like Jacobs Solutions Stock?
- Summary: Wall Street analysts discuss Jacobs Solutions stock sentiment.
- Date: 2026-11-25 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNNGsxc1R2ZTcwSGRidEJpODVnOGNLTGt5d2FmOU9sZWFTN01VbDFraFpwOW83VUY2ZkY2eWNTaU94V3M2TUtMRHo5SGNJMVBPbWlsREphRFBraXBUWFlVdEdmNzgzY1dtemVRUTBBQmZKY0psNE1lcWd5bDNlSjFBSmtfeGFUWnNFYTJmNmVhbmdaUl9jbHZKazlzSmhrVTRHdE5tYw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Jacobs secures eight-year wastewater design deal in Denmark (J:NYSE)
- Summary: Jacobs secures eight-year wastewater design deal in Denmark (J:NYSE)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQZWtsQjdYTjdZcEh0MEFIbElLS1UybUF5dzJlQkJ1VTkxNGQ0X09vV3BBQlNsYnpZQ1BBVlBZWk5Zam5pQzlRRk5VbEp6akhYTUFaeVJwZWhNYzFmNHRSYXQ3R3UzNDR1b0thU3B0enNmZVUzWEFOdEREQVAwYzZqYnN3cDJ2X1BBV3NuWVBnN1AzRXh1NkpyckEybGpMZw?oc=5>

### Jacobs Solutions Inc. Stock 12‑Month Price Target Raised to $173.21, Implies 10% Upside
- Summary: Jacobs Solutions Inc. Stock 12‑Month Price Target Raised to $173.21, Implies 10% Upside
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOY0ZycXJfLUxaanhoOEI2cTBqemlORGlvYi1ucEZGTlZhVUY3XzctNDVFaEdIRnRMUnM4Wmp6ZEVBZHJyYXpadlJtSWp2QVkxcXl6NmpxZDJJUnBWdzJxLXQ1bmkxT2JnWEl3ZzkxYmV4SFdfUWlzVWJOOWw1NDA1emhyeHBLQk9CSXIwdjUxU3ItMjRVUE5jeHdMNnU1QmFiTUhfbWNsNHkxMHVJemgwVTBCaXR1Y2xwOGZwdGNmQkRGVW9ZQjVDTTN3enFTNEQ1Ukxqa2dKeG5SZWh1Z0E?oc=5>

### Jacobs Solutions Analysts Boost Their Forecasts Following Upbeat Q4 Earnings
- Summary: Jacobs Solutions Analysts Boost Their Forecasts Following Upbeat Q4 Earnings
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5gFBVV95cUxONFpwMlUwUV91cjl3Z1QteVZCMTZRbEpQY2RXank0N1FENFJ1RUI3cWhhN3pLdEs5cVVWZ05tTWJsQlBSa2Myc2NNRThRS1VxN1NzZ1c2dG8wNHltUnl1Q3I3T2JjazNxMkZUYnl4bUFGaVJkZ2lXU2M3ZkVQVW44OTk1NDlEZDJvbG92STIxTl9wMXUyRlFkZmpCVGJkZEFFMzE5WFZvZi1MOUNpY2tCdy1rWTh6WmhSeGpSdWsxSlNZMVNrWldZNmYyWlZrT1lSZGtQRlRGTHZyc2VGakY0Z1pXQmZEUQ?oc=5>

### Jacobs Solutions Q4 2026 Earnings Date and Estimates
- Summary: Jacobs Solutions Q4 2026 Earnings Date and Estimates
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOZThXbGV2ZXFDajJKdWgxSm95UVIySXFWQlY0TnVwTDdRMkVIYU5qZGVLcWZTc2k0WU9welVEOU00b1FGYUZELWpocGd0VXhVbWtKT0ZvMFlwcHJFUW1uNVpLZm9ZZmJRZGtfLWw5OWRrSFdHMS1vVkdSN0tueUFqeWxHTDdqbk5jWWxUSlVBbjVwNlhl?oc=5>

### Jacobs Solutions Gears Up For Q4 Print; Here Are The Recent Forecast Changes From Wall Street's Most Accurate Analysts
- Summary: Updated analyst forecasts for Jacobs Solutions Q4 earnings.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5uaDZaVWVBZmZ5dDZxbDRDd2RLZUI5Q1hFTmJ4dGs2SGkyUnN1WkpVMXNEdXFqdF8yZFRpdWRfMEU0RTRFWW4xdFVEVnNNODY2UlIyMENxZEI?oc=5>

### Jacobs Solutions (NYSE:J) Stock Forecast & Analyst Predictions
- Summary: Analyst predictions for Jacobs Solutions stock performance.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5>

### Jacobs Solutions Gears Up For Q4 Print; Here Are The Recent Forecast Changes From Wall Street's Most Accu
- Summary: Company updates Q4 forecasts ahead of earnings release.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMimwJBVV95cUxObVE3bElrOFgtZ3YxM3lHcGNyQ21nbkFMWlg0WGZiMXpvOEdxSkJiWGZSQWtWVkZsV2JlbHU3ZlBjcWl2WDI4S252QkJhQ3ZONEFyMXBWTHZ2QXg4cmZsbEo1Q2JBMDhWR04tZ2NmWWwySlFFb1RVMUw5dDVZbm5sOEg4aHJidVlBdWZYQ3VXbWUxWW85X25wZlBPTGRGOEpxdVcyS1ZhRzZoRFA5UGJMbVVXU2RuN2V1STRiUkk5RXNkWEtyYmt3QVlOUGtwOE9nQnJYcXcwNmd0NXlFY19wTFhzX1pqa0xvZ3JLbF90c0lJZGxOalRFSVNrWnNpYlNUVjNHYzd3cERUb1cxX1JkZnNhLWtoc3lQeUI4?oc=5>

### Argus Forecasts Strong Price Appreciation for Jacobs Solutions (NYSE:J) Stock
- Summary: Argus predicts significant price appreciation for Jacobs Solutions stock.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxQcXZmTXktUkt0VlpyU3VtZGdDOHpFWmZSbXFYSWo0dERkRVVIZ2hXY0YxbHhHRWR2Tk9hVWpkVGhzT0E0YzI1VTBFdE54SFlEUmdvRHJrWElmT3Y0ZjBNNGpnam5ScENfa0t0LVQyVlhkeXIxRDFWYnBJb0hwR2p6VWhYd2ZvclhsNUhKU012VTZyR050dEY2TUlUMC1iODFidjFZUWZ2dlByVW1vOUVVMUVaSGhrT0ZNbFlEcHdPM2laR3UzN1NyUVZOZW1BLUxLOEU4?oc=5>

### Truist Financial Forecasts Strong Price Appreciation for Jacobs Solutions (NYSE:J) Stock
- Summary: Truist Financial forecasts strong price appreciation for Jacobs Solutions stock.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNT3hMZFBBSGUwOE1PN09kbTdvTW1YUFJ0VUtCRlE4MVVxQ242QTBxaFFVUk1waFhQR2RFcXZZOGtxQk11eGIzREVfc2VLRTNsNlQwellhcENBdUJJcjBuZ1dGdUVmR3BhVE9XOFF3M1huanVoclBHUGRXQVRnNFRJT0hGTkRCb19YTEVLOURnWGR5eElHNV9QM29vMGtaWHRQMkVRQ0twVmxBQ1B6WW43VDdPU3owa0U2SU1WSEdXRTJkajU0a2xXNUFtNE45bjJ6OU1wamhKeVFIVnBhZFZWZlBB?oc=5>

### UBS Group Issues Positive Forecast for Jacobs Solutions (NYSE:J) Stock Price
- Summary: UBS forecasts a positive outlook for Jacobs Solutions, suggesting potential upside for the stock.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxQOE1GSnEzTy1NYlZmdDl6aG1MVUh4SEpUT2RnM293Vy1JV2FabGZjTlQ1VkZNamJlYU40emY0bmUzSFJaLTd1TldWT3o5WG0wQi0xUUpKU1JtcXJ2cjRadHNnUi00ZS1nV0FlRTdwRGQ0NW9GdVU0eVNQbjJ2YUFEX3B1R2p4RnJ2WkE1UDhIQzdpVUJUTXNVZUVNWlNFbVh6ZEtJRy02NUJCTzE1QzMzZGNQTW9JWHJ4Qlpsekg5SUZpUDRsNFppcXRpSnYteTl3X0E?oc=5>

### Robert W. Baird Issues Positive Forecast for Jacobs Solutions (NYSE:J) Stock Price
- Summary: Baird analysts issue a positive forecast for Jacobs Solutions, suggesting potential upside for the stock.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOSUN2MHNKTDAwODM2bDZmd3NLYktMclloTkM2X0hWS09zT2ttWDlBNDZPbjNUMGlMR0d4M3FOTWdJa1RwaXNZcE1rb2tIVWRfN2F2UHhlT2xpRG9UWm1ybHhvVmRnOFhkWDA3OWh3NU9iZXVyTTNyc1FqUWxCMXhIRTVvUEZhWWJFdEtJS0lTODFFYTNqeTFwLW5TOVVJaVpKMXF1RG5Ubl9jSzZPQUZmdnJwOWJyV1ljcm10VkhRTEhIYldBV2U2Y19TdWs1RkZkWHRncklFNFA?oc=5>

### Royal Bank Of Canada Forecasts Strong Price Appreciation for Jacobs Solutions (NYSE:J) Stock
- Summary: RBC predicts significant price appreciation for Jacobs Solutions.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxOVEFnd25ycVo1N2dZQUJCa1hkSnUwVTdQYk9SVGpjZTBreU5CRmQtT21jbm9LUlJuOHpRSkZxM1Zadk9mVHJNRmxHS3AtWHotNWZsRS1wZlFZckYwSXVmTmptNTctRTdqWTFUN1NKc2RJd0RiZFVMUDNCN2JxR1JSeUFsNUt4dXdvbzNZTVkwdnB3d2lrTFhuUmt5OG4yNUFOU2dSZW1KZ0VjZDZEaWxUSzlLTDh0dVlXeUNOLXE2VU5jdXlfXzhZVThfRUdIc1h3SXlxcHNWbDdSQ3dDVnZsQ3FpNjNrcmM?oc=5>

### In the final quarter of FY2026 alone, Jacobs Solutions (J) bought back 758,609 shares.
- Summary: Jacobs Solutions repurchased 758,609 shares in FY2026 Q4, signaling confidence and returning value to shareholders.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQa3dJR2J2aWlDdFBTR0RfWUlZQktfbWR1N3VnNTVxMHpqd2ZDN0ZGVzlxVDRfcVR2R0ZMVW1xZnFWUi0tUGw0QzNLVlpDMW83dnBkOHJ0VGpUSG9oNXJKdEZKRXNHT2JIVTNMWFVIV2NIczQ3cHluM2JHODhybEJKRm1EeWl3MVRKZThsc0Q0SVM5SmdOX0haSjExeHdQR2NLVGE0ZlIxVQ?oc=5>

### Analysts Conflicted on These Industrial Goods Names: Dycom (DY), Amentum Holdings, Inc. (AMTM) and Jacobs Solutions (J)
- Summary: Analyst opinions on Jacobs Solutions are mixed, reflecting uncertainty in the industrial goods sector.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingJBVV95cUxPWUh4VzBuQXpBdDlvYkp6b1dBVU4tUDluTmRGQ19SZkZoeWJtVnRwVktYRVdKZXhLVTh0ZUNuckIyNURiMHJCdmlwb2dIWHk1bkdoZTVnYno1RGJlejRNV3VucnpaTUZFWkRkMnFxRmRBTjZLNUtPaFl4SjN2VVY5SjVqajFzcTVpc180aHFOVFZTLW5LTldYZWZ2bktZdmQ3bGl0ZTBkdUdaS2FBS2p0LXpXNDV0VEROOEpnRE9mSERTeWVKd3RXcDh2Ymd4ZDl1TUw5RktSVjVfdlMwaExCa2xsMDJpbVdNUFJxVF9Mb3dXSHkxTjd5ZjRfWHh6aU5xaHNFbFpuUGVUaW1Oa3VBY0pSd2NxdXFDTGZLM2F3?oc=5>

## RISKS

### Jacobs Solutions: A Burgeoning Backlog Could Lead To Slowing Growth (Rating Downgrade)
- Summary: Credit rating downgrade signals potential slowdown in growth due to backlog concerns.
- Date: 2026-11-25 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQc2dYNkFmUkl0TTYzLVlXLVBpNlB3b3A0eEI1bHhzQ1ZvdWZSc0VnNkkxM0xQbWl4eWdPbmVkaWVMYkZuLXFzN3drcEFnZkc5WjVuNDlCeG13M2ZnM21GVlppUHZpTWJJcHBxbGt3ZjBqM0ZrLVlCOXVHVjN1WWtDRUhQUW01Q3YtZU9ZM3BTcEE3dGoyVlM3RHVYRGkzZUJmeE0tTU5hdjFmZTZrV1ZKVw?oc=5>

### Jacobs Solutions’s Q3 CY2026: Beats on revenue but full-year sales guidance misses expectations significantly
- Summary: Q3 revenue beat, but full-year sales guidance below expectations.
- Date: 2026-11-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi_gFBVV95cUxQbXZWR1I4TnJYZEFfTGRERkFxcUd3eFJQN3BRalo1Um41WUNfaWphQmQwczM2XzNBWWZtXzB1anVGazJ6Z1lHQ0dURUxYeEUtMEtvZ2dQTzY1bXY2YXF4U2hwMTJSU0JuczRBTk1mVTZUT1Y0eF8yQ0xKVDcxanhmNGxzV0s2N0dlU2ZYc3FXUHNjWVdEMEhwbl9lNEphRml4Z1UwLXVZZndFVmNBQ1dNVUtTZnBJRGc0X0NETWtHVExLM2tkR1pocEZfakdFcUxzVGV1ZDBCVDNHa3N5VkV6Ry0wWXVwS2dXV0RrWW9FNFJuR25XQkZrTkN5bkt5dw?oc=5>

### Jacobs Solutions (NYSE:J) Stock Price Crosses Below 50 Day Moving Average - Here's Why
- Summary: Stock falls below 50‑day moving average, indicating potential downside pressure.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOQ29UR1FUYUZSX19CZlNRcDhRS3VXWEdVMjZlU3RoMDIzZHRmbHRJeXBvUW8xaExlQ3NibDFvaEpvQTc3bEZSMm84bXRlaXkzcG5Sdzh4bFpRTlBveWxrTVJldVhuQXVyX0g1RzZJSVJWX1JLWThBYWRKWkhkaW1NRzh5SXEzNTdXOFZRbzFJRVRxR0wzU1FqdXV4ZmFBN19hNkJfTDZCNmpTMHRxYlpIU1BLQ3ppYTZWaks5bHdUVXQ3TG9oY0pJeEV0eHhqcjZBU2hMbHZUcFo?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **J** | **48.06** | **5.19** | **13.26** | **49.40** | **16,802,511,872.00 USD** | **8.45** |
| ACM | 28.94 | 4.66 | 13.56 | -7.10 | 10,700,251,136.00 USD | -18.11 |
| FLR | N/A | 2.40 | 10.61 | 10.50 | 6,106,697,728.00 USD | 10.97 |
| KBR | 9.94 | 2.44 | 9.57 | 5.00 | 4,311,666,176.00 USD | -15.60 |

Peers fetched as_of: 2026-11-30; J reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMilgFBVV95cUxNTllTWXF0RXl5VHozUHJ4TlZBbkFkZFdZZFRsRHI0NU02M201ZTNvdHBZdFhWd1R0WVhTS2t4eDBmUk9GX2FPY0lkdzg2TDRKWU1WVjlmTmFHelYzUk1yREp5VUxsRm5MLURLWE4wWkcwRnZzOVlPUm1ZX19RbnZucXhlUFJCcVlCQzRVeWo0NzByTlhnY3c?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQejhzOXVPUUU3VUpKc01VbmQtd1dOM1hTaTFyUDVYSEhWaUI2VDEyVklMa25ySXFveXRRbzZSeXd1MDJBaURXXzVJX3d3NVp3RmpoYkUweF9pUFlhelc0Mk1USkw5c0k3bS1VeWZKUElVTGNhdWd2dlZYeEt2Nk05dFZkNHVtMWtqZnVHRTJIcldBc0hxMlpCeUhsY25wNEUxcmUtWHJaNTJrb1E?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxPSENUQkRaNm5yUzY4YzZrZmZHU1ptY2xaZmJNb3VGakxKTzBLQVlPU2pQM1RwRmpVUkRCeTJJQl9MR0JkRWFlUzB4ekVQQ0dSUnBDYkNXbU5WcFN1UUcxZ05sSUhoa1JTbnZEUHlGRWRvY2V5azc4M1hnbXQyaVNnSHJXdHBPMFJxV1lvb1RoZFd6amwxMF9KbXBTZnI2QVV6emtmT1RvQnU5WVVfd09ZdEZRSXNIU1F6VjYtR3BhdEVNX1B6S09IVFlaU1h4S2JR?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNNGsxc1R2ZTcwSGRidEJpODVnOGNLTGt5d2FmOU9sZWFTN01VbDFraFpwOW83VUY2ZkY2eWNTaU94V3M2TUtMRHo5SGNJMVBPbWlsREphRFBraXBUWFlVdEdmNzgzY1dtemVRUTBBQmZKY0psNE1lcWd5bDNlSjFBSmtfeGFUWnNFYTJmNmVhbmdaUl9jbHZKazlzSmhrVTRHdE5tYw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQZWtsQjdYTjdZcEh0MEFIbElLS1UybUF5dzJlQkJ1VTkxNGQ0X09vV3BBQlNsYnpZQ1BBVlBZWk5Zam5pQzlRRk5VbEp6akhYTUFaeVJwZWhNYzFmNHRSYXQ3R3UzNDR1b0thU3B0enNmZVUzWEFOdEREQVAwYzZqYnN3cDJ2X1BBV3NuWVBnN1AzRXh1NkpyckEybGpMZw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOY0ZycXJfLUxaanhoOEI2cTBqemlORGlvYi1ucEZGTlZhVUY3XzctNDVFaEdIRnRMUnM4Wmp6ZEVBZHJyYXpadlJtSWp2QVkxcXl6NmpxZDJJUnBWdzJxLXQ1bmkxT2JnWEl3ZzkxYmV4SFdfUWlzVWJOOWw1NDA1emhyeHBLQk9CSXIwdjUxU3ItMjRVUE5jeHdMNnU1QmFiTUhfbWNsNHkxMHVJemgwVTBCaXR1Y2xwOGZwdGNmQkRGVW9ZQjVDTTN3enFTNEQ1Ukxqa2dKeG5SZWh1Z0E?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxONFpwMlUwUV91cjl3Z1QteVZCMTZRbEpQY2RXank0N1FENFJ1RUI3cWhhN3pLdEs5cVVWZ05tTWJsQlBSa2Myc2NNRThRS1VxN1NzZ1c2dG8wNHltUnl1Q3I3T2JjazNxMkZUYnl4bUFGaVJkZ2lXU2M3ZkVQVW44OTk1NDlEZDJvbG92STIxTl9wMXUyRlFkZmpCVGJkZEFFMzE5WFZvZi1MOUNpY2tCdy1rWTh6WmhSeGpSdWsxSlNZMVNrWldZNmYyWlZrT1lSZGtQRlRGTHZyc2VGakY0Z1pXQmZEUQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOZThXbGV2ZXFDajJKdWgxSm95UVIySXFWQlY0TnVwTDdRMkVIYU5qZGVLcWZTc2k0WU9welVEOU00b1FGYUZELWpocGd0VXhVbWtKT0ZvMFlwcHJFUW1uNVpLZm9ZZmJRZGtfLWw5OWRrSFdHMS1vVkdSN0tueUFqeWxHTDdqbk5jWWxUSlVBbjVwNlhl?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5uaDZaVWVBZmZ5dDZxbDRDd2RLZUI5Q1hFTmJ4dGs2SGkyUnN1WkpVMXNEdXFqdF8yZFRpdWRfMEU0RTRFWW4xdFVEVnNNODY2UlIyMENxZEI?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5
- https://news.google.com/rss/articles/CBMimwJBVV95cUxObVE3bElrOFgtZ3YxM3lHcGNyQ21nbkFMWlg0WGZiMXpvOEdxSkJiWGZSQWtWVkZsV2JlbHU3ZlBjcWl2WDI4S252QkJhQ3ZONEFyMXBWTHZ2QXg4cmZsbEo1Q2JBMDhWR04tZ2NmWWwySlFFb1RVMUw5dDVZbm5sOEg4aHJidVlBdWZYQ3VXbWUxWW85X25wZlBPTGRGOEpxdVcyS1ZhRzZoRFA5UGJMbVVXU2RuN2V1STRiUkk5RXNkWEtyYmt3QVlOUGtwOE9nQnJYcXcwNmd0NXlFY19wTFhzX1pqa0xvZ3JLbF90c0lJZGxOalRFSVNrWnNpYlNUVjNHYzd3cERUb1cxX1JkZnNhLWtoc3lQeUI4?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxQcXZmTXktUkt0VlpyU3VtZGdDOHpFWmZSbXFYSWo0dERkRVVIZ2hXY0YxbHhHRWR2Tk9hVWpkVGhzT0E0YzI1VTBFdE54SFlEUmdvRHJrWElmT3Y0ZjBNNGpnam5ScENfa0t0LVQyVlhkeXIxRDFWYnBJb0hwR2p6VWhYd2ZvclhsNUhKU012VTZyR050dEY2TUlUMC1iODFidjFZUWZ2dlByVW1vOUVVMUVaSGhrT0ZNbFlEcHdPM2laR3UzN1NyUVZOZW1BLUxLOEU4?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNT3hMZFBBSGUwOE1PN09kbTdvTW1YUFJ0VUtCRlE4MVVxQ242QTBxaFFVUk1waFhQR2RFcXZZOGtxQk11eGIzREVfc2VLRTNsNlQwellhcENBdUJJcjBuZ1dGdUVmR3BhVE9XOFF3M1huanVoclBHUGRXQVRnNFRJT0hGTkRCb19YTEVLOURnWGR5eElHNV9QM29vMGtaWHRQMkVRQ0twVmxBQ1B6WW43VDdPU3owa0U2SU1WSEdXRTJkajU0a2xXNUFtNE45bjJ6OU1wamhKeVFIVnBhZFZWZlBB?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxQOE1GSnEzTy1NYlZmdDl6aG1MVUh4SEpUT2RnM293Vy1JV2FabGZjTlQ1VkZNamJlYU40emY0bmUzSFJaLTd1TldWT3o5WG0wQi0xUUpKU1JtcXJ2cjRadHNnUi00ZS1nV0FlRTdwRGQ0NW9GdVU0eVNQbjJ2YUFEX3B1R2p4RnJ2WkE1UDhIQzdpVUJUTXNVZUVNWlNFbVh6ZEtJRy02NUJCTzE1QzMzZGNQTW9JWHJ4Qlpsekg5SUZpUDRsNFppcXRpSnYteTl3X0E?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOSUN2MHNKTDAwODM2bDZmd3NLYktMclloTkM2X0hWS09zT2ttWDlBNDZPbjNUMGlMR0d4M3FOTWdJa1RwaXNZcE1rb2tIVWRfN2F2UHhlT2xpRG9UWm1ybHhvVmRnOFhkWDA3OWh3NU9iZXVyTTNyc1FqUWxCMXhIRTVvUEZhWWJFdEtJS0lTODFFYTNqeTFwLW5TOVVJaVpKMXF1RG5Ubl9jSzZPQUZmdnJwOWJyV1ljcm10VkhRTEhIYldBV2U2Y19TdWs1RkZkWHRncklFNFA?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxOVEFnd25ycVo1N2dZQUJCa1hkSnUwVTdQYk9SVGpjZTBreU5CRmQtT21jbm9LUlJuOHpRSkZxM1Zadk9mVHJNRmxHS3AtWHotNWZsRS1wZlFZckYwSXVmTmptNTctRTdqWTFUN1NKc2RJd0RiZFVMUDNCN2JxR1JSeUFsNUt4dXdvbzNZTVkwdnB3d2lrTFhuUmt5OG4yNUFOU2dSZW1KZ0VjZDZEaWxUSzlLTDh0dVlXeUNOLXE2VU5jdXlfXzhZVThfRUdIc1h3SXlxcHNWbDdSQ3dDVnZsQ3FpNjNrcmM?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQa3dJR2J2aWlDdFBTR0RfWUlZQktfbWR1N3VnNTVxMHpqd2ZDN0ZGVzlxVDRfcVR2R0ZMVW1xZnFWUi0tUGw0QzNLVlpDMW83dnBkOHJ0VGpUSG9oNXJKdEZKRXNHT2JIVTNMWFVIV2NIczQ3cHluM2JHODhybEJKRm1EeWl3MVRKZThsc0Q0SVM5SmdOX0haSjExeHdQR2NLVGE0ZlIxVQ?oc=5
- https://news.google.com/rss/articles/CBMingJBVV95cUxPWUh4VzBuQXpBdDlvYkp6b1dBVU4tUDluTmRGQ19SZkZoeWJtVnRwVktYRVdKZXhLVTh0ZUNuckIyNURiMHJCdmlwb2dIWHk1bkdoZTVnYno1RGJlejRNV3VucnpaTUZFWkRkMnFxRmRBTjZLNUtPaFl4SjN2VVY5SjVqajFzcTVpc180aHFOVFZTLW5LTldYZWZ2bktZdmQ3bGl0ZTBkdUdaS2FBS2p0LXpXNDV0VEROOEpnRE9mSERTeWVKd3RXcDh2Ymd4ZDl1TUw5RktSVjVfdlMwaExCa2xsMDJpbVdNUFJxVF9Mb3dXSHkxTjd5ZjRfWHh6aU5xaHNFbFpuUGVUaW1Oa3VBY0pSd2NxdXFDTGZLM2F3?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQc2dYNkFmUkl0TTYzLVlXLVBpNlB3b3A0eEI1bHhzQ1ZvdWZSc0VnNkkxM0xQbWl4eWdPbmVkaWVMYkZuLXFzN3drcEFnZkc5WjVuNDlCeG13M2ZnM21GVlppUHZpTWJJcHBxbGt3ZjBqM0ZrLVlCOXVHVjN1WWtDRUhQUW01Q3YtZU9ZM3BTcEE3dGoyVlM3RHVYRGkzZUJmeE0tTU5hdjFmZTZrV1ZKVw?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxQbXZWR1I4TnJYZEFfTGRERkFxcUd3eFJQN3BRalo1Um41WUNfaWphQmQwczM2XzNBWWZtXzB1anVGazJ6Z1lHQ0dURUxYeEUtMEtvZ2dQTzY1bXY2YXF4U2hwMTJSU0JuczRBTk1mVTZUT1Y0eF8yQ0xKVDcxanhmNGxzV0s2N0dlU2ZYc3FXUHNjWVdEMEhwbl9lNEphRml4Z1UwLXVZZndFVmNBQ1dNVUtTZnBJRGc0X0NETWtHVExLM2tkR1pocEZfakdFcUxzVGV1ZDBCVDNHa3N5VkV6Ry0wWXVwS2dXV0RrWW9FNFJuR25XQkZrTkN5bkt5dw?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOQ29UR1FUYUZSX19CZlNRcDhRS3VXWEdVMjZlU3RoMDIzZHRmbHRJeXBvUW8xaExlQ3NibDFvaEpvQTc3bEZSMm84bXRlaXkzcG5Sdzh4bFpRTlBveWxrTVJldVhuQXVyX0g1RzZJSVJWX1JLWThBYWRKWkhkaW1NRzh5SXEzNTdXOFZRbzFJRVRxR0wzU1FqdXV4ZmFBN19hNkJfTDZCNmpTMHRxYlpIU1BLQ3ppYTZWaks5bHdUVXQ3TG9oY0pJeEV0eHhqcjZBU2hMbHZUcFo?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
