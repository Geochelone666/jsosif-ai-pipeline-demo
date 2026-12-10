# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T12:56:42.943874+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 4, 'ai': 12, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 15 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 257.5500 |
| Return 1D (%) | -0.7247 |
| Return 1W (%) | -1.8745 |
| Return 1M (%) | -3.5140 |
| Return YTD (%) | 11.5804 |
| Return 1Y (%) | 13.0002 |
| Annualized volatility (%) | 34.8080 |
| Beta vs SPY | 1.2572 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.5228 |
| Downside deviation (rf=0, %) | 21.4795 |
| Sortino (rf=0) | 0.8472 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5463 |
| Tracking error vs SPY (%) | 29.4132 |
| P/E (trailing) | 20.49 |
| P/B | 4.54 |
| EV/EBITDA | 16.20 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.56 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.25 |
| MA50 | 256.3934 |
| Close vs MA50 (%) | 0.4511 |
| MA200 | 248.2118 |
| Close vs MA200 (%) | 3.7622 |
| RSI (14, Wilder) | 50.2719 |
| MACD (12,26) | 0.1638 |
| MACD signal (9) | 0.1870 |
| MACD histogram | -0.0231 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 257.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7247 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.8745 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.5140 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 11.5804 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.0002 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.8080 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.4795 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8472 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5463 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4132 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2572 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5228 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.5607 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2471 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.4893 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.2719 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0231 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.4511 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.7622 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Pops: What's Going On?
- Summary: Amazon Stock Pops: What's Going On?
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNamtKT1N4Yk8wMkJXVGw2M29hQ1FjTmNxMDNkSExhay1IaFZfMkFCaVV5UE5RSzJ2NFhUcVdLZzRsUDEwVUE0b2x5T2NiMEtRNHYteHBITWJRa3NPQ1AxblRoaWRnS0w4Zm9JTlNXcXNobF81em1LemNUYTM2TFhpTWdhVzdGSlBYNEo4M1gxREVJRjAyWWlBMm9zdw?oc=5>

### Amazon Stock (AMZN) Rises 1.6% After Stifel Starts Coverage (Dec 8)
- Summary: Amazon Stock (AMZN) Rises 1.6% After Stifel Starts Coverage (Dec 8)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTFBaSVVPVm5VcXRrd1YyU2U3RXJ3eUZ1eEFrYnVETHU0ejY0T0dIa3V5VjluTHRXbG14eVZKc3g1NVJEclRxYmZxTVpiaDg1LVkwNVJVZG5nUTZselAyMGRWLWo5bk1XbldMUkpyUEJYZGl4UE9rZFMwYmVjdFpOMW8?oc=5>

### TD Cowen Names AMZN Stock Its Top 2027 Mega-Cap Internet Pick — Here’s What The Analyst Expects
- Summary: TD Cowen ranks Amazon as its top 2027 mega-cap internet pick, highlighting strong growth prospects and robust earnings outlook.
- Date: 2026-12-07 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5>

### Bezos’ Amazon Leo vs. Musk’s Starlink: Amazon Just Booked 120 Rocket Launches to Catch Up. Why Investors Are Still Underrating AMZN Stock’s Space Business.
- Summary: Amazon plans 120 rocket launches, expanding its space services, potentially boosting revenue.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAJBVV95cUxPRHNfSUdITklZMGpGbEpIc3ZBYmVtQU44aFlwTFdNUm1fdFB5MDlaOHNROUF5ckNvd1dsWDF2WnhIaVFMNmQ2Nm5uRjNDUUFQRmlWOW41X2I2Q0tXZEMyc1dNaW5Mb0hyejlwVXF3T1ltVjRmeWRNVGNtSi1iUEM5alN6anFuTVlhWlJsd3JLZjNGWjdjeUpIaXE5Zk84WFFOSjEwcUtKYjJ1ZEEySjltbG4tZDBNdTVCLTNtUG5vd1VxR21ERTIzYWNmSGpnUElyUUpqX3o4TjYzUFEwR1oxWDlNMGF0R1k5OGlWQV9RbmN0ZVhvalRhajRtYWRvcUFCQWpRVkRSd0RHckdxc3ZpcmdPY2NDR3hiSTZONQ?oc=5>

