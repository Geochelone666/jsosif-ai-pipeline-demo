# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:27:29.620667+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 1, 'ai': 14, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 8 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-12-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 339.0900 |
| Return 1D (%) | -0.6708 |
| Return 1W (%) | -2.5911 |
| Return 1M (%) | -6.9037 |
| Return YTD (%) | 12.8107 |
| Return 1Y (%) | 12.8107 |
| Annualized volatility (%) | 47.3792 |
| Beta vs SPY | 2.2892 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.4909 |
| Downside deviation (rf=0, %) | 32.3181 |
| Sortino (rf=0) | 0.7197 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7676 |
| Tracking error vs SPY (%) | 36.6276 |
| P/E (trailing) | 21.98 |
| P/B | 65.13 |
| EV/EBITDA | 3.10 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.49 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 368.9905 |
| Close vs MA50 (%) | -8.1033 |
| MA200 | 399.8630 |
| Close vs MA200 (%) | -15.1985 |
| RSI (14, Wilder) | 43.9640 |
| MACD (12,26) | -6.4655 |
| MACD signal (9) | -8.3433 |
| MACD histogram | 1.8778 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 339.0900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6708 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.5911 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.9037 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.8107 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 12.8107 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.3792 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.3181 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7197 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7676 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.6276 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2892 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4909 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.4931 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.9760 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.9640 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.8778 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.1033 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -15.1985 -> Clearly below the moving-average trend level.

## TAILWINDS

### Cathie Wood's Flagship ARK Fund Boosted Its Taiwan Semiconductor Stake 29% in Two Weeks. The Stock Is Up 15% This Year
- Summary: Cathie Wood’s ARK Fund increased its TSM stake by 29%, reflecting confidence in the company’s growth prospects.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPWHVTNTVFaGVnRnhaU2VyNmtIVXkyMnhBWTNNOGcyWG90N2p3Y1JEczZYcmp3RVRJWElBRFI3RFFtT3JFVXlmQVZydnc1RG51NTVFMmEzaHo4dWV4QjJaUnBUY19MZWpEYzh5WEFPeGUtdFJNRWdjWWdrTlVYMUpkTXRFYjdHSDU3ZV85SVN3cWN2bHpSQ2YyeTNTOGlmQm92NUJ1WUROYXJ2MkdrYkJlN2ZGak1vYmJmZFdySFcxdDh2WmM0MkVsZUtwWGx4TTFxMFBJVXdRdVBocmtPM2pQdng0eXVGcl9jcGxBSEMyTQ?oc=5>

## HEADWINDS

### TSMC Stock Is Having Its Worst Quarter Since 2002, Worse Than 2008
- Summary: TSMC Stock Is Having Its Worst Quarter Since 2002, Worse Than 2008
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPYVlQVFBncGt4bm5IbDFSUDVKNUNHdnh5MmlkN0hSYkpabjUtYU5SeUF5NGtCcjVka3g0TzJZT0NhX2ZOdkZTaU9EYW1hTnc0eGdsd2NaMklvMHlBTDRmSVM3NEdpUUJ6XzJGVFprcm9OMi12ZlB1TkhVcEtxZjNjYVd2V2pwYS1EUFB2S2t5aUVsdlJkUmVtbjFlZlhjSWdJY1hvWk0wT09LUGZDVFE?oc=5>

## CATALYSTS

### TSMC: Upgrading To Buy After 38% P/E Compression (NYSE:TSM)
- Summary: Analyst upgrades TSMC to Buy after significant P/E compression, indicating potential upside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOcVE3Zk1Pa1BBNlpoOTJmc3BzbTZYeTdUQjk4dThub183WGllSVpaWWxaamJwX0x0SWlJam5LV0NiQmF2aEF2ejJCbDg2Tldaa0M4XzUwREthVmZVemIyaU9JUkhFOFFVcmJVaFFaVGpDZFEyZWRmVEFyOUI2ZXVwQm1ZOFVoenVmNXNBa1B1SDZOd3cya2gtaDVn?oc=5>

