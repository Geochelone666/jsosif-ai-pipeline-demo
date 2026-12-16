# GOOGL Intelligence Report

- ticker: **GOOGL**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/GOOGL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GOOGL/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:05:12.170967+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/GOOGL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 9 named publishers; 3 exact duplicates; 19 HTTPS source links; largest publisher share 21.05%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 266.5900 |
| Return 1D (%) | -0.8406 |
| Return 1W (%) | -7.3536 |
| Return 1M (%) | -9.7962 |
| Return YTD (%) | -14.5960 |
| Return 1Y (%) | -13.5715 |
| Annualized volatility (%) | 34.6821 |
| Beta vs SPY | 1.2589 |
| Max drawdown (%) | -34.0273 |
| Sharpe (rf=0) | -0.2402 |
| Downside deviation (rf=0, %) | 24.6772 |
| Sortino (rf=0) | -0.3375 |
| Historical VaR 95% (1D, %) | 3.3382 |
| Historical ES 95% (1D, %) | 4.8678 |
| Correlation vs SPY | 0.5602 |
| Tracking error vs SPY (%) | 29.0050 |
| P/E (trailing) | 13.71 |
| P/B | 4.89 |
| EV/EBITDA | 16.88 |
| Revenue growth (%) | 24.70 |
| Forward P/E (estimate) | 17.04 |
| Gross margin (%) | 60.86 |
| Operating margin (%) | 33.32 |
| Return on equity (%) | 44.29 |
| Free cash flow yield (%) | -0.04 |
| MA50 | 303.3222 |
| Close vs MA50 (%) | -12.1100 |
| MA200 | 334.3346 |
| Close vs MA200 (%) | -20.2625 |
| RSI (14, Wilder) | 36.1024 |
| MACD (12,26) | -6.9286 |
| MACD signal (9) | -6.4635 |
| MACD histogram | -0.4651 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GOOGL': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 266.5900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.8406 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.3536 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -9.7962 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -14.5960 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -13.5715 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.6821 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 24.6772 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.3375 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3382 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.8678 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5602 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.0050 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2589 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.0273 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2402 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.0420 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 60.8570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.3210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 44.2860 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -0.0360 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.7112 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.1024 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4651 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.1100 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -20.2625 -> Clearly below the moving-average trend level.

## TAILWINDS

### Alphabet Stock Moves Higher: What's Going On?
- Summary: Alphabet Stock Moves Higher: What's Going On?
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdlRleTNET2steTdGdmVyeE12OE5LT09zbUF2eU5vZnBveldFLXo3UE5GZGVVVEpGbm1LZHRtZEZ2NmVCeVB0aUo3T0pRRkdrSTJTZEZEaklGeEtpVm45VWYycmZvbzc2cUNOQlZhcFQ5LURYajl4akhKWEVmdlJlVXRteW9Fa2RxXzZYckVzRkVnM1dtMlFTVGxXNmpwaEhWVVdUUi12b2Q?oc=5>

### Alphabet Stocks Edge Higher After New York Times Expands Google AI Licensing Deal
- Summary: Alphabet Stocks Edge Higher After New York Times Expands Google AI Licensing Deal
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOQUZINmgzOUh3U1lYcXRUb09IMzZmTFB1N0JuN0tqUDhHbjdFMW1qZE5NS043VDh5dGl5U3J3NWhSbUM5TGd1c1FqMXlkOTAta3dLREFuY3JyN0hyZzRQWTIwZkVoUC1xclhfSmhwV3BYc2hOSE1jU0FsZDVFaHdOeG5GUnZUSkFrVjRVa3Q3SVRvRnQwNE1BLWVVWVVmWTdYbkxHUkRoRlJkUERRQk0wQWhZa0RJTXVtZGVTUENOS3VGM3RlVUxpb2VTTEc1a0lZb1NNa3JKNF8?oc=5>

### Alphabet After 33% Sell-Off: Why I'm Upgrading To Buy Again (GOOGL)
- Summary: Alphabet After 33% Sell-Off: Why I'm Upgrading To Buy Again (GOOGL)
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQeVB5R3kyZUJGRENBMnF0MkpaaWxmRjRKbGQwTzhTZUJvNGZEU2NlR0NxNHhXUm9KUldQV09qVDB5akZMenQwa1JTU2FBSGlCWWRiZU9RNWNGUFJGdlctZlp4RDZhY0R4NmRodjdScl9VMlhHZUlGV2lmeExZUmVpZnU5VzQ3d2FncmIwdEkxUGppYWpkSnJRNkEzNmVvWW5xbnF4b3VfVlI?oc=5>

