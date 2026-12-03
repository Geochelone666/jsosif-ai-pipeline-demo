# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:40:04.363747+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 8, 'ai': 8, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 11 named publishers; 2 exact duplicates; 19 HTTPS source links; largest publisher share 36.84%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 151.7200 |
| Return 1D (%) | -3.0047 |
| Return 1W (%) | 1.7833 |
| Return 1M (%) | -24.7934 |
| Return YTD (%) | -18.3281 |
| Return 1Y (%) | -16.0550 |
| Annualized volatility (%) | 52.3837 |
| Beta vs SPY | 2.4224 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.0882 |
| Downside deviation (rf=0, %) | 32.0868 |
| Sortino (rf=0) | -0.1440 |
| Historical VaR 95% (1D, %) | 4.3052 |
| Historical ES 95% (1D, %) | 5.9994 |
| Correlation vs SPY | 0.6944 |
| Tracking error vs SPY (%) | 43.3256 |
| P/E (trailing) | 16.17 |
| P/B | 13.61 |
| EV/EBITDA | 14.79 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 9.07 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.73 |
| MA50 | 197.6148 |
| Close vs MA50 (%) | -23.2244 |
| MA200 | 201.6416 |
| Close vs MA200 (%) | -24.7576 |
| RSI (14, Wilder) | 39.7941 |
| MACD (12,26) | -13.7514 |
| MACD signal (9) | -15.3602 |
| MACD histogram | 1.6089 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 151.7200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.0047 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.7833 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -24.7934 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -18.3281 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -16.0550 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 52.3837 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.0868 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1440 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3052 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9994 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6944 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.3256 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4224 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0882 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.0676 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.7296 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1729 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.7941 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.6089 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -23.2244 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -24.7576 -> Clearly below the moving-average trend level.

## TAILWINDS

### NVDA Stock Rises as Inflection AI Improves Safety of Nvidia’s AI Model
- Summary: NVDA Stock Rises as Inflection AI Improves Safety of Nvidia’s AI Model
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNcGgzSjhzd0ZYdWdCMUNYMzRzXzVSMmF6T29LWDZFdzVpN1JjYXhqc05TM1JINE9VS2RMSi1KV3NxTTl4ZWx0blJrYUxpRElDWjVnUGNaU3FYYnFpcGxZVWhDUzNSWjM2WDlJV3BJZGp3WUpOMFZLTEhVb0htWnlNZEZNci1MSEhYdFZVVm9XUDNvWEZHa0VHbGN2OWNJWkdhNXc?oc=5>

### NVDA Stock Surges 3% as Nvidia Teams Up With SpaceX to Bring AI Supercomputers to Space
- Summary: NVDA Stock Surges 3% as Nvidia Teams Up With SpaceX to Bring AI Supercomputers to Space
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOM1BEM25aRWJRYkFwMmlfb1dPNGVMMGl1NmdIMk03SklpUlRHdFgxZ2Etdy1hVnpncTJ4dkRMMFA5Yndvd2FybW5WajJRZDBld3lzUE5KQ1JiNzNSOXVfcXBrSFFVVEhnZF9nZlZaTTJnT2tHUjBjTGJqbWhXYVBRVnowanpCRDJXc0FiMFU3eVlONzNUWkVROGRUcFdrcHhva1dvVjJfV284eU52MTJ3THJlSnVlNHV6OFR3a011UnYxa2Y0czE0VUsyVmQyXzQ3X3RiUFJn?oc=5>

### Nvidia Stock (NVDA) Rises 2.7% on Reports of a US Stake (Dec 1)
- Summary: Nvidia Stock (NVDA) Rises 2.7% on Reports of a US Stake (Dec 1)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE1Vdmw1elZUQnc2aXRLZTNLelBMMXlGSDhqbFlmdV9neG1qY0VSNUxwd3kwLUdZcXJOT2MxZTV2ajRzdkZockNmd0RNa05Na1IyTk1adTFPRnRxR1drMTNURWNoM1A4WUlBaklIcV84Zkc5TTlKc3dDb2FiazBHQzQ?oc=5>

