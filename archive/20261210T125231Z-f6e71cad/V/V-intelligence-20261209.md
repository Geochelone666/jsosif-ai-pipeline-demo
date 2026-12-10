# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:13:37.722043+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 18, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 9 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 439.7200 |
| Return 1D (%) | 0.5143 |
| Return 1W (%) | 1.5262 |
| Return 1M (%) | 4.3524 |
| Return YTD (%) | 26.3663 |
| Return 1Y (%) | 35.7364 |
| Annualized volatility (%) | 23.2779 |
| Beta vs SPY | 0.3129 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.4337 |
| Downside deviation (rf=0, %) | 14.3593 |
| Sortino (rf=0) | 2.3241 |
| Historical VaR 95% (1D, %) | 1.8407 |
| Historical ES 95% (1D, %) | 2.9273 |
| Correlation vs SPY | 0.2033 |
| Tracking error vs SPY (%) | 25.0490 |
| P/E (trailing) | 35.69 |
| P/B | 22.94 |
| EV/EBITDA | 25.59 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.67 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.56 |
| MA50 | 408.5413 |
| Close vs MA50 (%) | 7.6317 |
| MA200 | 354.5295 |
| Close vs MA200 (%) | 24.0292 |
| RSI (14, Wilder) | 65.8221 |
| MACD (12,26) | 7.4484 |
| MACD signal (9) | 6.4951 |
| MACD histogram | 0.9533 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 439.7200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5143 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.5262 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.3524 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.3663 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 35.7364 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.2779 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.3593 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3241 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8407 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9273 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2033 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.0490 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3129 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4337 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.6657 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5597 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.6916 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 65.8221 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.9533 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.6317 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 24.0292 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa (V) Stock Could Still Be A Bargain After Its 113% Run
- Summary: Suggests potential upside for Visa stock after a strong run.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNVGpqclBuaGw0eTNKZ19yY0s2UV9LUmFsTmxQVzlnOFNvWUcwQ0piR29aaTV6ZWZaSGJvbFlDcVNZSmUwMnRLdHJKa3E0YXNteVg2TllpbkItblRoMEZON1lZNFhMZ1VHbExFWFNmS0dVdExvNU1WazN6OFZVcXZGQXNBQzlRcURmVHR5WGhhRTJqM2F4SHQzZlJaU0cwb0pUbk4telVYMElnSEk1eWRkTzV6WHRiWXItZExlSTR3TG1KUFBrSnfSAcsBQVVfeXFMUDJEVzFqUFpXOEttbmFaTUdaYXkwb2Q1OXlqR3ZKVnRRVDVyT3RVbWdhdmEzTGJsdXJxRWJiZnJUTWZ1ZHdsR0hWUk9wd0Q3Mmx0d2V4NnpuZEhfbks0VDZQYlo4SE55SG11NjJ6cC1na2JvR1NMQkJqbkRiNlpOOXFldzFHbTBNN2U0VWdIVGR4RWVBN1ZIY2VWaGdiV1ZhV0ktaXNMMGs4a1p0bmdYQmdTRFF4eS1BZ1pIMDZiV2dENXp5ekRJbTNMNjg?oc=5>

### Visa CFO: Trust Is “the Unlock” for Agentic Commerce. The Stock Is Already Up 23% This Year
- Summary: CFO highlights trust as key to growth, noting strong stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5>

### Investors Heavily Search Visa Inc. (V): Here is What You Need to Know
- Summary: Indicates growing investor interest in Visa.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNWnoxRDdJbTRlZlQwR1BwcjlKX1hIYjRjWExmOU5LSEpxX2E3dFU3Ti1YS0JqLWZ1ZV9jSWtpSl9NQ1dNU2NYa091RFAxMy1TMl85UHl1enl6T3hNUHNJRUNUNDREMHEzYVY5OFhfQTJ2VWYxSlkwYzh2OWtnd3ptLUNMTWVUNFpjc1E?oc=5>

### Visa data show under 2% of AI users account for over a quarter of observed AI-tool spending.
- Summary: Highlights high spending by a small AI user segment.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeG95eFNhanlVUENQeVNaNnd0NUVxT0E1Snhid2Q1VHlPTFhBVnpSLS1YYUhmX01adnJHcUxHSnZJNE8yOV9KTWhNbVRRUk5YV1N1VE9zWEtUcXBCeXVqb0JodnppV24tRmxyWXRHTW56U1p2ajZJeU5FOVY4WktDWVhJSTdBbnVtYnM3eUxxZm9MaWZlNFRIamtNeGkzZFcwd0FqaHIxa0NtdHMyYklRQ3pyWHVaU2kxY1RB?oc=5>

