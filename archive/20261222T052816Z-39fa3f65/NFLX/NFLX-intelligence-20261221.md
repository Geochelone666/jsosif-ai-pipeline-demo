# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:38:32.928441+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 11, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 63.0700 |
| Return 1D (%) | 2.5028 |
| Return 1W (%) | 6.1606 |
| Return 1M (%) | 11.1757 |
| Return YTD (%) | -32.7325 |
| Return 1Y (%) | -33.1815 |
| Annualized volatility (%) | 35.8418 |
| Beta vs SPY | 0.4158 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -0.9207 |
| Downside deviation (rf=0, %) | 25.6277 |
| Sortino (rf=0) | -1.2876 |
| Historical VaR 95% (1D, %) | 3.2553 |
| Historical ES 95% (1D, %) | 4.9209 |
| Correlation vs SPY | 0.1839 |
| Tracking error vs SPY (%) | 36.4275 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 62.7548 |
| Close vs MA50 (%) | 0.5023 |
| MA200 | 77.4523 |
| Close vs MA200 (%) | -18.5692 |
| RSI (14, Wilder) | 57.2057 |
| MACD (12,26) | -0.3654 |
| MACD signal (9) | -0.9135 |
| MACD histogram | 0.5481 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 63.0700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.5028 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.1606 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.1757 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -32.7325 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -33.1815 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.8418 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.6277 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.2876 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2553 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9209 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1839 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4275 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4158 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9207 -> Negative risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.2057 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5481 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.5023 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -18.5692 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix stock rises after Barron’s highlights buying opportunity
- Summary: Netflix stock rises after Barron’s highlights buying opportunity
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPYkpoREV1MGVHelBIMFlVRjI5Q29KWVRZRDRmazNqcTF2UEhrQ3pPM3RxMGs1Wkgyc0lSR0ZXc2otWVExdXdxZngtUm52blV5am54T3F2Umc2MFRTR1NUbDh2XzNJUzJVQkMyU0EtUzNqZ1VvcW5YOGotMFVsTUJ6SENzTlVuYmJoZ0twVHV4SFFmZm1aMVhUWEsyYk5hek9lRk5tYXQ3b1I2Zkc2ZnB6aGRETG5DV1BKMThZVTQyOFVESUU?oc=5>

### Netflix Shares Edge Higher as Barron’s Highlights Valuation and Evercore Assesses FIFA World Cup Rights Agreement
- Summary: Netflix Shares Edge Higher as Barron’s Highlights Valuation and Evercore Assesses FIFA World Cup Rights Agreement
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQc005NHczZDVwYV9qbmdQQ3Z1aExmQ0ZkSU5NNlg0cHdHRWxvR3pReElUM1ZOaC1CLXV4YkRlZy01ZUtfTUVrN2pTNnpZMjc1dGJPTnJmaUt3alRJLVJidl9MS3dRZ09kRFlRQk1ac3d5RUlzdVM4TDNTR3ROUlpaci1ucHBWR3NXUXg1LThzUUVNR2x6SUdHZnFhUU1VbThkaGxj?oc=5>

### Netflix (NASDAQ:NFLX) Stock Jumps 2.5% - Here's Why
- Summary: Netflix (NASDAQ:NFLX) Stock Jumps 2.5% - Here's Why
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPbDRnR1NyUlNLcGl6aENvamllUE5JODlxYmZsX0czSXJxTk05WHE1Sm83T2pGTVpQQXJYSE83RXRQNHBIcDEzYWlETnlrQlNzUnN5NzZqb1V3bWc1Vk9vcDNubGxYNC1DUjJtbl9fYktUWmdfeVZqQk0tcHlmN3Z4alQzcDRTTnBDWUlFM1dlTlhYZnY5cFBnMVhua2ViUkJ5bldrODJxZw?oc=5>

### World Cup goes to Netflix: Exclusive U.S. rights for 2030, 2034 (NFLX)
- Summary: Netflix secures exclusive U.S. rights to FIFA World Cup 2030 and 2034, expanding content library and attracting viewers.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOMWU2SXVHTzR0R1ZNOHhIZnNQOXVZdzA5Skh1YnN1aHRJQjNnUUhrMmtEZjVsbV8tUVFiaWI0X1Y2SmZFcnRlLTZZMjBoQW1PZEQxUDhpWWxST194YVJMcjBlSEtNVFdjYThtdzhaemJ1dHpXMGNkaWFud3p6aWlXRGwwT2hZQ3VWakJ5QnFoVi1qazlaM1pQZTc2M0tYUQ?oc=5>

