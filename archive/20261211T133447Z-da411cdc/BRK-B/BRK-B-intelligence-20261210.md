# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:56:16.214851+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 2, 'ai': 15, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 6 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 59.09%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 563.5500 |
| Return 1D (%) | -1.3894 |
| Return 1W (%) | -1.8992 |
| Return 1M (%) | -3.3925 |
| Return YTD (%) | 12.1158 |
| Return 1Y (%) | 14.9094 |
| Annualized volatility (%) | 15.2031 |
| Beta vs SPY | 0.0805 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 0.9938 |
| Downside deviation (rf=0, %) | 10.2601 |
| Sortino (rf=0) | 1.4726 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0816 |
| Tracking error vs SPY (%) | 20.7394 |
| P/E (trailing) | 15.77 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 24.70 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.38 |
| MA50 | 554.4918 |
| Close vs MA50 (%) | 1.6336 |
| MA200 | 507.5406 |
| Close vs MA200 (%) | 11.0355 |
| RSI (14, Wilder) | 44.4618 |
| MACD (12,26) | 3.7168 |
| MACD signal (9) | 6.6984 |
| MACD histogram | -2.9816 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 563.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3894 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.8992 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.3925 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.1158 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 14.9094 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.2031 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2601 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.4726 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0816 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.7394 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0805 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9938 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.6991 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.3828 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.7725 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.4618 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.9816 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.6336 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.0355 -> Clearly above the moving-average trend level.

## TAILWINDS

### Warren Buffett Never Touched His American Express Stock Since 1995—Here’s What $10,000 Invested 25 Years Ago Is Worth Today
- Summary: Long-term holding of AmEx stock demonstrates Buffett’s patience and value creation.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNMzBRUFRkVUFQak9TQk9VOHBaYVNna0dtT0JuSzNCZEpDcGlrTlBrOUppUTNtckJiUlZuUU1MZ05ITS0zRmtZb3RYamo5eDl4bGhnTTdXQU5rVENFMXg2OFowV0s0aXpaczdaRnpUYkE5OUNJaVRFQlQ2Uy1ZWWM1WG5ZeWtNVHI3Yl94eUl0MU9ZaDZzYTFPbGV4Y3ppYnM5YTJnbQ?oc=5>

### $1,000 Invested in Berkshire Hathaway When Warren Buffett Took Control Is Worth About $70 Million Today
- Summary: Early investment in Berkshire has yielded extraordinary returns.
- Date: 2026-12-09 | Impact: high | Horizon: long | Confidence: 0.93
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxORGloQ09Sa0ZsZ2QzeGRtZlBEcDUyRU4wYUlmaEpHQmtMRUZXeV9sVkZyUWZPR2xpUUFTeFd3UVJjR0tkWUFaSEF6bmh2QldJYWswYUJ3MGlTeEJ5VTk4bFZBZWcwV2ZlcWNYdFlTZjJ6WEZZLXJzYklsY2lfOUZyaENSdm1HcWxnR0t4bjBwZWo0Y0FFUUp6REFPM01vcms?oc=5>

### Berkshire Hathaway Inc. (BRK.B) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Highlights Berkshire as a trending stock, suggesting positive market sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5>

### Berkshire Hathaway (BRK.B): A Defensive Moat Trading at 24x Forward Earning
- Summary: Valuation analysis suggests Berkshire has a strong moat and is trading at a reasonable multiple, indicating potential upside.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPclR2dVZaOUhzX0NMdmZFSTQ0TzRkRTVKY1pFeXRzQklOdTd4QzJGbXVYVnlNX1JTQjg3aTF4Q0JvakhmTGVrLTFIZzZBSWJCS3l3MjZYVnQxc01sSU9rUVNyLVRZV2xaTU1aSDVuODUxa0UxbU1RbjVFS3Btb3QxQlpfVVNaUWRwWHJzUVByUHJGV1Q2bUotT0pKMkxnU1Rz?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Berkshire Hathaway Held These Consumer Dividend Stocks. Here’s What Each One Pays
- Summary: Berkshire Hathaway Held These Consumer Dividend Stocks. Here’s What Each One Pays
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQdnNqUGRqZlZUZFBVcFFDeU1LLUozMTZaQUhxNVN5ZVVGUlBsNDJ1V3NLczZ0TTduYU5wSUQxNm1QYnBEYUtGdWN0cVVNcm9zNW5XQU5RYjJVVFItSVhnUndGanpJQ3o4SUxKSGE5LV9HOW9fRE9qTkxkZ2lQbmRaak5Kd01icVc1d1N1b0lTNG54UDhrbHAxZFpZWlc0a3pKS0pjQV9Fbk9hX3Z2ak5DMHZxd1BZdWI0RE5MZUNSckY?oc=5>

