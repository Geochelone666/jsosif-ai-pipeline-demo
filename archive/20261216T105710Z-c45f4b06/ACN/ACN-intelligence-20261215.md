# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:16:45.833380+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 4, 'ai': 6, 'unknown': 4, 'irrelevant': 6})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 11 named publishers; 0 exact duplicates; 20 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 233.9400 |
| Return 1D (%) | -2.0885 |
| Return 1W (%) | -5.6503 |
| Return 1M (%) | -6.6071 |
| Return YTD (%) | -10.2959 |
| Return 1Y (%) | -11.3728 |
| Annualized volatility (%) | 51.2978 |
| Beta vs SPY | 0.0002 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | -0.0022 |
| Downside deviation (rf=0, %) | 36.0298 |
| Sortino (rf=0) | -0.0031 |
| Historical VaR 95% (1D, %) | 4.7187 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | 0.0001 |
| Tracking error vs SPY (%) | 53.5685 |
| P/E (trailing) | 16.80 |
| P/B | 4.30 |
| EV/EBITDA | 10.20 |
| Revenue growth (%) | 6.20 |
| Forward P/E (estimate) | 14.36 |
| Gross margin (%) | 32.05 |
| Operating margin (%) | 16.42 |
| Return on equity (%) | 26.02 |
| Free cash flow yield (%) | 7.94 |
| MA50 | 237.4868 |
| Close vs MA50 (%) | -1.4935 |
| MA200 | 189.2481 |
| Close vs MA200 (%) | 23.6155 |
| RSI (14, Wilder) | 46.2838 |
| MACD (12,26) | 1.1206 |
| MACD signal (9) | 1.9596 |
| MACD histogram | -0.8389 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 233.9400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.0885 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.6503 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.6071 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -10.2959 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -11.3728 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.2978 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 36.0298 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0031 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7187 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0001 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 53.5685 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0002 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0022 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.3576 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0500 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4190 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.0250 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.9404 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.7979 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.2838 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8389 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.4935 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 23.6155 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture Stock: The Next Catalyst for ACN Is Only Days Away
- Summary: Accenture anticipates a catalyst event soon, potentially boosting stock.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQeXpVVjVxamFvNXVOd3ZoRE82RGZYdEZLcEZua0NDWVdHWjBIZVpVaGRpSDU5cUdwTTZxdHBmdEVSQURjcENLWTYyc2JXYnlFSzVyYlowUU41bkhzSFhyNW9ael9FWFBUTWxpZHFTYzEwcV90TEljZDd6UHlCd21pSS1QbERMQVpwLUpwOWh5R3hsYmFxSkR5UTFFS1dBWnc?oc=5>

## HEADWINDS

### Accenture PLC Stock (ACN) Moved Down by 3.21% on Dec 15: A Full Analysis
- Summary: Accenture PLC Stock (ACN) Moved Down by 3.21% on Dec 15: A Full Analysis
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNUGd6T2V5RFNvWC1lZ3VvLUFzYThnUllpZ3lFQTJlRjVQeTB4VHhQMDBNVUhnek1oVGhoNE5KdWlTZV9wcG5odnBBZlJsRDNxbVhWZFVSSlFRNWpzZlVGTVJJWmxqUFpINDRpNUNxRkQyalNTa3dvQTVSODNZOU5YVzM5aVlIQkJYaVE?oc=5>

### Accenture PLC Stock (ACN) Moved Down by 3.03% on Dec 14: Facts Behind the Movement
- Summary: Accenture PLC Stock (ACN) Moved Down by 3.03% on Dec 14: Facts Behind the Movement
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNRGNyaFRUbTVsYVJzcUwweG83bV9GWWdhclhMRjREM19zMU9lRjdpYlJoS3l5RG1JM1pYbW1rV2RocV9nZHZwSFJ0MFF4X0d0UE04TVZ2ajRiV1lFZ0ZfRTVRRUZKZjU0NkRMaHFaQjZLNGlPM1BhVVVtQ1FtejdZaHVJdFQwRmJhc0E?oc=5>

## CATALYSTS

### Accenture Acquires Cybersecurity Firm Indigo Consulting
- Summary: Accenture Acquires Cybersecurity Firm Indigo Consulting
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPZm5OUF9DSmtnS0pJb2RhdXhMWWtlS3huV3B0Zml2V2gzQ0JNR1MzSDdJR0ota3J6Tk9SaGgyRTJCR2t2UkNvaEE0MzBaNTBBT3E4RXpDWE1QRWJsWEFrWVRuN19ubHNlbk91d0Njd3lob0NfT3ZNRXE1aFFBQ3dBQXp3TjRZWk15OUVVbXpTa3JFOTNoUlFXV19fUGN6TzVNQ0gyNF9ESE5uUDdxeHc?oc=5>

