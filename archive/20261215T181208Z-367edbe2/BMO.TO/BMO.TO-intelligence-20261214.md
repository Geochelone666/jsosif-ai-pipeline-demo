# BMO.TO Intelligence Report

- ticker: **BMO.TO**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/BMO.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BMO.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:20:56.515218+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/BMO.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 5 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 210.8800 |
| Return 1D (%) | -2.3478 |
| Return 1W (%) | -7.1627 |
| Return 1M (%) | -14.6304 |
| Return YTD (%) | 22.0062 |
| Return 1Y (%) | 19.9537 |
| Annualized volatility (%) | 20.8070 |
| Beta vs SPY | 0.7845 |
| Max drawdown (%) | -17.6538 |
| Sharpe (rf=0) | 0.9692 |
| Downside deviation (rf=0, %) | 14.5527 |
| Sortino (rf=0) | 1.3857 |
| Historical VaR 95% (1D, %) | 2.1770 |
| Historical ES 95% (1D, %) | 2.7797 |
| Correlation vs SPY | 0.5803 |
| Tracking error vs SPY (%) | 17.4158 |
| P/E (trailing) | 16.48 |
| P/B | 1.70 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 4.30 |
| Forward P/E (estimate) | 11.40 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 38.62 |
| Return on equity (%) | 10.76 |
| Free cash flow yield (%) | N/A |
| MA50 | 233.8409 |
| Close vs MA50 (%) | -9.8190 |
| MA200 | 226.0739 |
| Close vs MA200 (%) | -6.7208 |
| RSI (14, Wilder) | 27.9797 |
| MACD (12,26) | -5.0193 |
| MACD signal (9) | -3.6128 |
| MACD histogram | -1.4065 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BMO.TO': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 210.8800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.3478 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.1627 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -14.6304 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 22.0062 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.9537 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.8070 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.5527 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3857 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1770 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7797 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5803 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 17.4158 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7845 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.6538 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9692 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.4043 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.6210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.7570 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.4819 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 27.9797 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.4065 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -9.8190 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.7208 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Bank of Montreal (TSX:BMO) Stock Forecast & Analyst Predictions
- Summary: Analysts provide price forecasts for BMO, offering guidance on future performance.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZy1ELXkyXzdfdGV3TlE4TFdHXzQ4SnplaFJoRDFBTUM3Q0FMVVVuc2l0SlF0NnhGY3NPN21mc250WnJJb3NFbWNFdzUtQzVnZDJFcFBsajVaa25MbmNqMVZWaEJmaFVVcTFoNDhsRXZBT3JCb2JIVV9tSTUtcmFoZUlB?oc=5>

### Bank of Montreal (BMO) Stock Forecast and Price Target 2026
- Summary: Forecasts include a 2026 price target, indicating long‑term expectations for BMO.
- Date: 2026-12-11 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE5McWpTTE00UW9ialdUWVJXd25NWDFyQ1BYMEpuVmduX0cwNVA3Q1o5RlJFNUFldmJHUTVHVGdreGc4bHVpVlpJNVV6RFJpOXNURzBJTGlyMG5lZmh1ZE4wUA?oc=5>

### Bank of Montreal Stock (TSX: BMO): Price, Forecast & Targets
- Summary: Price forecasts and targets for BMO are discussed, providing guidance for investors.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiUEFVX3lxTE9DcHlOWWliZ0pBOXN1c19ocDdYMWpSbHE0a3FMc2YzTVY5eXdLbHhuN1dSZDA1LXNNenlxYU5tYWROVlJYWXJVX3RILWRaLXRP?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BMO.TO** | **16.48** | **1.70** | **N/A** | **4.30** | **144,464,314,368.00 CAD** | **19.95** |
| RY.TO | 16.11 | 2.64 | N/A | 7.00 | 351,621,611,520.00 CAD | 15.75 |
| TD.TO | 15.40 | 2.04 | N/A | 8.10 | 248,463,900,672.00 CAD | 25.52 |
| BNS.TO | 13.76 | 1.56 | N/A | 6.30 | 135,507,435,520.00 CAD | 16.85 |

Peers fetched as_of: 2026-12-14; BMO.TO reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-02
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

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
- https://news.google.com/rss/articles/CBMiUEFVX3lxTE9DcHlOWWliZ0pBOXN1c19ocDdYMWpSbHE0a3FMc2YzTVY5eXdLbHhuN1dSZDA1LXNNenlxYU5tYWROVlJYWXJVX3RILWRaLXRP?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
