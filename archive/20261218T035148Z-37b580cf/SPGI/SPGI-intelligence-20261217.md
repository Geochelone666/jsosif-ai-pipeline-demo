# SPGI Intelligence Report

- ticker: **SPGI**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/SPGI/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SPGI/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T03:53:34.196476+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 1, 'ai': 9, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/SPGI** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 9 named publishers; 0 exact duplicates; 18 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 453.9800 |
| Return 1D (%) | 1.2851 |
| Return 1W (%) | -1.4394 |
| Return 1M (%) | 0.5747 |
| Return YTD (%) | -7.3449 |
| Return 1Y (%) | -5.1673 |
| Annualized volatility (%) | 31.7031 |
| Beta vs SPY | 0.4335 |
| Max drawdown (%) | -28.4781 |
| Sharpe (rf=0) | -0.0080 |
| Downside deviation (rf=0, %) | 23.8453 |
| Sortino (rf=0) | -0.0106 |
| Historical VaR 95% (1D, %) | 2.9939 |
| Historical ES 95% (1D, %) | 4.7303 |
| Correlation vs SPY | 0.2160 |
| Tracking error vs SPY (%) | 32.2224 |
| P/E (trailing) | 27.12 |
| P/B | 6.68 |
| EV/EBITDA | 17.64 |
| Revenue growth (%) | 6.80 |
| Forward P/E (estimate) | 22.50 |
| Gross margin (%) | 70.99 |
| Operating margin (%) | 44.09 |
| Return on equity (%) | 17.88 |
| Free cash flow yield (%) | 4.59 |
| MA50 | 452.3352 |
| Close vs MA50 (%) | 0.3636 |
| MA200 | 418.9732 |
| Close vs MA200 (%) | 8.3554 |
| RSI (14, Wilder) | 48.2684 |
| MACD (12,26) | -0.3699 |
| MACD signal (9) | 2.4703 |
| MACD histogram | -2.8401 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SPGI': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 453.9800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.2851 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.4394 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.5747 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -7.3449 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.1673 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.7031 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.8453 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0106 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9939 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.7303 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2160 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 32.2224 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4335 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.4781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0080 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.5023 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 70.9940 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.0930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.8760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.5885 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.1195 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.2684 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.8401 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.3636 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.3554 -> Clearly above the moving-average trend level.

## TAILWINDS

### No AI Disruption: This Moat Stock Is Up 23% During the Nasdaq Correction
- Summary: SPGI shares rose 23% amid Nasdaq downturn, indicating resilience and investor confidence.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNUGhCTnNxNDc0TE5Qa0U2SGtzcHFvQUV6MnFyeFlKSjByRWU5MjNpbWFQUExZWUtucURlYi1wTVdoakhabmNrNnR6Q2paS0VMd1BsdHZqMEdIcnJBN0hHRU5faGhjVDU1cERxam9Fdm1LN3Q4NXZ4QnRBLTFYTWlTcHNjeFNQcUlkQ0RwWkZQVVNidF9MdVJ1S0dVc0FkQ2pHZnFwMWtCWllWckk5Vmw2dlVjOA?oc=5>

### S&P Global Inc. stock outperforms competitors despite losses on the day
- Summary: SPGI stock outperformed peers despite daily losses, showing relative strength in the market.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxQYkNFR2dXVDNLbW15eWZnaWdZS29scXNTR1ItYWJ1bWZoc3VaZTlXTDJxZTF2dzlkTU9icTgteENvdVZEdTNET25id21uQ2JmLVN6UWM4SHN4WWVaTUFEMjhtZjBTTF93SGlIaTkxWFIydm5oRTEtYzlLXzBZNjVjbDU5RXIwRjMzWEl5TkYzbk1RU1RIVHpobHdEOFo2QkpaVTVZQXQ2N2JTdUVjQy1abGhTZEJhNnN3MW16Y2YyRjgzX0pSMVJhNzVmbHA1SGhHZW8zNlBvX3kzWV81dlljUmd3?oc=5>

### TPM by S&P Global to convene shipping and supply chain leaders in Long Beach, February 28-March 3, 2027
- Summary: S&P Global will host a shipping conference in Long Beach, 2027.
- Date: 2026-12-16 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPRnNkTHBpNmd2eDBPVC1kcnNvbGIycHJxb3BwNlBaWUVEeEdhWFdySUtPVFJCTk5fUG5mOGRWY3kzeG9hZFBncGV3MVBuVFQ4djdJZGVSaHZpOTVhT3QxanVrMW42TmYyNHZaRmZGVUZYYkFBNG1SeXNLOV85NnZRS2xLWmtoUkZlYnFteGZ5V0txSVB3Q2tSUnkzaWI?oc=5>

