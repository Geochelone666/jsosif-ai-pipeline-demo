# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T10:05:22.616620+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 4, 'ai': 2, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 9 named publishers; 1 exact duplicates; 10 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 107.8800 |
| Return 1D (%) | 0.1950 |
| Return 1W (%) | 2.8016 |
| Return 1M (%) | 5.6197 |
| Return YTD (%) | 26.5455 |
| Return 1Y (%) | 25.1653 |
| Annualized volatility (%) | 25.4993 |
| Beta vs SPY | 0.4904 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.1012 |
| Downside deviation (rf=0, %) | 16.6748 |
| Sortino (rf=0) | 1.6840 |
| Historical VaR 95% (1D, %) | 2.5358 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2914 |
| Tracking error vs SPY (%) | 25.5856 |
| P/E (trailing) | 62.72 |
| P/B | 5.72 |
| EV/EBITDA | 27.78 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.70 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.85 |
| MA50 | 95.9154 |
| Close vs MA50 (%) | 12.4741 |
| MA200 | 88.3209 |
| Close vs MA200 (%) | 22.1455 |
| RSI (14, Wilder) | 68.0382 |
| MACD (12,26) | 2.8019 |
| MACD signal (9) | 3.1581 |
| MACD histogram | -0.3562 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 107.8800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1950 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.8016 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.6197 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.5455 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.1653 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4993 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6748 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6840 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5358 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2914 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.5856 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4904 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1012 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.6980 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8464 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 62.7209 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 68.0382 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3562 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.4741 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.1455 -> Clearly above the moving-average trend level.

## TAILWINDS

### Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Summary: Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQUV9HdzFfNFp5dTR6dUMwUnlIbTB0eXc3SjNtUXdiUnA3T1FRWnctZUU3Wk5HMzhqQWE4czdrcENzMmZyaTFxOW1tRUdXSFZMakxhMnFSVmdPMVZRcUkxNmJxRDMyQkhjMlJZbXdVNlgxLV9pMFktV1BGblFIXzZKS1QyU00wb0xNQ0hvV2hNMzNYN2dIMXZXYmZYRC0tUzQ?oc=5>

### Edwards Lifesciences upgraded by Canaccord Genuity with a new price target
- Summary: Edwards Lifesciences upgraded by Canaccord Genuity with a new price target
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQRTc5b3RKdnFUcFM1aEJGLVJ6SV8yMmo1S3NfWGw5VmhydDZJeTRhUURuYUJRcWhtMVJUNDRtMDBBQjE4QTRVSGNNZGRsaVdtMDFIQ3I0dFFWbjZuc3FSaVhrMENDZjVTMDY3bElLcUd3eGxzZlRoQnRYa0E0MGlwLWZvY0M5c1JtMWN0SHAtU1BCamYyMEtDbTlQQXVvRzAyV1RfU2cwSTY1RFhhd3E4?oc=5>

### Edwards Lifesciences (NYSE:EW) Upgraded at Canaccord Genuity Group
- Summary: Edwards Lifesciences (NYSE:EW) Upgraded at Canaccord Genuity Group
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOMi16OU1oMk5uRDZVOVdSc1djWkhmbF83SERWVV8xei1qZWJCSmJEM181c3ROSDlnRGtaUTRCZW00WlpuZWczcnlmUGt2RXdudWhxeEZIak5EWElESjdaRlVHTTNhR2hRRkVDaWcwNXpLbm9KYlBwY1R3RWVTcWl4VkdxOUIya0ptQS1LdEZOU1lGYWtPUk1mM0NuQXlhWlFmSkVxLWdNb2hpT1Bnd1hLYUNEaWI4czduQmtlV3JkcWFiMFV1?oc=5>

### Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Summary: Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5>

