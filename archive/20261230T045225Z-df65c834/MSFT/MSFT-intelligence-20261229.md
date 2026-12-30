# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:12:32.278803+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 16 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 461.8400 |
| Return 1D (%) | -0.4076 |
| Return 1W (%) | 0.6385 |
| Return 1M (%) | -6.2920 |
| Return YTD (%) | -3.7120 |
| Return 1Y (%) | -4.4000 |
| Annualized volatility (%) | 35.2639 |
| Beta vs SPY | 0.9762 |
| Max drawdown (%) | -27.2993 |
| Sharpe (rf=0) | 0.0450 |
| Downside deviation (rf=0, %) | 22.8483 |
| Sortino (rf=0) | 0.0694 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4389 |
| Tracking error vs SPY (%) | 31.6886 |
| P/E (trailing) | 24.10 |
| P/B | 7.29 |
| EV/EBITDA | 17.01 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.06 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 492.3290 |
| Close vs MA50 (%) | -6.1928 |
| MA200 | 449.7403 |
| Close vs MA200 (%) | 2.6904 |
| RSI (14, Wilder) | 47.5550 |
| MACD (12,26) | -8.6124 |
| MACD signal (9) | -13.3946 |
| MACD histogram | 4.7822 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 461.8400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4076 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6385 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.2920 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.7120 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.4000 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.2639 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8483 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0694 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4389 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6886 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9762 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.2993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0450 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.0624 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0873 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.1044 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.5550 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.7822 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.1928 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.6904 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock Climbs 9.0% On A 6-Day Winning Streak
- Summary: Microsoft Stock Climbs 9.0% On A 6-Day Winning Streak
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQWl9WNlJEaXBsZTMwdjBvWUttRmlrSmV3TmZzWGtQa3ZGMHBBXzBqaWhuUzJqNm5rMHBqWGFTRC1nbzBrZ3MzaW1RWmJSNTBzelI4M1JHa0lVNUdKbXh2azl6VEhkRnhrQnl3MEZ2elBndTNnZzd6ZnAzYjA5SW9uQ2ZXZTRhYW9tU3Bjak53YzZmZ01oVjFsaWdpRHc0bUdxZGFsYlNER2NWTVlQcVVKLTV3Zw?oc=5>

### Why Is Microsoft Stock Up? MSFT Rises 1.4% as Tech Climbs (Dec 24)
- Summary: Microsoft shares rise 1.4% as broader tech sector gains, indicating positive market sentiment.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOZGhjS3lnWl9vUDlyZm1TZEZPdFdtME1jWmkzLUItelBqeXpSaURDUXpSbTVVdm1ES2N4ZkhjMGxzT0xRelBiU2hpY201a2xHZXdxRjFkc2pGaWV0S3Y0MldRUUx3V1FsWHRYNlN0Nm80eVZ4Tk40TEcyS2JOdU8tU1ZrbkM?oc=5>

### Why Microsoft (MSFT) Outpaced the Stock Market Today
- Summary: Microsoft's stock outperformed the broader market, indicating strong investor confidence and positive market sentiment.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5>

### Better-Than-Expected Earnings Reaffirm Growth Prospects in Microsoft Corp. (MSFT)
- Summary: Microsoft reported better-than-expected earnings, reinforcing growth outlook.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5>

## HEADWINDS

### Microsoft Defender Falters on iPhones, Microsoft Stock (NASDAQ:MSFT) Slips
- Summary: Microsoft Defender Falters on iPhones, Microsoft Stock (NASDAQ:MSFT) Slips
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOLWhLTVo1YTBqMl9vZzBsNFgycUhFQ1BvVnZEZDM1dnV5Slo0SF9QLTNIRkNRdVJIMzdGX0tMX3VnZlVHX2NvYmZEZVNOX1ZIdG5aYzU0RHNrVl9rVlFHU2E2dlp1dHE3M1ZuRTZPMTNidHhza2syMml0M3o0WlJZc2xWVEpXbFdFOG8yRTYtS1N1QjNKcEpHdkNhTW5JN3l4bHc?oc=5>

### Microsoft Stock Slips to $463 as AI Spending Worries Linger: Why Wall Street Still Loves MSFT for 2027
- Summary: Microsoft Stock Slips to $463 as AI Spending Worries Linger: Why Wall Street Still Loves MSFT for 2027
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxPeGZmSV9RYmx3aGxGM1BkRTdkS1dOLS1VOGgzbmxDSmF5dTVpVExUVkRRTDUxY3NGU3FhVVRJVGwzLVFGdk12TTdfMWUwU253Qkw4TVd5M2gtRTBEM01OUEZfYTNDM2NxdDczanVBaG5JN2hIY3Vub3NnbC1qcE0yUjRR?oc=5>

