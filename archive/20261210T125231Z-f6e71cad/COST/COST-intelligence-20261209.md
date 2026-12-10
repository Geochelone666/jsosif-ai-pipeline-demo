# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T12:58:56.766848+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 5, 'ai': 12, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 13 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1081.2500 |
| Return 1D (%) | -0.4245 |
| Return 1W (%) | -0.8291 |
| Return 1M (%) | 4.2624 |
| Return YTD (%) | 29.6682 |
| Return 1Y (%) | 25.8589 |
| Annualized volatility (%) | 20.2341 |
| Beta vs SPY | -0.1721 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2425 |
| Downside deviation (rf=0, %) | 13.4300 |
| Sortino (rf=0) | 1.8719 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6746 |
| Correlation vs SPY | -0.1286 |
| Tracking error vs SPY (%) | 26.7756 |
| P/E (trailing) | 52.82 |
| P/B | 13.39 |
| EV/EBITDA | 32.99 |
| Revenue growth (%) | 11.10 |
| Forward P/E (estimate) | 43.03 |
| Gross margin (%) | 12.77 |
| Operating margin (%) | 3.80 |
| Return on equity (%) | 28.40 |
| Free cash flow yield (%) | 1.41 |
| MA50 | 1008.7571 |
| Close vs MA50 (%) | 7.1864 |
| MA200 | 957.1958 |
| Close vs MA200 (%) | 12.9602 |
| RSI (14, Wilder) | 58.4457 |
| MACD (12,26) | 22.7816 |
| MACD signal (9) | 27.1908 |
| MACD histogram | -4.4092 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1081.2500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4245 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.8291 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.2624 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.6682 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.8589 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.2341 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4300 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8719 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6746 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1286 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7756 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1721 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2425 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 43.0255 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7660 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7970 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 28.4020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4094 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 52.8212 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.4457 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.4092 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.1864 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 12.9602 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Q1 Preview: After a 25% Stock Rally, Retail Giant Faces High-Stakes Earnings Test
- Summary: Costco Q1 Preview: After a 25% Stock Rally, Retail Giant Faces High-Stakes Earnings Test
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPTXlsSXVacGQ3TThOazlPNTR4WjM2MnJwck5vZXpSMHd4eTBNYVNDalcwUG4yaVN0SFlBaDVRdHhvcmpwaldmWUxOX3VJX29MOFQ4UGIxSm14eFU4N1hHVWo1NkN0UmV4bEtLTmloUy0xbXBjX2VUZnh1ckpaeU1VTERENjNCZUZaY1dNZW1FZHBLRy10S0hTMlpXNEFiNWZ4QVhmMVVOQWhFdDNyckZicTRFdXpEdUY4Sk14X1dUTHdGdzg?oc=5>

### Costco Stock Is Gaining Friday: What's Going On?
- Summary: Costco Stock Is Gaining Friday: What's Going On?
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPZFZGSnJSMXE3S1NzRWJQNEMwd3NqZVkzSEpSVi1zMEtHRWc5VXAtQTZYTHZ0ZVJVZW51UzZVcUluM2xCcURzS2hlUlVpazNsNTNYR0ZTeUNkQlFwbXVtWC1WWnJFSU1hbFNZRGMwUVVnN1ItRURNMkVzUVk4T2FJbVRmbnh6aFVCekRoMjVkbngxLXYwOW9wRXVLTmV6a3JUTDNJMGtyMGF1Zw?oc=5>

### Costco Stock (COST) Loses Oppenheimer’s Top Pick Status Ahead of Q1 Earnings — Here’s Why
- Summary: Costco Stock (COST) Loses Oppenheimer’s Top Pick Status Ahead of Q1 Earnings — Here’s Why
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPV3llM09aZ0RDMm5qTEQtVXdQYS1EbVBkcGExSzF6a2FnV21DUzBPR1hLNlBsbGlBckpLTnk5TTVreE9CUERpdlBXQWl0SUtWNE82X3BtWFNkTkVXWU9GTUx3V0w1RzZkNHZ1eWVSeFFvMF9YdDZqVEJpWHIzVEF3ekhZN1hZZTJMTmhOSjk3Vk9IVFdOTHRUd3R5d01fQ0N5Nmt1TXc4R1JSNFlyVEdtWmp0SWpLOThNRkJHMXVlNA?oc=5>

