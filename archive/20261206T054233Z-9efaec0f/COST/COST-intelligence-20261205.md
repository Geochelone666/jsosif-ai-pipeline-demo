# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:52:53.159177+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 8, 'ai': 17, 'unknown': 0})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 36.0%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1105.0400 |
| Return 1D (%) | 0.8929 |
| Return 1W (%) | 0.6586 |
| Return 1M (%) | 8.5634 |
| Return YTD (%) | 32.5212 |
| Return 1Y (%) | 27.5628 |
| Annualized volatility (%) | 20.2008 |
| Beta vs SPY | -0.1733 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.3111 |
| Downside deviation (rf=0, %) | 13.3899 |
| Sortino (rf=0) | 1.9780 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6746 |
| Correlation vs SPY | -0.1295 |
| Tracking error vs SPY (%) | 26.7361 |
| P/E (trailing) | 53.23 |
| P/B | 13.68 |
| EV/EBITDA | 33.74 |
| Revenue growth (%) | 11.10 |
| Forward P/E (estimate) | 44.10 |
| Gross margin (%) | 12.77 |
| Operating margin (%) | 3.80 |
| Return on equity (%) | 28.40 |
| Free cash flow yield (%) | 1.38 |
| MA50 | 997.2924 |
| Close vs MA50 (%) | 10.8040 |
| MA200 | 955.2544 |
| Close vs MA200 (%) | 15.6802 |
| RSI (14, Wilder) | 69.5420 |
| MACD (12,26) | 27.7303 |
| MACD signal (9) | 29.7189 |
| MACD histogram | -1.9886 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1105.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8929 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6586 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 8.5634 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 32.5212 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 27.5628 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.2008 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.3899 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9780 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6746 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1295 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7361 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1733 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3111 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 44.1000 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7660 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7970 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 28.4020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.3790 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 53.2293 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 69.5420 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.9886 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 10.8040 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.6802 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Stock Is Gaining Friday: What's Going On?
- Summary: Costco Stock Is Gaining Friday: What's Going On?
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPb1dNYUFzeW1mcUFudHJVc20xNVo5SERVVHRZZ0RBUXVxMGRjVFc5c0YyWm01MjBNNkRoWnZaS0E5NHo0WDZwM2VVUUh0X2YwQ2owUXNSaXdGS0pEanZFNnotRnVXNUc2b0JxNGNDTW53TUhubXNUY3ZDZGEzNTdNVDFJNW5kcUNqc0MtSUpsNGZrbjJ6ZmQ5TUhqNFpmcHM5ZklzT2hwcWU?oc=5>

### Costco shoppers stock up in November as tech outages factor in (COST:NASDAQ)
- Summary: Costco shoppers stock up in November as tech outages factor in (COST:NASDAQ)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQNU5Ja3AzVUJLbW9vbk51RGVWTllvdjZyMFIxaV9EWVpYenB4MjQ5cnpRbDJBaC1sY1FKRUQ0enJwaHFnUXZucWxjbDllYVhpZGtzdG1YZW0tdEZFbUVwelJXdnpvQk9XTXVqR0VLdVk2OGFndllqQ1AzZVdfNDVUSDl6TFp0aUQ3RkZCbm1XV3h1M3Q0NndudEd6dVZnVldKNmc?oc=5>

### Costco shoppers stock up in November as tech outages factor in
- Summary: Costco shoppers stock up in November as tech outages factor in
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPbVZ1bDkwZ1I3MWtxbkhVQ040TXhQQTNLRzNvVXk5MGFyWnVENVF4LVpWWG5CcC1hZDE0SzItOWcwb2JrMHlCb3FEb0lFZ3FmQkZHYTVPZzhxZ2VSSk1reXlDRk9CYzJGb3Z4SEFVdm8wYWZQb19XNkh5WDBTNzJNbU5vTVZpcU1ZdjZyVDJFZDNNeHZnOUc1THpBdEZnSUQwMnlhRzRyYUdYYkJJZkxFV01ELXh0enFTZTVSb09mWE8ySTA?oc=5>

### Costco stock price target raised to $1,275 by BTIG on growth outlook
- Summary: Costco stock price target raised to $1,275 by BTIG on growth outlook
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOOGlXSHFXbzEyUXpRem1fODFMcmt2bDJVcmRsay1TMUVUQU53UDRQa0ZZVXlZUEpFLTN1T2lZcEh1a1NVNE4zWFZjU0hiWXJhSW5CSlAwd2dEMnlIT0RMMHZXQm12YkhvUElheW0yVmhiVFc5UVBaRnFMQjNiYV9UMDhVTWlEbmZuVHFkX21pWlp6TmtKZG5ma2xrYWdPMzVKVzNXWk1DTzFEWnV0aVZWTkRWVzJpcXVHaUQwM0dqNmpIMzAw?oc=5>