### Microsoft Stock Dips Amid SpaceX Spending Forecast: What's Going On? - Microsoft (NASDAQ:MSFT)
- Summary: Microsoft shares dip following SpaceX's spending forecast, suggesting market concerns over related costs.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQdDF2Rk81dFc2TGdlTS1CQmJ5Yk1fb1I4YUlyVkpTVlNpZmstQV9TSG90YWlVeHNpeTg4MXdTZUhmTE1Oa0dDd3ByczRnVC12MkY5aVdjbHVSNmRCUDBHWVI1ODlPakRUNHRjZkhpQTNDN0dXR21iWXB2ejJDdFZwRlNFaERtQjlNNkJLX19FT3RQcVYxd0JtVFFmdlhESHBsTUd0STV4NkFXMUZ0QlZLSWxsQ3FROF9WRHBnYkMtRUNHTjZO?oc=5>

### Nadella Publicly Doubts Basic AI Premise, Microsoft Stock (NASDAQ:MSFT) Slips
- Summary: CEO Nadella's skepticism about AI fundamentals leads to a stock decline, signaling potential strategic uncertainty.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPamlscmFsRVVmREwzaFNzc3ZDcWNURHc4cTVtUXpIN18zbzNiTHdNQkJTaFM4TTZtRUQ5QlZFbER4b0NSUy1sVy1Cc1JlZTV0Q1lweFc0MG13d0otOXlqWW5KN3JLUEMxOC10Nko0QTVPcHl5OHhsUlMxcDNWTU84VHhFVkFMVC1QNEZUd0hXNVgwQzFqYV9iZndCUFBPdzhoZGdOTmpn?oc=5>

## CATALYSTS

### 7 Green Days In A Row: Microsoft Stock Is Up 11%
- Summary: Microsoft stock rose 11% over seven days, indicating strong short‑term momentum.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5>

### Microsoft's Nadella calls for multinational cooperation on AI risks
- Summary: CEO urges global AI risk collaboration, signaling regulatory engagement.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOczFVaVZUSE9hQUR5ekNLcFREbW9QQ285MWgwVUNyb0hRYWNZQ0d6bkRTRUE3LV9qSHdINEZ2T0xRUVg3T3hpQmNtNktRUnRaV1ZCRVA1M0gxM0tCVFc4ckVnYl8wcDN6X09fY2ozUFJqR2FZOWtUTXNnQ01wX0xCYWRKM3BwMkJ1MHRoX0xhRFVDVk1tUkdFbF9WNmhRQkE?oc=5>

### Microsoft (MSFT) Stock May Be 39% Discounted Following Quantum Safe Security Push
- Summary: Stock may be 39% discounted after quantum safe security push.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5>

### Microsoft Fell By 10% In 3 Months: Wells Fargo Expects 60% Growth From Here
- Summary: Microsoft’s share price dropped 10% over three months, while Wells Fargo forecasts 60% growth ahead.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7gFBVV95cUxOeVhFUG5mWWI0VzNCRmtCeFpqenhWSEk2M1FfOFp5aHhocXVza2pXdUpZSGxtNXNBN0xDVmpsTGoxd1gybkxOOHlNdVJUWnh3bDcwMGh6M3RacWtOZ1V1MW1UekFWUGpDbnJQVlpQUlhvMmFVVG56OVN0azBEdHhWY09Hbktyb1N0U3JuX1NaUVQyZ3lMMDJqek1DeF9nTDcxOW9oY25BTVh5eHk2WmJMbmRDXy1sRm9CbHAydXg1WnVzZXpJQTBzV09uVGJvTmJVWkUyaGUwWFZHRllNd1NNY29udURnVmhsM25qa2ln?oc=5>

### Microsoft Stock: Azure's Lead Over Google Cloud Shrinks to $2.5 Billion
- Summary: Azure’s advantage over Google Cloud narrowed to $2.5B, indicating competitive pressure.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxNZlVpNGp1UG5tMlhFbjEtWVVoNjhtc3VoMmV0czNKVWNscG1ScEw2ZUp0dGlrUS1CckpQOVE4RHZwN1RhV3dJaGNuSXkxVDV4Z3BPYTFMV2V1SlRveHFvZlpJQUZoSDRvbS1wemtXODc0bWVtZXZtazkxcDBzdnVfT1RsSWFrRWxBZldIMlJ4XzRIWFBuX0cyRHlnZHpZRUNCeXRGQjB1b0Jwc2NsaHZSR0VoWUtTbThQNFJIaFRiekFhQUFhVkdPZw?oc=5>