### The Microsoft Outage Just Gave Costco Stock a Major Boost. Here’s Why COST Bulls Are Excited.
- Summary: A Microsoft outage caused a surge in Costco shares, boosting investor sentiment and driving a short‑term price rally.
- Date: 2026-12-06 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNRWROT1B4aFAzWmJEbXFfWmdCRWMxUmlxeFFyQ1VPcjFzbzg0aGhxNHVycmViODRkTFRuaGRyeW9uV0Y3MGlOSHd4eVE3U2V4R3N5bUNpejJMZUFub2dTZG4zckVVUFVDd2M5NDFySngxQjNhOGRpSU0wSFZXWVhJR005R29VRnlYT1ZpekRNSW5CYmFxakk1RXFYdUlkZWctN3R4ZC13WjBTSmw3dUJfM0RKUVZSLTVXY1c0dzFoeGxjWXlxYVd3V1BnNVVMYkE?oc=5>

### Bank of America Spots Major Advantage for Costco Stock
- Summary: Bank of America identifies a key advantage for Costco, implying positive outlook.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOMWlyUmRYLWJuTGg4cTRGY0ZNSTJFMzBUdHVyY1hUTTVyZ0xYdXMxNkdZTDRkV0hvNWRqM3E3cW0wRTVjY01fd2MxYUlkeFI5MWRxLUpmdjdCeUxsRC12UXhXNk1yUzRILWU4TGNQbnNfdTlDWUR0d3lZcGx6Y1J4MHFIN3ZVaDBJVlB0RVhIWFJWMkdjb1UzcHFQN0VzdUs1Y0R3NTF3VHJYOWhnQzF5RWNhbGE?oc=5>

### Costco's stock run follows a fee hike, new rules and strong sales
- Summary: Fee hike, new rules, and strong sales drive recent stock performance.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNbWctSTkwWnpfcWN6cERMY09RbDY1RnBrMlNnZWNqcENpS1hWc3k5ak9RT2VFVmE4T0l4THd5N3Z4SWtCNTZhWEt0Sl8zOUdJWWcxY3o2RGg4UHdmS0I4M0JzYTRmU2pYc3hvQVluNUszVVN4enNBMUZOSGJ1THRITFF4SjhuaEc0Vjhwem1vTWFfNW8?oc=5>

### Is Costco Stock a Buy Ahead of Q1 Earnings?
- Summary: Analyst suggests buying before Q1 earnings, implying potential upside.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxORnczQkhjWEJMbjBaeVZsYlQ5a29MWGtmYmVGMk9NNmFjZUNTZTdzbmsxeHZvNXlDY0Nhc2pSdkpsa2JidklwQzJDb3RaX3VYQS1za21aUWlIVEc1eGJEY2FkOVZfUjNCU3ZNY1VtLWI0a0dqNFlJekZiTHhWZ05iaHJhOG5QenYwYXlj?oc=5>

### Costco Stock Could Reach This Price by December 2027. But That's Not the Whole Story.
- Summary: Price target set for 2027, indicating long‑term upside.
- Date: 2026-12-06 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQNDNuN1lCLVNGYjA2WlZCR2RUMTVfX2VsTE5xZTZBeGlRVkZFY1hQSGVYRUFHaEdQZFo3T2p4aXhQMEFjaXk5UzRvaTZxVDdtcE93U1d0WjFHbDhMeEZxRS1XMmJlb2VVYkdhVnl4QWdCWDRsRGVOQ1NXU2lHc0d2OWNrSi14X1BESWZPc2RpS1NhbjNMS0NmRllnWmtRenM?oc=5>

