# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:38:38.532502+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 1, 'ai': 11, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 9 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 31.82%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 365.3700 |
| Return 1D (%) | 3.4047 |
| Return 1W (%) | 0.4868 |
| Return 1M (%) | -10.0362 |
| Return YTD (%) | 21.1764 |
| Return 1Y (%) | 26.6636 |
| Annualized volatility (%) | 46.1007 |
| Beta vs SPY | 2.3380 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.7753 |
| Downside deviation (rf=0, %) | 31.4355 |
| Sortino (rf=0) | 1.1370 |
| Historical VaR 95% (1D, %) | 4.3962 |
| Historical ES 95% (1D, %) | 6.3161 |
| Correlation vs SPY | 0.7620 |
| Tracking error vs SPY (%) | 35.9908 |
| P/E (trailing) | 23.95 |
| P/B | 70.99 |
| EV/EBITDA | 3.40 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 15.78 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 415.3386 |
| Close vs MA50 (%) | -12.0308 |
| MA200 | 402.1445 |
| Close vs MA200 (%) | -9.1446 |
| RSI (14, Wilder) | 45.6175 |
| MACD (12,26) | -18.2115 |
| MACD signal (9) | -18.0815 |
| MACD histogram | -0.1300 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 365.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.4047 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.4868 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.0362 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 21.1764 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.6636 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.1007 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.4355 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1370 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3962 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3161 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7620 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 35.9908 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3380 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7753 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.7848 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.9537 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.6175 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1300 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.0308 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -9.1446 -> Clearly below the moving-average trend level.

## TAILWINDS

### Taiwan Semiconductor Manufacturing (NYSE:TSM) Shares Up 3.3% - What's Next?
- Summary: Taiwan Semiconductor Manufacturing (NYSE:TSM) Shares Up 3.3% - What's Next?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxPUTFQMmdFMmluSnpSdjBCVndKQnhyeEx0OGpyZFp5ZDYwbldGLXhYWlV3SWJHR0plZG9LU3pZQ1dJajR6ckZ0VTQzVWdBeTVQcDdYMl9UY1JKSGNFMnpiNmNCVjZzdlkybUtIV3dNbjdGSl9kNVhiWTBSdTBfS25JV2E4NGo0RWJXdXZobFdGNWxKR2tfRFpibFBfUkw4UkxxX2Fya2FpM2pyU2Q4d0RNQ3VMdGZFVXl5QWl5M0dxcWRzXzBzVlE?oc=5>

### TSMC (TSM) Is Building a Semiconductor Moat That Rivals May Struggle to Cross
- Summary: TSMC is strengthening its competitive moat, enhancing market dominance and resilience against rivals.
- Date: 2026-11-27 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNMjlVWllkMzBpVm9IUEkxT2RieWszOXlNVERiVzVYTGdiWmtBZ0ZkVjFhSmJiRTRleW5lc3gxRWpjU3hfUVlseTFTc1R0UkYzOUtLYkc5TVNGS0R0dmhkVWZIOHVBVXdMblBfZW5uQ2l0ZUJRUm5hVTBtM2RZb3luV0xINXBBMGhZNmg2ZmRSV2hBSXVENFdhSmRUMFoxZw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TSMC: Starting To Look Like A Buy Again (Rating Upgrade) (NYSE:TSM)
- Summary: Analyst upgrade signals renewed confidence in TSMC’s prospects, potentially boosting investor sentiment.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQQnd3NWV0Z0NKOFNuTXktdTI0S05UZDluc2V1UVJld3YtZU1oRXpSZFRNSWVZNnhFZlhkOGlUX05zcTY2VTVGcHhJbkVvM1JrYWEyRDVwaHFPWTZvVGpFbUd6NU11cVE4TFVJLVBWdGZvV1ZmSHJWelAwSU1UbjM3MF9KVWFUS0c4MVJRdzljeTg?oc=5>

