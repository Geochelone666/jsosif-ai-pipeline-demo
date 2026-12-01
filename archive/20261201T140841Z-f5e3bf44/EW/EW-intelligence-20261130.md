# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:21:30.392916+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 6 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 104.9400 |
| Return 1D (%) | -1.0000 |
| Return 1W (%) | -0.1142 |
| Return 1M (%) | 14.0528 |
| Return YTD (%) | 23.0968 |
| Return 1Y (%) | 21.0800 |
| Annualized volatility (%) | 25.5703 |
| Beta vs SPY | 0.5216 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 0.9456 |
| Downside deviation (rf=0, %) | 16.8329 |
| Sortino (rf=0) | 1.4365 |
| Historical VaR 95% (1D, %) | 2.5358 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.3065 |
| Tracking error vs SPY (%) | 25.3788 |
| P/E (trailing) | 61.01 |
| P/B | 5.56 |
| EV/EBITDA | 26.97 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 30.99 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.90 |
| MA50 | 94.0440 |
| Close vs MA50 (%) | 11.5861 |
| MA200 | 87.6333 |
| Close vs MA200 (%) | 19.7491 |
| RSI (14, Wilder) | 62.5057 |
| MACD (12,26) | 3.3883 |
| MACD signal (9) | 3.8116 |
| MACD histogram | -0.4233 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 104.9400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.0000 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.1142 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 14.0528 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.0968 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 21.0800 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.5703 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.8329 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4365 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5358 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3065 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.3788 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5216 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9456 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 30.9886 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8981 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 61.0116 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.5057 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4233 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 11.5861 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.7491 -> Clearly above the moving-average trend level.

## TAILWINDS

### Edwards Lifesciences Corporatio (EW) Stock Forecasts
- Summary: Analysts provide forecasts for Edwards Lifesciences stock performance.
- Date: 2026-11-23 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNeDRwYXBtUV85NGFBY0NYTjhYMUZNdXpKQzJqNk1xc05oU3NNYThPazRrNDNJZm8zb1pOZTN3VE1XZ0N5MXVxTl9XcHJsWUJqdERzb3ViWE9XM2tIeUp4U2R6WkEwSHp2bjNFaGdOLTdnYkZVYy14amNrbXRjYWZxVTRTVzZxRGREWnZBaXQtNA?oc=5>

### Edwards Lifesciences Corporation $EW Stock Position Increased by Goldman Sachs Group Inc.
- Summary: Goldman Sachs increased its stake in Edwards Lifesciences, indicating confidence in the company.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxPRWN1QTJmejY3QnRCMVBWamlibXBuNWpyOUxXLUxON2Q2NEFYa2dPaVVpRDliRFVOMFlqWUo1YnQ0RXNvbEVEcG5MRDc4Qjk4YUxJQ0VSYmlqWjBsd09CU2VOR3htOXFCR1hIWUlxVGgyM1lLbzYxdnFVS0ozZWVzYVdlUWFWWENmY0NIR2stRGlUc3lzMzlGV25EOEhSSzVUZEgxTGtoLWFYZjZlTjRhMjg5aVVtSXNNN3BaVGpKQjJYVHBJZXFxMjh2cWk2d3Q4LS04T0lMaU52M0RoVFM0Qzdn?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **61.01** | **5.56** | **26.97** | **10.50** | **60,340,502,528.00 USD** | **21.08** |
| MDT | 18.36 | 2.41 | 13.28 | 4.50 | 121,185,525,760.00 USD | -7.07 |
| BSX | 18.82 | 2.53 | 13.74 | 1.40 | 64,936,402,944.00 USD | -55.90 |
| ABT | 39.64 | 3.61 | 18.48 | 14.50 | 183,984,160,768.00 USD | -15.54 |

Peers fetched as_of: 2026-11-30; EW reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMijwFBVV95cUxNeDRwYXBtUV85NGFBY0NYTjhYMUZNdXpKQzJqNk1xc05oU3NNYThPazRrNDNJZm8zb1pOZTN3VE1XZ0N5MXVxTl9XcHJsWUJqdERzb3ViWE9XM2tIeUp4U2R6WkEwSHp2bjNFaGdOLTdnYkZVYy14amNrbXRjYWZxVTRTVzZxRGREWnZBaXQtNA?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxPRWN1QTJmejY3QnRCMVBWamlibXBuNWpyOUxXLUxON2Q2NEFYa2dPaVVpRDliRFVOMFlqWUo1YnQ0RXNvbEVEcG5MRDc4Qjk4YUxJQ0VSYmlqWjBsd09CU2VOR3htOXFCR1hIWUlxVGgyM1lLbzYxdnFVS0ozZWVzYVdlUWFWWENmY0NIR2stRGlUc3lzMzlGV25EOEhSSzVUZEgxTGtoLWFYZjZlTjRhMjg5aVVtSXNNN3BaVGpKQjJYVHBJZXFxMjh2cWk2d3Q4LS04T0lMaU52M0RoVFM0Qzdn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
