# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:08:18.608813+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 1, 'ai': 6, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 12 named publishers; 0 exact duplicates; 17 HTTPS source links; largest publisher share 17.65%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 136.4600 |
| Return 1D (%) | -0.4668 |
| Return 1W (%) | -2.4382 |
| Return 1M (%) | -2.7889 |
| Return YTD (%) | -0.9743 |
| Return 1Y (%) | -1.7411 |
| Annualized volatility (%) | 22.0760 |
| Beta vs SPY | -0.1608 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.0297 |
| Downside deviation (rf=0, %) | 14.8574 |
| Sortino (rf=0) | 0.0442 |
| Historical VaR 95% (1D, %) | 2.2237 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1102 |
| Tracking error vs SPY (%) | 28.1016 |
| P/E (trailing) | 17.25 |
| P/B | 8.35 |
| EV/EBITDA | 11.83 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 15.88 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.86 |
| MA50 | 135.0031 |
| Close vs MA50 (%) | 1.0792 |
| MA200 | 140.5772 |
| Close vs MA200 (%) | -2.9288 |
| RSI (14, Wilder) | 44.2234 |
| MACD (12,26) | 0.2334 |
| MACD signal (9) | 1.0621 |
| MACD histogram | -0.8287 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 136.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4668 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.4382 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.7889 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.9743 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.7411 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.0760 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8574 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0442 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2237 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1102 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.1016 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1608 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0297 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.8833 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8636 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.2516 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.2234 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8287 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.0792 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.9288 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### PepsiCo Fights for a Home-Market Comeback with a Fresh Plan; PEP Stock Falls
- Summary: PepsiCo Fights for a Home-Market Comeback with a Fresh Plan; PEP Stock Falls
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOE1xR3JHUXhza1E0eU5nbHIxS3YwTkRDZGQzMlY2dWVwZXhBYjhfdXlzY3dVcnBCcmdWYk1FOW1JUTdJWk5SdWZlNE0tTjVDS0ZiV1dyTEU3MXQzemlEOF9JbUNqUHRHUjJsdl9ZcXlFUThjS3loNlJGQk94S3o1ZHlLTmg2UFBfODRPdnV3eDdGUWctblZfRW1ZYkt1TFVPRERiVFExRG0?oc=5>

### PepsiCo (PEP) Stock May Look Reasonable On Its Lost Cinema Deal
- Summary: PepsiCo lost a cinema partnership, potentially hurting brand reach.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQMHR6VWd4Y3BfVjFQZUJ5UHhmanVvd0x1Xzk1TW5qLWtzYlJPTjhYUzc1VlBIaE9HZWg4WUtrWDdFc29CeWEzTjFGVjdVVlZNbzZDMU8yUzJXNXhETGY0RlJWZ3dNZ202aVFxQ1NpM01taFh3Tkt3OFpCLS0zOThpbk5zVXJJbzZXcVlHUkZ3T3FHSmRuN3c?oc=5>

### PepsiCo Trades Near 52-Week Low: Should You Buy Now or Wait?
- Summary: Stock price near 52-week low, indicating possible downside risk.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTWNMZmh4dFdlM3pWVjdIMF95YlNvUDJOTVRDNHlBZWtiandVWU1DazU3SjBTTXJiTGVwdVNiQmIwZVpuQUZHWmxFSl9wQW1vdXJRNTM2ZG9OTWFfUUNlSmRObVQzMFY4ZFgwUW5abkdhV3BaZXdhbjdSTG9BeXlUc1hpOU5iU2pfcXg0Nm1xdXVPY3FhVmtMVTZUbzlJRkdoXzRXY0Z1Y0FoT2c2Z3h2bERJU2dkcU4ycTVybEYyTWZoQk1YVzFmdHlmN0dVYzlQa0pFVVNoUQ?oc=5>

### Is PepsiCo's Premium Snack Strategy Losing Its Growth Momentum?
- Summary: PepsiCo's premium snack segment shows slowing growth, raising concerns about future performance.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOQlhYY2FBZk9oQXlSc2tDUDhIT000OFllbVVDTmgwM0FFV25hc2VoNzZlVE5VMVRuNnY5eDlxTWpXV1VyamJxYk5NS19tV3lLc1ZsbGUxWlNXSndNRFlnaXBwSDFENmhNT0NRbi1PWFdCXzlXZHZOd3Y2ekxId1VuZmN1R0JkVk5VTmE3NDkwNzMzM2pHZ1MwWjdyRmNUSUFCbFNZZzJONUJfNUpsc2dDcWZtcU5SUHI3dmc?oc=5>

## CATALYSTS

### PepsiCo's 2026 results are due Feb. 10; its CEO and CFO will take analysts' questions at 8:15 a.m.
- Summary: Upcoming earnings release may influence future valuation.
- Date: 2026-12-07 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPd1prTXJBbE1YMWJvUFpNak4tRXlZZXZudS1KbkpnR0VtRVFzcHRmRHdRUEYxbENsWjBMZTJLZjFQc2tnekJHT0hDVVlXM0tSVHlZWWtIQ2kwWW04ckRVZlpPZW1SeHVnZ3BoV2NPSUdIZ2g2al9DUkctMENnUEtTb2ZkNVRiMGF5N1ZuV01kRVM0dFlKNWxNa0ZBOGI0eGFmbVoyR2JZUTJwdmYzdldMdkhFT1hfNlJRdnc?oc=5>

## RISKS