### Costco Is Sending Shareholders $13.3 Billion on December 4, Using 62% of Its Cash Pile for a $30 Check. Here Is What 100 to 500 Shares Earn.
- Summary: Announces large dividend payout to shareholders
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNTzJRdnloczR5NjZxQWpKU2xKZkYyM0Q4VmtQaWtSQkVVanlJTzljcjJfaDczUnNSeVZxN0hSQUYxSmNjeS1uRFR2c1U3bTQteWFtZFlvOHYzdWpMTnRoeEJpcDlla1IzSFFBNkw1MURwQkhfTDdlU1lMR1JTSE1QbkJvdnI4TjQ4Z2lzS3Y2ZHlLbzhtOENpQTFDcndXUQ?oc=5>

### Own Costco Stock? Its Pricey Report Days Lean Down
- Summary: Shares dip on report day, but price remains high, suggesting potential upside for long-term investors.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNZDd5VFNTX3VMWW9URWRPMUZSYm5Ca3hoNjdERTRSaVlXTEpYYTB0QTJIcWZvWUl0R0pWSkpWTzMyYXpIVVJsQXhzQjNDZzdyZ1B6bjVvMDVwT2FDTUNyQTZHcXBicE1oX3VDS0k3bkExTkc5QTc0NmNNaEtDV3M5V2pmVktDUmJEQ1p2ZDVSUm53SHFZdlljeVhnUkN5b0k0MnRjeUhoeGtYRDRGOWYw?oc=5>

### Costco Stock Could Deliver Another Strong Year for Shareholders
- Summary: Anticipates robust future shareholder returns
- Date: 2026-11-29 | Impact: high | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPYVB4THdDYkoxVk1FTHcyRkZtS3JwaGxvdDhwek9VNERpSEhWY0dHUU5fZURZYU5DOUNpVXVvTXdZdWNDTmFRYWlGcGF1bTJYcHkzN3hkS0ZwR203bnltYjVaR1lNTGN4Yk52SmZtT0F3OGx4RnZnSmVwTUhoSUhtbkdrYW9rX2NrcGVJYUdDUmRQcW04ZVplbFFtZlF2ZWRGemFtVDJ4MzRWc1k?oc=5>

### As Nvidia and Other AI Stocks Bleed Red for 2026, Powerhouse Costco Stock Is Up More Than 25%
- Summary: Costco shares surged over 25% amid broader AI stock decline, indicating strong investor confidence.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQY2dUTzRyT05wZjZHVnY0eFZVdUhRNlgxZ21hMi1BYWJ0RF9PYUNSZHdpNkZ2RTJIcnpmbVBRQmNUQjNxd2ltSmYyeUV3eE9NT0FhQkVyRGdhc2hhZnhEenN0MG9zVGtCS1ZWdGlaa1BOOEdmMUN4S0RnWkYtbjJaa05DM1FjSHJBZHNDbHpDWWxDTllobTZYUWMwMDhsMk5NcWVHN1AyY2I2UG9ZZ0Z2a0lpdTBmNWdhQlRNeDM0V1VDYUhKVjViaXo2SzFLNDBB?oc=5>

### Black Friday Push Could Be A Big Moment For Costco Stock (COST)
- Summary: Analysts suggest Black Friday sales could boost Costco’s stock performance.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNTzdtamhmdTZCNXdXZHpRWFFsaWdyUzNCb1dxSHNJZ1FGa0NXd25Cdm1NOEdvQUU4MXF2X1l6WUFrSU4ybE1MS1lCTGJZbG1TdzQwZVNGNHlEemZmZk5tbkFTSi03RVBDQ3REdnFwVGNrY0FscWtPaFRoeGtGeE10dXplOWszS1E3QXVRemllRDltejNDTnJ3?oc=5>

### Why Costco (COST) is Poised to Beat Earnings Estimates Again
- Summary: Company expected to exceed earnings forecasts, signaling robust financial performance.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQWmpxczVnbFdSWDR3Qi1SU2dDaVZjZU1mZEc2dWxfVUJvZ3FXYmUxSW4zeXctU0c4aG1pRGxRdjJqZFFkektPOWpyVTg3T1dyYjl6bklveG5XamJJU0g1N1BEQ0xYbmxqR2hqS3R5SEx6MzJTQ0tDRWZNWHl0SjNXNUJhSWw1bVp2LVhsNFp1a29fdEF3Y0VJ?oc=5>

### Costco’s Secret Growth Engine Could Make Investors a Lot of Money
- Summary: Highlights potential growth engine driving future earnings
- Date: 2026-12-04 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPajE4Y3JMQXNMWXJ2SHhHQjM3ZTJlNjllXzROejZ2TDdCd0l3RVNGeWxBUTd3SlgwbTVJTkNoV2doODctN0tWN0NLZkF6ZDFNd1dTamJrM2ZJZnlTd0x1aHViajJYZWR1MVlobGxZZGJNT093bVVYLVpnX0hZd3JsSXZLNnhwM1EwQ2hnUEhLN3ppX1JDM1dXbi1hRjBkdzU1ckRfWktkRndyT1Zp?oc=5>

