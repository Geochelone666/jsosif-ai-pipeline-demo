# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:08:14.166127+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 6, 'ai': 12, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 428.1900 |
| Return 1D (%) | -2.6642 |
| Return 1W (%) | -6.6249 |
| Return 1M (%) | -18.1077 |
| Return YTD (%) | -10.7277 |
| Return 1Y (%) | -9.7781 |
| Annualized volatility (%) | 34.9297 |
| Beta vs SPY | 0.9499 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | -0.1030 |
| Downside deviation (rf=0, %) | 22.8413 |
| Sortino (rf=0) | -0.1575 |
| Historical VaR 95% (1D, %) | 3.1728 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4197 |
| Tracking error vs SPY (%) | 31.7136 |
| P/E (trailing) | 22.04 |
| P/B | 6.67 |
| EV/EBITDA | 15.58 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 17.45 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.10 |
| MA50 | 508.5776 |
| Close vs MA50 (%) | -15.8064 |
| MA200 | 447.3138 |
| Close vs MA200 (%) | -4.2752 |
| RSI (14, Wilder) | 29.1246 |
| MACD (12,26) | -19.7834 |
| MACD signal (9) | -15.4302 |
| MACD histogram | -4.3533 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 428.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.6642 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.6249 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -18.1077 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -10.7277 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -9.7781 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9297 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8413 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1575 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1728 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4197 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7136 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9499 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1030 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.4469 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0955 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.0397 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 29.1246 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.3533 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.8064 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.2752 -> Slightly below the moving-average trend level.

## TAILWINDS

### Microsoft Stock Rises: What's Happening?
- Summary: Microsoft Stock Rises: What's Happening?
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1E1TmhheWszZVVRb0xTMjF4NEpycG9SVHJQVmxvZHplMXhkUXQ4NTZ0bkFhV1ZESWNfaldOMmNmaDNXYnotRmJRVHUtZ01Zc09BZHZQMDJpVl9JU05IaUJOcTZ2MFdhd1ZPSjhzVGhJMzVJOEZDdHlMb3B3UGw1S2ZiUm9yVXN2YzRiOUdOLTgyZW5kY05vX1VGeTFjcTA?oc=5>

### Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Summary: Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5>

### Accelerating Azure Growth and Copilot Adoption Powered Microsoft Corporation (MSFT) in Q3
- Summary: Azure and Copilot growth boost MSFT's Q3 performance.
- Date: 2026-12-15 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQMGpsUUl0VnlxR2REenBvMG82alZWV0dVT0JVTWdPZFhwaFBmRUwzSkZUbHdzNUJZaURnLUEwaDNWRHJabExVd2FIMGhSVEZKME9CeXJWNkVsUzkxemxOUEY2X0V3RGx4OEhZa2JMV1BsUV92akE0MWh0VWtfVFdjTFVOeklYWnQ2QlJtT21FOUJlWGlycVpzeTlmUGdDTjJmZlVFeHkwbm5DS0U?oc=5>

### Microsoft Corp.’s (MSFT) Azure Growth Driven by Unmet Computing Demand
- Summary: Azure growth driven by unmet computing demand signals strong cloud adoption.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOejhTZDkxRXZQQ1ZVOVZmeEI5X2NvY0ZZelE0U2dMQXBNUEtMZlZwYUlYMDBFb29QOFFBLTFER0p4Tk9CZWpvaE5GUjZRVjc5MHplSnh4NzlSZEloekNSU0l3SGV4TmRoU3pFTHRyVWtvRDIxb3RKcnlJeUZIWW5qQ0NFaUhYR2JnQndPRzN0VVhaYUNhS2FGMQ?oc=5>

## HEADWINDS

### Microsoft Stock (NASDAQ:MSFT) Slips amid Microsoft 365 Flaw Discovery
- Summary: Microsoft Stock (NASDAQ:MSFT) Slips amid Microsoft 365 Flaw Discovery
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNemxmWEVNVlpEaVo1eTNSQlFiVzhuVXdFR2w4X1NLNWJQU001STVhM3NDeEM3bTJJME9FeWZQcDJFLTU5T1hQS1BNbHlTcG1KY0FUMEVaeVdDWVhBZlg1Y3FSR0Z5YUdUUHlWYnlSS2ROVC1TZHdSOGNucDc3MUlkYUprcTA0NU5wTmM3Z3FLekdraGx4TGxUS0xvbXA?oc=5>

