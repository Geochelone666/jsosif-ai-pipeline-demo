# AMTM Intelligence Report

- ticker: **AMTM**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/AMTM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMTM/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:13:57.691295+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 8, 'ai': 7, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/AMTM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 14 named publishers; 0 exact duplicates; 22 HTTPS source links; largest publisher share 31.82%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 23.9200 |
| Return 1D (%) | -3.1971 |
| Return 1W (%) | 15.8354 |
| Return 1M (%) | 9.3736 |
| Return YTD (%) | -17.5172 |
| Return 1Y (%) | -16.4513 |
| Annualized volatility (%) | 44.4750 |
| Beta vs SPY | 0.7568 |
| Max drawdown (%) | -51.7186 |
| Sharpe (rf=0) | -0.1554 |
| Downside deviation (rf=0, %) | 29.9950 |
| Sortino (rf=0) | -0.2304 |
| Historical VaR 95% (1D, %) | 3.8360 |
| Historical ES 95% (1D, %) | 5.9321 |
| Correlation vs SPY | 0.2557 |
| Tracking error vs SPY (%) | 43.1519 |
| P/E (trailing) | 17.33 |
| P/B | 1.20 |
| EV/EBITDA | 9.26 |
| Revenue growth (%) | -7.80 |
| Forward P/E (estimate) | 7.92 |
| Gross margin (%) | 10.45 |
| Operating margin (%) | 4.25 |
| Return on equity (%) | 7.07 |
| Free cash flow yield (%) | 7.59 |
| MA50 | 20.7032 |
| Close vs MA50 (%) | 15.5377 |
| MA200 | 23.2121 |
| Close vs MA200 (%) | 3.0497 |
| RSI (14, Wilder) | 61.9511 |
| MACD (12,26) | 0.7792 |
| MACD signal (9) | 0.5360 |
| MACD histogram | 0.2432 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMTM': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 23.9200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.1971 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 15.8354 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 9.3736 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -17.5172 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -16.4513 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.4750 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 29.9950 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2304 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8360 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9321 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2557 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.1519 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7568 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.7186 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1554 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 7.9194 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 10.4520 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.2530 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 7.0690 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.5881 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.3333 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 61.9511 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2432 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 15.5377 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.0497 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amentum Holdings (AMTM) Q4 Earnings Top Estimates
- Summary: Amentum Holdings (AMTM) Q4 Earnings Top Estimates
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNYmthQ0g1M0FCOWt5UnpxQUpURFVsWTh2XzVCR1BIazVBVU5qQnBVdFRUMW5nVnlrMHFPTDFFRHlYSzhERE1pcXZiTGN1NFY4dGdYdXVFdzFONzl2VW5MdXlJM1ljaVRLWUJRSnZ0dlNTYldUVXppemJBVzEzMjVkNWU1ZUVUbHNvcWxaeXpWdk9xOExCTF9xenlDMzNpWDQ?oc=5>

### Amentum Holdings, Inc. (AMTM) Stock Forecasts
- Summary: Analyst forecasts for Amentum’s stock performance.
- Date: 2026-11-26 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQaU5GbjJBVUlCZkp5RnR1VUJmc1ptMlhnM3VkWlBFUHNNMmlzc19SeVAwNHAtSXRZc2FLcGZyLTlzZ0FtdWV0NjVFczdCcmkwbmF1SzVvWVJWUnY5TUJGZDV1cVE0Zm0yTm03SlBESmwzQUs1YXhWM2Y5LTh0ZXNDS3N0N0kxbW1QS3BwOXVTMA?oc=5>

## HEADWINDS

### Amentum Holdings (AMTM) Stock Looks Cheap Despite Its 19% Slide
- Summary: Amentum Holdings (AMTM) Stock Looks Cheap Despite Its 19% Slide
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPRmVfa19mZzBnNU82UDdtd1hQY016MG1IY3I0S0Nial9zZUlFZXBOcnBSb3dxcGRsNENxZ0cwTDF4SEJnYlk0S3JUcHJ5RUNYRkEyUEZWV2txSVpGYmJDOGVma0duTzNaWFZsSXUyeW13azF2d3dBdWFqeG9ZT2hWNGZxSmJtT01rVktMNXByanNWLWh4X2F3eGprOGpweTg?oc=5>

