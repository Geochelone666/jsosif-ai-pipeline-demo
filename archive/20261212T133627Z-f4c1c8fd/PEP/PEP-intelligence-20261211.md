# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:36:50.609557+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 9, 'unknown': 1, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 16 named publishers; 1 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 133.9700 |
| Return 1D (%) | -0.1491 |
| Return 1W (%) | -3.0397 |
| Return 1M (%) | -5.9285 |
| Return YTD (%) | -2.7813 |
| Return 1Y (%) | -6.3819 |
| Annualized volatility (%) | 21.8543 |
| Beta vs SPY | -0.1433 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | -0.1944 |
| Downside deviation (rf=0, %) | 14.9464 |
| Sortino (rf=0) | -0.2842 |
| Historical VaR 95% (1D, %) | 2.2237 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1010 |
| Tracking error vs SPY (%) | 27.9786 |
| P/E (trailing) | 16.85 |
| P/B | 8.20 |
| EV/EBITDA | 11.67 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 15.59 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.95 |
| MA50 | 135.3730 |
| Close vs MA50 (%) | -1.0364 |
| MA200 | 140.3012 |
| Close vs MA200 (%) | -4.5126 |
| RSI (14, Wilder) | 38.4676 |
| MACD (12,26) | -0.4552 |
| MACD signal (9) | 0.5656 |
| MACD histogram | -1.0207 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 133.9700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1491 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.0397 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.9285 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.7813 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -6.3819 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.8543 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.9464 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2842 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2237 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1010 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 27.9786 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1433 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1944 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.5940 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.9539 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.8516 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 38.4676 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.0207 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.0364 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.5126 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### PepsiCo (PEP) Stock Looks Discounted On Its 11% Three Year Slide
- Summary: PepsiCo (PEP) Stock Looks Discounted On Its 11% Three Year Slide
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNYTBuYlZuRDRpWjlOYURHNVh0OF9rQS1qQjY4WS1RcEFsc1Z6ZlBKeEpWdDFUU0M2RXhfN3N5aUFldXlUaHhyWDlLYjA0dDlZdlpaYjNLWV9MSFJLb1RvZ0pKMlVwNDJmWGpBa3ZIOE1uaWxDbTRfa200bjJUN3VQUHF3YVdaX2Q5ZTVpbGVUZ0R5RnFTRW1BcmlVUWFYc3RwdWtxS1BZekJGdHpDNkRsYVg1b2JvT29pbl9Ba3I2ZVNuZjNVMXFydlNnYXhETTVNMXBZZtIB2gFBVV95cUxQM2N6ZUVKeDBmUWVvUVhIMHhBRWZkRVlJbzI0ckRkSXhndTlEb3N5VWt5MFdfN0pQbXJSWkpYMkVRbnJ4UkRXUkhIVDJ0d3NOSW1MblVXVmJibWFYSndkWU1rQkpmTVdya1NGdnN3X1JabGFrdGI4LWpNQlFRSGlCY1FsMW5IRDIzaTlvQ1E4RkJUVHoxYi1fQWNPLUZkRnpzb1pYcUVSQ3RMREpGVTJnaWJkUWlwNWNJYUg2VmZWS3NHRUlJc2lwV0Q5VkRxbXBzcVZYU0lhNkxQUQ?oc=5>

### PepsiCo Fights for a Home-Market Comeback with a Fresh Plan; PEP Stock Falls
- Summary: PepsiCo Fights for a Home-Market Comeback with a Fresh Plan; PEP Stock Falls
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOE1xR3JHUXhza1E0eU5nbHIxS3YwTkRDZGQzMlY2dWVwZXhBYjhfdXlzY3dVcnBCcmdWYk1FOW1JUTdJWk5SdWZlNE0tTjVDS0ZiV1dyTEU3MXQzemlEOF9JbUNqUHRHUjJsdl9ZcXlFUThjS3loNlJGQk94S3o1ZHlLTmg2UFBfODRPdnV3eDdGUWctblZfRW1ZYkt1TFVPRERiVFExRG0?oc=5>

