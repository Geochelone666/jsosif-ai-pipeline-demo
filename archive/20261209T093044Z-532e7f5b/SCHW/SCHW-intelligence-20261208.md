# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:31:48.351764+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 0, 'ai': 7, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 5 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 94.1700 |
| Return 1D (%) | 3.2566 |
| Return 1W (%) | 0.7166 |
| Return 1M (%) | 3.2896 |
| Return YTD (%) | -4.4775 |
| Return 1Y (%) | 1.2267 |
| Annualized volatility (%) | 26.0604 |
| Beta vs SPY | 0.4146 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | 0.1780 |
| Downside deviation (rf=0, %) | 19.5406 |
| Sortino (rf=0) | 0.2374 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2406 |
| Tracking error vs SPY (%) | 26.8000 |
| P/E (trailing) | 15.59 |
| P/B | 3.59 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 12.09 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 92.7599 |
| Close vs MA50 (%) | 1.5202 |
| MA200 | 95.9257 |
| Close vs MA200 (%) | -1.8303 |
| RSI (14, Wilder) | 55.4575 |
| MACD (12,26) | -0.1944 |
| MACD signal (9) | -0.2834 |
| MACD histogram | 0.0889 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 94.1700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.2566 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.7166 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.2896 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.4775 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 1.2267 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.0604 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.5406 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2374 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2406 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.8000 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4146 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1780 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.0908 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.5911 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.4575 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0889 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.5202 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.8303 -> Slightly below the moving-average trend level.

## TAILWINDS

### Schwab to Introduce Trump (530A) Account Rollovers for Families Saving for the Next Generation
- Summary: Schwab launches new account rollover product for families.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPYWxtZDVTN2FZRlhTak1IUDB2MVc1bkt3RFUtdURLV0ZLZkN3SWxYMXBwTmpPcThZb2JEamdHbWJZMUlXSXYwVWRXcVo4ZThxYXZOejhPUi15dEFSNHZvZDVUb0t1SEttQ2RySlNWVFVGT2tWWUVKeXJhQ2lSaDlKYXlrRUZhdk85NjRzSzRTRXhaeUQxeFo0M25KOTUzZDd0WEw3My1leWNtTF94Rm9UeA?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Charles Schwab (SCHW) Prepares For 23 Hour Stock Trading On U.S. Exchanges
- Summary: Schwab prepares for 23‑hour trading on U.S. exchanges.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPejJFX1J1N0tFc3h2a2dnTGdadkxua25XWnJOVk9Hbi1xakZqXzRTRlpjd2tRcHB4WVVBZnJmVGlBNFRCRU00NHRpaVlLZXV6V2loZHliOXhja2lHRjJUWHZHOU1sX3MxWE0tcFVjekxVak1mR3E1NVJ4bUU3UXROcVVZUjQtaE5ydTE3eGRJT24zNVI5U094T3A4LVk?oc=5>

### Charles Schwab (SCHW) Faces A New 23 Hour Trading Era For Client Behavior
- Summary: Schwab faces new 23‑hour trading era affecting client behavior.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxPaHhtZHpwWnZHdHFlMWhibGxmV2V5LXdrRElzeXEwYTJ4SllGT2J5QVAxVTUwUVZ5X1NEUnZxNURUMVBacGRvSmFSdldEb29USlE5bnZOeG10V0o5WlREWmZzNG5pbldXQmdiV3JxYUg4ZlNMMER2WkNPenVjS0JzaDRGSGJ0alR5Tkc5NjY2SXk2MWN6Y2tRMXdrLWo0Ym11RkFsLXVXN3d4T1hmOTRMRklaZWJSbDJEcG1tUUhVcUc2MnNXWUM3dnpTb3VuUkRqSWd1d3BSaUhUdUhfbnfSAeMBQVVfeXFMUC1QNWlZNEhXNEV4T1FYUHEtRVJVU2VpUGdhUGRxR3JjTVBxZ1hHTFFnY0p4NXhOSXdYRmNnb0VTNGc1S1pJVFN1YWxld3BFRjF5U3dCVnRCcFNhTkRHc0lveEFQc3FZTmwyRkZPbDROZDR5U09CRzlhN1IweEZzU01NbHFiZElYbTBjRHkxSk5vbXF0V19KbnNFcy13Vnh1bnBSYzNvMWY4bnFyd3V1ekVMVXg2LUZmMlM0MmNlSEJkcnFzVXZjenpDMEQ0Z2JCdUV4cGpSaFgzZXUyekM0d3ZWNUE?oc=5>

