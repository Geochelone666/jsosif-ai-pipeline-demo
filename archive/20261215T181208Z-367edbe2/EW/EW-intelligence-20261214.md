# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:25:05.978739+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 11, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 10 named publishers; 0 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 105.5000 |
| Return 1D (%) | -0.3118 |
| Return 1W (%) | -2.2062 |
| Return 1M (%) | -1.5399 |
| Return YTD (%) | 23.7537 |
| Return 1Y (%) | 26.9860 |
| Annualized volatility (%) | 25.4804 |
| Beta vs SPY | 0.4802 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.0579 |
| Downside deviation (rf=0, %) | 16.6486 |
| Sortino (rf=0) | 1.6190 |
| Historical VaR 95% (1D, %) | 2.5358 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2909 |
| Tracking error vs SPY (%) | 25.6644 |
| P/E (trailing) | 61.51 |
| P/B | 5.61 |
| EV/EBITDA | 27.13 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.08 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.88 |
| MA50 | 97.8790 |
| Close vs MA50 (%) | 7.7861 |
| MA200 | 88.8666 |
| Close vs MA200 (%) | 18.7173 |
| RSI (14, Wilder) | 57.3135 |
| MACD (12,26) | 1.9769 |
| MACD signal (9) | 2.5565 |
| MACD histogram | -0.5796 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 105.5000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3118 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.2062 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.5399 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.7537 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.9860 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4804 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6486 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6190 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5358 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2909 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.6644 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4802 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0579 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.0799 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8829 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 61.5058 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.3135 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5796 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.7861 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 18.7173 -> Clearly above the moving-average trend level.

## TAILWINDS

### Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Summary: Edwards Lifesciences upgraded at Canaccord on 'catalyst-rich future'
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQUV9HdzFfNFp5dTR6dUMwUnlIbTB0eXc3SjNtUXdiUnA3T1FRWnctZUU3Wk5HMzhqQWE4czdrcENzMmZyaTFxOW1tRUdXSFZMakxhMnFSVmdPMVZRcUkxNmJxRDMyQkhjMlJZbXdVNlgxLV9pMFktV1BGblFIXzZKS1QyU00wb0xNQ0hvV2hNMzNYN2dIMXZXYmZYRC0tUzQ?oc=5>

### Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Summary: Edwards Lifesciences (NYSE:EW) Gets Major Rating Upgrade
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5>

### Is Edwards Lifesciences Stock Really Expensive?
- Summary: Analysts discuss EW's valuation, noting high P/E and growth prospects, suggesting potential upside for investors.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOTWNCMkhjM1VNeEFNZVBqbVlaWVJ1eEN2VGZkQmdXOWR1MmI1UWxzZ3Q0eEh1OW00dURoY0dSM1lma1BvbWg2dy16Qms4dURUWFVPSDUyUjJnLUMyREoySzRuSjkwTS1WYVlrekh5YTBOT240NEVnbm1kbE9fQWNpb0JEOTFsR1pYT1Vyd19wMmxESkNDb3UxR0JybUhDMmk3THJBbjByb1Fzc3Zs?oc=5>

## HEADWINDS

### Edwards Lifesciences executive sells $3.03M in company stock
- Summary: An executive sold $3.03 million of EW shares, indicating a short‑term insider divestiture.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQZUNNaWdIQWRsTFd6T0xLU0p4aVVPUXpkaGVWT3pLS1F1eElZQUY4RUNLZlh5TnU1bEFvRVdialdCZWFGT3lVWDI4Y0t5SjN5NDNiSTl1eG44QkMtTWpLUzFla2lCWUo2R1VYRDhpTlNuTmRKdDBzZ2E3X3ZncUhXZWVDMVNuQnYwSW9lMVZOWU5XemJMTGNGTUZfUExwTDVxa2R1V2xHSUxtYXQtOWtKOW0yWC1WVG9WRjloM2hmUXY?oc=5>

### Edwards Lifesciences (EW) controller Dahl sold 189 shares at $107.94 each, then gifted 245 shares.
- Summary: Controller Dahl sold 189 shares and gifted 245 shares, reflecting a short‑term insider transaction.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNdndHZFdDNE5HYUpmWmwxWnFDSFhrX0RCWW1aT1FldFZXc2hYYm1ON3FfLUh4QTBOMlRscmZ6aVpzQWNheERyWnlrcDA5NUxxYTFzNGM5WVNZYVhOZE1wcXMxQUtWSHJ3Q3lQSklqRnFTa0h5TXJqeDNMNmo0Q2tsSjJ1WDlkZUNqOVkxVlh1QkQ3MWltcXM4Z09wY1VNdXBFTGJJYlZYUEY3UUxYd0Zrc1VBbHUwajlf?oc=5>

