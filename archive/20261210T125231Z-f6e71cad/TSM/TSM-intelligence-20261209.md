# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:12:49.157231+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 14, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'low_uncalibrated_model_confidence': 1, 'negative_sentiment_in_tailwinds': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 341.4300 |
| Return 1D (%) | 1.1225 |
| Return 1W (%) | -7.8735 |
| Return 1M (%) | -12.1430 |
| Return YTD (%) | 13.2366 |
| Return 1Y (%) | 13.7219 |
| Annualized volatility (%) | 46.6504 |
| Beta vs SPY | 2.3645 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.5089 |
| Downside deviation (rf=0, %) | 32.1697 |
| Sortino (rf=0) | 0.7380 |
| Historical VaR 95% (1D, %) | 4.4881 |
| Historical ES 95% (1D, %) | 6.3679 |
| Correlation vs SPY | 0.7666 |
| Tracking error vs SPY (%) | 36.3749 |
| P/E (trailing) | 21.89 |
| P/B | 65.58 |
| EV/EBITDA | 3.13 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.58 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 402.2980 |
| Close vs MA50 (%) | -15.1301 |
| MA200 | 401.8637 |
| Close vs MA200 (%) | -15.0384 |
| RSI (14, Wilder) | 40.8036 |
| MACD (12,26) | -14.3733 |
| MACD signal (9) | -14.5448 |
| MACD histogram | 0.1715 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 341.4300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1225 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.8735 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -12.1430 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.2366 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.7219 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.6504 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.1697 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7380 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4881 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3679 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7666 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3749 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3645 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5089 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.5815 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.8865 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.8036 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1715 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.1301 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -15.0384 -> Clearly below the moving-average trend level.

## TAILWINDS

### Can TSM's Manufacturing Expansion Boost Its Future Growth Prospects?
- Summary: TSM plans to expand manufacturing capacity, potentially enhancing future growth.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxONHBQRmpfMXgtUy1KLXZVY0ZORE5zSFhZZEtFYU1US1hPUFphNEt5eWYxcnVkUzUxRWF5WjFteUE2YTZWUFduR2ZnMlhLZ2V0NVpNQWVzY1UzdGlaeVQ3c0JpMXhBQ1JLWUt4UFNTMTMwbmlMeU9WeTR2YjE4c3NzZkhCZF9wUXlpU0Zrc3hYUW45TXd4NWpyN2RuUkJjenM?oc=5>

### Taiwan Semiconductor Is Up 24% This Year. Can TSM Stock Hit Wall Street's $590 Target by 2028?
- Summary: Duplicate of previous forecast, reinforcing bullish outlook.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5>

### Not Nvidia. Not Broadcom. This Is the Artificial Intelligence (AI) Chip Stock Wall Street Is Underestimating for 2027.
- Summary: Wall Street underestimates AI chip stock, suggesting upside potential for TSMC.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPYm5sNjFwY2VPUWRkSWZxTkM1eEFTUVVsdmNvSHd2eWlPUktQR1ZTWkQyZHdsVDYyUlVtVzk2T0M1eExlbFF4SER0UVY4VFRlNnNxQ3NRODVvdzJtWXhtUmQyOVVIMXc5OUp2YlU0S1hkaWFSTEdHVFhLZnlDMWxtVTR6VzFrTlpmak9HTFZyUXdMSXBZZVZRR3BMY0VIUDZxcHVZQ1RkQkNlcDdvUGtsMUNFckhwNGZ2TXVMLWFPT2hZMk5tQ01WMnhvU3NWd0tQV1V0UGZsUGdVWUpiWFJvX1JrSzRwRGVXaUZhcg?oc=5>

### Trump Heads to TSMC's Arizona Plant Today. Taiwan Semiconductor Slides 3% as a Report on OpenAI's Revenue Rattles Chip Stocks
- Summary: TSM shares fell 3% after OpenAI revenue report rattles chip stocks.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxQb0c1cGltSlUySlVYQnE3cFFmdkFGRU9HcjFORFdsMlpSVGtxbFZOQU9mTkdoZWRCcUJrYkVqQzNfTkZqeW8xN1VPSGZ3cDk2UWxZcFZXOW81cWpRaE15QnBlQWlfVTlPd2xNZTRNeFU4emxhb0pfTzFOTTZTMUFrb0k4dTNXOHB0bHJRTmltYUJDSkY4T21nMm1tbXJEMFhJdG93cUh0Sm4wMnAyTkFiNzByV2tzZ0N4LU5iMDdLbVJ3emFjNHlOYV9qUXVUSlZuc2Y0LXRjUDAyaWk2aHJROTFOZ0FZVHo3enNEUzZxMGdWZ2M3bnB0Ng?oc=5>

