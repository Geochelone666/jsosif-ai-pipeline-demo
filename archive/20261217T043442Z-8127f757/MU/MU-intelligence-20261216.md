# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:49:40.353521+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 4, 'ai': 14, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 11 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 28.0%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 801.7900 |
| Return 1D (%) | 7.8748 |
| Return 1W (%) | 8.4849 |
| Return 1M (%) | 11.5115 |
| Return YTD (%) | 181.1311 |
| Return 1Y (%) | 245.2327 |
| Annualized volatility (%) | 89.2097 |
| Beta vs SPY | 3.4117 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.8372 |
| Downside deviation (rf=0, %) | 55.0000 |
| Sortino (rf=0) | 2.9799 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5925 |
| Tracking error vs SPY (%) | 80.9976 |
| P/E (trailing) | 9.95 |
| P/B | 6.55 |
| EV/EBITDA | 7.98 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.93 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.20 |
| MA50 | 800.9826 |
| Close vs MA50 (%) | 0.1008 |
| MA200 | 797.9211 |
| Close vs MA200 (%) | 0.4849 |
| RSI (14, Wilder) | 55.7160 |
| MACD (12,26) | -7.7697 |
| MACD signal (9) | -25.4478 |
| MACD histogram | 17.6780 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 801.7900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 7.8748 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.4849 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.5115 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 181.1311 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 245.2327 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.2097 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.0000 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.9799 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5925 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9976 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4117 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.8372 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.9348 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2023 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.9515 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.7160 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 17.6780 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.1008 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.4849 -> Slightly above the moving-average trend level.

## TAILWINDS

### Micron Technology climbs 6% alongside expanded Apple memory deal (MU)
- Summary: Micron Technology climbs 6% alongside expanded Apple memory deal (MU)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOOGc2eWFIU29STlBHSU9IdGV4UV9OYVd3bHN4M3VjUzhNSXMzbmswaW5wZU5wU2xKYlBRXzF0NFVUQ19mbmdCc1dCVTNyYlQ4cXdDUWRHSzh1RTgyMFNMeEVadDRLeTExeWJiQlNJNjZ2MHV5ejhsdkI5QW9PRlV6Y1Z1clV4OG5HVU5IMWJxRmZtUVA4UXBfaWRQeVpZODlJV1pPbXkzWS05VjRhMWc?oc=5>

### Micron Technology Stock Is Gaining Tuesday: What's Going On?
- Summary: Micron Technology Stock Is Gaining Tuesday: What's Going On?
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOZFF3Z1pRZEdtSlNIcVgwQ2tOdXY4dmZBSzFFc0l3aDdsQnYyMlNpZk1Pb0NhVDBRYTBUemdBbVJMSUliV1dhNjhsRGp3ZlZjank3UnJ3b0NOaDVRNmMtemZ1MEtzbVoxZmltMmt4clE0NFFIZXZWN2dJQUpVeUxOMU4xbzNnX2R1S2JhQjB4ajRESF9KUWlvVF9PLTZ0NFppaU53cHZiRnZDNG5ra3Bz?oc=5>

### Micron Technology Inc (MU) Stock Up 7.9% and Still Undervalued -- GF Score: 98/100
- Summary: Micron Technology Inc (MU) Stock Up 7.9% and Still Undervalued -- GF Score: 98/100
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPTHk2VURQWFlGT2hrdkl0UFg5UVBjeUJyOEZvOFdrRXhLSHM3VU5uaGRjN2NyVlg1S0VxZUdLNDFHbFVTeUhCZGdsWGpRWkU5bUlibWRQcjJmbkZ2bzA2TkZpdVpkbV9lWFRjN3U3c2gyMDhlRjRJQWZoQWRicVB6dTVyZG1teWpORGZndzBuYkRBSTdpSk8xdU9VTzlONE5adHZjbXlvSzJzcC1FTmpnZFlB?oc=5>

