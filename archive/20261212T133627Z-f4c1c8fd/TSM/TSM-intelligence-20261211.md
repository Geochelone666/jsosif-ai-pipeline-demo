# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:39:43.211485+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 7, 'ai': 8, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 330.9700 |
| Return 1D (%) | 2.0693 |
| Return 1W (%) | -7.3685 |
| Return 1M (%) | -19.6805 |
| Return YTD (%) | 10.1093 |
| Return 1Y (%) | 9.7626 |
| Annualized volatility (%) | 46.8691 |
| Beta vs SPY | 2.3387 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.4328 |
| Downside deviation (rf=0, %) | 32.4853 |
| Sortino (rf=0) | 0.6244 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7685 |
| Tracking error vs SPY (%) | 36.3930 |
| P/E (trailing) | 21.45 |
| P/B | 63.57 |
| EV/EBITDA | 2.93 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.13 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 395.9027 |
| Close vs MA50 (%) | -16.4012 |
| MA200 | 400.1112 |
| Close vs MA200 (%) | -17.2805 |
| RSI (14, Wilder) | 39.5566 |
| MACD (12,26) | -16.0452 |
| MACD signal (9) | -14.9995 |
| MACD histogram | -1.0457 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 330.9700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.0693 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.3685 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -19.6805 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.1093 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 9.7626 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.8691 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.4853 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6244 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7685 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.3930 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3387 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4328 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.1348 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.4498 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.5566 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.0457 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.4012 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -17.2805 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC's November revenue jumps 63.5% y/y on AI demand
- Summary: TSMC's November revenue jumps 63.5% y/y on AI demand
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPLW9SaTlucmtqb203V0lfXzJDXzRPVVR0bTVpZHBzcUl3ZVNfZHFjQkF2a2Y0MjVzUHZubUNBb2RwYUVadnJ3eTNEQmt6RWMweFI2TTNRLTM1UHNCRFVpcGp5eWRWcUZTZUQ1bkg0am5VWWk0LUpBcTRXWThXYmdCeTgyMjhnaVBTWmJNRklGUXN3RDdYYTZKcw?oc=5>

### TSMC November Sales Jumps 64%, But Stock Keeps Sliding
- Summary: TSMC November Sales Jumps 64%, But Stock Keeps Sliding
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNdjd2OWw0dDBkVkNQbEtTX2JrSXVVMjhFQ1FqaldQZ2NkcHB6YmRfYy0ydHFUWFdBU0U2YllBcWI4c0ZKbkRzMmJrWGFzMlBmRTJISmU4eFFkcUtvOWJRNTlUMW5ZZlQzbndfUm95dGlpNWFsMWVzSmJoMVh1Y0Vyd1RaaGVyWWFfbHJYQm8wUFZCNUN2U1NaQg?oc=5>

### Wedbush Has a Strong Message for TSMC Stock Fans
- Summary: Wedbush analyst highlights TSMC’s strengths and growth prospects, encouraging investors to consider the stock.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNanF4ZkxzRkR4SlF3QXA0dWtEWTJjRmZ1S3dyc3lLaEVpSFd6d3RBWHE2dE9nc01GN2p2Vjg1VURuZ3JuaUJSaHZ4Z2lLTkFaNEFneHpDRDRhZXZiQUxaM3ZOZFpINzBSSndEdk8zdFRuZEVRbHdEOXNVQl9YcTg3MnBrWHpZd0FkY1QwTThEMm9McDhDcEtXdDRiRVR6NmlVOGlEX1VOSGF6anc5?oc=5>

## HEADWINDS

### TSMC Shares Fall 1.47% Premarket as November Revenue Declines - Taiwan Semiconductor (NYSE:TSM)
- Summary: TSMC Shares Fall 1.47% Premarket as November Revenue Declines - Taiwan Semiconductor (NYSE:TSM)
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQdWRBakl6TTlFQWlKcWh3b2U0WGhDZFNZSDB4cGZ5c3VzMHZrYzVZVHRzTTdvaGYxNS1JNkNvXzdlSFk1YWkyN1VKbmxxLU9vaVN0NGJZc3Y0VzJuZkdkVm1QVU9QNmVDb0tSSmE1QVl4Z2gzZEFRU1FZY3htMnlDSXFlUmYtM1R1TzVnQzdhT2xaRVJYUTY2Zm5Jc3VRcWJicVp4b1lnWk9xaE1X?oc=5>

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