### Taiwan Semiconductor capex could reach $80B in 2027, Wedbush says (TSM)
- Summary: Wedbush forecasts TSM's capital expenditures to hit $80 billion by 2027, indicating strong investment in manufacturing capacity and potential growth.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOZ3B1UTRtWFVoTDhIWWdlbHdwcXE4QUR6QlBmNlJrc0RBNGVjTDRMQTA4aUZDS2h6T2RqLWh6VDhYd1gySVpmc1BTdXlRN3dNbm9lRHZPUTJWb1gyRDl4Y0xETWdLWmYwU0NaQ1NybV9oM0tHbmRRa3JrRTVJN3NLLWV3TGxIeGtENkZKNXgteGdTRHV3R0FDaHJLLWtxWDh2TGJN?oc=5>

### Advanced Micro Devices vs. Taiwan Semiconductor Manufacturing: Which Stock Is a Better Buy for 2027?
- Summary: Analyst compares AMD and TSMC for 2027 investment potential.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQT0xKVlFDVWR5UlNiTTBJamdDMkNscEprVHlaVmEzZWpNaWZGTGRFTHZKV25xSEdUUWs5SUl0YW13Q3M3al92S0l1YW1sUlNFaEZldlNsMWI4MENfeWVualdIYmdhRWtXRFBQQUpCek94Zk9MbWVyS0JuMHJzQ1ZjQW5KNHNQckJXVVJHbDZhUlpEaUl6c2tPbldMd0JjWThfRlByWEJpN0VSUkFZTHVTQkdQYUJSRzlUUTQ0UEotUkdKcXVXR0V3YUF4bjliMDZUcnJWemRmM0xEM2lma1BCQWU2NGE?oc=5>

### Should You Buy Taiwan Semiconductor Stock Before Jan. 14?
- Summary: Recommendation to purchase TSMC shares before Jan. 14.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNeHJxczZzWWJzUEp1TFZrMTNwMkZYOGJ3NGxnZVVmQ0tZMWVVbURMTGhFcGE5MlF5dU1uaUNUYzlIU3ljWWRtZ0dqMjhIblBiR1dta2ZMMFJtOEdVVEgzSFNSS2VXUnE2Z3RjdXdmU19vd0QtUEdtdHJwMDFBdm5LTDJkcDRjVDRDU2hjQXdyY3FOd3VROGEwRTlQQkxkRjAw?oc=5>

### Cathie Wood's ARK boosts TSMC stake while halving Nvidia holding
- Summary: ARK raises TSMC stake by 29% and reduces Nvidia position.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxNLWY5MWxmZ2ZIRVBDT0Fnc1p2NHJod1RSUXNZdmh2YkRNYTZjTnNtZmdKSGw1Ry14ZTJMNXh2QU5oaGZpRmV2cTdEY1JZWDlmVDNXMnEzVF9pVXZMWGRTbERLQWY2V3F6elhkelpYelpUQ1g5c25ZM3FvZWpkdFpGMzFfVGdMdmlLV3ZkTkFrLXpFTmVqT0JiRm9CWV9LUzVWWnZoU0NvUnJVUkFYM2g3a0VmOTRtM3FxcTdtZE1VU1BoeldKcTBFQXQyVDZYWWJ5?oc=5>

### Cathie Wood's ARK Raises TSMC Stake 29% While Halving Nvidia
- Summary: ARK increases TSMC stake 29% and cuts Nvidia holdings.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPZE9qRlZHQlN1YjlPX0NWeFluTjhTTVptTkhpaXB4QmZYclNrcGpCdlo1WHdUMjV4cGRKRUNYaUZmMV9hMVRwN0JYYXhER1hPOXdsSnlqd0stcnNFQU9DQ09GX1FZOGtYc19JNlBOOGNMLXhtT0NvVGU1X1k5SzgxTENpQS1WVkFPUVNyWDcwUzRCdnQzOFZpSHNzSHVLUQ?oc=5>