### Visa: AI business builders are under 2% of AI users but account for over a quarter of AI-tool spend.
- Summary: Shows AI business builders drive significant AI-tool spend.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQTDJMVEFjN1F1cHFSdUJaTC1XOXd0enVza0YwZkJxV0pHNnV6Nmdka3dfRmFPYmtGekpOX2tDWjQwSk9nRGxqaVpnRVdfVjFaeWxhUnkzam5Qc2Z1T2RLeWFJSTdrQl9hcmlNeVRISnYtWG1uMlF2NEhlTkFCd1BsUEV2OThCMmpzYzJGMFNiNVFKNGptazlLLUNoaGdqUTRfSnJ0ZllBU1FHa3daWTFpdW9CUQ?oc=5>

### 1 Reason to Buy Visa Stock as Holiday Shopping Hits a Record
- Summary: Holiday shopping surge boosts Visa’s transaction volume, supporting higher revenue.
- Date: 2026-12-06 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNb0hqcjRMdGlWaXNwMFV0aDNIWC1waHlwVmFORGJrN2ZiYV91c2U3YVAweVNxeGhxVjdPajBaMUVIbzVOZEQ5aVpUVTZ3NTRYUnRHRE5JVndDRXd3WEZsY3cwdFRyaTlIaFpOTHhCZ01QMDBmYmFXdmxaQkdXQkhDSDJKWlZJRkRiOTBoSg?oc=5>

### Visa (V) CEO Ryan McInerney earned 61,887 performance shares and separately sold 5,875 under a trading plan.
- Summary: CEO Ryan McInerney received 61,887 performance shares and sold 5,875 shares under a trading plan, reflecting executive compensation and liquidity management.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPX0FVNmRtM0hTWjl3eXV2NHVsRlNoMjFtaUctX1RkYXE5dVk3M0RIWkFIX1lDZHprTHRyNU5SdnRYWTZPT05Db2JqX3ZieEEtMGo0eThqQmc0bThfbVRHc2s2WndSMkd0RXFGUW55UFRvNWV1Q2xMcWhNSU1ZSHZDdVI1VC16elRjNThzU0xoanN5NDMwV0NFV0NXa1hmV0tP?oc=5>

### Here’s Why Visa is Among the Stocks Billionaire Seth Klarman Trusts With Nearly His Entire 13F Portfolio
- Summary: Seth Klarman heavily invests in Visa, indicating strong confidence in the company.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOc1BYMnIxSGhwbVZ0aGtzLVhaZGJOVU1KekhRSng5SXByVFJhNDdIV1hBVmx1TUtnNmtJWmswZWpxdDA2RTFfUU5weHlNeUhDZEh3RFk2U1pmcWVtNm85NncwWUlhWGFmRUhvTjYyZGYtc1J1cmRFNUpybjc1LVROcFZ0dUdtVG8zU0ZONkxTWkhyLXRFOVQxUWdROENPd2c?oc=5>

### An earned performance award at Visa (V) converted into 28,202 Class A common shares for CFO Chris Suh.
- Summary: CFO Chris Suh received a large share award, boosting executive ownership.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNeUthbWtUWGx5Q2xQa3FiN2x4cElhYWE2NXZDY2hnOW9UMzZwdlZZTkZmTHRYYnhYbFVMM3hqVER4SVRndFJwcUF3NHo2YkpOWVJZZFVLZHVYTE54NUdfMFg2cXB5QkplRGNHR0lGaHA2dmRLN1NxU1ZrdHBIdjFPR3R5RF82am1ERy1INXlGRmxaUi1pUmNkNHpSMjk3di1q?oc=5>

### Visa (V) technology president Rajat Taneja earned 39,169 shares based on three years of performance.
- Summary: President Rajat Taneja received a substantial share award, increasing executive stake.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQRm1iMGJzczJRZzRxekF1aHpTbzc0enBWV0labElRU2c0THFnWEdBQ2lTeERXVUJrM3F3QkVoUlZuV3Jza0RydDBzeHh0dzMyN1l2eHMxbnNvU2xxTHdvSnVJYk41UzA1ZjM1M1BLOV9nR2Jxbk1rVHJhSzYwRGNjN3B3R0ZpdktRRmtrOG5vR2dNZmZabFBLRjh4NTdXR21L?oc=5>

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