### At an average of $107.43 per share, Edwards Lifesciences (EW) corporate VP Chopra sold 5,000 shares.
- Summary: Corporate insider sold shares, possibly indicating management's lack of confidence in near-term performance.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdHdsOXhYZ1RURGNCaW1DQXVIaDBGUlB0enRwUVFuMjFVa3NmYlNUa2RndGFkUmVYT0ZES3ItVVhKT3NFMXhGSzRsRmFFZ050ZnJMWE9MLWt1QlV0QkdWOFN0NmRnM1V5clRuRTNiUVl1QkhMMnpFN2RKTERpN09EaW1mXzFicHVGWFJVaUtQVE1QZFFlV2h0eVRBdnRjWW5nMk1scjdLdTJCTTdaNG1WM0lQdUJmZ2Za?oc=5>

## CATALYSTS

### Edwards Lifesciences officer sells $66,233 in company stock
- Summary: Edwards Lifesciences officer sells $66,233 in company stock
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPR1BHNlBqWjVfdjZqa1BrTExNUERWNEhVdnJNTTdGSVhRLXIxRHQ2MEgxV0F6bVJ4Y3M5WEdBMHY1TEtlb19ITlUwSnM1WXJwVDNRQUltVGVmMExiYVF4dk5wMGJ3QlBmRHVtSllIMDZZbTlIUURzdFFlemt0VnRqN1pWUjBOWklmMzRtZXZBWmhLOXBabVhwV2Nyc3RRVzBYRF8zODZuckxlZUk4SlJWNmtpLS1vMXNzNGR4bXE1QQ?oc=5>

### Edwards Lifesciences officer sells $537,151 in company stock
- Summary: Edwards Lifesciences officer sells $537,151 in company stock
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNUHVHa1lONTUzVjJjTE1oQ2o2TkNKTHRYczdnVWxmdmU2YWhDTWxnRWRvX2dzWGVlRlctNDhUS3VacEN3ZGdBLVU3ZS15T1JqbVhMUEZtdi1WU2hEVHJ3MUZ2V0pQZDFCNFZrUFB5S2dIbE9WZmRyeXdJamg2SkNrMzZUQnV1cGlnYko0dU1RblA1MjBHam8zWTVUbXZmZmVwdHJUQ2JiQjBXSlc5RXFaVFd3Z2xaOWJuNTBJYjk0bmk?oc=5>

### Morgan Stanley initiated coverage on Edwards Lifesciences with a new price target
- Summary: Morgan Stanley starts coverage, setting a new price target for Edwards Lifesciences.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOTlFKaHh1dUNtR0NPX19ZWVl5bTBUdmVBNVd3OE1XQUJMRlZWQ2pvSkVLZnhHWWw1Wno1OGxCWnpkUGdYRzlhRTk1V0REVE1XdGw1Qk1kYlRWUG5wdjFSeHl4QjhYNkJlbzExaVFBajVCTlk4ZVVRSVRIeFpjaS02Q3l0ZFQ2UUZBOUc4bFNSY2hXdy1TSzIybmMySktwYmo0QnZDSXptUE50LXBYUEtvdg?oc=5>

### Edwards Lifesciences (NYSE:EW) Stock Rated "Overweight" in New Coverage at Morgan Stanley
- Summary: Morgan Stanley rates Edwards Lifesciences as Overweight in its new coverage.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNWnZsSDF3VGgyNUNYZGVDUnR5aW92SW9VOEFOc2ZiTzZzMnAyU252N3NjbXRVTy1lOG11RUVFMnN5WmpRTkFxYVV1dktuTUhudmw3WHB1eVhFV3VqNm80bC1kS2syYkoycGNsNUVmV2k3cTdBUGtjS1pMMlRjNHVheUREN3k0UFFscURmLUd4bDVaeDZoOFhlT2xqMzEtaVk5Ym1pYWsyazZ1QnlJczMtbWpHY05VTXRLem5TMjQ1VWJZX0t4YlZPTkU4dmFXY3ZsU3dJMnNsWnJCRkFmSTFmMQ?oc=5>