### Analysts Conflicted on These Industrial Goods Names: Dycom (DY), Amentum Holdings, Inc. (AMTM) and Jacobs Solutions (J)
- Summary: Analysts disagree on Amentum’s valuation.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMingJBVV95cUxPWUh4VzBuQXpBdDlvYkp6b1dBVU4tUDluTmRGQ19SZkZoeWJtVnRwVktYRVdKZXhLVTh0ZUNuckIyNURiMHJCdmlwb2dIWHk1bkdoZTVnYno1RGJlejRNV3VucnpaTUZFWkRkMnFxRmRBTjZLNUtPaFl4SjN2VVY5SjVqajFzcTVpc180aHFOVFZTLW5LTldYZWZ2bktZdmQ3bGl0ZTBkdUdaS2FBS2p0LXpXNDV0VEROOEpnRE9mSERTeWVKd3RXcDh2Ymd4ZDl1TUw5RktSVjVfdlMwaExCa2xsMDJpbVdNUFJxVF9Mb3dXSHkxTjd5ZjRfWHh6aU5xaHNFbFpuUGVUaW1Oa3VBY0pSd2NxdXFDTGZLM2F3?oc=5>

## CATALYSTS

### Amentum (NYSE:AMTM) Jumps 20% Despite a Revenue Miss as a First-Ever Buyback Steals the Show
- Summary: Amentum (NYSE:AMTM) Jumps 20% Despite a Revenue Miss as a First-Ever Buyback Steals the Show
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPbVN1MHdudWNQbVBzZTR5X3dycXRHbnZibmRXelRHb1h0eUlpc0M5QW1POHd6Vm9xdmxoMzNadEtWZFg4WEFIdGhwS1FmcHpRR3U1aHFUSU02VXZjMGdoZGFudDVYU1F4MFhKa0NmWVdKVXYwQWdUSl9jWk9WeUd5VmEzb2pqTEtlR1lJRkg4M3FDSTFZUzlEcEIxNk5KWlYxcDFOUjRYc0N1NENuTXBscU0zNmRaMVN5c3h4U3I3c1Q1ZTA?oc=5>

### Amentum (AMTM) Q4 2026 Earnings Call Transcript
- Summary: Amentum (AMTM) Q4 2026 Earnings Call Transcript
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOS3FjYlNXTE9hSnFjTnJTX3Z5OWtCQl9lRXZDVVgzaWVlX2gzazlCUWlGd0RmbjBVNzZaNnlYdU9RMVhHNFZlSVhCVmUzZjJYTi1wZVFQemM4RlRONEV3TXJaLTdJRnZUbXdtanRVR2NWenBLV1BIWHhwWEtaTnpFcDkwRzBMSzZndXRmSnZ1LVVfb3prc0xRRkFHNFlacGVFSDFZdXUxYw?oc=5>

### Amentum Holdings Stock Gains Attention After Earnings Beat And $500 Million Buyback
- Summary: Amentum Holdings Stock Gains Attention After Earnings Beat And $500 Million Buyback
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNVDVKUlFGejFqWlV1X1ptMmlFbjIyeWVlRG9MOHFsaXhiY2VWMUxGMkZ1NGpWLVhxdG8zdEVZOHJPa1Y2X1F6T3lJN1dodmFJRlBqb18xbkVMdUpoUjh6VDNSVEJJZlRHMGFYSDF4NC1PdWlIVW9BSGhJX2RkMFZucFRBVm1HUVU2aV9Bb0htZEZFckFyOFMtN1l2TFN0Y3B1ZG1YSlZ3?oc=5>

### Amentum (AMTM) Q4 Earnings: Taking a Look at Key Metrics Versus Estimates
- Summary: Amentum (AMTM) Q4 Earnings: Taking a Look at Key Metrics Versus Estimates
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNQ0hkUlFVZDk1dHNBNE9fNC0zd0c5Yl9makZZZm1vQUNHVVZocmtNbTMyVVZwX21lVThiVVhHMFFxVlZRTno4aGtYM0tuWEZoblc5UFZRRjA4Y18yZm5iOGRla0tYZnVDZDcweXVJN2hSYVFwemlIU2FITjdPM2RJZGlkRjktUzBNNy1qaUdMd3FLQldjMmp4UWdVVWQ?oc=5>

### Amentum Stock Jumps 20% as First Buyback of Up to $500 Million Overshadows Revenue Miss
- Summary: Amentum Stock Jumps 20% as First Buyback of Up to $500 Million Overshadows Revenue Miss
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTFBTRzJfT3N3MG00NmZXbjFZanl0TmJpRVZ1aDFjT2pSank0MENQM2puNGdJOVdrN2xPVV9sUU9UeDBkOG5SZkpMN3ZGZnRLU3hWa1ZoUDlwMFZJbEdsaUpzTkx5czYzWXRuakxCMTZLRDBodXl5T2c?oc=5>

