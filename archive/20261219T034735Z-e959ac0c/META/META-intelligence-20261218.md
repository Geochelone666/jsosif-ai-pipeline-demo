# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T04:02:51.100833+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-13

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 712.4600 |
| Return 1D (%) | 1.2305 |
| Return 1W (%) | 3.7339 |
| Return 1M (%) | 15.6761 |
| Return YTD (%) | 8.2943 |
| Return 1Y (%) | 7.5837 |
| Annualized volatility (%) | 43.5682 |
| Beta vs SPY | 1.3277 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.3839 |
| Downside deviation (rf=0, %) | 28.6518 |
| Sortino (rf=0) | 0.5838 |
| Historical VaR 95% (1D, %) | 3.9703 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4829 |
| Tracking error vs SPY (%) | 38.5030 |
| P/E (trailing) | 24.31 |
| P/B | 6.69 |
| EV/EBITDA | 15.95 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 20.04 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.93 |
| MA50 | 649.2560 |
| Close vs MA50 (%) | 9.7348 |
| MA200 | 627.0574 |
| Close vs MA200 (%) | 13.6196 |
| RSI (14, Wilder) | 64.9648 |
| MACD (12,26) | 15.5548 |
| MACD signal (9) | 7.0437 |
| MACD histogram | 8.5110 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 712.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2305 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7339 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 15.6761 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 8.2943 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.5837 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.5682 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.6518 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5838 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4829 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5030 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3277 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3839 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.0366 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9251 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.3077 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 64.9648 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 8.5110 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 9.7348 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.6196 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Rises 3.8% as Tech Stocks Rally (Dec 17)
- Summary: Meta Stock Rises 3.8% as Tech Stocks Rally (Dec 17)
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE42T0FMT0paNDJCdllPUWp3bHd2V1JrN0dWMERTOGhwN0Ewai1oQzBLVWNhVk1SUTJaT3hVdFFyVDY5dDg3YmhiRzNvZ3BKUVdmZ1M4UUhpSy12OS03ek9MUXhNdi03SmNuaEtTSV82by04dU5qSzRaWmJOd19yUQ?oc=5>

### Meta (META) Stock Looks Cheap Based On Future Cash Flow
- Summary: Analyst views Meta as undervalued based on projected cash flow.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQR2RobllTdWZYcGtyY3dNS3ZyU1FYLUdZSlFMV25YX1JpTmhiQVM2aENyMjUyaUdXbV9HNDlaLUc2WFpKLWpmcklzdW1tdXdxOXQyS1ljcnJDYUR2aGtfYXVSVVczX2gxWEoyOURjSXhBbTZUaDI2UmNZeENucnhwcWlfcjF0d1lIUnQxUm9IM0FPQjFwQXZN?oc=5>

### 3 AI Stocks Leading the Market Rebound (META, APP, ANET)
- Summary: Meta highlighted among AI stocks driving market rebound.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxPQ3JBU2cxemJvQmNneS1kY0czdUNReUlNdzc0ejNoQUxuX2lvbkc2VHdobVhjV1hvWDFoMzkxZmJPUFpzRTJwMTBkdWxoNFpSbWt6WGcwOGFpWnB5NGI5N1ZEUkVmcXlCZzU4cVRIeXFhMC1Wd0gtSC1OTVo0ZHhkMC1mRWJZb2c?oc=5>

### JPMorgan Loves Meta Stock for 2027. Muse Could Make It Even More Attractive.
- Summary: JPMorgan bullish on Meta through 2027, citing Muse.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9UbE1CUnVpVkhETnlCS3pacExIdHI2dl9ONnh3clNYT3Uyc3RnN2xVRXVIZHRsZkdJUWJHZnN6QkhZZFpPbXNmZ3MtNnBWck1iTVp6QVM0LU0?oc=5>

