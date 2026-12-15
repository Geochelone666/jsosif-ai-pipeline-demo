# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:16:57.733219+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 2, 'ai': 8, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 11 named publishers; 2 exact duplicates; 16 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-07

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
| P/E (trailing) | 36.69 |
| P/B | 42.72 |
| EV/EBITDA | 28.41 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 31.17 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.21 |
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
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.1664 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2064 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 36.6949 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.2999 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.2565 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.7981 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.6954 -> Clearly above the moving-average trend level.

## TAILWINDS

### Citi Raises Apple (AAPL) Price Target to $400, Reiterates Buy Rating
- Summary: Citi lifts Apple’s price target to $400, maintaining a buy rating, signaling positive analyst outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAJBVV95cUxNR04wRUw3WTY5cWRZODZ1b19tNHotTVZVcnA4QmpEWWhndWo4X3JfT0ZOUGNZZHo3aEJpakVyYnRCdDctWWtSX2RuZEgyMC1RWjdLY0toWjU3SzZ6ZjlLYnVydTNEeWlJdnA3Vzh3Y0I2Q1NiOUlfTTQtMlJIeWUtV0VINGRKLWZFbTU5ZmpxX2M2Y1ZRMk5UQ0xNeTlaSmQ3NDlUVFBKTXFnVEJlc1otTXBnZGhTRzI2QUZ1R08tdjRUNTdnaFZVdlYxaExET3Bfd1AzMjRxSVJuWVNDbVZWUzB2VERlb2FxSGlrV2dndU1BU0ExT1RONjQ2QkZBT0ZNb3lERzlhQUNBenhPOWNCaTAtLUVSeElRV3FIeUFXVzUyUW5SX1BZY01TdEVfYXVranlxX1hBaGpqdEFVVkYwUzFCd1JMQjNV?oc=5>

## HEADWINDS

### Apple Stock (AAPL) Falls 3.1% as Inflation Data Hits Stocks (Dec 10)
- Summary: Apple Stock (AAPL) Falls 3.1% as Inflation Data Hits Stocks (Dec 10)
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE4zSjJpcFAwYW04eVFCYTdHMUJLbi05X290UW9lcWh0bGRBLUY0ZVhuS0xmM1lqeldtel85X2FKT2htWS1qZWpEdHljMzF0RXhXYl9OazBTN0YwOFpadE51U0xJa1J1bHc4X2ZySHAzVDVpWi1zTXhpNk1ReUtjV1k?oc=5>

### Apple delays new features for Watch over privacy concerns: report
- Summary: Apple postpones new Apple Watch features due to privacy concerns, delaying product rollout.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNRlVyY3pwNlA5REM1VmlDTXd2X3JYUVJGOGlfeDkxSWFrQXpMWkh4VFNqNVZCMFZTTmRKTUVDN1pLSmw1RHRDamd3UU1BQkYwcDRSRXA1TVNmZERzLVY5ZUU0aTNZQWgxZC05OUhPVmlvYURRSEptVV9uYXIwWHd1d1RZYzN0U3Zid291M0k1NzZVVlBpb1A3ZnlwZmVweVZVNjRTMg?oc=5>

## CATALYSTS

### Apple plans product overhaul for iPhone’s 20th anniversary - report (AAPL:NASDAQ)
- Summary: Apple plans product overhaul for iPhone’s 20th anniversary - report (AAPL:NASDAQ)
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOTzBLal9jSG1aejRVandXeEJnV3UwaE5ZenRETnplZElCSEIwODFGWjFlTTQxOW5hUTRpM3FfYXQ2akotaWNha01kTERLSkgwU2RjbzNiSF9CLTZNbU9ZaG5UejV1YW9GVFJob01ESWdUODRHeHl0UVk5S3FkZUNxMXRrM2E3Wk04MXp4ZkRLemhxdmZuTlVUTXRKOC1wLUhELWlvR2NtZw?oc=5>

### Is Now a Good Time to Buy Apple (AAPL) Stock?
- Summary: Recommendation to purchase Apple shares, suggesting favorable market conditions.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOVWZWM3RlSlUtUklYZnNyMHNGd3A1VE5ScDVGR1JBaFNDY3FKbEhyanlfU3g5S0kxTF9wcWhzNlJjT2pRZVRCRVFCLWRIc3VMZWpIQ0hndW5qVE02UTFKNGdhdjhSVGxKZnpvTzRBNV9uaFJSNlBxTVp1R1Z0OGt4SWZtbU43LXNJV3VKZHFQVTVidw?oc=5>