### Is PepsiCo's Premium Snack Strategy Losing Its Growth Momentum?
- Summary: PepsiCo's premium snack segment shows slowing growth, raising concerns about future performance.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOQlhYY2FBZk9oQXlSc2tDUDhIT000OFllbVVDTmgwM0FFV25hc2VoNzZlVE5VMVRuNnY5eDlxTWpXV1VyamJxYk5NS19tV3lLc1ZsbGUxWlNXSndNRFlnaXBwSDFENmhNT0NRbi1PWFdCXzlXZHZOd3Y2ekxId1VuZmN1R0JkVk5VTmE3NDkwNzMzM2pHZ1MwWjdyRmNUSUFCbFNZZzJONUJfNUpsc2dDcWZtcU5SUHI3dmc?oc=5>

## CATALYSTS

### PepsiCo Stock Sits Out the 2026 Rally, and the 4.3% Dividend Is Drawing Bargain Hunters
- Summary: PepsiCo Stock Sits Out the 2026 Rally, and the 4.3% Dividend Is Drawing Bargain Hunters
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE5peUlTQkd3czE3NUV3SnlKblZFajdJYy1mQ1FPbnNJeldwQWtZUWZ5YS1pUXB4R1dpTXZ2TEFzMUtoRmUzNWU3VEY0M0RTNHNpY3JzcHFUSzVBSlVkWFFTSFFkZmkyWVdKRF9lSDRGU0J3ZmpjX2c?oc=5>

### PepsiCo (PEP) Stock Moves -1.71%: What You Should Know
- Summary: Shares fell 1.71%, reflecting short-term market volatility.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTFBQeGRyaVRYS25ldVhHVkUyU3BlVmRrZFdudWloSnNmc3FjbjZrNmd2WGkyWWN6Ul9mN1ZSZmZTRGcyeGtHUWZ2ZGh4ZUZ4YVRGaFA4SVY3SEtuVmVmUng3OGRIeUpxVWs1ZlhqLW1OcFdEMHJ6Rnh6QnBzZ28yc0E?oc=5>

### PepsiCo's 2026 results are due Feb. 10; its CEO and CFO will take analysts' questions at 8:15 a.m.
- Summary: Upcoming earnings release may influence future valuation.
- Date: 2026-12-07 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPd1prTXJBbE1YMWJvUFpNak4tRXlZZXZudS1KbkpnR0VtRVFzcHRmRHdRUEYxbENsWjBMZTJLZjFQc2tnekJHT0hDVVlXM0tSVHlZWWtIQ2kwWW04ckRVZlpPZW1SeHVnZ3BoV2NPSUdIZ2g2al9DUkctMENnUEtTb2ZkNVRiMGF5N1ZuV01kRVM0dFlKNWxNa0ZBOGI0eGFmbVoyR2JZUTJwdmYzdldMdkhFT1hfNlJRdnc?oc=5>

### PepsiCo Paid $3.3B for SodaStream; in PEP Stock, $3.76B Now
- Summary: PepsiCo acquires SodaStream for $3.3B, valuing the deal at $3.76B in PEP shares.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNZGZvanJwTmxwSFBYOXB0Y0xIa2ZJOHBSd0ZBdFVJeTBVdmN6TUx5dEtGcGpteXh1Y0Y5X2RTTHRLcXNLSWVEUjktN01nSHpWTjUxeXAtMHUxZk5XRktzUFVnVzRqMmxUeFB0dUJsM1BHeEdjUnJkMkt5U0VkbVEzQzZfRmI5eXZEQTRz?oc=5>

