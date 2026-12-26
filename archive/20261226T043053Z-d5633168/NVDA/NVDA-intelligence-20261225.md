# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-25**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-25**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-26T04:36:02.713661+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 5, 'ai': 6, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261225T043327Z-982a3ef2/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 4 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 45.83%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.8300 |
| Return 1D (%) | 0.7244 |
| Return 1W (%) | 2.9469 |
| Return 1M (%) | -8.5747 |
| Return YTD (%) | -23.6520 |
| Return 1Y (%) | -24.5061 |
| Annualized volatility (%) | 55.0301 |
| Beta vs SPY | 2.4971 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.2521 |
| Downside deviation (rf=0, %) | 34.1829 |
| Sortino (rf=0) | -0.4059 |
| Historical VaR 95% (1D, %) | 4.4975 |
| Historical ES 95% (1D, %) | 6.4650 |
| Correlation vs SPY | 0.7194 |
| Tracking error vs SPY (%) | 44.9940 |
| P/E (trailing) | 15.23 |
| P/B | 12.80 |
| EV/EBITDA | 13.84 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.52 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.27 |
| MA50 | 167.0165 |
| Close vs MA50 (%) | -15.0803 |
| MA200 | 197.5609 |
| Close vs MA200 (%) | -28.2095 |
| RSI (14, Wilder) | 47.4419 |
| MACD (12,26) | -7.5922 |
| MACD signal (9) | -11.0674 |
| MACD histogram | 3.4752 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7244 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.9469 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.5747 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -23.6520 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.5061 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 55.0301 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.1829 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4059 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4975 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4650 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7194 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.9940 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4971 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2521 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.5231 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2720 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.2342 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.4419 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.4752 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.0803 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.2095 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia, SpaceX Reportedly Draw Closer To $250B Chip Deal - SPCX, NVDA Stocks Gain Premarket
- Summary: Nvidia, SpaceX Reportedly Draw Closer To $250B Chip Deal - SPCX, NVDA Stocks Gain Premarket
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxPVGhqNm52WGJYN19keThUVHpsLU1QdW5JdWRLdmZrS2JLNkNHRWxyZ09sMW52aTZ6VVJUSUp3S0xKbzFXWGROWDNMcHBncXNOWnoyb2FiWGJGZGl3UnRhU05EWkppTzgtRkhKcXRraFRfNmpxYTFjd0FyQ2czaGx6MFRjY0c2d0s3V0R6cndfYXlBRFNxQlZOWURCcy1nNW9SMUZqd2R3RG5CTjJxY1h1OGJzZFFQMm9SbE10RG9zTnJSS0s4ZkplZHN3X1VDekZGN01iSFBrYjFFRklFT3RDRg?oc=5>

## HEADWINDS

### Underweight Position in Nvidia Corp. (NVDA) Detracted as Shares Surged on AI Chip Demand
- Summary: Underweight stance dampens sentiment despite share gains, signaling mixed investor outlook.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOa3lsMEh0cVhCNnp3bnVhNi1ydTNDSjZZQUo0R2VNNzI2My1Za1VDMktwWVhpYlo2Ti1RVXY0dGItZzZROU5FNnByVnpnWlR5RXVSWW5Wamw5OF9ZU2dYRk9RUVB5VmdjRlF1LTdBNExDblJRdDNyMGpCeUlLOVJ0WHVEdXg3WUo1OVo3SlhTRS1VaG9Rcm1BeENSaWQ3dW5yby1oXw?oc=5>

### Wall Street Keeps Cutting Nvidia's Price Target. So Why Are Analysts Still Recommending the Stock?
- Summary: Price target cuts create headwinds, though analysts maintain bullish stance.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxQcXpROEtLTmxyR0h2N3JDYVJlVTRHN09OcVIwM3h4TmVJOTYxdnlLUWRDS3d5WDRtS2w3MlNVVE4wV3BTZ3NDekhybjdPR01ZWlBQejFLTUExUkVONlRsMmxGWFBYNkpmVUxZNEFYVG1kczNleEFCaVBLLVBEaTdpcU80QkNJNHQ5bkY2WEJ4VG5NZnptU1ZOUGVycG9SdlBzQlU0aUhaVXRKTTFPdEotU3ZOYTdTS3RkSk01V1FQZlhlNkRLaXBkQWdsZzY1Z1lqNE5Rb3VR?oc=5>

