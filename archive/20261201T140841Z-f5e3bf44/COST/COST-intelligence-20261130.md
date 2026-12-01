# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:18:40.076853+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 7, 'ai': 11, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 15 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1079.7300 |
| Return 1D (%) | -1.6469 |
| Return 1W (%) | 1.1068 |
| Return 1M (%) | 9.6596 |
| Return YTD (%) | 29.4860 |
| Return 1Y (%) | 22.2221 |
| Annualized volatility (%) | 20.4309 |
| Beta vs SPY | -0.1685 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.1010 |
| Downside deviation (rf=0, %) | 13.7188 |
| Sortino (rf=0) | 1.6397 |
| Historical VaR 95% (1D, %) | 2.0836 |
| Historical ES 95% (1D, %) | 2.7374 |
| Correlation vs SPY | -0.1239 |
| Tracking error vs SPY (%) | 26.8192 |
| P/E (trailing) | 52.01 |
| P/B | 13.37 |
| EV/EBITDA | 32.95 |
| Revenue growth (%) | 11.10 |
| Forward P/E (estimate) | 43.11 |
| Gross margin (%) | 12.77 |
| Operating margin (%) | 3.80 |
| Return on equity (%) | 28.40 |
| Free cash flow yield (%) | 1.41 |
| MA50 | 979.8506 |
| Close vs MA50 (%) | 10.1933 |
| MA200 | 952.8519 |
| Close vs MA200 (%) | 13.3156 |
| RSI (14, Wilder) | 64.0450 |
| MACD (12,26) | 30.7450 |
| MACD signal (9) | 32.1942 |
| MACD histogram | -1.4493 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1079.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.6469 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.1068 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 9.6596 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.4860 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.2221 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.4309 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.7188 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6397 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0836 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7374 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1239 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.8192 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1685 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1010 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 43.1142 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7660 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7970 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 28.4020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4114 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 52.0101 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 64.0450 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.4493 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 10.1933 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.3156 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco stock price target raised to $1,275 by BTIG on growth outlook
- Summary: Costco stock price target raised to $1,275 by BTIG on growth outlook
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOOGlXSHFXbzEyUXpRem1fODFMcmt2bDJVcmRsay1TMUVUQU53UDRQa0ZZVXlZUEpFLTN1T2lZcEh1a1NVNE4zWFZjU0hiWXJhSW5CSlAwd2dEMnlIT0RMMHZXQm12YkhvUElheW0yVmhiVFc5UVBaRnFMQjNiYV9UMDhVTWlEbmZuVHFkX21pWlp6TmtKZG5ma2xrYWdPMzVKVzNXWk1DTzFEWnV0aVZWTkRWVzJpcXVHaUQwM0dqNmpIMzAw?oc=5>

### Black Friday Push Could Be A Big Moment For Costco Stock (COST)
- Summary: Analysts suggest Black Friday sales could boost Costco’s stock performance.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNTzdtamhmdTZCNXdXZHpRWFFsaWdyUzNCb1dxSHNJZ1FGa0NXd25Cdm1NOEdvQUU4MXF2X1l6WUFrSU4ybE1MS1lCTGJZbG1TdzQwZVNGNHlEemZmZk5tbkFTSi03RVBDQ3REdnFwVGNrY0FscWtPaFRoeGtGeE10dXplOWszS1E3QXVRemllRDltejNDTnJ3?oc=5>

### Costco Wholesale (NASDAQ:COST): A Quality Investing Case Study
- Summary: Review highlights Costco’s strong fundamentals and growth prospects.
- Date: 2026-11-28 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQeG5mbnBJU3dHdWlNeUZ2d0J4aHdpcFlvanNtTjV5VkpQWlFPQjdnY3VvZXcwVG91eUtuMzkyNGxWd2JIUlJhcGdBcmdjMzhNdHpndEhYRHJJUlVvZGJvd0IyYnJ1Q2Rjd1kwSUFhVGVQeGlmLTdTTmdUalNBQjZRd1FxbGdjZkJLQnBEQXBmaGdDcFRydDlKZ01ISXdVV0I5VzFUMXVfUUd4czlHWTlF?oc=5>

