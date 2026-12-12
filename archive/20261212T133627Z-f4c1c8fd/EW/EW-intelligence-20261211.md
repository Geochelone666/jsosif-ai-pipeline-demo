# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:46:59.243904+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 12 named publishers; 1 exact duplicates; 19 HTTPS source links; largest publisher share 31.58%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 105.8300 |
| Return 1D (%) | 0.7329 |
| Return 1W (%) | -1.7089 |
| Return 1M (%) | 0.0189 |
| Return YTD (%) | 24.1408 |
| Return 1Y (%) | 25.6292 |
| Annualized volatility (%) | 25.4707 |
| Beta vs SPY | 0.4851 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.0263 |
| Downside deviation (rf=0, %) | 16.6696 |
| Sortino (rf=0) | 1.5682 |
| Historical VaR 95% (1D, %) | 2.5317 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2933 |
| Tracking error vs SPY (%) | 25.6095 |
| P/E (trailing) | 61.53 |
| P/B | 5.61 |
| EV/EBITDA | 27.01 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.09 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.88 |
| MA50 | 97.4720 |
| Close vs MA50 (%) | 8.5748 |
| MA200 | 88.7715 |
| Close vs MA200 (%) | 19.2163 |
| RSI (14, Wilder) | 58.6507 |
| MACD (12,26) | 2.1538 |
| MACD signal (9) | 2.7014 |
| MACD histogram | -0.5476 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 105.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7329 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.7089 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.0189 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.1408 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.6292 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4707 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6696 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5682 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5317 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2933 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.6095 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4851 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0263 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.0947 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8822 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 61.5291 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.6507 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5476 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.5748 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.2163 -> Clearly above the moving-average trend level.

## TAILWINDS

### Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Summary: Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQUV9HdzFfNFp5dTR6dUMwUnlIbTB0eXc3SjNtUXdiUnA3T1FRWnctZUU3Wk5HMzhqQWE4czdrcENzMmZyaTFxOW1tRUdXSFZMakxhMnFSVmdPMVZRcUkxNmJxRDMyQkhjMlJZbXdVNlgxLV9pMFktV1BGblFIXzZKS1QyU00wb0xNQ0hvV2hNMzNYN2dIMXZXYmZYRC0tUzQ?oc=5>

### Edwards Lifesciences (EW) Upgraded to Buy by Canaccord After Investor Day
- Summary: Edwards Lifesciences (EW) Upgraded to Buy by Canaccord After Investor Day
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQeGNpRFNKWVp1b1M2d1BlQWRodVQ4cGYzdWswUkhta1E1LUg0M3REak5aem5YcFFjRXZDWVNlemZFbERhRlJ3WEFCOFdRWW41TF9taTlMWThpb2UzT0FUbDBBUDRsSmRzeWo0R01aVzloNGM0WnBwVjR5alhFZ0JKdlNMYUU0WWVyNGEwMF90dXJkX0MxYzZjdDgxVjk2N09WZHpTVkk0Q3RLU1ZTeFE?oc=5>

### Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Summary: Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5>

### Edwards Lifesciences (NYSE:EW) Eyes Technical Breakout With Strong Setup
- Summary: Technical analysis suggests a potential breakout, indicating bullish momentum for EW.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNdU5TWmFxQ08zd3A1QU5mQTY0TVdvazk4Z1BpeXFmTHBLTXNxSTVJTnFFay0ybXF0bl9tNER0RERLRmlyOFdUTE8wQzhkazl5VzlJRkt0OGRaMUlvV1VoSktPUG54cU43NzRuUjkyNnNPRDktLS1JYjk5WWlZenl5eG9YdDBMYmwxdHkyWnYtX29zMXppdkpmRTR5Rmo3TEI5TXh3LUpzVTF4NnBfLUdhMFc0WVp3UGM3dUMw?oc=5>

