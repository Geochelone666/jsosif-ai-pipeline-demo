# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:35:02.162662+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 0, 'ai': 8, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 6 named publishers; 8 exact duplicates; 17 HTTPS source links; largest publisher share 52.94%; oldest publication 2026-12-20

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 587.8400 |
| Return 1D (%) | 0.4134 |
| Return 1W (%) | 3.7450 |
| Return 1M (%) | 1.8416 |
| Return YTD (%) | 16.9482 |
| Return 1Y (%) | 17.2538 |
| Annualized volatility (%) | 15.1468 |
| Beta vs SPY | 0.1233 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.1308 |
| Downside deviation (rf=0, %) | 10.1156 |
| Sortino (rf=0) | 1.6933 |
| Historical VaR 95% (1D, %) | 1.4020 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1290 |
| Tracking error vs SPY (%) | 20.4644 |
| P/E (trailing) | 16.38 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.76 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.20 |
| MA50 | 566.5332 |
| Close vs MA50 (%) | 3.7609 |
| MA200 | 511.3983 |
| Close vs MA200 (%) | 14.9476 |
| RSI (14, Wilder) | 64.1801 |
| MACD (12,26) | 3.8469 |
| MACD signal (9) | 2.3355 |
| MACD histogram | 1.5114 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 587.8400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4134 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7450 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.8416 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.9482 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 17.2538 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1468 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1156 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6933 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4020 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1290 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4644 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1233 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1308 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.7637 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2017 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.3835 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 64.1801 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.5114 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.7609 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.9476 -> Clearly above the moving-average trend level.

## TAILWINDS

### The Lesser-Known Berkshire Hathaway Dividend Stocks Most Investors Overlook
- Summary: Highlights overlooked Berkshire dividend stocks, suggesting potential investment opportunities.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNUlFLZHdkcXpuTDMybzB1c1RqY0hPNWk3Y1RBMEZlSVFDeXBLNXY0LUh5Tno4b2t3WHRyV0w4VUdFZkdIei1ZSkhlX05nbHdkYV84d1NlXzNTWmsxSERxVHJHaXVKYllZLU1tQlpLR0JYX0VDa29fVVRmWGtHUkpycC10Qm9BS3hBYU5mU3dnaWU0amVVaWFoS2hBS1pIdk1DY1BkSVRQeWJ0WktLTnUzMEtnRGR6YXFBZE9n?oc=5>

### Buffett Gave Berkshire Shares, Not Cash. Should You?
- Summary: Buffett distributed Berkshire shares to employees, offering a non-cash dividend. This may boost shareholder value and signal confidence in the company.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQUU9QUDVoakhjZ3o4RkxVX0lkODQyQS1WMGU3QmF5UGYxMU9iUmRaMGwwRHR3NVNjcEJKcUtiTHlGRF8wV2dWaUZmVm5xdVFLbmZ4eVJwZW5tYXJBVG5KZDhfVF9Rb09HN1NlbENYZEhadXlsTlpOd0V1S2F1d2lfeF9HanQ5ZzJ0Q2V5MHdYZzdhUlFWSE5lOHk5Y3lXcnZYQUJJQmMyWUJJMkdBYTZxbQ?oc=5>

## HEADWINDS

### If There's a Market Crash in 2027, Here's the Warren Buffett Advice I'm Following
- Summary: Warns of potential 2027 crash, advising caution.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOQ3ZQUndHUlQ3MExQcjlHM3lpM1ZnUDF2RVh1QnhUVFYxLThlOEZheS1XYko2RVNuTWNzLXVXV3FhOVJMTE1CVVB6dlhOZDNOczhmaGhvX0xma0NpSktXVmpOSjBVREJZXzliRUp5djV3dmY0SFBWU0JDbnJGX0t0ZDV4cUI0ZTlVaFZMNVZybGdIRFR5cWpxSllldw?oc=5>

## CATALYSTS

