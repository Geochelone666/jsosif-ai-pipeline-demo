# MCO Intelligence Report

- ticker: **MCO**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/MCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:36:34.264278+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 3, 'rule': 0, 'ai': 1, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/MCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 3 unique headlines; 3 named publishers; 0 exact duplicates; 3 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 479.1400 |
| Return 1D (%) | 1.6700 |
| Return 1W (%) | 2.3629 |
| Return 1M (%) | 2.6369 |
| Return YTD (%) | -5.3746 |
| Return 1Y (%) | -3.9131 |
| Annualized volatility (%) | 29.5778 |
| Beta vs SPY | 0.5638 |
| Max drawdown (%) | -23.6059 |
| Sharpe (rf=0) | -0.0323 |
| Downside deviation (rf=0, %) | 21.3522 |
| Sortino (rf=0) | -0.0447 |
| Historical VaR 95% (1D, %) | 2.6775 |
| Historical ES 95% (1D, %) | 4.1568 |
| Correlation vs SPY | 0.3022 |
| Tracking error vs SPY (%) | 29.0307 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 486.1246 |
| Close vs MA50 (%) | -1.4368 |
| MA200 | 467.4392 |
| Close vs MA200 (%) | 2.5032 |
| RSI (14, Wilder) | 49.1476 |
| MACD (12,26) | -4.9441 |
| MACD signal (9) | -3.6056 |
| MACD histogram | -1.3385 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCO': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 479.1400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.6700 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.3629 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.6369 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.3746 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.9131 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.5778 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.3522 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0447 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.6775 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1568 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3022 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0307 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5638 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.6059 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0323 -> Negative risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.1476 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.3385 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.4368 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.5032 -> Slightly above the moving-average trend level.

## TAILWINDS

### Moody's Corp. stock outperforms competitors on strong trading day
- Summary: Moody's shares rise, beating peers in a robust trading session.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxOODJNVEpwdzNONmlxRkZfZkJPaFk1dDdrYkRKaWJ5cjZDSEQtRWZ5b1ljd2RoZWRUSkJkNkc1eTEycjhsVVFYMFkwd3d6TmNRNllLSEdmLVFKWk5FTDgweTB2RFJ4WWU0dnNDd1hfVkhUN3NvWjdLdnlSMi1UU2Vvdlc4SXcwMXZJT3VQdVgzRjhKbGJFdXhkOTBrSDZudHVydnhhX2tpRWJ4UWhVSkhwdl9hejcwQzFhMUwzMWwyMG5QY010SW9FcGQtODhyU3pNdUJ3U3lKd01DZw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCO** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **-3.91** |
| SPGI | N/A | N/A | N/A | N/A | N/A unknown currency | -3.16 |
| MSCI | N/A | N/A | N/A | N/A | N/A unknown currency | 13.70 |
| FDS | N/A | N/A | N/A | N/A | N/A unknown currency | 6.78 |

Peers fetched as_of: 2026-12-21; MCO reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-02-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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

- https://news.google.com/rss/articles/CBMi2gFBVV95cUxOODJNVEpwdzNONmlxRkZfZkJPaFk1dDdrYkRKaWJ5cjZDSEQtRWZ5b1ljd2RoZWRUSkJkNkc1eTEycjhsVVFYMFkwd3d6TmNRNllLSEdmLVFKWk5FTDgweTB2RFJ4WWU0dnNDd1hfVkhUN3NvWjdLdnlSMi1UU2Vvdlc4SXcwMXZJT3VQdVgzRjhKbGJFdXhkOTBrSDZudHVydnhhX2tpRWJ4UWhVSkhwdl9hejcwQzFhMUwzMWwyMG5QY010SW9FcGQtODhyU3pNdUJ3U3lKd01DZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