### Edwards Lifesciences (NYSE:EW) Signals Strong Growth With New Guidance
- Summary: Edwards Lifesciences releases new guidance indicating strong growth prospects.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxONnJnaV9KLUtGaG1IS3gtdEdxY2dRQjkyYk55OUxfTEhhcjVvYVRQZHZJbnNRMDBUWnlONktuNC1XTmJfRDBZUS1CLWlnMHJ6ZVpCQ0Uta3BWOU1YdU8xVEFSZm9vRExSVDBBZURiaGZVZHRHcXZOXzRMZkZIMTdBRHhYLXRoajZmNXZLZFBtcHVlTGY3d0hxRnpOWjdxRTFkcFpsMzJWWG41bXA5VVRMMEhzdw?oc=5>

## RISKS

### Edwards Lifesciences (NYSE:EW) SVP Sells 189 Shares of Stock
- Summary: SVP sold 189 shares, indicating potential insider concern.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNZTE2eTFPRTlMTXVER0ZpYTBYZnVPeFBWNG5faGl3LXlnU3BXMmR0WFd0cTVOSHFaX290VEVuQzBrYjZNUGNRRnZXekxRN1F2dGQ1ZmVXMWsxNU56MGxLbzN5VVpBUlFRUGdJLWxTVndZaTR3X2d1VXR1SXlwVW1pZ2J5bEprdFFUdVFHSHl4Tm9YSmFHQW1LMVppLTBhSFdObEgxeFRSMFlZcnEzMnREVkszRmNqYUNHMjRLag?oc=5>

### Edwards Lifesciences (NYSE:EW) VP Sells $3,027,270.00 in Stock
- Summary: VP sold $3.03 million worth of EW shares.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOZDJMaW50cm0wQ3RIN093U1g1T3JxY1NIS1RiM3VzamswSnJXU2pzbnpLYWZXV01wZGYtZHROOVRCY0ZudHFiYlFlREZmajFndDM2TWQ1b0txUnRuUjd2cVVtUzBLalFaSy1YZ2U0MUdDdjdaSUt3djdVX3d4UzhDWDRCVXBKWE8xb3dpbEloZ3EydkNkUVh0MXIwejE5a2F2b0IwV2Q5bUlPbWJiWi1LdEZFaVVJZ1hlQWc?oc=5>

### Insider Selling: Edwards Lifesciences (NYSE:EW) VP Sells $66,233.00 in Stock
- Summary: VP sold shares worth $66,233, reflecting insider selling activity.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQMXFMR0xSRXJ1eVljUjhuNlExNWY0WEJma0lMeVF0NEJ4M0ZuNGFFam9nRXpfc2hBdExsTm5EbjBTdlV4QXZZQU5iZEMzLWQtTVlHZkp4VG1jd3N2bWZqRk5sRFFsSm45Vm1OY2xpVDNFaHk1NzdSWmtvamx4NWdueEYxWmstTUhUbUZMckpGaTNaTXR6anRNU0plcGFKTVZPSnMzX1lzbzJ5Y2dRbGotcmJNOEx2a1V0REtBTFlYVVgxWnRPRjZ0ZzV3ZTE?oc=5>

### Edwards Lifesciences CVP Wayne Markowitz Sells 1,798 Shares at $107.65 Each
- Summary: Insider selling by a senior executive may signal concerns about the company’s outlook.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPWTd4VWthcXN3OU5GQ3JUcnpkeHBuRU43Z0tfNTVQXy1GRy02UFgtWjJkaHFMQTlBSVJjOE9FU2liVnZaaE9tYjN0czF5UVRYal9KdWFCaUc3LUluNm1VbjdkbHMwaDlwUGVZRTNmR1ZpWDR6YWc4RGdVZjBxQkNjdWVMbGo3TlNFQTFfX3YyUEs3Y3hoWFc2NW1JWTd0U1MzTWdXSFhoTHdXTTNhT0VIa21yWS1FNjlUUlVR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **61.51** | **5.61** | **27.13** | **10.50** | **60,829,249,536.00 USD** | **26.99** |
| MDT | 23.10 | 2.40 | 13.07 | 4.50 | 115,305,693,184.00 USD | -3.42 |
| BSX | 19.30 | 2.59 | 13.83 | 1.40 | 66,284,412,928.00 USD | -51.22 |
| ABT | 38.46 | 3.50 | 18.09 | 14.50 | 178,528,550,912.00 USD | -15.31 |

