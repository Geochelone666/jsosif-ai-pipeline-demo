# SYY Intelligence Report

- ticker: **SYY**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/SYY/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SYY/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:58:45.481983+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 2, 'ai': 2, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/SYY** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 6 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 79.4300 |
| Return 1D (%) | 1.0817 |
| Return 1W (%) | 3.0622 |
| Return 1M (%) | -4.6573 |
| Return YTD (%) | 10.9132 |
| Return 1Y (%) | 10.1064 |
| Annualized volatility (%) | 29.9630 |
| Beta vs SPY | 0.2550 |
| Max drawdown (%) | -23.9798 |
| Sharpe (rf=0) | 0.4669 |
| Downside deviation (rf=0, %) | 22.7277 |
| Sortino (rf=0) | 0.6155 |
| Historical VaR 95% (1D, %) | 2.2684 |
| Historical ES 95% (1D, %) | 4.3645 |
| Correlation vs SPY | 0.1351 |
| Tracking error vs SPY (%) | 31.9594 |
| P/E (trailing) | 21.12 |
| P/B | 9.67 |
| EV/EBITDA | 11.36 |
| Revenue growth (%) | 2.80 |
| Forward P/E (estimate) | 14.72 |
| Gross margin (%) | 18.54 |
| Operating margin (%) | 4.13 |
| Return on equity (%) | 58.74 |
| Free cash flow yield (%) | 6.16 |
| MA50 | 79.5984 |
| Close vs MA50 (%) | -0.2116 |
| MA200 | 78.6070 |
| Close vs MA200 (%) | 1.0470 |
| RSI (14, Wilder) | 52.0375 |
| MACD (12,26) | -0.4697 |
| MACD signal (9) | -0.4716 |
| MACD histogram | 0.0020 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SYY': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 79.4300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0817 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.0622 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.6573 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.9132 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.1064 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.9630 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.7277 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6155 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2684 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.3645 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1351 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.9594 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.2550 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.9798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4669 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.7167 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 18.5430 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.1330 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.7360 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.1574 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.1250 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.0375 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0020 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.2116 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.0470 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Sysco Corporation (SYY): A Defensive Dividend Stock Worth Considering in a Volatile Market
- Summary: Sysco Corporation (SYY): A Defensive Dividend Stock Worth Considering in a Volatile Market
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNR2NqbThNYjJ0VG5rWlJ3R0xuMXBJZzJISFU2ZmE2ZFozVWtDb2tyNXh2TWZmYUtyYjdEeVpMMThmWllSRmR0endHcnNqemdSLU0zQWtxR2FNNS1KaTlPOGU5a1RKUUljRG1kSk9CdXpQT2ljSjRkZmVVeEZPSDg1MkliZzlnWk92aFQweUFUeV9ZR3JPR0VidTFEbUZ0a2hIOTVwQm9Ddlo?oc=5>

### Sysco's deal for Jetro Restaurant Depot is seen boosting profitability (SYY)
- Summary: Sysco's deal for Jetro Restaurant Depot is seen boosting profitability (SYY)
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQVHhkek5wVEZ2MG9XeVZyQnpDNmQ1RnBsY09JSXI1UFRBX0J2dzRtUjhodHRrLVplUDNCMmphTlgtWFpJZTZ3NTl0ZE5vOThZekFKd1RBeVc4Z08wUXQwZHRjQ2JnZDN5VnQyUHBOajBfMFRFVFZoZ1ZYTjJCUThuYjhzNFEzTGpwMmZkemlXcFVMNmRCVllZUW5YOEd5bFFjdllleG5xLVpQRW8?oc=5>

### Sysco (SYY) Stock May Look Reasonable After $21.6B Acquisition
- Summary: Sysco’s $21.6B acquisition may justify current stock valuation.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE5wY0VCOThPbVY4RWRZR3R2UWs2bWJQQ3h3ZE5uM2hxUTFLRi01MExlNW5oVjRiMDRRNnRLX2VqV3NGRGJHY3BkbmZxb1QyYkNfVC1NYi1DQno?oc=5>

### Sysco: Why The $29 Billion Jetro Acquisition Won't Fix This Business; Sell (NYSE:SYY)
- Summary: Sysco’s proposed $29B Jetro acquisition faces criticism, suggesting it may not resolve underlying business issues.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQSVpKRU9pVVRUWVJQYXZUTTlOeHdtV2F4Szc2RTFaQkhPUGNhSW81ZkhjLWM3UTltaElGUFpQcVJzbFBWc05xNWUtcWdfb1RCTTVSSlVkUXhacVN6Mm9IT0U4aWxOR04yNndSX1hNYm9yMG5vTkhSdWVKdGNRNmtEUHdqN0daM1lqLUtFdGd5SjVlNk9hRFdGWFNrVEtmbkY1N0hmN3l6WjNkQnpPQVlQWQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SYY** | **21.12** | **9.67** | **11.36** | **2.80** | **39,101,067,264.00 USD** | **10.11** |
| USFD | 30.85 | 5.47 | 15.24 | 2.10 | 23,714,850,816.00 USD | 44.64 |
| PFGC | 44.73 | 3.48 | 14.51 | 5.50 | 17,712,891,904.00 USD | 22.34 |
| CHEF | 50.66 | 7.01 | 21.54 | 11.20 | 5,129,925,632.00 USD | 85.79 |

Peers fetched as_of: 2026-12-28; SYY reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 21,744,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 526,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/96021/000009602126000050/syy-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNR2NqbThNYjJ0VG5rWlJ3R0xuMXBJZzJISFU2ZmE2ZFozVWtDb2tyNXh2TWZmYUtyYjdEeVpMMThmWllSRmR0endHcnNqemdSLU0zQWtxR2FNNS1KaTlPOGU5a1RKUUljRG1kSk9CdXpQT2ljSjRkZmVVeEZPSDg1MkliZzlnWk92aFQweUFUeV9ZR3JPR0VidTFEbUZ0a2hIOTVwQm9Ddlo?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQVHhkek5wVEZ2MG9XeVZyQnpDNmQ1RnBsY09JSXI1UFRBX0J2dzRtUjhodHRrLVplUDNCMmphTlgtWFpJZTZ3NTl0ZE5vOThZekFKd1RBeVc4Z08wUXQwZHRjQ2JnZDN5VnQyUHBOajBfMFRFVFZoZ1ZYTjJCUThuYjhzNFEzTGpwMmZkemlXcFVMNmRCVllZUW5YOEd5bFFjdllleG5xLVpQRW8?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE5wY0VCOThPbVY4RWRZR3R2UWs2bWJQQ3h3ZE5uM2hxUTFLRi01MExlNW5oVjRiMDRRNnRLX2VqV3NGRGJHY3BkbmZxb1QyYkNfVC1NYi1DQno?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQSVpKRU9pVVRUWVJQYXZUTTlOeHdtV2F4Szc2RTFaQkhPUGNhSW81ZkhjLWM3UTltaElGUFpQcVJzbFBWc05xNWUtcWdfb1RCTTVSSlVkUXhacVN6Mm9IT0U4aWxOR04yNndSX1hNYm9yMG5vTkhSdWVKdGNRNmtEUHdqN0daM1lqLUtFdGd5SjVlNk9hRFdGWFNrVEtmbkY1N0hmN3l6WjNkQnpPQVlQWQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
