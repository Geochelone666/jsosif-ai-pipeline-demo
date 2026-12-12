# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:40:14.864891+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 1, 'ai': 14, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 10 named publishers; 1 exact duplicates; 17 HTTPS source links; largest publisher share 29.41%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 429.4000 |
| Return 1D (%) | -0.2578 |
| Return 1W (%) | -0.3643 |
| Return 1M (%) | 0.9047 |
| Return YTD (%) | 23.4006 |
| Return 1Y (%) | 25.2143 |
| Annualized volatility (%) | 22.5964 |
| Beta vs SPY | 0.3249 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.1114 |
| Downside deviation (rf=0, %) | 14.5122 |
| Sortino (rf=0) | 1.7305 |
| Historical VaR 95% (1D, %) | 1.8751 |
| Historical ES 95% (1D, %) | 2.9444 |
| Correlation vs SPY | 0.2215 |
| Tracking error vs SPY (%) | 24.3649 |
| P/E (trailing) | 34.85 |
| P/B | 22.40 |
| EV/EBITDA | 25.06 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.06 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.62 |
| MA50 | 411.3825 |
| Close vs MA50 (%) | 4.3797 |
| MA200 | 355.6988 |
| Close vs MA200 (%) | 20.7201 |
| RSI (14, Wilder) | 55.6540 |
| MACD (12,26) | 6.4182 |
| MACD signal (9) | 6.5549 |
| MACD histogram | -0.1367 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 429.4000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2578 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.3643 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.9047 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.4006 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.2143 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.5964 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.5122 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7305 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8751 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9444 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2215 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.3649 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3249 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1114 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.0634 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6212 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.8539 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.6540 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1367 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.3797 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 20.7201 -> Clearly above the moving-average trend level.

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

### Visa data show under 2% of AI users account for over a quarter of observed AI-tool spending.
- Summary: Highlights high spending by a small AI user segment.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeG95eFNhanlVUENQeVNaNnd0NUVxT0E1Snhid2Q1VHlPTFhBVnpSLS1YYUhmX01adnJHcUxHSnZJNE8yOV9KTWhNbVRRUk5YV1N1VE9zWEtUcXBCeXVqb0JodnppV24tRmxyWXRHTW56U1p2ajZJeU5FOVY4WktDWVhJSTdBbnVtYnM3eUxxZm9MaWZlNFRIamtNeGkzZFcwd0FqaHIxa0NtdHMyYklRQ3pyWHVaU2kxY1RB?oc=5>

### Visa CFO: Trust Is “the Unlock” for Agentic Commerce. The Stock Is Already Up 23% This Year
- Summary: CFO highlights trust as key to growth, noting strong stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5>

### Visa: AI business builders are under 2% of AI users but account for over a quarter of AI-tool spend.
- Summary: Shows AI business builders drive significant AI-tool spend.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQTDJMVEFjN1F1cHFSdUJaTC1XOXd0enVza0YwZkJxV0pHNnV6Nmdka3dfRmFPYmtGekpOX2tDWjQwSk9nRGxqaVpnRVdfVjFaeWxhUnkzam5Qc2Z1T2RLeWFJSTdrQl9hcmlNeVRISnYtWG1uMlF2NEhlTkFCd1BsUEV2OThCMmpzYzJGMFNiNVFKNGptazlLLUNoaGdqUTRfSnJ0ZllBU1FHa3daWTFpdW9CUQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa (V) Stock Looks Near Fair Value Today
- Summary: Visa (V) Stock Looks Near Fair Value Today
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNOExjWjNDcllUNkp4WmVIdkpmWTRiUHRla1AxNlV0bHRsZG4yOEVyNVYxb2dWdk93RE93RkJJRXpoN1ZnNXA3RWJDSjl1UUtRTDJGWGJzdEhOTUdwR3JieUxLRmtEb3hJQW9uZklIclJZTWcyaWlNMmRManctRlBCOGliTmM5T1BtUml0OGtYWTV2Zw?oc=5>

### What Could Visa Stock Be Worth Three Years From Now?
- Summary: Speculative analysis projecting Visa's future stock value over a three-year horizon.
- Date: 2026-12-07 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxORHV0NTEya2Z0OVR1TkpFMXhjcW9XVGxtMDZvaGNOZDI0cHEtMlRvalVVQUJWaldaRlAyZk5qXzMzTUszUUZSZ3RUN1U1cTdPUms2Uk42SmlPcE1XaXU5d0VmYjF3bWx5M3pubW13OUt1YXN1aTZ4V3JhdEFHOGNCcEROeUlSNTQyQjd4eVgzZTRDVjlmMGlBXy1DY0VxX0Y4TnJGRVRuWjAxZjBuOXc?oc=5>

