# AMTM Intelligence Report

- ticker: **AMTM**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/AMTM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMTM/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:50:50.083152+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 4, 'rule': 0, 'ai': 2, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/AMTM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 4 unique headlines; 3 named publishers; 1 exact duplicates; 4 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 25.0400 |
| Return 1D (%) | -1.8809 |
| Return 1W (%) | 0.7241 |
| Return 1M (%) | 23.1072 |
| Return YTD (%) | -13.6552 |
| Return 1Y (%) | -14.2759 |
| Annualized volatility (%) | 44.7864 |
| Beta vs SPY | 0.6492 |
| Max drawdown (%) | -51.7186 |
| Sharpe (rf=0) | -0.1770 |
| Downside deviation (rf=0, %) | 30.0927 |
| Sortino (rf=0) | -0.2634 |
| Historical VaR 95% (1D, %) | 3.8360 |
| Historical ES 95% (1D, %) | 5.9321 |
| Correlation vs SPY | 0.2298 |
| Tracking error vs SPY (%) | 43.9411 |
| P/E (trailing) | 18.14 |
| P/B | 1.25 |
| EV/EBITDA | 9.54 |
| Revenue growth (%) | -7.80 |
| Forward P/E (estimate) | 8.29 |
| Gross margin (%) | 10.45 |
| Operating margin (%) | 4.25 |
| Return on equity (%) | 7.07 |
| Free cash flow yield (%) | 7.25 |
| MA50 | 22.4836 |
| Close vs MA50 (%) | 11.3701 |
| MA200 | 22.7854 |
| Close vs MA200 (%) | 9.8947 |
| RSI (14, Wilder) | 59.0839 |
| MACD (12,26) | 0.7141 |
| MACD signal (9) | 0.8063 |
| MACD histogram | -0.0922 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMTM': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 25.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.8809 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.7241 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 23.1072 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -13.6552 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -14.2759 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.7864 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 30.0927 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2634 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8360 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9321 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2298 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.9411 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.6492 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.7186 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1770 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.2875 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 10.4520 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.2530 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 7.0690 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.2487 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.1449 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 59.0839 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0922 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 11.3701 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.8947 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amentum: A $48 Billion Backlog Is Not Enough (NYSE:AMTM)
- Summary: Amentum reports a $48B backlog, indicating strong future work pipeline.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQalVOVTNFM2ZoZGdaRDRjaGtoOTZNbEt3eHYwZ21KaEFmWGVuSTFEamVzWjJ0d3EwVHFtVEw4c0tCUEhjZjVTYUtZTi1nU2RvS19meGNtcUpVdTFzTlNOckRWeVdpdEM0MzJDZF9IOGJvb05lQ1VCMHpDTmhSTlFhU18wRDRtdldBb1FpS2t2VDI?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Amentum Holdings unit secures $15.7M Navy base operations modification (AMTM)
- Summary: Amentum wins a $15.7M contract modification for Navy base operations.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQanFvS2ZxRHJudWVZc0hWTl9QaGYxd3lxNW9Tb01PNE5wZFh3Qi0tWkRfY3ctMHhJUllfU0U2elNYeU52bWM2OUVhb193VkVwTmNBd2RjUzJtRVlqYlNKRnV5aFloR2VpbGR0cDF4YTNUSTlPVTkzOTlGUFdUYnBJUmctcUxrZ0RSSm5FaEkzQW1PY0RnMkh3Njc0WmgwX2diVXFlRGN2WmJXQQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMTM** | **18.14** | **1.25** | **9.54** | **-7.80** | **6,130,435,584.00 USD** | **-14.28** |
| LDOS | 12.45 | 3.29 | 9.53 | 3.60 | 16,995,081,216.00 USD | -23.62 |
| CACI | 29.78 | 3.47 | 16.91 | 8.20 | 16,116,019,200.00 USD | 30.35 |
| SAIC | 16.43 | 4.13 | 11.12 | 3.50 | 6,307,374,080.00 USD | 49.32 |

Peers fetched as_of: 2026-12-21; AMTM reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMikAFBVV95cUxQalVOVTNFM2ZoZGdaRDRjaGtoOTZNbEt3eHYwZ21KaEFmWGVuSTFEamVzWjJ0d3EwVHFtVEw4c0tCUEhjZjVTYUtZTi1nU2RvS19meGNtcUpVdTFzTlNOckRWeVdpdEM0MzJDZF9IOGJvb05lQ1VCMHpDTmhSTlFhU18wRDRtdldBb1FpS2t2VDI?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQanFvS2ZxRHJudWVZc0hWTl9QaGYxd3lxNW9Tb01PNE5wZFh3Qi0tWkRfY3ctMHhJUllfU0U2elNYeU52bWM2OUVhb193VkVwTmNBd2RjUzJtRVlqYlNKRnV5aFloR2VpbGR0cDF4YTNUSTlPVTkzOTlGUFdUYnBJUmctcUxrZ0RSSm5FaEkzQW1PY0RnMkh3Njc0WmgwX2diVXFlRGN2WmJXQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