### Netflix (NASDAQ:NFLX): Affordable Growth at a Reasonable Valuation
- Summary: Analyst notes Netflix offers growth at a reasonable valuation, indicating positive outlook.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaXQyZGFzNDBPM01WN2FHSlYwVXlPZDZraGV1Z0daYmEwTTN2V1BXb2NGc2g5VV9LSGktYVhubTlZekVZVndkaXFUQzVXNXZQUExWLU1RX0VWRXV1S0cxZVd0T1NMcUFLVzdrSm5KY3B6dm9iQnVWWEJxQ3V0eXNEWE14WkZLTUo1Mkwwbk5zLUJRYkVpZDVBd1VBWEtCdEd1V3VlZWRiamVUeGV2d2JNdUFIM2g?oc=5>

## HEADWINDS

### Netflix Stock Has Fallen 45% and Trades Cheap, But Here’s Why Caution Is Warranted
- Summary: A steep 45% decline raises concerns about valuation and future performance.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQelJXdFJHWE5yMzVvNlA3Zm1yN1JWbFFxbE5pVlBBZ1FUV2JTQk9qYzhtYm5ZMzNBbGpYdy1uMUxpR3I1TW1SR0dKVzE2VXhsdjBHeTJxa2tQOFpidWk3ZTd6cmg2WkI1Rkc5Mko1WVdQdUdkdzloUXY3dzUxeUk0anl1ZDBQTmdfMkJiM2pQWHdPbjBsTk1rd2lfWQ?oc=5>

### Why Netflix (NFLX) Stock Is Down Today
- Summary: Shares fell due to market concerns and weaker-than-expected earnings guidance.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQeVBMcy1pVUVmTnhienlSd1FYX0czLVFhUVhNNV92d3VsVG10U3NCZnRpMERGc0dTcW11X2F5TEhQXzJMdU5TUENSbFlQSXlQeHRSTzd4a2JwVWJNRUY3a1piTUljVEc0UDk1dWlpX3BwRmNBOHUwTzZEN3RfQzRNdg?oc=5>

### Netflix Stock’s Correction Deepens as Piper Sandler Turns Neutral
- Summary: Piper Sandler’s neutral stance deepened share correction.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPdEhiYWNlVUxsZVI2MGdKT2ZacXN0QjMxa0R0a3NOOHRjTjdaMHE0YXdxXzM5MkxjYWxOOUZzMkRNUVVfWFZXTGVBTVVvR1ROZjAyYmktMG5FZ2lLQVNPYVo0cTRRYXIxYWREa0NrdlgxVTVZdUxYWEFJZV91cTdvRVFYSmNKUXFsclBZVkdFaHRQODFIZFNTZ1NKS1E0V3BZM0liblF4b3F3N2pS?oc=5>

## CATALYSTS

### Netflix Stock Is Now Cheaper Than Disney — Can Its $4B World Cup Bet Help Unlock 38% Upside?
- Summary: Netflix's $4B World Cup bet could unlock significant upside.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPVVhQRHE2ZUY5eFFVZUlzRVh5b0t4cWRzRDNISWNURjBUeVp1RmJtVndTWVBCRllHRGhpOVc3Ni1DU2dmYW1xR2dDM3o0Ql9vY2Q4ZmxpT1Y5X3hJdUMyekJsZ3BWSDdtTWNmbDh0M1pzQ093aGppbWNFVklCa21uSFBSUjUwV29LLXBQZVZsVGptNWxoYURnNnl6WEdueEg4bUhr?oc=5>

### Will Netflix's Disciplined Capex Plans Keep Lifting the Stock in 2027?
- Summary: Netflix’s future capex strategy may support long‑term growth, potentially boosting the stock.
- Date: 2026-12-17 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPcEZobnJVVjhNeV8tYVNmeXBtbEtSeHprT1RERmhvWE41YWpnNXF0V05sSl9JdGdEN25BYlZodW9XMHhfMjJMNXdISWlDV2NwQXJPWEJGb3BjeVVGZUVhU2JVVHplYkRfRmFQTldtTnlyblhiODJxREV6WmdRWDRKeTNIVTNrSmU0dVNHR1JBeUZFNnE1MHBCU3NfajJ3RGZYT3hJcWd4dHNiN29NdkF6WW1tWlRCTURra0RpUEY0TzdRcU0?oc=5>

### Netflix Scores U.S. Rights to 2030, 2034 FIFA Men’s World Cups; NFLX Stock Gains
- Summary: Netflix secures U.S. broadcast rights for 2030 and 2034 FIFA World Cups, expanding its sports content library.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZjFZVUttbjhUUlZ6cExkWThjZjlnTWRoa3hUQVlZTk0zZFhMN0xjT2UyVUtkYlZmR0ZfaVBsOGY1RzlDOFp6LWQ1SDVLSndtZnZHTVMtbVhfSEVSZ1RoN0ZmS2F3NE5oYndxcGNCQjd3eHo2eWEtMFo2NHJ0cWJCOENDR05jN0JPbGNWMHNKYWtKZWlNNzFONnFfUDhkT2NWNVBlb1Q3S3Q?oc=5>