### Amentum Holdings climbs 16% on earnings beat, buyback plan (AMTM:NYSE)
- Summary: Amentum Holdings climbs 16% on earnings beat, buyback plan (AMTM:NYSE)
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOTXc1QWZkYVNkWFQwM0NYeWo0eXJ3c0N3RkROc2hPLUdYSVVhYW1idFB5azVSaVJYRlRJYm9RSG1pUHpWOUFRczdKZmtTd3JXcjA4TFNlY1F2ZldaYnkwWGpXb1owU0pCUGU1TFNUVURjQWFBTHlxWlRSTW4wRzBIa1JFSHIybXpvMF84NmR1MWFpd1k4T3pBWkpqUmtQSVl3R0RVVQ?oc=5>

### Amentum Holdings (AMTM) Issues Fresh Guidance And Buyback, Is It Still 15% Below Fair Value?
- Summary: Amentum releases new guidance and announces a share buyback program, potentially impacting short-term stock performance.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNd3VWZEdRVng3V3RDUlVTVjA0b1dneklJOW85bVhwam1Ob21rZkhuSUkxQ0pVM0F0bUNDR2U2SUtGYWVHZ09WYV9WVXpRT2k4SGdMTDBvSVF4R0NPcWEyMGg3ME05TUxsaUh3aVVPM00xTE1IUnhYT2I3LUxjNjBlQ2NSWnlVRThhOVFNenZPVi00LVlGXzV4MFAwdFZ3bUF0?oc=5>

### RBC Capital Keeps Their Hold Rating on Amentum Holdings, Inc. (AMTM)
- Summary: RBC maintains a hold rating for Amentum.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOSk5EZHJoZHRCNzgzTkVpRFE4UWVrS2dfRGE1cDBPVnhGeEZjckc1RHppY2VvZ3RtU2ZZOTN4ZVpyYTljNUZfeTF6YkpJUFp4YWh6WmhJQWpWdWZuT0FpaVNtel9YSUpmNHJFSjU5WGcyY180c2YtRFV6dGhiUGVSY0hZNnBMZmh1NEROWHl1ZTBSS0VSbG5PejloLUczZGhReXl3M01XSjkwZUVQQWZmeHdKcVJoT0F4ZTR4SjJweDBfOVYxX004X2YzNlRhRnFEVm9EVm94a0xyOXhtS1E?oc=5>

### AMTM: Amentum Holdings Inc. filed SEC Form 8-K: Results of...
- Summary: Amentum filed an 8-K reporting its fiscal 2026 results, detailing revenue decline and net income increase.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOdERmS2lXcnlUVElSSmtCV1hlRjVRMzFabGtHSTJWUERoMGRVbDBPV2ZHZlFvOERXVnhkOGZOVFE2OHA1SWFhQnRYMUg5Mmh1cTVTZDZCTDktTE1GdU45X2NEUDA0c2MxbmlyZWhTYmdfRWhscnVxTjBJeWtIUk5FS3EtNHJsbDI5YVdZQ21LUWdQa1AyNVJHZDNYc1MzRzFvMlJzYmptbw?oc=5>

### Revenue fell 4% at Amentum (AMTM) in fiscal 2026, but net income rose.
- Summary: Amentum's fiscal 2026 revenue dropped 4%, yet net income rose, indicating improved profitability.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPSklRUUE2RmlwVmlFNndVSlg5YUNtRUVQMmdXSzNhRV96V2haN2ZBb19JdWNLeU8zVjMwdGYwaHkxdm0wQnp2ekF1U0ZrSkxBVEp1XzNVRU5SMjY3UUhHNWdJRWVDOUhkMVFUeDZGU2lzMHpBc3ZFNTBUOHVsMFJISWVLWVJRUDZ1dTZ5YUFhSFc1Z0tTTWZKZU1hZ0t2QUNFcnJmbXhaUXBJQmIzUmc?oc=5>

## RISKS

### Why are Amentum shares soaring today
- Summary: Shares rise sharply today, indicating positive market sentiment.
- Date: 2026-11-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQOFFHSERLNlo3UWNuYldUU0ZCc0Myb1hoMkNxZ2p6RkJ6RVdKRl9CQl9WeVhsVThwUktzZWRCUWNPUk04U0R6cjQxR25lMTJLdElsdnZna3FSc0piYzQ0TUdmRDBKamdsSnl5NHgyY2xTdDVaM2FxRWZYajBRVmFpVjQtOVB6bF9uaXNLNHUzZ1dpSGZRTFNET1Rjc19NZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMTM** | **17.33** | **1.20** | **9.26** | **-7.80** | **5,856,230,912.00 USD** | **-16.45** |
| LDOS | 11.69 | 3.08 | 9.10 | 3.60 | 15,952,025,600.00 USD | -30.78 |
| CACI | 25.23 | 2.99 | 15.15 | 8.20 | 13,921,490,944.00 USD | 1.57 |
| SAIC | 16.86 | 4.31 | 11.62 | 6.30 | 6,168,588,800.00 USD | 73.07 |

