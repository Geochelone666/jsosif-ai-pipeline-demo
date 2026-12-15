# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:12:42.606778+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 12, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 8 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 45.83%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 91.0400 |
| Return 1D (%) | 0.7525 |
| Return 1W (%) | -0.1754 |
| Return 1M (%) | -2.0865 |
| Return YTD (%) | -7.6524 |
| Return 1Y (%) | -4.5376 |
| Annualized volatility (%) | 26.1234 |
| Beta vs SPY | 0.3978 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | 0.0073 |
| Downside deviation (rf=0, %) | 19.6990 |
| Sortino (rf=0) | 0.0097 |
| Historical VaR 95% (1D, %) | 2.5289 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2350 |
| Tracking error vs SPY (%) | 27.0393 |
| P/E (trailing) | 15.21 |
| P/B | 3.39 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 11.46 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 92.2944 |
| Close vs MA50 (%) | -1.3592 |
| MA200 | 95.8750 |
| Close vs MA200 (%) | -5.0431 |
| RSI (14, Wilder) | 45.7577 |
| MACD (12,26) | -0.3129 |
| MACD signal (9) | -0.2375 |
| MACD histogram | -0.0755 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 91.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7525 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.1754 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.0865 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -7.6524 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.5376 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.1234 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.6990 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0097 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5289 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2350 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 27.0393 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3978 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0073 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.4615 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.2111 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.7577 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0755 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.3592 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.0431 -> Clearly below the moving-average trend level.

## TAILWINDS

### Charles Schwab: Higher Earnings, Lower Multiple, Still A Buy (NYSE:SCHW)
- Summary: Schwab reports higher earnings and a lower valuation multiple, reinforcing a buy recommendation.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNUm9hZjNuTnJqLU5Vbjg3NVFOaTNPOHZST21RQTlFR2lpU0hwc2RTY21PemRqTWdTcVBhLWxvNGZ6dEFjbHpMeXpVcFBJOUVfQThxekdQQzlmekF0dmg3NHA4cHFRX2ZZdEtCTFFGMmpOTm9sclFxZXlVWjJ6VzlVaEgzb0VOTmJCRHZLNXo2Uk55ZHA1dEEyY0pSaFZHczQ?oc=5>

### Analysts Are Bullish on Top Financial Stocks: Charles Schwab (SCHW), TWFG, Inc. Class A (TWFG)
- Summary: Analysts express positive outlook for Schwab, indicating potential upside.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_wFBVV95cUxPaFY0Z1hmaW9pejBmXzgzWU9LWi1kZ25tcGp0RmZ1aFJkVUtGUk9yeExoNkZJYTVYZXVmX1JZZlJXbHBOdEtkQW5fVU5ad2phU1JaZThDbzJsWm9DM0VhaGR2ZUViTkZGLTAzWkJfR2I5VjgzeUpvb1MtbHMwSkFQOUZkbnpEcmJOTndSUVczV1RhYWVObVQySlJfSFFXZkJCMXNDXzBSSUU1anJRb0pDU3VhZ3E0OThBcklLZ2sxZlU0TlI1TzBDT28xRDVvRUhvOXNVOFJsR18yZllOQnZaWkU4dWVOazE1T1NzbTVKMFR1RnBhMVBDbnhjT3ZkUjA?oc=5>

### Charles Schwab Adds Stephen Klar to Board of Directors
- Summary: Schwab appoints Stephen Klar to its board, signaling governance strengthening.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNenNwWkV1WVNzcWxETERlV3V1T3NGQTNIVnNteTJDN0p5d2gxZ05XSVBkQnNqWlNxV0llVWFKY0hMOGpXR3hTcmgzLXZjd0dXcWxoNy1kVkIwNlpBMm9jY1Q4QWdBdVdsQ0l0Tk43YzMxQ1hreEl3d1RjNm9qWTVFZGVHVVFETHNMTi1oQmRLMklSWjViRUZ1UEdpLWI5SnFFQWROSVU4SzBfQQ?oc=5>

## HEADWINDS

