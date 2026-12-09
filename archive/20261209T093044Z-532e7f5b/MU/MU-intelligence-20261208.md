# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:50:19.350265+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 0, 'ai': 16, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 11 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 43.48%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 665.1500 |
| Return 1D (%) | -1.9126 |
| Return 1W (%) | -9.0803 |
| Return 1M (%) | -3.6014 |
| Return YTD (%) | 133.2212 |
| Return 1Y (%) | 169.6847 |
| Annualized volatility (%) | 88.4189 |
| Beta vs SPY | 3.5111 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.5644 |
| Downside deviation (rf=0, %) | 55.3161 |
| Sortino (rf=0) | 2.5005 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.6007 |
| Tracking error vs SPY (%) | 80.2499 |
| P/E (trailing) | 9.12 |
| P/B | 5.44 |
| EV/EBITDA | 6.56 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.25 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.86 |
| MA50 | 839.3962 |
| Close vs MA50 (%) | -20.7585 |
| MA200 | 787.7971 |
| Close vs MA200 (%) | -15.5684 |
| RSI (14, Wilder) | 42.8907 |
| MACD (12,26) | -37.1622 |
| MACD signal (9) | -47.1924 |
| MACD histogram | 10.0302 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 665.1500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.9126 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -9.0803 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.6014 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 133.2212 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 169.6847 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 88.4189 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.3161 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.5005 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6007 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.2499 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.5111 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5644 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.2515 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.8601 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.1229 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.8907 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 10.0302 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -20.7585 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -15.5684 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Analysts debate AI memory demand, leading to a fair value trim for Micron shares.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5>

### Micron Stock Is on Track to More Than Double for a 2nd Straight Year. History Says What Happened the Only Other Time.
- Summary: Micron stock projected to double again, citing historical precedent.
- Date: 2026-12-08 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOZGVrNmxvbk1jYTB5M3BTcnY1S1B6Q0tHMUdKN3NyQjJTNmpuS0J2aTBuclM2TXBvTTlocmpaWG5aSjFsaFAxa2pPYXc0MnZUVjFCYWYwSE51UVVYMjdpeTJqa2djYnF4Ri0zakM3cGVBaFJPNnRnUEZLYzRCamdhZjNfUlhkMEZkdGhTWWtzQXVZeEE4SUhaY2hFd3B0TzVNUkZXUVhnZ1FpYjA4LXlpdml0Y245cElKYUE?oc=5>

### The Fund Remains Bullish on Micron (MU) Despite Slowing Earnings Upgrades
- Summary: Fund maintains bullish stance amid earnings slowdown.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQOWdUbDVMNEZvb1cwYVU5d0gxLWFlMnBpaFRyZVdHaUwwT3BhN2FYdDNmRVp2THRBVGo5Q2F2NjJWZTVvaVJ1TVJ5ektMdndIQk5FZGlxVmduRGp2cDJDQ01fMUNmVG92OU14M0x0aGxueWxHS1FZeXlUdHVEcXdiUmhVQ2c1dFhYbks1MkpLNUxWOWNvbzBld0p6OA?oc=5>

### Micron's CEO Just Delivered Great News to Investors. Should You Buy The Stock Before Dec. 9?
- Summary: CEO announces positive news, prompting buy recommendation.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOcGY5TFo0dHlkYkpRTTNodkgyS2ZVU2dPT0toUFpWRVRBaVB1V1VyWWJ6Q2w4WG84RzY4cjZwel9hM2UzTE1rY19TSl9rV2ZObTlqOTVNWG5YMXpxeHRfSTA0OFNadm5NWkJIQ1d4VkNrLW9ZdGNkVlNTcEhzcnBRZ0FJalFURDc5TDlveEdDNGFpdlpyQzdRS2lxamtqdw?oc=5>

## HEADWINDS

### Micron’s stock set to fall as Bernstein warns its memory-chip advantage could flip
- Summary: Bernstein warns Micron’s memory‑chip advantage may reverse, predicting a stock decline.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPS3JTR1F0RnAweTctb20yZzVoNXE5VWJ3bFBsVndVTnd4QlktdFY4My1tcDJzdWNvOUloYXJpUktOUFJtTjFSd3ZWMGRvM0pPSTVQWG5BdHB0ODE5aENOc09xVWxtN1RZMHRYbXQwUkZTVjZ1OU9HcDhoRGxKZ1owanVXNU5oY0lLNFc4N1ZNRDVPOU5qLWEydGlPcDlYOXgxSTIzMk84QU93aE9tNjNTakxFSEsycEVXNHh1ekpmZ3Z4QQ?oc=5>