### Berkshire Hathaway Paid 1 Cash Dividend in Warren Buffett's 60 Years in Charge. Here's What Shareholders Got in Return.
- Summary: Berkshire Hathaway Paid 1 Cash Dividend in Warren Buffett's 60 Years in Charge. Here's What Shareholders Got in Return.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOT1lrUms4emctbjRCWFNtSG51U3F0a1JkYUk2cldMa1QzRmZHcDQ2R0EydVFuN2Q0ZjFfZC1xSUlKVWdHUDZORnIxbi1CTEVkMFlzYnY2ZWpRNGZ2UUNwaUV4c0Z6Z1I3ZnRUc2JlQzItMHd2QVNaV2hCOUhlMVkza3FKWXRORkpTZzdGeXY2QXVpWGl0UzhxdVU3RTJ0NlUwWTlTanE2bzZtT2NyNWFUZ2FBamlVNlBjakp4M1ZjS1pON0ZMZ041X01mVVcxUzRQMnljTlZMVVpwa0MzeWQxWTBQQTNoUEUtWFhLcQ?oc=5>

### Did Greg Abel Buy the November Dip? 2 Key Dates for Berkshire Investors in 2027.
- Summary: Speculation that Greg Abel may purchase shares in November 2027, potentially impacting stock price.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNN2lobXQ0c3NnVmpuOFdtSmNXMDQ1VHh0eHVrRi01Zm1LTUhHZGViU2VtRjZjdFVZWk5IcUtQYXBQcFpUXzhLOVZNV2M4bXFXQVlZNXJRMGhpdEppQTZwRV9BQ29LLXZtdU5vS0RTemdOOFhDVV9zNFAzU2lpU1FiWHV3cFBpSmVtejg5dHVqTW9mdS1fYXc?oc=5>

### Warren Buffett Wanted Berkshire Owners Who Think in Decades. Its Stock Has Been Higher After Every 10-Year Stretch Since 1980.
- Summary: Buffett prefers long-term investors; Berkshire’s stock has outperformed every decade since 1980.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPMFRnUHdJeHNnSGZWVkFCc2F1d2lWQXM0UktMWTRPcHBlSDlpcS1NNTZZQU54R055dXg3ZDhlQjBUV1BmVHVtdC1BQXROVTZrUm8zeDJBblJnNmRMZVFBYjdFQ3JDSXhWek9LRzRmd0hXMHNyamg5LXk4R3BRZm9udWI0UTlqVDZ4eXRKMndwVV9jMFNyaEd2b0VvVS1TYlRjTXVoOGlB?oc=5>

### Warren Buffett’s Favorite Compounders: 3 Stocks to Hold Forever
- Summary: Buffett lists three stocks he recommends holding indefinitely.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPN2luVkZrMkpvMVpNMDBpeExPMEE5UHg0NEhvcnR3ekJUakZfYnFtaW04ZXJqOG4tQzI1a1JiX0NmbzRmWDA4M2FvRy16Nk5mQjFDY3paSGt3blhKckpwWEo5c082UHJ4bnBZa29fd0c4c2dvdzROQ2xlU1oyeHpCcGw1dTE5Z1ZPbUc0R0hWUU0wTHJoMWJRb19oRmVVMWVscmEyTQ?oc=5>

### If You Invested $10,000 Alongside Warren Buffett in Moody’s in 2000, You’d Have This Much Today
- Summary: Historical performance of Moody’s under Buffett’s investment.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNNVFqWDI0LWZMQ2R1bWpNZ0JkcWc4TEEzQks3OTI0VjgwcXJJUjNzT3ZZMURIN0FnY0hFOWxBbExYLVl2bXdfX0RoTGVWVDAtU1FjbDltV3BZMERtYlhBTGdQbHVQemhOTG1aTE15MGtDQzk5VFp0ZEljeUhPbG51YWxOZ0FrMDFwNTNXa0JwSUkzMDBvRy1YWTFUczl1UQ?oc=5>

