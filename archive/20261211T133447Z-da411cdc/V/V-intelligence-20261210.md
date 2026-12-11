# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:50:03.007023+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 1, 'ai': 15, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **18** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 0 exact duplicates; 21 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 430.5100 |
| Return 1D (%) | -2.0945 |
| Return 1W (%) | 0.0418 |
| Return 1M (%) | 1.7754 |
| Return YTD (%) | 23.7196 |
| Return 1Y (%) | 33.2075 |
| Annualized volatility (%) | 23.3818 |
| Beta vs SPY | 0.3308 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.3475 |
| Downside deviation (rf=0, %) | 14.5099 |
| Sortino (rf=0) | 2.1714 |
| Historical VaR 95% (1D, %) | 1.8751 |
| Historical ES 95% (1D, %) | 2.9444 |
| Correlation vs SPY | 0.2179 |
| Tracking error vs SPY (%) | 25.0396 |
| P/E (trailing) | 34.94 |
| P/B | 22.46 |
| EV/EBITDA | 25.06 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.12 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.61 |
| MA50 | 409.9782 |
| Close vs MA50 (%) | 5.0080 |
| MA200 | 355.1261 |
| Close vs MA200 (%) | 21.2273 |
| RSI (14, Wilder) | 56.6596 |
| MACD (12,26) | 6.9649 |
| MACD signal (9) | 6.5891 |
| MACD histogram | 0.3759 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 430.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.0945 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.0418 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.7754 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.7196 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 33.2075 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.3818 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.5099 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1714 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8751 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9444 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2179 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.0396 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3308 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3475 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.1167 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6144 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.9440 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.6596 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3759 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.0080 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 21.2273 -> Clearly above the moving-average trend level.

## TAILWINDS

### 1 Reason to Buy Visa Stock as Holiday Shopping Hits a Record
- Summary: Holiday shopping surge boosts Visa’s transaction volume, supporting higher revenue.
- Date: 2026-12-06 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNb0hqcjRMdGlWaXNwMFV0aDNIWC1waHlwVmFORGJrN2ZiYV91c2U3YVAweVNxeGhxVjdPajBaMUVIbzVOZEQ5aVpUVTZ3NTRYUnRHRE5JVndDRXd3WEZsY3cwdFRyaTlIaFpOTHhCZ01QMDBmYmFXdmxaQkdXQkhDSDJKWlZJRkRiOTBoSg?oc=5>

### Visa (V) Stock Could Still Be A Bargain After Its 113% Run
- Summary: Suggests potential upside for Visa stock after a strong run.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNVGpqclBuaGw0eTNKZ19yY0s2UV9LUmFsTmxQVzlnOFNvWUcwQ0piR29aaTV6ZWZaSGJvbFlDcVNZSmUwMnRLdHJKa3E0YXNteVg2TllpbkItblRoMEZON1lZNFhMZ1VHbExFWFNmS0dVdExvNU1WazN6OFZVcXZGQXNBQzlRcURmVHR5WGhhRTJqM2F4SHQzZlJaU0cwb0pUbk4telVYMElnSEk1eWRkTzV6WHRiWXItZExlSTR3TG1KUFBrSnfSAcsBQVVfeXFMUDJEVzFqUFpXOEttbmFaTUdaYXkwb2Q1OXlqR3ZKVnRRVDVyT3RVbWdhdmEzTGJsdXJxRWJiZnJUTWZ1ZHdsR0hWUk9wd0Q3Mmx0d2V4NnpuZEhfbks0VDZQYlo4SE55SG11NjJ6cC1na2JvR1NMQkJqbkRiNlpOOXFldzFHbTBNN2U0VWdIVGR4RWVBN1ZIY2VWaGdiV1ZhV0ktaXNMMGs4a1p0bmdYQmdTRFF4eS1BZ1pIMDZiV2dENXp5ekRJbTNMNjg?oc=5>

### Investors Heavily Search Visa Inc. (V): Here is What You Need to Know
- Summary: Indicates growing investor interest in Visa.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNWnoxRDdJbTRlZlQwR1BwcjlKX1hIYjRjWExmOU5LSEpxX2E3dFU3Ti1YS0JqLWZ1ZV9jSWtpSl9NQ1dNU2NYa091RFAxMy1TMl85UHl1enl6T3hNUHNJRUNUNDREMHEzYVY5OFhfQTJ2VWYxSlkwYzh2OWtnd3ptLUNMTWVUNFpjc1E?oc=5>