### Is Edwards Lifesciences Stock Really Expensive?
- Summary: Analysts discuss EW's valuation, noting high P/E and growth prospects, suggesting potential upside for investors.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOTWNCMkhjM1VNeEFNZVBqbVlaWVJ1eEN2VGZkQmdXOWR1MmI1UWxzZ3Q0eEh1OW00dURoY0dSM1lma1BvbWg2dy16Qms4dURUWFVPSDUyUjJnLUMyREoySzRuSjkwTS1WYVlrekh5YTBOT240NEVnbm1kbE9fQWNpb0JEOTFsR1pYT1Vyd19wMmxESkNDb3UxR0JybUhDMmk3THJBbjByb1Fzc3Zs?oc=5>

### Edwards Lifesciences stock hits 52-week high at 108.02 USD
- Summary: Stock climbs to 52‑week high at $108.02, reflecting positive market sentiment.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5>

## HEADWINDS

### At an average of $107.43 per share, Edwards Lifesciences (EW) corporate VP Chopra sold 5,000 shares.
- Summary: Corporate insider sold shares, possibly indicating management's lack of confidence in near-term performance.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdHdsOXhYZ1RURGNCaW1DQXVIaDBGUlB0enRwUVFuMjFVa3NmYlNUa2RndGFkUmVYT0ZES3ItVVhKT3NFMXhGSzRsRmFFZ050ZnJMWE9MLWt1QlV0QkdWOFN0NmRnM1V5clRuRTNiUVl1QkhMMnpFN2RKTERpN09EaW1mXzFicHVGWFJVaUtQVE1QZFFlV2h0eVRBdnRjWW5nMk1scjdLdTJCTTdaNG1WM0lQdUJmZ2Za?oc=5>

## CATALYSTS

### Edwards Lifesciences (NYSE:EW) Releases FY 2027 Earnings Guidance
- Summary: EW issues FY 2027 earnings forecast, outlining expected revenue and profit trends for the upcoming fiscal year.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNcDFma0VVVHpYMWllMlZJaTZibmd4cGVRQ0xYNWJjbWpER2RYYTFlWUI3Z3hZV0tGTXU1bVlKZlpNM2RCa3daQXhpamZwelM2MDJBWkFjWjZVNGQyOXVuVHBrZmxNQm5UQjhXWkdNU3VfVDRla1QxR0MtVlctakpLZENQWGM4cWhHLWY0ci00ejNIYjEtYmoyX1NxNFFxN1NUNm80SkFDYzhvcHl3c3pyYkFETEdaWElKVERRTkloa2U0OFE3?oc=5>

### Edwards Lifesciences (NYSE:EW) Announces FY 2026 Earnings Guidance
- Summary: EW announces FY 2026 earnings outlook, providing guidance on revenue and earnings per share for the current fiscal year.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQZWFQeEU4TzV3QVYxLVBQZS1pRFRydWU3SWFOTFpiczVMaTAtTFZHWGZPTTVUZjRGZ0taWWx4bDBBQnB4UjdxN3JxdEZyRjJJdlFFWHVwRzFYX3RxU2tHN2ZhME5LVGpucFZmVFhpYm5PT1dEUEVoeEZabVJPMExIMjRUUk1JZFAxQ2gteFo3M0ItWGpxOHVIVzF0bVNSRUJBZzRtMTRlMXNHR0ZlQTh1LWlueFpxSkpmb1RoV3FXM1hlV1duZGc?oc=5>

### Edwards Lifesciences Corporate VP Bobo Sells 28,500 Shares
- Summary: Corporate VP Bobo sold 28,500 shares of EW stock.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQdGVzeUpWS3lrMUw5Zld2d3ZySkRPTGxkVHNETkpCaTltdVdPam55ZENWUHEyZUtmSW1pa0pDczlISi1fR3Uyd3lVRTJ5cGxRWU9WMUVqREQwR0phU2djOXBqSmlzc0tNeS1pX2lHWWJ3VmhSZERCYkkzYUFmME9IMi1hOWN1X2N1OG01cFU0cjRQRDZmMzV3UWFiNkVOZktlRTg5VDNNSVpSXzZUaW5SNVcxZkE4VkZ2?oc=5>

