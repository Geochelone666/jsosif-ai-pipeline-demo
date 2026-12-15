# CSCO Intelligence Report

- ticker: **CSCO**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/CSCO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CSCO/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:23:40.467230+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 13, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/CSCO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 11 named publishers; 0 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 119.0100 |
| Return 1D (%) | 1.2162 |
| Return 1W (%) | 7.5651 |
| Return 1M (%) | 24.4354 |
| Return YTD (%) | 57.3585 |
| Return 1Y (%) | 55.8011 |
| Annualized volatility (%) | 39.6290 |
| Beta vs SPY | 1.3031 |
| Max drawdown (%) | -29.7448 |
| Sharpe (rf=0) | 1.3119 |
| Downside deviation (rf=0, %) | 26.7652 |
| Sortino (rf=0) | 1.9424 |
| Historical VaR 95% (1D, %) | 3.4828 |
| Historical ES 95% (1D, %) | 5.6537 |
| Correlation vs SPY | 0.5075 |
| Tracking error vs SPY (%) | 34.4651 |
| P/E (trailing) | 31.82 |
| P/B | 9.12 |
| EV/EBITDA | 23.42 |
| Revenue growth (%) | 24.40 |
| Forward P/E (estimate) | 19.78 |
| Gross margin (%) | 64.07 |
| Operating margin (%) | 27.17 |
| Return on equity (%) | 30.38 |
| Free cash flow yield (%) | 2.21 |
| MA50 | 105.7480 |
| Close vs MA50 (%) | 12.5411 |
| MA200 | 104.1882 |
| Close vs MA200 (%) | 14.2259 |
| RSI (14, Wilder) | 67.2068 |
| MACD (12,26) | 4.4344 |
| MACD signal (9) | 2.0399 |
| MACD histogram | 2.3946 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CSCO': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 119.0100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2162 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.5651 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 24.4354 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 57.3585 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 55.8011 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 39.6290 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.7652 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9424 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.4828 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.6537 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5075 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.4651 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3031 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -29.7448 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3119 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.7798 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 64.0740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 27.1720 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 30.3800 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2068 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 31.8231 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 67.2068 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.3946 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.5411 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.2259 -> Clearly above the moving-average trend level.

## TAILWINDS

### Cisco Systems Stock Rides A 5-Day Winning Streak To A 19% Gain
- Summary: Cisco Systems Stock Rides A 5-Day Winning Streak To A 19% Gain
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNeGZ4ZXVMbUJpeTBPMnVCMTRGV2M5UzctMmVUU1BwRmw4dldvbUdTaVhmTlMwRUxndFlNT0NYaHBEZTlfb1QxLVIxTlQwbWZQRFhVM0VJU3NmX2RLTGdaLWRxWGYzWkJTZEdPLUhhTEpHREo0RjQzc2dGckR0Y2tGRG1PYnFHWGl0cWVBQ2taallBaDlFd2R6LXkwcnJ0eWlyeWhTYzZiRnU5bzhKRmxIUDZsZ0JWOEFkNkw3akVmcw?oc=5>

### Cisco Systems Inc Stock (CSCO) Moved Up by 3.60% on Dec 11: What Investors Need To Know
- Summary: Cisco Systems Inc Stock (CSCO) Moved Up by 3.60% on Dec 11: What Investors Need To Know
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeXh0c3c3V0xwYUZNNU56VHp0cC1TSk9fRkVVNWRGVHhXTUZuR05DNlA5ZGJCSGxPUXo5QmtfcUtyZnhPT19JRFBkdDlMWnYtd3d2LTBndnZkSGcyOEV5cmJJbXRBSE50N1FTdE1iUTBYbUswaElZMUM1b010eXRQYlNDcmpaUF9tcTBn?oc=5>

### Is Cisco Systems (CSCO) Fully Priced After Its AI Push?
- Summary: Explores whether Cisco’s AI initiatives have fully reflected in its valuation.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOVnF3WGJvVDVvN0dfQllSZmNqRGhDREN2WWZrUks3WUEzQ2xTTkRweVlSdW1WVGlSaXc0MTRrbHJWel9kU0xzTHZ2d2k1R2hUX25pU0RWc19vNy02TzBhRTlIelNfVlc5Y251eGZFLW55eU5wa1RFZWVqSFF1djlnWVRkWlFUVV9vSFpFb1JTUThPcEgtZ0lKblFyM3Q?oc=5>

