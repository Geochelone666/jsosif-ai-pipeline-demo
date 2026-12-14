# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:32:24.731273+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261213T113407Z-96ab3a02/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 5 named publishers; 0 exact duplicates; 5 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 521.3800 |
| Return 1D (%) | -0.6100 |
| Return 1W (%) | -4.7429 |
| Return 1M (%) | -4.6890 |
| Return YTD (%) | 15.0035 |
| Return 1Y (%) | 16.9197 |
| Annualized volatility (%) | 30.3361 |
| Beta vs SPY | 0.4186 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.6674 |
| Downside deviation (rf=0, %) | 19.1634 |
| Sortino (rf=0) | 1.0566 |
| Historical VaR 95% (1D, %) | 2.9659 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2125 |
| Tracking error vs SPY (%) | 30.9657 |
| P/E (trailing) | 33.92 |
| P/B | 6.32 |
| EV/EBITDA | 25.95 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.18 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.77 |
| MA50 | 528.4270 |
| Close vs MA50 (%) | -1.3336 |
| MA200 | 489.2599 |
| Close vs MA200 (%) | 6.5650 |
| RSI (14, Wilder) | 44.4748 |
| MACD (12,26) | -0.3371 |
| MACD signal (9) | 1.5915 |
| MACD histogram | -1.9286 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 521.3800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6100 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.7429 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.6890 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.0035 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.9197 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.3361 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.1634 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0566 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9659 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2125 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.9657 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4186 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6674 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.1774 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7685 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.9219 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.4748 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.9286 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.3336 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.5650 -> Clearly above the moving-average trend level.

## TAILWINDS

### Brokers Suggest Investing in Vertex (VRTX): Read This Before Placing a Bet
- Summary: Brokers recommend investing in Vertex, suggesting potential upside.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQRVV3M1lDOWJVX3FmWVJEcjZxUDNuNTM3YlBRV0hQbWc5SkEtUXJ3cTV1ejl1UW4wOE1ZVUpMUFZ5bHFkNl84V2VDNUVlQTNYaGtOajFtaVNhdjhzNVlqOG8xUjdSOVl6U0o0cVkwM1hSQlgyQ2NYeXNpWmJmUmZDVTZBUk9tdkhNNjhMZ0xmSQ?oc=5>

### 5 Big Funds Bought Vertex Pharmaceuticals Last Quarter, While 6 Sold. Who’s Right?
- Summary: Large funds bought and sold Vertex shares, indicating market activity.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOUXoxQnUwZXBxYjU1ZkktUHFzWWZsMXd5Qzc2MDBXMDRRQktiaDBSb3ZWNDdjZ2g0QUhnaDhRUlNQa2hkVDcyZktCVWdOV1RmdHVXanBOemVYemhtQ1h4ZlV6ZEhhdXE5dTZucXM0OE8tZWRScHJNQjZKV2Ixb2tWZlpGRG1SdHo0MTk5QXRveHhjNVpfX2xTNjNhbFRtVHRRUUF1N1NSYw?oc=5>

### Vertex Pharmaceuticals Incorporated (VRTX) is Attracting Investor Attention: Here is What You Should Know
- Summary: Vertex is drawing investor interest, indicating potential positive market sentiment and possible stock movement.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNZ3c5NmkxRnk5dE1acnZXX0pJdHg2a2htYlVhRVZZdVN6MFpwUlJFQzRhMWEwNGd1TF9ob1ppckRjb1NDTEgxSi1GVHY0ZFdRd3djaUtkT2trMjE1Sm1udFdaeXRLT2NwZkljdTZwRzdKRkRhUUhsUkI1NE1CV19xaWVHdHF1T3dJcFVpUnBGMF91elRtQW9pSl9GNGQ2Vk9EZDRYUmFJRGU0N2lZYVliOURmaGpCbjA?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **33.92** | **6.32** | **25.95** | **11.80** | **132,189,478,912.00 USD** | **16.92** |
| REGN | 23.01 | 3.12 | 17.33 | 36.30 | 107,699,560,448.00 USD | 40.09 |
| BIIB | 130.67 | 2.36 | 15.48 | 10.60 | 44,618,055,680.00 USD | 74.98 |
| AMGN | 27.38 | 17.80 | 16.80 | 8.50 | 255,483,314,176.00 USD | 52.74 |

Peers fetched as_of: 2026-12-13; VRTX reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-13

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijwFBVV95cUxQRVV3M1lDOWJVX3FmWVJEcjZxUDNuNTM3YlBRV0hQbWc5SkEtUXJ3cTV1ejl1UW4wOE1ZVUpMUFZ5bHFkNl84V2VDNUVlQTNYaGtOajFtaVNhdjhzNVlqOG8xUjdSOVl6U0o0cVkwM1hSQlgyQ2NYeXNpWmJmUmZDVTZBUk9tdkhNNjhMZ0xmSQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOUXoxQnUwZXBxYjU1ZkktUHFzWWZsMXd5Qzc2MDBXMDRRQktiaDBSb3ZWNDdjZ2g0QUhnaDhRUlNQa2hkVDcyZktCVWdOV1RmdHVXanBOemVYemhtQ1h4ZlV6ZEhhdXE5dTZucXM0OE8tZWRScHJNQjZKV2Ixb2tWZlpGRG1SdHo0MTk5QXRveHhjNVpfX2xTNjNhbFRtVHRRUUF1N1NSYw?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNZ3c5NmkxRnk5dE1acnZXX0pJdHg2a2htYlVhRVZZdVN6MFpwUlJFQzRhMWEwNGd1TF9ob1ppckRjb1NDTEgxSi1GVHY0ZFdRd3djaUtkT2trMjE1Sm1udFdaeXRLT2NwZkljdTZwRzdKRkRhUUhsUkI1NE1CV19xaWVHdHF1T3dJcFVpUnBGMF91elRtQW9pSl9GNGQ2Vk9EZDRYUmFJRGU0N2lZYVliOURmaGpCbjA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