### Edwards Lifesciences Stock Hits 52-Week High - Here's Why
- Summary: Shares of Edwards Lifesciences surged to a 52‑week high, driven by strong earnings and positive market sentiment.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOMDB1OVF5V01KWkFrQU56TTZIMXAwZ1hUNkRJdWUwN0NYY29OSEdFN2V1VGxrRG5qczBfYnF5bXBzYzJla2dKOHlnTXhtN1hsRWN3Qnk1YW12eGU1WkhqUkJ2ZmFfaTBzZFdfQWZYZER2ZjZRSXZGX0hDYzZ6c284ZUVMMElZQTluZ3hXUFM0OGRhT3RxMXMtU1VkV2c4aW1NaHJCNXhmYl9lRUtsRkdaVzhOUks?oc=5>

## RISKS

### Edwards Lifesciences (NYSE:EW) SVP Sells 189 Shares of Stock
- Summary: SVP sold 189 shares, indicating potential insider concern.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNZTE2eTFPRTlMTXVER0ZpYTBYZnVPeFBWNG5faGl3LXlnU3BXMmR0WFd0cTVOSHFaX290VEVuQzBrYjZNUGNRRnZXekxRN1F2dGQ1ZmVXMWsxNU56MGxLbzN5VVpBUlFRUGdJLWxTVndZaTR3X2d1VXR1SXlwVW1pZ2J5bEprdFFUdVFHSHl4Tm9YSmFHQW1LMVppLTBhSFdObEgxeFRSMFlZcnEzMnREVkszRmNqYUNHMjRLag?oc=5>

### Insider Selling: Edwards Lifesciences (NYSE:EW) VP Sells $66,233.00 in Stock
- Summary: VP sold shares worth $66,233, reflecting insider selling activity.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQMXFMR0xSRXJ1eVljUjhuNlExNWY0WEJma0lMeVF0NEJ4M0ZuNGFFam9nRXpfc2hBdExsTm5EbjBTdlV4QXZZQU5iZEMzLWQtTVlHZkp4VG1jd3N2bWZqRk5sRFFsSm45Vm1OY2xpVDNFaHk1NzdSWmtvamx4NWdueEYxWmstTUhUbUZMckpGaTNaTXR6anRNU0plcGFKTVZPSnMzX1lzbzJ5Y2dRbGotcmJNOEx2a1V0REtBTFlYVVgxWnRPRjZ0ZzV3ZTE?oc=5>

### Edwards Lifesciences CVP Wayne Markowitz Sells 1,798 Shares at $107.65 Each
- Summary: Insider selling by a senior executive may signal concerns about the company’s outlook.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPWTd4VWthcXN3OU5GQ3JUcnpkeHBuRU43Z0tfNTVQXy1GRy02UFgtWjJkaHFMQTlBSVJjOE9FU2liVnZaaE9tYjN0czF5UVRYal9KdWFCaUc3LUluNm1VbjdkbHMwaDlwUGVZRTNmR1ZpWDR6YWc4RGdVZjBxQkNjdWVMbGo3TlNFQTFfX3YyUEs3Y3hoWFc2NW1JWTd0U1MzTWdXSFhoTHdXTTNhT0VIa21yWS1FNjlUUlVR?oc=5>

### Edwards Lifesciences (NYSE:EW) VP Sells $3,027,270.00 in Stock
- Summary: VP sold $3.03 million worth of EW shares.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOZDJMaW50cm0wQ3RIN093U1g1T3JxY1NIS1RiM3VzamswSnJXU2pzbnpLYWZXV01wZGYtZHROOVRCY0ZudHFiYlFlREZmajFndDM2TWQ1b0txUnRuUjd2cVVtUzBLalFaSy1YZ2U0MUdDdjdaSUt3djdVX3d4UzhDWDRCVXBKWE8xb3dpbEloZ3EydkNkUVh0MXIwejE5a2F2b0IwV2Q5bUlPbWJiWi1LdEZFaVVJZ1hlQWc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **61.53** | **5.61** | **27.01** | **10.50** | **60,852,252,672.00 USD** | **25.63** |
| MDT | 22.43 | 2.33 | 12.65 | 4.50 | 111,969,902,592.00 USD | -5.44 |
| BSX | 19.11 | 2.49 | 13.20 | 1.40 | 63,718,842,368.00 USD | -52.09 |
| ABT | 38.84 | 3.53 | 18.02 | 14.50 | 180,295,122,944.00 USD | -13.46 |

