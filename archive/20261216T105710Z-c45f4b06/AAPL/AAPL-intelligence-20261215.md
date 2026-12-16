# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:16:32.284601+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 4, 'unknown': 13, 'irrelevant': 2})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 11 named publishers; 2 exact duplicates; 22 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 332.6700 |
| Return 1D (%) | -1.7658 |
| Return 1W (%) | -4.8045 |
| Return 1M (%) | -6.6242 |
| Return YTD (%) | 22.7945 |
| Return 1Y (%) | 19.9615 |
| Annualized volatility (%) | 25.2562 |
| Beta vs SPY | 0.5842 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 0.9132 |
| Downside deviation (rf=0, %) | 17.3765 |
| Sortino (rf=0) | 1.3272 |
| Historical VaR 95% (1D, %) | 2.1101 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3570 |
| Tracking error vs SPY (%) | 24.4489 |
| P/E (trailing) | 37.03 |
| P/B | 42.48 |
| EV/EBITDA | 27.99 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 30.99 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.22 |
| MA50 | 345.8040 |
| Close vs MA50 (%) | -3.7981 |
| MA200 | 308.8989 |
| Close vs MA200 (%) | 7.6954 |
| RSI (14, Wilder) | 36.2999 |
| MACD (12,26) | -1.4205 |
| MACD signal (9) | 0.8360 |
| MACD histogram | -2.2565 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 332.6700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.7658 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.8045 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.6242 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 22.7945 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.9615 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.2562 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.3765 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3272 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1101 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3570 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4489 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5842 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9132 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 30.9923 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2188 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 37.0260 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.2999 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.2565 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.7981 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.6954 -> Clearly above the moving-average trend level.

## TAILWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## HEADWINDS

### Apple Stock (AAPL) Falls Despite ‘New Chapter’ in $600B U.S. Manufacturing Push
- Summary: Apple Stock (AAPL) Falls Despite ‘New Chapter’ in $600B U.S. Manufacturing Push
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQVnFwaFBKREcxRkRmYkxrZDgzNERKMHB0RlpHVTEyR3pWS0VTc3FLbGlsSFBZU1lMOEVHWE9Rc1ZtMGVMSkx0THV3QkdZbGRnaFlBUFhra1ZSTDlZcDJkYmJrREttcnlUSVFQUWRabUp4Rm42TjNRbk9Ld0FDYXNBa0xrWE83b3hvNHg5QXZ6cE5Va25LU095bXE2NDg4clFjOFV4WHN3?oc=5>

### Apple delays new features for Watch over privacy concerns: report
- Summary: Apple postpones new Apple Watch features due to privacy concerns, delaying product rollout.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNRlVyY3pwNlA5REM1VmlDTXd2X3JYUVJGOGlfeDkxSWFrQXpMWkh4VFNqNVZCMFZTTmRKTUVDN1pLSmw1RHRDamd3UU1BQkYwcDRSRXA1TVNmZERzLVY5ZUU0aTNZQWgxZC05OUhPVmlvYURRSEptVV9uYXIwWHd1d1RZYzN0U3Zid291M0k1NzZVVlBpb1A3ZnlwZmVweVZVNjRTMg?oc=5>

## CATALYSTS

### Apple’s (AAPL Stock) First Offshore Wind Deal Targets Emissions From Device Use
- Summary: Apple’s (AAPL Stock) First Offshore Wind Deal Targets Emissions From Device Use
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPSWZmT0FBUkRzT0h6b1M1TzdJSUJRU0FrSUdZeWhUOTJpX3ZDSEhyYmNONzVLNzdsRGpuYWc2RTU2SkJuV2wwNWRQMmkxb21uQV9YZEZpQ2Nad2JIS3RMaDZpTDB6TFBVenlBdHFpU2tlb3RtbTlCcXNmR1JFZ3NYeTVnU1JXQms0RGc?oc=5>

### Apple plans product overhaul for iPhone’s 20th anniversary - report (AAPL:NASDAQ)
- Summary: Apple plans product overhaul for iPhone’s 20th anniversary - report (AAPL:NASDAQ)
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOTzBLal9jSG1aejRVandXeEJnV3UwaE5ZenRETnplZElCSEIwODFGWjFlTTQxOW5hUTRpM3FfYXQ2akotaWNha01kTERLSkgwU2RjbzNiSF9CLTZNbU9ZaG5UejV1YW9GVFJob01ESWdUODRHeHl0UVk5S3FkZUNxMXRrM2E3Wk04MXp4ZkRLemhxdmZuTlVUTXRKOC1wLUhELWlvR2NtZw?oc=5>

### Apple looks poised to outperform in 2027, Citi says (AAPL)
- Summary: Citi forecasts Apple will outperform in 2027, boosting investor outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNbkdmMFVrbEYtX3dwVE5Qc05JanFKQWE1ZnpsRXhIWU4takp4cHdjNzIybWpKYkNDV0NsOWlIakN5elBKMWFGektjU0xJVHVxRG56S2ZfLWllV3IzdHc5dEFfemxQbHhreDN6dFNJNWhwVzgweEIzd1Z0dWdJYVFYTk1XeHJKajdqcUh5amQxRTB1Zw?oc=5>

