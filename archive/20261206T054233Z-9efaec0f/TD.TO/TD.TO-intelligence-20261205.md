# TD.TO Intelligence Report

- ticker: **TD.TO**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/TD.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TD.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:46:46.985158+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 1, 'ai': 6, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/TD.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 7 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 160.1900 |
| Return 1D (%) | -0.1869 |
| Return 1W (%) | -3.6335 |
| Return 1M (%) | -10.4734 |
| Return YTD (%) | 27.5681 |
| Return 1Y (%) | 37.4154 |
| Annualized volatility (%) | 18.6202 |
| Beta vs SPY | 0.6897 |
| Max drawdown (%) | -10.4734 |
| Sharpe (rf=0) | 1.8080 |
| Downside deviation (rf=0, %) | 13.2814 |
| Sortino (rf=0) | 2.5348 |
| Historical VaR 95% (1D, %) | 2.0076 |
| Historical ES 95% (1D, %) | 2.9076 |
| Correlation vs SPY | 0.5580 |
| Tracking error vs SPY (%) | 16.2640 |
| P/E (trailing) | 16.12 |
| P/B | 2.13 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 8.10 |
| Forward P/E (estimate) | 12.90 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 36.18 |
| Return on equity (%) | 13.53 |
| Free cash flow yield (%) | N/A |
| MA50 | 169.7486 |
| Close vs MA50 (%) | -5.6310 |
| MA200 | 156.9765 |
| Close vs MA200 (%) | 2.0471 |
| RSI (14, Wilder) | 34.7273 |
| MACD (12,26) | -2.5782 |
| MACD signal (9) | -1.8361 |
| MACD histogram | -0.7420 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TD.TO': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 160.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1869 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.6335 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.4734 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 27.5681 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 37.4154 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.6202 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.2814 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.5348 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0076 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5580 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 16.2640 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.6897 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -10.4734 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.8080 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.9035 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 36.1800 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 13.5270 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.1157 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.7273 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.7420 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.6310 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.0471 -> Slightly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### TD BANK GROUP DECLARES DIVIDENDS
- Summary: TD BANK GROUP DECLARES DIVIDENDS
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNcVd3RXBndFczTGF0bGVBYlFPNFl3THVZenk0RHhxc0NDd3hSaHBlckswS2ZjWGFrajI0VjdQam1uVVp6MHhWbFpUM21zTERGRF9kbjJLZllRMll1clVTMHd5N2hnUTllMzMtSUhmUjRyT1I2R3NFZUprUzYtVXR3bkRLUWU1VWpL?oc=5>

### The C$10B buyback budget cap stays put as Toronto-Dominion Bank (TD) gets approval to raise its share limit.
- Summary: TD secures approval to increase its buyback limit, maintaining a C$10B cap, signaling confidence in share repurchase plans.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOSVdWcVpuTUZfN1RkT0J2TUd1NXExMEt4c0lWMG1Bd0oxc3hKSFowVzJ0Vll1QnE2OVotVDViLXF5NnpEZ2NuV1VmY1J5Z1VSUlY2UXkzcXBMM1NUUG93YUM4NUU1enc3aUdQbWtITDAyRl96aVFKWTRRS2dwR2JKM1pHbHQ0MVpjWWVFdkRuNy1xaEVXQWRkUHBfbW9Nc2pSMmY2RHRyN0lnSVJNX0hNbUpmNUNSUQ?oc=5>

### Why Is Toronto Dominion Bank (TSX:TD) Raising Guidance After An Earnings Miss?
- Summary: TD raises guidance following earnings miss, signaling improved outlook.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPdUxBNlpJT016S21EeE1OLV9TZEJ5ak1Xcno1QTh6QU1YNXNQdHdfN2VoYUg2c2hORURfWGVEVURvTlkzci1ZdjJpcXhMdVRMSGVEU2JwT0RacDJFYXlYUXFITHR3aWhVRGxNb2F1aVRXV3pSMEhDV0ZXS3Z4VERzM0Vtc3BweG5maWtOVGdUQklUZGJrY1FkTTN3?oc=5>