### Microsoft Stock (MSFT) Falls 2.7% After Azure Outages (Dec 14)
- Summary: Microsoft Stock (MSFT) Falls 2.7% After Azure Outages (Dec 14)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNSUE5QjFKOThSWnhnRnByX1pxdllXOFExaG15eE14QVdoQzdqTnNWYUNIWU5aT1gtcXNldTFTa2JLOW9fMGg2c2wzYWVlbVlJcDhPQVNoM3B5UjJIYVhrT3Zua3pzN1lVVWUtd084N0VGTVVEMUQwelVqRlVQWGRsTVZ3V0Q?oc=5>

### Microsoft Stock Just Fell 20% From Its Record High for the 15th Time Since 1986. History Says What Came Next.
- Summary: MSFT shares dropped 20% from record high.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQc19IaE9pNkwydDc1NHF2UDBvakppVGdlYk1XZGFHa2xyazk3V3N5NlVUbmFBa0JHdUc3VGpUdVM3U0hlMzVBMEg1WnJ3dV9JeHE1cHdfRFJfczU1b3RPb1BYR2puWnNRdEJMbWlrZ0Z0X2R2R3A1RmFYeUNFRXp3eWN2V0tIRDg3c2RUZF9qWnhaS1A3MjNNOXBSWUVCaThYQ3hkMi1HODZZM3lNZnlKZy1QY1BCdlNxcXdF?oc=5>

### Microsoft Stock Hits Its Lowest Since July After a Second Outage in 2 Days
- Summary: Stock fell to July lows following consecutive outages.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOY1Vxc3BqVFR3THJCRENzSW9na0p4MUJvZkhVMnNtOUpaQ2NjeG1Mdm5TRjhldlpKYjN4QWdtM1JydEhTSy0xQlZzTUNSMHVfTXRKWjFmMmlvMVVuVFNzWm14RFdvYlI5b0xqci1rYkU0bUJNaXJIbHJkdkIzQzBqWVlhWWtGYkluMFJTci1uZkM5Qnl4anhVTmtCTjVQcHc5R1ZRMDJzWlpFZGtTZ202ZkhFaC1RVHY2MHc?oc=5>

### Microsoft (MSFT) Said An Internal Glitch Caused Its Azure Storage Outage
- Summary: Internal glitch caused Azure storage outage, impacting service reliability.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOTXBIXzZUMlhpQkZTVHFmVFdrMGZEM2o5eUxiN0hmS2hxM2VUQkI5enRCTHpRUTU4aVdVb19OYkZUZXV1S2ltR1EwS01USDdrUXc5aU9iNWpVaU9yNnpENUw3dlBOWm1DNUFCdDB3UUJ3d0VCSXhVM0xNUjZhYlBxcVJPM0t1R3dfTmtaRldiaHZ6bHVaRVNrY3I3UDQ?oc=5>

## CATALYSTS

### Microsoft Stock Trades at 21x Forward Earnings: Why JPMorgan Thinks MSFT Is Cheap
- Summary: Microsoft Stock Trades at 21x Forward Earnings: Why JPMorgan Thinks MSFT Is Cheap
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNdWtyUDRYaXZzU2ZyaG9aNlN5emMzWUZPVjBaQW1ZWjFINnNRZ1ptQnZ0VHFwV25EbDM2OW5PSlJRVFVSNENmXzJScXU1U1BkamVBRm5EVC1Hem1Rbmh1MHlMQzVtSkdpZmFFM0VKb19CODY0UzBwMWNnZzVDM2swUUdfaEdlYXZYREtYeUxFTGJpeTVCWTdKNXlCSU1RQnpsampXa1dFU0RHRVhuOUE?oc=5>

### Microsoft rises as JPMorgan adds to Analyst Focus List (MSFT)
- Summary: Microsoft rises as JPMorgan adds to Analyst Focus List (MSFT)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPS25oeU5NcHNmODdSMHdyelZxWmoyaDV2Rm03RWp5U19zTU1UM1hFOVdURnMtbzBaTkhET0ZDMXBSdUNkMjVwM19tMk56cG1UOGNPeE81OHBxaXBuTUN4UThZTVhaM19UcWZKcm50MDdjVERad2xqZENQb2syeWNCU0FWSkdiQ3Y1RHF1RFpTVldESlNjUWc0?oc=5>

### Microsoft (MSFT) Stock Moves -1.30%: What You Should Know
- Summary: Microsoft shares fell 1.3% amid market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5>

