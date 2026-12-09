# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:52:28.592507+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 9 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 36.0%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 129.8600 |
| Return 1D (%) | -0.7718 |
| Return 1W (%) | -16.9799 |
| Return 1M (%) | -30.3110 |
| Return YTD (%) | -30.0955 |
| Return 1Y (%) | -29.7376 |
| Annualized volatility (%) | 53.1883 |
| Beta vs SPY | 2.4673 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.4142 |
| Downside deviation (rf=0, %) | 33.5184 |
| Sortino (rf=0) | -0.6572 |
| Historical VaR 95% (1D, %) | 4.3893 |
| Historical ES 95% (1D, %) | 6.3693 |
| Correlation vs SPY | 0.7017 |
| Tracking error vs SPY (%) | 43.9181 |
| P/E (trailing) | 14.05 |
| P/B | 11.74 |
| EV/EBITDA | 12.62 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 7.82 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 3.16 |
| MA50 | 190.5655 |
| Close vs MA50 (%) | -31.8554 |
| MA200 | 200.6207 |
| Close vs MA200 (%) | -35.2709 |
| RSI (14, Wilder) | 31.5208 |
| MACD (12,26) | -14.7197 |
| MACD signal (9) | -14.5859 |
| MACD histogram | -0.1338 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 129.8600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7718 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -16.9799 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -30.3110 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -30.0955 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -29.7376 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 53.1883 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.5184 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.6572 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3893 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3693 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7017 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.9181 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4673 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.4142 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 7.8204 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.1649 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.0541 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 31.5208 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1338 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -31.8554 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -35.2709 -> Clearly below the moving-average trend level.

## TAILWINDS

### 1 Metric That Makes Nvidia a Screaming Buy for 2027
- Summary: Highlights a key metric positioning Nvidia as a strong long‑term buy.
- Date: 2026-12-08 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPS2J0UjNPM0J5eXd1NFEwOXgzTUUxcnQ2NnVRY05yS3VQMmI5S1JWeU5Ic3VTaXRSTm1nUWpPdk5UVDRpVERRWndPblktX1BDS3dxMFZDZ09PbldwN0d5eUJ1cnBkSHJXTDhZYTFxcXl4amxNTWp4dHdmZjJsVkkwMEQxdmx0blRCVjQ1TTEtZTI3TzlYLWlpZnJn?oc=5>

## HEADWINDS

### Nvidia shares fall amid delayed SEC filing (NVDA:NASDAQ)
- Summary: Nvidia shares fall amid delayed SEC filing (NVDA:NASDAQ)
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNSm9UOEg0TmMxbEtVbUJxS0FDdjdJTFpZNERsTU9yZU1VcUN4NExCX21OWjRvQlhqTnpqOXhVMlUxTllWLWJqVVVjZXN1Vkw0UW5kTDh0N0RlaEdRdEVLNUE4Q3NKcHU0MUhKRkRIMlFZdVRGbGpjbEh0NU9zMURJN013dlp6OTg?oc=5>

### Nvidia Wavers As CEO Huang Heads For 'Classified' Testimony. Is Nvidia Stock A Buy Now?
- Summary: CEO's upcoming classified testimony raises regulatory uncertainty for Nvidia.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOQVJKaHI2LThONVM2NnRhQ2xNclg5aWhNYXBFdTBhZEJoY1NkbkxlODhCaC1RUmVxR0RldzczSG84ZE5lZExMNHdROEVnR3pmOTJ5bHZRaXVvOFRhTk9EcGozQnA0VGY5YjV2SDZpUDN5TFRQNFZwTFVEbTJ2RXVoX193bnFZaGNO?oc=5>

### China Chip-Smuggling Indictments Weigh On Nvidia Stock
- Summary: Indictments over chip smuggling implicate Nvidia, adding legal risk.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxPelV2V1kycTBZRFpHMEJlczhvMTVhZEd3d0hURzJHYUlMRmRTbHRkaVVTQnh6LWtJTEtTVDJpWnA3WEd5VFlDZXN1WDZibDMwZWFxeDJxOWFpVUNmTTRqanpPeVdQTURDN2JRX1VhS2xxcUdicG1JWFE5WmpvQW1fUlN6dlpzeU9r?oc=5>