### Costco Costs More Than $1,000 a Share. Here’s How Many It Takes to Pay for Your Membership.
- Summary: Explains membership cost relative to share price, highlighting value proposition for investors.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNLXl1QXpTQmlFUDNYNmdvVnhVLXM4WEZQdDhUanU2WGJaOWNKVmtIN1NlX2RjbHJjQTBIZkU3VmgzMHMtTGxSZ3BzWTRSc1ZwREhsMVVZbjBnS1FVX25MV1ZZMzMtUmt1cTRqUjJIUDE2MWZrQlhIbmFjNzU5V09vV0V4ajd4RDFzSzBidDNFcV9MN3dXcWlzOW13NnZ4Q05JNWRpMFpfdlhSc3MybmI0alBBcGxoOFd3Wl9TM3N1WHdyaFg2VUNRWUFnc180OWs?oc=5>

### Costco Stock Could Deliver Another Strong Year for Shareholders
- Summary: Forecasts continued strong performance for Costco shares in the upcoming year.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPYVB4THdDYkoxVk1FTHcyRkZtS3JwaGxvdDhwek9VNERpSEhWY0dHUU5fZURZYU5DOUNpVXVvTXdZdWNDTmFRYWlGcGF1bTJYcHkzN3hkS0ZwR203bnltYjVaR1lNTGN4Yk52SmZtT0F3OGx4RnZnSmVwTUhoSUhtbkdrYW9rX2NrcGVJYUdDUmRQcW04ZVplbFFtZlF2ZWRGemFtVDJ4MzRWc1k?oc=5>

### Costco Wholesale Corporation Stock: Is COST Outperforming the Consumer Staples Sector?
- Summary: Analyzes Costco's stock performance versus sector peers, suggesting outperformance.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPbmFsX1Voc3BzRDlQSHlwUHdxYjU1Z1dZOGNON0U0YW9PSms4OUZBYjhCOWhPeHl6RDFvemVySkFGdDFpelRhcGJmV21INDlMMnRva19XOHNhTUtEQlJUWlFkTU42cTU0UmFfR09fYkRtZTV6Y1dfYTFGN2N1aVV6NU1vWDlJb1FZWWgwQzF3ZzNFUEZFd3lVaU5LTFRmamRIOEh4bGNpbw?oc=5>

### Costco (COST) Rises Yet Lags Behind Market: Some Facts Worth Knowing
- Summary: Reports Costco's recent rise but notes it trails overall market gains.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOaVlQOHBhekZYQXIyZkFueEEtVFdmUHd0LTRQOVVEdFZvRy00ZjBZX1VlUXc4eW9sYmktMl90Uk1CYTZXYkk1c1pPZXdUS2pIbUNqZkpIUDNvak43RFpsM2NTRkZDR0lDSGxfckk3ai1vbmZUT2pCTGlnc0ZQWjVyXw?oc=5>

### Walmart and Costco Are Beating the S&P 500 and Nasdaq This Year. Here's the Better Buy for 2027.
- Summary: Both retailers outperformed major indices, suggesting strong future performance.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxNZTF2Sm5MQVhiRTFHNDhFOGEwckxreXRSeFVKVDFyRTJBY1RFTklwendPMmtFc3dnbGlGUUJSXzNqWkVLa0dGU0RUYjVGMTRxTEZJdkJXOXYxdGo4OFYzejZPLWpSWDJhWERUc0V6eXdLam5nbVdnMU9uNEc2UWd0REdvWGdSaHpOUTh6R0o2cFRKVlhYeWNibUtsc3AxQUtGWkljMmlMc3Jndk0zYVJBN2VZR2FscGhNd1NYVEpKS01jeUJGYUVqVE8xWXl6dngw?oc=5>