### Netflix’s Reed Hastings Sold $223M of NFLX Stock in 2026
- Summary: Reed Hastings sold $223M of Netflix shares in 2026, indicating a significant insider transaction.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNbExzWExVOUl5SFdmOEJPZE8wX3JVUTAydlhpempjTmY4V2pjMHRTVzI1a2ItQjFpOHh0YzB6bWZyejE4QmdxUzVMTnhIYUVCelpXbHg2bmM2QzdVYmFGOVFrcGh5aTgwRXc4SnZOU25WTGdSdUZZbjltZExfdHEyRlZFWWZ5cVJ3Nnc?oc=5>

## RISKS

### Is Netflix (NFLX) Fully Priced After Its $3.5B World Cup Bet?
- Summary: The $3.5B World Cup bet could expose Netflix to significant financial risk if outcomes are unfavorable.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNRWtfUGJraUpNRGF5cXQ1RHhvQnJWVFdEYzZpdTB4RDZQdzh4bE03TGdYZ2p3VndLOHY3SVl4MDdDSVZWU1k5TlB5dlZTTC1xUV9Fb1NzT19JZ0dCcG1sWV9WdFNESmswR2tDUG5CaTVwZkVtcENzMTZXdVJFTV9UTm9NeEVsUXl5MlFJdVFobUlLeGdoaFJF?oc=5>

### Netflix, Disney+ face tougher content standards under new UK rules (NFLX)
- Summary: New UK regulations impose stricter content standards on Netflix and Disney+, potentially limiting content offerings and increasing compliance costs.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNWV9HbXQ0RHA0RXdoRmY1b2xubEhjZ3l6akhIWkFOSzAzVVBrZnc5VTBVb2ROZUI3STdtWjNTRW5EanlPYkExZnFMQzFEdm1jMVhobUQ1QWlVYUttYWV6WWNuakpDXzFoZm9qR053MEZYWERQb1dNdHNXM0V2eEMxbGJWNVhFYUNLaHU4NkluMjU4WXlDSkEzQllOSXlWNml0cnlyaQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **-33.18** |
| DIS | N/A | N/A | N/A | N/A | N/A unknown currency | 19.34 |
| WBD | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| CMCSA | N/A | N/A | N/A | N/A | N/A unknown currency | -0.28 |

