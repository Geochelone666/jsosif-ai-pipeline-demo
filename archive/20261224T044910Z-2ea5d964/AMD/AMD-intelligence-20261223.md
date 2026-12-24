# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T04:56:33.799500+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 3, 'ai': 9, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 15 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 17.39%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 487.6200 |
| Return 1D (%) | 2.5187 |
| Return 1W (%) | 7.2989 |
| Return 1M (%) | 7.5332 |
| Return YTD (%) | 127.6896 |
| Return 1Y (%) | 126.9055 |
| Annualized volatility (%) | 78.3469 |
| Beta vs SPY | 3.2679 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.4424 |
| Downside deviation (rf=0, %) | 51.4381 |
| Sortino (rf=0) | 2.1969 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6606 |
| Tracking error vs SPY (%) | 68.9171 |
| P/E (trailing) | 104.19 |
| P/B | 11.69 |
| EV/EBITDA | 71.18 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 27.64 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.91 |
| MA50 | 487.2388 |
| Close vs MA50 (%) | 0.0782 |
| MA200 | 456.6966 |
| Close vs MA200 (%) | 6.7711 |
| RSI (14, Wilder) | 53.1084 |
| MACD (12,26) | 0.4807 |
| MACD signal (9) | -9.7162 |
| MACD histogram | 10.1969 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 487.6200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.5187 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.2989 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.5332 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 127.6896 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 126.9055 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.3469 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.4381 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1969 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6606 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.9171 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2679 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4424 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.6419 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9116 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 104.1923 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.1084 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 10.1969 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.0782 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.7711 -> Clearly above the moving-average trend level.

## TAILWINDS

### Advanced Micro Devices (NASDAQ:AMD) Stock Jumps 2.5% After Analyst Upgrade
- Summary: Advanced Micro Devices (NASDAQ:AMD) Stock Jumps 2.5% After Analyst Upgrade
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOTS03Y2Rqc2hWcExHVjRlTG1SbHFuR0FvUE1sMmdZTEE0RHhxSGxtQnl6TlFsM1BXTldnVUVoSzJoSDRpYmhiOTdab3M1ZVVsMnhhekd1X04tWVFyZWNQSG5RQ0ZNVHBsQXFkcEk5ZUE2cHpfYl9VRXVqY1ZWZzFxVWl6NmVyMWVLWTJWLUZQaVFoNmM3c3J6bXVhYWlnQkMxRVRMaUU0QmY4dkpBQ0s5RjlnaEZRS3VUUHVfRFlKdDJwNTZZaS1wRWRR?oc=5>

### AMD Could Win Big Even if It Never Becomes the Next Nvidia
- Summary: Positive outlook on AMD’s future growth potential.
- Date: 2026-12-23 | Impact: high | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPa25EbnRkaVJBTFBZQ3BwWG9rQUlzWk5ta0N1aE1najN5Z21ySEJLOVB5WmdSQmpicklwRGFDelVsMXdWS2pYQlN0YkhrRmxZcl9NVkdaUnJoZFpuSDBIUU4tQ3JLa1E5cE13cjRIV3VYWnRuSVBFanZVZnpZbndFTzVEZFpWbkk0eU1QSkdnQVk?oc=5>

### Applied Materials vs. Advanced Micro Devices: AMD Could Deliver Explosive AI Growth in 2027. But Is Applied Materials the Smarter Buy?
- Summary: Highlights potential AI growth for AMD by 2027.
- Date: 2026-12-22 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPRHBwbVBzelNRd2hQLWRoX2kwN3pBWFYtdUt1empWZUR4Mjl6SUsybG9lR3FQcjU4ajVNbjBsMFQ4RlczY19rb0VhYlJzOUQybDBWeFc1WnYtdEd6b09OX2l5QThEeFpjcEVrSF9YUmpVWlFaY0JaQmlwcWdSbUFiakFyU2tXWWxYVFh2czhSQ2tqMGVLYzBlX0N1cGZzMEZr?oc=5>

## HEADWINDS

