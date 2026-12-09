# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:34:55.465978+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 10 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 34.78%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 337.6400 |
| Return 1D (%) | -0.9272 |
| Return 1W (%) | -10.7528 |
| Return 1M (%) | -10.0682 |
| Return YTD (%) | 11.9796 |
| Return 1Y (%) | 13.0332 |
| Annualized volatility (%) | 46.6409 |
| Beta vs SPY | 2.3640 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.4958 |
| Downside deviation (rf=0, %) | 32.1697 |
| Sortino (rf=0) | 0.7189 |
| Historical VaR 95% (1D, %) | 4.4881 |
| Historical ES 95% (1D, %) | 6.3679 |
| Correlation vs SPY | 0.7667 |
| Tracking error vs SPY (%) | 36.3648 |
| P/E (trailing) | 22.08 |
| P/B | 64.85 |
| EV/EBITDA | 3.08 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.42 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 404.6082 |
| Close vs MA50 (%) | -16.5514 |
| MA200 | 402.0703 |
| Close vs MA200 (%) | -16.0246 |
| RSI (14, Wilder) | 39.4830 |
| MACD (12,26) | -14.0647 |
| MACD signal (9) | -14.5877 |
| MACD histogram | 0.5230 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 337.6400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9272 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -10.7528 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.0682 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.9796 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.0332 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.6409 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.1697 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7189 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4881 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3679 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7667 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3648 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3640 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4958 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.4196 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.0824 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.4830 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5230 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.5514 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -16.0246 -> Clearly below the moving-average trend level.

## TAILWINDS

### Not Nvidia. Not Broadcom. This Is the Artificial Intelligence (AI) Chip Stock Wall Street Is Underestimating for 2027.
- Summary: Wall Street underestimates AI chip stock, suggesting upside potential for TSMC.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPYm5sNjFwY2VPUWRkSWZxTkM1eEFTUVVsdmNvSHd2eWlPUktQR1ZTWkQyZHdsVDYyUlVtVzk2T0M1eExlbFF4SER0UVY4VFRlNnNxQ3NRODVvdzJtWXhtUmQyOVVIMXc5OUp2YlU0S1hkaWFSTEdHVFhLZnlDMWxtVTR6VzFrTlpmak9HTFZyUXdMSXBZZVZRR3BMY0VIUDZxcHVZQ1RkQkNlcDdvUGtsMUNFckhwNGZ2TXVMLWFPT2hZMk5tQ01WMnhvU3NWd0tQV1V0UGZsUGdVWUpiWFJvX1JrSzRwRGVXaUZhcg?oc=5>

### Taiwan Semiconductor Is Up 24% This Year. Can TSM Stock Hit Wall Street's $590 Target by 2028?
- Summary: Duplicate of previous forecast, reinforcing bullish outlook.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5>

### Can TSM's Manufacturing Expansion Boost Its Future Growth Prospects?
- Summary: TSM plans to expand manufacturing capacity, potentially enhancing future growth.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxONHBQRmpfMXgtUy1KLXZVY0ZORE5zSFhZZEtFYU1US1hPUFphNEt5eWYxcnVkUzUxRWF5WjFteUE2YTZWUFduR2ZnMlhLZ2V0NVpNQWVzY1UzdGlaeVQ3c0JpMXhBQ1JLWUt4UFNTMTMwbmlMeU9WeTR2YjE4c3NzZkhCZF9wUXlpU0Zrc3hYUW45TXd4NWpyN2RuUkJjenM?oc=5>

### The AI Boom Has a Billion-Dollar Backbone: Taiwan Semiconductor
- Summary: AI boom drives demand for TSM's chips, boosting revenue prospects.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNaFJ4WV80WmVxbDlpRFctWm9LSkdiV09relpIcEdNVFJROWp5WFR6QTIzN1FjQmtlX2hTdnc4RHZmOGhlbjFZVkpfVWoyOG5rRjRsNkp6VUhkWjhKQU5jZEVfemR3b0oteUM0RWRJdHJacXhzM2dWc0phWVBPZEVCaU5JUjdhUUJ3akFmVVNuQ1hBQ2hRSUREQkdDbUY?oc=5>

