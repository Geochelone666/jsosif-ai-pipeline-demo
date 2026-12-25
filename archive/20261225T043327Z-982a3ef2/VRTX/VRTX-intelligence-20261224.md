# VRTX Intelligence Report

- ticker: **VRTX**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/VRTX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/VRTX/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:51:09.462704+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 0, 'ai': 8, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/VRTX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 9 named publishers; 0 exact duplicates; 16 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 525.4100 |
| Return 1D (%) | 0.5935 |
| Return 1W (%) | -0.5564 |
| Return 1M (%) | -6.8290 |
| Return YTD (%) | 15.8924 |
| Return 1Y (%) | 13.4819 |
| Annualized volatility (%) | 30.4195 |
| Beta vs SPY | 0.4180 |
| Max drawdown (%) | -15.2113 |
| Sharpe (rf=0) | 0.5679 |
| Downside deviation (rf=0, %) | 19.2669 |
| Sortino (rf=0) | 0.8966 |
| Historical VaR 95% (1D, %) | 2.9659 |
| Historical ES 95% (1D, %) | 3.6699 |
| Correlation vs SPY | 0.2178 |
| Tracking error vs SPY (%) | 31.0897 |
| P/E (trailing) | 34.18 |
| P/B | 6.37 |
| EV/EBITDA | 26.15 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 26.38 |
| Gross margin (%) | 54.81 |
| Operating margin (%) | 37.79 |
| Return on equity (%) | 20.80 |
| Free cash flow yield (%) | 1.75 |
| MA50 | 532.2004 |
| Close vs MA50 (%) | -1.2759 |
| MA200 | 491.2797 |
| Close vs MA200 (%) | 6.9472 |
| RSI (14, Wilder) | 48.0943 |
| MACD (12,26) | -3.3567 |
| MACD signal (9) | -2.4392 |
| MACD histogram | -0.9175 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'VRTX': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 525.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5935 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5564 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.8290 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.8924 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.4819 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 30.4195 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.2669 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.8966 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.9659 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6699 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2178 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.0897 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4180 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.2113 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5679 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.3798 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.8090 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7920 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 20.8020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.7549 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 34.1841 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.0943 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.9175 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.2759 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.9472 -> Clearly above the moving-average trend level.

## TAILWINDS

### Analysts Offer Insights on Healthcare Companies: Vertex Pharmaceuticals (VRTX), Mineralys Therapeutics, Inc. (MLYS) and Irhythm Technologies (IRTC)
- Summary: Analysts discuss Vertex’s prospects and strategies.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwJBVV95cUxNaFhnYmFRNlF0dXpfZ2ZGNGhDdVUzdTJXUzdSVldKMHZ5eWZaNDdSUUM1RDRoMmo1TU5Gb0UxWFpINWVzVWlhUElwYVVxXzBDdVFaV0hXakkxNlB6Z1BaVDJPdU03dWN3TGtncDZaZTRLb1gyOWlMNEQ5NDBMV2M5OEo0UW1zRlNXZnFJMjhKUlhzUTdoZkU0QTVGbmZFWE5OWDF1aG1rbmpuUXNEc0NHd3NKZWVxazFFYmI4NUxJU19oYUw1TEx1LS1TNDVCOXVxYnJ2MWtDdzcwSnJtWm5MX1ZyQTF2dmFZTmpjeWViM3Q4MmZqMjZRTjR5d0taV3ZtNjJEWEV1bVRxWmpyVHZmM3lnR0laclRoNjhmMjUxSHZZN2JlNGhTUEVCUktfT2ZvU3JzazZZUGI2M1NlYWxfTF9jNHRoczg?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Vertex Pharmaceuticals (VRTX) Stock May Look Reasonable After VX 670 Trial Update
- Summary: Trial update on VX‑670 suggests potential benefits, possibly improving investor perception of the stock.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOOEw5UW83Nk51ejVtN3RWLURIV1R2RXI0MEFvTTFkTXBodzZLNGI5Vk9ia0U3c0xoV0RYbEoxOV8zR053b3JqdUZNRmRsNVEwMjhvZFpsUzg4REVqSk9nc1BZbmVuOTV4SlNnOUVFUHJuMm82YkUzYWRVWHhJYTFpbzdvZGI4WmNtNEFkSjJTZ00tWHdiSWRWYnBybl90LUJhZHF4MQ?oc=5>

### How Casgevy Sales Growth At Vertex Pharmaceuticals (VRTX) Has Changed Its Investment Story
- Summary: Vertex’s Casgevy sales growth signals stronger revenue prospects, potentially boosting investor confidence and stock performance.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE01VUhYNkJSRURFZVUzZTVfQVZkX3JFYlBJMGtJQTFLZ0JVYUdRbFlmVjE2Y1JSZ0pMRl9kc05VRWZLSUNoQnVHSUxYSGRBRkVqN2dmZHlaUGw?oc=5>

