# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:55:01.449590+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 342.5900 |
| Return 1D (%) | -1.5631 |
| Return 1W (%) | -1.2965 |
| Return 1M (%) | -2.7405 |
| Return YTD (%) | 13.9751 |
| Return 1Y (%) | 15.1000 |
| Annualized volatility (%) | 47.3931 |
| Beta vs SPY | 2.2905 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.5335 |
| Downside deviation (rf=0, %) | 32.3122 |
| Sortino (rf=0) | 0.7825 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7662 |
| Tracking error vs SPY (%) | 36.6878 |
| P/E (trailing) | 22.20 |
| P/B | 65.81 |
| EV/EBITDA | 3.14 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.63 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 372.2346 |
| Close vs MA50 (%) | -7.9640 |
| MA200 | 399.8592 |
| Close vs MA200 (%) | -14.3223 |
| RSI (14, Wilder) | 45.3456 |
| MACD (12,26) | -6.5202 |
| MACD signal (9) | -9.4089 |
| MACD histogram | 2.8887 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 342.5900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.5631 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.2965 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.7405 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.9751 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 15.1000 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.3931 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.3122 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7825 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7662 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.6878 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2905 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5335 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.6253 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.2029 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.3456 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.8887 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.9640 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -14.3223 -> Clearly below the moving-average trend level.

## TAILWINDS

### Cathie Wood's Flagship ARK Fund Boosted Its Taiwan Semiconductor Stake 29% in Two Weeks. The Stock Is Up 15% This Year
- Summary: Cathie Wood’s ARK Fund increased its TSM stake by 29%, reflecting confidence in the company’s growth prospects.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPWHVTNTVFaGVnRnhaU2VyNmtIVXkyMnhBWTNNOGcyWG90N2p3Y1JEczZYcmp3RVRJWElBRFI3RFFtT3JFVXlmQVZydnc1RG51NTVFMmEzaHo4dWV4QjJaUnBUY19MZWpEYzh5WEFPeGUtdFJNRWdjWWdrTlVYMUpkTXRFYjdHSDU3ZV85SVN3cWN2bHpSQ2YyeTNTOGlmQm92NUJ1WUROYXJ2MkdrYkJlN2ZGak1vYmJmZFdySFcxdDh2WmM0MkVsZUtwWGx4TTFxMFBJVXdRdVBocmtPM2pQdng0eXVGcl9jcGxBSEMyTQ?oc=5>

### Taiwan Semiconductor (TSM) Stock Makes a Statistical Case for a Comeback
- Summary: TSM stock shows potential rebound, indicating positive market sentiment.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPMUkxNHhZU3hfVmdNRXZTcEN6Vktsd2lTTVpUT2ZNSFRDZzgyVVJ5RU5lcnVNMUxzVlY2RHJMb1JSc0lNVFROeHhEaWliY1JCQVRPYnZnLTFFcTFYeWRKTlU0X2otck1EcGdtbUU0N0l2UzZNSUZYb1FzeUhqd0lxUmNiUjZyT1BpNnlTTG02SURzS1RQME5XZTRKb3lnZzA5c25R?oc=5>

### Should You Buy Taiwan Semiconductor Stock Before Jan. 14?
- Summary: Recommendation to purchase TSM stock before Jan. 14.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPcmVRb0MzdEE4NlFfcUhjQTN6dlgwSnBGNHVQaFNTdDRfamU1UTEwcHJIY3UtX3g0UDdKalloRjJyY1JZbXE5WG9NX01GZHo2ZmlmWHRYMVFqenhvbDNLOHprTktCcmxwWjU4cHhnOUl1SzFCdVMtRU4tQWRzdWtweDNfNFpCUmcxX1p0YUV3R0VmRFBPaE0wRm1ZVlRMX1k?oc=5>

