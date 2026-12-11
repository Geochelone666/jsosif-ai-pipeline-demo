# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:50:18.039328+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 5 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 524.5800 |
| Return 1D (%) | -3.0477 |
| Return 1W (%) | -1.5335 |
| Return 1M (%) | -4.2545 |
| Return YTD (%) | 15.7094 |
| Return 1Y (%) | 17.9786 |
| Annualized volatility (%) | 30.3288 |
| Beta vs SPY | 0.4195 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.6974 |
| Downside deviation (rf=0, %) | 19.1536 |
| Sortino (rf=0) | 1.1043 |
| Historical VaR 95% (1D, %) | 2.9659 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2130 |
| Tracking error vs SPY (%) | 30.9517 |
| P/E (trailing) | 34.13 |
| P/B | 6.36 |
| EV/EBITDA | 26.11 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.34 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.76 |
| MA50 | 528.1342 |
| Close vs MA50 (%) | -0.6730 |
| MA200 | 489.0537 |
| Close vs MA200 (%) | 7.2643 |
| RSI (14, Wilder) | 45.6004 |
| MACD (12,26) | 0.9667 |
| MACD signal (9) | 2.0737 |
| MACD histogram | -1.1069 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 524.5800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.0477 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.5335 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.2545 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.7094 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.9786 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.3288 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.1536 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1043 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9659 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2130 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.9517 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4195 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6974 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.3381 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7577 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.1301 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.6004 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.1069 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.6730 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.2643 -> Clearly above the moving-average trend level.

## TAILWINDS

### Brokers Suggest Investing in Vertex (VRTX): Read This Before Placing a Bet
- Summary: Brokers recommend investing in Vertex, suggesting potential upside.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQRVV3M1lDOWJVX3FmWVJEcjZxUDNuNTM3YlBRV0hQbWc5SkEtUXJ3cTV1ejl1UW4wOE1ZVUpMUFZ5bHFkNl84V2VDNUVlQTNYaGtOajFtaVNhdjhzNVlqOG8xUjdSOVl6U0o0cVkwM1hSQlgyQ2NYeXNpWmJmUmZDVTZBUk9tdkhNNjhMZ0xmSQ?oc=5>

### 5 Big Funds Bought Vertex Pharmaceuticals Last Quarter, While 6 Sold. Who’s Right?
- Summary: Large funds bought and sold Vertex shares, indicating market activity.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOUXoxQnUwZXBxYjU1ZkktUHFzWWZsMXd5Qzc2MDBXMDRRQktiaDBSb3ZWNDdjZ2g0QUhnaDhRUlNQa2hkVDcyZktCVWdOV1RmdHVXanBOemVYemhtQ1h4ZlV6ZEhhdXE5dTZucXM0OE8tZWRScHJNQjZKV2Ixb2tWZlpGRG1SdHo0MTk5QXRveHhjNVpfX2xTNjNhbFRtVHRRUUF1N1NSYw?oc=5>

### Vertex Pharmaceuticals Stocks Climb 3.02% as CEO Calls FDA Questions Addressable
- Summary: Vertex shares rise after CEO says FDA questions are addressable.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPUWlsb1RMeGliN0xTVkRKc1lVM3JVLV9LczZzNVhkazFRLV9VdGFRMnp1cGdUT2tkYlY4TmgzVnBLU0FLcWphYUFlUDRkTkI0b0lyUkxPQTMxbk56MUwxS2RhT0MyamdBZE9oeTUwZF9DMmVLMjNlSXVVWHlhenlvZ1ZwTGlWMERyeWM2TmNVRDRFVUZtRzg1cDRGSEM4eUdCeEpXb05MeEZ2M1ppMGh5bHM0SkplejlGUGtnQURoNWZzTzZmQWl2bzdCU00zcVFnZ0poVFdn?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **34.13** | **6.36** | **26.11** | **11.80** | **133,000,798,208.00 USD** | **17.98** |
| REGN | 22.35 | 3.10 | 17.24 | 36.30 | 107,130,593,280.00 USD | 43.30 |
| BIIB | 130.48 | 2.35 | 15.46 | 10.60 | 44,554,493,952.00 USD | 69.76 |
| AMGN | 27.34 | 17.78 | 16.79 | 8.50 | 255,131,729,920.00 USD | 53.50 |

Peers fetched as_of: 2026-12-10; VRTX reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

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
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPUWlsb1RMeGliN0xTVkRKc1lVM3JVLV9LczZzNVhkazFRLV9VdGFRMnp1cGdUT2tkYlY4TmgzVnBLU0FLcWphYUFlUDRkTkI0b0lyUkxPQTMxbk56MUwxS2RhT0MyamdBZE9oeTUwZF9DMmVLMjNlSXVVWHlhenlvZ1ZwTGlWMERyeWM2TmNVRDRFVUZtRzg1cDRGSEM4eUdCeEpXb05MeEZ2M1ppMGh5bHM0SkplejlGUGtnQURoNWZzTzZmQWl2bzdCU00zcVFnZ0poVFdn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