### Apple Rises 25% in a Year: Buy, Sell or Hold the AAPL Stock?
- Summary: Apple stock increased 25% over the year, indicating strong performance.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPX0xhTHF6cXI0LTBxcDRfU2RTNl9DTGdwUjU1R2Z1SGdGa1RXNldndjZhWjF3a1hReFpERXQyQ3JFN1lrTWs1MHp4Zml6V1l6Wk5oOEJDQi1TcE1DbjhVRU9BbjBBMWdiSm1nSHpmUmRyTXU2UWFobmxrVUNkSm9kVkZyTkRGM19aRkN4MVVEQ0hmSThwWDRCV0dGRnlCUQ?oc=5>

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

### Apple: The $599 Million Test For Preserving Services Margins (NASDAQ:AAPL)
- Summary: Apple faces a $599M challenge to maintain services margins, indicating potential revenue pressure.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNT2NwNEdqZnFrZDJ6bGZGQS10TjlaRXlVdmVtMjZlZUtaY283aEdoNzNkM0kzQ1U5S3loYXMzeEpfaTBybW1KSkhIQWpNeEFGUl81cEhDTDVzNU9LX2xVQmVaY1hTZHNKSnZoSFdDQzBVdHNRUWNiQnk1bEV0Z3JscFVtT1FtYVQzMHUyMTk4M0tkTUNKNWwwbFVCUm1LRThM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **36.69** | **42.72** | **28.41** | **11.70** | **4,788,644,216,832.00 USD** | **19.96** |
| MSFT | 22.09 | 6.68 | 15.80 | 18.80 | 3,143,805,173,760.00 USD | -9.78 |
| GOOGL | 13.81 | 4.93 | 17.14 | 24.70 | 3,251,025,215,488.00 USD | -13.57 |
| SONY | 18.85 | 2.73 | 0.30 | 10.30 | 147,000,655,872.00 USD | -4.22 |

Peers fetched as_of: 2026-12-14; AAPL reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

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

