# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-11-28**
- Market data as_of: **2026-11-27**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-11-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-11-29T05:43:03.521226+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261128T061051Z-cc57646b/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 424.5400 |
| Return 1D (%) | 4.5588 |
| Return 1W (%) | 0.0353 |
| Return 1M (%) | -24.2245 |
| Return YTD (%) | 98.2350 |
| Return 1Y (%) | 98.1609 |
| Annualized volatility (%) | 75.5262 |
| Beta vs SPY | 3.2824 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.2708 |
| Downside deviation (rf=0, %) | 50.2570 |
| Sortino (rf=0) | 1.9097 |
| Historical VaR 95% (1D, %) | 7.1869 |
| Historical ES 95% (1D, %) | 10.2670 |
| Correlation vs SPY | 0.6529 |
| Tracking error vs SPY (%) | 66.6969 |
| P/E (trailing) | 90.71 |
| P/B | 10.18 |
| EV/EBITDA | 61.90 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 24.07 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.05 |
| MA50 | 545.9396 |
| Close vs MA50 (%) | -22.2368 |
| MA200 | 434.0147 |
| Close vs MA200 (%) | -2.1830 |
| RSI (14, Wilder) | 40.8394 |
| MACD (12,26) | -29.5778 |
| MACD signal (9) | -20.6415 |
| MACD histogram | -8.9363 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 291, 'SPY': 291}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 424.5400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.5588 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.0353 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -24.2245 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 98.2350 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 98.1609 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 75.5262 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 50.2570 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9097 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.1869 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.2670 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6529 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 66.6969 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2824 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2708 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.0693 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0471 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 90.7137 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.8394 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -8.9363 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -22.2368 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.1830 -> Slightly below the moving-average trend level.

## TAILWINDS

### AMD Stock Would Need to Rise About 57% to Get Back to Its Record. History Says How Long Past Comebacks Took.
- Summary: AMD Stock Would Need to Rise About 57% to Get Back to Its Record. History Says How Long Past Comebacks Took.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxQZFdCQjNuXzhmM25EMC1RNEU3UGt2d0lpNGFlRnVRaGNicDRkSXVGSkt5T2NMOE4xSHV0dWIwMDUwUmpmRG1aUV9aWkdvYkNmWnRNRFlhTTZXLWcyMXg1QzJKd01QT0VROXhIc0laaFlIX3ZKRE9tYjZJUWo1NGFSa01oMDU1Q3lJYjRuT1gwd2VEa2JwRkZBckNwOXNBOGJia1Q5QmxPaHZhZ3dMdkJxN2hvazNsRE4yZkRuWkZ5b2dMMFg0bG5CSkZEMzRPUjRIUW9MZ0dXaDYtdXkyQkVoSmh3?oc=5>

### AMD Stock Rises Over 2% as Chipmakers Rebound Despite AI Export, Security Scrutiny
- Summary: AMD Stock Rises Over 2% as Chipmakers Rebound Despite AI Export, Security Scrutiny
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxQSk1JZ2gxcGdlTm1heUtZU0R2VUl4S2tYZGFaSVpmOGNzZUM5ZFdVMXJnUFZIV242SmdjdURPUmpjdFZSSmc1dXIxTWRJVElkeVZBd1RWclQ5TTdiQk5oQ1VkenA5enZWaVg1bXhuWVNxM1VvZjNaWldiaWhUelZnV3VzNENOd0FmblBtZEFuM2ZfbnltbmhIZmg5ajdKbE9DUjkyT0ZRRTZ1WVlEaDJBaWNTeVRpWFN6RlhuRHVBd3JUZUF4TXpSUzhrLV8yUQ?oc=5>

### Advanced Micro Devices (AMD) After AI Data Center Wins Looks Cheap Or Already Priced In
- Summary: AI data center wins may boost AMD’s valuation, suggesting potential upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPdV8tZUUxREQ0MzVPWUdabFZOTzdheFJUMjhmVVd5cGk4UUVRNlRBckdHVjc5ZlJEeUFxQzMzWnRVS0E4TmxHZFQ2WGZpS3F3YWFYMmNiU21NZXVMLTdIc0RyYXBndkVKU2NlUzg2dm9tbXVNRjdNcWJwZGxzNkdVTXQ0N3hmdjZmbmt6Vjhnc21lWTZxeUlodkF3?oc=5>