### Ross Gerber Calls Micron Stock 'Opportunity of the Next Decade': Here’s Why
- Summary: Analyst Ross Gerber labels Micron a long-term opportunity, supporting a positive investment thesis.
- Date: 2026-12-14 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxNMDk3VF9CVklQWFYzVjBkaVhNbXctdXZKX1ljQ2VHdkZRS21DeUJWY1VSSXRsQ3c1NUstYkZoakc2WHBRYlpFbEFsdV9pT3VadE9kWjdrckpqLU41TlI0OTNNeTkyZ20zQVFtZFQyeHA4UmhwYlAxY1Q2bFpJaHpRaHhib0tkRHhlT3FxSzhuSTlHMnZjRTQ0QTlKdEd4Y285TzZDOS1sazFtVWZMU3QxS3BBLUo2Zl80U3kxSmVWZC0tZS1zbkx1V0I3UUh1VUt5dXc?oc=5>

### Micron stock surges on expanded deal with Apple ahead of highly anticipated earnings
- Summary: Micron expands partnership with Apple, boosting investor confidence and stock price ahead of earnings.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxPUFpDZVJ1NkIzaEduR3lReUpxWndLZXQwNi01NWlGRHJSZkJZNHFaQlhUdFBwRUYtVlFNSm8zV3RRNktBSmFoLS0wR1lpRWpfU3JpOUl3MFVFTFlWSzZ6RlpwNy1pT3NOM3dxdXRCZ3pLdnFhNDFMbHotMHNYSTRSdXdmcS1HQlpkcm5vS1dvRHMyU1NrX043akdWdEdSeVhmb3FpMXJrZk5VRDFKS09laWpSNC1tVUdudU4wRVJYOXR0azlTMklBQXN2Tm9VU1puLUFqNDhWcjlFNHNfRmhZRkFn?oc=5>

### Micron Reports Earnings Thursday Afternoon. 3 Things That Could Send the Stock Soaring.
- Summary: Micron releases earnings, highlighting factors that could boost stock price.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOd0ljNnRYZFkwV2VKUHBEb0ZOYjBUUmx2ZlBhVmpXOEdlbmFfdkNIMWIzUnZ2R0Y3N0tBUmVIX2V5a2o4UjB1Z2xPU3lDN1RaZHh6cVNDYll6UUZoM25iQ3FreVJnUm1TVzBsWkRhcU9ubXBtUUh6enl6cTJSRHJPQU5UZXRHUTFKR2dOR1M3elBTVS1vVE9tVEg5SkpjU0c2LWxMZGR4ZDNsRFU?oc=5>

### Apple Commits $8.5 Billion to Micron Memory Running Past 2030. The Bear Case Needed Prices to Fall in 2028
- Summary: Apple invests $8.5B in Micron memory, extending supply through 2030.
- Date: 2026-12-16 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNNjhOVDNUSWZkc2YzQlg4YzJWY1JXcno2SFpoUFdfaTJtZEFDYkFEZmtqWmdTRTl0WnQxbzZmRTFXRUQ2MmtHQUt0WVFBWEtBWTR4bkRMdWRlMUNVVFlVZUQ2NkY5UHg1WlI0ZGxJdlFwUFhBVUVOOFZwLXJJM0dPZ3BqbF85bUZOVnJZc3hWUmZoLWp4?oc=5>

### ‘Lock In Committed Supply of a Critical Component,’ Says Dan Ives. Micron Just Jumped 8% on an $8.5 Billion Memory Deal With Apple
- Summary: Micron's stock rises 8% after confirming $8.5B Apple memory deal.
- Date: 2026-12-16 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNSUFYUDFVNXdhclg3c2J3M0JCZThER2VGX2ZEZGVJcGRveEE1RXotRmE4ZUtqbnBCYnNtWHFxU1AtTXNXa0FOa3FmUVZCQWJPSVpnelB4TF9zaEtweHMyZFNNQm9jRk9ZbU42Mmg5bnBENXhjWG5xTFhnZ0xlaHY5ZGVFZTNacXFtQkNBRy04RzRBbEtIbDJWemlpeFlQOEZzT2NJ?oc=5>

### Micron, Apple Strike $8.5B US-Made Memory Deal, With Production Set For 2028 — MU Stock Surges
- Summary: Micron and Apple finalize $8.5B US memory deal, boosting stock.
- Date: 2026-12-16 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOc3hxM2Q5bS01cGRyOF82VGNqZXR2eFpZcU5ic1E0RUlkYW1ibHVMYk1jRS1SVkEyX2l0TTN0Q3ZzVmRvRUdfSXhMLWlwOGd3RjFMRGlwVVdUdFBNbGl2N21tT1kzS2ZwS3RSN2R3dXp0bHJCMlZPbVQ4STV6MWd4M0toNGlaQTNJR0hUX1dkZ053NXc?oc=5>

