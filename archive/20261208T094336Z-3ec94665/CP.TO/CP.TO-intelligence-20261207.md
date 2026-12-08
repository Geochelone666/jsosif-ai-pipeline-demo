# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T10:03:08.869302+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 10 named publishers; 1 exact duplicates; 17 HTTPS source links; largest publisher share 23.53%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 134.7300 |
| Return 1D (%) | -1.3762 |
| Return 1W (%) | 0.9592 |
| Return 1M (%) | 3.6624 |
| Return YTD (%) | 34.1897 |
| Return 1Y (%) | 33.3037 |
| Annualized volatility (%) | 22.0091 |
| Beta vs SPY | 0.3441 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.3936 |
| Downside deviation (rf=0, %) | 14.5546 |
| Sortino (rf=0) | 2.1074 |
| Historical VaR 95% (1D, %) | 1.8634 |
| Historical ES 95% (1D, %) | 2.9374 |
| Correlation vs SPY | 0.2363 |
| Tracking error vs SPY (%) | 23.7634 |
| P/E (trailing) | 31.12 |
| P/B | 2.56 |
| EV/EBITDA | 17.00 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.78 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.34 |
| MA50 | 128.1792 |
| Close vs MA50 (%) | 5.1107 |
| MA200 | 122.5360 |
| Close vs MA200 (%) | 9.9514 |
| RSI (14, Wilder) | 57.7620 |
| MACD (12,26) | 1.9822 |
| MACD signal (9) | 1.9302 |
| MACD histogram | 0.0520 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 134.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3762 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.9592 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.6624 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 34.1897 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 33.3037 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.0091 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.5546 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1074 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8634 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9374 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2363 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.7634 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3441 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3936 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.7845 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3385 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 31.1155 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.7620 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0520 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.1107 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.9514 -> Clearly above the moving-average trend level.

## TAILWINDS

### What's behind Canadian Pacific Kansas City's latest 1.9% stock surge?
- Summary: Investors question drivers behind a 1.9% rise in CP.TO shares, suggesting positive market sentiment.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQd09wdFZvOHN0S1VwQUdXZU0yYmk4cy1xamFYQ2o5TTZUTHdTTXdCaXVoU0VVNlUwaWo1dlJpQk5yXzBqOVRSSF9TdGZESFQxZG5OaVZNR3BYM2FUZTRyRURrT3V2NTF3WFk3bjZBLVBpYW91Zk5aUy1fMmJWSzItdW9HR1IyaDB3dUtFSVhsN1piNWNROFE?oc=5>

### Canadian Pacific Kansas City stock forecast: Upward momentum points to C$136.47 resistance test
- Summary: Analysts predict continued upward momentum for CP.TO, targeting a resistance level at C$136.47.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPTmJ1cFZjV2lFQ1d1MThhVXhibzNEeFpwWVR3VExuMHJnVzFNcE1qSzgzQ2liVGlQa0lHdTc3a2tYeUJseS1VaDJIOC10cE9QbUJiTEdicDFNWjRjUXlqU085U2dBb0hkNHdPUGlYLWhxQ2dtWnlleUhhcnlxVE5IVFVjdVlsRVFZSWc?oc=5>

### How Is CPKC's (TSX:CP) Unique Network Supporting Its Rising Dividend?
- Summary: CPKC's unique network may underpin its increasing dividend, signaling financial strength.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOMktuMno3QlczVnFWdU9ObTJRRDZEbk4tOUhrS1NvS1dSV0xNZ1ZDUElvNFRTVDRXN1l6andBaUxwYkZEZVhRRUc3ZjlwZTRramNydU1PLS1fVUVQQWE0ZnB0d1JiZkNtX2YxTVdfRHN5X3hCbUNqUkFQRTNNcHB5aE1ranM3WXROb282bUs2akFuLVhpWEdIdW9oV2xIcWVCUnNxbVBsQQ?oc=5>

### CPKC sets November grain transport records for fourth month in a row
- Summary: CPKC achieved record grain transport volumes in November, marking the fourth consecutive month of record performance.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQbkVONEFMRFZwRFJrNmw2TU9Zc1ZKUld6NDlrc25OaHpMVkJhVXhyRFl4U184SVRKbTFRTXVya3BjNEtNenotSGNMQ1hRMGEtOHBPd1V3M3hkY1dBOGFCeTF0VWdiTm5qNzBvcEVZT1Bvb1Zra0EtUk45NmJOQlZDQ1lyQ1JHMnlBWWVEenhjdDl2ZW9UUnFyOFdpNGNMeFpmQ1FIQ2FJZTJIUFJxMTIyYmNjUzBvV1hHcTJkUEtIUzBwNlRZQVVSYg?oc=5>

