# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:17:18.965924+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 8 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 107.6700 |
| Return 1D (%) | 2.5819 |
| Return 1W (%) | 1.5755 |
| Return 1M (%) | 8.3526 |
| Return YTD (%) | 26.2991 |
| Return 1Y (%) | 25.5188 |
| Annualized volatility (%) | 25.5533 |
| Beta vs SPY | 0.4962 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.0204 |
| Downside deviation (rf=0, %) | 16.7830 |
| Sortino (rf=0) | 1.5536 |
| Historical VaR 95% (1D, %) | 2.5317 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2931 |
| Tracking error vs SPY (%) | 25.5871 |
| P/E (trailing) | 62.60 |
| P/B | 5.71 |
| EV/EBITDA | 27.72 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.64 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.85 |
| MA50 | 95.4836 |
| Close vs MA50 (%) | 12.7628 |
| MA200 | 88.1804 |
| Close vs MA200 (%) | 22.1020 |
| RSI (14, Wilder) | 67.6168 |
| MACD (12,26) | 2.7819 |
| MACD signal (9) | 3.2471 |
| MACD histogram | -0.4652 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 107.6700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.5819 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.5755 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 8.3526 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.2991 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.5188 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.5533 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.7830 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5536 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5317 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2931 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.5871 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4962 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0204 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.6354 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8500 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 62.5988 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 67.6168 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4652 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.7628 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.1020 -> Clearly above the moving-average trend level.

## TAILWINDS

### Edwards Lifesciences Stock Hits 52-Week High - Here's Why
- Summary: Shares reach 52‑week peak, indicating strong investor confidence.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQcFZyRkFyR1Q3dFc2OVFPczVTYUVjY3lWZVcyNmN3UF9mSEVLOTY3VEh6eURqRmxoTEdTUmtJS3kwbkE0WDJVVFFyODJteE8wcjF0WUQ0NEFobElYU3JmYVl5VHBZZzRwbnBmcm5tanBjaDhaaUhiR0Jtb0gxcThCR1c0c1JWUlgybG9Kd3BZUDU2cFJwZEpXY1QweURIZU5jZ0t2NjlfLWNLZmVydTVQdg?oc=5>

### Edwards Lifesciences stock hits 52-week high at 108.02 USD
- Summary: Stock climbs to 52‑week high at $108.02, reflecting positive market sentiment.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5>

### Edwards Lifesciences to present at Deutsche Bank Healthcare Summit
- Summary: Edwards Lifesciences will showcase its latest innovations at the Deutsche Bank Healthcare Summit, potentially boosting investor confidence.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPVkZKYi1yNWlqUm1MNTNqNTFBUm5rNjFVSWhlbVdtTWRtSFZkcnpyQmtHRGNCdnVXRXNteXJXdk52X3FvX3MyandMazY4Wkc1MXVROW5fR3RHdkljamJoekpJdFQ5aTdiVjJTWUptSE11MW5WMHpHOGJ2aVR6c2RjaFlPcUoxbVh5YzdidmlpLVEwdnJ0Qm9fU3pwQW9mN3BmM1JYVkpsQS1HLXRjck1MOHl2OUFqZWpa?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Edwards Lifesciences Outlines Strategy to Advance Structural Heart Patient Care at Annual Investor Conference
- Summary: Company presents new strategy to improve structural heart care, signaling future growth.
- Date: 2026-12-04 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOVTBvcnBqVl81Rk9kS2dyd0NMRmVMWS1QVzZuelp5ZW9GalZCUE5zb01TLU5mVVdoaHJSVjd6c3NIZlVjMjFibGJ3UUtGZVFHUWhnY3ROVXNyZndtRUU3Q3A0MC14M2NOUlpkNHA4YWdPM3N2ZU42enVsR2l2ZGlSRUtVdUtoZV9VTF8yXzdoM3Brc2NGNFAzc0tqTW9aQUZfSWZiV0VwTWpLa3FQVkl5dTVsRG8wVWY2bVZxd3dVcw?oc=5>

## RISKS

### Is Edwards Lifesciences (EW) Fully Priced Following Its New $750 Million Credit Agreement?
- Summary: EW announces a new $750M credit agreement, potentially affecting liquidity and financial flexibility.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNZDV5Sk1FWU92d0g4OWFkdjZmcjMzRXJhNldLUVlIeXg2cWRCNDllRjhQZ21KYnBjc1NRTVA3eE1BZjk1bU5WUlUyTTBJZmVTRm1QTUVWLXFObzRoN21xUF8tUDJlR2xnN3ZMQ1pDNkNIZl9Rc2lFeEtaTjJTaGJEbTBkaW14anp1RnJtSUFkWkRUNnFydkYxUWRTT01qQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **62.60** | **5.71** | **27.72** | **10.50** | **61,910,249,472.00 USD** | **25.52** |
| MDT | 23.11 | 2.40 | 13.15 | 4.50 | 115,354,746,880.00 USD | -4.72 |
| BSX | 18.58 | 2.54 | 13.78 | 1.40 | 65,182,814,208.00 USD | -53.98 |
| ABT | 38.74 | 3.52 | 18.11 | 14.50 | 179,792,855,040.00 USD | -15.16 |

Peers fetched as_of: 2026-12-04; EW reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,715,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 307,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1099800/000109980026000054/ew-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisAFBVV95cUxQcFZyRkFyR1Q3dFc2OVFPczVTYUVjY3lWZVcyNmN3UF9mSEVLOTY3VEh6eURqRmxoTEdTUmtJS3kwbkE0WDJVVFFyODJteE8wcjF0WUQ0NEFobElYU3JmYVl5VHBZZzRwbnBmcm5tanBjaDhaaUhiR0Jtb0gxcThCR1c0c1JWUlgybG9Kd3BZUDU2cFJwZEpXY1QweURIZU5jZ0t2NjlfLWNLZmVydTVQdg?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPVkZKYi1yNWlqUm1MNTNqNTFBUm5rNjFVSWhlbVdtTWRtSFZkcnpyQmtHRGNCdnVXRXNteXJXdk52X3FvX3MyandMazY4Wkc1MXVROW5fR3RHdkljamJoekpJdFQ5aTdiVjJTWUptSE11MW5WMHpHOGJ2aVR6c2RjaFlPcUoxbVh5YzdidmlpLVEwdnJ0Qm9fU3pwQW9mN3BmM1JYVkpsQS1HLXRjck1MOHl2OUFqZWpa?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOVTBvcnBqVl81Rk9kS2dyd0NMRmVMWS1QVzZuelp5ZW9GalZCUE5zb01TLU5mVVdoaHJSVjd6c3NIZlVjMjFibGJ3UUtGZVFHUWhnY3ROVXNyZndtRUU3Q3A0MC14M2NOUlpkNHA4YWdPM3N2ZU42enVsR2l2ZGlSRUtVdUtoZV9VTF8yXzdoM3Brc2NGNFAzc0tqTW9aQUZfSWZiV0VwTWpLa3FQVkl5dTVsRG8wVWY2bVZxd3dVcw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNZDV5Sk1FWU92d0g4OWFkdjZmcjMzRXJhNldLUVlIeXg2cWRCNDllRjhQZ21KYnBjc1NRTVA3eE1BZjk1bU5WUlUyTTBJZmVTRm1QTUVWLXFObzRoN21xUF8tUDJlR2xnN3ZMQ1pDNkNIZl9Rc2lFeEtaTjJTaGJEbTBkaW14anp1RnJtSUFkWkRUNnFydkYxUWRTT01qQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