## HEADWINDS

### Costco options strategy offers lower-cost earnings exposure
- Summary: Costco options strategy offers lower-cost earnings exposure
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPamdaVElHV2NrTWhzd1AxaExHdWwtR0UzcFNBbmpQeHVZSkJwLTFsV1c3QmQ1dXhlQ29DaXZROHROaEpOMXBLOWtScVlUckxBSVNmTmJ4b2Foc1huR1VUbmo4d0NScGRiU2dDRTIzb01DbkY4Q3JTZUVLNDVMUzk1b1FKRU5sVEc4Zi00?oc=5>

### Costco: Full Cart, Stretched Multiple; Strong Sell (NASDAQ:COST)
- Summary: Analyst warns of overvaluation and potential downside.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPUldONHRsS0kyMEhtSDd3LXlCb0dnRnVQeFBCX01iaVYxdUo5TXNkNTdzQ0JRcVMzOUhFUUEwR25qNzVGY2ZDcTZwVFRqWjN0UzdJTXJ2cVBKc1ZRUDI5SFBHUjVEN0poUGM2LWtoYTc3dTk1cFBNUGF5ekhPOFdzb0lvUjFRT0FVSElzWkd3bkJuUQ?oc=5>

## CATALYSTS

### Costco Just Paid Another Special Dividend. Here’s What a $1,000 Investment 20 Years Ago Would Be Worth
- Summary: Costco Just Paid Another Special Dividend. Here’s What a $1,000 Investment 20 Years Ago Would Be Worth
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOWElMY0t3MVQ5WU9CTGRWN0xSNEdsM0NXR3RkNDYxeGpjQmUwT1hXYzU1aTZOb2NWTGZoOFJQR2lzS0F4TExIUnNYUkQxSHBiUzVyQ1g0OVBZNUVUdTQtcEFpUzJhMW0xTlh0TnBQbGJlOHFsMjczT1pRTDlaTUZOYk9RTUdsTi15WmoxTk9DcHhTN1pNUHhXbkRsTjVNUQ?oc=5>

### Costco Just Paid Another Special Dividend. Here's What a $1,000 Investment 20 Years Ago Would Be Worth
- Summary: Costco Just Paid Another Special Dividend. Here's What a $1,000 Investment 20 Years Ago Would Be Worth
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxOM1d2ZXZXUVVxZjNBaGxfcnBvNnZ0UkRkUWFVNE4yZk9fZ3NzMmZTcVVXVXk0QV9WS3dIajg1WTJuTG9XLTZYTW9XVjhIODdVbGtVUlRxZklHaXFiNDQtMjJXQ1hGTjZjcERYQm9mVndQVWl0ZlZ6QmJsTTRKZE40R21sd2hoYTgwVUZwZGJyOGY1cE85QmQzYkVOdmhYRkE3TWVtNkZ3NU90VnZUUzhTOG12ZGZDNllfZTQyak5iMHJjZHg5MTdFTDNNc2dLSjlqaXJKbzFRbVNEQQ?oc=5>

### Costco's $30 Special Dividend Is Nice But Shares Are Priced For Perfection (NASDAQ:COST)
- Summary: Costco's $30 Special Dividend Is Nice But Shares Are Priced For Perfection (NASDAQ:COST)
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPNHNSald4NE92Z0J5SHlEUUg0NHFSdzlYY0dtTUVFcHhzODlGUDhMOHBiT0EyZmJUOTFMVFpyV0JYYUg5b2x0WUhXLWprVXhhUUVuRW0yb1FibkE2LWljR21zYlJsSzFQWDlERXBta1p6a2Q1M3NyNUt0UzhIX3FFSW9xSGZKUXpYUXdUMkhfWEIxSnMzSDdIa0RMSXR2T1NPcWtjUGdmYlM?oc=5>