### NVDA Stock Alert: How to Play NVDA as U.S. Authorities Subpoena Nvidia
- Summary: Subpoena by U.S. authorities introduces potential legal complications for Nvidia.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPVHg0LUdlLWFyVVgyOGRsNnZ3UncyUFlOdFU1Rnh1dGphMnljRFJpTElPYmZHTThKZERtNzNVWlJGVmVNdlpiaFl3djcwNkNRT09TbjM0VzFBNWtYMllka1FuYlUzR1pTNU03TWlOaVRkcklDQVZzT2xlcHljUmMtWW9BY2ZKcTYzZEtXYU51T25WRHBtT3VacUhCRl9fY19qb1VBdHFLOTg4eHRwYTk1VER3?oc=5>

### Nvidia stock posts 5th day of losses as Trump defends company, chip sector rebound fades
- Summary: Nvidia shares fall for fifth consecutive day amid weak sector rebound.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNZW1BZWFpbjl3SXFSMU9LcDRRbU5GbUdtc1I4X2MxZU5XNlBuZ25vOE1PUFJ6b0tZQW0tX2RNaGpONW9TLUh1bFQxV3JmX2JXaGQ1NWlHd2N6QzdoR0x2c1JxOTlpSGpyWEstbzY5M05GdXp3UzB1TG9wUU5UX2w1OFpuUkFkTDhJWWZ6NVR6dTgxbHJJQTQxelFiVUZqZU1MVlRWOTgydGZkWlRHOG1wTTBsaVQ5a0JyY0hJbzFQY19NaERaWFlwaWYycjJVLUFObktJbmcyRFlXaXJkUFFGMw?oc=5>

### Nvidia Stock Has Lost About 45% Since Its October Record. Here's Why I'm Staying on the Sidelines.
- Summary: Shares down 45% from October peak, indicating prolonged weakness.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPVDJBUG9IR1BGRm5rY2JlZFpXM3FBTk9zbVdaZmRGZUZidTdlWU1mVVo0ZS11eG00UzBldzl3aTF2WFgzVUJFSXFaTWVEQmJMQVJBTlFwLXFXZ0IxN0pWVkx1NWZybE5nLVRMY054MVQ0aDFyUmRrZ1hMMFFxZXZJZU5WWEc1Z0pZT2dhUUpieVlCcW5FX1MyR0pLXzJXNElkQ2RkTXZ0ejhwVGdiS281c0Zn?oc=5>

## CATALYSTS

### Nvidia stock warning: Citi cuts price target 20% on governance worries and AI chip curbs
- Summary: Nvidia stock warning: Citi cuts price target 20% on governance worries and AI chip curbs
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWE93X2lYeFhOVWdKWnFuRzJLOG9nUUVqLUU4TUhQUWoxNnJXOFNKdDlHZmZzMERtaTNocjBuclZISElJaTVWREZMZ2VxM3BfcnFmT2FHbjNCTk93Q3IwZWx5NWZyQ3l0TjhQSmwwN0NMa25tR3luck4zZm9sOHh2T0Qxa1UyNmUySUdDcEVVQS1zV3hBc0ktSGVQSkVJSm43MkxzMHd2RVhnaHc5LWUzTm0yYmtNNWhGN1d1Y2RlYWlaNjJhTE9mdXJIc3A3U1lDSlpCRWNpWFYtNlpPTzFhRXVNTm0?oc=5>

### Nvidia directors mull further delay in filing earnings report, Semafor says
- Summary: Nvidia directors mull further delay in filing earnings report, Semafor says
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPSnROTkEtVk1WMjQtRTZqQ2tWcDhrbmlBbHlBaVppd3hCWEx1dzVxZnN2R1BWMGlYXzAwODdQSzF0dXh4NnZTSTRjZ1FicktOUTJzLU9faUdwb0V6WFl2a3dUbWJtS1c5N3B0eWkxZU1mS2J2MkZ6a0xYWXU0akN3X05OWDBHS19CWVM4UWswcEdRUHJXQzFaUmNPNGhZZE5ITnJoR1VjZDFCX05aMmFET252VzZXNDVkUk5LeFdDc2h1UQ?oc=5>

### Nvidia’s Stock Is Under the Microscope. Here’s a Close Look at What Its Moves Mean to Your Money
- Summary: Analytical piece on NVDA stock movements and investor implications.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxPTnlPRkRETGdRWG5Dc2ZwMzFkTDJQUE82U0JjZFROejM4RXlOSmlCbUxTSEx4NThWMnVwQWlMVUJhQnRBdjFzeGZnZWd1cFU4VXZ4bWUtUXRYWlhhNkFNTnJYN1BMLW1SbFhnb2VLbkp4M2IxQ2RSTnpWMndyS1RQSDRfSWhiZVlScjBOWmk5cHZFZ28wRzlYdnpJTnB0eU9IZU5uY19lVFJRLWlJZTFLajFFTkhtNV8tSWtxRTBNaHd4enVWYTVWRjVPMC1wTDJ1SGhacQ?oc=5>