### Amazon: Trainium Now Has Two Marquee Customers (NASDAQ:AMZN)
- Summary: Amazon announces two major customers for its Trainium AI chip, boosting its AI infrastructure portfolio.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOYXd4MDByRWlZNUdtSTNSdTAtZ29vSFJUbVpUUFUyR0hydWpMRGZZbTNwdEhTRmRqN2k5VHg2dW9nbElZbFNrLVladUpDVmF6UkdjUEpoWlBPX3A2X2NSX0N1dVRJbUJrTXBIRjI1akx1dzU3MndRR1dBZk9NRTJ2ZkZkOWxxRW1hbXFsaUN0WQ?oc=5>

## HEADWINDS

### Amazon Stock Is Down 9% From Its High. Here's the Price at Which I'd Buy.
- Summary: Amazon Stock Is Down 9% From Its High. Here's the Price at Which I'd Buy.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOWDBxQmg4ckMtTXBPbnhQQlVIWXlOaHZGQzdUYTIweU1oOEZhek5GSGZ0M3FNejNqMENMc2RwYTA0dHU0LWdjRGZWdWFleUd5b01JV1Y5d0YzN3NNZzdVZjhLa3ZZWlBrQ0wwV2RBQ2k4eGVHU3Q1dS1PNy1COGhucjduUnZVT2FQMi1QbndlRFJ3VTA?oc=5>

### Amazon Stock (AMZN) Falls 1.6% as Tech Stocks Slide (Dec 4)
- Summary: Amazon Stock (AMZN) Falls 1.6% as Tech Stocks Slide (Dec 4)
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE1kS3pNQmZkaXY1b0tCOHZBN0xoSTEtTS1oRWt5TktoQ3EtLXNjbE43X2p2bVplcEFqYWpNNXR6T0t5eVM1LTZjN0M3Nk1PeTdTX3k4N3lDQTlneTVrVUZPVHhjdEZDTGY5ZzV5dFkyaEUtV0NEWG9FaVpUYkZCRjQ?oc=5>

### AMZN Stock Alert: What to Know as Amazon Lays Off Hundreds More Workers
- Summary: Amazon announces additional layoffs, indicating cost-cutting and potential operational slowdown.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNQVpfd3ZqSkR6NTdFYlZaT3U0dnRIOWhuT0lMRnUwZVhqR3FXNHBCQ2YyZ0JmWWxwSGlzdTYxV1drVEEyb2ZpUFZyS3Q3VmtYNGl6eFowX1ZkSEJrQWI4THUxLVYxcFFibHhUbkNUMS1TZktYeUMtMWc1eVBmRVZQYmh0amUyTVRTTHZxaHFCYlU5VENkRkhsRQ?oc=5>

## CATALYSTS

### Amazon.com, Inc. $AMZN Stock Holdings Trimmed by Impax Asset Management Group plc
- Summary: Impax Asset Management reduced its Amazon holdings, indicating a potential shift in investor confidence.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNQ3k4bXdvVkxvcUU0UG5RX3lyb29TemtNOXQzbUFVLVB2YVl5UFBHM2pZX095aUdJb0JENVVnRUhMdGxXb0Z0bEttOTRhSWVRenA5eGNISm9ubE16cVZxN09GM1pjOU5WUGhSUXlzbG9DWWR1dEtvTC1rejlUX19aWmRsNnEtS0pjaFpMUUN5WDJkU29DalB2YnhDU3NXWTljSG9XbUVlS3AtZUdLZ0hPVXhzRnMwVXc?oc=5>

### Why Amazon Was Named Top Pick For 2027 Amid AI Debate
- Summary: Analyst ranks Amazon as 2027 top pick, citing AI strategy and market position.
- Date: 2026-12-08 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5>

### Amazon.com (AMZN), What Is Behind The Fresh Attention?
- Summary: Analysis explores recent market focus on Amazon, highlighting potential growth drivers.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5>

