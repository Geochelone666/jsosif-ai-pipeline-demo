# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:34:03.756085+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 2, 'ai': 8, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261213T113407Z-96ab3a02/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 15 named publishers; 0 exact duplicates; 20 HTTPS source links; largest publisher share 15.0%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 238.9300 |
| Return 1D (%) | -0.4666 |
| Return 1W (%) | -6.8971 |
| Return 1M (%) | -5.8070 |
| Return YTD (%) | -8.3825 |
| Return 1Y (%) | -9.0839 |
| Annualized volatility (%) | 51.1663 |
| Beta vs SPY | -0.0127 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | 0.0698 |
| Downside deviation (rf=0, %) | 35.8970 |
| Sortino (rf=0) | 0.0995 |
| Historical VaR 95% (1D, %) | 4.7185 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0038 |
| Tracking error vs SPY (%) | 53.4905 |
| P/E (trailing) | 17.62 |
| P/B | 4.51 |
| EV/EBITDA | 10.69 |
| Revenue growth (%) | 6.20 |
| Forward P/E (estimate) | 15.06 |
| Gross margin (%) | 32.05 |
| Operating margin (%) | 16.42 |
| Return on equity (%) | 26.02 |
| Free cash flow yield (%) | 7.57 |
| MA50 | 236.7544 |
| Close vs MA50 (%) | 0.9189 |
| MA200 | 189.0928 |
| Close vs MA200 (%) | 26.3560 |
| RSI (14, Wilder) | 49.2074 |
| MACD (12,26) | 1.9361 |
| MACD signal (9) | 2.1693 |
| MACD histogram | -0.2332 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 238.9300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4666 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.8971 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.8070 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.3825 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -9.0839 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.1663 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 35.8970 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0995 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7185 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0038 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 53.4905 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0127 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0698 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.0604 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0500 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4190 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.0250 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.5699 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.6202 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.2074 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2332 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.9189 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 26.3560 -> Clearly above the moving-average trend level.

## TAILWINDS

### How Much Upside Is Left In Accenture Stock?
- Summary: Analysts discuss potential upside for Accenture shares.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNdUZ6SzIwd05uMXZLXzVqelJTVDlYWXdFOG5IeGVIN0RRN0FhZXVPVGFiUkJ5QVpTdHhhaVRRNmVrNG94bHlYT2hwOVJEQklxajJ1S3hUSHpybTN1WmJJQU9oOHlXd1hEYkVHSmxMSUpSakVZdndHQnc1dEpkY2QtMUFmRUJnZGI0bkpWU0p0UXhURHl2MXBmTGxWSmRLQUhSbDJLSg?oc=5>

### Accenture Stock Forecast: Can AI Demand Rescue ACN Ahead of Q4 Earnings?
- Summary: Analysts question if AI demand will lift Accenture’s Q4 earnings, potentially boosting stock price.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPRXViN0R6OV9wUWVfYzVtdUlNVjcyeU8zNGZ0enBUY3BvbXhlTUVtaW9wNEZJeU1VZm5JOVFkQWVvU2V2VmFzSWtaekNZMUJIUW5QdzlsSkZsQ1ROc1E3TEtSVTRCcWN2bVJZVHVHZmVEeTg5WGNzdmFjVFREYVZfMk54VVVPODBLdG8tX0s3Tjh1bGVEWjNXUmJUc2pWdGtpUk52SUF4SFp0cGpWaUk4V1gwV2lvQ0FZTUVLRDVyVGhldw?oc=5>

## HEADWINDS

### Accenture stock slips after Americas CEO fired for policy breach
- Summary: Accenture stock slips after Americas CEO fired for policy breach
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXh3TEY0WmpGYXhiNzlBb2FuaHN1eTZqeGpadHJjOUg0MEJSVmd2dTFoZmdfQmhMSmVEUXp4QkdQODhNaFVfQ1RsQzk0ZS1LQWVfeFVfelh4d2xoTDlGNWxSVHVxVDc2d1hZTTRqekZBRXlfZ1FIWkxnZ2FTMGtFZ0hVQ0N6VkI1M2FDT0Z2V2VUZ2U4eFMzRnI0RWhTSHktNjB5MUhyTEN6MWFiZ3VpVEliUHVlN2tJc1kzUEhXb1F0cEFE?oc=5>

