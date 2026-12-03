# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:52:36.090562+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 8 named publishers; 1 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-11-29

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 136.6300 |
| Return 1D (%) | 0.8116 |
| Return 1W (%) | 3.1481 |
| Return 1M (%) | 6.8256 |
| Return YTD (%) | 36.0820 |
| Return 1Y (%) | 37.1340 |
| Annualized volatility (%) | 22.0991 |
| Beta vs SPY | 0.3417 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.5455 |
| Downside deviation (rf=0, %) | 14.5089 |
| Sortino (rf=0) | 2.3540 |
| Historical VaR 95% (1D, %) | 1.8632 |
| Historical ES 95% (1D, %) | 2.9374 |
| Correlation vs SPY | 0.2316 |
| Tracking error vs SPY (%) | 23.8439 |
| P/E (trailing) | 31.61 |
| P/B | 2.60 |
| EV/EBITDA | 17.20 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 23.14 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.30 |
| MA50 | 127.4230 |
| Close vs MA50 (%) | 7.2255 |
| MA200 | 122.2197 |
| Close vs MA200 (%) | 11.7905 |
| RSI (14, Wilder) | 65.6726 |
| MACD (12,26) | 1.9235 |
| MACD signal (9) | 1.8228 |
| MACD histogram | 0.1007 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 136.6300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8116 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.1481 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.8256 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 36.0820 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 37.1340 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.0991 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.5089 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3540 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8632 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9374 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2316 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.8439 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3417 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5455 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.1434 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3021 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 31.6074 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 65.6726 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1007 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.2255 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.7905 -> Clearly above the moving-average trend level.

## TAILWINDS

### Why Did Canadian Pacific Kansas City (TSX:CP) Rise 1.559% on December 1, 2026?
- Summary: Shares rose 1.56% amid market optimism.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxObzRvRnZUNUpUY0lUSlFrVFJuV0tHRXM1NFIyZ3d0YkNYTi1ITXZQeWtUSXRYeTBXSjF4aVNWODlPdEpmRk03S3JFbXVlNDlXMG05VVltTFh1R3FjaXU4SURPVHBBb0k0aHJ4VWRpbnNua1RlTVpqNTB5anN3VENGNERZODdNazgxUmZvaG1GWDdjRTAzUmdHM2phOUl5cEpFTE9ndnczRjBqNWs?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Canadian Pacific Kansas City stock holds C$132.05 support amid subdued volatility and mixed signals
- Summary: Technical support level noted for CP.TO shares.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOWEQxaXNBM3JBMlZXN2dXY1Z5TnUyZjAtYkI2dmVHV2FzWTRlZU1HYTNqcmZZdG9jSlJUUXJnQkFRTXJRa2xGTUhWWmJEd0lkTXZKSHozWXhoSVlvekhzUl9adXIyb0VxT0ZSZDEzT2xkVDI5N1RGbkNPOTJaenZCZjZZTllqMndJa0FGNnpR?oc=5>

### Why Canadian Pacific Kansas City (TSX:CP) climbed on the S&P/TSX Composite ahead of renewed Canada–U.S. trade talks
- Summary: Stock climbed ahead of trade talks.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxPMTcyRVFiQzNldXoxZkpZTjFuTW13WGdYR1NrZU5CdlRGd3ZBRnJQSFlZYzJ1ZFB4RW5URjB2TmVzX2ZyN3ZFb0pOMUd4Wkd4STR2TG54VHlOaDBSLUFPRXVOY0FITUJXRjY3b0hqcFhfcUVQMFA5M3hOZTRQRnpBVWp0ZlVyakFTQmMyUjBHcW9QbGtyc18yZFczS0VxZFh6YTVVSE9jWWowWi1SV3Q1U3lyYVh5dmFWMkQyRzlpT2RhTmNXbDBIOG54cXJHZXRueUhaZE1VdmJjUms?oc=5>

### Canadian Pacific EPS Estimates Southbound: Should You Avoid the Stock?
- Summary: EPS estimates suggest cautious outlook.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOUUd1YUNsZVZWdUJWUnpDX09XOEdVYzdRWEttc0l6Tk5aTkNqMUZtcUJGa1g5bUdRY2JKejFxYXNuSEZ4UVlCV21RbzMzTjA4YUwxaHVBWlo2MXpUUm0xZ3IyMU9CV09NaWVZRjZNeEFXLVdSTl9wdXhWNkw5eWE1N2tJZFlTS3pjUHZFVEJaUl9YbGRTblBrQi1kbVJfdG9rZ1BnWjBMcmVqdmo1dXFBOVRzd3BOdGRhXzh4QXNhX1Vzdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **31.61** | **2.60** | **17.20** | **15.20** | **119,007,264,768.00 CAD** | **37.13** |
| CNR.TO | 23.17 | 5.03 | 14.19 | 14.60 | 110,176,878,592.00 CAD | 40.44 |
| UNP | 23.55 | 8.15 | 15.69 | 15.30 | 179,439,861,760.00 USD | 33.46 |
| NSC | 28.35 | 4.54 | 15.80 | 13.60 | 75,965,366,272.00 USD | 17.90 |

Peers fetched as_of: 2026-12-02; CP.TO reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqwFBVV95cUxObzRvRnZUNUpUY0lUSlFrVFJuV0tHRXM1NFIyZ3d0YkNYTi1ITXZQeWtUSXRYeTBXSjF4aVNWODlPdEpmRk03S3JFbXVlNDlXMG05VVltTFh1R3FjaXU4SURPVHBBb0k0aHJ4VWRpbnNua1RlTVpqNTB5anN3VENGNERZODdNazgxUmZvaG1GWDdjRTAzUmdHM2phOUl5cEpFTE9ndnczRjBqNWs?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOWEQxaXNBM3JBMlZXN2dXY1Z5TnUyZjAtYkI2dmVHV2FzWTRlZU1HYTNqcmZZdG9jSlJUUXJnQkFRTXJRa2xGTUhWWmJEd0lkTXZKSHozWXhoSVlvekhzUl9adXIyb0VxT0ZSZDEzT2xkVDI5N1RGbkNPOTJaenZCZjZZTllqMndJa0FGNnpR?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxPMTcyRVFiQzNldXoxZkpZTjFuTW13WGdYR1NrZU5CdlRGd3ZBRnJQSFlZYzJ1ZFB4RW5URjB2TmVzX2ZyN3ZFb0pOMUd4Wkd4STR2TG54VHlOaDBSLUFPRXVOY0FITUJXRjY3b0hqcFhfcUVQMFA5M3hOZTRQRnpBVWp0ZlVyakFTQmMyUjBHcW9QbGtyc18yZFczS0VxZFh6YTVVSE9jWWowWi1SV3Q1U3lyYVh5dmFWMkQyRzlpT2RhTmNXbDBIOG54cXJHZXRueUhaZE1VdmJjUms?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOUUd1YUNsZVZWdUJWUnpDX09XOEdVYzdRWEttc0l6Tk5aTkNqMUZtcUJGa1g5bUdRY2JKejFxYXNuSEZ4UVlCV21RbzMzTjA4YUwxaHVBWlo2MXpUUm0xZ3IyMU9CV09NaWVZRjZNeEFXLVdSTl9wdXhWNkw5eWE1N2tJZFlTS3pjUHZFVEJaUl9YbGRTblBrQi1kbVJfdG9rZ1BnWjBMcmVqdmo1dXFBOVRzd3BOdGRhXzh4QXNhX1Vzdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
