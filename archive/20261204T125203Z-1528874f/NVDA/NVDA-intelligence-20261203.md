# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:09:34.760749+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 11, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 8 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 39.13%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 150.5700 |
| Return 1D (%) | -0.7580 |
| Return 1W (%) | 1.0118 |
| Return 1M (%) | -27.0353 |
| Return YTD (%) | -18.9472 |
| Return 1Y (%) | -15.8238 |
| Annualized volatility (%) | 52.3791 |
| Beta vs SPY | 2.4247 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.0830 |
| Downside deviation (rf=0, %) | 32.0792 |
| Sortino (rf=0) | -0.1355 |
| Historical VaR 95% (1D, %) | 4.3052 |
| Historical ES 95% (1D, %) | 5.9994 |
| Correlation vs SPY | 0.6950 |
| Tracking error vs SPY (%) | 43.3118 |
| P/E (trailing) | 16.30 |
| P/B | 13.61 |
| EV/EBITDA | 14.68 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 9.07 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.73 |
| MA50 | 196.1232 |
| Close vs MA50 (%) | -23.2268 |
| MA200 | 201.4582 |
| Close vs MA200 (%) | -25.2599 |
| RSI (14, Wilder) | 39.3055 |
| MACD (12,26) | -13.1625 |
| MACD signal (9) | -14.9207 |
| MACD histogram | 1.7582 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 150.5700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7580 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.0118 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -27.0353 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -18.9472 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -15.8238 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 52.3791 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.0792 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1355 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3052 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9994 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6950 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.3118 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4247 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0830 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.0676 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.7296 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.2955 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.3055 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.7582 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -23.2268 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -25.2599 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia (NASDAQ: NVDA) stock price forecast after Jensen Huang’s Senate hearing
- Summary: Forecast of NVDA price following Senate hearing, suggesting potential upside.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQOG1jM3B2YUEydGVCVVhQSE1IVTdzNUphdURWOTl1VWJLZjVEalpMME1XSDhIVUFtTWdsck1ZT1Y1MGNFTG5lb2UyNnpjTm5YT2VJMWZIQVhXbkt4X1NNRU5Ja0I0YkNmZUNrWTNIcGpUUDFia21OaWg5SjR3REdIWTZVZFpRbDdkTmc?oc=5>

### SpaceX and Nvidia Are Co-Developing a Supercomputer -- Here's Why That Should Excite Investors
- Summary: Nvidia partners with SpaceX to build a supercomputer, expanding its AI and HPC capabilities.
- Date: 2026-12-03 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQcC1JSjREdzNZYWJnRUczTVZUbVBxeGRnYXVLOVpLMFhBcTdDemt4MzY5Q3FlNDNMcmFtbjF3NXRLenBTMTlMcEZaY0lUQi1vcTRpSFpBTlNYWWphZFJkNGx2bFk2Z3ZTNElVOTNpVmRlQVA2cUp0WDFabGhTTHBFRWs2cGhhSThxal92ZGFaSnhvZjNLdXlSNE9QZUk5cGZacFVpNkJnN0ZrQQ?oc=5>

### NVIDIA's (NVDA Stock) $500 Billion AI Expansion Puts Energy Demand and Emissions in Focus
- Summary: NVIDIA plans a $500B AI expansion, raising energy demand and emissions concerns.
- Date: 2026-12-03 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQZzIwTFRHcUpzTk5EMDl0YjZaaXZXYnphOHdkN08yYXBsN2wxOWhwRDdvYUhmQ1JzVlV3SUNmVkdTYldPY2ZhNWh5TGpldDRYN2xBdXkwdHFNSEVlRFQtck1FOXdDS3VPbE1DNjBOOFRPTldHek1sMDZEVFM5cUdRVkhoT2R5OGF0RU04cVN4QUp4a0hWOWFLVw?oc=5>

## HEADWINDS

