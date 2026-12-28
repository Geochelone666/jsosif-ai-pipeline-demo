# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:49:05.828701+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 7 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 44.0%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.8300 |
| Return 1D (%) | 0.7244 |
| Return 1W (%) | 2.9469 |
| Return 1M (%) | -8.5747 |
| Return YTD (%) | -23.6520 |
| Return 1Y (%) | -24.5061 |
| Annualized volatility (%) | 55.0301 |
| Beta vs SPY | 2.4971 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.2521 |
| Downside deviation (rf=0, %) | 34.1829 |
| Sortino (rf=0) | -0.4059 |
| Historical VaR 95% (1D, %) | 4.4975 |
| Historical ES 95% (1D, %) | 6.4650 |
| Correlation vs SPY | 0.7194 |
| Tracking error vs SPY (%) | 44.9940 |
| P/E (trailing) | 15.23 |
| P/B | 12.80 |
| EV/EBITDA | 13.84 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.52 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.27 |
| MA50 | 167.0165 |
| Close vs MA50 (%) | -15.0803 |
| MA200 | 197.5609 |
| Close vs MA200 (%) | -28.2095 |
| RSI (14, Wilder) | 47.4419 |
| MACD (12,26) | -7.5922 |
| MACD signal (9) | -11.0674 |
| MACD histogram | 3.4752 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7244 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.9469 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.5747 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -23.6520 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.5061 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 55.0301 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.1829 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4059 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4975 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4650 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7194 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.9940 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4971 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2521 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.5231 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2720 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.2342 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.4419 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.4752 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.0803 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.2095 -> Clearly below the moving-average trend level.

## TAILWINDS

### Prediction: Nvidia Stock Will Make This Move After Its Next Earnings Report, According to History
- Summary: Analysts predict a significant price move post-earnings based on historical patterns.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQeC1kT0xUeUl4UVlVZEhXOHY2SE5ya0hXMWYxWmJ6VjQ0RlZmWjJLQ2JNUkMtVFZ4elBtM2kwUy1welFzb19LN01Gd2VrbnJ2WTlaN3laRzhFdkM5dlJBa2R6MHdraHJmVTd1N1FBOE1wdjVHS0hZWEVqb0J3TmtZeFBHM3F3anBhSzJ4REF5R0tVVWRyMU5HRTMtUjBoRHdZM0JEOTRiQWtVRGN6RDR4MjJEaXBEUWpaZXFoS055STBhSmI5eUxuN204ZGNsR3BwaFc0OQ?oc=5>

### Prediction: A $3,000 Investment in Nvidia Made Today Will Be Worth This Much 12 Months From Now
- Summary: Projected 12‑month return for a $3,000 Nvidia investment.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOdmNWcjBtNEJudHNRX01BSldHTW92a0JKSXFTV1NjMnJJd3FPclJFZEI4akFmRFc4NXBEb3JKM0hkaDNYX2V5a3ZHZzNucl9QXzJpeUZxWHNYYXlYMDM4SVVmRGQ0NzRvVFl4Wk1lQjFVdkxkMVZ0eTVLN04zb29vTW9YOERHUGtQaFJTU1BKRXZrWmhuVW9jV0Flb1JscVpaZXNUNDNLOVpWeUwtZW95RU9QNC1yRFBhSzNRbWt6cGVfZTlOWjFrSVdOeG5BN05IVkFfTWZ3?oc=5>

## HEADWINDS

### Underweight Position in Nvidia Corp. (NVDA) Detracted as Shares Surged on AI Chip Demand
- Summary: Underweight stance dampens sentiment despite share gains, signaling mixed investor outlook.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOa3lsMEh0cVhCNnp3bnVhNi1ydTNDSjZZQUo0R2VNNzI2My1Za1VDMktwWVhpYlo2Ti1RVXY0dGItZzZROU5FNnByVnpnWlR5RXVSWW5Wamw5OF9ZU2dYRk9RUVB5VmdjRlF1LTdBNExDblJRdDNyMGpCeUlLOVJ0WHVEdXg3WUo1OVo3SlhTRS1VaG9Rcm1BeENSaWQ3dW5yby1oXw?oc=5>

