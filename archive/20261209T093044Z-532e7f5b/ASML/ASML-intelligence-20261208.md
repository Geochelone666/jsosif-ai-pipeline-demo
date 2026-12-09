# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:40:25.024480+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 12, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 17.39%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1329.5699 |
| Return 1D (%) | -0.2999 |
| Return 1W (%) | -0.2199 |
| Return 1M (%) | -6.6805 |
| Return YTD (%) | 25.0369 |
| Return 1Y (%) | 19.4723 |
| Annualized volatility (%) | 50.0244 |
| Beta vs SPY | 2.2076 |
| Max drawdown (%) | -36.1866 |
| Sharpe (rf=0) | 0.6060 |
| Downside deviation (rf=0, %) | 33.9995 |
| Sortino (rf=0) | 0.8916 |
| Historical VaR 95% (1D, %) | 5.0034 |
| Historical ES 95% (1D, %) | 6.6569 |
| Correlation vs SPY | 0.6675 |
| Tracking error vs SPY (%) | 41.4855 |
| P/E (trailing) | 32.81 |
| P/B | 1141.63 |
| EV/EBITDA | 1748.16 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 20.77 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1546.7054 |
| Close vs MA50 (%) | -14.0386 |
| MA200 | 1592.2345 |
| Close vs MA200 (%) | -16.4966 |
| RSI (14, Wilder) | 41.5518 |
| MACD (12,26) | -59.9063 |
| MACD signal (9) | -68.5033 |
| MACD histogram | 8.5971 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1329.5699 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2999 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.2199 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.6805 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.0369 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 19.4723 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.0244 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9995 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8916 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 5.0034 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.6569 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6675 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 41.4855 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2076 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -36.1866 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6060 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.7699 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 32.8127 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.5518 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 8.5971 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -14.0386 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.4966 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Stocks Rise 0.77% as Congress Targets Its China Servicing in the MATCH Act
- Summary: ASML Stocks Rise 0.77% as Congress Targets Its China Servicing in the MATCH Act
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNU2daczllc2FFVnhLcDJGVGtkMnh0R1UtdFgtdXNnUmxhRW1nNGszNllhRkV6OU15NW5QZW0yQkxmUWJfalBWQVVMcHFLYnBrVGExaEtWOG9OLWd2M1ljemNjd2VOOXVVcUZ6Y0pNZGpYRUp1SjJWUkN5aC1KdlpQZVNuR3ZQUDJOaVR0Q05UUERya1F4SHFEakhRbzY3NmZvcXNObTJLOVBueHQ4aXZpY0NTdndBMlcxUFllSDNTT2VYN0dUMVo2RlpMQUV0R2pZbTRPaw?oc=5>

### ASML upgraded by New Street
- Summary: ASML upgraded by New Street
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1CQkYydlRaNDF1aDlFVV8zeHJraVdnUFVsUmJYbHVabGhENEFGQ2VucC1UdHczMG01VVVxcG8zUVJBN2h5R25GaXotRjhsQUdPMEtvODd5STBqX1NTSFRDcUhQMEVEX1p2aHpGTEVCTkR6dlg1M0RkcWpn?oc=5>

### Over Half of ASML’s Low-NA EUV Orders “Now Come From DRAM,” per SemiAnalysis. That Ties ASML to Memory
- Summary: Memory sector demand boosts ASML’s Low-NA EUV orders, strengthening future revenue.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPY21pN3VpcGtBY2lBTG1rODFMY19DbEdjSEE3VG1yemlka1JPZjBvMm1TSUFtdGRlWVdSa1NMR0tKNlYyMUgtUG5xOUkyU1hYMGZNSUs4cnFlU0pHaHJqNm5FNFBSVVBORmlNcUV4Ni04ZmQ2TTR6OVRONU5ZVEhPUG1kRXlsNy1pRTZaU2tScHRzWWpuNVQ5Vm12VlhRendUUkNTZktpLW5vbVNsVUxTOFVZN3hMdklqQlpodzBMZEY?oc=5>

