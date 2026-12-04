# SPGI Intelligence Report

- ticker: **SPGI**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/SPGI/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SPGI/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:13:12.514830+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 1, 'ai': 3, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/SPGI** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 9 named publishers; 1 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 461.0700 |
| Return 1D (%) | -1.4808 |
| Return 1W (%) | 0.0716 |
| Return 1M (%) | -0.8530 |
| Return YTD (%) | -5.8979 |
| Return 1Y (%) | -1.6227 |
| Annualized volatility (%) | 31.3417 |
| Beta vs SPY | 0.3936 |
| Max drawdown (%) | -28.4781 |
| Sharpe (rf=0) | 0.1058 |
| Downside deviation (rf=0, %) | 23.4533 |
| Sortino (rf=0) | 0.1414 |
| Historical VaR 95% (1D, %) | 2.9286 |
| Historical ES 95% (1D, %) | 4.7258 |
| Correlation vs SPY | 0.1885 |
| Tracking error vs SPY (%) | 32.0980 |
| P/E (trailing) | 27.54 |
| P/B | 6.78 |
| EV/EBITDA | 17.88 |
| Revenue growth (%) | 6.80 |
| Forward P/E (estimate) | 22.85 |
| Gross margin (%) | 70.99 |
| Operating margin (%) | 44.09 |
| Return on equity (%) | 17.88 |
| Free cash flow yield (%) | 4.52 |
| MA50 | 438.9502 |
| Close vs MA50 (%) | 5.0392 |
| MA200 | 416.0913 |
| Close vs MA200 (%) | 10.8098 |
| RSI (14, Wilder) | 54.2677 |
| MACD (12,26) | 4.1774 |
| MACD signal (9) | 4.9217 |
| MACD histogram | -0.7443 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SPGI': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 461.0700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4808 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.0716 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8530 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.8979 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.6227 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.3417 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.4533 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1414 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9286 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.7258 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1885 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.0980 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3936 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.4781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1058 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.8537 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 70.9940 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.0930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.8760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.5179 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.5430 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.2677 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7443 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.0392 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 10.8098 -> Clearly above the moving-average trend level.

## TAILWINDS

### S&P Global Inc. stock underperforms Wednesday when compared to competitors despite daily gains
- Summary: S&P Global Inc. stock underperforms Wednesday when compared to competitors despite daily gains
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAJBVV95cUxPMXRBVjBKNThYZVN2REJLUDhPRVF1Q09KZ2xsMXVWNkVMRHRIS1RwNXF5U3VIRmVUeDdveHVZQW1vaDRLeWtoQnNTaUFtdmJHVU5rQy1KZkFLZDlXWUJOdlRCREJ0aVJNSUwwTUY4bzRKMHdvZmZ3c0huOS16U1ZaRGpEbEFfX01LZzVWZFk1Mm1jNHY2aV9PcXVCNm5uMFRfdm16a3lYMEpTTDRfRHdLYW5vZUY4X0NBaVdzZ3F5cUU3Z21hdUcwVFo5MzV4M1c5SkRTVm9taFJHUjB6ZWtBNmZBTEpMSkZDNlJma21fZjdZejRhTG9BbDZiaEhnRThZ?oc=5>

### S&P Global: AI May Threaten Capital IQ, But It Could Strengthen S&P Global (NYSE:SPGI)
- Summary: AI may threaten Capital IQ but could boost S&P Global's services.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPTEZxNl9zOVZkSEl3dE9XN0d5V3phd01sdTFEODNQQjAyOUtfelkyS3RQM1RsQW5aM3NNZVBDWUNvSThwczA0N25vT2h5VnlPOU54d3hGcFVKM3pXZldkOVd0cnFKQ2VfSDJyNXdyYlFxOVpQejRLQlZvcktyQ3E0NjN1emdWYlNsTU14TTdYakRQRnlVdVRkNDhVWHU1aVJTTjF1QzEwVEFTTTNEckI1NFpBSFRNYV9p?oc=5>

## HEADWINDS

### Is France Outlook Cut Altering The Investment Case For S&P Global Stock?
- Summary: France's outlook cut may weaken S&P Global's investment case.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxNSmg3NnUxOXg5RXNzb1lDQTZKSUFhQkl6VHc0UHI1R21vRmNSUGI4b3o3N2FYeXZOUGtwbGN3VU9GV3U2aU5JSUQzMTY2Yk8yNHVjVF9tamxuOF9MNGtjdHZuMndrQXhKd1gybV9BSUliZWJlQkowdWNpQU4zeWtwWnFNSXNEQ3IzampybGpMSExZUkNzTHJ5N1BzbkRMWjNORU1aQndSTmxSa2lhaHhOOExzV2tjVWxMdWhHZWw1N1VCNi1lbnFoRGgzalh4a19Ic1BES3VaUdIB3AFBVV95cUxQU1hjRmtxR0hQbmxKT2pnRkpJZEdCWV9tUGdKTXZySm95WUtPUUo0aDRNVC1WMnJWR2FMVU1HMlIzd1BjQTNRUFRtWFhjZ2t3alRMVC1oLVNFczBQcElEUEJkeGRvbzB3eWxsT290RHlqbk1RS19BQml4amRUc0VscHFNbE9NNTBQVzhGdmotOEZsRHlfdEVsM1ZKMzN1aXR4enZqNks1eXBRUzhGQkVpTTNZZDZQUVo4R3BuQXYxQnhZZ1cxdVVLQnl1OVZTVFoyU2hNX2E3T1ZodmND?oc=5>

