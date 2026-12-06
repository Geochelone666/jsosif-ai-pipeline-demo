# SPGI Intelligence Report

- ticker: **SPGI**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/SPGI/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SPGI/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:45:54.617398+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 2, 'ai': 7, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/SPGI** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 11 named publishers; 2 exact duplicates; 16 HTTPS source links; largest publisher share 12.5%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 469.1600 |
| Return 1D (%) | 1.7546 |
| Return 1W (%) | 1.7171 |
| Return 1M (%) | -2.3933 |
| Return YTD (%) | -4.2468 |
| Return 1Y (%) | 0.6855 |
| Annualized volatility (%) | 31.3845 |
| Beta vs SPY | 0.3777 |
| Max drawdown (%) | -28.4781 |
| Sharpe (rf=0) | 0.1803 |
| Downside deviation (rf=0, %) | 23.4461 |
| Sortino (rf=0) | 0.2414 |
| Historical VaR 95% (1D, %) | 2.9286 |
| Historical ES 95% (1D, %) | 4.7258 |
| Correlation vs SPY | 0.1816 |
| Tracking error vs SPY (%) | 32.2598 |
| P/E (trailing) | 28.03 |
| P/B | 6.90 |
| EV/EBITDA | 18.16 |
| Revenue growth (%) | 6.80 |
| Forward P/E (estimate) | 23.25 |
| Gross margin (%) | 70.99 |
| Operating margin (%) | 44.09 |
| Return on equity (%) | 17.88 |
| Free cash flow yield (%) | 4.44 |
| MA50 | 440.2856 |
| Close vs MA50 (%) | 6.5581 |
| MA200 | 416.4838 |
| Close vs MA200 (%) | 12.6478 |
| RSI (14, Wilder) | 58.9786 |
| MACD (12,26) | 4.6275 |
| MACD signal (9) | 4.8629 |
| MACD histogram | -0.2354 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SPGI': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 469.1600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.7546 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.7171 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.3933 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.2468 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 0.6855 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.3845 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.4461 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2414 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9286 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.7258 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1816 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.2598 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3777 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.4781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1803 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.2547 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 70.9940 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.0930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.8760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.4400 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 28.0263 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.9786 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2354 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.5581 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 12.6478 -> Clearly above the moving-average trend level.

## TAILWINDS

### S&P Global Inc. stock underperforms Wednesday when compared to competitors despite daily gains
- Summary: S&P Global Inc. stock underperforms Wednesday when compared to competitors despite daily gains
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAJBVV95cUxPMXRBVjBKNThYZVN2REJLUDhPRVF1Q09KZ2xsMXVWNkVMRHRIS1RwNXF5U3VIRmVUeDdveHVZQW1vaDRLeWtoQnNTaUFtdmJHVU5rQy1KZkFLZDlXWUJOdlRCREJ0aVJNSUwwTUY4bzRKMHdvZmZ3c0huOS16U1ZaRGpEbEFfX01LZzVWZFk1Mm1jNHY2aV9PcXVCNm5uMFRfdm16a3lYMEpTTDRfRHdLYW5vZUY4X0NBaVdzZ3F5cUU3Z21hdUcwVFo5MzV4M1c5SkRTVm9taFJHUjB6ZWtBNmZBTEpMSkZDNlJma21fZjdZejRhTG9BbDZiaEhnRThZ?oc=5>

### S&P Global (SPGI) Stock Update: Rises 0.11%, Up 4.2% in Five Sessions
- Summary: S&P Global (SPGI) Stock Update: Rises 0.11%, Up 4.2% in Five Sessions
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQYThYcFRNXzNqakNnaks0LVQ4NUt3NlVTQnU0SF8yeDBYLURzRUFVNG9hTXp0Wjk0Z3Q4MHYxcjVPTU42LUx2OTlrdE9YLUhzdjdZeE01QlJXWlA2dVRsMDZJc3pKVFZZZm1ZS2JQek13ZlFoUXI0UFBYdENJUXhSZUF6RjlxSmZIN18tbENMLWo2em5xSWt2Q1V0MTJDV1RmWTA0?oc=5>