### Visa CFO: Trust Is “the Unlock” for Agentic Commerce. The Stock Is Already Up 23% This Year
- Summary: CFO highlights trust as key to growth, noting strong stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5>

### Visa data show under 2% of AI users account for over a quarter of observed AI-tool spending.
- Summary: Highlights high spending by a small AI user segment.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeG95eFNhanlVUENQeVNaNnd0NUVxT0E1Snhid2Q1VHlPTFhBVnpSLS1YYUhmX01adnJHcUxHSnZJNE8yOV9KTWhNbVRRUk5YV1N1VE9zWEtUcXBCeXVqb0JodnppV24tRmxyWXRHTW56U1p2ajZJeU5FOVY4WktDWVhJSTdBbnVtYnM3eUxxZm9MaWZlNFRIamtNeGkzZFcwd0FqaHIxa0NtdHMyYklRQ3pyWHVaU2kxY1RB?oc=5>

### Visa: AI business builders are under 2% of AI users but account for over a quarter of AI-tool spend.
- Summary: Shows AI business builders drive significant AI-tool spend.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQTDJMVEFjN1F1cHFSdUJaTC1XOXd0enVza0YwZkJxV0pHNnV6Nmdka3dfRmFPYmtGekpOX2tDWjQwSk9nRGxqaVpnRVdfVjFaeWxhUnkzam5Qc2Z1T2RLeWFJSTdrQl9hcmlNeVRISnYtWG1uMlF2NEhlTkFCd1BsUEV2OThCMmpzYzJGMFNiNVFKNGptazlLLUNoaGdqUTRfSnJ0ZllBU1FHa3daWTFpdW9CUQ?oc=5>

## HEADWINDS

### Visa (V) tech president Taneja sold 19,239 shares at average prices of $424.03, $426.28 and $426.87.
- Summary: Executive share sale may signal internal concerns about company prospects.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOYklRV05heEEyRUFEWEVzNWhpRHg0Tm5NeklGSG1RbkY4N3JaWWpLUWtqZE01b2VFQUhCdzVBOG1PZjRHMXJJVEVYN3N6M2U0RFJZVmFRQ3JfdkVqN0hCa2dGYVdxcUp5NmVUNWNFVGFaejVIS3RSNjdTVnpLRklkQThpTFJIN0k3dGFiS3FTUFVoeG9ZMVl6bkRWR0loVXZM?oc=5>

## CATALYSTS

### Visa (V) Stock Looks Near Fair Value Today
- Summary: Visa (V) Stock Looks Near Fair Value Today
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNOExjWjNDcllUNkp4WmVIdkpmWTRiUHRla1AxNlV0bHRsZG4yOEVyNVYxb2dWdk93RE93RkJJRXpoN1ZnNXA3RWJDSjl1UUtRTDJGWGJzdEhOTUdwR3JieUxLRmtEb3hJQW9uZklIclJZTWcyaWlNMmRManctRlBCOGliTmM5T1BtUml0OGtYWTV2Zw?oc=5>

### What Could Visa Stock Be Worth Three Years From Now?
- Summary: Speculative analysis projecting Visa's future stock value over a three-year horizon.
- Date: 2026-12-07 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxORHV0NTEya2Z0OVR1TkpFMXhjcW9XVGxtMDZvaGNOZDI0cHEtMlRvalVVQUJWaldaRlAyZk5qXzMzTUszUUZSZ3RUN1U1cTdPUms2Uk42SmlPcE1XaXU5d0VmYjF3bWx5M3pubW13OUt1YXN1aTZ4V3JhdEFHOGNCcEROeUlSNTQyQjd4eVgzZTRDVjlmMGlBXy1DY0VxX0Y4TnJGRVRuWjAxZjBuOXc?oc=5>