### Can BRK.B's Equity Portfolio Deliver Returns Amid Market Volatility?
- Summary: Questioning Berkshire’s portfolio returns during volatility.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQbXJDaVgzRkxBMWl0Y2RMeTdWbkpnMVB5SHBZQVo4Z2Vvdkctd21uSnJrd1IzdnpoQTN1empwLXNMRmJNLWd1V2s2MWhQOWFOMmJoTzVpaG5tNWxBOC1yM2RXMEhJUTBYOGpheXNZTDJ3TlhRQjJYYjNBTTRYcTktUWd6a0pvR0lYcUozVnRCRGJBSE1HYjlqQTB4N0ZQUQ?oc=5>

### Berkshire Hathaway Stock Could Reach the $650s by Late 2027 if the Economy Keeps Humming
- Summary: Forecast that Berkshire stock may hit $650s by late 2027 if economy remains strong.
- Date: 2026-12-08 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOMFFfVVlBZHdSRHhOVExDcU1pbmJEd1Q0ZW1INnFBbG14cHFOTHR4OTRGZGYydHFFSVJLNGFYR3loLWpKeDJOaTAzeTdIbjJMcmZUeWNDNEdRSjZYbWFuQUpjNXJjVGtnem1lY1U0SEc2VVBXOW5fbXlGakVBeEhxVFYwTVNaYzZGQjJKNmdTWU1tZnZZalg0YnREZk9zeXhuTzg1bmQ1WEthbjkzNlBmVVJtZzlFSkpfM1h6czRmRXFGUHZfTFlYWVFjdkwyUQ?oc=5>

### Berkshire Hathaway (BRK.B) Enters Its Post Buffett Leadership Era
- Summary: Leadership transition marks new era for Berkshire Hathaway.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPdm05bGJHRUVobkoxdDV5dUZIOE15RkNfVk5uR2x0M1RmWXZGYTNMUXFHcnpuYVpDVXM2ZDBpS0VJb3I3OWFlWEkzZUt2bmd6UXVMUjJSdUVfemI3NFduY3RUcS1NODdIRlFCVHlnb1NfTENJTlk1d0RUYWNET0x3VHJzZktrQXRPNlpzdmdCTUlqbHRyNkZjVkktLU0?oc=5>

### Why Is Berkshire Hathaway B (BRK.B) Up 1.9% Since Last Earnings Report?
- Summary: Stock price rose 1.9% following earnings release.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQY0tVNzFMMVp5NTlNUUE1a0dTM2J6QXpQY1lsUU15OXJqRldsWEoyS1lpVzAyU0gzVFloTkZzSzhpbFhWc2cwWUxwNlp6ME4ydmRScnNMUHd6XzAxeTJrWXIyWV96aktDNXRaaWdGNS12ZGYwQ2dpS2x5VkVQbmRtX1dlNy1GUkhUZWVGaHdQYXpUMzBUSnRCZA?oc=5>

### Warren Buffett Admitted He Missed Out on Investing in Google Early. Alphabet Is Now Berkshire Hathaway's Fourth-Biggest Stock Holding.
- Summary: Alphabet becomes Berkshire's fourth-largest holding after missed early investment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOUxkZG02WWlra2hobThHcFR1NEJpOU9DYzZ0SjBFTWJkYzhkaDBHTkU1RkVsWi1PQVNOQmlwVkExNm5FZnU2ZmpNVFo2UTBhSFpabldERlFKeFpGNktFZlBPVHhQejBzYURXU1BGZHd5MUNFOVUxbzQwUllvNnUtemRGbU4wUlhhcTJFaGRQSHRRcFhuOU1fZFA0V2gtcUtoRFJvV1UwVEM?oc=5>

## RISKS