## HEADWINDS

### S&P Global (SPGI) Stock Looks Overvalued Even With New Growth Paths
- Summary: SPGI shares appear overvalued despite new growth prospects, suggesting potential downside pressure.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQVjlVdlJnZk40dG1qbFd2ZUl3SW1EZzZITVF1d0ljc1B0S1BwM3M2bFlCMUhjTGo0bXE0eDA2X2pOd0tZa3lEQWFRdEk0bnR4R1VmcDlmSV8xVWpoNW54ZTJBclZEZGdQd1FvSjl3STFUaHVpcTRGVkRXbjNsanI3NVNEYkNldlg3WDVVNzM4YW4tVW8y?oc=5>

### S&P Global Warns of Soft Issuance as Capital IQ Separation Remains Uncertain
- Summary: S&P Global cautions that issuance may be weak amid Capital IQ split uncertainty.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPblZOX0F0RFgwSjcwcW80Vk55OC1MUUVBc2hxY2Qwdl93UV9hWk9KZmRkVWIzWUN6akpEM2V3eGN4WVBET0xZX2x6bHNNaVotSmJrLU9mLWtyZVZUaUtHX2V0ckNaQjRSWVZIaVJqUnQwRmpkTHhyZ1dMa3M3WFI0REZ4a2ItTV9DdW5LUEgyVHBVS3F1dnVGQQ?oc=5>

## CATALYSTS

### S&P Global declares $0.97 per share dividend for fourth quarter 2026
- Summary: S&P Global declares $0.97 per share dividend for fourth quarter 2026
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOcDJ3THlSeDVqOEFGOUhUZm9HVG9DSkNGV2NVSUNiaktFdGNHUExyYXIyellMLTFQT3lkWHhUWTc5Uzl4Uk45MUVLblZobVlHSkVPYXA4NFBvVjhXX1Y0WlJYczBEVzBHZnZvWUhLWVZpcnJtV1JpMDFQb1JRTmZZQktuLThWWWRHLVktX2JNRDRDS1dfUGF3a01tYlRXWWxMTE8zWk1FSFpGMm1fT05RZkdjZmpIa1lqZG1zZg?oc=5>

### Mastercard vs. S&P Global: Which Financial Stock Is a Better Buy for 2027?
- Summary: Analyst comparison of Mastercard and S&P Global for 2027 investment potential.
- Date: 2026-12-15 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNUTlzUWEwdE12VEo0OGRUREY0TVl1bUxsVUF6Ty1Gc3FzRURsdUtHR1RyV0VYYWtwejVRUVpEZDJaUjhCVEZnVDlhMEFYbWtwRG5DMV9KY3NDdlpTNGU1QXFGbXVzODBlXzZBM0xqcmtYYUtPS2xJN1M5SXZ3SHBDYmFGQjRiY1ljSkVOaGJUazdRa3J1S0VRTzRYY2VWX2Vka21ZRnhJSDNpSU5naWRudHdENWR5bjQ5UzRqdklXaUlhRFpkemZz?oc=5>

### S&P Global Buys Majority Stake in Agusto & Co.
- Summary: SPGI acquired a majority stake in Agusto & Co., expanding its portfolio and market reach.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPSDBZWTF1bVk4T3F4N0NKd1hhLVJjQ0prWFlxRHdZNVdZMkFRcjlITkkySEtqNFFGOHZKcVBpV0ZZSDVXUDZYLTk0UUd6a2VSSHJ4dGc2ZmJPWE83M3oyOVJvcDBEcXp3YXJOU3FCRVJXVDM2cEhLT3VUWmRBcUM2WjE5REpzOTRsbVhGVVczR0t1ZHljcFZFbXI4em9PSmJUcGFPWmFCZTB5a25FenFEY2lWM0NzUE5ydjI0?oc=5>