### Costco Has Beaten the Market for Years. Can It Keep Going in 2027?
- Summary: Speculation on Costco’s future performance and potential to sustain market outperformance.
- Date: 2026-12-05 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxOVVN6QlljMDI1V1VkOHZFdGZkTzR1UjI5RjNFNmdNaTA0WlNiRHg0YzBqcDBUNGtSdVd3ODBmN1pGUnROOGZ0b3JOdU9hSVppNFBZMXpuR3M0SEZxZXB6M1ZudENjUkNMbDM0TlpEeFdGY3NMVXEzWW1pbURQY2ZHdndHM0V4ZzdkTFJCenJ2RERhYTFIdlpaVU5jTFVvNG11VC1QQUdXTzgzenAzcWlaVjhkZ2pFVW5vY01YLWZMTHdocUo1ajh6ZG1tdTFtOGg0NDdRWDlQX2FiaU9BTEdEVDcwNA?oc=5>

## HEADWINDS

### Michael Burry Is Shorting Costco on Valuation Concerns. How You Should View COST Stock Now.
- Summary: Investor Burry’s short position signals valuation worries, potentially dampening market sentiment.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOWUtNcXJMQU1fYzBRX01jUDBjVmRiV1FvVTZxYXlsRHkyay00a0RrS1NwS0FuNDYzblVLWHRua0dES2t5ck1OUmJyTnN1RGFXREtxQXBJdVdVYkNVOXRTdkhRenVTSnJ0ZVdhR1ZvR0RXbGt1NUVUM1A1M2J3bHFJZDlqNXRnMUtYdzFwcXZnVGtJMno1NnJqN3EtcnpQR01SMGxUVW5lUy1aYzdRemZyc3c4YzIyQnpiN3JrX3hXNnUzLVhxSlJmMkZKdEZ5QQ?oc=5>

### Costco Costs More Than $1,000 a Share. Here’s How Many It Takes to Pay for Your Membership.
- Summary: Highlights high share price relative to membership cost, suggesting valuation concerns.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQcm96clBfRFh0ekRaaXY2N0xiX2cyRWFSU1JXcTY0dFBFRHNHaGRGaUtoSUVxT3YxUDN1Y0IzZlBCQzR0X2tES3I4N19tN2pfWW41Q19uMk5qcnZxVENOWWs0NUp6dXNTRHg4czh3NUJteVpCZGFiT0Y0WnZELXF6Y2thQjIzZDE5V3lqYXlWLTk0WmVsNWV6ZFBQQmUwMUsxUXJUSnRXMA?oc=5>

### Michael Burry Shorts Apple, Costco, JPMorgan and 7 Other 'Safe' Stocks He Calls the 'Generals'
- Summary: Burry’s short position signals bearish outlook on Costco and peers.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPZVZNdHViRWM2c25MVGNvVVJMR2Vyckw4cjVuaER1cUcyMTBqc01NQ2J4YlhNel9JSC1lT2lZWWM5cWR3eklNaHA2ckM2MmhIZXZENkJBRUdicDJUck5mSVZZeFcyTVBZQmh2ZDBObzhmRHEtNzYwMlJaVkp3Nk8zN3hkM2ZqTGlzaGxtMzgxUWdrSjVOQXRyZWtzNm5CbHM?oc=5>

## CATALYSTS

### Costco sales growth accelerates as Bank of America raises earnings forecasts
- Summary: Costco sales growth accelerates as Bank of America raises earnings forecasts
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQcXJsNmRfNk50SlZNZGhYQ3lCdkx5elBoWjdSQ2hrUFNNM0Z6X1Z5aHB3VEt4ZjNvMFIwaWhJdmJPODRLaWxjcFNfbDk1QVZPRk1HTjhFQkdNU2o5UkRWSDJIQ2NFZ1htVTFtZzBuMWFuXzNTbHR6cHFHRWh1VjJ0SWNRMldlQmMzQzBpbXpFSS1xMDU2U185Z2ZOUU9oQ2pmVkVZ?oc=5>

