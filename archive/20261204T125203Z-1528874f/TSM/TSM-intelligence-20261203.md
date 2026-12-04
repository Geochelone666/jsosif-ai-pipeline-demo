# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:14:40.823292+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 1, 'ai': 17, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'directional_claim_without_event_type': 3}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 9 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 38.1%; oldest publication 2026-11-29

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 376.0500 |
| Return 1D (%) | 1.4679 |
| Return 1W (%) | 9.8469 |
| Return 1M (%) | -7.1023 |
| Return YTD (%) | 24.7184 |
| Return 1Y (%) | 28.6275 |
| Annualized volatility (%) | 46.1739 |
| Beta vs SPY | 2.3430 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.7773 |
| Downside deviation (rf=0, %) | 31.4392 |
| Sortino (rf=0) | 1.1416 |
| Historical VaR 95% (1D, %) | 4.3901 |
| Historical ES 95% (1D, %) | 6.3161 |
| Correlation vs SPY | 0.7618 |
| Tracking error vs SPY (%) | 36.0723 |
| P/E (trailing) | 24.01 |
| P/B | 72.23 |
| EV/EBITDA | 3.53 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 16.06 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 410.9640 |
| Close vs MA50 (%) | -8.4956 |
| MA200 | 402.3479 |
| Close vs MA200 (%) | -6.5361 |
| RSI (14, Wilder) | 48.7313 |
| MACD (12,26) | -12.1388 |
| MACD signal (9) | -15.9211 |
| MACD histogram | 3.7824 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 376.0500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4679 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.8469 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.1023 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.7184 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 28.6275 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.1739 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.4392 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1416 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3901 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3161 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7618 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.0723 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3430 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7773 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.0600 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.0134 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.7313 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.7824 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.4956 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.5361 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC: Unlocking Margin Upside As 2nm Scales (NYSE:TSM)
- Summary: TSMC’s 2nm process scaling boosts margin potential, signaling stronger future earnings.
- Date: 2026-12-01 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNSUxPek1qWDlUUzR2Sm50V2pENHFTdUE0bm9RMlNrTGJlWllmaWw3d3IyM1V6VjEzWUh3MkEzMlhUYlFiWE9DMWtIZmthUGc3ejVNTEtvTi1OLXlPRjVLdHM5N1pyempYclhSaDUtSVdQX0Z5dS04SVRuZ3BobUlOcDY4YjNOWGtfVnNQbmxPTEMyUnM?oc=5>

### Prediction: This Will Be Taiwan Semiconductor's Stock Price by the End of 2027
- Summary: Analyst forecasts TSMC’s stock price trajectory through 2027.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNSURJR3Jmc1ZoMENYV2ZSaUNPSUN3YVVPOTcwOGVTMnRMZHVzaEozdXBya0JOZnlaVERNaUZET2Fyd3RWTHE5T1BLWXU4bjFkMGtkLU5aU3JiYjBySk8tNjlkUDhVUFQ0WUpVTHA5QlVvWEJHQzVoRmpGWXVOT0FudktiNEFBQTZJcU04djczUVQxSTVyVHdaSmVkMFJuUG5KM1doSG5hSHdFU2dfSXc?oc=5>

### Taiwan Semiconductor Is Up 24% This Year. Can TSM Stock Hit Wall Street’s $590 Target by 2028?
- Summary: Year‑to‑date gains raise question of reaching $590 target by 2028.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPZkM3SFktelJqSlJzNFlJU240eVFvdU1pTUprRmczbUhQMmVHYVNwSW5td053X2lYNnhITE5QSUE0a0x1TmduVi1xeElWVG13TzhxaXdIN1MwdlRZa3IxRTdPVWZMbG9LREJUTUR5elRjZ0R5blo1ZUJ1TnNxVXJibS1zczNfVVJxUFNxQ2NUSFA1dXNFVjc1MU9uRFc0Sk0?oc=5>