### Accenture Q1 Earnings Preview: Waiting For AI To Move The Needle (NYSE:ACN)
- Summary: Accenture Q1 Earnings Preview: Waiting For AI To Move The Needle (NYSE:ACN)
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNZG9IVldOcml1RXlEOE5kQkIyS3RMV1pHWVZsdE1mdlRQUWhCZFF0T3NPQnFGd29uUDRrd1ZHN2E2MVhRcTJFcjNGdUFPbGRtaUVYdmdSUEpGZ3djQkRqRVFvX1Vmc043ZnNjYTh6ZzFESEs4R25wQmItdEdaZXBGYkZBdEREbTdmWWZSX1hsTGZIaEdOMGJQV3JtRUZ6SDd0THpxM0V0MA?oc=5>

### Accenture (ACN) Expected to Beat Earnings Estimates: Should You Buy?
- Summary: Accenture is projected to exceed earnings estimates, potentially boosting investor confidence.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQY0dORkRoVWIwV0I4OVpVX2Nycm9LSDd5V1VHblVKRTdFQi1fYTNZcUFxT2REUXJUUVp5Y3FTT0FFY1BmNGc1SGdGbUVXRkx4Ri1uM3g3VkRueGMza21fNHJYU2t2SmpEbzZ0RHJEYUhHUnJxVC1kaE9mOWRXajh4aUVKMWtwWFRTeFBIbUhuQlhVeTMwM0lVUVJZMFkzMDdqSFFN?oc=5>

### Implied Volatility Surging for Accenture Stock Options
- Summary: Accenture options see sharp rise in implied volatility, indicating heightened market uncertainty.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQYTZXbXpBMUg4RlNoNm9Idk1hdHJBMXBxUzhZRGl6WTRPeWdJNnFMaWdVNnZ2UWVkX0RjcWJLWDh6SlJGbGo5TXIyY2toWG5HeWRIWXF2WFdWcE8yMzkxSmcxZndGdUhySm5hVVIxTEJJQS02blZQRkg5OXU3QU9zb1k2Z0stdDNtbXlER0JuN3JRY25iOWhFSFd0N0ZPa29uUnFCRUxwZmR3Zk5CbVRv?oc=5>

### Accenture Stock Forecast: Can AI Demand Rescue ACN Ahead of Q4 Earnings?
- Summary: Forecasting AI demand may lift ACN before Q4 earnings.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPRXViN0R6OV9wUWVfYzVtdUlNVjcyeU8zNGZ0enBUY3BvbXhlTUVtaW9wNEZJeU1VZm5JOVFkQWVvU2V2VmFzSWtaekNZMUJIUW5QdzlsSkZsQ1ROc1E3TEtSVTRCcWN2bVJZVHVHZmVEeTg5WGNzdmFjVFREYVZfMk54VVVPODBLdG8tX0s3Tjh1bGVEWjNXUmJUc2pWdGtpUk52SUF4SFp0cGpWaUk4V1gwV2lvQ0FZTUVLRDVyVGhldw?oc=5>

## RISKS

### Accenture Finds Gaps in AI Cybersecurity at Large Companies
- Summary: Identified AI cybersecurity gaps could pose risks.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNYmtUaU9RcEMwZG54VTJMQnE4VzJoOU1IbVN4c0NDUlN4c3Z0NWlCajhLRXZ3Z2hRWW1EWk0zMThld1l5Y2VTdGhZX3NyX0hWa2d0N2hRallfWm1acE1oaFpSd3U5b3BocHU5c2Q1TDFSSVdWWHV4V29Kc1FpRU5fTFNqd0NvUVpMZHVuQy1xUS1wbmw1S3MyNFdpSHFuVUNqRTlJazdZUmt4RnFSSU95d21GUUJ5aVZkTWFv?oc=5>

### Accenture in focus as Wedbush weighs in on upcoming Q1 results (ACN:NYSE)
- Summary: Analyst review of upcoming Q1 results.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPNUJUTFRnT3k1Vi1ieUgtcWNHSXQtUktYSjRJenY1bzFSNklYWDNKTnAwTFc4c1FPWF8tUFFZVUkwVktuTXVYYWxiR3lBWHoxblJPVnVpN1hpQkFMNUtHV0FHQmRrQTBEYjc1anJxUU9JRE9iZzNQZENLS0hnbWNZbWZabWQ3VU52WEpVeXNIMkVTYllwWUdCWmhnbEtIVEhvaVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **16.80** | **4.30** | **10.20** | **6.20** | **134,558,179,328.00 USD** | **-11.37** |
| IBM | 22.67 | 7.06 | 18.50 | 4.70 | 251,061,911,552.00 USD | -10.05 |
| CTSH | 11.09 | 1.80 | 6.59 | 4.60 | 26,468,671,488.00 USD | -26.12 |
| INFY | 15.04 | 9.78 | 20.02 | 1.40 | 50,552,238,080.00 USD | -27.20 |