### Amazon Rises 10.6% Year to Date: Should You Hold the Stock Now?
- Summary: Stock performance review questions current holding strategy amid recent gains.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNQnBab3NvQUpia0tQTW1ZZklvSm81X3k1U0QxY3NDencySmFhTzVJdEI1MUFKMlFBLUpsYXZXM3ZuVnRZOUJjaUdyWURKRHpZdHVVNDFPMzRPR2hPUm5CRzBIOVZPbnpEdHh0dThXczE4NHVseEdRRVU1dVcyWGRMV2xNb1M3by1VM0dEcXI2a3NFR3RXRUxILVkyNWV5emZkTjV6MVc0aTRNZDB2Z0ZlVEhha3lLV1FEQ0RPa2VZQVZEOEFxS2JQOTVNaFRhMzhDNXpydkdwWVl4aldhZmZTRA?oc=5>

### How to Play AMZN Stock as Amazon Rolls Out Project C2
- Summary: Amazon launches Project C2, a new AI initiative, potentially boosting future revenue streams.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNd1NldHF1UmhkdVlDSUNYaEdvbEwydnBHWEdjRjJaekxIVWxzZndwMHFOQy0tcW1GOFJCMGw4cE5SQzVWLUVneEI1SzVlaWJuUGhTMmVHbDlrbWxOWHlIaW00d3ZDdFNVR1BucUJKVXFnekZJMEx3UEtsRkdQNE8yWDRmR2g4eDc1cDFiTE1VUlRadms3MnZzRw?oc=5>

### Amazon Keeps Making Progress With Trainium (NASDAQ:AMZN)
- Summary: Amazon continues development of Trainium, its custom AI chip, enhancing machine learning capabilities.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNaU1aODlVcWRodzdBSmp0ZlNiMEFfQUlLZ0JXSGdwZFVESVczbXBHV0ZVaXBNWXAxOHhIMXRFOXJNX2xSYXFFSHdqYkJOM0VUbjlqRmlVc0dRWUVGakN3MG5vZDFESEVRWHFvN2RNR04wR0tmRVJPUE9id2JKbFpzN1NQZmtiNFI4eW4w?oc=5>

### This Stock Could Be a Much Bigger Business by 2030
- Summary: Analyst predicts Amazon's business could grow significantly by 2030, citing AI and cloud expansion.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNM2UzT2R2QW8zMVExREJ2ZEFhMnhWcDllTDRrNnFBNG5YWTNiWTdtT3ZIUGxtZGZha3dudkl6WUNxb1dEUFN3aU1nYVFwT2FVV3JzejJlTWhZbEQwa0dkTWdCMUVlNFBXYS1RZ2NXZ2JhUzlBNWppWHVmZ1k5Vm9UVDdlSE5PN1FVTDF4N3piT2ZRaFRLenRTcTRB?oc=5>

### Here is Why TD Cowen Raised Amazon Stock Price Target for 12 Months
- Summary: TD Cowen increases Amazon's 12‑month price target based on strong earnings outlook and growth prospects.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNa1JNOEgyX3VpLWx6UzdJQjBZS1RNcFJhbEN2RVdiemp3Q1FUZGdLdFdGTkRTSTBQMk1WdHZPeU5BQkFTLWk0MHYzaC1ieDlpUm5tblk3UjFSWXJXazlwTlZ5b19nbkRPS2hlWEdad0Z4U1JxR2NicENVQXRKVFJsZDRGMnJvQTZQZXcwQUdkb3FTbWVNY2NrVC1IWXlYenhKMWNHUnZYeHFrZWhz0gGyAUFVX3lxTE1ZM2ZJcmpiOW5ueDBUS0lrRlpXUVR4X1haVXdxaE84eGFQajlrY1lzdjBsaENWdUQxZWFISTlsVmFaTmVEVUlIZ3BNU21LVHh2cUpHdkZYX0d2Q1RiaFdfVG92Vy11ZmhXMlY2OXk4bVdwZGdpdE1HN0pRbkVLLW5PSFlPeXJXcldReHd6NFNkcE5MWmJSR3I4MHRxQm03Zkg2bnBKd3ZaMTFwMVpxRWxHc3c?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **20.49** | **4.54** | **16.20** | **12.10** | **2,784,923,484,160.00 USD** | **13.00** |
| WMT | 47.99 | 9.98 | 23.44 | 5.20 | 999,469,285,376.00 USD | 10.62 |
| MSFT | 23.90 | 7.23 | 16.87 | 18.80 | 3,400,380,186,624.00 USD | -6.17 |
| GOOGL | 14.92 | 5.27 | 18.20 | 24.70 | 3,473,546,674,176.00 USD | -10.65 |