### Taiwan Semiconductor Is Up 24% This Year. Can TSM Stock Hit Wall Street's $590 Target by 2028?
- Summary: Duplicate of previous forecast, reinforcing bullish outlook.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5>

## HEADWINDS

### Buffett's TSMC puzzle: out of the stock, not out of Arizona
- Summary: Highlights uncertainty around TSMC's future, possibly dampening investor confidence.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPd0pMRkc1amZ5TjBPMlF4aFFLbFFmT21MSUx1WjJWTkc1MC1DcmFtV3R4SEhWQnVXUXB1bDZ1VkFsZ24wMVZTNTktV0pxQ1Q1V092OHpISW42VEJxNlRIZWRNTUlmb09obW5CZFBBR002dkVHOVlZTjNNRjJZWFkybmdoZnVpUQ?oc=5>

### Qualcomm vs. Taiwan Semiconductor Manufacturing: Which Chip Stock Is a Better Buy for 2027?
- Summary: Comparison suggests TSM may lag behind competitors, potentially deterring investors.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxQdDlrdnlQRXMwMENMU1JIR18tZFB6b1JoX25ZUERScHZ6SkZxMDhOdnNMa0NzZUJfY3FlWWZpRWhab1hJaC1TUlRZdHczaHR0Y0NQZ0prNXplcUJXZzVsM21qcmNJUGNPVnRQRmRmV3hOallLRmR4c1l4WUd1NTZ5SGxsUnpMb3BRc19qUHpXTnVwU0J2Rk41X21yNUxrc0YxZzlNamRqZTh1WW5FTmRGU29CODZVSmhLVFRzMl90LWRyR3RzTE1pTTFBb2dsUzhTSlFYWmdTZjI?oc=5>

### Taiwan Semiconductor Is Up 24% This Year but It's Lagging Behind Intel and AMD. Could TSM Stock Catch Up and Hit $500 in 2027?
- Summary: Despite gains, TSM lags peers, raising doubts about reaching $500 target.
- Date: 2026-12-02 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5>

### The New Tariffs Spare Taiwan's Chips. What It Means for Taiwan Semiconductor and Apple Stock
- Summary: New tariffs do not affect TSMC, but market uncertainty remains.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQRVNlNTlfUXdPMloxRVBId2RGMHVmREdyNFpSc2JVVXRzbGFVSzdIWkVmRXBhNlREbTJhdXdiSThCQTRGd0ZhVjE2QlBRbTFNVnhnYTMwM25ZbV9xVHQ2VURjcEtpbE51aWFpZS16WjRGNEg4aDdONURvR21JUmRIVU9IcWpBeFNpdFhYOWJybHRIUmFLSmNvSGRidFE4eGtYOXQ5QzJRY29BdmFxMkVNMWdfMm5HdzZhTE5nYWplUlVOZm9zdWpxVlUtN3ZwNlU?oc=5>

### Warning for TSMC: SemiAnalysis Sees “Order Cancellations and Freezes” After a US Rule on Chinese Chip Designers
- Summary: US regulation may trigger order cancellations, impacting TSMC’s revenue.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxOMkxSaG5nb2NkYjNYbXNQSDdsR25QLVQ4eGNwUVh0cHpHa3lrbUZRampBOUp3eWt1WnRBaF9zRnZfV2thbHlLc21XZTNMTTNld1NQUFZab3ZDT1ZXc252Qjl4aDcyLUt4dUtBYnF2aTd5Ri1WcTNrcFFCQjBRY01nZG5FQnBUYzEySnZVdFlsSm5ocWpveWFBN0lMa0Q5S2thN1lzMVEyMkhUZUUwZ3VfRTRKdzdJS0M1ZWZMazdhMDVfeTk0c3lZcG9lVkk4STk1RDRya2hyS1R2dDAtTXF4Qg?oc=5>

