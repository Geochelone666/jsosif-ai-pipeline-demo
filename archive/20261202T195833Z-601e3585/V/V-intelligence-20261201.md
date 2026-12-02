# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:13:27.294818+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 14, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 0 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 424.9700 |
| Return 1D (%) | -0.8816 |
| Return 1W (%) | 1.9651 |
| Return 1M (%) | 2.9417 |
| Return YTD (%) | 22.1275 |
| Return 1Y (%) | 29.6387 |
| Annualized volatility (%) | 23.2694 |
| Beta vs SPY | 0.3214 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.2356 |
| Downside deviation (rf=0, %) | 14.4289 |
| Sortino (rf=0) | 1.9926 |
| Historical VaR 95% (1D, %) | 1.8407 |
| Historical ES 95% (1D, %) | 2.9273 |
| Correlation vs SPY | 0.2074 |
| Tracking error vs SPY (%) | 24.9403 |
| P/E (trailing) | 35.17 |
| P/B | 22.61 |
| EV/EBITDA | 24.74 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.29 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.60 |
| MA50 | 400.2079 |
| Close vs MA50 (%) | 6.1873 |
| MA200 | 350.9163 |
| Close vs MA200 (%) | 21.1030 |
| RSI (14, Wilder) | 58.0291 |
| MACD (12,26) | 5.4335 |
| MACD signal (9) | 5.6417 |
| MACD histogram | -0.2081 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 424.9700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.8816 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.9651 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.9417 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 22.1275 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 29.6387 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.2694 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.4289 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9926 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8407 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9273 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2074 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.9403 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3214 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2356 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.2933 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5953 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.1737 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.0291 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2081 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.1873 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 21.1030 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa Stock: Is V Outperforming the Financial Sector?
- Summary: Visa's stock performance compared to the broader financial sector, highlighting potential outperformance.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNREpMdm5CMEhycHdyNmRlcjE3TE5UTmRBX2FmbjFCU1dvN0VvN1ZhS3Z1cXp0Mmc2MkxLcTU1YUVvcGpuOWNkVTJqOXNFRUZFNThGNm9zMF9qUHQyRURZb0hfaV9XUTZEdmhJSTBtTzUtVHNOQmQ5Si1oVjN6UWV4Ul9wUVppeEVDTURBQm8tMzBRR2FQQzgyRlVn?oc=5>

### How Much Of Visa Stock Rides On Its Bank Deals?
- Summary: Visa stock performance linked to bank deals, indicating potential support.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNV05NTjF6aFY0WEg3OXZHN0d6N1JJLTlqM1NHaS1YRTBINldyRFQxV19jNUdPVWRTdmpRcVF0YllNU1BXcXR3aDBNc3cyR0o4X0Q0Zmd6Uk05bGVnWVpobzBFalZxYUpiVTlacEY0MTVha1FES2xQSHRPUTZYRGRKbVFmUFhqbkNiLVIxdDhWdlZpWk5oeWxoSWZmWkprQVhCdjVwWW1TTQ?oc=5>

## HEADWINDS

### Visa Has Huge, Unusual Call Options Activity - Will a Rate Hike Spoil Christmas or Is V Stock Too Cheap?
- Summary: Unusual call options activity raises concerns about potential rate hike impact on Visa stock.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNQ0drYmRxM1l2QmxBT0IwSFpwOXRJNkh2T0NfbFVNeHVVUXVZQkhhZE8yaHFIdzVacFBPaE03LVJEYThZRXRocDN5YUxpd3IzZElxR2VGUkhtM2VXYTVseHRYeFhxV3hVWktxbEZBekZBVjVtU25RYWF0UUtXS0QzRC1CR2VlS2hYSml2WFM0dTNEeFR4UFB3Ung2dzA?oc=5>

### Visa (V) officer Ryan McInerney proposes selling 5,875 shares, matching his November sale.
- Summary: Officer Ryan McInerney proposes selling shares, potentially signaling negative outlook.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNUTJ6R3NXZ2NKQmtELUxacl9EaWFmaXg5M0hYVkpSdFVZSGozVk5QbmRpbVlfdHRMX2x3bFpwblBPT2tqMHQyOXFndWt4dGN6d0l0Yzl1WFd0aEI5akJwMDBVU3FmR1FQbDMwOUUtSUUtSnU5SnJRUXpoLWZtUGcwbkhxa095R3lUa0E?oc=5>