### What Do PepsiCo (PEP) Leadership Changes And Supply Chain Pause Signal?
- Summary: Leadership changes and a supply chain pause at PepsiCo may signal strategic shifts, affecting operations and market perception.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxPTXJmcEtOcWFVOTVPY0thQ3h5aVlFMmNHWXl3SWg2YjlOdVE3QWdyNUVKdFFKcTU1Z3NOUlFybmVaZzdEeWRpNlpvUDJqUE9xS19PcEtsM09KcDNJaDZPS1JaeHFuSTVhVkNMTEpmT0Nta3ZYUzRtUXdqRmtfQW5NNF9QZlpvOXRiUVU5b0t5X2hVZms0UGptTzhmVVdnVVZXM29WYW9SRzB4d2VFeU0yaVNVUjVsa1YxSDRxdmRIblhEWlYxeUQxYW9HZ09MMGUydE1VUdIB2gFBVV95cUxNVGtHZlp1cWRlM0d1c3JRQ3hOaXRpMGNZb05GanNJdm5vckhWY0JXZ3lLM3ZpQU1BbGVuWWd4WTNTWTNvaFZjZC1fbHRfNDZJa1NzMVVRWVR5UGtYSHd4SkpqYVEtcjhQY0p3and2SzZvN2QyZ3pLSWx0NHNJVVc0UFozdmF6QzNsMkhBYlpoUUd0bVNJX2M0aFNMOFJVejJHQTJxVU9rTXAzX09PVG9EMnRRX2tkcFZKUVVvalNvd09rQVNpeTFVNXdPWlgzc085ZnVqUXBkNVM1dw?oc=5>

## RISKS

### Is the master plan at PepsiCo to split into two companies? (PEP:NASDAQ)
- Summary: Speculation that PepsiCo may split into two entities, potentially affecting shareholder value.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNS09qM2gxd2dla09lZDQxRmZwRFpsSlVmcEpLanB0XzRadEVVbHpyUW5jR0RrWGxIMGh2SGdZcmd3dGpUR1JXMTU3X29YS3J4SzZackNBclJfTWtTNHRGaFVNUm40dTRXNFFaU2d5ZjF2ZEFEMzdybjFSWDMzMGJlYzcyOTB0SnZJX0VCUUQ4SWZqRWZkT2dNb1k2SQ?oc=5>

### Is PepsiCo’s Dividend Enough To Offset Its Stock?
- Summary: Dividend level may not fully compensate for stock valuation concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPMVN1U2xJMjBScE5Ib05ueFlEaWNXeVdVNU5qNnBvU2hKWTlBajc2endKOHZiZU9UcmVEWDlQOHF3YzJXYUJGSEd4NTNzd2RMNzNfN2dYQ3l3VzBLOHNVTVRCYm5VMzFEa0cwU05zUmh4cGJTajlZc3QyWGtveTY0bnE0akNNXzBTbXpZcDR0OWpXUkR3YWhUaTVVOFZPZklrMlBsVGRGZlhYWjFa?oc=5>

### Why Is PepsiCo (PEP) Replacing U.S. Leaders And Halting A Supply Chain Pilot?
- Summary: PepsiCo stops a supply‑chain pilot and replaces U.S. leaders, signaling operational setbacks.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOV3ZjMmpXcGo3MWhWSVRZMjZ4Wm9VQlpOZkFqdk5yUEZXc3dsRm9CaHFybTBPeTJRaHMtLUdDT1RiYmhZVnI0aGdpTHl4WV92a0h1aGk1dnpaYzFrbUNVN3dTOVItVW9qQVBKRjllRzJJVWtqeWEzaEU1NmstU2lmTVlR?oc=5>

### PepsiCo (PEP): Elliott’s Turnaround Push Faces a Profitability Test
- Summary: Analyst Elliott questions PepsiCo’s profitability amid turnaround efforts.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNQTVjb1NpRi1LSFFyeV9CNjNLTEtsZW9iMHVpenpKSk5PQWRfTjJVYmlUQ1RyT20zVl9Wdl91V25hQmE3YkYwTDVMTUw2SjNXTlFOR2xLTHdkcXZfV1VCT0YxMk5WbG9ZRXg4QWdEYWhuMDVjcklJbjF1ZmFJQW4zcDFTNTlFVEtzb19wR0hHQUYxeHE5YU5wZ3FrSHRsakVWREE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **16.85** | **8.20** | **11.67** | **5.60** | **182,566,436,864.00 USD** | **-6.38** |
| KO | 27.62 | 10.84 | 25.08 | 7.40 | 405,153,153,024.00 USD | 39.69 |
| MNST | 38.85 | 8.50 | 26.93 | 16.70 | 83,664,060,416.00 USD | 17.92 |
| KDP | 29.68 | 1.76 | 15.81 | 70.60 | 47,025,635,328.00 USD | 15.34 |

