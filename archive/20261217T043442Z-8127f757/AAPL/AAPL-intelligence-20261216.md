# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:42:21.822267+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 14, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 9 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 326.5700 |
| Return 1D (%) | -0.3387 |
| Return 1W (%) | -7.2955 |
| Return 1M (%) | -7.4296 |
| Return YTD (%) | 20.5428 |
| Return 1Y (%) | 19.3357 |
| Annualized volatility (%) | 25.2594 |
| Beta vs SPY | 0.5843 |
| Max drawdown (%) | -12.7062 |
| Sharpe (rf=0) | 0.8291 |
| Downside deviation (rf=0, %) | 17.4101 |
| Sortino (rf=0) | 1.2028 |
| Historical VaR 95% (1D, %) | 2.1065 |
| Historical ES 95% (1D, %) | 3.5516 |
| Correlation vs SPY | 0.3584 |
| Tracking error vs SPY (%) | 24.4456 |
| P/E (trailing) | 37.03 |
| P/B | 42.34 |
| EV/EBITDA | 27.89 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 30.89 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.23 |
| MA50 | 345.5687 |
| Close vs MA50 (%) | -5.4978 |
| MA200 | 309.5345 |
| Close vs MA200 (%) | 5.5036 |
| RSI (14, Wilder) | 32.4341 |
| MACD (12,26) | -3.8275 |
| MACD signal (9) | -0.6685 |
| MACD histogram | -3.1590 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 326.5700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3387 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.2955 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.4296 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 20.5428 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.3357 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.2594 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.4101 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2028 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5516 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3584 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4456 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5843 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -12.7062 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8291 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 30.8873 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2264 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 37.0261 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 32.4341 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.1590 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.4978 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.5036 -> Clearly above the moving-average trend level.

## TAILWINDS

### 3 reasons Apple's $8.5 billion Micron deal is great news for Apple stock
- Summary: Apple's $8.5B partnership with Micron boosts supply chain and revenue prospects.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNb2E5UkhxTDRIOWVyemJmamh2cldyakRVZGpJOFBSSmVCdEJwR1RrNTd5SVExaENTc19velEzeVhXdklyc1ltUExlUnQtTWVDS0dyT2RmcDA4M1RNY3dyYS1BWlhvMHdER2RDdkgwcEtadUVVSGd2WEhmTWlXYTVvdks0TFZfemNmSlVXWUlYUU4tU0dNS2xvMG1NWFdsZDhXb3BpWWdyOXZ3Y0I2Y3BJX19yTEZ4SWxydVlyREd6WUo3SG9C?oc=5>

### Apple Rises 25% in a Year: Buy, Sell or Hold the AAPL Stock?
- Summary: Apple’s stock surged 25% over the year, indicating strong investor confidence.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPUFE1QTgySnRlazJaLS1ISDdPTTlUOWdxbGY5TmpxRnM0WGdpRmxtQU1waktYdWdYd05sdE5PSjhDekxUZW54eWVIbGF5THFGSjJudWttN3R4OXV6NGhQYnJyRzZhZW1nMkhZMldOVkJQbWtHaFl5WkxDR3hOWlZiaTFaWEtjQUZ0MFJXYTV5TDRrMUVFWnFiSjJmdlhjdTRvYjJFVndqOWtpTkUwQzJhUA?oc=5>

### Apple Stock Breaks Key Support: Is AAPL Heading Toward $300?
- Summary: Apple’s stock broke key support, suggesting potential upside toward $300.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNLUM3VmVtNE9lcEd6TmNkZ0htM1F6bkNTQl9WOU1HakgtbWdaZ0dkSlRUTGZfQzE2R3ZCTFgwcFNES0VoX1R6YVVOV1VycHh2MHVBRXo3eTdNRUdtN0Rqb1l3TG9xYVRVdDJFYkdTNEdJNmRlQWZiRFNkRXVUbV93bU1KMkpMLWk4NlBBUko3dDFxcXlqNERYVC1TdHVPVThIUjRjRXp1YnjSAa4BQVVfeXFMUFluend2alFQYjVKd181MEpRU29aS0JmTUlzd2I5N29KNW9Id1psOUhSUjdsZDNKMGo3UUpiakNReTFyZ0tkcFhLeWJiQWNzNE1BdjNlZGJvMlBlczJYTHkzSi1adWUzLUhnVEYwQVU1NjZldnh2aE8tR2h6TnhBUGUzN2NRd3BVY2hfaElOWnNiR3I0dlp5aTV1cXJyMGNTODJJUkNTNE53RWdBTGV3?oc=5>