### Nvidia Stock (NVDA) Dives over 7% Despite Praise from Goldman Sachs
- Summary: Shares fell 7% after Goldman Sachs praise, indicating market volatility.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNRkZRV2FucjBQRFc0RUpCbVRoOVFKaUltMF9RUGNEc0NtSk9ucERmQzNSLTVDYWItaGo1QWxfOFJlVnJ4R3NCXzkzVThDd0dWdi1kaWlvdkVaNmVnMmVjXzd6YTV5SVVER3k4YmpRNmpEQi1uSnEtS19Fdnh6YzI1bGJ2cThEZGY2bjlnWDhXNkRqbjhVTXY0eQ?oc=5>

### A 65-Year-Old Who Bought 1,000 NVIDIA Shares at $47 Just Watched It Sink 8% in What Dan Ives Calls a ‘Category Five Storm.’ Here’s What’s Left of His $92,000 Gain
- Summary: Shares fell 8%, reducing a $92,000 gain for a 65‑year‑old investor.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQX2g2b2ZUaWM4SVpKaHhPOVVoSXZZQlRNNWtoN3RHWWJ4R1BLdjZ3c0lRZmZVVzlsekFRSm4wdWh3WTNCSWhYaHhTQi1Bc2RQejNRRHFJdzJWZ3Ffc1hUQURkOW5NYkwyTmo1Z09GdnZMTFJfVEdTTUM3Y09WeFhfY2hsdEZSWkhDUC1IcQ?oc=5>

## RISKS

### A Delayed 10-Q Filing Is Pushing NVDA Stock to a Death Cross on the Chart. How to Play Nvidia Here
- Summary: The 10‑Q delay pushes NVDA into a death cross, signaling possible downside pressure.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxPVkJTdzFzWnFhSTdzRHZLOTlrN1ZqM25OZGJPem9BeFdMeG9jbmdPUlNwb2l0dklSQ1F3RFVmTFVCSUJlQ3c2MXRkN3doOEItdGZURHBQS1RteWZXdXp6NG1uQ2lIcVNLTTdjMklTd3F1dFo1RzBkRllQZ1BsR2xOSHAzYnc1S3F5OU52TzctcUZyUzJPdDFyS2swU0RRd21GanBWeVdRV0d4VUR1TUlGRThTYWhtZ2RoYzZxM0UyOFFiSWZqcDZQMzkyZ2duM0JfaGV6a0hRNFo?oc=5>

### Nvidia Just Missed Its 10-Q Deadline. Here's What I'm Doing With the Stock
- Summary: NVDA failed to file its 10‑Q on time, potentially delaying earnings disclosure and affecting investor confidence.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOS09wa2c3Qkp4eFFpREFNV3ZWX2tvMXQ4aXdnMjVVZDc4Y01VWXRkUXVxVW5IT3g2RlFBcS1XQ2tLZmZodVV1d2pOTmpUVHZ4cUQ3TUZaQlFkaXpFNzd5NU9MSU1EeWlDSVpNTkhPdUJlNElvUzV0R1FYMlF5bVl2UWE3bEM0cmdQSWRrZDNVTnV0bFJoMFZWVEpWalEyTFZsa0FMdVBxanpqbE12eF96bTYzbzFXdGM?oc=5>

### Nvidia (NVDA) CEO Testimony And Delayed SEC Filings Put Governance In Focus
- Summary: CEO testimony and delayed filings raise governance concerns.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPSHVTMlNVaWNGdUhtNXAwYUo5TUIzampjYU5kMWlrZUo3X25KMTB0Yk5zTEZSOFgxWDJieFdMSG5LdWE2eDBlUUhSODVUUUwtN0dFZlVLQ1ppRkFscml4U3Q5QTAycDhtX2dKRWZhQ0tLUzZEc1R4djdUYnFSLXRuSG1xZ3I1Wm1zOHozRF95Y3FtMjZTcGtmMUtCaE5MS00?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **14.05** | **11.74** | **12.62** | **103.20** | **3,135,729,303,552.00 USD** | **-29.74** |
| AMD | 89.52 | 10.05 | 61.08 | 44.70 | 693,406,269,440.00 USD | 89.48 |
| AVGO | 39.60 | 14.94 | 29.18 | 85.50 | 1,489,563,549,696.00 USD | -21.63 |
| INTC | N/A | 2.56 | 16.04 | 20.90 | 294,185,238,528.00 USD | 37.34 |