### S&P Global: AI May Threaten Capital IQ, But It Could Strengthen S&P Global (NYSE:SPGI)
- Summary: AI may threaten Capital IQ but could boost S&P Global's services.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPTEZxNl9zOVZkSEl3dE9XN0d5V3phd01sdTFEODNQQjAyOUtfelkyS3RQM1RsQW5aM3NNZVBDWUNvSThwczA0N25vT2h5VnlPOU54d3hGcFVKM3pXZldkOVd0cnFKQ2VfSDJyNXdyYlFxOVpQejRLQlZvcktyQ3E0NjN1emdWYlNsTU14TTdYakRQRnlVdVRkNDhVWHU1aVJTTjF1QzEwVEFTTTNEckI1NFpBSFRNYV9p?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Key facts: S&P Global Debuts GPU Pricing; Truist Gives SPGI Buy Rating
- Summary: S&P Global launches GPU pricing, Truist upgrades to buy.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPcmZ5NGxLTEEwQW1iOEtMY2lQUzM2anJlUUNNd0ZNWEdoRi11RGxiYU9fSFVIclNubW02YXZXRVphMWtNVElHVG1ub3NsVDhqOTRNdmZnb2tLZ0V4b2EyRmlaeFdHOGFkanBsRjMwcEFzMjFBSWg1d1FEdmtMeFdhYkcyME5fT2pwalFBQkpWdUFnVTE3cWNHRFBxR3Mtek9TRThVVVdoUkVGNURfQnBZNnNEeENlVkdLVWg2eFA3aWo3Y3BIaDJHMWpn?oc=5>

### S&P Global Inc. stock outperforms competitors on strong trading day
- Summary: S&P Global's stock performed better than peers during a robust trading session, indicating strong market confidence.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNaWpYZjJtX0RyTnRYS2g4YnNZblFHWGZKSk1UQTRNNmhwUThyMnZfdTJjQjBXYm5ScE1ETEU2ZFVQdjZyeUNMMjBYUUJfRlhINGZ0T2dZMmx0SjdfY1RYRUdDMDZhbF9yOTlOUkRZQmZXNlVPTGVxQ05kX2JheWt5X0w2T0lJb29Jb1M4QkNuRzd6U2xrOFpYa3RvZzZHcnNZMUZxUFlRY1pELWU3NkNmVVhZdkg5Yk9fYTRGVlVHUHZ3eFZwUC12S3JhbzBRcUxMTHZaWm8xcmJ4cXhk?oc=5>

### Morningstar vs. S&P Global: Which Financial Intelligence Stock Is a Better Buy for 2027?
- Summary: Analyst comparison of Morningstar and S&P Global for 2027 investment potential, offering guidance on future performance.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOY3lVRWx6dnM0T1NYMDYtRm1iOU96Y1BiYUJQOGFDV3ItN2hIZGJkU1d3Q3BwcTdxTGNqQW1ScEhRdTBuVklaSjlsaThsNXFYT0RsT2oyd1dVNDNxWW9mcHRHZ3VSWHR5c21CTVd4SzFzakx3NncxX1hvYnFfbE5YUVZCWjV6T3dSSnJjc01GamtFQUFieWZONmZ0aHlzMkV4SW9LMXAyMGo3a0E?oc=5>

### 2027 Is Primed For A Risk-Reward Reset According To S&P Global Ratings
- Summary: S&P Global Ratings forecasts a 2027 risk-reward reset, signaling potential market shifts.
- Date: 2026-12-04 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPaWZhLTRWTE0wTVJ1NWFkal9oTHd4bVFjbU9uRTVIdHNKS1ZyZUVMT0g0eW1jcjU5VXo3ZUtacVpmakVQOEkyZUsxNjNJM2x5ZFRPalpRU2VtcHlmcW9PUVJVcGF0R25wbjNtbWRWclRXTTJFWTRWaVhEc281NS1TUVZWSGJfeGdEbUY3UTREWlF1dUtPb2VWV0Q2OWZSdw?oc=5>

## RISKS

### S&P Global (SPGI) Could Be 10% Below Fair Value As Energy Awards Spotlight Growth
- Summary: Analyst suggests SPGI may be undervalued by 10% due to energy awards focus, indicating potential downside risk.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ01lZFV0VlZIaUw0amlIZDljNXI2WXZpN29md29oNzg5Q3I0UXBDbmN0OTN2bEVJSXBxdERyZjd5ZFZmX19vNWRfQ1NwWUJLQ0hzSkZlMG9rSkdHSHZ0dzVsMEtPQ3VsajFKZTZXd3NBWVFHVGtGWlZScTI4SHByRGdWZF9KQWxFN1M1QXlLTUw?oc=5>

