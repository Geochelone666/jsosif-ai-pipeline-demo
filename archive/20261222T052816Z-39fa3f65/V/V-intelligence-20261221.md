# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:48:51.959573+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 2, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 9 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 432.7000 |
| Return 1D (%) | 1.0486 |
| Return 1W (%) | 0.9354 |
| Return 1M (%) | 7.6716 |
| Return YTD (%) | 24.3489 |
| Return 1Y (%) | 24.8687 |
| Annualized volatility (%) | 22.8367 |
| Beta vs SPY | 0.3409 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.0581 |
| Downside deviation (rf=0, %) | 14.7821 |
| Sortino (rf=0) | 1.6346 |
| Historical VaR 95% (1D, %) | 1.9972 |
| Historical ES 95% (1D, %) | 3.0086 |
| Correlation vs SPY | 0.2366 |
| Tracking error vs SPY (%) | 24.5255 |
| P/E (trailing) | 34.76 |
| P/B | 22.58 |
| EV/EBITDA | 25.18 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.23 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.60 |
| MA50 | 417.7770 |
| Close vs MA50 (%) | 3.5720 |
| MA200 | 358.9048 |
| Close vs MA200 (%) | 20.5612 |
| RSI (14, Wilder) | 57.6253 |
| MACD (12,26) | 3.2079 |
| MACD signal (9) | 4.2978 |
| MACD histogram | -1.0899 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 432.7000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0486 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.9354 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.6716 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.3489 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.8687 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.8367 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7821 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6346 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.9972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0086 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2366 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5255 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3409 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0581 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.2294 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6012 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.7550 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.6253 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.0899 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.5720 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 20.5612 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa Powers Higher After Earnings Beat; Stock Primed For Agentic Payments
- Summary: Visa Powers Higher After Earnings Beat; Stock Primed For Agentic Payments
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZG5EeXRIR1NWMFhjcnR5TDY3UTl2YXdDVE4zUk5ZZGRfZE10S3R1Zms3eFVCS1RveFdSZGEwSFF0bFA3RGNzRmJoUWU3cDIzM1lUek40Uk56djR2dzBWVmQ0ckU2UV94MUY2T2lEWkk5MWlkYWZnTnFiNjAybEpNcHJR?oc=5>

### Visa (NYSE:V) Stock Price Up 1% on Analyst Upgrade
- Summary: Visa (NYSE:V) Stock Price Up 1% on Analyst Upgrade
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRWpfUllNbHFCa3RuVGREV2R6amV0Y0pBYWNMMnJFRlowNFVMYkJxTnpwYmJhQmtIbkZhWmd5dXAxWTdnYk9LaEl4RVhWYTMxWXJSb2MzdVFHZ0xjZkhORTR3NWhTcnV2U0EwX1ltNzZvbTN6cE1XUTZZVDAydGl4VHhUUXRSNmJ2UDJ0eXNhd0dBSEVIeUcxNHk1bFNESXBpYjU5cG1xZXVhbmM?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa vs. Mastercard: Which Payment Stock Looks Better Going Into 2027?
- Summary: Comparison of Visa and Mastercard prospects for 2027.
- Date: 2026-12-17 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOUlV1NjA3TnRGYTBBWGpyemlkc2xYcWtXVXZKM1ZOOXNBd3pKcmJDU0I2RDlKLUJuVFNuX3NKWWVZM2xXcjhLaEhzcGpDaFVPWVY2Wml5cngxa1Vhdk0zRE9USkN5SUNnNUpMbEhaVzdrM2lmWnVCRVJqU1o1dnNTdXp2alpEaUNtc0ZMUFBESVFTV2JYSEhETXd3?oc=5>

### What Visa (V) Got for Roughly $2.4 Billion
- Summary: Visa acquired a company for about $2.4 billion.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPcGk0cmwxa0lXV2xXQTR1Ri1kSk5RQzkxTUEwWjJ4cElDbWNKNVBwMEdlUlNPYjBTQ3N6Qm5YdHVyNlFYZjlSNUY3TW1NRWFNeDBMU2VFemx6Sk1sOXBXUWpHOUhoOTFEeVlvTDdmZzNMSGctOE9LYjJKZFFuSUVScjNrNHNWaWlhMTBOTUNn?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.76** | **22.58** | **25.18** | **13.20** | **806,682,230,784.00 USD** | **24.87** |
| MA | 34.48 | 85.11 | 25.51 | 14.00 | 574,096,343,040.00 USD | 15.90 |
| PYPL | 10.58 | 2.38 | 7.67 | 2.00 | 46,035,083,264.00 USD | -6.30 |
| AXP | 16.87 | 5.61 | N/A | 11.30 | 200,850,440,192.00 USD | -19.55 |

Peers fetched as_of: 2026-12-21; V reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZG5EeXRIR1NWMFhjcnR5TDY3UTl2YXdDVE4zUk5ZZGRfZE10S3R1Zms3eFVCS1RveFdSZGEwSFF0bFA3RGNzRmJoUWU3cDIzM1lUek40Uk56djR2dzBWVmQ0ckU2UV94MUY2T2lEWkk5MWlkYWZnTnFiNjAybEpNcHJR?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRWpfUllNbHFCa3RuVGREV2R6amV0Y0pBYWNMMnJFRlowNFVMYkJxTnpwYmJhQmtIbkZhWmd5dXAxWTdnYk9LaEl4RVhWYTMxWXJSb2MzdVFHZ0xjZkhORTR3NWhTcnV2U0EwX1ltNzZvbTN6cE1XUTZZVDAydGl4VHhUUXRSNmJ2UDJ0eXNhd0dBSEVIeUcxNHk1bFNESXBpYjU5cG1xZXVhbmM?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOUlV1NjA3TnRGYTBBWGpyemlkc2xYcWtXVXZKM1ZOOXNBd3pKcmJDU0I2RDlKLUJuVFNuX3NKWWVZM2xXcjhLaEhzcGpDaFVPWVY2Wml5cngxa1Vhdk0zRE9USkN5SUNnNUpMbEhaVzdrM2lmWnVCRVJqU1o1dnNTdXp2alpEaUNtc0ZMUFBESVFTV2JYSEhETXd3?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPcGk0cmwxa0lXV2xXQTR1Ri1kSk5RQzkxTUEwWjJ4cElDbWNKNVBwMEdlUlNPYjBTQ3N6Qm5YdHVyNlFYZjlSNUY3TW1NRWFNeDBMU2VFemx6Sk1sOXBXUWpHOUhoOTFEeVlvTDdmZzNMSGctOE9LYjJKZFFuSUVScjNrNHNWaWlhMTBOTUNn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
