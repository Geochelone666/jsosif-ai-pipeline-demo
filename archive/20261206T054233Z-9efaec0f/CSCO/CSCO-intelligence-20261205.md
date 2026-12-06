# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:53:22.636306+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 8, 'ai': 9, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 109.4600 |
| Return 1D (%) | 0.3668 |
| Return 1W (%) | 12.7988 |
| Return 1M (%) | 5.6462 |
| Return YTD (%) | 44.7312 |
| Return 1Y (%) | 43.3725 |
| Annualized volatility (%) | 38.9160 |
| Beta vs SPY | 1.3121 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.1244 |
| Downside deviation (rf=0, %) | 26.5434 |
| Sortino (rf=0) | 1.6485 |
| Historical VaR 95% (1D, %) | 3.2126 |
| Historical ES 95% (1D, %) | 5.6237 |
| Correlation vs SPY | 0.5089 |
| Tracking error vs SPY (%) | 33.8304 |
| P/E (trailing) | 29.11 |
| P/B | 8.35 |
| EV/EBITDA | 21.60 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 18.07 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.41 |
| MA50 | 104.6681 |
| Close vs MA50 (%) | 4.5781 |
| MA200 | 103.0121 |
| Close vs MA200 (%) | 6.2593 |
| RSI (14, Wilder) | 62.5196 |
| MACD (12,26) | 0.1615 |
| MACD signal (9) | -1.8431 |
| MACD histogram | 2.0046 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 109.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3668 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 12.7988 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.6462 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 44.7312 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 43.3725 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 38.9160 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.5434 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6485 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2126 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6237 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5089 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.8304 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3121 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1244 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.0721 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4123 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.1117 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.5196 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.0046 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.5781 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.2593 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Stock Gains After NSA Pushes Post-Quantum Security Shift
- Summary: Cisco Stock Gains After NSA Pushes Post-Quantum Security Shift
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQel9RNUJSanV3c2cwUDlzbHVNMnU2bERVdUYwbzBSakhKTFgtMG5uelZSQl9aa21iX2NxMERERENQc1lBa3VVUlBiYkRmY0RVVGM0NnpEaWZ3MUpiT0g5TkRYdjA4QWh1cXBRNHMyWlNqTURUaEJ5NVBmNE14N0w4YjF6akJtM2RzbDVXbTdkVERYd21SR3ZzT2Y5X1hFc1ljNlc5SHRJWW5LQkltb1ZYcXFSVjB6WUNzSmRjVTJTSm8?oc=5>

### Cisco Systems (NASDAQ:CSCO) Stock Price Up 7.5% - What's Next?
- Summary: Cisco Systems (NASDAQ:CSCO) Stock Price Up 7.5% - What's Next?
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPd0djTWhObjVaeVJ4T3lCNW5lTDUwMnBiNHZQRzRYY2dsLXplZjBLeHMxbVZPMUFqc1F5RDA0c21IWkZqcEN0ZER2ZTlDNUlkUHpoNUppbDN0TE95M2hsUDNRX1JnbVp0TnpJYUJoTEY3c1lMd1pKR2RBeGhXUWgzU1plRGhUVWpZV3p1bDZjMGg4TTdsaXdZdjZFUFhNbE9ra0tDX3F4WXA1cjc5dnVOZ0dLZ24?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Climb 3.7% - What's Next?
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Climb 3.7% - What's Next?
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPeDc3cG1DNWR3cFJ2bm9LaWNCUHJ3dTFrdVRqakYzX3BraTJPT043V2NRZ0JSWFE2T1RURHdhMkJkQmhxNDNqUUFtcURNc0ZWdGY0dnlUWkY1dTFXWXJtd3pGYVNNcGFCb3NNVll2TGhNZHJjdjhaZXgwZ05IUEg4NEtyYWNYcDVtOVVPTDhwR095WlkteGZ2WHdwdkJyMVZqS2Y2WFFPeGFaWk90SVM2NE9B?oc=5>