### Why Is Advanced Micro Devices (AMD) Powering A New U.S. AI Factory?
- Summary: AMD is supplying chips for a new U.S. AI factory, boosting its product portfolio and market presence.
- Date: 2026-11-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNSUhkZFVXNU9PWUdMTmttVFdMUGVpM1d4NjRzdVZmcDVGcDdUMXNmbEpWVDVDT1lfWU1SOHZGRzl4SEczWkNqRHFvSUtmUU8xRE1ISFBGcEwxenktSk5kREdfX3ZaNHlEWElhNGpXYXV1YWxOdkVBSHJITURSSDNhTjJpWnJ6WDNyaThVOU5HQWZMeU9IaV9sbHpR?oc=5>

## HEADWINDS

### AMD Stock Shows the Market Has Stopped Making Sense After Huang’s Dramatic Return
- Summary: Stock volatility following CEO Huang’s return, negative market reaction.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxQZFZiUXAwenUzWFNOTXVsanB4ZEdoeU1nMFozQTF5T0NNRnZGZG1UVnhuWXFwb3Rhc2ZlU1h5dVc1aXUydlcxdEl3ZUZGY2p5MzBQUEZGSzNWb1ZkZ2tDQnh4NTJLX2FJUUtfSmVvQllMY3FESV9uc0g5Z25fTlpBV2FHMjhJY3M?oc=5>

### AMD Shares Just Got Crushed on a Short Report. Why the Drop Is a Golden Buying Opportunity.
- Summary: Short report triggered a sharp drop, indicating negative sentiment.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQeWFoX3BiZW91cUFEUlBMLXZVeFcxUjVMR2JWOTJveFlIcnRyNk4xUHFRUTJVWlJYajZ5QkNyOXozU2VNOTNPR3BnV3A2TzhlOEhZdldmU3Zwb0dJeDAyRDJ2c3ctM1E2MnVrclpnZmtkdkpKX3BrWUZKaThoa2lrVWdsMnNjWV8temxXeENrUFdxdU5aMURkV2d3REtzdDdDTXBYOGpfMjR2TS1YTi1NWXRscVVKUWNxOTlhS3k4ZkhybUluNUVsaVpEbFU?oc=5>

### “Demand Is Higher Than Supply”: AMD Just Dropped 24% in a Month. Is It Time to Sell, or Load Up?
- Summary: AMD’s stock fell 24% in a month, indicating market pressure and potential valuation concerns.
- Date: 2026-11-28 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxQcVYxMGVCa1EyeEJTSUEwYjA2M0RUMVNfb1NxMG84b1FTd2FUbmxmNm5ES3B1LUVMTjkxYy1pOUVyZVdCMzhHZnB6V1dGeFpwT3AyYWVieFFiRVVZaXVxemZRT2stLXRkdnp2N2RoaFEtUGg1bzNKcDAzQnhCdzE4TUZFbldQbGh0ZnU1MjBuMjN1ZGhvZ19xSHlacWRfbzFpb3VTQUxZTS1nblprVWYzZ29hdkh0OG9BWUJuRFdvNWYxV21hNmtr?oc=5>

### AMD Stock Gets A Downgrade From Erste Group – Analyst Flags Valuation Concerns, Low Potential For Share Gains
- Summary: Erste Group downgraded AMD, citing valuation worries and limited upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQWnI2SzJDbzNWbzFtQW9CaGFwRzAxUllWUHpBUFg1V2ZaZWdiTVRsWE5UWkRrRTYyTlA4ZWRwQml1T093R0hLWVhjTjZVRk13RkVWRGMtN2lDdWE0S1Zka0E5YUlaSEpSRE5JZmVqclhmY2FkTEZlMEpMSzZLQU1RdjVYUHlzYmJtNWNVcmFrVDhyM3JiM1JVX2RCRQ?oc=5>

## CATALYSTS

### Why Is Advanced Micro Devices Stock Rallying Today?
- Summary: AMD shares surge today, driven by positive market sentiment and recent performance highlights.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPTHluRzJsN0J5dHFzZXVXRzVEM01uVmdteTg1WFNucWhwS0JDa2tkUTRjOGFFd1J0WTFLUkVMQjdHbUdXNmpiV0lEcGh6MHY4VGVCY0VvZ25nenptZVhrWEhRWjFLN2J3eDFjOFF0TGV2QkIwUFlybjB4b2lQU3gxaFBuZGdVcDhfV2lsdkdIdnFhS3JVaDJmMWJQRVdYZw?oc=5>