### Canadian Pacific Kansas City shares deliver 10.66% annualized return
- Summary: CP.TO shares returned 10.66% annually, indicating strong investor performance.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQT19tU0RFUU40d1BKWUtReHpUSi1wLXpvR29BZ25BaGprVkpXajFrRUh4LUZmSksxdFN3NFVHM1hmUTdCTzFRS0N3dlBsc0ZxSUh1eEM5MVhEWmplcXNtdF9LMENzbWhOVjNxd2cyUm01RzU0WTNUQWd5MTdyMWNWY1JRUjJWdE1hOURzSzY4STk4M3lpVWcxUWJVTVZfSWs1U3BxNUlHVnZqM29aNVpvMHhNVW4zQndaZ2hkNzVwc1ZSdw?oc=5>

## HEADWINDS

### Canadian Pacific Kansas City Ltd. stock falls Friday, underperforms market
- Summary: Canadian Pacific Kansas City Ltd. stock falls Friday, underperforms market
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxNVWpMZ2s0b0cwZWZUaUJRMGVQY3FuRzF4NDVJemJTWi1pSnc1cHRrVDN1NlB2VHVRQk1oVGplZE1xY3l5LS1pNk1QWmJUMGd5dkpkemV5S1BYSjV1cURrQUU3SC1nWVJDYlJodlJsRkxYaDFOYkdKbTRWdktnOXBZSVNIR1pnRHJlbmRpcnRqVEVUMm1ZbWZraVpLcHgtMW9iM3hpMGx0aGhZcl9HNkVLdjM3YUFuS1FLMkN3aG1lZVZJWTA4Yk5zZWs0OFI?oc=5>

### Canadian Pacific Kansas City stock trades flat while buyer support limits downside pressure
- Summary: Canadian Pacific Kansas City stock trades flat while buyer support limits downside pressure
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNVDJHZFdDaXZjd3ZlekVMR1h1UG4zdnJXMDRGU3UwNy0yb1pqQzh5X2Y2QlIta1dpUUtjOEpFLUFQbHlqcXZ2MUNHcng3Rjg4OWdlNlRSbUUyWUR5TDd6YjE4bE8ydV9NUTgwV0g5X2pKTS1VTDExM0U5cERELWdMd0NWOGZjODVJbEp5UHhIb3NoVXFB?oc=5>

## CATALYSTS

### Form 8K CANADIAN PACIFIC KANSAS CITY LTD/CN For: 3 December By Investing.com
- Summary: CP.TO filed a Form 8-K on December 3, 2023, disclosing regulatory information.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNZXptQVFTcHRsUXcwOG1HUUpycXFxSWtzLUVRNk9aMG5hSkFxbGQ5am9USkl3M3UwX3RIdmYwb2hVYU8zUG44a2NMaW0taDBocEsyYlRTQ2FkeURhNXlMTzRMVWtNYmdQRTFVWUZLUUttVHIwTVdBZzcweVNaOFNMeUZTR3kzdEVOc19OZFc3WWY3cTFEWExZUUdiR1lZR2I4Sk43ZWN6Y1piMTl0TExSeUZiTWJkMW5BMmc?oc=5>

### Canadian Pacific Kansas City stock holds C$132.05 support amid subdued volatility and mixed signals
- Summary: Technical support level noted for CP.TO shares.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOWEQxaXNBM3JBMlZXN2dXY1Z5TnUyZjAtYkI2dmVHV2FzWTRlZU1HYTNqcmZZdG9jSlJUUXJnQkFRTXJRa2xGTUhWWmJEd0lkTXZKSHozWXhoSVlvekhzUl9adXIyb0VxT0ZSZDEzT2xkVDI5N1RGbkNPOTJaenZCZjZZTllqMndJa0FGNnpR?oc=5>

### About 1,400 railroad workers could get higher wages and better benefits under tentative CPKC agreements.
- Summary: CPKC negotiating higher wages and benefits for 1,400 workers under tentative agreements.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPZDVXaE1fSTRNbHpkakktVkprUjBnclVXZmxRT1YyZU1lU3FROUdRXzlfVndDQVRwSXhsMkNKMDMxbXR2ZEFOUWxoQ1g4ZnMyLTlSdlF1UkZ3aDYtYjQ1TUJQZmZoSGpkc1I3alA0QjdCYml0eU1xd3hFYkdGdnFBV2hLVFJYaS1INWlLanNNOGZPNzdpUkZyTWU4WTVtNEJrOGpqYklnNTFWYmhWZmZiNmI5NXk2RlFCUFBTdQ?oc=5>