### Taiwan Semiconductor Manufacturing (NYSE:TSM) Shares Climb 1.1% - Should You Buy?
- Summary: TSM shares rose 1.1% prompting buy recommendation.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPLWlWNE5HOHBPeXR0eW40VVJRMFkySy04RW12dDZDcnI0c2VES2tNbDBxNC1VQkx1al9iYkg4T3dZa0hsQlFiWW1Uekw1bG01Z0tIUWF5YlZaRUVjR2Rsb3VXYnE2b3NublNtWjhMZ1Z1Sjl0QV9IMy1NNVhGWXBrMHZLVzdsUEJPWmQzYzE0dTItdHBDNng2YTVBU1B3ZGZvX0JoaEV1R2MxYnBxRm4xWi1Hb0Z6WDBuWEJhWW5jc2ZONy1tLXBkVWdINUg3WWM?oc=5>

## HEADWINDS

### Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Summary: Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5>

### TSMC Falls 4% on Nvidia’s Taiwan Shipment Review: Strategist Says Taiwan Is “In the Firing Line”
- Summary: TSMC Falls 4% on Nvidia’s Taiwan Shipment Review: Strategist Says Taiwan Is “In the Firing Line”
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQWmdGbWYtTjRvd3ZDVFFmUVVTbHdRTF9yaWp0RjhITmRGWEwxWUdERHNuUkVVVUt4M0UtMm9adk9WOXAzSVJpQ25JTkdRUUdnNjNWMVl2Q3Ywd0JOaGdaRmpDV2p4cUNlcGtGQU5nSndZcUlHYThfN09Xb0w2ZnV0ZWNIeXduMGNNNGh1TFVqaFZXTDBtNGNMSl8ycnEzaVN3aDQ3VUtvcUhOb1FfR0IyTmxudWs4U0ha?oc=5>

### TSMC: The Risks Are Piling Up, Literally
- Summary: TSMC highlights increasing operational and market risks.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQcmVNZlNBLVRRb0RTOF8zMUc5WjVrUmU3WnJVZDFlaW5NeGJNYXZIalR0LVpVVXh1dnFyX3djc1A0WElIYjJIaW9qbi0xV3VSSTNUMmdYYVNiNk5rcjc1RWpxVmo5a3R1ZEFWaDdiYjdBVEZkb0VXR05VX0ZjUzhnY2NfSjdEZw?oc=5>

### TSMC Is Down 26% From Its October High, but C.C. Wei Doesn’t Have “Any More Wafers to Share”
- Summary: TSMC shares fell 26% from October peak, indicating short-term downside pressure.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPWm5MaWdBWDJudVl2RkJRUVY4Y04yQzBTaG9kQkpWMVBzTnlLVHBHZ3pHNmdwNlJzVm5OZ1owUFFxeTlQUTNWSWlkeEpFOXF0VVgwOEduc1hQUXFBNEI5TEVNMERSUDFnMWxlZTJSRkdwUUZNU3V5T1hHWTRPazhXUHRiU1A3dnJ6bGtxQzAtU3RPeVZzU1NJUEg4UUtUbkhVS29UVW1OWkRUbzliYVRHUmp3?oc=5>

## CATALYSTS

### Lutnick Says “50% of Our Demand” Will Be Built in America. TSMC Still Says $265 Billion, Not $365 Billion
- Summary: Demand forecast and revenue guidance signal growth potential.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOdVNsRk5qV0Vzb1pMRF8tZXUydVJrckExYlhmOHNRSTF0U2U2SVI5ZGd2SmdIWTVZQzM5ZzRuNmxNaWo1NDNJYnpMZzhldG1iR2Uxd2JlUWM1VDVXeC1GbFBiTWJYQS11MFZwS0JjR2VtVl96clkzQkxyQTN2TFd5UVNBMDNiTjFTRF9JY2RIdGdwbURNZ2JOQ3NNVjlqVUNoS2lzdTRtbVVXOFdJbTdfQWpaY0gxMFBsNWtoUG55Qkc1dw?oc=5>

