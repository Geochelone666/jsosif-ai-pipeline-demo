# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:39:37.194035+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 15 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 14.29%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 259.4300 |
| Return 1D (%) | 1.6336 |
| Return 1W (%) | -1.1620 |
| Return 1M (%) | 0.0501 |
| Return YTD (%) | 12.3949 |
| Return 1Y (%) | 14.3417 |
| Annualized volatility (%) | 34.8008 |
| Beta vs SPY | 1.2570 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.5569 |
| Downside deviation (rf=0, %) | 21.4672 |
| Sortino (rf=0) | 0.9028 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5463 |
| Tracking error vs SPY (%) | 29.4059 |
| P/E (trailing) | 20.64 |
| P/B | 4.57 |
| EV/EBITDA | 16.31 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.73 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.24 |
| MA50 | 256.1758 |
| Close vs MA50 (%) | 1.2703 |
| MA200 | 247.9668 |
| Close vs MA200 (%) | 4.6229 |
| RSI (14, Wilder) | 51.7879 |
| MACD (12,26) | 0.1629 |
| MACD signal (9) | 0.1927 |
| MACD histogram | -0.0298 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 259.4300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.6336 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.1620 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.0501 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.3949 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 14.3417 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.8008 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.4672 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9028 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5463 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.4059 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2570 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5569 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.7327 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2381 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.6388 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.7879 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0298 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.2703 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.6229 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Pops: What's Going On?
- Summary: Amazon Stock Pops: What's Going On?
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNamtKT1N4Yk8wMkJXVGw2M29hQ1FjTmNxMDNkSExhay1IaFZfMkFCaVV5UE5RSzJ2NFhUcVdLZzRsUDEwVUE0b2x5T2NiMEtRNHYteHBITWJRa3NPQ1AxblRoaWRnS0w4Zm9JTlNXcXNobF81em1LemNUYTM2TFhpTWdhVzdGSlBYNEo4M1gxREVJRjAyWWlBMm9zdw?oc=5>

### Amazon (AMZN) Stock May Be A Bargain After $13B AI Notes Sale
- Summary: Amazon sold $13B AI notes, potentially boosting stock value.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5>

### TD Cowen Names AMZN Stock Its Top 2027 Mega-Cap Internet Pick — Here’s What The Analyst Expects
- Summary: TD Cowen ranks Amazon as its top 2027 mega-cap internet pick, highlighting strong growth prospects and robust earnings outlook.
- Date: 2026-12-07 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5>

### Amazon: Trainium Now Has Two Marquee Customers (NASDAQ:AMZN)
- Summary: Amazon announces two major customers for its Trainium AI chip, boosting its AI infrastructure portfolio.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOYXd4MDByRWlZNUdtSTNSdTAtZ29vSFJUbVpUUFUyR0hydWpMRGZZbTNwdEhTRmRqN2k5VHg2dW9nbElZbFNrLVladUpDVmF6UkdjUEpoWlBPX3A2X2NSX0N1dVRJbUJrTXBIRjI1akx1dzU3MndRR1dBZk9NRTJ2ZkZkOWxxRW1hbXFsaUN0WQ?oc=5>

### Bezos’ Amazon Leo vs. Musk’s Starlink: Amazon Just Booked 120 Rocket Launches to Catch Up. Why Investors Are Still Underrating AMZN Stock’s Space Business.
- Summary: Amazon plans 120 rocket launches, expanding its space services, potentially boosting revenue.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAJBVV95cUxPRHNfSUdITklZMGpGbEpIc3ZBYmVtQU44aFlwTFdNUm1fdFB5MDlaOHNROUF5ckNvd1dsWDF2WnhIaVFMNmQ2Nm5uRjNDUUFQRmlWOW41X2I2Q0tXZEMyc1dNaW5Mb0hyejlwVXF3T1ltVjRmeWRNVGNtSi1iUEM5alN6anFuTVlhWlJsd3JLZjNGWjdjeUpIaXE5Zk84WFFOSjEwcUtKYjJ1ZEEySjltbG4tZDBNdTVCLTNtUG5vd1VxR21ERTIzYWNmSGpnUElyUUpqX3o4TjYzUFEwR1oxWDlNMGF0R1k5OGlWQV9RbmN0ZVhvalRhajRtYWRvcUFCQWpRVkRSd0RHckdxc3ZpcmdPY2NDR3hiSTZONQ?oc=5>

