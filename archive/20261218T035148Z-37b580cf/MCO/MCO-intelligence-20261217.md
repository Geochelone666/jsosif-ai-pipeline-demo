# MCO Intelligence Report

- ticker: **MCO**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/MCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:16:13.644238+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/MCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 5 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 465.8200 |
| Return 1D (%) | 0.3901 |
| Return 1W (%) | -2.1654 |
| Return 1M (%) | -3.6273 |
| Return YTD (%) | -8.0052 |
| Return 1Y (%) | -5.8243 |
| Annualized volatility (%) | 29.4978 |
| Beta vs SPY | 0.5613 |
| Max drawdown (%) | -23.6059 |
| Sharpe (rf=0) | -0.0566 |
| Downside deviation (rf=0, %) | 21.3113 |
| Sortino (rf=0) | -0.0784 |
| Historical VaR 95% (1D, %) | 2.6706 |
| Historical ES 95% (1D, %) | 4.1568 |
| Correlation vs SPY | 0.3006 |
| Tracking error vs SPY (%) | 28.9750 |
| P/E (trailing) | 30.05 |
| P/B | 24.58 |
| EV/EBITDA | 21.35 |
| Revenue growth (%) | 0.80 |
| Forward P/E (estimate) | 25.05 |
| Gross margin (%) | 74.63 |
| Operating margin (%) | 46.04 |
| Return on equity (%) | 76.74 |
| Free cash flow yield (%) | 3.16 |
| MA50 | 485.5345 |
| Close vs MA50 (%) | -4.0604 |
| MA200 | 467.3659 |
| Close vs MA200 (%) | -0.3308 |
| RSI (14, Wilder) | 41.3804 |
| MACD (12,26) | -5.7894 |
| MACD signal (9) | -2.6627 |
| MACD histogram | -3.1267 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCO': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 465.8200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3901 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.1654 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.6273 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.0052 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.8243 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.4978 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.3113 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0784 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.6706 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1568 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3006 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.9750 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5613 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.6059 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0566 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.0546 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.6330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 46.0370 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 76.7410 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.1557 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.0529 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.3804 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.1267 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.0604 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.3308 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Moody’s Opens Ratings Office in India’s GIFT City
- Summary: Moody's opens ratings office in GIFT City, India, expanding workforce.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNMVpQUExFNjJ3NGJ2OEJ2TVpqVWRkeVYwalFxVE5xZ3hRTS11TnlBNFFqLVc5cGtEM0lBRDlYMzRJNjdFMnJXN3dsR0VBVG9kcEZadjBFcWhZOWk4UUlXQThqNUpxanRKSWJsdGdiMXN6X0FCel9nRXYxS2oxS0p2d1FtZnZ6X041VVl0X3k5dFZSOFAxSldmeUx5T2puOWlwdjhzc05Vbmlidw?oc=5>

### Moody's Opens New GIFT City Office in India: MCO Stock Analysis
- Summary: Moody's opens new office in GIFT City, India, expanding workforce.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNY0I2Z0JaSnNZTDhOVm5MWC1jZU9ITXMtblJqR1pONzR6OUtmOTE3elAyMmNqOHcwbmtCSWJZWEdycFJQcXdEbmlZelR0MVRWbWU4eWotTGx5YXNfdnJfT2hUNTZYdDMwYW5QcWo5LVBaUy1BRUhGdTRDNTlLNl9yRlFqc0xNM0RiVHBKT1RNd3lMcE8tMzRQSXlhR0pwejBIOVE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCO** | **30.05** | **24.58** | **21.35** | **0.80** | **80,318,586,880.00 USD** | **-5.82** |
| SPGI | 27.12 | 6.68 | 17.64 | 6.80 | 131,608,805,376.00 USD | -5.17 |
| MSCI | 33.10 | -14.99 | 25.62 | 12.40 | 45,081,464,832.00 USD | 14.01 |
| FDS | 20.27 | 5.20 | 13.27 | 6.30 | 10,411,348,992.00 USD | 1.47 |

Peers fetched as_of: 2026-12-17; MCO reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-02-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 1,142,100,000.00 USD; period 2019-01-01/2019-03-31; fiscal year/reporting period 2019/Q1
- Net income (latest available single quarter): 734,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1059556/000162828026066731/mco-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNMVpQUExFNjJ3NGJ2OEJ2TVpqVWRkeVYwalFxVE5xZ3hRTS11TnlBNFFqLVc5cGtEM0lBRDlYMzRJNjdFMnJXN3dsR0VBVG9kcEZadjBFcWhZOWk4UUlXQThqNUpxanRKSWJsdGdiMXN6X0FCel9nRXYxS2oxS0p2d1FtZnZ6X041VVl0X3k5dFZSOFAxSldmeUx5T2puOWlwdjhzc05Vbmlidw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNY0I2Z0JaSnNZTDhOVm5MWC1jZU9ITXMtblJqR1pONzR6OUtmOTE3elAyMmNqOHcwbmtCSWJZWEdycFJQcXdEbmlZelR0MVRWbWU4eWotTGx5YXNfdnJfT2hUNTZYdDMwYW5QcWo5LVBaUy1BRUhGdTRDNTlLNl9yRlFqc0xNM0RiVHBKT1RNd3lMcE8tMzRQSXlhR0pwejBIOVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
