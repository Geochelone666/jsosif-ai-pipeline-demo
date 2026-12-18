# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:06:27.268434+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 10 named publishers; 1 exact duplicates; 18 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 410.2200 |
| Return 1D (%) | 0.7491 |
| Return 1W (%) | 3.6852 |
| Return 1M (%) | -4.7174 |
| Return YTD (%) | -27.5690 |
| Return 1Y (%) | -26.3334 |
| Annualized volatility (%) | 36.3789 |
| Beta vs SPY | 0.8469 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6597 |
| Downside deviation (rf=0, %) | 27.0790 |
| Sortino (rf=0) | -0.8862 |
| Historical VaR 95% (1D, %) | 3.3733 |
| Historical ES 95% (1D, %) | 5.1883 |
| Correlation vs SPY | 0.3678 |
| Tracking error vs SPY (%) | 33.9160 |
| P/E (trailing) | 50.64 |
| P/B | 8.89 |
| EV/EBITDA | 30.93 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 32.90 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.42 |
| MA50 | 429.9880 |
| Close vs MA50 (%) | -4.5973 |
| MA200 | 420.5128 |
| Close vs MA200 (%) | -2.4477 |
| RSI (14, Wilder) | 45.7114 |
| MACD (12,26) | -6.6582 |
| MACD signal (9) | -5.7657 |
| MACD histogram | -0.8925 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 410.2200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7491 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.6852 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.7174 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -27.5690 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -26.3334 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.3789 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 27.0790 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8862 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3733 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1883 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3678 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.9160 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8469 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6597 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 32.9015 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4155 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 50.6444 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.7114 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8925 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.5973 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.4477 -> Slightly below the moving-average trend level.

## TAILWINDS

### Morgan Stanley initiated coverage on Intuitive Surgical with a new price target
- Summary: Morgan Stanley launches coverage on ISRG, setting a new price target.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPU1JWOTZ1THduX1lfWURFRE9Yc19Hc3dfRG5xWXJXeEdzZjl6N1pkcmpMRE4zTzFqOGhJdkU3azJfdU5XamY4RVl6cm5BTVJ3aHczNk1sUkVRT3hpTFhDQWNNdzA2Vy1vVW80VWhib01pMDlVRTlTMTJ0dlhSS202b1psZk16SDhpRFRDX0JNNEJWYlFMR05KN3o2bVVGSU5ybXpxclc0OWJlc1FPWEE?oc=5>

### ISRG rises as fresh Wall Street coverage adds to confidence in recent da Vinci growth
- Summary: ISRG shares climb after fresh Wall Street coverage boosts confidence in da Vinci growth.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNTEtGc2FDdEFpXzg2QU1ialBKZUotazZIRVh1NG54d2FiRDVzcVFtVUNBMU8yMENMdmhvdkQ2aTNzbWNUN2h1MFlNTTA3YnJzQ3RpVncxekRtRzEtbk45MVY5WkFYWXhEQzN3LVZoNHF0bmYyUktSSTFBMkt4aWwzUHJkNnJOUld5dEczNTZiWFRuOVE2YjJMT3VURnhDOEZpVEdDbmNKTG5zVl9qU0t2UThBRzlNQVZsVVE?oc=5>

### Intuitive Surgical Shares Slid Even Though Sales Rose
- Summary: Shares fell despite sales growth, indicating market skepticism.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPZ2p1Mk5qUDY3R2FhTTh0YmMwdlFXR21lREdhNDRHZEVmRklTTWpIa2pNN2R5TzFrOUZRTDZTejd3aU8tc0t6ODBtSHlwdi1CZ3QtaldvdWNzVVRkNjd3XzBjWWhpd2c5dWZyanFFazBEMHZYMGIzcDMxaTVwbkttNTZRdkR5eEtUa1BvY1A3anUxdUFHbW9JN3pCV3RkZkdfVnc?oc=5>

## HEADWINDS