### Berkshire Hathaway Stock Hasn’t Had a Losing Year Since 2015
- Summary: Berkshire stock has posted positive returns every year since 2015, indicating strong performance.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOcjJHM2JSMkRJeEstSHIycWZub3luTHJEV0wxZ0pvN2YzSnBTNFQxallPeG9ET1VDRDhHZjc3SlNHSlp1MWE3aFlCQXVNc2hiY0UwOHc0RmdOLUhSbG9IQXFaQzhsUXF3MXI4QlBicDNReG5IaV93azVtTE50RGJTcHlvZWpmSFhCMVl3MDBUTWxpR183VlBiZGFULVpYQVhsbThtN2xR?oc=5>

### Berkshire Hathaway now owns 10% of Delta Air Lines
- Summary: Berkshire now owns 10% of Delta Air Lines.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5>

### Warren Buffett Said Buyers Should "Much Prefer Sinking Prices." Berkshire Hathaway Stock Rose More Than 70% in the Year After Its 1987, 2000, and 2009 Bottoms.
- Summary: Buffett urges buyers to favor falling prices, noting Berkshire’s 70%+ year‑long rally after historic lows.
- Date: 2026-12-20 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNTHoyZWsxbm5KWEt0U1VKNGhLbFNpMmR0UnBNVDZwYXZjWEZfVWtudlp3c2dIUFlXTW8xbHVjRzlaTlc2ZDAzclpEZkhRNG5PSkpGZFhWZEM5bU9NNlMyOWowbTVoLUNNdmVZZkFaVGpMNy1NXzRsbFJaTnhybXpTMDhSbFFBcEJadGJhaWJ6Ylg1LXBpQUt0V3pzcVQ?oc=5>

### Warren Buffett's Successor, Greg Abel, Is Entering 2027 With 56% of Berkshire Hathaway's $343 Billion Portfolio in 4 Proven Winners
- Summary: Abel’s portfolio allocation signals strategic focus on four key holdings for 2027.
- Date: 2026-12-24 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQRVY5dTVwbV9EQmtHNE81S3VITV9veHVMYXUyT3RNX3B3cEZ1bnpaRUpGRHhGOUFNQlhaLXlPT3JrSWZHSk55S2U1ZUYzMlFEZVFmb3dCaXhoYzRCcF84bDFBZmllNVBKZzFZR092RGNmSWlCdXVYQnk4bGxUczhqZEdlblZ0MndpSzNSeDB5OGJ1ajc1SjZldzJxS3pHck5OekE?oc=5>

## RISKS

### This Sector Has Been a Major Flop for Greg Abel's Berkshire Hathaway This Year
- Summary: Sector underperformance poses a risk to Berkshire’s 2024 results.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPVUQ2dWdVX3pRWTB0X3pETEhmc2Qwc0o3dTRiZjhkUnJhVURNYnFNOVFCZUk1TjNPNkY5Ym9XQnhReS1za1p2ckVNMG5TQmFfaTRuODJsbXZkdjEyTlk5NTgyVG5tV19jNUhIOTEzckhENnlMeFlnTmtLM0FuT0dUZ2hqLUU2enpDU3BPSzhYNE9fZ3J5QVJfSg?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.38** | **0.00** | **-2.04** | **11.20** | **1,248,877,477,888.00 USD** | **17.25** |
| MKL | 13.42 | 1.25 | 7.70 | -11.20 | 23,063,236,608.00 USD | -13.61 |
| FFH.TO | 10.99 | 1.57 | 9.47 | 1.90 | 61,760,151,552.00 CAD | 16.13 |
| L | 14.71 | 1.18 | 8.38 | 1.90 | 21,508,675,584.00 USD | -0.68 |

