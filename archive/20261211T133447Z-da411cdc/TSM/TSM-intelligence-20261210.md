# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:49:02.232032+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 6, 'ai': 10, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 324.2600 |
| Return 1D (%) | -4.7331 |
| Return 1W (%) | -13.5036 |
| Return 1M (%) | -17.9606 |
| Return YTD (%) | 7.8770 |
| Return 1Y (%) | 5.9884 |
| Annualized volatility (%) | 46.8509 |
| Beta vs SPY | 2.3354 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.3578 |
| Downside deviation (rf=0, %) | 32.5174 |
| Sortino (rf=0) | 0.5155 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7677 |
| Tracking error vs SPY (%) | 36.3915 |
| P/E (trailing) | 21.01 |
| P/B | 62.28 |
| EV/EBITDA | 2.93 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 13.85 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 398.4388 |
| Close vs MA50 (%) | -18.6174 |
| MA200 | 400.3199 |
| Close vs MA200 (%) | -18.9998 |
| RSI (14, Wilder) | 37.0873 |
| MACD (12,26) | -15.6915 |
| MACD signal (9) | -14.7380 |
| MACD histogram | -0.9535 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 324.2600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.7331 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -13.5036 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -17.9606 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 7.8770 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 5.9884 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.8509 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.5174 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5155 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7677 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3915 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3354 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3578 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 13.8482 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.0149 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 37.0873 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.9535 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -18.6174 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -18.9998 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSM vs. Qualcomm: Which Chip Stock Has More Growth Potential?
- Summary: Analysis comparing TSM's growth potential against Qualcomm, highlighting TSM's market position and future prospects.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQZ3BXVmFXWEdvM1ZWUVBFYXkzODZmY1pKTVZLaFBGenE2X0FOM05OYUFLWlJwVnpnU2hjenQ5QTRsdGlaSDR5TUxyWjR0c2ZEdE1zN0V5NXJiQ2tGMEltaFdsR2xFcHUtXzdRZ1JqMW92Q0MxZDl1T21MRURLZ0RtdW9WbXpjMm5RNEgtWnNIZ290UUpQ?oc=5>

### AMD, Marvell, and TSMC Could Be Setting Up for a Massive AI Rally Before Year-End
- Summary: TSMC may benefit from AI rally, alongside AMD and Marvell, potentially boosting demand before year-end.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNYXp0T2JBbHZhdzhaYWcyXzRILVJEdGQ3LW1DWDJ3ZUs5OHZlN0VoQVBQamdMc3MxS3lDREZsdWZPYU81T051NnFQVEF0X0QwOHFLNlFQRVZjWHNEdUN0X1lzd3NQbkJUZW9GYXlLLWNMam0xeDFKSVlqWjJ0RVBaRHIwUWlRVjVQaW9iVXFuLWVta19EZVJiTUNR?oc=5>

### TSMC’s November sales jump as AI chip demand stays strong
- Summary: TSMC's November sales increase driven by strong AI chip demand, indicating robust earnings performance.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMicEFVX3lxTE5aUTdQb044OFFuZ25FZHVUYWhUUUR6a0Z2NUhnV2Q1ZWpxQmM0cHJQbEVya1BiN1VFQTZwVGEycGJWN3RsQWtJNEdEekpzdEMyUE8yT1MxUk9WY29EeVZwR3JsRzZzd3lIdGVMbDYwenXSAXZBVV95cUxNSUhydXlMTFlreXNKM3JaaXlTZ1V4dE91dGJkQXMydXFkVUVic19TYVpzbXd4VDRRRGZqWFZNR19oX0kxYnVsYk44LU9lbDNPNkZFTms3QUcwdWp5MDQyZUxwY3BlSzJ0R0NlVXlnY1R5MU5uWGVn?oc=5>

## HEADWINDS

### TSMC Shares Fall 1.47% Premarket as November Revenue Declines - Taiwan Semiconductor (NYSE:TSM)
- Summary: TSMC Shares Fall 1.47% Premarket as November Revenue Declines - Taiwan Semiconductor (NYSE:TSM)
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQdWRBakl6TTlFQWlKcWh3b2U0WGhDZFNZSDB4cGZ5c3VzMHZrYzVZVHRzTTdvaGYxNS1JNkNvXzdlSFk1YWkyN1VKbmxxLU9vaVN0NGJZc3Y0VzJuZkdkVm1QVU9QNmVDb0tSSmE1QVl4Z2gzZEFRU1FZY3htMnlDSXFlUmYtM1R1TzVnQzdhT2xaRVJYUTY2Zm5Jc3VRcWJicVp4b1lnWk9xaE1X?oc=5>