### Charles Schwab Corp Stock (SCHW) Closed Up by 3.26% on Dec 8: What Investors Need To Know
- Summary: Schwab stock closed up 3.26% on Dec 8.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeUtDa1RYeXZieHRUSHpKbzNMVWRRMV9MYURDTEtmRzExb0lKazJVUElxbWxSel9VbHdSSFZYR3V4cnluVzhuM1BaVTNkby02ZXdFdFJLc1hXM2VhdzNNX3NhUVNGeVZ5MVFlX3RqYTM5bVMyaHJyQkdpbzZSci1DaTFDemV2U3RNeUZn?oc=5>

### Charles Schwab (SCHW) Could Be 22% Undervalued On Its Reset 2026 Outlook
- Summary: Schwab may be 22% undervalued per 2026 outlook.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNZmRXM0dhaGp2dHV5V1VNQjZlMUhOaGctUG03b1lTTlFzeThZWkVmUGRKV21mVHlRVm9GUkJjQ01IdVM0dU00OTJacEJRaDM5NmZhWlNHVUR4NDBXRmd5S1E0TTFrZGxUNjVscTlTWGJYOTUwUnVBR2pmTzZyZ0VaakQ3Yk1SUXNxWjlhSDN0eEVJS3N5Z0YweQ?oc=5>

### How Updated 2026 Forecasts At Schwab Has Changed Its Investment Story
- Summary: Schwab’s updated 2026 forecasts alter its investment narrative, potentially impacting investor perception.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOa1lIZWRpTE1taFl2ZkJSSVhsWmZCQkxGZjMzalZxSzNNVW5TRzZoLU5WZml4VEZTTUc2dmZvallCZTZCbDYtR1NmYTRTS3NCbV9OYS1VQXFnS205N3hEMXZCQ0oybXFXSWdEVHBsYlJyR0NGcm5fd0l3QWs4VHgzemIyVWRtS3dmQXViQ0FPQjRMS0FnRGVzZnE2bXZaYXVQNlFXcw?oc=5>

### Charles Schwab (SCHW) Could Be 23% Undervalued After Its New Shelf Registration
- Summary: Schwab’s new shelf registration suggests a 23% undervaluation, indicating potential upside for investors.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQZnFGbUZ4cXF5SEpwbUpDcUR3X2xwY3dNaWI2dnYzY3pUdXJ0cm1rNExpNk1sVEF6bVJlTHZrNWg1cUlNbFNqNkpCOTE5MUVUaEVnUGJzaHp4WlJOVjk3a0dIWG5CemdQall6WlZEQlJkY2NvUkJQYUdtU2ZVWlY5RkItUnpBNndNUmNLYVctYVM3dlRnTEtmVk11NGdnMUZtVS10WmNwQ2liSC1DNmtJSVUycFBYZGg4MDZrZDBIejVEaHpsd3hKekVRLVFNa0JYLVZjcm9vbFVmbVZJT0HSAeMBQVVfeXFMTXItNGpleFVDSy1FcFd2OGhCbm51eFF1ZUx2X1lOWDJVT3NiZ1c3VVduUnd6bWM5LWRyOEpodVh0dHJqSm9mZm9zTTYtQjBMUlhXRlpGTThlOHVvQndJNkttZmV0bnhhaWdnUlRpcTJpaXlYblk1YnFpMzFZWVVoU0o0Q09DazlhWEdXRDVGTGdWT01DcnR4b01tSlBhaDlGeWVLbUpHSVV6SXlSU25odmZrVmhyM2RPSmk0QWNzU2FZMWFkMjZpRm95cEsweXlDYVNMeVV4Y2ljQmNNVGROM0kzVDg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.59** | **3.59** | **N/A** | **16.90** | **162,538,143,744.00 USD** | **1.23** |
| IBKR | 28.88 | 5.68 | N/A | 13.50 | 132,865,540,096.00 USD | 19.07 |
| HOOD | 31.83 | 6.25 | N/A | 11.80 | 62,476,083,200.00 USD | -49.15 |
| LPLA | 15.32 | 3.60 | N/A | 17.80 | 20,822,794,240.00 USD | -27.16 |