### Why Micron Stock Popped Again on Tuesday
- Summary: Micron shares surged again due to recent positive developments.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTE5LNUhlX04wcE5ydFRKWUVISEVCMEp2SHMxTmlkbjVDaVYyRU44SFZTQkpZU3Q0anBiNlZCaGtQZzMyRjFBdE5ycUxQbm05RkQzVlh4ZWJsMzAwVDE4bTdOelNMY0h0Sk9SQkVBZl83bHlTdUVTaGR5OQ?oc=5>

## HEADWINDS

### Why Are Micron Technology Analysts Slashing Price Targets Ahead of Q1 Earnings?
- Summary: Analysts cut price targets for Micron ahead of Q1 earnings, indicating potential downside pressure.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6AFBVV95cUxQQ2Y5SS1keHBFRENaNzUyNXY3UHlCeVVzcE1vVklPQ2dNanNwOGhwbGdNNkxoV1NhaWdyWDVWYnBaYUFjZHEzdjhyNEpEdHRxbmVFWTlWVERxZndsQm16RGRQTWUyekFqcTVHNG1vNnl3STloT2ljWldGSmVoZGltNUNVMGptWUNoNElrZ2lrS1hjb2RHbmpyWW1aaDlJNVNROTdqdUZYY0Utd0lBell3dmJ1ZmgzUG45bVN2MWpoTXdXVHgzUlpYVjdzT0VveG9ockxMaENmQkNsT2ljYmNiT21KbW56Q2RS?oc=5>

### Micron’s memory pricing power faces next test as Q1 earnings approach (MU)
- Summary: Micron's pricing power is under scrutiny ahead of Q1 earnings, potentially impacting revenue forecasts.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOdUtmQUZfZVdYaVl0Yko3U0hMMTdwZUoyalItaUw4QTMzUnlkb1RwcGxhZ1cta1lqa0g1bXZMTjFSM2JiV3F6aUtZa2JCX1NLRUQ2SkUxaG5DMFJEOVhNekhWQndBYXk3RjNOR1F2Q1h1amJ6aWF1WDhvbmJoNmdXWWMtQW9IbEZKY1hqQ0lHMWVBdUhJeUdWU3BSeWdNaDAxZ3F3d0gyOUpYVnc?oc=5>

## CATALYSTS

### Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5>

### Micron Likely to Beat Q1 Earnings Estimates: How to Play MU Stock?
- Summary: Expected earnings beat could lift stock and improve outlook.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPNnBsaTk1aUhOdFU0eVRYSVBsNzIzZFNWWGhsRk5adkxNdW9fdDhaeHVSNXFsRG5Va2Q4bmZPUV90NFF4NjFvenpRbDdONjlrRFVlRTk1RER5elhrZDdLVnpGYkNKbWczdDVOZnNiWm9GR3EteldBcDlEMkw2bzRqY0ZCRTZMSXJjajVFOHFZTndxUTVKMWRENV9SYw?oc=5>

### Micron Reports on Thursday. History Says What Sandisk Stock Usually Does the Day After.
- Summary: Micron releases earnings report, potentially influencing market reaction.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPSzladlRaN1AzUzBkVDBkUzQ4eW5lZldNYUJES1pPU18tbXJPbEpyLXJvcTZGcmFPSUNsUXBLb2xxdzZKdzdiejRRUFJ6bzhITnJ4M0hlQnNLU0lsV0VRYW5wNkMtbWdTY0pvM1hLVlBjV21GTUF6NGdvUUZKd25KVGJqZHpsVkRSbUxvNGtGWEROanVWb29oRUZuUmowdHVlTmliOW9hTWFRY1o1WU9jMjNJa2dybGFkMmFNVElQSE5PcWpnWnJB?oc=5>