### Wells Fargo Reaffirms Their Buy Rating on Visa (V)
- Summary: Wells Fargo maintains a buy rating for Visa, signaling confidence in the company's financial performance and growth prospects.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQdzQ1WkFQNU93bHY5UGpxTTJON2dOSnhjdlo5NUJVR2tQanpOUHB0cV9jRjdVbU42Ni1JdGZuRGt2c3VQeEVMSG4talhXem90N09jeW81dGpqVEg4SS1IbGNhTHFuWGVzZURhQXJOV2Z4Z0FqN3NlMWV1MkpLTjFGMHZ0TU5SM29QVlEzVUpscWhQdUVQUTlBS01DaWFybFpSSW1NY0JBeHBUdlF6aTZHSXlFSzhWY09YRUJaMDJRLUJmVnpYSnF4Q2txdm0?oc=5>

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

### Visa, Top Picks For 2027 With Upside To 56% — And What We Think
- Summary: Analysts project Visa’s stock could rise 56% by 2027 based on growth prospects.
- Date: 2026-12-11 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPZ1kxWGl3MzNHZDRVcmpNOWZTSGNfbnpjV0RWRXdINXcxOHpOMHgwMGhPYURIRUdrMmFlbGlNUERuNWdfNmVKa2xqTmtPVm84dWZYamNvc05sNVlQVVJnMUM3SktKMGJRM29IY3ZxVUcxd3Y3WXY3NExwdG1ma3k5cUJIRHRkWm9rcy1mV3ZRd0hHSDg?oc=5>

### Visa Inc. (V) Stock Forecasts
- Summary: Forecasts suggest a bullish outlook for Visa’s shares.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQU2lIOHBMaXQ2Vmo1V2lVYTMtWWVQcjYxTTYycV94RDZqYmhpODhhS0NmTHprZ3dfQ0dTdGdCV0c5M3RXOW0xZTBnVHRSNEFaUS1OR00yWnJ5M3lLODZFaWcxMXh3QVpnYVVGcllqVmZmYjhUelZUTG43R2dRRy1Kam83dEsxVGR0NURtSjhCYw?oc=5>

### Analysts Offer Insights on Financial Companies: AFLAC (AFL) and Visa (V)
- Summary: Analysts discuss Visa’s performance among financial peers.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxOby1vRHRxLUZfNDkydllwRmxqTzBJalBBMU1rMV8xcmRQcW1UX0U2aXVldjZKc3RtcUZTbFpqNUpZcXFWaDdKRE9tVzl4WjdZUTRCMElfWW02UWl5OGwzelpQZ0NUMGVPMnZnNUVqRUhiV1BXSEV2MTJNT3VpbnhONXRMbW9PeVZtYTBtTmpCaWFvamI0UzNQb3dVTmdtZmVQZXFyS1hFdGVQQ0VKYlFFLUJfY1ZYWGRmWklRanlxRFIwTjc1SXA2N0V6Umh0alhVajRUNXZjU2FySmg2ZzluLUtWVQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.85** | **22.40** | **25.06** | **13.20** | **800,530,038,784.00 USD** | **25.21** |
| MA | 34.50 | 85.41 | 25.68 | 14.00 | 576,134,905,856.00 USD | 18.14 |
| PYPL | 10.59 | 2.38 | 7.56 | 2.00 | 46,093,230,080.00 USD | -9.04 |
| AXP | 16.83 | 5.63 | N/A | 11.30 | 201,514,287,104.00 USD | -21.04 |