### Costco Wholesale (NASDAQ:COST) Stock Gets Price Target Increase from BTIG Research
- Summary: Costco Wholesale (NASDAQ:COST) Stock Gets Price Target Increase from BTIG Research
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQWjBSdE1aUUo4T1hmdkxhVml2bWU5d0hSaUJiTUhHWmRfUTFocFlQYXprZHNhZFg1SXZjZjNVb0ljN2xEQ2Q2YnBjYWRMek5xQVNEQnI5U3MzNEwwSGllcmRGTlBRTnh3M2pQUEk0WW5nSlJ2d1Z6cWNMRDRsTXlfS1Y0bUtSSFlfVHl2RVNURm9BQjE0LVpYdnNwanh6M2FqMXJKdVZXRG1tTnNpMVA1NHpBcEt1NzlVNThvLTluMzJEQW9hQjY4aUpnTjBGRVNod0JsOUxnVWdtQQ?oc=5>

### Costco Absorbs Its $30 Special Dividend and Stays Near Records, With $1,090.46 Next
- Summary: Costco Absorbs Its $30 Special Dividend and Stays Near Records, With $1,090.46 Next
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxNM2VFY0dIRVcxdVhpdFpHRV9JWXZDUnI1U3NyYUEwVkFFUlJ5ZDN5M3NfakpQdU1MOWYtSmNNWXBOREY0Qi0wTllXdWgzZVBHX0JRa0M0SENxOUxaYlZwdTJ5N2ZrcHRYUFpEaFJFSmhxbGhJVVhVX3kwcUNoZ3ZER0RfSnEwYTFKbnNoLUZsbGJoeUwzanY2cHFWU3BzNWpXd0NiUFg5X212TFNkMDItTjlBYVZxSzRPd2FqcjRVNlJyM1EyZ19YSDVNUUY3WHJkUkEwUW5Oa0RWSUhVOHk2WUpMVmtXcVd0ekpjeTRQTDdEdW1QdG8zag?oc=5>

### What's Going on with Costco Shares on Friday?
- Summary: Analysts discuss potential short-term price movement for Costco shares.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxONmNEVDZFWXVmYWlkOHpmc1VSMFRtNlVwdlRSSGxvcGFxVnVrZzhaMnpHcmphM21RRjRyQ3U2YnhvdzAyeEVtYnRLSVVWeTFlU3AyT19kNmxqaFFiVk5wNXZjVkdUaFhEZVd0LW9sYXZMR25seUlwdDFPYTViNk5keDNLTDEyY0xUNG5adml3NEVkTHBicklzcXZsYWFScDl6cTFV?oc=5>

### What Happens To Costco Stock If Its Cash Pile Runs Down?
- Summary: Analyzes potential price impact of cash depletion.
- Date: 2026-11-24 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQdE44SDRNZ19hUGp2ckZ5VjJwTGZkOHVSR203WGZwUFhLWUp5ZVQ0NzBSc3EzWTQtVU9vLTFoLTN1ajJrTE91MkkwYXNjQmpvM3ZGNTlnX1J5Q2d2TGp4RU5sdVl0SklxV0pzOW9SRmkwN2dzUUZENnhqYVVieWJNX1Fib2owOUF1S0NSRl9SWmo1RVE1QUtSNlhxcWRTaXJENVQ4RW5UUk9GUzNKbG5GbzNMTGNEVlk?oc=5>

## RISKS

### Costco Wholesale (NASDAQ: COST) stock price forecast: Wall Street weighs valuation risks
- Summary: Wall Street analysts highlight valuation concerns for Costco stock.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNVlN1YlRDRWNDNzc3OVhrU3JYR2xFYjdSOHdleDlRcDZRbGZGQ3R6cW5yYXdsTEtEbzJWMWRZMFdNc0h3dDc0RlBLZTkxb3FSRVloOEZEQWZaYkVQZVdvT2VjVkFDRFdqR0ZPSDl2bWRmbk0wQ2RBZXhhN2N6SE0tRUxWTXFockgzVDVmNTNBNnRzbXc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **52.01** | **13.37** | **32.95** | **11.10** | **478,460,051,456.00 USD** | **22.22** |
| WMT | 47.11 | 10.51 | 22.71 | 5.20 | 1,034,788,995,072.00 USD | 18.65 |
| TGT | 15.89 | 4.21 | 10.38 | 7.10 | 77,414,383,616.00 USD | 95.25 |
| BJ | 19.39 | 5.17 | 14.74 | 17.50 | 12,460,742,656.00 USD | 10.58 |

