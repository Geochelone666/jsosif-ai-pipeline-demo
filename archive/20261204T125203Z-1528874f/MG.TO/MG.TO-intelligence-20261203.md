# MG.TO Intelligence Report

- ticker: **MG.TO**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/MG.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MG.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:07:32.247289+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 3, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/MG.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 3 unique headlines; 3 named publishers; 0 exact duplicates; 3 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 92.1100 |
| Return 1D (%) | 3.9147 |
| Return 1W (%) | 2.9507 |
| Return 1M (%) | 5.2447 |
| Return YTD (%) | 29.8015 |
| Return 1Y (%) | 37.5464 |
| Annualized volatility (%) | 37.4685 |
| Beta vs SPY | 1.0855 |
| Max drawdown (%) | -22.7904 |
| Sharpe (rf=0) | 1.0361 |
| Downside deviation (rf=0, %) | 21.9438 |
| Sortino (rf=0) | 1.7691 |
| Historical VaR 95% (1D, %) | 3.0163 |
| Historical ES 95% (1D, %) | 4.2735 |
| Correlation vs SPY | 0.4337 |
| Tracking error vs SPY (%) | 34.0754 |
| P/E (trailing) | 21.62 |
| P/B | 1.47 |
| EV/EBITDA | 6.67 |
| Revenue growth (%) | -3.90 |
| Forward P/E (estimate) | 8.31 |
| Gross margin (%) | 15.18 |
| Operating margin (%) | 5.74 |
| Return on equity (%) | 7.09 |
| Free cash flow yield (%) | N/A |
| MA50 | 89.6253 |
| Close vs MA50 (%) | 2.7723 |
| MA200 | 87.3558 |
| Close vs MA200 (%) | 5.4424 |
| RSI (14, Wilder) | 56.6341 |
| MACD (12,26) | 0.3384 |
| MACD signal (9) | -0.1125 |
| MACD histogram | 0.4509 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MG.TO': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 92.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.9147 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.9507 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.2447 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.8015 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 37.5464 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 37.4685 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9438 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7691 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0163 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2735 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4337 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.0754 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.0855 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.7904 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0361 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.3112 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 15.1770 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 5.7440 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 7.0910 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.6221 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.6341 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.4509 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.7723 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.4424 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Magna International (TSE:MG) Stock: Insider Uwe Paul-Ernst Geissinger Sells 18,219 Shares
- Summary: Insider Uwe Paul-Ernst Geissinger sold 18,219 shares of Magna International, indicating a potential shift in ownership stakes.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNU09FdE5CUnlaQXdhSWpWU3RzNDZDNnV6bUhWandUQk9wSGJoWmF3c0FOb2hablhhakltZ2xqT1NyQlVnUFhMbkJWNzZBcWJMQkxXR2ZtckU5cHBqVDVFRlJmTkM3ZTJrTGtWNjVBdmxTRHJwN2lBN29lY2RaVE53OThVcU9TUTMtQUVibzU3STA2UXNVaEJKWldWdzJYWFVSejVybGkxRFZPLXZTXzF2cWl4V25BTjJxRkZoYW00S1JnVF8tVUV1QnRQMURCbHM2c0NSWjl4QW1sVGEyMGJZMg?oc=5>

### Magna International Inc. (MGA) Stock Price, News, Quote & History
- Summary: Provides current stock price and historical data for Magna International.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiUEFVX3lxTE43ckIxQWRvOGtLdV8yZF9Ebm5ESVhDVGpjaEwtNjkyVUJmLV9ZRUJLd2gtZUVDZmJtVy1aOE5XUU83clZsanBYR3ZsdUJRdXpG?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MG.TO** | **21.62** | **1.47** | **6.67** | **-3.90** | **23,799,705,600.00 CAD** | **37.55** |
| APTV | 10.63 | 0.88 | 3.97 | 2.30 | 7,704,488,960.00 USD | -51.26 |
| BWA | 21.64 | 1.85 | 6.07 | -2.90 | 10,518,640,640.00 USD | 22.61 |
| LEA | 9.02 | 1.00 | 4.57 | 1.60 | 4,989,321,728.00 USD | -2.88 |

Peers fetched as_of: 2026-12-03; MG.TO reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-30
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNU09FdE5CUnlaQXdhSWpWU3RzNDZDNnV6bUhWandUQk9wSGJoWmF3c0FOb2hablhhakltZ2xqT1NyQlVnUFhMbkJWNzZBcWJMQkxXR2ZtckU5cHBqVDVFRlJmTkM3ZTJrTGtWNjVBdmxTRHJwN2lBN29lY2RaVE53OThVcU9TUTMtQUVibzU3STA2UXNVaEJKWldWdzJYWFVSejVybGkxRFZPLXZTXzF2cWl4V25BTjJxRkZoYW00S1JnVF8tVUV1QnRQMURCbHM2c0NSWjl4QW1sVGEyMGJZMg?oc=5
- https://news.google.com/rss/articles/CBMiUEFVX3lxTE43ckIxQWRvOGtLdV8yZF9Ebm5ESVhDVGpjaEwtNjkyVUJmLV9ZRUJLd2gtZUVDZmJtVy1aOE5XUU83clZsanBYR3ZsdUJRdXpG?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
