# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:06:18.336087+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 9, 'unknown': 1, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 17 named publishers; 0 exact duplicates; 23 HTTPS source links; largest publisher share 17.39%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 285.5500 |
| Return 1D (%) | -1.5888 |
| Return 1W (%) | -1.5073 |
| Return 1M (%) | 3.9316 |
| Return YTD (%) | -8.5220 |
| Return 1Y (%) | -8.6854 |
| Annualized volatility (%) | 34.9748 |
| Beta vs SPY | 1.2577 |
| Max drawdown (%) | -34.6534 |
| Sharpe (rf=0) | -0.0859 |
| Downside deviation (rf=0, %) | 24.5272 |
| Sortino (rf=0) | -0.1225 |
| Historical VaR 95% (1D, %) | 3.2946 |
| Historical ES 95% (1D, %) | 4.8678 |
| Correlation vs SPY | 0.5701 |
| Tracking error vs SPY (%) | 29.0233 |
| P/E (trailing) | 14.91 |
| P/B | 5.32 |
| EV/EBITDA | 18.40 |
| Revenue growth (%) | 24.70 |
| Forward P/E (estimate) | 18.46 |
| Gross margin (%) | 60.86 |
| Operating margin (%) | 33.32 |
| Return on equity (%) | 44.29 |
| Free cash flow yield (%) | -0.03 |
| MA50 | 290.1870 |
| Close vs MA50 (%) | -1.5980 |
| MA200 | 333.3132 |
| Close vs MA200 (%) | -14.3298 |
| RSI (14, Wilder) | 50.0265 |
| MACD (12,26) | -0.5110 |
| MACD signal (9) | -2.9345 |
| MACD histogram | 2.4235 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 285.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.5888 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.5073 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.9316 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.5220 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -8.6854 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9748 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.5272 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1225 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2946 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8678 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5701 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0233 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2577 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.6534 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0859 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.4626 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 60.8570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.3210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 44.2860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -0.0331 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.9112 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.0265 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.4235 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.5980 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -14.3298 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Alphabet Stock Slips After Cybersecurity Incident: What to Know
- Summary: Alphabet Stock Slips After Cybersecurity Incident: What to Know
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxOVTZTMWNSazA1dk9uYi1CSGMxMWdnakJteUFRek16cEY0NFp5WFZvaHJkZ3FlZnRoUk5GanZxRlV1Q3N6MkZzTFV6YlNsN1dhQ1lRS2J5UUZfX2w2VHFvaVVIRHd3VENyckRubFQwOGFYVWwwdW1PSUh3TE5pNWExMmZGNnpQYWl5VTFUd1NtTHlQNGhDaFVuUmp0RHFiY0ZkZTNFRnU5bDRCVUF4YTNHUGIxNXJKcm9SNVNaUXBNamQ?oc=5>

### Alphabet stock falls as Google reveals theft of code from two Gemini AI models
- Summary: Alphabet stock falls as Google reveals theft of code from two Gemini AI models
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOalJUZHVKNTRhTU8tTW1jcV9hYlQ5MzdrNnhjQzU2Z3lmRDkxNjI1Ny0tUlJ1NFVwMWttdXMxendLdm0xVXlzWGRJNUxmR0QxTFA3M3lBM25kNlpUWThnbXJ1cWZxR2d4NmM3XzV6ckpneHlmZWN1UTFSQkpzLU00MW5wT1NuUHJpVjZXVWJaS1JzeU9JQXBOZjZwbEhaOWtOY0FsYnU4QTFQZTlLZzYxdTN1MTc?oc=5>

## CATALYSTS

