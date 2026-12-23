# BMO.TO Intelligence Report

- ticker: **BMO.TO**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-22**
- Quant sources: https://finance.yahoo.com/quote/BMO.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BMO.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:59:26.432431+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 1, 'ai': 2, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/BMO.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 6 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 210.2700 |
| Return 1D (%) | 0.1429 |
| Return 1W (%) | 0.4923 |
| Return 1M (%) | -6.3344 |
| Return YTD (%) | 21.6532 |
| Return 1Y (%) | 21.5101 |
| Annualized volatility (%) | 20.6880 |
| Beta vs SPY | 0.7445 |
| Max drawdown (%) | -18.4504 |
| Sharpe (rf=0) | 1.0490 |
| Downside deviation (rf=0, %) | 14.4234 |
| Sortino (rf=0) | 1.5047 |
| Historical VaR 95% (1D, %) | 2.1758 |
| Historical ES 95% (1D, %) | 2.7797 |
| Correlation vs SPY | 0.5679 |
| Tracking error vs SPY (%) | 17.6855 |
| P/E (trailing) | 16.56 |
| P/B | 1.71 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 4.30 |
| Forward P/E (estimate) | 11.46 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 38.62 |
| Return on equity (%) | 10.76 |
| Free cash flow yield (%) | N/A |
| MA50 | 231.2826 |
| Close vs MA50 (%) | -9.0852 |
| MA200 | 226.6123 |
| Close vs MA200 (%) | -7.2116 |
| RSI (14, Wilder) | 30.4416 |
| MACD (12,26) | -6.6701 |
| MACD signal (9) | -5.7839 |
| MACD histogram | -0.8862 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BMO.TO': 308, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 210.2700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1429 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.4923 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.3344 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 21.6532 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 21.5101 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.6880 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.4234 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5047 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1758 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7797 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5679 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 17.6855 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7445 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.4504 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0490 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.4561 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.6210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.7570 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.5567 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 30.4416 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8862 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -9.0852 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -7.2116 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Bank of Montreal (TSX:BMO) Stock Gets Fair Value Trim As Analysts Split On US Risks
- Summary: Bank of Montreal (TSX:BMO) Stock Gets Fair Value Trim As Analysts Split On US Risks
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPRUFzZm1BU09ITURoSmpnUy1GSVRIdTVHbFBtTjdLcDV4Vm1lMjFJUmlrRnZvaFdkVi15MUk1ak5CU3hBOWtpYl9lLXJEX1hEWGNBQktHeDJFMEZmZm5HVzNVWXV4aXdYZjB6ajBlaWRld3J5V0E1NVl4QmVCT1Y0d1pzbkQxRjZoQzMxSndoNGt0RkxlTEJJ?oc=5>

### Bank of Montreal (BMO) Stock Forecast and Price Target 2026
- Summary: Analysts project BMO’s stock trajectory through 2026, offering a price target and growth outlook.
- Date: 2026-12-18 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE5McWpTTE00UW9ialdUWVJXd25NWDFyQ1BYMEpuVmduX0cwNVA3Q1o5RlJFNUFldmJHUTVHVGdreGc4bHVpVlpJNVV6RFJpOXNURzBJTGlyMG5lZmh1ZE4wUA?oc=5>

### Bank Of Montreal (TSX:BMO) Debuts Two New CDRs On Cboe Canada
- Summary: BMO launches two new Canadian Depository Receipts on Cboe Canada, expanding product offerings.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxONzJ3OVJLZjNWQnJ3SjNHOFFHbG93TVRYM1VCNTcyd1lPb2Y5bTRhS25KUzJiVlZ6Y0c3NWVuYjhENEppNmwwZUF6eFRUeXp2RnA2dE5UT2ozODA1YUVsRk9lRkktNjJLVDlNUjRmVXA5NjM1bUJTejFJSkI3V1Bxb21aSGtLSEVZVDhtMnN6RGZXYXhWbnhuaQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BMO.TO** | **16.56** | **1.71** | **N/A** | **4.30** | **145,119,952,896.00 CAD** | **21.51** |
| RY.TO | 16.37 | 2.68 | N/A | 7.00 | 357,317,804,032.00 CAD | 14.14 |
| TD.TO | 15.57 | 2.06 | N/A | 8.10 | 251,547,975,680.00 CAD | 24.74 |
| BNS.TO | 14.03 | 1.59 | N/A | 6.30 | 137,879,453,696.00 CAD | 18.14 |

Peers fetched as_of: 2026-12-22; BMO.TO reuses existing data (market data as_of: 2026-12-22); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-02
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxPRUFzZm1BU09ITURoSmpnUy1GSVRIdTVHbFBtTjdLcDV4Vm1lMjFJUmlrRnZvaFdkVi15MUk1ak5CU3hBOWtpYl9lLXJEX1hEWGNBQktHeDJFMEZmZm5HVzNVWXV4aXdYZjB6ajBlaWRld3J5V0E1NVl4QmVCT1Y0d1pzbkQxRjZoQzMxSndoNGt0RkxlTEJJ?oc=5
- https://news.google.com/rss/articles/CBMiYEFVX3lxTE5McWpTTE00UW9ialdUWVJXd25NWDFyQ1BYMEpuVmduX0cwNVA3Q1o5RlJFNUFldmJHUTVHVGdreGc4bHVpVlpJNVV6RFJpOXNURzBJTGlyMG5lZmh1ZE4wUA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxONzJ3OVJLZjNWQnJ3SjNHOFFHbG93TVRYM1VCNTcyd1lPb2Y5bTRhS25KUzJiVlZ6Y0c3NWVuYjhENEppNmwwZUF6eFRUeXp2RnA2dE5UT2ozODA1YUVsRk9lRkktNjJLVDlNUjRmVXA5NjM1bUJTejFJSkI3V1Bxb21aSGtLSEVZVDhtMnN6RGZXYXhWbnhuaQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
