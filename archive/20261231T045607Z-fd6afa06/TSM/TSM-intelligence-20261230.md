# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:13:02.702920+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 9 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 341.3800 |
| Return 1D (%) | -0.3532 |
| Return 1W (%) | -2.4210 |
| Return 1M (%) | -6.2750 |
| Return YTD (%) | 13.5726 |
| Return 1Y (%) | 15.2065 |
| Annualized volatility (%) | 47.3921 |
| Beta vs SPY | 2.2840 |
| Max drawdown (%) | -34.4589 |
| Sharpe (rf=0) | 0.5355 |
| Downside deviation (rf=0, %) | 32.3111 |
| Sortino (rf=0) | 0.7854 |
| Historical VaR 95% (1D, %) | 4.5104 |
| Historical ES 95% (1D, %) | 6.3861 |
| Correlation vs SPY | 0.7654 |
| Tracking error vs SPY (%) | 36.6890 |
| P/E (trailing) | 22.12 |
| P/B | 65.57 |
| EV/EBITDA | 3.13 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.57 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 370.6839 |
| Close vs MA50 (%) | -7.9054 |
| MA200 | 399.8835 |
| Close vs MA200 (%) | -14.6301 |
| RSI (14, Wilder) | 44.8814 |
| MACD (12,26) | -6.4282 |
| MACD signal (9) | -8.8128 |
| MACD histogram | 2.3846 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 341.3800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3532 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.4210 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.2750 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.5726 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 15.2065 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 47.3921 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.3111 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7854 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5104 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3861 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7654 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.6890 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.2840 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.4589 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5355 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.5736 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.1244 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.8814 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.3846 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.9054 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -14.6301 -> Clearly below the moving-average trend level.

## TAILWINDS

### Cathie Wood's Flagship ARK Fund Boosted Its Taiwan Semiconductor Stake 29% in Two Weeks. The Stock Is Up 15% This Year
- Summary: Cathie Wood’s ARK Fund increased its TSM stake by 29%, reflecting confidence in the company’s growth prospects.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPWHVTNTVFaGVnRnhaU2VyNmtIVXkyMnhBWTNNOGcyWG90N2p3Y1JEczZYcmp3RVRJWElBRFI3RFFtT3JFVXlmQVZydnc1RG51NTVFMmEzaHo4dWV4QjJaUnBUY19MZWpEYzh5WEFPeGUtdFJNRWdjWWdrTlVYMUpkTXRFYjdHSDU3ZV85SVN3cWN2bHpSQ2YyeTNTOGlmQm92NUJ1WUROYXJ2MkdrYkJlN2ZGak1vYmJmZFdySFcxdDh2WmM0MkVsZUtwWGx4TTFxMFBJVXdRdVBocmtPM2pQdng0eXVGcl9jcGxBSEMyTQ?oc=5>

### Should You Buy Taiwan Semiconductor Stock Before Jan. 14?
- Summary: Recommendation to purchase TSM stock before Jan. 14.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPcmVRb0MzdEE4NlFfcUhjQTN6dlgwSnBGNHVQaFNTdDRfamU1UTEwcHJIY3UtX3g0UDdKalloRjJyY1JZbXE5WG9NX01GZHo2ZmlmWHRYMVFqenhvbDNLOHprTktCcmxwWjU4cHhnOUl1SzFCdVMtRU4tQWRzdWtweDNfNFpCUmcxX1p0YUV3R0VmRFBPaE0wRm1ZVlRMX1k?oc=5>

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

### TSMC: Upgrading To Buy After 38% P/E Compression (NYSE:TSM)
- Summary: Analyst upgrades TSMC to Buy after significant P/E compression, indicating potential upside.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOcVE3Zk1Pa1BBNlpoOTJmc3BzbTZYeTdUQjk4dThub183WGllSVpaWWxaamJwX0x0SWlJam5LV0NiQmF2aEF2ejJCbDg2Tldaa0M4XzUwREthVmZVemIyaU9JUkhFOFFVcmJVaFFaVGpDZFEyZWRmVEFyOUI2ZXVwQm1ZOFVoenVmNXNBa1B1SDZOd3cya2gtaDVn?oc=5>