## CATALYSTS

### Nvidia’s biggest bull resets his stock price target for 2027
- Summary: Nvidia’s biggest bull resets his stock price target for 2027
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNUVh3aXZwLWIzZ0JIZW5OZXJzWkE3dkhncjZkS0x4c1ZOTG1jSGE4ZkNMYjdBMmt1QVhpbk12cUJ2ZGg2c1hkaV9hbVRCTjZCbmU0QlBVM3E5c1lqdno4b2p3WFZyUC15VlJCdEl6a0QtOWFNaWxHUWdvOVNYaW52UWxPWmVrSElvUlEwY1NlRC1VX0t6VnlYZldLdGViTm5qbmc2NQ?oc=5>

### Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Summary: Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5>

### Nvidia Now Trades at 15 Times Earnings, Below the S&P 500. Is It a No-Brainer Buy?
- Summary: Nvidia Now Trades at 15 Times Earnings, Below the S&P 500. Is It a No-Brainer Buy?
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNcnNfYkdvWldzdl9NV0wzQnZGb0tNdkQyNFNsYzgzZW5XSWRLV2trWjgtRFE3OXV4X1BkUk96amN6NkdGZl9lY3hxT1Qxdlp4aTVxR1hPcEpWV2Q5bDduZWJJbWRYaUdTN2FSTlB0SFRqcTQ5cmpSSkJfeWxpdG9TNXR2UFlkX1NCNUNIbDV5Umd6WGVpSTZrUEI4WmpLengya2JCdUJabUZYck5YVTE4RkJDSkZwU3c4WlpnXzdVNTMtdzdi?oc=5>

### NVDA Stock Sees Price Target Cut, But Analyst Says Recent Valuation Compression Creates ‘Compelling Opportunity’
- Summary: NVDA Stock Sees Price Target Cut, But Analyst Says Recent Valuation Compression Creates ‘Compelling Opportunity’
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOcEVqRXpOQ2NSeklfaGJTQ2xWVVdId2pxQjhzYVRieDBLWFRScTZqQ2RRc3llWlRRazgzRlQtRmRhMF9hN3RHU2FLNnBPQnhHbkd1WEFIMzZSLXR2UDB6OEpMd1FmUHFGaW45c3NIM3ZZT09xU0RkYlNETjAyRjNUT3RDUzAxcndyT1lIaVpQNXhTbkVCdUhXXw?oc=5>

### Nvidia Stock Is Doing Something for Only the 7th Time in History, and It Signals a Big Move in 2027
- Summary: NVIDIA stock's rare 7th occurrence signals a significant upcoming move in 2027.
- Date: 2026-12-23 | Impact: high | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPQ2YwOUE3aFRuZ1plVFMyU2g4OE1RbU14WG9TSGk4ZEZFdk11NlFNQm9rd0J5YnlDVDh3V0NPTDRMU2hoNlNHenRzTzd4T3BmN0xuZzM4cmY0Q2UwNjBOTkFMMjlXOU9Ec3lfSnR3RTJzN2RZUURRZGxZLUtfbloxWW5ZZDg3Y2o1UnhGSlQtbXlkOGM5THVSX0ZB?oc=5>

### Nvidia Could Be The Mag 9's Best-Performing Stock In H1 2027 — Gene Munster Sees Revenue Growth Beating 75%
- Summary: Nvidia expected to outperform with revenue growth >75% in H1 2027.
- Date: 2026-12-24 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOYURNSmdBT2NJU2UzUW9pdEFfc2tTWkpLanJYQlZ1WTdmdXNNejJfc1RjRWRjX0ktOFpiUjYxODdHbWg1S18ydmg4c0w0cFlRenlOQnZPbG9YeG56c0JlRldieWk0WVRZRGZCZURaVTRjdUVTczB0Y0sxbnE4cDNubkRoVEtzNk1tVEFuOWpGYVJjMDA?oc=5>

