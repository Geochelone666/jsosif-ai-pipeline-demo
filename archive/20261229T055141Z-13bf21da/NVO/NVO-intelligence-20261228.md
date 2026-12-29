# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:57:04.052955+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 8 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 40.5500 |
| Return 1D (%) | 2.3731 |
| Return 1W (%) | 6.3188 |
| Return 1M (%) | -1.2661 |
| Return YTD (%) | -16.3240 |
| Return 1Y (%) | -18.7513 |
| Annualized volatility (%) | 44.1236 |
| Beta vs SPY | 0.7737 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.2076 |
| Downside deviation (rf=0, %) | 33.7305 |
| Sortino (rf=0) | -0.2716 |
| Historical VaR 95% (1D, %) | 3.1212 |
| Historical ES 95% (1D, %) | 7.0669 |
| Correlation vs SPY | 0.2785 |
| Tracking error vs SPY (%) | 42.5303 |
| P/E (trailing) | 10.24 |
| P/B | 5.46 |
| EV/EBITDA | 1.47 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.63 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 40.0512 |
| Close vs MA50 (%) | 1.2454 |
| MA200 | 42.2145 |
| Close vs MA200 (%) | -3.9429 |
| RSI (14, Wilder) | 53.5557 |
| MACD (12,26) | -0.2449 |
| MACD signal (9) | -0.2058 |
| MACD histogram | -0.0390 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 40.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.3731 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.3188 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.2661 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -16.3240 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -18.7513 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.1236 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.7305 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2716 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1212 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.0669 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2785 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.5303 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7737 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2076 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.6263 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.2399 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.5557 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0390 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.2454 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.9429 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Conservative Targets Pressured Novo Nordisk (NVO) in Q3
- Summary: Analysts’ lower-than-expected targets for Q3 pressured the stock, signaling potential earnings shortfall.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxORTJKOVVHWkxUenFYVG5yRm1VakR0T1d5UEExeVVaZTVQNDhtemVSMVMtRWZXNUV0M0hLUE9ZWlQwdEtRQUZHZXpaWTdLYXBoTHYxQ2ZhNWo2QWxaaDRpTGx3WDZJaVR0MWxLQldSNkE3eElxcXdLd3NvaHNNVEE4Mzh1Ym1kQVhVVFl1OGFhY296T2VTdXN3TWFOTjhtQ1dMenNUYVlkSQ?oc=5>

## CATALYSTS

### Novo Nordisk Stock at 11 Times Earnings vs. Eli Lilly at 43: Which Is the Better Buy?
- Summary: Novo Nordisk Stock at 11 Times Earnings vs. Eli Lilly at 43: Which Is the Better Buy?
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNRWRVeHpvdlhQRlI5aWdSbWVmWXdDaGlGZFBMN1RYVXpodXZTUnRRRUlPUWZvZVMyYmppRUVHcHNTcks1NzFfYVBCSG1WenB3MXM2X2hOcFYyNWh3c0ZBSmFFS0pCRG1yT09rb2p4eHlIRmNVVFAwQUdkdzl4b09oc0c0bjJnUjlTWTBZTzRaeFVja2dlTTJ1Z1B6Ukl2ajhROVVjUDEyZkdMUkRzTnlldV9DSmVIWnZkQl9sZ2pLRjJlR21N?oc=5>

### Novo Nordisk's New Weight Loss Drug Is Here. Is the Stock Finally a Buy?
- Summary: Novo Nordisk launches a new weight‑loss medication, potentially expanding its product portfolio and revenue streams.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5>

### Novo Nordisk: Structural Deep Value Uncorrelated To AI Credit Risk (NYSE:NVO)
- Summary: Valuation analysis shows NVO’s deep value is independent of AI credit risk.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQbHBvMC1iTk9ZNnY4OFZ1UGxPTjc5cFVjR19sYm5ZcDVfb0Z6b2hFRlZUNjRiN2ZKdFJPcC05LVRtRkd2MWMzZ0dzRVAwYl9ZVWIwWnNzXzR2OXZrclQtdUpWVGowenZ0cWxiWWFhNG93WlhleFVacGJJeGxRQ2pxazVjM2E5UnQ0MjZSOHJ6YXBVM1JUUlFRSWNqSTBoTUhVX2NBdGJPc3NmZw?oc=5>

