# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T05:06:55.128382+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 7 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 105.8500 |
| Return 1D (%) | -0.0472 |
| Return 1W (%) | 0.3318 |
| Return 1M (%) | 3.9273 |
| Return YTD (%) | 24.1642 |
| Return 1Y (%) | 23.5699 |
| Annualized volatility (%) | 25.4372 |
| Beta vs SPY | 0.4538 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 0.9253 |
| Downside deviation (rf=0, %) | 16.6688 |
| Sortino (rf=0) | 1.4120 |
| Historical VaR 95% (1D, %) | 2.5358 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2828 |
| Tracking error vs SPY (%) | 25.8899 |
| P/E (trailing) | 61.87 |
| P/B | 5.61 |
| EV/EBITDA | 27.21 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.08 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.88 |
| MA50 | 99.8872 |
| Close vs MA50 (%) | 5.9695 |
| MA200 | 89.3973 |
| Close vs MA200 (%) | 18.4040 |
| RSI (14, Wilder) | 56.5287 |
| MACD (12,26) | 1.4090 |
| MACD signal (9) | 1.8890 |
| MACD histogram | -0.4800 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 105.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0472 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3318 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.9273 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.1642 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 23.5699 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4372 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6688 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4120 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5358 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2828 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.8899 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4538 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9253 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.0799 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8829 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 61.8655 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.5287 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4800 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.9695 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 18.4040 -> Clearly above the moving-average trend level.

## TAILWINDS

### Edwards Lifesciences Corporation Market Cap – BMV:EW
- Summary: Market cap data for EW.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMic0FVX3lxTFAwX2ZRdWdiQ2lpZFlaRGpsU0tNQWpuckdKTU1uNnRPS1Jva3pKRDJsUlpwY3B4dmRXWWlaT2JJdmF5bGgzYnR4bVktVE9VVUVxRlpLWnlsclRhbFRFa1hkXzFEZjEwRjJnZHptajQ3ODJ3Qnc?oc=5>

## HEADWINDS

### Annette Bruls EW insider trades and holdings
- Summary: Insider holdings disclosed.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiZEFVX3lxTE16VkdqVkQxTTdQekdVLXMyR3VnR2FyQ1czNEpnOERaYXA4Qm5Fd0NRX3VOS3Z1RVUzb3B1NEZIU1c4eXM2WkhQb09oQ0QyR2xOb0lPazk3S19TeGlyV2tESTlZekQ?oc=5>

## CATALYSTS

### Edwards Lifesciences (NYSE:EW) Stock Forecast & Analyst Predictions
- Summary: Analysts project future earnings and stock performance for Edwards Lifesciences, offering guidance on potential growth and valuation trends.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNVURZUTZibGZKdmdBdVlyWVkxWVh5TkdvcnNFQkZTSTl1T2wxX0N5bENtQU5XZTN0YzZmSFBXcWJCekdncGJja0dKT2hXZHlJQk1yOXp3a2hQdDVMd3hrU29CaFBiT2NjMmtmRnRKRFdrQTlPR2k0TEdlb1ZiM1hBbnZBbE8?oc=5>

### Edwards Lifesciences Corporatio (EW) Stock forecasts
- Summary: Analyst stock price forecasts for EW.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOSllGZ0EwWXZOUEgtWVBzelZjbXNzTF81NFFkM3F4U2FxTm1jUjA4TTd5S19nYTBHWTNscnhTTHBKdm9CSkw5N2tiaGdtQ1NHUW9ydUo4cUNTUzBMcl9ZZFB6dWJMdHQ0bU1hVlhuTGxSY0czWHBuS0ZNMko0alo2VS1sRWZHMW1PY29xWTkxVWRrblU?oc=5>

## RISKS

### Potentially High-Risk Defect Prompts Voluntary Recall of Edwards Lifesciences ECLIPTIS Heart Clips
- Summary: Recall of ECLIPTIS Heart Clips due to defect.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxQZXVwakpyX04xakVVU3dOc0ZYbUZVRExrTk1CbDZHOTZ4bHJJQjdaTERtdDU4anBuS0xqQWhZWFg1dzlGY3ZTeHVDS3pJS2tGTVpyVUo0b0pwaVJINmtqck1WZkoxalE0TGxpOE1MNTYwM3NVOGdjcXZQdkJIdGVwdFp3SWhSQVktTFNJSkxJLXFMV1YzQ1ZyV0ZFeGtUam4yWExlZnBkcjQzX0owNzR3VVRrdV9ON1h5U0RXQ2hXYVVlWmxhN0ZnZ3lOV0lOME5Cemx1MnNucHZudmxqTUk5cA?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **61.87** | **5.61** | **27.21** | **10.50** | **60,829,249,536.00 USD** | **23.57** |
| MDT | 17.94 | 2.42 | 13.04 | 4.50 | 114,177,409,024.00 USD | -2.90 |
| BSX | 19.35 | 2.59 | 14.01 | 1.40 | 66,458,349,568.00 USD | -52.37 |
| ABT | 39.40 | 3.60 | 18.44 | 14.50 | 183,551,180,800.00 USD | -13.77 |

Peers fetched as_of: 2026-12-22; EW reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,715,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 307,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1099800/000109980026000054/ew-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMic0FVX3lxTFAwX2ZRdWdiQ2lpZFlaRGpsU0tNQWpuckdKTU1uNnRPS1Jva3pKRDJsUlpwY3B4dmRXWWlaT2JJdmF5bGgzYnR4bVktVE9VVUVxRlpLWnlsclRhbFRFa1hkXzFEZjEwRjJnZHptajQ3ODJ3Qnc?oc=5
- https://news.google.com/rss/articles/CBMiZEFVX3lxTE16VkdqVkQxTTdQekdVLXMyR3VnR2FyQ1czNEpnOERaYXA4Qm5Fd0NRX3VOS3Z1RVUzb3B1NEZIU1c4eXM2WkhQb09oQ0QyR2xOb0lPazk3S19TeGlyV2tESTlZekQ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNVURZUTZibGZKdmdBdVlyWVkxWVh5TkdvcnNFQkZTSTl1T2wxX0N5bENtQU5XZTN0YzZmSFBXcWJCekdncGJja0dKT2hXZHlJQk1yOXp3a2hQdDVMd3hrU29CaFBiT2NjMmtmRnRKRFdrQTlPR2k0TEdlb1ZiM1hBbnZBbE8?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOSllGZ0EwWXZOUEgtWVBzelZjbXNzTF81NFFkM3F4U2FxTm1jUjA4TTd5S19nYTBHWTNscnhTTHBKdm9CSkw5N2tiaGdtQ1NHUW9ydUo4cUNTUzBMcl9ZZFB6dWJMdHQ0bU1hVlhuTGxSY0czWHBuS0ZNMko0alo2VS1sRWZHMW1PY29xWTkxVWRrblU?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxQZXVwakpyX04xakVVU3dOc0ZYbUZVRExrTk1CbDZHOTZ4bHJJQjdaTERtdDU4anBuS0xqQWhZWFg1dzlGY3ZTeHVDS3pJS2tGTVpyVUo0b0pwaVJINmtqck1WZkoxalE0TGxpOE1MNTYwM3NVOGdjcXZQdkJIdGVwdFp3SWhSQVktTFNJSkxJLXFMV1YzQ1ZyV0ZFeGtUam4yWExlZnBkcjQzX0owNzR3VVRrdV9ON1h5U0RXQ2hXYVVlWmxhN0ZnZ3lOV0lOME5Cemx1MnNucHZudmxqTUk5cA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
