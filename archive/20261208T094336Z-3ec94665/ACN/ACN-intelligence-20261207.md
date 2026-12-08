# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:56:21.209127+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 5, 'ai': 14, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 9 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 32.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 247.9500 |
| Return 1D (%) | -3.3823 |
| Return 1W (%) | 4.0277 |
| Return 1M (%) | -4.8177 |
| Return YTD (%) | -4.9238 |
| Return 1Y (%) | -4.3139 |
| Annualized volatility (%) | 51.1377 |
| Beta vs SPY | -0.0335 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | 0.1703 |
| Downside deviation (rf=0, %) | 35.7900 |
| Sortino (rf=0) | 0.2433 |
| Historical VaR 95% (1D, %) | 4.7187 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0099 |
| Tracking error vs SPY (%) | 53.4790 |
| P/E (trailing) | 18.29 |
| P/B | 4.68 |
| EV/EBITDA | 11.08 |
| Revenue growth (%) | 6.20 |
| Forward P/E (estimate) | 15.61 |
| Gross margin (%) | 32.05 |
| Operating margin (%) | 16.42 |
| Return on equity (%) | 26.02 |
| Free cash flow yield (%) | 7.29 |
| MA50 | 232.0880 |
| Close vs MA50 (%) | 6.8345 |
| MA200 | 188.0921 |
| Close vs MA200 (%) | 31.8237 |
| RSI (14, Wilder) | 55.0331 |
| MACD (12,26) | 2.5429 |
| MACD signal (9) | 1.6922 |
| MACD histogram | 0.8508 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 247.9500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.3823 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.0277 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.8177 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.9238 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.3139 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.1377 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 35.7900 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2433 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7187 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0099 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 53.4790 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0335 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1703 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.6075 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0500 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4190 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.0250 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.2945 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.2854 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.0331 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.8508 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.8345 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 31.8237 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture Stock (ACN) Rises After Americas CEO John Walsh Is Terminated
- Summary: Accenture Stock (ACN) Rises After Americas CEO John Walsh Is Terminated
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOcm9NRGJsd2hfMzkyVVc3M3RRNC1mTm1QX3RDbkFNTktQaWlSN19zQllHSDQzLVJ1cml5REdVWHVtNjBaWHMzVENZdDdGQzBVSTN1VU1oSDRHendlMHlXTzBYa1pMcFE4M3gyQ0Fyd1hFVEVDN1J2b0U3NGFSVVl0dTNoN0FfRW1ic1JjQVktTThJWVJPWEZma3RDU3RNVzJX?oc=5>

### Accenture (ACN) Shares Surge Nearly 50% in Q3 as Growing AI Services Counter “AI Victim” Narrative
- Summary: Accenture (ACN) Shares Surge Nearly 50% in Q3 as Growing AI Services Counter “AI Victim” Narrative
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNc3ZqcGtpNVZKMjVqTDdSaVhZbk9tVDQ1RkxYdEk0Vi1QMnRIVUhBTGpaOVV2TlhndDVyQ2EtTlBzMzlhSHF3MzNkUzFrM2lJdmYtbkNxRVd5Umk0RnVjQ19uT0t2LXVrTGllblNOb1dxa0FRMGdzVFMxcFNlTVJDNlBMS1E0dnFxZ2hXdG9mdFducE01blo4X1BkNFAxNzA?oc=5>

### ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Summary: ACN Stock Rises 25.6% in Three Months: Here's What You Should Know
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOb0V3S2ZGRnlfR1I5X2M4M3JHdzczVnZ3MFZ5eHdOXzVoOTFnbDFSMEEwbHVPUG1lVjFpbTRRdWdIM0RQcFF5Rm1uUzZmUmZSU1E2OUdnX0trWWZ1aS1QTlI5c3htNW10QWdqU1A1ekU5a09VV09LWWk2YmlIdWxDMFgtNzdHZ1I5RGlRQmFn?oc=5>

