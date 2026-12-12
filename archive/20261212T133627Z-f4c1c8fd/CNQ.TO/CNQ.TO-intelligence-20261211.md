# CNQ.TO Intelligence Report

- ticker: **CNQ.TO**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/CNQ.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CNQ.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:44:32.684856+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 1, 'ai': 3, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/CNQ.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 2}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 2 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 87.5%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 63.6400 |
| Return 1D (%) | -5.2694 |
| Return 1W (%) | -5.0149 |
| Return 1M (%) | -8.6813 |
| Return YTD (%) | 40.8604 |
| Return 1Y (%) | 45.4211 |
| Annualized volatility (%) | 32.5551 |
| Beta vs SPY | -0.3857 |
| Max drawdown (%) | -19.7526 |
| Sharpe (rf=0) | 1.3192 |
| Downside deviation (rf=0, %) | 23.3720 |
| Sortino (rf=0) | 1.8375 |
| Historical VaR 95% (1D, %) | 3.5775 |
| Historical ES 95% (1D, %) | 5.0077 |
| Correlation vs SPY | -0.1834 |
| Tracking error vs SPY (%) | 38.5517 |
| P/E (trailing) | 9.39 |
| P/B | 2.77 |
| EV/EBITDA | 6.80 |
| Revenue growth (%) | 34.40 |
| Forward P/E (estimate) | 10.88 |
| Gross margin (%) | 52.92 |
| Operating margin (%) | 30.67 |
| Return on equity (%) | 32.38 |
| Free cash flow yield (%) | 9.40 |
| MA50 | 70.1502 |
| Close vs MA50 (%) | -9.2804 |
| MA200 | 65.2501 |
| Close vs MA200 (%) | -2.4675 |
| RSI (14, Wilder) | 34.8788 |
| MACD (12,26) | -0.9053 |
| MACD signal (9) | -1.0281 |
| MACD histogram | 0.1228 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CNQ.TO': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 63.6400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -5.2694 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.0149 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.6813 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 40.8604 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 45.4211 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 32.5551 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.3720 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8375 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.5775 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.0077 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1834 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5517 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3857 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.7526 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3192 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.8757 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.9160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 30.6740 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.3850 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 9.4025 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.3864 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.8788 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1228 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -9.2804 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.4675 -> Slightly below the moving-average trend level.

## TAILWINDS

### Canadian Natural Resources Limited (CNQ.TO) Stock Price, News, Quote & History
- Summary: Provides current stock price and historical data for CNQ.TO.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiVEFVX3lxTE1ucFUzRG1QUnlkM0ROR2dQTWZYV0d1Y0ZLV3ZEZXpQNHNVZGIzbTlweHV6MGZGMGJ2aWdwZmRrWGhaWlJvOHJHYXMzSFp0VVI0clBucA?oc=5>

### Canadian Natural Resources (TSX:CNQ) Stock Forecast & Analyst Predictions
- Summary: Shares analyst forecasts and predictions for CNQ.TO's future performance.
- Date: 2026-12-06 | Impact: low | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNb3NHSGpLSWFVcFRSMWhNMGNNdVhHemhYaXhiLUFEUFpsbnFEdkhSbnU3VDZRWU9YNGpvMjJ4U3B5azk5OXZ1anpiXzdnVjUtbWlBSng2U0JEamhNLWdkMmNiNHZQX1ZxMXcwTHE1RHpSanJmOERTOFpsTVdHcHNWRjlOX1loRmhzS2FXZ3AxMG0?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Canadian Natural Resources Has Raised Its Dividend for 26 Straight Years – Here Is What Makes It Stand Out
- Summary: Canadian Natural Resources Has Raised Its Dividend for 26 Straight Years – Here Is What Makes It Stand Out
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPVUNfYndIZlRhclVWend1NDhBb1QwVDhBamxVb1B2NUhhZGp4V05XY3loSFd1ZDB3YnV3R3RZQVVjZjdTRVo5aUpJMEJOcGZRM0E5RnVRMFdJUEN4bXE0TnpKS0FxMmQ1TzV4YnU1NXNRR0xpMHhjQmxwOXFub1g2OVh5VDV2eFRTQWtRVF82MlYtYzBkRUE?oc=5>

### Canadian Natural Resources vs. Suncor: The Better Dividend Stock to Own in 2027
- Summary: Canadian Natural Resources is highlighted as a superior dividend-paying stock compared to Suncor, suggesting potential long-term income benefits for investors.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQU3ZlWVdmbzdBNU12Q0tmMlp4dlV5QUpGSHR0ZnZ4VlVuVzdMQW82Q3pKbm9UNnBpVHJoNWtwUmw4bUFOQkpyRzFCa0tnaFgzeDRIV2lCN0xLNlIwdnpUaFVjQWFhWlA2LURrVEo3R3ZVYUZzWWZ0X3dvT2ZsWlNPWmZ5WXZUaVlzWTRkV19n?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CNQ.TO** | **9.39** | **2.77** | **6.80** | **34.40** | **129,515,667,456.00 CAD** | **45.42** |
| SU.TO | 9.81 | 2.15 | 5.11 | 50.40 | 106,292,535,296.00 CAD | 55.64 |
| IMO.TO | 13.05 | 3.16 | 8.14 | 34.90 | 77,405,216,768.00 CAD | 31.65 |
| CVE.TO | 7.84 | 1.89 | 4.51 | 21.10 | 67,804,745,728.00 CAD | 55.14 |

Peers fetched as_of: 2026-12-11; CNQ.TO reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-05
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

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

- https://news.google.com/rss/articles/CBMiVEFVX3lxTE1ucFUzRG1QUnlkM0ROR2dQTWZYV0d1Y0ZLV3ZEZXpQNHNVZGIzbTlweHV6MGZGMGJ2aWdwZmRrWGhaWlJvOHJHYXMzSFp0VVI0clBucA?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNb3NHSGpLSWFVcFRSMWhNMGNNdVhHemhYaXhiLUFEUFpsbnFEdkhSbnU3VDZRWU9YNGpvMjJ4U3B5azk5OXZ1anpiXzdnVjUtbWlBSng2U0JEamhNLWdkMmNiNHZQX1ZxMXcwTHE1RHpSanJmOERTOFpsTVdHcHNWRjlOX1loRmhzS2FXZ3AxMG0?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPVUNfYndIZlRhclVWend1NDhBb1QwVDhBamxVb1B2NUhhZGp4V05XY3loSFd1ZDB3YnV3R3RZQVVjZjdTRVo5aUpJMEJOcGZRM0E5RnVRMFdJUEN4bXE0TnpKS0FxMmQ1TzV4YnU1NXNRR0xpMHhjQmxwOXFub1g2OVh5VDV2eFRTQWtRVF82MlYtYzBkRUE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQU3ZlWVdmbzdBNU12Q0tmMlp4dlV5QUpGSHR0ZnZ4VlVuVzdMQW82Q3pKbm9UNnBpVHJoNWtwUmw4bUFOQkpyRzFCa0tnaFgzeDRIV2lCN0xLNlIwdnpUaFVjQWFhWlA2LURrVEo3R3ZVYUZzWWZ0X3dvT2ZsWlNPWmZ5WXZUaVlzWTRkV19n?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