### Nvidia Stock (NVDA) Rises 1.4% as Chip Stocks Rally (Nov 30)
- Summary: Nvidia Stock (NVDA) Rises 1.4% as Chip Stocks Rally (Nov 30)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5ueGpsQ2czMG1tQUh5cW5FMXI3cVJjdXRGVnc5SzFBWnpkd083M21GQ2N2Vy1yNi1nV3hBX2lkaDR1WVVkaEUwNW8tNU16LXluTHhzQVJTaVpZZjJ5a0pXSi0zZFBsZngxTTdEN1E2VjVwLXJUOFNNR0xDOFZsd1U?oc=5>

### Nvidia Stock (NVDA) Rises 0.8% to $150.49 (Nov 27)
- Summary: Nvidia Stock (NVDA) Rises 0.8% to $150.49 (Nov 27)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQTU9iM1dVRXE0OHNDbjBKbUVFVmhxaHhJcldYa2hBWmZaVWZMR0hrVzFfNi1GQkdXQThGeFNha1IxYXM0TU9pMlZBTDB4SkE3MjdSWUs2S25jUVNFbEtPUVFuVklzaGJxbGNNTHVjSl9MZG1mQmhsYm9maDlxZ0NZbA?oc=5>

### Here’s How Much Traders Expect Nvidia Stock to Move This Week
- Summary: Traders forecast weekly price movement for Nvidia.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOZngxUXFvY0YwUTBYTFY1ME5IWlJPTkVYU2xJZVBQR3lSa19FRVFkNjJuZG1qX0FDTU9zS0Q2YXFldVNlMjdLQzREc2ZSMGp5MjNPTTdFRmFsT2wzckdqRl9aNFJnRnlrMHlBYW10RGJrSkhINWJxZktoUmxUS2VhbHdRUjlWaWFEYXZUZmhVVEI5MDhvODM0bFhaZ2tnU0VMemdCQlZzTQ?oc=5>

### Nvidia (NVDA) Begins Sweeping Governance And Compliance Overhaul
- Summary: NVIDIA initiates comprehensive governance and compliance reforms to strengthen corporate oversight and regulatory adherence.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOeVRacUtLRUI3STc4WFNPOXVqY3BqM3gtTXJOQl9GakNFVGFTdktaRUdnT19xU1prdFFsazhmQm95UVpZcWdFS1pvMTludXV1a3VFSTFObWxwYzRnZ1BXYmVLc2dFUFdjempYc0ZmeUVvbWVTUGJaWnAta3ZYekl4V3d5T1pUVFNkQ2swYnJ6MVdDOFVWekJhbGR2MnFpMF9jYmo4eg?oc=5>

## HEADWINDS

### Nvidia (NVDA) Stock Fell Again — and It's Fallen by 34% Over the Past 3 Months. Is It Finally a Bargain?
- Summary: Nvidia (NVDA) Stock Fell Again — and It's Fallen by 34% Over the Past 3 Months. Is It Finally a Bargain?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPTmk4dUkzdzhiRWlXSDRwMFI4ZDJBS3p0Tkg1MzNmaWJVeW5KcFFOQW1kVDJDRy1tUWc0V3RrRTJMazd1WjBJQS03TEs2eW9qMTJFczBJdVh0aHJ0X1FMZGxxOTNGS0c0cnMwbzdWTlF3N2tuX0tkSzlJdkFaZ0ZzMDhJVzR6NF9TcWJlM0prV1g5RUxQd1BRZA?oc=5>