### Ahead of Costco Earnings, Here’s What Barchart Options Data Says Could Come Next for COST Stock
- Summary: Options data analysis hints at possible price movement before earnings.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOclRmUUlWTTdkcjJMTlYwOU5URWNKZUY4ZUt6bWh3eFRwQVNQNEExYl85QTgtTFQtdUw5M2tWSWdqZS1uVVpUb09tWExibS1ib0ZwdFpkRHRyYWZoc2tVeFRULUI2cm9iRE9rN1NGMEdhdXd2YlpPRWpyS1ZkZzN5aC0tQlhBOWZtSHMySVBTZU9oUGhwMklPTWtrQmhVODRWcUg0blV1NA?oc=5>

### Prediction: Costco Will Beat the S&P 500 Again in 2027
- Summary: Forecast that Costco will outperform S&P 500 in 2027.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOMGRmOVdJM1V0LUI5VjkyR2NuRF9KRlRwNERtZVoxb0IyeGxIVHN6NEFFeFlzOXhtZEJwcFJOMGxoWDVuak5FZWxqSjZaZ2hoY21qN21kOURUUVNub1RqQk5Fa2RrQU9ZYnA2N2hQWEdwbUQ5TDM5ZkVXdHNPNGlwMjlydDE5ZG1iODZzamVobnFzS3FoWU1sOQ?oc=5>

## HEADWINDS

### Does Emergency Stockpiling Change The Bull Case For Costco Stock (COST)?
- Summary: Emergency stockpiling may alter the bullish outlook for Costco’s stock.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQOEFvMDIta25GMVRJbm5yYXROQS1WVkRNbmRvWTZ2OFFnRG9jdHlDQmpFa1ZweG5jNGxjTGQ0dXN4amM3a2RjazBXcFBuVmZCLTdtc3dLZGJYRkNsT1BjdkR1SFVPZHZ5aTF2TGVxRE5xdFlrM1NFbFc5NmFBdUtDYWVaOFo4LVU1eGpwNXFoSUV1eGU2ZnFlX2FMNWprc0F4TVRLay1TWE1pdHUwV0tBVWxvMXRkM0FlQWtZdkl6VC01OWMzRFJ4NFBHQUNBamhHMmllVmtOSDRneFFpVVHSAeMBQVVfeXFMTkxiZ0V2QXdpMjBJSlREVVlpdThRMFVPQWJUQ3FTd3ZrTDdRQ1Q2MlB0bENxN2xBRzNrSzZIWGgzYk1qbVFOOC1Wb0I0YzBUTGxRd1ZBVTctdGNncWh2MV9uclloMjFYVkdlelZZTWx6RS1pdHd5SFUtdVU4TUtnTjZQblVYT0Vwb0hQTHJGUnFWT3RkQWhvNG9ha0RSLTBMTFMtajROS2l0eDJETUNTZm9jM0x5cHFUb1R5cjd6ZDFVbk9laWVETzY5SGt4MU5hVlF0aFNzNnJ3QUlTLWtHN2dCa1E?oc=5>

## CATALYSTS

### Costco Stock Is Near a Record at 53 Times Earnings. Time to Take Profits Before Thursday?
- Summary: Costco Stock Is Near a Record at 53 Times Earnings. Time to Take Profits Before Thursday?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQbmNZQ3JzVlBKbS1fWWp5RkIwZ0hHNXpHZjYwbU50Z1RDaWZIOTFkNGVIc3VBNE9qSW5QMXlWLTY4ay1JSmZBLUxkc2JYN1I1SXVDOGN2NzhTQlFIeDB5bnltcmV4ZEE1NE5vQkdQdFVmdmFkVUNGUUJOYmtpemp1ZUlsSjJ0Zm5kYjNJQWZWZm9FbDhBZUNpYm83WHZfWWhYSnU5c3RNeWJ4Wm9icTNLV2hxZDdpczNJT190V0lTS09QNEtIbUtWcjFudw?oc=5>