### ASML rises as China curbs risk appears less severe and AI demand stays firm
- Summary: Positive market reaction to reduced China risk and steady AI demand, boosting ASML shares.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPTndVb0FQWV9aVEVjZEIyN1g1UldKeXJhUUhYNTMwSHptVF8zYnJ5bXl0Y1VOV1hhaVY5dG1ocHRydE1DZVlpN2FQOTdYQ1VGNEJtSUdRQjVvcE1CbE5ZRmRPQVU5czg4OXdlb3cyVHdsSGpVbFZsUFotd2lmYmE2X3Z4QmkzQllGbHlaNjZTd1kxTHlfSjRuY2xZR21uV0pPS2ducXhIbUFyZzlh?oc=5>

## HEADWINDS

### ASML Layoffs Alert: How to Play ASML Stock as the Company Cuts Fewer Jobs Than Initially Planned
- Summary: ASML Layoffs Alert: How to Play ASML Stock as the Company Cuts Fewer Jobs Than Initially Planned
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxQcnJ1UG9SNkNpWVFrV3drZUpjcUJKRFVpdTJLNlBUZ01MZ2EybFhNekg4b3U3R3NrOUhaV0lPNFRZSUtZQ185M1ZBbGJDMkQ2SVN2dldIZDBVc3M2cXJXV2hreWtpWG1HMFcybzdMTWVjS2ZWWE5kalNvdWVVS0dFZmtPaF9uTWRWVDdUaEw5Q2Y0Q2RndF9waWMyd3Bzbm55dGQ2UFlNT3FUQzZGX2tsY09nQlFRT091WDJnSngzUkMwV0FWZkFINlpHM1B1eDJuTlY2a1Z3?oc=5>

### ASML Stocks Fall 2.06% as AI Selloff Tests Its Sold-Out 2027 Outlook
- Summary: ASML Stocks Fall 2.06% as AI Selloff Tests Its Sold-Out 2027 Outlook
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOTXU3SG1rOGlfYTVabDJlUTBWUTJSTEZybEhtSmZicGdHUFJsTXEyVEpaNjFSWUFYZUJmWHdSYUh0Rm43S0YxanVmbExxRHdMVjFjdjNLbEtxT2lGWURlY3dLZWpnSzNXX3VVTHc1TWllOFdFUXNnN2U1VHpCbTJpX0t3NTg4ME5iNHlrRE5tc29uOW1Uc3dka2xBbFlZVFV1SnNqVGxzWVFUM2M0d21iNkJqV1dydE9ZN1BNQ3F3eU5reTI2X3c?oc=5>

### Is ASML Holding (NasdaqGS:ASML) Getting Too Rich On Cash Flow?
- Summary: Excessive cash flow may signal overvaluation or inefficient capital use.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOWC1iQTd0X2RoaTlnbFh6Qm5peTFJbmF6VTd4eDZ5V1d1N1Q1anUxRVdNc3VTMkdCNGZubkFIejE2Y3NtdEhrVkphR1RlOTRPdElMTGhRTlRFbS1HelUxSzE1U0lDMXZROXRNeS1tUjlVcHFRbUZjV1pJM0JZRVB4YlhwUkJRU0JVei03VHoxNDQwdGV6S2Z0VEhxSl9na1hD?oc=5>

### ASML closes down 2.3% as OpenAI report hits Europe's chip stocks
- Summary: Negative market impact from OpenAI report, causing ASML share decline.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPb0w5dUVxV2NZdk1tZzVzajJUR2lPdWg0TXotZWJwUXJUaGVJZ0xTeGJEUmNvLVZRTDI0VEJHX2JydVppNUdNYTFZUFNzSzd5Mm1IMEpRb2s3NVNBQ0V4QXBFRWZIcDFuRE8zRlpyZzN1NXBqQ2E5dWEwZlg0X1V3dVE0eDBnSDdFZUhB?oc=5>

## CATALYSTS

### ASML reports transactions under its current share buyback program
- Summary: ASML reports transactions under its current share buyback program
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxONWkxWncweXlzdnc2U3E0OXlrb1AtNnVJLTRGTldGVEJIak1GLUNDOGJhbjc3Rl9iUkRmbmdhQVl3MTc0TVBkdkJPM2lXdHJzRkdBYVdxbW8wRnEwajczNE54aGJNcGo1SWk1blVjNG5lV0xUTExzdC1BUE8xSU9LT0pZOVZNeUc3QUJELVFVNlFHTVBxWk5nanpiWndfaTZsLUhBejExNF9RMjZQ?oc=5>