### Why Taiwan Semiconductor Manufacturing (TSM) Stock Is Down Today
- Summary: TSM stock fell today due to market factors.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFNTYWtyXzBqdG11SHkyYnVCbWU1REQzZVJEcGlYNEJJVzZHZUwtR2lvV255cVZBR0lQdVVWUlh1a3lrRFZkVzVpdEpOSUFyUDVSMGlXRE01dUNFZUdDSVBVbHFyXzduZEV2RUhCRGYtbDZGVlI4VTVULUxPUVRaMi1YRzMxMmV4OHp4SHZmTUpEcnVGNGIyLUFGdjF1VnEwRngw?oc=5>

### Taiwan Semiconductor Has No Real Rival, and That's Why It's a No-Brainer Buy
- Summary: Analyst praises TSMC as a superior buy with no rivals.
- Date: 2026-12-05 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNSjdzUl81RkpEMkZxRHpqczd0cGpOcm0xeFl3ckllRVBOM2lIbjcwR0VQUmlPZU9vQjhzaE5BejJ3dnlFTjgxVGcwSGVSVXpDQVJaelp0V3EtZHltLWhnQlFUT3JBVU80aVhjbXdEd2ZxQ015M2M0emVSREtVQWh3QjM2UThqYl9KM09oQzFOZG9jY3JpSFFCMGVMRTJFTHlpM1RzVm9R?oc=5>

### TSMC announces $265B investment plan, breaks ground on fifth Arizona fab
- Summary: TSMC plans $265B investment, starts fifth Arizona fab, signaling long-term growth.
- Date: 2026-12-07 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNWGZueW9CMEpUbVB2U1BEenlzakpnNmNsZzZGaW9lZmFLdzRWVnlhNHBPUHdiVy1tSlBfNU5LNHJ4ekpxNENtdHZNQXZFR212bnZYZEZLeUV4MGZ1eU84WG9tRzBTWFhwUG4yWWZKMFd3UVk3OGtkektqVlVNbmR4amhUX0taLUt6cnNJWHZtVmp0bGRsTmg3VmR5aTg?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) executive Wang bought 57 shares for $3,998 at $70.14
- Summary: Insider purchase of 57 shares by executive Wang at $70.14 per share.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQTmtzVGRDYXVvelZpcmQtVHZXUTRGLW9qc2sxYnlkUkZJbVBtQWVaUGYtVTdNdjdBbGs1aGpSTHFPVUY0Y0s2WVU4Y2Z0UnlIUERoUEFUTy0yUVlfY3BrVlRFdzYtRExoNko5UjkxYUJ5UW9RbXJEdHNfQWxMS0JuRUdSdDFBVjdRc2ZjbkdCelc3YVJ5M21GekVVR3FnZ0U?oc=5>

## RISKS

### Taiwan Semiconductor Short Interest Rises After Q3 Results
- Summary: Short interest in TSM rises post-Q3, indicating potential downside pressure.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNLUxoTjlWTFgwWGhleVdUMVV6aDVRNXNyVTk0N0d5RjZwU2tFMjdzUDJKX1dLZmhiMjlWbG1ORF9FNDYtWlBRVEUwUHhlZ2tFeG12eEtXdnhreEVzY2JKTnAwSHJxQWRVRzZiMVJBM0FoVmlQN0dHelppNnRnWGRjQnN4SGQ4QlNJME1jU0hhN0hDenVHa0xSTVJMaFRTWmJtWE1MZmR3U1QtR1BWVmR3OWRSUEY3bllvb0diSnBsMkNSZw?oc=5>