### Alphabet Stock Is Headed for a Losing Year. History Says What Happens to "Magnificent Seven" Stocks After One.
- Summary: Predicting Alphabet may lose in upcoming year based on past patterns.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZVhCa1AyRF9rYUJoRTUzTDdHWWxhWVROMjFZWWRMT1N0VDZuRndnZk9HOE8wOUdlMlFHbkZmZGxOcDBtVmgwdDZQeUNTRE5hbE8zcmtVWVZWWE5USHkxRlVZOGR4alNiTnNPTGRUTjlwM0dCejNMN3U2RWs3ZWtUUndSQXUweXRyLTBYZW9JOXlxZUJraF95emVFUmZCSEY4NThsLWp6cGptdV82d3NZR1ZfQ3BUcG1uRmVSejBISlNaMDhCMkpMdXZBaE4xRmRSWTlkTXRGNTJCOTFFc1B4SkYxbw?oc=5>

### Google Stock Is Back Near Its 2025 Bottom Valuation. Can It Rebound Again?
- Summary: Assessing Alphabet's valuation near 2025 low and potential rebound.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiakFVX3lxTE9Jdks5VTRTRVUxNzJvWFNYQWc3RklIdXBEbWVZS0EzRG96S0dVMmROR0VISWlHZjRGWTcyQ1hDYlRZT2dmXzBlQjZfQ1Bpa2R0TFF4Z2FUczRKOFE5czBZN0Rma2NOMmUtenc?oc=5>

### What's Going On With Alphabet Stock Monday?
- Summary: Questioning current Alphabet stock performance on a specific day.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPZzZYZ25RWVBqWXJlci1OeHVJczEzek91OHdhaHBvMkE3Q2h4Q0t1Y1hDeGFmT1p2RVhIRjA4OFhQcnRuaDN1ZldkLTFuNlNyZVBnSFVIV1JVYTJwTHhuWDU0WDlmc0M5QUtFbE1mcUdYWGQ0Y2FFcXBmcUtNRlBLdHUxTE5VMnpWVl95TDM1a0dnTUZXZlhpNGFOTnY?oc=5>

### Alphabet: My Top AI Hyperscaler Bet For 2027 (NASDAQ:GOOG)
- Summary: Personal investment thesis on Alphabet as AI leader for 2027.
- Date: 2026-12-28 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNQktlVmdRWmRhSUo5TVFDeWRMTGp4a2w4QmRGM0RvQzFSWEhzeEVuTm1UTTVEWmF6S3pYRGlFUDdqclVVclJ5YjB3YWlRajRDaWFuUmM1VE9ueEJxVzk2Y1IxOWd4T3RTVF95RkRha0h0OVA0UDJaUFJDNDRSRS1Qa2lzU3M2NHBORm9HUg?oc=5>

### Alphabet (GOOGL) Down 0.9% but Still Overvalued
- Summary: Alphabet's share price dropped 0.9%, yet remains overvalued according to analysts.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPSHJ3UWJkYXpSelhhR0tjUzRKR3lUUVl3U1Y3Q01MZF9aRldXYW5ablNXUWNhYVZCVVd3anFLQmlOOUJ1Ykd3a3I5ZUY3SFc5RDhYQW9VcXBadGszc25SLUlIZmNoM2lYUjhjRTlYdUx1a2xmYTI0VWJDMEx4d0VmYUU4azJSWHZIaGc?oc=5>

## RISKS

### GOOGL: SEC Form 8-K filed by Alphabet Inc.
- Summary: Alphabet filed a Form 8-K with the SEC, providing regulatory disclosure of recent corporate developments.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxPM01jYW1iemZiYy1vZy1NZ0dnVG5fMXVDMkdwQlBRM3Z3dDRjOTdTNVJMQzB3THc1Yy0zekVVVWsza2MxRF9JWjFWNklkeFd4bHZJNEc0VHZkMnRRUHlvMzVYTHZmZjA0Y1ZqNVpsUnBua050TndKejlhTUtFalJjeW1nTQ?oc=5>