### Is PepsiCo’s Dividend Enough To Offset Its Stock?
- Summary: Dividend level may not fully compensate for stock valuation concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPMVN1U2xJMjBScE5Ib05ueFlEaWNXeVdVNU5qNnBvU2hKWTlBajc2endKOHZiZU9UcmVEWDlQOHF3YzJXYUJGSEd4NTNzd2RMNzNfN2dYQ3l3VzBLOHNVTVRCYm5VMzFEa0cwU05zUmh4cGJTajlZc3QyWGtveTY0bnE0akNNXzBTbXpZcDR0OWpXUkR3YWhUaTVVOFZPZklrMlBsVGRGZlhYWjFa?oc=5>

### PepsiCo (PEP): Elliott’s Turnaround Push Faces a Profitability Test
- Summary: Elliott's turnaround strategy may hit profitability limits, raising concerns about future earnings.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNQTVjb1NpRi1LSFFyeV9CNjNLTEtsZW9iMHVpenpKSk5PQWRfTjJVYmlUQ1RyT20zVl9Wdl91V25hQmE3YkYwTDVMTUw2SjNXTlFOR2xLTHdkcXZfV1VCT0YxMk5WbG9ZRXg4QWdEYWhuMDVjcklJbjF1ZmFJQW4zcDFTNTlFVEtzb19wR0hHQUYxeHE5YU5wZ3FrSHRsakVWREE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.25** | **8.35** | **11.83** | **5.60** | **185,959,661,568.00 USD** | **-1.74** |
| KO | 28.18 | 11.06 | 25.30 | 7.40 | 413,326,770,176.00 USD | 40.52 |
| MNST | 40.09 | 8.77 | 27.77 | 16.70 | 86,326,272,000.00 USD | 19.89 |
| KDP | 31.07 | 1.83 | 16.08 | 70.60 | 48,795,881,472.00 USD | 21.37 |

Peers fetched as_of: 2026-12-09; PEP reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOE1xR3JHUXhza1E0eU5nbHIxS3YwTkRDZGQzMlY2dWVwZXhBYjhfdXlzY3dVcnBCcmdWYk1FOW1JUTdJWk5SdWZlNE0tTjVDS0ZiV1dyTEU3MXQzemlEOF9JbUNqUHRHUjJsdl9ZcXlFUThjS3loNlJGQk94S3o1ZHlLTmg2UFBfODRPdnV3eDdGUWctblZfRW1ZYkt1TFVPRERiVFExRG0?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQMHR6VWd4Y3BfVjFQZUJ5UHhmanVvd0x1Xzk1TW5qLWtzYlJPTjhYUzc1VlBIaE9HZWg4WUtrWDdFc29CeWEzTjFGVjdVVlZNbzZDMU8yUzJXNXhETGY0RlJWZ3dNZ202aVFxQ1NpM01taFh3Tkt3OFpCLS0zOThpbk5zVXJJbzZXcVlHUkZ3T3FHSmRuN3c?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTWNMZmh4dFdlM3pWVjdIMF95YlNvUDJOTVRDNHlBZWtiandVWU1DazU3SjBTTXJiTGVwdVNiQmIwZVpuQUZHWmxFSl9wQW1vdXJRNTM2ZG9OTWFfUUNlSmRObVQzMFY4ZFgwUW5abkdhV3BaZXdhbjdSTG9BeXlUc1hpOU5iU2pfcXg0Nm1xdXVPY3FhVmtMVTZUbzlJRkdoXzRXY0Z1Y0FoT2c2Z3h2bERJU2dkcU4ycTVybEYyTWZoQk1YVzFmdHlmN0dVYzlQa0pFVVNoUQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOQlhYY2FBZk9oQXlSc2tDUDhIT000OFllbVVDTmgwM0FFV25hc2VoNzZlVE5VMVRuNnY5eDlxTWpXV1VyamJxYk5NS19tV3lLc1ZsbGUxWlNXSndNRFlnaXBwSDFENmhNT0NRbi1PWFdCXzlXZHZOd3Y2ekxId1VuZmN1R0JkVk5VTmE3NDkwNzMzM2pHZ1MwWjdyRmNUSUFCbFNZZzJONUJfNUpsc2dDcWZtcU5SUHI3dmc?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPd1prTXJBbE1YMWJvUFpNak4tRXlZZXZudS1KbkpnR0VtRVFzcHRmRHdRUEYxbENsWjBMZTJLZjFQc2tnekJHT0hDVVlXM0tSVHlZWWtIQ2kwWW04ckRVZlpPZW1SeHVnZ3BoV2NPSUdIZ2g2al9DUkctMENnUEtTb2ZkNVRiMGF5N1ZuV01kRVM0dFlKNWxNa0ZBOGI0eGFmbVoyR2JZUTJwdmYzdldMdkhFT1hfNlJRdnc?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPMVN1U2xJMjBScE5Ib05ueFlEaWNXeVdVNU5qNnBvU2hKWTlBajc2endKOHZiZU9UcmVEWDlQOHF3YzJXYUJGSEd4NTNzd2RMNzNfN2dYQ3l3VzBLOHNVTVRCYm5VMzFEa0cwU05zUmh4cGJTajlZc3QyWGtveTY0bnE0akNNXzBTbXpZcDR0OWpXUkR3YWhUaTVVOFZPZklrMlBsVGRGZlhYWjFa?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNQTVjb1NpRi1LSFFyeV9CNjNLTEtsZW9iMHVpenpKSk5PQWRfTjJVYmlUQ1RyT20zVl9Wdl91V25hQmE3YkYwTDVMTUw2SjNXTlFOR2xLTHdkcXZfV1VCT0YxMk5WbG9ZRXg4QWdEYWhuMDVjcklJbjF1ZmFJQW4zcDFTNTlFVEtzb19wR0hHQUYxeHE5YU5wZ3FrSHRsakVWREE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