### Montaka Exited Taiwan Semiconductor Manufacturing Company Limited (TSM) Following Strong Gain
- Summary: Montaka sold its TSM shares after a strong gain.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOOEpKZkY2UmxTNzRpWGptdHpsOVlqcGxneWtTeHZWLVFSaTNsSXVMN3VjOEtzYXVTWG1UQl9aa2cwX2g2S0M4aVZNaGtrYVQxMFVuWTl4cDhpVFhQQld0M0c5OE40Rmk3YW9qaTNUaFdva0R3QXUyVl8yU2lrRHJzMTA1dURLVDhqM1hacXJWOEllbUxJa0R2N21BaEZFdlRYbzNfRXhZX2tpQzRKcXV0bE44VHc?oc=5>

### TSMC Reportedly Eyes Up To 10% Hike In Advanced Chip Prices, Surcharge For Extra HPC Orders
- Summary: TSMC plans a 10% price increase for advanced chips and extra HPC orders.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOWi1BNWpKWWVzdzJyWGVtMDgyZEp4MjFlT0JZWHl6MEhnNjZaYXZGSkFlT2taY3RYc2hXM0tfcWRTbzlLVVlGaDhiMVVKUE1sU1RSWUhKaWYyUzlOU0hzUXVsOFV6QWVQdGlVQUFHSlI0d1VYN1RUN1dfUDBtaXUwRERyOFBxSGZoOFNyQnF1eG1lYU0?oc=5>

## RISKS

### China Says US Chip Curbs Could Hurt Taiwan’s Chip Supply Chain — TSM, NVDA Gain Overnight In Relief Pump
- Summary: US chip curbs may damage Taiwan’s supply chain, potentially affecting TSM operations.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmdPaUZza0Q5UTI1MV90bU5DaXhxV1lVcnpUZ3EybHpwblcyMGxjQjJJMzZ0M1NvZ0owaHMtZTVkVkVCRHFaNkVpUjd5UEZjUmprME5USmVmaTZnaVNkYnRFZ3k2V2lYV0NvUmNvTTlMV0FxNk9fWmRMSjJvbmRqWjRTczd1ZndjbXJvTTJR?oc=5>

### TSMC Could Spend $85 Billion in 2027, and Chip Equipment Stocks Are Crashing Anyway
- Summary: TSMC plans $85B spend in 2027, amid falling chip equipment stocks.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxQUXZkWS1DZTdqa21JRmU1UVVWaE40YnNtcUpXRnVFQmF4MXlLSUFxdXpRcDJWcG1kRUJuQV9OcWhxcUJKQVpQdjN4RllvbnU3ZVRqQ2MzdWFGdUpGV040b3Z5Q0duYWxhUXV4eTVDOEhoQ3doemdhdVhLdU1VLVpDdmhlMnMtbnJwQzBTM3FjNjg3T2xsZUZUX1pkQWZCVW5PNjAwbENUTGE3YkxUYVloWGEwVWJGM0hpWUNWV2Vnald2ZTA?oc=5>

### TSMC: Beware The Cracks In Taiwan’s Silicon Shield (NYSE:TSM)
- Summary: TSMC warns of vulnerabilities in Taiwan’s silicon supply chain.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPX3Rsa2taazhRS3duWkdqNzlNV0c0QUdYZlRBSnE5cVBYem9aMU9hVGgwT25OVzVCVTNCclM3R0dBelVtSUxFN1BWeWNxT19lWmtJb3VHUjRnRzk0OVJaYmt5bHYwUUpUckhIX3JXQm1vSmkzbjRrZGM1Rkw3LWMydG44WFJiU1VMdWt0UEZsTncySUk?oc=5>

### Prediction: TSMC Stock Will Double on This Date
- Summary: A prediction that TSMC stock will double on a specific date.
- Date: 2026-12-31 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNazRJRVl0OG8tU2RDYzFsSUx0aG1jSUFsU3VfSHpwczNocVBvQVJ1Q2xJZFZBMzZEanpLM2g5M3hRN0YycXlNRG5uZ0tmVkg5aDVnWE9kclRMYjdIU3FVX1g2YUo5TmdpSndjVFI5NDVOR1l2R2NLdUlhaXU0R3dlcXFBTkRDdXhwNHBMbW9SZWJtZHJY?oc=5>