### Cisco Systems, Inc. (CSCO) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Provides key facts for investors considering Cisco.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQb1Q0cEdhei1QNFNJdVU0dXFxb1F0My1Bb1BjRU1MM0ZvcDhiTGR1WWw1Yk5KNlNYcktQN0loRTBGcTV4aDJiUVpidnNpcTVaMXh0NEFOU1FkeXR1UE1jRGU0R0hDRzNyRTN3SVFtME9zaG85SGx3b191clpkMWFyNzJFWWdUWGZINjRKWENKU1Y3Yk1TdjhDSnNTX0I?oc=5>

### What Was Cisco Telling You Before Its Stock Ran?
- Summary: Highlights Cisco's recent stock performance and investor sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNUXljNEI4clJJbjUwdWtVb0dJcENDdkpWanVueGFwMWxYZ3BYb3RVMTFyQm5VQk54Tl9Yay1ZdjBxb1cwM3BHUDIwQ1Jkd0VneXVoX05PTVdoMnM0TzJTcVdJNnVKT3NvMzFhb05fTTJXOHJQVml2RllwUXh2cDI2aWhmby1rdFY4SlNJcE50SzhSV2R3MWxFVEJfeERVRk9GU051UWlFYXQ4YXZqdHNr?oc=5>

### Why is Cisco Systems stock rallying today?
- Summary: Analyzes the recent surge in Cisco’s share price.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQdU9WTHZyenF3OWlka0xkLWVtR3dWMEV1UFM3bTM4WU90ZXNMZ1M1MDRHNDVQQVlYT0VncGNsalZtZG9fc0tXdmpTUmp1VjhlOHNGS0RBUkN5bmlDSS0xeHF5WlpNd3djSXhjek5kWkM3OVoxT251d3BqbmsxVEhrM3o0SzRERjloYjBFZTNlbzRScktlTE54eHNrX2xsNzVQeW5MaFBB?oc=5>

### What Could Still Lift Cisco Stock?
- Summary: Speculates on factors that could further boost Cisco’s shares.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPQ1l0QV9FWkU1WjFGVnpITXVTUXM1Wm5hYVZwVnpHS2hwLVM4YmtYMjlxaWtxZzJ0clFqMl9FY2daYl9KaVpNcXhvOWVsaXI5WDBOQ1NoWnVSMGhSWlF2Y2RCUWNCdUhvUk1nalFtcGNHQm91N3dtcVdYdmIyemxoRXJnTmpSWTNyUEF3NFBqazRiR3l2cjBUZHN3?oc=5>

### Why Cisco Systems (CSCO) Stock Is Up Today
- Summary: Shares rise due to positive market sentiment and recent corporate developments.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPVE5VbVJIODNWLVJDRDVSZTR1R25wSUtnQUFBN0g2SENhNGtoc0dMVkliU2pmOWYxQWlpYlJXd0d0YWFWMzEwWEZIUWlyNlVTdVhKSWEwTmFaWHpkcEIwLVhOUjRDeF9qaVFSN1FmSXhDQkdoYS1PYmZVRjVzZzlCUWtnUHo3Zw?oc=5>

### Cisco Soars 19% in a Week as the NSA Pushes Post-Quantum Encryption: “Time to Accelerate, Not Pause,” Cisco Says
- Summary: Cisco shares jump 19% amid NSA push for post‑quantum encryption, signaling strong demand for security solutions.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxQZ1c5c1BpUEtCZEpfMFhrMktOSXZlUmxPY191REFUVU0zSEc1MjJhS1NMVmhtT3pqVU1KSTNhd1FqbUgwNmpSVEtCM184UW1aRi1JcEp1TmpGbHhOVWYtUGxVVWs5YnJJUWNlT25NelJRa2pCRFRJZlFLNDByWUdzeS0xOXZfX3QxOXJOdVVsLW05QmM3Wm8tSFFOYnZvQlVRV0hIRmswWXdlaHMzVl9CV3hGQ0UyVjhtSFJTdnE5cU90N01lcmFZUEJLSmNSZw?oc=5>