### Intuitive Surgical Inc (ISRG) Shares Fall 4.1% -- What GF Score of 95 Tells Investors
- Summary: Intuitive Surgical Inc (ISRG) Shares Fall 4.1% -- What GF Score of 95 Tells Investors
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPT0dRek5QOXhEWnB1d2tQekQxZmU4VVVUTHZDOUNlWUgtTVNBakozZTFBTGZDdVdpU1JuOFhJU1ZDRlJ1U1RVVVpCdWFOU0hyTFVISEMxWUwxUTNUSlh2bEZ4aS13eDE0TV9HS3BOc3RBd2ptZzd4aXJuaGs1dktJSGdHS0hBSUhGTGRveG0yeFZSMzRwTWljZVJOaWxKaUR4QWh0X2Z4ckJvRTVYcmluNFFqQmY4TGEx?oc=5>

## CATALYSTS

### How Investors May Respond To Intuitive Surgical (ISRG) Instrument Price Cuts
- Summary: Investor reactions to ISRG's price cuts could influence stock performance.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOa0hBRTVrU2hCaWljSWhfNTJKSFpybkFNdkcyelZsc2wyQ3BReDZyTHJ2LXdWSzQ1YkdYeFBvbE9NUG9jUWtYMGhkTjhTU05Xd09hSUYyTG9QQlUxVkVQbjdkakd5cGZFZ0tVa1lQUW02ZWVXUlY0N0ZvOFJXaU5DMExuX1dadjJSUHFDMkVTLVVaSXlhVXZfMXRwZW9TLU1oSFIwZG9oTGQ?oc=5>

### Intuitive Surgical (ISRG) Lands 24 Robot Order That Expands Its Newest Surgery Fleet
- Summary: ISRG secured 24 new robot orders, expanding its latest surgery fleet.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPMkFQLWlMTTRfTGtmbkx6SnRHRXdyUGVxSTNkOXRhcXc2LUxoZmNZeXNhc0ZNSkY0Z3dRMkJkeUNkVkFJLUgycXlpaXJrVnZCT0VZeTZDMjhWYncwaEhNU0k0VTd4c21SSGk0Sk14YmtuMUtrd3I4ZXYzV2RrUnpwZXB4TTJCdDdoR21yUUJnckZ2QkwwanVZWWxVYl8tNm8xbXBDeVZlTnpEQThReFkyeUY4dmNiMjF0ZDNqRW8tSWp2SGI5ME1OX0xpdS1HWWNwYjI4djZB0gHbAUFVX3lxTFA2a1BUVTRXY2dnTFdEUnVCZkpqdFpaMTNZN1ZFLVZpNGdNQjRsN3RhXzVOQnpyUWoyeDVYcDZrSEhMRFpYaU5lSmRGblFUWU0zLVhuVnB5NEdIMkUtRmRjR0s2UlZRSVJuMXA5WWYxM0t6N1FCM1NtNUpTU1JtdDZHT240RnEzS1dTXzFlcWV6b2p3NGN6QkZnMHNGUEtNbTVfUjQtU3RXdkk0emR6YnJscWdlc19QLXVvamI2TkpLX2k1NEUwd21MWTRPNnNlRUZUOC1ZTFo5Z3dmVQ?oc=5>

### Short Seller Sees 20% Downside in Intuitive Surgical (ISRG) on 2027 Earnings Reset
- Summary: Short seller projects a 20% downside due to a 2027 earnings reset.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNRFlUc2tCS25DT1BlQkZ3X1dlYTRRdXk2QTRWYmM3YzNLYktHaEVlMlpnbEEyWEhiWS1USm9xal9zbVRyVm5SbUgwQnpXLVFyNE9NRXBSbWFBdzlLdG9kejdoNGxRSUNOZUJ0U0FZU19ybEQ4d0o3NXZUTVN2dWphMW1kbDA1VTl6WEM5Wkk3aHBzNXZzS1JGYnQ4aDByVTJuT1VodDRyWkItU3gyX2ZRbjc0OU9NYXpaU0E?oc=5>

## RISKS

