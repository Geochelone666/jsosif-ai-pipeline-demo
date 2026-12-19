# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:59:32.624408+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 6 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 105.9000 |
| Return 1D (%) | -0.3763 |
| Return 1W (%) | 0.0661 |
| Return 1M (%) | 0.6367 |
| Return YTD (%) | 24.2229 |
| Return 1Y (%) | 24.8821 |
| Annualized volatility (%) | 25.4193 |
| Beta vs SPY | 0.4579 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.0043 |
| Downside deviation (rf=0, %) | 16.6355 |
| Sortino (rf=0) | 1.5346 |
| Historical VaR 95% (1D, %) | 2.5317 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2855 |
| Tracking error vs SPY (%) | 25.8316 |
| P/E (trailing) | 61.57 |
| P/B | 5.61 |
| EV/EBITDA | 27.24 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.10 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.88 |
| MA50 | 99.4744 |
| Close vs MA50 (%) | 6.4596 |
| MA200 | 89.2763 |
| Close vs MA200 (%) | 18.6206 |
| RSI (14, Wilder) | 56.7457 |
| MACD (12,26) | 1.5181 |
| MACD signal (9) | 2.0090 |
| MACD histogram | -0.4909 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 105.9000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3763 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.0661 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.6367 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.2229 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.8821 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4193 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6355 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5346 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5317 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2855 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.8316 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4579 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0043 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.1035 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8809 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 61.5698 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.7457 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4909 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.4596 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 18.6206 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Edwards Lifesciences executive sells $3.03M in company stock
- Summary: An executive sold $3.03 million of EW shares, indicating a short‑term insider divestiture.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQZUNNaWdIQWRsTFd6T0xLU0p4aVVPUXpkaGVWT3pLS1F1eElZQUY4RUNLZlh5TnU1bEFvRVdialdCZWFGT3lVWDI4Y0t5SjN5NDNiSTl1eG44QkMtTWpLUzFla2lCWUo2R1VYRDhpTlNuTmRKdDBzZ2E3X3ZncUhXZWVDMVNuQnYwSW9lMVZOWU5XemJMTGNGTUZfUExwTDVxa2R1V2xHSUxtYXQtOWtKOW0yWC1WVG9WRjloM2hmUXY?oc=5>

## CATALYSTS

### Morgan Stanley initiated coverage on Edwards Lifesciences with a new price target
- Summary: Morgan Stanley starts coverage, setting a new price target for Edwards Lifesciences.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOTlFKaHh1dUNtR0NPX19ZWVl5bTBUdmVBNVd3OE1XQUJMRlZWQ2pvSkVLZnhHWWw1Wno1OGxCWnpkUGdYRzlhRTk1V0REVE1XdGw1Qk1kYlRWUG5wdjFSeHl4QjhYNkJlbzExaVFBajVCTlk4ZVVRSVRIeFpjaS02Q3l0ZFQ2UUZBOUc4bFNSY2hXdy1TSzIybmMySktwYmo0QnZDSXptUE50LXBYUEtvdg?oc=5>

### Edwards Lifesciences (NYSE:EW) Stock Rated "Overweight" in New Coverage at Morgan Stanley
- Summary: Morgan Stanley rates Edwards Lifesciences as Overweight in its new coverage.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNWnZsSDF3VGgyNUNYZGVDUnR5aW92SW9VOEFOc2ZiTzZzMnAyU252N3NjbXRVTy1lOG11RUVFMnN5WmpRTkFxYVV1dktuTUhudmw3WHB1eVhFV3VqNm80bC1kS2syYkoycGNsNUVmV2k3cTdBUGtjS1pMMlRjNHVheUREN3k0UFFscURmLUd4bDVaeDZoOFhlT2xqMzEtaVk5Ym1pYWsyazZ1QnlJczMtbWpHY05VTXRLem5TMjQ1VWJZX0t4YlZPTkU4dmFXY3ZsU3dJMnNsWnJCRkFmSTFmMQ?oc=5>

### Edwards Lifesciences (NYSE:EW) Signals Strong Growth With New Guidance
- Summary: Edwards Lifesciences releases new guidance indicating strong growth prospects.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxONnJnaV9KLUtGaG1IS3gtdEdxY2dRQjkyYk55OUxfTEhhcjVvYVRQZHZJbnNRMDBUWnlONktuNC1XTmJfRDBZUS1CLWlnMHJ6ZVpCQ0Uta3BWOU1YdU8xVEFSZm9vRExSVDBBZURiaGZVZHRHcXZOXzRMZkZIMTdBRHhYLXRoajZmNXZLZFBtcHVlTGY3d0hxRnpOWjdxRTFkcFpsMzJWWG41bXA5VVRMMEhzdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **61.57** | **5.61** | **27.24** | **10.50** | **60,892,499,968.00 USD** | **24.88** |
| MDT | 18.06 | 2.42 | 13.05 | 4.50 | 114,312,314,880.00 USD | -2.21 |
| BSX | 18.99 | 2.55 | 13.79 | 1.40 | 65,240,788,992.00 USD | -53.17 |
| ABT | 38.72 | 3.56 | 18.28 | 14.50 | 181,732,638,720.00 USD | -14.05 |

Peers fetched as_of: 2026-12-18; EW reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQZUNNaWdIQWRsTFd6T0xLU0p4aVVPUXpkaGVWT3pLS1F1eElZQUY4RUNLZlh5TnU1bEFvRVdialdCZWFGT3lVWDI4Y0t5SjN5NDNiSTl1eG44QkMtTWpLUzFla2lCWUo2R1VYRDhpTlNuTmRKdDBzZ2E3X3ZncUhXZWVDMVNuQnYwSW9lMVZOWU5XemJMTGNGTUZfUExwTDVxa2R1V2xHSUxtYXQtOWtKOW0yWC1WVG9WRjloM2hmUXY?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOTlFKaHh1dUNtR0NPX19ZWVl5bTBUdmVBNVd3OE1XQUJMRlZWQ2pvSkVLZnhHWWw1Wno1OGxCWnpkUGdYRzlhRTk1V0REVE1XdGw1Qk1kYlRWUG5wdjFSeHl4QjhYNkJlbzExaVFBajVCTlk4ZVVRSVRIeFpjaS02Q3l0ZFQ2UUZBOUc4bFNSY2hXdy1TSzIybmMySktwYmo0QnZDSXptUE50LXBYUEtvdg?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNWnZsSDF3VGgyNUNYZGVDUnR5aW92SW9VOEFOc2ZiTzZzMnAyU252N3NjbXRVTy1lOG11RUVFMnN5WmpRTkFxYVV1dktuTUhudmw3WHB1eVhFV3VqNm80bC1kS2syYkoycGNsNUVmV2k3cTdBUGtjS1pMMlRjNHVheUREN3k0UFFscURmLUd4bDVaeDZoOFhlT2xqMzEtaVk5Ym1pYWsyazZ1QnlJczMtbWpHY05VTXRLem5TMjQ1VWJZX0t4YlZPTkU4dmFXY3ZsU3dJMnNsWnJCRkFmSTFmMQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxONnJnaV9KLUtGaG1IS3gtdEdxY2dRQjkyYk55OUxfTEhhcjVvYVRQZHZJbnNRMDBUWnlONktuNC1XTmJfRDBZUS1CLWlnMHJ6ZVpCQ0Uta3BWOU1YdU8xVEFSZm9vRExSVDBBZURiaGZVZHRHcXZOXzRMZkZIMTdBRHhYLXRoajZmNXZLZFBtcHVlTGY3d0hxRnpOWjdxRTFkcFpsMzJWWG41bXA5VVRMMEhzdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