### Taiwan Semiconductor Manufacturing (NYSE:TSM) Stock May Be Reasonable After New Export Curbs
- Summary: TSM stock may be reasonable following new export curbs, suggesting potential upside.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPa1JvdC0wSGFvVjBwYUYzVlhoX2FHMkdLMUdUUUtibHZhUmJzWkxoT24wQlBjeGZfWGxydF92YnAxN3BDRl9VdkFtTVRiY0tyc1ZjS1RYWE16NUN1X2ZDLW1SRW9vYmdxSmhFMzU5UmdJSV81RE9XOGNIWEYwZFJCMm1OWTFzWS1hckRybm9MVXZLUV9HVTRNZmZRNVdMNDlhVkprUC1DYTBKOHdv?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) May Make Its $22.6 Billion Texas Plant Conditional
- Summary: TSM may condition its $22.6B Texas plant on regulatory approvals, potentially delaying construction.
- Date: 2026-11-26 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQY0Vwa0dtbVZjbmlKcW1zeXlsNlZRNFc2YkJTNURRbnJnTWI4aVZTbHZQMWY3UWpJb0FKRjJQOFJSMDFWU0NlVGUtM3NYd2FQTVNycno0U1hDNmp4Tml1OXllS0hVenotUzlDVkxsUThzd3VXUFpyek9uMC1EbjFlOURDZERyZkVEUm40ZGV2RGUzeExVcDN1d1hqMXpfTDUzZ3RyZHNR?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) is Officially the #6 Stock Among Hedge Funds
- Summary: Hedge funds rank TSM as their sixth most held stock, indicating strong institutional interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5>

### Why TSMC Stock Is Climbing Today Ahead of Trump’s Arizona Plant Visit?
- Summary: TSM stock price rises ahead of Trump’s visit to the Arizona plant, reflecting positive market sentiment.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Reached Version 0.9 Of Its A14 Process Kit
- Summary: TSM announced it has achieved version 0.9 of its A14 process kit, marking a milestone in its advanced manufacturing roadmap.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQNDR1OXBiSUtBUlRvWFBzTXlEc1NoYU9NeERlZlRQUTZpVVVOZmJ2VmtCRlVBakN6WU9BWnhxS2hYbUV1aTVydndZeUVCNWlUQS1JUEI4MEFNUW1ubHhIQ1hNN2ExbFV1Tll5SWRzT0FXQUtrVlc2OWpBR0hLaGstSXUxcGJ5dEJXS0lEUzRUTk1QMkw4MlZUbk4tYWQwSTB6b3MxVlBqWTR6Q1U?oc=5>

### Taiwan Semiconductor Manufacturing Is Down Nearly 30% From Its High. Is It a Bargain Buy?
- Summary: Shares fell 30% from peak, prompting a bargain‑buy debate.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQUG1CLWd6UFFmUUhnN3FheVlWZzFRd05DeFk2TFVsTlBoYzBJbzYzYkdoTlk4RlRUWFc1eFZEdGJJRWJnRUlWcmd1dmU2ekVCeUp0RnNmbFlJMWZMUFdFSVFQNkJoRnB2Z2NoNzlBYzlGcUJLVVVqakVzQ3BHWm9BaDVNaFVPNUNyMHRVUjkzTGZKRG9aNXdnUDhoUERtUFd1X01rWjRJaFpXNjRMSDRNUQ?oc=5>

### TSMC Stocks Climb 4.19% as Foundry Share Hits 75% Before Trump's Arizona Visit
- Summary: TSMC shares rose 4.19% ahead of Trump’s Arizona visit.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOa1BIU01FaGtiTVJKUU9FWC00bHNZY1Boby1EUVJ4OXdsdlJiUk5PaldnRlZvWkhyT0N2M2lqemJpbmlrMFBYMl9iaXRlMEhZMWpRTDMwa2RhdjVxQkUydUJGd0JuNTBkN3NQN3h4NzJxM2lnUzVEbmZkbXU4ZVVFRnh3TDhZMGlMV1pjZ05Za2d0RERBVlJTRUhCVklxWHdPcndZYkxybWFMUEpsNTJTbTZDQXB4QmtXM2JFQndmWEtvWTdMRDJsampCaEc0aWExcXc?oc=5>