### Alphabet: Priced As If The AI Build Will Pay Like Search (GOOGL)
- Summary: Valuation reflects AI build paying like search, indicating positive outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPOE9MY2ExT3R0XzdUaTZnUXcwY1djc2FRQ1JxX2VZVWl0UHBaaWhNMmRPZGlWS3lzLWhUZk5FNWlmcHVMNVNzNzVCS2ptUlNKQXFaY2tBX29WNk05emRFSHF4b1F5bU9sajZmaXlKQW4tVkdYbE9NOHpWc21VeWFnZ212dXBPalhiX05uS0NOOENfQnNITXhqbzh6R00?oc=5>

## HEADWINDS

### Why Alphabet Stock Dropped on Friday
- Summary: Alphabet stock fell on Friday, indicating short-term downside pressure.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQOERwLTJLczIteXNVVUo2b2tZN2t4bHYycWVCNFpxUE1zTE95ZUxzSU1ROXh5eDhXRk1NRnpPRzROeThBVjhyZHMxOUEtdFR3RG1WUnVWei1TQ3NkOWtBeEVMeGoxWUxwem5OZmM3QkM5N2pRakU2djdnNVBXejFSdm14Z2QxUnNpM2dRdUl3aFhXeDA3ZEZHRlVkNy1XVHM?oc=5>

## CATALYSTS

### Alphabet: Neon Is A True Game-Changer (Rating Upgrade) (NASDAQ:GOOG)
- Summary: Alphabet launches Neon, a new AI platform, boosting its product portfolio and market perception.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOTUdiYUV0S3FVeGZ0MnBqUHZTQm1TeGUwdUpoNlhESjZONG5tY3E3QkhzUzhNdHhUQ09Bd1dRRFAxcm5QRWpxSDl4QVhvS0I2S3Qzc1RpUmNOaDctb1hMaXpncXJQakFTQzl4VnpOOXoxdm1hdEN6b1BRbmZOQl9FeTNjdXZONnJfd2RzNUZIRkc?oc=5>

### Why does JPMorgan see 41% upside for Alphabet stock?
- Summary: JPMorgan projects a 41% upside for Alphabet, indicating strong bullish outlook.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQVHB2RVRHUEV5SF9kdHhpdWNnQ2FVUC1nRlN4RFZUMFc4c1FCOTN4MjNvSG1hM1NvTHlVd2QzY3EyNW4wSEI2aXkteVJjTERWTUNBYzYtTFJZUkt5cTVnLXlJQmV2SEdDU3hHVng5amZ0Sjh6a2daS2lOcFhvTzgwQVRUTDh1WExmQnNQV0FTWWxIV3dSQjZzSEdEQjJjWFFHOUNQWU1PaTY2RFU?oc=5>

### Wells Fargo Is More Comfortable With Alphabet (GOOG). Here’s Why.
- Summary: Wells Fargo expresses increased confidence in Alphabet, suggesting positive market sentiment.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPYlJUbEVyYTQ4MnJ3Y2pkRElRX01nakN4WExJVkdqckpyTU4zR3h2YmU3SDlmdjRieDV4UnFtUXVCNHZLR2Y3MDhmbF94S3hzejFhN2w4VkV1LXd5c3lQeEYybXQ0Mi1VVWhGN0JFUUpJSmU5blJiZzVKbENldDgzT0pDTkxMdzliR3UxLWc4azNyYWoxT0hVMUE3UTZ2TE9nNlBEbw?oc=5>

### Alphabet Has 53 Buy Ratings and No Sells. So Why Is the Stock Down 15% This Year?
- Summary: Despite many buy ratings, Alphabet's stock fell 15%, raising questions about market dynamics.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPZW4tcVFwN3VtTEhJX0Z2SmktT0xxcGpuanJkdzZ4NlpORWNEbVJJYjdSdUw4dERXWkRyRU8wVEoyMDlLaTdZZGRRVWtjM2pUUTkyeDFTdWdLRzh6bzBJYmRHZWg0SFRiUXFPaUx6cjBDTDRSanVQdEdUV005X1otekxUb1ZqQ3J6TkZMLWNfUWZGN0FNeUh2NUtOOGozRGZPU1RCeDVrazN2M0M5NmtJeFQtNjBnaDZPd2cxUmhuQQ?oc=5>

