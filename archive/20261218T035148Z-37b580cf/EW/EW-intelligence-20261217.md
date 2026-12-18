# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:03:57.617778+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 1, 'ai': 5, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 7 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 106.3000 |
| Return 1D (%) | -0.3655 |
| Return 1W (%) | 1.1803 |
| Return 1M (%) | 0.8252 |
| Return YTD (%) | 24.6921 |
| Return 1Y (%) | 25.2947 |
| Annualized volatility (%) | 25.4152 |
| Beta vs SPY | 0.4632 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 1.0174 |
| Downside deviation (rf=0, %) | 16.6313 |
| Sortino (rf=0) | 1.5548 |
| Historical VaR 95% (1D, %) | 2.5317 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2879 |
| Tracking error vs SPY (%) | 25.7744 |
| P/E (trailing) | 61.80 |
| P/B | 5.63 |
| EV/EBITDA | 27.35 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 31.22 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.87 |
| MA50 | 99.0412 |
| Close vs MA50 (%) | 7.3291 |
| MA200 | 89.1662 |
| Close vs MA200 (%) | 19.2156 |
| RSI (14, Wilder) | 58.4112 |
| MACD (12,26) | 1.6302 |
| MACD signal (9) | 2.1317 |
| MACD histogram | -0.5015 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 106.3000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3655 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.1803 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.8252 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.6921 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.2947 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.4152 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6313 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5548 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5317 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2879 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.7744 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4632 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0174 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 31.2210 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8738 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 61.8023 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.4112 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5015 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 7.3291 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.2156 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Edwards Lifesciences executive sells $3.03M in company stock
- Summary: An executive sold $3.03 million of EW shares, indicating a short‑term insider divestiture.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQZUNNaWdIQWRsTFd6T0xLU0p4aVVPUXpkaGVWT3pLS1F1eElZQUY4RUNLZlh5TnU1bEFvRVdialdCZWFGT3lVWDI4Y0t5SjN5NDNiSTl1eG44QkMtTWpLUzFla2lCWUo2R1VYRDhpTlNuTmRKdDBzZ2E3X3ZncUhXZWVDMVNuQnYwSW9lMVZOWU5XemJMTGNGTUZfUExwTDVxa2R1V2xHSUxtYXQtOWtKOW0yWC1WVG9WRjloM2hmUXY?oc=5>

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

### Edwards Lifesciences to Present at the J.P. Morgan Healthcare Conference
- Summary: Edwards Lifesciences will present at the J.P. Morgan Healthcare Conference, potentially providing guidance on future performance.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQQkFOV18yVWpFX05hTTdsQ1o2V0JNOHpkMjdtRGlDdG1UdjF3WXUwV1NqUWpNdlJmTUVsVTZqcnVmZjd3LUF2WTg1dndYd2F0cjRyc04td0lvTklvZkpaLUJMQmMzakRIUTVBTlU3T1NsQ0o1cy0yNGN0UFc2TWVlTm1SYURaNTdPY2ZSQjdvV3dyZ0tDeFRiX0RVSjlDSmlieEhV?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **61.80** | **5.63** | **27.35** | **10.50** | **61,122,502,656.00 USD** | **25.29** |
| MDT | 18.10 | 2.42 | 13.07 | 4.50 | 114,533,064,704.00 USD | -1.85 |
| BSX | 19.13 | 2.56 | 13.88 | 1.40 | 65,719,119,872.00 USD | -52.01 |
| ABT | 38.69 | 3.52 | 18.09 | 14.50 | 179,585,024,000.00 USD | -16.13 |

Peers fetched as_of: 2026-12-17; EW reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPR1BHNlBqWjVfdjZqa1BrTExNUERWNEhVdnJNTTdGSVhRLXIxRHQ2MEgxV0F6bVJ4Y3M5WEdBMHY1TEtlb19ITlUwSnM1WXJwVDNRQUltVGVmMExiYVF4dk5wMGJ3QlBmRHVtSllIMDZZbTlIUURzdFFlemt0VnRqN1pWUjBOWklmMzRtZXZBWmhLOXBabVhwV2Nyc3RRVzBYRF8zODZuckxlZUk4SlJWNmtpLS1vMXNzNGR4bXE1QQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOTlFKaHh1dUNtR0NPX19ZWVl5bTBUdmVBNVd3OE1XQUJMRlZWQ2pvSkVLZnhHWWw1Wno1OGxCWnpkUGdYRzlhRTk1V0REVE1XdGw1Qk1kYlRWUG5wdjFSeHl4QjhYNkJlbzExaVFBajVCTlk4ZVVRSVRIeFpjaS02Q3l0ZFQ2UUZBOUc4bFNSY2hXdy1TSzIybmMySktwYmo0QnZDSXptUE50LXBYUEtvdg?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNWnZsSDF3VGgyNUNYZGVDUnR5aW92SW9VOEFOc2ZiTzZzMnAyU252N3NjbXRVTy1lOG11RUVFMnN5WmpRTkFxYVV1dktuTUhudmw3WHB1eVhFV3VqNm80bC1kS2syYkoycGNsNUVmV2k3cTdBUGtjS1pMMlRjNHVheUREN3k0UFFscURmLUd4bDVaeDZoOFhlT2xqMzEtaVk5Ym1pYWsyazZ1QnlJczMtbWpHY05VTXRLem5TMjQ1VWJZX0t4YlZPTkU4dmFXY3ZsU3dJMnNsWnJCRkFmSTFmMQ?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxONnJnaV9KLUtGaG1IS3gtdEdxY2dRQjkyYk55OUxfTEhhcjVvYVRQZHZJbnNRMDBUWnlONktuNC1XTmJfRDBZUS1CLWlnMHJ6ZVpCQ0Uta3BWOU1YdU8xVEFSZm9vRExSVDBBZURiaGZVZHRHcXZOXzRMZkZIMTdBRHhYLXRoajZmNXZLZFBtcHVlTGY3d0hxRnpOWjdxRTFkcFpsMzJWWG41bXA5VVRMMEhzdw?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQQkFOV18yVWpFX05hTTdsQ1o2V0JNOHpkMjdtRGlDdG1UdjF3WXUwV1NqUWpNdlJmTUVsVTZqcnVmZjd3LUF2WTg1dndYd2F0cjRyc04td0lvTklvZkpaLUJMQmMzakRIUTVBTlU3T1NsQ0o1cy0yNGN0UFc2TWVlTm1SYURaNTdPY2ZSQjdvV3dyZ0tDeFRiX0RVSjlDSmlieEhV?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