## CATALYSTS

### Visa Paid About $335 per Share to Buy Back $20.5 Billion of Its Stock Last Year. Would You Pay $400?
- Summary: Visa Paid About $335 per Share to Buy Back $20.5 Billion of Its Stock Last Year. Would You Pay $400?
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxOMUQ3UEh2ekRkV19vY3ZyX0t0ZHo5czVrSjlzSnpwS29oVzFpckZIZUltZC1nY3IxVGw4a0NxaWVucHZNcDVVejdEdXRJWHEwLTY0c2hUdFd2aFBERlNmOTlYdDFCeDJldlZ6VFBaem8yeXdTbXVuVEhCV3A5Zk1wTmlSb2s5QmdEQkFkMFphOXM3VVBmM1RJeE05V1J1a29ZT3BNWlRFNTlEd1BTUkdXRjMzTnJocEx3b3pQaUZqSEpmekRoN09VRTdtNkNsS3dTVGxaUl9hWnlQa01yc3dlVQ?oc=5>

### Visa (NYSE:V) Stock Picked Up by Analysts at Guggenheim
- Summary: Visa (NYSE:V) Stock Picked Up by Analysts at Guggenheim
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQSjZXRmt1Q21zVGxqblRmSVpCbWFRQlRNTDdLLVpReFFjcEF3TXR3bEg1dm5mMnliS0JmaVZ0UkppYkpsZEprcEV1MWY1aEhKNnBTRHZ5UWJFTzh2YndyMWlhTzdJQndCaWJQQm9Jd0VlMzVJeUJHZHZpNmdkajlkRnJVN0lSX1hVcmVBQ3RHRktRNGFDelZwT2hJb2ZzMnVQeTN2TDk3b3c1S2prVmctY1FwRlJaQQ?oc=5>

### Visa Inc. $V Stock: Caprock Group LLC Reduces Stake
- Summary: Visa Inc. $V Stock: Caprock Group LLC Reduces Stake
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOUUJVZ0M3cjl5eTY0S3lHUUZBNXVHMlF0WUdDQ0JsQ1E3dHJkWHgyb1VLNFNhRHB2b3JVUFhfQ1hWZ0xJNlRpWHBmLXRTV1lvLUtCTklyN0xad2NaZzZfY0dCTEg5UjZ0TDd6elNDdWgwSExabkYzR0FwX2lQbVl3bEQ1N2YtakU1N2tyMG8ySHR4MWpZTlFXeGZiSUdzaEQ0TFVCNlFTbkQ5MkxLOWc?oc=5>

### Visa Inc. $V Stock: Unisphere Establishment Cuts Stake
- Summary: Visa Inc. $V Stock: Unisphere Establishment Cuts Stake
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQSmc0VldVOUdLMEdrTGIzaE5FQzd4T25hQ3d3dUdYVENjUFdHNEJBSTcyY19kSGUyM2xGcV9VblFKamVoa2Rsb05tVVZBTVg1a3NVLU1hMTVPVFNyNTZlUVYzcGZ4VGNNWmFSN0xob3g3X0N4aG5FQjBPU2JicjAtR1p5bTlSU2xEZGNIa19IbEFERGh6NTktS1V2S0c1UkxzM05WUk5SRlV5eE40azdCRl93?oc=5>

### Visa Inc. $V Stock Purchased by Toronto Dominion Bank
- Summary: Visa Inc. $V Stock Purchased by Toronto Dominion Bank
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQVjdVTTNkdlhLYklHSjlGT19ubTAzUk9tMHZZell6aUt6WHh0MEJBdThsWjE4SzE1ZG5Lc1hpcV9WR0hhN0FsZkZQZTgwN0NQelA0SmNQeTBKMEpqYjBQZEN4SGc1eDVuejMxd0l6X1JjUjZMTnJsZ0pRMFBOaDR5X2tfXzlhZFlaeFZYOGJhSDl2TnlQTlJIOS0tb0RxU3Rqb0pIZVdESlpMNzlTbnRKZFh3?oc=5>