### Taiwan Semiconductor capex could reach $80B in 2027, Wedbush says (TSM)
- Summary: Wedbush forecasts TSM's capital expenditures to hit $80 billion by 2027, indicating strong investment in manufacturing capacity and potential growth.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOZ3B1UTRtWFVoTDhIWWdlbHdwcXE4QUR6QlBmNlJrc0RBNGVjTDRMQTA4aUZDS2h6T2RqLWh6VDhYd1gySVpmc1BTdXlRN3dNbm9lRHZPUTJWb1gyRDl4Y0xETWdLWmYwU0NaQ1NybV9oM0tHbmRRa3JrRTVJN3NLLWV3TGxIeGtENkZKNXgteGdTRHV3R0FDaHJLLWtxWDh2TGJN?oc=5>

### Taiwan Semiconductor Stock Has Done the Same Thing Every January Since 2021. History Says What to Expect in 2027.
- Summary: TSM stock historically rises each January; suggests similar pattern in 2027.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPb3VSUXpZZkVnS2Y1S0xvcUJxM2U0RGFwbi1WU0U5bmt6UDBKWTJzcnR2cXNzWVllbTBaaXQ4Y0JoOFJ4b1czVkMyMmtoc1RSMnVwWldSUmZoYXktZjZ5eWRYb055ZnQyUVpZMXdNUzFoWWhjZXFpMEk2SDFzVF9JVi1td2ZvRkJxalE0Mm9GS3o3VTBha3FaSVpPWi1UTmQyVUMyX05zMVlweFFCSFNQQ1Jhd0IxZjNlWTQ4WmhCdw?oc=5>

### 'Almost All Chips Are Made in China (Taiwan!),' Says Donald Trump. TSMC Is Up 14% This Year as He Lets a China Chip Bill Move Forward
- Summary: TSMC shares up 14% after Trump’s China chip bill support.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi_gFBVV95cUxQdmRrZ0lDRkNST3hzOVhja0tDV0U2TlYyc0tERXowd0UwclV4RGV6aWh1N0FEVDI5cW1qT3Q4VzJ2Q29wQnJBdjQzS0htOXdWUngybFp2cnNUU0pFOUJqRjQweGlXOE5fQUloTm9VTGQwNlpZalBtd0xCVXRYOVNLMGVrVDRJRU5JaFJEeDZBMkZGU0pqUmw0aHRHMjFDUjlodVBPM1c0NmluTk9GWklxS3VPV0wya3ZJUXhNblJZcGloSl81cUltcnVuYXhlYjktd0hBU2hIekJ1dG55Q1VneVhqcm55NGJ3UDRFMWJoVHpvNXVIWFVTNjc0d2xJQQ?oc=5>

### What Is Taiwan Semiconductor Manufacturing (TSM) Signaling With $80 Billion Capex And Higher Chip Prices?
- Summary: TSM’s $80B capex and price hikes signal future strategy.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPaUg0Rko5TEVBZ25sT2VuOEdtRmFRQmZGb2MyeXlpZExRVHdzc1dPYlBuZF9HVmFxcU12clYzZHhTZ2xCTXl6bElFTTc2Z0dKblQ2WHlMOWgtRlFlS19RTHVQRHByMm9XUkxISWVYTGs0a0ZrZXh2OWJ4WGNIN3VXY0Z5TzRGZUs3b1Z0UF96MlBKeVlnTmtac2ZoT3oyUQ?oc=5>

## RISKS

### China Says US Chip Curbs Could Hurt Taiwan’s Chip Supply Chain — TSM, NVDA Gain Overnight In Relief Pump
- Summary: US chip curbs may damage Taiwan’s supply chain, potentially affecting TSM operations.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmdPaUZza0Q5UTI1MV90bU5DaXhxV1lVcnpUZ3EybHpwblcyMGxjQjJJMzZ0M1NvZ0owaHMtZTVkVkVCRHFaNkVpUjd5UEZjUmprME5USmVmaTZnaVNkYnRFZ3k2V2lYV0NvUmNvTTlMV0FxNk9fWmRMSjJvbmRqWjRTczd1ZndjbXJvTTJR?oc=5>