### TSMC: Critical AI-Chip Maker A Bargain After Irrational Sell-Off (NYSE:TSM)
- Summary: Analyst views TSMC as undervalued AI chip producer amid market sell-off.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPa3drcHhkZDU2ZHB6Zjg2cl96S1lKTXJmTkhTM2VjeFFYWEpoc2tRTjlhcWlIQnktRzVxd0hhLVhFcldDZFduaWtVc2dsUlFRTUJhelF6WGtsc2thbDVKcnBLNDVLTTA2VU4tdWEyNUZfYndodTVnYlJ0c0JCR1RMVHB3VVN1NVlPcnZJaGxKc0xBOHY3ZDQyZWlBSzZXUWlvY0szQlhJSQ?oc=5>

## HEADWINDS

### TSMC Stock Is Having Its Worst Quarter Since 2002, Worse Than 2008
- Summary: TSMC Stock Is Having Its Worst Quarter Since 2002, Worse Than 2008
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPYVlQVFBncGt4bm5IbDFSUDVKNUNHdnh5MmlkN0hSYkpabjUtYU5SeUF5NGtCcjVka3g0TzJZT0NhX2ZOdkZTaU9EYW1hTnc0eGdsd2NaMklvMHlBTDRmSVM3NEdpUUJ6XzJGVFprcm9OMi12ZlB1TkhVcEtxZjNjYVd2V2pwYS1EUFB2S2t5aUVsdlJkUmVtbjFlZlhjSWdJY1hvWk0wT09LUGZDVFE?oc=5>

### Trump’s Words About Taiwan Once Cost TSMC Stock 8% In A Day. Should You Sell It Now?
- Summary: Political remarks caused a one‑day 8% drop in TSMC shares, signaling short‑term risk.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNbG01TE9ha3pvekdiWUlfSmRNMVBsRTZkWkNLbEpEeklKTmNhX2xDZ2JSUmk3UGswLXB4RDh5SE80WmJITnF1c2RzMDdqNS1mRDRxZ2ltY0hBbUJyMWFLbFpKRVJmaHZfaWJTTmQ5bGFySTBhWFhGN2RYNGRGVlpZWW9CS1BHR29FSERpaW9lMFNIdlJHWjJlWlcxQ0VjcEg5XzZtdmYxcWs5US0yX0lLYi04aGd2LW9INEFNZjNLZXprWFdiQy1ueTByTFgyTERBcF9jM3hCRUw?oc=5>

## CATALYSTS

### Taiwan Semiconductor Manufacturing (TSM) Stock Looks Fairly Valued Despite Its Texas Chip Campus
- Summary: Taiwan Semiconductor Manufacturing (TSM) Stock Looks Fairly Valued Despite Its Texas Chip Campus
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxObVVOOWpFMUpfQ2VsekU2YUlCbFVPc1JuQ1ZlZEd2VFJPVDJ0Q2d6UENLTTZaaUR6c3ZEN3h4QVNUQ3dMNmpLajlRc2h5OXgzMjNKcVF2ZmJ0bndpSkxydWZqYURfYU5aOVVlak56S0o2M3FaanRlOEJoZEhTNFg3UTBOc2Zyck40T1hsY05vcWxXYXhRQUh0enRLSWNUTW1vS0FMMHI1Qzdma3pfckE?oc=5>

### Cathie Wood's weekly trades: buys $9M in Taiwan Semiconductor, trims Shopify, Tesla (ARKK)
- Summary: ARKK added $9M of TSMC shares, indicating positive investor sentiment.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOM21ndEEzQm5aZFZobEZ4RFlnTDZ3cklUa2d4SWVOYTZtWGdqcGxQNG0wcXNSMUJoX3FSaW9DeDVUZDJZQXFtNzdjRHk0dTU3U1l3d3c2THoxRERsQTc3QTZLRTRmVUY4c3RzcTRiakFjSjFxSldKdTNHT1VhQWpBQllDcE9qYUwxT3JYWnRsbXVBTUNac2c4R0Q5RkhsQjB6LUd1N2JZTDlrNHZjRWFTdFpPallCQUE?oc=5>