### Taiwan Semiconductor Stock Has Done the Same Thing Every January Since 2021. History Says What to Expect in 2027.
- Summary: Historical pattern of TSMC stock in January since 2021.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPb3VSUXpZZkVnS2Y1S0xvcUJxM2U0RGFwbi1WU0U5bmt6UDBKWTJzcnR2cXNzWVllbTBaaXQ4Y0JoOFJ4b1czVkMyMmtoc1RSMnVwWldSUmZoYXktZjZ5eWRYb055ZnQyUVpZMXdNUzFoWWhjZXFpMEk2SDFzVF9JVi1td2ZvRkJxalE0Mm9GS3o3VTBha3FaSVpPWi1UTmQyVUMyX05zMVlweFFCSFNQQ1Jhd0IxZjNlWTQ4WmhCdw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **21.98** | **65.13** | **3.10** | **50.90** | **1,758,681,104,384.00 USD** | **12.81** |
| UMC | 11.50 | 2.12 | -0.35 | 25.60 | 30,937,645,056.00 USD | 59.37 |
| GFS | 107.26 | 1.75 | 10.06 | 12.50 | 20,926,627,840.00 USD | 8.26 |
| INTC | N/A | 2.57 | 16.09 | 20.90 | 295,088,783,360.00 USD | 50.46 |

Peers fetched as_of: 2026-12-31; TSM reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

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