### Alphabet Slips on Gemini Hack, Cyber Stocks Rally: Stock Market Today
- Summary: Alphabet's stock fell due to a Gemini hack, raising security concerns and affecting market sentiment.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQRHdwTC1QR0Q4ZVYza01wdGhOdjVxbDZCbGlNRXctZjNxbndFTWZCYjg1Z28teXZSUzBaV2NOWGItVVZqUER2QzEwV1otaXlNY3NWMUNNZ2JpWDZmT05NMEdRdHc0bzZVREgyME9SZk1CUFZHUXZWd1lvekVVOFhMZUF2SGNBR2RvUEZPR1QwanZ3RHNNME9hQnQzbzlUa1IxQkNfT29uVE9Gd2Z6bXIySkRNRQ?oc=5>

### Google Says Attacker Stole Code From Two Gemini AI Models In Christmas Cyberattack
- Summary: Security breach: attacker stole code from two Gemini AI models, raising concerns over data protection.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNSVhOcVVxSlBndTFCSjBCSE01bjNMTzJ4MDNMdDdxcUpRR0pxcFpiWl9KRGdlcDlzaDREYzNrZFJHaENLQTdIa2I5MlpMeE90RmN1NW1ZUms4U2dnVWV3WGdoT2N6OF90N3NGUS1JZDktdVJXUWNaVnI4RXR6WVhuU1BFaEZoMmIxbjFYMDgyQQ?oc=5>

### GOOGL Stock Alert: What to Know After a Hacker Stole Code from Gemini AI Models
- Summary: Another report of code theft from Gemini AI models, highlighting ongoing security threats.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPUy1INzlHUGNtcXZaMzRaZFgwQnZ5YThibnE5WXg1R0hJRnBySzBaZW1jZXQzb0JadndEWkk2UWFLS0VHWTR5dC1vX19iSmtCMnhaN1V0OUFVNTFOTzEyUEFEdTJEM3JtT0V2X2FhVndyU0JDYzlEakNXcWtwRGx2LUd4anFTcWVzSWdVZVAzWm1aQ0QzWFBMcQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **14.91** | **5.32** | **18.40** | **24.70** | **3,510,551,445,504.00 USD** | **-8.69** |
| META | 24.64 | 6.78 | 16.16 | 26.10 | 1,845,785,001,984.00 USD | 9.99 |
| MSFT | 24.10 | 7.29 | 17.01 | 18.80 | 3,429,713,575,936.00 USD | -4.40 |
| AMZN | 22.15 | 4.83 | 17.16 | 12.10 | 2,962,691,457,024.00 USD | 18.06 |

