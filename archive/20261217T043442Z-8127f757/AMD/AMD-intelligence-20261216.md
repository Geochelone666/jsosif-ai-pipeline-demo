# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:43:36.860238+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 11, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 4}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 39.13%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 454.4500 |
| Return 1D (%) | 9.2980 |
| Return 1W (%) | 3.7913 |
| Return 1M (%) | -9.8814 |
| Return YTD (%) | 112.2012 |
| Return 1Y (%) | 117.2635 |
| Annualized volatility (%) | 77.6654 |
| Beta vs SPY | 3.2960 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.3923 |
| Downside deviation (rf=0, %) | 51.3592 |
| Sortino (rf=0) | 2.1054 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6575 |
| Tracking error vs SPY (%) | 68.4813 |
| P/E (trailing) | 97.10 |
| P/B | 10.90 |
| EV/EBITDA | 66.30 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 25.81 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.98 |
| MA50 | 498.9626 |
| Close vs MA50 (%) | -8.9210 |
| MA200 | 449.2548 |
| Close vs MA200 (%) | 1.1564 |
| RSI (14, Wilder) | 49.6193 |
| MACD (12,26) | -20.4864 |
| MACD signal (9) | -22.8369 |
| MACD histogram | 2.3506 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 454.4500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 9.2980 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7913 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -9.8814 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 112.2012 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 117.2635 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 77.6654 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.3592 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1054 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6575 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.4813 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2960 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3923 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.8120 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9782 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 97.1047 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.6193 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.3506 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.9210 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.1564 -> Slightly above the moving-average trend level.

## TAILWINDS

### AMD Stock Rallies Over 6% Amid Hyperloom Expansion
- Summary: AMD Stock Rallies Over 6% Amid Hyperloom Expansion
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQUThBdk5qRHZsSmdfWGQ2dV9BY0NkYUtkTlBzZ3VsYklUVWxDRWRLZXNnQTZVMmR4NUN4alFuX2NqQVhrR0FOTHZFQzBtaUpXcGt0RE43a0tmZG0xMVU4cTJzeFFXdHdiOFNpNjlyLWRDNm83WnVuOXEzdXFJS2RnejlWdW85UGNaLVFfWmhkc1JjaExXQUJvR1BseV9WVjJySVE4OVBZMGIyOGlt?oc=5>

### AMD Rises 4% as China Says Trump Is “Willing to Export More Chips to China”
- Summary: AMD Rises 4% as China Says Trump Is “Willing to Export More Chips to China”
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNX1pwQnluS2JJNFIxMDZLV1ZhRFhubTVFa1c0aVZGYU1iRVZZOElJNWxqVVZ1bVJJQUNWN0ZJcE1nWGRKTmZycDlxQTNBV1R3UFVIQWFET1JNeFNQeDRLVXdTTjNTNmtuUmZxN29rLXBWTDJXVzNaekk3Q1RxdGcwN3dGYmxhTkF0N3Rkb1R2NXA?oc=5>

### Advanced Micro Devices (AMD) Pushes Brain Interface Hardware And Joins AI Rules Fight
- Summary: AMD's expansion into brain interface tech and AI regulation.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPSmlNcWtKalFGdGdtQ2hWMDlxaUZIS2VSZDlPYkE2el9vcUxGY0FleS1HYTBYdWRaYkRMbDkyaVFfMXJjZEkxYUZqQWpadWhkdk9neHVkT3Z5ZGhwemJUMHRxU1pISEZaZUtleWRmT3A1ZXAtbnRaYzlkZ3FHSEltSFc4al90VmFXWUdmNWlWZDRCWlRqR1dtajQ4T1ljdw?oc=5>

### Prediction: This Will Be AMD's Stock Price by the End of 2027
- Summary: Speculative forecast of AMD's future stock price.
- Date: 2026-12-11 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZkpBeEdnWV94eTRKZGo4eXNGaERNdkFNT1MyUWNMVk0zOXpIMVRESXlKVFBVdnVqV0ZnS0VKRTFoUEcyTEhGYThQQmxfTFNGOExuZ2RNM2JuSzkwRjA1QVpkUnBhbTZsX3lPUS1RNkRlSHVYUmcxd195NTA2NlYzR09B?oc=5>