Peers fetched as_of: 2026-11-30; AMTM reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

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
- Filing date: 2026-11-24
- Revenue (latest available single quarter): 3,490,000,000.00 USD; period 2026-04-04/2026-07-03; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 66,000,000.00 USD; period 2026-04-04/2026-07-03; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2011286/000162828026075740/amtm-20261002.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNYmthQ0g1M0FCOWt5UnpxQUpURFVsWTh2XzVCR1BIazVBVU5qQnBVdFRUMW5nVnlrMHFPTDFFRHlYSzhERE1pcXZiTGN1NFY4dGdYdXVFdzFONzl2VW5MdXlJM1ljaVRLWUJRSnZ0dlNTYldUVXppemJBVzEzMjVkNWU1ZUVUbHNvcWxaeXpWdk9xOExCTF9xenlDMzNpWDQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQaU5GbjJBVUlCZkp5RnR1VUJmc1ptMlhnM3VkWlBFUHNNMmlzc19SeVAwNHAtSXRZc2FLcGZyLTlzZ0FtdWV0NjVFczdCcmkwbmF1SzVvWVJWUnY5TUJGZDV1cVE0Zm0yTm03SlBESmwzQUs1YXhWM2Y5LTh0ZXNDS3N0N0kxbW1QS3BwOXVTMA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPRmVfa19mZzBnNU82UDdtd1hQY016MG1IY3I0S0Nial9zZUlFZXBOcnBSb3dxcGRsNENxZ0cwTDF4SEJnYlk0S3JUcHJ5RUNYRkEyUEZWV2txSVpGYmJDOGVma0duTzNaWFZsSXUyeW13azF2d3dBdWFqeG9ZT2hWNGZxSmJtT01rVktMNXByanNWLWh4X2F3eGprOGpweTg?oc=5
- https://news.google.com/rss/articles/CBMingJBVV95cUxPWUh4VzBuQXpBdDlvYkp6b1dBVU4tUDluTmRGQ19SZkZoeWJtVnRwVktYRVdKZXhLVTh0ZUNuckIyNURiMHJCdmlwb2dIWHk1bkdoZTVnYno1RGJlejRNV3VucnpaTUZFWkRkMnFxRmRBTjZLNUtPaFl4SjN2VVY5SjVqajFzcTVpc180aHFOVFZTLW5LTldYZWZ2bktZdmQ3bGl0ZTBkdUdaS2FBS2p0LXpXNDV0VEROOEpnRE9mSERTeWVKd3RXcDh2Ymd4ZDl1TUw5RktSVjVfdlMwaExCa2xsMDJpbVdNUFJxVF9Mb3dXSHkxTjd5ZjRfWHh6aU5xaHNFbFpuUGVUaW1Oa3VBY0pSd2NxdXFDTGZLM2F3?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPbVN1MHdudWNQbVBzZTR5X3dycXRHbnZibmRXelRHb1h0eUlpc0M5QW1POHd6Vm9xdmxoMzNadEtWZFg4WEFIdGhwS1FmcHpRR3U1aHFUSU02VXZjMGdoZGFudDVYU1F4MFhKa0NmWVdKVXYwQWdUSl9jWk9WeUd5VmEzb2pqTEtlR1lJRkg4M3FDSTFZUzlEcEIxNk5KWlYxcDFOUjRYc0N1NENuTXBscU0zNmRaMVN5c3h4U3I3c1Q1ZTA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOS3FjYlNXTE9hSnFjTnJTX3Z5OWtCQl9lRXZDVVgzaWVlX2gzazlCUWlGd0RmbjBVNzZaNnlYdU9RMVhHNFZlSVhCVmUzZjJYTi1wZVFQemM4RlRONEV3TXJaLTdJRnZUbXdtanRVR2NWenBLV1BIWHhwWEtaTnpFcDkwRzBMSzZndXRmSnZ1LVVfb3prc0xRRkFHNFlacGVFSDFZdXUxYw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNVDVKUlFGejFqWlV1X1ptMmlFbjIyeWVlRG9MOHFsaXhiY2VWMUxGMkZ1NGpWLVhxdG8zdEVZOHJPa1Y2X1F6T3lJN1dodmFJRlBqb18xbkVMdUpoUjh6VDNSVEJJZlRHMGFYSDF4NC1PdWlIVW9BSGhJX2RkMFZucFRBVm1HUVU2aV9Bb0htZEZFckFyOFMtN1l2TFN0Y3B1ZG1YSlZ3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNQ0hkUlFVZDk1dHNBNE9fNC0zd0c5Yl9makZZZm1vQUNHVVZocmtNbTMyVVZwX21lVThiVVhHMFFxVlZRTno4aGtYM0tuWEZoblc5UFZRRjA4Y18yZm5iOGRla0tYZnVDZDcweXVJN2hSYVFwemlIU2FITjdPM2RJZGlkRjktUzBNNy1qaUdMd3FLQldjMmp4UWdVVWQ?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTFBTRzJfT3N3MG00NmZXbjFZanl0TmJpRVZ1aDFjT2pSank0MENQM2puNGdJOVdrN2xPVV9sUU9UeDBkOG5SZkpMN3ZGZnRLU3hWa1ZoUDlwMFZJbEdsaUpzTkx5czYzWXRuakxCMTZLRDBodXl5T2c?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOTXc1QWZkYVNkWFQwM0NYeWo0eXJ3c0N3RkROc2hPLUdYSVVhYW1idFB5azVSaVJYRlRJYm9RSG1pUHpWOUFRczdKZmtTd3JXcjA4TFNlY1F2ZldaYnkwWGpXb1owU0pCUGU1TFNUVURjQWFBTHlxWlRSTW4wRzBIa1JFSHIybXpvMF84NmR1MWFpd1k4T3pBWkpqUmtQSVl3R0RVVQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNd3VWZEdRVng3V3RDUlVTVjA0b1dneklJOW85bVhwam1Ob21rZkhuSUkxQ0pVM0F0bUNDR2U2SUtGYWVHZ09WYV9WVXpRT2k4SGdMTDBvSVF4R0NPcWEyMGg3ME05TUxsaUh3aVVPM00xTE1IUnhYT2I3LUxjNjBlQ2NSWnlVRThhOVFNenZPVi00LVlGXzV4MFAwdFZ3bUF0?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOSk5EZHJoZHRCNzgzTkVpRFE4UWVrS2dfRGE1cDBPVnhGeEZjckc1RHppY2VvZ3RtU2ZZOTN4ZVpyYTljNUZfeTF6YkpJUFp4YWh6WmhJQWpWdWZuT0FpaVNtel9YSUpmNHJFSjU5WGcyY180c2YtRFV6dGhiUGVSY0hZNnBMZmh1NEROWHl1ZTBSS0VSbG5PejloLUczZGhReXl3M01XSjkwZUVQQWZmeHdKcVJoT0F4ZTR4SjJweDBfOVYxX004X2YzNlRhRnFEVm9EVm94a0xyOXhtS1E?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOdERmS2lXcnlUVElSSmtCV1hlRjVRMzFabGtHSTJWUERoMGRVbDBPV2ZHZlFvOERXVnhkOGZOVFE2OHA1SWFhQnRYMUg5Mmh1cTVTZDZCTDktTE1GdU45X2NEUDA0c2MxbmlyZWhTYmdfRWhscnVxTjBJeWtIUk5FS3EtNHJsbDI5YVdZQ21LUWdQa1AyNVJHZDNYc1MzRzFvMlJzYmptbw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPSklRUUE2RmlwVmlFNndVSlg5YUNtRUVQMmdXSzNhRV96V2haN2ZBb19JdWNLeU8zVjMwdGYwaHkxdm0wQnp2ekF1U0ZrSkxBVEp1XzNVRU5SMjY3UUhHNWdJRWVDOUhkMVFUeDZGU2lzMHpBc3ZFNTBUOHVsMFJISWVLWVJRUDZ1dTZ5YUFhSFc1Z0tTTWZKZU1hZ0t2QUNFcnJmbXhaUXBJQmIzUmc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQOFFHSERLNlo3UWNuYldUU0ZCc0Myb1hoMkNxZ2p6RkJ6RVdKRl9CQl9WeVhsVThwUktzZWRCUWNPUk04U0R6cjQxR25lMTJLdElsdnZna3FSc0piYzQ0TUdmRDBKamdsSnl5NHgyY2xTdDVaM2FxRWZYajBRVmFpVjQtOVB6bF9uaXNLNHUzZ1dpSGZRTFNET1Rjc19NZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