### Nvidia CEO Jensen Huang Delivers Stunning ‘I Let You Down’ Apology to Employees. How to Play NVDA Stock Here.
- Summary: CEO apology signals internal dissatisfaction, potentially harming investor confidence.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNb3phMlRpSkxVblNqLVA1NUN5U2t5YzFpOGtoOUM1STlhaG8wRUJBOTBlUnpwS1ZNX2YzQVVJSVlTV0ZhZDVqZWhzaWxYQllwLVJDTkpVWW9HcjhCUWJ3S1F2S0hwT2FhLUJudWZJM003cHBxOGhhTHlNNFdYemVkRENiTmxBd0d1cnp2U2tjT0RLV3QwVkR6QjAta25MQQ?oc=5>

### Nvidia Lost a Notch on Its Credit Rating and Faces New China Limits. Why NVDA Stock Investors Shouldn’t Ignore Either
- Summary: Credit rating downgrade and new China restrictions could limit growth and increase borrowing costs.
- Date: 2026-12-26 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxOSktla0F3SEp1bU95ZEdPdGNpOENsVUFOQkhwYzVBcG9LbVJkU2wtRGg2a0lhOEJwV05qU2txUDExZkJnN0JvbDg2NndWbWd6c09RUXFCaGxpRGRjZ2tmVU1Zc1VwRV9mSG1oU1p2dXFSOG12SWFvR0pxOU16dzZXaEd3VjJkV2hHZlRiUTRBcWZfRnVLdmdHUkxJckRBLURjQ3N3anVobl9RemNuYlZsVnhkcExEREJyX1BEOGxzNGV0czFIaEtTbGxvT0V0SlByX2dzb1NoQ1VzbEJHekVKXzR3UXRQU1k3bzQ1RUVEM0o?oc=5>

## CATALYSTS

### Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Summary: Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5>

### Nvidia’s biggest bull resets his stock price target for 2027
- Summary: Nvidia’s biggest bull resets his stock price target for 2027
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQX1M0NHk3Qk0tbEFFVDRyU0RlTW14NWdfbjR4dUZ2b2dQdWV4ZkNvVGt1dlp0eGVwaUY2UV91ZFdfcmF0ai1iWDBLOEZ4UGFNM1BmTjRmT2JsZDNIaUwtWldMSkZlV1FIcHgwaGpvSW9Ec2ttYk5qWW1kVmFWMlY0WUNHWnFQUXJrdVpkaGZLVUdTazV0cUhXUVNLMW5QUQ?oc=5>

### If Wall Street’s Most Bullish Analyst Is Right, Nvidia Will Be an $8.4 Trillion Company by the End of 2027
- Summary: Analyst forecast suggests significant future valuation growth.
- Date: 2026-12-26 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxPNDJaXzBxT0hndmJWdWVIWU1FUmZxRUZyNW1mcVRrZVhaNHZwLXVqenZIQWR3NFJ6cVUzUmZqZVNhYlB1bm9LTnBvaUpPVzBETXViRXhIT1JldHdidGwwRy1fUUU2aEZUZnR6b3NZSjJvekI3eWREaXVTTnhiZlhmZlFtQ0xCUUg4cEp2Zk5qQzBPb1drS3p6N3JqbzlzZ09reGxNY2R3dXQzTDByc1NNTW1LeTNLNDVselZ6LXNXbFdsNGo3U3hwRlNrTlF1WkhCNF9yb09YVTBzbzlDdW1V?oc=5>

### One Nvidia Supplier Just Made a Move That Could Boost NVDA Stock in 2027
- Summary: Supplier action may lift NVDA shares in 2027.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiaEFVX3lxTE53WmltUk82d2o0ZTRWbFB5RnlsUktUVG5WTUhfQXF4aDNvYll2Vmd1bzhWX3BmMkM5ZWxKMk9kX1AxUGNHYTVlSlc1NVJINTZDM3pEU2FJbzhJMlRiRkhCOGhheVlhbUVt?oc=5>

## RISKS

### NVIDIA (NVDA) Faces Governance Pressure, Is The 39% Undervaluation Case Still Intact?
- Summary: Governance pressure raises concerns about undervaluation case.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPRmlyTEFTaVZhTDZVcU1VU1VvcllWMy0xUWtsWHQ0VFR2U3JBelFFdmNibXJrODVROU1KUVQ3Q1dYV0QzMklTXzVnamR0bTQ2MFNDMENQdVMxcUZsM2hTSm5wU0E1ZlNySDEwSFE4bmxIOVQtZVFyb1ZtbjN0dlNVWll6V1cwRDVXVlNOZmhkTzRWTFM3bjlQZ3VhWXhHdHo2RHQ3WQ?oc=5>