## HEADWINDS

### Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Summary: Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5>

### Taiwan Semiconductor vs. Broadcom: One Bottleneck Separates Foundry Scale From Custom AI Chips
- Summary: Foundry bottleneck limits TSMC's custom AI chip production.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxNSEFLeWRCODVSLVJCbGVsZHI5bDFVdHJ4Wm9femJhYWkzSWdwRDhrUDZuRW93MWYxT2MyYU1OZHQyY2l4amctN0R5eHUtU3RUa0RnYm9FNzNkbU1RNUVPd21GeFhGeWJfR0lCR1VGM2RseUxaQXF5ZGhWNWhrZGlmQWVIYnhESHB3NDNtb0t0dDZfekdueW9ySzBIcHBGOGh0UUlRLVRLVjRWSUhMeTJSVnpvaXRrWGNBSVlGbkFsOVdxRlhMazNXUFNQSElQczVVMkE?oc=5>

### Can TSMC (TSM) Keep AI Growth Ahead of Its Rising Investment Bill?
- Summary: TSMC faces challenge balancing AI growth with rising investment costs.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNZWFKSFc5ZHNOdFpQSU16RkNncS1uNmNIeWZxa29ZTG92ZDk1TGlCSERoQUE2RXcwUkFlaXQ2YXV0UmhwNVlUUHB4ZXMtWGdUdHgwc3dmUHB6bWVuTWdCTndqbEhKSDdOSGxNdTc0U1lZRmR6NWR1Nm9FaXpCOEhhZkZ3RVBXZUUyTFNtMFB5c0Q?oc=5>

### TSMC: The Risks Are Piling Up, Literally
- Summary: TSMC highlights increasing operational and market risks.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQcmVNZlNBLVRRb0RTOF8zMUc5WjVrUmU3WnJVZDFlaW5NeGJNYXZIalR0LVpVVXh1dnFyX3djc1A0WElIYjJIaW9qbi0xV3VSSTNUMmdYYVNiNk5rcjc1RWpxVmo5a3R1ZEFWaDdiYjdBVEZkb0VXR05VX0ZjUzhnY2NfSjdEZw?oc=5>

## CATALYSTS

### SK Hynix, TSMC Reportedly Look to Cut Dependence on Nvidia Amid Jensen Huang's Woes
- Summary: TSMC seeks to reduce reliance on Nvidia, potentially limiting future revenue streams.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNbXM1X3BkYzA3dV8xWFRMYkFQdzl1bWx0V2p5UkdVZjJ3bFNUWUxOR3JsX04xS1RKbVd3ejF1blk5RzVQSkhueGF3SkY4SmdqcVVWd3ZNTXFsTkRsbGQwa184RkFWeWFHR3VtRE9fbzJ0YUZ4OGVfb2RVVmFOZGpla0x2U0VXZE0wYU45cHYzMXVqdUttSklQU29aR0hvOE5Qbk9DQkJhQUxHalVfaG50dlB6SC05NmY4eFM3OS12R2tfYU9P?oc=5>

### Lutnick Says “50% of Our Demand” Will Be Built in America. TSMC Still Says $265 Billion, Not $365 Billion
- Summary: Demand forecast and revenue guidance signal growth potential.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOdVNsRk5qV0Vzb1pMRF8tZXUydVJrckExYlhmOHNRSTF0U2U2SVI5ZGd2SmdIWTVZQzM5ZzRuNmxNaWo1NDNJYnpMZzhldG1iR2Uxd2JlUWM1VDVXeC1GbFBiTWJYQS11MFZwS0JjR2VtVl96clkzQkxyQTN2TFd5UVNBMDNiTjFTRF9JY2RIdGdwbURNZ2JOQ3NNVjlqVUNoS2lzdTRtbVVXOFdJbTdfQWpaY0gxMFBsNWtoUG55Qkc1dw?oc=5>