### S&P Global (SPGI) Takes Majority Stake In African Ratings Firm
- Summary: S&P Global acquires majority stake in an African ratings firm.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOV295eWRXVUNJTUlsZ1VXRHRsT3EwV1Jyb2dpMnJzbTQwMkhhZ3Q5YVRBUTFneUFPNnhwTlY5MlJhYWJ2SkQxTzJCQTJVZDY2N1VXRG5CNmRwb0VHbzhfYUl2UUJWOC1YRGk1M216ang4Tl8yVDRyQlNmcVRTZ3k5WkpQOFRPQTlJS0stS2xHS0RDaWpWRGpzbDN1UHVRYTZsQXk1M1BROVZGVllXcVFfMXVRTmNaTkxQRzh6cFFCOXVZZVQ4SElKQzhIODdLUFpSclkwM2Zn0gHbAUFVX3lxTE53YlNyekhPb25UYVZaVXRPNE5zclhKZ082ajJ6WlV6UWlOa1FpREpJeHUyWGM4Y1ZXVGk4eVU2bHpjQ0RJR2dwR2RBM29OVjJCMk0xZUFWQjQxaG1taXFaTGpvcHNZYU05MTI2QjhkdEVKX1Nldy1NMVoxUnluOTZ3Q0NVUm5iU3pOaUVYVWlNcHRqSnk5QUhCb3k3TUtJazgxT3ZwdHdWaGNRWkh2LU9JU090dE9sUU4zUUlGLVc0dEp3YWkzWWlickQwaGFmNnFFLVdKY21IYzUzQQ?oc=5>

### S&P Global completes majority stake investment in Agusto & Company...
- Summary: S&P Global completes majority stake investment in Agusto & Company.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPTGJidC1kYzZkQjVDU1dQRFFlT2dCTHFYaG1yckhhWVZHOWd1ZlYxNmRabXR4NU9wOExNRTlvdlBxSXVXZUZQZlhRT21XdENxQ3BCZk9SWUFvdDZtX3lGRXhVUjNzU2ZHMzdNTVBQSFgxTlZFU0Z6eG9ObjlILWVJbmZqaDB6NGFTeEVGVlE3bmdldWc5VFFNMTFRRVB4ZUlzZXRwTjVGaU1CM3VDX19CR0lfRFg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SPGI** | **27.12** | **6.68** | **17.64** | **6.80** | **131,608,805,376.00 USD** | **-5.17** |
| MCO | 30.05 | 24.58 | 21.35 | 0.80 | 80,318,586,880.00 USD | -5.82 |
| MSCI | 33.10 | -14.99 | 25.62 | 12.40 | 45,081,464,832.00 USD | 14.01 |
| FDS | 20.27 | 5.20 | 13.27 | 6.30 | 10,411,348,992.00 USD | 1.47 |