Peers fetched as_of: 2026-12-15; ACN reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-01
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-16
- Revenue (latest available single quarter): 18,679,110,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- Net income (latest available single quarter): 1,991,267,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000049/acn-20260831.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxQeXpVVjVxamFvNXVOd3ZoRE82RGZYdEZLcEZua0NDWVdHWjBIZVpVaGRpSDU5cUdwTTZxdHBmdEVSQURjcENLWTYyc2JXYnlFSzVyYlowUU41bkhzSFhyNW9ael9FWFBUTWxpZHFTYzEwcV90TEljZDd6UHlCd21pSS1QbERMQVpwLUpwOWh5R3hsYmFxSkR5UTFFS1dBWnc?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNUGd6T2V5RFNvWC1lZ3VvLUFzYThnUllpZ3lFQTJlRjVQeTB4VHhQMDBNVUhnek1oVGhoNE5KdWlTZV9wcG5odnBBZlJsRDNxbVhWZFVSSlFRNWpzZlVGTVJJWmxqUFpINDRpNUNxRkQyalNTa3dvQTVSODNZOU5YVzM5aVlIQkJYaVE?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNRGNyaFRUbTVsYVJzcUwweG83bV9GWWdhclhMRjREM19zMU9lRjdpYlJoS3l5RG1JM1pYbW1rV2RocV9nZHZwSFJ0MFF4X0d0UE04TVZ2ajRiV1lFZ0ZfRTVRRUZKZjU0NkRMaHFaQjZLNGlPM1BhVVVtQ1FtejdZaHVJdFQwRmJhc0E?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPZm5OUF9DSmtnS0pJb2RhdXhMWWtlS3huV3B0Zml2V2gzQ0JNR1MzSDdJR0ota3J6Tk9SaGgyRTJCR2t2UkNvaEE0MzBaNTBBT3E4RXpDWE1QRWJsWEFrWVRuN19ubHNlbk91d0Njd3lob0NfT3ZNRXE1aFFBQ3dBQXp3TjRZWk15OUVVbXpTa3JFOTNoUlFXV19fUGN6TzVNQ0gyNF9ESE5uUDdxeHc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNZG9IVldOcml1RXlEOE5kQkIyS3RMV1pHWVZsdE1mdlRQUWhCZFF0T3NPQnFGd29uUDRrd1ZHN2E2MVhRcTJFcjNGdUFPbGRtaUVYdmdSUEpGZ3djQkRqRVFvX1Vmc043ZnNjYTh6ZzFESEs4R25wQmItdEdaZXBGYkZBdEREbTdmWWZSX1hsTGZIaEdOMGJQV3JtRUZ6SDd0THpxM0V0MA?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQY0dORkRoVWIwV0I4OVpVX2Nycm9LSDd5V1VHblVKRTdFQi1fYTNZcUFxT2REUXJUUVp5Y3FTT0FFY1BmNGc1SGdGbUVXRkx4Ri1uM3g3VkRueGMza21fNHJYU2t2SmpEbzZ0RHJEYUhHUnJxVC1kaE9mOWRXajh4aUVKMWtwWFRTeFBIbUhuQlhVeTMwM0lVUVJZMFkzMDdqSFFN?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQYTZXbXpBMUg4RlNoNm9Idk1hdHJBMXBxUzhZRGl6WTRPeWdJNnFMaWdVNnZ2UWVkX0RjcWJLWDh6SlJGbGo5TXIyY2toWG5HeWRIWXF2WFdWcE8yMzkxSmcxZndGdUhySm5hVVIxTEJJQS02blZQRkg5OXU3QU9zb1k2Z0stdDNtbXlER0JuN3JRY25iOWhFSFd0N0ZPa29uUnFCRUxwZmR3Zk5CbVRv?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPRXViN0R6OV9wUWVfYzVtdUlNVjcyeU8zNGZ0enBUY3BvbXhlTUVtaW9wNEZJeU1VZm5JOVFkQWVvU2V2VmFzSWtaekNZMUJIUW5QdzlsSkZsQ1ROc1E3TEtSVTRCcWN2bVJZVHVHZmVEeTg5WGNzdmFjVFREYVZfMk54VVVPODBLdG8tX0s3Tjh1bGVEWjNXUmJUc2pWdGtpUk52SUF4SFp0cGpWaUk4V1gwV2lvQ0FZTUVLRDVyVGhldw?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNYmtUaU9RcEMwZG54VTJMQnE4VzJoOU1IbVN4c0NDUlN4c3Z0NWlCajhLRXZ3Z2hRWW1EWk0zMThld1l5Y2VTdGhZX3NyX0hWa2d0N2hRallfWm1acE1oaFpSd3U5b3BocHU5c2Q1TDFSSVdWWHV4V29Kc1FpRU5fTFNqd0NvUVpMZHVuQy1xUS1wbmw1S3MyNFdpSHFuVUNqRTlJazdZUmt4RnFSSU95d21GUUJ5aVZkTWFv?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPNUJUTFRnT3k1Vi1ieUgtcWNHSXQtUktYSjRJenY1bzFSNklYWDNKTnAwTFc4c1FPWF8tUFFZVUkwVktuTXVYYWxiR3lBWHoxblJPVnVpN1hpQkFMNUtHV0FHQmRrQTBEYjc1anJxUU9JRE9iZzNQZENLS0hnbWNZbWZabWQ3VU52WEpVeXNIMkVTYllwWUdCWmhnbEtIVEhvaVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