### How the NSA and AI Panic Are Creating a Rally for Cisco Stock Today
- Summary: NSA and AI concerns are driving a short‑term rally in Cisco shares.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOR3JxbUNhcnVDX2FLMXNPbkhNMUFQMmxsNTBnRlQ4RXlRYllTT0lVaGRqNlZRQy1XSWFPdVVuZXZ0cWUwTUlMaS1CbkxJbzBfU2lFQmRLcXdfa3lIT05uR241ODYzbDlJMDBfMzktYlBrWXNqanJINGd3MDh5RzJGU1pCX3NXdDJSQm9QcWlRS3ZIblY5R1IwNks1Tk1nWXo3NTdGVDdSNDVEUW9INW1YNQ?oc=5>

### Cisco Systems Inc Stock (CSCO) Opened Up by 3.69% on Dec 14: Key Drivers Unveiled
- Summary: Cisco stock opened higher on Dec 14, driven by short‑term catalysts.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPYmREekxYcFdJVTM2MnBhWGdTZWxKMmpPZUtvaU96a01PQ1E1OGRuX2xGUGoyNEt3X1Q1Sk10QkMyQU8xTnNOcU9yLXNjOHRLVUk5aENuN3lob1ZjXzZ6dm8xWndkV2JlOWJQVWNyRDlvT1N0MVFGNEJab3k2UmRSY3g0NjhtelZmaTR3?oc=5>

## HEADWINDS

### Cisco Systems (CSCO) CFO Patterson sold 1,378 shares for $162K at an average $117.72 under a 10b5-1 plan
- Summary: CFO’s share sale may raise concerns about internal confidence in the company’s outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxORy16OFNRVlpSM2tRcVR0QVZ3TFpMQW5leTZZamJQNWVlRFVGeUo1WlhDX3BVNWVqNk5vSy03VndMbWxJUjFORExXQjc4RnFVVFI5bW84a3JLTWltZ1owMkhjd1VyOVVsZFEzUWpzV3ZmYVVsWlhLNGRzNHZNbU1MT3ZjY1Q0V0lIWnN2WjZubGN5TExDc3RISEp4Umo0eWFxcVk3NHJvUTJzZjVVV0E?oc=5>

## CATALYSTS

### Cisco Has Raised Its Dividend 62% Since 2017. Here's What $1,000 Invested Then Would Be Worth Today
- Summary: Cisco Has Raised Its Dividend 62% Since 2017. Here's What $1,000 Invested Then Would Be Worth Today
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNd1lBTl9QMEFsLW9BRDl2Yi1YWktWcHFoME5VVlFITFd3Sjl1ZHlSNjRidDdfVWZfb3d1NzhEbFBNSW1TSjZVUF84SUtoTlR6WHdIZmx0YzNfVVQwX2lMX0djVVZpNGs1R2oybU9FZkt3bUl4aUJ5SmxqZ25ETWpuSG1IWUs0MUFGWTBFempVdlFhY0pCeURMNjdnY0pESkc1R2ZFUDZXRGlDMEY0alNfU3pCb2VqZUgyVG1zc0dGMXNOLU9yWjNuUmpwc0NQWW81aGxnQw?oc=5>

### What Will Decide Cisco Stock Over The Coming Six Months?
- Summary: Analysis of factors influencing Cisco stock performance in the next six months.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnV6YVM1Q3k3WG0yZ1NfR0Ficmt4TzJyNnIySDc2Z3duZVpvLXA2Y0UwRXBxbTRsb2d0TU5lRmRFQVBfVE9zMGR5eFYxamNJX3cyUTZNaDA3eklZWFFHU0lrUFotVDZWRmgwU2NfZVpRYU9ZZkNEbi1ma3BHZnF3WjVkRUxZQ1dXa2thM0ZBWkNUR2VoWUVaRExfY1FKbzROdmZhYjlIakNxOWVTODlxMGU4MHgxX0U?oc=5>