### If I Could Only Buy 1 Growth Stock With $500 Before the End of the Year, This Would Be It -- a Stock That Has Averaged Annual Gains of 21% Over the Past Decade
- Summary: Investor recommends Alphabet as top growth stock, citing 21% annual gains.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOVmtZcVd4NmVlcURFbmVkSHJjTlkwSmZ5ZVJQQThMT0J5Z0xncldhWjlOcWo4ckZaWnJtVGcyWlJpYWo2UVRCc2hNRWstUDlLUGhra3J6YnpZNzg4cTZlT0ViR3J0bUVBM05wR0p3R2xDOGNQeXNPYzg3T1JMQVYxSjBWRDJDUEtQa1RTQ1A4bHB0SnVqQUs1cmpadENMaHg3MjJMeXkxMS1wOG5XR1U4MkpJUzFlU2lqSlNyVndhZ2ZPSkdVZXJPcUx3?oc=5>

### Here is Wall Street’s Updated GOOGL Stock Price Target for 2027
- Summary: Wall Street updates GOOGL price target for 2027, reflecting revised expectations.
- Date: 2026-12-15 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPOHRHOEc3TWlKUEZvblpxRGtkbHlJeDI0dFBLWXlsOVpmNm1vQ0F0cnEyN0ZrMjlVOWdTdmk2Y3FTcFAwRjVQTnhIZEY1LUtzVW4zRDZaY2hHb1Jjbl93Mm0tV2NnbGhJRTlzRzdHRDViUVBZek83ZXAtX3VuTFVGQnJWa2sxZlZ2ZDJTQU0yRkdQRGx6Rl9WZDlPZTR0N01CTU5qLXNsdW96QUZoSHlwY255MUdhOGhKSGhtNTMzUkc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GOOGL** | **13.71** | **4.89** | **16.88** | **24.70** | **3,228,035,448,832.00 USD** | **-13.57** |
| META | 22.44 | 6.17 | 14.75 | 26.10 | 1,681,290,821,632.00 USD | 2.74 |
| MSFT | 22.04 | 6.67 | 15.58 | 18.80 | 3,135,933,251,584.00 USD | -9.78 |
| AMZN | 20.28 | 4.42 | 15.80 | 12.10 | 2,712,691,802,112.00 USD | 11.98 |