Peers fetched as_of: 2026-12-08; SCHW reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): 7,171,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,906,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/316709/000031670926000038/schw-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisAFBVV95cUxPYWxtZDVTN2FZRlhTak1IUDB2MVc1bkt3RFUtdURLV0ZLZkN3SWxYMXBwTmpPcThZb2JEamdHbWJZMUlXSXYwVWRXcVo4ZThxYXZOejhPUi15dEFSNHZvZDVUb0t1SEttQ2RySlNWVFVGT2tWWUVKeXJhQ2lSaDlKYXlrRUZhdk85NjRzSzRTRXhaeUQxeFo0M25KOTUzZDd0WEw3My1leWNtTF94Rm9UeA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPejJFX1J1N0tFc3h2a2dnTGdadkxua25XWnJOVk9Hbi1xakZqXzRTRlpjd2tRcHB4WVVBZnJmVGlBNFRCRU00NHRpaVlLZXV6V2loZHliOXhja2lHRjJUWHZHOU1sX3MxWE0tcFVjekxVak1mR3E1NVJ4bUU3UXROcVVZUjQtaE5ydTE3eGRJT24zNVI5U094T3A4LVk?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxPaHhtZHpwWnZHdHFlMWhibGxmV2V5LXdrRElzeXEwYTJ4SllGT2J5QVAxVTUwUVZ5X1NEUnZxNURUMVBacGRvSmFSdldEb29USlE5bnZOeG10V0o5WlREWmZzNG5pbldXQmdiV3JxYUg4ZlNMMER2WkNPenVjS0JzaDRGSGJ0alR5Tkc5NjY2SXk2MWN6Y2tRMXdrLWo0Ym11RkFsLXVXN3d4T1hmOTRMRklaZWJSbDJEcG1tUUhVcUc2MnNXWUM3dnpTb3VuUkRqSWd1d3BSaUhUdUhfbnfSAeMBQVVfeXFMUC1QNWlZNEhXNEV4T1FYUHEtRVJVU2VpUGdhUGRxR3JjTVBxZ1hHTFFnY0p4NXhOSXdYRmNnb0VTNGc1S1pJVFN1YWxld3BFRjF5U3dCVnRCcFNhTkRHc0lveEFQc3FZTmwyRkZPbDROZDR5U09CRzlhN1IweEZzU01NbHFiZElYbTBjRHkxSk5vbXF0V19KbnNFcy13Vnh1bnBSYzNvMWY4bnFyd3V1ekVMVXg2LUZmMlM0MmNlSEJkcnFzVXZjenpDMEQ0Z2JCdUV4cGpSaFgzZXUyekM0d3ZWNUE?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeUtDa1RYeXZieHRUSHpKbzNMVWRRMV9MYURDTEtmRzExb0lKazJVUElxbWxSel9VbHdSSFZYR3V4cnluVzhuM1BaVTNkby02ZXdFdFJLc1hXM2VhdzNNX3NhUVNGeVZ5MVFlX3RqYTM5bVMyaHJyQkdpbzZSci1DaTFDemV2U3RNeUZn?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNZmRXM0dhaGp2dHV5V1VNQjZlMUhOaGctUG03b1lTTlFzeThZWkVmUGRKV21mVHlRVm9GUkJjQ01IdVM0dU00OTJacEJRaDM5NmZhWlNHVUR4NDBXRmd5S1E0TTFrZGxUNjVscTlTWGJYOTUwUnVBR2pmTzZyZ0VaakQ3Yk1SUXNxWjlhSDN0eEVJS3N5Z0YweQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOa1lIZWRpTE1taFl2ZkJSSVhsWmZCQkxGZjMzalZxSzNNVW5TRzZoLU5WZml4VEZTTUc2dmZvallCZTZCbDYtR1NmYTRTS3NCbV9OYS1VQXFnS205N3hEMXZCQ0oybXFXSWdEVHBsYlJyR0NGcm5fd0l3QWs4VHgzemIyVWRtS3dmQXViQ0FPQjRMS0FnRGVzZnE2bXZaYXVQNlFXcw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQZnFGbUZ4cXF5SEpwbUpDcUR3X2xwY3dNaWI2dnYzY3pUdXJ0cm1rNExpNk1sVEF6bVJlTHZrNWg1cUlNbFNqNkpCOTE5MUVUaEVnUGJzaHp4WlJOVjk3a0dIWG5CemdQall6WlZEQlJkY2NvUkJQYUdtU2ZVWlY5RkItUnpBNndNUmNLYVctYVM3dlRnTEtmVk11NGdnMUZtVS10WmNwQ2liSC1DNmtJSVUycFBYZGg4MDZrZDBIejVEaHpsd3hKekVRLVFNa0JYLVZjcm9vbFVmbVZJT0HSAeMBQVVfeXFMTXItNGpleFVDSy1FcFd2OGhCbm51eFF1ZUx2X1lOWDJVT3NiZ1c3VVduUnd6bWM5LWRyOEpodVh0dHJqSm9mZm9zTTYtQjBMUlhXRlpGTThlOHVvQndJNkttZmV0bnhhaWdnUlRpcTJpaXlYblk1YnFpMzFZWVVoU0o0Q09DazlhWEdXRDVGTGdWT01DcnR4b01tSlBhaDlGeWVLbUpHSVV6SXlSU25odmZrVmhyM2RPSmk0QWNzU2FZMWFkMjZpRm95cEsweXlDYVNMeVV4Y2ljQmNNVGROM0kzVDg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
