# ATD.TO Intelligence Report

- ticker: **ATD.TO**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/ATD.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ATD.TO/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:17:09.996280+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 3, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/ATD.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 3 unique headlines; 3 named publishers; 0 exact duplicates; 3 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 84.2600 |
| Return 1D (%) | -1.4272 |
| Return 1W (%) | 0.8136 |
| Return 1M (%) | 4.0504 |
| Return YTD (%) | 13.2801 |
| Return 1Y (%) | 11.5691 |
| Annualized volatility (%) | 26.0021 |
| Beta vs SPY | 0.0913 |
| Max drawdown (%) | -17.5708 |
| Sharpe (rf=0) | 0.6004 |
| Downside deviation (rf=0, %) | 15.5339 |
| Sortino (rf=0) | 1.0050 |
| Historical VaR 95% (1D, %) | 2.2758 |
| Historical ES 95% (1D, %) | 2.9356 |
| Correlation vs SPY | 0.0528 |
| Tracking error vs SPY (%) | 29.5169 |
| P/E (trailing) | 17.78 |
| P/B | 3.22 |
| EV/EBITDA | 13.80 |
| Revenue growth (%) | 26.20 |
| Forward P/E (estimate) | 16.96 |
| Gross margin (%) | 17.38 |
| Operating margin (%) | 5.60 |
| Return on equity (%) | 19.24 |
| Free cash flow yield (%) | N/A |
| MA50 | 81.4404 |
| Close vs MA50 (%) | 3.4622 |
| MA200 | 82.6320 |
| Close vs MA200 (%) | 1.9702 |
| RSI (14, Wilder) | 53.6814 |
| MACD (12,26) | 0.8526 |
| MACD signal (9) | 0.6425 |
| MACD histogram | 0.2102 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ATD.TO': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 84.2600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4272 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.8136 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.0504 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.2801 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.5691 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.0021 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 15.5339 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0050 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2758 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9356 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0528 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.5169 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0913 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.5708 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6004 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.9576 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 17.3810 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 5.6040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 19.2410 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.7764 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.6814 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2102 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.4622 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.9702 -> Slightly above the moving-average trend level.

## TAILWINDS

### Alimentation Couche-Tard (ATD) Stock Forecast and Price Target 2026 $ATD
- Summary: Analysts project a 2026 price target for ATD, indicating potential upside for investors.
- Date: 2026-11-26 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTFBGeW9GN3EyRjBuQmt0ZHkzVmVncDZOVTJ5VHF2QWZfakFZUnMwT0hMYUtXcHRQZHc0X0d0bk0zczFqZHZUZzhVY2dMWkRHUnpXUzRSWnFtLVNGa25PSUFvYg?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### What Alimentation Couche-Tard (ATD) Said on Its Q2 Earnings Call
- Summary: ATD reported Q2 earnings, detailing revenue, operating income, and guidance for the upcoming quarter.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPX1ZUTGphN0hYQmttRDd5UWVzLTIwaTFPS1Vlb0l2bU9NazloTGpQSkNPVFNlRkZrT2pmR25keGNQVVVWUUlZdjExTmN0WFRORGV6a0NXbjNZVVFLZkM1QURJNko2WGlZM3l3SG1jTnJXT0YzbXlhREMwX3RKT1N6ei04VG9RbG5vWnRMZjVoWnZvNWxLVWg3aFp6MFIzODg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ATD.TO** | **17.78** | **3.22** | **13.80** | **26.20** | **77,347,938,304.00 CAD** | **11.57** |
| CASY | 33.10 | 6.21 | 17.75 | 24.30 | 25,394,223,104.00 USD | 20.84 |
| MUSA | 13.97 | 11.33 | 9.02 | 39.30 | 8,990,226,432.00 USD | 29.68 |
| SUN | 10.48 | 1.22 | 6.84 | 198.90 | 11,790,944,256.00 USD | 18.30 |

Peers fetched as_of: 2026-11-30; ATD.TO reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-24
- Next expected earnings: 2027-03-16 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMiYEFVX3lxTFBGeW9GN3EyRjBuQmt0ZHkzVmVncDZOVTJ5VHF2QWZfakFZUnMwT0hMYUtXcHRQZHc0X0d0bk0zczFqZHZUZzhVY2dMWkRHUnpXUzRSWnFtLVNGa25PSUFvYg?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPX1ZUTGphN0hYQmttRDd5UWVzLTIwaTFPS1Vlb0l2bU9NazloTGpQSkNPVFNlRkZrT2pmR25keGNQVVVWUUlZdjExTmN0WFRORGV6a0NXbjNZVVFLZkM1QURJNko2WGlZM3l3SG1jTnJXT0YzbXlhREMwX3RKT1N6ei04VG9RbG5vWnRMZjVoWnZvNWxLVWg3aFp6MFIzODg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
