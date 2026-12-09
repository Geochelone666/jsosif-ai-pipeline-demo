# AMTM Intelligence Report

- ticker: **AMTM**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/AMTM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMTM/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:39:23.006428+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/AMTM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 6 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 24.8700 |
| Return 1D (%) | -1.8160 |
| Return 1W (%) | 3.7114 |
| Return 1M (%) | 17.0353 |
| Return YTD (%) | -14.2414 |
| Return 1Y (%) | -13.7058 |
| Annualized volatility (%) | 44.5181 |
| Beta vs SPY | 0.7270 |
| Max drawdown (%) | -51.7186 |
| Sharpe (rf=0) | -0.1137 |
| Downside deviation (rf=0, %) | 29.9925 |
| Sortino (rf=0) | -0.1688 |
| Historical VaR 95% (1D, %) | 3.8323 |
| Historical ES 95% (1D, %) | 5.9321 |
| Correlation vs SPY | 0.2470 |
| Tracking error vs SPY (%) | 43.3355 |
| P/E (trailing) | 18.42 |
| P/B | 1.25 |
| EV/EBITDA | 9.49 |
| Revenue growth (%) | -7.80 |
| Forward P/E (estimate) | 8.23 |
| Gross margin (%) | 10.45 |
| Operating margin (%) | 4.25 |
| Return on equity (%) | 7.07 |
| Free cash flow yield (%) | 7.30 |
| MA50 | 21.3600 |
| Close vs MA50 (%) | 16.4326 |
| MA200 | 23.0359 |
| Close vs MA200 (%) | 7.9617 |
| RSI (14, Wilder) | 62.6046 |
| MACD (12,26) | 1.0664 |
| MACD signal (9) | 0.8795 |
| MACD histogram | 0.1869 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMTM': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 24.8700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.8160 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7114 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 17.0353 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -14.2414 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -13.7058 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.5181 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 29.9925 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1688 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8323 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9321 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2470 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.3355 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7270 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.7186 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1137 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.2312 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 10.4520 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.2530 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 7.0690 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.2982 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.4222 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.6046 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1869 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 16.4326 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.9617 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amentum Holdings (AMTM) puts 13 director nominees and a proposal to end supermajority voting rules on the ballot.
- Summary: Amentum is presenting 13 director nominees and a proposal to eliminate supermajority voting rules to shareholders.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNWkdiRTJqQWxHZVJ4UmdhdURUamY3UmY0VGVaQTFYQ3Q2SXM3WVpuTVJ3dklyeG9WY1gyRUp2eHRQTVhZa3ZoSGIwalcxMDZDUi10Ry11ZngxdGFMSkdhc0FrakpiR0k5N05TdndqVzN1T3BiZGw0NjdoWnBmLWxySVZad0l6UFIxRTc3X3RGUExYYThYcGM0aVlJcllTa0M1cVNVcFZyQzJRd2F1eU0tb0QwMTBZVE10?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Amentum Holdings (NYSE:AMTM) Stock Forecast & Analyst Predictions
- Summary: Analyst predictions for AMTM stock are discussed, offering future outlook insights.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNV2JRWlpweUhYbExCWkZBRTRIMGFYdTRpWE9ZakRudWdKWkJwUmtGRXpnV3NocjJfU0VSZUktQUF4a3h6c19odmF6TzczMHNxd1FmSDYwY2FvNndiSWFJNVM5UzFLQVQ3Vl9lNGNIUWRCMTk4WFY0RTBGby1GUjFwdFJ1ZWZiTUF0ZG1Yb3lR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMTM** | **18.42** | **1.25** | **9.49** | **-7.80** | **6,088,815,104.00 USD** | **-13.71** |
| LDOS | 12.72 | 3.36 | 9.69 | 3.60 | 17,363,505,152.00 USD | -22.43 |
| CACI | 29.52 | 3.51 | 17.09 | 8.20 | 16,341,025,792.00 USD | 23.97 |
| SAIC | 18.26 | 4.59 | 12.00 | 3.50 | 7,010,758,656.00 USD | 71.12 |

Peers fetched as_of: 2026-12-08; AMTM reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNWkdiRTJqQWxHZVJ4UmdhdURUamY3UmY0VGVaQTFYQ3Q2SXM3WVpuTVJ3dklyeG9WY1gyRUp2eHRQTVhZa3ZoSGIwalcxMDZDUi10Ry11ZngxdGFMSkdhc0FrakpiR0k5N05TdndqVzN1T3BiZGw0NjdoWnBmLWxySVZad0l6UFIxRTc3X3RGUExYYThYcGM0aVlJcllTa0M1cVNVcFZyQzJRd2F1eU0tb0QwMTBZVE10?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNV2JRWlpweUhYbExCWkZBRTRIMGFYdTRpWE9ZakRudWdKWkJwUmtGRXpnV3NocjJfU0VSZUktQUF4a3h6c19odmF6TzczMHNxd1FmSDYwY2FvNndiSWFJNVM5UzFLQVQ3Vl9lNGNIUWRCMTk4WFY0RTBGby1GUjFwdFJ1ZWZiTUF0ZG1Yb3lR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