### Visa (V): A Payments Compounder Adapting to Stablecoins
- Summary: Visa is expanding its payment services to include stablecoin integration, enhancing transaction speed and reducing volatility for merchants and consumers.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWltYkxXbmZZcEpZTWxIUElmRHNrYTZjT092UHBxSmF1N3Fkd2lXUGduQWxqTDVSbmwtS3Jkd2lVUV9Yc1J2Q0JxYldfa2VkUmo0Rk5Eb1ZQRF90UENkWW9MLTJsdE1JR1RSSFBqTThORzdreWdlOENkYzVvLUV1YVZFMWJGc09nNUpEaDRfNlZ4bmxaQllKUWZlWFl6RWdfeHc?oc=5>

### Visa Inc. (V) Stock Forecasts
- Summary: Provides projected performance metrics for Visa's stock.
- Date: 2026-12-07 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPQUtLU05ubVZ0TDBFTXRxeVhaR2RqM2xFTGV3X0dHY0pOYVpXODJtWGtMc1Y3Rnd6bUttQ2lqR28wWTRGbnVrSXlHSDdwS2ExOVBkM2JJNXlkNkR3YkF5VGhOeFdISlZHam1tV2w3c2NlNG1fV0p1YXd1S0JucHl5ZlFXNk1LczN5ZkNDeHY0RTA?oc=5>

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

### Visa (V), What Is Behind The Fresh Attention?
- Summary: New developments or initiatives are attracting investor interest.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWUVoMGx3RHREODVLU2xqckVvT2tleVFUNGpBRWFoSFd1V2lfa1piWlhmTmsxR1JSSGI3SW9tSDZzVG5vRzNKTjlrSEllSXlWUDZ2b1pqelNBOW9QNElJTmM2ZFNLRldPLVBKSkE2M2FZRnhvRG9EVWw5bTljcUVmUXZRVEltd3J6dXAxTUUzWWh0SkxoWlFXMmp3?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **35.69** | **22.94** | **25.59** | **13.20** | **819,769,638,912.00 USD** | **35.74** |
| MA | 35.30 | 87.40 | 26.18 | 14.00 | 589,524,893,696.00 USD | 26.70 |
| PYPL | 10.84 | 2.44 | 7.85 | 2.00 | 47,189,700,608.00 USD | -5.48 |
| AXP | 17.45 | 5.84 | N/A | 11.30 | 209,024,466,944.00 USD | -13.38 |