### Costco Wholesale (COST) Stock Looks Above Fair Value After Its 114% Five Year Run
- Summary: Costco Wholesale (COST) Stock Looks Above Fair Value After Its 114% Five Year Run
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQM0ZKZ0t3WkM4WTB2WElTZlp4MzItMkc1R1ZraFNoLWJDUVpEcy1CUTdLakdJMk1vRXk5eldXX2RmV19FTU5JMU5iaXhqeUJyWlZiM2djQUZvTURjcndubkFZeXJjNHFkNXBaUEFyYkQzNmVkR0ljMFQ2SlN4M29OU1hKMURhaDRONlotQ3drLUlaRzl1NTJMNXV4VnQxMmNzWEx4dVI2dWI5Rk5DemdlUjVJNnE1WG13YWY2UmYzSy1nTHlJTmU4U0Q5MmNPYUhqVFlMWlZCakx4OTE3N2fSAeMBQVVfeXFMTWx5bE5lWGtVSkxaZWoybFk0bEphcHZ2Q1hDSFVVSWtRM0I4YkxxQ3ZPekhFRndZRGI0T3BPY212b1FPRHN5OFM1djRfc01wRzdyeEpxWm9ZYVhaZkRvVTZrSDJ4b25FRm0zdFUyUFdnVFg0TWlnUUdLamZFdnk5cFUwQ29fVjVDNmpFaFpadlBPTkpmdnhMNjRZZGEzeFVtSExwYmxaYWNzSlF0dUJPWkg1c3ZCUnJua1JpWlMySzd6ZnAwZm41R2M3aEZDUkpoZzZhY1A3VzJaMjVlUnNBMWpPODQ?oc=5>

### Costco Just Paid Another Special Dividend. Here’s What a $1,000 Investment 20 Years Ago Would Be Worth
- Summary: Costco Just Paid Another Special Dividend. Here’s What a $1,000 Investment 20 Years Ago Would Be Worth
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOWElMY0t3MVQ5WU9CTGRWN0xSNEdsM0NXR3RkNDYxeGpjQmUwT1hXYzU1aTZOb2NWTGZoOFJQR2lzS0F4TExIUnNYUkQxSHBiUzVyQ1g0OVBZNUVUdTQtcEFpUzJhMW0xTlh0TnBQbGJlOHFsMjczT1pRTDlaTUZOYk9RTUdsTi15WmoxTk9DcHhTN1pNUHhXbkRsTjVNUQ?oc=5>

### Costco making $13.3 billion payout this week, but not everyone gets money
- Summary: Costco announces a $13.3 billion payout this week, indicating a significant dividend distribution to shareholders.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxOSnV4MktYTHkzd3Z1aGJpUTRVUXVqVDBtbnlZMmJHQXE0eENpLXFJY2h2cFNXMGo4X0pyQUNHVHo5TW9TbVBkWmlfRnlNMjVHYWhUdUtVQjFzcm1kRlRWRHZiNm85WFc1cHh2aVF2T3cwbGxaQUExZ2RldUhoZzFZdTNReFhjU3Z3c2tPd0dITDFGamE5Ulo2ODk5cGpkU0F0Q2p4end4bFJXWDk5T0Q3T0NTMXctWjBteWZ1ZTZ1anJfSzdHRF9wZQ?oc=5>

### Is Costco Wholesale (COST) Priced For Perfection After Earnings Growth?
- Summary: Questions if Costco's valuation reflects earnings growth, implying possible overvaluation or continued growth prospects.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPWFk5Si1nTExENjRVRGJMT2lLMVpZbjVKcmt1Zm5uM1FGdUxQODc4WEVPSmlxa2RxTWIwU1BGcndRTmpubDdoTHpzaW13YkVkTDl0ekN5amJGNGktVVpXOTVwZER5dTQ4dEdscHBPNTdQVmRNZHV0VkJ1VjVrX1Ztel9HX0l6OXNRSThteFV3aG9MbUZNc09fZEh6cUdDRmtNbEU0eUNqWQ?oc=5>

### Costco's November Sales Surge as Its Value Strategy Pays Off
- Summary: Costco reports a surge in November sales, reflecting the success of its value strategy and boosting earnings outlook.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPSjlNaFVmZTNEYTBFazRWMndqT05xYVdFUE1TMFhucTZUSU5CTklLY1pVc19NRDVvSjNKX3lWNEVKeHpfZmo5bXRnUGgtLXVEaXFXdHY0YnF1Y3NBQl9vTjVpSFNxWGdWWUxFZDNqY3NHbEhZR192cFNtaWl3MzkyamhWMHVQaE5WTHBrcGJFZGxUdlVWazJSbGVDWjRDd2tKUGhVNmM1M0RWa0otZVY1MHYyY0lRMVk?oc=5>

### Costco (COST) Earnings Expected to Grow: What to Know Ahead of Next Week's Release
- Summary: Upcoming earnings release expected to show growth, potentially boosting stock.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOeWdFeTdBRjRySWlRNUJLdnBZc2FNZ2F2dnQxQXo3Z0NFeHVaVFJsTEs3Si0xRTdKTWMzZGU1TGhKRUxqTWRzS1ZpUFdsbHAyOTUyN21pdm84WXU0bmxVcTl3dmZOUWw4elBra29YODE3NnZxa3hsWHRjdFR6TndhWG5uVkpYdENQVl94Nm1BR2s2RExFdGhBZmhESlhXOTI0?oc=5>