### Microsoft Stock: JPMorgan Sees 46% Upside - Microsoft (NASDAQ:MSFT)
- Summary: JPMorgan forecasts 46% upside for MSFT.
- Date: 2026-12-15 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNSTV6VEhoY1dDV1BwWEhnRzNGWDZQUUpDTmNwbDUtZkNnSkYxMEktazladjNaSGF5RGpaNmd1TEpKc2p4QjlsTXBybWFnQlZlRl9HZjF1ZFN2TlRZQUVzOERsV0V0Y016NHNHd1QycDZIYTJFZlAzdTM5UVc5NjNOeHRIYVpSajR4LWxGWVg5blJ1XzdfNGNCS1hzUEZFOHdVN1Mzd1Uybl9Mdw?oc=5>

## RISKS

### Microsoft Stock Called Oversold After Service Outages
- Summary: Service outages led to oversold sentiment on MSFT stock.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5>

### How to Play MSFT Stock as Microsoft Faces a Perfect Storm
- Summary: Analysts warn of potential challenges for MSFT amid market pressures.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQQThTTkJkSGtSVWtSc1N2R09CTzA4RWdNQkxNTllWMEdIejF1dG1QY3BQRGNzOGtYbnRSSlVSNS1WYWZxX2JyVzNPMGN6ZEV2VEFBdlcydmdzWEJRZUhySlk5Nm8xSnlBZElZVG9UQmFFZGc3QzhWYjJnLU5fdGdmNU9HOWVnUDJnT3luWDRnUl9yUlktTkJJa2xMRHVKYm53QXY0?oc=5>

### The Chip Morgan Stanley Flagged at Microsoft (MSFT)
- Summary: Morgan Stanley flagged chip-related concerns for MSFT.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNSEx1YzZhYXpFQVdtSEx4UDJpSWxjMWN6TVVKRGlDZk0waTB3LWFIRnlCNHladDNFb1AxbjFQdVpBRzFnNHpVSGlyaURkcEZWZXZVY0x6SFY2V0poaHRxSnNSa0xLLW5wejVJb2xOcF92RmFYTXo4TWhFY3U3OVBxSmxfYmlkd1VwNV9pNmhNWmlTcHI4cGRyRFZpRHgzS09yajRwdw?oc=5>

### Microsoft Releases Update to Address Its Second Security Flaw in a Week. What All the Issues Mean for MSFT Stock.
- Summary: MSFT addresses second security flaw in a week.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxPakdKUUhyMUVoLUMwWm1EaWVSSkozNGNXX0tEV1pKd1ZnZUVtRHNOOXMyc0tRQ0otTlRTQko2Z2tZSm5oNHN4VXQ2MTJmNTV1T3BWMlhiTUJUdXNucWdUbXdrcDZ4TUNQUERtWUZjb2ZuWVR6QzdGOUdteW5raXVadTFoblVuaHVnTFloMGxrNWdJNEVpTWR3TEROTXJvSHdlM2IxaXVyMXBzc25rSC1CLXRlOUZfLVVIQk9GSEc5Nkp6VHJvUjVqRzdOOVp4dlRBRkpGSXlQNFlkTXVMMnN3NlhWck03VVJGbDI4?oc=5>

### JPMorgan Sets Wall Street’s Lowest 2027 S&P 500 Target, Adds Microsoft To Top Stock List
- Summary: JPMorgan lowered 2027 S&P 500 target, listing MSFT among top stocks.
- Date: 2026-12-15 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNNGd3bjJrWktCV2FPLVMtNmFIQ3pWRjJ2cDJPM0d0WG9fbEhaLUhZUDR0OWVlOVZvbU1rNG5ZNkt2LUZVWDlUUy12UTZfYVkwOS14bFdTRHA4cnVsYVV0ZEMxOTRRdzI0MlFuR0FyWHBpQVFvMEZmYWdWRlFZdUdTMnNLOGdZOF9zaVVVWEgxdVNGTUlNdk56N3FqNnZpaUh1TzZqakJfcUg5ZFBNcHkzd29aYmFDbzFYUnhEOURDRDEtMEVESHZ4R2x5QjlPdmRRaTRiZmJPdU9uWFhSc3haMTdB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **22.04** | **6.67** | **15.58** | **18.80** | **3,135,933,251,584.00 USD** | **-9.78** |
| ORCL | 16.82 | 4.07 | 11.97 | 37.60 | 337,710,120,960.00 USD | -47.40 |
| GOOGL | 13.71 | 4.89 | 16.88 | 24.70 | 3,228,035,448,832.00 USD | -13.57 |
| AMZN | 20.28 | 4.42 | 15.80 | 12.10 | 2,712,691,802,112.00 USD | 11.98 |