### Apple Stock Could Outperform Again In 2027 Despite Smartphone Market Pressure, Citi Says — Raises AAPL Price Target
- Summary: Citi forecasts Apple outperforming in 2027, raising price target amid smartphone pressure.
- Date: 2026-12-14 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQMzVyVVBlemdkRnBWMjZyYVZQY3NGQWV3TW9GS240bVBkUmJFcTBlbnY5UTV0dDdrbk5JVFFCMzljVkZmbDZmTmNmTmw1RHNxeUVNSTNaNWtkVVBzaF8wRmt0TUtKVmpCaDNwY2ZtaVF1RFlXaFpseTNYU1VVVXJOREhDSUZHMWVtYlFuUGlSdEZwVHZfSXpmTWk4T2FfVVZ3?oc=5>

### Apple (AAPL): Disciplined CapEx Strategy and Double-Digit Segment Growth Drive Rebound
- Summary: Apple’s disciplined capital spending and strong segment growth signal a rebound.
- Date: 2026-12-15 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNRVhVODlUSDk4R3FuUk1QU05ZMDNLZEM3cHNvNHEzcmdaLUxpal9TR1ljQ1MzdmRRdU81dWZNUU5JYm5jck5mVHdwZUpLbUpKYnRTMi1wc0wzaFZzOUVLQlhBZnIwS2hleXFMdzNIWC1rdlR4UzdHM3RNaS11LUNHV2VUaDRqMWRmNmlqSi1FOEd4eVliejJWZmV6aUpDNVVHWWtFWQ?oc=5>

### Apple begins Mac mini final assembly in Houston (AAPL)
- Summary: Apple starts final assembly of Mac mini in Houston, expanding production.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQUUV3U05idDdRMXFHc3d0bFdHN0hBNjVNN0htQTVzY0phU1ZMV19lSThkUU03LTVrd2M2TUNGZlhMSUMyMU1IQnd6c2Y1NzZPR21SaFVGaUVKbkFEeHpYOVhSSU1IVkdLc25TM2x1U1pjMllMc3k5eWNsYU9pangtWTBOUTRiTXdKcGhHMEJn?oc=5>

## HEADWINDS

### Apple Stock Faces a New Test as Its $123 Billion Services Business Comes Under Pressure
- Summary: Apple Stock Faces a New Test as Its $123 Billion Services Business Comes Under Pressure
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQRTEtbGVzZURhTlBtRk1TUUpGcy1UN0hJSnJ6U0J3YlNGNjdzQXZrSjBjdkI4R05oZi1HRkxlbjExU3pTYjBwTGEwUDVBRWFfQlBHaTVkazZHMEpWVHFZeE93Sk9XTmNPc0NieGVRLXZSYm1pMl90SURHLWpUaW84VXhvbE14aG1BQ3RMYWxnTF9VMU5vZEE?oc=5>

### Apple delays new features for Watch over privacy concerns: report
- Summary: Apple postpones new Apple Watch features due to privacy concerns, delaying product rollout.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNRlVyY3pwNlA5REM1VmlDTXd2X3JYUVJGOGlfeDkxSWFrQXpMWkh4VFNqNVZCMFZTTmRKTUVDN1pLSmw1RHRDamd3UU1BQkYwcDRSRXA1TVNmZERzLVY5ZUU0aTNZQWgxZC05OUhPVmlvYURRSEptVV9uYXIwWHd1d1RZYzN0U3Zid291M0k1NzZVVlBpb1A3ZnlwZmVweVZVNjRTMg?oc=5>