### TSMC Dropped 12% in a Month. Chip Stocks Were Pricing “Almost No Forward Earnings Growth,” per Morgan Stanley’s Mike Wilson
- Summary: TSMC Dropped 12% in a Month. Chip Stocks Were Pricing “Almost No Forward Earnings Growth,” per Morgan Stanley’s Mike Wilson
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxNbGRzNkQ1RUNUckdrUW43cnFvWExSd2ZWa3gtbkR5SFFIWlBOT21BMVRiVXF3azZBNFhMMGhJS3ZKdkF5bzlsd1RfNjliWWh4bUV6dk9tbEVBME9EM200aXE5NEFDOWp3NWU2S0RvajN3OEpmWVltdmhBT3RJdV9xLWxhTkgxdzNrMXlGS3RzaWwtMGlBbTkzNlNISU5McmhGajhuOHlQb0NMMXR5Nl9kWjlBejU2SVAyX1hJalo1dTc2SzR3NmRsc3NoU0RqcWduMlNwdy1EdWRDSWc?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Stock Trends in Pre-Market After Monthly Revenue Falls 4.3%
- Summary: Taiwan Semiconductor Manufacturing (TSM) Stock Trends in Pre-Market After Monthly Revenue Falls 4.3%
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPbDJBN203Z2RMUUZmREZQX3ZmYUNRUS1scFdqdW81MmwxMlBDczRLSTVoZVRWTlZGYUxENjNRRkpYMjNKa2M1MUZLdU9jMGtoaVVibm5lZGdlUXZzWjMySG1DclBoeTdOVnMwRWdHbS1IeU5qR05haTlWQk5rdFhZdXBHb0kwWU9kdFI2cUVVUXBSd3duZFhaTnVIWXY4TTk2TlFySlhYWjhibElCeDItY1B0bF9IVWpqdVV6Q1Q4bE9zN1R3cEY1LTZXeXBVaG9RejdvcjN5cXZFUWxlTDhYUjFxR1NKQnh5WVZTYQ?oc=5>

### Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Summary: Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5>

### What's Going On With TSMC Stock Thursday? - Taiwan Semiconductor (NYSE:TSM)
- Summary: Discussion of recent market movements affecting TSMC stock, noting volatility and potential short-term risks.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPcHdILWZITG1IUXdPcXlDXzlTc3FzRktIV1ZCU2xCYnlwR1dSN3V4MkVOd1U4dld6Q0lyWnZxRVE5MHd4MjA3SWtKM29Da0N5T1gyQVBYMmk0OUlkRElVYUppeFlOSG9GZEFGMlRVUFQ0T24xTzd1WEFrUHNZeWNlLTNRZHNFekJQVjdpQWRtbGxZRjU1b2NjOGx2VlBnX1BmQlljNF9GRFB5Y1NwQkJ1STd5M0V4VGsxUXlj?oc=5>

## CATALYSTS

### TSMC November 2026 Revenue Report|Taiwan Semiconductor Manufacturing Company Limited
- Summary: TSMC November 2026 Revenue Report|Taiwan Semiconductor Manufacturing Company Limited
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4WTI2Z2NnRWxSVTQ1ZFNoVTFIbGJLNmwtME9EZ2VjbExCOFYxMklBREJiejIzUVdwUlg1OTNWZy1odWh3ZXgyV2pYbEZtZw?oc=5>

### Taiwan Semiconductor Manufacturing Company Limited Reports November 2026 Net Revenue of NT$561.91 billion
- Summary: Taiwan Semiconductor Manufacturing Company Limited Reports November 2026 Net Revenue of NT$561.91 billion
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQSENia0NFTEQ3VEhLLVFXQVV1NkhrU1hSR3ZlYzQydXJ5cXYzVFc3QzlQZ0t2dUFTdENXbWV0N0FwRmE0SlZUS3ItSVM0emF0ZjUwcFNRRkhjeG9MZndmWjhKXzEwaXRSeTdxdkR3YVlNNXJuYmt5bGxVUHBYZTNPbGhTUDJNV2JQVDl2UTZBQV9DVm5WMERodFVqMzBYeDIyLVF6WTBNZG1XSG1CclU4MFY3RWE4UDFDN0NB?oc=5>

