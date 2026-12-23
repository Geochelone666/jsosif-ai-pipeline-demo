# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:43:28.099605+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 1, 'ai': 5, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 7 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1059.0400 |
| Return 1D (%) | 0.0066 |
| Return 1W (%) | 0.4010 |
| Return 1M (%) | -0.8850 |
| Return YTD (%) | 29.6064 |
| Return 1Y (%) | 29.6127 |
| Annualized volatility (%) | 31.6716 |
| Beta vs SPY | -0.2055 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 0.9865 |
| Downside deviation (rf=0, %) | 18.0870 |
| Sortino (rf=0) | 1.7274 |
| Historical VaR 95% (1D, %) | 2.5339 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1029 |
| Tracking error vs SPY (%) | 36.8469 |
| P/E (trailing) | 27.86 |
| P/B | -31.42 |
| EV/EBITDA | 18.12 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.55 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.94 |
| MA50 | 1042.0929 |
| Close vs MA50 (%) | 1.6263 |
| MA200 | 889.1813 |
| Close vs MA200 (%) | 19.1028 |
| RSI (14, Wilder) | 51.6603 |
| MACD (12,26) | 2.1357 |
| MACD signal (9) | 7.0355 |
| MACD histogram | -4.8998 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1059.0400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0066 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.4010 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.8850 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.6064 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 29.6127 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6716 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.0870 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7274 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5339 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1029 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.8469 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2055 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9865 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.5540 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.9355 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.8620 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.6603 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.8998 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.6263 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.1028 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson (MCK) Stock Up 4.1% Today Along With Drug Distribution Peers
- Summary: McKesson (MCK) Stock Up 4.1% Today Along With Drug Distribution Peers
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPek9DbnE1RzBNdXNiWnVoOFlNUmpTRFhXd1lYT0NTWnlsUDY4c2VUZjZfaVNOQzVrc1cyeHVOcG9vekxxZ3daemNqamhYamdkalBYU09WOGNUT1lYMEtEb0xIMFVzeHlZdWkzRTV2WDVVRm5qVTNUbV8wc2libU5FMlZ5RndnQWJ6LVlkaGVpRmNvVWRWNllORkxKUmZySjVYX1BpczFnaw?oc=5>

### McKesson (MCK) Cheers Main Street Pharmacy Access Act Win For Community Care
- Summary: McKesson celebrates the passage of the Main Street Pharmacy Access Act, which is expected to improve community pharmacy operations and expand patient access to medications.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxOV3RBUFNZWkVvS3VxNS1tSXJ5MHJpNkUxRkszbDByMGJ1dFctWTJseUlqM2JfQ2FyUTVFSTM2aXhidGVrZmttMGJKbkg5WnBTd2lfM2tCSjk0VFVVRG9iaUhmd2lyVFZIWGhZR3oxOGVDVXZ6bVJHZlIwdG95U2w4aXNlaDBmMk9DWk9DNDBLY3JzaV9JTkFTVzhIdW0wdEZCUDdIUXJKc0hiMUM4bDJ3aXUxa2prRU1SdEF1bTZJYUNqOFnSAcgBQVVfeXFMTl9EZ0R3OUExN01DNW5OM0RIMGx5Q2Z1dlg1a1ZHSDJsVEhsNHhUOWZhRjlsTmxOa1JrX1EteDFzMGhpR3c0QmZBaDdrT3BkVlh1TGtyRmY4MmhhcHUybnp0WUl2YzM4elRidmZCejI5bXJSOTNMVl80OTl6WGpKRDVkUEF1SW5DOS1kYzMwU0tJc0gwYTYxYXl3U3c4MFZoUWNnb2VGUU02MV9ZNjJDX3FYY2YwYjFUOWlZQVdpX3VDbE1SLUl3MnE?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### McKesson (MCK) Gains As Market Dips: What You Should Know
- Summary: McKesson shares rise as broader market falls.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNcGxYMnYxaWd2dVZCcU02VW5SZm83ajN3X3BhY2NWQTk3T19TS1FqY0hZZE9LWVo0dlBuNldTQlNUOVJlTVRGVmV3eDNBRTQtU2gxTThNd3FDVVl0bnNzU09tM3RWQXJheGt3N1E1cUVhUDYxRWpvVlpLbmdJV1ZQTzlLMU1hTnJqWjRzN19TUkd3REN4aWRseFRqdw?oc=5>

### Analysts Offer Insights on Healthcare Companies: Regeneron (REGN) and McKesson (MCK)
- Summary: Analysts provide commentary on McKesson and Regeneron, discussing financial performance and strategic outlooks for the healthcare sector.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxQU3BHYXYwa2ZUaU5GSEJoczl4aVVPU29DRl9OUmU2U1h2UlBZVUV5SUR3WXhGdDRuS0pGS0FCSjk4WlNJaldYYlJWZHZpMTU4b1h4Ujg3NGpLRllZTlJaTnJjQl9WSWxaTDdoTXZwbFdmOW9xdDBDT3BwR0tScDc3M2N2MTA2OHdvWW5WdGc3MFg3QzhXX210a0hiT1c5TWxRY1N0ZzI4SDlCT2xPTmRFRjFicFFvS3IzTk03UXhUalR1NWZRUTFSTFlOSEttV01XSHpwUkN1MzdmSzE1bk8yNVljMG9hZzdBNDlLTmdXY0NiQQ?oc=5>