### Apple Vision Pro fades away; unavailable at 99% of its US retail locations: report
- Summary: Vision Pro product unavailability limits sales and brand perception.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwJBVV95cUxQelNIZkE3b0JCQy1YYW5ockdHX0RJQlVvNVV6UkZTUUh4cEFKR2NTTHk4MHU3akV1Y21lNXRRRzB3R3pPTWhSQVBWU1BGUFlkMDJjemFzNElyVHdZRnZCbXNsd0J5ZkQzRmIzOFR5THNEM1hZa0FMY1M0VjM3bEJyOWVKcEMtbTB5NTVPRkxQRHB1SkVJZHlDdkxCVjhqN2F2VUxIQ1ZGOFpha0xrY1dZV0ROY1BvemJ5QTIwVTJtSFFlbWR0Q0hnYUgtWHpCTkUyeUxiY1NkZ1VQakJneEVrbDdOajJBbnVYU0FLa0FRZXBjUVFfUEJYSVNlQlhtaGlVX3ZONUlWaC1PZXB5aTk4?oc=5>

### Here's Why Apple (AAPL) Fell More Than Broader Market
- Summary: Apple’s stock decline outpaced the broader market, indicating potential headwinds.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOZi1aZ2ptRHU0a1VDS1Z0ZVQzeDNMR1VIR2I4aDZ1VmxIWHBkcmxBMG8yWmhmbWpRQkI2dXUyX3o2LThYVHcwN2JpLXVITDNrNXdoQnFFaTcySmdVaGRWaWhqSHo3aWE1WXlSLVk1WXlJM0xwNURVWjM0NDlxR2FfVUNYZUZibW5kVjAtRDFRNUI2b2U0?oc=5>

### What Citi Sees in Apple (AAPL) Amid Smartphone Market Pressure
- Summary: Citi highlights smartphone market pressure affecting Apple.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOektUREtSRFZXc0Y3MDFEWDFnQ1A1Umc2QTg1WjIzcGpDeTJ1UGJsWVVjQTZuZjBnSU55V21LTlpxbmsxZVJNQXdGYmFUMXI1WUYzZVZBVjFDSmNoU0E3UTZDaURjdkJuNEREWTgwU1laUkktXzNyQ094UGhWTld6dVpmWHhoaHZTX0oxVC1QemoyRmJp?oc=5>

## CATALYSTS

### Apple Has 6 Sell Ratings, More Than Any Other Big Tech Stock on Our List. Here's Why Some Analysts Are Wary
- Summary: Apple Has 6 Sell Ratings, More Than Any Other Big Tech Stock on Our List. Here's Why Some Analysts Are Wary
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxPRTNreXlXLWJuS0l1TFdfYUdFb2IzYUpzLWZ5TGtRbTd1Z2g1SFNkdHpFNXJCZjQzYWZZci1HSVFJLTFUeFB2a0EyeUJPOXJBVGExa2hLRDVRc2Z0b3huN2k0Q0U4dTNUUjNyWHhnbUxlNFZ3V19ERXIxSThZZUpaTjNobXZRVXcwOXNBbGZ3NWJrYmRzNnc5Y1ZiN3ZwN1gxcm15bHQwYjZnMnF3M0hIS1pzZnZIbDZvMmM3bDJLT0FnM21TNFBnbnNfb3V4SmNuOVVXc2w2RjdfT1BSY0Mta0Vn?oc=5>

### Apple plans product overhaul for iPhone’s 20th anniversary - report (AAPL:NASDAQ)
- Summary: Apple plans product overhaul for iPhone’s 20th anniversary - report (AAPL:NASDAQ)
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOTzBLal9jSG1aejRVandXeEJnV3UwaE5ZenRETnplZElCSEIwODFGWjFlTTQxOW5hUTRpM3FfYXQ2akotaWNha01kTERLSkgwU2RjbzNiSF9CLTZNbU9ZaG5UejV1YW9GVFJob01ESWdUODRHeHl0UVk5S3FkZUNxMXRrM2E3Wk04MXp4ZkRLemhxdmZuTlVUTXRKOC1wLUhELWlvR2NtZw?oc=5>

### Apple looks poised to outperform in 2027, Citi says (AAPL)
- Summary: Citi forecasts Apple will outperform in 2027, boosting investor outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNbkdmMFVrbEYtX3dwVE5Qc05JanFKQWE1ZnpsRXhIWU4takp4cHdjNzIybWpKYkNDV0NsOWlIakN5elBKMWFGektjU0xJVHVxRG56S2ZfLWllV3IzdHc5dEFfemxQbHhreDN6dFNJNWhwVzgweEIzd1Z0dWdJYVFYTk1XeHJKajdqcUh5amQxRTB1Zw?oc=5>