### Taiwan Semiconductor is Down 10% in 6 Months: This Wall Street Desk Says 165% Gains to Come
- Summary: Recent decline flagged, but analysts expect future gains.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOTnZ2UEp2TkFKVnVuYzNSRXcyMFJ4SU5KazlsQU10RDVZNmJhYmtXTnBRYmJ4bUxjWk5JLS1yNEg1dVlhNjFjcXptRmxFRzZHVGNtU0Q1bWQ1cGRfOUZQc19GMUhQam9xRmNSUGVuSlZJNngySndpdm0ybkpMR0c0aWYzUWtlYW9HVE5lM3JZU1ZvTVZwWXdTWmRoQQ?oc=5>

## CATALYSTS

### TSMC Stock: My Price Target After Its 51% Revenue Growth
- Summary: TSMC Stock: My Price Target After Its 51% Revenue Growth
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNWXJXWjFQUGNpbXNGME0tblRXRU51dnBEaDNXRjJMOTYxY2JCVk94VDM0Vnh0VjJ1OVFoQndhdWQxZ2F3TmJqanZQVmxJTlktdnRNWTZva2VsNzBiQWMtQWlfN1NfMDJNcWptSDltRkVmcWVRVU02Yk5yY1Q0eUVaRzdFTzRlSlRfTmwwR0o0NGZNOExjTkczazhQVVQ2dVU?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) is Officially the #6 Stock Among Hedge Funds
- Summary: Hedge funds rank TSM as their sixth most held stock, indicating strong institutional interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Reached Version 0.9 Of Its A14 Process Kit
- Summary: TSM announced it has achieved version 0.9 of its A14 process kit, marking a milestone in its manufacturing roadmap.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQNDR1OXBiSUtBUlRvWFBzTXlEc1NoYU9NeERlZlRQUTZpVVVOZmJ2VmtCRlVBakN6WU9BWnhxS2hYbUV1aTVydndZeUVCNWlUQS1JUEI4MEFNUW1ubHhIQ1hNN2ExbFV1Tll5SWRzT0FXQUtrVlc2OWpBR0hLaGstSXUxcGJ5dEJXS0lEUzRUTk1QMkw4MlZUbk4tYWQwSTB6b3MxVlBqWTR6Q1U?oc=5>

### Why TSMC Stock Is Climbing Today Ahead of Trump’s Arizona Plant Visit?
- Summary: TSM stock price rises ahead of Trump’s visit to the Arizona plant, reflecting positive market sentiment.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5>

### TSMC Stocks Slide 2.62% as China Curbs and Nvidia Scrutiny Rattle Chips
- Summary: TSMC shares fell 2.62% amid China restrictions and Nvidia scrutiny, reflecting market concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNNUM3NkE1d3hxRE9TREdoN19XakxtMi1ZOU1MdjMxV091eEhtbTJGeGFwMmRtYlpDZ05IaUtJZmxKSm1Va3ZGV2FTUDhueXRYeF9LWXlZUlNIQm16WmxJN0YtZGFzdE1UWTdqWDMzNU9WU010N1o4RDUxMWJhTjNFYlcwcEtPOW52alNTSWtsQXQ?oc=5>

### TSMC Is Over 24% Off Its High. I'd Buy the Dip.
- Summary: TSMC shares are 24% below peak, prompting bullish buying signals.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOeVNTakY0d1Y4TUZhd3FoTnZZbVRTc0dIVEh3WWM2STJuT3BMdlkwUHJRV09BQlpBa3pET3ZGLXdJNDRSUXlXaGpBV2JYcTY1RTB6R1ZqbzZJNDJtN1hMOVRLejBiRTVvVU5Hdm1fY3E5bFdVSTNaTUo1RWM3ZkhUXzJCNDl5cUV3T2twSzNPMA?oc=5>