### TSMC: Beware The Cracks In Taiwan’s Silicon Shield (NYSE:TSM)
- Summary: TSMC warns of vulnerabilities in Taiwan’s silicon supply chain.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPX3Rsa2taazhRS3duWkdqNzlNV0c0QUdYZlRBSnE5cVBYem9aMU9hVGgwT25OVzVCVTNCclM3R0dBelVtSUxFN1BWeWNxT19lWmtJb3VHUjRnRzk0OVJaYmt5bHYwUUpUckhIX3JXQm1vSmkzbjRrZGM1Rkw3LWMydG44WFJiU1VMdWt0UEZsTncySUk?oc=5>

### TSMC Could Spend $85 Billion in 2027, and Chip Equipment Stocks Are Crashing Anyway
- Summary: TSMC plans $85B spend in 2027, amid falling chip equipment stocks.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxQUXZkWS1DZTdqa21JRmU1UVVWaE40YnNtcUpXRnVFQmF4MXlLSUFxdXpRcDJWcG1kRUJuQV9OcWhxcUJKQVpQdjN4RllvbnU3ZVRqQ2MzdWFGdUpGV040b3Z5Q0duYWxhUXV4eTVDOEhoQ3doemdhdVhLdU1VLVpDdmhlMnMtbnJwQzBTM3FjNjg3T2xsZUZUX1pkQWZCVW5PNjAwbENUTGE3YkxUYVloWGEwVWJGM0hpWUNWV2Vnald2ZTA?oc=5>

### Taiwan’s Chip Export Orders Rose Over 100%, and Piper Sandler Warns of “Double-Ordering.” That’s a Risk for TSMC
- Summary: Export orders surge, but double-ordering risk could strain TSMC supply.
- Date: 2026-12-30 | Impact: high | Horizon: short | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxOTUR3UVFVM3IyZi1nRXVoOThaZ0JnVGJxUF9QWG9XU1Zvc2pZcjVGUlBQZEZwRTFHckVPdlc0UGI0SHIzWm5pcGlEZ25qWXl2Wl9NcnNiMlZkLXBzdGhzaFBNemxydVRDcmxEM2Y3bkl0cVM4NjlrQUtqaTJqSjBWbWFyb2oxTzJCVzd4cEFGcjVOQ3pNZzk2c3I4aTJodzVER3NRNXRZWjNCckxsVGs2OFVFRzM3RGFVSU1mWjRTVE5GaFl3aTBuN1BObw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **22.12** | **65.57** | **3.13** | **50.90** | **1,770,558,193,664.00 USD** | **15.21** |
| UMC | 11.57 | 2.14 | -0.34 | 25.60 | 31,113,570,304.00 USD | 58.26 |
| GFS | 108.57 | 1.78 | 10.18 | 12.50 | 21,183,053,824.00 USD | 5.96 |
| INTC | N/A | 2.61 | 16.38 | 20.90 | 300,669,534,208.00 USD | 51.66 |

