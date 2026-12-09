# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:46:05.350242+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 4, 'ai': 3, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 9 named publishers; 1 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 107.0500 |
| Return 1D (%) | -0.7694 |
| Return 1W (%) | 2.8239 |
| Return 1M (%) | 4.8071 |
| Return YTD (%) | 25.5719 |
| Return 1Y (%) | 26.9568 |
| Annualized volatility (%) | 25.4635 |
| Beta vs SPY | 0.4884 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.0680 |
| Downside deviation (rf=0, %) | 16.6594 |
| Sortino (rf=0) | 1.6324 |
| Historical VaR 95% (1D, %) | 2.5317 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2901 |
| Tracking error vs SPY (%) | 25.5674 |
| P/E (trailing) | 62.24 |
| P/B | 5.67 |
| EV/EBITDA | 27.55 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.45 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.86 |
| MA50 | 96.3198 |
| Close vs MA50 (%) | 11.1402 |
| MA200 | 88.4440 |
| Close vs MA200 (%) | 21.0371 |
| RSI (14, Wilder) | 64.4676 |
| MACD (12,26) | 2.7194 |
| MACD signal (9) | 3.0703 |
| MACD histogram | -0.3509 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 107.0500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7694 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.8239 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 4.8071 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.5719 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.9568 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4635 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6594 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6324 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5317 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2901 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.5674 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4884 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0680 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.4541 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8607 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 62.2384 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 64.4676 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3509 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 11.1402 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 21.0371 -> Clearly above the moving-average trend level.

## TAILWINDS

### Edwards Lifesciences (EW) Upgraded to Buy by Canaccord After Investor Day
- Summary: Edwards Lifesciences (EW) Upgraded to Buy by Canaccord After Investor Day
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQeGNpRFNKWVp1b1M2d1BlQWRodVQ4cGYzdWswUkhta1E1LUg0M3REak5aem5YcFFjRXZDWVNlemZFbERhRlJ3WEFCOFdRWW41TF9taTlMWThpb2UzT0FUbDBBUDRsSmRzeWo0R01aVzloNGM0WnBwVjR5alhFZ0JKdlNMYUU0WWVyNGEwMF90dXJkX0MxYzZjdDgxVjk2N09WZHpTVkk0Q3RLU1ZTeFE?oc=5>

### Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Summary: Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQUV9HdzFfNFp5dTR6dUMwUnlIbTB0eXc3SjNtUXdiUnA3T1FRWnctZUU3Wk5HMzhqQWE4czdrcENzMmZyaTFxOW1tRUdXSFZMakxhMnFSVmdPMVZRcUkxNmJxRDMyQkhjMlJZbXdVNlgxLV9pMFktV1BGblFIXzZKS1QyU00wb0xNQ0hvV2hNMzNYN2dIMXZXYmZYRC0tUzQ?oc=5>

### Edwards Lifesciences (NYSE:EW) Upgraded at Canaccord Genuity Group
- Summary: Edwards Lifesciences (NYSE:EW) Upgraded at Canaccord Genuity Group
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOMi16OU1oMk5uRDZVOVdSc1djWkhmbF83SERWVV8xei1qZWJCSmJEM181c3ROSDlnRGtaUTRCZW00WlpuZWczcnlmUGt2RXdudWhxeEZIak5EWElESjdaRlVHTTNhR2hRRkVDaWcwNXpLbm9KYlBwY1R3RWVTcWl4VkdxOUIya0ptQS1LdEZOU1lGYWtPUk1mM0NuQXlhWlFmSkVxLWdNb2hpT1Bnd1hLYUNEaWI4czduQmtlV3JkcWFiMFV1?oc=5>

### Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Summary: Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5>

### Edwards Lifesciences stock hits 52-week high at 108.02 USD
- Summary: Stock climbs to 52‑week high at $108.02, reflecting positive market sentiment.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5>

### Is Edwards Lifesciences Stock Really Expensive?
- Summary: Analysts discuss EW's valuation, noting high P/E and growth prospects, suggesting potential upside for investors.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOTWNCMkhjM1VNeEFNZVBqbVlaWVJ1eEN2VGZkQmdXOWR1MmI1UWxzZ3Q0eEh1OW00dURoY0dSM1lma1BvbWg2dy16Qms4dURUWFVPSDUyUjJnLUMyREoySzRuSjkwTS1WYVlrekh5YTBOT240NEVnbm1kbE9fQWNpb0JEOTFsR1pYT1Vyd19wMmxESkNDb3UxR0JybUhDMmk3THJBbjByb1Fzc3Zs?oc=5>