### Mike Khouw: Costco has returned more than 700% in the past 10 years. I’m buying it into next week’s earnings
- Summary: Analyst bullish stance may lift investor sentiment ahead of earnings.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxObUczdXo1T3cyejVWQ21LcDBsWWw0OUhIUDNQRUhzbjRnYXFGOENrOTh6eEFQQjR6dnd1SlA4TFlhcXdzb2UyVTdIeTI2MWFwVUtqbEdBTVNWVFphR2xOOVNqc3RFaGNUd2xCT0JsQnRKVVVObVY2SXN3ckVmVUdRbXF4eGcyNEJObjJqLTJBbUYwWGZNOWtuVkxVNnlyWEFDVjRQbUZackZOSlJvWkpuVjYyOXFEQmdGTmVlaVc1b9IBxAFBVV95cUxOUUtYY1B2TmZYMlUyY1JxX0ZKYndhYmpjbklldHMzX0NkdDloa1JpX2x5eEwtdjU1clliSXBDUi1wb3NicVRkSnhPWm1ROEgxQzlyZlVWY3dPQ2J6R2dOTTlwYmJVSkluaXhGMWtGVUQxZGRYVHhsd09jQ09rUnpfbHUwOXlFYWRRT1d2VFNLSXd6QmZ6TTBMUERLaTFrYUItMWRFN3VwNDJGM2Vscy03WjA2UmFUNnVYVmhrclc0SS1LMjVY?oc=5>

## RISKS

### Costco (COST) Hit With C$9 Million Lawsuit Over Alleged Return Policy Impact
- Summary: Costco (COST) Hit With C$9 Million Lawsuit Over Alleged Return Policy Impact
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPalBCQl9RT3E3VWQ4dmxvemI3d0xwTHFyaThPQ2N5Nms4WkowN1FGZnNjRC1JaGstdWlfazdJMWlKSmFoYXNvTjVHWThoNEF3d25YU25LOXZfTHladVlrWW5VN1V1U2w0YTQxRUVkQkJSWUlrY1NkNGpvNUEwRUNjQ0kyOWoyYjYwNXlXa1E2YVlnLTQ0?oc=5>

### Own Costco? Its Pricey Reports Have Mostly Ended Lower
- Summary: Costco’s recent reports have led to lower stock prices, raising concerns about valuation and earnings consistency.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQREJSa2NMZkxZX0Z2bmdxZjJBcG8xS1ZLX05oWFlJSUw5N0lRN0dLX0FqeEIxM1FjOEVjUEZuT01UQmthNFp0QXlKbTQ2WWtxNktQOFEwbnlSWHJ4QVE0dUpTQmtKdTdtcm96ZnRnR0tIR1B1OW9lbk4xLUVJWVhxcmt1VVB4TGlacDFrXzdmemxCYXJpejRablFmOFlDQ2ZZa1NFSHF6QVc5cDBNTFN0SmpKVXI?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **53.23** | **13.68** | **33.74** | **11.10** | **489,675,653,120.00 USD** | **27.56** |
| WMT | 45.93 | 10.25 | 23.54 | 5.20 | 1,003,745,312,768.00 USD | 11.31 |
| TGT | 16.43 | 4.36 | 10.68 | 7.10 | 80,062,922,752.00 USD | 99.79 |
| BJ | 20.00 | 5.37 | 15.21 | 17.50 | 12,933,057,536.00 USD | 12.55 |

