# BMO.TO Intelligence Report

- ticker: **BMO.TO**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/BMO.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BMO.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:55:36.236843+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 2, 'unknown': 4, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/BMO.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 6 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 208.8400 |
| Return 1D (%) | -0.1912 |
| Return 1W (%) | -7.7032 |
| Return 1M (%) | -14.0470 |
| Return YTD (%) | 20.8259 |
| Return 1Y (%) | 19.9377 |
| Annualized volatility (%) | 20.7396 |
| Beta vs SPY | 0.7771 |
| Max drawdown (%) | -18.4504 |
| Sharpe (rf=0) | 0.9838 |
| Downside deviation (rf=0, %) | 14.4886 |
| Sortino (rf=0) | 1.4083 |
| Historical VaR 95% (1D, %) | 2.1758 |
| Historical ES 95% (1D, %) | 2.7797 |
| Correlation vs SPY | 0.5790 |
| Tracking error vs SPY (%) | 17.4058 |
| P/E (trailing) | 16.44 |
| P/B | 1.70 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 4.30 |
| Forward P/E (estimate) | 11.38 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 38.62 |
| Return on equity (%) | 10.76 |
| Free cash flow yield (%) | N/A |
| MA50 | 232.8509 |
| Close vs MA50 (%) | -10.3117 |
| MA200 | 226.2296 |
| Close vs MA200 (%) | -7.6867 |
| RSI (14, Wilder) | 26.6195 |
| MACD (12,26) | -6.3460 |
| MACD signal (9) | -4.5065 |
| MACD histogram | -1.8395 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BMO.TO': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 208.8400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1912 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.7032 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -14.0470 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.8259 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.9377 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.7396 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.4886 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4083 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1758 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7797 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5790 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 17.4058 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7771 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.4504 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9838 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.3782 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.6210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.7570 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.4441 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 26.6195 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.8395 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.3117 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -7.6867 -> Clearly below the moving-average trend level.

## TAILWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

### Bank of Montreal (TSX:BMO) Stock Forecast & Analyst Predictions
- Summary: Analysts provide price forecasts for BMO, offering guidance on future performance.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZy1ELXkyXzdfdGV3TlE4TFdHXzQ4SnplaFJoRDFBTUM3Q0FMVVVuc2l0SlF0NnhGY3NPN21mc250WnJJb3NFbWNFdzUtQzVnZDJFcFBsajVaa25MbmNqMVZWaEJmaFVVcTFoNDhsRXZBT3JCb2JIVV9tSTUtcmFoZUlB?oc=5>

### Bank of Montreal (BMO) Stock Forecast and Price Target 2026
- Summary: Forecasts include a 2026 price target, indicating long‑term expectations for BMO.
- Date: 2026-12-11 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE5McWpTTE00UW9ialdUWVJXd25NWDFyQ1BYMEpuVmduX0cwNVA3Q1o5RlJFNUFldmJHUTVHVGdreGc4bHVpVlpJNVV6RFJpOXNURzBJTGlyMG5lZmh1ZE4wUA?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BMO.TO** | **16.44** | **1.70** | **N/A** | **4.30** | **144,133,029,888.00 CAD** | **19.94** |
| RY.TO | 16.21 | 2.66 | N/A | 7.00 | 353,754,218,496.00 CAD | 15.36 |
| TD.TO | 15.52 | 2.05 | N/A | 8.10 | 249,665,060,864.00 CAD | 25.64 |
| BNS.TO | 13.92 | 1.57 | N/A | 6.30 | 136,318,271,488.00 CAD | 17.01 |

Peers fetched as_of: 2026-12-16; BMO.TO reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-02
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZy1ELXkyXzdfdGV3TlE4TFdHXzQ4SnplaFJoRDFBTUM3Q0FMVVVuc2l0SlF0NnhGY3NPN21mc250WnJJb3NFbWNFdzUtQzVnZDJFcFBsajVaa25MbmNqMVZWaEJmaFVVcTFoNDhsRXZBT3JCb2JIVV9tSTUtcmFoZUlB?oc=5
- https://news.google.com/rss/articles/CBMiYEFVX3lxTE5McWpTTE00UW9ialdUWVJXd25NWDFyQ1BYMEpuVmduX0cwNVA3Q1o5RlJFNUFldmJHUTVHVGdreGc4bHVpVlpJNVV6RFJpOXNURzBJTGlyMG5lZmh1ZE4wUA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
