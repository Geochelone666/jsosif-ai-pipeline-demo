# XYL Intelligence Report

- ticker: **XYL**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/XYL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/XYL/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:53:32.565741+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 4, 'rule': 0, 'ai': 1, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/XYL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 4 unique headlines; 3 named publishers; 0 exact duplicates; 4 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-20

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 98.5100 |
| Return 1D (%) | 1.1916 |
| Return 1W (%) | 4.0342 |
| Return 1M (%) | 3.4986 |
| Return YTD (%) | -26.5282 |
| Return 1Y (%) | -27.8787 |
| Annualized volatility (%) | 31.3977 |
| Beta vs SPY | 0.5645 |
| Max drawdown (%) | -38.9486 |
| Sharpe (rf=0) | -0.8839 |
| Downside deviation (rf=0, %) | 25.4163 |
| Sortino (rf=0) | -1.0919 |
| Historical VaR 95% (1D, %) | 3.0031 |
| Historical ES 95% (1D, %) | 5.1009 |
| Correlation vs SPY | 0.2850 |
| Tracking error vs SPY (%) | 30.8769 |
| P/E (trailing) | 21.84 |
| P/B | 2.21 |
| EV/EBITDA | 12.80 |
| Revenue growth (%) | -3.00 |
| Forward P/E (estimate) | 17.01 |
| Gross margin (%) | 39.32 |
| Operating margin (%) | 15.51 |
| Return on equity (%) | 9.76 |
| Free cash flow yield (%) | 5.36 |
| MA50 | 97.4057 |
| Close vs MA50 (%) | 1.1337 |
| MA200 | 109.5093 |
| Close vs MA200 (%) | -10.0442 |
| RSI (14, Wilder) | 55.7047 |
| MACD (12,26) | -0.2614 |
| MACD signal (9) | -0.5836 |
| MACD histogram | 0.3222 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'XYL': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 98.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1916 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.0342 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.4986 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -26.5282 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -27.8787 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.3977 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.4163 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.0919 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1009 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2850 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.8769 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5645 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -38.9486 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.8839 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.0113 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 39.3200 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.5090 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.7560 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.3576 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.8426 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.7047 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3222 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.1337 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -10.0442 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Why Xylem (XYL) Fell Even As Profit Rose
- Summary: Xylem shares dropped despite higher profits, reflecting investor concerns over future earnings and market conditions.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPZ0tnb2lYaVJZbFJocGZRbXdlZ3dPN1N5RDlQLV9idTBfendpejM5NmM2bi04X0Nwdnl3UGRVWWZSQXdtN25JbUlGNmVFNDBpb0s0OENJQkg2QXhtM21CMW5HME1Raks1UTN0S0RMdUstQTZjSUt3eUE0d0F1bGUwNk9sTGRoNlNnZzhoMzFvMXFmaFdHVFJQNWFSM0hoNzZJc0ZMOGd2NNIBrAFBVV95cUxQaHVXSC1Wd0h5dkgyTkFvcGR4V3NhdmNqWGtTM0RpQlZjVVUtTnJkNkUwOUVTeV85RnZIZnN3SHNVWnp0SGJOZjM1S050enBiTDhidVJlUDc4cjNJd015QUNsaVo3NWk2bjhfRXVlMzNDVk5WQVlYak1YUWRGYkNQdkNlMG9lVXJGRUdQM09oR2JrMzhIejBFTFdvRGhRb1JUR0RlUzl0emNoWDdM?oc=5>

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **XYL** | **21.84** | **2.21** | **12.80** | **-3.00** | **22,591,750,144.00 USD** | **-27.88** |
| AOS | 17.22 | 4.54 | 11.15 | -0.20 | 8,280,036,864.00 USD | -7.22 |
| PH | 32.83 | 7.55 | 23.04 | 17.90 | 120,510,701,568.00 USD | 8.54 |
| DOV | 22.89 | 3.42 | 14.12 | 7.50 | 26,094,778,368.00 USD | -0.71 |

Peers fetched as_of: 2026-12-27; XYL reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-27
- Revenue (latest available single quarter): 2,201,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 291,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1524472/000152447226000148/xyl-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipwFBVV95cUxPZ0tnb2lYaVJZbFJocGZRbXdlZ3dPN1N5RDlQLV9idTBfendpejM5NmM2bi04X0Nwdnl3UGRVWWZSQXdtN25JbUlGNmVFNDBpb0s0OENJQkg2QXhtM21CMW5HME1Raks1UTN0S0RMdUstQTZjSUt3eUE0d0F1bGUwNk9sTGRoNlNnZzhoMzFvMXFmaFdHVFJQNWFSM0hoNzZJc0ZMOGd2NNIBrAFBVV95cUxQaHVXSC1Wd0h5dkgyTkFvcGR4V3NhdmNqWGtTM0RpQlZjVVUtTnJkNkUwOUVTeV85RnZIZnN3SHNVWnp0SGJOZjM1S050enBiTDhidVJlUDc4cjNJd015QUNsaVo3NWk2bjhfRXVlMzNDVk5WQVlYak1YUWRGYkNQdkNlMG9lVXJGRUdQM09oR2JrMzhIejBFTFdvRGhRb1JUR0RlUzl0emNoWDdM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