### Micron Technology sheds 8% as chip stocks decline (MU:NASDAQ)
- Summary: Micron shares fell 8% amid broader chip market downturn.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQWmo5cFJ6MFdtT2xpS0hQUWU4WUJJdzBsUGJyem9nVnFTRW1nenUzdW9YOVFpU25FV05tVVlLVHd4SnFmSHNMQjhxV0tQTWQyLUtsaDlYek9ZRk0yR245NXpOd1lhTWZzQzVUVVlpcV91VEVaQmZueER0cWtpS0FhWXBFS25MM0ZQUk1FcEptUmx4aUo3QXJxUzJn?oc=5>

### Micron (MU) Stock Declines While Market Improves: Some Information for Investors
- Summary: Micron stock falls despite market gains.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQb3l3QUdNby1Icl9mNjE5ZElXUTVPN1pYcmFXZThsclZ2Y2lSbk5UNGg3ck9rUlZhclN2RkV3NzBjX3dQWDlWWVdKRUotVzE1MG1jSzRjZ2xWZ2p3SjZFRmRBTHVkZWp3X01QTmNiRkROaDI3cmY4bUFBQmdvRi1tRUt3UU1YZw?oc=5>

### Here's Why Micron Stock Fell Today
- Summary: Explains reasons behind today's stock decline.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPcVFsV0JsMXdNRDZOeENvX05ZSzgtVlBsQTBhMEFwV0FocUV2SE1aSmpxdVh5YVhpV0V6dDJ1Wk1lT2JZZHlVbTYwSTJ3bjl3QjA1ZGlYR2VtU0JHRWhuR1hMQWkzWE9pb2hCVlpNUG5qMHY4b3FTLXUxSVprd2UwNUpTOU1NWjZCanlFV2hMWnVnVExHNE80?oc=5>

## CATALYSTS

### Micron Stock Is Waiting on Buybacks. What Happens When They Come.
- Summary: Micron awaiting buybacks, potential positive impact on stock price.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5>

### The Pullback Jim Cramer Wanted Before Micron Stock More Than Doubled
- Summary: Jim Cramer’s pullback predicted a rebound for Micron stock.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPanpwSU5HQ2tOWVkwWDdxcUJGemdZRkJ6Y2VyV2JtQ1c4cC1NSGI1WEp3OEdVQUdzZS0xRHhiQXA5M3FRTDIxcWxhRFhuWTd4OWhkb1B2enVfYi04aXRWb1BOTGFWdlRfa09KQ3U5VUV1WF9nN1I0cFZ3VzhtNUZ4MXpBRFFFY1A4bGtBbjlDRHZBUG1seF9ZREVWTG0xMFE?oc=5>

### Micron Technology Has Incredible News for Investors. Is This a Signal to Buy the Stock Hand Over Fist?
- Summary: Micron’s news may signal a buying opportunity for investors.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPLWhUWHJkZmw1d3RZUFJYOE94ZmV1X3Y3R016VEVJSzQwZHFpTVVMb2xKU182ZXlxcERuOGZtTThpN2J2UmFmLVpEUHY4UE9lclBwTW5INEVlM3NVU3ZRY3JvQ1ZrUEdZc2x6TFlRNEU5THZQbm84Mk1hVGs4Sl9nV2s4VVZQRUtfblFUenZ1Tk5semFTMlRIWDgxbXdKaFZwOWZwbWptbFNfQVlS?oc=5>

### Prediction: This Is How Micron Technology Stock Will Do in 2027
- Summary: Forecasts Micron stock performance through 2027.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZjllaTc3bnBVME83RU10d3lYUV82VzJKamxzUWhTMEpwZkY5WGRXdzNGUHNuY0Izc1UzQWdPT3dFdFhDWjhHWDRxVFZjdENON0NrcVpSM0RXdjJuNTBnVEtQME40N0xFcXNfWTlvSzZyVjJqelhIRTZMV2VVMk1Zc18yNXJzOHJZN0FsaTluUVFtWFlvQXNFc0dlTHVxS3RwZkNrRXF6NFg?oc=5>

