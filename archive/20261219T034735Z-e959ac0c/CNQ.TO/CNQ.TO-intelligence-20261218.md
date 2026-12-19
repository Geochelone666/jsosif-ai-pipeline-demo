# CNQ.TO Intelligence Report

- ticker: **CNQ.TO**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/CNQ.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CNQ.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:56:14.285711+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/CNQ.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 2 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 66.67%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 64.1000 |
| Return 1D (%) | 2.2492 |
| Return 1W (%) | 1.7204 |
| Return 1M (%) | -0.8047 |
| Return YTD (%) | 43.2838 |
| Return 1Y (%) | 53.4500 |
| Annualized volatility (%) | 32.4104 |
| Beta vs SPY | -0.3071 |
| Max drawdown (%) | -21.1342 |
| Sharpe (rf=0) | 1.4903 |
| Downside deviation (rf=0, %) | 23.1662 |
| Sortino (rf=0) | 2.0850 |
| Historical VaR 95% (1D, %) | 3.4582 |
| Historical ES 95% (1D, %) | 4.9930 |
| Correlation vs SPY | -0.1510 |
| Tracking error vs SPY (%) | 38.2357 |
| P/E (trailing) | 9.57 |
| P/B | 2.79 |
| EV/EBITDA | 6.52 |
| Revenue growth (%) | 34.40 |
| Forward P/E (estimate) | 10.68 |
| Gross margin (%) | 52.92 |
| Operating margin (%) | 30.67 |
| Return on equity (%) | 32.38 |
| Free cash flow yield (%) | 9.34 |
| MA50 | 68.9086 |
| Close vs MA50 (%) | -6.9783 |
| MA200 | 64.7187 |
| Close vs MA200 (%) | -0.9560 |
| RSI (14, Wilder) | 44.1239 |
| MACD (12,26) | -1.3839 |
| MACD signal (9) | -1.2577 |
| MACD histogram | -0.1261 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CNQ.TO': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 64.1000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.2492 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.7204 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8047 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 43.2838 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 53.4500 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 32.4104 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.1662 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0850 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4582 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9930 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1510 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.2357 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3071 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -21.1342 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4903 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.6790 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.9160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 30.6740 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.3850 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 9.3351 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.5672 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.1239 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1261 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.9783 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.9560 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Canadian Natural Resources (TSX:CNQ) Stock May Be Undervalued After Fresh Acquisition Deal News
- Summary: CNQ involved in a recent acquisition deal, suggesting undervaluation.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPb293dnV1YlpjN0xFRTNWMXRJWUplbzhDWVplNzQ2TUJrZ2ZNTEhnUWtHMFFPb0VGMTRyOGwySTFvUzlGTnpBTDVVMTBxRUdUZW1mOERNLTl1dHpOOVJacXRqS0Z6UFVwN0toRnp2MkFRa1FxMXExUmR6SDRqRFRtMWFpdm9paU1JLTdMeFFidkJHdzZ2bzdLVl9GN1pHUjBn?oc=5>

### Canadian Natural Resources (TSX:CNQ) Eyes Advantage Energy, Is The Stock Still A Bargain?
- Summary: CNQ considers acquiring Advantage Energy, potentially expanding its asset base.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOQ0plYmxCcThEU0lSX0J2VVNPUjdmdEttRU1WalozX2FRMHZ2OWlOd0pQMW9BTVlpaER1T3c2aXZoLVNja1NXQ2doYzF3eXpYanpwR2Z0a0FEcFd3MjhxYzVvblp4R1c0LU5JaG9KMWcteDBwa21ZeE9WWWIyWXFzdnluOWpQQzY0NXB1ZUwzd3Q0LTMwVngwMVNsV08yYnVC?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CNQ.TO** | **9.57** | **2.79** | **6.52** | **34.40** | **130,451,832,832.00 CAD** | **53.45** |
| SU.TO | 10.12 | 2.22 | 5.00 | 50.40 | 109,585,031,168.00 CAD | 67.37 |
| IMO.TO | 13.22 | 3.21 | 7.78 | 34.90 | 78,448,361,472.00 CAD | 47.08 |
| CVE.TO | 8.03 | 1.91 | 4.27 | 21.10 | 68,650,700,800.00 CAD | 68.42 |

Peers fetched as_of: 2026-12-18; CNQ.TO reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-05
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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

- https://news.google.com/rss/articles/CBMioAFBVV95cUxPb293dnV1YlpjN0xFRTNWMXRJWUplbzhDWVplNzQ2TUJrZ2ZNTEhnUWtHMFFPb0VGMTRyOGwySTFvUzlGTnpBTDVVMTBxRUdUZW1mOERNLTl1dHpOOVJacXRqS0Z6UFVwN0toRnp2MkFRa1FxMXExUmR6SDRqRFRtMWFpdm9paU1JLTdMeFFidkJHdzZ2bzdLVl9GN1pHUjBn?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOQ0plYmxCcThEU0lSX0J2VVNPUjdmdEttRU1WalozX2FRMHZ2OWlOd0pQMW9BTVlpaER1T3c2aXZoLVNja1NXQ2doYzF3eXpYanpwR2Z0a0FEcFd3MjhxYzVvblp4R1c0LU5JaG9KMWcteDBwa21ZeE9WWWIyWXFzdnluOWpQQzY0NXB1ZUwzd3Q0LTMwVngwMVNsV08yYnVC?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