Peers fetched as_of: 2026-12-21; NFLX reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPYkpoREV1MGVHelBIMFlVRjI5Q29KWVRZRDRmazNqcTF2UEhrQ3pPM3RxMGs1Wkgyc0lSR0ZXc2otWVExdXdxZngtUm52blV5am54T3F2Umc2MFRTR1NUbDh2XzNJUzJVQkMyU0EtUzNqZ1VvcW5YOGotMFVsTUJ6SENzTlVuYmJoZ0twVHV4SFFmZm1aMVhUWEsyYk5hek9lRk5tYXQ3b1I2Zkc2ZnB6aGRETG5DV1BKMThZVTQyOFVESUU?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQc005NHczZDVwYV9qbmdQQ3Z1aExmQ0ZkSU5NNlg0cHdHRWxvR3pReElUM1ZOaC1CLXV4YkRlZy01ZUtfTUVrN2pTNnpZMjc1dGJPTnJmaUt3alRJLVJidl9MS3dRZ09kRFlRQk1ac3d5RUlzdVM4TDNTR3ROUlpaci1ucHBWR3NXUXg1LThzUUVNR2x6SUdHZnFhUU1VbThkaGxj?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPbDRnR1NyUlNLcGl6aENvamllUE5JODlxYmZsX0czSXJxTk05WHE1Sm83T2pGTVpQQXJYSE83RXRQNHBIcDEzYWlETnlrQlNzUnN5NzZqb1V3bWc1Vk9vcDNubGxYNC1DUjJtbl9fYktUWmdfeVZqQk0tcHlmN3Z4alQzcDRTTnBDWUlFM1dlTlhYZnY5cFBnMVhua2ViUkJ5bldrODJxZw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOMWU2SXVHTzR0R1ZNOHhIZnNQOXVZdzA5Skh1YnN1aHRJQjNnUUhrMmtEZjVsbV8tUVFiaWI0X1Y2SmZFcnRlLTZZMjBoQW1PZEQxUDhpWWxST194YVJMcjBlSEtNVFdjYThtdzhaemJ1dHpXMGNkaWFud3p6aWlXRGwwT2hZQ3VWakJ5QnFoVi1qazlaM1pQZTc2M0tYUQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaXQyZGFzNDBPM01WN2FHSlYwVXlPZDZraGV1Z0daYmEwTTN2V1BXb2NGc2g5VV9LSGktYVhubTlZekVZVndkaXFUQzVXNXZQUExWLU1RX0VWRXV1S0cxZVd0T1NMcUFLVzdrSm5KY3B6dm9iQnVWWEJxQ3V0eXNEWE14WkZLTUo1Mkwwbk5zLUJRYkVpZDVBd1VBWEtCdEd1V3VlZWRiamVUeGV2d2JNdUFIM2g?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQelJXdFJHWE5yMzVvNlA3Zm1yN1JWbFFxbE5pVlBBZ1FUV2JTQk9qYzhtYm5ZMzNBbGpYdy1uMUxpR3I1TW1SR0dKVzE2VXhsdjBHeTJxa2tQOFpidWk3ZTd6cmg2WkI1Rkc5Mko1WVdQdUdkdzloUXY3dzUxeUk0anl1ZDBQTmdfMkJiM2pQWHdPbjBsTk1rd2lfWQ?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQeVBMcy1pVUVmTnhienlSd1FYX0czLVFhUVhNNV92d3VsVG10U3NCZnRpMERGc0dTcW11X2F5TEhQXzJMdU5TUENSbFlQSXlQeHRSTzd4a2JwVWJNRUY3a1piTUljVEc0UDk1dWlpX3BwRmNBOHUwTzZEN3RfQzRNdg?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPdEhiYWNlVUxsZVI2MGdKT2ZacXN0QjMxa0R0a3NOOHRjTjdaMHE0YXdxXzM5MkxjYWxOOUZzMkRNUVVfWFZXTGVBTVVvR1ROZjAyYmktMG5FZ2lLQVNPYVo0cTRRYXIxYWREa0NrdlgxVTVZdUxYWEFJZV91cTdvRVFYSmNKUXFsclBZVkdFaHRQODFIZFNTZ1NKS1E0V3BZM0liblF4b3F3N2pS?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPVVhQRHE2ZUY5eFFVZUlzRVh5b0t4cWRzRDNISWNURjBUeVp1RmJtVndTWVBCRllHRGhpOVc3Ni1DU2dmYW1xR2dDM3o0Ql9vY2Q4ZmxpT1Y5X3hJdUMyekJsZ3BWSDdtTWNmbDh0M1pzQ093aGppbWNFVklCa21uSFBSUjUwV29LLXBQZVZsVGptNWxoYURnNnl6WEdueEg4bUhr?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPcEZobnJVVjhNeV8tYVNmeXBtbEtSeHprT1RERmhvWE41YWpnNXF0V05sSl9JdGdEN25BYlZodW9XMHhfMjJMNXdISWlDV2NwQXJPWEJGb3BjeVVGZUVhU2JVVHplYkRfRmFQTldtTnlyblhiODJxREV6WmdRWDRKeTNIVTNrSmU0dVNHR1JBeUZFNnE1MHBCU3NfajJ3RGZYT3hJcWd4dHNiN29NdkF6WW1tWlRCTURra0RpUEY0TzdRcU0?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZjFZVUttbjhUUlZ6cExkWThjZjlnTWRoa3hUQVlZTk0zZFhMN0xjT2UyVUtkYlZmR0ZfaVBsOGY1RzlDOFp6LWQ1SDVLSndtZnZHTVMtbVhfSEVSZ1RoN0ZmS2F3NE5oYndxcGNCQjd3eHo2eWEtMFo2NHJ0cWJCOENDR05jN0JPbGNWMHNKYWtKZWlNNzFONnFfUDhkT2NWNVBlb1Q3S3Q?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNbExzWExVOUl5SFdmOEJPZE8wX3JVUTAydlhpempjTmY4V2pjMHRTVzI1a2ItQjFpOHh0YzB6bWZyejE4QmdxUzVMTnhIYUVCelpXbHg2bmM2QzdVYmFGOVFrcGh5aTgwRXc4SnZOU25WTGdSdUZZbjltZExfdHEyRlZFWWZ5cVJ3Nnc?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNRWtfUGJraUpNRGF5cXQ1RHhvQnJWVFdEYzZpdTB4RDZQdzh4bE03TGdYZ2p3VndLOHY3SVl4MDdDSVZWU1k5TlB5dlZTTC1xUV9Fb1NzT19JZ0dCcG1sWV9WdFNESmswR2tDUG5CaTVwZkVtcENzMTZXdVJFTV9UTm9NeEVsUXl5MlFJdVFobUlLeGdoaFJF?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNWV9HbXQ0RHA0RXdoRmY1b2xubEhjZ3l6akhIWkFOSzAzVVBrZnc5VTBVb2ROZUI3STdtWjNTRW5EanlPYkExZnFMQzFEdm1jMVhobUQ1QWlVYUttYWV6WWNuakpDXzFoZm9qR053MEZYWERQb1dNdHNXM0V2eEMxbGJWNVhFYUNLaHU4NkluMjU4WXlDSkEzQllOSXlWNml0cnlyaQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
