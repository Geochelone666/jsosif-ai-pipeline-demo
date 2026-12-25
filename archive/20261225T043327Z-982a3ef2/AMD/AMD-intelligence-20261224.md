# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:52:12.188734+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 12, 'unknown': 1, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 16.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 481.1000 |
| Return 1D (%) | -1.3371 |
| Return 1W (%) | -5.1422 |
| Return 1M (%) | 16.4130 |
| Return YTD (%) | 124.6451 |
| Return 1Y (%) | 123.7258 |
| Annualized volatility (%) | 78.3664 |
| Beta vs SPY | 3.2569 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.4240 |
| Downside deviation (rf=0, %) | 51.4556 |
| Sortino (rf=0) | 2.1688 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6589 |
| Tracking error vs SPY (%) | 68.9605 |
| P/E (trailing) | 102.80 |
| P/B | 11.54 |
| EV/EBITDA | 70.22 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 27.33 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.92 |
| MA50 | 485.4444 |
| Close vs MA50 (%) | -0.8949 |
| MA200 | 458.0780 |
| Close vs MA200 (%) | 5.0258 |
| RSI (14, Wilder) | 51.9705 |
| MACD (12,26) | 1.4101 |
| MACD signal (9) | -7.4910 |
| MACD histogram | 8.9011 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 481.1000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3371 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.1422 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 16.4130 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 124.6451 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 123.7258 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.3664 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.4556 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.1688 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6589 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.9605 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2569 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4240 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 27.3257 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9240 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 102.7991 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.9705 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 8.9011 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.8949 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.0258 -> Clearly above the moving-average trend level.

## TAILWINDS

### OpenAI Has Bypassed “Most of Nvidia’s Software Moat,” per SemiAnalysis. That’s Great News for AMD
- Summary: OpenAI’s software advantage may boost AMD’s AI market position.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQRzh0ZGxZOUREY25KS1lCS0Y3ZWdNdzNSSC1rZHl1dUJLNHI3WlAzZ2RyeVpBSFZRc29qZDFueFhQVzN3RC1QRDRrdlAxVTZtWE1ZdjM2cWw4OWlGX1lQSW1memhDLWNGcWx3Y0NObUh0VmlyN3F0QXpUd25JdGFFU0dqRWdQRkhXdzVpblEwZkZTbFhBTXF6UXNOcERXWXF3ZHY0SWdfV1hham9PZWZqNW1tMGU4WDhU?oc=5>

### Wall Street Expects AMD Stock to Jump 33% by the End of 2027. Can It Deliver?
- Summary: Analysts predict a 33% rise in AMD shares by 2027, citing strong growth prospects.
- Date: 2026-12-24 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOczJwazFldWZBcWlwYlIwQk9HVWhKcmRfcEtBcEpySGR6VlpOazhkcWpHVUxic2RNM0FNd3RtV1pLNnBucHBsUTJ5VjlMSUpQLTFXVC1sQU9OamQ4ZFhkMDBTVUVYN2p0SVJUVTB6MUR0UkV0QUEwTE55emduLXZBcjlZajU5VGlSQUlYRDNNOTk1YXFiaGRaRzM0TnhvNHprLV9iZkl2Y29oakMxS2oyWVd1T0dOQkc5?oc=5>

## HEADWINDS

### AMD Stock Falls — What's at Stake as AI Chip Export Bill Reaches Trump's Desk?
- Summary: AMD Stock Falls — What's at Stake as AI Chip Export Bill Reaches Trump's Desk?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNSkx1N2dIVV95Y0VfWGZMSnB2eEE0bzROQlFWN3Nyak9acUhYUE5QclhpTld1SXp4d003NWNzcDFkSFZXamt2UE9nd29EUUZtcTVxUTlfVnZHakN0MGFESnRqeXhNWUNEQjE0b29zVFRKU0puWm5hcGFFMHdjYnByMTJtZGtISkRURlY0LVRub1kxQl9NT1NZRnRmWTNTNnVtQjRDZ1VZVnAza1dkbFRmM0lYZUlySmkwc3I2UkxKdUczd1NN?oc=5>