### TD shares fall as higher loan provisions weigh on fourth-quarter earnings
- Summary: Higher loan provisions drag Q4 earnings, causing share decline.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOU3haRmxMTHFOZUhoX0diN2lpRnpCWUUtc0lRZTNscW4wYzhPQWpBTTRUSy1OZEw4ZmMtYWtNdVdtWDdQdVZUdlMteUp2cDNRU29QOUJWcndTS1RKdUhlemc0WWhmcndQSlZDVXhiMnh6ZE8xaHZjZmJfb0hEUkhaRkU1clAxM210X09udWZpZm9QT2Ytc1E?oc=5>

### The Toronto-Dominion Bank Amends its TSX Normal Course Issuer Bid
- Summary: TD amends issuer bid, a neutral corporate action.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOdXRBU3g3VGVEN2YzN25TLTYzMWthd3J2SC05aGkxX2FNMnU2RUdyRVUxWnZ0T2FFWnNnMm9MR2VwRWJEbUtDTWRPTUhITHp1WWtpZEFRSjlVQVMtUmlESU8zOGY5eWE3QldGcEVfXzk5TW9EeElBTG9kYk9DS3RTSmF1SmhXeGZnYmtLQmpGUVZVRmZ6VkszVi1xdlhsZFhiSHNF?oc=5>

### Why Did Toronto Dominion Bank (TSX:TD) Raise Its Share Repurchase Limit?
- Summary: TD increases share repurchase limit, boosting buyback capacity.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNUjJ5R2RkcENCaUVkNm1KTmM5cEROYTl3SWlaRVhwUFlQa0doSG1mR1JmR3hZV2MtTG1Cd2ZOZ2RTTFZyd09vMVNuSTNuUldwM1NvNHk4YmJUNHhvRVpCUWZCUlJDNW9rOFJMQ0VtZDE5UU1kclNHQm1WbllUWnJqUFd3QmRQRnduVVpianJWWXpaSnBEYnJkbDd4Z0FHRUxWTFR4aEp1YmxJcjRPUmlCejdFUjFMSURjRTU2N05qMXU0TDZaejFOMWZwUjNmWUJ0YVlOZl9n0gHbAUFVX3lxTE1QTGZuX1NpYmZINF9OZXdueWtUZlhYekNteGdWUld1Mk1pQ1d4bjhXSG5JaFZDWlYwQWhsejcyd0xsVWpiSENrNUFMUjlRbEpJVjNKZDZPZkpEc01iY3l6QmVhVGZEaTFqdG16bzVhX1pQd01YX0QwWDJFbElEU3pSTS1uYVpuRlRLdFJuN0w5RjZMZXVQSEFKb2prYzRReHpzUll5WWdYWG9sOEhacVEweXNoc0hwdkxnek4yM0JhdXNqeGFuQXpaVkRVOGZDMktRTzV1Y0FNcnI5VQ?oc=5>

## RISKS

### Earnings Flash (TD.TO) The Toronto-Dominion Bank Posts Q4 Adjusted EPS CA$2.44 vs. FactSet Est of CA$2.49
- Summary: Q4 adjusted EPS below estimates.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQSUNVNmhHOTRqNlQteTRDUlB1RUQwWDk4cGh5dkU0T2pwbThDTUZSZ1NXWWdMSTY1ZHBFX1R0Z0lhQ3kzRkZtTFpySWIzLU40RE9IendrNVpKVjJCVWFoRzJkZTU2OXdWTU5CMy1TaEVpSmZxSjkyOU1iUm1Wb0I4ZC1kX0lkSmJZZER5RWJpN1V1VFc2UmhXMExKQ0NkUTlvcW04VnBzOXlPZ21aRV9HT1RfSnk0VGtSYUJqWWh3S3RZeHB6VkZBbk9STWpMTFF1Y2trN2xRTGdWTU5pWWFDc0VjMW8?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TD.TO** | **16.12** | **2.13** | **N/A** | **8.10** | **260,021,108,736.00 CAD** | **37.42** |
| RY.TO | 16.99 | 2.79 | N/A | 7.00 | 370,773,983,232.00 CAD | 23.46 |
| BMO.TO | 18.00 | 1.86 | N/A | 4.30 | 157,777,494,016.00 CAD | 33.33 |
| BNS.TO | 14.64 | 1.66 | N/A | 6.30 | 144,233,070,592.00 CAD | 26.18 |