### Micron Stock Jumps On $8.5 Billion Apple Supply Deal
- Summary: Micron secured an $8.5B supply agreement with Apple, boosting demand for memory products.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOSTVxVjNoZWt1ampwT1lnU2RoYTJIbGw3RXBEZWpyRHhjcXlpVzNUcHNaRFNzTVhMeDNXSmlGSU9IT3V3dmRHR0pIbUwwVUFOa0Z4WDlaTE9GYTc1ckxXaFR5aFgxdmxMNFB4V2UwQktvSFhtblVoMnFtLXhrcVQ4T25aX3UxT0ljSExZSjZDYVAtQjQ?oc=5>

### Apple Commits $8.5 Billion to Micron Memory, Yet MU Stock Still Trades at Just 4 Times Forward Earnings
- Summary: Apple's $8.5B memory deal boosts Micron's revenue prospects, though stock remains modestly valued.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOckE5SWduUVZCcVRFX1RpZzBMem1uejlBU19BYTYyQUQ5XzBUeHdSWFk5b2MxRVZwdW9IdmFlam1RWWtwNzRHUnkzUzI5ZE45a1QtWmloLW14c0NBZXoyM1hPaVNwUG95N21vZ1ZJMlZManRKRmlrN2NJWWpmOEVjQ0dLd085UU45WHRZMWEzRlJJenRSN2g5dVY4NkxGVEVSc1hhMFd2c2kwLUhmWXZmY0FBQnVrMGdZRERYazVyb0duWmJ0ZGd1OXA0OXk4X3RqNHZPTlVxaGpYYWJtVUE?oc=5>

### Micron Lands $8.5 Billion Deal With Apple a Day Before Earnings. Is the Stock a Buy?
- Summary: Micron secures $8.5B Apple deal, signaling strong demand and potential upside before earnings release.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNbjQwTmZiM2pYVXRZdV9IalNuWXh0R0I5b2FCeGEweEVRM2tHWlJkbXpoMU1UVENMSkF5RmhGb2cxOGdMWlZNbzh1VkI5ZUI4djhCakxURDRlVmVfUXZTVHhBaHloc3Blcy1McmpYMmhCMnBpeXBwUllsbTdJSjM3aDdSYWhLdHFyZ1p4YmQxYzZnZXRjazgwai1LS3Raa2tBWDdHTTFmSFBXM1VqRkFUWVpuR0RFeXRvMHdqN29uQl8tcnZQdXc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **9.95** | **6.55** | **7.98** | **379.30** | **909,978,894,336.00 USD** | **245.23** |
| WDC | 11.09 | 13.91 | 20.56 | 55.50 | 130,189,623,296.00 USD | 99.54 |
| STX | 29.76 | 37.76 | 22.45 | 61.00 | 130,289,696,768.00 USD | 98.14 |
| NXPI | 19.79 | 5.27 | 13.20 | 19.30 | 63,683,710,976.00 USD | 11.86 |

