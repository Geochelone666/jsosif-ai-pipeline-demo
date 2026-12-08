# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T10:03:52.777651+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 7, 'ai': 14, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 110.6400 |
| Return 1D (%) | 1.0780 |
| Return 1W (%) | 12.7484 |
| Return 1M (%) | 17.8903 |
| Return YTD (%) | 46.2915 |
| Return 1Y (%) | 44.5278 |
| Annualized volatility (%) | 38.9924 |
| Beta vs SPY | 1.3047 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.1181 |
| Downside deviation (rf=0, %) | 26.5964 |
| Sortino (rf=0) | 1.6392 |
| Historical VaR 95% (1D, %) | 3.2248 |
| Historical ES 95% (1D, %) | 5.6237 |
| Correlation vs SPY | 0.5069 |
| Tracking error vs SPY (%) | 33.9262 |
| P/E (trailing) | 29.43 |
| P/B | 8.44 |
| EV/EBITDA | 21.83 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 18.27 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.39 |
| MA50 | 104.7552 |
| Close vs MA50 (%) | 5.6177 |
| MA200 | 103.1744 |
| Close vs MA200 (%) | 7.2359 |
| RSI (14, Wilder) | 63.8010 |
| MACD (12,26) | 0.9033 |
| MACD signal (9) | -1.2938 |
| MACD histogram | 2.1971 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 110.6400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0780 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 12.7484 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 17.8903 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 46.2915 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 44.5278 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 38.9924 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.5964 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6392 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2248 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6237 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5069 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.9262 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3047 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1181 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.2669 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3866 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.4255 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.8010 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.1971 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.6177 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.2359 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Stock Gains After NSA Pushes Post-Quantum Security Shift
- Summary: Cisco Stock Gains After NSA Pushes Post-Quantum Security Shift
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQel9RNUJSanV3c2cwUDlzbHVNMnU2bERVdUYwbzBSakhKTFgtMG5uelZSQl9aa21iX2NxMERERENQc1lBa3VVUlBiYkRmY0RVVGM0NnpEaWZ3MUpiT0g5TkRYdjA4QWh1cXBRNHMyWlNqTURUaEJ5NVBmNE14N0w4YjF6akJtM2RzbDVXbTdkVERYd21SR3ZzT2Y5X1hFc1ljNlc5SHRJWW5LQkltb1ZYcXFSVjB6WUNzSmRjVTJTSm8?oc=5>

### Cisco (CSCO) Stock Update: Rises 0.37%, Up 14.4% in a Month
- Summary: Cisco (CSCO) Stock Update: Rises 0.37%, Up 14.4% in a Month
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQX0pYQVFmS2kyT2ZvNnNVc3ROWTc4alpUNnpPc19VdVpCc3dxWElScWdfMDV3MnZLYUJjOWpWaE9GSVMySkRaeUFJSndBSkc0QVk5bTVEcjhtNU02aE9aZnlVd2Q3OHJNdU1CT2hJVklzWjZGUmpzSlFURG82djU5NW9TWUdwZ3NjOF8tMGJIb3NwX25VT2dR?oc=5>

### Cisco Systems (NASDAQ:CSCO) Stock Price Up 1.1% - Here's Why
- Summary: Cisco Systems (NASDAQ:CSCO) Stock Price Up 1.1% - Here's Why
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPSzdFNkJ6dzE3Yl9IOTRKWTdUT2Z5WlZQbEdwVUdwLVV5eVU5TkF0bTdlNjE3VmtRM2hXTWpZU0o4QWZBQnVmcDVmbzFCenJjdDlrX1l4c3JFWm10VGxlMTZLUUt4RW5jeURNY3h2MUVhMVN0UEtrZmlGS1hadEdNNEoyN2hvYloxRHl5Nks5RnJLbW9EYmR3SlprT1V5em92VU5ZcHI4M3ZLd3QzcHZlQUFINA?oc=5>