## HEADWINDS

### At an average of $107.43 per share, Edwards Lifesciences (EW) corporate VP Chopra sold 5,000 shares.
- Summary: Corporate insider sold shares, possibly indicating management's lack of confidence in near-term performance.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdHdsOXhYZ1RURGNCaW1DQXVIaDBGUlB0enRwUVFuMjFVa3NmYlNUa2RndGFkUmVYT0ZES3ItVVhKT3NFMXhGSzRsRmFFZ050ZnJMWE9MLWt1QlV0QkdWOFN0NmRnM1V5clRuRTNiUVl1QkhMMnpFN2RKTERpN09EaW1mXzFicHVGWFJVaUtQVE1QZFFlV2h0eVRBdnRjWW5nMk1scjdLdTJCTTdaNG1WM0lQdUJmZ2Za?oc=5>

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **62.24** | **5.67** | **27.55** | **10.50** | **61,553,750,016.00 USD** | **26.96** |
| MDT | 18.16 | 2.39 | 13.11 | 4.50 | 114,913,247,232.00 USD | -4.40 |
| BSX | 18.67 | 2.49 | 13.55 | 1.40 | 63,878,287,360.00 USD | -53.04 |
| ABT | 39.73 | 3.65 | 18.70 | 14.50 | 186,478,149,632.00 USD | -9.62 |

Peers fetched as_of: 2026-12-08; EW reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,715,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 307,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1099800/000109980026000054/ew-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirgFBVV95cUxQeGNpRFNKWVp1b1M2d1BlQWRodVQ4cGYzdWswUkhta1E1LUg0M3REak5aem5YcFFjRXZDWVNlemZFbERhRlJ3WEFCOFdRWW41TF9taTlMWThpb2UzT0FUbDBBUDRsSmRzeWo0R01aVzloNGM0WnBwVjR5alhFZ0JKdlNMYUU0WWVyNGEwMF90dXJkX0MxYzZjdDgxVjk2N09WZHpTVkk0Q3RLU1ZTeFE?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQUV9HdzFfNFp5dTR6dUMwUnlIbTB0eXc3SjNtUXdiUnA3T1FRWnctZUU3Wk5HMzhqQWE4czdrcENzMmZyaTFxOW1tRUdXSFZMakxhMnFSVmdPMVZRcUkxNmJxRDMyQkhjMlJZbXdVNlgxLV9pMFktV1BGblFIXzZKS1QyU00wb0xNQ0hvV2hNMzNYN2dIMXZXYmZYRC0tUzQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOMi16OU1oMk5uRDZVOVdSc1djWkhmbF83SERWVV8xei1qZWJCSmJEM181c3ROSDlnRGtaUTRCZW00WlpuZWczcnlmUGt2RXdudWhxeEZIak5EWElESjdaRlVHTTNhR2hRRkVDaWcwNXpLbm9KYlBwY1R3RWVTcWl4VkdxOUIya0ptQS1LdEZOU1lGYWtPUk1mM0NuQXlhWlFmSkVxLWdNb2hpT1Bnd1hLYUNEaWI4czduQmtlV3JkcWFiMFV1?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOTWNCMkhjM1VNeEFNZVBqbVlaWVJ1eEN2VGZkQmdXOWR1MmI1UWxzZ3Q0eEh1OW00dURoY0dSM1lma1BvbWg2dy16Qms4dURUWFVPSDUyUjJnLUMyREoySzRuSjkwTS1WYVlrekh5YTBOT240NEVnbm1kbE9fQWNpb0JEOTFsR1pYT1Vyd19wMmxESkNDb3UxR0JybUhDMmk3THJBbjByb1Fzc3Zs?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdHdsOXhYZ1RURGNCaW1DQXVIaDBGUlB0enRwUVFuMjFVa3NmYlNUa2RndGFkUmVYT0ZES3ItVVhKT3NFMXhGSzRsRmFFZ050ZnJMWE9MLWt1QlV0QkdWOFN0NmRnM1V5clRuRTNiUVl1QkhMMnpFN2RKTERpN09EaW1mXzFicHVGWFJVaUtQVE1QZFFlV2h0eVRBdnRjWW5nMk1scjdLdTJCTTdaNG1WM0lQdUJmZ2Za?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