### Nvidia Falls As Jensen Huang Makes Surprise Appearance At Event
- Summary: Stock dropped following CEO's unexpected event appearance.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNMkxaemZ0dnBTRHNMN25fbTJXZGFPSy1ONHVvTG95T2h1ZDAwd1BoLWx2UmQ3djZ0bUpkNHlNZU1obG1sRWo1ZWxvOVNtVUxwYmE4QVphQnpXNld4ZTdZb2FSaHVGQ0xRdXpBTGF5RkxnQVVSY1N3T1cxdm1iVjEzSGVhQVpLZkxuOVlrbG9nM2g4MmhPOFNoSUZqMDhQSFVoQWc?oc=5>

### Billionaire Duan Yongping’s H&H International Cut Its Nvidia Shares 63% to 2.3 Million
- Summary: Major shareholder sold a large portion of Nvidia shares.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxPNF9td2J0NlhqTnVsbndtRURfQWFBVnlnMjNzamxELU5xa1RWUVB6eEkxYjNhejFUTHRmbFozZkctTUlvSVl6bDQwc1VvZ3NnUUs0MHM3Q1pxRXV2ODN1aFVKWkZnSm5pNXRuaEJxSUZBR3IzMUt0MHh1RGR5ay1kUGY3VHhJdDkxNTRVeDdxNnI5SXE4M2FkbnJ0Ql8wdy1rS1BmN0VVckhSYjk5Qnl6UWJwMU16WEk2Nng2ME9GZ0xQLWZ2bWc?oc=5>

## CATALYSTS

### Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Summary: Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5>

### NVDA Stock Faces A $150 Test, Analyst Warns — Here Are The Key Levels To Watch As Jensen Huang Heads To Congress
- Summary: NVDA Stock Faces A $150 Test, Analyst Warns — Here Are The Key Levels To Watch As Jensen Huang Heads To Congress
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_AFBVV95cUxOdXFXbjlEYy1wZGRhZXdLcVpVUV80eWh3SmRVc2pvNnA3S05LenlvclBicjl1SVRPTTlMSEh1c3RZQVY4ZVp5dVM3a0lBUnVQRHFvOVQxYWM5MjlYclNEcjVuOVNwMnYtOThsMzYyWXBHTll4dlhjSGtZRDNYQ1dpTzJZVXlrejJCSzlTa1gwSmRzdnhjVVMtSHI2dE5YWkhmQjBlTnhjaVdKNjVXU3FBLXZJTG1jYURVVkNlckpzeGlMUmY4TTJFNFNqSks0cE42ZW9DcnZURnBubk9OeGRjNFR0S1FCT3BoSnh2eU1VV1NZWXNfVEotd3lFMzI?oc=5>

### NVDA Stock Alert: What to Know as Nvidia Places New Compliance Chief Under Jensen Huang
- Summary: NVIDIA appoints a new compliance chief under CEO Jensen Huang.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQbXBVLTNKZnpzcVR4UG9fdzR5aG1BdXJJYkt2aVY2NFhFZ0pzQjlUS3RvOExQRXNZUko2QmNtMkJUVDFtVDllN2ZCQ2FwMW0tdWdoVmxULVh4LXJITGlrak1ka2g5R21uSGNzLUlVMExWbFFmZWxEXzJSc1BSUThYVklWMF9PejNlN01kcnB4RHJiRWZYMjNaNA?oc=5>

## RISKS

### Michael Burry Flags Nvidia Stock Risk After Report Of 40% Drop In AI Chip Rental Prices
- Summary: Risk flagged due to significant drop in AI chip rental prices.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOWWhMbV9FOW1RV3RWVFpLa2ZYMUZTU0NUS1hGb2tjc3phVDc1SzZmWExwaVhJNm5YVHQ1YzJqd2xkQlpVbVhqZzUtUW5TUTI4eUVkZ2VaRUUzR1JjeERNeVd0WG1oMXFsd0RycnNJWDIzQ3VzQnlSVnhNY0poUWlPMGhXeE1uUkVJVlNnZGxuZ3NWdDZWQjNVXzUtcGdqQQ?oc=5>