### Cisco Systems Inc Stock (CSCO) Moved Up by 3.96% on Dec 7: Facts Behind the Movement
- Summary: Cisco Systems Inc Stock (CSCO) Moved Up by 3.96% on Dec 7: Facts Behind the Movement
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQcDczbV81TFF5QmNpRmNRVm4xMXAtTkRUa3ItY2ZUR0JuSG1qLXBxMUhmd0VSVThqdWpxeTJpeW5SNDc2R1M3U3JuMGZkT0FhajRCT19SZE1WV05IcGNrcXR3emJlLUFLZDRVSkN4NEhieWU1VmJlUllMU3EzYmkwVFdnUEJzZGVDZ2xV?oc=5>

### Cisco Systems (CSCO) is a Great Momentum Stock: Should You Buy?
- Summary: Analysis suggests Cisco has strong momentum, recommending a buy.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPd21PZzN5ck8xNXhLcVpVOVBIWGlUSGJHWnpiN3d6bF9kbTlHTXROSVQtWlIzUHBRMFdPWDVKN29oZjB0MVBKT1AzYTR2cWRfWTVpUG5yNE5hZlJFRW9sR25VSnNtR004LWZQWDRzb081LUdVUjBnYWhjRXZjekNqR1lTaDZaRGhzQmRTa0RTR25EMWREeHhPWEo5UUtUQTA?oc=5>

### Why Cisco (CSCO) Might be Well Poised for a Surge
- Summary: Cisco positioned for potential surge due to market factors.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPUERVV2dsUUwxSVpEb24yTWExSTVQNE15eGtxMV9hTzAtRXNIUy1iWmE3SUR2Z2hWbHQzb29zNWdVdFdnMTluMHJBSVIxbXFBak1GTkpzM3c1czRQd1BiTWtXb3NGZjJvTnFkckxObGFyaUNvQ0FnckExay1YeXBva1BPZkprMUhZOUQ3Qnlfcl9XUm5x?oc=5>

### Cisco Systems (CSCO) Recently Broke Out Above the 200-Day Moving Average
- Summary: Cisco's stock broke above its 200‑day moving average, signaling bullish momentum.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOd1hzZGg1MkZNdlRDbjlTcGItRWtnUE1uUmRuUm16a1NMU0RCUXVSOHE4d0o5bWl2eXBORVFGTUdOUzZRWUVZTG44TWdfSVpjY2dRcDIxcmRDSHFkTFloSlozc1NLMjFacWczRnZscTBiTjhCV1UyM2cxSURXRjV1elRla0lPSVI0VE56cjIzV3hDaEV0Zzh3Z0hUUHQ1cUU?oc=5>

### Cisco (CSCO) Stock May Be 17% Below Fair Value As AI Security News Builds
- Summary: Cisco may be undervalued by 17% amid rising AI security interest.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOSXA3TGEycmxHQXgzeG1XcmhlSlJHNUR5eU5hcWRfaFk3b05zblJySk0ydDBxVm5id1ZPN3l2VGx4WGNWdzV2VC0tb3VLUmFSZndiUjkxc3RBSUZJeW5IelVncjJYUlNfaEhPakg1NEVEZTFHenRmem9vLUt0cjJiQlNXazF3WTZPcDdONmNLUXFFMzR2bC04d0I3U0pJd1c0Smkxd0ZyMzNycEIxSUJ5MndmRXlGRWVMM0dCcGRBZVY2V1lQNEw00gHMAUFVX3lxTE5ENk9NYzFFZEhmY01wVHVtZmpUNXZ3S2ExRG5xUE9Hb1YzdFE0SHFrZVJ6Qi1JNEJta1dyMVk2MjhHMEViMGgwNS10bjBhcFk5bkJKVGdlellHaWZfVkVTUjNRU015bmZsN3RGSVVoRGpyZVQ3QTZnOEpPM0RXQWxyUlctelBQWlNYOFJ4blV2N2FpVTRCN0dyU0YxWnlwNjRuYXozdGlZUnRGcDlJUEtwN3BHTi1Gdkl3c0FoNU5POUFsM2Y5RkwxWDVqMA?oc=5>