### Meta Stocks Rise as RBC Names It a Best Idea for 2027
- Summary: RBC designates Meta as top investment idea for 2027.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNV1cwdkxjZVNuQm1MSGZSYlRHMVZidFdRLVlRX2hRc1hNQkZHaVh0bmFmM3ltblpEd1d0TWxreFFRWDJ5bENJWDZoYldONUZ2SXRnNXE2UmZtRi10b1hRZHMzejd2akxzdE1MWHJxRVFNSXdYcGNTTWNaYmNKcm5WcDdEWGRmdXpkX0dzTXNwMmRiTXBLZGdN?oc=5>

### Meta Stock Forecast: Advertising Growth Holds the Key to Its AI Strategy
- Summary: Forecast links ad growth to AI strategy, suggesting positive outlook.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQOVpVWUctNnRVTVlzdHEzV2FJXzRHWlRHNlA1SnZUV0VwZzhiUnBiUWtNbmI1ZWZycjRlQlJ4VGkydnVqcTVJNGxnaFFHTWp5eUhncmxXbTBJUTYxUWlZcFZ6LWllY2FhZ0ZodGRMcHg1RUYyLWxoUk9RNVdpanlfR3VuTUwwNDJRdXdrMFQ1djdsdzhIX19PeXgyclFVRWVy?oc=5>

## HEADWINDS

### Meta Stock Slides After Weekend Outages, Wells Fargo Target Cut
- Summary: Meta Stock Slides After Weekend Outages, Wells Fargo Target Cut
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzFPMHpkV0ItSDBqeVotTjRvLU1sdS1CNWJJQ1VXdTc0OUR2ZzAtZUVjS3ZMSFROUTA2Z1c5QlNDaXJncnAtOVBqbzZUSG9pZV9rM1ZrVzRGTkNvMFdkUVNLeE5uWGJEUTRHLXBQT1M4dUJieEZCbm9lSnFBaFpNUWs1T05ETWI1eWJfYlBVZGhmVTc4TExTY2hhaUpMU0hOMV9lbnJ1Q3pISlpUUFVKSGNwY1lFYUdjY01JbmxIeHc?oc=5>

### Outages Hit Meta Platforms: How to Play META Stock After Facebook, Instagram, WhatsApp Went Down
- Summary: Meta’s services outage may pressure stock; investors wary of operational disruptions.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNODVaUjc5R3pDdGprZUpDMWVBQVpOOXI2QXJQcDZERHBvV212VkM0TExral9GVWtaeG5GbGhMc2dMQ183MFpHNEltYUZVNmczTENoR0xMTS1NNHMtb25QN3k0QjRZMy0tMy1MeTZLN0FDUEQtbUdTMkRpdXdCUkw3cjN0WFcwNnJRaVFMSDk2djJNbnVXN3pFNG5QQm1tbmJzRWNrNlBWSjVaZ1RHbDc1bTJvVzFZZVl3NlFxdHJ6UHVXNGh5eUVxSmZSLS14a0R3RUJR?oc=5>

### Meta Stock Is Back in Positive Territory for 2026. Here's Why I'm Not Buying.
- Summary: Positive trend noted, but author advises against purchase.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPbF96WWdKYmdnWlFTM1R2YlBJTEFSWVc5VVhZOV83NjRRUkNWSFIyb2dDWDR5akpIY25MSzdMZ2xKZ3JVU2NOWEV6V3AySDd4MW5HVEtsQkM2bW90UnBzc1lOa0hES2xoaGFHYjRiZEk1bHhYRUpDakJGd2hvZ2tycjl3RVRnaldFUEV5QVFUVjhoai1VaFk3V0FwX01NRGROVkRQRUJBcjNVeF9SbENWWDl2WEJ1eDl4MlE?oc=5>

## CATALYSTS

### Meta Platforms (META) Launches Teen Safety Tools Tied To $18 Billion Settlement
- Summary: Meta Platforms (META) Launches Teen Safety Tools Tied To $18 Billion Settlement
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPczRjQmM2d3Fudi1TOThXdHcyNGQzdk9WQmxMTVpsa0xsekpxZ21uT0xLMDhOZjdUVDdUd2I1VjRSSW5SV3VuQ3Vlam44ZnVFdlI2ZGM4Q05SSjl1OXIycGhkR1lPNWJMM3owU0R4bTdEd2VHbG1aSThQb09BcDhHa1FoNUdLcXlpQXhXdm1ycWNfOWdEXy1VdlVEdW41ejg?oc=5>