### AMD Stock Falls — What's at Stake as AI Chip Export Bill Reaches Trump's Desk?
- Summary: AMD Stock Falls — What's at Stake as AI Chip Export Bill Reaches Trump's Desk?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNSkx1N2dIVV95Y0VfWGZMSnB2eEE0bzROQlFWN3Nyak9acUhYUE5QclhpTld1SXp4d003NWNzcDFkSFZXamt2UE9nd29EUUZtcTVxUTlfVnZHakN0MGFESnRqeXhNWUNEQjE0b29zVFRKU0puWm5hcGFFMHdjYnByMTJtZGtISkRURlY0LVRub1kxQl9NT1NZRnRmWTNTNnVtQjRDZ1VZVnAza1dkbFRmM0lYZUlySmkwc3I2UkxKdUczd1NN?oc=5>

### AMD Stock Slides 5% Premarket After the House Passes S.6088 China Chip Curbs, 331-0
- Summary: AMD Stock Slides 5% Premarket After the House Passes S.6088 China Chip Curbs, 331-0
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMicEFVX3lxTFA0OWhkamdwaUNNZDM5NXlpMTloUENHay00MkN4MkMySFJPM3pmd3ZjbUNlODZKT0w5SzB5MVVMZ2pBbllYOGY4TzRRZC1qeHlqbjljYXV5ZkpPTk5sZC1NQk8wRjVPMmRTTzFYbnU5dHU?oc=5>

### Advanced Micro Devices(AMD) Stock Price Today | Quotes & News
- Summary: Current AMD price reflects recent decline, showing market sentiment.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMimwJBVV95cUxQaGl3V2pLX01DdERVQUlwUW80QmcxR0JMZFZBQW9Dcm53VDR6RXhfLXVPbGRhbkY0UEFXYzJMSDlRRHF1cjBrUzZITnctUDFqNkFhMFpuV3pLUE5nR0hSOEZkdENXV0czVDZTT25zQlVGN3pYMkZGcFhSVmNWcmt3QjZCbHdBcjVNT1pYQWxrMmxrOTAxUjh6eVUzdUlnMUdSdmFkbm9lbjJ5Tkw1aWVfeVpleGdlaGxqV2VSZ0E4Y3MzYnVYdERnS2xXTm1YeGlzZ092QzJVbVhpOTYzbnR1NEpwbS00LXdUX0s2Yll1aTY0UXBmWTFFN1c2TWlrTDJ6VnBqamJLOUxpVFJuM2hqalRrYUM0ZExUU3NV?oc=5>

### Advanced Micro Devices declines 7% as tech stocks lose ground (AMD)
- Summary: AMD shares fell 7% amid broader tech sell‑off, reflecting market volatility.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVgtWXp1RjFUWVpvVGhlUG1VUW9jMXF0ZnVVeWVuXzQ4Ujh0bkVUVWxnaHZxY1N3UUFuNkZwc0QxMFNsQk5XMnJ3bl9rVGRteGRXdTktZ3Nuc0RuSUZYdWhNWEM2bkRTbGxDR0dGeW5oczhaTjY4a1E4R2syU0trSGxwZlBjOEFPbUlSRGNQRUc4bXZyMWFjNW05NUx2OEE?oc=5>

### Advanced Micro Devices (AMD) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: AMD stock dropped more than the market, indicating sector‑specific weakness.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTVcwWGZNZC1OSnhaSEdEaWxEYUMxU1ZlTFZCcHdfMHVmN2pTVWhNQzVCdG4xQkM2VDdJdGtHd2otQm80STNvTnEyNVpSSXJEVGhSRUNCYzhzQl94MTVXLVg5YnpjRzVHeTlINzZjOFloLUhjTmFfMFZ4amY0M1FJd2dMUWgtNnZ1by1N?oc=5>

## CATALYSTS

### SA analyst upgrades/downgrades: ORCL, AMD, GAP, BIIB (AMD)
- Summary: Analyst rating change for AMD.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQYUR0VjJxRkk1LTRCQnhHU3B5Ymt2Q19xRlBIVFcyU3NibVZvN2VPVWQwSDFUR3R6WEMzU2RiMkgzcl9UMHpXVFU4Sk9udnJjbzhRbW1LZmFDcFNkdC1jbnVCZVZZdUlMU0xEVlpLdmxBWko1YnlPTXlVM1daTTdXTkhuamttOUo1OVRaNzl3?oc=5>