## RISKS

### Cisco (CSCO) Must Patch Actively Exploited Email Gateway Flaw Under CISA Order
- Summary: Cisco required to patch a critical email gateway flaw under a CISA order, posing a significant security risk.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNSHV0SWRGTjNBaFpPQ0MwRF80Rl9ycTlibGpDQzhlY1YtVmU4X0dqY2E3OVdId2tyaGNTSnZlMTJOOEVQeDVlQXZBdHRUYzd2bEJOa2pMYl9FWlZ5RGlOV3UxaTFERmN5dU81ZUg5aUNUZUJiWXUyNVBnbWQ0QzlsN0ZCakdFMFFxTVdQV2t5bVdYN0FDN0E?oc=5>

### Cisco (CSCO) Gets Three Day Federal Patch Order Over Email Security Flaw
- Summary: Cisco receives a federal patch order for an email security flaw, highlighting a security risk.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNb05fbHl0aWpodF8xN0ZZRFFIUnk5UHJaUHAwQ29yeW5wMUdfSF94NnJZbEFjRXdOam9lTUNjN1A4bW9Ra2pzTHZPSTBnM084UE1Ed04xZDNaWDhaRkd6SVhrX0lxdzB5Q0dvcDhnY2RRdXZ6VDcwajhvZkttcGZuSGVBbHEwc1g4Z2NQS0JkV3AxTklHa3NpUE9MWk9pOWNla1VBZU44eFIxZmFfQUhzNjdEXzF0UTBRb3hxN3NIU01NNzdyVzE00gHMAUFVX3lxTE42NTZVYS1KNS1LYi1CZUNVTjdObG5wTGRjVHBmMUpEbldIWUNDOVBaWjMyLXdkU0F4cWFrNEsxN2dSX3hTQ0lRY0VEdDZYODU5U1Yxa1Y1Y3Y2dTgxZzVrcXowXzJ4ZlA5TmQtZHpodmhZYUo2UXliRmw1Qll3cWFUVWZnc1Ixcm1JVXBEWi1uV2d2clZLczNoZk9LU1cyX21jZkFnZGVKajVrVUdYZDVncTFqZ0o0WVloQi1EcmZ0WXc2RUdJV21MNjNPUQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CSCO** | **31.82** | **9.12** | **23.42** | **24.40** | **471,733,633,024.00 USD** | **55.80** |
| ANET | 51.83 | 14.85 | 42.37 | 58.50 | 244,247,265,280.00 USD | 51.68 |
| FFIV | 32.62 | 5.79 | 22.89 | 13.30 | 23,255,545,856.00 USD | 50.08 |
| HPE | 14.00 | 2.05 | 8.04 | 50.30 | 56,470,671,360.00 USD | 77.42 |