### 22% of Berkshire Hathaway's Portfolio Is in 1 Unstoppable Stock. Here's What It Says About Warren Buffett.
- Summary: High concentration in a single stock poses portfolio risk for Berkshire.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNYmVSZHM3UEFiYlF4TEJzRnJyd1haNGxGandTZm1uYW1yU2hQWEloOEl0R2VVdUVJV2JXSTVzUGw3UzgxSU9zTndnVFNGeHVPLVJ5c3g0VlBFcy1ZMjN6d2ZCMC1NUWluSUYxV3UwS1piZFRmN21pNDVObHVRQXktOGJwUFU1MGtGZnN2YVpCVm16TzVNWDV1TUM1UFJFbUhk?oc=5>

### Dividends Incoming? How Greg Abel Could Break From Warren Buffett’s Berkshire Hathaway Playbook
- Summary: Speculation that Greg Abel may initiate dividends, diverging from Buffett's policy.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.4
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbjVRWXlnaGQ1WTNfZ20wc0RMWWNoUS14NzB4VS1UX2RtUUo4NVp3R3VtalJTRE9CTWtZOGIxYkV3V2hVRG9Ib0ZaSFUtTUw2THozNWtxcDVYbWZYcjE0UmgzbnBRODVIY1NUYkNHcDZxZkFMU09UTTZJQVRJUVpuZUJmNi1NWkFzNWc1SmdUT0dNaE81a3lfUTQzM05BaTNtU0lIRFRoTGN5NDlYUTBsbV9Mc3RLenBPRTBPOEw1a08?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **15.77** | **0.00** | **-2.04** | **11.20** | **1,197,272,858,624.00 USD** | **14.91** |
| MKL | 13.23 | 1.23 | 7.58 | -11.20 | 22,742,706,176.00 USD | -10.75 |
| FFH.TO | 10.38 | 1.48 | 9.03 | 1.90 | 58,307,538,944.00 CAD | 15.87 |
| L | 14.84 | 1.19 | 8.45 | 1.90 | 21,700,788,224.00 USD | 4.82 |