### AMD Stock And 2 AI Chip Names Facing Tariff And Supply Pressure
- Summary: AMD Stock And 2 AI Chip Names Facing Tariff And Supply Pressure
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeHNzNGNrYVVPREVEUHF5UjNhN1dVbWxYOS0wVGtJSlI0VWhtWEZDVTBadll0WmJTRU52OWs0UGNMaGlCLTJWelQ0c25SVmxHQng1UHVuNnVEeDg4WmZjMDl5dF9FZWlVcW45aXFZNnI5OWJBelptWk5Ic1lmdTl4eWE4OHhWWVBZWjY4?oc=5>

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

### What Is Going on With AMD Stock on Monday?
- Summary: Market volatility observed on Monday affecting AMD's stock price.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5>

### Stock Market: Micron, Advanced Micro Devices Among Top IBD 50 Performers In 2026
- Summary: AMD ranked among top performers in 2026 IBD 50 list.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQTXQxWG5OWUpGaWNpcDlGazZmNlZTNW1NbEloa1JBWEdreHNKT1hrMXJZUjhGNFhWMUZERGRTZndYczQ0VUhWbGtZQVhORDVxSjNiMjVLWVh2VFczdkZCMTBDNkF3SG40dWQ2QzdRNmJZb3lnOEZHQU9XOHZQYjBxX3Nod2VuNHNqN3g0UVpLTUFtQQ?oc=5>

### Jim Cramer splits Nvidia and AMD stocks with blunt CEO warning
- Summary: Cramer recommends selling AMD shares amid CEO concerns.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPemxEMzhxRDFZZGZDbVNQdXZOYmZMSUxZeGFodEo3UEprWEFmZDFxQ2dXVkZmU2xKUUtKLUhLVGl5d2psT092VHFkRGpXNnhSazFKUVNMM1E3bmJhRDVSUkl2U3AtTTFvVWZMdHJtTVhtekpDSWExbFVZaThXSjJYdTliWmsyV3VYZGVTbHRHN2thODhP?oc=5>

### Advanced Micro Devices (NASDAQ:AMD) Stock Falls 1.7% - Time to Sell?
- Summary: AMD shares dropped 1.7%, prompting sell advice.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNZHNEX2s4cGZZTmo4V1QxcWM5Wm5ocmVVSUZ4MlFKajFMdU1WLTBfWmpkSXIzR2pweWpyWWhFMEs0djZlOUpha3FfSk96aVF4bWJDcE82dWlucGhlX0tfa2RUNWktdWdWTUxOb3RMUXVxcmZ5ZmNVS1hFNnZWdk1kQlJzbVFWUXFXaEJXMVdSMEtVb0tNbTQyRnlXNm9qaG9jVlV4a09IVmlNNzdOcUgxcGlId1lIVVRrUGozNTRB?oc=5>

### AMD CEO Lisa Su Sold 40,000 Shares at About $411 This Month. Now the Stock Trades Near $490 and Is Up 129% This Year
- Summary: CEO share sale may signal insider confidence.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxQTFZ2TFJuckxCUlg3eUtDM29DSmk4R1FadkNDaXRvMjVna3VjSDN1Z1JvSWg2T2NWSW1qbmNHaExRWGU0Y2dqSGFGeHdEcUk2eEpYcmlkS25zTmhzSGdScFV5UnpSSWxrTlpna2dMVFBMT0taUWdDVDl6al9oa0ZGc18xZnBlSnpodWFqSkM5OG82anpPbHQ1aEFxTC1sN20wZUltNklUSXpZSG5vRUFHM2FiZ0NaajZKcWJYZjdfSzBfaVlwaFdETENyYUl3azFDcGlKWlJhbDhubEEwYU0zNWhZc0hwWmZDRUZn?oc=5>

### Advanced Micro Devices (AMD) Gets A New AI Software Edge With GPT Ada
- Summary: AMD releases GPT Ada, enhancing AI software capabilities and positioning it for growth in AI workloads.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNc0Z5MkxqMGpiYlYxdFV5c2VEcXRlamh5MmNQeFIxbm5lem9fWkVEMVpVdkhpWXlEQlZnc0p3MzNyTGRsQS0xTGtKRVZZZFh3Vkpxdy1ZM0x5QmhxbUJjc1NjQ2pVNGVpUVctOUxDelVMamhVWVBNYVVsS1VTbEZNQ0MyLTR6Wmc?oc=5>