### Taiwan Semiconductor Manufacturing (NYSE:TSM) Stock Jumps 1.3% - Time to Buy?
- Summary: TSM shares rose 1.3%, suggesting a buying opportunity.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPTjJyMEFJQjZPQVhyUlV2YkFGalMzU1dyM0gxMGwyNEEwU1FYMjFTVFc1RlFRQjgwMjFDd2tTX1hubVhKQmVnYkYyWnowS050YVhVb2FUNUMzX0NaT1FCNDM3NVhjMm4teUxIbWtSekxoWGlxbHoxVTRSU2JmSEFVTjlib3dLRjUxTUQxYTNWM01DY3o4QXFTSlNWWFVpZWZ0MldhNlF3VnBSTEF5bVYtX0ExYUJOTkFlOWpRa3poUFhEdHNsOW1hVlhn?oc=5>

### Taiwan Semiconductor Just Dropped 24% to $371—Why I Can’t Stop Buying Before Wall Street Wakes Up
- Summary: TSM shares fell 24% to $371, yet investors remain bullish.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQTE03M3ROVEJGaWFUNlFKZnpfNk1DX1lHR2hIekRPSnU1WjlUSHNjWWJ6LXJkZDVZYXRaYTBFX3NrZGZIWGU3MFBJb3A3OXNyUlNJRHlYXzlFQUxmOEcxbGJjdGNHS2RHTkRaR3pndjV5U21nWjZpNGQ3cGdFR29PYWJxd2NlU1AwMjZfdmVfaDVaYUhPQTlDNWdLWmhveVZQd1l4Wk9YRTVJYmRaczEtbDQzbVJtdUJZakkyWjY4YVFMQy1KZmJMdkVpNzB4ZVFoREY5ZQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **24.01** | **72.23** | **3.53** | **50.90** | **1,950,373,117,952.00 USD** | **28.63** |
| UMC | 13.65 | 2.50 | -0.30 | 25.60 | 36,287,778,816.00 USD | 87.57 |
| GFS | 114.22 | 1.92 | 11.04 | 12.50 | 22,922,293,248.00 USD | 8.38 |
| INTC | N/A | 2.91 | 18.18 | 20.90 | 335,163,883,520.00 USD | 44.10 |