### What's Going On With Accenture Stock Monday? (UPDATED)
- Summary: Uncertainty surrounding Accenture stock on Monday.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNY0xIdE9MejI4U2tpWjdDN2FxcTJ1SzFaMkhRcDU1cE5iSnBWbFhNLUFFWlJneGdmcnU3bEw1Tm1sMllrSnJ6ME03QnpMNzRKU1hwN1pfRXh5NlYwVlBfeTVjcGtLdDE1dVFZOFhUZEJIMUlzbmo3QUpWSnFwU1M2SWhheGNpeXR0SWJUVlEtZ3FRMmdfQzhUWDVsazZQZw?oc=5>

## CATALYSTS

### Accenture Q1 Earnings Preview: Waiting For AI To Move The Needle (NYSE:ACN)
- Summary: Accenture Q1 Earnings Preview: Waiting For AI To Move The Needle (NYSE:ACN)
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNZG9IVldOcml1RXlEOE5kQkIyS3RMV1pHWVZsdE1mdlRQUWhCZFF0T3NPQnFGd29uUDRrd1ZHN2E2MVhRcTJFcjNGdUFPbGRtaUVYdmdSUEpGZ3djQkRqRVFvX1Vmc043ZnNjYTh6ZzFESEs4R25wQmItdEdaZXBGYkZBdEREbTdmWWZSX1hsTGZIaEdOMGJQV3JtRUZ6SDd0THpxM0V0MA?oc=5>

### Implied Volatility Surging for Accenture Stock Options
- Summary: Accenture options see sharp rise in implied volatility, indicating heightened market uncertainty.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQYTZXbXpBMUg4RlNoNm9Idk1hdHJBMXBxUzhZRGl6WTRPeWdJNnFMaWdVNnZ2UWVkX0RjcWJLWDh6SlJGbGo5TXIyY2toWG5HeWRIWXF2WFdWcE8yMzkxSmcxZndGdUhySm5hVVIxTEJJQS02blZQRkg5OXU3QU9zb1k2Z0stdDNtbXlER0JuN3JRY25iOWhFSFd0N0ZPa29uUnFCRUxwZmR3Zk5CbVRv?oc=5>

### Accenture Stock Forecast Before Dec 17 Earnings: Can ACN Hold $231.56?
- Summary: Analysts forecast Accenture's stock could reach $231.56 before the Dec 17 earnings release.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9gFBVV95cUxOSXJYQmluRGMwUC1MUWludGRfeXNwUXRYSWxseWljc2U3SklEUDZrN2tsVjJhdVdtcXBhRW4waFJ2UXZuNldxX2xHODF5NVpaOUJtUVVzRFBKOUtvWWctZ3VBbkFqTzctVWhIWTN6cmpoaWFHSnVncFpDU0hTWWdPcFBId3hNZkNFTU5lbXViR2ozRUUxOEVDNDMtVG1FNzBxT2FINnBfYXJaVXotdmlkR1NWd0NpaUNYR0t6QmRaRm55SzdhbUdnTHhQWHVsTlNqbnEtcnZ2MkdVcHdtdk1iTFRibzh3UUdMT1BFc05qcTJRb0tQZVE?oc=5>

### Accenture (ACN) Expected to Beat Earnings Estimates: Should You Buy?
- Summary: Accenture is projected to exceed earnings estimates, potentially boosting investor confidence.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQY0dORkRoVWIwV0I4OVpVX2Nycm9LSDd5V1VHblVKRTdFQi1fYTNZcUFxT2REUXJUUVp5Y3FTT0FFY1BmNGc1SGdGbUVXRkx4Ri1uM3g3VkRueGMza21fNHJYU2t2SmpEbzZ0RHJEYUhHUnJxVC1kaE9mOWRXajh4aUVKMWtwWFRTeFBIbUhuQlhVeTMwM0lVUVJZMFkzMDdqSFFN?oc=5>

## RISKS