### Why Taiwan Semiconductor Manufacturing (TSM) Stock Is Down Today
- Summary: TSM stock fell today due to market factors.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFNTYWtyXzBqdG11SHkyYnVCbWU1REQzZVJEcGlYNEJJVzZHZUwtR2lvV255cVZBR0lQdVVWUlh1a3lrRFZkVzVpdEpOSUFyUDVSMGlXRE01dUNFZUdDSVBVbHFyXzduZEV2RUhCRGYtbDZGVlI4VTVULUxPUVRaMi1YRzMxMmV4OHp4SHZmTUpEcnVGNGIyLUFGdjF1VnEwRngw?oc=5>

### Citi sees 77% upside in TSMC after Arizona milestone
- Summary: Citi upgraded TSMC’s upside after a milestone in Arizona, indicating positive analyst outlook.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNWXg4WS1UZDNuTTJUcDh2eEdnT004MzFULXdJMWZIVWpWbFpwaXJRTnVMRWhnbWt4cnZwS19ON2pxZHExQUp5elBxMzhoa25sZEdBQXdBU01MWW1mTVV5WWQwbjNqWWY3WjRfdDJmby04SmdlaDlINTFLYzVmeFN3WWhBS3BTTTgxMEVIMHIxOEdrTXdFV3lwbXJn?oc=5>

### Taiwan Semiconductor Manufacturing (NYSE:TSM) Puts 1,536 Core HPC Chip Into Production
- Summary: TSM launches a 1,536-core HPC chip, expanding its high-performance computing portfolio.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPRDh1RW1hQklRV0E5RDl3QTZELXpqSFNHUml1bGRtaGpkenFSNEtHaUdPc2hoY3VYUTBOWkNxNi1Xb3U0YnRkVEdGQVdLOUNncWtMQm9OaDNKeXBreS1TVmFJemNGcmVDQ1Q3SU94T191bGgwbUtBQU1TU2MtSnRtUUxOdHhsdVA4ZDdxZDVrUFlfRm5WQ3NnaGY1Z25STkZXQXFfTW9vNA?oc=5>

## RISKS

### Taiwan Semiconductor Short Interest Rises After Q3 Results
- Summary: Short interest in TSM rises post-Q3, indicating potential downside pressure.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNLUxoTjlWTFgwWGhleVdUMVV6aDVRNXNyVTk0N0d5RjZwU2tFMjdzUDJKX1dLZmhiMjlWbG1ORF9FNDYtWlBRVEUwUHhlZ2tFeG12eEtXdnhreEVzY2JKTnAwSHJxQWRVRzZiMVJBM0FoVmlQN0dHelppNnRnWGRjQnN4SGQ4QlNJME1jU0hhN0hDenVHa0xSTVJMaFRTWmJtWE1MZmR3U1QtR1BWVmR3OWRSUEY3bllvb0diSnBsMkNSZw?oc=5>

### SpaceX Gets a Gift as TSMC Takes Swipe at Equipment Suppliers
- Summary: TSMC’s aggressive stance toward equipment suppliers could strain supply chain relationships.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxPcTNXeXlmV2hVRUxOaEhqY18yZXRVTjZLYnpaN2t2dDNOd2hCOTB0QjZaMjFuMHc4MVJMa1o2NHdjSHlKdUtNSFZaVUxpME8wYVZpZ3VPX3dBalMxQ1doQW04eFl0N2xWOWlGR1lJZkx0eGZGamwxem1aQjBDdjVOZ3N4a18?oc=5>

### TSMC: What A 50% Nvidia Cut Would Really Do To The Stock (NYSE:TSM)
- Summary: Analysis of a hypothetical 50% reduction in Nvidia orders and its potential negative impact on TSMC's revenue.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPY3NHNGZrbm1BVkxsVEVpcHZMeWZRa0hiMUs3dWVXUWdnSzNmX3pRMHVPX3ZieWxRYXpLMTduR0ttSmlEVFFnZzJYOGFNUGgtR3JlU1VwZ3h6XzNOSWdGMDJHSHgtX2U0a0pyaDdhT280N3Rob044NmFjR3pLNmZ5d3hQN1BxY1NqX2wwZDFsOExNRExMOUU2VzQwT3BfQjNDM3prbnRR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **21.01** | **62.28** | **2.93** | **50.90** | **1,681,765,826,560.00 USD** | **5.99** |
| UMC | 12.21 | 2.25 | -0.33 | 25.60 | 32,822,554,624.00 USD | 66.12 |
| GFS | 103.86 | 1.70 | 9.73 | 12.50 | 20,263,262,208.00 USD | -9.71 |
| INTC | N/A | 2.46 | 15.47 | 20.90 | 283,183,185,920.00 USD | 30.65 |