### Charles Schwab Insiders Sell US$147m Of Stock, Possibly Signalling Caution
- Summary: Insider sales of $147m may indicate caution among executives.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQbThrSnhfc2U1Yl9wZE9Jcng3WU9WT0JMRnZSd2hUajJoMWlTQWl6NlktRVJDY2c1OHIxUnhtMWFWVHZCWHVSUThnZjNBZkR2Q3Ezd1lQeEQ4M1RHRE5Fa1NQQzdMNHBQMW5RZTZIbU52RXFGUlRxQWpXUllrUHNBTm1DRzlvLTVJdjVtZVlXNWxvQTZOQjNqREFBTDF4aXRRTmFmeDdpV1RIT3FTQ2c?oc=5>

## CATALYSTS

### Charles Schwab (SCHW) Prepares For 23 Hour Stock Trading On U.S. Exchanges
- Summary: Schwab will offer 23‑hour trading on U.S. exchanges, expanding market access.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPejJFX1J1N0tFc3h2a2dnTGdadkxua25XWnJOVk9Hbi1xakZqXzRTRlpjd2tRcHB4WVVBZnJmVGlBNFRCRU00NHRpaVlLZXV6V2loZHliOXhja2lHRjJUWHZHOU1sX3MxWE0tcFVjekxVak1mR3E1NVJ4bUU3UXROcVVZUjQtaE5ydTE3eGRJT24zNVI5U094T3A4LVk?oc=5>

### Is Charles Schwab (SCHW) Reasonably Priced After Its Q3 Update?
- Summary: Analysts assess Schwab’s valuation post-Q3 earnings release, weighing revenue growth and fee income against market expectations.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPU2ZncmMtMXpSdkd0cGlCTUlMN1BkTVVSWnpkTmdNTGkyU0t4TFpRWHhId0RRclRGT2RtRURPNTl4emdRb0JrT2N5RW02VEN6RUJ4Y2Fvc0pQOEEwSnhaY3BGYk4yaFB2YzZmM3lKMFNoZzdJUG55VjgzU1pDSkgyNy1NclR5N2ZtdkFYaFNoZTFmVkdFeUJueWg2ZWVraTVfSVV3Qg?oc=5>

### Charles Schwab (SCHW) Could Be 22% Undervalued On Its Reset 2026 Outlook
- Summary: Schwab may be 22% undervalued per 2026 outlook.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNZmRXM0dhaGp2dHV5V1VNQjZlMUhOaGctUG03b1lTTlFzeThZWkVmUGRKV21mVHlRVm9GUkJjQ01IdVM0dU00OTJacEJRaDM5NmZhWlNHVUR4NDBXRmd5S1E0TTFrZGxUNjVscTlTWGJYOTUwUnVBR2pmTzZyZ0VaakQ3Yk1SUXNxWjlhSDN0eEVJS3N5Z0YweQ?oc=5>

### How Updated 2026 Forecasts At Schwab Has Changed Its Investment Story
- Summary: Schwab’s updated 2026 forecasts alter its investment narrative, potentially impacting investor perception.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOa1lIZWRpTE1taFl2ZkJSSVhsWmZCQkxGZjMzalZxSzNNVW5TRzZoLU5WZml4VEZTTUc2dmZvallCZTZCbDYtR1NmYTRTS3NCbV9OYS1VQXFnS205N3hEMXZCQ0oybXFXSWdEVHBsYlJyR0NGcm5fd0l3QWs4VHgzemIyVWRtS3dmQXViQ0FPQjRMS0FnRGVzZnE2bXZaYXVQNlFXcw?oc=5>

### Charles Schwab Director Klar Holds 11,300 Common Shares
- Summary: Director Klar holds 11,300 Schwab shares, reflecting insider confidence.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQYnJ1NXdZRURtRThLNTRWY2puakNvNUdvYm5sb3lHcnZ3LWhYaEpWaVg1OWpENjFuVmFTdjFwN0ZWdGJyTjNDUDBUelRsZjVhd0djdVBpbXcxaS1tbHlqWERQQkdocWxrUVdzZlVrRFk1a01zdzdsczBldVdscERGeENxb1IwRzd6dHFfd3hmREZYWUhQdEp3WUFoNTJlU1QxYmdCVjJKU2ZhaDUxM2NpUEctV3pWMlBYQkZUdl81YlFoM1hvTzdCbWRB?oc=5>