### Nvidia (NVDA) Stock Fell Again — and It's Fallen by 34% Over the Past 3 Months. Is It Finally a Bargain?
- Summary: Nvidia (NVDA) Stock Fell Again — and It's Fallen by 34% Over the Past 3 Months. Is It Finally a Bargain?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPTmk4dUkzdzhiRWlXSDRwMFI4ZDJBS3p0Tkg1MzNmaWJVeW5KcFFOQW1kVDJDRy1tUWc0V3RrRTJMazd1WjBJQS03TEs2eW9qMTJFczBJdVh0aHJ0X1FMZGxxOTNGS0c0cnMwbzdWTlF3N2tuX0tkSzlJdkFaZ0ZzMDhJVzR6NF9TcWJlM0prV1g5RUxQd1BRZA?oc=5>

### Nvidia stock falls ahead of Jensen Huang's testimony before Congress
- Summary: Nvidia stock falls ahead of Jensen Huang's testimony before Congress
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOMkhYN1p4ZEVZM1dySWE4LTMxMV9LcC1HTVlHRTg4LUVtOEZpR0VNLVR0OGVmVHh2SFNpbFJHcnh2NzJJeW04LTVKOElIdWZwd3VEYzFRYzJaYkNrWkN6SUtpbkxWc2V1cktkNlp5T1RIbGpUdnkybkJRNF8zd2ZMNHBkQ2RtZzBxazRUWnFKc0dCcTdaVkM0ckNocUg4NFh5QkZkRkllRkFPZXNmbzlmYlRwUXJKSFE1dXpubGhLeXB4UQ?oc=5>

### Nvidia Falls As Jensen Huang Makes Surprise Appearance At Event
- Summary: Stock dropped following CEO's unexpected event appearance.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNMkxaemZ0dnBTRHNMN25fbTJXZGFPSy1ONHVvTG95T2h1ZDAwd1BoLWx2UmQ3djZ0bUpkNHlNZU1obG1sRWo1ZWxvOVNtVUxwYmE4QVphQnpXNld4ZTdZb2FSaHVGQ0xRdXpBTGF5RkxnQVVSY1N3T1cxdm1iVjEzSGVhQVpLZkxuOVlrbG9nM2g4MmhPOFNoSUZqMDhQSFVoQWc?oc=5>

### Jensen Huang Says He "Did Not See Clearly Enough." Is Nvidia Stock Still a Buy?
- Summary: CEO’s admission of unclear vision, indicating possible performance concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOU043ODNCckNQX3dVbnlXcVNCU21QcUxFZTJwWDlBcjRfY1VMa3BoZUxwcGNULVlfNXBMTjlqeUxPRktvZzFFeDA1dlJYUXFrb1dvUVJMdDhJSEMzYnM2VTFxR1RIbnlZREVkVUhtMzNJWlV2UF8tWVUyUEVTbXFYZFN1YVlWUlFzc2hmYkd6enR1QmZOc29LcE9FZF80TkVPcHcwU3ZmY1NpNk8xYVlRb2pMYUkzNzdLQkE?oc=5>

## CATALYSTS

### Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Summary: Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5>

### NVDA Stock Alert: What to Know as Nvidia Places New Compliance Chief Under Jensen Huang
- Summary: NVIDIA appoints a new compliance chief under CEO Jensen Huang.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQbXBVLTNKZnpzcVR4UG9fdzR5aG1BdXJJYkt2aVY2NFhFZ0pzQjlUS3RvOExQRXNZUko2QmNtMkJUVDFtVDllN2ZCQ2FwMW0tdWdoVmxULVh4LXJITGlrak1ka2g5R21uSGNzLUlVMExWbFFmZWxEXzJSc1BSUThYVklWMF9PejNlN01kcnB4RHJiRWZYMjNaNA?oc=5>