Peers fetched as_of: 2026-12-10; BRK-B reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxNMzBRUFRkVUFQak9TQk9VOHBaYVNna0dtT0JuSzNCZEpDcGlrTlBrOUppUTNtckJiUlZuUU1MZ05ITS0zRmtZb3RYamo5eDl4bGhnTTdXQU5rVENFMXg2OFowV0s0aXpaczdaRnpUYkE5OUNJaVRFQlQ2Uy1ZWWM1WG5ZeWtNVHI3Yl94eUl0MU9ZaDZzYTFPbGV4Y3ppYnM5YTJnbQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxORGloQ09Sa0ZsZ2QzeGRtZlBEcDUyRU4wYUlmaEpHQmtMRUZXeV9sVkZyUWZPR2xpUUFTeFd3UVJjR0tkWUFaSEF6bmh2QldJYWswYUJ3MGlTeEJ5VTk4bFZBZWcwV2ZlcWNYdFlTZjJ6WEZZLXJzYklsY2lfOUZyaENSdm1HcWxnR0t4bjBwZWo0Y0FFUUp6REFPM01vcms?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQzQxTWhGS3NFYi1oVURHeUJiNEdHOXFSYUxaaEk2c1QyQmllS0FYNEtoTUE3eVBvVk5jeFlRSnlydExiVVlpRllnWHdldjZUTmVQSWJnaDZiUHlRQzQtRXRNRkNCMnlnOXg1emE5Q2RhRDZKNVJsN2lTTEpubkdMR1FJdXl0SnpPMEN6OEVlTjVISTN5U2ZoUw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPclR2dVZaOUhzX0NMdmZFSTQ0TzRkRTVKY1pFeXRzQklOdTd4QzJGbXVYVnlNX1JTQjg3aTF4Q0JvakhmTGVrLTFIZzZBSWJCS3l3MjZYVnQxc01sSU9rUVNyLVRZV2xaTU1aSDVuODUxa0UxbU1RbjVFS3Btb3QxQlpfVVNaUWRwWHJzUVByUHJGV1Q2bUotT0pKMkxnU1Rz?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQdnNqUGRqZlZUZFBVcFFDeU1LLUozMTZaQUhxNVN5ZVVGUlBsNDJ1V3NLczZ0TTduYU5wSUQxNm1QYnBEYUtGdWN0cVVNcm9zNW5XQU5RYjJVVFItSVhnUndGanpJQ3o4SUxKSGE5LV9HOW9fRE9qTkxkZ2lQbmRaak5Kd01icVc1d1N1b0lTNG54UDhrbHAxZFpZWlc0a3pKS0pjQV9Fbk9hX3Z2ak5DMHZxd1BZdWI0RE5MZUNSckY?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNM1FYWGpwOEpzclRQOE1Ubms4Tko2ZXBseTV2enBidHJkdV9va2JqQW5lbVZOMDVfbzlIeDhxTlhYZWpieXhkOVVab0VZd1JyVEVCWHl5S0JpNEJ2VFBHalJEdGU0S3diZDhMVEhIRzR0VUdTR20zRTdyX3g3ZzJGb0xSd0F6RGJYTHJZUGhKc2lnb2VBLXpwTjJ1bGlJMW5VcElRa21qX29LUQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOT1lrUms4emctbjRCWFNtSG51U3F0a1JkYUk2cldMa1QzRmZHcDQ2R0EydVFuN2Q0ZjFfZC1xSUlKVWdHUDZORnIxbi1CTEVkMFlzYnY2ZWpRNGZ2UUNwaUV4c0Z6Z1I3ZnRUc2JlQzItMHd2QVNaV2hCOUhlMVkza3FKWXRORkpTZzdGeXY2QXVpWGl0UzhxdVU3RTJ0NlUwWTlTanE2bzZtT2NyNWFUZ2FBamlVNlBjakp4M1ZjS1pON0ZMZ041X01mVVcxUzRQMnljTlZMVVpwa0MzeWQxWTBQQTNoUEUtWFhLcQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNN2lobXQ0c3NnVmpuOFdtSmNXMDQ1VHh0eHVrRi01Zm1LTUhHZGViU2VtRjZjdFVZWk5IcUtQYXBQcFpUXzhLOVZNV2M4bXFXQVlZNXJRMGhpdEppQTZwRV9BQ29LLXZtdU5vS0RTemdOOFhDVV9zNFAzU2lpU1FiWHV3cFBpSmVtejg5dHVqTW9mdS1fYXc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPMFRnUHdJeHNnSGZWVkFCc2F1d2lWQXM0UktMWTRPcHBlSDlpcS1NNTZZQU54R055dXg3ZDhlQjBUV1BmVHVtdC1BQXROVTZrUm8zeDJBblJnNmRMZVFBYjdFQ3JDSXhWek9LRzRmd0hXMHNyamg5LXk4R3BRZm9udWI0UTlqVDZ4eXRKMndwVV9jMFNyaEd2b0VvVS1TYlRjTXVoOGlB?oc=5
- https://news.google.com/rss/articles/CBMi-wFBVV95cUxPQU96ZFAwSEQwemE5R1YzSF8xTFpDNmdCbldLQjBjMlYxejFTWVpnQnk1NlZhWUtCeW5WRmFjZExiZG8tVFBmWnR2N0RZY1FucTdwdk5UMmFXcXZwaFRKcUM0bU5JZmcwblVLWjBNM0czcm5NY3hTS092VHhJb2oxTko3TzNnWmhJb0k1UHZVQ0hMajdWUDgxLWRCSzFqbzlEaEM5bFBMb2dIajEzXzR1bzVxeFRwZHRZeTAtWmlYb3NGU0txcjB0VjJDeUFLLVdBeTVDVHAwak0xSXhEUDZRUjYxeG1CUTlXSkxyZkN5M3plWnVnc29nU1Fmdw?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPN2luVkZrMkpvMVpNMDBpeExPMEE5UHg0NEhvcnR3ekJUakZfYnFtaW04ZXJqOG4tQzI1a1JiX0NmbzRmWDA4M2FvRy16Nk5mQjFDY3paSGt3blhKckpwWEo5c082UHJ4bnBZa29fd0c4c2dvdzROQ2xlU1oyeHpCcGw1dTE5Z1ZPbUc0R0hWUU0wTHJoMWJRb19oRmVVMWVscmEyTQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNNVFqWDI0LWZMQ2R1bWpNZ0JkcWc4TEEzQks3OTI0VjgwcXJJUjNzT3ZZMURIN0FnY0hFOWxBbExYLVl2bXdfX0RoTGVWVDAtU1FjbDltV3BZMERtYlhBTGdQbHVQemhOTG1aTE15MGtDQzk5VFp0ZEljeUhPbG51YWxOZ0FrMDFwNTNXa0JwSUkzMDBvRy1YWTFUczl1UQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQbXJDaVgzRkxBMWl0Y2RMeTdWbkpnMVB5SHBZQVo4Z2Vvdkctd21uSnJrd1IzdnpoQTN1empwLXNMRmJNLWd1V2s2MWhQOWFOMmJoTzVpaG5tNWxBOC1yM2RXMEhJUTBYOGpheXNZTDJ3TlhRQjJYYjNBTTRYcTktUWd6a0pvR0lYcUozVnRCRGJBSE1HYjlqQTB4N0ZQUQ?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOMFFfVVlBZHdSRHhOVExDcU1pbmJEd1Q0ZW1INnFBbG14cHFOTHR4OTRGZGYydHFFSVJLNGFYR3loLWpKeDJOaTAzeTdIbjJMcmZUeWNDNEdRSjZYbWFuQUpjNXJjVGtnem1lY1U0SEc2VVBXOW5fbXlGakVBeEhxVFYwTVNaYzZGQjJKNmdTWU1tZnZZalg0YnREZk9zeXhuTzg1bmQ1WEthbjkzNlBmVVJtZzlFSkpfM1h6czRmRXFGUHZfTFlYWVFjdkwyUQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPdm05bGJHRUVobkoxdDV5dUZIOE15RkNfVk5uR2x0M1RmWXZGYTNMUXFHcnpuYVpDVXM2ZDBpS0VJb3I3OWFlWEkzZUt2bmd6UXVMUjJSdUVfemI3NFduY3RUcS1NODdIRlFCVHlnb1NfTENJTlk1d0RUYWNET0x3VHJzZktrQXRPNlpzdmdCTUlqbHRyNkZjVkktLU0?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQY0tVNzFMMVp5NTlNUUE1a0dTM2J6QXpQY1lsUU15OXJqRldsWEoyS1lpVzAyU0gzVFloTkZzSzhpbFhWc2cwWUxwNlp6ME4ydmRScnNMUHd6XzAxeTJrWXIyWV96aktDNXRaaWdGNS12ZGYwQ2dpS2x5VkVQbmRtX1dlNy1GUkhUZWVGaHdQYXpUMzBUSnRCZA?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQOUxkZG02WWlra2hobThHcFR1NEJpOU9DYzZ0SjBFTWJkYzhkaDBHTkU1RkVsWi1PQVNOQmlwVkExNm5FZnU2ZmpNVFo2UTBhSFpabldERlFKeFpGNktFZlBPVHhQejBzYURXU1BGZHd5MUNFOVUxbzQwUllvNnUtemRGbU4wUlhhcTJFaGRQSHRRcFhuOU1fZFA0V2gtcUtoRFJvV1UwVEM?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNYmVSZHM3UEFiYlF4TEJzRnJyd1haNGxGandTZm1uYW1yU2hQWEloOEl0R2VVdUVJV2JXSTVzUGw3UzgxSU9zTndnVFNGeHVPLVJ5c3g0VlBFcy1ZMjN6d2ZCMC1NUWluSUYxV3UwS1piZFRmN21pNDVObHVRQXktOGJwUFU1MGtGZnN2YVpCVm16TzVNWDV1TUM1UFJFbUhk?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbjVRWXlnaGQ1WTNfZ20wc0RMWWNoUS14NzB4VS1UX2RtUUo4NVp3R3VtalJTRE9CTWtZOGIxYkV3V2hVRG9Ib0ZaSFUtTUw2THozNWtxcDVYbWZYcjE0UmgzbnBRODVIY1NUYkNHcDZxZkFMU09UTTZJQVRJUVpuZUJmNi1NWkFzNWc1SmdUT0dNaE81a3lfUTQzM05BaTNtU0lIRFRoTGN5NDlYUTBsbV9Mc3RLenBPRTBPOEw1a08?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
