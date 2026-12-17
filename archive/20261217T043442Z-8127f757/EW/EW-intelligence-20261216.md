# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:57:30.704944+00:00**
- AI status: **N/A: AI unavailable: Groq retry deferred by server or application pacing**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 1, 'ai': 7, 'unknown': 3, 'irrelevant': 4})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 8 named publishers; 0 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 106.6900 |
| Return 1D (%) | 1.9883 |
| Return 1W (%) | 0.3574 |
| Return 1M (%) | -0.3921 |
| Return YTD (%) | 25.1496 |
| Return 1Y (%) | 25.0469 |
| Annualized volatility (%) | 25.4196 |
| Beta vs SPY | 0.4911 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.0095 |
| Downside deviation (rf=0, %) | 16.6368 |
| Sortino (rf=0) | 1.5424 |
| Historical VaR 95% (1D, %) | 2.5317 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2993 |
| Tracking error vs SPY (%) | 25.5033 |
| P/E (trailing) | 62.03 |
| P/B | 5.65 |
| EV/EBITDA | 27.45 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.34 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.87 |
| MA50 | 98.6308 |
| Close vs MA50 (%) | 8.1711 |
| MA200 | 89.0608 |
| Close vs MA200 (%) | 19.7946 |
| RSI (14, Wilder) | 60.0056 |
| MACD (12,26) | 1.7089 |
| MACD signal (9) | 2.2571 |
| MACD histogram | -0.5482 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 106.6900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.9883 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.3574 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.3921 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.1496 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.0469 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4196 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6368 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5424 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5317 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2993 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.5033 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4911 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0095 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.3355 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8670 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 62.0291 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.0056 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5482 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.1711 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.7946 -> Clearly above the moving-average trend level.

## TAILWINDS

N/A: AI unavailable: Groq retry deferred by server or application pacing

## HEADWINDS

### Edwards Lifesciences executive sells $3.03M in company stock
- Summary: An executive sold $3.03 million of EW shares, indicating a short‑term insider divestiture.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQZUNNaWdIQWRsTFd6T0xLU0p4aVVPUXpkaGVWT3pLS1F1eElZQUY4RUNLZlh5TnU1bEFvRVdialdCZWFGT3lVWDI4Y0t5SjN5NDNiSTl1eG44QkMtTWpLUzFla2lCWUo2R1VYRDhpTlNuTmRKdDBzZ2E3X3ZncUhXZWVDMVNuQnYwSW9lMVZOWU5XemJMTGNGTUZfUExwTDVxa2R1V2xHSUxtYXQtOWtKOW0yWC1WVG9WRjloM2hmUXY?oc=5>

### Edwards Lifesciences (EW) controller Dahl sold 189 shares at $107.94 each, then gifted 245 shares.
- Summary: Controller Dahl sold 189 shares and gifted 245 shares, reflecting a short‑term insider transaction.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNdndHZFdDNE5HYUpmWmwxWnFDSFhrX0RCWW1aT1FldFZXc2hYYm1ON3FfLUh4QTBOMlRscmZ6aVpzQWNheERyWnlrcDA5NUxxYTFzNGM5WVNZYVhOZE1wcXMxQUtWSHJ3Q3lQSklqRnFTa0h5TXJqeDNMNmo0Q2tsSjJ1WDlkZUNqOVkxVlh1QkQ3MWltcXM4Z09wY1VNdXBFTGJJYlZYUEY3UUxYd0Zrc1VBbHUwajlf?oc=5>

## CATALYSTS

### Edwards Lifesciences officer sells $66,233 in company stock
- Summary: Edwards Lifesciences officer sells $66,233 in company stock
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPR1BHNlBqWjVfdjZqa1BrTExNUERWNEhVdnJNTTdGSVhRLXIxRHQ2MEgxV0F6bVJ4Y3M5WEdBMHY1TEtlb19ITlUwSnM1WXJwVDNRQUltVGVmMExiYVF4dk5wMGJ3QlBmRHVtSllIMDZZbTlIUURzdFFlemt0VnRqN1pWUjBOWklmMzRtZXZBWmhLOXBabVhwV2Nyc3RRVzBYRF8zODZuckxlZUk4SlJWNmtpLS1vMXNzNGR4bXE1QQ?oc=5>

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

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **62.03** | **5.65** | **27.45** | **10.50** | **61,346,750,464.00 USD** | **25.05** |
| MDT | 18.30 | 2.45 | 13.20 | 4.50 | 115,833,044,992.00 USD | -0.14 |
| BSX | 19.29 | 2.59 | 13.97 | 1.40 | 66,255,421,440.00 USD | -50.82 |
| ABT | 39.10 | 3.56 | 18.26 | 14.50 | 181,490,171,904.00 USD | -15.34 |