### AMD Rises 103% in a Year: Should You Buy, Sell or Hold the Stock?
- Summary: Review of AMD's recent performance and investment advice.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNbUpmQlJfY0IxbFl2Wkp0RXlIdHJWWFFyX3l4VFdkZ2hoU3hSb1ZOMkI1dkVXUm5RaXNBXzZMbE5SSlk1Rmx2WU9kZS1OLW42WnZFT3ZVVDFYcXVJRkpkVjVxMWoyemZQaWFKR2VqTXpHU0dhM2d1MGpRdUsxTVNoVkw4VmZfbHh0U3lSVQ?oc=5>

### Advanced Micro Devices (AMD): Why BofA Kept Its Buy After a Cut
- Summary: BofA maintained a buy rating on AMD after a downgrade, citing strong fundamentals and growth prospects.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOdGhoaXFFOEZ5QjlBdWpNMmVPUjMwX1prQ1NoZGJyMjdVT1hNVlBDYmxKamQtSVpsMXY0ekgxVHZPVDBZU3R4eWprdUJNSndUSkpZUWkxdWZ3OEhVT2hBbEJ2NTE0YTB4UFB1R3RKRWp1YWpIZlhzRW1YTUlIWkY2aXBaVXJQUk5JX2hmeGtGc0VxYVQ1Uk9CQy1PSQ?oc=5>

## HEADWINDS

### What's Going On With AMD Stock Monday?
- Summary: Market commentary indicates potential volatility for AMD shares.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQWlhLWERHcWdiRndPY1c5QUJEUmFNZXhUYmhQemU5S0RONHJZbWVsb2VCMFZVeFl4TzVrMWxibHZzU21XTEowUVlhTEtycHJqc3ZkUG9iTGpQSlVuODVXUW5lOXowYWJDakdYUVFqUFoyTkV2WnVwRDdfTGR1Z1dfbmJGemNMMFZ6MzVGb2pJUnRJMmZEX1BN?oc=5>

## CATALYSTS

### NVDA, AVGO, MU, AMD Jump Overnight: China Reportedly Says Trump Is Open To More Chip Exports — Nvidia Misses BofA’s Top 5 For 2027
- Summary: AMD shares surged overnight amid positive market sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQTnNkVGpmZUhmNEpBNFluZC1DdUx3MjRHR3doYjdDX1g1dEc5NDR5R3l3alpPek5VbWJBNUZvN3M1MzlsOHd3QWtreVJ5UHBBN0ZNa2k2a1NLV3haWHdtMVBETmtqSFFDQlFOaHEwRFRzOUNHY0d1ZEpsZTI4LWZmVEhZNFJOdDhuaUw0Nl9Ydw?oc=5>

### Why Advanced Micro Devices Stock Is Up Today
- Summary: AMD stock rose today, reflecting favorable market conditions.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQS3Y1b2FuYThDenRPUnlBSU52RWNNRktOdTJHWi1GMktWcjhZaUtKNDA4WkhzR0pGYWthZC1vSnlocHJ5OEJNcjVUc1dzZVpVaXZYQ2FJbVk1Q25XaXg3MHllcXlMT2ZkNEMtQ3R5aG45NEdMQnNwcFR3TTZ4bVhseXI5dWZNUk1oYVRmSE9rTUN4cTlUQjhTYzV3d0wyZw?oc=5>

### Advanced Micro Devices (NASDAQ:AMD) Shares Gap Up - Should You Buy?
- Summary: AMD shares opened higher, indicating a bullish start.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOS3k4dzRac05vQWh6eVl6ZkZfLTdZbjhUVFQwbnlvVG14Y3ZnaXpSdWFFbXA0a3BRQVotZVRUYXV4cFFNelJkb1UyZm5yUC1ZUXlLOG1Ma2J2d1MxR3pqUE8zcklXZTRIUWowR3M1LUdsVnBQYVVIODZTQUNsRU54U3l0aWVtdklxRlFsUFNaamFmMGhqUFQ0czlXdzhOSG9LUzVMckxraHFEOEl3TVFLeVdIcUc0V1FzTEFOYnBNMA?oc=5>

### Why is Advanced Micro Devices stock surging today?
- Summary: Investors are reacting to recent positive market sentiment and potential earnings expectations for AMD.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPeDZEVm5RRHpfMnBfQVEwcHFjcGkwYm1mYU9TWlRsUFpPOVpSbll0R081OHNxbXJRdzhKeXdhSmp1THMxQlpNdDJ1dHlZSVdnYkN2NFZYWjVad2ZVNXhfRGpObnRBczFqdm5nUnU4VWtiMUtJX2dsSl9vUG5Hd2hycVE4bGtFNUlJQ3FObmFpMWU5TjVhaWgxZ3EyN0p0TmJJdUdyXzN3elVrUlVuUnVzQw?oc=5>