### Why Is Novo Nordisk Stock Down? NVO Falls 4.3% After FDA Nod (Dec 18)
- Summary: Stock dropped 4.3% despite FDA approval, indicating investor caution.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNdmh3S2F1MVNESWZyMUtxemdfX1pzTmM4cU5BYlIwX0RqQTZIb09kSjFfV1ZEbi14YWFrejE0SWdEQTJlYnlzUW1Pc0V4aE5xVk53cUNLZWE5dHpDemN4bGtxOUVjYnZxVEo1Z0ZYMVllTEdMWkpDNHZjdGk4bXZiUFpzUmdaTzA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.24** | **5.46** | **1.47** | **5.60** | **178,539,495,424.00 USD** | **-18.75** |
| LLY | 43.58 | 29.79 | 26.75 | 38.60 | 1,199,156,625,408.00 USD | 25.67 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 29.27 | 1.66 | 9.14 | 15.70 | 120,895,438,848.00 EUR | 30.42 |

Peers fetched as_of: 2026-12-28; NVO reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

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

- https://news.google.com/rss/articles/CBMipwFBVV95cUxORTJKOVVHWkxUenFYVG5yRm1VakR0T1d5UEExeVVaZTVQNDhtemVSMVMtRWZXNUV0M0hLUE9ZWlQwdEtRQUZHZXpaWTdLYXBoTHYxQ2ZhNWo2QWxaaDRpTGx3WDZJaVR0MWxLQldSNkE3eElxcXdLd3NvaHNNVEE4Mzh1Ym1kQVhVVFl1OGFhY296T2VTdXN3TWFOTjhtQ1dMenNUYVlkSQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNRWRVeHpvdlhQRlI5aWdSbWVmWXdDaGlGZFBMN1RYVXpodXZTUnRRRUlPUWZvZVMyYmppRUVHcHNTcks1NzFfYVBCSG1WenB3MXM2X2hOcFYyNWh3c0ZBSmFFS0pCRG1yT09rb2p4eHlIRmNVVFAwQUdkdzl4b09oc0c0bjJnUjlTWTBZTzRaeFVja2dlTTJ1Z1B6Ukl2ajhROVVjUDEyZkdMUkRzTnlldV9DSmVIWnZkQl9sZ2pLRjJlR21N?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQY0FXUzJhRlZ3VDdqN1VXMmtWb0ZCM3U4Q0xMN2E3dzFaQU1YQk1UYmVybVJQbWhnWHFrYTlRdlJUYzlOQ3gwX1ZhQ0RwQkRORGlWQWY5bXQ1R3FEdjBURnl3Z2tiN3RjYXJxLUltOGlDQ0syQUlCR284VXRNSll3TmlydkZ1Z2hGbl9HaldWc3RCcmtoMEdVSkRqeDhyMEMzcUN5aVlQR01iWDhBU2tiOUhncw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQbHBvMC1iTk9ZNnY4OFZ1UGxPTjc5cFVjR19sYm5ZcDVfb0Z6b2hFRlZUNjRiN2ZKdFJPcC05LVRtRkd2MWMzZ0dzRVAwYl9ZVWIwWnNzXzR2OXZrclQtdUpWVGowenZ0cWxiWWFhNG93WlhleFVacGJJeGxRQ2pxazVjM2E5UnQ0MjZSOHJ6YXBVM1JUUlFRSWNqSTBoTUhVX2NBdGJPc3NmZw?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNdmh3S2F1MVNESWZyMUtxemdfX1pzTmM4cU5BYlIwX0RqQTZIb09kSjFfV1ZEbi14YWFrejE0SWdEQTJlYnlzUW1Pc0V4aE5xVk53cUNLZWE5dHpDemN4bGtxOUVjYnZxVEo1Z0ZYMVllTEdMWkpDNHZjdGk4bXZiUFpzUmdaTzA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