### S&P Global (SPGI) Stock Could Be 12% Overvalued As AI Compute Pricing Expands
- Summary: Analyst warns SPGI may be overvalued by 12% amid AI compute pricing expansion, signaling possible risk.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQRTZRUnNiNjRKeTNyS0JBcl9RaDFHRXB4RGNzNmVSM1ExdnJhd1ZvTXNDSG1sM2NDQWVsd3BvQm5uZ3ZqaFNtMTNRaFJ3SGxfclEtZEQ4U040SGE1WGNmTFFWeFJGbm5CR0NHV0JrYml3ZjhUb1lTMnJJaHF6YkpvRFJSRUpKWFhDM3pwRkx6SHhWM21kNzdsUG9sQWIwR2xXN1BaaTgzdGtweTAwM0dfQWd5dklZNlJkZl9PWXRKR0kwLWtYMDJLcmV1ZC1wSWI4Y3RnNzBtY9IB3AFBVV95cUxOYWR2bHJuLUZQUjNuendlRlNBU3FTWXdxMnYxRkg0MkdYSXlIa3ZDNVJFd04tTmNRanlZUUpzN3dHeGVVbk1JZlNla1o3MDhMQk13MEczSzNOY2Q2Nm8xNkZuUXZpMjF3NEllUmVZdF9PZ1lrWGRUVmhqaDlpa2pPNVQ4U01OWHJrYTFuRzhjaDR6TS1ZN0tWZ3pXTTdyOThmTFFjZ04wX3lsX3A2V2R0V1Rxcnc4Q0drVlFaYzJnMEtiOW9YdzZiOHRvQ1hOeXg2RVRhUnpnOXBTWUVf?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SPGI** | **28.03** | **6.90** | **18.16** | **6.80** | **136,009,482,240.00 USD** | **0.69** |
| MCO | 29.99 | 25.94 | 22.45 | 0.80 | 84,758,503,424.00 USD | 1.32 |
| MSCI | 34.94 | -15.71 | 26.69 | 12.40 | 47,241,478,144.00 USD | 23.92 |
| FDS | 22.79 | 5.85 | 14.42 | 6.30 | 11,706,994,688.00 USD | 21.14 |

