# AMTM Intelligence Report

- ticker: **AMTM**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/AMTM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMTM/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:17:12.197653+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 0, 'ai': 3, 'unknown': 1, 'irrelevant': 1})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/AMTM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 5 named publishers; 1 exact duplicates; 5 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-08

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 24.8600 |
| Return 1D (%) | -0.7981 |
| Return 1W (%) | -1.8555 |
| Return 1M (%) | 13.2574 |
| Return YTD (%) | -14.2759 |
| Return 1Y (%) | -16.3526 |
| Annualized volatility (%) | 44.4953 |
| Beta vs SPY | 0.6750 |
| Max drawdown (%) | -51.7186 |
| Sharpe (rf=0) | -0.1575 |
| Downside deviation (rf=0, %) | 30.0273 |
| Sortino (rf=0) | -0.2334 |
| Historical VaR 95% (1D, %) | 3.8360 |
| Historical ES 95% (1D, %) | 5.9321 |
| Correlation vs SPY | 0.2341 |
| Tracking error vs SPY (%) | 43.5486 |
| P/E (trailing) | 18.01 |
| P/B | 1.23 |
| EV/EBITDA | 9.40 |
| Revenue growth (%) | -7.80 |
| Forward P/E (estimate) | 8.11 |
| Gross margin (%) | 10.45 |
| Operating margin (%) | 4.25 |
| Return on equity (%) | 7.07 |
| Free cash flow yield (%) | 7.41 |
| MA50 | 21.8898 |
| Close vs MA50 (%) | 13.5689 |
| MA200 | 22.9337 |
| Close vs MA200 (%) | 8.3992 |
| RSI (14, Wilder) | 60.9403 |
| MACD (12,26) | 0.9360 |
| MACD signal (9) | 0.9351 |
| MACD histogram | 0.0009 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMTM': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 24.8600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7981 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.8555 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 13.2574 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -14.2759 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -16.3526 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.4953 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.0273 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2334 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8360 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9321 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2341 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.5486 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.6750 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.7186 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1575 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.1088 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 10.4520 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.2530 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 7.0690 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.4084 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.0147 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.9403 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0009 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 13.5689 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.3992 -> Clearly above the moving-average trend level.

## TAILWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## HEADWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## CATALYSTS

### Amentum Holdings unit secures $15.7M Navy base operations modification (AMTM)
- Summary: Amentum wins a $15.7M contract modification for Navy base operations.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQanFvS2ZxRHJudWVZc0hWTl9QaGYxd3lxNW9Tb01PNE5wZFh3Qi0tWkRfY3ctMHhJUllfU0U2elNYeU52bWM2OUVhb193VkVwTmNBd2RjUzJtRVlqYlNKRnV5aFloR2VpbGR0cDF4YTNUSTlPVTkzOTlGUFdUYnBJUmctcUxrZ0RSSm5FaEkzQW1PY0RnMkh3Njc0WmgwX2diVXFlRGN2WmJXQQ?oc=5>

### Amentum Holdings (NYSE:AMTM) Stock Forecast & Analyst Predictions
- Summary: Analysts project future stock performance for Amentum.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNV2JRWlpweUhYbExCWkZBRTRIMGFYdTRpWE9ZakRudWdKWkJwUmtGRXpnV3NocjJfU0VSZUktQUF4a3h6c19odmF6TzczMHNxd1FmSDYwY2FvNndiSWFJNVM5UzFLQVQ3Vl9lNGNIUWRCMTk4WFY0RTBGby1GUjFwdFJ1ZWZiTUF0ZG1Yb3lR?oc=5>

### Analysts Offer Insights on Industrial Goods Companies: Allegiant Travel Company (ALGT) and Amentum Holdings, Inc. (AMTM)
- Summary: Analysts discuss Amentum alongside other industrial firms.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwJBVV95cUxNZm5mRWhlb05SRmVoZzFxdlFpX0hmNlFHbUU5TXhNQ2lMQlFhVUZRYm9RUXFQS1RTajJmbTIwZGVrd29MS3p0YWNQeS04eGp0R1RWYXBzV0dEUnVMUmJ4UG5ES3BtQ2xXZktIdjBiZTE2aUJ0Yk1odm5oTmplbk43ZlpVZ1FZQ2x2LVI5eFZhd0NwdFJrTTlIVktZVlJlZE9fNmFjODJMTm5TdmZWQ3ByLU5mVGRXWW1zeTBDLUIxV1V1a0JDQUFlUWstOTNSWnlvRTFuTEFOcXBIN0ZGdHF0R1dERkE2bXBmZ2FnVUZwMXVDTnJSLUM5d29OTDdfUjNZRTlJZl9SR0Jhb2hZRzk1Y1NneF83dlZZNnFuZHE1MVVMUUNHQ2Jj?oc=5>

## RISKS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMTM** | **18.01** | **1.23** | **9.40** | **-7.80** | **5,998,229,504.00 USD** | **-16.35** |
| LDOS | 11.68 | 3.18 | 9.31 | 3.60 | 16,452,204,544.00 USD | -25.32 |
| CACI | 29.09 | 3.39 | 16.61 | 8.20 | 15,742,639,104.00 USD | 26.26 |
| SAIC | 16.29 | 4.10 | 11.05 | 3.50 | 6,254,494,720.00 USD | 57.68 |

Peers fetched as_of: 2026-12-15; AMTM reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-24
- Revenue (latest available single quarter): 3,490,000,000.00 USD; period 2026-04-04/2026-07-03; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 66,000,000.00 USD; period 2026-04-04/2026-07-03; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2011286/000162828026075740/amtm-20261002.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQanFvS2ZxRHJudWVZc0hWTl9QaGYxd3lxNW9Tb01PNE5wZFh3Qi0tWkRfY3ctMHhJUllfU0U2elNYeU52bWM2OUVhb193VkVwTmNBd2RjUzJtRVlqYlNKRnV5aFloR2VpbGR0cDF4YTNUSTlPVTkzOTlGUFdUYnBJUmctcUxrZ0RSSm5FaEkzQW1PY0RnMkh3Njc0WmgwX2diVXFlRGN2WmJXQQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNV2JRWlpweUhYbExCWkZBRTRIMGFYdTRpWE9ZakRudWdKWkJwUmtGRXpnV3NocjJfU0VSZUktQUF4a3h6c19odmF6TzczMHNxd1FmSDYwY2FvNndiSWFJNVM5UzFLQVQ3Vl9lNGNIUWRCMTk4WFY0RTBGby1GUjFwdFJ1ZWZiTUF0ZG1Yb3lR?oc=5
- https://news.google.com/rss/articles/CBMipwJBVV95cUxNZm5mRWhlb05SRmVoZzFxdlFpX0hmNlFHbUU5TXhNQ2lMQlFhVUZRYm9RUXFQS1RTajJmbTIwZGVrd29MS3p0YWNQeS04eGp0R1RWYXBzV0dEUnVMUmJ4UG5ES3BtQ2xXZktIdjBiZTE2aUJ0Yk1odm5oTmplbk43ZlpVZ1FZQ2x2LVI5eFZhd0NwdFJrTTlIVktZVlJlZE9fNmFjODJMTm5TdmZWQ3ByLU5mVGRXWW1zeTBDLUIxV1V1a0JDQUFlUWstOTNSWnlvRTFuTEFOcXBIN0ZGdHF0R1dERkE2bXBmZ2FnVUZwMXVDTnJSLUM5d29OTDdfUjNZRTlJZl9SR0Jhb2hZRzk1Y1NneF83dlZZNnFuZHE1MVVMUUNHQ2Jj?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