### Jensen Huang Just Said Nvidia's Chip Rental Plan Will "Turn Out Fantastic" for Shareholders. Here's Where I Stand on the Stock.
- Summary: NVIDIA CEO announces chip rental plan expected to benefit shareholders.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-gFBVV95cUxPUE56c3JSMUY1TjRBV1Y1SDJLemFVSzJjZks1N2Jhb1ZIeGdIdjVDdGt6TnRMOGxMQ2d5ZlBJQTJ6LW5qeXpWbmtFR0c1YnlqTk5KQjBvLWJ1bHlSY25JN3JmZHBQSmJnMnBlWHdTZ1FnSzVxMHJoQ0hOdXJCa1h5VmwzY3psajJielZUQmdXa1B2clYyZWxPclJGMWN0SDBOalhnUE9NX1djX1FNVlVrYVBCRVdUZXd3dDBjdkR4ZkRFaFE4WW1Rdm0tbmdXa0JJakVpVXRKX3hzQTJXZ0lYcGViY2JRaUdVRTJTRE1ZWUJDVnZxY25rME53?oc=5>

## RISKS

### NVIDIA (NVDA) Faces Governance Pressure, Is The 39% Undervaluation Case Still Intact?
- Summary: Governance pressure raises concerns about undervaluation case.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPRmlyTEFTaVZhTDZVcU1VU1VvcllWMy0xUWtsWHQ0VFR2U3JBelFFdmNibXJrODVROU1KUVQ3Q1dYV0QzMklTXzVnamR0bTQ2MFNDMENQdVMxcUZsM2hTSm5wU0E1ZlNySDEwSFE4bmxIOVQtZVFyb1ZtbjN0dlNVWll6V1cwRDVXVlNOZmhkTzRWTFM3bjlQZ3VhWXhHdHo2RHQ3WQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **15.23** | **12.80** | **13.84** | **103.20** | **3,403,919,917,056.00 USD** | **-24.51** |
| AMD | 102.80 | 11.54 | 70.22 | 44.70 | 796,252,045,312.00 USD | 123.73 |
| AVGO | 42.79 | 16.94 | 30.28 | 96.70 | 1,905,840,619,520.00 USD | 14.59 |
| INTC | N/A | 2.64 | 16.52 | 20.90 | 303,327,051,776.00 USD | 57.83 |

