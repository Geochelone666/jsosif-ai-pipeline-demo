# SHOP.TO Intelligence Report

- ticker: **SHOP.TO**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-22**
- Quant sources: https://finance.yahoo.com/quote/SHOP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SHOP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:51:16.431239+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 1, 'ai': 1, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/SHOP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 5 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 252.4800 |
| Return 1D (%) | 1.1903 |
| Return 1W (%) | 3.9141 |
| Return 1M (%) | 42.5716 |
| Return YTD (%) | 14.2443 |
| Return 1Y (%) | 8.1841 |
| Annualized volatility (%) | 59.7090 |
| Beta vs SPY | 1.4511 |
| Max drawdown (%) | -44.0070 |
| Sharpe (rf=0) | 0.4295 |
| Downside deviation (rf=0, %) | 40.9578 |
| Sortino (rf=0) | 0.6261 |
| Historical VaR 95% (1D, %) | 5.8360 |
| Historical ES 95% (1D, %) | 7.8058 |
| Correlation vs SPY | 0.3836 |
| Tracking error vs SPY (%) | 56.1780 |
| P/E (trailing) | 112.71 |
| P/B | 18.14 |
| EV/EBITDA | 123.76 |
| Revenue growth (%) | 31.60 |
| Forward P/E (estimate) | 72.96 |
| Gross margin (%) | 47.49 |
| Operating margin (%) | 18.07 |
| Return on equity (%) | 16.83 |
| Free cash flow yield (%) | N/A |
| MA50 | 218.7848 |
| Close vs MA50 (%) | 15.4011 |
| MA200 | 186.9859 |
| Close vs MA200 (%) | 35.0262 |
| RSI (14, Wilder) | 69.4569 |
| MACD (12,26) | 10.8926 |
| MACD signal (9) | 6.5315 |
| MACD histogram | 4.3612 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SHOP.TO': 308, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 252.4800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1903 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.9141 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 42.5716 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.2443 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 8.1841 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 59.7090 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 40.9578 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6261 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.8360 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.8058 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3836 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 56.1780 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.4511 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -44.0070 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4295 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 72.9645 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 47.4910 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.0700 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 16.8330 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 112.7143 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 69.4569 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.3612 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 15.4011 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 35.0262 -> Clearly above the moving-average trend level.

## TAILWINDS

### Shopify's stock is setting up for a big move higher. Here's what the charts say
- Summary: Shopify's stock is setting up for a big move higher. Here's what the charts say
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOZE0yNmE4SHF5TS16Y1hiaEVYRHlzV0hDaUJETHlCZlRldjJuZWtWRG1kSzB6b0lmS1pUU0dQZzY5UTAxQUFZazkzMlFuNlYzSnhpNHBnd2lMUGgyQWVPakhrNlpheEJrMXY1NWttbFdDWVNCTlJrU3NIRGVzZXNlUU1HSm9fYWhGUk1BNTIwTm5tN3ktZjhLVjNSc211R2hTV1JRRW9FbHJwVlB4bjRYMjd4aw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Shopify Inc Stock (SHOP) Closed Up by 4.79% on Dec 21: A Full Analysis
- Summary: Shopify shares rose 4.79% on Dec 21, reflecting positive market sentiment.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOUEhUUVQwVzNZZmNIeXFFN2JDdnl5aFBabzZMQU1MS3NGWjhNTE8yWnNqRFMwRFJUakl6WDdsWTRqUHFHOFVhaldRZk16WGkwUDdKeVQtTTBwdFBGeEFqZ1I4dTZsTnlTeVUtaGZGZ2FrQW5SdTliSXpYT2R2Nk5fcGcwbTVSRVdHOEYw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SHOP.TO** | **112.71** | **18.14** | **123.76** | **31.60** | **324,821,057,536.00 CAD** | **8.18** |
| WIX | N/A | -1.52 | -22.62 | 12.90 | 2,601,108,992.00 USD | -44.65 |
| CRM | 13.79 | 3.01 | 12.07 | 13.40 | 123,133,239,296.00 USD | -39.65 |
| GDDY | 13.99 | -92.48 | 10.80 | 6.00 | 11,945,483,264.00 USD | -20.40 |

Peers fetched as_of: 2026-12-22; SHOP.TO reuses existing data (market data as_of: 2026-12-22); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMiswFBVV95cUxOZE0yNmE4SHF5TS16Y1hiaEVYRHlzV0hDaUJETHlCZlRldjJuZWtWRG1kSzB6b0lmS1pUU0dQZzY5UTAxQUFZazkzMlFuNlYzSnhpNHBnd2lMUGgyQWVPakhrNlpheEJrMXY1NWttbFdDWVNCTlJrU3NIRGVzZXNlUU1HSm9fYWhGUk1BNTIwTm5tN3ktZjhLVjNSc211R2hTV1JRRW9FbHJwVlB4bjRYMjd4aw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOUEhUUVQwVzNZZmNIeXFFN2JDdnl5aFBabzZMQU1MS3NGWjhNTE8yWnNqRFMwRFJUakl6WDdsWTRqUHFHOFVhaldRZk16WGkwUDdKeVQtTTBwdFBGeEFqZ1I4dTZsTnlTeVUtaGZGZ2FrQW5SdTliSXpYT2R2Nk5fcGcwbTVSRVdHOEYw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