Peers fetched as_of: 2026-12-11; PEP reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNYTBuYlZuRDRpWjlOYURHNVh0OF9rQS1qQjY4WS1RcEFsc1Z6ZlBKeEpWdDFUU0M2RXhfN3N5aUFldXlUaHhyWDlLYjA0dDlZdlpaYjNLWV9MSFJLb1RvZ0pKMlVwNDJmWGpBa3ZIOE1uaWxDbTRfa200bjJUN3VQUHF3YVdaX2Q5ZTVpbGVUZ0R5RnFTRW1BcmlVUWFYc3RwdWtxS1BZekJGdHpDNkRsYVg1b2JvT29pbl9Ba3I2ZVNuZjNVMXFydlNnYXhETTVNMXBZZtIB2gFBVV95cUxQM2N6ZUVKeDBmUWVvUVhIMHhBRWZkRVlJbzI0ckRkSXhndTlEb3N5VWt5MFdfN0pQbXJSWkpYMkVRbnJ4UkRXUkhIVDJ0d3NOSW1MblVXVmJibWFYSndkWU1rQkpmTVdya1NGdnN3X1JabGFrdGI4LWpNQlFRSGlCY1FsMW5IRDIzaTlvQ1E4RkJUVHoxYi1fQWNPLUZkRnpzb1pYcUVSQ3RMREpGVTJnaWJkUWlwNWNJYUg2VmZWS3NHRUlJc2lwV0Q5VkRxbXBzcVZYU0lhNkxQUQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOE1xR3JHUXhza1E0eU5nbHIxS3YwTkRDZGQzMlY2dWVwZXhBYjhfdXlzY3dVcnBCcmdWYk1FOW1JUTdJWk5SdWZlNE0tTjVDS0ZiV1dyTEU3MXQzemlEOF9JbUNqUHRHUjJsdl9ZcXlFUThjS3loNlJGQk94S3o1ZHlLTmg2UFBfODRPdnV3eDdGUWctblZfRW1ZYkt1TFVPRERiVFExRG0?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOQlhYY2FBZk9oQXlSc2tDUDhIT000OFllbVVDTmgwM0FFV25hc2VoNzZlVE5VMVRuNnY5eDlxTWpXV1VyamJxYk5NS19tV3lLc1ZsbGUxWlNXSndNRFlnaXBwSDFENmhNT0NRbi1PWFdCXzlXZHZOd3Y2ekxId1VuZmN1R0JkVk5VTmE3NDkwNzMzM2pHZ1MwWjdyRmNUSUFCbFNZZzJONUJfNUpsc2dDcWZtcU5SUHI3dmc?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE5peUlTQkd3czE3NUV3SnlKblZFajdJYy1mQ1FPbnNJeldwQWtZUWZ5YS1pUXB4R1dpTXZ2TEFzMUtoRmUzNWU3VEY0M0RTNHNpY3JzcHFUSzVBSlVkWFFTSFFkZmkyWVdKRF9lSDRGU0J3ZmpjX2c?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTFBQeGRyaVRYS25ldVhHVkUyU3BlVmRrZFdudWloSnNmc3FjbjZrNmd2WGkyWWN6Ul9mN1ZSZmZTRGcyeGtHUWZ2ZGh4ZUZ4YVRGaFA4SVY3SEtuVmVmUng3OGRIeUpxVWs1ZlhqLW1OcFdEMHJ6Rnh6QnBzZ28yc0E?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPd1prTXJBbE1YMWJvUFpNak4tRXlZZXZudS1KbkpnR0VtRVFzcHRmRHdRUEYxbENsWjBMZTJLZjFQc2tnekJHT0hDVVlXM0tSVHlZWWtIQ2kwWW04ckRVZlpPZW1SeHVnZ3BoV2NPSUdIZ2g2al9DUkctMENnUEtTb2ZkNVRiMGF5N1ZuV01kRVM0dFlKNWxNa0ZBOGI0eGFmbVoyR2JZUTJwdmYzdldMdkhFT1hfNlJRdnc?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNZGZvanJwTmxwSFBYOXB0Y0xIa2ZJOHBSd0ZBdFVJeTBVdmN6TUx5dEtGcGpteXh1Y0Y5X2RTTHRLcXNLSWVEUjktN01nSHpWTjUxeXAtMHUxZk5XRktzUFVnVzRqMmxUeFB0dUJsM1BHeEdjUnJkMkt5U0VkbVEzQzZfRmI5eXZEQTRz?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxPTXJmcEtOcWFVOTVPY0thQ3h5aVlFMmNHWXl3SWg2YjlOdVE3QWdyNUVKdFFKcTU1Z3NOUlFybmVaZzdEeWRpNlpvUDJqUE9xS19PcEtsM09KcDNJaDZPS1JaeHFuSTVhVkNMTEpmT0Nta3ZYUzRtUXdqRmtfQW5NNF9QZlpvOXRiUVU5b0t5X2hVZms0UGptTzhmVVdnVVZXM29WYW9SRzB4d2VFeU0yaVNVUjVsa1YxSDRxdmRIblhEWlYxeUQxYW9HZ09MMGUydE1VUdIB2gFBVV95cUxNVGtHZlp1cWRlM0d1c3JRQ3hOaXRpMGNZb05GanNJdm5vckhWY0JXZ3lLM3ZpQU1BbGVuWWd4WTNTWTNvaFZjZC1fbHRfNDZJa1NzMVVRWVR5UGtYSHd4SkpqYVEtcjhQY0p3and2SzZvN2QyZ3pLSWx0NHNJVVc0UFozdmF6QzNsMkhBYlpoUUd0bVNJX2M0aFNMOFJVejJHQTJxVU9rTXAzX09PVG9EMnRRX2tkcFZKUVVvalNvd09rQVNpeTFVNXdPWlgzc085ZnVqUXBkNVM1dw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNS09qM2gxd2dla09lZDQxRmZwRFpsSlVmcEpLanB0XzRadEVVbHpyUW5jR0RrWGxIMGh2SGdZcmd3dGpUR1JXMTU3X29YS3J4SzZackNBclJfTWtTNHRGaFVNUm40dTRXNFFaU2d5ZjF2ZEFEMzdybjFSWDMzMGJlYzcyOTB0SnZJX0VCUUQ4SWZqRWZkT2dNb1k2SQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPMVN1U2xJMjBScE5Ib05ueFlEaWNXeVdVNU5qNnBvU2hKWTlBajc2endKOHZiZU9UcmVEWDlQOHF3YzJXYUJGSEd4NTNzd2RMNzNfN2dYQ3l3VzBLOHNVTVRCYm5VMzFEa0cwU05zUmh4cGJTajlZc3QyWGtveTY0bnE0akNNXzBTbXpZcDR0OWpXUkR3YWhUaTVVOFZPZklrMlBsVGRGZlhYWjFa?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOV3ZjMmpXcGo3MWhWSVRZMjZ4Wm9VQlpOZkFqdk5yUEZXc3dsRm9CaHFybTBPeTJRaHMtLUdDT1RiYmhZVnI0aGdpTHl4WV92a0h1aGk1dnpaYzFrbUNVN3dTOVItVW9qQVBKRjllRzJJVWtqeWEzaEU1NmstU2lmTVlR?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNQTVjb1NpRi1LSFFyeV9CNjNLTEtsZW9iMHVpenpKSk5PQWRfTjJVYmlUQ1RyT20zVl9Wdl91V25hQmE3YkYwTDVMTUw2SjNXTlFOR2xLTHdkcXZfV1VCT0YxMk5WbG9ZRXg4QWdEYWhuMDVjcklJbjF1ZmFJQW4zcDFTNTlFVEtzb19wR0hHQUYxeHE5YU5wZ3FrSHRsakVWREE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