### Muse Rollout May Change The Case For Meta Stock
- Summary: Meta’s new Muse platform could boost user engagement and revenue, potentially improving long‑term prospects.
- Date: 2026-12-13 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNSS1rSnBkMmtmNmprMEpMYzZHRlU3T1VLc19YM2dsd3JmWGFCckNDemJ2V0JjZDBsbElPemI4SXVRaHRaRWFQTUhTdXVaaWJtVWRQUk5wZ1M1V3dnRGdka2MxNER3YVc4ZjQyYThSNjloYWFkSWNlY0dhWFJNaFVDZTBtd2dmSE50TXptOVZPdi1yQlNiOFg4Sw?oc=5>

### Meta Platforms (META) Rallied on Strong Execution and Growing AI Capabilities
- Summary: Stock rally driven by strong execution and AI progress.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQWGJReHdNdTBFd2ZuN0lPd2ZqYnVlVEd6TVctY2VEeFQxZmo3NXQ0dnh5c1VZa29BMUtpRlFrRlRNX2RBTTJrSEZVRDlfYmpRYlBwZlk4ZndvZzZrQmprUmR4b2dySWhlOEs2Snlhd0IzQnFPSHB0c1IyTWFlNE91YTNBVGkxdVdrak5ydmZKVl9XcEg4eDgzY1ZMMVFibGdl?oc=5>

### Meta’s 2027 AI Plan Leaks in a Chris Cox Memo
- Summary: Leak of 2027 AI roadmap indicates future strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxONDRGbjMzOWFlbEZyWUV3WXlPZGJMa3FQMmFkejFiMzgxMlNudHUxcDliYXlob3dJOEp1VUhENkNyRnFuUWRrMS1OWnRIeUtvZXdGeEJqS3RZc2tRamJkMjVRNXlHaVI2b2dqczd1a2doSDl5clU1aU1wWGhuc1lEUWY4d1BNa0tobEhtejM1bmFWZw?oc=5>

### Zacks Investment Ideas feature highlights: Palantir Technologies, Zeta Global and Meta Platforms
- Summary: Analyst feature includes Meta, indicating coverage.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOTHhGbU9VSy1nVndERkdNYkJ3VnRoZDRteVA3ODF6Rk5KYzEydDdOMWxkTk5sVlFfX0VINkhLS3E2NDNkdUFURE5IdGRUdGxYUkNHYWJiakFta3pmbGtJRXN6Ri1CY3hrT1R6el92bEZ4VUJTaktqTzBHcXB5bkktdVo1SWZ4TU5SY0pOQXUteHIxOXNmNU5aTW9DSVI3Y2Q5U05BWFNSTzRwdw?oc=5>

### Meta Will Give Employees Monthly AI Token Budgets Starting in January
- Summary: Meta introduces monthly AI token budgets for employees, enhancing internal AI resource access.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNNHVuVXlyVEw3UGRKRnNCTDQ0ZG1QdE9EZzNjUFNKUTVpRVVPX1puYS1Ba1JRYUlWNHRIajlLZ3B2LUFRR3hCNllkaTJBSWptZkZ5VWNKZkhMa0ZTcGh3WVFVNGVWbzVMU0xrTkVVTVhJcUFOVDZlbUVBSUJxZ0NYY0RfYjdjNTJLRkZKOHFiRWxaR1VvSEEzUXdxaw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **24.31** | **6.69** | **15.95** | **26.10** | **1,821,219,618,816.00 USD** | **7.58** |
| GOOGL | 14.75 | 5.27 | 18.20 | 24.70 | 3,472,931,946,496.00 USD | -6.35 |
| SNAP | N/A | 4.28 | 57.85 | 14.30 | 9,599,766,528.00 USD | -27.13 |
| PINS | 82.38 | 3.65 | 37.36 | 11.90 | 11,338,250,240.00 USD | -24.66 |