### Amazon expected to build UK's largest data center at former steelworks site: report (AMZN:NASDAQ)
- Summary: Amazon to construct a large UK data center, enhancing cloud capacity.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPRDZ0TGVLaUZNTHlyME1qTWNlTDNEdnUzaWMta242c1gyVnZLR3Q5TXdUWTRxZUF6OE5EWXdlN0p6aTI5azNHU2FZTzcyUUwzZEZmZEFsVHl5WVhyNk5KaVhKbHJPNDZzRzhNOXl2bTBGS21QT2xKc19KVjExTDJLR2lXSndWV1lLa0VNcDNqRHl5MnBabDdhMDNiWGNyZlB6TlZOQmgzM3lLbEFOMFpJeU53ejg4SG85RWgw?oc=5>

### Here is Why TD Cowen Raised Amazon Stock Price Target for 12 Months
- Summary: Analyst upgrade signals confidence in Amazon's future earnings.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNa1JNOEgyX3VpLWx6UzdJQjBZS1RNcFJhbEN2RVdiemp3Q1FUZGdLdFdGTkRTSTBQMk1WdHZPeU5BQkFTLWk0MHYzaC1ieDlpUm5tblk3UjFSWXJXazlwTlZ5b19nbkRPS2hlWEdad0Z4U1JxR2NicENVQXRKVFJsZDRGMnJvQTZQZXcwQUdkb3FTbWVNY2NrVC1IWXlYenhKMWNHUnZYeHFrZWhz0gGyAUFVX3lxTE1ZM2ZJcmpiOW5ueDBUS0lrRlpXUVR4X1haVXdxaE84eGFQajlrY1lzdjBsaENWdUQxZWFISTlsVmFaTmVEVUlIZ3BNU21LVHh2cUpHdkZYX0d2Q1RiaFdfVG92Vy11ZmhXMlY2OXk4bVdwZGdpdE1HN0pRbkVLLW5PSFlPeXJXcldReHd6NFNkcE5MWmJSR3I4MHRxQm03Zkg2bnBKd3ZaMTFwMVpxRWxHc3c?oc=5>

### Amazon (AMZN) to Build Largest U.K. Data Center
- Summary: Amazon plans to construct its largest UK data center, expanding its cloud infrastructure.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTFA1LXA2MTNtZWEwb3pSV0FnWi12bldDLUtxRTJmMkZRZ2hFb3F0X1doQ29nb0R2YmNFZHdGVFhaeU0zRDFhbE54eU54OGVRZjR6LWpjbTRoLWxMam1aZTNsQmZzUEREUTRkeWVJakxzT2FQWm55UmpnVWdXTnlZQ1E?oc=5>

## HEADWINDS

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

### How to Play AMZN Stock as Amazon Rolls Out Project C2
- Summary: Amazon introduces Project C2, signaling new strategic initiatives.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPa3JaV00tSFlObW9GdEVEUFp5aS03MmNWVFJwSEhZWDRyMDBCVzgtZ2JiSXd1ZlNLZDF6NFZuYzdxdS1HWWhIb19hUi04Vk1FeFdYNXdDWVdhY3BFbUp0VTJDRDVfVndNeHRUSGJqbTRmdFY0elRYYWp6OG9hYTZpbUlPZFJYR0p2d01CMElzUzZxTEIySmM5c2JQM05sdw?oc=5>

### Amazon Stock Dips: What's Going On?
- Summary: Amazon shares dip; article explores causes.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5>

