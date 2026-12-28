# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:52:15.849804+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 1, 'ai': 11, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 8 named publishers; 5 exact duplicates; 20 HTTPS source links; largest publisher share 45.0%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 348.1100 |
| Return 1D (%) | -0.4974 |
| Return 1W (%) | -2.5093 |
| Return 1M (%) | -0.0017 |
| Return YTD (%) | 15.8116 |
| Return 1Y (%) | 17.7844 |
| Annualized volatility (%) | 47.3857 |
| Beta vs SPY | 2.2893 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.5824 |
| Downside deviation (rf=0, %) | 32.2805 |
| Sortino (rf=0) | 0.8550 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7659 |
| Tracking error vs SPY (%) | 36.6883 |
| P/E (trailing) | 22.56 |
| P/B | 66.87 |
| EV/EBITDA | 3.21 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.86 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 375.0676 |
| Close vs MA50 (%) | -7.1874 |
| MA200 | 399.7445 |
| Close vs MA200 (%) | -12.9169 |
| RSI (14, Wilder) | 47.4214 |
| MACD (12,26) | -7.3091 |
| MACD signal (9) | -10.9974 |
| MACD histogram | 3.6883 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 348.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4974 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.5093 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.0017 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.8116 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.7844 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.3857 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.2805 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8550 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7659 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.6883 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2893 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5824 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.8609 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.5606 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.4214 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.6883 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.1874 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -12.9169 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC: A Strong Buy As The 2nm Ramp Defies Margin Pressure (TSM)
- Summary: Analyst endorses TSMC, citing strong 2nm ramp and margin resilience.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcGFRVEtZYnctT2t6QURCOHRXVUhpbm52SjlQYno4WWxwdEJjQlNKSlBNX3dOc3hiNi1yT3l4OFFCTnAwNEpFeXkydG1fUm5mMzZNMjNOU0RUczMtSTZRb1ctVzFRQ01PQzgwWFpXQWg3YWQ5WGtNVkk0djkzZ2thTl9JbHhXNXphQTBKV201cHE0M2FZVFNrWjFSSnlFdw?oc=5>

### Cathie Wood's ARK Boosted Its Taiwan Semiconductor Stake 20% in a Week While Nearly Halving NVIDIA. TSM Has Climbed 8% Over That Stretch
- Summary: Cathie Wood increased TSM stake, reflecting confidence.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMihwJBVV95cUxPX1hKM204SGhmejhxcG1kemRtWDQ1U0psMGJiR1hTeW1Wejl2cjNweG1NUTVQanQxZV9lUy1YaWRTRmRGS05tMzltak5ZVWlIUWw3MkcydTJvejYzdkhCZldCVndXTzFqUVVWWThRcThkVEI2MElOd2ptd0REUDlmR19SSFdDMEprMG41SG5IUjQ0d0QwaHl5WExMMG5peTZnNDhLRDRHRUppUkhYX3IxZFRWVUtmVERJS1hEcF9WWnBCQVpNVXFWeGd4dnlyeUxCb2VtcHB6U1h6aVcyRHg1a1E4OWpONFNMbXptT3VKNGhUaTluQ2NaZlZUTWZXTmlZck9TM25Taw?oc=5>

### TSMC’s Stock Market Dominance is Getting Hard to Ignore
- Summary: TSMC's market dominance highlighted, reinforcing its leading position.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOM0tnWGN0bWpHNEdqMWRrWXpxVldOYTZ3bnp1MkFuRkhXNkFxQ2p2SnFDU1Q4NjNQa2h3NTZMb0hzelg1QmZuLVlYU3hDal9ZTUV4ZE4tSVJLR3JNV2hGTmNyUXVySEtlYnpwZUlVeWFGcGE4c3M1V1p0T2ZMbzZ4aTZrR0lteHB5ZFZ5V2FMVG1YeVJWcEVCSl85NHFBSjd1S0E?oc=5>