Peers fetched as_of: 2026-12-11; V reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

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
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeG95eFNhanlVUENQeVNaNnd0NUVxT0E1Snhid2Q1VHlPTFhBVnpSLS1YYUhmX01adnJHcUxHSnZJNE8yOV9KTWhNbVRRUk5YV1N1VE9zWEtUcXBCeXVqb0JodnppV24tRmxyWXRHTW56U1p2ajZJeU5FOVY4WktDWVhJSTdBbnVtYnM3eUxxZm9MaWZlNFRIamtNeGkzZFcwd0FqaHIxa0NtdHMyYklRQ3pyWHVaU2kxY1RB?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQTDJMVEFjN1F1cHFSdUJaTC1XOXd0enVza0YwZkJxV0pHNnV6Nmdka3dfRmFPYmtGekpOX2tDWjQwSk9nRGxqaVpnRVdfVjFaeWxhUnkzam5Qc2Z1T2RLeWFJSTdrQl9hcmlNeVRISnYtWG1uMlF2NEhlTkFCd1BsUEV2OThCMmpzYzJGMFNiNVFKNGptazlLLUNoaGdqUTRfSnJ0ZllBU1FHa3daWTFpdW9CUQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOExjWjNDcllUNkp4WmVIdkpmWTRiUHRla1AxNlV0bHRsZG4yOEVyNVYxb2dWdk93RE93RkJJRXpoN1ZnNXA3RWJDSjl1UUtRTDJGWGJzdEhOTUdwR3JieUxLRmtEb3hJQW9uZklIclJZTWcyaWlNMmRManctRlBCOGliTmM5T1BtUml0OGtYWTV2Zw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxORHV0NTEya2Z0OVR1TkpFMXhjcW9XVGxtMDZvaGNOZDI0cHEtMlRvalVVQUJWaldaRlAyZk5qXzMzTUszUUZSZ3RUN1U1cTdPUms2Uk42SmlPcE1XaXU5d0VmYjF3bWx5M3pubW13OUt1YXN1aTZ4V3JhdEFHOGNCcEROeUlSNTQyQjd4eVgzZTRDVjlmMGlBXy1DY0VxX0Y4TnJGRVRuWjAxZjBuOXc?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQdzQ1WkFQNU93bHY5UGpxTTJON2dOSnhjdlo5NUJVR2tQanpOUHB0cV9jRjdVbU42Ni1JdGZuRGt2c3VQeEVMSG4talhXem90N09jeW81dGpqVEg4SS1IbGNhTHFuWGVzZURhQXJOV2Z4Z0FqN3NlMWV1MkpLTjFGMHZ0TU5SM29QVlEzVUpscWhQdUVQUTlBS01DaWFybFpSSW1NY0JBeHBUdlF6aTZHSXlFSzhWY09YRUJaMDJRLUJmVnpYSnF4Q2txdm0?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWltYkxXbmZZcEpZTWxIUElmRHNrYTZjT092UHBxSmF1N3Fkd2lXUGduQWxqTDVSbmwtS3Jkd2lVUV9Yc1J2Q0JxYldfa2VkUmo0Rk5Eb1ZQRF90UENkWW9MLTJsdE1JR1RSSFBqTThORzdreWdlOENkYzVvLUV1YVZFMWJGc09nNUpEaDRfNlZ4bmxaQllKUWZlWFl6RWdfeHc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxObThVMzV5SFRYVTBLWXJvT2RNLXVsYUdEWXNQWFJRdUxqaVFOWmZ1bEJnYXhWNFJzLXBXOHRXb0laeGFhb1gybVBRLWRsWkxZRDdtbHJDNHBtN3BqdWgwM2p4czVETUlTX1RBbkw2ZG1XS1ZRYi1XS1ctUzZ5Ti15S2xjVElqejFYTE1fR0hkdFd6M0JWWGE3azBvRUU0ZWFy?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPZ1kxWGl3MzNHZDRVcmpNOWZTSGNfbnpjV0RWRXdINXcxOHpOMHgwMGhPYURIRUdrMmFlbGlNUERuNWdfNmVKa2xqTmtPVm84dWZYamNvc05sNVlQVVJnMUM3SktKMGJRM29IY3ZxVUcxd3Y3WXY3NExwdG1ma3k5cUJIRHRkWm9rcy1mV3ZRd0hHSDg?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQU2lIOHBMaXQ2Vmo1V2lVYTMtWWVQcjYxTTYycV94RDZqYmhpODhhS0NmTHprZ3dfQ0dTdGdCV0c5M3RXOW0xZTBnVHRSNEFaUS1OR00yWnJ5M3lLODZFaWcxMXh3QVpnYVVGcllqVmZmYjhUelZUTG43R2dRRy1Kam83dEsxVGR0NURtSjhCYw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPQUtLU05ubVZ0TDBFTXRxeVhaR2RqM2xFTGV3X0dHY0pOYVpXODJtWGtMc1Y3Rnd6bUttQ2lqR28wWTRGbnVrSXlHSDdwS2ExOVBkM2JJNXlkNkR3YkF5VGhOeFdISlZHam1tV2w3c2NlNG1fV0p1YXd1S0JucHl5ZlFXNk1LczN5ZkNDeHY0RTA?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxOby1vRHRxLUZfNDkydllwRmxqTzBJalBBMU1rMV8xcmRQcW1UX0U2aXVldjZKc3RtcUZTbFpqNUpZcXFWaDdKRE9tVzl4WjdZUTRCMElfWW02UWl5OGwzelpQZ0NUMGVPMnZnNUVqRUhiV1BXSEV2MTJNT3VpbnhONXRMbW9PeVZtYTBtTmpCaWFvamI0UzNQb3dVTmdtZmVQZXFyS1hFdGVQQ0VKYlFFLUJfY1ZYWGRmWklRanlxRFIwTjc1SXA2N0V6Umh0alhVajRUNXZjU2FySmg2ZzluLUtWVQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
