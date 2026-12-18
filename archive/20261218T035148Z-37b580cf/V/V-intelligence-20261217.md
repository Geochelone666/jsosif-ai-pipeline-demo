# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:10:17.379045+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 11 named publishers; 1 exact duplicates; 15 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 423.6400 |
| Return 1D (%) | 1.1171 |
| Return 1W (%) | -1.5958 |
| Return 1M (%) | 1.6484 |
| Return YTD (%) | 21.7453 |
| Return 1Y (%) | 23.9722 |
| Annualized volatility (%) | 22.7796 |
| Beta vs SPY | 0.3398 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.0603 |
| Downside deviation (rf=0, %) | 14.7527 |
| Sortino (rf=0) | 1.6373 |
| Historical VaR 95% (1D, %) | 1.9864 |
| Historical ES 95% (1D, %) | 3.0086 |
| Correlation vs SPY | 0.2357 |
| Tracking error vs SPY (%) | 24.4713 |
| P/E (trailing) | 34.39 |
| P/B | 22.10 |
| EV/EBITDA | 24.66 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 24.72 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.66 |
| MA50 | 415.7417 |
| Close vs MA50 (%) | 1.8998 |
| MA200 | 357.7677 |
| Close vs MA200 (%) | 18.4120 |
| RSI (14, Wilder) | 50.8706 |
| MACD (12,26) | 2.9425 |
| MACD signal (9) | 4.9855 |
| MACD histogram | -2.0430 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 423.6400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1171 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.5958 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.6484 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 21.7453 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 23.9722 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.7796 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7527 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6373 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.9864 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0086 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2357 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.4713 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3398 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0603 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.7159 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6568 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.3864 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.8706 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.0430 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.8998 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 18.4120 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa (NYSE:V) Stock Price Up 1.1% - Here's Why
- Summary: Visa (NYSE:V) Stock Price Up 1.1% - Here's Why
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQa05MM3A5RlI5YlRSVng1WWRYVzlqVmRuMjU4ZGp1UXRRVmRna2RwdTJkNXJpYTFNYVB1cjNzZ3dMb3RKLWsxaHF5VExKWHFXUllJa0d1N3pCZ0ZWU1dtWkdzak5LMHJuT1ViVEZ4dkNDcU9NQ3Qyd0FtQURuQ3E2blVMY2o0QXZxdGNrNDlTdGVJV2NFOEd6Yjdfb1dENlll?oc=5>

### Visa Tap to Phone Tops 1 Billion Transactions in 2026
- Summary: Visa’s tap‑to‑phone transactions surpassed 1 billion in 2026, indicating strong product adoption and revenue growth potential.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPSnpPYTBpNW1pSlBFYWRFUjl2UHVmcGtHMHA0WXdmMzBIbnh2UWV0Z0pBVDVxbUFsT19KODNHaUJjeVhwVE5yR3FOT3BmVl85V1FZeUxzemRsdzhCd3NvaHFMUk0yblU0a3h3c3czVVdVLWdZUFd4bEVDdV9mU2JEQ1psMVlfYnVxZXZTY3dtSTRPa3pTTXhwVkRfUkk4YmZMM0h6Nk9HN0JxbTVhNFFrdWphOGI?oc=5>

### Visa to Sponsor Rawayana’s 3 Comeback Shows in Venezuela
- Summary: Visa sponsors entertainment shows in Venezuela, boosting brand visibility.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNU0ZCaDNNMHdOMlZPMUJMSDNOTy00dVNOeUZIOHZrV3JzeklPX0kwWENQTGlRT0RZTUtNZFlSa3NRVmd0QkdnZTdnYmd3ZWZLc1l2UDNPSmNPRjV6ZDQ2dDl2dDdJSnpILVdxcGFhUGNwSkRvR3FMaW5lc3VqZDgxR2d2cGhCNjJkTFVLMy1sQW55WlNpTnVfNC1FV0pSMGM1Ujd4WWRkbXYtTnNscVNiS2x3?oc=5>