### Visa (V), What Is Behind The Fresh Attention?
- Summary: New developments or initiatives are attracting investor interest.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWUVoMGx3RHREODVLU2xqckVvT2tleVFUNGpBRWFoSFd1V2lfa1piWlhmTmsxR1JSSGI3SW9tSDZzVG5vRzNKTjlrSEllSXlWUDZ2b1pqelNBOW9QNElJTmM2ZFNLRldPLVBKSkE2M2FZRnhvRG9EVWw5bTljcUVmUXZRVEltd3J6dXAxTUUzWWh0SkxoWlFXMmp3?oc=5>

### Visa Inc. (V) Stock Forecasts
- Summary: Provides projected performance metrics for Visa's stock.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPQUtLU05ubVZ0TDBFTXRxeVhaR2RqM2xFTGV3X0dHY0pOYVpXODJtWGtMc1Y3Rnd6bUttQ2lqR28wWTRGbnVrSXlHSDdwS2ExOVBkM2JJNXlkNkR3YkF5VGhOeFdISlZHam1tV2w3c2NlNG1fV0p1YXd1S0JucHl5ZlFXNk1LczN5ZkNDeHY0RTA?oc=5>

### Visa (V): A Payments Compounder Adapting to Stablecoins
- Summary: Visa is expanding its payment services to include stablecoin integration, enhancing transaction speed and reducing volatility for merchants and consumers.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWltYkxXbmZZcEpZTWxIUElmRHNrYTZjT092UHBxSmF1N3Fkd2lXUGduQWxqTDVSbmwtS3Jkd2lVUV9Yc1J2Q0JxYldfa2VkUmo0Rk5Eb1ZQRF90UENkWW9MLTJsdE1JR1RSSFBqTThORzdreWdlOENkYzVvLUV1YVZFMWJGc09nNUpEaDRfNlZ4bmxaQllKUWZlWFl6RWdfeHc?oc=5>

### After gifting 343 shares, Visa (V) general counsel Julie B. Rottenberg held 25,659 shares directly.
- Summary: Shares ownership details of Visa's general counsel post-gift.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxObThVMzV5SFRYVTBLWXJvT2RNLXVsYUdEWXNQWFJRdUxqaVFOWmZ1bEJnYXhWNFJzLXBXOHRXb0laeGFhb1gybVBRLWRsWkxZRDdtbHJDNHBtN3BqdWgwM2p4czVETUlTX1RBbkw2ZG1XS1ZRYi1XS1ctUzZ5Ti15S2xjVElqejFYTE1fR0hkdFd6M0JWWGE3azBvRUU0ZWFy?oc=5>

### Visa finds cross-border flows grew, while partner diversity slipped in 23 economies
- Summary: Visa reports increased cross-border flows and partner diversity decline.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5>

### Visa (V) risk chief Fabara sells 6,902 Class A shares at $423.99 each.
- Summary: Insider sale of 6,902 shares by Visa risk chief.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQam1tcXFDVDlSNXdJTUxudng0WFA4cGh6Zko5bWJyaHVrc0Z4ZWRoZTJzcE9fbjNqRlZ5WE1vbVZkMmtPdHdNRy0zMkR2dTRzYjMtaG5sWWpQODVHV3BhcHlHZTc3SzV4aTRqSEhwazR0WWV0YjE4cjFRbHFyMWNDcW13dWdNMjRNTUI2LWprMkRncjFSYnpyZ2ZRVmEtXzVt?oc=5>

### Wells Fargo Reaffirms Their Buy Rating on Visa (V)
- Summary: Wells Fargo maintains a buy rating for Visa, signaling confidence in the company's financial performance and growth prospects.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQdzQ1WkFQNU93bHY5UGpxTTJON2dOSnhjdlo5NUJVR2tQanpOUHB0cV9jRjdVbU42Ni1JdGZuRGt2c3VQeEVMSG4talhXem90N09jeW81dGpqVEg4SS1IbGNhTHFuWGVzZURhQXJOV2Z4Z0FqN3NlMWV1MkpLTjFGMHZ0TU5SM29QVlEzVUpscWhQdUVQUTlBS01DaWFybFpSSW1NY0JBeHBUdlF6aTZHSXlFSzhWY09YRUJaMDJRLUJmVnpYSnF4Q2txdm0?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.94** | **22.46** | **25.06** | **13.20** | **802,599,469,056.00 USD** | **33.21** |
| MA | 34.71 | 85.67 | 25.68 | 14.00 | 577,886,027,776.00 USD | 23.89 |
| PYPL | 10.41 | 2.34 | 7.56 | 2.00 | 45,320,716,288.00 USD | -9.79 |
| AXP | 16.95 | 5.66 | N/A | 11.30 | 202,627,399,680.00 USD | -18.63 |