- https://news.google.com/rss/articles/CBMiyAJBVV95cUxNR04wRUw3WTY5cWRZODZ1b19tNHotTVZVcnA4QmpEWWhndWo4X3JfT0ZOUGNZZHo3aEJpakVyYnRCdDctWWtSX2RuZEgyMC1RWjdLY0toWjU3SzZ6ZjlLYnVydTNEeWlJdnA3Vzh3Y0I2Q1NiOUlfTTQtMlJIeWUtV0VINGRKLWZFbTU5ZmpxX2M2Y1ZRMk5UQ0xNeTlaSmQ3NDlUVFBKTXFnVEJlc1otTXBnZGhTRzI2QUZ1R08tdjRUNTdnaFZVdlYxaExET3Bfd1AzMjRxSVJuWVNDbVZWUzB2VERlb2FxSGlrV2dndU1BU0ExT1RONjQ2QkZBT0ZNb3lERzlhQUNBenhPOWNCaTAtLUVSeElRV3FIeUFXVzUyUW5SX1BZY01TdEVfYXVranlxX1hBaGpqdEFVVkYwUzFCd1JMQjNV?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE4zSjJpcFAwYW04eVFCYTdHMUJLbi05X290UW9lcWh0bGRBLUY0ZVhuS0xmM1lqeldtel85X2FKT2htWS1qZWpEdHljMzF0RXhXYl9OazBTN0YwOFpadE51U0xJa1J1bHc4X2ZySHAzVDVpWi1zTXhpNk1ReUtjV1k?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNRlVyY3pwNlA5REM1VmlDTXd2X3JYUVJGOGlfeDkxSWFrQXpMWkh4VFNqNVZCMFZTTmRKTUVDN1pLSmw1RHRDamd3UU1BQkYwcDRSRXA1TVNmZERzLVY5ZUU0aTNZQWgxZC05OUhPVmlvYURRSEptVV9uYXIwWHd1d1RZYzN0U3Zid291M0k1NzZVVlBpb1A3ZnlwZmVweVZVNjRTMg?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOTzBLal9jSG1aejRVandXeEJnV3UwaE5ZenRETnplZElCSEIwODFGWjFlTTQxOW5hUTRpM3FfYXQ2akotaWNha01kTERLSkgwU2RjbzNiSF9CLTZNbU9ZaG5UejV1YW9GVFJob01ESWdUODRHeHl0UVk5S3FkZUNxMXRrM2E3Wk04MXp4ZkRLemhxdmZuTlVUTXRKOC1wLUhELWlvR2NtZw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOVWZWM3RlSlUtUklYZnNyMHNGd3A1VE5ScDVGR1JBaFNDY3FKbEhyanlfU3g5S0kxTF9wcWhzNlJjT2pRZVRCRVFCLWRIc3VMZWpIQ0hndW5qVE02UTFKNGdhdjhSVGxKZnpvTzRBNV9uaFJSNlBxTVp1R1Z0OGt4SWZtbU43LXNJV3VKZHFQVTVidw?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPMV9oR1RKMjc1UFNIZFJHMnBxbFdfM21BbDFMTlh3TGFtRUFZcUxXODJtXzZidWZraXZWbUdJOTc2WmxmRHhUU1NhaFYyWjZwT3VkM0d6STl1TG53Z210ZXJ1VHFJUzJaTm9xVVYwRDJNNlFGWWhUTGE2X1VYMGFwZGFGUWVodEVTcnBkOWZ3?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPX0xhTHF6cXI0LTBxcDRfU2RTNl9DTGdwUjU1R2Z1SGdGa1RXNldndjZhWjF3a1hReFpERXQyQ3JFN1lrTWs1MHp4Zml6V1l6Wk5oOEJDQi1TcE1DbjhVRU9BbjBBMWdiSm1nSHpmUmRyTXU2UWFobmxrVUNkSm9kVkZyTkRGM19aRkN4MVVEQ0hmSThwWDRCV0dGRnlCUQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQSldNTm9BY0cyd1NZU1FXVkw1ZlN2ZTVJMDJHUndRZ3ZZbVAyUXFISWk5eWNaU1hIenE1SWRDWTgyOF8tR0pRU2g2QlhOM3pwbDVpa01yOEJsa2NkajgzeHNxNzFCQng5b0FfMW9PN3lVQnV4dXYtOGFYRWJfbnNDYlo3RVNGeUUxSGJFcWFXeVFmUQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNbkdmMFVrbEYtX3dwVE5Qc05JanFKQWE1ZnpsRXhIWU4takp4cHdjNzIybWpKYkNDV0NsOWlIakN5elBKMWFGektjU0xJVHVxRG56S2ZfLWllV3IzdHc5dEFfemxQbHhreDN6dFNJNWhwVzgweEIzd1Z0dWdJYVFYTk1XeHJKajdqcUh5amQxRTB1Zw?oc=5
- https://news.google.com/rss/articles/CBMigwJBVV95cUxOeUNScEVUUTh2VW15YmNfbkhUdldYTEhCcWk3d3gwU1htaEZ2Z1RMVXJwR19WZkIxcU94SUhzWUdZNkJqZnRMbUVXRmxEdHRBSXdqTmIxZENDdm1GYnJ6WU1MNklfNlpvZDZ1MkNWZ3c1Z0JfSmdsaEsxMXo5b2puR1RKZFpXSUVZRHlDRXM0ZmdINDNCTG9fY0phQ2tvODlTZndPVS1JcUJJbl9lYkhsTHNhT01mX2hfS2VoS3ZRWG1TUEZhbl82by02TkhfMzhLVXVFdmN5M1Q1cmxldXFQaGxuaktTaHU1LUU5NDFTaF9XMEhsdnRXYmY3UmlwQ2xNdW9n?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOYlk3eEhnRXFCcVVZczEyTUFXbzJnR01UM0hhWV8tSktCMk5wNE1PT09qLUdJNjRsYVp0ZEp5RmdCR01jby1nZTRRUVdfMUZoakxyN3BIRERUWFlkVTh1Rzktdjkyd1NJblU3Ul9Tel9yVEx0UEQ5amliRnBjd0RUZlM0bjZBa0ludjN6c2Z0RGxzWUFJQkRqMl9qSDNpV2tsbzI0ME5Bem8tdw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNT2NwNEdqZnFrZDJ6bGZGQS10TjlaRXlVdmVtMjZlZUtaY283aEdoNzNkM0kzQ1U5S3loYXMzeEpfaTBybW1KSkhIQWpNeEFGUl81cEhDTDVzNU9LX2xVQmVaY1hTZHNKSnZoSFdDQzBVdHNRUWNiQnk1bEV0Z3JscFVtT1FtYVQzMHUyMTk4M0tkTUNKNWwwbFVCUm1LRThM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