Peers fetched as_of: 2026-12-16; MU reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-09
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 28,243,000,000.00 USD; period 2026-02-27/2026-05-28; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirgFBVV95cUxOOGc2eWFIU29STlBHSU9IdGV4UV9OYVd3bHN4M3VjUzhNSXMzbmswaW5wZU5wU2xKYlBRXzF0NFVUQ19mbmdCc1dCVTNyYlQ4cXdDUWRHSzh1RTgyMFNMeEVadDRLeTExeWJiQlNJNjZ2MHV5ejhsdkI5QW9PRlV6Y1Z1clV4OG5HVU5IMWJxRmZtUVA4UXBfaWRQeVpZODlJV1pPbXkzWS05VjRhMWc?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOZFF3Z1pRZEdtSlNIcVgwQ2tOdXY4dmZBSzFFc0l3aDdsQnYyMlNpZk1Pb0NhVDBRYTBUemdBbVJMSUliV1dhNjhsRGp3ZlZjank3UnJ3b0NOaDVRNmMtemZ1MEtzbVoxZmltMmt4clE0NFFIZXZWN2dJQUpVeUxOMU4xbzNnX2R1S2JhQjB4ajRESF9KUWlvVF9PLTZ0NFppaU53cHZiRnZDNG5ra3Bz?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPTHk2VURQWFlGT2hrdkl0UFg5UVBjeUJyOEZvOFdrRXhLSHM3VU5uaGRjN2NyVlg1S0VxZUdLNDFHbFVTeUhCZGdsWGpRWkU5bUlibWRQcjJmbkZ2bzA2TkZpdVpkbV9lWFRjN3U3c2gyMDhlRjRJQWZoQWRicVB6dTVyZG1teWpORGZndzBuYkRBSTdpSk8xdU9VTzlONE5adHZjbXlvSzJzcC1FTmpnZFlB?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxNMDk3VF9CVklQWFYzVjBkaVhNbXctdXZKX1ljQ2VHdkZRS21DeUJWY1VSSXRsQ3c1NUstYkZoakc2WHBRYlpFbEFsdV9pT3VadE9kWjdrckpqLU41TlI0OTNNeTkyZ20zQVFtZFQyeHA4UmhwYlAxY1Q2bFpJaHpRaHhib0tkRHhlT3FxSzhuSTlHMnZjRTQ0QTlKdEd4Y285TzZDOS1sazFtVWZMU3QxS3BBLUo2Zl80U3kxSmVWZC0tZS1zbkx1V0I3UUh1VUt5dXc?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxPUFpDZVJ1NkIzaEduR3lReUpxWndLZXQwNi01NWlGRHJSZkJZNHFaQlhUdFBwRUYtVlFNSm8zV3RRNktBSmFoLS0wR1lpRWpfU3JpOUl3MFVFTFlWSzZ6RlpwNy1pT3NOM3dxdXRCZ3pLdnFhNDFMbHotMHNYSTRSdXdmcS1HQlpkcm5vS1dvRHMyU1NrX043akdWdEdSeVhmb3FpMXJrZk5VRDFKS09laWpSNC1tVUdudU4wRVJYOXR0azlTMklBQXN2Tm9VU1puLUFqNDhWcjlFNHNfRmhZRkFn?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOd0ljNnRYZFkwV2VKUHBEb0ZOYjBUUmx2ZlBhVmpXOEdlbmFfdkNIMWIzUnZ2R0Y3N0tBUmVIX2V5a2o4UjB1Z2xPU3lDN1RaZHh6cVNDYll6UUZoM25iQ3FreVJnUm1TVzBsWkRhcU9ubXBtUUh6enl6cTJSRHJPQU5UZXRHUTFKR2dOR1M3elBTVS1vVE9tVEg5SkpjU0c2LWxMZGR4ZDNsRFU?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNNjhOVDNUSWZkc2YzQlg4YzJWY1JXcno2SFpoUFdfaTJtZEFDYkFEZmtqWmdTRTl0WnQxbzZmRTFXRUQ2MmtHQUt0WVFBWEtBWTR4bkRMdWRlMUNVVFlVZUQ2NkY5UHg1WlI0ZGxJdlFwUFhBVUVOOFZwLXJJM0dPZ3BqbF85bUZOVnJZc3hWUmZoLWp4?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNSUFYUDFVNXdhclg3c2J3M0JCZThER2VGX2ZEZGVJcGRveEE1RXotRmE4ZUtqbnBCYnNtWHFxU1AtTXNXa0FOa3FmUVZCQWJPSVpnelB4TF9zaEtweHMyZFNNQm9jRk9ZbU42Mmg5bnBENXhjWG5xTFhnZ0xlaHY5ZGVFZTNacXFtQkNBRy04RzRBbEtIbDJWemlpeFlQOEZzT2NJ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOc3hxM2Q5bS01cGRyOF82VGNqZXR2eFpZcU5ic1E0RUlkYW1ibHVMYk1jRS1SVkEyX2l0TTN0Q3ZzVmRvRUdfSXhMLWlwOGd3RjFMRGlwVVdUdFBNbGl2N21tT1kzS2ZwS3RSN2R3dXp0bHJCMlZPbVQ4STV6MWd4M0toNGlaQTNJR0hUX1dkZ053NXc?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTE5LNUhlX04wcE5ydFRKWUVISEVCMEp2SHMxTmlkbjVDaVYyRU44SFZTQkpZU3Q0anBiNlZCaGtQZzMyRjFBdE5ycUxQbm05RkQzVlh4ZWJsMzAwVDE4bTdOelNMY0h0Sk9SQkVBZl83bHlTdUVTaGR5OQ?oc=5
- https://news.google.com/rss/articles/CBMi6AFBVV95cUxQQ2Y5SS1keHBFRENaNzUyNXY3UHlCeVVzcE1vVklPQ2dNanNwOGhwbGdNNkxoV1NhaWdyWDVWYnBaYUFjZHEzdjhyNEpEdHRxbmVFWTlWVERxZndsQm16RGRQTWUyekFqcTVHNG1vNnl3STloT2ljWldGSmVoZGltNUNVMGptWUNoNElrZ2lrS1hjb2RHbmpyWW1aaDlJNVNROTdqdUZYY0Utd0lBell3dmJ1ZmgzUG45bVN2MWpoTXdXVHgzUlpYVjdzT0VveG9ockxMaENmQkNsT2ljYmNiT21KbW56Q2RS?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOdUtmQUZfZVdYaVl0Yko3U0hMMTdwZUoyalItaUw4QTMzUnlkb1RwcGxhZ1cta1lqa0g1bXZMTjFSM2JiV3F6aUtZa2JCX1NLRUQ2SkUxaG5DMFJEOVhNekhWQndBYXk3RjNOR1F2Q1h1amJ6aWF1WDhvbmJoNmdXWWMtQW9IbEZKY1hqQ0lHMWVBdUhJeUdWU3BSeWdNaDAxZ3F3d0gyOUpYVnc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPNnBsaTk1aUhOdFU0eVRYSVBsNzIzZFNWWGhsRk5adkxNdW9fdDhaeHVSNXFsRG5Va2Q4bmZPUV90NFF4NjFvenpRbDdONjlrRFVlRTk1RER5elhrZDdLVnpGYkNKbWczdDVOZnNiWm9GR3EteldBcDlEMkw2bzRqY0ZCRTZMSXJjajVFOHFZTndxUTVKMWRENV9SYw?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPSzladlRaN1AzUzBkVDBkUzQ4eW5lZldNYUJES1pPU18tbXJPbEpyLXJvcTZGcmFPSUNsUXBLb2xxdzZKdzdiejRRUFJ6bzhITnJ4M0hlQnNLU0lsV0VRYW5wNkMtbWdTY0pvM1hLVlBjV21GTUF6NGdvUUZKd25KVGJqZHpsVkRSbUxvNGtGWEROanVWb29oRUZuUmowdHVlTmliOW9hTWFRY1o1WU9jMjNJa2dybGFkMmFNVElQSE5PcWpnWnJB?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOSTVxVjNoZWt1ampwT1lnU2RoYTJIbGw3RXBEZWpyRHhjcXlpVzNUcHNaRFNzTVhMeDNXSmlGSU9IT3V3dmRHR0pIbUwwVUFOa0Z4WDlaTE9GYTc1ckxXaFR5aFgxdmxMNFB4V2UwQktvSFhtblVoMnFtLXhrcVQ4T25aX3UxT0ljSExZSjZDYVAtQjQ?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOckE5SWduUVZCcVRFX1RpZzBMem1uejlBU19BYTYyQUQ5XzBUeHdSWFk5b2MxRVZwdW9IdmFlam1RWWtwNzRHUnkzUzI5ZE45a1QtWmloLW14c0NBZXoyM1hPaVNwUG95N21vZ1ZJMlZManRKRmlrN2NJWWpmOEVjQ0dLd085UU45WHRZMWEzRlJJenRSN2g5dVY4NkxGVEVSc1hhMFd2c2kwLUhmWXZmY0FBQnVrMGdZRERYazVyb0duWmJ0ZGd1OXA0OXk4X3RqNHZPTlVxaGpYYWJtVUE?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNbjQwTmZiM2pYVXRZdV9IalNuWXh0R0I5b2FCeGEweEVRM2tHWlJkbXpoMU1UVENMSkF5RmhGb2cxOGdMWlZNbzh1VkI5ZUI4djhCakxURDRlVmVfUXZTVHhBaHloc3Blcy1McmpYMmhCMnBpeXBwUllsbTdJSjM3aDdSYWhLdHFyZ1p4YmQxYzZnZXRjazgwai1LS3Raa2tBWDdHTTFmSFBXM1VqRkFUWVpuR0RFeXRvMHdqN29uQl8tcnZQdXc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
