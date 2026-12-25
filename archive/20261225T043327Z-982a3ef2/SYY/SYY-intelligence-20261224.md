# SYY Intelligence Report

- ticker: **SYY**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/SYY/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SYY/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:49:05.783428+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 4, 'ai': 5, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/SYY** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 7 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 78.5800 |
| Return 1D (%) | 0.3704 |
| Return 1W (%) | 3.6129 |
| Return 1M (%) | -2.0444 |
| Return YTD (%) | 9.7263 |
| Return 1Y (%) | 8.8988 |
| Annualized volatility (%) | 29.8864 |
| Beta vs SPY | 0.2556 |
| Max drawdown (%) | -23.9798 |
| Sharpe (rf=0) | 0.4393 |
| Downside deviation (rf=0, %) | 22.6824 |
| Sortino (rf=0) | 0.5789 |
| Historical VaR 95% (1D, %) | 2.2631 |
| Historical ES 95% (1D, %) | 4.3645 |
| Correlation vs SPY | 0.1356 |
| Tracking error vs SPY (%) | 31.8759 |
| P/E (trailing) | 20.90 |
| P/B | 9.56 |
| EV/EBITDA | 11.27 |
| Revenue growth (%) | 2.80 |
| Forward P/E (estimate) | 13.46 |
| Gross margin (%) | 18.54 |
| Operating margin (%) | 4.13 |
| Return on equity (%) | 58.74 |
| Free cash flow yield (%) | 6.22 |
| MA50 | 79.6528 |
| Close vs MA50 (%) | -1.3468 |
| MA200 | 78.6255 |
| Close vs MA200 (%) | -0.0578 |
| RSI (14, Wilder) | 48.9647 |
| MACD (12,26) | -0.6117 |
| MACD signal (9) | -0.4721 |
| MACD histogram | -0.1396 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SYY': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 78.5800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3704 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.6129 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.0444 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.7263 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 8.8988 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.8864 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.6824 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5789 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2631 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.3645 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1356 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.8759 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.2556 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.9798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4393 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 13.4628 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 18.5430 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.1330 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.7360 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.2240 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.8989 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.9647 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1396 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.3468 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.0578 -> Slightly below the moving-average trend level.

## TAILWINDS

### Sysco (SYY) Stock Jumps 4.5% Today Alongside Food Distributors
- Summary: Sysco (SYY) Stock Jumps 4.5% Today Alongside Food Distributors
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPYnZrSEt5ZTdDV0sydnNNdGVyRGhZZ3E4RWZMay1wVXlfam8zdU5RRGNERUU4Zm10RENSX19tVzZiRDBkWkQ1eEdKTGdEWHo5MkRQWFNJWFFWeW9IbHlxbE42cWZCNHZGbXFpMVBtRXc5TUdfdWlobDFTZHpKT3hQbDluWVRwUGRvQUJXcjlZTE9ScENzQW1xc3NCY1E4Zw?oc=5>

### Sysco (SYY) Stock May Look Reasonable After $21.6B Acquisition
- Summary: Sysco's $21.6B acquisition may justify current stock valuation.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQSnpOVWJVSUplZWtOM0ljSGJlT3psc1otRWJTZ2FRTlJPaDJHbE9aWGU3OEh3bjJid2dyU1J0Ump0TFFaNUd5c3VmRnB3a1dSbVZETWVoejhTNlpndzJTWUMxbnJxNmpFUEZoRm9hczJXWDl0N2tZbG12R2JVNDZqYXVCd0ZyTExrRi1WZElTS2F3enZvSnJoUDhWdHhNWlVibzNHbFJtVGYySVFnYTMwOGlBLTRpaG1zaHdpbnFSbkpQeVdjNnNieTFSVHdCWml6MlY0N9IB2gFBVV95cUxPcmdSd2JGOHhCdGlSYUdYLU9yWGVYTkFreG5Xbkp4bS1rVjRYVndaZlBnSXNwTE9SdE9XMU1RVVpESFNJR1psMDBSQ2g1UFN0N0lBOXhhdF9kLTRiVHUyaENzejF2N2dZYnJ0V2RYb0sxdXJuM201LVRfMXJHbUNpeHVObmlsOWo2NzhjVzFxN0JaSUE3d1BFTWh3S0VqRllSZEp0azdxRUZpM0xjNFBydFRzTW9nbW5jV2RscjBUMU5pLUFqRm5KMDBTMG5yT0M2ZXNwc3pOam9sZw?oc=5>