Peers fetched as_of: 2026-12-30; TSM reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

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
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPcmVRb0MzdEE4NlFfcUhjQTN6dlgwSnBGNHVQaFNTdDRfamU1UTEwcHJIY3UtX3g0UDdKalloRjJyY1JZbXE5WG9NX01GZHo2ZmlmWHRYMVFqenhvbDNLOHprTktCcmxwWjU4cHhnOUl1SzFCdVMtRU4tQWRzdWtweDNfNFpCUmcxX1p0YUV3R0VmRFBPaE0wRm1ZVlRMX1k?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNeHJxczZzWWJzUEp1TFZrMTNwMkZYOGJ3NGxnZVVmQ0tZMWVVbURMTGhFcGE5MlF5dU1uaUNUYzlIU3ljWWRtZ0dqMjhIblBiR1dta2ZMMFJtOEdVVEgzSFNSS2VXUnE2Z3RjdXdmU19vd0QtUEdtdHJwMDFBdm5LTDJkcDRjVDRDU2hjQXdyY3FOd3VROGEwRTlQQkxkRjAw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPYVlQVFBncGt4bm5IbDFSUDVKNUNHdnh5MmlkN0hSYkpabjUtYU5SeUF5NGtCcjVka3g0TzJZT0NhX2ZOdkZTaU9EYW1hTnc0eGdsd2NaMklvMHlBTDRmSVM3NEdpUUJ6XzJGVFprcm9OMi12ZlB1TkhVcEtxZjNjYVd2V2pwYS1EUFB2S2t5aUVsdlJkUmVtbjFlZlhjSWdJY1hvWk0wT09LUGZDVFE?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNbG01TE9ha3pvekdiWUlfSmRNMVBsRTZkWkNLbEpEeklKTmNhX2xDZ2JSUmk3UGswLXB4RDh5SE80WmJITnF1c2RzMDdqNS1mRDRxZ2ltY0hBbUJyMWFLbFpKRVJmaHZfaWJTTmQ5bGFySTBhWFhGN2RYNGRGVlpZWW9CS1BHR29FSERpaW9lMFNIdlJHWjJlWlcxQ0VjcEg5XzZtdmYxcWs5US0yX0lLYi04aGd2LW9INEFNZjNLZXprWFdiQy1ueTByTFgyTERBcF9jM3hCRUw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxObVVOOWpFMUpfQ2VsekU2YUlCbFVPc1JuQ1ZlZEd2VFJPVDJ0Q2d6UENLTTZaaUR6c3ZEN3h4QVNUQ3dMNmpLajlRc2h5OXgzMjNKcVF2ZmJ0bndpSkxydWZqYURfYU5aOVVlak56S0o2M3FaanRlOEJoZEhTNFg3UTBOc2Zyck40T1hsY05vcWxXYXhRQUh0enRLSWNUTW1vS0FMMHI1Qzdma3pfckE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOM21ndEEzQm5aZFZobEZ4RFlnTDZ3cklUa2d4SWVOYTZtWGdqcGxQNG0wcXNSMUJoX3FSaW9DeDVUZDJZQXFtNzdjRHk0dTU3U1l3d3c2THoxRERsQTc3QTZLRTRmVUY4c3RzcTRiakFjSjFxSldKdTNHT1VhQWpBQllDcE9qYUwxT3JYWnRsbXVBTUNac2c4R0Q5RkhsQjB6LUd1N2JZTDlrNHZjRWFTdFpPallCQUE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOcVE3Zk1Pa1BBNlpoOTJmc3BzbTZYeTdUQjk4dThub183WGllSVpaWWxaamJwX0x0SWlJam5LV0NiQmF2aEF2ejJCbDg2Tldaa0M4XzUwREthVmZVemIyaU9JUkhFOFFVcmJVaFFaVGpDZFEyZWRmVEFyOUI2ZXVwQm1ZOFVoenVmNXNBa1B1SDZOd3cya2gtaDVn?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOZ3B1UTRtWFVoTDhIWWdlbHdwcXE4QUR6QlBmNlJrc0RBNGVjTDRMQTA4aUZDS2h6T2RqLWh6VDhYd1gySVpmc1BTdXlRN3dNbm9lRHZPUTJWb1gyRDl4Y0xETWdLWmYwU0NaQ1NybV9oM0tHbmRRa3JrRTVJN3NLLWV3TGxIeGtENkZKNXgteGdTRHV3R0FDaHJLLWtxWDh2TGJN?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPb3VSUXpZZkVnS2Y1S0xvcUJxM2U0RGFwbi1WU0U5bmt6UDBKWTJzcnR2cXNzWVllbTBaaXQ4Y0JoOFJ4b1czVkMyMmtoc1RSMnVwWldSUmZoYXktZjZ5eWRYb055ZnQyUVpZMXdNUzFoWWhjZXFpMEk2SDFzVF9JVi1td2ZvRkJxalE0Mm9GS3o3VTBha3FaSVpPWi1UTmQyVUMyX05zMVlweFFCSFNQQ1Jhd0IxZjNlWTQ4WmhCdw?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxONkFqbHlRZ3lWTWRwVTU5ekpNMURFVmd2czlFOTcyRU5fcVUzUUVWX0E2akxtdHVWUlItUTViMmY2NmhESnJWTkxvczJycGxuWUtVY0FLbzRGZDg3dkR2dkVvQlJFb3F2T0gxdDRmb1lrYjVSZU1xQzFZOVpNdm9XWjJsaUdvcmluV3M5ejNUVmVVdmpscllXQ1BMWW13UVpsZFlocHdRSlNrLUMyY3E2TDl4Rm5mN1VGRll2bDFtQ1A1cS04allldWdHN2hPYW9ISlBrOW8yVUVvSV93V05iQkdhVU45empySVE?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxQdmRrZ0lDRkNST3hzOVhja0tDV0U2TlYyc0tERXowd0UwclV4RGV6aWh1N0FEVDI5cW1qT3Q4VzJ2Q29wQnJBdjQzS0htOXdWUngybFp2cnNUU0pFOUJqRjQweGlXOE5fQUloTm9VTGQwNlpZalBtd0xCVXRYOVNLMGVrVDRJRU5JaFJEeDZBMkZGU0pqUmw0aHRHMjFDUjlodVBPM1c0NmluTk9GWklxS3VPV0wya3ZJUXhNblJZcGloSl81cUltcnVuYXhlYjktd0hBU2hIekJ1dG55Q1VneVhqcm55NGJ3UDRFMWJoVHpvNXVIWFVTNjc0d2xJQQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPaUg0Rko5TEVBZ25sT2VuOEdtRmFRQmZGb2MyeXlpZExRVHdzc1dPYlBuZF9HVmFxcU12clYzZHhTZ2xCTXl6bElFTTc2Z0dKblQ2WHlMOWgtRlFlS19RTHVQRHByMm9XUkxISWVYTGs0a0ZrZXh2OWJ4WGNIN3VXY0Z5TzRGZUs3b1Z0UF96MlBKeVlnTmtac2ZoT3oyUQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPUmdPaUZza0Q5UTI1MV90bU5DaXhxV1lVcnpUZ3EybHpwblcyMGxjQjJJMzZ0M1NvZ0owaHMtZTVkVkVCRHFaNkVpUjd5UEZjUmprME5USmVmaTZnaVNkYnRFZ3k2V2lYV0NvUmNvTTlMV0FxNk9fWmRMSjJvbmRqWjRTczd1ZndjbXJvTTJR?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPX3Rsa2taazhRS3duWkdqNzlNV0c0QUdYZlRBSnE5cVBYem9aMU9hVGgwT25OVzVCVTNCclM3R0dBelVtSUxFN1BWeWNxT19lWmtJb3VHUjRnRzk0OVJaYmt5bHYwUUpUckhIX3JXQm1vSmkzbjRrZGM1Rkw3LWMydG44WFJiU1VMdWt0UEZsTncySUk?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxQUXZkWS1DZTdqa21JRmU1UVVWaE40YnNtcUpXRnVFQmF4MXlLSUFxdXpRcDJWcG1kRUJuQV9OcWhxcUJKQVpQdjN4RllvbnU3ZVRqQ2MzdWFGdUpGV040b3Z5Q0duYWxhUXV4eTVDOEhoQ3doemdhdVhLdU1VLVpDdmhlMnMtbnJwQzBTM3FjNjg3T2xsZUZUX1pkQWZCVW5PNjAwbENUTGE3YkxUYVloWGEwVWJGM0hpWUNWV2Vnald2ZTA?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxOTUR3UVFVM3IyZi1nRXVoOThaZ0JnVGJxUF9QWG9XU1Zvc2pZcjVGUlBQZEZwRTFHckVPdlc0UGI0SHIzWm5pcGlEZ25qWXl2Wl9NcnNiMlZkLXBzdGhzaFBNemxydVRDcmxEM2Y3bkl0cVM4NjlrQUtqaTJqSjBWbWFyb2oxTzJCVzd4cEFGcjVOQ3pNZzk2c3I4aTJodzVER3NRNXRZWjNCckxsVGs2OFVFRzM3RGFVSU1mWjRTVE5GaFl3aTBuN1BObw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