### Taiwan Semiconductor: The 'Silicon Central Bank' Correction; A Rare Entry Point (NYSE:TSM)
- Summary: TSM seen as a correction entry point, suggesting upside.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPOTItYUlEVlk2TGJHdTBpQXh5UUxkSXliRDdqVXVla3d4X3FJclBpX2lvbWpHM2paWGN2NGxQZ0JyazlGODNWQlF3SFFyNE5GbUJWcGtHVnhLSmx3eS1TdDdvM1hDb0p0VDBFcDNoX2htOUZMV1o4dGxzclBFaW5sLUhVOXZNb1hVMGk3UHFsUUM0X0s0MExxVGVFUW00aDZnTVllTkpQak5NSGkwbGFn?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Taiwan Semiconductor Manufacturing (TSM) Stock Looks Fairly Valued Despite Its Texas Chip Campus
- Summary: Taiwan Semiconductor Manufacturing (TSM) Stock Looks Fairly Valued Despite Its Texas Chip Campus
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxObVVOOWpFMUpfQ2VsekU2YUlCbFVPc1JuQ1ZlZEd2VFJPVDJ0Q2d6UENLTTZaaUR6c3ZEN3h4QVNUQ3dMNmpLajlRc2h5OXgzMjNKcVF2ZmJ0bndpSkxydWZqYURfYU5aOVVlak56S0o2M3FaanRlOEJoZEhTNFg3UTBOc2Zyck40T1hsY05vcWxXYXhRQUh0enRLSWNUTW1vS0FMMHI1Qzdma3pfckE?oc=5>

### Taiwan Semiconductor Manufacturing Company Limited Reports Monthly Operational and Corporate Updates for November 2026
- Summary: TSM releases monthly operational and corporate updates, detailing production metrics and corporate initiatives.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPbWNCdDVBUXBMZHpTN2ptbWlHTmFoVl9sdU9HQkRFeldNdzVBNWFfMkpjbGZrU1VpeWk3ZHZram1mMGprQ2s4ZE5lSVFpSjRLX29VTU5NZ3BHMkJsYVdrTDhsNkxWWVZ5Y2R6WjdhSDhleDdnVWZhOEI1djJ6TFlhR2hrcXdWczZIbmNIYl8wUWNONEtWRk1PQm5jSUQ1MHZ5N0tDOUJVVjFRUHpWRlR2eUdudzE?oc=5>

### TSM Gets A $9M ARK Vote Of Confidence As Cathie Wood Trims Shopify And Anthropic
- Summary: ARK’s $9M confidence vote highlights support for TSMC amid market shifts.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOVm9UTVJZcEhJR3ZMMUVod2JaMkplSXBOWE4wZE93MjJ3U3k3bDZOb05fRHdIelAtOTd5NnBNVmE0a1NxcUFNUlhUQ0pfOEJKV1pwTU5VN1hzTUZrWHBvcVhTNC15RllQRG9Ja1FIYVk1Q2RWUTg2clVjazBwVWx1aHFGam5Qd0Y3dnVkLVN3?oc=5>

### Taiwan Semiconductor Stock Has Done the Same Thing Every January Since 2021. History Says What to Expect in 2027.
- Summary: Historical January pattern suggests future 2027 performance.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxONkFqbHlRZ3lWTWRwVTU5ekpNMURFVmd2czlFOTcyRU5fcVUzUUVWX0E2akxtdHVWUlItUTViMmY2NmhESnJWTkxvczJycGxuWUtVY0FLbzRGZDg3dkR2dkVvQlJFb3F2T0gxdDRmb1lrYjVSZU1xQzFZOVpNdm9XWjJsaUdvcmluV3M5ejNUVmVVdmpscllXQ1BMWW13UVpsZFlocHdRSlNrLUMyY3E2TDl4Rm5mN1VGRll2bDFtQ1A1cS04allldWdHN2hPYW9ISlBrOW8yVUVvSV93V05iQkdhVU45empySVE?oc=5>

### Taiwan Semiconductor (TSMC) Makes Chips for Nvidia, AMD, Apple, and Broadcom. Here's Why That's a Superpower.
- Summary: TSMC’s major customers highlight its market strength.
- Date: 2026-12-26 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNWTVMRlhvMDVlLU9fSUZKQjZ0Vm15NFd3OUcwZUkxdk85Qnd2ajhkY0JIdjVKX0NmOEFwTVB4UTJabDlYYXRfMUpwa1dMeHFPeWY2dWFBMS11Wkk1TTJwalBlLVMxbGJLRlBOUWljRTE1VW1RZk1mdS0yLWdxNWg5enlCRl8wblc2cnVIVGtMMDNxN2pPemdhM0J3bGpnc3M?oc=5>