Peers fetched as_of: 2026-12-17; SPGI reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 1,567,000,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 1,240,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/64040/000006404026000058/spgi-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxNUGhCTnNxNDc0TE5Qa0U2SGtzcHFvQUV6MnFyeFlKSjByRWU5MjNpbWFQUExZWUtucURlYi1wTVdoakhabmNrNnR6Q2paS0VMd1BsdHZqMEdIcnJBN0hHRU5faGhjVDU1cERxam9Fdm1LN3Q4NXZ4QnRBLTFYTWlTcHNjeFNQcUlkQ0RwWkZQVVNidF9MdVJ1S0dVc0FkQ2pHZnFwMWtCWllWckk5Vmw2dlVjOA?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxQYkNFR2dXVDNLbW15eWZnaWdZS29scXNTR1ItYWJ1bWZoc3VaZTlXTDJxZTF2dzlkTU9icTgteENvdVZEdTNET25id21uQ2JmLVN6UWM4SHN4WWVaTUFEMjhtZjBTTF93SGlIaTkxWFIydm5oRTEtYzlLXzBZNjVjbDU5RXIwRjMzWEl5TkYzbk1RU1RIVHpobHdEOFo2QkpaVTVZQXQ2N2JTdUVjQy1abGhTZEJhNnN3MW16Y2YyRjgzX0pSMVJhNzVmbHA1SGhHZW8zNlBvX3kzWV81dlljUmd3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPRnNkTHBpNmd2eDBPVC1kcnNvbGIycHJxb3BwNlBaWUVEeEdhWFdySUtPVFJCTk5fUG5mOGRWY3kzeG9hZFBncGV3MVBuVFQ4djdJZGVSaHZpOTVhT3QxanVrMW42TmYyNHZaRmZGVUZYYkFBNG1SeXNLOV85NnZRS2xLWmtoUkZlYnFteGZ5V0txSVB3Q2tSUnkzaWI?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQVjlVdlJnZk40dG1qbFd2ZUl3SW1EZzZITVF1d0ljc1B0S1BwM3M2bFlCMUhjTGo0bXE0eDA2X2pOd0tZa3lEQWFRdEk0bnR4R1VmcDlmSV8xVWpoNW54ZTJBclZEZGdQd1FvSjl3STFUaHVpcTRGVkRXbjNsanI3NVNEYkNldlg3WDVVNzM4YW4tVW8y?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPblZOX0F0RFgwSjcwcW80Vk55OC1MUUVBc2hxY2Qwdl93UV9hWk9KZmRkVWIzWUN6akpEM2V3eGN4WVBET0xZX2x6bHNNaVotSmJrLU9mLWtyZVZUaUtHX2V0ckNaQjRSWVZIaVJqUnQwRmpkTHhyZ1dMa3M3WFI0REZ4a2ItTV9DdW5LUEgyVHBVS3F1dnVGQQ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOcDJ3THlSeDVqOEFGOUhUZm9HVG9DSkNGV2NVSUNiaktFdGNHUExyYXIyellMLTFQT3lkWHhUWTc5Uzl4Uk45MUVLblZobVlHSkVPYXA4NFBvVjhXX1Y0WlJYczBEVzBHZnZvWUhLWVZpcnJtV1JpMDFQb1JRTmZZQktuLThWWWRHLVktX2JNRDRDS1dfUGF3a01tYlRXWWxMTE8zWk1FSFpGMm1fT05RZkdjZmpIa1lqZG1zZg?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNUTlzUWEwdE12VEo0OGRUREY0TVl1bUxsVUF6Ty1Gc3FzRURsdUtHR1RyV0VYYWtwejVRUVpEZDJaUjhCVEZnVDlhMEFYbWtwRG5DMV9KY3NDdlpTNGU1QXFGbXVzODBlXzZBM0xqcmtYYUtPS2xJN1M5SXZ3SHBDYmFGQjRiY1ljSkVOaGJUazdRa3J1S0VRTzRYY2VWX2Vka21ZRnhJSDNpSU5naWRudHdENWR5bjQ5UzRqdklXaUlhRFpkemZz?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPSDBZWTF1bVk4T3F4N0NKd1hhLVJjQ0prWFlxRHdZNVdZMkFRcjlITkkySEtqNFFGOHZKcVBpV0ZZSDVXUDZYLTk0UUd6a2VSSHJ4dGc2ZmJPWE83M3oyOVJvcDBEcXp3YXJOU3FCRVJXVDM2cEhLT3VUWmRBcUM2WjE5REpzOTRsbVhGVVczR0t1ZHljcFZFbXI4em9PSmJUcGFPWmFCZTB5a25FenFEY2lWM0NzUE5ydjI0?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOV295eWRXVUNJTUlsZ1VXRHRsT3EwV1Jyb2dpMnJzbTQwMkhhZ3Q5YVRBUTFneUFPNnhwTlY5MlJhYWJ2SkQxTzJCQTJVZDY2N1VXRG5CNmRwb0VHbzhfYUl2UUJWOC1YRGk1M216ang4Tl8yVDRyQlNmcVRTZ3k5WkpQOFRPQTlJS0stS2xHS0RDaWpWRGpzbDN1UHVRYTZsQXk1M1BROVZGVllXcVFfMXVRTmNaTkxQRzh6cFFCOXVZZVQ4SElKQzhIODdLUFpSclkwM2Zn0gHbAUFVX3lxTE53YlNyekhPb25UYVZaVXRPNE5zclhKZ082ajJ6WlV6UWlOa1FpREpJeHUyWGM4Y1ZXVGk4eVU2bHpjQ0RJR2dwR2RBM29OVjJCMk0xZUFWQjQxaG1taXFaTGpvcHNZYU05MTI2QjhkdEVKX1Nldy1NMVoxUnluOTZ3Q0NVUm5iU3pOaUVYVWlNcHRqSnk5QUhCb3k3TUtJazgxT3ZwdHdWaGNRWkh2LU9JU090dE9sUU4zUUlGLVc0dEp3YWkzWWlickQwaGFmNnFFLVdKY21IYzUzQQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPTGJidC1kYzZkQjVDU1dQRFFlT2dCTHFYaG1yckhhWVZHOWd1ZlYxNmRabXR4NU9wOExNRTlvdlBxSXVXZUZQZlhRT21XdENxQ3BCZk9SWUFvdDZtX3lGRXhVUjNzU2ZHMzdNTVBQSFgxTlZFU0Z6eG9ObjlILWVJbmZqaDB6NGFTeEVGVlE3bmdldWc5VFFNMTFRRVB4ZUlzZXRwTjVGaU1CM3VDX19CR0lfRFg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