### Charles Schwab Corp Stock (SCHW) Closed Up by 3.26% on Dec 8: What Investors Need To Know
- Summary: Schwab stock closed up 3.26% on Dec 8.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeUtDa1RYeXZieHRUSHpKbzNMVWRRMV9MYURDTEtmRzExb0lKazJVUElxbWxSel9VbHdSSFZYR3V4cnluVzhuM1BaVTNkby02ZXdFdFJLc1hXM2VhdzNNX3NhUVNGeVZ5MVFlX3RqYTM5bVMyaHJyQkdpbzZSci1DaTFDemV2U3RNeUZn?oc=5>

### Schwab Reports Monthly Activity Highlights
- Summary: Monthly activity report released by Schwab.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNSDFibWNKTDZXeVBJU1l4VElIcUFUSlNTRXEyZF85eHAwOHp4N2hCenhRM2MxcklhMEpmNXpsTzJ1WUpPc1dQb3c5bk91Q0E2T01yalFEWVhPSXlhMjRYSzdLOHVUekRTRnZueFNOdFlxYUc3T3hNZ2xYejY2eTNFNlM5empVeUFtVll2aXpR?oc=5>

### Charles Schwab's November results: Record $74.6B in net new assets
- Summary: Schwab reported record net new assets of $74.6B in November, indicating strong client inflows and growth.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQMjBuRVlteDA2TUZ6VjBQMkJFekdIdE9CTDBOT0wxM1dnZlF0WW41NXVFVzUyMkFkc3djX0JRVlMwX1F6bjAtZzNjVUVia0hleWxMMlZuUFlJVjg1d1d0bEhwa0x2cUlPazVwMHl5SVNRNC0yWDRNTXI2LWZVbHdWQ0Iya3R5YlpVekZWYnBEMklCVGxsdjRPSENwTi1hUW9ramc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.21** | **3.39** | **N/A** | **16.90** | **153,588,793,344.00 USD** | **-4.54** |
| IBKR | 29.19 | 5.57 | N/A | 13.50 | 130,284,208,128.00 USD | 22.14 |
| HOOD | 29.89 | 5.84 | N/A | 11.80 | 58,414,870,528.00 USD | -43.97 |
| LPLA | 13.78 | 3.24 | N/A | 17.80 | 18,723,850,240.00 USD | -35.31 |