### Micron, Apple Strike $8.5B US-Made Memory Deal, With Production Set For 2028 — MU Stock Surges
- Summary: Apple and Micron agree on $8.5B US-made memory deal, production starts 2028.
- Date: 2026-12-16 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxPRk1RS2NDaEhDOXVlOTRUc1cxZEljV2ZEUm5RNjhJNk5lQWNUd2licDk0d0dkWTJMUlp4SEpoUkQ0OW1ybmRFc1VLSW1wcDRoX1FtYUpXSjNCXzh1bWtGellMRllsX0hVd1RKMV8tcjRjUjhlcGVTSDE0MkV5WWhyMmVmX3JwcnZPdHNqamt4Z3JHWWh6WXF0R0dldWVFQkc0OGpaR1FhVVhNQklBczlmdHJOd21sNTBLY1Z5NzBhOXlNdkFhRE9uaVJaV0hZZTE5cnJYSGNZNmltOVNSVVdyeURBOVA?oc=5>

### Apple pays, Micron pops, so who wins? Why Apple (AAPL) stock crashes 1.12% today as Micron (MU) jumps 6% o
- Summary: Apple shares fell 1.12% while Micron rose 6%, prompting speculation on Apple’s performance.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAJBVV95cUxOWTVfdWw1M2ROdHJFWjdxYUM0cXZ4bGF3RDlHUXl5Z3BQQ0xsaUdrRGhGT0NzZ0N3T2phRDlOcnBPZWNKeWcxQ0lRRHUyMThzZGhrVjdqX0xoLVdORGtaRHY2bGo5T1dGN0FMcW1VbXdNOXYzWFgzLThIa1RlRC1mYjZwUDlzcnZtR1gwLVpEb3hmUURZVnl2T1V5N1ZvZVdoRHEzeEtBNGxETC1hbng0S0hxLXZuczVSRDZLYTZTZ3NfOU1WYmxfbXljdUg0ZGY2OUNSUV9BUGt0RHhSUzNwS18xTjlBV2doYmJYaVozeGcwdElmWVpVUlZQbnJXOWpHV3hKSkxKUEYzUGVVWmt2ajZ5UEE2N2RkV1kyTUpMRXppV0hYamRMTnJyYjXSAbICQVVfeXFMTjk3eGpXLVFkWEYwVUNXMlVxcGNwb29ZXzQ0aEVJZlBXbS1xdGJIaEllenlCZDhNVThaVUU3MmM2Vk5KVFpEWTBZWXNLd1lXX1loMnM0OUFPQnl4dnRVMWJlY2hYd1N4eHFMVThtcTZtSlkySmVOVWFzVVhwaWFDSktpZnY1eDJZbmxWaG9TX090cWhPVFBIT05GaHNGa2RFd3pKVlg4ZWZYblVOQ2kyRHBZR2hfS192amxTTVJ1MXI3c0xQTkJPSkxnU2JrcW0zTUxFNXh2M19DN2NvMHNrZUtpMjRiaUpQTVIxR1lhSTZYSUROc01HOHZyRmpadHdCbTFkLWxkUmE2MEtFV056WGIwdGJHLVhTRzFTQzdFWkh3YjZoc1NFMGdLaWZmNFhkRGZn?oc=5>

## RISKS

### Apple: A Closer Look At Its Growth Equation And Margin Pressures
- Summary: Analysis highlights margin pressures that could constrain Apple’s growth trajectory.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOZXVBQk5OYVg4cExLNEJxWmRyb3lGaTdYRVdsSG5CRHVjdjg5UzQzMlpMMk91X25HaHoxMnFFUWxTMmppalQwYi1ObGZ1bVpBNGFqWHJpZ2dkQVh5eV9ZVGEzblNlenVnV1FRV3V4ZzFCb2k3ZGRtLXd4QjVIUkhQTGVkYVFoaDU3eUd4UWNsYVpST0R1Z1FTNC1peDRuV2RLUXZyVmpzcw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **37.03** | **42.34** | **27.89** | **11.70** | **4,745,774,759,936.00 USD** | **19.34** |
| MSFT | 22.04 | 6.67 | 15.58 | 18.80 | 3,136,007,700,480.00 USD | -10.62 |
| GOOGL | 13.89 | 4.96 | 17.11 | 24.70 | 3,270,203,932,672.00 USD | -13.00 |
| SONY | 18.39 | 2.66 | 0.29 | 10.30 | 143,364,194,304.00 USD | -6.84 |