Peers fetched as_of: 2026-12-24; BRK-B reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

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
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNUlFLZHdkcXpuTDMybzB1c1RqY0hPNWk3Y1RBMEZlSVFDeXBLNXY0LUh5Tno4b2t3WHRyV0w4VUdFZkdIei1ZSkhlX05nbHdkYV84d1NlXzNTWmsxSERxVHJHaXVKYllZLU1tQlpLR0JYX0VDa29fVVRmWGtHUkpycC10Qm9BS3hBYU5mU3dnaWU0amVVaWFoS2hBS1pIdk1DY1BkSVRQeWJ0WktLTnUzMEtnRGR6YXFBZE9n?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQUU9QUDVoakhjZ3o4RkxVX0lkODQyQS1WMGU3QmF5UGYxMU9iUmRaMGwwRHR3NVNjcEJKcUtiTHlGRF8wV2dWaUZmVm5xdVFLbmZ4eVJwZW5tYXJBVG5KZDhfVF9Rb09HN1NlbENYZEhadXlsTlpOd0V1S2F1d2lfeF9HanQ5ZzJ0Q2V5MHdYZzdhUlFWSE5lOHk5Y3lXcnZYQUJJQmMyWUJJMkdBYTZxbQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOQ3ZQUndHUlQ3MExQcjlHM3lpM1ZnUDF2RVh1QnhUVFYxLThlOEZheS1XYko2RVNuTWNzLXVXV3FhOVJMTE1CVVB6dlhOZDNOczhmaGhvX0xma0NpSktXVmpOSjBVREJZXzliRUp5djV3dmY0SFBWU0JDbnJGX0t0ZDV4cUI0ZTlVaFZMNVZybGdIRFR5cWpxSllldw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOcjJHM2JSMkRJeEstSHIycWZub3luTHJEV0wxZ0pvN2YzSnBTNFQxallPeG9ET1VDRDhHZjc3SlNHSlp1MWE3aFlCQXVNc2hiY0UwOHc0RmdOLUhSbG9IQXFaQzhsUXF3MXI4QlBicDNReG5IaV93azVtTE50RGJTcHlvZWpmSFhCMVl3MDBUTWxpR183VlBiZGFULVpYQVhsbThtN2xR?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOUnl3OVcyZ2JTelRYc0RuMjFkS0FmSHFPNU9aQmo0aFhnaF9LaG4zSDFWTXdSV2pUYWF6eDFfUXhRT0JJY082UHlxY1lGOWlEVnRURmN6UWUxRjNkcXVzZG85QUtnbE5RY05Ha2tydG9veDFSN1Bqcjl6ODBfVGZUeXV1NUVTR2pnQ29MVC1MVE9icXZneUdkMWhNay0?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNTHoyZWsxbm5KWEt0U1VKNGhLbFNpMmR0UnBNVDZwYXZjWEZfVWtudlp3c2dIUFlXTW8xbHVjRzlaTlc2ZDAzclpEZkhRNG5PSkpGZFhWZEM5bU9NNlMyOWowbTVoLUNNdmVZZkFaVGpMNy1NXzRsbFJaTnhybXpTMDhSbFFBcEJadGJhaWJ6Ylg1LXBpQUt0V3pzcVQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQRVY5dTVwbV9EQmtHNE81S3VITV9veHVMYXUyT3RNX3B3cEZ1bnpaRUpGRHhGOUFNQlhaLXlPT3JrSWZHSk55S2U1ZUYzMlFEZVFmb3dCaXhoYzRCcF84bDFBZmllNVBKZzFZR092RGNmSWlCdXVYQnk4bGxUczhqZEdlblZ0MndpSzNSeDB5OGJ1ajc1SjZldzJxS3pHck5OekE?oc=5
- https://news.google.com/rss/articles/CBMi7gFBVV95cUxQWG94aS12M1BXNjBTVENTcTEyMWZyZ0tHd3pMRFpzYUdSN0lleUZGYXR4ckpENlJmUlBmUGlfZDUwQnowdnppZnIxRkJidE8ybndzTklJUDFXZm1GaGhtWG1BWmtCWkduaFZ6dFp4dTNFWklET2JWenBtemF2dWRqQ1pmODc1NVFUVHVyQjNpMV9YNnZwdUZCOThlRE5tb3p3bW41M0g0LWZmX2lseDU3N3V0RVRJbXE4WWhYLU5nSXY2cmFnYnphbVdJMzY4enhaOFFyeTlZdmNlcENocjdTWUM2UXJYejNUbURfcTBB?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPVUQ2dWdVX3pRWTB0X3pETEhmc2Qwc0o3dTRiZjhkUnJhVURNYnFNOVFCZUk1TjNPNkY5Ym9XQnhReS1za1p2ckVNMG5TQmFfaTRuODJsbXZkdjEyTlk5NTgyVG5tV19jNUhIOTEzckhENnlMeFlnTmtLM0FuT0dUZ2hqLUU2enpDU3BPSzhYNE9fZ3J5QVJfSg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