### CPKC reaches 25 tentative collective bargaining agreements in the U.S.
- Summary: CPKC reached 25 tentative collective bargaining agreements covering U.S. employees.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOT2Y5RGpZS0NWUV9YOG5sbXBqNmJUR0w2TlJKT1FEQnBRTmxIcV9kSzdEYl9PTkJtX2JnaXdvc0ZCblpMYWVfTVdFRVlxV2xhbzdFWmd5TU9KUkdXbHdxQlNySnRTZlZlVURGLVZUSXdYOVZlQXRmVmhYdGw2ZVE5YlIzTXd6QWR3andJUlVrekYyTWxtSDRPODFPaEhaNlBCbm5v?oc=5>

### CPKC reaches 25 new tentative bargaining agreements covering various U.S. employees
- Summary: CPKC finalized 25 new tentative bargaining agreements for various U.S. employees.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNV0E2VnJTWXVPX3R3MFQzZnZDLVcyY0VaSFMzRXh1U01fY2t1eXRkbldDMG5ER3JsRGh2SGRMazJIcFpZV0dDb1g5LUhaQVBITVFmS0k2ZERrYzJCa2dzQWd5WjYtdkFVX0pkRmozbG00ZGhRMXZrLWhHVmN4Tk5lRXU0cXRQTS1qV2JnQWZB?oc=5>

### CPKC sets new November grain records
- Summary: CPKC achieved new grain record sales in November.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNZ0dmZ050MVlqOW9CaEl4eWZSamZ6VXU1VUctNEs1VnJWSFRVVGh4VEQzdkFlSFNtWl9ZNGQyZS1jUEZQa2g0Z292ZFVMXzBqWVNEcUhLd0E2emdmRUJqLU50Wm1UeE9pOUNITUVrNV9WQ1NwT0hLV29VZ01XazBCZDdrWnpVcjMwb2NkYjdJc3Z6SHhFNEF4YlpEYVpvTWZ4dUFDUw?oc=5>

### CPKC reaches 25 tentative labor deals covering 1,500 US workers By Investing.com
- Summary: CPKC secured 25 tentative labor agreements for 1,500 US workers, potentially stabilizing workforce relations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWM2aS1WSEpfc2cxZWJfSktWc190cXNQYmo1SWVwWUttbVcyTEFlSDBsSU9YVzRURXJ4Q0RTaDN4LVRwRXhfOEpwLUgwVWVXZV9wRG9uU0k4ZVRVbzZrNWJuLWRnUFEycU51UjRkSFp3eTdoWHRxbjF3SmVMWEtGSnVrZHNHNHdyRnc2UjBNUlQ5YU1MVm1SNzhRZ2tqOW5INll3Mkw5WUNtNkZQMkJuMW1aTjhSRWR4MTZ5X3RMQjc?oc=5>

### Canadian Pacific Kansas City reaches 25 tentative collective bargaining pacts
- Summary: CPKC reached 25 tentative collective bargaining pacts, improving labor negotiations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQdGhlVTZBWnUwQ3B6VDNSa3l3OWloNGNZNjJsaEFBcHBWUGFnd3p2LUNSZkxFZDFlcXlaaHlkYkpOblNkMEpxVlRZZFJpQmZMaEVUY1NyRUdSY2phQUJqRG9OWjJHNmVXdWpObnlFOFZUcEhwVUhsWWhtMzJEMEZKUy1JeGhLZG4wMWJ6LXM3Q292dC1GcHRKd0RjaVpuU21rTWhrVURiS1pfZ0lESVlZT1VKd1JwVHN1MWRhdlNvVWxwQzREcmc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **31.12** | **2.56** | **17.00** | **15.20** | **117,155,110,912.00 CAD** | **33.30** |
| CNR.TO | 22.73 | 4.96 | 14.02 | 14.60 | 108,515,704,832.00 CAD | 36.45 |
| UNP | 23.34 | 8.08 | 15.50 | 15.30 | 177,829,445,632.00 USD | 29.71 |
| NSC | 28.06 | 4.49 | 15.67 | 13.60 | 75,197,177,856.00 USD | 15.72 |