Peers fetched as_of: 2026-12-05; SPGI reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 1,567,000,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 1,240,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/64040/000006404026000058/spgi-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMigAJBVV95cUxPMXRBVjBKNThYZVN2REJLUDhPRVF1Q09KZ2xsMXVWNkVMRHRIS1RwNXF5U3VIRmVUeDdveHVZQW1vaDRLeWtoQnNTaUFtdmJHVU5rQy1KZkFLZDlXWUJOdlRCREJ0aVJNSUwwTUY4bzRKMHdvZmZ3c0huOS16U1ZaRGpEbEFfX01LZzVWZFk1Mm1jNHY2aV9PcXVCNm5uMFRfdm16a3lYMEpTTDRfRHdLYW5vZUY4X0NBaVdzZ3F5cUU3Z21hdUcwVFo5MzV4M1c5SkRTVm9taFJHUjB6ZWtBNmZBTEpMSkZDNlJma21fZjdZejRhTG9BbDZiaEhnRThZ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQYThYcFRNXzNqakNnaks0LVQ4NUt3NlVTQnU0SF8yeDBYLURzRUFVNG9hTXp0Wjk0Z3Q4MHYxcjVPTU42LUx2OTlrdE9YLUhzdjdZeE01QlJXWlA2dVRsMDZJc3pKVFZZZm1ZS2JQek13ZlFoUXI0UFBYdENJUXhSZUF6RjlxSmZIN18tbENMLWo2em5xSWt2Q1V0MTJDV1RmWTA0?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPTEZxNl9zOVZkSEl3dE9XN0d5V3phd01sdTFEODNQQjAyOUtfelkyS3RQM1RsQW5aM3NNZVBDWUNvSThwczA0N25vT2h5VnlPOU54d3hGcFVKM3pXZldkOVd0cnFKQ2VfSDJyNXdyYlFxOVpQejRLQlZvcktyQ3E0NjN1emdWYlNsTU14TTdYakRQRnlVdVRkNDhVWHU1aVJTTjF1QzEwVEFTTTNEckI1NFpBSFRNYV9p?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPcmZ5NGxLTEEwQW1iOEtMY2lQUzM2anJlUUNNd0ZNWEdoRi11RGxiYU9fSFVIclNubW02YXZXRVphMWtNVElHVG1ub3NsVDhqOTRNdmZnb2tLZ0V4b2EyRmlaeFdHOGFkanBsRjMwcEFzMjFBSWg1d1FEdmtMeFdhYkcyME5fT2pwalFBQkpWdUFnVTE3cWNHRFBxR3Mtek9TRThVVVdoUkVGNURfQnBZNnNEeENlVkdLVWg2eFA3aWo3Y3BIaDJHMWpn?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNaWpYZjJtX0RyTnRYS2g4YnNZblFHWGZKSk1UQTRNNmhwUThyMnZfdTJjQjBXYm5ScE1ETEU2ZFVQdjZyeUNMMjBYUUJfRlhINGZ0T2dZMmx0SjdfY1RYRUdDMDZhbF9yOTlOUkRZQmZXNlVPTGVxQ05kX2JheWt5X0w2T0lJb29Jb1M4QkNuRzd6U2xrOFpYa3RvZzZHcnNZMUZxUFlRY1pELWU3NkNmVVhZdkg5Yk9fYTRGVlVHUHZ3eFZwUC12S3JhbzBRcUxMTHZaWm8xcmJ4cXhk?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOY3lVRWx6dnM0T1NYMDYtRm1iOU96Y1BiYUJQOGFDV3ItN2hIZGJkU1d3Q3BwcTdxTGNqQW1ScEhRdTBuVklaSjlsaThsNXFYT0RsT2oyd1dVNDNxWW9mcHRHZ3VSWHR5c21CTVd4SzFzakx3NncxX1hvYnFfbE5YUVZCWjV6T3dSSnJjc01GamtFQUFieWZONmZ0aHlzMkV4SW9LMXAyMGo3a0E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPaWZhLTRWTE0wTVJ1NWFkal9oTHd4bVFjbU9uRTVIdHNKS1ZyZUVMT0g0eW1jcjU5VXo3ZUtacVpmakVQOEkyZUsxNjNJM2x5ZFRPalpRU2VtcHlmcW9PUVJVcGF0R25wbjNtbWRWclRXTTJFWTRWaVhEc281NS1TUVZWSGJfeGdEbUY3UTREWlF1dUtPb2VWV0Q2OWZSdw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ01lZFV0VlZIaUw0amlIZDljNXI2WXZpN29md29oNzg5Q3I0UXBDbmN0OTN2bEVJSXBxdERyZjd5ZFZmX19vNWRfQ1NwWUJLQ0hzSkZlMG9rSkdHSHZ0dzVsMEtPQ3VsajFKZTZXd3NBWVFHVGtGWlZScTI4SHByRGdWZF9KQWxFN1M1QXlLTUw?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQRTZRUnNiNjRKeTNyS0JBcl9RaDFHRXB4RGNzNmVSM1ExdnJhd1ZvTXNDSG1sM2NDQWVsd3BvQm5uZ3ZqaFNtMTNRaFJ3SGxfclEtZEQ4U040SGE1WGNmTFFWeFJGbm5CR0NHV0JrYml3ZjhUb1lTMnJJaHF6YkpvRFJSRUpKWFhDM3pwRkx6SHhWM21kNzdsUG9sQWIwR2xXN1BaaTgzdGtweTAwM0dfQWd5dklZNlJkZl9PWXRKR0kwLWtYMDJLcmV1ZC1wSWI4Y3RnNzBtY9IB3AFBVV95cUxOYWR2bHJuLUZQUjNuendlRlNBU3FTWXdxMnYxRkg0MkdYSXlIa3ZDNVJFd04tTmNRanlZUUpzN3dHeGVVbk1JZlNla1o3MDhMQk13MEczSzNOY2Q2Nm8xNkZuUXZpMjF3NEllUmVZdF9PZ1lrWGRUVmhqaDlpa2pPNVQ4U01OWHJrYTFuRzhjaDR6TS1ZN0tWZ3pXTTdyOThmTFFjZ04wX3lsX3A2V2R0V1Rxcnc4Q0drVlFaYzJnMEtiOW9YdzZiOHRvQ1hOeXg2RVRhUnpnOXBTWUVf?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