### The Strategy Trimmed Cisco Systems (CSCO) on Strength
- Summary: Analysts highlight Cisco's strategic focus and strength, suggesting potential upside for investors.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNcWwtRHEzem1mS3pocW1GX0FlaDV5a3dod01tZEZRbnVDVVplN0xzZUx2SDN5Q0R0T2hfQVB1SWJZYUhXS2pycm5DMXFVUEstakR4R1NtVy1aU3N6RFBFWWJzd25rX1hnWkdpRExia2xZREdSWUVnVHk3R1FRVlNsaGx0a19pRHdPSkxYVGR5NTVHWkZ3aVpkVUZTeldPYWFNNWc?oc=5>

### Is Cisco Systems Stock Outperforming the S&P 500?
- Summary: Discussion on Cisco's stock performance relative to the S&P 500, indicating possible outperformance.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQUzVsV1JVMGgtRXZsWlIyRmtxWnQ4X1AyUUx5WF9MeWFRSjFxZUk1QjB0MFhxUEpmMWdGNGVfR3F2bkZKc1A4TDNpWGVmZEpLZy1nTXhnT0xfSHFtOGZEYkhBNlgxNUhkUmJKZGNFLWwtNHowSDI0NlpZcFhBMFo0S3YwM0VBWWwtdDA2emVHOEY1ZkR2NUdtTVV4OHFCR3dsMGc?oc=5>

### Cisco Systems Stock Looks Attractive to Value Players - What Are Some Good CSCO Plays?
- Summary: Value investors view Cisco as an attractive play, highlighting potential investment opportunities.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5>

### Cisco Systems (CSCO) Stock Chart
- Summary: Presentation of Cisco's stock chart, providing visual performance data for analysis.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiUEFVX3lxTE1UZlVLa01zMmY0cEZJV0piN2RnV2tuUVF3eGM5UDduNVNVU0Z1OU1WSGRvWHQ2MmxYbEZ6a0dqdlhpcTAxcDk5WDhOX1NHOU1U?oc=5>

## HEADWINDS

### Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Summary: Cisco Layoffs: What to Know About CSCO Stock Amid a Fresh Wave of Job Cuts
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5>

## CATALYSTS

### Cisco Has Raised Its Dividend 62% Since 2017. Here's What $1,000 Invested Then Would Be Worth Today
- Summary: Cisco Has Raised Its Dividend 62% Since 2017. Here's What $1,000 Invested Then Would Be Worth Today
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNd1lBTl9QMEFsLW9BRDl2Yi1YWktWcHFoME5VVlFITFd3Sjl1ZHlSNjRidDdfVWZfb3d1NzhEbFBNSW1TSjZVUF84SUtoTlR6WHdIZmx0YzNfVVQwX2lMX0djVVZpNGs1R2oybU9FZkt3bUl4aUJ5SmxqZ25ETWpuSG1IWUs0MUFGWTBFempVdlFhY0pCeURMNjdnY0pESkc1R2ZFUDZXRGlDMEY0alNfU3pCb2VqZUgyVG1zc0dGMXNOLU9yWjNuUmpwc0NQWW81aGxnQw?oc=5>

### Cisco Systems (CSCO) And Its AI Security Push Following The AWS Launch Valuation Question
- Summary: Cisco Systems (CSCO) And Its AI Security Push Following The AWS Launch Valuation Question
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQNFBwRnNEZnJIVG42Z0NHVVlmS0RBblBRdzRsTlR1aUhIS3g1S2NzUEk3LXU0czBWbXVmUy01NVRINWtvTHZXc1YzbWV2YWhFQTMwVXQ5aXQxc08wdmtLMHBLR0lIZ3A5TjFTZjNiVlh4MU9KNXBLVHJjOXctLWI4LUo2QXl0YzIzSVdaSkRGRFgweEExSld5cUl3?oc=5>

