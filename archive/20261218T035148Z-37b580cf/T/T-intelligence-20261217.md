# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T03:54:37.481954+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 5, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 8 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 22.7600 |
| Return 1D (%) | 1.4712 |
| Return 1W (%) | 1.2906 |
| Return 1M (%) | 2.1086 |
| Return YTD (%) | -4.0018 |
| Return 1Y (%) | -2.1102 |
| Annualized volatility (%) | 28.8001 |
| Beta vs SPY | -0.2664 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.0710 |
| Downside deviation (rf=0, %) | 21.9600 |
| Sortino (rf=0) | 0.0931 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1461 |
| Tracking error vs SPY (%) | 34.8131 |
| P/E (trailing) | 11.98 |
| P/B | 1.44 |
| EV/EBITDA | 7.43 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.77 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.80 |
| MA50 | 22.3532 |
| Close vs MA50 (%) | 1.8197 |
| MA200 | 23.9047 |
| Close vs MA200 (%) | -4.7888 |
| RSI (14, Wilder) | 53.4500 |
| MACD (12,26) | 0.0248 |
| MACD signal (9) | 0.0516 |
| MACD histogram | -0.0268 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 22.7600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4712 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.2906 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.1086 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.0018 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.1102 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.8001 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9600 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0931 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1461 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.8131 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2664 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0710 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.7717 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.8017 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 11.9789 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.4500 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0268 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.8197 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.7888 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### AT&T (T) Stock Looks Reasonable After New Earnings And Return Plans
- Summary: AT&T (T) Stock Looks Reasonable After New Earnings And Return Plans
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPYm5hWlljaklRYkNldXdDU2ROaEQ2VlNJM1A5dmxyOHdobmdhVFN4RExodkdpM3ViTXh3ckNGTGVfXzlzYmZYc0JWd0lydlg3MWZhUVdCWkJsb2pyaktXckJfaGNFSFJ1bVhJTjd0N0pyLWR5V1piRTRKekRXMjVBX1FSaTJzdWFuZkIxTWRCZThTcXpQRHFTUXdzQnVKVG51dWxPTkdqMVFTeEFlZzJsMFc4ZHh4ZXfSAbwBQVVfeXFMTzBaNVZWRF9hc3BWTjR4WDNpV0JSYjluUFdsUjRGeFR5SkhUQmFfRmtUVW96TndfQi1nUjc0N0l4eUh1a3RUYWo5a3pPeEZzU2NyMjlmOUw1eHhMakFZREJmTkNEQ2pySXBGa2NmQTFIVmdQZ05uQzlMX1BVYUg0YmFRT3JpXzJrcW1EdHpZblREb0R2TVpzNHRmeGpBcHJzNHR0Yy1oUFRaQm9EQkJKSWl3WU9uX0N2XzFHRHE?oc=5>

### AT&T Declares Dividends on Common and Preferred Shares
- Summary: AT&T Declares Dividends on Common and Preferred Shares
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNRDdFZWdEMVZMVDFSeWRjUVlsZEJMSnNVOEhOaUROT1R0X1M1c05iMXFiZ0lpaEVfN1NtaXBKSjZqcVRSc0lNd19TcjN2WjA1YlFaTkQtc3VaN1BUekVwbUlaU3BrUFlYQndmMVhBUUE4Y21BMXI2R1BYQmdpWFF5UWFiTEhYbnNTY2pGeXU0Tzh6TlRpSDF2eElOQVA?oc=5>

### AT&T (T) Stock Moves -1.11%: What You Should Know
- Summary: Shares fell 1.11% amid market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE9kQ3Z4R1F3ZHJrWFp0VHoxM01mRkQ1RmE4czU0UmhvaDBMdkhMcVhzYnBWNVlzZjZUYTFCTDRmU1VTT2hGVDhDT2thak1GZ3JvZGxpSjZRVXNGVnZQZVlTQ1FiOFRvQjd3RUZUY2ZFbHFhcllZeTE3Yk5RcXpyUXc?oc=5>