### AMD Stock Rises Even as Erste Group Downgrades to Hold; Here’s Why
- Summary: AMD shares climb despite downgrade, driven by positive market sentiment and investor confidence.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOcU5IZ2gyVFNlem51dl9lczhqaVFQSzdhS2wzZTBRNjRPWVRJNkxHTURzOFZNS1ctLU0tWHNxVl9qcUFPY3REOUJqb2lRVXpGVEtva2J3Z1NOd0pMTGRyV2FOZmtYUHhZNTlDU1Z4WmFqdTJIU3RnWXZydzN3NTd3bDdjQ2tvSjAxbUQ1RlRrQUFaZzdwNThUOTlR?oc=5>

### AMD, Micron, Nvidia Lead AI Stocks Lower as Market Tumbles Into Thanksgiving
- Summary: AMD stock falls along with AI peers amid broader market sell‑off heading into Thanksgiving.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOVzdMMHY2ZklDdXRQZUJIbEZjWFdCaW1FVnhzWFZaRzFMS1pxVFBKN28taE03Rjljcl94Yks0MmxqRzlzNlFXUV9ZMmQtOHFycTkzR1FGU0h6VnVReVNiTFpYbElFbjY4b2dwcXd5aUhHN2o2Nmg0RVNVR2R4c0RVMmRQa2FOWG1Ubkk3VURGUFJWOGY5OWJRQmlQMloyME5VN3I4UW9BeVFqNU1MV1hpTkQ0LW5ILXpoR0daYkpSNHFLWlktcmc?oc=5>

### AMD Is Still Up 98% in a Year. Erste Group Says That’s Enough
- Summary: AMD’s year‑to‑date gain remains strong, with Erste Group deeming performance sufficient.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNek42MkRmazB3ckhpb3BEbV9HVURBaDVoWWhOakpReDN0QTgxLVpOU0ZSOHloa1BIWkNRWE95MmFoLXgta2JMTkEtTGVwS1F2SmJLYmtRakpkS3haRU5GT2JtZmw2M0dXVlgzNTFLN29aanBBMHNqRzJwdDhWR2VqNnM3bFdnMlp4b2xELUd6TFNJcE0?oc=5>

### Advanced Micro Devices, Inc. (AMD) is Attracting Investor Attention: Here is What You Should Know
- Summary: AMD attracts investor interest, reflecting positive market perception and potential growth.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOZkZxQzNLc04tWGhod0c2ZmRjeW9pNHdhekQyOENwZ3A5YjhocURDeFpjUFZSNHNnUzRWQktUcGhZUnlmTGZBdTJVcVBxTFM0bC1DRWJidVlKemJlUktpYTQxTGtsUk1xSUZTRmdFRVhEbDdDakFyWl9YSHZ0NkRnaEszRGpZQ3VXM0JyQUxZUlFjS0ZvUGRkbVM4bw?oc=5>

### Advanced Micro Devices, Inc. $AMD Stock: WCG Wealth Advisors LLC Boosts Holdings
- Summary: WCG Wealth Advisors increased its AMD holdings, indicating confidence in the company’s prospects.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxQUEFHVDJnOFd1RjBwMHhUVGhkM2JodGdZek9obG54NkgzR3Y4ekEwTzJRY2JyaEhhN0ZLRnpnYUV0NlBVeThWWWMxZTZBeE9pU1RZb2VLYnliWDFfUndyQnlvRlJHd2JVYV9QNTJhbDJuUVV1LTBuN201bHlWbnlxTUVLQWhDU082S1VUbnVXY20tR2VaaFdhdi1manQyaHhqZVpQX3dqbjhaeGNGdzJ4WWcwWENIZjFQb21zYklITjM4TFhhQVFtbU1kRUVsWVdUQzI0?oc=5>

## RISKS

### Why Are Nvidia, AMD, Oracle and CoreWeave Stocks Crashing Today? AI Spending and Debt Fears Grow
- Summary: Multiple tech stocks, including AMD, are experiencing sharp declines due to fears over AI spending and rising debt levels.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxPV3ctVzB5ZWkxMnFYX2VCNXZHZXY0SFc1QWh4U1dkNHhmU0JoaGFQY05DTEVPbDhYeE5OWjJJNVY3S1dhMXJjTFV2YXVZS1U1cDJWYjBYckdOQkNrRm9qTG4xazBUWVNmVk1aVnFISWZ3emxVREtvVjg3SWJyRjVCTg?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **90.71** | **10.18** | **61.90** | **44.70** | **702,641,537,024.00 USD** | **98.16** |
| NVDA | 16.04 | 13.60 | 14.67 | 103.20 | 3,633,882,071,040.00 USD | -16.32 |
| INTC | N/A | 2.65 | 16.61 | 20.90 | 305,080,991,744.00 USD | 55.94 |
| AVGO | 39.89 | 14.96 | 29.21 | 85.50 | 1,490,995,511,296.00 USD | -20.85 |