### Taiwan Semiconductor vs. ASML: The AI Revolution Is Big Enough for Both. Here's the Better Buy.
- Summary: Analyst compares ASML and Taiwan Semiconductor, suggesting ASML as a better investment.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOcTJQbXh1eW5EU0xZRjl4cFNxVWplWDhvdlNmNEJWQTM0alo0aGkwcEFwWkJGaE1HTXVVeUxrRldhUEcwWkFGeC10SzVaY3pvR0ZpWXNfcElqUkJ1YmhtU25pUnNyWERxLU93VUpnR0VWb2NSYmNpQmxpQ003Q0hpdjQ0dkJxR01FTGtoWmdJUGM0ZGFpV3FzakY5Q0I5eE9JdXdPRjRFYUpMc0hXWl9ucGJ5bUtaT1oyMzVVVG12cWNNaVI0UFoyeldydE4wZw?oc=5>

### Weekly Recap: ASML Q3 results and China sales limits advance
- Summary: ASML reports Q3 earnings; China sales limits progress, indicating potential revenue growth.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOQWw3UUgwUmxCRTI5eEhZMmVvNDNTM2FLZDJ4RjRPQWc2SDR1UEpjQV9oTEFOazBObVNsZktJQ0RfWWZESVlMTHVVQkhsNVlrejFObU5FT2RBYmI4SDMxdWtxc3F2WmJ3Nm54YXQzNWNXNnBBejRlRHlwZFNBMUI0Z3RFMmFrLURpX0phRVBmbTVWMVQzY2dQMUwzQlFNSGh3a0xOVHRtQnpiNjdHMTNlc3hqc29nRWlRMlZ4QUV3?oc=5>

## RISKS

### ASML (ASML) Sees a More Significant Dip Than Broader Market: Some Facts to Know
- Summary: ASML’s share price is underperforming the broader market, indicating potential valuation concerns.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOdDBKQm9DMFFOLTJ2b2lyTlR4M3JlekMyNGYyZE1JUmgwTHd0eXgzRzRBUjlNOVRkT2ZjTkJjWU5IWVBCUjFtOWFtR1hCODNFdEpnTHI1U1Rtak9McWpkTHRqb21rUmlKeW84Qk5oZEpSb2p4ODBlSFlpM1JiYm9yOE11WlU5UVc1dV9kMHlELXhYVUVNR0lhV2tjYlI?oc=5>

### ASML Holding (ENXTAM:ASML) Machine Delay Slows A Major Customer’s AI Chip Ramp
- Summary: Delays in ASML machines are slowing a key customer’s AI chip production ramp.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOT1pEd29RV0RxNV9nQVBKNHVydWJKcUo2Mjg3b3owdUlCbnVVcjNvdW0tWUVtY2ZLM0ZBaWR0NXBXanIyQkQ4Q0lJUDd6VDZmMF9maUZ3b1Z6b3VwZEY5SVN5dkQtalB3SmNBVWp5THdiQWM2RWRnV0RtS0p0M05LYVEta09pbUM4bjJOU21VQlZIbHc5cFlaOHhmZHQ?oc=5>

### ASML's Revenue Likely to Fall Due to the MATCH Act: Reason to Worry?
- Summary: The MATCH Act could reduce ASML’s revenue by limiting certain sales or operations.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxORnFqR0ROV2l1ZEMwRENHZEhvRTQtX1duYnJqVlVBZld4eENtWGNSMklfY1VXRExad3ZNU3hhb3pfRkFKVXJ5T3VWTlc2YmNwa1RFNXRqcTJQeWsyZG1mLWpaa2gtUmxqeUtKX3JQQzJkclJnOFhOMDJwWWcxTHdIc2RKZE9WR2xsb1kwSQ?oc=5>