### Citi sees 77% upside in TSMC after Arizona milestone
- Summary: Analyst upgrade following milestone boosts valuation outlook.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNWXg4WS1UZDNuTTJUcDh2eEdnT004MzFULXdJMWZIVWpWbFpwaXJRTnVMRWhnbWt4cnZwS19ON2pxZHExQUp5elBxMzhoa25sZEdBQXdBU01MWW1mTVV5WWQwbjNqWWY3WjRfdDJmby04SmdlaDlINTFLYzVmeFN3WWhBS3BTTTgxMEVIMHIxOEdrTXdFV3lwbXJn?oc=5>

### Apple Is TSMC Arizona’s “First and Largest Customer,” Says Tim Cook. That Locks In Apple’s Chip Supply
- Summary: Apple confirms it as TSMC Arizona's primary customer, securing long-term supply.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxObURXdFNldWhDNFFiYjU1LU1hY0h0YkswZFBlYUhCU3RoTEJmVFNxdUxNSHhWRzhUQm5tUkhUdktpczhUNmlXSDY2b3dJVFpYX3N0SU9yakJnUjV5S09mcGI0dmR4Mi13dm50ampqSmgyXzZlR28zVENDcDFfSE53OFpsMGF3WkdFT3pSaUczSndRYnRGZ21IRHg4X0ctZw?oc=5>

### Why Taiwan Semiconductor Manufacturing (TSM) Stock Is Down Today
- Summary: TSM stock fell today due to market factors.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFNTYWtyXzBqdG11SHkyYnVCbWU1REQzZVJEcGlYNEJJVzZHZUwtR2lvV255cVZBR0lQdVVWUlh1a3lrRFZkVzVpdEpOSUFyUDVSMGlXRE01dUNFZUdDSVBVbHFyXzduZEV2RUhCRGYtbDZGVlI4VTVULUxPUVRaMi1YRzMxMmV4OHp4SHZmTUpEcnVGNGIyLUFGdjF1VnEwRngw?oc=5>

### Two AI Semiconductor Giants, One Explosive Growth Story: Is SK Hynix or TSMC the Smarter Buy for 2027?
- Summary: Analyst compares TSMC to SK Hynix for 2027 investment.
- Date: 2026-12-08 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxQRlhqcUVSRm9wWk50LWc0akN4MXFZUzRHYUMxakNtenNMOGVhc01ib0hzZERBVDlrM1dpVlMyMXBXeUplZ2w0ZUNUX2VwOGJwYkFNMTJ3U0JMSW9JckRGem9fM1U2MjE5dTlWbHpYTzM4Rnk4bGJUeE4zZlJQYk9CQ3psVWxESDlwcWtVUm5kQjdxbmYtVmo0Qko3aUdpdE5QMHh4a0NiYnpQVV9OeFRudUpSVHlVQXRqNWFwdWdETXVFQW8zcDR5MkJDWDNYeVo0b0tONEw0TVo0M0I5SUVhX0drMjZKVEE?oc=5>

### Taiwan Semiconductor Has No Real Rival, and That's Why It's a No-Brainer Buy
- Summary: Analyst praises TSMC as a superior buy with no rivals.
- Date: 2026-12-05 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNSjdzUl81RkpEMkZxRHpqczd0cGpOcm0xeFl3ckllRVBOM2lIbjcwR0VQUmlPZU9vQjhzaE5BejJ3dnlFTjgxVGcwSGVSVXpDQVJaelp0V3EtZHltLWhnQlFUT3JBVU80aVhjbXdEd2ZxQ015M2M0emVSREtVQWh3QjM2UThqYl9KM09oQzFOZG9jY3JpSFFCMGVMRTJFTHlpM1RzVm9R?oc=5>