### Nvidia at $145 or Alphabet at $285: Which AI Stock Could Turn $1,000 Into More Money by 2036?
- Summary: Comparison of AI stocks, potential long-term upside for Nvidia.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxOS2V2Y0N3TWVjSFVnbHBSMnFDY2RHZnBjRGV6OEpzRkRydHRGckIyTW8tMFlmRzJDSEJ4bFRTY0d5T3hFbDVMRkMzWVc1R0lVZHp0YndrMU5mTGdXaDlzV0FTdzQ2dUtNM1Q4Ry1XOVFWdHNUYkVZb292VmxLeEhMZVJCNy1oWmpZb2U0R3duSnlGVlF3andHTnBWNW5abFFuWUhjc2hxMWFlZDRFMG9sU0RiT29iZWhRczBJMndJV09TemVZUEJIUC1WbDNUYTNRT05BQnVGVQ?oc=5>

### Trump Is Serious About a U.S. Government Stake in Nvidia. Earnings Are Still Driving NVDA Stock for Now, Not Washington.
- Summary: Possible government stake, but earnings remain primary driver.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxOTEtYdmxrQWpsa3FSYy1aYS1kVXkxbVQ0SUtfdjZkdTkwb19kQlhRcEhIWGZmRXJLOUF4M0swSi0xWDlqQlFxcnpaMFpITXpTOU5pTUVDaHdzaDNlX0N0SllvcjJqZFhxZGt5bUpvcU50VFA4NmNHVDFIcXVfNUhERUxCc2doNkpZMnNzMmNSZlJKRVlYd2dhanJRSlQ0RUFHcnJvV0czeTVXekJOd2JKb3g3Wks1ZlltdEhEUmZOZFUwcVpZdFd5eEZtbllhbE5BTkZUVFNrRlhMSjZfSHRCYzNERlY2RWRDNkVqUXNZUTluUQ?oc=5>

### NVIDIA Is Testing the $150 Floor. Could NVDA Stock Break Below the 52-Week Low of $124.50?
- Summary: Stock approaching support level, potential downside risk.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQQnV4Vk1OLTBfLWQzbnVnWnlrN2pyLTJvYkI2SUtjS0hCdG5IQ2Fwb1JuZk5PWGRBUnpPVFpsTnQxTUZVR0h6cUdTTnk5c0FncWJMWVRta2p0SHlUSjhaNjFGOHVfRlREWm90d0pFcW9VRjdBTFVLQi02a1F2eWNPa0RuaHh2S2NsTzhkbXk1WDduRWliUnFlSFFEQQ?oc=5>

### Jensen Huang Is Back. Nvidia’s (NVDA) Bull Case Remains
- Summary: CEO return reinforces bullish outlook.
- Date: 2026-11-27 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPNlZGTzVZUW5pNEFCczVoQjZCY1YxNzJqMU5VZE1HT1R3TnZkY0ZpUnl6d1RZd0xUTWdJakpYMDBPZUx1eGNFN3RpakgwY2tiVDdoWS1Ud1pVVS1KY3NLZFRLV1ZoVTZmZV9UWG9YaHJBLW9MY09kMFp4Qk1LLWFGdERCMkp1cndRMGRPVWlBZzVMT2NFdUNxSVhn?oc=5>

### Nvidia Reportedly Rolls Out Fast-Vesting Stock Grants To Prevent Talent Drain Amid Huang Scandal
- Summary: Nvidia introduces fast-vesting stock grants to retain talent amid leadership scandal.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOTHRaSmZIWExNSlg0cEl5TXFwc0VjMlZHQ0MzUS05MFlvQ1JZb3BoNy1pXzdRQ1owMXpGclM4aDhGSVJ5aGJfOHRZdHBVd2FjRGpBdlI4dkRKTGFtQUNITVgxVWRuOVFLcGlha3dGZnhsRGx1TXBMdXhPcGF1X3lpRG1xTEw4WHpFTE5JVFdUbko3MkhidmNFT1dBc1dpSVpmQkFr?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **16.30** | **13.61** | **14.68** | **103.20** | **3,635,813,810,176.00 USD** | **-15.82** |
| AMD | 104.79 | 11.76 | 71.59 | 44.70 | 811,693,834,240.00 USD | 125.38 |
| AVGO | 41.71 | 16.48 | 32.11 | 85.50 | 1,642,510,548,992.00 USD | -8.93 |
| INTC | N/A | 2.91 | 18.18 | 20.90 | 335,163,883,520.00 USD | 44.10 |