### Friday’s Biggest Dividend Stock Calls From Wall Street: AT&T, Caterpillar, Costco and More
- Summary: Wall Street highlights AT&T as a top dividend stock, signaling investor confidence in its payout stability.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxPT0pVMkl2dUVsOUV3R1lvOXNhZktpWVd0RXVUcVF6a0xTRDZVTUtoQnFJdFlsNVpNOUh2MXZZVlNpRGRTeFNFWG5TQjd0X2tYQl9JcUdkMTFfaFNpWTFpS0NOMVpoY25ackRjWGU1aHFKOFJuTE1pN0xHOTRNNVR5bjBWM1JWUjRZeVZTZjJCOGJqZ21PSTRrT3o2d1ZzUXZ1VHRJVVUzZUZDUXM4YUtlS3pZd3RKUVBPcHBVcUc3VWNhRVBKLVMtcw?oc=5>

### AT&T, AST SpaceMobile test voice calls switching between satellite, ground networks (T:NYSE)
- Summary: AT&T and SpaceMobile pilot seamless voice switching between satellite and ground networks.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUVFTRW1CTC1OVjI5YUJfXzRhOFlOVGFwbXZfbS1GTU1tZk12T1RPdHZua1JfX0puZHlvUWNydm91Ti1KS0NhSG9Wa1dfNG04QW14NHdEZnZSYUNZR2o0NHYtSGY4aGdocDJZQWJpZWZWUnN3b3pnVGw2NGdlZW51eHRqVGdCUERkREM0SmNTZnVTclFnRjVSZEJUYzhfYmhYV1ZRdTRYRllGQS1kMS16anEwejlmM0N4NVNJeXU5bWE?oc=5>

### AT&T’s McAtee II Has 2,784 Shares Withheld for Taxes
- Summary: AT&T executive McAtee II has 2,784 shares withheld for taxes, indicating a personal tax event.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPNFJtcGg5b2lNQnR5UDNTTFE0dU1ac2R6MkMxUkkxdmFueTJrQ0UtNmViU2lnd2xRc3BZUTFpSUlQNk1mOXdnVWRiWkRtaGdsalZ3NFVmMWc0MW1sYVpfMGhYd3piVjU5dDBwc3hXUElZN2l2TFZKcWotdmVjdlE5QXJleHhWb0xObV9TaUc0VmUyMEZoN1Z4QWZtN2FJY2w1?oc=5>

## RISKS

### AT&T settles with state AGs over data breaches - updated (T)
- Summary: AT&T resolves multiple state attorney general lawsuits regarding data breaches, potentially mitigating legal exposure and costs.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNU21KVG03NE5pM1NLWkpSY2RpSm9lNmhMSEdOOFVhdlNXaV90bzVOT2xVQmZ1Ml96cjA2WU1tS29rc00zZ0dHdF9rOEJ3Y2FvanJzSHgwOFRnRXdPcC1jY1BscWcyU2NyVk0zczBENWEwSWhlbXNFTDlrSEc4M2tFWEdnclo3Yy1zZFVn?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **11.98** | **1.44** | **7.43** | **5.30** | **153,322,143,744.00 USD** | **-2.11** |
| VZ | 12.30 | 1.90 | 7.54 | 1.50 | 200,888,680,448.00 USD | 26.46 |
| TMUS | 15.42 | 2.95 | 7.89 | 7.40 | 165,754,961,920.00 USD | -19.69 |
| BCE | 11.24 | 1.29 | 7.27 | 2.20 | 19,182,055,424.00 USD | -6.30 |