Peers fetched as_of: 2026-12-10; V reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijAFBVV95cUxNb0hqcjRMdGlWaXNwMFV0aDNIWC1waHlwVmFORGJrN2ZiYV91c2U3YVAweVNxeGhxVjdPajBaMUVIbzVOZEQ5aVpUVTZ3NTRYUnRHRE5JVndDRXd3WEZsY3cwdFRyaTlIaFpOTHhCZ01QMDBmYmFXdmxaQkdXQkhDSDJKWlZJRkRiOTBoSg?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNVGpqclBuaGw0eTNKZ19yY0s2UV9LUmFsTmxQVzlnOFNvWUcwQ0piR29aaTV6ZWZaSGJvbFlDcVNZSmUwMnRLdHJKa3E0YXNteVg2TllpbkItblRoMEZON1lZNFhMZ1VHbExFWFNmS0dVdExvNU1WazN6OFZVcXZGQXNBQzlRcURmVHR5WGhhRTJqM2F4SHQzZlJaU0cwb0pUbk4telVYMElnSEk1eWRkTzV6WHRiWXItZExlSTR3TG1KUFBrSnfSAcsBQVVfeXFMUDJEVzFqUFpXOEttbmFaTUdaYXkwb2Q1OXlqR3ZKVnRRVDVyT3RVbWdhdmEzTGJsdXJxRWJiZnJUTWZ1ZHdsR0hWUk9wd0Q3Mmx0d2V4NnpuZEhfbks0VDZQYlo4SE55SG11NjJ6cC1na2JvR1NMQkJqbkRiNlpOOXFldzFHbTBNN2U0VWdIVGR4RWVBN1ZIY2VWaGdiV1ZhV0ktaXNMMGs4a1p0bmdYQmdTRFF4eS1BZ1pIMDZiV2dENXp5ekRJbTNMNjg?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNWnoxRDdJbTRlZlQwR1BwcjlKX1hIYjRjWExmOU5LSEpxX2E3dFU3Ti1YS0JqLWZ1ZV9jSWtpSl9NQ1dNU2NYa091RFAxMy1TMl85UHl1enl6T3hNUHNJRUNUNDREMHEzYVY5OFhfQTJ2VWYxSlkwYzh2OWtnd3ptLUNMTWVUNFpjc1E?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeG95eFNhanlVUENQeVNaNnd0NUVxT0E1Snhid2Q1VHlPTFhBVnpSLS1YYUhmX01adnJHcUxHSnZJNE8yOV9KTWhNbVRRUk5YV1N1VE9zWEtUcXBCeXVqb0JodnppV24tRmxyWXRHTW56U1p2ajZJeU5FOVY4WktDWVhJSTdBbnVtYnM3eUxxZm9MaWZlNFRIamtNeGkzZFcwd0FqaHIxa0NtdHMyYklRQ3pyWHVaU2kxY1RB?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQTDJMVEFjN1F1cHFSdUJaTC1XOXd0enVza0YwZkJxV0pHNnV6Nmdka3dfRmFPYmtGekpOX2tDWjQwSk9nRGxqaVpnRVdfVjFaeWxhUnkzam5Qc2Z1T2RLeWFJSTdrQl9hcmlNeVRISnYtWG1uMlF2NEhlTkFCd1BsUEV2OThCMmpzYzJGMFNiNVFKNGptazlLLUNoaGdqUTRfSnJ0ZllBU1FHa3daWTFpdW9CUQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOYklRV05heEEyRUFEWEVzNWhpRHg0Tm5NeklGSG1RbkY4N3JaWWpLUWtqZE01b2VFQUhCdzVBOG1PZjRHMXJJVEVYN3N6M2U0RFJZVmFRQ3JfdkVqN0hCa2dGYVdxcUp5NmVUNWNFVGFaejVIS3RSNjdTVnpLRklkQThpTFJIN0k3dGFiS3FTUFVoeG9ZMVl6bkRWR0loVXZM?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOExjWjNDcllUNkp4WmVIdkpmWTRiUHRla1AxNlV0bHRsZG4yOEVyNVYxb2dWdk93RE93RkJJRXpoN1ZnNXA3RWJDSjl1UUtRTDJGWGJzdEhOTUdwR3JieUxLRmtEb3hJQW9uZklIclJZTWcyaWlNMmRManctRlBCOGliTmM5T1BtUml0OGtYWTV2Zw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxORHV0NTEya2Z0OVR1TkpFMXhjcW9XVGxtMDZvaGNOZDI0cHEtMlRvalVVQUJWaldaRlAyZk5qXzMzTUszUUZSZ3RUN1U1cTdPUms2Uk42SmlPcE1XaXU5d0VmYjF3bWx5M3pubW13OUt1YXN1aTZ4V3JhdEFHOGNCcEROeUlSNTQyQjd4eVgzZTRDVjlmMGlBXy1DY0VxX0Y4TnJGRVRuWjAxZjBuOXc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWUVoMGx3RHREODVLU2xqckVvT2tleVFUNGpBRWFoSFd1V2lfa1piWlhmTmsxR1JSSGI3SW9tSDZzVG5vRzNKTjlrSEllSXlWUDZ2b1pqelNBOW9QNElJTmM2ZFNLRldPLVBKSkE2M2FZRnhvRG9EVWw5bTljcUVmUXZRVEltd3J6dXAxTUUzWWh0SkxoWlFXMmp3?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPQUtLU05ubVZ0TDBFTXRxeVhaR2RqM2xFTGV3X0dHY0pOYVpXODJtWGtMc1Y3Rnd6bUttQ2lqR28wWTRGbnVrSXlHSDdwS2ExOVBkM2JJNXlkNkR3YkF5VGhOeFdISlZHam1tV2w3c2NlNG1fV0p1YXd1S0JucHl5ZlFXNk1LczN5ZkNDeHY0RTA?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWltYkxXbmZZcEpZTWxIUElmRHNrYTZjT092UHBxSmF1N3Fkd2lXUGduQWxqTDVSbmwtS3Jkd2lVUV9Yc1J2Q0JxYldfa2VkUmo0Rk5Eb1ZQRF90UENkWW9MLTJsdE1JR1RSSFBqTThORzdreWdlOENkYzVvLUV1YVZFMWJGc09nNUpEaDRfNlZ4bmxaQllKUWZlWFl6RWdfeHc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxObThVMzV5SFRYVTBLWXJvT2RNLXVsYUdEWXNQWFJRdUxqaVFOWmZ1bEJnYXhWNFJzLXBXOHRXb0laeGFhb1gybVBRLWRsWkxZRDdtbHJDNHBtN3BqdWgwM2p4czVETUlTX1RBbkw2ZG1XS1ZRYi1XS1ctUzZ5Ti15S2xjVElqejFYTE1fR0hkdFd6M0JWWGE3azBvRUU0ZWFy?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQam1tcXFDVDlSNXdJTUxudng0WFA4cGh6Zko5bWJyaHVrc0Z4ZWRoZTJzcE9fbjNqRlZ5WE1vbVZkMmtPdHdNRy0zMkR2dTRzYjMtaG5sWWpQODVHV3BhcHlHZTc3SzV4aTRqSEhwazR0WWV0YjE4cjFRbHFyMWNDcW13dWdNMjRNTUI2LWprMkRncjFSYnpyZ2ZRVmEtXzVt?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQdzQ1WkFQNU93bHY5UGpxTTJON2dOSnhjdlo5NUJVR2tQanpOUHB0cV9jRjdVbU42Ni1JdGZuRGt2c3VQeEVMSG4talhXem90N09jeW81dGpqVEg4SS1IbGNhTHFuWGVzZURhQXJOV2Z4Z0FqN3NlMWV1MkpLTjFGMHZ0TU5SM29QVlEzVUpscWhQdUVQUTlBS01DaWFybFpSSW1NY0JBeHBUdlF6aTZHSXlFSzhWY09YRUJaMDJRLUJmVnpYSnF4Q2txdm0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
