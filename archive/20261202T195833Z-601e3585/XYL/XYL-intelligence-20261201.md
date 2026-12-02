# XYL Intelligence Report

- ticker: **XYL**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/XYL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/XYL/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:14:46.005327+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 2, 'rule': 0, 'ai': 1, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/XYL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 2 unique headlines; 1 named publishers; 0 exact duplicates; 2 HTTPS source links; largest publisher share 100.0%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 97.9100 |
| Return 1D (%) | 2.1705 |
| Return 1W (%) | 2.8683 |
| Return 1M (%) | 6.4363 |
| Return YTD (%) | -26.9757 |
| Return 1Y (%) | -28.6676 |
| Annualized volatility (%) | 30.8086 |
| Beta vs SPY | 0.5241 |
| Max drawdown (%) | -38.9486 |
| Sharpe (rf=0) | -0.9425 |
| Downside deviation (rf=0, %) | 25.1285 |
| Sortino (rf=0) | -1.1555 |
| Historical VaR 95% (1D, %) | 2.9628 |
| Historical ES 95% (1D, %) | 5.0929 |
| Correlation vs SPY | 0.2555 |
| Tracking error vs SPY (%) | 30.6318 |
| P/E (trailing) | 21.75 |
| P/B | 2.20 |
| EV/EBITDA | 12.73 |
| Revenue growth (%) | -3.00 |
| Forward P/E (estimate) | 16.83 |
| Gross margin (%) | 39.32 |
| Operating margin (%) | 15.51 |
| Return on equity (%) | 9.76 |
| Free cash flow yield (%) | 5.38 |
| MA50 | 99.3447 |
| Close vs MA50 (%) | -1.4441 |
| MA200 | 111.9662 |
| Close vs MA200 (%) | -12.5540 |
| RSI (14, Wilder) | 52.1601 |
| MACD (12,26) | -0.9481 |
| MACD signal (9) | -1.4896 |
| MACD histogram | 0.5415 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'XYL': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 97.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.1705 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.8683 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.4363 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -26.9757 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -28.6676 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.8086 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.1285 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.1555 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9628 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.0929 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2555 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.6318 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5241 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -38.9486 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9425 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.8338 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 39.3200 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.5090 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.7560 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.3800 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.7517 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.1601 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5415 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.4441 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.5540 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Did Guidance Cut Just Shift Xylem (XYL) Stock's Investment Narrative?
- Summary: Xylem's recent guidance cut may alter investor perception, potentially impacting short-term stock performance.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxONDgxNzE1dkNrMUZMdm9BdFBDV2JqSWQ3aUhFNjdOckpBRW1lLVdyWHR3ZnBEYkFnZkEySXhURWpYU29mSGl0TWU1U0JfRmVxOGFXMUhHYU5yN3VpaFJscUU5V3lkbC1ocjQ4NDBMZm5aNnNLSjBEa1gzM3FZYXNMUUloaWxDZ0tMX3Y2MUJoTElEUWNIM1RvSWNwS0d5ZDhKRWxQTW5EZV9YQUZ3cnlLX2JILWNVajQ2cVBVbGpJLU16SXR20gHKAUFVX3lxTE9MZjdzOGNLd1QyYUp0RE84NlBtRWZVVUFXY1VVT0c3cW82dnlzRGZJX0lUVGRRMFdZNXRrZWJlSmZ5VUdEamhURVRGUkZxOU1vSW9LWWRWZ01VeVhvMEJabEFvby1vQ1FDZUoxaUxxWjZfZjF3RzRiRjFFSjJpeWxyWmxMS3JMVnJEenFCR0tOcTZvSkFUZUVCUGlfem1ocldzZDAtSFRvYXJVWUVTU05yVW95YUpCXy00NWY4QmI5UmdMWlJDWmxnTWc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **XYL** | **21.75** | **2.20** | **12.73** | **-3.00** | **22,497,722,368.00 USD** | **-28.67** |
| AOS | 18.17 | 4.81 | 11.75 | -0.20 | 8,764,293,120.00 USD | 0.91 |
| PH | 31.92 | 7.56 | 23.10 | 17.90 | 120,669,585,408.00 USD | 12.92 |
| DOV | 24.01 | 3.69 | 15.15 | 7.50 | 28,200,290,304.00 USD | 15.47 |

Peers fetched as_of: 2026-12-01; XYL reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-27
- Revenue (latest available single quarter): 2,201,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 291,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1524472/000152447226000148/xyl-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMixAFBVV95cUxONDgxNzE1dkNrMUZMdm9BdFBDV2JqSWQ3aUhFNjdOckpBRW1lLVdyWHR3ZnBEYkFnZkEySXhURWpYU29mSGl0TWU1U0JfRmVxOGFXMUhHYU5yN3VpaFJscUU5V3lkbC1ocjQ4NDBMZm5aNnNLSjBEa1gzM3FZYXNMUUloaWxDZ0tMX3Y2MUJoTElEUWNIM1RvSWNwS0d5ZDhKRWxQTW5EZV9YQUZ3cnlLX2JILWNVajQ2cVBVbGpJLU16SXR20gHKAUFVX3lxTE9MZjdzOGNLd1QyYUp0RE84NlBtRWZVVUFXY1VVT0c3cW82dnlzRGZJX0lUVGRRMFdZNXRrZWJlSmZ5VUdEamhURVRGUkZxOU1vSW9LWWRWZ01VeVhvMEJabEFvby1vQ1FDZUoxaUxxWjZfZjF3RzRiRjFFSjJpeWxyWmxMS3JMVnJEenFCR0tOcTZvSkFUZUVCUGlfem1ocldzZDAtSFRvYXJVWUVTU05yVW95YUpCXy00NWY4QmI5UmdMWlJDWmxnTWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