Peers fetched as_of: 2026-12-17; T reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitwFBVV95cUxPYm5hWlljaklRYkNldXdDU2ROaEQ2VlNJM1A5dmxyOHdobmdhVFN4RExodkdpM3ViTXh3ckNGTGVfXzlzYmZYc0JWd0lydlg3MWZhUVdCWkJsb2pyaktXckJfaGNFSFJ1bVhJTjd0N0pyLWR5V1piRTRKekRXMjVBX1FSaTJzdWFuZkIxTWRCZThTcXpQRHFTUXdzQnVKVG51dWxPTkdqMVFTeEFlZzJsMFc4ZHh4ZXfSAbwBQVVfeXFMTzBaNVZWRF9hc3BWTjR4WDNpV0JSYjluUFdsUjRGeFR5SkhUQmFfRmtUVW96TndfQi1nUjc0N0l4eUh1a3RUYWo5a3pPeEZzU2NyMjlmOUw1eHhMakFZREJmTkNEQ2pySXBGa2NmQTFIVmdQZ05uQzlMX1BVYUg0YmFRT3JpXzJrcW1EdHpZblREb0R2TVpzNHRmeGpBcHJzNHR0Yy1oUFRaQm9EQkJKSWl3WU9uX0N2XzFHRHE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNRDdFZWdEMVZMVDFSeWRjUVlsZEJMSnNVOEhOaUROT1R0X1M1c05iMXFiZ0lpaEVfN1NtaXBKSjZqcVRSc0lNd19TcjN2WjA1YlFaTkQtc3VaN1BUekVwbUlaU3BrUFlYQndmMVhBUUE4Y21BMXI2R1BYQmdpWFF5UWFiTEhYbnNTY2pGeXU0Tzh6TlRpSDF2eElOQVA?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE9kQ3Z4R1F3ZHJrWFp0VHoxM01mRkQ1RmE4czU0UmhvaDBMdkhMcVhzYnBWNVlzZjZUYTFCTDRmU1VTT2hGVDhDT2thak1GZ3JvZGxpSjZRVXNGVnZQZVlTQ1FiOFRvQjd3RUZUY2ZFbHFhcllZeTE3Yk5RcXpyUXc?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxPT0pVMkl2dUVsOUV3R1lvOXNhZktpWVd0RXVUcVF6a0xTRDZVTUtoQnFJdFlsNVpNOUh2MXZZVlNpRGRTeFNFWG5TQjd0X2tYQl9JcUdkMTFfaFNpWTFpS0NOMVpoY25ackRjWGU1aHFKOFJuTE1pN0xHOTRNNVR5bjBWM1JWUjRZeVZTZjJCOGJqZ21PSTRrT3o2d1ZzUXZ1VHRJVVUzZUZDUXM4YUtlS3pZd3RKUVBPcHBVcUc3VWNhRVBKLVMtcw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUVFTRW1CTC1OVjI5YUJfXzRhOFlOVGFwbXZfbS1GTU1tZk12T1RPdHZua1JfX0puZHlvUWNydm91Ti1KS0NhSG9Wa1dfNG04QW14NHdEZnZSYUNZR2o0NHYtSGY4aGdocDJZQWJpZWZWUnN3b3pnVGw2NGdlZW51eHRqVGdCUERkREM0SmNTZnVTclFnRjVSZEJUYzhfYmhYV1ZRdTRYRllGQS1kMS16anEwejlmM0N4NVNJeXU5bWE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPNFJtcGg5b2lNQnR5UDNTTFE0dU1ac2R6MkMxUkkxdmFueTJrQ0UtNmViU2lnd2xRc3BZUTFpSUlQNk1mOXdnVWRiWkRtaGdsalZ3NFVmMWc0MW1sYVpfMGhYd3piVjU5dDBwc3hXUElZN2l2TFZKcWotdmVjdlE5QXJleHhWb0xObV9TaUc0VmUyMEZoN1Z4QWZtN2FJY2w1?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNU21KVG03NE5pM1NLWkpSY2RpSm9lNmhMSEdOOFVhdlNXaV90bzVOT2xVQmZ1Ml96cjA2WU1tS29rc00zZ0dHdF9rOEJ3Y2FvanJzSHgwOFRnRXdPcC1jY1BscWcyU2NyVk0zczBENWEwSWhlbXNFTDlrSEc4M2tFWEdnclo3Yy1zZFVn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