Peers fetched as_of: 2026-11-30; COST reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-24
- Next expected earnings: 2026-12-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-07
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,192,000,000.00 USD; period 2026-02-16/2026-05-10; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000093/cost-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMixAFBVV95cUxOOGlXSHFXbzEyUXpRem1fODFMcmt2bDJVcmRsay1TMUVUQU53UDRQa0ZZVXlZUEpFLTN1T2lZcEh1a1NVNE4zWFZjU0hiWXJhSW5CSlAwd2dEMnlIT0RMMHZXQm12YkhvUElheW0yVmhiVFc5UVBaRnFMQjNiYV9UMDhVTWlEbmZuVHFkX21pWlp6TmtKZG5ma2xrYWdPMzVKVzNXWk1DTzFEWnV0aVZWTkRWVzJpcXVHaUQwM0dqNmpIMzAw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNTzdtamhmdTZCNXdXZHpRWFFsaWdyUzNCb1dxSHNJZ1FGa0NXd25Cdm1NOEdvQUU4MXF2X1l6WUFrSU4ybE1MS1lCTGJZbG1TdzQwZVNGNHlEemZmZk5tbkFTSi03RVBDQ3REdnFwVGNrY0FscWtPaFRoeGtGeE10dXplOWszS1E3QXVRemllRDltejNDTnJ3?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQeG5mbnBJU3dHdWlNeUZ2d0J4aHdpcFlvanNtTjV5VkpQWlFPQjdnY3VvZXcwVG91eUtuMzkyNGxWd2JIUlJhcGdBcmdjMzhNdHpndEhYRHJJUlVvZGJvd0IyYnJ1Q2Rjd1kwSUFhVGVQeGlmLTdTTmdUalNBQjZRd1FxbGdjZkJLQnBEQXBmaGdDcFRydDlKZ01ISXdVV0I5VzFUMXVfUUd4czlHWTlF?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNLXl1QXpTQmlFUDNYNmdvVnhVLXM4WEZQdDhUanU2WGJaOWNKVmtIN1NlX2RjbHJjQTBIZkU3VmgzMHMtTGxSZ3BzWTRSc1ZwREhsMVVZbjBnS1FVX25MV1ZZMzMtUmt1cTRqUjJIUDE2MWZrQlhIbmFjNzU5V09vV0V4ajd4RDFzSzBidDNFcV9MN3dXcWlzOW13NnZ4Q05JNWRpMFpfdlhSc3MybmI0alBBcGxoOFd3Wl9TM3N1WHdyaFg2VUNRWUFnc180OWs?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE9sSC1LTVhWOHIySGFvSklJYVpiT2JXcGl1TWYyc256VWI2a3E2eVFuUlpUa2ZjMXFYOWU4a0tLbmFhdjJuZWlKWGNJTEVjX0tZazEwYlpSUVhMUXVHVTFNLXEycndNVDM1dEdMTmtOZ3pDajl2aFE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPYVB4THdDYkoxVk1FTHcyRkZtS3JwaGxvdDhwek9VNERpSEhWY0dHUU5fZURZYU5DOUNpVXVvTXdZdWNDTmFRYWlGcGF1bTJYcHkzN3hkS0ZwR203bnltYjVaR1lNTGN4Yk52SmZtT0F3OGx4RnZnSmVwTUhoSUhtbkdrYW9rX2NrcGVJYUdDUmRQcW04ZVplbFFtZlF2ZWRGemFtVDJ4MzRWc1k?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPbEdJU2xaUkJCU0sxT2NPZm1rRVZXT2dmUzRzVVdWeHNzQTZuRnptb1NfYWYwWm9YakpXWVViTXJFSFBwOHlIWFcySUREVGVKRGprUXZrRTlTYmVGNUpac0ZmREZmYzhxaEhpLURIT3hMbjhpWmJnYVhwS1otT082RGptaUduVFdVeGZyUzliLWJGV2FYTnI3YnpRa3RQaDgy?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPbmFsX1Voc3BzRDlQSHlwUHdxYjU1Z1dZOGNON0U0YW9PSms4OUZBYjhCOWhPeHl6RDFvemVySkFGdDFpelRhcGJmV21INDlMMnRva19XOHNhTUtEQlJUWlFkTU42cTU0UmFfR09fYkRtZTV6Y1dfYTFGN2N1aVV6NU1vWDlJb1FZWWgwQzF3ZzNFUEZFd3lVaU5LTFRmamRIOEh4bGNpbw?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOaVlQOHBhekZYQXIyZkFueEEtVFdmUHd0LTRQOVVEdFZvRy00ZjBZX1VlUXc4eW9sYmktMl90Uk1CYTZXYkk1c1pPZXdUS2pIbUNqZkpIUDNvak43RFpsM2NTRkZDR0lDSGxfckk3ai1vbmZUT2pCTGlnc0ZQWjVyXw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxNZTF2Sm5MQVhiRTFHNDhFOGEwckxreXRSeFVKVDFyRTJBY1RFTklwendPMmtFc3dnbGlGUUJSXzNqWkVLa0dGU0RUYjVGMTRxTEZJdkJXOXYxdGo4OFYzejZPLWpSWDJhWERUc0V6eXdLam5nbVdnMU9uNEc2UWd0REdvWGdSaHpOUTh6R0o2cFRKVlhYeWNibUtsc3AxQUtGWkljMmlMc3Jndk0zYVJBN2VZR2FscGhNd1NYVEpKS01jeUJGYUVqVE8xWXl6dngw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPamdaVElHV2NrTWhzd1AxaExHdWwtR0UzcFNBbmpQeHVZSkJwLTFsV1c3QmQ1dXhlQ29DaXZROHROaEpOMXBLOWtScVlUckxBSVNmTmJ4b2Foc1huR1VUbmo4d0NScGRiU2dDRTIzb01DbkY4Q3JTZUVLNDVMUzk1b1FKRU5sVEc4Zi00?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPUldONHRsS0kyMEhtSDd3LXlCb0dnRnVQeFBCX01iaVYxdUo5TXNkNTdzQ0JRcVMzOUhFUUEwR25qNzVGY2ZDcTZwVFRqWjN0UzdJTXJ2cVBKc1ZRUDI5SFBHUjVEN0poUGM2LWtoYTc3dTk1cFBNUGF5ekhPOFdzb0lvUjFRT0FVSElzWkd3bkJuUQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOWElMY0t3MVQ5WU9CTGRWN0xSNEdsM0NXR3RkNDYxeGpjQmUwT1hXYzU1aTZOb2NWTGZoOFJQR2lzS0F4TExIUnNYUkQxSHBiUzVyQ1g0OVBZNUVUdTQtcEFpUzJhMW0xTlh0TnBQbGJlOHFsMjczT1pRTDlaTUZOYk9RTUdsTi15WmoxTk9DcHhTN1pNUHhXbkRsTjVNUQ?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxOM1d2ZXZXUVVxZjNBaGxfcnBvNnZ0UkRkUWFVNE4yZk9fZ3NzMmZTcVVXVXk0QV9WS3dIajg1WTJuTG9XLTZYTW9XVjhIODdVbGtVUlRxZklHaXFiNDQtMjJXQ1hGTjZjcERYQm9mVndQVWl0ZlZ6QmJsTTRKZE40R21sd2hoYTgwVUZwZGJyOGY1cE85QmQzYkVOdmhYRkE3TWVtNkZ3NU90VnZUUzhTOG12ZGZDNllfZTQyak5iMHJjZHg5MTdFTDNNc2dLSjlqaXJKbzFRbVNEQQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPNHNSald4NE92Z0J5SHlEUUg0NHFSdzlYY0dtTUVFcHhzODlGUDhMOHBiT0EyZmJUOTFMVFpyV0JYYUg5b2x0WUhXLWprVXhhUUVuRW0yb1FibkE2LWljR21zYlJsSzFQWDlERXBta1p6a2Q1M3NyNUt0UzhIX3FFSW9xSGZKUXpYUXdUMkhfWEIxSnMzSDdIa0RMSXR2T1NPcWtjUGdmYlM?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQWjBSdE1aUUo4T1hmdkxhVml2bWU5d0hSaUJiTUhHWmRfUTFocFlQYXprZHNhZFg1SXZjZjNVb0ljN2xEQ2Q2YnBjYWRMek5xQVNEQnI5U3MzNEwwSGllcmRGTlBRTnh3M2pQUEk0WW5nSlJ2d1Z6cWNMRDRsTXlfS1Y0bUtSSFlfVHl2RVNURm9BQjE0LVpYdnNwanh6M2FqMXJKdVZXRG1tTnNpMVA1NHpBcEt1NzlVNThvLTluMzJEQW9hQjY4aUpnTjBGRVNod0JsOUxnVWdtQQ?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxNM2VFY0dIRVcxdVhpdFpHRV9JWXZDUnI1U3NyYUEwVkFFUlJ5ZDN5M3NfakpQdU1MOWYtSmNNWXBOREY0Qi0wTllXdWgzZVBHX0JRa0M0SENxOUxaYlZwdTJ5N2ZrcHRYUFpEaFJFSmhxbGhJVVhVX3kwcUNoZ3ZER0RfSnEwYTFKbnNoLUZsbGJoeUwzanY2cHFWU3BzNWpXd0NiUFg5X212TFNkMDItTjlBYVZxSzRPd2FqcjRVNlJyM1EyZ19YSDVNUUY3WHJkUkEwUW5Oa0RWSUhVOHk2WUpMVmtXcVd0ekpjeTRQTDdEdW1QdG8zag?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxONmNEVDZFWXVmYWlkOHpmc1VSMFRtNlVwdlRSSGxvcGFxVnVrZzhaMnpHcmphM21RRjRyQ3U2YnhvdzAyeEVtYnRLSVVWeTFlU3AyT19kNmxqaFFiVk5wNXZjVkdUaFhEZVd0LW9sYXZMR25seUlwdDFPYTViNk5keDNLTDEyY0xUNG5adml3NEVkTHBicklzcXZsYWFScDl6cTFV?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQdE44SDRNZ19hUGp2ckZ5VjJwTGZkOHVSR203WGZwUFhLWUp5ZVQ0NzBSc3EzWTQtVU9vLTFoLTN1ajJrTE91MkkwYXNjQmpvM3ZGNTlnX1J5Q2d2TGp4RU5sdVl0SklxV0pzOW9SRmkwN2dzUUZENnhqYVVieWJNX1Fib2owOUF1S0NSRl9SWmo1RVE1QUtSNlhxcWRTaXJENVQ4RW5UUk9GUzNKbG5GbzNMTGNEVlk?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNVlN1YlRDRWNDNzc3OVhrU3JYR2xFYjdSOHdleDlRcDZRbGZGQ3R6cW5yYXdsTEtEbzJWMWRZMFdNc0h3dDc0RlBLZTkxb3FSRVloOEZEQWZaYkVQZVdvT2VjVkFDRFdqR0ZPSDl2bWRmbk0wQ2RBZXhhN2N6SE0tRUxWTXFockgzVDVmNTNBNnRzbXc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