Peers fetched as_of: 2026-12-07; CP.TO reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilgFBVV95cUxQd09wdFZvOHN0S1VwQUdXZU0yYmk4cy1xamFYQ2o5TTZUTHdTTXdCaXVoU0VVNlUwaWo1dlJpQk5yXzBqOVRSSF9TdGZESFQxZG5OaVZNR3BYM2FUZTRyRURrT3V2NTF3WFk3bjZBLVBpYW91Zk5aUy1fMmJWSzItdW9HR1IyaDB3dUtFSVhsN1piNWNROFE?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPTmJ1cFZjV2lFQ1d1MThhVXhibzNEeFpwWVR3VExuMHJnVzFNcE1qSzgzQ2liVGlQa0lHdTc3a2tYeUJseS1VaDJIOC10cE9QbUJiTEdicDFNWjRjUXlqU085U2dBb0hkNHdPUGlYLWhxQ2dtWnlleUhhcnlxVE5IVFVjdVlsRVFZSWc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOMktuMno3QlczVnFWdU9ObTJRRDZEbk4tOUhrS1NvS1dSV0xNZ1ZDUElvNFRTVDRXN1l6andBaUxwYkZEZVhRRUc3ZjlwZTRramNydU1PLS1fVUVQQWE0ZnB0d1JiZkNtX2YxTVdfRHN5X3hCbUNqUkFQRTNNcHB5aE1ranM3WXROb282bUs2akFuLVhpWEdIdW9oV2xIcWVCUnNxbVBsQQ?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQbkVONEFMRFZwRFJrNmw2TU9Zc1ZKUld6NDlrc25OaHpMVkJhVXhyRFl4U184SVRKbTFRTXVya3BjNEtNenotSGNMQ1hRMGEtOHBPd1V3M3hkY1dBOGFCeTF0VWdiTm5qNzBvcEVZT1Bvb1Zra0EtUk45NmJOQlZDQ1lyQ1JHMnlBWWVEenhjdDl2ZW9UUnFyOFdpNGNMeFpmQ1FIQ2FJZTJIUFJxMTIyYmNjUzBvV1hHcTJkUEtIUzBwNlRZQVVSYg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQT19tU0RFUU40d1BKWUtReHpUSi1wLXpvR29BZ25BaGprVkpXajFrRUh4LUZmSksxdFN3NFVHM1hmUTdCTzFRS0N3dlBsc0ZxSUh1eEM5MVhEWmplcXNtdF9LMENzbWhOVjNxd2cyUm01RzU0WTNUQWd5MTdyMWNWY1JRUjJWdE1hOURzSzY4STk4M3lpVWcxUWJVTVZfSWs1U3BxNUlHVnZqM29aNVpvMHhNVW4zQndaZ2hkNzVwc1ZSdw?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxNVWpMZ2s0b0cwZWZUaUJRMGVQY3FuRzF4NDVJemJTWi1pSnc1cHRrVDN1NlB2VHVRQk1oVGplZE1xY3l5LS1pNk1QWmJUMGd5dkpkemV5S1BYSjV1cURrQUU3SC1nWVJDYlJodlJsRkxYaDFOYkdKbTRWdktnOXBZSVNIR1pnRHJlbmRpcnRqVEVUMm1ZbWZraVpLcHgtMW9iM3hpMGx0aGhZcl9HNkVLdjM3YUFuS1FLMkN3aG1lZVZJWTA4Yk5zZWs0OFI?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNVDJHZFdDaXZjd3ZlekVMR1h1UG4zdnJXMDRGU3UwNy0yb1pqQzh5X2Y2QlIta1dpUUtjOEpFLUFQbHlqcXZ2MUNHcng3Rjg4OWdlNlRSbUUyWUR5TDd6YjE4bE8ydV9NUTgwV0g5X2pKTS1VTDExM0U5cERELWdMd0NWOGZjODVJbEp5UHhIb3NoVXFB?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNZXptQVFTcHRsUXcwOG1HUUpycXFxSWtzLUVRNk9aMG5hSkFxbGQ5am9USkl3M3UwX3RIdmYwb2hVYU8zUG44a2NMaW0taDBocEsyYlRTQ2FkeURhNXlMTzRMVWtNYmdQRTFVWUZLUUttVHIwTVdBZzcweVNaOFNMeUZTR3kzdEVOc19OZFc3WWY3cTFEWExZUUdiR1lZR2I4Sk43ZWN6Y1piMTl0TExSeUZiTWJkMW5BMmc?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOWEQxaXNBM3JBMlZXN2dXY1Z5TnUyZjAtYkI2dmVHV2FzWTRlZU1HYTNqcmZZdG9jSlJUUXJnQkFRTXJRa2xGTUhWWmJEd0lkTXZKSHozWXhoSVlvekhzUl9adXIyb0VxT0ZSZDEzT2xkVDI5N1RGbkNPOTJaenZCZjZZTllqMndJa0FGNnpR?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPZDVXaE1fSTRNbHpkakktVkprUjBnclVXZmxRT1YyZU1lU3FROUdRXzlfVndDQVRwSXhsMkNKMDMxbXR2ZEFOUWxoQ1g4ZnMyLTlSdlF1UkZ3aDYtYjQ1TUJQZmZoSGpkc1I3alA0QjdCYml0eU1xd3hFYkdGdnFBV2hLVFJYaS1INWlLanNNOGZPNzdpUkZyTWU4WTVtNEJrOGpqYklnNTFWYmhWZmZiNmI5NXk2RlFCUFBTdQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOT2Y5RGpZS0NWUV9YOG5sbXBqNmJUR0w2TlJKT1FEQnBRTmxIcV9kSzdEYl9PTkJtX2JnaXdvc0ZCblpMYWVfTVdFRVlxV2xhbzdFWmd5TU9KUkdXbHdxQlNySnRTZlZlVURGLVZUSXdYOVZlQXRmVmhYdGw2ZVE5YlIzTXd6QWR3andJUlVrekYyTWxtSDRPODFPaEhaNlBCbm5v?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNV0E2VnJTWXVPX3R3MFQzZnZDLVcyY0VaSFMzRXh1U01fY2t1eXRkbldDMG5ER3JsRGh2SGRMazJIcFpZV0dDb1g5LUhaQVBITVFmS0k2ZERrYzJCa2dzQWd5WjYtdkFVX0pkRmozbG00ZGhRMXZrLWhHVmN4Tk5lRXU0cXRQTS1qV2JnQWZB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNZ0dmZ050MVlqOW9CaEl4eWZSamZ6VXU1VUctNEs1VnJWSFRVVGh4VEQzdkFlSFNtWl9ZNGQyZS1jUEZQa2g0Z292ZFVMXzBqWVNEcUhLd0E2emdmRUJqLU50Wm1UeE9pOUNITUVrNV9WQ1NwT0hLV29VZ01XazBCZDdrWnpVcjMwb2NkYjdJc3Z6SHhFNEF4YlpEYVpvTWZ4dUFDUw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNVDk1aG5RdGdWV1V4YnpKVGlFZFlGa0h0UWt6VkloSWFWWjBRUnFFR01KR0NOTUh3SkZhR3k1MzhXUVVmdlRoRms1LUpERk9yM1NJOExBdVFMaVVVcUs1NDZGZ09Ta0VZYmQ5aXMzNkdvQ1NrV1QyX2NzMGlFeDMyMFV2alloalJxNEFvbVhLZHVCRnMySmhpaDFJTEVrMXNKU1lmWjltN1BhdmFWVzlsd2ZfNjk3MDBqdFJjdjhR?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWM2aS1WSEpfc2cxZWJfSktWc190cXNQYmo1SWVwWUttbVcyTEFlSDBsSU9YVzRURXJ4Q0RTaDN4LVRwRXhfOEpwLUgwVWVXZV9wRG9uU0k4ZVRVbzZrNWJuLWRnUFEycU51UjRkSFp3eTdoWHRxbjF3SmVMWEtGSnVrZHNHNHdyRnc2UjBNUlQ5YU1MVm1SNzhRZ2tqOW5INll3Mkw5WUNtNkZQMkJuMW1aTjhSRWR4MTZ5X3RMQjc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQdGhlVTZBWnUwQ3B6VDNSa3l3OWloNGNZNjJsaEFBcHBWUGFnd3p2LUNSZkxFZDFlcXlaaHlkYkpOblNkMEpxVlRZZFJpQmZMaEVUY1NyRUdSY2phQUJqRG9OWjJHNmVXdWpObnlFOFZUcEhwVUhsWWhtMzJEMEZKUy1JeGhLZG4wMWJ6LXM3Q292dC1GcHRKd0RjaVpuU21rTWhrVURiS1pfZ0lESVlZT1VKd1JwVHN1MWRhdlNvVWxwQzREcmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