### Cisco Systems Inc Stock (CSCO) Moved Up by 3.73% on Dec 1: Facts Behind the Movement
- Summary: Cisco Systems Inc Stock (CSCO) Moved Up by 3.73% on Dec 1: Facts Behind the Movement
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNUV2ZFdjRkYzTjRWVXBjTlRWcGF2R21zZHZJWlZDZlJvdGJ0WkJYems1Q20wbEF5cXA5S05ZdlZyZWFkRVBuSE9UR1ZzRnJWWE1BY0pUeGxHUkFvY1R1a2lDckhuYUJUS1BfX2RNMFJoaFdIYjVaZTFEdnZYRFdEUFVwRzU1NHBsU1lN?oc=5>

### Cisco Systems (NASDAQ:CSCO) Stock Edges Higher Pre-Market Today After a Space Computing Partnership With Thales Alenia Space
- Summary: Cisco Systems (NASDAQ:CSCO) Stock Edges Higher Pre-Market Today After a Space Computing Partnership With Thales Alenia Space
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7gFBVV95cUxNdi1xOTN2WjdTT1k0dnk4eDFGdTNRMGxkV0wzSTV3c052QjVwUl9JY1ZvVTZkMFYyMDY3LXY1ZFBMdVNxYnhEMkdyVEEtcE9JT09peDBUWUlpLThzYl9ha2hpeEZwbWVrRGVmeDFuVlhIclNHbjNWX1cwMlZ0LVR5cWhhM3BLa21XbFhyVHA2RlY4dkZ0cHZ3Mk1lLTZKMmROWVBPZmowSkg0R0JTLTFVcWdpLWZjdmxjT0pBTWhfNUFZMWtldTA4aHlxRHFoV3RobXZTQXo3bXdSNlNENnlmYzlxMDRaLVU0TmY0VlBR?oc=5>

### Cisco Systems (CSCO) is a Great Momentum Stock: Should You Buy?
- Summary: Analysis suggests Cisco has strong momentum, recommending a buy.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPd21PZzN5ck8xNXhLcVpVOVBIWGlUSGJHWnpiN3d6bF9kbTlHTXROSVQtWlIzUHBRMFdPWDVKN29oZjB0MVBKT1AzYTR2cWRfWTVpUG5yNE5hZlJFRW9sR25VSnNtR004LWZQWDRzb081LUdVUjBnYWhjRXZjekNqR1lTaDZaRGhzQmRTa0RTR25EMWREeHhPWEo5UUtUQTA?oc=5>

### Cisco Systems (CSCO) Just Overtook the 50-Day Moving Average
- Summary: Cisco's stock crossed above its 50‑day moving average, indicating a bullish trend.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQd0NrVi1HbGJ5ZmV0NkZUQjdnd0NzSHFzVkN6WmFKbW9NZFV0eVg0cnFnUjVURC16cHdYRURydGNQa2E0OTRDQ2U1czZoOGxfcTUzR2loci1OSEEyZ2ZPRUFyQXpETzl5N2RydExfVE5oUTZyVjdDbk1mSVRhRkZ1MGtJUUs2VUx2N25SQzQ0bw?oc=5>

### Cisco Systems (CSCO) Recently Broke Out Above the 200-Day Moving Average
- Summary: Cisco's stock broke above its 200‑day moving average, signaling bullish momentum.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOd1hzZGg1MkZNdlRDbjlTcGItRWtnUE1uUmRuUm16a1NMU0RCUXVSOHE4d0o5bWl2eXBORVFGTUdOUzZRWUVZTG44TWdfSVpjY2dRcDIxcmRDSHFkTFloSlozc1NLMjFacWczRnZscTBiTjhCV1UyM2cxSURXRjV1elRla0lPSVI0VE56cjIzV3hDaEV0Zzh3Z0hUUHQ1cUU?oc=5>

### Cisco Systems Stock Looks Attractive to Value Players - What Are Some Good CSCO Plays?
- Summary: Value investors see Cisco as a compelling buy, citing solid fundamentals and attractive valuation.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5>