Peers fetched as_of: 2026-12-16; AAPL reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMixAFBVV95cUxNb2E5UkhxTDRIOWVyemJmamh2cldyakRVZGpJOFBSSmVCdEJwR1RrNTd5SVExaENTc19velEzeVhXdklyc1ltUExlUnQtTWVDS0dyT2RmcDA4M1RNY3dyYS1BWlhvMHdER2RDdkgwcEtadUVVSGd2WEhmTWlXYTVvdks0TFZfemNmSlVXWUlYUU4tU0dNS2xvMG1NWFdsZDhXb3BpWWdyOXZ3Y0I2Y3BJX19yTEZ4SWxydVlyREd6WUo3SG9C?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPUFE1QTgySnRlazJaLS1ISDdPTTlUOWdxbGY5TmpxRnM0WGdpRmxtQU1waktYdWdYd05sdE5PSjhDekxUZW54eWVIbGF5THFGSjJudWttN3R4OXV6NGhQYnJyRzZhZW1nMkhZMldOVkJQbWtHaFl5WkxDR3hOWlZiaTFaWEtjQUZ0MFJXYTV5TDRrMUVFWnFiSjJmdlhjdTRvYjJFVndqOWtpTkUwQzJhUA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPX0xhTHF6cXI0LTBxcDRfU2RTNl9DTGdwUjU1R2Z1SGdGa1RXNldndjZhWjF3a1hReFpERXQyQ3JFN1lrTWs1MHp4Zml6V1l6Wk5oOEJDQi1TcE1DbjhVRU9BbjBBMWdiSm1nSHpmUmRyTXU2UWFobmxrVUNkSm9kVkZyTkRGM19aRkN4MVVEQ0hmSThwWDRCV0dGRnlCUQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNLUM3VmVtNE9lcEd6TmNkZ0htM1F6bkNTQl9WOU1HakgtbWdaZ0dkSlRUTGZfQzE2R3ZCTFgwcFNES0VoX1R6YVVOV1VycHh2MHVBRXo3eTdNRUdtN0Rqb1l3TG9xYVRVdDJFYkdTNEdJNmRlQWZiRFNkRXVUbV93bU1KMkpMLWk4NlBBUko3dDFxcXlqNERYVC1TdHVPVThIUjRjRXp1YnjSAa4BQVVfeXFMUFluend2alFQYjVKd181MEpRU29aS0JmTUlzd2I5N29KNW9Id1psOUhSUjdsZDNKMGo3UUpiakNReTFyZ0tkcFhLeWJiQWNzNE1BdjNlZGJvMlBlczJYTHkzSi1adWUzLUhnVEYwQVU1NjZldnh2aE8tR2h6TnhBUGUzN2NRd3BVY2hfaElOWnNiR3I0dlp5aTV1cXJyMGNTODJJUkNTNE53RWdBTGV3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQMzVyVVBlemdkRnBWMjZyYVZQY3NGQWV3TW9GS240bVBkUmJFcTBlbnY5UTV0dDdrbk5JVFFCMzljVkZmbDZmTmNmTmw1RHNxeUVNSTNaNWtkVVBzaF8wRmt0TUtKVmpCaDNwY2ZtaVF1RFlXaFpseTNYU1VVVXJOREhDSUZHMWVtYlFuUGlSdEZwVHZfSXpmTWk4T2FfVVZ3?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNRVhVODlUSDk4R3FuUk1QU05ZMDNLZEM3cHNvNHEzcmdaLUxpal9TR1ljQ1MzdmRRdU81dWZNUU5JYm5jck5mVHdwZUpLbUpKYnRTMi1wc0wzaFZzOUVLQlhBZnIwS2hleXFMdzNIWC1rdlR4UzdHM3RNaS11LUNHV2VUaDRqMWRmNmlqSi1FOEd4eVliejJWZmV6aUpDNVVHWWtFWQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQUUV3U05idDdRMXFHc3d0bFdHN0hBNjVNN0htQTVzY0phU1ZMV19lSThkUU03LTVrd2M2TUNGZlhMSUMyMU1IQnd6c2Y1NzZPR21SaFVGaUVKbkFEeHpYOVhSSU1IVkdLc25TM2x1U1pjMllMc3k5eWNsYU9pangtWTBOUTRiTXdKcGhHMEJn?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQRTEtbGVzZURhTlBtRk1TUUpGcy1UN0hJSnJ6U0J3YlNGNjdzQXZrSjBjdkI4R05oZi1HRkxlbjExU3pTYjBwTGEwUDVBRWFfQlBHaTVkazZHMEpWVHFZeE93Sk9XTmNPc0NieGVRLXZSYm1pMl90SURHLWpUaW84VXhvbE14aG1BQ3RMYWxnTF9VMU5vZEE?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNRlVyY3pwNlA5REM1VmlDTXd2X3JYUVJGOGlfeDkxSWFrQXpMWkh4VFNqNVZCMFZTTmRKTUVDN1pLSmw1RHRDamd3UU1BQkYwcDRSRXA1TVNmZERzLVY5ZUU0aTNZQWgxZC05OUhPVmlvYURRSEptVV9uYXIwWHd1d1RZYzN0U3Zid291M0k1NzZVVlBpb1A3ZnlwZmVweVZVNjRTMg?oc=5
- https://news.google.com/rss/articles/CBMijwJBVV95cUxQelNIZkE3b0JCQy1YYW5ockdHX0RJQlVvNVV6UkZTUUh4cEFKR2NTTHk4MHU3akV1Y21lNXRRRzB3R3pPTWhSQVBWU1BGUFlkMDJjemFzNElyVHdZRnZCbXNsd0J5ZkQzRmIzOFR5THNEM1hZa0FMY1M0VjM3bEJyOWVKcEMtbTB5NTVPRkxQRHB1SkVJZHlDdkxCVjhqN2F2VUxIQ1ZGOFpha0xrY1dZV0ROY1BvemJ5QTIwVTJtSFFlbWR0Q0hnYUgtWHpCTkUyeUxiY1NkZ1VQakJneEVrbDdOajJBbnVYU0FLa0FRZXBjUVFfUEJYSVNlQlhtaGlVX3ZONUlWaC1PZXB5aTk4?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOZi1aZ2ptRHU0a1VDS1Z0ZVQzeDNMR1VIR2I4aDZ1VmxIWHBkcmxBMG8yWmhmbWpRQkI2dXUyX3o2LThYVHcwN2JpLXVITDNrNXdoQnFFaTcySmdVaGRWaWhqSHo3aWE1WXlSLVk1WXlJM0xwNURVWjM0NDlxR2FfVUNYZUZibW5kVjAtRDFRNUI2b2U0?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOektUREtSRFZXc0Y3MDFEWDFnQ1A1Umc2QTg1WjIzcGpDeTJ1UGJsWVVjQTZuZjBnSU55V21LTlpxbmsxZVJNQXdGYmFUMXI1WUYzZVZBVjFDSmNoU0E3UTZDaURjdkJuNEREWTgwU1laUkktXzNyQ094UGhWTld6dVpmWHhoaHZTX0oxVC1QemoyRmJp?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxPRTNreXlXLWJuS0l1TFdfYUdFb2IzYUpzLWZ5TGtRbTd1Z2g1SFNkdHpFNXJCZjQzYWZZci1HSVFJLTFUeFB2a0EyeUJPOXJBVGExa2hLRDVRc2Z0b3huN2k0Q0U4dTNUUjNyWHhnbUxlNFZ3V19ERXIxSThZZUpaTjNobXZRVXcwOXNBbGZ3NWJrYmRzNnc5Y1ZiN3ZwN1gxcm15bHQwYjZnMnF3M0hIS1pzZnZIbDZvMmM3bDJLT0FnM21TNFBnbnNfb3V4SmNuOVVXc2w2RjdfT1BSY0Mta0Vn?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOTzBLal9jSG1aejRVandXeEJnV3UwaE5ZenRETnplZElCSEIwODFGWjFlTTQxOW5hUTRpM3FfYXQ2akotaWNha01kTERLSkgwU2RjbzNiSF9CLTZNbU9ZaG5UejV1YW9GVFJob01ESWdUODRHeHl0UVk5S3FkZUNxMXRrM2E3Wk04MXp4ZkRLemhxdmZuTlVUTXRKOC1wLUhELWlvR2NtZw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNbkdmMFVrbEYtX3dwVE5Qc05JanFKQWE1ZnpsRXhIWU4takp4cHdjNzIybWpKYkNDV0NsOWlIakN5elBKMWFGektjU0xJVHVxRG56S2ZfLWllV3IzdHc5dEFfemxQbHhreDN6dFNJNWhwVzgweEIzd1Z0dWdJYVFYTk1XeHJKajdqcUh5amQxRTB1Zw?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxPRk1RS2NDaEhDOXVlOTRUc1cxZEljV2ZEUm5RNjhJNk5lQWNUd2licDk0d0dkWTJMUlp4SEpoUkQ0OW1ybmRFc1VLSW1wcDRoX1FtYUpXSjNCXzh1bWtGellMRllsX0hVd1RKMV8tcjRjUjhlcGVTSDE0MkV5WWhyMmVmX3JwcnZPdHNqamt4Z3JHWWh6WXF0R0dldWVFQkc0OGpaR1FhVVhNQklBczlmdHJOd21sNTBLY1Z5NzBhOXlNdkFhRE9uaVJaV0hZZTE5cnJYSGNZNmltOVNSVVdyeURBOVA?oc=5
- https://news.google.com/rss/articles/CBMirAJBVV95cUxOWTVfdWw1M2ROdHJFWjdxYUM0cXZ4bGF3RDlHUXl5Z3BQQ0xsaUdrRGhGT0NzZ0N3T2phRDlOcnBPZWNKeWcxQ0lRRHUyMThzZGhrVjdqX0xoLVdORGtaRHY2bGo5T1dGN0FMcW1VbXdNOXYzWFgzLThIa1RlRC1mYjZwUDlzcnZtR1gwLVpEb3hmUURZVnl2T1V5N1ZvZVdoRHEzeEtBNGxETC1hbng0S0hxLXZuczVSRDZLYTZTZ3NfOU1WYmxfbXljdUg0ZGY2OUNSUV9BUGt0RHhSUzNwS18xTjlBV2doYmJYaVozeGcwdElmWVpVUlZQbnJXOWpHV3hKSkxKUEYzUGVVWmt2ajZ5UEE2N2RkV1kyTUpMRXppV0hYamRMTnJyYjXSAbICQVVfeXFMTjk3eGpXLVFkWEYwVUNXMlVxcGNwb29ZXzQ0aEVJZlBXbS1xdGJIaEllenlCZDhNVThaVUU3MmM2Vk5KVFpEWTBZWXNLd1lXX1loMnM0OUFPQnl4dnRVMWJlY2hYd1N4eHFMVThtcTZtSlkySmVOVWFzVVhwaWFDSktpZnY1eDJZbmxWaG9TX090cWhPVFBIT05GaHNGa2RFd3pKVlg4ZWZYblVOQ2kyRHBZR2hfS192amxTTVJ1MXI3c0xQTkJPSkxnU2JrcW0zTUxFNXh2M19DN2NvMHNrZUtpMjRiaUpQTVIxR1lhSTZYSUROc01HOHZyRmpadHdCbTFkLWxkUmE2MEtFV056WGIwdGJHLVhTRzFTQzdFWkh3YjZoc1NFMGdLaWZmNFhkRGZn?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOZXVBQk5OYVg4cExLNEJxWmRyb3lGaTdYRVdsSG5CRHVjdjg5UzQzMlpMMk91X25HaHoxMnFFUWxTMmppalQwYi1ObGZ1bVpBNGFqWHJpZ2dkQVh5eV9ZVGEzblNlenVnV1FRV3V4ZzFCb2k3ZGRtLXd4QjVIUkhQTGVkYVFoaDU3eUd4UWNsYVpST0R1Z1FTNC1peDRuV2RLUXZyVmpzcw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