Peers fetched as_of: 2026-12-25; NVDA reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-25

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi4AFBVV95cUxPVGhqNm52WGJYN19keThUVHpsLU1QdW5JdWRLdmZrS2JLNkNHRWxyZ09sMW52aTZ6VVJUSUp3S0xKbzFXWGROWDNMcHBncXNOWnoyb2FiWGJGZGl3UnRhU05EWkppTzgtRkhKcXRraFRfNmpxYTFjd0FyQ2czaGx6MFRjY0c2d0s3V0R6cndfYXlBRFNxQlZOWURCcy1nNW9SMUZqd2R3RG5CTjJxY1h1OGJzZFFQMm9SbE10RG9zTnJSS0s4ZkplZHN3X1VDekZGN01iSFBrYjFFRklFT3RDRg?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOa3lsMEh0cVhCNnp3bnVhNi1ydTNDSjZZQUo0R2VNNzI2My1Za1VDMktwWVhpYlo2Ti1RVXY0dGItZzZROU5FNnByVnpnWlR5RXVSWW5Wamw5OF9ZU2dYRk9RUVB5VmdjRlF1LTdBNExDblJRdDNyMGpCeUlLOVJ0WHVEdXg3WUo1OVo3SlhTRS1VaG9Rcm1BeENSaWQ3dW5yby1oXw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxQcXpROEtLTmxyR0h2N3JDYVJlVTRHN09OcVIwM3h4TmVJOTYxdnlLUWRDS3d5WDRtS2w3MlNVVE4wV3BTZ3NDekhybjdPR01ZWlBQejFLTUExUkVONlRsMmxGWFBYNkpmVUxZNEFYVG1kczNleEFCaVBLLVBEaTdpcU80QkNJNHQ5bkY2WEJ4VG5NZnptU1ZOUGVycG9SdlBzQlU0aUhaVXRKTTFPdEotU3ZOYTdTS3RkSk01V1FQZlhlNkRLaXBkQWdsZzY1Z1lqNE5Rb3VR?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNUVh3aXZwLWIzZ0JIZW5OZXJzWkE3dkhncjZkS0x4c1ZOTG1jSGE4ZkNMYjdBMmt1QVhpbk12cUJ2ZGg2c1hkaV9hbVRCTjZCbmU0QlBVM3E5c1lqdno4b2p3WFZyUC15VlJCdEl6a0QtOWFNaWxHUWdvOVNYaW52UWxPWmVrSElvUlEwY1NlRC1VX0t6VnlYZldLdGViTm5qbmc2NQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNcnNfYkdvWldzdl9NV0wzQnZGb0tNdkQyNFNsYzgzZW5XSWRLV2trWjgtRFE3OXV4X1BkUk96amN6NkdGZl9lY3hxT1Qxdlp4aTVxR1hPcEpWV2Q5bDduZWJJbWRYaUdTN2FSTlB0SFRqcTQ5cmpSSkJfeWxpdG9TNXR2UFlkX1NCNUNIbDV5Umd6WGVpSTZrUEI4WmpLengya2JCdUJabUZYck5YVTE4RkJDSkZwU3c4WlpnXzdVNTMtdzdi?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOcEVqRXpOQ2NSeklfaGJTQ2xWVVdId2pxQjhzYVRieDBLWFRScTZqQ2RRc3llWlRRazgzRlQtRmRhMF9hN3RHU2FLNnBPQnhHbkd1WEFIMzZSLXR2UDB6OEpMd1FmUHFGaW45c3NIM3ZZT09xU0RkYlNETjAyRjNUT3RDUzAxcndyT1lIaVpQNXhTbkVCdUhXXw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPQ2YwOUE3aFRuZ1plVFMyU2g4OE1RbU14WG9TSGk4ZEZFdk11NlFNQm9rd0J5YnlDVDh3V0NPTDRMU2hoNlNHenRzTzd4T3BmN0xuZzM4cmY0Q2UwNjBOTkFMMjlXOU9Ec3lfSnR3RTJzN2RZUURRZGxZLUtfbloxWW5ZZDg3Y2o1UnhGSlQtbXlkOGM5THVSX0ZB?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOYURNSmdBT2NJU2UzUW9pdEFfc2tTWkpLanJYQlZ1WTdmdXNNejJfc1RjRWRjX0ktOFpiUjYxODdHbWg1S18ydmg4c0w0cFlRenlOQnZPbG9YeG56c0JlRldieWk0WVRZRGZCZURaVTRjdUVTczB0Y0sxbnE4cDNubkRoVEtzNk1tVEFuOWpGYVJjMDA?oc=5
- https://news.google.com/rss/articles/CBMi-gFBVV95cUxPUE56c3JSMUY1TjRBV1Y1SDJLemFVSzJjZks1N2Jhb1ZIeGdIdjVDdGt6TnRMOGxMQ2d5ZlBJQTJ6LW5qeXpWbmtFR0c1YnlqTk5KQjBvLWJ1bHlSY25JN3JmZHBQSmJnMnBlWHdTZ1FnSzVxMHJoQ0hOdXJCa1h5VmwzY3psajJielZUQmdXa1B2clYyZWxPclJGMWN0SDBOalhnUE9NX1djX1FNVlVrYVBCRVdUZXd3dDBjdkR4ZkRFaFE4WW1Rdm0tbmdXa0JJakVpVXRKX3hzQTJXZ0lYcGViY2JRaUdVRTJTRE1ZWUJDVnZxY25rME53?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPRmlyTEFTaVZhTDZVcU1VU1VvcllWMy0xUWtsWHQ0VFR2U3JBelFFdmNibXJrODVROU1KUVQ3Q1dYV0QzMklTXzVnamR0bTQ2MFNDMENQdVMxcUZsM2hTSm5wU0E1ZlNySDEwSFE4bmxIOVQtZVFyb1ZtbjN0dlNVWll6V1cwRDVXVlNOZmhkTzRWTFM3bjlQZ3VhWXhHdHo2RHQ3WQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