### Prediction: This Will Be Taiwan Semiconductor's Stock Price by the End of 2027
- Summary: Speculative price prediction for TSMC by 2027, uncertain basis.
- Date: 2026-12-04 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9tOTFJUjh4VzlfUVF4R3NYUUNtUE9zWTlLcFlaMEZENlg5ZXFncV8wZ3ZGYmItT1B3Vm1DRE1QUkNjQ2k2b25OYVFxUVBieU5uVXhYbzZLdzk?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **21.89** | **65.58** | **3.13** | **50.90** | **1,770,817,454,080.00 USD** | **13.72** |
| UMC | 12.74 | 2.35 | -0.32 | 25.60 | 34,255,085,568.00 USD | 71.44 |
| GFS | 107.33 | 1.81 | 10.36 | 12.50 | 21,539,819,520.00 USD | -2.92 |
| INTC | N/A | 2.66 | 16.65 | 20.90 | 305,878,237,184.00 USD | 42.10 |

Peers fetched as_of: 2026-12-09; TSM reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxONHBQRmpfMXgtUy1KLXZVY0ZORE5zSFhZZEtFYU1US1hPUFphNEt5eWYxcnVkUzUxRWF5WjFteUE2YTZWUFduR2ZnMlhLZ2V0NVpNQWVzY1UzdGlaeVQ3c0JpMXhBQ1JLWUt4UFNTMTMwbmlMeU9WeTR2YjE4c3NzZkhCZF9wUXlpU0Zrc3hYUW45TXd4NWpyN2RuUkJjenM?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPYm5sNjFwY2VPUWRkSWZxTkM1eEFTUVVsdmNvSHd2eWlPUktQR1ZTWkQyZHdsVDYyUlVtVzk2T0M1eExlbFF4SER0UVY4VFRlNnNxQ3NRODVvdzJtWXhtUmQyOVVIMXc5OUp2YlU0S1hkaWFSTEdHVFhLZnlDMWxtVTR6VzFrTlpmak9HTFZyUXdMSXBZZVZRR3BMY0VIUDZxcHVZQ1RkQkNlcDdvUGtsMUNFckhwNGZ2TXVMLWFPT2hZMk5tQ01WMnhvU3NWd0tQV1V0UGZsUGdVWUpiWFJvX1JrSzRwRGVXaUZhcg?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxQb0c1cGltSlUySlVYQnE3cFFmdkFGRU9HcjFORFdsMlpSVGtxbFZOQU9mTkdoZWRCcUJrYkVqQzNfTkZqeW8xN1VPSGZ3cDk2UWxZcFZXOW81cWpRaE15QnBlQWlfVTlPd2xNZTRNeFU4emxhb0pfTzFOTTZTMUFrb0k4dTNXOHB0bHJRTmltYUJDSkY4T21nMm1tbXJEMFhJdG93cUh0Sm4wMnAyTkFiNzByV2tzZ0N4LU5iMDdLbVJ3emFjNHlOYV9qUXVUSlZuc2Y0LXRjUDAyaWk2aHJROTFOZ0FZVHo3enNEUzZxMGdWZ2M3bnB0Ng?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPLWlWNE5HOHBPeXR0eW40VVJRMFkySy04RW12dDZDcnI0c2VES2tNbDBxNC1VQkx1al9iYkg4T3dZa0hsQlFiWW1Uekw1bG01Z0tIUWF5YlZaRUVjR2Rsb3VXYnE2b3NublNtWjhMZ1Z1Sjl0QV9IMy1NNVhGWXBrMHZLVzdsUEJPWmQzYzE0dTItdHBDNng2YTVBU1B3ZGZvX0JoaEV1R2MxYnBxRm4xWi1Hb0Z6WDBuWEJhWW5jc2ZONy1tLXBkVWdINUg3WWM?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQWmdGbWYtTjRvd3ZDVFFmUVVTbHdRTF9yaWp0RjhITmRGWEwxWUdERHNuUkVVVUt4M0UtMm9adk9WOXAzSVJpQ25JTkdRUUdnNjNWMVl2Q3Ywd0JOaGdaRmpDV2p4cUNlcGtGQU5nSndZcUlHYThfN09Xb0w2ZnV0ZWNIeXduMGNNNGh1TFVqaFZXTDBtNGNMSl8ycnEzaVN3aDQ3VUtvcUhOb1FfR0IyTmxudWs4U0ha?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQcmVNZlNBLVRRb0RTOF8zMUc5WjVrUmU3WnJVZDFlaW5NeGJNYXZIalR0LVpVVXh1dnFyX3djc1A0WElIYjJIaW9qbi0xV3VSSTNUMmdYYVNiNk5rcjc1RWpxVmo5a3R1ZEFWaDdiYjdBVEZkb0VXR05VX0ZjUzhnY2NfSjdEZw?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPWm5MaWdBWDJudVl2RkJRUVY4Y04yQzBTaG9kQkpWMVBzTnlLVHBHZ3pHNmdwNlJzVm5OZ1owUFFxeTlQUTNWSWlkeEpFOXF0VVgwOEduc1hQUXFBNEI5TEVNMERSUDFnMWxlZTJSRkdwUUZNU3V5T1hHWTRPazhXUHRiU1A3dnJ6bGtxQzAtU3RPeVZzU1NJUEg4UUtUbkhVS29UVW1OWkRUbzliYVRHUmp3?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOdVNsRk5qV0Vzb1pMRF8tZXUydVJrckExYlhmOHNRSTF0U2U2SVI5ZGd2SmdIWTVZQzM5ZzRuNmxNaWo1NDNJYnpMZzhldG1iR2Uxd2JlUWM1VDVXeC1GbFBiTWJYQS11MFZwS0JjR2VtVl96clkzQkxyQTN2TFd5UVNBMDNiTjFTRF9JY2RIdGdwbURNZ2JOQ3NNVjlqVUNoS2lzdTRtbVVXOFdJbTdfQWpaY0gxMFBsNWtoUG55Qkc1dw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFNTYWtyXzBqdG11SHkyYnVCbWU1REQzZVJEcGlYNEJJVzZHZUwtR2lvV255cVZBR0lQdVVWUlh1a3lrRFZkVzVpdEpOSUFyUDVSMGlXRE01dUNFZUdDSVBVbHFyXzduZEV2RUhCRGYtbDZGVlI4VTVULUxPUVRaMi1YRzMxMmV4OHp4SHZmTUpEcnVGNGIyLUFGdjF1VnEwRngw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNSjdzUl81RkpEMkZxRHpqczd0cGpOcm0xeFl3ckllRVBOM2lIbjcwR0VQUmlPZU9vQjhzaE5BejJ3dnlFTjgxVGcwSGVSVXpDQVJaelp0V3EtZHltLWhnQlFUT3JBVU80aVhjbXdEd2ZxQ015M2M0emVSREtVQWh3QjM2UThqYl9KM09oQzFOZG9jY3JpSFFCMGVMRTJFTHlpM1RzVm9R?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNWGZueW9CMEpUbVB2U1BEenlzakpnNmNsZzZGaW9lZmFLdzRWVnlhNHBPUHdiVy1tSlBfNU5LNHJ4ekpxNENtdHZNQXZFR212bnZYZEZLeUV4MGZ1eU84WG9tRzBTWFhwUG4yWWZKMFd3UVk3OGtkektqVlVNbmR4amhUX0taLUt6cnNJWHZtVmp0bGRsTmg3VmR5aTg?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQTmtzVGRDYXVvelZpcmQtVHZXUTRGLW9qc2sxYnlkUkZJbVBtQWVaUGYtVTdNdjdBbGs1aGpSTHFPVUY0Y0s2WVU4Y2Z0UnlIUERoUEFUTy0yUVlfY3BrVlRFdzYtRExoNko5UjkxYUJ5UW9RbXJEdHNfQWxMS0JuRUdSdDFBVjdRc2ZjbkdCelc3YVJ5M21GekVVR3FnZ0U?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNLUxoTjlWTFgwWGhleVdUMVV6aDVRNXNyVTk0N0d5RjZwU2tFMjdzUDJKX1dLZmhiMjlWbG1ORF9FNDYtWlBRVEUwUHhlZ2tFeG12eEtXdnhreEVzY2JKTnAwSHJxQWRVRzZiMVJBM0FoVmlQN0dHelppNnRnWGRjQnN4SGQ4QlNJME1jU0hhN0hDenVHa0xSTVJMaFRTWmJtWE1MZmR3U1QtR1BWVmR3OWRSUEY3bllvb0diSnBsMkNSZw?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9tOTFJUjh4VzlfUVF4R3NYUUNtUE9zWTlLcFlaMEZENlg5ZXFncV8wZ3ZGYmItT1B3Vm1DRE1QUkNjQ2k2b25OYVFxUVBieU5uVXhYbzZLdzk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