### Visa CEO McInerney’s Trust Gifts 16,820 Shares
- Summary: CEO gifts shares to trust, reflecting confidence in company value.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOaXJQOGszYmJfM09PZ0hIQ0MtMERfZUdERm1MZm55TUNzMkVDQ3Ftang4ZVdhamxUWG5SbWtMSlJfSDRQcGpYZS01N1dyb0N2NnVTYnF6M3JQb1dPR09zSHBud0lJcVRhOHJKNHI5U1JuVDZtUlRsNU9lV3RVeUstRDRCMm9PczNJM0pmaVZhLWVnR1hWSnNxQjlCOEZRTjZO?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Visa (V) Stock Sees Modest Fair Value Lift After Higher Analyst Targets
- Summary: Visa (V) Stock Sees Modest Fair Value Lift After Higher Analyst Targets
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNOFllZ3k2ai1jZi1vQUhiTUI0dG9QU1ktOTV0QllnelhmR2hadGZMVWpFWndLblZVYW5CT0E3UVI5UmhZVi0zeldmOTBhd0tONHNuVGZ4dmc1c04xaEgxcExMTzRsazlFMWhTZ2plcTZvREVNTER1RUg2eHlDMTRWVmZvREROUllLUDBrbDRlOXExeGc?oc=5>

### Visa Raised Its Dividend 16% After Buying Back $20.5 Billion of Stock
- Summary: Visa Raised Its Dividend 16% After Buying Back $20.5 Billion of Stock
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQLTRaUDlkbXo1TG91OTdTTUJJQlhhc3d3elB4NEp6V19xY3djamZxdjVjT2NqZEt1ODVBTHQ2SjFJbjE2M2E5dzN3dkxyaGVpTWNXYTRPSkxaR3V0am5BVXhHNUo4R3VJTjJ6X0JTcUU0dEI0c04xMHh6TjJzbW1QWnlmV1NIRDNSRjNrc3RBSUpnT094N1lnMmJSUWxOZWJ5X2RTQzN5QS1qVUw1TTl0NnpNZw?oc=5>

### Visa, Top Picks For 2027 With Upside To 56% — And What We Think
- Summary: Analysts project Visa’s stock could rise 56% by 2027 based on growth prospects.
- Date: 2026-12-11 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPZ1kxWGl3MzNHZDRVcmpNOWZTSGNfbnpjV0RWRXdINXcxOHpOMHgwMGhPYURIRUdrMmFlbGlNUERuNWdfNmVKa2xqTmtPVm84dWZYamNvc05sNVlQVVJnMUM3SktKMGJRM29IY3ZxVUcxd3Y3WXY3NExwdG1ma3k5cUJIRHRkWm9rcy1mV3ZRd0hHSDg?oc=5>

### Visa vs. Mastercard: Which Payment Stock Looks Better Going Into 2027?
- Summary: Comparison of Visa and Mastercard prospects for 2027.
- Date: 2026-12-17 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOUlV1NjA3TnRGYTBBWGpyemlkc2xYcWtXVXZKM1ZOOXNBd3pKcmJDU0I2RDlKLUJuVFNuX3NKWWVZM2xXcjhLaEhzcGpDaFVPWVY2Wml5cngxa1Vhdk0zRE9USkN5SUNnNUpMbEhaVzdrM2lmWnVCRVJqU1o1dnNTdXp2alpEaUNtc0ZMUFBESVFTV2JYSEhETXd3?oc=5>

### Visa Inc. (V) Stock forecasts
- Summary: Analyst forecast for Visa stock.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPcHFJNGJkNk03VWlERWc1ZEk5OG5hVV80SlJQYjk1Ymg2VGZRZW9qelBZQUNqQVluRDNwTzVuMEh0ZFljZG9ldURTenJrcFdPcUZjc1FIbTExNnV0ZVUwMk1tZVFTX015M01XODlQVEVSek9MVHFYZ1VtTTVfNXFEV1gtR3RrNXNubTk0TkVzZU5WMjg?oc=5>