### Micron Stock Slips Tuesday: What's Going On?
- Summary: Micron shares fell on Tuesday, raising questions.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQQmVrREVEVDhYM2lWX2wwLUw4enBkNkhZdjZQR2dEZ1VPQVdvU3dkS3FWS3Z6cGhYanFGcWJTRHRNQXI1R0hnS1ZrbDJBb3FWeEs1X1Jxc2dOOFpWVnU3SUxaUVRIb25fMXZZcGpqamxLbEdJWlEtSVdqXzhCOW9hRU9ZeG11TnFwN29WdGdIVG5QdmhZVjNjNmR4bXdGLUxTemZ5aQ?oc=5>

### Micron Technology Stock: Should You Buy It Before Dec. 17?
- Summary: Advice on buying Micron stock before December 17.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQRVRJd0swN2ljbWotQy1rYnZ4QVdFSWJXYjdJbmFkeDMzOG5KeXZmd3Blb3pzSm9tMVRZVXUtM3prZ3kybV8xa1pIOFBUSzhoTmNuRnZGTWU1Y1Y4NHhwSzhRX3pNdTFUTnNYV2JVTUh3a2pZZGh1S2ZHejBKWHdhTXgwMTVzWElNeGFZaW5TdEZ1S1RXTEFJaFViMnk?oc=5>

### Micron is gearing up for a historic stock-buyback push, ‘but nobody believes it,’ analyst says
- Summary: Micron plans a large stock‑buyback, signaling confidence in its balance sheet.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxQYW43RDBETHh0X09lTWo5eXNrdXRNd0JKQmZwWXpXM0dPTzFZODRTZTFWcFlyVkpKR3JqSENIRDBfMUt4YUZ1R2RKWERjSmN1LWxjSlZjcVJ4c3RTUXFzSHU3QXQyTHhma2dwNTVkRHF6TG1DU3N2bW9lNVZDWHlnTnY3UW13NndYcUhBS1NUVkhPc2g3LVE0RmRmMUprN0w4d2k1eXZKcmxQMFFXOTMyZVRQd2xlWl9weDllekhWQmdZLU5vUlV6eWZDTGhsQQ?oc=5>

## RISKS

### Micron Technology (MU) is Amongst the Names That Will Make You Rich in 2027
- Summary: Long‑term speculation about future gains.
- Date: 2026-12-07 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQZDFSRHlGUkUtaVBMRXU1WW1zT3NoR0xUS2NYS2cwMExmd2J5cWpaT1NWWkhtWTNyazhhX3dyaGZTaHpFNXRXNkdCV0ljbUZLVjh6SVYwSGF6RFpMU2dJNGJkNmRaMEdWRDlqMGFwUHBLeWtCbUdSNHJhRjZTVVNjV3d0NjdBaWhrMEVtVDlCZzk4aDBQcXRrYnpUZmhoT0V3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **9.12** | **5.44** | **6.56** | **379.30** | **754,901,581,824.00 USD** | **169.68** |
| WDC | 10.51 | 11.94 | 17.64 | 55.50 | 111,742,976,000.00 USD | 76.11 |
| STX | 26.94 | 34.18 | 20.34 | 61.00 | 117,946,195,968.00 USD | 81.08 |
| NXPI | 20.33 | 5.32 | 13.31 | 19.30 | 64,293,679,104.00 USD | 13.35 |