### Costco At 52x Earnings. Last Time It Fell 21%
- Summary: Costco At 52x Earnings. Last Time It Fell 21%
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNNGdyWmgzLUV1QVlPcW9keTRsd0F6OGJiNzNVcGJNZTlRSzY2dXJGcXhuQ0loX09fMFJBZm4zd2Z2STNPdXJyLUcyLVozQ2xTbmJ5MmhlRG5KQmllalItWEpGU29PNVlHb2FKY0RFWTl2Z2ZEalNGa3N4djExRURTZjBlVURSVVUtb3RXT091WUJLX0tPQUJ4MVh0bm0wVW41QkZyWjE4MA?oc=5>

### Seeking Clues to Costco (COST) Q1 Earnings? A Peek Into Wall Street Projections for Key Metrics
- Summary: Wall Street projections for Q1 key metrics provide earnings insight.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOTGxhLUd4Y3hNMTFvRl84T1VjLUFxTFJ4SnpSSVFPdHVlN1FURDBnMTJrbkVIaXBvMmhyeUNXZFE2TVNNSkp0R3J0NHVjcGpSVVpGVEZQZFU3dlBSYlpOSHR1UXdxRXdDeEg0YWVZWk5jdUdhUG93c2tVenFYV2JTdXhPeXhTYkpEMi05QWpwN1BXQWlHeEljbFg4NDFhaWotdUtsRExJZlN6cTNmYmpR?oc=5>

### Costco Wholesale Could Swing $14.8 Billion After Earnings
- Summary: Earnings could trigger a $14.8B swing in stock price.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNN0xmMUczeGVyN19nWks5RkszTWtmQVhxRVdzdHRTaWc2eDBQOW9zWE5HLUU4VEg3Mk9SMDhHYlhUN1M5MFRiZm1GSy1vb0RJdnh5ZWtsUkVxQWxvMGl4SlJmNzNDQUstb012UUQ1aXpwTXRWVG92X05pUzJOM05fUEZJTFI0ZkhQN1ZVWGR1bHIyZC1kcW9KRHduNG5FOTcwX1ZwTFM5dzBuT05yZFY2THJR?oc=5>

### Dear Costco Stock Fans, Mark Your Calendars for December 10
- Summary: Costco will report earnings on December 10, a key event for investors.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPRm12MkdSNGd6XzhzYVlpaGRidV9CbzVWRWdCVUdkZDBuOTJfbWZCUTJ3b29GTUxvWEF2cFJkUVRDRTk0WTQ2MTN0bXBxaU9RZy1xTXdxenMtR3NvdEtKWFREZmhCME9naDRHcHU0RzBVb1ZYTDlFdmJYdFFiMmtwLVEzSFFFSmpoclFkbTFpR1NjTFFEcEFzVkF5YzJ5VmlBLW1YZA?oc=5>

## RISKS

### Costco stock analysis ahead of earnings: will it surge amid valuation concerns?
- Summary: Analysts debate whether Costco’s valuation will drive a surge before earnings.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPMWZ3R040QWxzT296MGg4YWRsN3BNZ3AxYWo5QWJxSlZoMWNVMzF2cE9IUU45UkROckRlbmdHZDc1c2RjOW9yZ05VR1BzTzc4WnU3NTdEWVdBeGpwLU5zSHl3ZjhLdnQyQnhudnVOd25JMGRKVEFqMEw5M1dpZllaZkRWY3pHWXQ5WlNfT0ktRHNZeWkzenhxZWFkNzVKU3Q0dWFseFNZY3NoQVcyc0NLR1pkMA?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **52.82** | **13.39** | **32.99** | **11.10** | **479,133,597,696.00 USD** | **25.86** |
| WMT | 47.99 | 9.98 | 23.44 | 5.20 | 999,469,285,376.00 USD | 10.62 |
| TGT | 16.14 | 4.23 | 10.42 | 7.10 | 77,767,516,160.00 USD | 89.86 |
| BJ | 19.90 | 5.36 | 15.19 | 17.50 | 12,916,638,720.00 USD | 13.19 |