Peers fetched as_of: 2026-11-28; AMD reuses existing data (market data as_of: 2026-11-27); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQZFdCQjNuXzhmM25EMC1RNEU3UGt2d0lpNGFlRnVRaGNicDRkSXVGSkt5T2NMOE4xSHV0dWIwMDUwUmpmRG1aUV9aWkdvYkNmWnRNRFlhTTZXLWcyMXg1QzJKd01QT0VROXhIc0laaFlIX3ZKRE9tYjZJUWo1NGFSa01oMDU1Q3lJYjRuT1gwd2VEa2JwRkZBckNwOXNBOGJia1Q5QmxPaHZhZ3dMdkJxN2hvazNsRE4yZkRuWkZ5b2dMMFg0bG5CSkZEMzRPUjRIUW9MZ0dXaDYtdXkyQkVoSmh3?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQbWdrc3pFdTJ2OEVfc0FWQ3dtRWFWc0V5b1Rrb2RodkJhM0Zva0lfNjdmU1lWU3FlTTN2V2lLZnczbkRvQnRZMjFCR1ktUFUzcVhhcTF5ekhUTmJuUXRXOFlrVGVucXRmMGlWOTRPUWg1U2NMTzc0OFdLbld1NU1tZ2xyQTRGN0VIVFJoMmZkODE?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxQSk1JZ2gxcGdlTm1heUtZU0R2VUl4S2tYZGFaSVpmOGNzZUM5ZFdVMXJnUFZIV242SmdjdURPUmpjdFZSSmc1dXIxTWRJVElkeVZBd1RWclQ5TTdiQk5oQ1VkenA5enZWaVg1bXhuWVNxM1VvZjNaWldiaWhUelZnV3VzNENOd0FmblBtZEFuM2ZfbnltbmhIZmg5ajdKbE9DUjkyT0ZRRTZ1WVlEaDJBaWNTeVRpWFN6RlhuRHVBd3JUZUF4TXpSUzhrLV8yUQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPdV8tZUUxREQ0MzVPWUdabFZOTzdheFJUMjhmVVd5cGk4UUVRNlRBckdHVjc5ZlJEeUFxQzMzWnRVS0E4TmxHZFQ2WGZpS3F3YWFYMmNiU21NZXVMLTdIc0RyYXBndkVKU2NlUzg2dm9tbXVNRjdNcWJwZGxzNkdVTXQ0N3hmdjZmbmt6Vjhnc21lWTZxeUlodkF3?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNSUhkZFVXNU9PWUdMTmttVFdMUGVpM1d4NjRzdVZmcDVGcDdUMXNmbEpWVDVDT1lfWU1SOHZGRzl4SEczWkNqRHFvSUtmUU8xRE1ISFBGcEwxenktSk5kREdfX3ZaNHlEWElhNGpXYXV1YWxOdkVBSHJITURSSDNhTjJpWnJ6WDNyaThVOU5HQWZMeU9IaV9sbHpR?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxQZFZiUXAwenUzWFNOTXVsanB4ZEdoeU1nMFozQTF5T0NNRnZGZG1UVnhuWXFwb3Rhc2ZlU1h5dVc1aXUydlcxdEl3ZUZGY2p5MzBQUEZGSzNWb1ZkZ2tDQnh4NTJLX2FJUUtfSmVvQllMY3FESV9uc0g5Z25fTlpBV2FHMjhJY3M?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQeWFoX3BiZW91cUFEUlBMLXZVeFcxUjVMR2JWOTJveFlIcnRyNk4xUHFRUTJVWlJYajZ5QkNyOXozU2VNOTNPR3BnV3A2TzhlOEhZdldmU3Zwb0dJeDAyRDJ2c3ctM1E2MnVrclpnZmtkdkpKX3BrWUZKaThoa2lrVWdsMnNjWV8temxXeENrUFdxdU5aMURkV2d3REtzdDdDTXBYOGpfMjR2TS1YTi1NWXRscVVKUWNxOTlhS3k4ZkhybUluNUVsaVpEbFU?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxQcVYxMGVCa1EyeEJTSUEwYjA2M0RUMVNfb1NxMG84b1FTd2FUbmxmNm5ES3B1LUVMTjkxYy1pOUVyZVdCMzhHZnB6V1dGeFpwT3AyYWVieFFiRVVZaXVxemZRT2stLXRkdnp2N2RoaFEtUGg1bzNKcDAzQnhCdzE4TUZFbldQbGh0ZnU1MjBuMjN1ZGhvZ19xSHlacWRfbzFpb3VTQUxZTS1nblprVWYzZ29hdkh0OG9BWUJuRFdvNWYxV21hNmtr?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQWnI2SzJDbzNWbzFtQW9CaGFwRzAxUllWUHpBUFg1V2ZaZWdiTVRsWE5UWkRrRTYyTlA4ZWRwQml1T093R0hLWVhjTjZVRk13RkVWRGMtN2lDdWE0S1Zka0E5YUlaSEpSRE5JZmVqclhmY2FkTEZlMEpMSzZLQU1RdjVYUHlzYmJtNWNVcmFrVDhyM3JiM1JVX2RCRQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPTHluRzJsN0J5dHFzZXVXRzVEM01uVmdteTg1WFNucWhwS0JDa2tkUTRjOGFFd1J0WTFLUkVMQjdHbUdXNmpiV0lEcGh6MHY4VGVCY0VvZ25nenptZVhrWEhRWjFLN2J3eDFjOFF0TGV2QkIwUFlybjB4b2lQU3gxaFBuZGdVcDhfV2lsdkdIdnFhS3JVaDJmMWJQRVdYZw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOcU5IZ2gyVFNlem51dl9lczhqaVFQSzdhS2wzZTBRNjRPWVRJNkxHTURzOFZNS1ctLU0tWHNxVl9qcUFPY3REOUJqb2lRVXpGVEtva2J3Z1NOd0pMTGRyV2FOZmtYUHhZNTlDU1Z4WmFqdTJIU3RnWXZydzN3NTd3bDdjQ2tvSjAxbUQ1RlRrQUFaZzdwNThUOTlR?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxOVzdMMHY2ZklDdXRQZUJIbEZjWFdCaW1FVnhzWFZaRzFMS1pxVFBKN28taE03Rjljcl94Yks0MmxqRzlzNlFXUV9ZMmQtOHFycTkzR1FGU0h6VnVReVNiTFpYbElFbjY4b2dwcXd5aUhHN2o2Nmg0RVNVR2R4c0RVMmRQa2FOWG1Ubkk3VURGUFJWOGY5OWJRQmlQMloyME5VN3I4UW9BeVFqNU1MV1hpTkQ0LW5ILXpoR0daYkpSNHFLWlktcmc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNek42MkRmazB3ckhpb3BEbV9HVURBaDVoWWhOakpReDN0QTgxLVpOU0ZSOHloa1BIWkNRWE95MmFoLXgta2JMTkEtTGVwS1F2SmJLYmtRakpkS3haRU5GT2JtZmw2M0dXVlgzNTFLN29aanBBMHNqRzJwdDhWR2VqNnM3bFdnMlp4b2xELUd6TFNJcE0?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOZkZxQzNLc04tWGhod0c2ZmRjeW9pNHdhekQyOENwZ3A5YjhocURDeFpjUFZSNHNnUzRWQktUcGhZUnlmTGZBdTJVcVBxTFM0bC1DRWJidVlKemJlUktpYTQxTGtsUk1xSUZTRmdFRVhEbDdDakFyWl9YSHZ0NkRnaEszRGpZQ3VXM0JyQUxZUlFjS0ZvUGRkbVM4bw?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxQUEFHVDJnOFd1RjBwMHhUVGhkM2JodGdZek9obG54NkgzR3Y4ekEwTzJRY2JyaEhhN0ZLRnpnYUV0NlBVeThWWWMxZTZBeE9pU1RZb2VLYnliWDFfUndyQnlvRlJHd2JVYV9QNTJhbDJuUVV1LTBuN201bHlWbnlxTUVLQWhDU082S1VUbnVXY20tR2VaaFdhdi1manQyaHhqZVpQX3dqbjhaeGNGdzJ4WWcwWENIZjFQb21zYklITjM4TFhhQVFtbU1kRUVsWVdUQzI0?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxPV3ctVzB5ZWkxMnFYX2VCNXZHZXY0SFc1QWh4U1dkNHhmU0JoaGFQY05DTEVPbDhYeE5OWjJJNVY3S1dhMXJjTFV2YXVZS1U1cDJWYjBYckdOQkNrRm9qTG4xazBUWVNmVk1aVnFISWZ3emxVREtvVjg3SWJyRjVCTg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