Peers fetched as_of: 2026-12-08; MU reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-09
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 28,243,000,000.00 USD; period 2026-02-27/2026-05-28; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilAFBVV95cUxNWTN1X1gzZk5ibDVrX3BNWEtuaEpWaFBBWnNkTE5DLWpPd2pKR3k5ZjVNWjFzOWpqcm0yOGxnUTBIZklYSXdIRldnbjZZdkhFalJWSDFGWHB2WDREaW1kT2xtdERJTThxcFhXOVIyMHhiRlIwekhSSk1pOHNzX3VtcE4wYzdoUVJ2MnVpUGtYUUlucFJt?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOZGVrNmxvbk1jYTB5M3BTcnY1S1B6Q0tHMUdKN3NyQjJTNmpuS0J2aTBuclM2TXBvTTlocmpaWG5aSjFsaFAxa2pPYXc0MnZUVjFCYWYwSE51UVVYMjdpeTJqa2djYnF4Ri0zakM3cGVBaFJPNnRnUEZLYzRCamdhZjNfUlhkMEZkdGhTWWtzQXVZeEE4SUhaY2hFd3B0TzVNUkZXUVhnZ1FpYjA4LXlpdml0Y245cElKYUE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQOWdUbDVMNEZvb1cwYVU5d0gxLWFlMnBpaFRyZVdHaUwwT3BhN2FYdDNmRVp2THRBVGo5Q2F2NjJWZTVvaVJ1TVJ5ektMdndIQk5FZGlxVmduRGp2cDJDQ01fMUNmVG92OU14M0x0aGxueWxHS1FZeXlUdHVEcXdiUmhVQ2c1dFhYbks1MkpLNUxWOWNvbzBld0p6OA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOcGY5TFo0dHlkYkpRTTNodkgyS2ZVU2dPT0toUFpWRVRBaVB1V1VyWWJ6Q2w4WG84RzY4cjZwel9hM2UzTE1rY19TSl9rV2ZObTlqOTVNWG5YMXpxeHRfSTA0OFNadm5NWkJIQ1d4VkNrLW9ZdGNkVlNTcEhzcnBRZ0FJalFURDc5TDlveEdDNGFpdlpyQzdRS2lxamtqdw?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPS3JTR1F0RnAweTctb20yZzVoNXE5VWJ3bFBsVndVTnd4QlktdFY4My1tcDJzdWNvOUloYXJpUktOUFJtTjFSd3ZWMGRvM0pPSTVQWG5BdHB0ODE5aENOc09xVWxtN1RZMHRYbXQwUkZTVjZ1OU9HcDhoRGxKZ1owanVXNU5oY0lLNFc4N1ZNRDVPOU5qLWEydGlPcDlYOXgxSTIzMk84QU93aE9tNjNTakxFSEsycEVXNHh1ekpmZ3Z4QQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQWmo5cFJ6MFdtT2xpS0hQUWU4WUJJdzBsUGJyem9nVnFTRW1nenUzdW9YOVFpU25FV05tVVlLVHd4SnFmSHNMQjhxV0tQTWQyLUtsaDlYek9ZRk0yR245NXpOd1lhTWZzQzVUVVlpcV91VEVaQmZueER0cWtpS0FhWXBFS25MM0ZQUk1FcEptUmx4aUo3QXJxUzJn?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQb3l3QUdNby1Icl9mNjE5ZElXUTVPN1pYcmFXZThsclZ2Y2lSbk5UNGg3ck9rUlZhclN2RkV3NzBjX3dQWDlWWVdKRUotVzE1MG1jSzRjZ2xWZ2p3SjZFRmRBTHVkZWp3X01QTmNiRkROaDI3cmY4bUFBQmdvRi1tRUt3UU1YZw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPcVFsV0JsMXdNRDZOeENvX05ZSzgtVlBsQTBhMEFwV0FocUV2SE1aSmpxdVh5YVhpV0V6dDJ1Wk1lT2JZZHlVbTYwSTJ3bjl3QjA1ZGlYR2VtU0JHRWhuR1hMQWkzWE9pb2hCVlpNUG5qMHY4b3FTLXUxSVprd2UwNUpTOU1NWjZCanlFV2hMWnVnVExHNE80?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPanpwSU5HQ2tOWVkwWDdxcUJGemdZRkJ6Y2VyV2JtQ1c4cC1NSGI1WEp3OEdVQUdzZS0xRHhiQXA5M3FRTDIxcWxhRFhuWTd4OWhkb1B2enVfYi04aXRWb1BOTGFWdlRfa09KQ3U5VUV1WF9nN1I0cFZ3VzhtNUZ4MXpBRFFFY1A4bGtBbjlDRHZBUG1seF9ZREVWTG0xMFE?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPLWhUWHJkZmw1d3RZUFJYOE94ZmV1X3Y3R016VEVJSzQwZHFpTVVMb2xKU182ZXlxcERuOGZtTThpN2J2UmFmLVpEUHY4UE9lclBwTW5INEVlM3NVU3ZRY3JvQ1ZrUEdZc2x6TFlRNEU5THZQbm84Mk1hVGs4Sl9nV2s4VVZQRUtfblFUenZ1Tk5semFTMlRIWDgxbXdKaFZwOWZwbWptbFNfQVlS?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxOOG5qamJxZTFyY29CYjNsNk9VWWxCd1A4bWFqQk5Lczl3SXhNOVZxR0FxQWVMMzgxclFNVzk3cTNKT0oxd1NsUzRJM19sZlotYjFZemVCYjZtMVJKVmZON1NJSEVIMGxpb3B0RUZWSUg3cnZZUURJQ2lPRDZBbldDcnZ4VVYyZWRQdExPV2ExUzAzbDlvM3RTTUV5c0lVNHA2cGFiaTJ0T09NSEplV2NCdWVCVjRENnVtNWZ0azJ1UmNTTXhnWUpGa2Y0VnBvTi1VdzBYOE9pQ0NEN1U?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZjllaTc3bnBVME83RU10d3lYUV82VzJKamxzUWhTMEpwZkY5WGRXdzNGUHNuY0Izc1UzQWdPT3dFdFhDWjhHWDRxVFZjdENON0NrcVpSM0RXdjJuNTBnVEtQME40N0xFcXNfWTlvSzZyVjJqelhIRTZMV2VVMk1Zc18yNXJzOHJZN0FsaTluUVFtWFlvQXNFc0dlTHVxS3RwZkNrRXF6NFg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOR3dTZjFLUHExVTRURTRnejhkOWpvd0FtWlRqWlRMSEtTYVkzcFE1cjE0cDVvVG0tUGdIekt0eDNnZG5zVzJhTE1VRzUwRGFzOGQ2VndoZllzWjBDdjVnbUF5MXBqTWozS0QwNlFWcEJOVndHWVZ6Q1JJczNjbndoLUNsRzF6djA1SEcw?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQQmVrREVEVDhYM2lWX2wwLUw4enBkNkhZdjZQR2dEZ1VPQVdvU3dkS3FWS3Z6cGhYanFGcWJTRHRNQXI1R0hnS1ZrbDJBb3FWeEs1X1Jxc2dOOFpWVnU3SUxaUVRIb25fMXZZcGpqamxLbEdJWlEtSVdqXzhCOW9hRU9ZeG11TnFwN29WdGdIVG5QdmhZVjNjNmR4bXdGLUxTemZ5aQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQRVRJd0swN2ljbWotQy1rYnZ4QVdFSWJXYjdJbmFkeDMzOG5KeXZmd3Blb3pzSm9tMVRZVXUtM3prZ3kybV8xa1pIOFBUSzhoTmNuRnZGTWU1Y1Y4NHhwSzhRX3pNdTFUTnNYV2JVTUh3a2pZZGh1S2ZHejBKWHdhTXgwMTVzWElNeGFZaW5TdEZ1S1RXTEFJaFViMnk?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxQYW43RDBETHh0X09lTWo5eXNrdXRNd0JKQmZwWXpXM0dPTzFZODRTZTFWcFlyVkpKR3JqSENIRDBfMUt4YUZ1R2RKWERjSmN1LWxjSlZjcVJ4c3RTUXFzSHU3QXQyTHhma2dwNTVkRHF6TG1DU3N2bW9lNVZDWHlnTnY3UW13NndYcUhBS1NUVkhPc2g3LVE0RmRmMUprN0w4d2k1eXZKcmxQMFFXOTMyZVRQd2xlWl9weDllekhWQmdZLU5vUlV6eWZDTGhsQQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQZDFSRHlGUkUtaVBMRXU1WW1zT3NoR0xUS2NYS2cwMExmd2J5cWpaT1NWWkhtWTNyazhhX3dyaGZTaHpFNXRXNkdCV0ljbUZLVjh6SVYwSGF6RFpMU2dJNGJkNmRaMEdWRDlqMGFwUHBLeWtCbUdSNHJhRjZTVVNjV3d0NjdBaWhrMEVtVDlCZzk4aDBQcXRrYnpUZmhoT0V3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