### Amazon.com (AMZN), What Is Behind The Fresh Attention?
- Summary: Analysis explores recent market focus on Amazon, highlighting potential growth drivers.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5>

### Why Amazon Was Named Top Pick For 2027 Amid AI Debate
- Summary: Analyst ranks Amazon as 2027 top pick, citing AI strategy and market position.
- Date: 2026-12-08 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5>

### Amazon Rises 10.6% Year to Date: Should You Hold the Stock Now?
- Summary: Stock performance review questions current holding strategy amid recent gains.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNQnBab3NvQUpia0tQTW1ZZklvSm81X3k1U0QxY3NDencySmFhTzVJdEI1MUFKMlFBLUpsYXZXM3ZuVnRZOUJjaUdyWURKRHpZdHVVNDFPMzRPR2hPUm5CRzBIOVZPbnpEdHh0dThXczE4NHVseEdRRVU1dVcyWGRMV2xNb1M3by1VM0dEcXI2a3NFR3RXRUxILVkyNWV5emZkTjV6MVc0aTRNZDB2Z0ZlVEhha3lLV1FEQ0RPa2VZQVZEOEFxS2JQOTVNaFRhMzhDNXpydkdwWVl4aldhZmZTRA?oc=5>

### Prediction: This Will Be Amazon's Stock Price at the End of 2027
- Summary: Forecast predicts Amazon's 2027 stock price, offering a speculative outlook.
- Date: 2026-12-07 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNTU9wdTlza01udkZfdFNaUzl2WWhjWXlseEJHUWNhVmhCeURLTkpQbGV1bkJiNWpNNHJhQ1R2QkxtTHIzc05kLXo5Z2U5dTVCU1l1WTNtQzBmVXRJc3BPT1piQXluREl5Ny13aEtmQzJ1TF9VRFFNN25hQzRBMFpFdVBtNVFtdGdzS0tyUlNPUno1SzNTM0RjVEp2ai1SNmRrc2dYWEtvRHZsUQ?oc=5>

### Amazon expands same-day grocery to more than 3K cities in the U.S. (AMZN:NASDAQ)
- Summary: Amazon extends same‑day grocery delivery to over 3,000 U.S. cities.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPbDJQZ0Q4U2hRaUJXc2JadVRmYTFPMnBiTDFFZ3VNbFRVektqRVpKXy14RFk1b0JJQ3l4Q0dhRWZqNGpRUDNHdVlMWVQzYjduNXhBZjJPaE1ma2xsLXFxZkNpSzIzU0pTWVZMTHhfN1AxTTcyd2dCZW1WWlZob3ZvWHRrMTc1Ulp2T1Exek93M2lmdWtGZFNmdnZ4d2liaXc0eFdmTQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **20.64** | **4.57** | **16.31** | **12.10** | **2,805,252,227,072.00 USD** | **14.34** |
| WMT | 45.76 | 10.21 | 23.46 | 5.20 | 1,000,181,923,840.00 USD | 12.16 |
| MSFT | 24.89 | 7.53 | 17.55 | 18.80 | 3,541,403,697,152.00 USD | -2.07 |
| GOOGL | 15.02 | 5.30 | 18.34 | 24.70 | 3,498,257,416,192.00 USD | -9.05 |