## CATALYSTS

### Key facts: S&P Global Debuts GPU Pricing; Truist Gives SPGI Buy Rating
- Summary: S&P Global launches GPU pricing, Truist upgrades to buy.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPcmZ5NGxLTEEwQW1iOEtMY2lQUzM2anJlUUNNd0ZNWEdoRi11RGxiYU9fSFVIclNubW02YXZXRVphMWtNVElHVG1ub3NsVDhqOTRNdmZnb2tLZ0V4b2EyRmlaeFdHOGFkanBsRjMwcEFzMjFBSWg1d1FEdmtMeFdhYkcyME5fT2pwalFBQkpWdUFnVTE3cWNHRFBxR3Mtek9TRThVVVdoUkVGNURfQnBZNnNEeENlVkdLVWg2eFA3aWo3Y3BIaDJHMWpn?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SPGI** | **27.54** | **6.78** | **17.88** | **6.80** | **133,664,194,560.00 USD** | **-1.62** |
| MCO | 29.55 | 25.55 | 22.14 | 0.80 | 83,499,810,816.00 USD | -0.70 |
| MSCI | 34.70 | -15.60 | 26.53 | 12.40 | 46,919,016,448.00 USD | 22.01 |
| FDS | 22.34 | 5.71 | 14.11 | 6.30 | 11,429,532,672.00 USD | 18.17 |

Peers fetched as_of: 2026-12-03; SPGI reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 1,567,000,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 1,240,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/64040/000006404026000058/spgi-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMigAJBVV95cUxPMXRBVjBKNThYZVN2REJLUDhPRVF1Q09KZ2xsMXVWNkVMRHRIS1RwNXF5U3VIRmVUeDdveHVZQW1vaDRLeWtoQnNTaUFtdmJHVU5rQy1KZkFLZDlXWUJOdlRCREJ0aVJNSUwwTUY4bzRKMHdvZmZ3c0huOS16U1ZaRGpEbEFfX01LZzVWZFk1Mm1jNHY2aV9PcXVCNm5uMFRfdm16a3lYMEpTTDRfRHdLYW5vZUY4X0NBaVdzZ3F5cUU3Z21hdUcwVFo5MzV4M1c5SkRTVm9taFJHUjB6ZWtBNmZBTEpMSkZDNlJma21fZjdZejRhTG9BbDZiaEhnRThZ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPTEZxNl9zOVZkSEl3dE9XN0d5V3phd01sdTFEODNQQjAyOUtfelkyS3RQM1RsQW5aM3NNZVBDWUNvSThwczA0N25vT2h5VnlPOU54d3hGcFVKM3pXZldkOVd0cnFKQ2VfSDJyNXdyYlFxOVpQejRLQlZvcktyQ3E0NjN1emdWYlNsTU14TTdYakRQRnlVdVRkNDhVWHU1aVJTTjF1QzEwVEFTTTNEckI1NFpBSFRNYV9p?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxNSmg3NnUxOXg5RXNzb1lDQTZKSUFhQkl6VHc0UHI1R21vRmNSUGI4b3o3N2FYeXZOUGtwbGN3VU9GV3U2aU5JSUQzMTY2Yk8yNHVjVF9tamxuOF9MNGtjdHZuMndrQXhKd1gybV9BSUliZWJlQkowdWNpQU4zeWtwWnFNSXNEQ3IzampybGpMSExZUkNzTHJ5N1BzbkRMWjNORU1aQndSTmxSa2lhaHhOOExzV2tjVWxMdWhHZWw1N1VCNi1lbnFoRGgzalh4a19Ic1BES3VaUdIB3AFBVV95cUxQU1hjRmtxR0hQbmxKT2pnRkpJZEdCWV9tUGdKTXZySm95WUtPUUo0aDRNVC1WMnJWR2FMVU1HMlIzd1BjQTNRUFRtWFhjZ2t3alRMVC1oLVNFczBQcElEUEJkeGRvbzB3eWxsT290RHlqbk1RS19BQml4amRUc0VscHFNbE9NNTBQVzhGdmotOEZsRHlfdEVsM1ZKMzN1aXR4enZqNks1eXBRUzhGQkVpTTNZZDZQUVo4R3BuQXYxQnhZZ1cxdVVLQnl1OVZTVFoyU2hNX2E3T1ZodmND?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPcmZ5NGxLTEEwQW1iOEtMY2lQUzM2anJlUUNNd0ZNWEdoRi11RGxiYU9fSFVIclNubW02YXZXRVphMWtNVElHVG1ub3NsVDhqOTRNdmZnb2tLZ0V4b2EyRmlaeFdHOGFkanBsRjMwcEFzMjFBSWg1d1FEdmtMeFdhYkcyME5fT2pwalFBQkpWdUFnVTE3cWNHRFBxR3Mtek9TRThVVVdoUkVGNURfQnBZNnNEeENlVkdLVWg2eFA3aWo3Y3BIaDJHMWpn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