### S&P Global Just Lowered Nvidia’s Credit Rating. What That Actually Means for NVDA Stock
- Summary: S&P Global downgraded Nvidia’s credit rating, potentially increasing borrowing costs and affecting investor sentiment.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPVkNNdFlMc0hnZTlEdFN3WWV4X1dCdWFmRjVJaWZhbFUxU3VRYlI4eS1ROTAzZkVCUFVPdlhqRDhaYzZxOHRCRFZjSzJIUHpXam1sOEhiT2xhZVRDYUV3Q24xYWpaUTlsaXRzMVp3RVJXNVVGLVItQnNpeUc5Nk5MU0xiOGZWMmthekl5cXp3NHV1bk13WU9FbTIwQjBCS3d5aG90NVR1U0VpYUtqYllNOFJaMzc4em9SZTJsUFNweWxxdjU5V000?oc=5>

### ‘Obsolete in 15 Minutes,’ Says Donald Trump of NVIDIA’s Blackwell Chips. The Stock Has Surged 15% in a Week as He Pushes Back on a Chip Export Bill
- Summary: Trump’s criticism of Nvidia’s Blackwell chips sparked a 15% stock surge amid export bill debate.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQQks3bXJHeVNsdkkyS3ZzaXpVaThDejd2V0lTT2tTY3lCeVhMM3p1MjRsSXI2WGFNTXBRTEgtSm8xTTBrSkU4aHR6WmdaQ0RWd2tBSWFCdWZMSWNXSGc2XzdYVkU1ZldramtuMi1zM3ZKSkNCRzJSQkNlWFZyYzNxaTRhMXI4Tm1pX1Y0YTl5b2dITjFFdlJhMVZHU3Y?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **15.23** | **12.80** | **13.84** | **103.20** | **3,403,919,917,056.00 USD** | **-24.51** |
| AMD | 102.80 | 11.54 | 70.22 | 44.70 | 796,252,045,312.00 USD | 123.73 |
| AVGO | 42.79 | 16.94 | 30.28 | 96.70 | 1,905,840,619,520.00 USD | 14.59 |
| INTC | N/A | 2.64 | 16.52 | 20.90 | 303,327,051,776.00 USD | 57.83 |