Peers fetched as_of: 2026-12-05; COST reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-24
- Next expected earnings: 2026-12-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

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

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPb1dNYUFzeW1mcUFudHJVc20xNVo5SERVVHRZZ0RBUXVxMGRjVFc5c0YyWm01MjBNNkRoWnZaS0E5NHo0WDZwM2VVUUh0X2YwQ2owUXNSaXdGS0pEanZFNnotRnVXNUc2b0JxNGNDTW53TUhubXNUY3ZDZGEzNTdNVDFJNW5kcUNqc0MtSUpsNGZrbjJ6ZmQ5TUhqNFpmcHM5ZklzT2hwcWU?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQNU5Ja3AzVUJLbW9vbk51RGVWTllvdjZyMFIxaV9EWVpYenB4MjQ5cnpRbDJBaC1sY1FKRUQ0enJwaHFnUXZucWxjbDllYVhpZGtzdG1YZW0tdEZFbUVwelJXdnpvQk9XTXVqR0VLdVk2OGFndllqQ1AzZVdfNDVUSDl6TFp0aUQ3RkZCbm1XV3h1M3Q0NndudEd6dVZnVldKNmc?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPbVZ1bDkwZ1I3MWtxbkhVQ040TXhQQTNLRzNvVXk5MGFyWnVENVF4LVpWWG5CcC1hZDE0SzItOWcwb2JrMHlCb3FEb0lFZ3FmQkZHYTVPZzhxZ2VSSk1reXlDRk9CYzJGb3Z4SEFVdm8wYWZQb19XNkh5WDBTNzJNbU5vTVZpcU1ZdjZyVDJFZDNNeHZnOUc1THpBdEZnSUQwMnlhRzRyYUdYYkJJZkxFV01ELXh0enFTZTVSb09mWE8ySTA?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOOGlXSHFXbzEyUXpRem1fODFMcmt2bDJVcmRsay1TMUVUQU53UDRQa0ZZVXlZUEpFLTN1T2lZcEh1a1NVNE4zWFZjU0hiWXJhSW5CSlAwd2dEMnlIT0RMMHZXQm12YkhvUElheW0yVmhiVFc5UVBaRnFMQjNiYV9UMDhVTWlEbmZuVHFkX21pWlp6TmtKZG5ma2xrYWdPMzVKVzNXWk1DTzFEWnV0aVZWTkRWVzJpcXVHaUQwM0dqNmpIMzAw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNTzJRdnloczR5NjZxQWpKU2xKZkYyM0Q4VmtQaWtSQkVVanlJTzljcjJfaDczUnNSeVZxN0hSQUYxSmNjeS1uRFR2c1U3bTQteWFtZFlvOHYzdWpMTnRoeEJpcDlla1IzSFFBNkw1MURwQkhfTDdlU1lMR1JTSE1QbkJvdnI4TjQ4Z2lzS3Y2ZHlLbzhtOENpQTFDcndXUQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNZDd5VFNTX3VMWW9URWRPMUZSYm5Ca3hoNjdERTRSaVlXTEpYYTB0QTJIcWZvWUl0R0pWSkpWTzMyYXpIVVJsQXhzQjNDZzdyZ1B6bjVvMDVwT2FDTUNyQTZHcXBicE1oX3VDS0k3bkExTkc5QTc0NmNNaEtDV3M5V2pmVktDUmJEQ1p2ZDVSUm53SHFZdlljeVhnUkN5b0k0MnRjeUhoeGtYRDRGOWYw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPYVB4THdDYkoxVk1FTHcyRkZtS3JwaGxvdDhwek9VNERpSEhWY0dHUU5fZURZYU5DOUNpVXVvTXdZdWNDTmFRYWlGcGF1bTJYcHkzN3hkS0ZwR203bnltYjVaR1lNTGN4Yk52SmZtT0F3OGx4RnZnSmVwTUhoSUhtbkdrYW9rX2NrcGVJYUdDUmRQcW04ZVplbFFtZlF2ZWRGemFtVDJ4MzRWc1k?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQY2dUTzRyT05wZjZHVnY0eFZVdUhRNlgxZ21hMi1BYWJ0RF9PYUNSZHdpNkZ2RTJIcnpmbVBRQmNUQjNxd2ltSmYyeUV3eE9NT0FhQkVyRGdhc2hhZnhEenN0MG9zVGtCS1ZWdGlaa1BOOEdmMUN4S0RnWkYtbjJaa05DM1FjSHJBZHNDbHpDWWxDTllobTZYUWMwMDhsMk5NcWVHN1AyY2I2UG9ZZ0Z2a0lpdTBmNWdhQlRNeDM0V1VDYUhKVjViaXo2SzFLNDBB?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNTzdtamhmdTZCNXdXZHpRWFFsaWdyUzNCb1dxSHNJZ1FGa0NXd25Cdm1NOEdvQUU4MXF2X1l6WUFrSU4ybE1MS1lCTGJZbG1TdzQwZVNGNHlEemZmZk5tbkFTSi03RVBDQ3REdnFwVGNrY0FscWtPaFRoeGtGeE10dXplOWszS1E3QXVRemllRDltejNDTnJ3?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQWmpxczVnbFdSWDR3Qi1SU2dDaVZjZU1mZEc2dWxfVUJvZ3FXYmUxSW4zeXctU0c4aG1pRGxRdjJqZFFkektPOWpyVTg3T1dyYjl6bklveG5XamJJU0g1N1BEQ0xYbmxqR2hqS3R5SEx6MzJTQ0tDRWZNWHl0SjNXNUJhSWw1bVp2LVhsNFp1a29fdEF3Y0VJ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPajE4Y3JMQXNMWXJ2SHhHQjM3ZTJlNjllXzROejZ2TDdCd0l3RVNGeWxBUTd3SlgwbTVJTkNoV2doODctN0tWN0NLZkF6ZDFNd1dTamJrM2ZJZnlTd0x1aHViajJYZWR1MVlobGxZZGJNT093bVVYLVpnX0hZd3JsSXZLNnhwM1EwQ2hnUEhLN3ppX1JDM1dXbi1hRjBkdzU1ckRfWktkRndyT1Zp?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxOVVN6QlljMDI1V1VkOHZFdGZkTzR1UjI5RjNFNmdNaTA0WlNiRHg0YzBqcDBUNGtSdVd3ODBmN1pGUnROOGZ0b3JOdU9hSVppNFBZMXpuR3M0SEZxZXB6M1ZudENjUkNMbDM0TlpEeFdGY3NMVXEzWW1pbURQY2ZHdndHM0V4ZzdkTFJCenJ2RERhYTFIdlpaVU5jTFVvNG11VC1QQUdXTzgzenAzcWlaVjhkZ2pFVW5vY01YLWZMTHdocUo1ajh6ZG1tdTFtOGg0NDdRWDlQX2FiaU9BTEdEVDcwNA?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOWUtNcXJMQU1fYzBRX01jUDBjVmRiV1FvVTZxYXlsRHkyay00a0RrS1NwS0FuNDYzblVLWHRua0dES2t5ck1OUmJyTnN1RGFXREtxQXBJdVdVYkNVOXRTdkhRenVTSnJ0ZVdhR1ZvR0RXbGt1NUVUM1A1M2J3bHFJZDlqNXRnMUtYdzFwcXZnVGtJMno1NnJqN3EtcnpQR01SMGxUVW5lUy1aYzdRemZyc3c4YzIyQnpiN3JrX3hXNnUzLVhxSlJmMkZKdEZ5QQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQcm96clBfRFh0ekRaaXY2N0xiX2cyRWFSU1JXcTY0dFBFRHNHaGRGaUtoSUVxT3YxUDN1Y0IzZlBCQzR0X2tES3I4N19tN2pfWW41Q19uMk5qcnZxVENOWWs0NUp6dXNTRHg4czh3NUJteVpCZGFiT0Y0WnZELXF6Y2thQjIzZDE5V3lqYXlWLTk0WmVsNWV6ZFBQQmUwMUsxUXJUSnRXMA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPZVZNdHViRWM2c25MVGNvVVJMR2Vyckw4cjVuaER1cUcyMTBqc01NQ2J4YlhNel9JSC1lT2lZWWM5cWR3eklNaHA2ckM2MmhIZXZENkJBRUdicDJUck5mSVZZeFcyTVBZQmh2ZDBObzhmRHEtNzYwMlJaVkp3Nk8zN3hkM2ZqTGlzaGxtMzgxUWdrSjVOQXRyZWtzNm5CbHM?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQcXJsNmRfNk50SlZNZGhYQ3lCdkx5elBoWjdSQ2hrUFNNM0Z6X1Z5aHB3VEt4ZjNvMFIwaWhJdmJPODRLaWxjcFNfbDk1QVZPRk1HTjhFQkdNU2o5UkRWSDJIQ2NFZ1htVTFtZzBuMWFuXzNTbHR6cHFHRWh1VjJ0SWNRMldlQmMzQzBpbXpFSS1xMDU2U185Z2ZOUU9oQ2pmVkVZ?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQM0ZKZ0t3WkM4WTB2WElTZlp4MzItMkc1R1ZraFNoLWJDUVpEcy1CUTdLakdJMk1vRXk5eldXX2RmV19FTU5JMU5iaXhqeUJyWlZiM2djQUZvTURjcndubkFZeXJjNHFkNXBaUEFyYkQzNmVkR0ljMFQ2SlN4M29OU1hKMURhaDRONlotQ3drLUlaRzl1NTJMNXV4VnQxMmNzWEx4dVI2dWI5Rk5DemdlUjVJNnE1WG13YWY2UmYzSy1nTHlJTmU4U0Q5MmNPYUhqVFlMWlZCakx4OTE3N2fSAeMBQVVfeXFMTWx5bE5lWGtVSkxaZWoybFk0bEphcHZ2Q1hDSFVVSWtRM0I4YkxxQ3ZPekhFRndZRGI0T3BPY212b1FPRHN5OFM1djRfc01wRzdyeEpxWm9ZYVhaZkRvVTZrSDJ4b25FRm0zdFUyUFdnVFg0TWlnUUdLamZFdnk5cFUwQ29fVjVDNmpFaFpadlBPTkpmdnhMNjRZZGEzeFVtSExwYmxaYWNzSlF0dUJPWkg1c3ZCUnJua1JpWlMySzd6ZnAwZm41R2M3aEZDUkpoZzZhY1A3VzJaMjVlUnNBMWpPODQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOWElMY0t3MVQ5WU9CTGRWN0xSNEdsM0NXR3RkNDYxeGpjQmUwT1hXYzU1aTZOb2NWTGZoOFJQR2lzS0F4TExIUnNYUkQxSHBiUzVyQ1g0OVBZNUVUdTQtcEFpUzJhMW0xTlh0TnBQbGJlOHFsMjczT1pRTDlaTUZOYk9RTUdsTi15WmoxTk9DcHhTN1pNUHhXbkRsTjVNUQ?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxOSnV4MktYTHkzd3Z1aGJpUTRVUXVqVDBtbnlZMmJHQXE0eENpLXFJY2h2cFNXMGo4X0pyQUNHVHo5TW9TbVBkWmlfRnlNMjVHYWhUdUtVQjFzcm1kRlRWRHZiNm85WFc1cHh2aVF2T3cwbGxaQUExZ2RldUhoZzFZdTNReFhjU3Z3c2tPd0dITDFGamE5Ulo2ODk5cGpkU0F0Q2p4end4bFJXWDk5T0Q3T0NTMXctWjBteWZ1ZTZ1anJfSzdHRF9wZQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPWFk5Si1nTExENjRVRGJMT2lLMVpZbjVKcmt1Zm5uM1FGdUxQODc4WEVPSmlxa2RxTWIwU1BGcndRTmpubDdoTHpzaW13YkVkTDl0ekN5amJGNGktVVpXOTVwZER5dTQ4dEdscHBPNTdQVmRNZHV0VkJ1VjVrX1Ztel9HX0l6OXNRSThteFV3aG9MbUZNc09fZEh6cUdDRmtNbEU0eUNqWQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPSjlNaFVmZTNEYTBFazRWMndqT05xYVdFUE1TMFhucTZUSU5CTklLY1pVc19NRDVvSjNKX3lWNEVKeHpfZmo5bXRnUGgtLXVEaXFXdHY0YnF1Y3NBQl9vTjVpSFNxWGdWWUxFZDNqY3NHbEhZR192cFNtaWl3MzkyamhWMHVQaE5WTHBrcGJFZGxUdlVWazJSbGVDWjRDd2tKUGhVNmM1M0RWa0otZVY1MHYyY0lRMVk?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOeWdFeTdBRjRySWlRNUJLdnBZc2FNZ2F2dnQxQXo3Z0NFeHVaVFJsTEs3Si0xRTdKTWMzZGU1TGhKRUxqTWRzS1ZpUFdsbHAyOTUyN21pdm84WXU0bmxVcTl3dmZOUWw4elBra29YODE3NnZxa3hsWHRjdFR6TndhWG5uVkpYdENQVl94Nm1BR2s2RExFdGhBZmhESlhXOTI0?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxObUczdXo1T3cyejVWQ21LcDBsWWw0OUhIUDNQRUhzbjRnYXFGOENrOTh6eEFQQjR6dnd1SlA4TFlhcXdzb2UyVTdIeTI2MWFwVUtqbEdBTVNWVFphR2xOOVNqc3RFaGNUd2xCT0JsQnRKVVVObVY2SXN3ckVmVUdRbXF4eGcyNEJObjJqLTJBbUYwWGZNOWtuVkxVNnlyWEFDVjRQbUZackZOSlJvWkpuVjYyOXFEQmdGTmVlaVc1b9IBxAFBVV95cUxOUUtYY1B2TmZYMlUyY1JxX0ZKYndhYmpjbklldHMzX0NkdDloa1JpX2x5eEwtdjU1clliSXBDUi1wb3NicVRkSnhPWm1ROEgxQzlyZlVWY3dPQ2J6R2dOTTlwYmJVSkluaXhGMWtGVUQxZGRYVHhsd09jQ09rUnpfbHUwOXlFYWRRT1d2VFNLSXd6QmZ6TTBMUERLaTFrYUItMWRFN3VwNDJGM2Vscy03WjA2UmFUNnVYVmhrclc0SS1LMjVY?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPalBCQl9RT3E3VWQ4dmxvemI3d0xwTHFyaThPQ2N5Nms4WkowN1FGZnNjRC1JaGstdWlfazdJMWlKSmFoYXNvTjVHWThoNEF3d25YU25LOXZfTHladVlrWW5VN1V1U2w0YTQxRUVkQkJSWUlrY1NkNGpvNUEwRUNjQ0kyOWoyYjYwNXlXa1E2YVlnLTQ0?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQREJSa2NMZkxZX0Z2bmdxZjJBcG8xS1ZLX05oWFlJSUw5N0lRN0dLX0FqeEIxM1FjOEVjUEZuT01UQmthNFp0QXlKbTQ2WWtxNktQOFEwbnlSWHJ4QVE0dUpTQmtKdTdtcm96ZnRnR0tIR1B1OW9lbk4xLUVJWVhxcmt1VVB4TGlacDFrXzdmemxCYXJpejRablFmOFlDQ2ZZa1NFSHF6QVc5cDBNTFN0SmpKVXI?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