### Why Cisco (CSCO) Might be Well Poised for a Surge
- Summary: Cisco positioned for potential surge due to market factors.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPUERVV2dsUUwxSVpEb24yTWExSTVQNE15eGtxMV9hTzAtRXNIUy1iWmE3SUR2Z2hWbHQzb29zNWdVdFdnMTluMHJBSVIxbXFBak1GTkpzM3c1czRQd1BiTWtXb3NGZjJvTnFkckxObGFyaUNvQ0FnckExay1YeXBva1BPZkprMUhZOUQ3Qnlfcl9XUm5x?oc=5>

### Cisco (CSCO) Stock May Be 17% Below Fair Value As AI Security News Builds
- Summary: Cisco may be undervalued by 17% amid rising AI security interest.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOSXA3TGEycmxHQXgzeG1XcmhlSlJHNUR5eU5hcWRfaFk3b05zblJySk0ydDBxVm5id1ZPN3l2VGx4WGNWdzV2VC0tb3VLUmFSZndiUjkxc3RBSUZJeW5IelVncjJYUlNfaEhPakg1NEVEZTFHenRmem9vLUt0cjJiQlNXazF3WTZPcDdONmNLUXFFMzR2bC04d0I3U0pJd1c0Smkxd0ZyMzNycEIxSUJ5MndmRXlGRWVMM0dCcGRBZVY2V1lQNEw00gHMAUFVX3lxTE5ENk9NYzFFZEhmY01wVHVtZmpUNXZ3S2ExRG5xUE9Hb1YzdFE0SHFrZVJ6Qi1JNEJta1dyMVk2MjhHMEViMGgwNS10bjBhcFk5bkJKVGdlellHaWZfVkVTUjNRU015bmZsN3RGSVVoRGpyZVQ3QTZnOEpPM0RXQWxyUlctelBQWlNYOFJ4blV2N2FpVTRCN0dyU0YxWnlwNjRuYXozdGlZUnRGcDlJUEtwN3BHTi1Gdkl3c0FoNU5POUFsM2Y5RkwxWDVqMA?oc=5>

## HEADWINDS

### Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Summary: Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5>

## CATALYSTS

### Cisco (NASDAQ:CSCO) Stock Edges Higher Pre-Market Today as Splunk Launches an AI Agent Security Product on AWS
- Summary: Cisco (NASDAQ:CSCO) Stock Edges Higher Pre-Market Today as Splunk Launches an AI Agent Security Product on AWS
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxNdFFibjl1WVVvWUxFdWFuREhOQXFVSXJxaEFMUi1wOW1iekNEOWdibGJDWUxOOGxCOHVOc1ltMWhYSVlSdm1oeE9YUVRyZU5DRE5FUnFubk1NdEdBR0dSUnNQVEE0UTNvdHJmOU1YbF9HY0tKakJneG5hcXJ5Tm1Sb3RIcXBqMEZ5cU00VEh3OWtjTWNfa2poUFNlX0xIcHR4YllqcUJEcG93a05HWG85eHBKa2dkR2tJNS1PUTBkN1ZZY0swa1RYM3lCWW5PbXBSbU1YajVWSmlPZFE?oc=5>

### Cisco Systems (NASDAQ:CSCO) Shares Sold by Rep. Harriet M. Hageman
- Summary: Cisco Systems (NASDAQ:CSCO) Shares Sold by Rep. Harriet M. Hageman
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNelJ2V2JZNW56T05CeEFEZDhPLWtrY0JyM3NNQnRDSFkwQ1FVRlVUZ3B4bGZzWjdLVjJEX0l0cUNqWW11elN1OVJuTko5dzlHTXk2anhSUzRRSjl0REtwNWQ3N1FPaHlOVkhsVmtJdXdrN2dOQnl4d195VkVaSVFlbWZtQnFVQnhMakRzMXU0UkRUM19qOHhjbWhHZDFqR3M4dU9GSm9uXzV3VGlyWl9GZFpFZEJoQlJIMWhWYUNoTF96dFE?oc=5>