### NVIDIA Is Testing the $150 Floor. Could NVDA Stock Break Below the 52-Week Low of $124.50?
- Summary: Potential price break below 52‑week low raises risk concerns.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQQnV4Vk1OLTBfLWQzbnVnWnlrN2pyLTJvYkI2SUtjS0hCdG5IQ2Fwb1JuZk5PWGRBUnpPVFpsTnQxTUZVR0h6cUdTTnk5c0FncWJMWVRta2p0SHlUSjhaNjFGOHVfRlREWm90d0pFcW9VRjdBTFVLQi02a1F2eWNPa0RuaHh2S2NsTzhkbXk1WDduRWliUnFlSFFEQQ?oc=5>

### Congress Just Grilled Nvidia’s CEO for Nearly 12 Hours. Should You Buy the Stock Before Thursday’s Senate Hearing?
- Summary: NVIDIA CEO faces extended congressional questioning, raising potential regulatory scrutiny and operational concerns.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxPUjZZemxfMnNXTDlUSVFCSTluTFM0Y2wybU10V1JKbERJYWlNZmcxRHlfMXNwT2E2TVNjeEZ4SzJnRHBZNE9DMVlubElHSGxxNGVPY1g3djN5VU9TMm1rWURaLU5VOTBtcEppSVR5Qnd5a1BZVDdwRFgyZ0xTVjRrU3JzcXFndWtYbEtXejVQUnRhQzFETXBIZ2JpMTN5TWh1cm51SkhmLTJpZS1sRGhMeVdTcW15UHI0dWNaQm53TDE2ZmNGblBqZXdoeWx1RmI0ZXhTVXZhTUlNU2x2LXhQZXVyVnc3cFUtVnpZ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **16.17** | **13.61** | **14.79** | **103.20** | **3,635,813,810,176.00 USD** | **-16.06** |
| AMD | 104.79 | 11.76 | 66.78 | 44.70 | 811,693,834,240.00 USD | 112.67 |
| AVGO | 43.94 | 16.48 | 31.77 | 85.50 | 1,642,510,548,992.00 USD | -10.14 |
| INTC | N/A | 2.91 | 17.47 | 20.90 | 335,163,883,520.00 USD | 39.18 |