Peers fetched as_of: 2026-12-03; TSM reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMikwFBVV95cUxNSUxPek1qWDlUUzR2Sm50V2pENHFTdUE0bm9RMlNrTGJlWllmaWw3d3IyM1V6VjEzWUh3MkEzMlhUYlFiWE9DMWtIZmthUGc3ejVNTEtvTi1OLXlPRjVLdHM5N1pyempYclhSaDUtSVdQX0Z5dS04SVRuZ3BobUlOcDY4YjNOWGtfVnNQbmxPTEMyUnM?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNSURJR3Jmc1ZoMENYV2ZSaUNPSUN3YVVPOTcwOGVTMnRMZHVzaEozdXBya0JOZnlaVERNaUZET2Fyd3RWTHE5T1BLWXU4bjFkMGtkLU5aU3JiYjBySk8tNjlkUDhVUFQ0WUpVTHA5QlVvWEJHQzVoRmpGWXVOT0FudktiNEFBQTZJcU04djczUVQxSTVyVHdaSmVkMFJuUG5KM1doSG5hSHdFU2dfSXc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNS2N2VlNmYUZkQmlvX19sMElRWElCTjdCTUZwZzFXc0JyaHBrV3dBVEhnOTN1QlV6ZXcwb3NtekxJV1BlYUdhdUpxLWc0YTkyb1kxYVV3UEwxcjNhRXA0RzV1UERJM19xd0ZQSmhkR3pSaUwxcFpYNDh4dDlXZHFXejUtRnpNSi1nN0NCa2VGakUzMHozeXlKWEFkQ19zTzJOUS1SdjJaQ0ZNdUFnMUh3Rk03MEo0a29RYlJkcA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPZkM3SFktelJqSlJzNFlJU240eVFvdU1pTUprRmczbUhQMmVHYVNwSW5td053X2lYNnhITE5QSUE0a0x1TmduVi1xeElWVG13TzhxaXdIN1MwdlRZa3IxRTdPVWZMbG9LREJUTUR5elRjZ0R5blo1ZUJ1TnNxVXJibS1zczNfVVJxUFNxQ2NUSFA1dXNFVjc1MU9uRFc0Sk0?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPd0pMRkc1amZ5TjBPMlF4aFFLbFFmT21MSUx1WjJWTkc1MC1DcmFtV3R4SEhWQnVXUXB1bDZ1VkFsZ24wMVZTNTktV0pxQ1Q1V092OHpISW42VEJxNlRIZWRNTUlmb09obW5CZFBBR002dkVHOVlZTjNNRjJZWFkybmdoZnVpUQ?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQdDlrdnlQRXMwMENMU1JIR18tZFB6b1JoX25ZUERScHZ6SkZxMDhOdnNMa0NzZUJfY3FlWWZpRWhab1hJaC1TUlRZdHczaHR0Y0NQZ0prNXplcUJXZzVsM21qcmNJUGNPVnRQRmRmV3hOallLRmR4c1l4WUd1NTZ5SGxsUnpMb3BRc19qUHpXTnVwU0J2Rk41X21yNUxrc0YxZzlNamRqZTh1WW5FTmRGU29CODZVSmhLVFRzMl90LWRyR3RzTE1pTTFBb2dsUzhTSlFYWmdTZjI?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQRVNlNTlfUXdPMloxRVBId2RGMHVmREdyNFpSc2JVVXRzbGFVSzdIWkVmRXBhNlREbTJhdXdiSThCQTRGd0ZhVjE2QlBRbTFNVnhnYTMwM25ZbV9xVHQ2VURjcEtpbE51aWFpZS16WjRGNEg4aDdONURvR21JUmRIVU9IcWpBeFNpdFhYOWJybHRIUmFLSmNvSGRidFE4eGtYOXQ5QzJRY29BdmFxMkVNMWdfMm5HdzZhTE5nYWplUlVOZm9zdWpxVlUtN3ZwNlU?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxOMkxSaG5nb2NkYjNYbXNQSDdsR25QLVQ4eGNwUVh0cHpHa3lrbUZRampBOUp3eWt1WnRBaF9zRnZfV2thbHlLc21XZTNMTTNld1NQUFZab3ZDT1ZXc252Qjl4aDcyLUt4dUtBYnF2aTd5Ri1WcTNrcFFCQjBRY01nZG5FQnBUYzEySnZVdFlsSm5ocWpveWFBN0lMa0Q5S2thN1lzMVEyMkhUZUUwZ3VfRTRKdzdJS0M1ZWZMazdhMDVfeTk0c3lZcG9lVkk4STk1RDRya2hyS1R2dDAtTXF4Qg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOTnZ2UEp2TkFKVnVuYzNSRXcyMFJ4SU5KazlsQU10RDVZNmJhYmtXTnBRYmJ4bUxjWk5JLS1yNEg1dVlhNjFjcXptRmxFRzZHVGNtU0Q1bWQ1cGRfOUZQc19GMUhQam9xRmNSUGVuSlZJNngySndpdm0ybkpMR0c0aWYzUWtlYW9HVE5lM3JZU1ZvTVZwWXdTWmRoQQ?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxNeW1KNzYzMkFSWGRPbWtyVTFZVVhUMlZDa2RGb1lCaGdpOWFCQWdCYndXOWhTbk5ncHB0SEFZSHVlOG9RVjMtV0E4WnB6NjlWdHNBbzJ0NTJzTzFYanEyV2lzVkZXb1RPQmF3YWM4TWMwTU16RHRvUHJaTldSZjhPRWdHMlFnbzdXWjNNSlJycEJKbVc1N0k2Q1l2OWhyNEhQLWZwaVNjbXZpQ0k4b3RLT25rVktjV3ZyOEJDSUZMZDR4NkpGUHlzWFhFZXY?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNWXJXWjFQUGNpbXNGME0tblRXRU51dnBEaDNXRjJMOTYxY2JCVk94VDM0Vnh0VjJ1OVFoQndhdWQxZ2F3TmJqanZQVmxJTlktdnRNWTZva2VsNzBiQWMtQWlfN1NfMDJNcWptSDltRkVmcWVRVU02Yk5yY1Q0eUVaRzdFTzRlSlRfTmwwR0o0NGZNOExjTkczazhQVVQ2dVU?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQNDR1OXBiSUtBUlRvWFBzTXlEc1NoYU9NeERlZlRQUTZpVVVOZmJ2VmtCRlVBakN6WU9BWnhxS2hYbUV1aTVydndZeUVCNWlUQS1JUEI4MEFNUW1ubHhIQ1hNN2ExbFV1Tll5SWRzT0FXQUtrVlc2OWpBR0hLaGstSXUxcGJ5dEJXS0lEUzRUTk1QMkw4MlZUbk4tYWQwSTB6b3MxVlBqWTR6Q1U?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNNUM3NkE1d3hxRE9TREdoN19XakxtMi1ZOU1MdjMxV091eEhtbTJGeGFwMmRtYlpDZ05IaUtJZmxKSm1Va3ZGV2FTUDhueXRYeF9LWXlZUlNIQm16WmxJN0YtZGFzdE1UWTdqWDMzNU9WU010N1o4RDUxMWJhTjNFYlcwcEtPOW52alNTSWtsQXQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOeVNTakY0d1Y4TUZhd3FoTnZZbVRTc0dIVEh3WWM2STJuT3BMdlkwUHJRV09BQlpBa3pET3ZGLXdJNDRSUXlXaGpBV2JYcTY1RTB6R1ZqbzZJNDJtN1hMOVRLejBiRTVvVU5Hdm1fY3E5bFdVSTNaTUo1RWM3ZkhUXzJCNDl5cUV3T2twSzNPMA?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPaG92STFnSnl3YzdvTHMtdzUtSlg2ZEdTbTRMWWpaTUNKRmx1MUhCdmg1RFN6YzUxNVBNQ1BsWURMQ3dYVWhBLWhEMmpxdHFRbW5GOGNJdFdkQ1NhcFJpdkEwNllMbllIcUFERUtPV181N1g2aXNGOVV5Ul9RUy0xYmN1dTBxYmoydXkxR1FPRHA5eTFVRGJtNjB6bjRwQThsSEE4?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPTjJyMEFJQjZPQVhyUlV2YkFGalMzU1dyM0gxMGwyNEEwU1FYMjFTVFc1RlFRQjgwMjFDd2tTX1hubVhKQmVnYkYyWnowS050YVhVb2FUNUMzX0NaT1FCNDM3NVhjMm4teUxIbWtSekxoWGlxbHoxVTRSU2JmSEFVTjlib3dLRjUxTUQxYTNWM01DY3o4QXFTSlNWWFVpZWZ0MldhNlF3VnBSTEF5bVYtX0ExYUJOTkFlOWpRa3poUFhEdHNsOW1hVlhn?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQTE03M3ROVEJGaWFUNlFKZnpfNk1DX1lHR2hIekRPSnU1WjlUSHNjWWJ6LXJkZDVZYXRaYTBFX3NrZGZIWGU3MFBJb3A3OXNyUlNJRHlYXzlFQUxmOEcxbGJjdGNHS2RHTkRaR3pndjV5U21nWjZpNGQ3cGdFR29PYWJxd2NlU1AwMjZfdmVfaDVaYUhPQTlDNWdLWmhveVZQd1l4Wk9YRTVJYmRaczEtbDQzbVJtdUJZakkyWjY4YVFMQy1KZmJMdkVpNzB4ZVFoREY5ZQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