### Cisco and AWS's new tool lets AI agents investigate cyber threats; analysts keep decision power.
- Summary: Cisco and AWS launched a tool enabling AI agents to probe cyber threats, while analysts retain control.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWtVS2Jpckh1NDZ0Q01FNWpHMHhpOHVkWm5kODFXOEZubTV2MHpheFRtVjN5UkRTZG5KM1JLLTdKemhMRHNBczZKNzZvbkJuUWFQVkl0UW5OSWdYZDRhVVByVHA3WU9EdHd1NHQ4dVdHbGEtVHlSTEI2SlloZUh6ejNidXFDMUsxMzNwMFhCUDFsTE1IeVE2MWNrU01kZW51OUJ4ZTRwWWp2cnNhb1pUZjlIcnI5M2hyaVVKZW5lcGY?oc=5>

### Cisco Systems, Inc. (CSCO) Stock Forecasts
- Summary: Cisco releases stock forecasts, indicating potential future performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQMFlOZ3h6T0VRbUloTEJEbHlGc3F6YXNvUWdtdmZJOTJFb1hrNldjQWhZM3licW9fUkVDV2x0QmlmcncyVEpuQ3Q2dk8zUVVHY0VyUy1uVzRBWlk1cjRKbHJyYlFtQnpvbEI5VU9mQ0ZfV2c2eHNXWlhiLWFUZGdXRVZBSmpuTXJZQjl1bg?oc=5>

### Cisco Systems stock has fallen amid AI jitters: will it bounce back soon?
- Summary: Cisco shares drop due to AI concerns, questioning rebound prospects.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPZDcyb3dicVY3bDJRMlJsbDVVYW5jVV9ralgwVGgwMV82M3RFUGlkY1JCTHkwUzZNXzd0TzRNM1FzbjNxc0JXd1VtUDRENDlGdU9uR3pMTmZkWm5uWnZxNVlSMXFiMzJ1NWM0UWs2djJyYTN2TXNST2NmOUY5c3JnZzQ2SVZwZm9aMUh4ZDRrWTlFTTQtQ0IzRFpkSldjU3pGREwtY3BkVGJRcjVIUDhiVTZMWDdrYllLd29fdDBvVzA1U29hUTBn?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **29.11** | **8.35** | **21.60** | **24.40** | **431,540,371,456.00 USD** | **43.37** |
| ANET | 52.56 | 15.06 | 43.99 | 58.50 | 247,690,035,200.00 USD | 52.51 |
| FFIV | 31.62 | 5.62 | 23.00 | 13.30 | 22,540,996,608.00 USD | 62.70 |
| HPE | 15.06 | 2.21 | 8.78 | 50.30 | 60,825,522,176.00 USD | 105.47 |