### Accenture in focus as Wedbush weighs in on upcoming Q1 results (ACN:NYSE)
- Summary: Analyst review of upcoming Q1 results.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPNUJUTFRnT3k1Vi1ieUgtcWNHSXQtUktYSjRJenY1bzFSNklYWDNKTnAwTFc4c1FPWF8tUFFZVUkwVktuTXVYYWxiR3lBWHoxblJPVnVpN1hpQkFMNUtHV0FHQmRrQTBEYjc1anJxUU9JRE9iZzNQZENLS0hnbWNZbWZabWQ3VU52WEpVeXNIMkVTYllwWUdCWmhnbEtIVEhvaVE?oc=5>

### Analysts Have Conflicting Sentiments on These Technology Companies: Accenture (ACN) and Oracle (ORCL)
- Summary: Analysts hold mixed views on Accenture, creating uncertainty for investors.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiAJBVV95cUxOTEJqMzd5R01ndlp5dFB1dXRNYlJHUGEtZmozeFUxYTRnRFFkM3JLUk5FSmVzcnFjNFF3MXJXd1FoVExnUVJCTTVIdTJQSlgtZDlfaWR0ZTM0RXpjV2w3ZlhibGVwb0VKZFVFNVBVa2FldXViOWVkMjU0cnNReWNPb2FreDdLNmx6cHFBQzFySW5iN0p4VzJTNTFpSG9JWEV5LTZSeWpQV1RYam5pblUxeXN2Mmcwc0I4NGhWNGRMTzFkTnhnVzl4NS1SZmVHVEtISUtPM1lHMks1akwwNUVHdVQ2YXpoaUd1cWc1bk5NVm1MM0VPNlJHV0JSNHN6aWpucm9FTUJYVE0?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **17.62** | **4.51** | **10.69** | **6.20** | **141,144,899,584.00 USD** | **-9.08** |
| IBM | 23.49 | 7.32 | 19.05 | 4.70 | 260,191,748,096.00 USD | -8.98 |
| CTSH | 11.50 | 1.87 | 6.83 | 4.60 | 27,456,608,256.00 USD | -25.01 |
| INFY | 15.52 | 10.10 | 20.68 | 1.40 | 52,172,500,992.00 USD | -26.08 |

Peers fetched as_of: 2026-12-13; ACN reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-01
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-13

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