### ASML Can't Build Enough Machines. Is the Stock Still Worth Holding?
- Summary: ASML faces production capacity constraints, raising concerns about meeting demand and impacting future revenue.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOXzk0d2xOTThzZ3BpUzZ3OWFublJYY1doeExhSGw5eENONGZabGFMNnY3SEh6Y2FDbUpvVE1jWDgtUUNtUHozOGpYMmV6SUJGZ21oMVZZVDN1WHFSRlZXVWdGdXI0Q3BSczJ2U09KOWl1aEtZQWhWQ0sxREhpOEZBUk9LOThfcFFqNHE0ODVObUs5ejFWMmFQQktrcjJuS3lPU25VQjNlVHN6dHhz?oc=5>

### ASML (ENXTAM:ASML) Stock Could Be 21% Overvalued After Export Curbs Threaten China Sales
- Summary: Export curbs could reduce China sales, potentially overvaluing ASML stock by 21%.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOLVprbG5yUFVLdU1uTDNGMzd1NUdSWS1nQ1RVN1VkeUowdld0MlJsSXZaMzFkdzhxRE9qbWFyaHRDQjNDMzMxOHUwOGxXV2U3QVdBSEtoYmIyd25wSE43blJkTmYxRDljYTZjQzVTMFd4bkhad3VZbXJjZ3FvcnRMclZBbHJrTjc0bi05LU0yOElnN3N3Z0NYSA?oc=5>

### Dutch Trade Minister Heads to US to Oppose Bill Further Tightening ASML Export to China
- Summary: Dutch minister seeks US opposition to tighter export bill, aiming to protect ASML’s China sales.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxQM0VUakVWXzQwbERmWTdfRENqUjZORjVsRjJqMHcyc0tWWXJxOE9qblo0S21pZFZhRGp5NEFTbzFHQXlfV2FWVlNnMnlTMGFyekY3UGlFeWxFeE5NcE95OF9ldWJoOEI2RlVqSzl1TGlRVXN1dUNyNjd5a1BLaGNMdThaX3RyNm5Fb0czWHpNWjhsSTVmcDN5Nl9kRk5JaEZ5a19kd2xuS2trVGUtSEVWNDJ5Z01NbUUxS2FLYTVvLXloTWJ5aUhlZnlrb2lMVC01MmhYZ0MxYw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **32.81** | **1,141.63** | **1,748.16** | **55.20** | **512,439,812,096.00 USD** | **19.47** |
| AMAT | 24.74 | 9.61 | 20.81 | 53.10 | 251,078,361,088.00 USD | 18.58 |
| LRCX | 28.16 | 16.97 | 22.97 | 54.40 | 236,049,580,032.00 USD | 16.65 |
| KLAC | 35.10 | 27.91 | 27.86 | 28.90 | 182,036,889,600.00 USD | 14.68 |