## RISKS

### Broadcom CEO Hock Tan Just Shared Bad News for Nvidia and AMD Shareholders
- Summary: Statement may negatively affect AMD shareholders.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPWS1IdVUwaExTbUNmdEJwZkVZWkFhZnBRNGJ4T1hXR3hYSWRZR0g5Smc0MVdFb0pzX05VbkVFM256M0tNZkk5Nk5fX09CMHpOUlY5Si1CRDVEeXBtQ1N5MVlDUzBMYk9KUFJaZHFYWWM0aWFKc3lOSm03M1QwQ2FsTzVlMmNVVE9adkI3R3NYSE5yNzktcmg1UXJRUU1xREo2bm5yaVpubFVNaTVDS0xCd29mUG81SVFK?oc=5>

### No Nvidia Chip Renter Should “Trade at Valuations Higher Than Nvidia,” Says Jim Chanos. A Warning for AMD and Broadcom
- Summary: Analyst warns against high valuations for AMD.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPT09XZjZDTUZjU2hreGstWUI3bER6SG9hTnFRdUFOMmM1Qy1UWnYyQ0RiUl9FUHFiSUNtVldTWTZKNGo2VDFOWUlvM00waEtoSGMtT3dpOGFiaXRjWnlNVEFkUXRPMUtvdlFUM1RtTUVnWnFhRy1Jc3lrNjhwbHR2Y0pCMWdicE0wOHFsbWEzLV9NakJIUkxTbWJrY2FNT0Zhd25VSVhrSXFncnI5V1lSYkNmTEhjQlR2M1ZlQ0lqOWlGS05GUTlLcXM2RDY5U3M2ZUpfYThIdw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **97.10** | **10.90** | **66.30** | **44.70** | **752,144,613,376.00 USD** | **117.26** |
| NVDA | 13.28 | 11.12 | 12.01 | 103.20 | 2,958,719,975,424.00 USD | -30.36 |
| INTC | N/A | 2.48 | 15.57 | 20.90 | 285,149,757,440.00 USD | 43.80 |
| AVGO | 38.53 | 15.32 | 27.43 | 96.70 | 1,721,752,879,104.00 USD | 6.46 |