### Why Advanced Micro Devices Stock Is Up Today
- Summary: Positive price movement indicates investor optimism.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5>

### What Is Going on With AMD Stock on Monday?
- Summary: Market volatility observed on Monday affecting AMD's stock price.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5>

## RISKS

### AMD: The CPU Business Is Changing (NASDAQ:AMD)
- Summary: Business shift in CPU segment may impact AMD's competitive position.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQdGNBRlBIRzNMdS0xSkF5QUk3Nk1kd1Z5YkpQRU1Vc0drcU5oWGxlNUlrVHdVMzQ4cTVqYXprTzRFTVlqXzVwS19TMlhaMlA2b2lzNDJ4OGNOamtCcFBsQjVBMklxWnUzSnk1VXZKZGFWRmY4dDZ5SEVPSWRaZS10Yko5Y21OYUNyTWtGTUd5Wk9xUQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **104.19** | **11.69** | **71.18** | **44.70** | **807,043,072,000.00 USD** | **126.91** |
| NVDA | 15.86 | 12.71 | 13.73 | 103.20 | 3,379,439,861,760.00 USD | -25.29 |
| INTC | N/A | 2.68 | 16.78 | 20.90 | 308,269,973,504.00 USD | 59.56 |
| AVGO | 42.93 | 17.00 | 30.38 | 96.70 | 1,911,916,199,936.00 USD | 15.25 |