### Vertex Pharmaceuticals (VRTX) Posted 38.6% Splicing Correction In DM1 Trial
- Summary: Vertex reports 38.6% splicing correction in DM1 trial, indicating strong therapeutic progress.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxONVdlb0xYZmgxdnZaSWJIajh6ZjJ2WjhyVkJBVXM4cHd2eEpHSTJHYm1iekRZalozQmJkY3dmdEwxYWV3djNTMS11OGl3WDdaaFZxUGNuV3BCUW4xX0FVN25rblFTTmhfbWJxZVp3ZFpBdlYtcTd4Ql9RWW9Yby1KRTNRbmlsMzFJNXdpWFZ2TUJkdmV0Sl9Ob0dRZmEtMU1aNUcyY0UwTE43T2VsNjZ3aUZIdk54dF84eXgycEZBQ3RZZV9WaWtiVnpqSl9DUEtKOWN0X2lOYVd6VXFvVzBHMXM4bVRsN1N3MTNhdtIB8gFBVV95cUxPMGVSOXB2Sm93Y216dVN6OFViRlJlV3F5T1JOcEpUZWwyc3ZlczhBUUg3bkdrWUpXYWQzMzZSRlhKT3RCTGR4eC01SUppQ0ZuWjdQdW9sUW9CSTF0bFd1MVprcklWWWdIbjZRd1cxTWN1SmZCdnM0QzVCcjYtdEhTaURQUm00ekR1ZmJOWWZ4cUJYT3hLWEE1cmJNMGNKTGM3SnJaVlYycklidzF5dXFNdGhnaXk2MEJvMGZCeEo2d3dJaWROYkR0WHVsZ2tFZTNGRGhNNXpvRTJwdWVzZ1RVbFJMaXRVdWtkQk12c0NnVVlSZw?oc=5>

### Vertex Provides Update on Phase 1/2 GALILEO Study of VX-670 in Myotonic Dystrophy Type 1
- Summary: Vertex reports interim data from its Phase 1/2 GALILEO study of VX-670 for myotonic dystrophy type 1.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNOXU1TlMtbnhUcjI0a0JJTTRpUGZHTUtJUUdyYUs5U2hWQ1pBY0pYUTlqdGRteTE2Z1JvT21SN1I0R1AtS1BNaWd0ZzM3Y2VqaXNFWVBvczFsX0lzWnE3OXdHaUJIOTdBN2loX2h6MDV4UC1fNmlnZWwzZFRrNnVJazhRUU9hOW15WG04MkhrZ0lTdU8yZUNIeGxWQVljTlk5RXFj?oc=5>

### VRTX: Vertex Pharmaceuticals Incorporated filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Vertex filed an 8‑K reporting leadership changes and financial statements, providing updated corporate governance and financial data.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5>

### Does DM1 Trial Data Change The Bull Case For Vertex Pharmaceuticals (VRTX)?
- Summary: DM1 trial results may alter Vertex’s growth outlook.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ1d3Q2VKVWM4anVMV2VJczk4eGN0cE5RSE5DdE9ienM0S0hmUzlwdjg1bGJIa2tZMkdxSHdRb3JrbU42SGZMRDBBTm44aktrR1ZYU0d3N0wxamVlZ0U2QmhPN2FoSkhWODQ1bEhIeXBDMTI3enYtZHBPTVdHbENWTUEyMzJ6dkNQNWlJOUJDTmQ?oc=5>

## RISKS

### VRTX Reports Mixed Data From Myotonic Dystrophy Type 1 Study of VX-670
- Summary: Mixed results from VX‑670 study raise concerns about efficacy and future development.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQOHFGTG5ycThiMUlKVTlmSklZQmJIQlZFcnhma3hFZjZ2N1FsNk15Y3lYWFBuOFZOR3B4NEhPS3hyR2pfa3J3OEFTOUVjbGwzNzdIM0doMXFlMVZuQXUzdDFiQThickVKSmF4ZFVvbXpHZERGWTR5YklXTDltYzZLaXFvSldFY1kxMy1walBETU5rM3RnYmRzN0ZB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **VRTX** | **34.18** | **6.37** | **26.15** | **11.80** | **133,211,226,112.00 USD** | **13.48** |
| REGN | 23.20 | 3.14 | 17.48 | 36.30 | 108,569,559,040.00 USD | 34.57 |
| BIIB | 131.79 | 2.38 | 15.60 | 10.60 | 45,000,908,800.00 USD | 72.65 |
| AMGN | 27.48 | 17.96 | 16.93 | 8.50 | 257,711,865,856.00 USD | 46.42 |