### How Much Upside Is Left In Accenture Stock?
- Summary: Analysts discuss potential upside for Accenture shares.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNdUZ6SzIwd05uMXZLXzVqelJTVDlYWXdFOG5IeGVIN0RRN0FhZXVPVGFiUkJ5QVpTdHhhaVRRNmVrNG94bHlYT2hwOVJEQklxajJ1S3hUSHpybTN1WmJJQU9oOHlXd1hEYkVHSmxMSUpSakVZdndHQnc1dEpkY2QtMUFmRUJnZGI0bkpWU0p0UXhURHl2MXBmTGxWSmRLQUhSbDJLSg?oc=5>

### Accenture (ACN) CFO Park buys 3,369 shares at $257.53 each through its voluntary equity program.
- Summary: CFO purchases shares, signaling confidence in company value.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPc0FDRGxFMmtzUFZJazVIQ1gwVkNXc2tMT2FuYmFIbjVLN2V3bENLZHZldEIxSmZPSjdETTR0TEV1VTlOVi14WFdfMnN6T2txaFFBUVRudmszTEZuTVhKYTdkamRpeV9xWlVxYVB0RU5PdzJHOC1mWVlmeDlEN2ZPaGQ4WUgtazJtdkQyZlhkMFEtQmpEZ2xfWXZzOFlJNndHcUl1Ykk3VE1Hdw?oc=5>

### Accenture (ACN) Americas CEO Walsh buys 3,368 shares at $257.53 each through the company’s equity program.
- Summary: CEO buys shares, indicating management confidence.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOSFFCb19QSF9GOUxDNHFKS3JGanB1ODdEd1ZFZHJZLVVHeVctUEUwUXZscmdPTHVkLU9PRG5xOHZGSElkbkVSZkZvdTN3aU93Y0w2T0hmTFl1QTB4WV80YjFFQkhpTFBvdDJNby1STEpDcWVwU09FLWFiTGtOdkdVVGtub1hfbEpOcF9EazB1elZTRHZkMVh3MDdXdGxhRjUwdnFWYXNPbkVzQQ?oc=5>

### Through a voluntary equity program, Accenture (ACN) general counsel Unruch acquired 3,369 shares.
- Summary: General counsel acquires shares, reflecting internal confidence.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOazhaejRaek1Jb2VhS1IyQ3B4TEJ0SjdEUlU5VHJKWHI4X0JZWHhHQ1ZiMjNyNG9nZC1fYlJ1bTlMRU1ZZmdmSEZmbXEtakN0bklKOFJFZWtXQ1VMV2F1aFdkV1F1Vlg2ZndkQ2dJM2ZpZENjX0I1SVZBX0lYbjczVFBOTmd4TWFpRlVEU180eVI2NV9yMXdlNWRxd1FMWmdZdDJVNVVFMTRRdw?oc=5>

### Accenture (ACN) HR chief Clifford buys 1,518 shares through its Voluntary Equity Investment Program.
- Summary: HR chief purchases shares, showing confidence in company prospects.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQTEl0TWtLemZ6aWNnenoxbHhUSXFHTDFXYVVwaDBrUUhMOTl2UHRDandHRTVfTjJzSnI1SlNVSjlHeDU5T05JWVVDVmhveWkwWkJLaGxpX3JvTXg0REtTVDhFYzBKSFBvek4yVU9LRDhqUHpULVNmejhDbTdTc0Q5dVdRWGN5SzluLWNaQkJxVDdzcnNEa2lybW1rLVNzQ2RSQmlfU0hpbFVhdw?oc=5>

## HEADWINDS

### Accenture stock slips after Americas CEO fired for policy breach
- Summary: Accenture stock slips after Americas CEO fired for policy breach
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXh3TEY0WmpGYXhiNzlBb2FuaHN1eTZqeGpadHJjOUg0MEJSVmd2dTFoZmdfQmhMSmVEUXp4QkdQODhNaFVfQ1RsQzk0ZS1LQWVfeFVfelh4d2xoTDlGNWxSVHVxVDc2d1hZTTRqekZBRXlfZ1FIWkxnZ2FTMGtFZ0hVQ0N6VkI1M2FDT0Z2V2VUZ2U4eFMzRnI0RWhTSHktNjB5MUhyTEN6MWFiZ3VpVEliUHVlN2tJc1kzUEhXb1F0cEFE?oc=5>

