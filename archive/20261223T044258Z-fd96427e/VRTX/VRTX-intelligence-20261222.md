# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:54:27.758510+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 0, 'ai': 3, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 7 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 524.1400 |
| Return 1D (%) | -0.1562 |
| Return 1W (%) | -1.0123 |
| Return 1M (%) | 1.7708 |
| Return YTD (%) | 15.6123 |
| Return 1Y (%) | 14.8926 |
| Annualized volatility (%) | 30.4442 |
| Beta vs SPY | 0.4137 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.5805 |
| Downside deviation (rf=0, %) | 19.2642 |
| Sortino (rf=0) | 0.9174 |
| Historical VaR 95% (1D, %) | 2.9682 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2154 |
| Tracking error vs SPY (%) | 31.1487 |
| P/E (trailing) | 33.67 |
| P/B | 6.27 |
| EV/EBITDA | 25.75 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 25.98 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.78 |
| MA50 | 530.7116 |
| Close vs MA50 (%) | -1.2383 |
| MA200 | 490.7160 |
| Close vs MA200 (%) | 6.8113 |
| RSI (14, Wilder) | 46.7811 |
| MACD (12,26) | -2.9435 |
| MACD signal (9) | -1.4374 |
| MACD histogram | -1.5062 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 524.1400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1562 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.0123 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.7708 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.6123 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 14.8926 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.4442 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.2642 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9174 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9682 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2154 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.1487 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4137 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5805 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.9796 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7820 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.6656 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.7811 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.5062 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.2383 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.8113 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### How Casgevy Sales Growth At Vertex Pharmaceuticals (VRTX) Has Changed Its Investment Story
- Summary: Vertex’s Casgevy sales growth signals stronger revenue prospects, potentially boosting investor confidence and stock performance.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE01VUhYNkJSRURFZVUzZTVfQVZkX3JFYlBJMGtJQTFLZ0JVYUdRbFlmVjE2Y1JSZ0pMRl9kc05VRWZLSUNoQnVHSUxYSGRBRkVqN2dmZHlaUGw?oc=5>

### VRTX: Vertex Pharmaceuticals Incorporated filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Vertex filed an 8‑K reporting leadership changes and financial statements, providing updated corporate governance and financial data.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5>

### Vertex Provides Update on Phase 1/2 GALILEO Study of VX-670 in Myotonic Dystrophy Type 1
- Summary: Vertex reports interim data from its Phase 1/2 GALILEO study of VX-670 for myotonic dystrophy type 1.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNOXU1TlMtbnhUcjI0a0JJTTRpUGZHTUtJUUdyYUs5U2hWQ1pBY0pYUTlqdGRteTE2Z1JvT21SN1I0R1AtS1BNaWd0ZzM3Y2VqaXNFWVBvczFsX0lzWnE3OXdHaUJIOTdBN2loX2h6MDV4UC1fNmlnZWwzZFRrNnVJazhRUU9hOW15WG04MkhrZ0lTdU8yZUNIeGxWQVljTlk5RXFj?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **33.67** | **6.27** | **25.75** | **11.80** | **131,190,538,240.00 USD** | **14.89** |
| REGN | 22.82 | 3.09 | 17.18 | 36.30 | 106,777,837,568.00 USD | 34.76 |
| BIIB | 127.98 | 2.33 | 15.32 | 10.60 | 44,078,514,176.00 USD | 70.13 |
| AMGN | 27.26 | 17.60 | 16.64 | 8.50 | 252,584,017,920.00 USD | 47.39 |

Peers fetched as_of: 2026-12-22; VRTX reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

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

- https://news.google.com/rss/articles/CBMiWEFVX3lxTE01VUhYNkJSRURFZVUzZTVfQVZkX3JFYlBJMGtJQTFLZ0JVYUdRbFlmVjE2Y1JSZ0pMRl9kc05VRWZLSUNoQnVHSUxYSGRBRkVqN2dmZHlaUGw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNOXU1TlMtbnhUcjI0a0JJTTRpUGZHTUtJUUdyYUs5U2hWQ1pBY0pYUTlqdGRteTE2Z1JvT21SN1I0R1AtS1BNaWd0ZzM3Y2VqaXNFWVBvczFsX0lzWnE3OXdHaUJIOTdBN2loX2h6MDV4UC1fNmlnZWwzZFRrNnVJazhRUU9hOW15WG04MkhrZ0lTdU8yZUNIeGxWQVljTlk5RXFj?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