### S&P 500 Stock in Focus: Visa (NYSE:V) CFO Sees Resilient Holiday Spending
- Summary: Visa CFO outlook on holiday spending.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNdV8wdEUtd0owaHQtY19xckExRUZaemZiY0xjaFlLUEJRcVVmWm1CRHJHZGYxbmw2Nnh5S2MxTnFQUVB0MWVQMGlPMjNVZUJySzBON3VlQXdnc0Rmd2I1N29pMEYxTzVJSmRaUEhEV00wa25vR2w5OTBacFlONWc1UWljTXBJa05jbnN3dEo4NXN2eVdhNEhObXRGMGswbnRLVFJ5Ty1TbU9mRHRybVhzS2h3?oc=5>

### Visa (NYSE:V) Stock Falls 2.8% - Should You Sell?
- Summary: Visa stock price decline of 2.8%.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPRTlxR29CMG9McUFnMnBMV0NGOUdPcjVlZ2xFYjdfOUpvd1BpOEJEVEdaTkJ0a09HRThaU05EZ0VONUtuYkhDYml2MzI5VjhzVDluWjcyVmlya0V2NVBGWllMYzVvbGQtUG9lQnVRZEhrQjVRTFhTejdFWUJiX2JJdFYzd3BtMTZqWG1LY2JsamJXRjdMckY2bTJCNWtxakoyNFhSSg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **34.39** | **22.10** | **24.66** | **13.20** | **789,791,703,040.00 USD** | **23.97** |
| MA | 33.79 | 83.40 | 25.01 | 14.00 | 562,579,439,616.00 USD | 14.93 |
| PYPL | 10.35 | 2.33 | 7.52 | 2.00 | 45,054,906,368.00 USD | -11.50 |
| AXP | 16.80 | 5.59 | N/A | 11.30 | 199,904,952,320.00 USD | -19.74 |

Peers fetched as_of: 2026-12-17; V reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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