### Visa (V) Stock May Be 15% Undervalued After Swipe Fee Delay
- Summary: Visa’s stock may be undervalued due to a delay in swipe fee implementation, potentially affecting investor perception.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPNzRKVWJlZDl6aDM3dHFBQ05oanJ2QURnR25lUDh1RVdUZGlwTUR1OVU5SEd5bUFEU0pCVDg3NGZ2azRoUzRBOHEycWlZa1Ftam95NmMwWnE4S0J2cWY1ajd5SEJtM2tGTS1YcW90VjNtMlNTWlFSa3NPVEFXNExiRU9WSHNCNzIzb01YTQ?oc=5>

### Visa Inc. $V Stock Position Cut by Anomaly Capital Management LP
- Summary: Anomaly Capital reduced its Visa holdings, indicating a potential shift in investor sentiment.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPOFNhdTdFRjI4VWFLV1djV1J3NEJDdHVGQ3NxT1FjanI0SVJtYVduR3MzRGQ5OEZlVnE5TEFGV0d1SDNLVnN5LWdkQmpSMWpsTGdDWGwtc0l1eXMxNC1CSkVXRXVwR1ltTEhHeWJMcHhITXJlNTVwaDRkMWhMNHNOa043NVBvSVp3QmFIYVlnT1oxSi02ZTFtWTRjaTNVZzRURV9hbnlDcFFpU3dYT0VPYlAwLUI1U1dCUzdTZHRJRUg?oc=5>

### Visa awards to CEO $50M stock grant linked to stock performance (V:NYSE)
- Summary: CEO receives $50M performance‑linked stock grant.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOYV8wLUxVOEZjaXE5aGY4UjNnLW9ZNTRJUGtORl9OeEtxSm04dk5RbUp6SmUzUFJQbjFzNlBZdjl0VUxqQjVnYkxlN2w5NWxuUm5US0NJdzZGNlY4TUZRSTlaRmxSX09TTGJLLUtXWlVLUzlhWlpGWUZyV1lQc3VKeGc1cHRvYzduYmh5RFNpOHp5U2tTelJRSHdpUGxTd2dyMlE?oc=5>

### BioCatch tools protected more than 760 million users at Q3's end. Visa has completed its acquisition.
- Summary: Visa completes acquisition of BioCatch, expanding fraud‑prevention tools.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNdG1YLURBQUF1cmhoNGNOeXNvdEdFSGd1TnJXcHdUQURpbVN2Q3dBal9Zdlc4T24tMkZYYkM5NU1SN0ZUTnZXZGwwaV94SFRJQXl5NVcyc3NEYk1QdWNqTEhVM1BGNnlpMnQ4dkljUURmb0dnYmY1RW1Ra3NGRlhYM3I3U3JudkE4MnlpRmtR?oc=5>

### Visa is extending a decade-plus debit relationship with Arvest into credit processing.
- Summary: Visa extends long‑term partnership with Arvest into credit processing.
- Date: 2026-12-01 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNSDI0MHJNY1BPUkJCNDBfcGdSZlNfQ1lZSHItSnlJeU8zRTNtVVJqN3RHcU1ibWRmTk91QnlpMG5jMFRnMGpSeHhHa1NRVzlwb3NsS3Q0QlVuZ3dsZ2o3NDBUaWJLdl8wTDh4RGMxUG5ZOGtzSFhPUVFKN2FzU3pUTVJNemFHcXF1REhrYUxfT1pXTl84VXo5WVRSQXg?oc=5>

### Guggenheim initiated coverage on Visa
- Summary: Investment firm Guggenheim starts coverage on Visa.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxORHB5aWpQUlNsLUZCVTF1ZFprUGhtUjhwSzQtOGxLUGNrRDJRUlBXWEdTM1gyVkdISmJSS3dNcGc2aW0yTmFpbEwyNEk5VFBVUjhTc1FGOFRmc09XRlY2OUFiUDhBcXg1UjJTdUlyR1VSdVdFLXhFcHBUeThDY1gyOWhkQS1wcEE?oc=5>