### Sysco Holdings Corporation (SYY) Stock Forecasts
- Summary: Analyst forecasts for Sysco’s stock released, indicating potential upside.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOMDdNdThIUVkzTnR1N2VBc1Z3M0xCVXF2cUNCeXRJQnA5NmVfSUk5SWd1OGMzX21ZNHcyaTJJV2RSVm91al9mTEVVNXdIYjBPWmF6WF9TR0E5UWlYZnREbXFvYUJpNWxfNVpibTA3c3lrZGc0aU1YNlo3ZVRodld3MVNiS0RHTmN2?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Sysco Holdings Director DeBiase Converts Merger Shares
- Summary: Sysco Holdings Director DeBiase Converts Merger Shares
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQUmE1dUVURmdyNU5yQTFhT1J4TC01a2o3SXFRakZNY2Q1eExMQ2NhdUY3b3ZNUHcwdEJmVUlNY2YxdFVSUjRoazNCVDdGZFB4YXdzSld3RGhLMWNQS3lnaTYyV0FoX1RmNmxhRndmM3FUX1BQWDFSZ1FtU3lodEZzYlVDUkZiSTNPTVF5Nm1VT0RLNU14Vkt6Z0Jja3NuRWlFTEo5UkxCNjVocjlzWmxDY2Rn?oc=5>

### Sysco 10% Owner Sells 66,725,133 Shares After Merger Close
- Summary: Sysco 10% Owner Sells 66,725,133 Shares After Merger Close
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQNks3dHUwd2lkTksxYnJnNVo4Zm5KcDI5T014a3dreWh0OHpsWHAzMEFzU01ua1pqRUgxZ3RmUGJPYUpPWkJkR2UtTTlzQjYyNUJ6YTJlNUJwS0I1SkNjLWw4WGV0RTVfZHFEa1VGU1kxMW8zVGQxVUhCTlBtakRnOG51OWpVOXFrUW9RY0lBbUhoSDVqQk5aLVNPd1VHSndNWEd1cnhBWUhQX1lzOWpOUmd3?oc=5>

### Sysco Holdings’ Ondrof Acquires 5,320 Shares in Merger
- Summary: Sysco Holdings’ Ondrof Acquires 5,320 Shares in Merger
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPekszNG9haGhSbHlCdVNmQ2hvUndlZ3hYdHYyVEk0VHA5Nm95N2hObV9wemhnQWI2VG1OZTVNbmxSMXpCZnRwQld6a2UzMWJHYkdkWndXb1pPOUhVUF9SN2xBMWhscnRIZy15VTdabkZQc0dpQnRrUENVS0xJQzM5a1lLOTVpbzJFdUw5clk3Q09PVW1zT3ZsdXp5anlqN2FiSzhRanZ1WWdwSVVnTXc5SzRB?oc=5>

### Sysco Holdings (SYY) Could Be 13% Undervalued Following New ESOP Shelf Filing
- Summary: ESOP shelf filing suggests potential undervaluation of Sysco shares.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOaXZDUXFGYmZyMk1tbnRxVVpIblBENUtLRmhJYUk0VDVkemR3SWYyaWl3aXFMc2hZM2paT1lmQkMyRnd3ZnNHTlkxYXlWUzYtOG5Wc1JJaTZ3dzFXV3FjSkdGaHZYdk83cDlvRllmYmJ4WklmMXZWcWxCMno4d3JmdEZpVkp1WmZZWWp5MTlxRHltVkhKVV80?oc=5>