### Cisco Systems stock has fallen amid AI jitters: will it bounce back soon?
- Summary: Cisco shares drop due to AI concerns, questioning rebound prospects.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPZDcyb3dicVY3bDJRMlJsbDVVYW5jVV9ralgwVGgwMV82M3RFUGlkY1JCTHkwUzZNXzd0TzRNM1FzbjNxc0JXd1VtUDRENDlGdU9uR3pMTmZkWm5uWnZxNVlSMXFiMzJ1NWM0UWs2djJyYTN2TXNST2NmOUY5c3JnZzQ2SVZwZm9aMUh4ZDRrWTlFTTQtQ0IzRFpkSldjU3pGREwtY3BkVGJRcjVIUDhiVTZMWDdrYllLd29fdDBvVzA1U29hUTBn?oc=5>

### What Will Decide Cisco Stock Over The Coming Six Months?
- Summary: Analysis of factors influencing Cisco stock performance in the next six months.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnV6YVM1Q3k3WG0yZ1NfR0Ficmt4TzJyNnIySDc2Z3duZVpvLXA2Y0UwRXBxbTRsb2d0TU5lRmRFQVBfVE9zMGR5eFYxamNJX3cyUTZNaDA3eklZWFFHU0lrUFotVDZWRmgwU2NfZVpRYU9ZZkNEbi1ma3BHZnF3WjVkRUxZQ1dXa2thM0ZBWkNUR2VoWUVaRExfY1FKbzROdmZhYjlIakNxOWVTODlxMGU4MHgxX0U?oc=5>

### Why is Cisco Systems stock surging today?
- Summary: Explores reasons behind today's surge in Cisco stock price.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOVFBrMkNyZE1mdzBKYlBfWU5McDZhOTN3TUFTaFYyeDJtWGRTREJjb3U5Nng1Uk8wZ0lRd2RQeWJaTXRZMWp2T19zV25VMWlUU0Vhb2llWFFlTU51TWxYbTZudmMyTExMNmcyOUdra0pzaGhKOEUydmxMLTVoSExVdUNyZWJ2STdYNU1jQS1FQmRaZ2JfNjl3OHU1a1loMDNMMktVSA?oc=5>

### How the NSA and AI Panic Are Creating a Rally for Cisco Stock Today
- Summary: Examines how NSA and AI concerns are driving a rally in Cisco stock.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxORURMcWpwSEIzdV9EX29fVkFVbWNnSHNPM2FYdzhKUHNhY3hUYzRPcFl2Z1JlZllyX1pacDVwSWljMlZlNTU1Q1lZMzd4dGVkZy1UTzR6ekVGcVJMSHZ2cUpkTUZfcHVOTkRzamo0QXc4VXBZMVBlellpM3ppWWlqS2otNjRSNUpuanlYWG03dG54dw?oc=5>

### Learn Why The Bull Case For Cisco Stock Could Change Following Earnings Estimate Upgrades
- Summary: Discusses potential shift in bullish outlook after earnings estimate upgrades.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQOU9UM3UxaTJHUHp3dF9aTmZCd0drNGdva2xJQU9NZ09LaUFPeFhqRW1od1BXd1ZpWmppXzVHT0V2VktrVGJGWEc4V1U2SnYtY3JPOEV1TGJBb29McEozb2JqN1Z5VlMyRWRnNGZycE90Rmc2ZFV0U091QktTVVpfMjlzckREVGRiSFh6cVZxWWo1dWlE?oc=5>

### Cisco Systems, Inc. (CSCO) Stock Forecasts
- Summary: Provides forecasts for Cisco stock performance.
- Date: 2026-12-05 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPNFFHV0EybmREVzR2SkJvLXdvU2hPZS0xNGk1ZGtnNDNraVd2R01NMmx0QXl0RHZqWWllcGdDR1F6VVFia2V2ZDVqbE9hTHlqcC10N0xTRnlVYnhJS21oWUxOZU0wemV2M2ZQTkJLdVllNGdXc1RCTVItYnBjRkRaZXdjbElReGtBR2J3LXFNUjM?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **29.43** | **8.44** | **21.83** | **24.40** | **436,192,444,416.00 USD** | **44.53** |
| ANET | 51.26 | 14.69 | 42.84 | 58.50 | 241,562,533,888.00 USD | 48.69 |
| FFIV | 31.62 | 5.62 | 22.99 | 13.30 | 22,539,857,920.00 USD | 59.55 |
| HPE | 14.32 | 2.10 | 8.43 | 50.30 | 57,864,519,680.00 USD | 91.87 |