## RISKS

### McKesson (MCK) Rises After Antitrust Lawsuit But Undervalued Narrative Still Holds
- Summary: Antitrust lawsuit against McKesson may pose regulatory risk.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPczZTdGFOWDhTTkJ3QmNlVHRNOWVpb0UtNEhDSTlHY0tFVHlnX1AxUTFUeWhJNjczYXgtRGFxWi1BNENiV1paLUQyZVJNT0ZGZWhzV010cTE3QUxsVzhTaUlEQmhZdUc1dWozblpmM3o5Qnp5VkVJcS0xYmJLWEs2bkxHQkM0dXYzOTZYQnAzMEt1bVBRSVZfdEJFbWZpdFVmbVR5VjlZSHV4M0x4a3FIOWxocVhZdFVwNThhekJQR0h0WE1r0gHKAUFVX3lxTE8zQ3BWXzBfNUItSzc2S2M0Qzg4UFNfYTFxZm1oeU5JWkRocm84dTBUYVFaaHYteFlfRUpYU1R4NEc2R19rcDlVLTRQY2RkMzZXRXlTdV94RlJhM1k2aWRvUDFPUUN4QXA4bHRkaG45T00xVkI0RHdKMng3M3EwLXJjNEVyU1BiWTJzaTg0TUIwRlFCT2JZM0pMNmxua29zRlA0c21pbTNDQXlUVHdKOGhvYzZzV1lMWE5qSjhONnpYejhrTmUwY3VQZVE?oc=5>

### Did Antitrust Lawsuit Just Shift McKesson (MCK) Investment Narrative?
- Summary: An antitrust lawsuit may alter investor perception of McKesson, potentially affecting its valuation and strategic direction.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNRWt1VmNpOGlRM0xUaU4yRVZJR1lSc3V6eUNlcEJBYkdQa1NickJMbnlpTE92a0ZOOEJVOWV6Y1pQTW5wbkc4bVRfXzRuajhobm1MY1k1ZWo1a1Q0cHdqSFRMYk9XVVFHYjdnNWJROFdhQmZ4UldqNzhhbmNkQnk5czRySHdna1VWTTVSQ3ZvbzhYNWFZM3ZmVmtTRTdNWmNEYUNJOEEwX2l1YXdKZVBacDVXOFpIc3hLVTI2YldydFEtMXlu0gHKAUFVX3lxTE55bXktZGZDWmdfYTIwOEpPOGNaWUdTMjNmOWV3MWRXTkNiZHFuSXRYN0lxRzNVOEJIb3RqRVg5TThWbTZydjRSN3RKMHA4RDRSaE5VQTdSaVVaX1VGRnRqaGhGYThvb2ljSUNrYmU3bEszMmRodnZLOVZ4ODlodDQ4YkJZZnJYWmdkUEF1NkdwRVNOM3VIbklzbk5kaGZEejNhVFlpdFZhV3ljSUlYREdVeVZEZG8yWExBVUdOT3YteHFfa2FuZHBXUUE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **27.86** | **-31.42** | **18.12** | **7.60** | **124,717,441,024.00 USD** | **29.61** |
| COR | 20.03 | 19.67 | 13.46 | 5.50 | 68,433,911,808.00 USD | 3.51 |
| CAH | 34.95 | -21.12 | 15.35 | 5.50 | 63,655,034,880.00 USD | 34.38 |
| CNC | 21.85 | 1.42 | 5.04 | 0.20 | 31,585,337,344.00 USD | 64.40 |