- https://news.google.com/rss/articles/CBMioAFBVV95cUxQa05MM3A5RlI5YlRSVng1WWRYVzlqVmRuMjU4ZGp1UXRRVmRna2RwdTJkNXJpYTFNYVB1cjNzZ3dMb3RKLWsxaHF5VExKWHFXUllJa0d1N3pCZ0ZWU1dtWkdzak5LMHJuT1ViVEZ4dkNDcU9NQ3Qyd0FtQURuQ3E2blVMY2o0QXZxdGNrNDlTdGVJV2NFOEd6Yjdfb1dENlll?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPSnpPYTBpNW1pSlBFYWRFUjl2UHVmcGtHMHA0WXdmMzBIbnh2UWV0Z0pBVDVxbUFsT19KODNHaUJjeVhwVE5yR3FOT3BmVl85V1FZeUxzemRsdzhCd3NvaHFMUk0yblU0a3h3c3czVVdVLWdZUFd4bEVDdV9mU2JEQ1psMVlfYnVxZXZTY3dtSTRPa3pTTXhwVkRfUkk4YmZMM0h6Nk9HN0JxbTVhNFFrdWphOGI?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNU0ZCaDNNMHdOMlZPMUJMSDNOTy00dVNOeUZIOHZrV3JzeklPX0kwWENQTGlRT0RZTUtNZFlSa3NRVmd0QkdnZTdnYmd3ZWZLc1l2UDNPSmNPRjV6ZDQ2dDl2dDdJSnpILVdxcGFhUGNwSkRvR3FMaW5lc3VqZDgxR2d2cGhCNjJkTFVLMy1sQW55WlNpTnVfNC1FV0pSMGM1Ujd4WWRkbXYtTnNscVNiS2x3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOaXJQOGszYmJfM09PZ0hIQ0MtMERfZUdERm1MZm55TUNzMkVDQ3Ftang4ZVdhamxUWG5SbWtMSlJfSDRQcGpYZS01N1dyb0N2NnVTYnF6M3JQb1dPR09zSHBud0lJcVRhOHJKNHI5U1JuVDZtUlRsNU9lV3RVeUstRDRCMm9PczNJM0pmaVZhLWVnR1hWSnNxQjlCOEZRTjZO?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNOFllZ3k2ai1jZi1vQUhiTUI0dG9QU1ktOTV0QllnelhmR2hadGZMVWpFWndLblZVYW5CT0E3UVI5UmhZVi0zeldmOTBhd0tONHNuVGZ4dmc1c04xaEgxcExMTzRsazlFMWhTZ2plcTZvREVNTER1RUg2eHlDMTRWVmZvREROUllLUDBrbDRlOXExeGc?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQLTRaUDlkbXo1TG91OTdTTUJJQlhhc3d3elB4NEp6V19xY3djamZxdjVjT2NqZEt1ODVBTHQ2SjFJbjE2M2E5dzN3dkxyaGVpTWNXYTRPSkxaR3V0am5BVXhHNUo4R3VJTjJ6X0JTcUU0dEI0c04xMHh6TjJzbW1QWnlmV1NIRDNSRjNrc3RBSUpnT094N1lnMmJSUWxOZWJ5X2RTQzN5QS1qVUw1TTl0NnpNZw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPZ1kxWGl3MzNHZDRVcmpNOWZTSGNfbnpjV0RWRXdINXcxOHpOMHgwMGhPYURIRUdrMmFlbGlNUERuNWdfNmVKa2xqTmtPVm84dWZYamNvc05sNVlQVVJnMUM3SktKMGJRM29IY3ZxVUcxd3Y3WXY3NExwdG1ma3k5cUJIRHRkWm9rcy1mV3ZRd0hHSDg?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOUlV1NjA3TnRGYTBBWGpyemlkc2xYcWtXVXZKM1ZOOXNBd3pKcmJDU0I2RDlKLUJuVFNuX3NKWWVZM2xXcjhLaEhzcGpDaFVPWVY2Wml5cngxa1Vhdk0zRE9USkN5SUNnNUpMbEhaVzdrM2lmWnVCRVJqU1o1dnNTdXp2alpEaUNtc0ZMUFBESVFTV2JYSEhETXd3?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPcHFJNGJkNk03VWlERWc1ZEk5OG5hVV80SlJQYjk1Ymg2VGZRZW9qelBZQUNqQVluRDNwTzVuMEh0ZFljZG9ldURTenJrcFdPcUZjc1FIbTExNnV0ZVUwMk1tZVFTX015M01XODlQVEVSek9MVHFYZ1VtTTVfNXFEV1gtR3RrNXNubTk0TkVzZU5WMjg?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOZzhtWFFyQk1JUmQ1NnZoOUZJTXhDSXl0S29aWVMzUmVwd1BHTWstUWdKZUhQTk9xbmdBRl95UzlQLVhPaUlTbU52WDBoYWNnS3FGQngtbnI5cGY2VGZRMnNrWE5IcFZ3bG5iUFdrN0NQaDBMZkpobDBYUHdwZ2FqME1EcFk4SS1yNEswYVNHTFo2NHo2?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNdV8wdEUtd0owaHQtY19xckExRUZaemZiY0xjaFlLUEJRcVVmWm1CRHJHZGYxbmw2Nnh5S2MxTnFQUVB0MWVQMGlPMjNVZUJySzBON3VlQXdnc0Rmd2I1N29pMEYxTzVJSmRaUEhEV00wa25vR2w5OTBacFlONWc1UWljTXBJa05jbnN3dEo4NXN2eVdhNEhObXRGMGswbnRLVFJ5Ty1TbU9mRHRybVhzS2h3?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPRTlxR29CMG9McUFnMnBMV0NGOUdPcjVlZ2xFYjdfOUpvd1BpOEJEVEdaTkJ0a09HRThaU05EZ0VONUtuYkhDYml2MzI5VjhzVDluWjcyVmlya0V2NVBGWllMYzVvbGQtUG9lQnVRZEhrQjVRTFhTejdFWUJiX2JJdFYzd3BtMTZqWG1LY2JsamJXRjdMckY2bTJCNWtxakoyNFhSSg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