Peers fetched as_of: 2026-12-08; AMZN reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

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
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOYXd4MDByRWlZNUdtSTNSdTAtZ29vSFJUbVpUUFUyR0hydWpMRGZZbTNwdEhTRmRqN2k5VHg2dW9nbElZbFNrLVladUpDVmF6UkdjUEpoWlBPX3A2X2NSX0N1dVRJbUJrTXBIRjI1akx1dzU3MndRR1dBZk9NRTJ2ZkZkOWxxRW1hbXFsaUN0WQ?oc=5
- https://news.google.com/rss/articles/CBMinAJBVV95cUxPRHNfSUdITklZMGpGbEpIc3ZBYmVtQU44aFlwTFdNUm1fdFB5MDlaOHNROUF5ckNvd1dsWDF2WnhIaVFMNmQ2Nm5uRjNDUUFQRmlWOW41X2I2Q0tXZEMyc1dNaW5Mb0hyejlwVXF3T1ltVjRmeWRNVGNtSi1iUEM5alN6anFuTVlhWlJsd3JLZjNGWjdjeUpIaXE5Zk84WFFOSjEwcUtKYjJ1ZEEySjltbG4tZDBNdTVCLTNtUG5vd1VxR21ERTIzYWNmSGpnUElyUUpqX3o4TjYzUFEwR1oxWDlNMGF0R1k5OGlWQV9RbmN0ZVhvalRhajRtYWRvcUFCQWpRVkRSd0RHckdxc3ZpcmdPY2NDR3hiSTZONQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPRDZ0TGVLaUZNTHlyME1qTWNlTDNEdnUzaWMta242c1gyVnZLR3Q5TXdUWTRxZUF6OE5EWXdlN0p6aTI5azNHU2FZTzcyUUwzZEZmZEFsVHl5WVhyNk5KaVhKbHJPNDZzRzhNOXl2bTBGS21QT2xKc19KVjExTDJLR2lXSndWV1lLa0VNcDNqRHl5MnBabDdhMDNiWGNyZlB6TlZOQmgzM3lLbEFOMFpJeU53ejg4SG85RWgw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNa1JNOEgyX3VpLWx6UzdJQjBZS1RNcFJhbEN2RVdiemp3Q1FUZGdLdFdGTkRTSTBQMk1WdHZPeU5BQkFTLWk0MHYzaC1ieDlpUm5tblk3UjFSWXJXazlwTlZ5b19nbkRPS2hlWEdad0Z4U1JxR2NicENVQXRKVFJsZDRGMnJvQTZQZXcwQUdkb3FTbWVNY2NrVC1IWXlYenhKMWNHUnZYeHFrZWhz0gGyAUFVX3lxTE1ZM2ZJcmpiOW5ueDBUS0lrRlpXUVR4X1haVXdxaE84eGFQajlrY1lzdjBsaENWdUQxZWFISTlsVmFaTmVEVUlIZ3BNU21LVHh2cUpHdkZYX0d2Q1RiaFdfVG92Vy11ZmhXMlY2OXk4bVdwZGdpdE1HN0pRbkVLLW5PSFlPeXJXcldReHd6NFNkcE5MWmJSR3I4MHRxQm03Zkg2bnBKd3ZaMTFwMVpxRWxHc3c?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOanVxSm05X1F1UWlUb0phS1daTWFnOGF5TnNoV2l5bEUtRkotV3NCYnJmVXVaWFk3TDR5MUhxbTBQZlAwNVl1bUUzSE1FX1VBUXVOY3ZPTElZVmlia3l2X3d1UW9UbGRzU295TlJtcy1uU3J0V2UtU2RSRXBNelgxMU5tVGhwTGkzVDM5bWhEd1Y4S2RBVVF4eUtTQXhYR29CUXNYMzZmREE?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTFA1LXA2MTNtZWEwb3pSV0FnWi12bldDLUtxRTJmMkZRZ2hFb3F0X1doQ29nb0R2YmNFZHdGVFhaeU0zRDFhbE54eU54OGVRZjR6LWpjbTRoLWxMam1aZTNsQmZzUEREUTRkeWVJakxzT2FQWm55UmpnVWdXTnlZQ1E?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1kS3pNQmZkaXY1b0tCOHZBN0xoSTEtTS1oRWt5TktoQ3EtLXNjbE43X2p2bVplcEFqYWpNNXR6T0t5eVM1LTZjN0M3Nk1PeTdTX3k4N3lDQTlneTVrVUZPVHhjdEZDTGY5ZzV5dFkyaEUtV0NEWG9FaVpUYkZCRjQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNQVpfd3ZqSkR6NTdFYlZaT3U0dnRIOWhuT0lMRnUwZVhqR3FXNHBCQ2YyZ0JmWWxwSGlzdTYxV1drVEEyb2ZpUFZyS3Q3VmtYNGl6eFowX1ZkSEJrQWI4THUxLVYxcFFibHhUbkNUMS1TZktYeUMtMWc1eVBmRVZQYmh0amUyTVRTTHZxaHFCYlU5VENkRkhsRQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNQ3k4bXdvVkxvcUU0UG5RX3lyb29TemtNOXQzbUFVLVB2YVl5UFBHM2pZX095aUdJb0JENVVnRUhMdGxXb0Z0bEttOTRhSWVRenA5eGNISm9ubE16cVZxN09GM1pjOU5WUGhSUXlzbG9DWWR1dEtvTC1rejlUX19aWmRsNnEtS0pjaFpMUUN5WDJkU29DalB2YnhDU3NXWTljSG9XbUVlS3AtZUdLZ0hPVXhzRnMwVXc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPa3JaV00tSFlObW9GdEVEUFp5aS03MmNWVFJwSEhZWDRyMDBCVzgtZ2JiSXd1ZlNLZDF6NFZuYzdxdS1HWWhIb19hUi04Vk1FeFdYNXdDWVdhY3BFbUp0VTJDRDVfVndNeHRUSGJqbTRmdFY0elRYYWp6OG9hYTZpbUlPZFJYR0p2d01CMElzUzZxTEIySmM5c2JQM05sdw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNQnBab3NvQUpia0tQTW1ZZklvSm81X3k1U0QxY3NDencySmFhTzVJdEI1MUFKMlFBLUpsYXZXM3ZuVnRZOUJjaUdyWURKRHpZdHVVNDFPMzRPR2hPUm5CRzBIOVZPbnpEdHh0dThXczE4NHVseEdRRVU1dVcyWGRMV2xNb1M3by1VM0dEcXI2a3NFR3RXRUxILVkyNWV5emZkTjV6MVc0aTRNZDB2Z0ZlVEhha3lLV1FEQ0RPa2VZQVZEOEFxS2JQOTVNaFRhMzhDNXpydkdwWVl4aldhZmZTRA?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNTU9wdTlza01udkZfdFNaUzl2WWhjWXlseEJHUWNhVmhCeURLTkpQbGV1bkJiNWpNNHJhQ1R2QkxtTHIzc05kLXo5Z2U5dTVCU1l1WTNtQzBmVXRJc3BPT1piQXluREl5Ny13aEtmQzJ1TF9VRFFNN25hQzRBMFpFdVBtNVFtdGdzS0tyUlNPUno1SzNTM0RjVEp2ai1SNmRrc2dYWEtvRHZsUQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPSVRfS3hLY3VxZEJWcDJmeVhaU3JCaV91ZUVXaGNFZzFnWTVZYV95OHNmQ3hXMVd2d1d5QVBRSEt5T3FLVlgyVm8zcUVla2doRFlLSGQ4bTBBdmJLY0Y4a0ZreUVyWVQ5cWNTam5BcFFxbURkdDJYcWhPVTdTZXVsR3BibVNEbkpxcXl5bEw0RGVXRk1JOU05QlktaGtiZW9k?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPbDJQZ0Q4U2hRaUJXc2JadVRmYTFPMnBiTDFFZ3VNbFRVektqRVpKXy14RFk1b0JJQ3l4Q0dhRWZqNGpRUDNHdVlMWVQzYjduNXhBZjJPaE1ma2xsLXFxZkNpSzIzU0pTWVZMTHhfN1AxTTcyd2dCZW1WWlZob3ZvWHRrMTc1Ulp2T1Exek93M2lmdWtGZFNmdnZ4d2liaXc0eFdmTQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