Peers fetched as_of: 2026-12-14; CSCO reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMivwFBVV95cUxNeGZ4ZXVMbUJpeTBPMnVCMTRGV2M5UzctMmVUU1BwRmw4dldvbUdTaVhmTlMwRUxndFlNT0NYaHBEZTlfb1QxLVIxTlQwbWZQRFhVM0VJU3NmX2RLTGdaLWRxWGYzWkJTZEdPLUhhTEpHREo0RjQzc2dGckR0Y2tGRG1PYnFHWGl0cWVBQ2taallBaDlFd2R6LXkwcnJ0eWlyeWhTYzZiRnU5bzhKRmxIUDZsZ0JWOEFkNkw3akVmcw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeXh0c3c3V0xwYUZNNU56VHp0cC1TSk9fRkVVNWRGVHhXTUZuR05DNlA5ZGJCSGxPUXo5QmtfcUtyZnhPT19JRFBkdDlMWnYtd3d2LTBndnZkSGcyOEV5cmJJbXRBSE50N1FTdE1iUTBYbUswaElZMUM1b010eXRQYlNDcmpaUF9tcTBn?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOVnF3WGJvVDVvN0dfQllSZmNqRGhDREN2WWZrUks3WUEzQ2xTTkRweVlSdW1WVGlSaXc0MTRrbHJWel9kU0xzTHZ2d2k1R2hUX25pU0RWc19vNy02TzBhRTlIelNfVlc5Y251eGZFLW55eU5wa1RFZWVqSFF1djlnWVRkWlFUVV9vSFpFb1JTUThPcEgtZ0lKblFyM3Q?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQb1Q0cEdhei1QNFNJdVU0dXFxb1F0My1Bb1BjRU1MM0ZvcDhiTGR1WWw1Yk5KNlNYcktQN0loRTBGcTV4aDJiUVpidnNpcTVaMXh0NEFOU1FkeXR1UE1jRGU0R0hDRzNyRTN3SVFtME9zaG85SGx3b191clpkMWFyNzJFWWdUWGZINjRKWENKU1Y3Yk1TdjhDSnNTX0I?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNUXljNEI4clJJbjUwdWtVb0dJcENDdkpWanVueGFwMWxYZ3BYb3RVMTFyQm5VQk54Tl9Yay1ZdjBxb1cwM3BHUDIwQ1Jkd0VneXVoX05PTVdoMnM0TzJTcVdJNnVKT3NvMzFhb05fTTJXOHJQVml2RllwUXh2cDI2aWhmby1rdFY4SlNJcE50SzhSV2R3MWxFVEJfeERVRk9GU051UWlFYXQ4YXZqdHNr?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQdU9WTHZyenF3OWlka0xkLWVtR3dWMEV1UFM3bTM4WU90ZXNMZ1M1MDRHNDVQQVlYT0VncGNsalZtZG9fc0tXdmpTUmp1VjhlOHNGS0RBUkN5bmlDSS0xeHF5WlpNd3djSXhjek5kWkM3OVoxT251d3BqbmsxVEhrM3o0SzRERjloYjBFZTNlbzRScktlTE54eHNrX2xsNzVQeW5MaFBB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPQ1l0QV9FWkU1WjFGVnpITXVTUXM1Wm5hYVZwVnpHS2hwLVM4YmtYMjlxaWtxZzJ0clFqMl9FY2daYl9KaVpNcXhvOWVsaXI5WDBOQ1NoWnVSMGhSWlF2Y2RCUWNCdUhvUk1nalFtcGNHQm91N3dtcVdYdmIyemxoRXJnTmpSWTNyUEF3NFBqazRiR3l2cjBUZHN3?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPVE5VbVJIODNWLVJDRDVSZTR1R25wSUtnQUFBN0g2SENhNGtoc0dMVkliU2pmOWYxQWlpYlJXd0d0YWFWMzEwWEZIUWlyNlVTdVhKSWEwTmFaWHpkcEIwLVhOUjRDeF9qaVFSN1FmSXhDQkdoYS1PYmZVRjVzZzlCUWtnUHo3Zw?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxQZ1c5c1BpUEtCZEpfMFhrMktOSXZlUmxPY191REFUVU0zSEc1MjJhS1NMVmhtT3pqVU1KSTNhd1FqbUgwNmpSVEtCM184UW1aRi1JcEp1TmpGbHhOVWYtUGxVVWs5YnJJUWNlT25NelJRa2pCRFRJZlFLNDByWUdzeS0xOXZfX3QxOXJOdVVsLW05QmM3Wm8tSFFOYnZvQlVRV0hIRmswWXdlaHMzVl9CV3hGQ0UyVjhtSFJTdnE5cU90N01lcmFZUEJLSmNSZw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOR3JxbUNhcnVDX2FLMXNPbkhNMUFQMmxsNTBnRlQ4RXlRYllTT0lVaGRqNlZRQy1XSWFPdVVuZXZ0cWUwTUlMaS1CbkxJbzBfU2lFQmRLcXdfa3lIT05uR241ODYzbDlJMDBfMzktYlBrWXNqanJINGd3MDh5RzJGU1pCX3NXdDJSQm9QcWlRS3ZIblY5R1IwNks1Tk1nWXo3NTdGVDdSNDVEUW9INW1YNQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPYmREekxYcFdJVTM2MnBhWGdTZWxKMmpPZUtvaU96a01PQ1E1OGRuX2xGUGoyNEt3X1Q1Sk10QkMyQU8xTnNOcU9yLXNjOHRLVUk5aENuN3lob1ZjXzZ6dm8xWndkV2JlOWJQVWNyRDlvT1N0MVFGNEJab3k2UmRSY3g0NjhtelZmaTR3?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxORy16OFNRVlpSM2tRcVR0QVZ3TFpMQW5leTZZamJQNWVlRFVGeUo1WlhDX3BVNWVqNk5vSy03VndMbWxJUjFORExXQjc4RnFVVFI5bW84a3JLTWltZ1owMkhjd1VyOVVsZFEzUWpzV3ZmYVVsWlhLNGRzNHZNbU1MT3ZjY1Q0V0lIWnN2WjZubGN5TExDc3RISEp4Umo0eWFxcVk3NHJvUTJzZjVVV0E?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNd1lBTl9QMEFsLW9BRDl2Yi1YWktWcHFoME5VVlFITFd3Sjl1ZHlSNjRidDdfVWZfb3d1NzhEbFBNSW1TSjZVUF84SUtoTlR6WHdIZmx0YzNfVVQwX2lMX0djVVZpNGs1R2oybU9FZkt3bUl4aUJ5SmxqZ25ETWpuSG1IWUs0MUFGWTBFempVdlFhY0pCeURMNjdnY0pESkc1R2ZFUDZXRGlDMEY0alNfU3pCb2VqZUgyVG1zc0dGMXNOLU9yWjNuUmpwc0NQWW81aGxnQw?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPUnV6YVM1Q3k3WG0yZ1NfR0Ficmt4TzJyNnIySDc2Z3duZVpvLXA2Y0UwRXBxbTRsb2d0TU5lRmRFQVBfVE9zMGR5eFYxamNJX3cyUTZNaDA3eklZWFFHU0lrUFotVDZWRmgwU2NfZVpRYU9ZZkNEbi1ma3BHZnF3WjVkRUxZQ1dXa2thM0ZBWkNUR2VoWUVaRExfY1FKbzROdmZhYjlIakNxOWVTODlxMGU4MHgxX0U?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNSHV0SWRGTjNBaFpPQ0MwRF80Rl9ycTlibGpDQzhlY1YtVmU4X0dqY2E3OVdId2tyaGNTSnZlMTJOOEVQeDVlQXZBdHRUYzd2bEJOa2pMYl9FWlZ5RGlOV3UxaTFERmN5dU81ZUg5aUNUZUJiWXUyNVBnbWQ0QzlsN0ZCakdFMFFxTVdQV2t5bVdYN0FDN0E?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNb05fbHl0aWpodF8xN0ZZRFFIUnk5UHJaUHAwQ29yeW5wMUdfSF94NnJZbEFjRXdOam9lTUNjN1A4bW9Ra2pzTHZPSTBnM084UE1Ed04xZDNaWDhaRkd6SVhrX0lxdzB5Q0dvcDhnY2RRdXZ6VDcwajhvZkttcGZuSGVBbHEwc1g4Z2NQS0JkV3AxTklHa3NpUE9MWk9pOWNla1VBZU44eFIxZmFfQUhzNjdEXzF0UTBRb3hxN3NIU01NNzdyVzE00gHMAUFVX3lxTE42NTZVYS1KNS1LYi1CZUNVTjdObG5wTGRjVHBmMUpEbldIWUNDOVBaWjMyLXdkU0F4cWFrNEsxN2dSX3hTQ0lRY0VEdDZYODU5U1Yxa1Y1Y3Y2dTgxZzVrcXowXzJ4ZlA5TmQtZHpodmhZYUo2UXliRmw1Qll3cWFUVWZnc1Ixcm1JVXBEWi1uV2d2clZLczNoZk9LU1cyX21jZkFnZGVKajVrVUdYZDVncTFqZ0o0WVloQi1EcmZ0WXc2RUdJV21MNjNPUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