### Trump Is Heading to Arizona to Break Ground on TSMC’s Newest Chip Plant
- Summary: Trump to break ground on TSMC’s new chip plant in Arizona.
- Date: 2026-11-27 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQbXBCM01wNWZqejdvRVNVNWZwQW1fNWVTb2J2dGo5aFpJZ2lVWmtrNUVvNnZaRThlX3NlYkstSjF3T2JBSy1KRDFILWt2TFJ2cW1mMEpaV3hXVzNieURJODcwNHdtTV8weTlKZWp1c3VIalRIOVZfbHdqOEtNVW04Tl9vR3RFVWJKNEhHUXNwaUdZYXhjNUtQVjZ3WnZkdEFzSnpXQVlNc2RNNk9SRl9WVC1SN0Q?oc=5>

### Why Taiwan Semiconductor Manufacturing (TSM) Stock Rose Today
- Summary: TSM shares rose today, driving market optimism.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPU1FRcWdfT0ZhRUI2Ni1DQ0Z1MTlnN29WMUstVm9vYXZZSnRXSTBSa1pZaVFYMGt2VTE5UjRhMXNTZDdOampUc2xIWTFsSS1qWFNXMFFqV0dyWlZ6V1pwaV9NS3B6MldPMkhzSHlWUHhseWxRMzZ3alZUZldEbENTTlU2U1YzVEgwdFRvTDYwRkU5Z1JMNWpYZndWRndHMmc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **23.95** | **70.99** | **3.40** | **50.90** | **1,916,946,350,080.00 USD** | **26.66** |
| UMC | 13.58 | 2.48 | -0.31 | 25.60 | 36,087,156,736.00 USD | 88.24 |
| GFS | 110.21 | 1.80 | 10.22 | 12.50 | 21,503,586,304.00 USD | 6.84 |
| INTC | N/A | 2.77 | 17.11 | 20.90 | 318,527,930,368.00 USD | 45.96 |