### Taiwan Semiconductor (TSM) Stock Makes a Statistical Case for a Comeback
- Summary: Statistical analysis indicates potential stock rebound.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNUGFaazhVS0p4ZUJNTmdkSkc2amk0QmV3TjluR3lkRUZwZnh1MnpBVTMyTkxsYzNGSUdxcGlaNzRYU0hYSmNNc3AwSkYwUElTdnRMcFhDajZUdFg3Y1hraFp0eWtrZk8yQTdYZnFsSGxPVGxUZ2hhWUh5LWtaWGJIRFVKc1FsekdfVC1iSVZxbVZzSDBCNGtOMXBKcHNLZ19WMXZGMFlST2l2MmNQMjZfNkZkSFY?oc=5>

### Cathie Wood Loads Up on TSMC Stock, Cuts Anthropic Stake
- Summary: Cathie Wood’s increased TSMC stake signals confidence.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcUt0OWFCWXZaTU8wQ1NfM25PWklWVVgtYWNyQXRZRTRBVXhlbFVlU2RKd0JDN3ZzMlNaRG52WURCN1ZOU2NvdHd6Qm9QbVJXaElyRW1rckRhb3cxZlNFelFSVlZWV1dlakdWbmxDMEVtbTBQLWxYQm9jT0NheDFJWnJpYnVhYnFfU05tNlhqdmhUNF9CWDFiRw?oc=5>

### Taiwan Semiconductor Manufacturing (TSMC) Just Posted Another Monster Month of Sales. Here's What It Says About 2027.
- Summary: TSMC reported strong monthly sales, indicating robust demand and potential growth prospects for 2027.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQM19FcnJGWEM5TDNXaDZxOFJsQjh4aWJxeXFoRm9oNGdxSVNfanlJNTZqTUl4T21JV04yaGg1NjdXMmJOVVQzZFh6MHRPNG9zRi1ZQnVVTkwzcU1LWVFTNmRObjViZ212eVZxNWVVMnNwMlgwR3pTLTdXRkIxT2E5MkNkdWxPcFBmV1lGckhZSWxtZHJGVXQxZG1zYjVjTHF3dC1RdUo2UzZlZVR1YVE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **22.56** | **66.87** | **3.21** | **50.90** | **1,805,463,060,480.00 USD** | **17.78** |
| UMC | 11.70 | 2.16 | -0.34 | 25.60 | 31,465,420,800.00 USD | 59.25 |
| GFS | 107.60 | 1.76 | 10.09 | 12.50 | 20,993,519,616.00 USD | 6.08 |
| INTC | N/A | 2.64 | 16.52 | 20.90 | 303,327,051,776.00 USD | 57.83 |

Peers fetched as_of: 2026-12-27; TSM reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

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