Peers fetched as_of: 2026-12-05; CSCO reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 12,844,000,000.00 USD; period 2018-04-29/2018-07-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 4,552,000,000.00 USD; period 2026-07-26/2026-10-24; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/858877/000085887726000185/csco-20261024.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQel9RNUJSanV3c2cwUDlzbHVNMnU2bERVdUYwbzBSakhKTFgtMG5uelZSQl9aa21iX2NxMERERENQc1lBa3VVUlBiYkRmY0RVVGM0NnpEaWZ3MUpiT0g5TkRYdjA4QWh1cXBRNHMyWlNqTURUaEJ5NVBmNE14N0w4YjF6akJtM2RzbDVXbTdkVERYd21SR3ZzT2Y5X1hFc1ljNlc5SHRJWW5LQkltb1ZYcXFSVjB6WUNzSmRjVTJTSm8?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPd0djTWhObjVaeVJ4T3lCNW5lTDUwMnBiNHZQRzRYY2dsLXplZjBLeHMxbVZPMUFqc1F5RDA0c21IWkZqcEN0ZER2ZTlDNUlkUHpoNUppbDN0TE95M2hsUDNRX1JnbVp0TnpJYUJoTEY3c1lMd1pKR2RBeGhXUWgzU1plRGhUVWpZV3p1bDZjMGg4TTdsaXdZdjZFUFhNbE9ra0tDX3F4WXA1cjc5dnVOZ0dLZ24?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPeDc3cG1DNWR3cFJ2bm9LaWNCUHJ3dTFrdVRqakYzX3BraTJPT043V2NRZ0JSWFE2T1RURHdhMkJkQmhxNDNqUUFtcURNc0ZWdGY0dnlUWkY1dTFXWXJtd3pGYVNNcGFCb3NNVll2TGhNZHJjdjhaZXgwZ05IUEg4NEtyYWNYcDVtOVVPTDhwR095WlkteGZ2WHdwdkJyMVZqS2Y2WFFPeGFaWk90SVM2NE9B?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNUV2ZFdjRkYzTjRWVXBjTlRWcGF2R21zZHZJWlZDZlJvdGJ0WkJYems1Q20wbEF5cXA5S05ZdlZyZWFkRVBuSE9UR1ZzRnJWWE1BY0pUeGxHUkFvY1R1a2lDckhuYUJUS1BfX2RNMFJoaFdIYjVaZTFEdnZYRFdEUFVwRzU1NHBsU1lN?oc=5
- https://news.google.com/rss/articles/CBMi7gFBVV95cUxNdi1xOTN2WjdTT1k0dnk4eDFGdTNRMGxkV0wzSTV3c052QjVwUl9JY1ZvVTZkMFYyMDY3LXY1ZFBMdVNxYnhEMkdyVEEtcE9JT09peDBUWUlpLThzYl9ha2hpeEZwbWVrRGVmeDFuVlhIclNHbjNWX1cwMlZ0LVR5cWhhM3BLa21XbFhyVHA2RlY4dkZ0cHZ3Mk1lLTZKMmROWVBPZmowSkg0R0JTLTFVcWdpLWZjdmxjT0pBTWhfNUFZMWtldTA4aHlxRHFoV3RobXZTQXo3bXdSNlNENnlmYzlxMDRaLVU0TmY0VlBR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPd21PZzN5ck8xNXhLcVpVOVBIWGlUSGJHWnpiN3d6bF9kbTlHTXROSVQtWlIzUHBRMFdPWDVKN29oZjB0MVBKT1AzYTR2cWRfWTVpUG5yNE5hZlJFRW9sR25VSnNtR004LWZQWDRzb081LUdVUjBnYWhjRXZjekNqR1lTaDZaRGhzQmRTa0RTR25EMWREeHhPWEo5UUtUQTA?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQd0NrVi1HbGJ5ZmV0NkZUQjdnd0NzSHFzVkN6WmFKbW9NZFV0eVg0cnFnUjVURC16cHdYRURydGNQa2E0OTRDQ2U1czZoOGxfcTUzR2loci1OSEEyZ2ZPRUFyQXpETzl5N2RydExfVE5oUTZyVjdDbk1mSVRhRkZ1MGtJUUs2VUx2N25SQzQ0bw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOd1hzZGg1MkZNdlRDbjlTcGItRWtnUE1uUmRuUm16a1NMU0RCUXVSOHE4d0o5bWl2eXBORVFGTUdOUzZRWUVZTG44TWdfSVpjY2dRcDIxcmRDSHFkTFloSlozc1NLMjFacWczRnZscTBiTjhCV1UyM2cxSURXRjV1elRla0lPSVI0VE56cjIzV3hDaEV0Zzh3Z0hUUHQ1cUU?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE8wVG11dkpxLVk4UGNuR01mSG9XOVpqVGs2MGJWNkJ0M0lXOU9GbU1TSlNtVldld2NXNWJNNE1QcUp2SUFSeVJjX0lzYnhnZXJMLUl2RW13TFY?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPUERVV2dsUUwxSVpEb24yTWExSTVQNE15eGtxMV9hTzAtRXNIUy1iWmE3SUR2Z2hWbHQzb29zNWdVdFdnMTluMHJBSVIxbXFBak1GTkpzM3c1czRQd1BiTWtXb3NGZjJvTnFkckxObGFyaUNvQ0FnckExay1YeXBva1BPZkprMUhZOUQ3Qnlfcl9XUm5x?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOSXA3TGEycmxHQXgzeG1XcmhlSlJHNUR5eU5hcWRfaFk3b05zblJySk0ydDBxVm5id1ZPN3l2VGx4WGNWdzV2VC0tb3VLUmFSZndiUjkxc3RBSUZJeW5IelVncjJYUlNfaEhPakg1NEVEZTFHenRmem9vLUt0cjJiQlNXazF3WTZPcDdONmNLUXFFMzR2bC04d0I3U0pJd1c0Smkxd0ZyMzNycEIxSUJ5MndmRXlGRWVMM0dCcGRBZVY2V1lQNEw00gHMAUFVX3lxTE5ENk9NYzFFZEhmY01wVHVtZmpUNXZ3S2ExRG5xUE9Hb1YzdFE0SHFrZVJ6Qi1JNEJta1dyMVk2MjhHMEViMGgwNS10bjBhcFk5bkJKVGdlellHaWZfVkVTUjNRU015bmZsN3RGSVVoRGpyZVQ3QTZnOEpPM0RXQWxyUlctelBQWlNYOFJ4blV2N2FpVTRCN0dyU0YxWnlwNjRuYXozdGlZUnRGcDlJUEtwN3BHTi1Gdkl3c0FoNU5POUFsM2Y5RkwxWDVqMA?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxNdFFibjl1WVVvWUxFdWFuREhOQXFVSXJxaEFMUi1wOW1iekNEOWdibGJDWUxOOGxCOHVOc1ltMWhYSVlSdm1oeE9YUVRyZU5DRE5FUnFubk1NdEdBR0dSUnNQVEE0UTNvdHJmOU1YbF9HY0tKakJneG5hcXJ5Tm1Sb3RIcXBqMEZ5cU00VEh3OWtjTWNfa2poUFNlX0xIcHR4YllqcUJEcG93a05HWG85eHBKa2dkR2tJNS1PUTBkN1ZZY0swa1RYM3lCWW5PbXBSbU1YajVWSmlPZFE?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNelJ2V2JZNW56T05CeEFEZDhPLWtrY0JyM3NNQnRDSFkwQ1FVRlVUZ3B4bGZzWjdLVjJEX0l0cUNqWW11elN1OVJuTko5dzlHTXk2anhSUzRRSjl0REtwNWQ3N1FPaHlOVkhsVmtJdXdrN2dOQnl4d195VkVaSVFlbWZtQnFVQnhMakRzMXU0UkRUM19qOHhjbWhHZDFqR3M4dU9GSm9uXzV3VGlyWl9GZFpFZEJoQlJIMWhWYUNoTF96dFE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPcWtVS2Jpckh1NDZ0Q01FNWpHMHhpOHVkWm5kODFXOEZubTV2MHpheFRtVjN5UkRTZG5KM1JLLTdKemhMRHNBczZKNzZvbkJuUWFQVkl0UW5OSWdYZDRhVVByVHA3WU9EdHd1NHQ4dVdHbGEtVHlSTEI2SlloZUh6ejNidXFDMUsxMzNwMFhCUDFsTE1IeVE2MWNrU01kZW51OUJ4ZTRwWWp2cnNhb1pUZjlIcnI5M2hyaVVKZW5lcGY?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQMFlOZ3h6T0VRbUloTEJEbHlGc3F6YXNvUWdtdmZJOTJFb1hrNldjQWhZM3licW9fUkVDV2x0QmlmcncyVEpuQ3Q2dk8zUVVHY0VyUy1uVzRBWlk1cjRKbHJyYlFtQnpvbEI5VU9mQ0ZfV2c2eHNXWlhiLWFUZGdXRVZBSmpuTXJZQjl1bg?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPZDcyb3dicVY3bDJRMlJsbDVVYW5jVV9ralgwVGgwMV82M3RFUGlkY1JCTHkwUzZNXzd0TzRNM1FzbjNxc0JXd1VtUDRENDlGdU9uR3pMTmZkWm5uWnZxNVlSMXFiMzJ1NWM0UWs2djJyYTN2TXNST2NmOUY5c3JnZzQ2SVZwZm9aMUh4ZDRrWTlFTTQtQ0IzRFpkSldjU3pGREwtY3BkVGJRcjVIUDhiVTZMWDdrYllLd29fdDBvVzA1U29hUTBn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
