# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:34:30.087035+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 1, 'ai': 1, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 5 named publishers; 0 exact duplicates; 5 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2.2400 |
| Return 1D (%) | 5.1643 |
| Return 1W (%) | -5.0847 |
| Return 1M (%) | -1.3216 |
| Return YTD (%) | -63.6953 |
| Return 1Y (%) | -71.2821 |
| Annualized volatility (%) | 94.6522 |
| Beta vs SPY | 3.3362 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.8540 |
| Downside deviation (rf=0, %) | 65.0330 |
| Sortino (rf=0) | -1.2429 |
| Historical VaR 95% (1D, %) | 8.8909 |
| Historical ES 95% (1D, %) | 11.9998 |
| Correlation vs SPY | 0.5331 |
| Tracking error vs SPY (%) | 87.5284 |
| P/E (trailing) | N/A |
| P/B | -22.63 |
| EV/EBITDA | -4.96 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.40 |
| MA50 | 2.5631 |
| Close vs MA50 (%) | -12.6058 |
| MA200 | 4.2741 |
| Close vs MA200 (%) | -47.5916 |
| RSI (14, Wilder) | 49.3972 |
| MACD (12,26) | -0.0798 |
| MACD signal (9) | -0.1605 |
| MACD histogram | 0.0807 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2.2400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 5.1643 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.0847 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.3216 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -63.6953 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -71.2821 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 94.6522 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 65.0330 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.2429 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.8909 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.9998 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5331 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 87.5284 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3362 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.8540 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.3960 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.3972 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0807 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.6058 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -47.5916 -> Clearly below the moving-average trend level.

## TAILWINDS

### TMC the metals company (NASDAQ:TMC) Penny Stock Gains 15% as NOAA Targets a Mid-December Certification Decision
- Summary: TMC the metals company (NASDAQ:TMC) Penny Stock Gains 15% as NOAA Targets a Mid-December Certification Decision
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQV1VoUzNsYVdzeWVsVS1pV1dRSTVKWmFyNUJTYjRfVHNBTXJsYlBXV1RvRUJQckNPbjQzUDBjZTluN1dweGNFUzQtRTJfaWt5UklLWjhscWFETDZfT3JhYWt5Nm5GYW1xOEthUnU3RGg1T2JpRk1xSkN0VVJNRVhNUlZTdU11cmluWmZJcjM5U1pxem8xRzFneUdLUnBqZ3V1NnRVb0dta0JtcXcxbUZMNHVoMXhsbDdWVWxiWmhpSXNmTEFKMGlkeGttVFJPZEpqTkpHdUNNUnFzZw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TMC the metals (TMC) director Mallon bought 50,000 shares for $116K at $2.31
- Summary: Director Mallon purchased 50,000 TMC shares for $116,000 at $2.31 per share, indicating personal investment in the company.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQQTNmZm5TN0ZyYUF5ZVVKRnJoblY1S3JZLVdwUFJHWVhEanJrbHNVZ1lsSzJTdU5aYzVfSGhDWTdSdjBWYkZkaGMtWk41a2t1QXY0c1hoa0gtX09YckZ4aDBIRUw5NnU0MFUwcnVnbGFaYnM4WkxBcmQzOG1nUENsTmVhZ2s0ejh0b18xeWEzVUFqRzVsRWpDYVlBN2w3U3lMY25v?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-22.63** | **-4.96** | **N/A** | **1,267,824,256.00 USD** | **-71.28** |
| MP | N/A | 3.33 | 105.21 | 190.90 | 6,497,867,776.00 USD | -40.44 |
| LAC | 3.31 | 0.28 | -21.24 | N/A | 437,708,288.00 USD | -78.15 |
| VALE | 63.81 | 1.12 | 1.89 | -3.90 | 43,451,346,944.00 USD | -13.68 |

Peers fetched as_of: 2026-12-08; TMC reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-12
- Revenue (latest available single quarter): 410,000.00 USD; period 2024-04-01/2024-06-30; fiscal year/reporting period 2024/Q2
- Net income (latest available single quarter): -28,361,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1798562/000162828026073463/tmc-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQV1VoUzNsYVdzeWVsVS1pV1dRSTVKWmFyNUJTYjRfVHNBTXJsYlBXV1RvRUJQckNPbjQzUDBjZTluN1dweGNFUzQtRTJfaWt5UklLWjhscWFETDZfT3JhYWt5Nm5GYW1xOEthUnU3RGg1T2JpRk1xSkN0VVJNRVhNUlZTdU11cmluWmZJcjM5U1pxem8xRzFneUdLUnBqZ3V1NnRVb0dta0JtcXcxbUZMNHVoMXhsbDdWVWxiWmhpSXNmTEFKMGlkeGttVFJPZEpqTkpHdUNNUnFzZw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQQTNmZm5TN0ZyYUF5ZVVKRnJoblY1S3JZLVdwUFJHWVhEanJrbHNVZ1lsSzJTdU5aYzVfSGhDWTdSdjBWYkZkaGMtWk41a2t1QXY0c1hoa0gtX09YckZ4aDBIRUw5NnU0MFUwcnVnbGFaYnM4WkxBcmQzOG1nUENsTmVhZ2s0ejh0b18xeWEzVUFqRzVsRWpDYVlBN2w3U3lMY25v?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