Peers fetched as_of: 2026-12-16; EW reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQZUNNaWdIQWRsTFd6T0xLU0p4aVVPUXpkaGVWT3pLS1F1eElZQUY4RUNLZlh5TnU1bEFvRVdialdCZWFGT3lVWDI4Y0t5SjN5NDNiSTl1eG44QkMtTWpLUzFla2lCWUo2R1VYRDhpTlNuTmRKdDBzZ2E3X3ZncUhXZWVDMVNuQnYwSW9lMVZOWU5XemJMTGNGTUZfUExwTDVxa2R1V2xHSUxtYXQtOWtKOW0yWC1WVG9WRjloM2hmUXY?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNdndHZFdDNE5HYUpmWmwxWnFDSFhrX0RCWW1aT1FldFZXc2hYYm1ON3FfLUh4QTBOMlRscmZ6aVpzQWNheERyWnlrcDA5NUxxYTFzNGM5WVNZYVhOZE1wcXMxQUtWSHJ3Q3lQSklqRnFTa0h5TXJqeDNMNmo0Q2tsSjJ1WDlkZUNqOVkxVlh1QkQ3MWltcXM4Z09wY1VNdXBFTGJJYlZYUEY3UUxYd0Zrc1VBbHUwajlf?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPR1BHNlBqWjVfdjZqa1BrTExNUERWNEhVdnJNTTdGSVhRLXIxRHQ2MEgxV0F6bVJ4Y3M5WEdBMHY1TEtlb19ITlUwSnM1WXJwVDNRQUltVGVmMExiYVF4dk5wMGJ3QlBmRHVtSllIMDZZbTlIUURzdFFlemt0VnRqN1pWUjBOWklmMzRtZXZBWmhLOXBabVhwV2Nyc3RRVzBYRF8zODZuckxlZUk4SlJWNmtpLS1vMXNzNGR4bXE1QQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOTlFKaHh1dUNtR0NPX19ZWVl5bTBUdmVBNVd3OE1XQUJMRlZWQ2pvSkVLZnhHWWw1Wno1OGxCWnpkUGdYRzlhRTk1V0REVE1XdGw1Qk1kYlRWUG5wdjFSeHl4QjhYNkJlbzExaVFBajVCTlk4ZVVRSVRIeFpjaS02Q3l0ZFQ2UUZBOUc4bFNSY2hXdy1TSzIybmMySktwYmo0QnZDSXptUE50LXBYUEtvdg?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNWnZsSDF3VGgyNUNYZGVDUnR5aW92SW9VOEFOc2ZiTzZzMnAyU252N3NjbXRVTy1lOG11RUVFMnN5WmpRTkFxYVV1dktuTUhudmw3WHB1eVhFV3VqNm80bC1kS2syYkoycGNsNUVmV2k3cTdBUGtjS1pMMlRjNHVheUREN3k0UFFscURmLUd4bDVaeDZoOFhlT2xqMzEtaVk5Ym1pYWsyazZ1QnlJczMtbWpHY05VTXRLem5TMjQ1VWJZX0t4YlZPTkU4dmFXY3ZsU3dJMnNsWnJCRkFmSTFmMQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxONnJnaV9KLUtGaG1IS3gtdEdxY2dRQjkyYk55OUxfTEhhcjVvYVRQZHZJbnNRMDBUWnlONktuNC1XTmJfRDBZUS1CLWlnMHJ6ZVpCQ0Uta3BWOU1YdU8xVEFSZm9vRExSVDBBZURiaGZVZHRHcXZOXzRMZkZIMTdBRHhYLXRoajZmNXZLZFBtcHVlTGY3d0hxRnpOWjdxRTFkcFpsMzJWWG41bXA5VVRMMEhzdw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNZTE2eTFPRTlMTXVER0ZpYTBYZnVPeFBWNG5faGl3LXlnU3BXMmR0WFd0cTVOSHFaX290VEVuQzBrYjZNUGNRRnZXekxRN1F2dGQ1ZmVXMWsxNU56MGxLbzN5VVpBUlFRUGdJLWxTVndZaTR3X2d1VXR1SXlwVW1pZ2J5bEprdFFUdVFHSHl4Tm9YSmFHQW1LMVppLTBhSFdObEgxeFRSMFlZcnEzMnREVkszRmNqYUNHMjRLag?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOZDJMaW50cm0wQ3RIN093U1g1T3JxY1NIS1RiM3VzamswSnJXU2pzbnpLYWZXV01wZGYtZHROOVRCY0ZudHFiYlFlREZmajFndDM2TWQ1b0txUnRuUjd2cVVtUzBLalFaSy1YZ2U0MUdDdjdaSUt3djdVX3d4UzhDWDRCVXBKWE8xb3dpbEloZ3EydkNkUVh0MXIwejE5a2F2b0IwV2Q5bUlPbWJiWi1LdEZFaVVJZ1hlQWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