Peers fetched as_of: 2026-12-08; NVDA reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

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
- Filing date: 2026-08-26
- Revenue (latest available single quarter): 96,221,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 59,688,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxPS2J0UjNPM0J5eXd1NFEwOXgzTUUxcnQ2NnVRY05yS3VQMmI5S1JWeU5Ic3VTaXRSTm1nUWpPdk5UVDRpVERRWndPblktX1BDS3dxMFZDZ09PbldwN0d5eUJ1cnBkSHJXTDhZYTFxcXl4amxNTWp4dHdmZjJsVkkwMEQxdmx0blRCVjQ1TTEtZTI3TzlYLWlpZnJn?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNSm9UOEg0TmMxbEtVbUJxS0FDdjdJTFpZNERsTU9yZU1VcUN4NExCX21OWjRvQlhqTnpqOXhVMlUxTllWLWJqVVVjZXN1Vkw0UW5kTDh0N0RlaEdRdEVLNUE4Q3NKcHU0MUhKRkRIMlFZdVRGbGpjbEh0NU9zMURJN013dlp6OTg?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOQVJKaHI2LThONVM2NnRhQ2xNclg5aWhNYXBFdTBhZEJoY1NkbkxlODhCaC1RUmVxR0RldzczSG84ZE5lZExMNHdROEVnR3pmOTJ5bHZRaXVvOFRhTk9EcGozQnA0VGY5YjV2SDZpUDN5TFRQNFZwTFVEbTJ2RXVoX193bnFZaGNO?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxPelV2V1kycTBZRFpHMEJlczhvMTVhZEd3d0hURzJHYUlMRmRTbHRkaVVTQnh6LWtJTEtTVDJpWnA3WEd5VFlDZXN1WDZibDMwZWFxeDJxOWFpVUNmTTRqanpPeVdQTURDN2JRX1VhS2xxcUdicG1JWFE5WmpvQW1fUlN6dlpzeU9r?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPVHg0LUdlLWFyVVgyOGRsNnZ3UncyUFlOdFU1Rnh1dGphMnljRFJpTElPYmZHTThKZERtNzNVWlJGVmVNdlpiaFl3djcwNkNRT09TbjM0VzFBNWtYMllka1FuYlUzR1pTNU03TWlOaVRkcklDQVZzT2xlcHljUmMtWW9BY2ZKcTYzZEtXYU51T25WRHBtT3VacUhCRl9fY19qb1VBdHFLOTg4eHRwYTk1VER3?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNZW1BZWFpbjl3SXFSMU9LcDRRbU5GbUdtc1I4X2MxZU5XNlBuZ25vOE1PUFJ6b0tZQW0tX2RNaGpONW9TLUh1bFQxV3JmX2JXaGQ1NWlHd2N6QzdoR0x2c1JxOTlpSGpyWEstbzY5M05GdXp3UzB1TG9wUU5UX2w1OFpuUkFkTDhJWWZ6NVR6dTgxbHJJQTQxelFiVUZqZU1MVlRWOTgydGZkWlRHOG1wTTBsaVQ5a0JyY0hJbzFQY19NaERaWFlwaWYycjJVLUFObktJbmcyRFlXaXJkUFFGMw?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPVDJBUG9IR1BGRm5rY2JlZFpXM3FBTk9zbVdaZmRGZUZidTdlWU1mVVo0ZS11eG00UzBldzl3aTF2WFgzVUJFSXFaTWVEQmJMQVJBTlFwLXFXZ0IxN0pWVkx1NWZybE5nLVRMY054MVQ0aDFyUmRrZ1hMMFFxZXZJZU5WWEc1Z0pZT2dhUUpieVlCcW5FX1MyR0pLXzJXNElkQ2RkTXZ0ejhwVGdiS281c0Zn?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWE93X2lYeFhOVWdKWnFuRzJLOG9nUUVqLUU4TUhQUWoxNnJXOFNKdDlHZmZzMERtaTNocjBuclZISElJaTVWREZMZ2VxM3BfcnFmT2FHbjNCTk93Q3IwZWx5NWZyQ3l0TjhQSmwwN0NMa25tR3luck4zZm9sOHh2T0Qxa1UyNmUySUdDcEVVQS1zV3hBc0ktSGVQSkVJSm43MkxzMHd2RVhnaHc5LWUzTm0yYmtNNWhGN1d1Y2RlYWlaNjJhTE9mdXJIc3A3U1lDSlpCRWNpWFYtNlpPTzFhRXVNTm0?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPSnROTkEtVk1WMjQtRTZqQ2tWcDhrbmlBbHlBaVppd3hCWEx1dzVxZnN2R1BWMGlYXzAwODdQSzF0dXh4NnZTSTRjZ1FicktOUTJzLU9faUdwb0V6WFl2a3dUbWJtS1c5N3B0eWkxZU1mS2J2MkZ6a0xYWXU0akN3X05OWDBHS19CWVM4UWswcEdRUHJXQzFaUmNPNGhZZE5ITnJoR1VjZDFCX05aMmFET252VzZXNDVkUk5LeFdDc2h1UQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxPTnlPRkRETGdRWG5Dc2ZwMzFkTDJQUE82U0JjZFROejM4RXlOSmlCbUxTSEx4NThWMnVwQWlMVUJhQnRBdjFzeGZnZWd1cFU4VXZ4bWUtUXRYWlhhNkFNTnJYN1BMLW1SbFhnb2VLbkp4M2IxQ2RSTnpWMndyS1RQSDRfSWhiZVlScjBOWmk5cHZFZ28wRzlYdnpJTnB0eU9IZU5uY19lVFJRLWlJZTFLajFFTkhtNV8tSWtxRTBNaHd4enVWYTVWRjVPMC1wTDJ1SGhacQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNRkZRV2FucjBQRFc0RUpCbVRoOVFKaUltMF9RUGNEc0NtSk9ucERmQzNSLTVDYWItaGo1QWxfOFJlVnJ4R3NCXzkzVThDd0dWdi1kaWlvdkVaNmVnMmVjXzd6YTV5SVVER3k4YmpRNmpEQi1uSnEtS19Fdnh6YzI1bGJ2cThEZGY2bjlnWDhXNkRqbjhVTXY0eQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQX2g2b2ZUaWM4SVpKaHhPOVVoSXZZQlRNNWtoN3RHWWJ4R1BLdjZ3c0lRZmZVVzlsekFRSm4wdWh3WTNCSWhYaHhTQi1Bc2RQejNRRHFJdzJWZ3Ffc1hUQURkOW5NYkwyTmo1Z09GdnZMTFJfVEdTTUM3Y09WeFhfY2hsdEZSWkhDUC1IcQ?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxPVkJTdzFzWnFhSTdzRHZLOTlrN1ZqM25OZGJPem9BeFdMeG9jbmdPUlNwb2l0dklSQ1F3RFVmTFVCSUJlQ3c2MXRkN3doOEItdGZURHBQS1RteWZXdXp6NG1uQ2lIcVNLTTdjMklTd3F1dFo1RzBkRllQZ1BsR2xOSHAzYnc1S3F5OU52TzctcUZyUzJPdDFyS2swU0RRd21GanBWeVdRV0d4VUR1TUlGRThTYWhtZ2RoYzZxM0UyOFFiSWZqcDZQMzkyZ2duM0JfaGV6a0hRNFo?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOS09wa2c3Qkp4eFFpREFNV3ZWX2tvMXQ4aXdnMjVVZDc4Y01VWXRkUXVxVW5IT3g2RlFBcS1XQ2tLZmZodVV1d2pOTmpUVHZ4cUQ3TUZaQlFkaXpFNzd5NU9MSU1EeWlDSVpNTkhPdUJlNElvUzV0R1FYMlF5bVl2UWE3bEM0cmdQSWRrZDNVTnV0bFJoMFZWVEpWalEyTFZsa0FMdVBxanpqbE12eF96bTYzbzFXdGM?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPSHVTMlNVaWNGdUhtNXAwYUo5TUIzampjYU5kMWlrZUo3X25KMTB0Yk5zTEZSOFgxWDJieFdMSG5LdWE2eDBlUUhSODVUUUwtN0dFZlVLQ1ppRkFscml4U3Q5QTAycDhtX2dKRWZhQ0tLUzZEc1R4djdUYnFSLXRuSG1xZ3I1Wm1zOHozRF95Y3FtMjZTcGtmMUtCaE5MS00?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