### Here's Why Accenture (ACN) Fell More Than Broader Market
- Summary: Accenture shares dropped more than the broader market.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQcXhDQTE2R3FtTm9HbUVGa3ZUd3kwN0s4YlQ2VTgtbWFGYkVQT3gzc0N2QTNmZ1ZoT3VILUJPbXctNkM2UU5mcjViZjRaOHZYTFJwN3p6eEZJTUxfcWVHc1ZmRUJ4RjdaVnlWa3Bia2tDQ2Ywd25XV0p2QVdwNlhrWEVBWGpOQmp0NWdPM1dnZmxJNGI3UjZDWg?oc=5>

### What's Going On With Accenture Stock Monday? (UPDATED)
- Summary: Uncertainty surrounding Accenture stock on Monday.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNY0xIdE9MejI4U2tpWjdDN2FxcTJ1SzFaMkhRcDU1cE5iSnBWbFhNLUFFWlJneGdmcnU3bEw1Tm1sMllrSnJ6ME03QnpMNzRKU1hwN1pfRXh5NlYwVlBfeTVjcGtLdDE1dVFZOFhUZEJIMUlzbmo3QUpWSnFwU1M2SWhheGNpeXR0SWJUVlEtZ3FRMmdfQzhUWDVsazZQZw?oc=5>

### Will CEO Firing Change Accenture Stock Narrative
- Summary: CEO firing may negatively impact Accenture stock narrative.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQN1hIY0JRRnRtcFpWcnpSM3lJTUN0bHU5Q2Z0NlJIMEZPUXRrVVNyMTN0Z2N6b2J3eUVGMU1rRlB5V25zWS0tYkpnZnE0ZWluV1poWXpnRkNBOGszTTlWQTdpaF8xcFQ4cVU2YmhFaXhpcEdIaXVCY2xfMmt5ZzVUZlJ0UHVtbTR6alhaSWk1ZUlhRFo3TDJGdnZ2WDhoUTA?oc=5>

### Accenture PLC Stock (ACN) Closed Down by 3.38% on Dec 7: A Full Analysis
- Summary: Stock fell 3.38% on Dec 7, reflecting market decline.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQZTRPclc4M2JmLUdYS1F2NndmZXZiY01VNmoxa1ZUeWRtYjE1X0NnN0IyMTVZSGhVVy01LUdoYjdHZXgtaWVjNks1T1FrdC1sRHM2d3kweVl0SjREQkJ1NHZ4Z3R2bENyM2FBUU9qRDN3MWlRUW9BUWdGbXREUHJtSGpCZnBqaVdvSVE?oc=5>

## CATALYSTS

### Accenture (ACN) officer Manish Sharma acquired 2,246 shares at $257.53 each through its voluntary equity program.
- Summary: Accenture (ACN) officer Manish Sharma acquired 2,246 shares at $257.53 each through its voluntary equity program.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNbG9ndU0zSFl3d0p2WnhESDhlWG5sTTBWQlpRYTZMSGQ0S01XT2pKS1RVbDN3V2w5VzlmZk0tcEdxa0YxcG16RF9Ld3NKQ0U4QllLMV9Ob05xYXJIQUNuOWUzZFYwd1dlZkpfbDhYSDFWXzB1RmYzMmx6UXYzbWpBSXlJVEplQTNKOWM2WHh3ZHc2Z2tDNjlSWjhueFRZLTBEaXVIdEtvTXF4dw?oc=5>

### Through a voluntary equity program, Accenture (ACN) officer Burgum buys 602 shares at $257.525 each.
- Summary: Officer purchases shares via voluntary equity program.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNcDFBVDRaY2pKUXJOckJrWDBGN2xKQUY1a1ZQMllpajd6eW1YNkEzeTR4OUVCY3dFazFONHpWYTZVNEx1bnBaMUwwQ1dVdHFCWHlidUFBcTJqYXFNZk1QNWtSTTNBbVNMX1lja0lTUW9TY05RenhCU1FzX2xsb0RQa3B4VXBDN3IwMGtPN2lTTWVkdzlwTnR3QlF1VW9RdDhZU0xHMExGUnJGdw?oc=5>