Peers fetched as_of: 2026-12-29; GOOGL reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): 127,577,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 26,468,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxOVTZTMWNSazA1dk9uYi1CSGMxMWdnakJteUFRek16cEY0NFp5WFZvaHJkZ3FlZnRoUk5GanZxRlV1Q3N6MkZzTFV6YlNsN1dhQ1lRS2J5UUZfX2w2VHFvaVVIRHd3VENyckRubFQwOGFYVWwwdW1PSUh3TE5pNWExMmZGNnpQYWl5VTFUd1NtTHlQNGhDaFVuUmp0RHFiY0ZkZTNFRnU5bDRCVUF4YTNHUGIxNXJKcm9SNVNaUXBNamQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOalJUZHVKNTRhTU8tTW1jcV9hYlQ5MzdrNnhjQzU2Z3lmRDkxNjI1Ny0tUlJ1NFVwMWttdXMxendLdm0xVXlzWGRJNUxmR0QxTFA3M3lBM25kNlpUWThnbXJ1cWZxR2d4NmM3XzV6ckpneHlmZWN1UTFSQkpzLU00MW5wT1NuUHJpVjZXVWJaS1JzeU9JQXBOZjZwbEhaOWtOY0FsYnU4QTFQZTlLZzYxdTN1MTc?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZVhCa1AyRF9rYUJoRTUzTDdHWWxhWVROMjFZWWRMT1N0VDZuRndnZk9HOE8wOUdlMlFHbkZmZGxOcDBtVmgwdDZQeUNTRE5hbE8zcmtVWVZWWE5USHkxRlVZOGR4alNiTnNPTGRUTjlwM0dCejNMN3U2RWs3ZWtUUndSQXUweXRyLTBYZW9JOXlxZUJraF95emVFUmZCSEY4NThsLWp6cGptdV82d3NZR1ZfQ3BUcG1uRmVSejBISlNaMDhCMkpMdXZBaE4xRmRSWTlkTXRGNTJCOTFFc1B4SkYxbw?oc=5
- https://news.google.com/rss/articles/CBMiakFVX3lxTE9Jdks5VTRTRVUxNzJvWFNYQWc3RklIdXBEbWVZS0EzRG96S0dVMmROR0VISWlHZjRGWTcyQ1hDYlRZT2dmXzBlQjZfQ1Bpa2R0TFF4Z2FUczRKOFE5czBZN0Rma2NOMmUtenc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPZzZYZ25RWVBqWXJlci1OeHVJczEzek91OHdhaHBvMkE3Q2h4Q0t1Y1hDeGFmT1p2RVhIRjA4OFhQcnRuaDN1ZldkLTFuNlNyZVBnSFVIV1JVYTJwTHhuWDU0WDlmc0M5QUtFbE1mcUdYWGQ0Y2FFcXBmcUtNRlBLdHUxTE5VMnpWVl95TDM1a0dnTUZXZlhpNGFOTnY?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNQktlVmdRWmRhSUo5TVFDeWRMTGp4a2w4QmRGM0RvQzFSWEhzeEVuTm1UTTVEWmF6S3pYRGlFUDdqclVVclJ5YjB3YWlRajRDaWFuUmM1VE9ueEJxVzk2Y1IxOWd4T3RTVF95RkRha0h0OVA0UDJaUFJDNDRSRS1Qa2lzU3M2NHBORm9HUg?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPSHJ3UWJkYXpSelhhR0tjUzRKR3lUUVl3U1Y3Q01MZF9aRldXYW5ablNXUWNhYVZCVVd3anFLQmlOOUJ1Ykd3a3I5ZUY3SFc5RDhYQW9VcXBadGszc25SLUlIZmNoM2lYUjhjRTlYdUx1a2xmYTI0VWJDMEx4d0VmYUU4azJSWHZIaGc?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPM01jYW1iemZiYy1vZy1NZ0dnVG5fMXVDMkdwQlBRM3Z3dDRjOTdTNVJMQzB3THc1Yy0zekVVVWsza2MxRF9JWjFWNklkeFd4bHZJNEc0VHZkMnRRUHlvMzVYTHZmZjA0Y1ZqNVpsUnBua050TndKejlhTUtFalJjeW1nTQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQRHdwTC1QR0Q4ZVYza01wdGhOdjVxbDZCbGlNRXctZjNxbndFTWZCYjg1Z28teXZSUzBaV2NOWGItVVZqUER2QzEwV1otaXlNY3NWMUNNZ2JpWDZmT05NMEdRdHc0bzZVREgyME9SZk1CUFZHUXZWd1lvekVVOFhMZUF2SGNBR2RvUEZPR1QwanZ3RHNNME9hQnQzbzlUa1IxQkNfT29uVE9Gd2Z6bXIySkRNRQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNSVhOcVVxSlBndTFCSjBCSE01bjNMTzJ4MDNMdDdxcUpRR0pxcFpiWl9KRGdlcDlzaDREYzNrZFJHaENLQTdIa2I5MlpMeE90RmN1NW1ZUms4U2dnVWV3WGdoT2N6OF90N3NGUS1JZDktdVJXUWNaVnI4RXR6WVhuU1BFaEZoMmIxbjFYMDgyQQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPUy1INzlHUGNtcXZaMzRaZFgwQnZ5YThibnE5WXg1R0hJRnBySzBaZW1jZXQzb0JadndEWkk2UWFLS0VHWTR5dC1vX19iSmtCMnhaN1V0OUFVNTFOTzEyUEFEdTJEM3JtT0V2X2FhVndyU0JDYzlEakNXcWtwRGx2LUd4anFTcWVzSWdVZVAzWm1aQ0QzWFBMcQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