Peers fetched as_of: 2026-12-14; SCHW reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNUm9hZjNuTnJqLU5Vbjg3NVFOaTNPOHZST21RQTlFR2lpU0hwc2RTY21PemRqTWdTcVBhLWxvNGZ6dEFjbHpMeXpVcFBJOUVfQThxekdQQzlmekF0dmg3NHA4cHFRX2ZZdEtCTFFGMmpOTm9sclFxZXlVWjJ6VzlVaEgzb0VOTmJCRHZLNXo2Uk55ZHA1dEEyY0pSaFZHczQ?oc=5
- https://news.google.com/rss/articles/CBMi_wFBVV95cUxPaFY0Z1hmaW9pejBmXzgzWU9LWi1kZ25tcGp0RmZ1aFJkVUtGUk9yeExoNkZJYTVYZXVmX1JZZlJXbHBOdEtkQW5fVU5ad2phU1JaZThDbzJsWm9DM0VhaGR2ZUViTkZGLTAzWkJfR2I5VjgzeUpvb1MtbHMwSkFQOUZkbnpEcmJOTndSUVczV1RhYWVObVQySlJfSFFXZkJCMXNDXzBSSUU1anJRb0pDU3VhZ3E0OThBcklLZ2sxZlU0TlI1TzBDT28xRDVvRUhvOXNVOFJsR18yZllOQnZaWkU4dWVOazE1T1NzbTVKMFR1RnBhMVBDbnhjT3ZkUjA?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNenNwWkV1WVNzcWxETERlV3V1T3NGQTNIVnNteTJDN0p5d2gxZ05XSVBkQnNqWlNxV0llVWFKY0hMOGpXR3hTcmgzLXZjd0dXcWxoNy1kVkIwNlpBMm9jY1Q4QWdBdVdsQ0l0Tk43YzMxQ1hreEl3d1RjNm9qWTVFZGVHVVFETHNMTi1oQmRLMklSWjViRUZ1UEdpLWI5SnFFQWROSVU4SzBfQQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQbThrSnhfc2U1Yl9wZE9Jcng3WU9WT0JMRnZSd2hUajJoMWlTQWl6NlktRVJDY2c1OHIxUnhtMWFWVHZCWHVSUThnZjNBZkR2Q3Ezd1lQeEQ4M1RHRE5Fa1NQQzdMNHBQMW5RZTZIbU52RXFGUlRxQWpXUllrUHNBTm1DRzlvLTVJdjVtZVlXNWxvQTZOQjNqREFBTDF4aXRRTmFmeDdpV1RIT3FTQ2c?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPejJFX1J1N0tFc3h2a2dnTGdadkxua25XWnJOVk9Hbi1xakZqXzRTRlpjd2tRcHB4WVVBZnJmVGlBNFRCRU00NHRpaVlLZXV6V2loZHliOXhja2lHRjJUWHZHOU1sX3MxWE0tcFVjekxVak1mR3E1NVJ4bUU3UXROcVVZUjQtaE5ydTE3eGRJT24zNVI5U094T3A4LVk?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPU2ZncmMtMXpSdkd0cGlCTUlMN1BkTVVSWnpkTmdNTGkyU0t4TFpRWHhId0RRclRGT2RtRURPNTl4emdRb0JrT2N5RW02VEN6RUJ4Y2Fvc0pQOEEwSnhaY3BGYk4yaFB2YzZmM3lKMFNoZzdJUG55VjgzU1pDSkgyNy1NclR5N2ZtdkFYaFNoZTFmVkdFeUJueWg2ZWVraTVfSVV3Qg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNZmRXM0dhaGp2dHV5V1VNQjZlMUhOaGctUG03b1lTTlFzeThZWkVmUGRKV21mVHlRVm9GUkJjQ01IdVM0dU00OTJacEJRaDM5NmZhWlNHVUR4NDBXRmd5S1E0TTFrZGxUNjVscTlTWGJYOTUwUnVBR2pmTzZyZ0VaakQ3Yk1SUXNxWjlhSDN0eEVJS3N5Z0YweQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOa1lIZWRpTE1taFl2ZkJSSVhsWmZCQkxGZjMzalZxSzNNVW5TRzZoLU5WZml4VEZTTUc2dmZvallCZTZCbDYtR1NmYTRTS3NCbV9OYS1VQXFnS205N3hEMXZCQ0oybXFXSWdEVHBsYlJyR0NGcm5fd0l3QWs4VHgzemIyVWRtS3dmQXViQ0FPQjRMS0FnRGVzZnE2bXZaYXVQNlFXcw?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxQYnJ1NXdZRURtRThLNTRWY2puakNvNUdvYm5sb3lHcnZ3LWhYaEpWaVg1OWpENjFuVmFTdjFwN0ZWdGJyTjNDUDBUelRsZjVhd0djdVBpbXcxaS1tbHlqWERQQkdocWxrUVdzZlVrRFk1a01zdzdsczBldVdscERGeENxb1IwRzd6dHFfd3hmREZYWUhQdEp3WUFoNTJlU1QxYmdCVjJKU2ZhaDUxM2NpUEctV3pWMlBYQkZUdl81YlFoM1hvTzdCbWRB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeUtDa1RYeXZieHRUSHpKbzNMVWRRMV9MYURDTEtmRzExb0lKazJVUElxbWxSel9VbHdSSFZYR3V4cnluVzhuM1BaVTNkby02ZXdFdFJLc1hXM2VhdzNNX3NhUVNGeVZ5MVFlX3RqYTM5bVMyaHJyQkdpbzZSci1DaTFDemV2U3RNeUZn?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNSDFibWNKTDZXeVBJU1l4VElIcUFUSlNTRXEyZF85eHAwOHp4N2hCenhRM2MxcklhMEpmNXpsTzJ1WUpPc1dQb3c5bk91Q0E2T01yalFEWVhPSXlhMjRYSzdLOHVUekRTRnZueFNOdFlxYUc3T3hNZ2xYejY2eTNFNlM5empVeUFtVll2aXpR?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQMjBuRVlteDA2TUZ6VjBQMkJFekdIdE9CTDBOT0wxM1dnZlF0WW41NXVFVzUyMkFkc3djX0JRVlMwX1F6bjAtZzNjVUVia0hleWxMMlZuUFlJVjg1d1d0bEhwa0x2cUlPazVwMHl5SVNRNC0yWDRNTXI2LWZVbHdWQ0Iya3R5YlpVekZWYnBEMklCVGxsdjRPSENwTi1hUW9ramc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