Peers fetched as_of: 2026-12-07; CSCO reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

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
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQX0pYQVFmS2kyT2ZvNnNVc3ROWTc4alpUNnpPc19VdVpCc3dxWElScWdfMDV3MnZLYUJjOWpWaE9GSVMySkRaeUFJSndBSkc0QVk5bTVEcjhtNU02aE9aZnlVd2Q3OHJNdU1CT2hJVklzWjZGUmpzSlFURG82djU5NW9TWUdwZ3NjOF8tMGJIb3NwX25VT2dR?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPSzdFNkJ6dzE3Yl9IOTRKWTdUT2Z5WlZQbEdwVUdwLVV5eVU5TkF0bTdlNjE3VmtRM2hXTWpZU0o4QWZBQnVmcDVmbzFCenJjdDlrX1l4c3JFWm10VGxlMTZLUUt4RW5jeURNY3h2MUVhMVN0UEtrZmlGS1hadEdNNEoyN2hvYloxRHl5Nks5RnJLbW9EYmR3SlprT1V5em92VU5ZcHI4M3ZLd3QzcHZlQUFINA?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQcDczbV81TFF5QmNpRmNRVm4xMXAtTkRUa3ItY2ZUR0JuSG1qLXBxMUhmd0VSVThqdWpxeTJpeW5SNDc2R1M3U3JuMGZkT0FhajRCT19SZE1WV05IcGNrcXR3emJlLUFLZDRVSkN4NEhieWU1VmJlUllMU3EzYmkwVFdnUEJzZGVDZ2xV?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPd21PZzN5ck8xNXhLcVpVOVBIWGlUSGJHWnpiN3d6bF9kbTlHTXROSVQtWlIzUHBRMFdPWDVKN29oZjB0MVBKT1AzYTR2cWRfWTVpUG5yNE5hZlJFRW9sR25VSnNtR004LWZQWDRzb081LUdVUjBnYWhjRXZjekNqR1lTaDZaRGhzQmRTa0RTR25EMWREeHhPWEo5UUtUQTA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPUERVV2dsUUwxSVpEb24yTWExSTVQNE15eGtxMV9hTzAtRXNIUy1iWmE3SUR2Z2hWbHQzb29zNWdVdFdnMTluMHJBSVIxbXFBak1GTkpzM3c1czRQd1BiTWtXb3NGZjJvTnFkckxObGFyaUNvQ0FnckExay1YeXBva1BPZkprMUhZOUQ3Qnlfcl9XUm5x?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOd1hzZGg1MkZNdlRDbjlTcGItRWtnUE1uUmRuUm16a1NMU0RCUXVSOHE4d0o5bWl2eXBORVFGTUdOUzZRWUVZTG44TWdfSVpjY2dRcDIxcmRDSHFkTFloSlozc1NLMjFacWczRnZscTBiTjhCV1UyM2cxSURXRjV1elRla0lPSVI0VE56cjIzV3hDaEV0Zzh3Z0hUUHQ1cUU?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOSXA3TGEycmxHQXgzeG1XcmhlSlJHNUR5eU5hcWRfaFk3b05zblJySk0ydDBxVm5id1ZPN3l2VGx4WGNWdzV2VC0tb3VLUmFSZndiUjkxc3RBSUZJeW5IelVncjJYUlNfaEhPakg1NEVEZTFHenRmem9vLUt0cjJiQlNXazF3WTZPcDdONmNLUXFFMzR2bC04d0I3U0pJd1c0Smkxd0ZyMzNycEIxSUJ5MndmRXlGRWVMM0dCcGRBZVY2V1lQNEw00gHMAUFVX3lxTE5ENk9NYzFFZEhmY01wVHVtZmpUNXZ3S2ExRG5xUE9Hb1YzdFE0SHFrZVJ6Qi1JNEJta1dyMVk2MjhHMEViMGgwNS10bjBhcFk5bkJKVGdlellHaWZfVkVTUjNRU015bmZsN3RGSVVoRGpyZVQ3QTZnOEpPM0RXQWxyUlctelBQWlNYOFJ4blV2N2FpVTRCN0dyU0YxWnlwNjRuYXozdGlZUnRGcDlJUEtwN3BHTi1Gdkl3c0FoNU5POUFsM2Y5RkwxWDVqMA?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNcWwtRHEzem1mS3pocW1GX0FlaDV5a3dod01tZEZRbnVDVVplN0xzZUx2SDN5Q0R0T2hfQVB1SWJZYUhXS2pycm5DMXFVUEstakR4R1NtVy1aU3N6RFBFWWJzd25rX1hnWkdpRExia2xZREdSWUVnVHk3R1FRVlNsaGx0a19pRHdPSkxYVGR5NTVHWkZ3aVpkVUZTeldPYWFNNWc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQUzVsV1JVMGgtRXZsWlIyRmtxWnQ4X1AyUUx5WF9MeWFRSjFxZUk1QjB0MFhxUEpmMWdGNGVfR3F2bkZKc1A4TDNpWGVmZEpLZy1nTXhnT0xfSHFtOGZEYkhBNlgxNUhkUmJKZGNFLWwtNHowSDI0NlpZcFhBMFo0S3YwM0VBWWwtdDA2emVHOEY1ZkR2NUdtTVV4OHFCR3dsMGc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNQ3g0YkY2ZVZLUjB4Sy1xQ0RESWpKZ0ZkZXk5ZHFrMU5LTVhmclVqaU5OZkZNWXV4TWtnVGFLSndSajBlMHRYSVQyMHljdU40UFV6eTdMSnAtd1hGWnhhbTJDajQ5Y09ybDBOZWltWENmdF9tM08xN1RfYUZ2UzlvdklxMVlOd3B4cWdiNXV0U1lJYjB0V0R4dnVNbV9oZnRnTHBMdHd1dVJWcnZ1OGE1dk1TR3ZqR1VKSWY5cmZKbE9oSDRaVVE?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE8wVG11dkpxLVk4UGNuR01mSG9XOVpqVGs2MGJWNkJ0M0lXOU9GbU1TSlNtVldld2NXNWJNNE1QcUp2SUFSeVJjX0lzYnhnZXJMLUl2RW13TFY?oc=5
- https://news.google.com/rss/articles/CBMiUEFVX3lxTE1UZlVLa01zMmY0cEZJV0piN2RnV2tuUVF3eGM5UDduNVNVU0Z1OU1WSGRvWHQ2MmxYbEZ6a0dqdlhpcTAxcDk5WDhOX1NHOU1U?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOU1ZEdF9paGtTTklpMG03RlhtX2U4dFpJN0JuWDlqZkREaUstck95LXFHSWdNYm5mYTB6dUozR0pSY0M3NVpkNEpBTkwzdjhsNGpSUTlPdGp1Tm9HRjNjM2ZRZTNub25GbXpES2dvdEpkLWhfeG9uakhvd2JlaFlPa1lRaGFBQkNmQXZ0WkJzUnJjVG5ndmFoM1ZZT0ZLRnJ2T1UwblRJMlNmbFVoenNUZHpyWElINHBP?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNd1lBTl9QMEFsLW9BRDl2Yi1YWktWcHFoME5VVlFITFd3Sjl1ZHlSNjRidDdfVWZfb3d1NzhEbFBNSW1TSjZVUF84SUtoTlR6WHdIZmx0YzNfVVQwX2lMX0djVVZpNGs1R2oybU9FZkt3bUl4aUJ5SmxqZ25ETWpuSG1IWUs0MUFGWTBFempVdlFhY0pCeURMNjdnY0pESkc1R2ZFUDZXRGlDMEY0alNfU3pCb2VqZUgyVG1zc0dGMXNOLU9yWjNuUmpwc0NQWW81aGxnQw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQNFBwRnNEZnJIVG42Z0NHVVlmS0RBblBRdzRsTlR1aUhIS3g1S2NzUEk3LXU0czBWbXVmUy01NVRINWtvTHZXc1YzbWV2YWhFQTMwVXQ5aXQxc08wdmtLMHBLR0lIZ3A5TjFTZjNiVlh4MU9KNXBLVHJjOXctLWI4LUo2QXl0YzIzSVdaSkRGRFgweEExSld5cUl3?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPZDcyb3dicVY3bDJRMlJsbDVVYW5jVV9ralgwVGgwMV82M3RFUGlkY1JCTHkwUzZNXzd0TzRNM1FzbjNxc0JXd1VtUDRENDlGdU9uR3pMTmZkWm5uWnZxNVlSMXFiMzJ1NWM0UWs2djJyYTN2TXNST2NmOUY5c3JnZzQ2SVZwZm9aMUh4ZDRrWTlFTTQtQ0IzRFpkSldjU3pGREwtY3BkVGJRcjVIUDhiVTZMWDdrYllLd29fdDBvVzA1U29hUTBn?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnV6YVM1Q3k3WG0yZ1NfR0Ficmt4TzJyNnIySDc2Z3duZVpvLXA2Y0UwRXBxbTRsb2d0TU5lRmRFQVBfVE9zMGR5eFYxamNJX3cyUTZNaDA3eklZWFFHU0lrUFotVDZWRmgwU2NfZVpRYU9ZZkNEbi1ma3BHZnF3WjVkRUxZQ1dXa2thM0ZBWkNUR2VoWUVaRExfY1FKbzROdmZhYjlIakNxOWVTODlxMGU4MHgxX0U?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOVFBrMkNyZE1mdzBKYlBfWU5McDZhOTN3TUFTaFYyeDJtWGRTREJjb3U5Nng1Uk8wZ0lRd2RQeWJaTXRZMWp2T19zV25VMWlUU0Vhb2llWFFlTU51TWxYbTZudmMyTExMNmcyOUdra0pzaGhKOEUydmxMLTVoSExVdUNyZWJ2STdYNU1jQS1FQmRaZ2JfNjl3OHU1a1loMDNMMktVSA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxORURMcWpwSEIzdV9EX29fVkFVbWNnSHNPM2FYdzhKUHNhY3hUYzRPcFl2Z1JlZllyX1pacDVwSWljMlZlNTU1Q1lZMzd4dGVkZy1UTzR6ekVGcVJMSHZ2cUpkTUZfcHVOTkRzamo0QXc4VXBZMVBlellpM3ppWWlqS2otNjRSNUpuanlYWG03dG54dw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQOU9UM3UxaTJHUHp3dF9aTmZCd0drNGdva2xJQU9NZ09LaUFPeFhqRW1od1BXd1ZpWmppXzVHT0V2VktrVGJGWEc4V1U2SnYtY3JPOEV1TGJBb29McEozb2JqN1Z5VlMyRWRnNGZycE90Rmc2ZFV0U091QktTVVpfMjlzckREVGRiSFh6cVZxWWo1dWlE?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPNFFHV0EybmREVzR2SkJvLXdvU2hPZS0xNGk1ZGtnNDNraVd2R01NMmx0QXl0RHZqWWllcGdDR1F6VVFia2V2ZDVqbE9hTHlqcC10N0xTRnlVYnhJS21oWUxOZU0wemV2M2ZQTkJLdVllNGdXc1RCTVItYnBjRkRaZXdjbElReGtBR2J3LXFNUjM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