### Sysco: Why The $29 Billion Jetro Acquisition Won't Fix This Business; Sell (NYSE:SYY)
- Summary: Sysco’s proposed $29B Jetro acquisition faces criticism, suggesting it may not resolve underlying business issues.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQSVpKRU9pVVRUWVJQYXZUTTlOeHdtV2F4Szc2RTFaQkhPUGNhSW81ZkhjLWM3UTltaElGUFpQcVJzbFBWc05xNWUtcWdfb1RCTTVSSlVkUXhacVN6Mm9IT0U4aWxOR04yNndSX1hNYm9yMG5vTkhSdWVKdGNRNmtEUHdqN0daM1lqLUtFdGd5SjVlNk9hRFdGWFNrVEtmbkY1N0hmN3l6WjNkQnpPQVlQWQ?oc=5>

### Sysco Holdings (SYY): SEC Form S-8 POS filed by Sysco Corporation
- Summary: Sysco filed a Form S-8 POS, indicating potential equity offerings or related ownership changes.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQZHRuNE5Pc200UEp2dExjdEkzRElVLXliXzlFNTFGQWZVQ2ZYT2lQYTJwNi1LQWo4ZkJsWEJvN0QxbjI1Z04tbkt5eVhja2VYaEI2R2tTeGNmWmpqemNQWl9UN0FtVXRuVGhZMWRKRHRfQVpGUXB5U1BPVlduMGFsbDNWenJkQXZnV0hxWTAxMA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SYY** | **20.90** | **9.56** | **11.27** | **2.80** | **38,682,636,288.00 USD** | **8.90** |
| USFD | 30.75 | 5.45 | 15.20 | 2.10 | 23,635,415,040.00 USD | 44.15 |
| PFGC | 44.18 | 3.45 | 14.42 | 5.50 | 17,566,152,704.00 USD | 21.46 |
| CHEF | 50.85 | 7.04 | 21.61 | 11.20 | 5,149,918,208.00 USD | 86.69 |

Peers fetched as_of: 2026-12-24; SYY reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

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