### Why Accenture (ACN) is Poised to Beat Earnings Estimates Again
- Summary: Accenture expects to exceed earnings forecasts, signaling strong financial performance.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPdUJhYkNLOGhLUDFiTC1jQ1pBNUNJSmltY2dlQW85Z3NKQXlMcWQ2dklnT09lZHN4T2ZrSjIzTTVjcDE3eGQ1MlBVU3U3Z3VVaEZmQlZpN2s3RDA2Z0RLbnVZUE1hc1MtN19iVnpqdkRVdVZXRmhoZnBGdmFlTmEzRWpOUXpUTWdyMU9Id2NQdTNGb0E5ZDYzTzd3?oc=5>

## RISKS

### How Far Could Accenture Stock Fall If Its Prices Keep Slipping?
- Summary: Speculation on potential further decline in Accenture stock price.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5>

### Accenture Terminates Americas CEO John Walsh Following Policy Violation and Appoints Manish Sharma as Successor
- Summary: CEO termination due to policy violation, leadership change may disrupt operations.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQOTk3NnVlcVdTLUJRbHdwNHRpaTA1b3k2LTYxeGYyb0hqc29lZE9zNjhmOWRxS19jOHhtdnNHbXRYUk54Rndxa0IyNkQ0ZjQyVlVicFYyNVEtYzVENUF3RVJNZkxwNy1BS3UwZ1ZqN2cwU3RyVjU3MFBqTkRFd1dqeFNFUVRSOGNSSFpOaTBCX0RSaVdBaXBuQ1ZzelgzU2ZxVDNfYTdB?oc=5>

### Accenture's new Americas chief keeps his strategy role
- Summary: Leadership shift in Americas may affect strategic execution.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQcnFWemxJV2xRbnNNZkI5TW1PNC1PMW5GRlRXLWNTNzRXNVVlWmJ1YWlNUlR6cHpRTzNHTmVpY3RHb1RPaXQzeVdlVFBqMWhqallrdDB1Ui04ckstTV81bXdvU19USWdGQkFnOENKc3pRdUQ2cEpkSWFJRjBTeTk0RUdsVmVlei1ybURzT2ZmNkNwMkFq?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **18.29** | **4.68** | **11.08** | **6.20** | **146,473,353,216.00 USD** | **-4.31** |
| IBM | 22.87 | 7.13 | 18.64 | 4.70 | 253,367,975,936.00 USD | -10.56 |
| CTSH | 11.66 | 1.94 | 7.09 | 4.60 | 28,556,304,384.00 USD | -19.01 |
| INFY | 16.27 | 10.33 | 21.18 | 1.40 | 53,387,702,272.00 USD | -25.48 |