Peers fetched as_of: 2026-12-24; VRTX reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-02-11 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 640,799,000.00 USD; period 2018-01-01/2018-03-31; fiscal year/reporting period 2018/Q1
- Net income (latest available single quarter): 653,600,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/875320/000087532026000291/vrtx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMixwJBVV95cUxNaFhnYmFRNlF0dXpfZ2ZGNGhDdVUzdTJXUzdSVldKMHZ5eWZaNDdSUUM1RDRoMmo1TU5Gb0UxWFpINWVzVWlhUElwYVVxXzBDdVFaV0hXakkxNlB6Z1BaVDJPdU03dWN3TGtncDZaZTRLb1gyOWlMNEQ5NDBMV2M5OEo0UW1zRlNXZnFJMjhKUlhzUTdoZkU0QTVGbmZFWE5OWDF1aG1rbmpuUXNEc0NHd3NKZWVxazFFYmI4NUxJU19oYUw1TEx1LS1TNDVCOXVxYnJ2MWtDdzcwSnJtWm5MX1ZyQTF2dmFZTmpjeWViM3Q4MmZqMjZRTjR5d0taV3ZtNjJEWEV1bVRxWmpyVHZmM3lnR0laclRoNjhmMjUxSHZZN2JlNGhTUEVCUktfT2ZvU3JzazZZUGI2M1NlYWxfTF9jNHRoczg?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOOEw5UW83Nk51ejVtN3RWLURIV1R2RXI0MEFvTTFkTXBodzZLNGI5Vk9ia0U3c0xoV0RYbEoxOV8zR053b3JqdUZNRmRsNVEwMjhvZFpsUzg4REVqSk9nc1BZbmVuOTV4SlNnOUVFUHJuMm82YkUzYWRVWHhJYTFpbzdvZGI4WmNtNEFkSjJTZ00tWHdiSWRWYnBybl90LUJhZHF4MQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE01VUhYNkJSRURFZVUzZTVfQVZkX3JFYlBJMGtJQTFLZ0JVYUdRbFlmVjE2Y1JSZ0pMRl9kc05VRWZLSUNoQnVHSUxYSGRBRkVqN2dmZHlaUGw?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxONVdlb0xYZmgxdnZaSWJIajh6ZjJ2WjhyVkJBVXM4cHd2eEpHSTJHYm1iekRZalozQmJkY3dmdEwxYWV3djNTMS11OGl3WDdaaFZxUGNuV3BCUW4xX0FVN25rblFTTmhfbWJxZVp3ZFpBdlYtcTd4Ql9RWW9Yby1KRTNRbmlsMzFJNXdpWFZ2TUJkdmV0Sl9Ob0dRZmEtMU1aNUcyY0UwTE43T2VsNjZ3aUZIdk54dF84eXgycEZBQ3RZZV9WaWtiVnpqSl9DUEtKOWN0X2lOYVd6VXFvVzBHMXM4bVRsN1N3MTNhdtIB8gFBVV95cUxPMGVSOXB2Sm93Y216dVN6OFViRlJlV3F5T1JOcEpUZWwyc3ZlczhBUUg3bkdrWUpXYWQzMzZSRlhKT3RCTGR4eC01SUppQ0ZuWjdQdW9sUW9CSTF0bFd1MVprcklWWWdIbjZRd1cxTWN1SmZCdnM0QzVCcjYtdEhTaURQUm00ekR1ZmJOWWZ4cUJYT3hLWEE1cmJNMGNKTGM3SnJaVlYycklidzF5dXFNdGhnaXk2MEJvMGZCeEo2d3dJaWROYkR0WHVsZ2tFZTNGRGhNNXpvRTJwdWVzZ1RVbFJMaXRVdWtkQk12c0NnVVlSZw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNOXU1TlMtbnhUcjI0a0JJTTRpUGZHTUtJUUdyYUs5U2hWQ1pBY0pYUTlqdGRteTE2Z1JvT21SN1I0R1AtS1BNaWd0ZzM3Y2VqaXNFWVBvczFsX0lzWnE3OXdHaUJIOTdBN2loX2h6MDV4UC1fNmlnZWwzZFRrNnVJazhRUU9hOW15WG04MkhrZ0lTdU8yZUNIeGxWQVljTlk5RXFj?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZ3ItM1gyTTFCMjNrUGM3RzdNbFotRGo4azFJcWRLeUpwZ3VEN2s1Mkt1eWtENG1hMjVxNmMzR3JaLWhaZVBLcDNUZUU0cmFkckttbGpqNVB2dzZNVlp1V1hfdGFJcHJUczE2eFl0TS1TWnpmM3RhZlJEZ25CNk9Pd2xxNjVHVFV0ZEdNQXQ0MGFQWE1LMkpSc01kcGQzVjhzSzNzZjcyUXNWczdiUTFSWTd6dlZLY3JNd3NsZ1liekx4bHc?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQZ1d3Q2VKVWM4anVMV2VJczk4eGN0cE5RSE5DdE9ienM0S0hmUzlwdjg1bGJIa2tZMkdxSHdRb3JrbU42SGZMRDBBTm44aktrR1ZYU0d3N0wxamVlZ0U2QmhPN2FoSkhWODQ1bEhIeXBDMTI3enYtZHBPTVdHbENWTUEyMzJ6dkNQNWlJOUJDTmQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQOHFGTG5ycThiMUlKVTlmSklZQmJIQlZFcnhma3hFZjZ2N1FsNk15Y3lYWFBuOFZOR3B4NEhPS3hyR2pfa3J3OEFTOUVjbGwzNzdIM0doMXFlMVZuQXUzdDFiQThickVKSmF4ZFVvbXpHZERGWTR5YklXTDltYzZLaXFvSldFY1kxMy1walBETU5rM3RnYmRzN0ZB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