- https://news.google.com/rss/articles/CBMipAFBVV95cUxNdUZ6SzIwd05uMXZLXzVqelJTVDlYWXdFOG5IeGVIN0RRN0FhZXVPVGFiUkJ5QVpTdHhhaVRRNmVrNG94bHlYT2hwOVJEQklxajJ1S3hUSHpybTN1WmJJQU9oOHlXd1hEYkVHSmxMSUpSakVZdndHQnc1dEpkY2QtMUFmRUJnZGI0bkpWU0p0UXhURHl2MXBmTGxWSmRLQUhSbDJLSg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPRXViN0R6OV9wUWVfYzVtdUlNVjcyeU8zNGZ0enBUY3BvbXhlTUVtaW9wNEZJeU1VZm5JOVFkQWVvU2V2VmFzSWtaekNZMUJIUW5QdzlsSkZsQ1ROc1E3TEtSVTRCcWN2bVJZVHVHZmVEeTg5WGNzdmFjVFREYVZfMk54VVVPODBLdG8tX0s3Tjh1bGVEWjNXUmJUc2pWdGtpUk52SUF4SFp0cGpWaUk4V1gwV2lvQ0FZTUVLRDVyVGhldw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXh3TEY0WmpGYXhiNzlBb2FuaHN1eTZqeGpadHJjOUg0MEJSVmd2dTFoZmdfQmhMSmVEUXp4QkdQODhNaFVfQ1RsQzk0ZS1LQWVfeFVfelh4d2xoTDlGNWxSVHVxVDc2d1hZTTRqekZBRXlfZ1FIWkxnZ2FTMGtFZ0hVQ0N6VkI1M2FDT0Z2V2VUZ2U4eFMzRnI0RWhTSHktNjB5MUhyTEN6MWFiZ3VpVEliUHVlN2tJc1kzUEhXb1F0cEFE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNY0xIdE9MejI4U2tpWjdDN2FxcTJ1SzFaMkhRcDU1cE5iSnBWbFhNLUFFWlJneGdmcnU3bEw1Tm1sMllrSnJ6ME03QnpMNzRKU1hwN1pfRXh5NlYwVlBfeTVjcGtLdDE1dVFZOFhUZEJIMUlzbmo3QUpWSnFwU1M2SWhheGNpeXR0SWJUVlEtZ3FRMmdfQzhUWDVsazZQZw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNZG9IVldOcml1RXlEOE5kQkIyS3RMV1pHWVZsdE1mdlRQUWhCZFF0T3NPQnFGd29uUDRrd1ZHN2E2MVhRcTJFcjNGdUFPbGRtaUVYdmdSUEpGZ3djQkRqRVFvX1Vmc043ZnNjYTh6ZzFESEs4R25wQmItdEdaZXBGYkZBdEREbTdmWWZSX1hsTGZIaEdOMGJQV3JtRUZ6SDd0THpxM0V0MA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQYTZXbXpBMUg4RlNoNm9Idk1hdHJBMXBxUzhZRGl6WTRPeWdJNnFMaWdVNnZ2UWVkX0RjcWJLWDh6SlJGbGo5TXIyY2toWG5HeWRIWXF2WFdWcE8yMzkxSmcxZndGdUhySm5hVVIxTEJJQS02blZQRkg5OXU3QU9zb1k2Z0stdDNtbXlER0JuN3JRY25iOWhFSFd0N0ZPa29uUnFCRUxwZmR3Zk5CbVRv?oc=5
- https://news.google.com/rss/articles/CBMi9gFBVV95cUxOSXJYQmluRGMwUC1MUWludGRfeXNwUXRYSWxseWljc2U3SklEUDZrN2tsVjJhdVdtcXBhRW4waFJ2UXZuNldxX2xHODF5NVpaOUJtUVVzRFBKOUtvWWctZ3VBbkFqTzctVWhIWTN6cmpoaWFHSnVncFpDU0hTWWdPcFBId3hNZkNFTU5lbXViR2ozRUUxOEVDNDMtVG1FNzBxT2FINnBfYXJaVXotdmlkR1NWd0NpaUNYR0t6QmRaRm55SzdhbUdnTHhQWHVsTlNqbnEtcnZ2MkdVcHdtdk1iTFRibzh3UUdMT1BFc05qcTJRb0tQZVE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQY0dORkRoVWIwV0I4OVpVX2Nycm9LSDd5V1VHblVKRTdFQi1fYTNZcUFxT2REUXJUUVp5Y3FTT0FFY1BmNGc1SGdGbUVXRkx4Ri1uM3g3VkRueGMza21fNHJYU2t2SmpEbzZ0RHJEYUhHUnJxVC1kaE9mOWRXajh4aUVKMWtwWFRTeFBIbUhuQlhVeTMwM0lVUVJZMFkzMDdqSFFN?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPNUJUTFRnT3k1Vi1ieUgtcWNHSXQtUktYSjRJenY1bzFSNklYWDNKTnAwTFc4c1FPWF8tUFFZVUkwVktuTXVYYWxiR3lBWHoxblJPVnVpN1hpQkFMNUtHV0FHQmRrQTBEYjc1anJxUU9JRE9iZzNQZENLS0hnbWNZbWZabWQ3VU52WEpVeXNIMkVTYllwWUdCWmhnbEtIVEhvaVE?oc=5
- https://news.google.com/rss/articles/CBMiiAJBVV95cUxOTEJqMzd5R01ndlp5dFB1dXRNYlJHUGEtZmozeFUxYTRnRFFkM3JLUk5FSmVzcnFjNFF3MXJXd1FoVExnUVJCTTVIdTJQSlgtZDlfaWR0ZTM0RXpjV2w3ZlhibGVwb0VKZFVFNVBVa2FldXViOWVkMjU0cnNReWNPb2FreDdLNmx6cHFBQzFySW5iN0p4VzJTNTFpSG9JWEV5LTZSeWpQV1RYam5pblUxeXN2Mmcwc0I4NGhWNGRMTzFkTnhnVzl4NS1SZmVHVEtISUtPM1lHMks1akwwNUVHdVQ2YXpoaUd1cWc1bk5NVm1MM0VPNlJHV0JSNHN6aWpucm9FTUJYVE0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