Peers fetched as_of: 2026-12-07; ACN reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-01
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-16
- Revenue (latest available single quarter): 18,679,110,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- Net income (latest available single quarter): 1,991,267,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000049/acn-20260831.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMioAFBVV95cUxOcm9NRGJsd2hfMzkyVVc3M3RRNC1mTm1QX3RDbkFNTktQaWlSN19zQllHSDQzLVJ1cml5REdVWHVtNjBaWHMzVENZdDdGQzBVSTN1VU1oSDRHendlMHlXTzBYa1pMcFE4M3gyQ0Fyd1hFVEVDN1J2b0U3NGFSVVl0dTNoN0FfRW1ic1JjQVktTThJWVJPWEZma3RDU3RNVzJX?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNc3ZqcGtpNVZKMjVqTDdSaVhZbk9tVDQ1RkxYdEk0Vi1QMnRIVUhBTGpaOVV2TlhndDVyQ2EtTlBzMzlhSHF3MzNkUzFrM2lJdmYtbkNxRVd5Umk0RnVjQ19uT0t2LXVrTGllblNOb1dxa0FRMGdzVFMxcFNlTVJDNlBMS1E0dnFxZ2hXdG9mdFducE01blo4X1BkNFAxNzA?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxOb0V3S2ZGRnlfR1I5X2M4M3JHdzczVnZ3MFZ5eHdOXzVoOTFnbDFSMEEwbHVPUG1lVjFpbTRRdWdIM0RQcFF5Rm1uUzZmUmZSU1E2OUdnX0trWWZ1aS1QTlI5c3htNW10QWdqU1A1ekU5a09VV09LWWk2YmlIdWxDMFgtNzdHZ1I5RGlRQmFn?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNdUZ6SzIwd05uMXZLXzVqelJTVDlYWXdFOG5IeGVIN0RRN0FhZXVPVGFiUkJ5QVpTdHhhaVRRNmVrNG94bHlYT2hwOVJEQklxajJ1S3hUSHpybTN1WmJJQU9oOHlXd1hEYkVHSmxMSUpSakVZdndHQnc1dEpkY2QtMUFmRUJnZGI0bkpWU0p0UXhURHl2MXBmTGxWSmRLQUhSbDJLSg?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPc0FDRGxFMmtzUFZJazVIQ1gwVkNXc2tMT2FuYmFIbjVLN2V3bENLZHZldEIxSmZPSjdETTR0TEV1VTlOVi14WFdfMnN6T2txaFFBUVRudmszTEZuTVhKYTdkamRpeV9xWlVxYVB0RU5PdzJHOC1mWVlmeDlEN2ZPaGQ4WUgtazJtdkQyZlhkMFEtQmpEZ2xfWXZzOFlJNndHcUl1Ykk3VE1Hdw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOSFFCb19QSF9GOUxDNHFKS3JGanB1ODdEd1ZFZHJZLVVHeVctUEUwUXZscmdPTHVkLU9PRG5xOHZGSElkbkVSZkZvdTN3aU93Y0w2T0hmTFl1QTB4WV80YjFFQkhpTFBvdDJNby1STEpDcWVwU09FLWFiTGtOdkdVVGtub1hfbEpOcF9EazB1elZTRHZkMVh3MDdXdGxhRjUwdnFWYXNPbkVzQQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOazhaejRaek1Jb2VhS1IyQ3B4TEJ0SjdEUlU5VHJKWHI4X0JZWHhHQ1ZiMjNyNG9nZC1fYlJ1bTlMRU1ZZmdmSEZmbXEtakN0bklKOFJFZWtXQ1VMV2F1aFdkV1F1Vlg2ZndkQ2dJM2ZpZENjX0I1SVZBX0lYbjczVFBOTmd4TWFpRlVEU180eVI2NV9yMXdlNWRxd1FMWmdZdDJVNVVFMTRRdw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQTEl0TWtLemZ6aWNnenoxbHhUSXFHTDFXYVVwaDBrUUhMOTl2UHRDandHRTVfTjJzSnI1SlNVSjlHeDU5T05JWVVDVmhveWkwWkJLaGxpX3JvTXg0REtTVDhFYzBKSFBvek4yVU9LRDhqUHpULVNmejhDbTdTc0Q5dVdRWGN5SzluLWNaQkJxVDdzcnNEa2lybW1rLVNzQ2RSQmlfU0hpbFVhdw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOVXh3TEY0WmpGYXhiNzlBb2FuaHN1eTZqeGpadHJjOUg0MEJSVmd2dTFoZmdfQmhMSmVEUXp4QkdQODhNaFVfQ1RsQzk0ZS1LQWVfeFVfelh4d2xoTDlGNWxSVHVxVDc2d1hZTTRqekZBRXlfZ1FIWkxnZ2FTMGtFZ0hVQ0N6VkI1M2FDT0Z2V2VUZ2U4eFMzRnI0RWhTSHktNjB5MUhyTEN6MWFiZ3VpVEliUHVlN2tJc1kzUEhXb1F0cEFE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQcXhDQTE2R3FtTm9HbUVGa3ZUd3kwN0s4YlQ2VTgtbWFGYkVQT3gzc0N2QTNmZ1ZoT3VILUJPbXctNkM2UU5mcjViZjRaOHZYTFJwN3p6eEZJTUxfcWVHc1ZmRUJ4RjdaVnlWa3Bia2tDQ2Ywd25XV0p2QVdwNlhrWEVBWGpOQmp0NWdPM1dnZmxJNGI3UjZDWg?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNY0xIdE9MejI4U2tpWjdDN2FxcTJ1SzFaMkhRcDU1cE5iSnBWbFhNLUFFWlJneGdmcnU3bEw1Tm1sMllrSnJ6ME03QnpMNzRKU1hwN1pfRXh5NlYwVlBfeTVjcGtLdDE1dVFZOFhUZEJIMUlzbmo3QUpWSnFwU1M2SWhheGNpeXR0SWJUVlEtZ3FRMmdfQzhUWDVsazZQZw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQN1hIY0JRRnRtcFpWcnpSM3lJTUN0bHU5Q2Z0NlJIMEZPUXRrVVNyMTN0Z2N6b2J3eUVGMU1rRlB5V25zWS0tYkpnZnE0ZWluV1poWXpnRkNBOGszTTlWQTdpaF8xcFQ4cVU2YmhFaXhpcEdIaXVCY2xfMmt5ZzVUZlJ0UHVtbTR6alhaSWk1ZUlhRFo3TDJGdnZ2WDhoUTA?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQZTRPclc4M2JmLUdYS1F2NndmZXZiY01VNmoxa1ZUeWRtYjE1X0NnN0IyMTVZSGhVVy01LUdoYjdHZXgtaWVjNks1T1FrdC1sRHM2d3kweVl0SjREQkJ1NHZ4Z3R2bENyM2FBUU9qRDN3MWlRUW9BUWdGbXREUHJtSGpCZnBqaVdvSVE?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNbG9ndU0zSFl3d0p2WnhESDhlWG5sTTBWQlpRYTZMSGQ0S01XT2pKS1RVbDN3V2w5VzlmZk0tcEdxa0YxcG16RF9Ld3NKQ0U4QllLMV9Ob05xYXJIQUNuOWUzZFYwd1dlZkpfbDhYSDFWXzB1RmYzMmx6UXYzbWpBSXlJVEplQTNKOWM2WHh3ZHc2Z2tDNjlSWjhueFRZLTBEaXVIdEtvTXF4dw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNcDFBVDRaY2pKUXJOckJrWDBGN2xKQUY1a1ZQMllpajd6eW1YNkEzeTR4OUVCY3dFazFONHpWYTZVNEx1bnBaMUwwQ1dVdHFCWHlidUFBcTJqYXFNZk1QNWtSTTNBbVNMX1lja0lTUW9TY05RenhCU1FzX2xsb0RQa3B4VXBDN3IwMGtPN2lTTWVkdzlwTnR3QlF1VW9RdDhZU0xHMExGUnJGdw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPdUJhYkNLOGhLUDFiTC1jQ1pBNUNJSmltY2dlQW85Z3NKQXlMcWQ2dklnT09lZHN4T2ZrSjIzTTVjcDE3eGQ1MlBVU3U3Z3VVaEZmQlZpN2s3RDA2Z0RLbnVZUE1hc1MtN19iVnpqdkRVdVZXRmhoZnBGdmFlTmEzRWpOUXpUTWdyMU9Id2NQdTNGb0E5ZDYzTzd3?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPT00wU0w4QzlGM05ocDlpaVM3SkVUbXlKUE5lckNOTXplZVJxb21TTnRURnJYVkEwcTZrcVVxM1p4ZEIteXM4elJoYmFwYk93aGQxdm0xOG1ZRGphR1JfUkVua3Zlc2VKVV8tc2lxVHFUQjdKMVZBZEUxVVJNTHZ2d2p1OXd2UFhsclBWMlJDeUU0cE1zeGRrZjRoMDZmd0wwQU4tZFR3VVBxc0ZFeTdGMTg4MS1sMWlVcUl6aHdDVQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQOTk3NnVlcVdTLUJRbHdwNHRpaTA1b3k2LTYxeGYyb0hqc29lZE9zNjhmOWRxS19jOHhtdnNHbXRYUk54Rndxa0IyNkQ0ZjQyVlVicFYyNVEtYzVENUF3RVJNZkxwNy1BS3UwZ1ZqN2cwU3RyVjU3MFBqTkRFd1dqeFNFUVRSOGNSSFpOaTBCX0RSaVdBaXBuQ1ZzelgzU2ZxVDNfYTdB?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQcnFWemxJV2xRbnNNZkI5TW1PNC1PMW5GRlRXLWNTNzRXNVVlWmJ1YWlNUlR6cHpRTzNHTmVpY3RHb1RPaXQzeVdlVFBqMWhqallrdDB1Ui04ckstTV81bXdvU19USWdGQkFnOENKc3pRdUQ2cEpkSWFJRjBTeTk0RUdsVmVlei1ybURzT2ZmNkNwMkFq?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