Peers fetched as_of: 2026-12-23; AMD reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiygFBVV95cUxOTS03Y2Rqc2hWcExHVjRlTG1SbHFuR0FvUE1sMmdZTEE0RHhxSGxtQnl6TlFsM1BXTldnVUVoSzJoSDRpYmhiOTdab3M1ZVVsMnhhekd1X04tWVFyZWNQSG5RQ0ZNVHBsQXFkcEk5ZUE2cHpfYl9VRXVqY1ZWZzFxVWl6NmVyMWVLWTJWLUZQaVFoNmM3c3J6bXVhYWlnQkMxRVRMaUU0QmY4dkpBQ0s5RjlnaEZRS3VUUHVfRFlKdDJwNTZZaS1wRWRR?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPa25EbnRkaVJBTFBZQ3BwWG9rQUlzWk5ta0N1aE1najN5Z21ySEJLOVB5WmdSQmpicklwRGFDelVsMXdWS2pYQlN0YkhrRmxZcl9NVkdaUnJoZFpuSDBIUU4tQ3JLa1E5cE13cjRIV3VYWnRuSVBFanZVZnpZbndFTzVEZFpWbkk0eU1QSkdnQVk?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPRHBwbVBzelNRd2hQLWRoX2kwN3pBWFYtdUt1empWZUR4Mjl6SUsybG9lR3FQcjU4ajVNbjBsMFQ4RlczY19rb0VhYlJzOUQybDBWeFc1WnYtdEd6b09OX2l5QThEeFpjcEVrSF9YUmpVWlFaY0JaQmlwcWdSbUFiakFyU2tXWWxYVFh2czhSQ2tqMGVLYzBlX0N1cGZzMEZr?oc=5
- https://news.google.com/rss/articles/CBMikAJBVV95cUxPM1JsZTBzRXpBUW0xaXREakRjWGR6S01xYXU5cmdTUHo2V1dWODQ4TUFHRWxIUjRNNncwbnNvNWJVREg0NjI5blBqdnk2bnVMeXRSV0pFYkliOThJMHF3OEtyMlZ6cWhleFpqZEdtd0JiNFJNTjhuWW16N3c1LWRzMkJLeXd3WE9ST3Z2SWdwdm9ad1RqcEVrbEJESnQ0aHduYTZEWHRUSjZLSF9pNDNUX2hrbUJna0hrVl9JMl83WEpGbGZsVmhDdEZtMjV2d3hiZk83NGo2VWttaDlQNFRQeTh0ODVIUWJwYVVHalVTWmlJMFNiZ2R4cG5CYm51Ny0tVzVReHJkXzlvOVhYS3Q3MA?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNSkx1N2dIVV95Y0VfWGZMSnB2eEE0bzROQlFWN3Nyak9acUhYUE5QclhpTld1SXp4d003NWNzcDFkSFZXamt2UE9nd29EUUZtcTVxUTlfVnZHakN0MGFESnRqeXhNWUNEQjE0b29zVFRKU0puWm5hcGFFMHdjYnByMTJtZGtISkRURlY0LVRub1kxQl9NT1NZRnRmWTNTNnVtQjRDZ1VZVnAza1dkbFRmM0lYZUlySmkwc3I2UkxKdUczd1NN?oc=5
- https://news.google.com/rss/articles/CBMicEFVX3lxTFA0OWhkamdwaUNNZDM5NXlpMTloUENHay00MkN4MkMySFJPM3pmd3ZjbUNlODZKT0w5SzB5MVVMZ2pBbllYOGY4TzRRZC1qeHlqbjljYXV5ZkpPTk5sZC1NQk8wRjVPMmRTTzFYbnU5dHU?oc=5
- https://news.google.com/rss/articles/CBMimwJBVV95cUxQaGl3V2pLX01DdERVQUlwUW80QmcxR0JMZFZBQW9Dcm53VDR6RXhfLXVPbGRhbkY0UEFXYzJMSDlRRHF1cjBrUzZITnctUDFqNkFhMFpuV3pLUE5nR0hSOEZkdENXV0czVDZTT25zQlVGN3pYMkZGcFhSVmNWcmt3QjZCbHdBcjVNT1pYQWxrMmxrOTAxUjh6eVUzdUlnMUdSdmFkbm9lbjJ5Tkw1aWVfeVpleGdlaGxqV2VSZ0E4Y3MzYnVYdERnS2xXTm1YeGlzZ092QzJVbVhpOTYzbnR1NEpwbS00LXdUX0s2Yll1aTY0UXBmWTFFN1c2TWlrTDJ6VnBqamJLOUxpVFJuM2hqalRrYUM0ZExUU3NV?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVgtWXp1RjFUWVpvVGhlUG1VUW9jMXF0ZnVVeWVuXzQ4Ujh0bkVUVWxnaHZxY1N3UUFuNkZwc0QxMFNsQk5XMnJ3bl9rVGRteGRXdTktZ3Nuc0RuSUZYdWhNWEM2bkRTbGxDR0dGeW5oczhaTjY4a1E4R2syU0trSGxwZlBjOEFPbUlSRGNQRUc4bXZyMWFjNW05NUx2OEE?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTVcwWGZNZC1OSnhaSEdEaWxEYUMxU1ZlTFZCcHdfMHVmN2pTVWhNQzVCdG4xQkM2VDdJdGtHd2otQm80STNvTnEyNVpSSXJEVGhSRUNCYzhzQl94MTVXLVg5YnpjRzVHeTlINzZjOFloLUhjTmFfMFZ4amY0M1FJd2dMUWgtNnZ1by1N?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQYUR0VjJxRkk1LTRCQnhHU3B5Ymt2Q19xRlBIVFcyU3NibVZvN2VPVWQwSDFUR3R6WEMzU2RiMkgzcl9UMHpXVFU4Sk9udnJjbzhRbW1LZmFDcFNkdC1jbnVCZVZZdUlMU0xEVlpLdmxBWko1YnlPTXlVM1daTTdXTkhuamttOUo1OVRaNzl3?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQdGNBRlBIRzNMdS0xSkF5QUk3Nk1kd1Z5YkpQRU1Vc0drcU5oWGxlNUlrVHdVMzQ4cTVqYXprTzRFTVlqXzVwS19TMlhaMlA2b2lzNDJ4OGNOamtCcFBsQjVBMklxWnUzSnk1VXZKZGFWRmY4dDZ5SEVPSWRaZS10Yko5Y21OYUNyTWtGTUd5Wk9xUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
