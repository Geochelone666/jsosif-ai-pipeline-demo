# SHOP.TO Intelligence Report

- ticker: **SHOP.TO**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/SHOP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SHOP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:54:20.827203+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 1, 'ai': 0, 'unknown': 2, 'irrelevant': 2})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/SHOP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 4 named publishers; 0 exact duplicates; 5 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 243.7300 |
| Return 1D (%) | 0.3128 |
| Return 1W (%) | 10.7260 |
| Return 1M (%) | 15.2769 |
| Return YTD (%) | 10.2851 |
| Return 1Y (%) | 8.6383 |
| Annualized volatility (%) | 59.6214 |
| Beta vs SPY | 1.5471 |
| Max drawdown (%) | -44.0932 |
| Sharpe (rf=0) | 0.4363 |
| Downside deviation (rf=0, %) | 40.9335 |
| Sortino (rf=0) | 0.6355 |
| Historical VaR 95% (1D, %) | 5.8360 |
| Historical ES 95% (1D, %) | 7.8058 |
| Correlation vs SPY | 0.4010 |
| Tracking error vs SPY (%) | 55.7407 |
| P/E (trailing) | 107.85 |
| P/B | 17.51 |
| EV/EBITDA | 119.41 |
| Revenue growth (%) | 31.60 |
| Forward P/E (estimate) | 70.44 |
| Gross margin (%) | 47.49 |
| Operating margin (%) | 18.07 |
| Return on equity (%) | 16.83 |
| Free cash flow yield (%) | N/A |
| MA50 | 218.4744 |
| Close vs MA50 (%) | 11.5600 |
| MA200 | 185.6761 |
| Close vs MA200 (%) | 31.2662 |
| RSI (14, Wilder) | 67.6019 |
| MACD (12,26) | 7.4941 |
| MACD signal (9) | 1.9262 |
| MACD histogram | 5.5678 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SHOP.TO': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 243.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3128 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.7260 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 15.2769 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.2851 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 8.6383 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 59.6214 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 40.9335 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6355 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.8360 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.8058 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4010 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 55.7407 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.5471 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -44.0932 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4363 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 70.4358 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 47.4910 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 18.0700 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 16.8330 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 107.8451 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 67.6019 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 5.5678 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 11.5600 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 31.2662 -> Clearly above the moving-average trend level.

## TAILWINDS

### Shopify's stock is setting up for a big move higher. Here's what the charts say
- Summary: Shopify's stock is setting up for a big move higher. Here's what the charts say
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOZE0yNmE4SHF5TS16Y1hiaEVYRHlzV0hDaUJETHlCZlRldjJuZWtWRG1kSzB6b0lmS1pUU0dQZzY5UTAxQUFZazkzMlFuNlYzSnhpNHBnd2lMUGgyQWVPakhrNlpheEJrMXY1NWttbFdDWVNCTlJrU3NIRGVzZXNlUU1HSm9fYWhGUk1BNTIwTm5tN3ktZjhLVjNSc211R2hTV1JRRW9FbHJwVlB4bjRYMjd4aw?oc=5>

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SHOP.TO** | **107.85** | **17.51** | **119.41** | **31.60** | **313,564,004,352.00 CAD** | **8.64** |
| WIX | N/A | -1.47 | -22.11 | 12.90 | 2,519,904,768.00 USD | -42.47 |
| CRM | 13.97 | 3.05 | 12.20 | 13.40 | 124,788,924,416.00 USD | -37.98 |
| GDDY | 13.98 | -89.52 | 10.51 | 6.00 | 11,564,220,416.00 USD | -18.50 |

Peers fetched as_of: 2026-12-16; SHOP.TO reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMiswFBVV95cUxOZE0yNmE4SHF5TS16Y1hiaEVYRHlzV0hDaUJETHlCZlRldjJuZWtWRG1kSzB6b0lmS1pUU0dQZzY5UTAxQUFZazkzMlFuNlYzSnhpNHBnd2lMUGgyQWVPakhrNlpheEJrMXY1NWttbFdDWVNCTlJrU3NIRGVzZXNlUU1HSm9fYWhGUk1BNTIwTm5tN3ktZjhLVjNSc211R2hTV1JRRW9FbHJwVlB4bjRYMjd4aw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