Peers fetched as_of: 2026-12-27; NVDA reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQeC1kT0xUeUl4UVlVZEhXOHY2SE5ya0hXMWYxWmJ6VjQ0RlZmWjJLQ2JNUkMtVFZ4elBtM2kwUy1welFzb19LN01Gd2VrbnJ2WTlaN3laRzhFdkM5dlJBa2R6MHdraHJmVTd1N1FBOE1wdjVHS0hZWEVqb0J3TmtZeFBHM3F3anBhSzJ4REF5R0tVVWRyMU5HRTMtUjBoRHdZM0JEOTRiQWtVRGN6RDR4MjJEaXBEUWpaZXFoS055STBhSmI5eUxuN204ZGNsR3BwaFc0OQ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOdmNWcjBtNEJudHNRX01BSldHTW92a0JKSXFTV1NjMnJJd3FPclJFZEI4akFmRFc4NXBEb3JKM0hkaDNYX2V5a3ZHZzNucl9QXzJpeUZxWHNYYXlYMDM4SVVmRGQ0NzRvVFl4Wk1lQjFVdkxkMVZ0eTVLN04zb29vTW9YOERHUGtQaFJTU1BKRXZrWmhuVW9jV0Flb1JscVpaZXNUNDNLOVpWeUwtZW95RU9QNC1yRFBhSzNRbWt6cGVfZTlOWjFrSVdOeG5BN05IVkFfTWZ3?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOa3lsMEh0cVhCNnp3bnVhNi1ydTNDSjZZQUo0R2VNNzI2My1Za1VDMktwWVhpYlo2Ti1RVXY0dGItZzZROU5FNnByVnpnWlR5RXVSWW5Wamw5OF9ZU2dYRk9RUVB5VmdjRlF1LTdBNExDblJRdDNyMGpCeUlLOVJ0WHVEdXg3WUo1OVo3SlhTRS1VaG9Rcm1BeENSaWQ3dW5yby1oXw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNb3phMlRpSkxVblNqLVA1NUN5U2t5YzFpOGtoOUM1STlhaG8wRUJBOTBlUnpwS1ZNX2YzQVVJSVlTV0ZhZDVqZWhzaWxYQllwLVJDTkpVWW9HcjhCUWJ3S1F2S0hwT2FhLUJudWZJM003cHBxOGhhTHlNNFdYemVkRENiTmxBd0d1cnp2U2tjT0RLV3QwVkR6QjAta25MQQ?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxOSktla0F3SEp1bU95ZEdPdGNpOENsVUFOQkhwYzVBcG9LbVJkU2wtRGg2a0lhOEJwV05qU2txUDExZkJnN0JvbDg2NndWbWd6c09RUXFCaGxpRGRjZ2tmVU1Zc1VwRV9mSG1oU1p2dXFSOG12SWFvR0pxOU16dzZXaEd3VjJkV2hHZlRiUTRBcWZfRnVLdmdHUkxJckRBLURjQ3N3anVobl9RemNuYlZsVnhkcExEREJyX1BEOGxzNGV0czFIaEtTbGxvT0V0SlByX2dzb1NoQ1VzbEJHekVKXzR3UXRQU1k3bzQ1RUVEM0o?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQX1M0NHk3Qk0tbEFFVDRyU0RlTW14NWdfbjR4dUZ2b2dQdWV4ZkNvVGt1dlp0eGVwaUY2UV91ZFdfcmF0ai1iWDBLOEZ4UGFNM1BmTjRmT2JsZDNIaUwtWldMSkZlV1FIcHgwaGpvSW9Ec2ttYk5qWW1kVmFWMlY0WUNHWnFQUXJrdVpkaGZLVUdTazV0cUhXUVNLMW5QUQ?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxPNDJaXzBxT0hndmJWdWVIWU1FUmZxRUZyNW1mcVRrZVhaNHZwLXVqenZIQWR3NFJ6cVUzUmZqZVNhYlB1bm9LTnBvaUpPVzBETXViRXhIT1JldHdidGwwRy1fUUU2aEZUZnR6b3NZSjJvekI3eWREaXVTTnhiZlhmZlFtQ0xCUUg4cEp2Zk5qQzBPb1drS3p6N3JqbzlzZ09reGxNY2R3dXQzTDByc1NNTW1LeTNLNDVselZ6LXNXbFdsNGo3U3hwRlNrTlF1WkhCNF9yb09YVTBzbzlDdW1V?oc=5
- https://news.google.com/rss/articles/CBMiaEFVX3lxTE53WmltUk82d2o0ZTRWbFB5RnlsUktUVG5WTUhfQXF4aDNvYll2Vmd1bzhWX3BmMkM5ZWxKMk9kX1AxUGNHYTVlSlc1NVJINTZDM3pEU2FJbzhJMlRiRkhCOGhheVlhbUVt?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPRmlyTEFTaVZhTDZVcU1VU1VvcllWMy0xUWtsWHQ0VFR2U3JBelFFdmNibXJrODVROU1KUVQ3Q1dYV0QzMklTXzVnamR0bTQ2MFNDMENQdVMxcUZsM2hTSm5wU0E1ZlNySDEwSFE4bmxIOVQtZVFyb1ZtbjN0dlNVWll6V1cwRDVXVlNOZmhkTzRWTFM3bjlQZ3VhWXhHdHo2RHQ3WQ?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPVkNNdFlMc0hnZTlEdFN3WWV4X1dCdWFmRjVJaWZhbFUxU3VRYlI4eS1ROTAzZkVCUFVPdlhqRDhaYzZxOHRCRFZjSzJIUHpXam1sOEhiT2xhZVRDYUV3Q24xYWpaUTlsaXRzMVp3RVJXNVVGLVItQnNpeUc5Nk5MU0xiOGZWMmthekl5cXp3NHV1bk13WU9FbTIwQjBCS3d5aG90NVR1U0VpYUtqYllNOFJaMzc4em9SZTJsUFNweWxxdjU5V000?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQQks3bXJHeVNsdkkyS3ZzaXpVaThDejd2V0lTT2tTY3lCeVhMM3p1MjRsSXI2WGFNTXBRTEgtSm8xTTBrSkU4aHR6WmdaQ0RWd2tBSWFCdWZMSWNXSGc2XzdYVkU1ZldramtuMi1zM3ZKSkNCRzJSQkNlWFZyYzNxaTRhMXI4Tm1pX1Y0YTl5b2dITjFFdlJhMVZHU3Y?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