### Taiwan Semiconductor Manufacturing (TSM) is One of the Most Interesting Trillion Dollar Picks
- Summary: Analyst endorses TSM as a top trillion-dollar pick.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPb3FKVmxlXzRHZHNOVFFsaUJ1SFVjY0VNdnc5a0llY0djMEZBSjFzSXF5SVctREl6Qi1OQ2o5bmNCUkdPLVdLRUlVdHpoQU1sSXg0VjJUalBkYlNjTWttRTFtcFU3YU9WR1lGeXNMeG0ybTB0OHZTMG5vcEl0Z28xS3B4bWVIZjgwSTVlYlNTVkxPNXpkMERPcUVUbmJtUlpBQ3VHcmlISEZtcW8?oc=5>

### TSMC just sent a loud message about AI chip demand
- Summary: TSMC signals strong AI chip demand, boosting outlook.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNVUZ6WnhZT1hFWkR6N0pMTThQUERlaEk5WWFDWkV1WUozM0pOTGM4dnhKb0loYm5McFhrMWlIVlZrOERTX2p4OXNEQzJBMmFVOUlrU0xuUGFydW5YVEtxUzFUYUNSeXFEc2pxZEF1MDFRLWZlTXA1dXk1clF2aDhROUpzeXpCLVh4NktDeHBmcXc0eFYxaGFZTg?oc=5>

### Taiwan Semiconductor's November sales show AI spending continues, Wedbush says (TSM:NYSE)
- Summary: TSM's November sales rise, driven by AI demand, per Wedbush analysis.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNOXg0SVo5UEVtQWpYM3IxSXJLUGJoWXRoYUotb1dGTlVjSFlQbGZ0Nm1ERS1vMzlwQm1JZWdyZGdIeEpzUW9DeWZleTI4aWMwcXpBOGtoWUF4RkRfeWZBeGZWa0YwQXQyeUZxYWZXNllEMmJ4WU1ZdVAxeE41d3BpSk9rMFo5dlVtUjlBSFJWUm1sUENYOTBSZ3pXOU9VWDFvM3VIcldkYWdlYkhVeXZLYllJcGU?oc=5>

## RISKS

### TSMC: What A 50% Nvidia Cut Would Really Do To The Stock (NYSE:TSM)
- Summary: Analysis of a hypothetical 50% reduction in Nvidia orders and its potential negative impact on TSMC's revenue.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPY3NHNGZrbm1BVkxsVEVpcHZMeWZRa0hiMUs3dWVXUWdnSzNmX3pRMHVPX3ZieWxRYXpLMTduR0ttSmlEVFFnZzJYOGFNUGgtR3JlU1VwZ3h6XzNOSWdGMDJHSHgtX2U0a0pyaDdhT280N3Rob044NmFjR3pLNmZ5d3hQN1BxY1NqX2wwZDFsOExNRExMOUU2VzQwT3BfQjNDM3prbnRR?oc=5>

### SpaceX Gets a Gift as TSMC Takes Swipe at Equipment Suppliers
- Summary: TSMC’s aggressive stance toward equipment suppliers could strain supply chain relationships.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxPcTNXeXlmV2hVRUxOaEhqY18yZXRVTjZLYnpaN2t2dDNOd2hCOTB0QjZaMjFuMHc4MVJMa1o2NHdjSHlKdUtNSFZaVUxpME8wYVZpZ3VPX3dBalMxQ1doQW04eFl0N2xWOWlGR1lJZkx0eGZGamwxem1aQjBDdjVOZ3N4a18?oc=5>