### Apple Stock Could Outperform Again In 2027 Despite Smartphone Market Pressure, Citi Says — Raises Target To $400
- Summary: Citi raises Apple target to $400, expecting continued outperformance in 2027.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigwJBVV95cUxOeUNScEVUUTh2VW15YmNfbkhUdldYTEhCcWk3d3gwU1htaEZ2Z1RMVXJwR19WZkIxcU94SUhzWUdZNkJqZnRMbUVXRmxEdHRBSXdqTmIxZENDdm1GYnJ6WU1MNklfNlpvZDZ1MkNWZ3c1Z0JfSmdsaEsxMXo5b2puR1RKZFpXSUVZRHlDRXM0ZmdINDNCTG9fY0phQ2tvODlTZndPVS1JcUJJbl9lYkhsTHNhT01mX2hfS2VoS3ZRWG1TUEZhbl82by02TkhfMzhLVXVFdmN5M1Q1cmxldXFQaGxuaktTaHU1LUU5NDFTaF9XMEhsdnRXYmY3UmlwQ2xNdW9n?oc=5>

### Apple Stock Gets a $400 Target as Citi Sees Growth Despite a Shrinking Market
- Summary: Citi sets Apple’s stock target at $400, citing growth prospects amid a contracting market.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOYlk3eEhnRXFCcVVZczEyTUFXbzJnR01UM0hhWV8tSktCMk5wNE1PT09qLUdJNjRsYVp0ZEp5RmdCR01jby1nZTRRUVdfMUZoakxyN3BIRERUWFlkVTh1Rzktdjkyd1NJblU3Ul9Tel9yVEx0UEQ5amliRnBjd0RUZlM0bjZBa0ludjN6c2Z0RGxzWUFJQkRqMl9qSDNpV2tsbzI0ME5Bem8tdw?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **37.03** | **42.48** | **27.99** | **11.70** | **4,761,905,528,832.00 USD** | **19.96** |
| MSFT | 22.04 | 6.67 | 15.58 | 18.80 | 3,135,933,251,584.00 USD | -9.78 |
| GOOGL | 13.71 | 4.89 | 16.88 | 24.70 | 3,228,035,448,832.00 USD | -13.57 |
| SONY | 19.06 | 2.72 | 0.29 | 10.30 | 146,389,745,664.00 USD | -4.22 |

Peers fetched as_of: 2026-12-15; AAPL reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipgFBVV95cUxQVnFwaFBKREcxRkRmYkxrZDgzNERKMHB0RlpHVTEyR3pWS0VTc3FLbGlsSFBZU1lMOEVHWE9Rc1ZtMGVMSkx0THV3QkdZbGRnaFlBUFhra1ZSTDlZcDJkYmJrREttcnlUSVFQUWRabUp4Rm42TjNRbk9Ld0FDYXNBa0xrWE83b3hvNHg5QXZ6cE5Va25LU095bXE2NDg4clFjOFV4WHN3?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNRlVyY3pwNlA5REM1VmlDTXd2X3JYUVJGOGlfeDkxSWFrQXpMWkh4VFNqNVZCMFZTTmRKTUVDN1pLSmw1RHRDamd3UU1BQkYwcDRSRXA1TVNmZERzLVY5ZUU0aTNZQWgxZC05OUhPVmlvYURRSEptVV9uYXIwWHd1d1RZYzN0U3Zid291M0k1NzZVVlBpb1A3ZnlwZmVweVZVNjRTMg?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPSWZmT0FBUkRzT0h6b1M1TzdJSUJRU0FrSUdZeWhUOTJpX3ZDSEhyYmNONzVLNzdsRGpuYWc2RTU2SkJuV2wwNWRQMmkxb21uQV9YZEZpQ2Nad2JIS3RMaDZpTDB6TFBVenlBdHFpU2tlb3RtbTlCcXNmR1JFZ3NYeTVnU1JXQms0RGc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOTzBLal9jSG1aejRVandXeEJnV3UwaE5ZenRETnplZElCSEIwODFGWjFlTTQxOW5hUTRpM3FfYXQ2akotaWNha01kTERLSkgwU2RjbzNiSF9CLTZNbU9ZaG5UejV1YW9GVFJob01ESWdUODRHeHl0UVk5S3FkZUNxMXRrM2E3Wk04MXp4ZkRLemhxdmZuTlVUTXRKOC1wLUhELWlvR2NtZw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNbkdmMFVrbEYtX3dwVE5Qc05JanFKQWE1ZnpsRXhIWU4takp4cHdjNzIybWpKYkNDV0NsOWlIakN5elBKMWFGektjU0xJVHVxRG56S2ZfLWllV3IzdHc5dEFfemxQbHhreDN6dFNJNWhwVzgweEIzd1Z0dWdJYVFYTk1XeHJKajdqcUh5amQxRTB1Zw?oc=5
- https://news.google.com/rss/articles/CBMigwJBVV95cUxOeUNScEVUUTh2VW15YmNfbkhUdldYTEhCcWk3d3gwU1htaEZ2Z1RMVXJwR19WZkIxcU94SUhzWUdZNkJqZnRMbUVXRmxEdHRBSXdqTmIxZENDdm1GYnJ6WU1MNklfNlpvZDZ1MkNWZ3c1Z0JfSmdsaEsxMXo5b2puR1RKZFpXSUVZRHlDRXM0ZmdINDNCTG9fY0phQ2tvODlTZndPVS1JcUJJbl9lYkhsTHNhT01mX2hfS2VoS3ZRWG1TUEZhbl82by02TkhfMzhLVXVFdmN5M1Q1cmxldXFQaGxuaktTaHU1LUU5NDFTaF9XMEhsdnRXYmY3UmlwQ2xNdW9n?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOYlk3eEhnRXFCcVVZczEyTUFXbzJnR01UM0hhWV8tSktCMk5wNE1PT09qLUdJNjRsYVp0ZEp5RmdCR01jby1nZTRRUVdfMUZoakxyN3BIRERUWFlkVTh1Rzktdjkyd1NJblU3Ul9Tel9yVEx0UEQ5amliRnBjd0RUZlM0bjZBa0ludjN6c2Z0RGxzWUFJQkRqMl9qSDNpV2tsbzI0ME5Bem8tdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
