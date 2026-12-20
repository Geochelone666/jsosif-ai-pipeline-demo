# AMTM Intelligence Report

- ticker: **AMTM**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/AMTM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMTM/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:48:28.301129+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 1, 'ai': 2, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/AMTM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 5 named publishers; 1 exact duplicates; 6 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 25.5200 |
| Return 1D (%) | 5.4981 |
| Return 1W (%) | 1.8356 |
| Return 1M (%) | 21.9302 |
| Return YTD (%) | -12.0000 |
| Return 1Y (%) | -11.0491 |
| Annualized volatility (%) | 44.7541 |
| Beta vs SPY | 0.6628 |
| Max drawdown (%) | -51.7186 |
| Sharpe (rf=0) | -0.0429 |
| Downside deviation (rf=0, %) | 29.9735 |
| Sortino (rf=0) | -0.0640 |
| Historical VaR 95% (1D, %) | 3.8323 |
| Historical ES 95% (1D, %) | 5.9321 |
| Correlation vs SPY | 0.2347 |
| Tracking error vs SPY (%) | 43.8313 |
| P/E (trailing) | 17.48 |
| P/B | 1.28 |
| EV/EBITDA | 9.65 |
| Revenue growth (%) | -7.80 |
| Forward P/E (estimate) | 8.45 |
| Gross margin (%) | 10.45 |
| Operating margin (%) | 4.25 |
| Return on equity (%) | 7.07 |
| Free cash flow yield (%) | 7.11 |
| MA50 | 22.3686 |
| Close vs MA50 (%) | 14.0885 |
| MA200 | 22.8103 |
| Close vs MA200 (%) | 11.8793 |
| RSI (14, Wilder) | 63.5952 |
| MACD (12,26) | 0.7329 |
| MACD signal (9) | 0.8293 |
| MACD histogram | -0.0964 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMTM': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 25.5200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 5.4981 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.8356 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 21.9302 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -12.0000 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -11.0491 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.7541 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 29.9735 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0640 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8323 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9321 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2347 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.8313 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.6628 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -51.7186 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0429 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.4464 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 10.4520 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.2530 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 7.0690 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.1123 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.4795 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.5952 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0964 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 14.0885 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.8793 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amentum (AMTM) Wins $15.72M Navy Mayport Contract Modification
- Summary: Amentum (AMTM) Wins $15.72M Navy Mayport Contract Modification
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOblFPOGkzN19uUDFHQ19aWlJpcTdyNWt5c1hSbXpiSUh4NWFOLVRON01jVllaNTFsejROQjdrTDdtN0g5Tnp5azFHOFRkVzN3RTFKX0trczB6OTFhTFBjX2llbmhoaGk3WFJUWFFPeGZBQXB1ejQ0dzE0Vm9XaC0tSU95MTlkeUY1eXFqUXZGemtkNkd0ZEZSMC1OTGx5QQ?oc=5>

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
| **AMTM** | **17.48** | **1.28** | **9.65** | **-7.80** | **6,247,951,872.00 USD** | **-11.05** |
| LDOS | 12.04 | 3.28 | 9.52 | 3.60 | 16,960,922,624.00 USD | -22.31 |
| CACI | 29.58 | 3.44 | 16.82 | 8.20 | 16,007,403,520.00 USD | 31.28 |
| SAIC | 16.66 | 4.19 | 11.23 | 3.50 | 6,397,605,888.00 USD | 53.35 |

Peers fetched as_of: 2026-12-19; AMTM reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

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

- https://news.google.com/rss/articles/CBMingFBVV95cUxOblFPOGkzN19uUDFHQ19aWlJpcTdyNWt5c1hSbXpiSUh4NWFOLVRON01jVllaNTFsejROQjdrTDdtN0g5Tnp5azFHOFRkVzN3RTFKX0trczB6OTFhTFBjX2llbmhoaGk3WFJUWFFPeGZBQXB1ejQ0dzE0Vm9XaC0tSU95MTlkeUY1eXFqUXZGemtkNkd0ZEZSMC1OTGx5QQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQalVOVTNFM2ZoZGdaRDRjaGtoOTZNbEt3eHYwZ21KaEFmWGVuSTFEamVzWjJ0d3EwVHFtVEw4c0tCUEhjZjVTYUtZTi1nU2RvS19meGNtcUpVdTFzTlNOckRWeVdpdEM0MzJDZF9IOGJvb05lQ1VCMHpDTmhSTlFhU18wRDRtdldBb1FpS2t2VDI?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQanFvS2ZxRHJudWVZc0hWTl9QaGYxd3lxNW9Tb01PNE5wZFh3Qi0tWkRfY3ctMHhJUllfU0U2elNYeU52bWM2OUVhb193VkVwTmNBd2RjUzJtRVlqYlNKRnV5aFloR2VpbGR0cDF4YTNUSTlPVTkzOTlGUFdUYnBJUmctcUxrZ0RSSm5FaEkzQW1PY0RnMkh3Njc0WmgwX2diVXFlRGN2WmJXQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