Peers fetched as_of: 2026-11-30; TSM reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMixgFBVV95cUxPUTFQMmdFMmluSnpSdjBCVndKQnhyeEx0OGpyZFp5ZDYwbldGLXhYWlV3SWJHR0plZG9LU3pZQ1dJajR6ckZ0VTQzVWdBeTVQcDdYMl9UY1JKSGNFMnpiNmNCVjZzdlkybUtIV3dNbjdGSl9kNVhiWTBSdTBfS25JV2E4NGo0RWJXdXZobFdGNWxKR2tfRFpibFBfUkw4UkxxX2Fya2FpM2pyU2Q4d0RNQ3VMdGZFVXl5QWl5M0dxcWRzXzBzVlE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNMjlVWllkMzBpVm9IUEkxT2RieWszOXlNVERiVzVYTGdiWmtBZ0ZkVjFhSmJiRTRleW5lc3gxRWpjU3hfUVlseTFTc1R0UkYzOUtLYkc5TVNGS0R0dmhkVWZIOHVBVXdMblBfZW5uQ2l0ZUJRUm5hVTBtM2RZb3luV0xINXBBMGhZNmg2ZmRSV2hBSXVENFdhSmRUMFoxZw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQQnd3NWV0Z0NKOFNuTXktdTI0S05UZDluc2V1UVJld3YtZU1oRXpSZFRNSWVZNnhFZlhkOGlUX05zcTY2VTVGcHhJbkVvM1JrYWEyRDVwaHFPWTZvVGpFbUd6NU11cVE4TFVJLVBWdGZvV1ZmSHJWelAwSU1UbjM3MF9KVWFUS0c4MVJRdzljeTg?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPa1JvdC0wSGFvVjBwYUYzVlhoX2FHMkdLMUdUUUtibHZhUmJzWkxoT24wQlBjeGZfWGxydF92YnAxN3BDRl9VdkFtTVRiY0tyc1ZjS1RYWE16NUN1X2ZDLW1SRW9vYmdxSmhFMzU5UmdJSV81RE9XOGNIWEYwZFJCMm1OWTFzWS1hckRybm9MVXZLUV9HVTRNZmZRNVdMNDlhVkprUC1DYTBKOHdv?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQY0Vwa0dtbVZjbmlKcW1zeXlsNlZRNFc2YkJTNURRbnJnTWI4aVZTbHZQMWY3UWpJb0FKRjJQOFJSMDFWU0NlVGUtM3NYd2FQTVNycno0U1hDNmp4Tml1OXllS0hVenotUzlDVkxsUThzd3VXUFpyek9uMC1EbjFlOURDZERyZkVEUm40ZGV2RGUzeExVcDN1d1hqMXpfTDUzZ3RyZHNR?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQNDR1OXBiSUtBUlRvWFBzTXlEc1NoYU9NeERlZlRQUTZpVVVOZmJ2VmtCRlVBakN6WU9BWnhxS2hYbUV1aTVydndZeUVCNWlUQS1JUEI4MEFNUW1ubHhIQ1hNN2ExbFV1Tll5SWRzT0FXQUtrVlc2OWpBR0hLaGstSXUxcGJ5dEJXS0lEUzRUTk1QMkw4MlZUbk4tYWQwSTB6b3MxVlBqWTR6Q1U?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQUG1CLWd6UFFmUUhnN3FheVlWZzFRd05DeFk2TFVsTlBoYzBJbzYzYkdoTlk4RlRUWFc1eFZEdGJJRWJnRUlWcmd1dmU2ekVCeUp0RnNmbFlJMWZMUFdFSVFQNkJoRnB2Z2NoNzlBYzlGcUJLVVVqakVzQ3BHWm9BaDVNaFVPNUNyMHRVUjkzTGZKRG9aNXdnUDhoUERtUFd1X01rWjRJaFpXNjRMSDRNUQ?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxNVE16d2NFSWYybmxmM1VXQXNkV1FrVXR1UXRKNHNhb3JFaUZxb0lnc2RBVDl6a3RsbzMwUlE0Rk5LY2l6QmpkaTBkZjdHSkxpbndwSTl4TVlvU2dWb3RVSnJhODQ4bHBhZHAxMjFVNFJmOE5OZU03ZlpHRGFJb2JQMG95N3IzRmNWVjQ0d2lfZEp1SC1BM1YxRWVSZFcxWnBLX3hZd0YzcnNCS2Q4ajdKbEVBVXpoQlprU0wxTGhmMkZRWW90OFpSWg?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOa1BIU01FaGtiTVJKUU9FWC00bHNZY1Boby1EUVJ4OXdsdlJiUk5PaldnRlZvWkhyT0N2M2lqemJpbmlrMFBYMl9iaXRlMEhZMWpRTDMwa2RhdjVxQkUydUJGd0JuNTBkN3NQN3h4NzJxM2lnUzVEbmZkbXU4ZVVFRnh3TDhZMGlMV1pjZ05Za2d0RERBVlJTRUhCVklxWHdPcndZYkxybWFMUEpsNTJTbTZDQXB4QmtXM2JFQndmWEtvWTdMRDJsampCaEc0aWExcXc?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQbXBCM01wNWZqejdvRVNVNWZwQW1fNWVTb2J2dGo5aFpJZ2lVWmtrNUVvNnZaRThlX3NlYkstSjF3T2JBSy1KRDFILWt2TFJ2cW1mMEpaV3hXVzNieURJODcwNHdtTV8weTlKZWp1c3VIalRIOVZfbHdqOEtNVW04Tl9vR3RFVWJKNEhHUXNwaUdZYXhjNUtQVjZ3WnZkdEFzSnpXQVlNc2RNNk9SRl9WVC1SN0Q?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPU1FRcWdfT0ZhRUI2Ni1DQ0Z1MTlnN29WMUstVm9vYXZZSnRXSTBSa1pZaVFYMGt2VTE5UjRhMXNTZDdOampUc2xIWTFsSS1qWFNXMFFqV0dyWlZ6V1pwaV9NS3B6MldPMkhzSHlWUHhseWxRMzZ3alZUZldEbENTTlU2U1YzVEgwdFRvTDYwRkU5Z1JMNWpYZndWRndHMmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