Peers fetched as_of: 2026-12-15; MSFT reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1E1TmhheWszZVVRb0xTMjF4NEpycG9SVHJQVmxvZHplMXhkUXQ4NTZ0bkFhV1ZESWNfaldOMmNmaDNXYnotRmJRVHUtZ01Zc09BZHZQMDJpVl9JU05IaUJOcTZ2MFdhd1ZPSjhzVGhJMzVJOEZDdHlMb3B3UGw1S2ZiUm9yVXN2YzRiOUdOLTgyZW5kY05vX1VGeTFjcTA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNMmRNYjhEb29UeG83OG1Hd0MzSHpocEVYMEVXWU1Rc1NwbEhJem1jMV9Tc01xRWdWWU5WR0Y0Yjd5WWVPbklyeFFONW9zLXRKYWNMWHBtVTdVR0hCVzN1RHRHMXkyaEI2eHoySm8tU1lMbTNkbFpxaHJmSFZ5T0NWdjIyWVF0VXMxWEZZSk1IaDFpUGwyVVRkNjFtVXhSQQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQMGpsUUl0VnlxR2REenBvMG82alZWV0dVT0JVTWdPZFhwaFBmRUwzSkZUbHdzNUJZaURnLUEwaDNWRHJabExVd2FIMGhSVEZKME9CeXJWNkVsUzkxemxOUEY2X0V3RGx4OEhZa2JMV1BsUV92akE0MWh0VWtfVFdjTFVOeklYWnQ2QlJtT21FOUJlWGlycVpzeTlmUGdDTjJmZlVFeHkwbm5DS0U?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOejhTZDkxRXZQQ1ZVOVZmeEI5X2NvY0ZZelE0U2dMQXBNUEtMZlZwYUlYMDBFb29QOFFBLTFER0p4Tk9CZWpvaE5GUjZRVjc5MHplSnh4NzlSZEloekNSU0l3SGV4TmRoU3pFTHRyVWtvRDIxb3RKcnlJeUZIWW5qQ0NFaUhYR2JnQndPRzN0VVhaYUNhS2FGMQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNemxmWEVNVlpEaVo1eTNSQlFiVzhuVXdFR2w4X1NLNWJQU001STVhM3NDeEM3bTJJME9FeWZQcDJFLTU5T1hQS1BNbHlTcG1KY0FUMEVaeVdDWVhBZlg1Y3FSR0Z5YUdUUHlWYnlSS2ROVC1TZHdSOGNucDc3MUlkYUprcTA0NU5wTmM3Z3FLekdraGx4TGxUS0xvbXA?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNSUE5QjFKOThSWnhnRnByX1pxdllXOFExaG15eE14QVdoQzdqTnNWYUNIWU5aT1gtcXNldTFTa2JLOW9fMGg2c2wzYWVlbVlJcDhPQVNoM3B5UjJIYVhrT3Zua3pzN1lVVWUtd084N0VGTVVEMUQwelVqRlVQWGRsTVZ3V0Q?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQc19IaE9pNkwydDc1NHF2UDBvakppVGdlYk1XZGFHa2xyazk3V3N5NlVUbmFBa0JHdUc3VGpUdVM3U0hlMzVBMEg1WnJ3dV9JeHE1cHdfRFJfczU1b3RPb1BYR2puWnNRdEJMbWlrZ0Z0X2R2R3A1RmFYeUNFRXp3eWN2V0tIRDg3c2RUZF9qWnhaS1A3MjNNOXBSWUVCaThYQ3hkMi1HODZZM3lNZnlKZy1QY1BCdlNxcXdF?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOY1Vxc3BqVFR3THJCRENzSW9na0p4MUJvZkhVMnNtOUpaQ2NjeG1Mdm5TRjhldlpKYjN4QWdtM1JydEhTSy0xQlZzTUNSMHVfTXRKWjFmMmlvMVVuVFNzWm14RFdvYlI5b0xqci1rYkU0bUJNaXJIbHJkdkIzQzBqWVlhWWtGYkluMFJTci1uZkM5Qnl4anhVTmtCTjVQcHc5R1ZRMDJzWlpFZGtTZ202ZkhFaC1RVHY2MHc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOTXBIXzZUMlhpQkZTVHFmVFdrMGZEM2o5eUxiN0hmS2hxM2VUQkI5enRCTHpRUTU4aVdVb19OYkZUZXV1S2ltR1EwS01USDdrUXc5aU9iNWpVaU9yNnpENUw3dlBOWm1DNUFCdDB3UUJ3d0VCSXhVM0xNUjZhYlBxcVJPM0t1R3dfTmtaRldiaHZ6bHVaRVNrY3I3UDQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNdWtyUDRYaXZzU2ZyaG9aNlN5emMzWUZPVjBaQW1ZWjFINnNRZ1ptQnZ0VHFwV25EbDM2OW5PSlJRVFVSNENmXzJScXU1U1BkamVBRm5EVC1Hem1Rbmh1MHlMQzVtSkdpZmFFM0VKb19CODY0UzBwMWNnZzVDM2swUUdfaEdlYXZYREtYeUxFTGJpeTVCWTdKNXlCSU1RQnpsampXa1dFU0RHRVhuOUE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPS25oeU5NcHNmODdSMHdyelZxWmoyaDV2Rm03RWp5U19zTU1UM1hFOVdURnMtbzBaTkhET0ZDMXBSdUNkMjVwM19tMk56cG1UOGNPeE81OHBxaXBuTUN4UThZTVhaM19UcWZKcm50MDdjVERad2xqZENQb2syeWNCU0FWSkdiQ3Y1RHF1RFpTVldESlNjUWc0?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNSTV6VEhoY1dDV1BwWEhnRzNGWDZQUUpDTmNwbDUtZkNnSkYxMEktazladjNaSGF5RGpaNmd1TEpKc2p4QjlsTXBybWFnQlZlRl9HZjF1ZFN2TlRZQUVzOERsV0V0Y016NHNHd1QycDZIYTJFZlAzdTM5UVc5NjNOeHRIYVpSajR4LWxGWVg5blJ1XzdfNGNCS1hzUEZFOHdVN1Mzd1Uybl9Mdw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQQThTTkJkSGtSVWtSc1N2R09CTzA4RWdNQkxNTllWMEdIejF1dG1QY3BQRGNzOGtYbnRSSlVSNS1WYWZxX2JyVzNPMGN6ZEV2VEFBdlcydmdzWEJRZUhySlk5Nm8xSnlBZElZVG9UQmFFZGc3QzhWYjJnLU5fdGdmNU9HOWVnUDJnT3luWDRnUl9yUlktTkJJa2xMRHVKYm53QXY0?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNSEx1YzZhYXpFQVdtSEx4UDJpSWxjMWN6TVVKRGlDZk0waTB3LWFIRnlCNHladDNFb1AxbjFQdVpBRzFnNHpVSGlyaURkcEZWZXZVY0x6SFY2V0poaHRxSnNSa0xLLW5wejVJb2xOcF92RmFYTXo4TWhFY3U3OVBxSmxfYmlkd1VwNV9pNmhNWmlTcHI4cGRyRFZpRHgzS09yajRwdw?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxPakdKUUhyMUVoLUMwWm1EaWVSSkozNGNXX0tEV1pKd1ZnZUVtRHNOOXMyc0tRQ0otTlRTQko2Z2tZSm5oNHN4VXQ2MTJmNTV1T3BWMlhiTUJUdXNucWdUbXdrcDZ4TUNQUERtWUZjb2ZuWVR6QzdGOUdteW5raXVadTFoblVuaHVnTFloMGxrNWdJNEVpTWR3TEROTXJvSHdlM2IxaXVyMXBzc25rSC1CLXRlOUZfLVVIQk9GSEc5Nkp6VHJvUjVqRzdOOVp4dlRBRkpGSXlQNFlkTXVMMnN3NlhWck03VVJGbDI4?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNNGd3bjJrWktCV2FPLVMtNmFIQ3pWRjJ2cDJPM0d0WG9fbEhaLUhZUDR0OWVlOVZvbU1rNG5ZNkt2LUZVWDlUUy12UTZfYVkwOS14bFdTRHA4cnVsYVV0ZEMxOTRRdzI0MlFuR0FyWHBpQVFvMEZmYWdWRlFZdUdTMnNLOGdZOF9zaVVVWEgxdVNGTUlNdk56N3FqNnZpaUh1TzZqakJfcUg5ZFBNcHkzd29aYmFDbzFYUnhEOURDRDEtMEVESHZ4R2x5QjlPdmRRaTRiZmJPdU9uWFhSc3haMTdB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