## RISKS

### AMD: The CPU Business Is Changing (NASDAQ:AMD)
- Summary: Business shift in CPU segment may impact AMD's competitive position.
- Date: 2026-12-23 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQdGNBRlBIRzNMdS0xSkF5QUk3Nk1kd1Z5YkpQRU1Vc0drcU5oWGxlNUlrVHdVMzQ4cTVqYXprTzRFTVlqXzVwS19TMlhaMlA2b2lzNDJ4OGNOamtCcFBsQjVBMklxWnUzSnk1VXZKZGFWRmY4dDZ5SEVPSWRaZS10Yko5Y21OYUNyTWtGTUd5Wk9xUQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **102.80** | **11.54** | **70.22** | **44.70** | **796,252,045,312.00 USD** | **123.73** |
| NVDA | 15.23 | 12.80 | 13.84 | 103.20 | 3,403,919,917,056.00 USD | -24.51 |
| INTC | N/A | 2.64 | 16.52 | 20.90 | 303,327,051,776.00 USD | 57.83 |
| AVGO | 42.79 | 16.94 | 30.28 | 96.70 | 1,905,840,619,520.00 USD | 14.59 |

Peers fetched as_of: 2026-12-24; AMD reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQRzh0ZGxZOUREY25KS1lCS0Y3ZWdNdzNSSC1rZHl1dUJLNHI3WlAzZ2RyeVpBSFZRc29qZDFueFhQVzN3RC1QRDRrdlAxVTZtWE1ZdjM2cWw4OWlGX1lQSW1memhDLWNGcWx3Y0NObUh0VmlyN3F0QXpUd25JdGFFU0dqRWdQRkhXdzVpblEwZkZTbFhBTXF6UXNOcERXWXF3ZHY0SWdfV1hham9PZWZqNW1tMGU4WDhU?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOczJwazFldWZBcWlwYlIwQk9HVWhKcmRfcEtBcEpySGR6VlpOazhkcWpHVUxic2RNM0FNd3RtV1pLNnBucHBsUTJ5VjlMSUpQLTFXVC1sQU9OamQ4ZFhkMDBTVUVYN2p0SVJUVTB6MUR0UkV0QUEwTE55emduLXZBcjlZajU5VGlSQUlYRDNNOTk1YXFiaGRaRzM0TnhvNHprLV9iZkl2Y29oakMxS2oyWVd1T0dOQkc5?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNSkx1N2dIVV95Y0VfWGZMSnB2eEE0bzROQlFWN3Nyak9acUhYUE5QclhpTld1SXp4d003NWNzcDFkSFZXamt2UE9nd29EUUZtcTVxUTlfVnZHakN0MGFESnRqeXhNWUNEQjE0b29zVFRKU0puWm5hcGFFMHdjYnByMTJtZGtISkRURlY0LVRub1kxQl9NT1NZRnRmWTNTNnVtQjRDZ1VZVnAza1dkbFRmM0lYZUlySmkwc3I2UkxKdUczd1NN?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQeHNzNGNrYVVPREVEUHF5UjNhN1dVbWxYOS0wVGtJSlI0VWhtWEZDVTBadll0WmJTRU52OWs0UGNMaGlCLTJWelQ0c25SVmxHQng1UHVuNnVEeDg4WmZjMDl5dF9FZWlVcW45aXFZNnI5OWJBelptWk5Ic1lmdTl4eWE4OHhWWVBZWjY4?oc=5
- https://news.google.com/rss/articles/CBMimwJBVV95cUxQaGl3V2pLX01DdERVQUlwUW80QmcxR0JMZFZBQW9Dcm53VDR6RXhfLXVPbGRhbkY0UEFXYzJMSDlRRHF1cjBrUzZITnctUDFqNkFhMFpuV3pLUE5nR0hSOEZkdENXV0czVDZTT25zQlVGN3pYMkZGcFhSVmNWcmt3QjZCbHdBcjVNT1pYQWxrMmxrOTAxUjh6eVUzdUlnMUdSdmFkbm9lbjJ5Tkw1aWVfeVpleGdlaGxqV2VSZ0E4Y3MzYnVYdERnS2xXTm1YeGlzZ092QzJVbVhpOTYzbnR1NEpwbS00LXdUX0s2Yll1aTY0UXBmWTFFN1c2TWlrTDJ6VnBqamJLOUxpVFJuM2hqalRrYUM0ZExUU3NV?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVgtWXp1RjFUWVpvVGhlUG1VUW9jMXF0ZnVVeWVuXzQ4Ujh0bkVUVWxnaHZxY1N3UUFuNkZwc0QxMFNsQk5XMnJ3bl9rVGRteGRXdTktZ3Nuc0RuSUZYdWhNWEM2bkRTbGxDR0dGeW5oczhaTjY4a1E4R2syU0trSGxwZlBjOEFPbUlSRGNQRUc4bXZyMWFjNW05NUx2OEE?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTVcwWGZNZC1OSnhaSEdEaWxEYUMxU1ZlTFZCcHdfMHVmN2pTVWhNQzVCdG4xQkM2VDdJdGtHd2otQm80STNvTnEyNVpSSXJEVGhSRUNCYzhzQl94MTVXLVg5YnpjRzVHeTlINzZjOFloLUhjTmFfMFZ4amY0M1FJd2dMUWgtNnZ1by1N?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQTXQxWG5OWUpGaWNpcDlGazZmNlZTNW1NbEloa1JBWEdreHNKT1hrMXJZUjhGNFhWMUZERGRTZndYczQ0VUhWbGtZQVhORDVxSjNiMjVLWVh2VFczdkZCMTBDNkF3SG40dWQ2QzdRNmJZb3lnOEZHQU9XOHZQYjBxX3Nod2VuNHNqN3g0UVpLTUFtQQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPemxEMzhxRDFZZGZDbVNQdXZOYmZMSUxZeGFodEo3UEprWEFmZDFxQ2dXVkZmU2xKUUtKLUhLVGl5d2psT092VHFkRGpXNnhSazFKUVNMM1E3bmJhRDVSUkl2U3AtTTFvVWZMdHJtTVhtekpDSWExbFVZaThXSjJYdTliWmsyV3VYZGVTbHRHN2thODhP?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNZHNEX2s4cGZZTmo4V1QxcWM5Wm5ocmVVSUZ4MlFKajFMdU1WLTBfWmpkSXIzR2pweWpyWWhFMEs0djZlOUpha3FfSk96aVF4bWJDcE82dWlucGhlX0tfa2RUNWktdWdWTUxOb3RMUXVxcmZ5ZmNVS1hFNnZWdk1kQlJzbVFWUXFXaEJXMVdSMEtVb0tNbTQyRnlXNm9qaG9jVlV4a09IVmlNNzdOcUgxcGlId1lIVVRrUGozNTRB?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxQTFZ2TFJuckxCUlg3eUtDM29DSmk4R1FadkNDaXRvMjVna3VjSDN1Z1JvSWg2T2NWSW1qbmNHaExRWGU0Y2dqSGFGeHdEcUk2eEpYcmlkS25zTmhzSGdScFV5UnpSSWxrTlpna2dMVFBMT0taUWdDVDl6al9oa0ZGc18xZnBlSnpodWFqSkM5OG82anpPbHQ1aEFxTC1sN20wZUltNklUSXpZSG5vRUFHM2FiZ0NaajZKcWJYZjdfSzBfaVlwaFdETENyYUl3azFDcGlKWlJhbDhubEEwYU0zNWhZc0hwWmZDRUZn?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNc0Z5MkxqMGpiYlYxdFV5c2VEcXRlamh5MmNQeFIxbm5lem9fWkVEMVpVdkhpWXlEQlZnc0p3MzNyTGRsQS0xTGtKRVZZZFh3Vkpxdy1ZM0x5QmhxbUJjc1NjQ2pVNGVpUVctOUxDelVMamhVWVBNYVVsS1VTbEZNQ0MyLTR6Wmc?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQdGNBRlBIRzNMdS0xSkF5QUk3Nk1kd1Z5YkpQRU1Vc0drcU5oWGxlNUlrVHdVMzQ4cTVqYXprTzRFTVlqXzVwS19TMlhaMlA2b2lzNDJ4OGNOamtCcFBsQjVBMklxWnUzSnk1VXZKZGFWRmY4dDZ5SEVPSWRaZS10Yko5Y21OYUNyTWtGTUd5Wk9xUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