Peers fetched as_of: 2026-12-09; AMZN reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxNamtKT1N4Yk8wMkJXVGw2M29hQ1FjTmNxMDNkSExhay1IaFZfMkFCaVV5UE5RSzJ2NFhUcVdLZzRsUDEwVUE0b2x5T2NiMEtRNHYteHBITWJRa3NPQ1AxblRoaWRnS0w4Zm9JTlNXcXNobF81em1LemNUYTM2TFhpTWdhVzdGSlBYNEo4M1gxREVJRjAyWWlBMm9zdw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQWG4xZkk2eG9EbGlTNGNZc3hsOXNSMTg3MnRWMlVNeHBDMGRTWW9hMWdER2lhQVZCU2NsRHdmZ0lMdkNJV3VwQktFaGFQMFQyUEZaR0ZBbGhyNFd1LTc1ZkNqeFlUWmo0SzZmT3RrdnNzak4xajVFR0RtaVE4dnFNZlM2M0swMmtZb1BOVExka0hrV21YbVVn?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTFBaSVVPVm5VcXRrd1YyU2U3RXJ3eUZ1eEFrYnVETHU0ejY0T0dIa3V5VjluTHRXbG14eVZKc3g1NVJEclRxYmZxTVpiaDg1LVkwNVJVZG5nUTZselAyMGRWLWo5bk1XbldMUkpyUEJYZGl4UE9rZFMwYmVjdFpOMW8?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5
- https://news.google.com/rss/articles/CBMinAJBVV95cUxPRHNfSUdITklZMGpGbEpIc3ZBYmVtQU44aFlwTFdNUm1fdFB5MDlaOHNROUF5ckNvd1dsWDF2WnhIaVFMNmQ2Nm5uRjNDUUFQRmlWOW41X2I2Q0tXZEMyc1dNaW5Mb0hyejlwVXF3T1ltVjRmeWRNVGNtSi1iUEM5alN6anFuTVlhWlJsd3JLZjNGWjdjeUpIaXE5Zk84WFFOSjEwcUtKYjJ1ZEEySjltbG4tZDBNdTVCLTNtUG5vd1VxR21ERTIzYWNmSGpnUElyUUpqX3o4TjYzUFEwR1oxWDlNMGF0R1k5OGlWQV9RbmN0ZVhvalRhajRtYWRvcUFCQWpRVkRSd0RHckdxc3ZpcmdPY2NDR3hiSTZONQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOYXd4MDByRWlZNUdtSTNSdTAtZ29vSFJUbVpUUFUyR0hydWpMRGZZbTNwdEhTRmRqN2k5VHg2dW9nbElZbFNrLVladUpDVmF6UkdjUEpoWlBPX3A2X2NSX0N1dVRJbUJrTXBIRjI1akx1dzU3MndRR1dBZk9NRTJ2ZkZkOWxxRW1hbXFsaUN0WQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOWDBxQmg4ckMtTXBPbnhQQlVIWXlOaHZGQzdUYTIweU1oOEZhek5GSGZ0M3FNejNqMENMc2RwYTA0dHU0LWdjRGZWdWFleUd5b01JV1Y5d0YzN3NNZzdVZjhLa3ZZWlBrQ0wwV2RBQ2k4eGVHU3Q1dS1PNy1COGhucjduUnZVT2FQMi1QbndlRFJ3VTA?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1kS3pNQmZkaXY1b0tCOHZBN0xoSTEtTS1oRWt5TktoQ3EtLXNjbE43X2p2bVplcEFqYWpNNXR6T0t5eVM1LTZjN0M3Nk1PeTdTX3k4N3lDQTlneTVrVUZPVHhjdEZDTGY5ZzV5dFkyaEUtV0NEWG9FaVpUYkZCRjQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQVpfd3ZqSkR6NTdFYlZaT3U0dnRIOWhuT0lMRnUwZVhqR3FXNHBCQ2YyZ0JmWWxwSGlzdTYxV1drVEEyb2ZpUFZyS3Q3VmtYNGl6eFowX1ZkSEJrQWI4THUxLVYxcFFibHhUbkNUMS1TZktYeUMtMWc1eVBmRVZQYmh0amUyTVRTTHZxaHFCYlU5VENkRkhsRQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNQ3k4bXdvVkxvcUU0UG5RX3lyb29TemtNOXQzbUFVLVB2YVl5UFBHM2pZX095aUdJb0JENVVnRUhMdGxXb0Z0bEttOTRhSWVRenA5eGNISm9ubE16cVZxN09GM1pjOU5WUGhSUXlzbG9DWWR1dEtvTC1rejlUX19aWmRsNnEtS0pjaFpMUUN5WDJkU29DalB2YnhDU3NXWTljSG9XbUVlS3AtZUdLZ0hPVXhzRnMwVXc?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNQnBab3NvQUpia0tQTW1ZZklvSm81X3k1U0QxY3NDencySmFhTzVJdEI1MUFKMlFBLUpsYXZXM3ZuVnRZOUJjaUdyWURKRHpZdHVVNDFPMzRPR2hPUm5CRzBIOVZPbnpEdHh0dThXczE4NHVseEdRRVU1dVcyWGRMV2xNb1M3by1VM0dEcXI2a3NFR3RXRUxILVkyNWV5emZkTjV6MVc0aTRNZDB2Z0ZlVEhha3lLV1FEQ0RPa2VZQVZEOEFxS2JQOTVNaFRhMzhDNXpydkdwWVl4aldhZmZTRA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNd1NldHF1UmhkdVlDSUNYaEdvbEwydnBHWEdjRjJaekxIVWxzZndwMHFOQy0tcW1GOFJCMGw4cE5SQzVWLUVneEI1SzVlaWJuUGhTMmVHbDlrbWxOWHlIaW00d3ZDdFNVR1BucUJKVXFnekZJMEx3UEtsRkdQNE8yWDRmR2g4eDc1cDFiTE1VUlRadms3MnZzRw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNaU1aODlVcWRodzdBSmp0ZlNiMEFfQUlLZ0JXSGdwZFVESVczbXBHV0ZVaXBNWXAxOHhIMXRFOXJNX2xSYXFFSHdqYkJOM0VUbjlqRmlVc0dRWUVGakN3MG5vZDFESEVRWHFvN2RNR04wR0tmRVJPUE9id2JKbFpzN1NQZmtiNFI4eW4w?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNM2UzT2R2QW8zMVExREJ2ZEFhMnhWcDllTDRrNnFBNG5YWTNiWTdtT3ZIUGxtZGZha3dudkl6WUNxb1dEUFN3aU1nYVFwT2FVV3JzejJlTWhZbEQwa0dkTWdCMUVlNFBXYS1RZ2NXZ2JhUzlBNWppWHVmZ1k5Vm9UVDdlSE5PN1FVTDF4N3piT2ZRaFRLenRTcTRB?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNa1JNOEgyX3VpLWx6UzdJQjBZS1RNcFJhbEN2RVdiemp3Q1FUZGdLdFdGTkRTSTBQMk1WdHZPeU5BQkFTLWk0MHYzaC1ieDlpUm5tblk3UjFSWXJXazlwTlZ5b19nbkRPS2hlWEdad0Z4U1JxR2NicENVQXRKVFJsZDRGMnJvQTZQZXcwQUdkb3FTbWVNY2NrVC1IWXlYenhKMWNHUnZYeHFrZWhz0gGyAUFVX3lxTE1ZM2ZJcmpiOW5ueDBUS0lrRlpXUVR4X1haVXdxaE84eGFQajlrY1lzdjBsaENWdUQxZWFISTlsVmFaTmVEVUlIZ3BNU21LVHh2cUpHdkZYX0d2Q1RiaFdfVG92Vy11ZmhXMlY2OXk4bVdwZGdpdE1HN0pRbkVLLW5PSFlPeXJXcldReHd6NFNkcE5MWmJSR3I4MHRxQm03Zkg2bnBKd3ZaMTFwMVpxRWxHc3c?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