Peers fetched as_of: 2026-12-09; COST reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-24
- Next expected earnings: 2026-12-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPTXlsSXVacGQ3TThOazlPNTR4WjM2MnJwck5vZXpSMHd4eTBNYVNDalcwUG4yaVN0SFlBaDVRdHhvcmpwaldmWUxOX3VJX29MOFQ4UGIxSm14eFU4N1hHVWo1NkN0UmV4bEtLTmloUy0xbXBjX2VUZnh1ckpaeU1VTERENjNCZUZaY1dNZW1FZHBLRy10S0hTMlpXNEFiNWZ4QVhmMVVOQWhFdDNyckZicTRFdXpEdUY4Sk14X1dUTHdGdzg?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPZFZGSnJSMXE3S1NzRWJQNEMwd3NqZVkzSEpSVi1zMEtHRWc5VXAtQTZYTHZ0ZVJVZW51UzZVcUluM2xCcURzS2hlUlVpazNsNTNYR0ZTeUNkQlFwbXVtWC1WWnJFSU1hbFNZRGMwUVVnN1ItRURNMkVzUVk4T2FJbVRmbnh6aFVCekRoMjVkbngxLXYwOW9wRXVLTmV6a3JUTDNJMGtyMGF1Zw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPV3llM09aZ0RDMm5qTEQtVXdQYS1EbVBkcGExSzF6a2FnV21DUzBPR1hLNlBsbGlBckpLTnk5TTVreE9CUERpdlBXQWl0SUtWNE82X3BtWFNkTkVXWU9GTUx3V0w1RzZkNHZ1eWVSeFFvMF9YdDZqVEJpWHIzVEF3ekhZN1hZZTJMTmhOSjk3Vk9IVFdOTHRUd3R5d01fQ0N5Nmt1TXc4R1JSNFlyVEdtWmp0SWpLOThNRkJHMXVlNA?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNRWROT1B4aFAzWmJEbXFfWmdCRWMxUmlxeFFyQ1VPcjFzbzg0aGhxNHVycmViODRkTFRuaGRyeW9uV0Y3MGlOSHd4eVE3U2V4R3N5bUNpejJMZUFub2dTZG4zckVVUFVDd2M5NDFySngxQjNhOGRpSU0wSFZXWVhJR005R29VRnlYT1ZpekRNSW5CYmFxakk1RXFYdUlkZWctN3R4ZC13WjBTSmw3dUJfM0RKUVZSLTVXY1c0dzFoeGxjWXlxYVd3V1BnNVVMYkE?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOMWlyUmRYLWJuTGg4cTRGY0ZNSTJFMzBUdHVyY1hUTTVyZ0xYdXMxNkdZTDRkV0hvNWRqM3E3cW0wRTVjY01fd2MxYUlkeFI5MWRxLUpmdjdCeUxsRC12UXhXNk1yUzRILWU4TGNQbnNfdTlDWUR0d3lZcGx6Y1J4MHFIN3ZVaDBJVlB0RVhIWFJWMkdjb1UzcHFQN0VzdUs1Y0R3NTF3VHJYOWhnQzF5RWNhbGE?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNbWctSTkwWnpfcWN6cERMY09RbDY1RnBrMlNnZWNqcENpS1hWc3k5ak9RT2VFVmE4T0l4THd5N3Z4SWtCNTZhWEt0Sl8zOUdJWWcxY3o2RGg4UHdmS0I4M0JzYTRmU2pYc3hvQVluNUszVVN4enNBMUZOSGJ1THRITFF4SjhuaEc0Vjhwem1vTWFfNW8?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxORnczQkhjWEJMbjBaeVZsYlQ5a29MWGtmYmVGMk9NNmFjZUNTZTdzbmsxeHZvNXlDY0Nhc2pSdkpsa2JidklwQzJDb3RaX3VYQS1za21aUWlIVEc1eGJEY2FkOVZfUjNCU3ZNY1VtLWI0a0dqNFlJekZiTHhWZ05iaHJhOG5QenYwYXlj?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOVUI2R1hTc19jekxQSmthcmFCRHlkSlZTMVR1NUtKRXhaMjNHMVZwRFptLVBWYlFyZXJnTVpVcVd6T2RONFFrTXRnamRsSnU0V3BpTV9WcmZ6RlRfeHdhQnZKb3AyOG1wUDV3cXA2MXNNTzhucVBtUEoxY2tJbVFXS0FSbXZKck9iRk5pZDZ2YlBnWmlw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQNDNuN1lCLVNGYjA2WlZCR2RUMTVfX2VsTE5xZTZBeGlRVkZFY1hQSGVYRUFHaEdQZFo3T2p4aXhQMEFjaXk5UzRvaTZxVDdtcE93U1d0WjFHbDhMeEZxRS1XMmJlb2VVYkdhVnl4QWdCWDRsRGVOQ1NXU2lHc0d2OWNrSi14X1BESWZPc2RpS1NhbjNMS0NmRllnWmtRenM?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQRnFKRlFDbHA5Umd1ZlFSU05RSGdsbllKMDJiTlduNm5TSnlxbkU1VzhiYjdXeTVod0haRkd0Vjl5dTFRaUlncEZHekdESjFuT2VBelI5SGdWM0RyaTZoRUVDaVhUTld2Nm55OExyWUgwZ2F3eUVZRlVKTS1mdGJTdVhVdDJXU0NzakhUR09jVXV1ZENuRmNYVHJuWDFtcS1jYzQ2Wk96NzdpNTBZMFhIQXMxTHdJbkxuZ0oxcGxJRUxvb014?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOclRmUUlWTTdkcjJMTlYwOU5URWNKZUY4ZUt6bWh3eFRwQVNQNEExYl85QTgtTFQtdUw5M2tWSWdqZS1uVVpUb09tWExibS1ib0ZwdFpkRHRyYWZoc2tVeFRULUI2cm9iRE9rN1NGMEdhdXd2YlpPRWpyS1ZkZzN5aC0tQlhBOWZtSHMySVBTZU9oUGhwMklPTWtrQmhVODRWcUg0blV1NA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOMGRmOVdJM1V0LUI5VjkyR2NuRF9KRlRwNERtZVoxb0IyeGxIVHN6NEFFeFlzOXhtZEJwcFJOMGxoWDVuak5FZWxqSjZaZ2hoY21qN21kOURUUVNub1RqQk5Fa2RrQU9ZYnA2N2hQWEdwbUQ5TDM5ZkVXdHNPNGlwMjlydDE5ZG1iODZzamVobnFzS3FoWU1sOQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNN2dWaWVPeU5lU0JxY3NWdnRPdUttS1FKZWVYUjFsUkxTZ0U1VndWeVZEcFRZQXlMN0hqamdHV1FDLXk0dER4Z1A4X245TFcxUHAyMURxakM5ZnF5TmY4andHR2hxaVdWcE9UNFdrT2hGMk00UnROX0NyandVaXI1UEVPeFFBMXRkM3l3NWFpUnh3TDRMcW4wNE1lS0lTUFV0R2c?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQOEFvMDIta25GMVRJbm5yYXROQS1WVkRNbmRvWTZ2OFFnRG9jdHlDQmpFa1ZweG5jNGxjTGQ0dXN4amM3a2RjazBXcFBuVmZCLTdtc3dLZGJYRkNsT1BjdkR1SFVPZHZ5aTF2TGVxRE5xdFlrM1NFbFc5NmFBdUtDYWVaOFo4LVU1eGpwNXFoSUV1eGU2ZnFlX2FMNWprc0F4TVRLay1TWE1pdHUwV0tBVWxvMXRkM0FlQWtZdkl6VC01OWMzRFJ4NFBHQUNBamhHMmllVmtOSDRneFFpVVHSAeMBQVVfeXFMTkxiZ0V2QXdpMjBJSlREVVlpdThRMFVPQWJUQ3FTd3ZrTDdRQ1Q2MlB0bENxN2xBRzNrSzZIWGgzYk1qbVFOOC1Wb0I0YzBUTGxRd1ZBVTctdGNncWh2MV9uclloMjFYVkdlelZZTWx6RS1pdHd5SFUtdVU4TUtnTjZQblVYT0Vwb0hQTHJGUnFWT3RkQWhvNG9ha0RSLTBMTFMtajROS2l0eDJETUNTZm9jM0x5cHFUb1R5cjd6ZDFVbk9laWVETzY5SGt4MU5hVlF0aFNzNnJ3QUlTLWtHN2dCa1E?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQbmNZQ3JzVlBKbS1fWWp5RkIwZ0hHNXpHZjYwbU50Z1RDaWZIOTFkNGVIc3VBNE9qSW5QMXlWLTY4ay1JSmZBLUxkc2JYN1I1SXVDOGN2NzhTQlFIeDB5bnltcmV4ZEE1NE5vQkdQdFVmdmFkVUNGUUJOYmtpemp1ZUlsSjJ0Zm5kYjNJQWZWZm9FbDhBZUNpYm83WHZfWWhYSnU5c3RNeWJ4Wm9icTNLV2hxZDdpczNJT190V0lTS09QNEtIbUtWcjFudw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNNGdyWmgzLUV1QVlPcW9keTRsd0F6OGJiNzNVcGJNZTlRSzY2dXJGcXhuQ0loX09fMFJBZm4zd2Z2STNPdXJyLUcyLVozQ2xTbmJ5MmhlRG5KQmllalItWEpGU29PNVlHb2FKY0RFWTl2Z2ZEalNGa3N4djExRURTZjBlVURSVVUtb3RXT091WUJLX0tPQUJ4MVh0bm0wVW41QkZyWjE4MA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOTGxhLUd4Y3hNMTFvRl84T1VjLUFxTFJ4SnpSSVFPdHVlN1FURDBnMTJrbkVIaXBvMmhyeUNXZFE2TVNNSkp0R3J0NHVjcGpSVVpGVEZQZFU3dlBSYlpOSHR1UXdxRXdDeEg0YWVZWk5jdUdhUG93c2tVenFYV2JTdXhPeXhTYkpEMi05QWpwN1BXQWlHeEljbFg4NDFhaWotdUtsRExJZlN6cTNmYmpR?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNN0xmMUczeGVyN19nWks5RkszTWtmQVhxRVdzdHRTaWc2eDBQOW9zWE5HLUU4VEg3Mk9SMDhHYlhUN1M5MFRiZm1GSy1vb0RJdnh5ZWtsUkVxQWxvMGl4SlJmNzNDQUstb012UUQ1aXpwTXRWVG92X05pUzJOM05fUEZJTFI0ZkhQN1ZVWGR1bHIyZC1kcW9KRHduNG5FOTcwX1ZwTFM5dzBuT05yZFY2THJR?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPRm12MkdSNGd6XzhzYVlpaGRidV9CbzVWRWdCVUdkZDBuOTJfbWZCUTJ3b29GTUxvWEF2cFJkUVRDRTk0WTQ2MTN0bXBxaU9RZy1xTXdxenMtR3NvdEtKWFREZmhCME9naDRHcHU0RzBVb1ZYTDlFdmJYdFFiMmtwLVEzSFFFSmpoclFkbTFpR1NjTFFEcEFzVkF5YzJ5VmlBLW1YZA?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPMWZ3R040QWxzT296MGg4YWRsN3BNZ3AxYWo5QWJxSlZoMWNVMzF2cE9IUU45UkROckRlbmdHZDc1c2RjOW9yZ05VR1BzTzc4WnU3NTdEWVdBeGpwLU5zSHl3ZjhLdnQyQnhudnVOd25JMGRKVEFqMEw5M1dpZllaZkRWY3pHWXQ5WlNfT0ktRHNZeWkzenhxZWFkNzVKU3Q0dWFseFNZY3NoQVcyc0NLR1pkMA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