Peers fetched as_of: 2026-12-22; MCK reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 29,980,000,000.00 USD; period 2011-04-01/2011-06-30; fiscal year/reporting period 2011/Q1
- Net income (latest available single quarter): 1,218,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/927653/000092765326000281/mck-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipwFBVV95cUxPek9DbnE1RzBNdXNiWnVoOFlNUmpTRFhXd1lYT0NTWnlsUDY4c2VUZjZfaVNOQzVrc1cyeHVOcG9vekxxZ3daemNqamhYamdkalBYU09WOGNUT1lYMEtEb0xIMFVzeHlZdWkzRTV2WDVVRm5qVTNUbV8wc2libU5FMlZ5RndnQWJ6LVlkaGVpRmNvVWRWNllORkxKUmZySjVYX1BpczFnaw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOV3RBUFNZWkVvS3VxNS1tSXJ5MHJpNkUxRkszbDByMGJ1dFctWTJseUlqM2JfQ2FyUTVFSTM2aXhidGVrZmttMGJKbkg5WnBTd2lfM2tCSjk0VFVVRG9iaUhmd2lyVFZIWGhZR3oxOGVDVXZ6bVJHZlIwdG95U2w4aXNlaDBmMk9DWk9DNDBLY3JzaV9JTkFTVzhIdW0wdEZCUDdIUXJKc0hiMUM4bDJ3aXUxa2prRU1SdEF1bTZJYUNqOFnSAcgBQVVfeXFMTl9EZ0R3OUExN01DNW5OM0RIMGx5Q2Z1dlg1a1ZHSDJsVEhsNHhUOWZhRjlsTmxOa1JrX1EteDFzMGhpR3c0QmZBaDdrT3BkVlh1TGtyRmY4MmhhcHUybnp0WUl2YzM4elRidmZCejI5bXJSOTNMVl80OTl6WGpKRDVkUEF1SW5DOS1kYzMwU0tJc0gwYTYxYXl3U3c4MFZoUWNnb2VGUU02MV9ZNjJDX3FYY2YwYjFUOWlZQVdpX3VDbE1SLUl3MnE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNcGxYMnYxaWd2dVZCcU02VW5SZm83ajN3X3BhY2NWQTk3T19TS1FqY0hZZE9LWVo0dlBuNldTQlNUOVJlTVRGVmV3eDNBRTQtU2gxTThNd3FDVVl0bnNzU09tM3RWQXJheGt3N1E1cUVhUDYxRWpvVlpLbmdJV1ZQTzlLMU1hTnJqWjRzN19TUkd3REN4aWRseFRqdw?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxQU3BHYXYwa2ZUaU5GSEJoczl4aVVPU29DRl9OUmU2U1h2UlBZVUV5SUR3WXhGdDRuS0pGS0FCSjk4WlNJaldYYlJWZHZpMTU4b1h4Ujg3NGpLRllZTlJaTnJjQl9WSWxaTDdoTXZwbFdmOW9xdDBDT3BwR0tScDc3M2N2MTA2OHdvWW5WdGc3MFg3QzhXX210a0hiT1c5TWxRY1N0ZzI4SDlCT2xPTmRFRjFicFFvS3IzTk03UXhUalR1NWZRUTFSTFlOSEttV01XSHpwUkN1MzdmSzE1bk8yNVljMG9hZzdBNDlLTmdXY0NiQQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPczZTdGFOWDhTTkJ3QmNlVHRNOWVpb0UtNEhDSTlHY0tFVHlnX1AxUTFUeWhJNjczYXgtRGFxWi1BNENiV1paLUQyZVJNT0ZGZWhzV010cTE3QUxsVzhTaUlEQmhZdUc1dWozblpmM3o5Qnp5VkVJcS0xYmJLWEs2bkxHQkM0dXYzOTZYQnAzMEt1bVBRSVZfdEJFbWZpdFVmbVR5VjlZSHV4M0x4a3FIOWxocVhZdFVwNThhekJQR0h0WE1r0gHKAUFVX3lxTE8zQ3BWXzBfNUItSzc2S2M0Qzg4UFNfYTFxZm1oeU5JWkRocm84dTBUYVFaaHYteFlfRUpYU1R4NEc2R19rcDlVLTRQY2RkMzZXRXlTdV94RlJhM1k2aWRvUDFPUUN4QXA4bHRkaG45T00xVkI0RHdKMng3M3EwLXJjNEVyU1BiWTJzaTg0TUIwRlFCT2JZM0pMNmxua29zRlA0c21pbTNDQXlUVHdKOGhvYzZzV1lMWE5qSjhONnpYejhrTmUwY3VQZVE?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNRWt1VmNpOGlRM0xUaU4yRVZJR1lSc3V6eUNlcEJBYkdQa1NickJMbnlpTE92a0ZOOEJVOWV6Y1pQTW5wbkc4bVRfXzRuajhobm1MY1k1ZWo1a1Q0cHdqSFRMYk9XVVFHYjdnNWJROFdhQmZ4UldqNzhhbmNkQnk5czRySHdna1VWTTVSQ3ZvbzhYNWFZM3ZmVmtTRTdNWmNEYUNJOEEwX2l1YXdKZVBacDVXOFpIc3hLVTI2YldydFEtMXlu0gHKAUFVX3lxTE55bXktZGZDWmdfYTIwOEpPOGNaWUdTMjNmOWV3MWRXTkNiZHFuSXRYN0lxRzNVOEJIb3RqRVg5TThWbTZydjRSN3RKMHA4RDRSaE5VQTdSaVVaX1VGRnRqaGhGYThvb2ljSUNrYmU3bEszMmRodnZLOVZ4ODlodDQ4YkJZZnJYWmdkUEF1NkdwRVNOM3VIbklzbk5kaGZEejNhVFlpdFZhV3ljSUlYREdVeVZEZG8yWExBVUdOT3YteHFfa2FuZHBXUUE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