### TSMC Reportedly Eyes Up To 10% Hike In Advanced Chip Prices, Surcharge For Extra HPC Orders
- Summary: TSMC plans a 10% price increase for advanced chips and extra HPC orders.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOWi1BNWpKWWVzdzJyWGVtMDgyZEp4MjFlT0JZWHl6MEhnNjZaYXZGSkFlT2taY3RYc2hXM0tfcWRTbzlLVVlGaDhiMVVKUE1sU1RSWUhKaWYyUzlOU0hzUXVsOFV6QWVQdGlVQUFHSlI0d1VYN1RUN1dfUDBtaXUwRERyOFBxSGZoOFNyQnF1eG1lYU0?oc=5>

### Cathie Wood’s ARK Boosted Its TSMC Stake 29% in Two Weeks. Now TSMC Reportedly Plans to Raise Chip Prices Up to 10%, and the Stock Has Jumped 15% This Year
- Summary: TSMC plans a 10% chip price hike, boosting its stock and attracting significant investment from Cathie Wood’s ARK.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wJBVV95cUxOekZTSlFzd0xDUnpuZE9XRU53NVREMkRmTXFKbVVBalZrQlFmSm94dlNBbWgxTmg1QjVEbUdoNnlaQTFId0RZNkZWVmxmU0JJRllCRHFzTldUbGF1eTExbzNCWTh0V1NabFA0VHlyTU9KdVB1UHpGRVNkOTVydERJdmZpMHpXREpZMkk3X0swZ0xXWU9ULWJrSVRiLThZNzFTS1BwV3lWOXJDdG02dVNxdUZzcVdpYTZZckpqWjhwWkJrUDkyZm05S3VMTDdvTHVaZkxIaW9MYm5RaFhtTjVBaXVaS05RYkxmcDRlY1RHR1EwR2YwaHl4TnVvbk5UZGNwQksyWW1NM3J2NjFnMVc1Ui1qWDltYml1Sk9zTDZKYXMwSXBFRXoyREltUUV0UVpCVDlQQWxBZXBRODJGRUtMQkp1bktPUkh4ankycDZTN1NQTjg?oc=5>

### TSMC Stock: Reported 10% Price Hike Comes With Factories 97% Full
- Summary: TSMC announces a 10% price increase while its factories operate at 97% capacity.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOMDZSSXJzelk0NmVpT0QtWE5XMmZpZWE1d1dUa3VCZk9JYW9kTXBWTzZxRW1aTjg1MGNWb2pZZ3dnNEVXb1A0N1hsOFZZSU1PSml0MXl2eTJ5UnNKRm02MXRxejhJWWdXYVJaX1dKSTA1Q2JSa2lRVXhNTC10MjBTR1hzOG1QYzdwYUhBU19ma1AwTlJWVldpbkNibGc2SUFqaU9V?oc=5>

### Taiwan Semiconductor Manufacturing (TSMC) Just Posted Another Monster Month of Sales. Here's What It Says About 2027.
- Summary: TSMC reports a record sales month, indicating strong revenue growth and positive outlook for 2027.
- Date: 2026-12-24 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQTkpObXhtcDZqVGdiQ2NBcnc2ckZidk5PUHBkNG5IY0otRnNOZ2RQYkMtMEN0TDB5LWR1WEUza2pZMVJPOU9GYnZXc28xNUltaFpYbHpjMzVTWGEtSXAxSXhKVF9FNDZpZVAtSHdJYnJGY0Qta3lWSnpuTl9ib2VNdi1JTUZJNlpHbkFRTUN5VXlTRnotLV96SEdrc1hQMEkwaFBLWXMtSTgyVUFwUUpxaXBZZFhkUF9XUTJWQVpsMA?oc=5>

### Here’s Who Pays If the World’s Biggest Chipmaker Hikes Prices 10% in 2027
- Summary: TSMC’s planned 10% price hike in 2027 will affect global customers, potentially shifting cost burdens.
- Date: 2026-12-29 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOQ2UxM0NCWmkteU9jYUpCQWxuY0lleXNieHdkbENUT3dQbXNLWHhXdWgyR09EZWk2ci01S3k3SGhBZ3kzZmZ0NVZkUzhzSy1tVjdlYklLSTJfX25VRndqcEwzUWVyVEcyUEhrR1MyN05Bb3E1Y1pCdmRGeWVVU1pxNU5KcFQyRlpCN0QxeDlNZzNhYVlIUXZVM193ZjE5Z0dZQ01rM0lLbXVOVVpuT1hncExYOHg?oc=5>