### What Intuitive Surgical (ISRG)'s Instrument Price Cuts Mean For Shareholders
- Summary: Price reductions may erode margins and shareholder value.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOR3BGc1Y0d3BaaWd3NlRnZHBzWXBHN1d6cUJmMkdXenJfdTh6ei0yQ29nU2NkTS1GUUFjald3a3F5ODVodU9rbXI0dXJzNkpmOTNiUDAwSjJpZGVuUk1qNnRrMFpwbk91SEFIQnpaNWs1QjJzREV2TDV3MjJlbEc1Sy1DS0VaYmR5bzhmX1Mza3VTY3l1cjlyb3Fra1IwaXY1QUVnYk50enhxYzZCVDRVQjRtczN6WF9qeU9xWmx0YzdZN3NlZkh6WTZuTktoMUUtdHVPUE5R0gHbAUFVX3lxTE9JQWJ4enIxbXdEMGFPWFk0YTRQSS1wTmJqUnAtakJ3YkFPS1N2WTdXdDU4MGFYZVA4VExrMi1RdkFXM1htcElvRVJYMkRnb2tvNWw2OXdwTktvMFNYWk9IRFdMWXJSc0JTMnJDVGJIc3dXOXVpU1lJTTZYcnB3c0dpSXRJbzBvX3ptQUtCdFMzWUI3N1YtLVYyU0JnN3pLX1hHMkRjRFBaOE9KVnNUU3JNc3hDcGFfWnNXSzM3M2VzWFdNNzYxS2ZZYTR1cko1dUoydWJPUGpLNGdCTQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **50.64** | **8.89** | **30.93** | **21.70** | **142,200,176,640.00 USD** | **-26.33** |
| MDT | 18.10 | 2.42 | 13.07 | 4.50 | 114,533,064,704.00 USD | -1.85 |
| SYK | 31.79 | 4.72 | 16.36 | 7.60 | 110,735,400,960.00 USD | -16.59 |
| BSX | 19.13 | 2.56 | 13.88 | 1.40 | 65,719,119,872.00 USD | -52.01 |