Peers fetched as_of: 2026-12-14; EW reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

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
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPb2c3SGUwVS1IOS1fTUVRUi1rZ0JFTzZ1UUVDM2lQQlZLbXZTWjRabHgzQ1BqQVRreEx1MWZYM0pvTm8xNjZCS3A2emx5S3JzQWhDODFyTGw5ekhORnlHNThMbEc3MElULVNFWlRZLURtOFVHNlJ5VTQ4MlJEanhuZlBxeE5pN3R3cDlEV0xfM253MGZTR1luTl82eVVFUlE1?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOTWNCMkhjM1VNeEFNZVBqbVlaWVJ1eEN2VGZkQmdXOWR1MmI1UWxzZ3Q0eEh1OW00dURoY0dSM1lma1BvbWg2dy16Qms4dURUWFVPSDUyUjJnLUMyREoySzRuSjkwTS1WYVlrekh5YTBOT240NEVnbm1kbE9fQWNpb0JEOTFsR1pYT1Vyd19wMmxESkNDb3UxR0JybUhDMmk3THJBbjByb1Fzc3Zs?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQZUNNaWdIQWRsTFd6T0xLU0p4aVVPUXpkaGVWT3pLS1F1eElZQUY4RUNLZlh5TnU1bEFvRVdialdCZWFGT3lVWDI4Y0t5SjN5NDNiSTl1eG44QkMtTWpLUzFla2lCWUo2R1VYRDhpTlNuTmRKdDBzZ2E3X3ZncUhXZWVDMVNuQnYwSW9lMVZOWU5XemJMTGNGTUZfUExwTDVxa2R1V2xHSUxtYXQtOWtKOW0yWC1WVG9WRjloM2hmUXY?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNdndHZFdDNE5HYUpmWmwxWnFDSFhrX0RCWW1aT1FldFZXc2hYYm1ON3FfLUh4QTBOMlRscmZ6aVpzQWNheERyWnlrcDA5NUxxYTFzNGM5WVNZYVhOZE1wcXMxQUtWSHJ3Q3lQSklqRnFTa0h5TXJqeDNMNmo0Q2tsSjJ1WDlkZUNqOVkxVlh1QkQ3MWltcXM4Z09wY1VNdXBFTGJJYlZYUEY3UUxYd0Zrc1VBbHUwajlf?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPdHdsOXhYZ1RURGNCaW1DQXVIaDBGUlB0enRwUVFuMjFVa3NmYlNUa2RndGFkUmVYT0ZES3ItVVhKT3NFMXhGSzRsRmFFZ050ZnJMWE9MLWt1QlV0QkdWOFN0NmRnM1V5clRuRTNiUVl1QkhMMnpFN2RKTERpN09EaW1mXzFicHVGWFJVaUtQVE1QZFFlV2h0eVRBdnRjWW5nMk1scjdLdTJCTTdaNG1WM0lQdUJmZ2Za?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPR1BHNlBqWjVfdjZqa1BrTExNUERWNEhVdnJNTTdGSVhRLXIxRHQ2MEgxV0F6bVJ4Y3M5WEdBMHY1TEtlb19ITlUwSnM1WXJwVDNRQUltVGVmMExiYVF4dk5wMGJ3QlBmRHVtSllIMDZZbTlIUURzdFFlemt0VnRqN1pWUjBOWklmMzRtZXZBWmhLOXBabVhwV2Nyc3RRVzBYRF8zODZuckxlZUk4SlJWNmtpLS1vMXNzNGR4bXE1QQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNUHVHa1lONTUzVjJjTE1oQ2o2TkNKTHRYczdnVWxmdmU2YWhDTWxnRWRvX2dzWGVlRlctNDhUS3VacEN3ZGdBLVU3ZS15T1JqbVhMUEZtdi1WU2hEVHJ3MUZ2V0pQZDFCNFZrUFB5S2dIbE9WZmRyeXdJamg2SkNrMzZUQnV1cGlnYko0dU1RblA1MjBHam8zWTVUbXZmZmVwdHJUQ2JiQjBXSlc5RXFaVFd3Z2xaOWJuNTBJYjk0bmk?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOTlFKaHh1dUNtR0NPX19ZWVl5bTBUdmVBNVd3OE1XQUJMRlZWQ2pvSkVLZnhHWWw1Wno1OGxCWnpkUGdYRzlhRTk1V0REVE1XdGw1Qk1kYlRWUG5wdjFSeHl4QjhYNkJlbzExaVFBajVCTlk4ZVVRSVRIeFpjaS02Q3l0ZFQ2UUZBOUc4bFNSY2hXdy1TSzIybmMySktwYmo0QnZDSXptUE50LXBYUEtvdg?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNWnZsSDF3VGgyNUNYZGVDUnR5aW92SW9VOEFOc2ZiTzZzMnAyU252N3NjbXRVTy1lOG11RUVFMnN5WmpRTkFxYVV1dktuTUhudmw3WHB1eVhFV3VqNm80bC1kS2syYkoycGNsNUVmV2k3cTdBUGtjS1pMMlRjNHVheUREN3k0UFFscURmLUd4bDVaeDZoOFhlT2xqMzEtaVk5Ym1pYWsyazZ1QnlJczMtbWpHY05VTXRLem5TMjQ1VWJZX0t4YlZPTkU4dmFXY3ZsU3dJMnNsWnJCRkFmSTFmMQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxONnJnaV9KLUtGaG1IS3gtdEdxY2dRQjkyYk55OUxfTEhhcjVvYVRQZHZJbnNRMDBUWnlONktuNC1XTmJfRDBZUS1CLWlnMHJ6ZVpCQ0Uta3BWOU1YdU8xVEFSZm9vRExSVDBBZURiaGZVZHRHcXZOXzRMZkZIMTdBRHhYLXRoajZmNXZLZFBtcHVlTGY3d0hxRnpOWjdxRTFkcFpsMzJWWG41bXA5VVRMMEhzdw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNZTE2eTFPRTlMTXVER0ZpYTBYZnVPeFBWNG5faGl3LXlnU3BXMmR0WFd0cTVOSHFaX290VEVuQzBrYjZNUGNRRnZXekxRN1F2dGQ1ZmVXMWsxNU56MGxLbzN5VVpBUlFRUGdJLWxTVndZaTR3X2d1VXR1SXlwVW1pZ2J5bEprdFFUdVFHSHl4Tm9YSmFHQW1LMVppLTBhSFdObEgxeFRSMFlZcnEzMnREVkszRmNqYUNHMjRLag?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOZDJMaW50cm0wQ3RIN093U1g1T3JxY1NIS1RiM3VzamswSnJXU2pzbnpLYWZXV01wZGYtZHROOVRCY0ZudHFiYlFlREZmajFndDM2TWQ1b0txUnRuUjd2cVVtUzBLalFaSy1YZ2U0MUdDdjdaSUt3djdVX3d4UzhDWDRCVXBKWE8xb3dpbEloZ3EydkNkUVh0MXIwejE5a2F2b0IwV2Q5bUlPbWJiWi1LdEZFaVVJZ1hlQWc?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQMXFMR0xSRXJ1eVljUjhuNlExNWY0WEJma0lMeVF0NEJ4M0ZuNGFFam9nRXpfc2hBdExsTm5EbjBTdlV4QXZZQU5iZEMzLWQtTVlHZkp4VG1jd3N2bWZqRk5sRFFsSm45Vm1OY2xpVDNFaHk1NzdSWmtvamx4NWdueEYxWmstTUhUbUZMckpGaTNaTXR6anRNU0plcGFKTVZPSnMzX1lzbzJ5Y2dRbGotcmJNOEx2a1V0REtBTFlYVVgxWnRPRjZ0ZzV3ZTE?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPWTd4VWthcXN3OU5GQ3JUcnpkeHBuRU43Z0tfNTVQXy1GRy02UFgtWjJkaHFMQTlBSVJjOE9FU2liVnZaaE9tYjN0czF5UVRYal9KdWFCaUc3LUluNm1VbjdkbHMwaDlwUGVZRTNmR1ZpWDR6YWc4RGdVZjBxQkNjdWVMbGo3TlNFQTFfX3YyUEs3Y3hoWFc2NW1JWTd0U1MzTWdXSFhoTHdXTTNhT0VIa21yWS1FNjlUUlVR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
