# NVAX Intelligence Report

- ticker: **NVAX**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/NVAX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVAX/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:27:20.527022+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 4, 'rule': 0, 'ai': 1, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261213T113407Z-96ab3a02/NVAX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 4 unique headlines; 4 named publishers; 0 exact duplicates; 4 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 7.4500 |
| Return 1D (%) | -2.1025 |
| Return 1W (%) | -9.0354 |
| Return 1M (%) | -25.3507 |
| Return YTD (%) | 10.8631 |
| Return 1Y (%) | 11.3602 |
| Annualized volatility (%) | 73.6915 |
| Beta vs SPY | 1.8658 |
| Max drawdown (%) | -41.8877 |
| Sharpe (rf=0) | 0.5026 |
| Downside deviation (rf=0, %) | 44.2615 |
| Sortino (rf=0) | 0.8368 |
| Historical VaR 95% (1D, %) | 6.0826 |
| Historical ES 95% (1D, %) | 8.3779 |
| Correlation vs SPY | 0.3899 |
| Tracking error vs SPY (%) | 69.1556 |
| P/E (trailing) | N/A |
| P/B | -5.67 |
| EV/EBITDA | -16.23 |
| Revenue growth (%) | -3.00 |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 5.30 |
| Operating margin (%) | -16.98 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.96 |
| MA50 | 9.6892 |
| Close vs MA50 (%) | -23.1103 |
| MA200 | 9.2427 |
| Close vs MA200 (%) | -19.3963 |
| RSI (14, Wilder) | 34.0636 |
| MACD (12,26) | -0.4923 |
| MACD signal (9) | -0.5227 |
| MACD histogram | 0.0304 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVAX': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 7.4500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.1025 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -9.0354 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -25.3507 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.8631 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.3602 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 73.6915 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 44.2615 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8368 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 6.0826 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 8.3779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3899 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 69.1556 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8658 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -41.8877 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5026 -> Modest risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 5.2970 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: -16.9770 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9563 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.0636 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0304 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -23.1103 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -19.3963 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Novavax (NVAX) Stock Looks Pricey Against Its Current Sales Base
- Summary: Analysts note NVAX’s valuation appears high relative to current sales, suggesting potential downside pressure.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNZWJqTDBkV09VLUJmRlJhRjNCcXpoMDQ3YjFOQ0lrT2k5Yi0yd0QwU0s1bVhxZjZNTGxDNmNteHdneE9la3ZRZnljNXB5cDNDNXd2ZFFOSVFmTGdBajBCaHRHTWFxVjZ0Yl9Wckl2ZGxwWGV0VGtBWU93bW5DdFc5YmkwbzlOQWFZVzA3U2JqRlUteXBjeEltWDBKR09QSVpua3o3R2tyRHU1WkltWWtxOGNfU0ZKZXJTbWhSb1k1eEx4bW9pZzhaSU5nT3JUZko1aDJVSlVhUFjSAd4BQVVfeXFMTjFPVVI4T0ZFSXFPUnVya01RUHBONFBJUnlWekxIdTBqVHhlWS1rdU1CbEFKaU5RR1UxV2d1Mkg5LU54cTJqOEpFTEFfb1lTQjdEUUZpY1lZWXVBV0pTZ0R4S3MyOGV5SGJaTWktbmFIR3UxMWttZk1sWllrMGMzbXc5RGJPMFhOZVBBd0NBNFNXXzZRQmtBN1ZfMnJDaUlUcXV4RGdiMGE2d3czQlFiaUJMWUNBci01VXRSSWZiVnJsbndPUFpPR0dGTDNLUkxudGdHb0lLNzVHNXVQaFZB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVAX** | **N/A** | **-5.67** | **-16.23** | **-3.00** | **1,229,317,120.00 USD** | **11.36** |
| MRNA | N/A | 13.89 | -52.83 | 29.20 | 95,130,435,584.00 USD | 693.49 |
| BNTX | N/A | 1.10 | -8.39 | -15.10 | 21,864,785,920.00 USD | -8.14 |
| GSK | 17.52 | 4.01 | 10.55 | 4.00 | 101,338,144,768.00 USD | 6.54 |

Peers fetched as_of: 2026-12-13; NVAX reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-05
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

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
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 68,298,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): -31,376,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1000694/000100069426000022/nvax-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNZWJqTDBkV09VLUJmRlJhRjNCcXpoMDQ3YjFOQ0lrT2k5Yi0yd0QwU0s1bVhxZjZNTGxDNmNteHdneE9la3ZRZnljNXB5cDNDNXd2ZFFOSVFmTGdBajBCaHRHTWFxVjZ0Yl9Wckl2ZGxwWGV0VGtBWU93bW5DdFc5YmkwbzlOQWFZVzA3U2JqRlUteXBjeEltWDBKR09QSVpua3o3R2tyRHU1WkltWWtxOGNfU0ZKZXJTbWhSb1k1eEx4bW9pZzhaSU5nT3JUZko1aDJVSlVhUFjSAd4BQVVfeXFMTjFPVVI4T0ZFSXFPUnVya01RUHBONFBJUnlWekxIdTBqVHhlWS1rdU1CbEFKaU5RR1UxV2d1Mkg5LU54cTJqOEpFTEFfb1lTQjdEUUZpY1lZWXVBV0pTZ0R4S3MyOGV5SGJaTWktbmFIR3UxMWttZk1sWllrMGMzbXc5RGJPMFhOZVBBd0NBNFNXXzZRQmtBN1ZfMnJDaUlUcXV4RGdiMGE2d3czQlFiaUJMWUNBci01VXRSSWZiVnJsbndPUFpPR0dGTDNLUkxudGdHb0lLNzVHNXVQaFZB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