### Will Dividends and Buybacks Keep Microsoft Stock Appealing Amid Capex?
- Summary: Questioning if dividends and buybacks will sustain appeal amid capital expenditures.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOV2NxRUh1ckJmUW1HWHJ6U1E1TnVOM0thaXRUYXRhQm1SM2Z4YUdqbFFJNDVDZ21lRWtBYVJXMVl0TVhKWFVHQlZ0RUhXdHFkM0twTWdlbkRROTdoZWRxYTY3QWIxMHI4ZmZFZ2xPaE1DdGszRjZRNTVPcldIcGYzWlhFVTU4amM0QjQ1X0Vpd2FtZnYxVXgycmNWd2lxTE51ZC1YYVgzTTQwZkhoS1NXaWNST0RFY0dqVVBpS05zdTlnNkZJczZYVGZLcUtnZk9jSE5tSlNGdXlhRzM0X3RTSTFxcjE1eGI0RHc3RA?oc=5>

### Microsoft (MSFT) Down 0.6%: GF Value $615.94 vs $463.73
- Summary: Microsoft shares fell 0.6%, with GF value at $615.94 versus $463.73.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOSktUcXJuX0NBOXBVUFFvS0FIRTJOQlU3SG4yUW1SalR4czBJeTkzRlBwS21BZ2w4T2p6YnMtVWJ2b2l0WW9Wdm5uNE1xblpBTlFidkswM1pQbkZ0SVFmRUNuSWtZSHFmM1R0QzRQWUpNSHA3TmhJNjNMOFBRTzJqblhIdTNZZ25NWXRlTnFn?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.10** | **7.29** | **17.01** | **18.80** | **3,429,713,575,936.00 USD** | **-4.40** |
| ORCL | 19.67 | 4.74 | 13.12 | 37.60 | 361,852,665,856.00 USD | -40.22 |
| GOOGL | 14.91 | 5.32 | 18.40 | 24.70 | 3,510,551,445,504.00 USD | -8.69 |
| AMZN | 22.15 | 4.83 | 17.16 | 12.10 | 2,962,691,457,024.00 USD | 18.06 |