### Visa Approves Performance Stock Award for CEO
- Summary: Visa approves performance‑linked stock award for CEO.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQeXhIejFMVG9jQzVfR0UxSGVBUEFmYW13NG5yeXByT0xxREdTcG13Y0thTVpPcElfR3ExYktseXRVRThUcE56Zlk3MVVpTUUyYTc4OGxwVTBBdTNYcHJPQjcwa1c4aUh4eFUwcEJxSXhMX25IeUZ3SEl3Slp5ZkMzdFJ0bEJXd2g0Y3poZ081NUJkNTZpMkstMGxueTl1dl8yUXNDaXNEMldFTXpESVluNUNBNjJVU0Z4YjR0dnc3MTJuZmdWSXc?oc=5>

## RISKS

### Is Visa Stock Increasing Your Market Risk?
- Summary: Analysis suggests Visa’s stock may add volatility to a portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5>

### Visa: The Market Finally Recognizes Its Strength (Rating Downgrade) (NYSE:V)
- Summary: Visa receives a rating downgrade, signaling potential market concerns about its performance.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVZxdjdndTdJYVJGRlBKMFNYZmlFcExERDRUeUF5cTc2MUN2a3JETk1iekxRQlZnMDBwVmZITUItd0FrbEFpTVA2SEhFMnNGZHhPcV9ZQ1NDZnVXa0tmWHdwMGxGb0psSkliYVl4QnN6eFp0MW01VDd1OXluX1FPRW9rMmtHWWpuYk9RT2pPV2pTNWdjT0hMWTdSRnB4dk0?oc=5>

### Visa finds 76% of Canadians changed how they shop over fraud concerns.
- Summary: High fraud concerns lead 76% of Canadians to alter shopping habits, indicating consumer trust issues.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQNkRnMDZBakZlWFdLUlgzTzIyTW5sN2Z0T2ktbTBOT005Zlk2UzRiaTR6NDNiT01sai1mYjlZZVNPcWZsV0g4cUkxT2l5YW9sV2lmdUZrdlNObVM3UkZkSldvX1N4cHJ1Yy1Pb0x3Q3RJMG5ueThRaUlpemUzaVJZN2s2ak1SS1ZsU2VtMTFscVQ5Ri1fRUpaaE9Ybkp0ZC1EQmV4R3FvUVhqRHMzTTRibndJZGR5OTg?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **35.17** | **22.61** | **24.74** | **13.20** | **808,525,824,000.00 USD** | **29.64** |
| MA | 35.49 | 87.26 | 25.61 | 14.00 | 588,610,142,208.00 USD | 22.37 |
| PYPL | 11.35 | 2.55 | 8.21 | 2.00 | 49,382,637,568.00 USD | -3.86 |
| AXP | 17.85 | 6.02 | N/A | 11.30 | 215,223,713,792.00 USD | -11.73 |