Peers fetched as_of: 2026-12-11; EW reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQeGNpRFNKWVp1b1M2d1BlQWRodVQ4cGYzdWswUkhta1E1LUg0M3REak5aem5YcFFjRXZDWVNlemZFbERhRlJ3WEFCOFdRWW41TF9taTlMWThpb2UzT0FUbDBBUDRsSmRzeWo0R01aVzloNGM0WnBwVjR5alhFZ0JKdlNMYUU0WWVyNGEwMF90dXJkX0MxYzZjdDgxVjk2N09WZHpTVkk0Q3RLU1ZTeFE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNdU5TWmFxQ08zd3A1QU5mQTY0TVdvazk4Z1BpeXFmTHBLTXNxSTVJTnFFay0ybXF0bl9tNER0RERLRmlyOFdUTE8wQzhkazl5VzlJRkt0OGRaMUlvV1VoSktPUG54cU43NzRuUjkyNnNPRDktLS1JYjk5WWlZenl5eG9YdDBMYmwxdHkyWnYtX29zMXppdkpmRTR5Rmo3TEI5TXh3LUpzVTF4NnBfLUdhMFc0WVp3UGM3dUMw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOTWNCMkhjM1VNeEFNZVBqbVlaWVJ1eEN2VGZkQmdXOWR1MmI1UWxzZ3Q0eEh1OW00dURoY0dSM1lma1BvbWg2dy16Qms4dURUWFVPSDUyUjJnLUMyREoySzRuSjkwTS1WYVlrekh5YTBOT240NEVnbm1kbE9fQWNpb0JEOTFsR1pYT1Vyd19wMmxESkNDb3UxR0JybUhDMmk3THJBbjByb1Fzc3Zs?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNOFlVVXFLelJEYTFuU2lncGdFcUN6UElDV2kzWjUxeHNTenhjbk1NdzJFWEhrejBXN2hnN3ZFZ1k2blprcENwcy1iOUd5Z2NJWFJsN0Q0Nm51NEZOaE1VZFhwX1ZabkxzcTliMUhveG1sZ1BNTl9sc0JPTDNYTVpBNXF1TzBVUnNXRzRuVEpaNnlvMnFSVGwzLVQ5N3k3clNKY3gyQ0RTQlo3My1SNEVqYjNOcw?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdHdsOXhYZ1RURGNCaW1DQXVIaDBGUlB0enRwUVFuMjFVa3NmYlNUa2RndGFkUmVYT0ZES3ItVVhKT3NFMXhGSzRsRmFFZ050ZnJMWE9MLWt1QlV0QkdWOFN0NmRnM1V5clRuRTNiUVl1QkhMMnpFN2RKTERpN09EaW1mXzFicHVGWFJVaUtQVE1QZFFlV2h0eVRBdnRjWW5nMk1scjdLdTJCTTdaNG1WM0lQdUJmZ2Za?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNcDFma0VVVHpYMWllMlZJaTZibmd4cGVRQ0xYNWJjbWpER2RYYTFlWUI3Z3hZV0tGTXU1bVlKZlpNM2RCa3daQXhpamZwelM2MDJBWkFjWjZVNGQyOXVuVHBrZmxNQm5UQjhXWkdNU3VfVDRla1QxR0MtVlctakpLZENQWGM4cWhHLWY0ci00ejNIYjEtYmoyX1NxNFFxN1NUNm80SkFDYzhvcHl3c3pyYkFETEdaWElKVERRTkloa2U0OFE3?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQZWFQeEU4TzV3QVYxLVBQZS1pRFRydWU3SWFOTFpiczVMaTAtTFZHWGZPTTVUZjRGZ0taWWx4bDBBQnB4UjdxN3JxdEZyRjJJdlFFWHVwRzFYX3RxU2tHN2ZhME5LVGpucFZmVFhpYm5PT1dEUEVoeEZabVJPMExIMjRUUk1JZFAxQ2gteFo3M0ItWGpxOHVIVzF0bVNSRUJBZzRtMTRlMXNHR0ZlQTh1LWlueFpxSkpmb1RoV3FXM1hlV1duZGc?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQdGVzeUpWS3lrMUw5Zld2d3ZySkRPTGxkVHNETkpCaTltdVdPam55ZENWUHEyZUtmSW1pa0pDczlISi1fR3Uyd3lVRTJ5cGxRWU9WMUVqREQwR0phU2djOXBqSmlzc0tNeS1pX2lHWWJ3VmhSZERCYkkzYUFmME9IMi1hOWN1X2N1OG01cFU0cjRQRDZmMzV3UWFiNkVOZktlRTg5VDNNSVpSXzZUaW5SNVcxZkE4VkZ2?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOMDB1OVF5V01KWkFrQU56TTZIMXAwZ1hUNkRJdWUwN0NYY29OSEdFN2V1VGxrRG5qczBfYnF5bXBzYzJla2dKOHlnTXhtN1hsRWN3Qnk1YW12eGU1WkhqUkJ2ZmFfaTBzZFdfQWZYZER2ZjZRSXZGX0hDYzZ6c284ZUVMMElZQTluZ3hXUFM0OGRhT3RxMXMtU1VkV2c4aW1NaHJCNXhmYl9lRUtsRkdaVzhOUks?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQcFZyRkFyR1Q3dFc2OVFPczVTYUVjY3lWZVcyNmN3UF9mSEVLOTY3VEh6eURqRmxoTEdTUmtJS3kwbkE0WDJVVFFyODJteE8wcjF0WUQ0NEFobElYU3JmYVl5VHBZZzRwbnBmcm5tanBjaDhaaUhiR0Jtb0gxcThCR1c0c1JWUlgybG9Kd3BZUDU2cFJwZEpXY1QweURIZU5jZ0t2NjlfLWNLZmVydTVQdg?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNZTE2eTFPRTlMTXVER0ZpYTBYZnVPeFBWNG5faGl3LXlnU3BXMmR0WFd0cTVOSHFaX290VEVuQzBrYjZNUGNRRnZXekxRN1F2dGQ1ZmVXMWsxNU56MGxLbzN5VVpBUlFRUGdJLWxTVndZaTR3X2d1VXR1SXlwVW1pZ2J5bEprdFFUdVFHSHl4Tm9YSmFHQW1LMVppLTBhSFdObEgxeFRSMFlZcnEzMnREVkszRmNqYUNHMjRLag?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQMXFMR0xSRXJ1eVljUjhuNlExNWY0WEJma0lMeVF0NEJ4M0ZuNGFFam9nRXpfc2hBdExsTm5EbjBTdlV4QXZZQU5iZEMzLWQtTVlHZkp4VG1jd3N2bWZqRk5sRFFsSm45Vm1OY2xpVDNFaHk1NzdSWmtvamx4NWdueEYxWmstTUhUbUZMckpGaTNaTXR6anRNU0plcGFKTVZPSnMzX1lzbzJ5Y2dRbGotcmJNOEx2a1V0REtBTFlYVVgxWnRPRjZ0ZzV3ZTE?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPWTd4VWthcXN3OU5GQ3JUcnpkeHBuRU43Z0tfNTVQXy1GRy02UFgtWjJkaHFMQTlBSVJjOE9FU2liVnZaaE9tYjN0czF5UVRYal9KdWFCaUc3LUluNm1VbjdkbHMwaDlwUGVZRTNmR1ZpWDR6YWc4RGdVZjBxQkNjdWVMbGo3TlNFQTFfX3YyUEs3Y3hoWFc2NW1JWTd0U1MzTWdXSFhoTHdXTTNhT0VIa21yWS1FNjlUUlVR?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOZDJMaW50cm0wQ3RIN093U1g1T3JxY1NIS1RiM3VzamswSnJXU2pzbnpLYWZXV01wZGYtZHROOVRCY0ZudHFiYlFlREZmajFndDM2TWQ1b0txUnRuUjd2cVVtUzBLalFaSy1YZ2U0MUdDdjdaSUt3djdVX3d4UzhDWDRCVXBKWE8xb3dpbEloZ3EydkNkUVh0MXIwejE5a2F2b0IwV2Q5bUlPbWJiWi1LdEZFaVVJZ1hlQWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