Peers fetched as_of: 2026-12-16; AMD reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirAFBVV95cUxQUThBdk5qRHZsSmdfWGQ2dV9BY0NkYUtkTlBzZ3VsYklUVWxDRWRLZXNnQTZVMmR4NUN4alFuX2NqQVhrR0FOTHZFQzBtaUpXcGt0RE43a0tmZG0xMVU4cTJzeFFXdHdiOFNpNjlyLWRDNm83WnVuOXEzdXFJS2RnejlWdW85UGNaLVFfWmhkc1JjaExXQUJvR1BseV9WVjJySVE4OVBZMGIyOGlt?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNX1pwQnluS2JJNFIxMDZLV1ZhRFhubTVFa1c0aVZGYU1iRVZZOElJNWxqVVZ1bVJJQUNWN0ZJcE1nWGRKTmZycDlxQTNBV1R3UFVIQWFET1JNeFNQeDRLVXdTTjNTNmtuUmZxN29rLXBWTDJXVzNaekk3Q1RxdGcwN3dGYmxhTkF0N3Rkb1R2NXA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPSmlNcWtKalFGdGdtQ2hWMDlxaUZIS2VSZDlPYkE2el9vcUxGY0FleS1HYTBYdWRaYkRMbDkyaVFfMXJjZEkxYUZqQWpadWhkdk9neHVkT3Z5ZGhwemJUMHRxU1pISEZaZUtleWRmT3A1ZXAtbnRaYzlkZ3FHSEltSFc4al90VmFXWUdmNWlWZDRCWlRqR1dtajQ4T1ljdw?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZkpBeEdnWV94eTRKZGo4eXNGaERNdkFNT1MyUWNMVk0zOXpIMVRESXlKVFBVdnVqV0ZnS0VKRTFoUEcyTEhGYThQQmxfTFNGOExuZ2RNM2JuSzkwRjA1QVpkUnBhbTZsX3lPUS1RNkRlSHVYUmcxd195NTA2NlYzR09B?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNbUpmQlJfY0IxbFl2Wkp0RXlIdHJWWFFyX3l4VFdkZ2hoU3hSb1ZOMkI1dkVXUm5RaXNBXzZMbE5SSlk1Rmx2WU9kZS1OLW42WnZFT3ZVVDFYcXVJRkpkVjVxMWoyemZQaWFKR2VqTXpHU0dhM2d1MGpRdUsxTVNoVkw4VmZfbHh0U3lSVQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOdGhoaXFFOEZ5QjlBdWpNMmVPUjMwX1prQ1NoZGJyMjdVT1hNVlBDYmxKamQtSVpsMXY0ekgxVHZPVDBZU3R4eWprdUJNSndUSkpZUWkxdWZ3OEhVT2hBbEJ2NTE0YTB4UFB1R3RKRWp1YWpIZlhzRW1YTUlIWkY2aXBaVXJQUk5JX2hmeGtGc0VxYVQ1Uk9CQy1PSQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQWlhLWERHcWdiRndPY1c5QUJEUmFNZXhUYmhQemU5S0RONHJZbWVsb2VCMFZVeFl4TzVrMWxibHZzU21XTEowUVlhTEtycHJqc3ZkUG9iTGpQSlVuODVXUW5lOXowYWJDakdYUVFqUFoyTkV2WnVwRDdfTGR1Z1dfbmJGemNMMFZ6MzVGb2pJUnRJMmZEX1BN?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQTnNkVGpmZUhmNEpBNFluZC1DdUx3MjRHR3doYjdDX1g1dEc5NDR5R3l3alpPek5VbWJBNUZvN3M1MzlsOHd3QWtreVJ5UHBBN0ZNa2k2a1NLV3haWHdtMVBETmtqSFFDQlFOaHEwRFRzOUNHY0d1ZEpsZTI4LWZmVEhZNFJOdDhuaUw0Nl9Ydw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQS3Y1b2FuYThDenRPUnlBSU52RWNNRktOdTJHWi1GMktWcjhZaUtKNDA4WkhzR0pGYWthZC1vSnlocHJ5OEJNcjVUc1dzZVpVaXZYQ2FJbVk1Q25XaXg3MHllcXlMT2ZkNEMtQ3R5aG45NEdMQnNwcFR3TTZ4bVhseXI5dWZNUk1oYVRmSE9rTUN4cTlUQjhTYzV3d0wyZw?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOS3k4dzRac05vQWh6eVl6ZkZfLTdZbjhUVFQwbnlvVG14Y3ZnaXpSdWFFbXA0a3BRQVotZVRUYXV4cFFNelJkb1UyZm5yUC1ZUXlLOG1Ma2J2d1MxR3pqUE8zcklXZTRIUWowR3M1LUdsVnBQYVVIODZTQUNsRU54U3l0aWVtdklxRlFsUFNaamFmMGhqUFQ0czlXdzhOSG9LUzVMckxraHFEOEl3TVFLeVdIcUc0V1FzTEFOYnBNMA?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPeDZEVm5RRHpfMnBfQVEwcHFjcGkwYm1mYU9TWlRsUFpPOVpSbll0R081OHNxbXJRdzhKeXdhSmp1THMxQlpNdDJ1dHlZSVdnYkN2NFZYWjVad2ZVNXhfRGpObnRBczFqdm5nUnU4VWtiMUtJX2dsSl9vUG5Hd2hycVE4bGtFNUlJQ3FObmFpMWU5TjVhaWgxZ3EyN0p0TmJJdUdyXzN3elVrUlVuUnVzQw?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPWS1IdVUwaExTbUNmdEJwZkVZWkFhZnBRNGJ4T1hXR3hYSWRZR0g5Smc0MVdFb0pzX05VbkVFM256M0tNZkk5Nk5fX09CMHpOUlY5Si1CRDVEeXBtQ1N5MVlDUzBMYk9KUFJaZHFYWWM0aWFKc3lOSm03M1QwQ2FsTzVlMmNVVE9adkI3R3NYSE5yNzktcmg1UXJRUU1xREo2bm5yaVpubFVNaTVDS0xCd29mUG81SVFK?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPT09XZjZDTUZjU2hreGstWUI3bER6SG9hTnFRdUFOMmM1Qy1UWnYyQ0RiUl9FUHFiSUNtVldTWTZKNGo2VDFOWUlvM00waEtoSGMtT3dpOGFiaXRjWnlNVEFkUXRPMUtvdlFUM1RtTUVnWnFhRy1Jc3lrNjhwbHR2Y0pCMWdicE0wOHFsbWEzLV9NakJIUkxTbWJrY2FNT0Zhd25VSVhrSXFncnI5V1lSYkNmTEhjQlR2M1ZlQ0lqOWlGS05GUTlLcXM2RDY5U3M2ZUpfYThIdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
