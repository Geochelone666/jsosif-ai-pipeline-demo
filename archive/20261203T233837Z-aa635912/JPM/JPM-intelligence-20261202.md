# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:57:46.199536+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 1, 'ai': 5, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 9 named publishers; 12 exact duplicates; 13 HTTPS source links; largest publisher share 23.08%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 325.1000 |
| Return 1D (%) | 0.3055 |
| Return 1W (%) | 2.6394 |
| Return 1M (%) | -4.5452 |
| Return YTD (%) | 2.8370 |
| Return 1Y (%) | 7.6268 |
| Annualized volatility (%) | 23.0339 |
| Beta vs SPY | 0.7606 |
| Max drawdown (%) | -15.4717 |
| Sharpe (rf=0) | 0.4355 |
| Downside deviation (rf=0, %) | 16.6883 |
| Sortino (rf=0) | 0.6010 |
| Historical VaR 95% (1D, %) | 2.4552 |
| Historical ES 95% (1D, %) | 3.3659 |
| Correlation vs SPY | 0.4958 |
| Tracking error vs SPY (%) | 20.3233 |
| P/E (trailing) | 13.46 |
| P/B | 2.43 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.50 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 333.0988 |
| Close vs MA50 (%) | -2.4013 |
| MA200 | 323.3350 |
| Close vs MA200 (%) | 0.5459 |
| RSI (14, Wilder) | 45.7301 |
| MACD (12,26) | -4.5431 |
| MACD signal (9) | -4.2316 |
| MACD histogram | -0.3115 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 325.1000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3055 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.6394 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.5452 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.8370 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.6268 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.0339 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6883 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6010 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4552 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3659 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4958 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.3233 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7606 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.4717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4355 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.4963 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.4610 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.7301 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3115 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.4013 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.5459 -> Slightly above the moving-average trend level.

## TAILWINDS

### JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Summary: JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5>

### JP Morgan Chase & (JPM): Fact sheet for 2-year callable notes tied to three indices
- Summary: JPM issues 2‑year callable notes linked to three indices, expanding its debt offerings.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWWg3Ujlnbng1bE03dHVwb2RkM3UzRXhmOU1xNmFRcmVsSEM4eFZQU1RPX0s2ZUlsTWxSdzRZR0lzb3hhWjRoM3JDVjVibldHQXVsajcwQkx0Um5fSzlFLVV6RmZTbVhxRzZfeHYyak1zck9YUVZKTDhUM3lUTE1zRmF2WGlQSElKa3U4?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Is JP Morgan Chase & Company Stock Underperforming the S&P 500?
- Summary: Analysis of JPM stock performance relative to S&P 500.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5>

### JPMorgan Chase (JPM) Issues Fresh Bonds, Is The Stock Still Undervalued?
- Summary: JPM issued new bonds, raising capital and potentially affecting valuation.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5>

### JPMorgan shareholders can enroll to follow board recommendations and still cast their own votes.
- Summary: Shareholders may follow board recommendations while voting independently.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5>

### JPM: SEC Form 424B3 filed by JP Morgan Chase & Co.
- Summary: JPM filed SEC Form 424B3, a registration statement for a new offering, indicating potential capital raising activity.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNZlRTOXZvUVBFQW9uSFJCSWx5RHEySEVxRHZCMnhSQXdaRTBJSkRfWmZfSGpBX3V4aW1LaU95ejlVWVlHRldzTENfNVcxYnZTSDF4UlNWZlVhaTI1TmNDbnJaYzNNVDFqRnR0YXk3REZYUFZYRUJ1eEthQm8tQTRQMWVtSnpwN094TU9xaE9B?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.46** | **2.43** | **N/A** | **10.20** | **852,211,662,848.00 USD** | **7.63** |
| BAC | 11.33 | 1.21 | N/A | 3.40 | 327,690,944,512.00 USD | -6.87 |
| C | 11.46 | 1.02 | N/A | 8.00 | 194,685,157,376.00 USD | 17.87 |
| WFC | 11.37 | 1.53 | N/A | 0.40 | 243,329,990,656.00 USD | -3.03 |

Peers fetched as_of: 2026-12-02; JPM reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOWWg3Ujlnbng1bE03dHVwb2RkM3UzRXhmOU1xNmFRcmVsSEM4eFZQU1RPX0s2ZUlsTWxSdzRZR0lzb3hhWjRoM3JDVjVibldHQXVsajcwQkx0Um5fSzlFLVV6RmZTbVhxRzZfeHYyak1zck9YUVZKTDhUM3lUTE1zRmF2WGlQSElKa3U4?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNZlRTOXZvUVBFQW9uSFJCSWx5RHEySEVxRHZCMnhSQXdaRTBJSkRfWmZfSGpBX3V4aW1LaU95ejlVWVlHRldzTENfNVcxYnZTSDF4UlNWZlVhaTI1TmNDbnJaYzNNVDFqRnR0YXk3REZYUFZYRUJ1eEthQm8tQTRQMWVtSnpwN094TU9xaE9B?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