### TSMC's $64B CapEx Bet: Growth Catalyst or Margin Risk?
- Summary: TSMC’s large capital expenditure could boost future capacity but may pressure margins if demand falters.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPUnoxMnZDZWxzNm1ZdzdDMnp3dng5SFhpWUNScFVjUUFZdVB6b0k4RkxQc2RibE9fejZ4QV9lTjZ5bVpFN2FiVDh6eUlDZ1B5cGN4SFIyZnY0V1Z3Vm9kZnljTThuT25nNVlsSXVCYXpkdjNjdHlDWmRPVFd2NFFQUWo4VDRJaFBSd1E?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **21.45** | **63.57** | **2.93** | **50.90** | **1,716,567,015,424.00 USD** | **9.76** |
| UMC | 12.28 | 2.27 | -0.33 | 25.60 | 33,023,612,928.00 USD | 69.47 |
| GFS | 105.46 | 1.72 | 9.73 | 12.50 | 20,575,434,752.00 USD | -7.31 |
| INTC | N/A | 2.53 | 15.47 | 20.90 | 290,464,759,808.00 USD | 38.32 |

Peers fetched as_of: 2026-12-11; TSM reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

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

- https://news.google.com/rss/articles/CBMimAFBVV95cUxPLW9SaTlucmtqb203V0lfXzJDXzRPVVR0bTVpZHBzcUl3ZVNfZHFjQkF2a2Y0MjVzUHZubUNBb2RwYUVadnJ3eTNEQmt6RWMweFI2TTNRLTM1UHNCRFVpcGp5eWRWcUZTZUQ1bkg0am5VWWk0LUpBcTRXWThXYmdCeTgyMjhnaVBTWmJNRklGUXN3RDdYYTZKcw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNdjd2OWw0dDBkVkNQbEtTX2JrSXVVMjhFQ1FqaldQZ2NkcHB6YmRfYy0ydHFUWFdBU0U2YllBcWI4c0ZKbkRzMmJrWGFzMlBmRTJISmU4eFFkcUtvOWJRNTlUMW5ZZlQzbndfUm95dGlpNWFsMWVzSmJoMVh1Y0Vyd1RaaGVyWWFfbHJYQm8wUFZCNUN2U1NaQg?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNanF4ZkxzRkR4SlF3QXA0dWtEWTJjRmZ1S3dyc3lLaEVpSFd6d3RBWHE2dE9nc01GN2p2Vjg1VURuZ3JuaUJSaHZ4Z2lLTkFaNEFneHpDRDRhZXZiQUxaM3ZOZFpINzBSSndEdk8zdFRuZEVRbHdEOXNVQl9YcTg3MnBrWHpZd0FkY1QwTThEMm9McDhDcEtXdDRiRVR6NmlVOGlEX1VOSGF6anc5?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQdWRBakl6TTlFQWlKcWh3b2U0WGhDZFNZSDB4cGZ5c3VzMHZrYzVZVHRzTTdvaGYxNS1JNkNvXzdlSFk1YWkyN1VKbmxxLU9vaVN0NGJZc3Y0VzJuZkdkVm1QVU9QNmVDb0tSSmE1QVl4Z2gzZEFRU1FZY3htMnlDSXFlUmYtM1R1TzVnQzdhT2xaRVJYUTY2Zm5Jc3VRcWJicVp4b1lnWk9xaE1X?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPbDJBN203Z2RMUUZmREZQX3ZmYUNRUS1scFdqdW81MmwxMlBDczRLSTVoZVRWTlZGYUxENjNRRkpYMjNKa2M1MUZLdU9jMGtoaVVibm5lZGdlUXZzWjMySG1DclBoeTdOVnMwRWdHbS1IeU5qR05haTlWQk5rdFhZdXBHb0kwWU9kdFI2cUVVUXBSd3duZFhaTnVIWXY4TTk2TlFySlhYWjhibElCeDItY1B0bF9IVWpqdVV6Q1Q4bE9zN1R3cEY1LTZXeXBVaG9RejdvcjN5cXZFUWxlTDhYUjFxR1NKQnh5WVZTYQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPcHdILWZITG1IUXdPcXlDXzlTc3FzRktIV1ZCU2xCYnlwR1dSN3V4MkVOd1U4dld6Q0lyWnZxRVE5MHd4MjA3SWtKM29Da0N5T1gyQVBYMmk0OUlkRElVYUppeFlOSG9GZEFGMlRVUFQ0T24xTzd1WEFrUHNZeWNlLTNRZHNFekJQVjdpQWRtbGxZRjU1b2NjOGx2VlBnX1BmQlljNF9GRFB5Y1NwQkJ1STd5M0V4VGsxUXlj?oc=5
- https://news.google.com/rss/articles/CBMiTkFVX3lxTFB4WTI2Z2NnRWxSVTQ1ZFNoVTFIbGJLNmwtME9EZ2VjbExCOFYxMklBREJiejIzUVdwUlg1OTNWZy1odWh3ZXgyV2pYbEZtZw?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQSENia0NFTEQ3VEhLLVFXQVV1NkhrU1hSR3ZlYzQydXJ5cXYzVFc3QzlQZ0t2dUFTdENXbWV0N0FwRmE0SlZUS3ItSVM0emF0ZjUwcFNRRkhjeG9MZndmWjhKXzEwaXRSeTdxdkR3YVlNNXJuYmt5bGxVUHBYZTNPbGhTUDJNV2JQVDl2UTZBQV9DVm5WMERodFVqMzBYeDIyLVF6WTBNZG1XSG1CclU4MFY3RWE4UDFDN0NB?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPb3FKVmxlXzRHZHNOVFFsaUJ1SFVjY0VNdnc5a0llY0djMEZBSjFzSXF5SVctREl6Qi1OQ2o5bmNCUkdPLVdLRUlVdHpoQU1sSXg0VjJUalBkYlNjTWttRTFtcFU3YU9WR1lGeXNMeG0ybTB0OHZTMG5vcEl0Z28xS3B4bWVIZjgwSTVlYlNTVkxPNXpkMERPcUVUbmJtUlpBQ3VHcmlISEZtcW8?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNVUZ6WnhZT1hFWkR6N0pMTThQUERlaEk5WWFDWkV1WUozM0pOTGM4dnhKb0loYm5McFhrMWlIVlZrOERTX2p4OXNEQzJBMmFVOUlrU0xuUGFydW5YVEtxUzFUYUNSeXFEc2pxZEF1MDFRLWZlTXA1dXk1clF2aDhROUpzeXpCLVh4NktDeHBmcXc0eFYxaGFZTg?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNOXg0SVo5UEVtQWpYM3IxSXJLUGJoWXRoYUotb1dGTlVjSFlQbGZ0Nm1ERS1vMzlwQm1JZWdyZGdIeEpzUW9DeWZleTI4aWMwcXpBOGtoWUF4RkRfeWZBeGZWa0YwQXQyeUZxYWZXNllEMmJ4WU1ZdVAxeE41d3BpSk9rMFo5dlVtUjlBSFJWUm1sUENYOTBSZ3pXOU9VWDFvM3VIcldkYWdlYkhVeXZLYllJcGU?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPY3NHNGZrbm1BVkxsVEVpcHZMeWZRa0hiMUs3dWVXUWdnSzNmX3pRMHVPX3ZieWxRYXpLMTduR0ttSmlEVFFnZzJYOGFNUGgtR3JlU1VwZ3h6XzNOSWdGMDJHSHgtX2U0a0pyaDdhT280N3Rob044NmFjR3pLNmZ5d3hQN1BxY1NqX2wwZDFsOExNRExMOUU2VzQwT3BfQjNDM3prbnRR?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxPcTNXeXlmV2hVRUxOaEhqY18yZXRVTjZLYnpaN2t2dDNOd2hCOTB0QjZaMjFuMHc4MVJMa1o2NHdjSHlKdUtNSFZaVUxpME8wYVZpZ3VPX3dBalMxQ1doQW04eFl0N2xWOWlGR1lJZkx0eGZGamwxem1aQjBDdjVOZ3N4a18?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPUnoxMnZDZWxzNm1ZdzdDMnp3dng5SFhpWUNScFVjUUFZdVB6b0k4RkxQc2RibE9fejZ4QV9lTjZ5bVpFN2FiVDh6eUlDZ1B5cGN4SFIyZnY0V1Z3Vm9kZnljTThuT25nNVlsSXVCYXpkdjNjdHlDWmRPVFd2NFFQUWo4VDRJaFBSd1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