Peers fetched as_of: 2026-12-08; ASML reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNU2daczllc2FFVnhLcDJGVGtkMnh0R1UtdFgtdXNnUmxhRW1nNGszNllhRkV6OU15NW5QZW0yQkxmUWJfalBWQVVMcHFLYnBrVGExaEtWOG9OLWd2M1ljemNjd2VOOXVVcUZ6Y0pNZGpYRUp1SjJWUkN5aC1KdlpQZVNuR3ZQUDJOaVR0Q05UUERya1F4SHFEakhRbzY3NmZvcXNObTJLOVBueHQ4aXZpY0NTdndBMlcxUFllSDNTT2VYN0dUMVo2RlpMQUV0R2pZbTRPaw?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1CQkYydlRaNDF1aDlFVV8zeHJraVdnUFVsUmJYbHVabGhENEFGQ2VucC1UdHczMG01VVVxcG8zUVJBN2h5R25GaXotRjhsQUdPMEtvODd5STBqX1NTSFRDcUhQMEVEX1p2aHpGTEVCTkR6dlg1M0RkcWpn?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPY21pN3VpcGtBY2lBTG1rODFMY19DbEdjSEE3VG1yemlka1JPZjBvMm1TSUFtdGRlWVdSa1NMR0tKNlYyMUgtUG5xOUkyU1hYMGZNSUs4cnFlU0pHaHJqNm5FNFBSVVBORmlNcUV4Ni04ZmQ2TTR6OVRONU5ZVEhPUG1kRXlsNy1pRTZaU2tScHRzWWpuNVQ5Vm12VlhRendUUkNTZktpLW5vbVNsVUxTOFVZN3hMdklqQlpodzBMZEY?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPTndVb0FQWV9aVEVjZEIyN1g1UldKeXJhUUhYNTMwSHptVF8zYnJ5bXl0Y1VOV1hhaVY5dG1ocHRydE1DZVlpN2FQOTdYQ1VGNEJtSUdRQjVvcE1CbE5ZRmRPQVU5czg4OXdlb3cyVHdsSGpVbFZsUFotd2lmYmE2X3Z4QmkzQllGbHlaNjZTd1kxTHlfSjRuY2xZR21uV0pPS2ducXhIbUFyZzlh?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxQcnJ1UG9SNkNpWVFrV3drZUpjcUJKRFVpdTJLNlBUZ01MZ2EybFhNekg4b3U3R3NrOUhaV0lPNFRZSUtZQ185M1ZBbGJDMkQ2SVN2dldIZDBVc3M2cXJXV2hreWtpWG1HMFcybzdMTWVjS2ZWWE5kalNvdWVVS0dFZmtPaF9uTWRWVDdUaEw5Q2Y0Q2RndF9waWMyd3Bzbm55dGQ2UFlNT3FUQzZGX2tsY09nQlFRT091WDJnSngzUkMwV0FWZkFINlpHM1B1eDJuTlY2a1Z3?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxOTXU3SG1rOGlfYTVabDJlUTBWUTJSTEZybEhtSmZicGdHUFJsTXEyVEpaNjFSWUFYZUJmWHdSYUh0Rm43S0YxanVmbExxRHdMVjFjdjNLbEtxT2lGWURlY3dLZWpnSzNXX3VVTHc1TWllOFdFUXNnN2U1VHpCbTJpX0t3NTg4ME5iNHlrRE5tc29uOW1Uc3dka2xBbFlZVFV1SnNqVGxzWVFUM2M0d21iNkJqV1dydE9ZN1BNQ3F3eU5reTI2X3c?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOWC1iQTd0X2RoaTlnbFh6Qm5peTFJbmF6VTd4eDZ5V1d1N1Q1anUxRVdNc3VTMkdCNGZubkFIejE2Y3NtdEhrVkphR1RlOTRPdElMTGhRTlRFbS1HelUxSzE1U0lDMXZROXRNeS1tUjlVcHFRbUZjV1pJM0JZRVB4YlhwUkJRU0JVei03VHoxNDQwdGV6S2Z0VEhxSl9na1hD?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPb0w5dUVxV2NZdk1tZzVzajJUR2lPdWg0TXotZWJwUXJUaGVJZ0xTeGJEUmNvLVZRTDI0VEJHX2JydVppNUdNYTFZUFNzSzd5Mm1IMEpRb2s3NVNBQ0V4QXBFRWZIcDFuRE8zRlpyZzN1NXBqQ2E5dWEwZlg0X1V3dVE0eDBnSDdFZUhB?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxONWkxWncweXlzdnc2U3E0OXlrb1AtNnVJLTRGTldGVEJIak1GLUNDOGJhbjc3Rl9iUkRmbmdhQVl3MTc0TVBkdkJPM2lXdHJzRkdBYVdxbW8wRnEwajczNE54aGJNcGo1SWk1blVjNG5lV0xUTExzdC1BUE8xSU9LT0pZOVZNeUc3QUJELVFVNlFHTVBxWk5nanpiWndfaTZsLUhBejExNF9RMjZQ?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOcTJQbXh1eW5EU0xZRjl4cFNxVWplWDhvdlNmNEJWQTM0alo0aGkwcEFwWkJGaE1HTXVVeUxrRldhUEcwWkFGeC10SzVaY3pvR0ZpWXNfcElqUkJ1YmhtU25pUnNyWERxLU93VUpnR0VWb2NSYmNpQmxpQ003Q0hpdjQ0dkJxR01FTGtoWmdJUGM0ZGFpV3FzakY5Q0I5eE9JdXdPRjRFYUpMc0hXWl9ucGJ5bUtaT1oyMzVVVG12cWNNaVI0UFoyeldydE4wZw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOQWw3UUgwUmxCRTI5eEhZMmVvNDNTM2FLZDJ4RjRPQWc2SDR1UEpjQV9oTEFOazBObVNsZktJQ0RfWWZESVlMTHVVQkhsNVlrejFObU5FT2RBYmI4SDMxdWtxc3F2WmJ3Nm54YXQzNWNXNnBBejRlRHlwZFNBMUI0Z3RFMmFrLURpX0phRVBmbTVWMVQzY2dQMUwzQlFNSGh3a0xOVHRtQnpiNjdHMTNlc3hqc29nRWlRMlZ4QUV3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOdDBKQm9DMFFOLTJ2b2lyTlR4M3JlekMyNGYyZE1JUmgwTHd0eXgzRzRBUjlNOVRkT2ZjTkJjWU5IWVBCUjFtOWFtR1hCODNFdEpnTHI1U1Rtak9McWpkTHRqb21rUmlKeW84Qk5oZEpSb2p4ODBlSFlpM1JiYm9yOE11WlU5UVc1dV9kMHlELXhYVUVNR0lhV2tjYlI?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOT1pEd29RV0RxNV9nQVBKNHVydWJKcUo2Mjg3b3owdUlCbnVVcjNvdW0tWUVtY2ZLM0ZBaWR0NXBXanIyQkQ4Q0lJUDd6VDZmMF9maUZ3b1Z6b3VwZEY5SVN5dkQtalB3SmNBVWp5THdiQWM2RWRnV0RtS0p0M05LYVEta09pbUM4bjJOU21VQlZIbHc5cFlaOHhmZHQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxORnFqR0ROV2l1ZEMwRENHZEhvRTQtX1duYnJqVlVBZld4eENtWGNSMklfY1VXRExad3ZNU3hhb3pfRkFKVXJ5T3VWTlc2YmNwa1RFNXRqcTJQeWsyZG1mLWpaa2gtUmxqeUtKX3JQQzJkclJnOFhOMDJwWWcxTHdIc2RKZE9WR2xsb1kwSQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOXzk0d2xOTThzZ3BpUzZ3OWFublJYY1doeExhSGw5eENONGZabGFMNnY3SEh6Y2FDbUpvVE1jWDgtUUNtUHozOGpYMmV6SUJGZ21oMVZZVDN1WHFSRlZXVWdGdXI0Q3BSczJ2U09KOWl1aEtZQWhWQ0sxREhpOEZBUk9LOThfcFFqNHE0ODVObUs5ejFWMmFQQktrcjJuS3lPU25VQjNlVHN6dHhz?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPVm1IQy1VTmYtbzJJVFBlbTVWeTR2cG1pdHZxY0JQc1B6d3I3eXM4QUJjb01GYk5lOGoxaXRrOXBRVXFuUDNvVk41NzBvNlNZWTBra1Eyemk5RTVwd0hCNHpjVXFMUjZUUHVNb1ViamppVVVrN2lDdnprYmpxZm9OWWtWMFdjNmJWR1d5TFVmTzJWbmZKazQwTVdmYmRxNXJ2b0VWR3lmSmduWldCS1E1eEZEVm5BU3ZKYU44Z0NVSy1YcGpXY3NFM0pZTDI1d0tqNTZHYjJ5bXJVdVFIQlhiZmNHSQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOLVprbG5yUFVLdU1uTDNGMzd1NUdSWS1nQ1RVN1VkeUowdld0MlJsSXZaMzFkdzhxRE9qbWFyaHRDQjNDMzMxOHUwOGxXV2U3QVdBSEtoYmIyd25wSE43blJkTmYxRDljYTZjQzVTMFd4bkhad3VZbXJjZ3FvcnRMclZBbHJrTjc0bi05LU0yOElnN3N3Z0NYSA?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxQM0VUakVWXzQwbERmWTdfRENqUjZORjVsRjJqMHcyc0tWWXJxOE9qblo0S21pZFZhRGp5NEFTbzFHQXlfV2FWVlNnMnlTMGFyekY3UGlFeWxFeE5NcE95OF9ldWJoOEI2RlVqSzl1TGlRVXN1dUNyNjd5a1BLaGNMdThaX3RyNm5Fb0czWHpNWjhsSTVmcDN5Nl9kRk5JaEZ5a19kd2xuS2trVGUtSEVWNDJ5Z01NbUUxS2FLYTVvLXloTWJ5aUhlZnlrb2lMVC01MmhYZ0MxYw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