Peers fetched as_of: 2026-12-18; META reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMifkFVX3lxTE42T0FMT0paNDJCdllPUWp3bHd2V1JrN0dWMERTOGhwN0Ewai1oQzBLVWNhVk1SUTJaT3hVdFFyVDY5dDg3YmhiRzNvZ3BKUVdmZ1M4UUhpSy12OS03ek9MUXhNdi03SmNuaEtTSV82by04dU5qSzRaWmJOd19yUQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQR2RobllTdWZYcGtyY3dNS3ZyU1FYLUdZSlFMV25YX1JpTmhiQVM2aENyMjUyaUdXbV9HNDlaLUc2WFpKLWpmcklzdW1tdXdxOXQyS1ljcnJDYUR2aGtfYXVSVVczX2gxWEoyOURjSXhBbTZUaDI2UmNZeENucnhwcWlfcjF0d1lIUnQxUm9IM0FPQjFwQXZN?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxPQ3JBU2cxemJvQmNneS1kY0czdUNReUlNdzc0ejNoQUxuX2lvbkc2VHdobVhjV1hvWDFoMzkxZmJPUFpzRTJwMTBkdWxoNFpSbWt6WGcwOGFpWnB5NGI5N1ZEUkVmcXlCZzU4cVRIeXFhMC1Wd0gtSC1OTVo0ZHhkMC1mRWJZb2c?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQN3VaVE9wLUNpbC1OWW1Ha2lSRVJHSHRYVnZrN0lrSkNlNkVEd2xJSktDUEdjYnhvQ05qVjB2QVQxRWZWQVBHa0NyRlZFRU5ZOHRVZi1lRUN1WDFhaS1oaTR0czRDdnItZ25rRTd2NVVMeWhoNmZybGtoNnc3MktDamJkZFlpdUlra3cwWEcwTnRGdUhMY3BPTQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9UbE1CUnVpVkhETnlCS3pacExIdHI2dl9ONnh3clNYT3Uyc3RnN2xVRXVIZHRsZkdJUWJHZnN6QkhZZFpPbXNmZ3MtNnBWck1iTVp6QVM0LU0?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNV1cwdkxjZVNuQm1MSGZSYlRHMVZidFdRLVlRX2hRc1hNQkZHaVh0bmFmM3ltblpEd1d0TWxreFFRWDJ5bENJWDZoYldONUZ2SXRnNXE2UmZtRi10b1hRZHMzejd2akxzdE1MWHJxRVFNSXdYcGNTTWNaYmNKcm5WcDdEWGRmdXpkX0dzTXNwMmRiTXBLZGdN?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQOVpVWUctNnRVTVlzdHEzV2FJXzRHWlRHNlA1SnZUV0VwZzhiUnBiUWtNbmI1ZWZycjRlQlJ4VGkydnVqcTVJNGxnaFFHTWp5eUhncmxXbTBJUTYxUWlZcFZ6LWllY2FhZ0ZodGRMcHg1RUYyLWxoUk9RNVdpanlfR3VuTUwwNDJRdXdrMFQ1djdsdzhIX19PeXgyclFVRWVy?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbzFPMHpkV0ItSDBqeVotTjRvLU1sdS1CNWJJQ1VXdTc0OUR2ZzAtZUVjS3ZMSFROUTA2Z1c5QlNDaXJncnAtOVBqbzZUSG9pZV9rM1ZrVzRGTkNvMFdkUVNLeE5uWGJEUTRHLXBQT1M4dUJieEZCbm9lSnFBaFpNUWs1T05ETWI1eWJfYlBVZGhmVTc4TExTY2hhaUpMU0hOMV9lbnJ1Q3pISlpUUFVKSGNwY1lFYUdjY01JbmxIeHc?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNODVaUjc5R3pDdGprZUpDMWVBQVpOOXI2QXJQcDZERHBvV212VkM0TExral9GVWtaeG5GbGhMc2dMQ183MFpHNEltYUZVNmczTENoR0xMTS1NNHMtb25QN3k0QjRZMy0tMy1MeTZLN0FDUEQtbUdTMkRpdXdCUkw3cjN0WFcwNnJRaVFMSDk2djJNbnVXN3pFNG5QQm1tbmJzRWNrNlBWSjVaZ1RHbDc1bTJvVzFZZVl3NlFxdHJ6UHVXNGh5eUVxSmZSLS14a0R3RUJR?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPbF96WWdKYmdnWlFTM1R2YlBJTEFSWVc5VVhZOV83NjRRUkNWSFIyb2dDWDR5akpIY25MSzdMZ2xKZ3JVU2NOWEV6V3AySDd4MW5HVEtsQkM2bW90UnBzc1lOa0hES2xoaGFHYjRiZEk1bHhYRUpDakJGd2hvZ2tycjl3RVRnaldFUEV5QVFUVjhoai1VaFk3V0FwX01NRGROVkRQRUJBcjNVeF9SbENWWDl2WEJ1eDl4MlE?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPczRjQmM2d3Fudi1TOThXdHcyNGQzdk9WQmxMTVpsa0xsekpxZ21uT0xLMDhOZjdUVDdUd2I1VjRSSW5SV3VuQ3Vlam44ZnVFdlI2ZGM4Q05SSjl1OXIycGhkR1lPNWJMM3owU0R4bTdEd2VHbG1aSThQb09BcDhHa1FoNUdLcXlpQXhXdm1ycWNfOWdEXy1VdlVEdW41ejg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNSS1rSnBkMmtmNmprMEpMYzZHRlU3T1VLc19YM2dsd3JmWGFCckNDemJ2V0JjZDBsbElPemI4SXVRaHRaRWFQTUhTdXVaaWJtVWRQUk5wZ1M1V3dnRGdka2MxNER3YVc4ZjQyYThSNjloYWFkSWNlY0dhWFJNaFVDZTBtd2dmSE50TXptOVZPdi1yQlNiOFg4Sw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQWGJReHdNdTBFd2ZuN0lPd2ZqYnVlVEd6TVctY2VEeFQxZmo3NXQ0dnh5c1VZa29BMUtpRlFrRlRNX2RBTTJrSEZVRDlfYmpRYlBwZlk4ZndvZzZrQmprUmR4b2dySWhlOEs2Snlhd0IzQnFPSHB0c1IyTWFlNE91YTNBVGkxdVdrak5ydmZKVl9XcEg4eDgzY1ZMMVFibGdl?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxONDRGbjMzOWFlbEZyWUV3WXlPZGJMa3FQMmFkejFiMzgxMlNudHUxcDliYXlob3dJOEp1VUhENkNyRnFuUWRrMS1OWnRIeUtvZXdGeEJqS3RZc2tRamJkMjVRNXlHaVI2b2dqczd1a2doSDl5clU1aU1wWGhuc1lEUWY4d1BNa0tobEhtejM1bmFWZw?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOTHhGbU9VSy1nVndERkdNYkJ3VnRoZDRteVA3ODF6Rk5KYzEydDdOMWxkTk5sVlFfX0VINkhLS3E2NDNkdUFURE5IdGRUdGxYUkNHYWJiakFta3pmbGtJRXN6Ri1CY3hrT1R6el92bEZ4VUJTaktqTzBHcXB5bkktdVo1SWZ4TU5SY0pOQXUteHIxOXNmNU5aTW9DSVI3Y2Q5U05BWFNSTzRwdw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNNHVuVXlyVEw3UGRKRnNCTDQ0ZG1QdE9EZzNjUFNKUTVpRVVPX1puYS1Ba1JRYUlWNHRIajlLZ3B2LUFRR3hCNllkaTJBSWptZkZ5VWNKZkhMa0ZTcGh3WVFVNGVWbzVMU0xrTkVVTVhJcUFOVDZlbUVBSUJxZ0NYY0RfYjdjNTJLRkZKOHFiRWxaR1VvSEEzUXdxaw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
