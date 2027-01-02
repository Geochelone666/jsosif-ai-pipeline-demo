# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:49:40.355921+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 2, 'ai': 2, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 5 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 234.0400 |
| Return 1D (%) | 1.2065 |
| Return 1W (%) | 3.6676 |
| Return 1M (%) | -1.8083 |
| Return YTD (%) | -10.2576 |
| Return 1Y (%) | -10.2576 |
| Annualized volatility (%) | 51.6636 |
| Beta vs SPY | -0.0278 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | 0.0488 |
| Downside deviation (rf=0, %) | 36.2968 |
| Sortino (rf=0) | 0.0695 |
| Historical VaR 95% (1D, %) | 4.7185 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0085 |
| Tracking error vs SPY (%) | 54.1809 |
| P/E (trailing) | 16.62 |
| P/B | 4.34 |
| EV/EBITDA | 10.80 |
| Revenue growth (%) | 3.70 |
| Forward P/E (estimate) | 14.95 |
| Gross margin (%) | 32.08 |
| Operating margin (%) | 16.48 |
| Return on equity (%) | 26.72 |
| Free cash flow yield (%) | 6.88 |
| MA50 | 240.1564 |
| Close vs MA50 (%) | -2.5468 |
| MA200 | 190.8040 |
| Close vs MA200 (%) | 22.6599 |
| RSI (14, Wilder) | 52.0070 |
| MACD (12,26) | -2.3243 |
| MACD signal (9) | -3.0099 |
| MACD histogram | 0.6857 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 234.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2065 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.6676 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.8083 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -10.2576 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -10.2576 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.6636 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 36.2968 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0695 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7185 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0085 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 54.1809 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0278 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0488 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.9480 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0760 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.7200 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.8815 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.6222 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.0070 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.6857 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.5468 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.6599 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture Stock Rallied. What Changed, And What Did Not?
- Summary: Accenture Stock Rallied. What Changed, And What Did Not?
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOUUxsWFR5cXg4X2JUVTlOVnlXWnUwTG5HZDNxYnVUSHRmSXE2bHQzcWZOOHRDVHVUY2lyT1FpMC1Ha3gyaE9hQmM0WGVNN0hzQ2RlZW5KWnV1Vy1wSEFpWUpSUmlyMmI0UFVaaHBqWkYxWjNxVFhmWFVPdlBSNW12YmVRcFVQSTA4V1prTFlYY0haRkVXb2NMY014MzJ6TW1yU1lKYVZjZU9mcms2bkR2RXhQWQ?oc=5>

### Accenture Stock: 7 Straight Green Days, Up 7.0%
- Summary: Accenture shares rose 7% after seven consecutive gains, indicating strong short‑term momentum.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQcFBvYXhXd282cER5V29lVDhfSW9Ic0NHNnZtb0xIMUdOQmd1MjRrUkZkSkFhTjdTeWZqM2NnbzBENjVGbFJ3b0dmeVlvSVBfOFkwLWdpTHlpYmJyWk81bWxzTkxTSVlMVlVtX3Jtb1NQM2FMZ2JwNWxaWmExWVZ3cWJIaWFvR1lGWGhSTU1YTGJSdENGMlhwV2NyX3h1b3NnclFyV3ZhWQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Accenture Stock And Other Dividend Names For Higher Rates Longer
- Summary: Accenture Stock And Other Dividend Names For Higher Rates Longer
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPeXFfTlN5SzZyUmRHVFVjbnZCbUI5OVA2Tlc0aHFrZDctM0tLSTA4TWV5R3hlR0hLeEJHc1R1QWl4OUdzM1lzNjVucWxDLWJ4NkxKenc5djc5OWw0ZS1IS0hjZzc1MmxEZ1pULXJ6ME1xY1dqV3lSZ2xfamlxLURsU0ZIN3ZxWFFna0tFS0hlVmxuRzUzaUZ0a1M3WWI0Zld1NmU3bE1JWFBYTlByUERWMDlGQjAwb0hOWHQ0UTlnTm5KNU0?oc=5>

### Accenture (ACN) Up 1.2% and Still Undervalued
- Summary: Accenture shares rise 1.2%, analysts note undervaluation, suggesting potential upside. Market sentiment remains positive.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxOX2VSZTVFbXFtNXFqZFpjb1BTeHRsU19CaVRuOHhiSktYQm1wZEVjZEQ0M1R0VzFUc25XOExkZERld2RmSHVtOW1JdGJFVGRCSHNPc1kwTTFManNWRFVOUkVLWDI1S2ZXcFNPLWNydTdVZmlhVzdjd3RDUnVjWVhoS3FtM2lwWFk?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **16.62** | **4.34** | **10.80** | **3.70** | **138,034,282,496.00 USD** | **-10.26** |
| IBM | 23.82 | 7.43 | 19.28 | 4.70 | 263,896,645,632.00 USD | -3.15 |
| CTSH | 11.23 | 1.87 | 6.84 | 4.60 | 27,519,193,088.00 USD | -24.10 |
| INFY | 14.72 | 9.35 | 19.09 | 1.40 | 48,283,869,184.00 USD | -31.66 |

Peers fetched as_of: 2027-01-01; ACN reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-18 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-17
- Revenue (latest available single quarter): 19,436,395,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 2,439,118,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000057/acn-20261130.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxOUUxsWFR5cXg4X2JUVTlOVnlXWnUwTG5HZDNxYnVUSHRmSXE2bHQzcWZOOHRDVHVUY2lyT1FpMC1Ha3gyaE9hQmM0WGVNN0hzQ2RlZW5KWnV1Vy1wSEFpWUpSUmlyMmI0UFVaaHBqWkYxWjNxVFhmWFVPdlBSNW12YmVRcFVQSTA4V1prTFlYY0haRkVXb2NMY014MzJ6TW1yU1lKYVZjZU9mcms2bkR2RXhQWQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQcFBvYXhXd282cER5V29lVDhfSW9Ic0NHNnZtb0xIMUdOQmd1MjRrUkZkSkFhTjdTeWZqM2NnbzBENjVGbFJ3b0dmeVlvSVBfOFkwLWdpTHlpYmJyWk81bWxzTkxTSVlMVlVtX3Jtb1NQM2FMZ2JwNWxaWmExWVZ3cWJIaWFvR1lGWGhSTU1YTGJSdENGMlhwV2NyX3h1b3NnclFyV3ZhWQ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPeXFfTlN5SzZyUmRHVFVjbnZCbUI5OVA2Tlc0aHFrZDctM0tLSTA4TWV5R3hlR0hLeEJHc1R1QWl4OUdzM1lzNjVucWxDLWJ4NkxKenc5djc5OWw0ZS1IS0hjZzc1MmxEZ1pULXJ6ME1xY1dqV3lSZ2xfamlxLURsU0ZIN3ZxWFFna0tFS0hlVmxuRzUzaUZ0a1M3WWI0Zld1NmU3bE1JWFBYTlByUERWMDlGQjAwb0hOWHQ0UTlnTm5KNU0?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxOX2VSZTVFbXFtNXFqZFpjb1BTeHRsU19CaVRuOHhiSktYQm1wZEVjZEQ0M1R0VzFUc25XOExkZERld2RmSHVtOW1JdGJFVGRCSHNPc1kwTTFManNWRFVOUkVLWDI1S2ZXcFNPLWNydTdVZmlhVzdjd3RDUnVjWVhoS3FtM2lwWFk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