### Prediction: This Will Be Taiwan Semiconductor's Stock Price by the End of 2027
- Summary: Analyst predicts TSMC stock price trajectory to 2027.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNS2N2VlNmYUZkQmlvX19sMElRWElCTjdCTUZwZzFXc0JyaHBrV3dBVEhnOTN1QlV6ZXcwb3NtekxJV1BlYUdhdUpxLWc0YTkyb1kxYVV3UEwxcjNhRXA0RzV1UERJM19xd0ZQSmhkR3pSaUwxcFpYNDh4dDlXZHFXejUtRnpNSi1nN0NCa2VGakUzMHozeXlKWEFkQ19zTzJOUS1SdjJaQ0ZNdUFnMUh3Rk03MEo0a29RYlJkcA?oc=5>

## RISKS

### Why Is Taiwan Semiconductor Manufacturing (TSM) Reconsidering A Longtan Fab In Taiwan?
- Summary: TSM reevaluates Longtan fab plans, indicating potential operational changes.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNWWlpdDRoaVBobWFFem5LdEpxb04ybUVVMFp6ZEFmQmloR1FIYXNwTUVNZ1ZwdG1hOXRvQ3V0RUJQZmlCUkE1VVdfM3RZSjVWVWw0SmZDWVN3R3hIaEFUek1zaUFPRUk5YkM4SklmUXE1Mk9rWE9paUliQWc1TW1vaHNuWjFPMndvQi1OVlJOb2tsQ0tCc3NybTBwV18yaTAwZE5LWlh3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **22.08** | **64.85** | **3.08** | **50.90** | **1,751,160,848,384.00 USD** | **13.03** |
| UMC | 12.47 | 2.30 | -0.32 | 25.60 | 33,526,253,568.00 USD | 68.63 |
| GFS | 103.58 | 1.74 | 9.99 | 12.50 | 20,787,265,536.00 USD | -6.22 |
| INTC | N/A | 2.56 | 16.04 | 20.90 | 294,185,238,528.00 USD | 37.34 |

Peers fetched as_of: 2026-12-08; TSM reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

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

- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPYm5sNjFwY2VPUWRkSWZxTkM1eEFTUVVsdmNvSHd2eWlPUktQR1ZTWkQyZHdsVDYyUlVtVzk2T0M1eExlbFF4SER0UVY4VFRlNnNxQ3NRODVvdzJtWXhtUmQyOVVIMXc5OUp2YlU0S1hkaWFSTEdHVFhLZnlDMWxtVTR6VzFrTlpmak9HTFZyUXdMSXBZZVZRR3BMY0VIUDZxcHVZQ1RkQkNlcDdvUGtsMUNFckhwNGZ2TXVMLWFPT2hZMk5tQ01WMnhvU3NWd0tQV1V0UGZsUGdVWUpiWFJvX1JrSzRwRGVXaUZhcg?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxONHBQRmpfMXgtUy1KLXZVY0ZORE5zSFhZZEtFYU1US1hPUFphNEt5eWYxcnVkUzUxRWF5WjFteUE2YTZWUFduR2ZnMlhLZ2V0NVpNQWVzY1UzdGlaeVQ3c0JpMXhBQ1JLWUt4UFNTMTMwbmlMeU9WeTR2YjE4c3NzZkhCZF9wUXlpU0Zrc3hYUW45TXd4NWpyN2RuUkJjenM?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNaFJ4WV80WmVxbDlpRFctWm9LSkdiV09relpIcEdNVFJROWp5WFR6QTIzN1FjQmtlX2hTdnc4RHZmOGhlbjFZVkpfVWoyOG5rRjRsNkp6VUhkWjhKQU5jZEVfemR3b0oteUM0RWRJdHJacXhzM2dWc0phWVBPZEVCaU5JUjdhUUJ3akFmVVNuQ1hBQ2hRSUREQkdDbUY?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNSHpBdkRBQUk5djNia3BJZGFKblNrUXljM21mVEZwQkt2Z21lMWwyem81bkpQcUtFMFZCeUROM3UtME9JeFBickVXaFNRcnp2dTYtdHlhVHhKcWFWLVFlXzZHUzVmNUFzdXNGeGM3MWowRkZrVWFoQmdyTElESmxIN01VMWhaQ3k4OENnQ3VQMGU0YVZ4M18zWTBKQ2o4czdUSEI4UkhxZGF0UQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxNSEFLeWRCODVSLVJCbGVsZHI5bDFVdHJ4Wm9femJhYWkzSWdwRDhrUDZuRW93MWYxT2MyYU1OZHQyY2l4amctN0R5eHUtU3RUa0RnYm9FNzNkbU1RNUVPd21GeFhGeWJfR0lCR1VGM2RseUxaQXF5ZGhWNWhrZGlmQWVIYnhESHB3NDNtb0t0dDZfekdueW9ySzBIcHBGOGh0UUlRLVRLVjRWSUhMeTJSVnpvaXRrWGNBSVlGbkFsOVdxRlhMazNXUFNQSElQczVVMkE?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZWFKSFc5ZHNOdFpQSU16RkNncS1uNmNIeWZxa29ZTG92ZDk1TGlCSERoQUE2RXcwUkFlaXQ2YXV0UmhwNVlUUHB4ZXMtWGdUdHgwc3dmUHB6bWVuTWdCTndqbEhKSDdOSGxNdTc0U1lZRmR6NWR1Nm9FaXpCOEhhZkZ3RVBXZUUyTFNtMFB5c0Q?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQcmVNZlNBLVRRb0RTOF8zMUc5WjVrUmU3WnJVZDFlaW5NeGJNYXZIalR0LVpVVXh1dnFyX3djc1A0WElIYjJIaW9qbi0xV3VSSTNUMmdYYVNiNk5rcjc1RWpxVmo5a3R1ZEFWaDdiYjdBVEZkb0VXR05VX0ZjUzhnY2NfSjdEZw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNbXM1X3BkYzA3dV8xWFRMYkFQdzl1bWx0V2p5UkdVZjJ3bFNUWUxOR3JsX04xS1RKbVd3ejF1blk5RzVQSkhueGF3SkY4SmdqcVVWd3ZNTXFsTkRsbGQwa184RkFWeWFHR3VtRE9fbzJ0YUZ4OGVfb2RVVmFOZGpla0x2U0VXZE0wYU45cHYzMXVqdUttSklQU29aR0hvOE5Qbk9DQkJhQUxHalVfaG50dlB6SC05NmY4eFM3OS12R2tfYU9P?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOdVNsRk5qV0Vzb1pMRF8tZXUydVJrckExYlhmOHNRSTF0U2U2SVI5ZGd2SmdIWTVZQzM5ZzRuNmxNaWo1NDNJYnpMZzhldG1iR2Uxd2JlUWM1VDVXeC1GbFBiTWJYQS11MFZwS0JjR2VtVl96clkzQkxyQTN2TFd5UVNBMDNiTjFTRF9JY2RIdGdwbURNZ2JOQ3NNVjlqVUNoS2lzdTRtbVVXOFdJbTdfQWpaY0gxMFBsNWtoUG55Qkc1dw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNWXg4WS1UZDNuTTJUcDh2eEdnT004MzFULXdJMWZIVWpWbFpwaXJRTnVMRWhnbWt4cnZwS19ON2pxZHExQUp5elBxMzhoa25sZEdBQXdBU01MWW1mTVV5WWQwbjNqWWY3WjRfdDJmby04SmdlaDlINTFLYzVmeFN3WWhBS3BTTTgxMEVIMHIxOEdrTXdFV3lwbXJn?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxObURXdFNldWhDNFFiYjU1LU1hY0h0YkswZFBlYUhCU3RoTEJmVFNxdUxNSHhWRzhUQm5tUkhUdktpczhUNmlXSDY2b3dJVFpYX3N0SU9yakJnUjV5S09mcGI0dmR4Mi13dm50ampqSmgyXzZlR28zVENDcDFfSE53OFpsMGF3WkdFT3pSaUczSndRYnRGZ21IRHg4X0ctZw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFNTYWtyXzBqdG11SHkyYnVCbWU1REQzZVJEcGlYNEJJVzZHZUwtR2lvV255cVZBR0lQdVVWUlh1a3lrRFZkVzVpdEpOSUFyUDVSMGlXRE01dUNFZUdDSVBVbHFyXzduZEV2RUhCRGYtbDZGVlI4VTVULUxPUVRaMi1YRzMxMmV4OHp4SHZmTUpEcnVGNGIyLUFGdjF1VnEwRngw?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxQRlhqcUVSRm9wWk50LWc0akN4MXFZUzRHYUMxakNtenNMOGVhc01ib0hzZERBVDlrM1dpVlMyMXBXeUplZ2w0ZUNUX2VwOGJwYkFNMTJ3U0JMSW9JckRGem9fM1U2MjE5dTlWbHpYTzM4Rnk4bGJUeE4zZlJQYk9CQ3psVWxESDlwcWtVUm5kQjdxbmYtVmo0Qko3aUdpdE5QMHh4a0NiYnpQVV9OeFRudUpSVHlVQXRqNWFwdWdETXVFQW8zcDR5MkJDWDNYeVo0b0tONEw0TVo0M0I5SUVhX0drMjZKVEE?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNSjdzUl81RkpEMkZxRHpqczd0cGpOcm0xeFl3ckllRVBOM2lIbjcwR0VQUmlPZU9vQjhzaE5BejJ3dnlFTjgxVGcwSGVSVXpDQVJaelp0V3EtZHltLWhnQlFUT3JBVU80aVhjbXdEd2ZxQ015M2M0emVSREtVQWh3QjM2UThqYl9KM09oQzFOZG9jY3JpSFFCMGVMRTJFTHlpM1RzVm9R?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNS2N2VlNmYUZkQmlvX19sMElRWElCTjdCTUZwZzFXc0JyaHBrV3dBVEhnOTN1QlV6ZXcwb3NtekxJV1BlYUdhdUpxLWc0YTkyb1kxYVV3UEwxcjNhRXA0RzV1UERJM19xd0ZQSmhkR3pSaUwxcFpYNDh4dDlXZHFXejUtRnpNSi1nN0NCa2VGakUzMHozeXlKWEFkQ19zTzJOUS1SdjJaQ0ZNdUFnMUh3Rk03MEo0a29RYlJkcA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQMHpXY25VODZXTEt2d3FSc3ZTcHdsWExYVmhoZWEtREFhV0IwRDZwRkJmcGpSbl95UzJTelV6RF9sVVJ5S2h5aERfUEpmVkNrNVcwdTF3eTdvc0gzQUI2VG1QX1dzd0J4OVhEbEtnbWlHYllqYnZ6V2ZmNjFRdFJjZWpYRXM0dDl0MS1MUGRnVHRWX0ZzMnNJU2xzdw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNWWlpdDRoaVBobWFFem5LdEpxb04ybUVVMFp6ZEFmQmloR1FIYXNwTUVNZ1ZwdG1hOXRvQ3V0RUJQZmlCUkE1VVdfM3RZSjVWVWw0SmZDWVN3R3hIaEFUek1zaUFPRUk5YkM4SklmUXE1Mk9rWE9paUliQWc1TW1vaHNuWjFPMndvQi1OVlJOb2tsQ0tCc3NybTBwV18yaTAwZE5LWlh3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