Peers fetched as_of: 2026-12-17; ISRG reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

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
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirgFBVV95cUxPU1JWOTZ1THduX1lfWURFRE9Yc19Hc3dfRG5xWXJXeEdzZjl6N1pkcmpMRE4zTzFqOGhJdkU3azJfdU5XamY4RVl6cm5BTVJ3aHczNk1sUkVRT3hpTFhDQWNNdzA2Vy1vVW80VWhib01pMDlVRTlTMTJ0dlhSS202b1psZk16SDhpRFRDX0JNNEJWYlFMR05KN3o2bVVGSU5ybXpxclc0OWJlc1FPWEE?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNTEtGc2FDdEFpXzg2QU1ialBKZUotazZIRVh1NG54d2FiRDVzcVFtVUNBMU8yMENMdmhvdkQ2aTNzbWNUN2h1MFlNTTA3YnJzQ3RpVncxekRtRzEtbk45MVY5WkFYWXhEQzN3LVZoNHF0bmYyUktSSTFBMkt4aWwzUHJkNnJOUld5dEczNTZiWFRuOVE2YjJMT3VURnhDOEZpVEdDbmNKTG5zVl9qU0t2UThBRzlNQVZsVVE?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPZ2p1Mk5qUDY3R2FhTTh0YmMwdlFXR21lREdhNDRHZEVmRklTTWpIa2pNN2R5TzFrOUZRTDZTejd3aU8tc0t6ODBtSHlwdi1CZ3QtaldvdWNzVVRkNjd3XzBjWWhpd2c5dWZyanFFazBEMHZYMGIzcDMxaTVwbkttNTZRdkR5eEtUa1BvY1A3anUxdUFHbW9JN3pCV3RkZkdfVnc?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPT0dRek5QOXhEWnB1d2tQekQxZmU4VVVUTHZDOUNlWUgtTVNBakozZTFBTGZDdVdpU1JuOFhJU1ZDRlJ1U1RVVVpCdWFOU0hyTFVISEMxWUwxUTNUSlh2bEZ4aS13eDE0TV9HS3BOc3RBd2ptZzd4aXJuaGs1dktJSGdHS0hBSUhGTGRveG0yeFZSMzRwTWljZVJOaWxKaUR4QWh0X2Z4ckJvRTVYcmluNFFqQmY4TGEx?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOa0hBRTVrU2hCaWljSWhfNTJKSFpybkFNdkcyelZsc2wyQ3BReDZyTHJ2LXdWSzQ1YkdYeFBvbE9NUG9jUWtYMGhkTjhTU05Xd09hSUYyTG9QQlUxVkVQbjdkakd5cGZFZ0tVa1lQUW02ZWVXUlY0N0ZvOFJXaU5DMExuX1dadjJSUHFDMkVTLVVaSXlhVXZfMXRwZW9TLU1oSFIwZG9oTGQ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPMkFQLWlMTTRfTGtmbkx6SnRHRXdyUGVxSTNkOXRhcXc2LUxoZmNZeXNhc0ZNSkY0Z3dRMkJkeUNkVkFJLUgycXlpaXJrVnZCT0VZeTZDMjhWYncwaEhNU0k0VTd4c21SSGk0Sk14YmtuMUtrd3I4ZXYzV2RrUnpwZXB4TTJCdDdoR21yUUJnckZ2QkwwanVZWWxVYl8tNm8xbXBDeVZlTnpEQThReFkyeUY4dmNiMjF0ZDNqRW8tSWp2SGI5ME1OX0xpdS1HWWNwYjI4djZB0gHbAUFVX3lxTFA2a1BUVTRXY2dnTFdEUnVCZkpqdFpaMTNZN1ZFLVZpNGdNQjRsN3RhXzVOQnpyUWoyeDVYcDZrSEhMRFpYaU5lSmRGblFUWU0zLVhuVnB5NEdIMkUtRmRjR0s2UlZRSVJuMXA5WWYxM0t6N1FCM1NtNUpTU1JtdDZHT240RnEzS1dTXzFlcWV6b2p3NGN6QkZnMHNGUEtNbTVfUjQtU3RXdkk0emR6YnJscWdlc19QLXVvamI2TkpLX2k1NEUwd21MWTRPNnNlRUZUOC1ZTFo5Z3dmVQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNRFlUc2tCS25DT1BlQkZ3X1dlYTRRdXk2QTRWYmM3YzNLYktHaEVlMlpnbEEyWEhiWS1USm9xal9zbVRyVm5SbUgwQnpXLVFyNE9NRXBSbWFBdzlLdG9kejdoNGxRSUNOZUJ0U0FZU19ybEQ4d0o3NXZUTVN2dWphMW1kbDA1VTl6WEM5Wkk3aHBzNXZzS1JGYnQ4aDByVTJuT1VodDRyWkItU3gyX2ZRbjc0OU9NYXpaU0E?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOR3BGc1Y0d3BaaWd3NlRnZHBzWXBHN1d6cUJmMkdXenJfdTh6ei0yQ29nU2NkTS1GUUFjald3a3F5ODVodU9rbXI0dXJzNkpmOTNiUDAwSjJpZGVuUk1qNnRrMFpwbk91SEFIQnpaNWs1QjJzREV2TDV3MjJlbEc1Sy1DS0VaYmR5bzhmX1Mza3VTY3l1cjlyb3Fra1IwaXY1QUVnYk50enhxYzZCVDRVQjRtczN6WF9qeU9xWmx0YzdZN3NlZkh6WTZuTktoMUUtdHVPUE5R0gHbAUFVX3lxTE9JQWJ4enIxbXdEMGFPWFk0YTRQSS1wTmJqUnAtakJ3YkFPS1N2WTdXdDU4MGFYZVA4VExrMi1RdkFXM1htcElvRVJYMkRnb2tvNWw2OXdwTktvMFNYWk9IRFdMWXJSc0JTMnJDVGJIc3dXOXVpU1lJTTZYcnB3c0dpSXRJbzBvX3ptQUtCdFMzWUI3N1YtLVYyU0JnN3pLX1hHMkRjRFBaOE9KVnNUU3JNc3hDcGFfWnNXSzM3M2VzWFdNNzYxS2ZZYTR1cko1dUoydWJPUGpLNGdCTQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