### TSMC: Upgrading To Buy After 38% P/E Compression (NYSE:TSM)
- Summary: Analyst upgrades TSMC to Buy after significant P/E compression, indicating potential upside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOcVE3Zk1Pa1BBNlpoOTJmc3BzbTZYeTdUQjk4dThub183WGllSVpaWWxaamJwX0x0SWlJam5LV0NiQmF2aEF2ejJCbDg2Tldaa0M4XzUwREthVmZVemIyaU9JUkhFOFFVcmJVaFFaVGpDZFEyZWRmVEFyOUI2ZXVwQm1ZOFVoenVmNXNBa1B1SDZOd3cya2gtaDVn?oc=5>

## RISKS

### Trump: “Almost All Chips Are Made in China (Taiwan!).” Here’s the Downside Scenario for TSMC and Nvidia
- Summary: Trump’s statement highlights potential risks for TSMC due to China manufacturing.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOTy1jS2lVNnYzcktNWGdDRmd3ODdDWWhGY1h3SHEzSmx6VGg3WlFSel8taU5hbTViMFZDTWsxN0F0M25lZWtISUhUUERPbUROMmVjdUFaTkdiMHh5bGR6LTNKaHM0ZjhydHVSaEVhOVZTM0F0Q3RnRU0xUjZQTDU5dWZKQW42c3RKeGg4NWNJcUJVal9KN0VIUHNjNjVrazhWV1Fkc1NTbXF5LXp3NDJIN3d1M1VXcDZkUmxnT2NB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **22.20** | **65.81** | **3.14** | **50.90** | **1,776,833,789,952.00 USD** | **15.10** |
| UMC | 11.68 | 2.16 | -0.34 | 25.60 | 31,415,154,688.00 USD | 59.60 |
| GFS | 108.54 | 1.78 | 10.18 | 12.50 | 21,177,479,168.00 USD | 6.71 |
| INTC | N/A | 2.66 | 16.64 | 20.90 | 305,612,488,704.00 USD | 56.76 |