Peers fetched as_of: 2026-12-05; TD.TO reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-03
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNcVd3RXBndFczTGF0bGVBYlFPNFl3THVZenk0RHhxc0NDd3hSaHBlckswS2ZjWGFrajI0VjdQam1uVVp6MHhWbFpUM21zTERGRF9kbjJLZllRMll1clVTMHd5N2hnUTllMzMtSUhmUjRyT1I2R3NFZUprUzYtVXR3bkRLUWU1VWpL?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOSVdWcVpuTUZfN1RkT0J2TUd1NXExMEt4c0lWMG1Bd0oxc3hKSFowVzJ0Vll1QnE2OVotVDViLXF5NnpEZ2NuV1VmY1J5Z1VSUlY2UXkzcXBMM1NUUG93YUM4NUU1enc3aUdQbWtITDAyRl96aVFKWTRRS2dwR2JKM1pHbHQ0MVpjWWVFdkRuNy1xaEVXQWRkUHBfbW9Nc2pSMmY2RHRyN0lnSVJNX0hNbUpmNUNSUQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPdUxBNlpJT016S21EeE1OLV9TZEJ5ak1Xcno1QTh6QU1YNXNQdHdfN2VoYUg2c2hORURfWGVEVURvTlkzci1ZdjJpcXhMdVRMSGVEU2JwT0RacDJFYXlYUXFITHR3aWhVRGxNb2F1aVRXV3pSMEhDV0ZXS3Z4VERzM0Vtc3BweG5maWtOVGdUQklUZGJrY1FkTTN3?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOU3haRmxMTHFOZUhoX0diN2lpRnpCWUUtc0lRZTNscW4wYzhPQWpBTTRUSy1OZEw4ZmMtYWtNdVdtWDdQdVZUdlMteUp2cDNRU29QOUJWcndTS1RKdUhlemc0WWhmcndQSlZDVXhiMnh6ZE8xaHZjZmJfb0hEUkhaRkU1clAxM210X09udWZpZm9QT2Ytc1E?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOdXRBU3g3VGVEN2YzN25TLTYzMWthd3J2SC05aGkxX2FNMnU2RUdyRVUxWnZ0T2FFWnNnMm9MR2VwRWJEbUtDTWRPTUhITHp1WWtpZEFRSjlVQVMtUmlESU8zOGY5eWE3QldGcEVfXzk5TW9EeElBTG9kYk9DS3RTSmF1SmhXeGZnYmtLQmpGUVZVRmZ6VkszVi1xdlhsZFhiSHNF?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNUjJ5R2RkcENCaUVkNm1KTmM5cEROYTl3SWlaRVhwUFlQa0doSG1mR1JmR3hZV2MtTG1Cd2ZOZ2RTTFZyd09vMVNuSTNuUldwM1NvNHk4YmJUNHhvRVpCUWZCUlJDNW9rOFJMQ0VtZDE5UU1kclNHQm1WbllUWnJqUFd3QmRQRnduVVpianJWWXpaSnBEYnJkbDd4Z0FHRUxWTFR4aEp1YmxJcjRPUmlCejdFUjFMSURjRTU2N05qMXU0TDZaejFOMWZwUjNmWUJ0YVlOZl9n0gHbAUFVX3lxTE1QTGZuX1NpYmZINF9OZXdueWtUZlhYekNteGdWUld1Mk1pQ1d4bjhXSG5JaFZDWlYwQWhsejcyd0xsVWpiSENrNUFMUjlRbEpJVjNKZDZPZkpEc01iY3l6QmVhVGZEaTFqdG16bzVhX1pQd01YX0QwWDJFbElEU3pSTS1uYVpuRlRLdFJuN0w5RjZMZXVQSEFKb2prYzRReHpzUll5WWdYWG9sOEhacVEweXNoc0hwdkxnek4yM0JhdXNqeGFuQXpaVkRVOGZDMktRTzV1Y0FNcnI5VQ?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQSUNVNmhHOTRqNlQteTRDUlB1RUQwWDk4cGh5dkU0T2pwbThDTUZSZ1NXWWdMSTY1ZHBFX1R0Z0lhQ3kzRkZtTFpySWIzLU40RE9IendrNVpKVjJCVWFoRzJkZTU2OXdWTU5CMy1TaEVpSmZxSjkyOU1iUm1Wb0I4ZC1kX0lkSmJZZER5RWJpN1V1VFc2UmhXMExKQ0NkUTlvcW04VnBzOXlPZ21aRV9HT1RfSnk0VGtSYUJqWWh3S3RZeHB6VkZBbk9STWpMTFF1Y2trN2xRTGdWTU5pWWFDc0VjMW8?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