- https://news.google.com/rss/articles/CBMi7wFBVV95cUxPWHVTNTVFaGVnRnhaU2VyNmtIVXkyMnhBWTNNOGcyWG90N2p3Y1JEczZYcmp3RVRJWElBRFI3RFFtT3JFVXlmQVZydnc1RG51NTVFMmEzaHo4dWV4QjJaUnBUY19MZWpEYzh5WEFPeGUtdFJNRWdjWWdrTlVYMUpkTXRFYjdHSDU3ZV85SVN3cWN2bHpSQ2YyeTNTOGlmQm92NUJ1WUROYXJ2MkdrYkJlN2ZGak1vYmJmZFdySFcxdDh2WmM0MkVsZUtwWGx4TTFxMFBJVXdRdVBocmtPM2pQdng0eXVGcl9jcGxBSEMyTQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPYVlQVFBncGt4bm5IbDFSUDVKNUNHdnh5MmlkN0hSYkpabjUtYU5SeUF5NGtCcjVka3g0TzJZT0NhX2ZOdkZTaU9EYW1hTnc0eGdsd2NaMklvMHlBTDRmSVM3NEdpUUJ6XzJGVFprcm9OMi12ZlB1TkhVcEtxZjNjYVd2V2pwYS1EUFB2S2t5aUVsdlJkUmVtbjFlZlhjSWdJY1hvWk0wT09LUGZDVFE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOcVE3Zk1Pa1BBNlpoOTJmc3BzbTZYeTdUQjk4dThub183WGllSVpaWWxaamJwX0x0SWlJam5LV0NiQmF2aEF2ejJCbDg2Tldaa0M4XzUwREthVmZVemIyaU9JUkhFOFFVcmJVaFFaVGpDZFEyZWRmVEFyOUI2ZXVwQm1ZOFVoenVmNXNBa1B1SDZOd3cya2gtaDVn?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOZ3B1UTRtWFVoTDhIWWdlbHdwcXE4QUR6QlBmNlJrc0RBNGVjTDRMQTA4aUZDS2h6T2RqLWh6VDhYd1gySVpmc1BTdXlRN3dNbm9lRHZPUTJWb1gyRDl4Y0xETWdLWmYwU0NaQ1NybV9oM0tHbmRRa3JrRTVJN3NLLWV3TGxIeGtENkZKNXgteGdTRHV3R0FDaHJLLWtxWDh2TGJN?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQT0xKVlFDVWR5UlNiTTBJamdDMkNscEprVHlaVmEzZWpNaWZGTGRFTHZKV25xSEdUUWs5SUl0YW13Q3M3al92S0l1YW1sUlNFaEZldlNsMWI4MENfeWVualdIYmdhRWtXRFBQQUpCek94Zk9MbWVyS0JuMHJzQ1ZjQW5KNHNQckJXVVJHbDZhUlpEaUl6c2tPbldMd0JjWThfRlByWEJpN0VSUkFZTHVTQkdQYUJSRzlUUTQ0UEotUkdKcXVXR0V3YUF4bjliMDZUcnJWemRmM0xEM2lma1BCQWU2NGE?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQcXdFVUdWTmFvbmFyMXhidFNHYml6TFU5OXlrbkVlYVAtZ052OG5OdWJmMC1NaDFxd2dfeUNjdEZvdFhTZXgwT3hGX2R2Y1k3bE5Hd05welhzLVZnTU80UUlBRVl6NTVSajdUaGM2RjE5NVJIbnZCZ2pzcXdpNGM2Ni02QlpBNDAtajVpTHFfdHVRbk1hcU1qVDBMOHNWa2ppWHRDRk1tWjlJeWNaQV85M3pLMjliTktEbWMzbQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNeHJxczZzWWJzUEp1TFZrMTNwMkZYOGJ3NGxnZVVmQ0tZMWVVbURMTGhFcGE5MlF5dU1uaUNUYzlIU3ljWWRtZ0dqMjhIblBiR1dta2ZMMFJtOEdVVEgzSFNSS2VXUnE2Z3RjdXdmU19vd0QtUEdtdHJwMDFBdm5LTDJkcDRjVDRDU2hjQXdyY3FOd3VROGEwRTlQQkxkRjAw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPcmVRb0MzdEE4NlFfcUhjQTN6dlgwSnBGNHVQaFNTdDRfamU1UTEwcHJIY3UtX3g0UDdKalloRjJyY1JZbXE5WG9NX01GZHo2ZmlmWHRYMVFqenhvbDNLOHprTktCcmxwWjU4cHhnOUl1SzFCdVMtRU4tQWRzdWtweDNfNFpCUmcxX1p0YUV3R0VmRFBPaE0wRm1ZVlRMX1k?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxNLWY5MWxmZ2ZIRVBDT0Fnc1p2NHJod1RSUXNZdmh2YkRNYTZjTnNtZmdKSGw1Ry14ZTJMNXh2QU5oaGZpRmV2cTdEY1JZWDlmVDNXMnEzVF9pVXZMWGRTbERLQWY2V3F6elhkelpYelpUQ1g5c25ZM3FvZWpkdFpGMzFfVGdMdmlLV3ZkTkFrLXpFTmVqT0JiRm9CWV9LUzVWWnZoU0NvUnJVUkFYM2g3a0VmOTRtM3FxcTdtZE1VU1BoeldKcTBFQXQyVDZYWWJ5?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPZE9qRlZHQlN1YjlPX0NWeFluTjhTTVptTkhpaXB4QmZYclNrcGpCdlo1WHdUMjV4cGRKRUNYaUZmMV9hMVRwN0JYYXhER1hPOXdsSnlqd0stcnNFQU9DQ09GX1FZOGtYc19JNlBOOGNMLXhtT0NvVGU1X1k5SzgxTENpQS1WVkFPUVNyWDcwUzRCdnQzOFZpSHNzSHVLUQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOOEpKZkY2UmxTNzRpWGptdHpsOVlqcGxneWtTeHZWLVFSaTNsSXVMN3VjOEtzYXVTWG1UQl9aa2cwX2g2S0M4aVZNaGtrYVQxMFVuWTl4cDhpVFhQQld0M0c5OE40Rmk3YW9qaTNUaFdva0R3QXUyVl8yU2lrRHJzMTA1dURLVDhqM1hacXJWOEllbUxJa0R2N21BaEZFdlRYbzNfRXhZX2tpQzRKcXV0bE44VHc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOWi1BNWpKWWVzdzJyWGVtMDgyZEp4MjFlT0JZWHl6MEhnNjZaYXZGSkFlT2taY3RYc2hXM0tfcWRTbzlLVVlGaDhiMVVKUE1sU1RSWUhKaWYyUzlOU0hzUXVsOFV6QWVQdGlVQUFHSlI0d1VYN1RUN1dfUDBtaXUwRERyOFBxSGZoOFNyQnF1eG1lYU0?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmdPaUZza0Q5UTI1MV90bU5DaXhxV1lVcnpUZ3EybHpwblcyMGxjQjJJMzZ0M1NvZ0owaHMtZTVkVkVCRHFaNkVpUjd5UEZjUmprME5USmVmaTZnaVNkYnRFZ3k2V2lYV0NvUmNvTTlMV0FxNk9fWmRMSjJvbmRqWjRTczd1ZndjbXJvTTJR?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxQUXZkWS1DZTdqa21JRmU1UVVWaE40YnNtcUpXRnVFQmF4MXlLSUFxdXpRcDJWcG1kRUJuQV9OcWhxcUJKQVpQdjN4RllvbnU3ZVRqQ2MzdWFGdUpGV040b3Z5Q0duYWxhUXV4eTVDOEhoQ3doemdhdVhLdU1VLVpDdmhlMnMtbnJwQzBTM3FjNjg3T2xsZUZUX1pkQWZCVW5PNjAwbENUTGE3YkxUYVloWGEwVWJGM0hpWUNWV2Vnald2ZTA?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPX3Rsa2taazhRS3duWkdqNzlNV0c0QUdYZlRBSnE5cVBYem9aMU9hVGgwT25OVzVCVTNCclM3R0dBelVtSUxFN1BWeWNxT19lWmtJb3VHUjRnRzk0OVJaYmt5bHYwUUpUckhIX3JXQm1vSmkzbjRrZGM1Rkw3LWMydG44WFJiU1VMdWt0UEZsTncySUk?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNazRJRVl0OG8tU2RDYzFsSUx0aG1jSUFsU3VfSHpwczNocVBvQVJ1Q2xJZFZBMzZEanpLM2g5M3hRN0YycXlNRG5uZ0tmVkg5aDVnWE9kclRMYjdIU3FVX1g2YUo5TmdpSndjVFI5NDVOR1l2R2NLdUlhaXU0R3dlcXFBTkRDdXhwNHBMbW9SZWJtZHJY?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPb3VSUXpZZkVnS2Y1S0xvcUJxM2U0RGFwbi1WU0U5bmt6UDBKWTJzcnR2cXNzWVllbTBaaXQ4Y0JoOFJ4b1czVkMyMmtoc1RSMnVwWldSUmZoYXktZjZ5eWRYb055ZnQyUVpZMXdNUzFoWWhjZXFpMEk2SDFzVF9JVi1td2ZvRkJxalE0Mm9GS3o3VTBha3FaSVpPWi1UTmQyVUMyX05zMVlweFFCSFNQQ1Jhd0IxZjNlWTQ4WmhCdw?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxONkFqbHlRZ3lWTWRwVTU5ekpNMURFVmd2czlFOTcyRU5fcVUzUUVWX0E2akxtdHVWUlItUTViMmY2NmhESnJWTkxvczJycGxuWUtVY0FLbzRGZDg3dkR2dkVvQlJFb3F2T0gxdDRmb1lrYjVSZU1xQzFZOVpNdm9XWjJsaUdvcmluV3M5ejNUVmVVdmpscllXQ1BMWW13UVpsZFlocHdRSlNrLUMyY3E2TDl4Rm5mN1VGRll2bDFtQ1A1cS04allldWdHN2hPYW9ISlBrOW8yVUVvSV93V05iQkdhVU45empySVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