Peers fetched as_of: 2026-12-29; MSFT reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxQWl9WNlJEaXBsZTMwdjBvWUttRmlrSmV3TmZzWGtQa3ZGMHBBXzBqaWhuUzJqNm5rMHBqWGFTRC1nbzBrZ3MzaW1RWmJSNTBzelI4M1JHa0lVNUdKbXh2azl6VEhkRnhrQnl3MEZ2elBndTNnZzd6ZnAzYjA5SW9uQ2ZXZTRhYW9tU3Bjak53YzZmZ01oVjFsaWdpRHc0bUdxZGFsYlNER2NWTVlQcVVKLTV3Zw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOZGhjS3lnWl9vUDlyZm1TZEZPdFdtME1jWmkzLUItelBqeXpSaURDUXpSbTVVdm1ES2N4ZkhjMGxzT0xRelBiU2hpY201a2xHZXdxRjFkc2pGaWV0S3Y0MldRUUx3V1FsWHRYNlN0Nm80eVZ4Tk40TEcyS2JOdU8tU1ZrbkM?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOLWhLTVo1YTBqMl9vZzBsNFgycUhFQ1BvVnZEZDM1dnV5Slo0SF9QLTNIRkNRdVJIMzdGX0tMX3VnZlVHX2NvYmZEZVNOX1ZIdG5aYzU0RHNrVl9rVlFHU2E2dlp1dHE3M1ZuRTZPMTNidHhza2syMml0M3o0WlJZc2xWVEpXbFdFOG8yRTYtS1N1QjNKcEpHdkNhTW5JN3l4bHc?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxPeGZmSV9RYmx3aGxGM1BkRTdkS1dOLS1VOGgzbmxDSmF5dTVpVExUVkRRTDUxY3NGU3FhVVRJVGwzLVFGdk12TTdfMWUwU253Qkw4TVd5M2gtRTBEM01OUEZfYTNDM2NxdDczanVBaG5JN2hIY3Vub3NnbC1qcE0yUjRR?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQdDF2Rk81dFc2TGdlTS1CQmJ5Yk1fb1I4YUlyVkpTVlNpZmstQV9TSG90YWlVeHNpeTg4MXdTZUhmTE1Oa0dDd3ByczRnVC12MkY5aVdjbHVSNmRCUDBHWVI1ODlPakRUNHRjZkhpQTNDN0dXR21iWXB2ejJDdFZwRlNFaERtQjlNNkJLX19FT3RQcVYxd0JtVFFmdlhESHBsTUd0STV4NkFXMUZ0QlZLSWxsQ3FROF9WRHBnYkMtRUNHTjZO?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPamlscmFsRVVmREwzaFNzc3ZDcWNURHc4cTVtUXpIN18zbzNiTHdNQkJTaFM4TTZtRUQ5QlZFbER4b0NSUy1sVy1Cc1JlZTV0Q1lweFc0MG13d0otOXlqWW5KN3JLUEMxOC10Nko0QTVPcHl5OHhsUlMxcDNWTU84VHhFVkFMVC1QNEZUd0hXNVgwQzFqYV9iZndCUFBPdzhoZGdOTmpn?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOczFVaVZUSE9hQUR5ekNLcFREbW9QQ285MWgwVUNyb0hRYWNZQ0d6bkRTRUE3LV9qSHdINEZ2T0xRUVg3T3hpQmNtNktRUnRaV1ZCRVA1M0gxM0tCVFc4ckVnYl8wcDN6X09fY2ozUFJqR2FZOWtUTXNnQ01wX0xCYWRKM3BwMkJ1MHRoX0xhRFVDVk1tUkdFbF9WNmhRQkE?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5
- https://news.google.com/rss/articles/CBMi7gFBVV95cUxOeVhFUG5mWWI0VzNCRmtCeFpqenhWSEk2M1FfOFp5aHhocXVza2pXdUpZSGxtNXNBN0xDVmpsTGoxd1gybkxOOHlNdVJUWnh3bDcwMGh6M3RacWtOZ1V1MW1UekFWUGpDbnJQVlpQUlhvMmFVVG56OVN0azBEdHhWY09Hbktyb1N0U3JuX1NaUVQyZ3lMMDJqek1DeF9nTDcxOW9oY25BTVh5eHk2WmJMbmRDXy1sRm9CbHAydXg1WnVzZXpJQTBzV09uVGJvTmJVWkUyaGUwWFZHRllNd1NNY29udURnVmhsM25qa2ln?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxNZlVpNGp1UG5tMlhFbjEtWVVoNjhtc3VoMmV0czNKVWNscG1ScEw2ZUp0dGlrUS1CckpQOVE4RHZwN1RhV3dJaGNuSXkxVDV4Z3BPYTFMV2V1SlRveHFvZlpJQUZoSDRvbS1wemtXODc0bWVtZXZtazkxcDBzdnVfT1RsSWFrRWxBZldIMlJ4XzRIWFBuX0cyRHlnZHpZRUNCeXRGQjB1b0Jwc2NsaHZSR0VoWUtTbThQNFJIaFRiekFhQUFhVkdPZw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOV2NxRUh1ckJmUW1HWHJ6U1E1TnVOM0thaXRUYXRhQm1SM2Z4YUdqbFFJNDVDZ21lRWtBYVJXMVl0TVhKWFVHQlZ0RUhXdHFkM0twTWdlbkRROTdoZWRxYTY3QWIxMHI4ZmZFZ2xPaE1DdGszRjZRNTVPcldIcGYzWlhFVTU4amM0QjQ1X0Vpd2FtZnYxVXgycmNWd2lxTE51ZC1YYVgzTTQwZkhoS1NXaWNST0RFY0dqVVBpS05zdTlnNkZJczZYVGZLcUtnZk9jSE5tSlNGdXlhRzM0X3RTSTFxcjE1eGI0RHc3RA?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOSktUcXJuX0NBOXBVUFFvS0FIRTJOQlU3SG4yUW1SalR4czBJeTkzRlBwS21BZ2w4T2p6YnMtVWJ2b2l0WW9Wdm5uNE1xblpBTlFidkswM1pQbkZ0SVFmRUNuSWtZSHFmM1R0QzRQWUpNSHA3TmhJNjNMOFBRTzJqblhIdTNZZ25NWXRlTnFn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