Peers fetched as_of: 2026-12-10; TSM reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMilAFBVV95cUxQZ3BXVmFXWEdvM1ZWUVBFYXkzODZmY1pKTVZLaFBGenE2X0FOM05OYUFLWlJwVnpnU2hjenQ5QTRsdGlaSDR5TUxyWjR0c2ZEdE1zN0V5NXJiQ2tGMEltaFdsR2xFcHUtXzdRZ1JqMW92Q0MxZDl1T21MRURLZ0RtdW9WbXpjMm5RNEgtWnNIZ290UUpQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNYXp0T2JBbHZhdzhaYWcyXzRILVJEdGQ3LW1DWDJ3ZUs5OHZlN0VoQVBQamdMc3MxS3lDREZsdWZPYU81T051NnFQVEF0X0QwOHFLNlFQRVZjWHNEdUN0X1lzd3NQbkJUZW9GYXlLLWNMam0xeDFKSVlqWjJ0RVBaRHIwUWlRVjVQaW9iVXFuLWVta19EZVJiTUNR?oc=5
- https://news.google.com/rss/articles/CBMicEFVX3lxTE5aUTdQb044OFFuZ25FZHVUYWhUUUR6a0Z2NUhnV2Q1ZWpxQmM0cHJQbEVya1BiN1VFQTZwVGEycGJWN3RsQWtJNEdEekpzdEMyUE8yT1MxUk9WY29EeVZwR3JsRzZzd3lIdGVMbDYwenXSAXZBVV95cUxNSUhydXlMTFlreXNKM3JaaXlTZ1V4dE91dGJkQXMydXFkVUVic19TYVpzbXd4VDRRRGZqWFZNR19oX0kxYnVsYk44LU9lbDNPNkZFTms3QUcwdWp5MDQyZUxwY3BlSzJ0R0NlVXlnY1R5MU5uWGVn?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQdWRBakl6TTlFQWlKcWh3b2U0WGhDZFNZSDB4cGZ5c3VzMHZrYzVZVHRzTTdvaGYxNS1JNkNvXzdlSFk1YWkyN1VKbmxxLU9vaVN0NGJZc3Y0VzJuZkdkVm1QVU9QNmVDb0tSSmE1QVl4Z2gzZEFRU1FZY3htMnlDSXFlUmYtM1R1TzVnQzdhT2xaRVJYUTY2Zm5Jc3VRcWJicVp4b1lnWk9xaE1X?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxNbGRzNkQ1RUNUckdrUW43cnFvWExSd2ZWa3gtbkR5SFFIWlBOT21BMVRiVXF3azZBNFhMMGhJS3ZKdkF5bzlsd1RfNjliWWh4bUV6dk9tbEVBME9EM200aXE5NEFDOWp3NWU2S0RvajN3OEpmWVltdmhBT3RJdV9xLWxhTkgxdzNrMXlGS3RzaWwtMGlBbTkzNlNISU5McmhGajhuOHlQb0NMMXR5Nl9kWjlBejU2SVAyX1hJalo1dTc2SzR3NmRsc3NoU0RqcWduMlNwdy1EdWRDSWc?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPbDJBN203Z2RMUUZmREZQX3ZmYUNRUS1scFdqdW81MmwxMlBDczRLSTVoZVRWTlZGYUxENjNRRkpYMjNKa2M1MUZLdU9jMGtoaVVibm5lZGdlUXZzWjMySG1DclBoeTdOVnMwRWdHbS1IeU5qR05haTlWQk5rdFhZdXBHb0kwWU9kdFI2cUVVUXBSd3duZFhaTnVIWXY4TTk2TlFySlhYWjhibElCeDItY1B0bF9IVWpqdVV6Q1Q4bE9zN1R3cEY1LTZXeXBVaG9RejdvcjN5cXZFUWxlTDhYUjFxR1NKQnh5WVZTYQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPcHdILWZITG1IUXdPcXlDXzlTc3FzRktIV1ZCU2xCYnlwR1dSN3V4MkVOd1U4dld6Q0lyWnZxRVE5MHd4MjA3SWtKM29Da0N5T1gyQVBYMmk0OUlkRElVYUppeFlOSG9GZEFGMlRVUFQ0T24xTzd1WEFrUHNZeWNlLTNRZHNFekJQVjdpQWRtbGxZRjU1b2NjOGx2VlBnX1BmQlljNF9GRFB5Y1NwQkJ1STd5M0V4VGsxUXlj?oc=5
- https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4WTI2Z2NnRWxSVTQ1ZFNoVTFIbGJLNmwtME9EZ2VjbExCOFYxMklBREJiejIzUVdwUlg1OTNWZy1odWh3ZXgyV2pYbEZtZw?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQSENia0NFTEQ3VEhLLVFXQVV1NkhrU1hSR3ZlYzQydXJ5cXYzVFc3QzlQZ0t2dUFTdENXbWV0N0FwRmE0SlZUS3ItSVM0emF0ZjUwcFNRRkhjeG9MZndmWjhKXzEwaXRSeTdxdkR3YVlNNXJuYmt5bGxVUHBYZTNPbGhTUDJNV2JQVDl2UTZBQV9DVm5WMERodFVqMzBYeDIyLVF6WTBNZG1XSG1CclU4MFY3RWE4UDFDN0NB?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFNTYWtyXzBqdG11SHkyYnVCbWU1REQzZVJEcGlYNEJJVzZHZUwtR2lvV255cVZBR0lQdVVWUlh1a3lrRFZkVzVpdEpOSUFyUDVSMGlXRE01dUNFZUdDSVBVbHFyXzduZEV2RUhCRGYtbDZGVlI4VTVULUxPUVRaMi1YRzMxMmV4OHp4SHZmTUpEcnVGNGIyLUFGdjF1VnEwRngw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNWXg4WS1UZDNuTTJUcDh2eEdnT004MzFULXdJMWZIVWpWbFpwaXJRTnVMRWhnbWt4cnZwS19ON2pxZHExQUp5elBxMzhoa25sZEdBQXdBU01MWW1mTVV5WWQwbjNqWWY3WjRfdDJmby04SmdlaDlINTFLYzVmeFN3WWhBS3BTTTgxMEVIMHIxOEdrTXdFV3lwbXJn?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPRDh1RW1hQklRV0E5RDl3QTZELXpqSFNHUml1bGRtaGpkenFSNEtHaUdPc2hoY3VYUTBOWkNxNi1Xb3U0YnRkVEdGQVdLOUNncWtMQm9OaDNKeXBreS1TVmFJemNGcmVDQ1Q3SU94T191bGgwbUtBQU1TU2MtSnRtUUxOdHhsdVA4ZDdxZDVrUFlfRm5WQ3NnaGY1Z25STkZXQXFfTW9vNA?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNLUxoTjlWTFgwWGhleVdUMVV6aDVRNXNyVTk0N0d5RjZwU2tFMjdzUDJKX1dLZmhiMjlWbG1ORF9FNDYtWlBRVEUwUHhlZ2tFeG12eEtXdnhreEVzY2JKTnAwSHJxQWRVRzZiMVJBM0FoVmlQN0dHelppNnRnWGRjQnN4SGQ4QlNJME1jU0hhN0hDenVHa0xSTVJMaFRTWmJtWE1MZmR3U1QtR1BWVmR3OWRSUEY3bllvb0diSnBsMkNSZw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxPcTNXeXlmV2hVRUxOaEhqY18yZXRVTjZLYnpaN2t2dDNOd2hCOTB0QjZaMjFuMHc4MVJMa1o2NHdjSHlKdUtNSFZaVUxpME8wYVZpZ3VPX3dBalMxQ1doQW04eFl0N2xWOWlGR1lJZkx0eGZGamwxem1aQjBDdjVOZ3N4a18?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPY3NHNGZrbm1BVkxsVEVpcHZMeWZRa0hiMUs3dWVXUWdnSzNmX3pRMHVPX3ZieWxRYXpLMTduR0ttSmlEVFFnZzJYOGFNUGgtR3JlU1VwZ3h6XzNOSWdGMDJHSHgtX2U0a0pyaDdhT280N3Rob044NmFjR3pLNmZ5d3hQN1BxY1NqX2wwZDFsOExNRExMOUU2VzQwT3BfQjNDM3prbnRR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