Peers fetched as_of: 2026-12-09; V reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMixgFBVV95cUxNVGpqclBuaGw0eTNKZ19yY0s2UV9LUmFsTmxQVzlnOFNvWUcwQ0piR29aaTV6ZWZaSGJvbFlDcVNZSmUwMnRLdHJKa3E0YXNteVg2TllpbkItblRoMEZON1lZNFhMZ1VHbExFWFNmS0dVdExvNU1WazN6OFZVcXZGQXNBQzlRcURmVHR5WGhhRTJqM2F4SHQzZlJaU0cwb0pUbk4telVYMElnSEk1eWRkTzV6WHRiWXItZExlSTR3TG1KUFBrSnfSAcsBQVVfeXFMUDJEVzFqUFpXOEttbmFaTUdaYXkwb2Q1OXlqR3ZKVnRRVDVyT3RVbWdhdmEzTGJsdXJxRWJiZnJUTWZ1ZHdsR0hWUk9wd0Q3Mmx0d2V4NnpuZEhfbks0VDZQYlo4SE55SG11NjJ6cC1na2JvR1NMQkJqbkRiNlpOOXFldzFHbTBNN2U0VWdIVGR4RWVBN1ZIY2VWaGdiV1ZhV0ktaXNMMGs4a1p0bmdYQmdTRFF4eS1BZ1pIMDZiV2dENXp5ekRJbTNMNjg?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOMGw5MkVONGVXczlFM0VaX2hxdHpqNzh3MzFXMk9na1h5OTNtSXV6dkVObWZ2Q0tFMkJwdl8wVWJJQV9hb1JqVzl3YWplN3MwbTZRd0ZyQzRFVmE5VkoyeXctcC1ZcHA3SUNPUWs5d01TNkw2V1BGYjdidHBoS25Dbm1mOTZuQU1OOVF4NXBxWmJIdFlOVlhXSkdEZHlDZ2dIeUhwSHV3OFhwLWtSLVJWVDRB?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNWnoxRDdJbTRlZlQwR1BwcjlKX1hIYjRjWExmOU5LSEpxX2E3dFU3Ti1YS0JqLWZ1ZV9jSWtpSl9NQ1dNU2NYa091RFAxMy1TMl85UHl1enl6T3hNUHNJRUNUNDREMHEzYVY5OFhfQTJ2VWYxSlkwYzh2OWtnd3ptLUNMTWVUNFpjc1E?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeG95eFNhanlVUENQeVNaNnd0NUVxT0E1Snhid2Q1VHlPTFhBVnpSLS1YYUhmX01adnJHcUxHSnZJNE8yOV9KTWhNbVRRUk5YV1N1VE9zWEtUcXBCeXVqb0JodnppV24tRmxyWXRHTW56U1p2ajZJeU5FOVY4WktDWVhJSTdBbnVtYnM3eUxxZm9MaWZlNFRIamtNeGkzZFcwd0FqaHIxa0NtdHMyYklRQ3pyWHVaU2kxY1RB?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQTDJMVEFjN1F1cHFSdUJaTC1XOXd0enVza0YwZkJxV0pHNnV6Nmdka3dfRmFPYmtGekpOX2tDWjQwSk9nRGxqaVpnRVdfVjFaeWxhUnkzam5Qc2Z1T2RLeWFJSTdrQl9hcmlNeVRISnYtWG1uMlF2NEhlTkFCd1BsUEV2OThCMmpzYzJGMFNiNVFKNGptazlLLUNoaGdqUTRfSnJ0ZllBU1FHa3daWTFpdW9CUQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNb0hqcjRMdGlWaXNwMFV0aDNIWC1waHlwVmFORGJrN2ZiYV91c2U3YVAweVNxeGhxVjdPajBaMUVIbzVOZEQ5aVpUVTZ3NTRYUnRHRE5JVndDRXd3WEZsY3cwdFRyaTlIaFpOTHhCZ01QMDBmYmFXdmxaQkdXQkhDSDJKWlZJRkRiOTBoSg?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPX0FVNmRtM0hTWjl3eXV2NHVsRlNoMjFtaUctX1RkYXE5dVk3M0RIWkFIX1lDZHprTHRyNU5SdnRYWTZPT05Db2JqX3ZieEEtMGo0eThqQmc0bThfbVRHc2s2WndSMkd0RXFGUW55UFRvNWV1Q2xMcWhNSU1ZSHZDdVI1VC16elRjNThzU0xoanN5NDMwV0NFV0NXa1hmV0tP?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOc1BYMnIxSGhwbVZ0aGtzLVhaZGJOVU1KekhRSng5SXByVFJhNDdIV1hBVmx1TUtnNmtJWmswZWpxdDA2RTFfUU5weHlNeUhDZEh3RFk2U1pmcWVtNm85NncwWUlhWGFmRUhvTjYyZGYtc1J1cmRFNUpybjc1LVROcFZ0dUdtVG8zU0ZONkxTWkhyLXRFOVQxUWdROENPd2c?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNeUthbWtUWGx5Q2xQa3FiN2x4cElhYWE2NXZDY2hnOW9UMzZwdlZZTkZmTHRYYnhYbFVMM3hqVER4SVRndFJwcUF3NHo2YkpOWVJZZFVLZHVYTE54NUdfMFg2cXB5QkplRGNHR0lGaHA2dmRLN1NxU1ZrdHBIdjFPR3R5RF82am1ERy1INXlGRmxaUi1pUmNkNHpSMjk3di1q?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQRm1iMGJzczJRZzRxekF1aHpTbzc0enBWV0labElRU2c0THFnWEdBQ2lTeERXVUJrM3F3QkVoUlZuV3Jza0RydDBzeHh0dzMyN1l2eHMxbnNvU2xxTHdvSnVJYk41UzA1ZjM1M1BLOV9nR2Jxbk1rVHJhSzYwRGNjN3B3R0ZpdktRRmtrOG5vR2dNZmZabFBLRjh4NTdXR21L?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOYklRV05heEEyRUFEWEVzNWhpRHg0Tm5NeklGSG1RbkY4N3JaWWpLUWtqZE01b2VFQUhCdzVBOG1PZjRHMXJJVEVYN3N6M2U0RFJZVmFRQ3JfdkVqN0hCa2dGYVdxcUp5NmVUNWNFVGFaejVIS3RSNjdTVnpLRklkQThpTFJIN0k3dGFiS3FTUFVoeG9ZMVl6bkRWR0loVXZM?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOExjWjNDcllUNkp4WmVIdkpmWTRiUHRla1AxNlV0bHRsZG4yOEVyNVYxb2dWdk93RE93RkJJRXpoN1ZnNXA3RWJDSjl1UUtRTDJGWGJzdEhOTUdwR3JieUxLRmtEb3hJQW9uZklIclJZTWcyaWlNMmRManctRlBCOGliTmM5T1BtUml0OGtYWTV2Zw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxORHV0NTEya2Z0OVR1TkpFMXhjcW9XVGxtMDZvaGNOZDI0cHEtMlRvalVVQUJWaldaRlAyZk5qXzMzTUszUUZSZ3RUN1U1cTdPUms2Uk42SmlPcE1XaXU5d0VmYjF3bWx5M3pubW13OUt1YXN1aTZ4V3JhdEFHOGNCcEROeUlSNTQyQjd4eVgzZTRDVjlmMGlBXy1DY0VxX0Y4TnJGRVRuWjAxZjBuOXc?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPdWltYkxXbmZZcEpZTWxIUElmRHNrYTZjT092UHBxSmF1N3Fkd2lXUGduQWxqTDVSbmwtS3Jkd2lVUV9Yc1J2Q0JxYldfa2VkUmo0Rk5Eb1ZQRF90UENkWW9MLTJsdE1JR1RSSFBqTThORzdreWdlOENkYzVvLUV1YVZFMWJGc09nNUpEaDRfNlZ4bmxaQllKUWZlWFl6RWdfeHc?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPQUtLU05ubVZ0TDBFTXRxeVhaR2RqM2xFTGV3X0dHY0pOYVpXODJtWGtMc1Y3Rnd6bUttQ2lqR28wWTRGbnVrSXlHSDdwS2ExOVBkM2JJNXlkNkR3YkF5VGhOeFdISlZHam1tV2w3c2NlNG1fV0p1YXd1S0JucHl5ZlFXNk1LczN5ZkNDeHY0RTA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxObThVMzV5SFRYVTBLWXJvT2RNLXVsYUdEWXNQWFJRdUxqaVFOWmZ1bEJnYXhWNFJzLXBXOHRXb0laeGFhb1gybVBRLWRsWkxZRDdtbHJDNHBtN3BqdWgwM2p4czVETUlTX1RBbkw2ZG1XS1ZRYi1XS1ctUzZ5Ti15S2xjVElqejFYTE1fR0hkdFd6M0JWWGE3azBvRUU0ZWFy?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOR1NvZC1nOWRremZ4aTJOcVg2enZxQkRHT3poS05GSF9VekFUZ3FEWGptajduYmRjY2ctZHM2WjFoeG9KeURGLWlWeEJQVHhnYlBGblFpdzd1TWFhdUU2S1VJMk9kOWRoT3JtSnU3Qkx2WWRCd1l6cWs0cjhNMUN3MVRobXlaNnJOX0xEVndyT3FIdmwwYW9JSU41SnYwOUkwUW51Yl9RLU1DVVN2bnRXQS13?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQam1tcXFDVDlSNXdJTUxudng0WFA4cGh6Zko5bWJyaHVrc0Z4ZWRoZTJzcE9fbjNqRlZ5WE1vbVZkMmtPdHdNRy0zMkR2dTRzYjMtaG5sWWpQODVHV3BhcHlHZTc3SzV4aTRqSEhwazR0WWV0YjE4cjFRbHFyMWNDcW13dWdNMjRNTUI2LWprMkRncjFSYnpyZ2ZRVmEtXzVt?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWUVoMGx3RHREODVLU2xqckVvT2tleVFUNGpBRWFoSFd1V2lfa1piWlhmTmsxR1JSSGI3SW9tSDZzVG5vRzNKTjlrSEllSXlWUDZ2b1pqelNBOW9QNElJTmM2ZFNLRldPLVBKSkE2M2FZRnhvRG9EVWw5bTljcUVmUXZRVEltd3J6dXAxTUUzWWh0SkxoWlFXMmp3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