- https://news.google.com/rss/articles/CBMingFBVV95cUxPYnZrSEt5ZTdDV0sydnNNdGVyRGhZZ3E4RWZMay1wVXlfam8zdU5RRGNERUU4Zm10RENSX19tVzZiRDBkWkQ1eEdKTGdEWHo5MkRQWFNJWFFWeW9IbHlxbE42cWZCNHZGbXFpMVBtRXc5TUdfdWlobDFTZHpKT3hQbDluWVRwUGRvQUJXcjlZTE9ScENzQW1xc3NCY1E4Zw?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQSnpOVWJVSUplZWtOM0ljSGJlT3psc1otRWJTZ2FRTlJPaDJHbE9aWGU3OEh3bjJid2dyU1J0Ump0TFFaNUd5c3VmRnB3a1dSbVZETWVoejhTNlpndzJTWUMxbnJxNmpFUEZoRm9hczJXWDl0N2tZbG12R2JVNDZqYXVCd0ZyTExrRi1WZElTS2F3enZvSnJoUDhWdHhNWlVibzNHbFJtVGYySVFnYTMwOGlBLTRpaG1zaHdpbnFSbkpQeVdjNnNieTFSVHdCWml6MlY0N9IB2gFBVV95cUxPcmdSd2JGOHhCdGlSYUdYLU9yWGVYTkFreG5Xbkp4bS1rVjRYVndaZlBnSXNwTE9SdE9XMU1RVVpESFNJR1psMDBSQ2g1UFN0N0lBOXhhdF9kLTRiVHUyaENzejF2N2dZYnJ0V2RYb0sxdXJuM201LVRfMXJHbUNpeHVObmlsOWo2NzhjVzFxN0JaSUE3d1BFTWh3S0VqRllSZEp0azdxRUZpM0xjNFBydFRzTW9nbW5jV2RscjBUMU5pLUFqRm5KMDBTMG5yT0M2ZXNwc3pOam9sZw?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOMDdNdThIUVkzTnR1N2VBc1Z3M0xCVXF2cUNCeXRJQnA5NmVfSUk5SWd1OGMzX21ZNHcyaTJJV2RSVm91al9mTEVVNXdIYjBPWmF6WF9TR0E5UWlYZnREbXFvYUJpNWxfNVpibTA3c3lrZGc0aU1YNlo3ZVRodld3MVNiS0RHTmN2?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQUmE1dUVURmdyNU5yQTFhT1J4TC01a2o3SXFRakZNY2Q1eExMQ2NhdUY3b3ZNUHcwdEJmVUlNY2YxdFVSUjRoazNCVDdGZFB4YXdzSld3RGhLMWNQS3lnaTYyV0FoX1RmNmxhRndmM3FUX1BQWDFSZ1FtU3lodEZzYlVDUkZiSTNPTVF5Nm1VT0RLNU14Vkt6Z0Jja3NuRWlFTEo5UkxCNjVocjlzWmxDY2Rn?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQNks3dHUwd2lkTksxYnJnNVo4Zm5KcDI5T014a3dreWh0OHpsWHAzMEFzU01ua1pqRUgxZ3RmUGJPYUpPWkJkR2UtTTlzQjYyNUJ6YTJlNUJwS0I1SkNjLWw4WGV0RTVfZHFEa1VGU1kxMW8zVGQxVUhCTlBtakRnOG51OWpVOXFrUW9RY0lBbUhoSDVqQk5aLVNPd1VHSndNWEd1cnhBWUhQX1lzOWpOUmd3?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPekszNG9haGhSbHlCdVNmQ2hvUndlZ3hYdHYyVEk0VHA5Nm95N2hObV9wemhnQWI2VG1OZTVNbmxSMXpCZnRwQld6a2UzMWJHYkdkWndXb1pPOUhVUF9SN2xBMWhscnRIZy15VTdabkZQc0dpQnRrUENVS0xJQzM5a1lLOTVpbzJFdUw5clk3Q09PVW1zT3ZsdXp5anlqN2FiSzhRanZ1WWdwSVVnTXc5SzRB?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOaXZDUXFGYmZyMk1tbnRxVVpIblBENUtLRmhJYUk0VDVkemR3SWYyaWl3aXFMc2hZM2paT1lmQkMyRnd3ZnNHTlkxYXlWUzYtOG5Wc1JJaTZ3dzFXV3FjSkdGaHZYdk83cDlvRllmYmJ4WklmMXZWcWxCMno4d3JmdEZpVkp1WmZZWWp5MTlxRHltVkhKVV80?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQSVpKRU9pVVRUWVJQYXZUTTlOeHdtV2F4Szc2RTFaQkhPUGNhSW81ZkhjLWM3UTltaElGUFpQcVJzbFBWc05xNWUtcWdfb1RCTTVSSlVkUXhacVN6Mm9IT0U4aWxOR04yNndSX1hNYm9yMG5vTkhSdWVKdGNRNmtEUHdqN0daM1lqLUtFdGd5SjVlNk9hRFdGWFNrVEtmbkY1N0hmN3l6WjNkQnpPQVlQWQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQZHRuNE5Pc200UEp2dExjdEkzRElVLXliXzlFNTFGQWZVQ2ZYT2lQYTJwNi1LQWo4ZkJsWEJvN0QxbjI1Z04tbkt5eVhja2VYaEI2R2tTeGNmWmpqemNQWl9UN0FtVXRuVGhZMWRKRHRfQVpGUXB5U1BPVlduMGFsbDNWenJkQXZnV0hxWTAxMA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