- https://news.google.com/rss/articles/CBMingFBVV95cUxOcGFRVEtZYnctT2t6QURCOHRXVUhpbm52SjlQYno4WWxwdEJjQlNKSlBNX3dOc3hiNi1yT3l4OFFCTnAwNEpFeXkydG1fUm5mMzZNMjNOU0RUczMtSTZRb1ctVzFRQ01PQzgwWFpXQWg3YWQ5WGtNVkk0djkzZ2thTl9JbHhXNXphQTBKV201cHE0M2FZVFNrWjFSSnlFdw?oc=5
- https://news.google.com/rss/articles/CBMihwJBVV95cUxPX1hKM204SGhmejhxcG1kemRtWDQ1U0psMGJiR1hTeW1Wejl2cjNweG1NUTVQanQxZV9lUy1YaWRTRmRGS05tMzltak5ZVWlIUWw3MkcydTJvejYzdkhCZldCVndXTzFqUVVWWThRcThkVEI2MElOd2ptd0REUDlmR19SSFdDMEprMG41SG5IUjQ0d0QwaHl5WExMMG5peTZnNDhLRDRHRUppUkhYX3IxZFRWVUtmVERJS1hEcF9WWnBCQVpNVXFWeGd4dnlyeUxCb2VtcHB6U1h6aVcyRHg1a1E4OWpONFNMbXptT3VKNGhUaTluQ2NaZlZUTWZXTmlZck9TM25Taw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOM0tnWGN0bWpHNEdqMWRrWXpxVldOYTZ3bnp1MkFuRkhXNkFxQ2p2SnFDU1Q4NjNQa2h3NTZMb0hzelg1QmZuLVlYU3hDal9ZTUV4ZE4tSVJLR3JNV2hGTmNyUXVySEtlYnpwZUlVeWFGcGE4c3M1V1p0T2ZMbzZ4aTZrR0lteHB5ZFZ5V2FMVG1YeVJWcEVCSl85NHFBSjd1S0E?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPOTItYUlEVlk2TGJHdTBpQXh5UUxkSXliRDdqVXVla3d4X3FJclBpX2lvbWpHM2paWGN2NGxQZ0JyazlGODNWQlF3SFFyNE5GbUJWcGtHVnhLSmx3eS1TdDdvM1hDb0p0VDBFcDNoX2htOUZMV1o4dGxzclBFaW5sLUhVOXZNb1hVMGk3UHFsUUM0X0s0MExxVGVFUW00aDZnTVllTkpQak5NSGkwbGFn?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxObVVOOWpFMUpfQ2VsekU2YUlCbFVPc1JuQ1ZlZEd2VFJPVDJ0Q2d6UENLTTZaaUR6c3ZEN3h4QVNUQ3dMNmpLajlRc2h5OXgzMjNKcVF2ZmJ0bndpSkxydWZqYURfYU5aOVVlak56S0o2M3FaanRlOEJoZEhTNFg3UTBOc2Zyck40T1hsY05vcWxXYXhRQUh0enRLSWNUTW1vS0FMMHI1Qzdma3pfckE?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPbWNCdDVBUXBMZHpTN2ptbWlHTmFoVl9sdU9HQkRFeldNdzVBNWFfMkpjbGZrU1VpeWk3ZHZram1mMGprQ2s4ZE5lSVFpSjRLX29VTU5NZ3BHMkJsYVdrTDhsNkxWWVZ5Y2R6WjdhSDhleDdnVWZhOEI1djJ6TFlhR2hrcXdWczZIbmNIYl8wUWNONEtWRk1PQm5jSUQ1MHZ5N0tDOUJVVjFRUHpWRlR2eUdudzE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOVm9UTVJZcEhJR3ZMMUVod2JaMkplSXBOWE4wZE93MjJ3U3k3bDZOb05fRHdIelAtOTd5NnBNVmE0a1NxcUFNUlhUQ0pfOEJKV1pwTU5VN1hzTUZrWHBvcVhTNC15RllQRG9Ja1FIYVk1Q2RWUTg2clVjazBwVWx1aHFGam5Qd0Y3dnVkLVN3?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxONkFqbHlRZ3lWTWRwVTU5ekpNMURFVmd2czlFOTcyRU5fcVUzUUVWX0E2akxtdHVWUlItUTViMmY2NmhESnJWTkxvczJycGxuWUtVY0FLbzRGZDg3dkR2dkVvQlJFb3F2T0gxdDRmb1lrYjVSZU1xQzFZOVpNdm9XWjJsaUdvcmluV3M5ejNUVmVVdmpscllXQ1BMWW13UVpsZFlocHdRSlNrLUMyY3E2TDl4Rm5mN1VGRll2bDFtQ1A1cS04allldWdHN2hPYW9ISlBrOW8yVUVvSV93V05iQkdhVU45empySVE?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPb3VSUXpZZkVnS2Y1S0xvcUJxM2U0RGFwbi1WU0U5bmt6UDBKWTJzcnR2cXNzWVllbTBaaXQ4Y0JoOFJ4b1czVkMyMmtoc1RSMnVwWldSUmZoYXktZjZ5eWRYb055ZnQyUVpZMXdNUzFoWWhjZXFpMEk2SDFzVF9JVi1td2ZvRkJxalE0Mm9GS3o3VTBha3FaSVpPWi1UTmQyVUMyX05zMVlweFFCSFNQQ1Jhd0IxZjNlWTQ4WmhCdw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNWTVMRlhvMDVlLU9fSUZKQjZ0Vm15NFd3OUcwZUkxdk85Qnd2ajhkY0JIdjVKX0NmOEFwTVB4UTJabDlYYXRfMUpwa1dMeHFPeWY2dWFBMS11Wkk1TTJwalBlLVMxbGJLRlBOUWljRTE1VW1RZk1mdS0yLWdxNWg5enlCRl8wblc2cnVIVGtMMDNxN2pPemdhM0J3bGpnc3M?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQWjFjcGljTEQxR2VrV0xaakdRZG5xaVd3V2dpNUtYZEpGZF9yWHZvRmdDR1RIdm1zWjluR1p1aDBHWnowRDBjcFRZSXZYdnFFSUtWT0xXVzNmUGd6MVcxOTEyQWNJWU93b3NMVDV2WF9vWnJmN24zdlpiaGgtVE45Sm83Mno5LVZSM0RqQjc3QmwzU3daV21FeGRqemloeWprQ01kWXlqQjFHOFUwQkU0aF9waUkzZWpkU255ZWJwRmNPaG01dTZvYzk2bGZHTFdnZGNQd0FQUW04NzZJQlE?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNUGFaazhVS0p4ZUJNTmdkSkc2amk0QmV3TjluR3lkRUZwZnh1MnpBVTMyTkxsYzNGSUdxcGlaNzRYU0hYSmNNc3AwSkYwUElTdnRMcFhDajZUdFg3Y1hraFp0eWtrZk8yQTdYZnFsSGxPVGxUZ2hhWUh5LWtaWGJIRFVKc1FsekdfVC1iSVZxbVZzSDBCNGtOMXBKcHNLZ19WMXZGMFlST2l2MmNQMjZfNkZkSFY?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPMUkxNHhZU3hfVmdNRXZTcEN6Vktsd2lTTVpUT2ZNSFRDZzgyVVJ5RU5lcnVNMUxzVlY2RHJMb1JSc0lNVFROeHhEaWliY1JCQVRPYnZnLTFFcTFYeWRKTlU0X2otck1EcGdtbUU0N0l2UzZNSUZYb1FzeUhqd0lxUmNiUjZyT1BpNnlTTG02SURzS1RQME5XZTRKb3lnZzA5c25R?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcUt0OWFCWXZaTU8wQ1NfM25PWklWVVgtYWNyQXRZRTRBVXhlbFVlU2RKd0JDN3ZzMlNaRG52WURCN1ZOU2NvdHd6Qm9QbVJXaElyRW1rckRhb3cxZlNFelFSVlZWV1dlakdWbmxDMEVtbTBQLWxYQm9jT0NheDFJWnJpYnVhYnFfU05tNlhqdmhUNF9CWDFiRw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQM19FcnJGWEM5TDNXaDZxOFJsQjh4aWJxeXFoRm9oNGdxSVNfanlJNTZqTUl4T21JV04yaGg1NjdXMmJOVVQzZFh6MHRPNG9zRi1ZQnVVTkwzcU1LWVFTNmRObjViZ212eVZxNWVVMnNwMlgwR3pTLTdXRkIxT2E5MkNkdWxPcFBmV1lGckhZSWxtZHJGVXQxZG1zYjVjTHF3dC1RdUo2UzZlZVR1YVE?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxQaDdGdTdWaWp3bUN5N3F4VlhBLXB6eE11X3RzMFdselZUaDN3NHh6WXRIWC1XRUNDM25IZXZDRWFobjhWRDhRT0VlbDFjTHEwUFE3ZEw1a3JYLTcyN2Qyd1VwakFzTUUtSjFMeDZnajVvUDBPOFZwbGRhaDBNYnRZbmJnQWVoekx3bVllNkJmNF91WkR4V3k5aUlTdkc1dUFmWU84bndvSEN5dEx0UERnSjJmdlIyZTBxR3AyNDVaTHl0WlhSM0tNZnZxTlV6LV83Z1ZKWGtKd0VLU2d0c2tDSndPbmpvS3Z0Q3J4cw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