Peers fetched as_of: 2026-12-29; TSM reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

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
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPMUkxNHhZU3hfVmdNRXZTcEN6Vktsd2lTTVpUT2ZNSFRDZzgyVVJ5RU5lcnVNMUxzVlY2RHJMb1JSc0lNVFROeHhEaWliY1JCQVRPYnZnLTFFcTFYeWRKTlU0X2otck1EcGdtbUU0N0l2UzZNSUZYb1FzeUhqd0lxUmNiUjZyT1BpNnlTTG02SURzS1RQME5XZTRKb3lnZzA5c25R?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPcmVRb0MzdEE4NlFfcUhjQTN6dlgwSnBGNHVQaFNTdDRfamU1UTEwcHJIY3UtX3g0UDdKalloRjJyY1JZbXE5WG9NX01GZHo2ZmlmWHRYMVFqenhvbDNLOHprTktCcmxwWjU4cHhnOUl1SzFCdVMtRU4tQWRzdWtweDNfNFpCUmcxX1p0YUV3R0VmRFBPaE0wRm1ZVlRMX1k?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPa3drcHhkZDU2ZHB6Zjg2cl96S1lKTXJmTkhTM2VjeFFYWEpoc2tRTjlhcWlIQnktRzVxd0hhLVhFcldDZFduaWtVc2dsUlFRTUJhelF6WGtsc2thbDVKcnBLNDVLTTA2VU4tdWEyNUZfYndodTVnYlJ0c0JCR1RMVHB3VVN1NVlPcnZJaGxKc0xBOHY3ZDQyZWlBSzZXUWlvY0szQlhJSQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPYVlQVFBncGt4bm5IbDFSUDVKNUNHdnh5MmlkN0hSYkpabjUtYU5SeUF5NGtCcjVka3g0TzJZT0NhX2ZOdkZTaU9EYW1hTnc0eGdsd2NaMklvMHlBTDRmSVM3NEdpUUJ6XzJGVFprcm9OMi12ZlB1TkhVcEtxZjNjYVd2V2pwYS1EUFB2S2t5aUVsdlJkUmVtbjFlZlhjSWdJY1hvWk0wT09LUGZDVFE?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNbG01TE9ha3pvekdiWUlfSmRNMVBsRTZkWkNLbEpEeklKTmNhX2xDZ2JSUmk3UGswLXB4RDh5SE80WmJITnF1c2RzMDdqNS1mRDRxZ2ltY0hBbUJyMWFLbFpKRVJmaHZfaWJTTmQ5bGFySTBhWFhGN2RYNGRGVlpZWW9CS1BHR29FSERpaW9lMFNIdlJHWjJlWlcxQ0VjcEg5XzZtdmYxcWs5US0yX0lLYi04aGd2LW9INEFNZjNLZXprWFdiQy1ueTByTFgyTERBcF9jM3hCRUw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxObVVOOWpFMUpfQ2VsekU2YUlCbFVPc1JuQ1ZlZEd2VFJPVDJ0Q2d6UENLTTZaaUR6c3ZEN3h4QVNUQ3dMNmpLajlRc2h5OXgzMjNKcVF2ZmJ0bndpSkxydWZqYURfYU5aOVVlak56S0o2M3FaanRlOEJoZEhTNFg3UTBOc2Zyck40T1hsY05vcWxXYXhRQUh0enRLSWNUTW1vS0FMMHI1Qzdma3pfckE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOM21ndEEzQm5aZFZobEZ4RFlnTDZ3cklUa2d4SWVOYTZtWGdqcGxQNG0wcXNSMUJoX3FSaW9DeDVUZDJZQXFtNzdjRHk0dTU3U1l3d3c2THoxRERsQTc3QTZLRTRmVUY4c3RzcTRiakFjSjFxSldKdTNHT1VhQWpBQllDcE9qYUwxT3JYWnRsbXVBTUNac2c4R0Q5RkhsQjB6LUd1N2JZTDlrNHZjRWFTdFpPallCQUE?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOWi1BNWpKWWVzdzJyWGVtMDgyZEp4MjFlT0JZWHl6MEhnNjZaYXZGSkFlT2taY3RYc2hXM0tfcWRTbzlLVVlGaDhiMVVKUE1sU1RSWUhKaWYyUzlOU0hzUXVsOFV6QWVQdGlVQUFHSlI0d1VYN1RUN1dfUDBtaXUwRERyOFBxSGZoOFNyQnF1eG1lYU0?oc=5
- https://news.google.com/rss/articles/CBMi0wJBVV95cUxOekZTSlFzd0xDUnpuZE9XRU53NVREMkRmTXFKbVVBalZrQlFmSm94dlNBbWgxTmg1QjVEbUdoNnlaQTFId0RZNkZWVmxmU0JJRllCRHFzTldUbGF1eTExbzNCWTh0V1NabFA0VHlyTU9KdVB1UHpGRVNkOTVydERJdmZpMHpXREpZMkk3X0swZ0xXWU9ULWJrSVRiLThZNzFTS1BwV3lWOXJDdG02dVNxdUZzcVdpYTZZckpqWjhwWkJrUDkyZm05S3VMTDdvTHVaZkxIaW9MYm5RaFhtTjVBaXVaS05RYkxmcDRlY1RHR1EwR2YwaHl4TnVvbk5UZGNwQksyWW1NM3J2NjFnMVc1Ui1qWDltYml1Sk9zTDZKYXMwSXBFRXoyREltUUV0UVpCVDlQQWxBZXBRODJGRUtMQkp1bktPUkh4ankycDZTN1NQTjg?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOMDZSSXJzelk0NmVpT0QtWE5XMmZpZWE1d1dUa3VCZk9JYW9kTXBWTzZxRW1aTjg1MGNWb2pZZ3dnNEVXb1A0N1hsOFZZSU1PSml0MXl2eTJ5UnNKRm02MXRxejhJWWdXYVJaX1dKSTA1Q2JSa2lRVXhNTC10MjBTR1hzOG1QYzdwYUhBU19ma1AwTlJWVldpbkNibGc2SUFqaU9V?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQTkpObXhtcDZqVGdiQ2NBcnc2ckZidk5PUHBkNG5IY0otRnNOZ2RQYkMtMEN0TDB5LWR1WEUza2pZMVJPOU9GYnZXc28xNUltaFpYbHpjMzVTWGEtSXAxSXhKVF9FNDZpZVAtSHdJYnJGY0Qta3lWSnpuTl9ib2VNdi1JTUZJNlpHbkFRTUN5VXlTRnotLV96SEdrc1hQMEkwaFBLWXMtSTgyVUFwUUpxaXBZZFhkUF9XUTJWQVpsMA?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxQaDdGdTdWaWp3bUN5N3F4VlhBLXB6eE11X3RzMFdselZUaDN3NHh6WXRIWC1XRUNDM25IZXZDRWFobjhWRDhRT0VlbDFjTHEwUFE3ZEw1a3JYLTcyN2Qyd1VwakFzTUUtSjFMeDZnajVvUDBPOFZwbGRhaDBNYnRZbmJnQWVoekx3bVllNkJmNF91WkR4V3k5aUlTdkc1dUFmWU84bndvSEN5dEx0UERnSjJmdlIyZTBxR3AyNDVaTHl0WlhSM0tNZnZxTlV6LV83Z1ZKWGtKd0VLU2d0c2tDSndPbmpvS3Z0Q3J4cw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOQ2UxM0NCWmkteU9jYUpCQWxuY0lleXNieHdkbENUT3dQbXNLWHhXdWgyR09EZWk2ci01S3k3SGhBZ3kzZmZ0NVZkUzhzSy1tVjdlYklLSTJfX25VRndqcEwzUWVyVEcyUEhrR1MyN05Bb3E1Y1pCdmRGeWVVU1pxNU5KcFQyRlpCN0QxeDlNZzNhYVlIUXZVM193ZjE5Z0dZQ01rM0lLbXVOVVpuT1hncExYOHg?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxNcDBhQ25CYVNwTkxuRnZqN1VnMmluRTJFOGRhOG5QM0FpaWxCSWtWVEIzRWtWb3FTZGtCRGYzV0R2d2tENDJfaWNlSktkUndwU0poaElfNDFmc2E4b2kxM3lfa3J3NWJaWDRZeVFDR25VZkFUeWNzd3BidW5Ta09jYUtBQzllWWFQRVRWN3JpLTNfRXRfUFZKeWt4dlRzUFVrZGdYYTdCZ1d5QmI0MWhHa052a2hOOHNNTGxKWjk2MERjalRMUW94ZHB6MkZNTF9CZXdDWFRUMmxUQTF3SU1MaGZhV0tkNTlCYVE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOcVE3Zk1Pa1BBNlpoOTJmc3BzbTZYeTdUQjk4dThub183WGllSVpaWWxaamJwX0x0SWlJam5LV0NiQmF2aEF2ejJCbDg2Tldaa0M4XzUwREthVmZVemIyaU9JUkhFOFFVcmJVaFFaVGpDZFEyZWRmVEFyOUI2ZXVwQm1ZOFVoenVmNXNBa1B1SDZOd3cya2gtaDVn?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOTy1jS2lVNnYzcktNWGdDRmd3ODdDWWhGY1h3SHEzSmx6VGg3WlFSel8taU5hbTViMFZDTWsxN0F0M25lZWtISUhUUERPbUROMmVjdUFaTkdiMHh5bGR6LTNKaHM0ZjhydHVSaEVhOVZTM0F0Q3RnRU0xUjZQTDU5dWZKQW42c3RKeGg4NWNJcUJVal9KN0VIUHNjNjVrazhWV1Fkc1NTbXF5LXp3NDJIN3d1M1VXcDZkUmxnT2NB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