Peers fetched as_of: 2026-12-01; V reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxNREpMdm5CMEhycHdyNmRlcjE3TE5UTmRBX2FmbjFCU1dvN0VvN1ZhS3Z1cXp0Mmc2MkxLcTU1YUVvcGpuOWNkVTJqOXNFRUZFNThGNm9zMF9qUHQyRURZb0hfaV9XUTZEdmhJSTBtTzUtVHNOQmQ5Si1oVjN6UWV4Ul9wUVppeEVDTURBQm8tMzBRR2FQQzgyRlVn?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNV05NTjF6aFY0WEg3OXZHN0d6N1JJLTlqM1NHaS1YRTBINldyRFQxV19jNUdPVWRTdmpRcVF0YllNU1BXcXR3aDBNc3cyR0o4X0Q0Zmd6Uk05bGVnWVpobzBFalZxYUpiVTlacEY0MTVha1FES2xQSHRPUTZYRGRKbVFmUFhqbkNiLVIxdDhWdlZpWk5oeWxoSWZmWkprQVhCdjVwWW1TTQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNQ0drYmRxM1l2QmxBT0IwSFpwOXRJNkh2T0NfbFVNeHVVUXVZQkhhZE8yaHFIdzVacFBPaE03LVJEYThZRXRocDN5YUxpd3IzZElxR2VGUkhtM2VXYTVseHRYeFhxV3hVWktxbEZBekZBVjVtU25RYWF0UUtXS0QzRC1CR2VlS2hYSml2WFM0dTNEeFR4UFB3Ung2dzA?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNUTJ6R3NXZ2NKQmtELUxacl9EaWFmaXg5M0hYVkpSdFVZSGozVk5QbmRpbVlfdHRMX2x3bFpwblBPT2tqMHQyOXFndWt4dGN6d0l0Yzl1WFd0aEI5akJwMDBVU3FmR1FQbDMwOUUtSUUtSnU5SnJRUXpoLWZtUGcwbkhxa095R3lUa0E?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxOMUQ3UEh2ekRkV19vY3ZyX0t0ZHo5czVrSjlzSnpwS29oVzFpckZIZUltZC1nY3IxVGw4a0NxaWVucHZNcDVVejdEdXRJWHEwLTY0c2hUdFd2aFBERlNmOTlYdDFCeDJldlZ6VFBaem8yeXdTbXVuVEhCV3A5Zk1wTmlSb2s5QmdEQkFkMFphOXM3VVBmM1RJeE05V1J1a29ZT3BNWlRFNTlEd1BTUkdXRjMzTnJocEx3b3pQaUZqSEpmekRoN09VRTdtNkNsS3dTVGxaUl9hWnlQa01yc3dlVQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQSjZXRmt1Q21zVGxqblRmSVpCbWFRQlRNTDdLLVpReFFjcEF3TXR3bEg1dm5mMnliS0JmaVZ0UkppYkpsZEprcEV1MWY1aEhKNnBTRHZ5UWJFTzh2YndyMWlhTzdJQndCaWJQQm9Jd0VlMzVJeUJHZHZpNmdkajlkRnJVN0lSX1hVcmVBQ3RHRktRNGFDelZwT2hJb2ZzMnVQeTN2TDk3b3c1S2prVmctY1FwRlJaQQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOUUJVZ0M3cjl5eTY0S3lHUUZBNXVHMlF0WUdDQ0JsQ1E3dHJkWHgyb1VLNFNhRHB2b3JVUFhfQ1hWZ0xJNlRpWHBmLXRTV1lvLUtCTklyN0xad2NaZzZfY0dCTEg5UjZ0TDd6elNDdWgwSExabkYzR0FwX2lQbVl3bEQ1N2YtakU1N2tyMG8ySHR4MWpZTlFXeGZiSUdzaEQ0TFVCNlFTbkQ5MkxLOWc?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQSmc0VldVOUdLMEdrTGIzaE5FQzd4T25hQ3d3dUdYVENjUFdHNEJBSTcyY19kSGUyM2xGcV9VblFKamVoa2Rsb05tVVZBTVg1a3NVLU1hMTVPVFNyNTZlUVYzcGZ4VGNNWmFSN0xob3g3X0N4aG5FQjBPU2JicjAtR1p5bTlSU2xEZGNIa19IbEFERGh6NTktS1V2S0c1UkxzM05WUk5SRlV5eE40azdCRl93?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQVjdVTTNkdlhLYklHSjlGT19ubTAzUk9tMHZZell6aUt6WHh0MEJBdThsWjE4SzE1ZG5Lc1hpcV9WR0hhN0FsZkZQZTgwN0NQelA0SmNQeTBKMEpqYjBQZEN4SGc1eDVuejMxd0l6X1JjUjZMTnJsZ0pRMFBOaDR5X2tfXzlhZFlaeFZYOGJhSDl2TnlQTlJIOS0tb0RxU3Rqb0pIZVdESlpMNzlTbnRKZFh3?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPNzRKVWJlZDl6aDM3dHFBQ05oanJ2QURnR25lUDh1RVdUZGlwTUR1OVU5SEd5bUFEU0pCVDg3NGZ2azRoUzRBOHEycWlZa1Ftam95NmMwWnE4S0J2cWY1ajd5SEJtM2tGTS1YcW90VjNtMlNTWlFSa3NPVEFXNExiRU9WSHNCNzIzb01YTQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPOFNhdTdFRjI4VWFLV1djV1J3NEJDdHVGQ3NxT1FjanI0SVJtYVduR3MzRGQ5OEZlVnE5TEFGV0d1SDNLVnN5LWdkQmpSMWpsTGdDWGwtc0l1eXMxNC1CSkVXRXVwR1ltTEhHeWJMcHhITXJlNTVwaDRkMWhMNHNOa043NVBvSVp3QmFIYVlnT1oxSi02ZTFtWTRjaTNVZzRURV9hbnlDcFFpU3dYT0VPYlAwLUI1U1dCUzdTZHRJRUg?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOYV8wLUxVOEZjaXE5aGY4UjNnLW9ZNTRJUGtORl9OeEtxSm04dk5RbUp6SmUzUFJQbjFzNlBZdjl0VUxqQjVnYkxlN2w5NWxuUm5US0NJdzZGNlY4TUZRSTlaRmxSX09TTGJLLUtXWlVLUzlhWlpGWUZyV1lQc3VKeGc1cHRvYzduYmh5RFNpOHp5U2tTelJRSHdpUGxTd2dyMlE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNdG1YLURBQUF1cmhoNGNOeXNvdEdFSGd1TnJXcHdUQURpbVN2Q3dBal9Zdlc4T24tMkZYYkM5NU1SN0ZUTnZXZGwwaV94SFRJQXl5NVcyc3NEYk1QdWNqTEhVM1BGNnlpMnQ4dkljUURmb0dnYmY1RW1Ra3NGRlhYM3I3U3JudkE4MnlpRmtR?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNSDI0MHJNY1BPUkJCNDBfcGdSZlNfQ1lZSHItSnlJeU8zRTNtVVJqN3RHcU1ibWRmTk91QnlpMG5jMFRnMGpSeHhHa1NRVzlwb3NsS3Q0QlVuZ3dsZ2o3NDBUaWJLdl8wTDh4RGMxUG5ZOGtzSFhPUVFKN2FzU3pUTVJNemFHcXF1REhrYUxfT1pXTl84VXo5WVRSQXg?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxORHB5aWpQUlNsLUZCVTF1ZFprUGhtUjhwSzQtOGxLUGNrRDJRUlBXWEdTM1gyVkdISmJSS3dNcGc2aW0yTmFpbEwyNEk5VFBVUjhTc1FGOFRmc09XRlY2OUFiUDhBcXg1UjJTdUlyR1VSdVdFLXhFcHBUeThDY1gyOWhkQS1wcEE?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQeXhIejFMVG9jQzVfR0UxSGVBUEFmYW13NG5yeXByT0xxREdTcG13Y0thTVpPcElfR3ExYktseXRVRThUcE56Zlk3MVVpTUUyYTc4OGxwVTBBdTNYcHJPQjcwa1c4aUh4eFUwcEJxSXhMX25IeUZ3SEl3Slp5ZkMzdFJ0bEJXd2g0Y3poZ081NUJkNTZpMkstMGxueTl1dl8yUXNDaXNEMldFTXpESVluNUNBNjJVU0Z4YjR0dnc3MTJuZmdWSXc?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNb2RoR25icm1sZHA2RzhoMWVGRkJYUHY5bE9GSG5sRS1YajBrNmdJUHN1czNVa0E3LWxzbVRRb1VGZUU5Y2Z3V3pxd2VkeGVRYXBZOVQ2LWtDQUh3Tzd6M3VQSUZOTnRvWm9hNE5fQVVJU2VfbGM1cWhDR1dIdnRnYW5veGJyWjdycmRVN1dlcUpSOE16MjYwZkozcUNrVU9pWXFV?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVZxdjdndTdJYVJGRlBKMFNYZmlFcExERDRUeUF5cTc2MUN2a3JETk1iekxRQlZnMDBwVmZITUItd0FrbEFpTVA2SEhFMnNGZHhPcV9ZQ1NDZnVXa0tmWHdwMGxGb0psSkliYVl4QnN6eFp0MW01VDd1OXluX1FPRW9rMmtHWWpuYk9RT2pPV2pTNWdjT0hMWTdSRnB4dk0?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQNkRnMDZBakZlWFdLUlgzTzIyTW5sN2Z0T2ktbTBOT005Zlk2UzRiaTR6NDNiT01sai1mYjlZZVNPcWZsV0g4cUkxT2l5YW9sV2lmdUZrdlNObVM3UkZkSldvX1N4cHJ1Yy1Pb0x3Q3RJMG5ueThRaUlpemUzaVJZN2s2ak1SS1ZsU2VtMTFscVQ5Ri1fRUpaaE9Ybkp0ZC1EQmV4R3FvUVhqRHMzTTRibndJZGR5OTg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