Peers fetched as_of: 2026-12-15; GOOGL reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): 127,577,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 26,468,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1652044/000165204426000084/goog-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdlRleTNET2steTdGdmVyeE12OE5LT09zbUF2eU5vZnBveldFLXo3UE5GZGVVVEpGbm1LZHRtZEZ2NmVCeVB0aUo3T0pRRkdrSTJTZEZEaklGeEtpVm45VWYycmZvbzc2cUNOQlZhcFQ5LURYajl4akhKWEVmdlJlVXRteW9Fa2RxXzZYckVzRkVnM1dtMlFTVGxXNmpwaEhWVVdUUi12b2Q?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPdHpST2Nxd21GdXQwVnVScEtiNzB4RXgycTBPOV8wa3VoMl9wQ3p5Z1d2WmpqQkpkYlBpWHM3dVM5Q19feXVzbjBmLVVJNTJTZG5QZmo3bnJfMHJZX0FVS0tWZVlySzNkVy13U3RUUkNQX2ZJTDhyNDBHYXlRajQ3U09fVUZrUUdsSzE5cS1DODZMV2pjbkJ6M0NZUXk5ZG92WUduXw?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOQUZINmgzOUh3U1lYcXRUb09IMzZmTFB1N0JuN0tqUDhHbjdFMW1qZE5NS043VDh5dGl5U3J3NWhSbUM5TGd1c1FqMXlkOTAta3dLREFuY3JyN0hyZzRQWTIwZkVoUC1xclhfSmhwV3BYc2hOSE1jU0FsZDVFaHdOeG5GUnZUSkFrVjRVa3Q3SVRvRnQwNE1BLWVVWVVmWTdYbkxHUkRoRlJkUERRQk0wQWhZa0RJTXVtZGVTUENOS3VGM3RlVUxpb2VTTEc1a0lZb1NNa3JKNF8?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQeVB5R3kyZUJGRENBMnF0MkpaaWxmRjRKbGQwTzhTZUJvNGZEU2NlR0NxNHhXUm9KUldQV09qVDB5akZMenQwa1JTU2FBSGlCWWRiZU9RNWNGUFJGdlctZlp4RDZhY0R4NmRodjdScl9VMlhHZUlGV2lmeExZUmVpZnU5VzQ3d2FncmIwdEkxUGppYWpkSnJRNkEzNmVvWW5xbnF4b3VfVlI?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPOE9MY2ExT3R0XzdUaTZnUXcwY1djc2FRQ1JxX2VZVWl0UHBaaWhNMmRPZGlWS3lzLWhUZk5FNWlmcHVMNVNzNzVCS2ptUlNKQXFaY2tBX29WNk05emRFSHF4b1F5bU9sajZmaXlKQW4tVkdYbE9NOHpWc21VeWFnZ212dXBPalhiX05uS0NOOENfQnNITXhqbzh6R00?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQOERwLTJLczIteXNVVUo2b2tZN2t4bHYycWVCNFpxUE1zTE95ZUxzSU1ROXh5eDhXRk1NRnpPRzROeThBVjhyZHMxOUEtdFR3RG1WUnVWei1TQ3NkOWtBeEVMeGoxWUxwem5OZmM3QkM5N2pRakU2djdnNVBXejFSdm14Z2QxUnNpM2dRdUl3aFhXeDA3ZEZHRlVkNy1XVHM?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOTUdiYUV0S3FVeGZ0MnBqUHZTQm1TeGUwdUpoNlhESjZONG5tY3E3QkhzUzhNdHhUQ09Bd1dRRFAxcm5QRWpxSDl4QVhvS0I2S3Qzc1RpUmNOaDctb1hMaXpncXJQakFTQzl4VnpOOXoxdm1hdEN6b1BRbmZOQl9FeTNjdXZONnJfd2RzNUZIRkc?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQVHB2RVRHUEV5SF9kdHhpdWNnQ2FVUC1nRlN4RFZUMFc4c1FCOTN4MjNvSG1hM1NvTHlVd2QzY3EyNW4wSEI2aXkteVJjTERWTUNBYzYtTFJZUkt5cTVnLXlJQmV2SEdDU3hHVng5amZ0Sjh6a2daS2lOcFhvTzgwQVRUTDh1WExmQnNQV0FTWWxIV3dSQjZzSEdEQjJjWFFHOUNQWU1PaTY2RFU?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPYlJUbEVyYTQ4MnJ3Y2pkRElRX01nakN4WExJVkdqckpyTU4zR3h2YmU3SDlmdjRieDV4UnFtUXVCNHZLR2Y3MDhmbF94S3hzejFhN2w4VkV1LXd5c3lQeEYybXQ0Mi1VVWhGN0JFUUpJSmU5blJiZzVKbENldDgzT0pDTkxMdzliR3UxLWc4azNyYWoxT0hVMUE3UTZ2TE9nNlBEbw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPZW4tcVFwN3VtTEhJX0Z2SmktT0xxcGpuanJkdzZ4NlpORWNEbVJJYjdSdUw4dERXWkRyRU8wVEoyMDlLaTdZZGRRVWtjM2pUUTkyeDFTdWdLRzh6bzBJYmRHZWg0SFRiUXFPaUx6cjBDTDRSanVQdEdUV005X1otekxUb1ZqQ3J6TkZMLWNfUWZGN0FNeUh2NUtOOGozRGZPU1RCeDVrazN2M0M5NmtJeFQtNjBnaDZPd2cxUmhuQQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOVmtZcVd4NmVlcURFbmVkSHJjTlkwSmZ5ZVJQQThMT0J5Z0xncldhWjlOcWo4ckZaWnJtVGcyWlJpYWo2UVRCc2hNRWstUDlLUGhra3J6YnpZNzg4cTZlT0ViR3J0bUVBM05wR0p3R2xDOGNQeXNPYzg3T1JMQVYxSjBWRDJDUEtQa1RTQ1A4bHB0SnVqQUs1cmpadENMaHg3MjJMeXkxMS1wOG5XR1U4MkpJUzFlU2lqSlNyVndhZ2ZPSkdVZXJPcUx3?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPOHRHOEc3TWlKUEZvblpxRGtkbHlJeDI0dFBLWXlsOVpmNm1vQ0F0cnEyN0ZrMjlVOWdTdmk2Y3FTcFAwRjVQTnhIZEY1LUtzVW4zRDZaY2hHb1Jjbl93Mm0tV2NnbGhJRTlzRzdHRDViUVBZek83ZXAtX3VuTFVGQnJWa2sxZlZ2ZDJTQU0yRkdQRGx6Rl9WZDlPZTR0N01CTU5qLXNsdW96QUZoSHlwY255MUdhOGhKSGhtNTMzUkc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