Peers fetched as_of: 2026-12-03; NVDA reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-08-26
- Revenue (latest available single quarter): 96,221,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 59,688,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiigFBVV95cUxQOG1jM3B2YUEydGVCVVhQSE1IVTdzNUphdURWOTl1VWJLZjVEalpMME1XSDhIVUFtTWdsck1ZT1Y1MGNFTG5lb2UyNnpjTm5YT2VJMWZIQVhXbkt4X1NNRU5Ja0I0YkNmZUNrWTNIcGpUUDFia21OaWg5SjR3REdIWTZVZFpRbDdkTmc?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQcC1JSjREdzNZYWJnRUczTVZUbVBxeGRnYXVLOVpLMFhBcTdDemt4MzY5Q3FlNDNMcmFtbjF3NXRLenBTMTlMcEZaY0lUQi1vcTRpSFpBTlNYWWphZFJkNGx2bFk2Z3ZTNElVOTNpVmRlQVA2cUp0WDFabGhTTHBFRWs2cGhhSThxal92ZGFaSnhvZjNLdXlSNE9QZUk5cGZacFVpNkJnN0ZrQQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQZzIwTFRHcUpzTk5EMDl0YjZaaXZXYnphOHdkN08yYXBsN2wxOWhwRDdvYUhmQ1JzVlV3SUNmVkdTYldPY2ZhNWh5TGpldDRYN2xBdXkwdHFNSEVlRFQtck1FOXdDS3VPbE1DNjBOOFRPTldHek1sMDZEVFM5cUdRVkhoT2R5OGF0RU04cVN4QUp4a0hWOWFLVw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPTmk4dUkzdzhiRWlXSDRwMFI4ZDJBS3p0Tkg1MzNmaWJVeW5KcFFOQW1kVDJDRy1tUWc0V3RrRTJMazd1WjBJQS03TEs2eW9qMTJFczBJdVh0aHJ0X1FMZGxxOTNGS0c0cnMwbzdWTlF3N2tuX0tkSzlJdkFaZ0ZzMDhJVzR6NF9TcWJlM0prV1g5RUxQd1BRZA?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOdzNuQ0RKUVlRSGw4YThkUExYS0drWUtLRlQ2V29WV3kxX1NqUmFkQ1ZlRWFoVGF6Q2tqU2lGcG1uUEIyUmV2U0pyNVdXc0hiZGVtNzR0Nzk4aXRsV01ieGpGTng0azBQTkcwaFl2QkV3UVdsX1NZOWY3NUlOdlJRaURvR0VDdTRRcWJnMENBY01KVG1MOUV0bC1FOWxNTEVZZnVjOW81UjU0LV9iZGxGSUpTNTU4RGg4V01LSHc1UHdHR1dZVHkyMVpGQ0c0cW9STXp3a3FUQQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOMkhYN1p4ZEVZM1dySWE4LTMxMV9LcC1HTVlHRTg4LUVtOEZpR0VNLVR0OGVmVHh2SFNpbFJHcnh2NzJJeW04LTVKOElIdWZwd3VEYzFRYzJaYkNrWkN6SUtpbkxWc2V1cktkNlp5T1RIbGpUdnkybkJRNF8zd2ZMNHBkQ2RtZzBxazRUWnFKc0dCcTdaVkM0ckNocUg4NFh5QkZkRkllRkFPZXNmbzlmYlRwUXJKSFE1dXpubGhLeXB4UQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNMkxaemZ0dnBTRHNMN25fbTJXZGFPSy1ONHVvTG95T2h1ZDAwd1BoLWx2UmQ3djZ0bUpkNHlNZU1obG1sRWo1ZWxvOVNtVUxwYmE4QVphQnpXNld4ZTdZb2FSaHVGQ0xRdXpBTGF5RkxnQVVSY1N3T1cxdm1iVjEzSGVhQVpLZkxuOVlrbG9nM2g4MmhPOFNoSUZqMDhQSFVoQWc?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOU043ODNCckNQX3dVbnlXcVNCU21QcUxFZTJwWDlBcjRfY1VMa3BoZUxwcGNULVlfNXBMTjlqeUxPRktvZzFFeDA1dlJYUXFrb1dvUVJMdDhJSEMzYnM2VTFxR1RIbnlZREVkVUhtMzNJWlV2UF8tWVUyUEVTbXFYZFN1YVlWUlFzc2hmYkd6enR1QmZOc29LcE9FZF80TkVPcHcwU3ZmY1NpNk8xYVlRb2pMYUkzNzdLQkE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQbXBVLTNKZnpzcVR4UG9fdzR5aG1BdXJJYkt2aVY2NFhFZ0pzQjlUS3RvOExQRXNZUko2QmNtMkJUVDFtVDllN2ZCQ2FwMW0tdWdoVmxULVh4LXJITGlrak1ka2g5R21uSGNzLUlVMExWbFFmZWxEXzJSc1BSUThYVklWMF9PejNlN01kcnB4RHJiRWZYMjNaNA?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOS2V2Y0N3TWVjSFVnbHBSMnFDY2RHZnBjRGV6OEpzRkRydHRGckIyTW8tMFlmRzJDSEJ4bFRTY0d5T3hFbDVMRkMzWVc1R0lVZHp0YndrMU5mTGdXaDlzV0FTdzQ2dUtNM1Q4Ry1XOVFWdHNUYkVZb292VmxLeEhMZVJCNy1oWmpZb2U0R3duSnlGVlF3andHTnBWNW5abFFuWUhjc2hxMWFlZDRFMG9sU0RiT29iZWhRczBJMndJV09TemVZUEJIUC1WbDNUYTNRT05BQnVGVQ?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxOTEtYdmxrQWpsa3FSYy1aYS1kVXkxbVQ0SUtfdjZkdTkwb19kQlhRcEhIWGZmRXJLOUF4M0swSi0xWDlqQlFxcnpaMFpITXpTOU5pTUVDaHdzaDNlX0N0SllvcjJqZFhxZGt5bUpvcU50VFA4NmNHVDFIcXVfNUhERUxCc2doNkpZMnNzMmNSZlJKRVlYd2dhanJRSlQ0RUFHcnJvV0czeTVXekJOd2JKb3g3Wks1ZlltdEhEUmZOZFUwcVpZdFd5eEZtbllhbE5BTkZUVFNrRlhMSjZfSHRCYzNERlY2RWRDNkVqUXNZUTluUQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQQnV4Vk1OLTBfLWQzbnVnWnlrN2pyLTJvYkI2SUtjS0hCdG5IQ2Fwb1JuZk5PWGRBUnpPVFpsTnQxTUZVR0h6cUdTTnk5c0FncWJMWVRta2p0SHlUSjhaNjFGOHVfRlREWm90d0pFcW9VRjdBTFVLQi02a1F2eWNPa0RuaHh2S2NsTzhkbXk1WDduRWliUnFlSFFEQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPNlZGTzVZUW5pNEFCczVoQjZCY1YxNzJqMU5VZE1HT1R3TnZkY0ZpUnl6d1RZd0xUTWdJakpYMDBPZUx1eGNFN3RpakgwY2tiVDdoWS1Ud1pVVS1KY3NLZFRLV1ZoVTZmZV9UWG9YaHJBLW9MY09kMFp4Qk1LLWFGdERCMkp1cndRMGRPVWlBZzVMT2NFdUNxSVhn?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOTHRaSmZIWExNSlg0cEl5TXFwc0VjMlZHQ0MzUS05MFlvQ1JZb3BoNy1pXzdRQ1owMXpGclM4aDhGSVJ5aGJfOHRZdHBVd2FjRGpBdlI4dkRKTGFtQUNITVgxVWRuOVFLcGlha3dGZnhsRGx1TXBMdXhPcGF1X3lpRG1xTEw4WHpFTE5JVFdUbko3MkhidmNFT1dBc1dpSVpmQkFr?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