Peers fetched as_of: 2026-12-02; NVDA reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-08-26
- Revenue (latest available single quarter): 96,221,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 59,688,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxNcGgzSjhzd0ZYdWdCMUNYMzRzXzVSMmF6T29LWDZFdzVpN1JjYXhqc05TM1JINE9VS2RMSi1KV3NxTTl4ZWx0blJrYUxpRElDWjVnUGNaU3FYYnFpcGxZVWhDUzNSWjM2WDlJV3BJZGp3WUpOMFZLTEhVb0htWnlNZEZNci1MSEhYdFZVVm9XUDNvWEZHa0VHbGN2OWNJWkdhNXc?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOM1BEM25aRWJRYkFwMmlfb1dPNGVMMGl1NmdIMk03SklpUlRHdFgxZ2Etdy1hVnpncTJ4dkRMMFA5Yndvd2FybW5WajJRZDBld3lzUE5KQ1JiNzNSOXVfcXBrSFFVVEhnZF9nZlZaTTJnT2tHUjBjTGJqbWhXYVBRVnowanpCRDJXc0FiMFU3eVlONzNUWkVROGRUcFdrcHhva1dvVjJfV284eU52MTJ3THJlSnVlNHV6OFR3a011UnYxa2Y0czE0VUsyVmQyXzQ3X3RiUFJn?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1Vdmw1elZUQnc2aXRLZTNLelBMMXlGSDhqbFlmdV9neG1qY0VSNUxwd3kwLUdZcXJOT2MxZTV2ajRzdkZockNmd0RNa05Na1IyTk1adTFPRnRxR1drMTNURWNoM1A4WUlBaklIcV84Zkc5TTlKc3dDb2FiazBHQzQ?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5ueGpsQ2czMG1tQUh5cW5FMXI3cVJjdXRGVnc5SzFBWnpkd083M21GQ2N2Vy1yNi1nV3hBX2lkaDR1WVVkaEUwNW8tNU16LXluTHhzQVJTaVpZZjJ5a0pXSi0zZFBsZngxTTdEN1E2VjVwLXJUOFNNR0xDOFZsd1U?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQTU9iM1dVRXE0OHNDbjBKbUVFVmhxaHhJcldYa2hBWmZaVWZMR0hrVzFfNi1GQkdXQThGeFNha1IxYXM0TU9pMlZBTDB4SkE3MjdSWUs2S25jUVNFbEtPUVFuVklzaGJxbGNNTHVjSl9MZG1mQmhsYm9maDlxZ0NZbA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOZngxUXFvY0YwUTBYTFY1ME5IWlJPTkVYU2xJZVBQR3lSa19FRVFkNjJuZG1qX0FDTU9zS0Q2YXFldVNlMjdLQzREc2ZSMGp5MjNPTTdFRmFsT2wzckdqRl9aNFJnRnlrMHlBYW10RGJrSkhINWJxZktoUmxUS2VhbHdRUjlWaWFEYXZUZmhVVEI5MDhvODM0bFhaZ2tnU0VMemdCQlZzTQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOeVRacUtLRUI3STc4WFNPOXVqY3BqM3gtTXJOQl9GakNFVGFTdktaRUdnT19xU1prdFFsazhmQm95UVpZcWdFS1pvMTludXV1a3VFSTFObWxwYzRnZ1BXYmVLc2dFUFdjempYc0ZmeUVvbWVTUGJaWnAta3ZYekl4V3d5T1pUVFNkQ2swYnJ6MVdDOFVWekJhbGR2MnFpMF9jYmo4eg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPTmk4dUkzdzhiRWlXSDRwMFI4ZDJBS3p0Tkg1MzNmaWJVeW5KcFFOQW1kVDJDRy1tUWc0V3RrRTJMazd1WjBJQS03TEs2eW9qMTJFczBJdVh0aHJ0X1FMZGxxOTNGS0c0cnMwbzdWTlF3N2tuX0tkSzlJdkFaZ0ZzMDhJVzR6NF9TcWJlM0prV1g5RUxQd1BRZA?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOdzNuQ0RKUVlRSGw4YThkUExYS0drWUtLRlQ2V29WV3kxX1NqUmFkQ1ZlRWFoVGF6Q2tqU2lGcG1uUEIyUmV2U0pyNVdXc0hiZGVtNzR0Nzk4aXRsV01ieGpGTng0azBQTkcwaFl2QkV3UVdsX1NZOWY3NUlOdlJRaURvR0VDdTRRcWJnMENBY01KVG1MOUV0bC1FOWxNTEVZZnVjOW81UjU0LV9iZGxGSUpTNTU4RGg4V01LSHc1UHdHR1dZVHkyMVpGQ0c0cW9STXp3a3FUQQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNMkxaemZ0dnBTRHNMN25fbTJXZGFPSy1ONHVvTG95T2h1ZDAwd1BoLWx2UmQ3djZ0bUpkNHlNZU1obG1sRWo1ZWxvOVNtVUxwYmE4QVphQnpXNld4ZTdZb2FSaHVGQ0xRdXpBTGF5RkxnQVVSY1N3T1cxdm1iVjEzSGVhQVpLZkxuOVlrbG9nM2g4MmhPOFNoSUZqMDhQSFVoQWc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxPNF9td2J0NlhqTnVsbndtRURfQWFBVnlnMjNzamxELU5xa1RWUVB6eEkxYjNhejFUTHRmbFozZkctTUlvSVl6bDQwc1VvZ3NnUUs0MHM3Q1pxRXV2ODN1aFVKWkZnSm5pNXRuaEJxSUZBR3IzMUt0MHh1RGR5ay1kUGY3VHhJdDkxNTRVeDdxNnI5SXE4M2FkbnJ0Ql8wdy1rS1BmN0VVckhSYjk5Qnl6UWJwMU16WEk2Nng2ME9GZ0xQLWZ2bWc?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5
- https://news.google.com/rss/articles/CBMi_AFBVV95cUxOdXFXbjlEYy1wZGRhZXdLcVpVUV80eWh3SmRVc2pvNnA3S05LenlvclBicjl1SVRPTTlMSEh1c3RZQVY4ZVp5dVM3a0lBUnVQRHFvOVQxYWM5MjlYclNEcjVuOVNwMnYtOThsMzYyWXBHTll4dlhjSGtZRDNYQ1dpTzJZVXlrejJCSzlTa1gwSmRzdnhjVVMtSHI2dE5YWkhmQjBlTnhjaVdKNjVXU3FBLXZJTG1jYURVVkNlckpzeGlMUmY4TTJFNFNqSks0cE42ZW9DcnZURnBubk9OeGRjNFR0S1FCT3BoSnh2eU1VV1NZWXNfVEotd3lFMzI?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQbXBVLTNKZnpzcVR4UG9fdzR5aG1BdXJJYkt2aVY2NFhFZ0pzQjlUS3RvOExQRXNZUko2QmNtMkJUVDFtVDllN2ZCQ2FwMW0tdWdoVmxULVh4LXJITGlrak1ka2g5R21uSGNzLUlVMExWbFFmZWxEXzJSc1BSUThYVklWMF9PejNlN01kcnB4RHJiRWZYMjNaNA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOWWhMbV9FOW1RV3RWVFpLa2ZYMUZTU0NUS1hGb2tjc3phVDc1SzZmWExwaVhJNm5YVHQ1YzJqd2xkQlpVbVhqZzUtUW5TUTI4eUVkZ2VaRUUzR1JjeERNeVd0WG1oMXFsd0RycnNJWDIzQ3VzQnlSVnhNY0poUWlPMGhXeE1uUkVJVlNnZGxuZ3NWdDZWQjNVXzUtcGdqQQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQQnV4Vk1OLTBfLWQzbnVnWnlrN2pyLTJvYkI2SUtjS0hCdG5IQ2Fwb1JuZk5PWGRBUnpPVFpsTnQxTUZVR0h6cUdTTnk5c0FncWJMWVRta2p0SHlUSjhaNjFGOHVfRlREWm90d0pFcW9VRjdBTFVLQi02a1F2eWNPa0RuaHh2S2NsTzhkbXk1WDduRWliUnFlSFFEQQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPdTh0R0d6TEtGdHV5dkpUQU00TmZSelkteUV6aE5qUEllZ2V6dHRGeHVERkV4OWkxSk42MmNIR1pDNXo4bkl6OEpXU3pUQWFyYVVCSzFDQUlfWUJDanNFQkdtNnlaMnBScFVVVFU1cnpZa3htWjlRYnc4d0tfN2JCZjdkSzVSTW1EZUNyZHItM1MxTTdUZGlYOU1vb0hFV1g1c2tSbTlsSk5kUWxUNU1mMG1nX3dxX2d3MEdTQkNWSTJsNUZRYUl6b3NB?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxPUjZZemxfMnNXTDlUSVFCSTluTFM0Y2wybU10V1JKbERJYWlNZmcxRHlfMXNwT2E2TVNjeEZ4SzJnRHBZNE9DMVlubElHSGxxNGVPY1g3djN5VU9TMm1rWURaLU5VOTBtcEppSVR5Qnd5a1BZVDdwRFgyZ0xTVjRrU3JzcXFndWtYbEtXejVQUnRhQzFETXBIZ2JpMTN5TWh1cm51SkhmLTJpZS1sRGhMeVdTcW15UHI0dWNaQm53TDE2ZmNGblBqZXdoeWx1RmI0ZXhTVXZhTUlNU2x2LXhQZXVyVnc3cFUtVnpZ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