### Edwards Lifesciences Stock Hits 52-Week High - Here's Why
- Summary: Shares reach 52‑week peak, indicating strong investor confidence.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQcFZyRkFyR1Q3dFc2OVFPczVTYUVjY3lWZVcyNmN3UF9mSEVLOTY3VEh6eURqRmxoTEdTUmtJS3kwbkE0WDJVVFFyODJteE8wcjF0WUQ0NEFobElYU3JmYVl5VHBZZzRwbnBmcm5tanBjaDhaaUhiR0Jtb0gxcThCR1c0c1JWUlgybG9Kd3BZUDU2cFJwZEpXY1QweURIZU5jZ0t2NjlfLWNLZmVydTVQdg?oc=5>

### Edwards Lifesciences stock hits 52-week high at 108.02 USD
- Summary: Stock climbs to 52‑week high at $108.02, reflecting positive market sentiment.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **62.72** | **5.72** | **27.78** | **10.50** | **62,030,999,552.00 USD** | **25.17** |
| MDT | 18.24 | 2.40 | 13.16 | 4.50 | 115,428,335,616.00 USD | -4.07 |
| BSX | 18.65 | 2.50 | 13.58 | 1.40 | 64,066,719,744.00 USD | -54.68 |
| ABT | 39.73 | 3.61 | 18.51 | 14.50 | 184,399,822,848.00 USD | -12.76 |

Peers fetched as_of: 2026-12-07; EW reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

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

- https://news.google.com/rss/articles/CBMinwFBVV95cUxQUV9HdzFfNFp5dTR6dUMwUnlIbTB0eXc3SjNtUXdiUnA3T1FRWnctZUU3Wk5HMzhqQWE4czdrcENzMmZyaTFxOW1tRUdXSFZMakxhMnFSVmdPMVZRcUkxNmJxRDMyQkhjMlJZbXdVNlgxLV9pMFktV1BGblFIXzZKS1QyU00wb0xNQ0hvV2hNMzNYN2dIMXZXYmZYRC0tUzQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQRTc5b3RKdnFUcFM1aEJGLVJ6SV8yMmo1S3NfWGw5VmhydDZJeTRhUURuYUJRcWhtMVJUNDRtMDBBQjE4QTRVSGNNZGRsaVdtMDFIQ3I0dFFWbjZuc3FSaVhrMENDZjVTMDY3bElLcUd3eGxzZlRoQnRYa0E0MGlwLWZvY0M5c1JtMWN0SHAtU1BCamYyMEtDbTlQQXVvRzAyV1RfU2cwSTY1RFhhd3E4?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOMi16OU1oMk5uRDZVOVdSc1djWkhmbF83SERWVV8xei1qZWJCSmJEM181c3ROSDlnRGtaUTRCZW00WlpuZWczcnlmUGt2RXdudWhxeEZIak5EWElESjdaRlVHTTNhR2hRRkVDaWcwNXpLbm9KYlBwY1R3RWVTcWl4VkdxOUIya0ptQS1LdEZOU1lGYWtPUk1mM0NuQXlhWlFmSkVxLWdNb2hpT1Bnd1hLYUNEaWI4czduQmtlV3JkcWFiMFV1?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQcFZyRkFyR1Q3dFc2OVFPczVTYUVjY3lWZVcyNmN3UF9mSEVLOTY3VEh6eURqRmxoTEdTUmtJS3kwbkE0WDJVVFFyODJteE8wcjF0WUQ0NEFobElYU3JmYVl5VHBZZzRwbnBmcm5tanBjaDhaaUhiR0Jtb0gxcThCR1c0c1JWUlgybG9Kd3BZUDU2cFJwZEpXY1QweURIZU5jZ0t2NjlfLWNLZmVydTVQdg?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOMDB1OVF5V01KWkFrQU56TTZIMXAwZ1hUNkRJdWUwN0NYY29OSEdFN2V1VGxrRG5qczBfYnF5bXBzYzJla2dKOHlnTXhtN1hsRWN3Qnk1YW12eGU1WkhqUkJ2ZmFfaTBzZFdfQWZYZER2ZjZRSXZGX0hDYzZ6c284ZUVMMElZQTluZ3hXUFM0OGRhT3RxMXMtU1VkV2c4aW1NaHJCNXhmYl9lRUtsRkdaVzhOUks?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
