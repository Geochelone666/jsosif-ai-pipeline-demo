# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-13**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-13**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-14T12:27:32.462396+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 7, 'ai': 6, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261213T113407Z-96ab3a02/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 5 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 127.5300 |
| Return 1D (%) | 1.5609 |
| Return 1W (%) | -8.1262 |
| Return 1M (%) | -26.4757 |
| Return YTD (%) | -31.3497 |
| Return 1Y (%) | -29.2363 |
| Annualized volatility (%) | 53.5158 |
| Beta vs SPY | 2.4520 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.3949 |
| Downside deviation (rf=0, %) | 33.9186 |
| Sortino (rf=0) | -0.6231 |
| Historical VaR 95% (1D, %) | 4.4086 |
| Historical ES 95% (1D, %) | 6.4509 |
| Correlation vs SPY | 0.7056 |
| Tracking error vs SPY (%) | 44.0220 |
| P/E (trailing) | 13.70 |
| P/B | 11.51 |
| EV/EBITDA | 12.34 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 7.66 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 3.21 |
| MA50 | 184.5768 |
| Close vs MA50 (%) | -30.9068 |
| MA200 | 199.6951 |
| Close vs MA200 (%) | -36.1376 |
| RSI (14, Wilder) | 32.6447 |
| MACD (12,26) | -15.0851 |
| MACD signal (9) | -14.7833 |
| MACD histogram | -0.3018 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 127.5300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5609 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -8.1262 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -26.4757 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -31.3497 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -29.2363 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 53.5158 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9186 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.6231 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4086 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4509 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7056 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.0220 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4520 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.3949 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 7.6634 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2129 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.6982 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 32.6447 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3018 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -30.9068 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -36.1376 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia stock pops as chip sector attempts to rebound
- Summary: Nvidia stock pops as chip sector attempts to rebound
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOWWs5MEkyVVBOdU1DUVJxU3J5NGl1ZE9zMXJYcndRQVloeXZwRzB4cWJkQXhDMmFBZGZfTDhlNXdoUm5kWVJuY3MyY2hwVl9NZVY1bHNXSHl6cTh1RWdLZVAzREtjcXozcTRFQlVQY0c4UzQ1UmhyRTlqT3o4MnZ3aHpRcnYwYmF0REpGampOb0NOMGkzMklIVDAyS2hReVE3aTNRMl9xdFc0SXRvRVVHajRn?oc=5>

## HEADWINDS

### Nvidia Stock Is Down Near $130. Here's Why I'm Not Buying More Yet.
- Summary: Nvidia Stock Is Down Near $130. Here's Why I'm Not Buying More Yet.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNRXcyaVRFNlN2ZkNzaUJtUnE3cGd4dmxtT1d1V19ZXzVROGY4NUZPZ0dFS0M4UW5qTW81Vl9YelFwUUx1N2Qyc0dCSGJnb3JENEVpeVE2RHZVa25hU3ZnaEQwRWpjTk45aUZGNFFsWngwS0RHbU5aSmF3djBOVkxRV0o4NDRUTVA4TmowMWhmaGlSQjdvbUE?oc=5>

### Nvidia (NVDA) Stock Fair Value Edges Lower As Analyst Views Split On AI And Risk
- Summary: Nvidia (NVDA) Stock Fair Value Edges Lower As Analyst Views Split On AI And Risk
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOSExhUmZndGxkQjNzdnAyOUhQQjVITXd0WnRSNVFXbktELVdyZkVvdm9vWHZneXBIZXg0SU95eUQ0NWJqQ1hJVzd0eUprV2l1R1Jkek50OXNuNm1qR0tENjhyQ3QyVkduZ2dmSWtkV1JqYXA2S1RVeWlOSVA1elJZb3ZIOS1pUGZDbXNXNkVWX3RBM29TZDlvRg?oc=5>

### Nvidia stock sinks 5% as chips, neoclouds take a hit amid hawkish Fed, financing worries
- Summary: Nvidia stock sinks 5% as chips, neoclouds take a hit amid hawkish Fed, financing worries
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxOUk5WSlIzOWtNUjI4YjNjR0VYMVc1VU93aG9MWEhWRXhSTXA3NFowTGxOWkE5SXREcjNpdlJaWTMzTnBpbXdta0g4eEpoUW5wc0puVEdXa3duVmNtWnRxUU44VnExcmtNQ3hFNTFod0xyX0JIRW9UMG93VWc3Z1ZVQmVRajB1Y3dvQmZzY2htSnltUVRSU19kN2JzajNVbHplaXk5ZU1GMkg5d0dRRG4xNTZZLWU4a3NtTl9HMldrYXc1cm43UFBOamV2Sm52MHhDS24xanpNVjdOeGFreGVyeg?oc=5>

### Nvidia Stock Falls Anew After Disclosure Of Risks
- Summary: Nvidia Stock Falls Anew After Disclosure Of Risks
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQc3JmTWxuUHM0VkxqY0k3NUpSeHdYYXh5UjBoYkFzY0hvY0ZyWUxEY1FlSXpTMENHcDVYbU94Z3dVSlpyVjRORzFkSy1kMXNkVkhVTmdJLXE3NjEtN3F6ZXVabl8wX0NKQmc1SjFweDdFZkhxT3dBVzFBM2hDZW9QQ2Z5UlZHdkF1YXd2R2pldURPakF3LVJF?oc=5>

### Nvidia Stock Is Down 47% From Its High. History Suggests a $5,000 Investment Now Will Be Worth This Much by 2028.
- Summary: Nvidia Stock Is Down 47% From Its High. History Suggests a $5,000 Investment Now Will Be Worth This Much by 2028.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNeXZoU1BOaU5scllNYk82MmJ1clZqRGlzeHJ5Ui11VnZnQ0E3ZENBbmZKanZNMDJwYW1hcGl4Y3dZYXdxdURVenlmazdaMjJNSlAyYXZXVk1xNkl5Q2otbmg2amE3YXBLeHlZYlNicUZ0ZDJjai1EcHR0X3NNSjQ2VFlKX2FwUVg1aWUya1h0R3JVT2dia1NWQVZyQVdFSVhiSGlPNndFOUtZNUwwRkhFNWtOUEZpa0kwQzhzUlprRQ?oc=5>

### NVIDIA Falls 5% and Is Down 30% in a Month as Bloomberg Says Nscale’s Cash Crunch Is Hitting Market Sentiment
- Summary: NVIDIA Falls 5% and Is Down 30% in a Month as Bloomberg Says Nscale’s Cash Crunch Is Hitting Market Sentiment
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQR3YzTlJiME9FSnRzTlk1eU9NODRvcUxGS1J4UUwzWDgwemhIZ3B5eGtKbWVXb3lzV0MyYjNqRm53b284U3VUc3o3azh4NDFUZ283U3VfVmtLWmI5bGhaQ3VnMERNMHRxbFA3THZvZllrWHRGM1lfR0dmOU9vSHJRS25rTXVyeWY1ZnNDT3NZdmw?oc=5>

### Nvidia Stock Hits a 2026 Low as Nearly $2.8 Trillion Vanishes Since October
- Summary: Shares fell sharply, wiping $2.8 trillion market value since October.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxORjIteUVTMVVVQ0ZPNnlEdFFNVEdPZTJJZGU5RDRETE9Iemw1U25uMmdsdlZUa2FEcTQ0ZUxhUXhLcldHTkxVWUVDamE4YklOOXJFT2JnUzlBMm5oWlBEd0hnenNsS1VoeDJJU3ZwVExsM3dXMk1pR0dCUGVLbFNFeUgwNmZqSDFwM3RzX3Z2MUJYMVVjdEE?oc=5>

## CATALYSTS

### 'Just getting out of the way': Investors sell AI trade as Nvidia touches 2026 lows
- Summary: Investors sell AI trade as Nvidia hits 2026 lows.
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxPcV92TTlhTEk2aXN4c2oyNkx3djJBa0xRenNaOWg2QkpCblAyd2xWR3dZVG1zUW01V0xLNU5kVTRxb0hBY2RJNFczRl9ZaWpWek1aOFdQZ0l3TG5DMW1udzR0SWNXY0FiSlhzQ0xLTnVuRjdDd0dhS3RvNE0wcnRuWGVjUmdYcVYxQnBqYkJMOGtTV3VxVmpvakZnblZTM1RnOGtCQWs1MGc3RHJBRzJodWZJWU1PR0E1Q08zNGdVTS1tendCUVFwal85cFRvYzc4Q1E?oc=5>

### Nvidia vs. SK Hynix: Which AI Stock Is a Better Buy for 2027?
- Summary: Analyst comparison of Nvidia and SK Hynix for 2027 investment.
- Date: 2026-12-11 | Impact: low | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNandoLW9NTmczdkt0b0RQZU9xQXRTQWduRWlqQWRIS010TmdyYXZNLTRJWWVDeDdFdEFXcEM3NE01R1Jtd0djbGhGUzJxOTJJNzF4b003SGRITElVOGtfc3FoQjJBM2VaTXd3VXlDdWZQN25OMVZ0Tlo5R3dHT2dxRUFHRWRpWTY1OVN0ZExpVE9NLTdpUjNvekpGTHYtbG1Jc1JUMTNhQ3BuR2ZIYW1MRg?oc=5>

### Will Nvidia and OpenAI Pop the AI Bubble? Here's What History Suggests.
- Summary: Speculative analysis on potential AI bubble burst involving Nvidia and OpenAI.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNeE5iX3pKN3A0b2dOdXRqeVhvYWVjUnFVUFBaUGdQQWJINFVZRGR6dUJaM2JMVnNOa01oVXc3TEFGalBsQzFjWmh2UmUxTmVDQWlieWdXaUlmbHI4eFppVV9sQjN3SW1Xb1ZYcnRselVpRmZnbFh1c2daM0NPTWcwc2tQdnczMTNKRDRNUHJManNKZHppTEdjbDAzcF96QU56Q1pNUGxvUGhNemNKSEZSdFFR?oc=5>

## RISKS

### Jensen Huang Got His Nvidia Job Back. A Dec. 17 Senate Grilling Could Blow Up His Comeback
- Summary: Senate grilling may jeopardize Jensen Huang's return to Nvidia.
- Date: 2026-12-13 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPVElETy01aDFhZW0tTng4WnVoV2g3SXdOdU50YVRhbzJMOVJ1clJ4c2pNRHJGa2hjNFdiTWpuRUxlX01sbkY2bDZXZzdhaktJV1IwY1ZMWUR0YXdNXzB1NnYyMVR0LXdfRmJqQnhmdXE4clM1OHBtYVpZWExqLUFvNDVfRmdRNmJYb0Rqc0dHV1pmbEZZbUFv?oc=5>

### Nvidia Makes Changes To Block China's Access To Its AI Chips
- Summary: Regulatory action restricting China’s access to Nvidia AI chips.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQcC1KZzhoNVRQa0ttN3RRejYwR1N5aHI1ZUZvX281UlAtRUluWmpBeTNSRlhmaWN2dWM1VUE4b3cxSGw0SW80dVRTMDAtZmNqcVhfR2p3LW5LczM4bklzTlNrNkRWOGpfTmVwc0VEQWMtaGN3MkZ0aUdOemVMUzFvdUs3NDkwZWpxLVg4OEVmSm4yZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **13.70** | **11.51** | **12.34** | **103.20** | **3,060,719,943,680.00 USD** | **-29.24** |
| AMD | 89.80 | 10.08 | 61.27 | 44.70 | 695,590,977,536.00 USD | 89.80 |
| AVGO | 37.68 | 14.90 | 26.69 | 96.70 | 1,674,589,372,416.00 USD | -13.03 |
| INTC | N/A | 2.53 | 15.85 | 20.90 | 290,464,759,808.00 USD | 38.32 |

Peers fetched as_of: 2026-12-13; NVDA reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-13

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxOWWs5MEkyVVBOdU1DUVJxU3J5NGl1ZE9zMXJYcndRQVloeXZwRzB4cWJkQXhDMmFBZGZfTDhlNXdoUm5kWVJuY3MyY2hwVl9NZVY1bHNXSHl6cTh1RWdLZVAzREtjcXozcTRFQlVQY0c4UzQ1UmhyRTlqT3o4MnZ3aHpRcnYwYmF0REpGampOb0NOMGkzMklIVDAyS2hReVE3aTNRMl9xdFc0SXRvRVVHajRn?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNRXcyaVRFNlN2ZkNzaUJtUnE3cGd4dmxtT1d1V19ZXzVROGY4NUZPZ0dFS0M4UW5qTW81Vl9YelFwUUx1N2Qyc0dCSGJnb3JENEVpeVE2RHZVa25hU3ZnaEQwRWpjTk45aUZGNFFsWngwS0RHbU5aSmF3djBOVkxRV0o4NDRUTVA4TmowMWhmaGlSQjdvbUE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOSExhUmZndGxkQjNzdnAyOUhQQjVITXd0WnRSNVFXbktELVdyZkVvdm9vWHZneXBIZXg0SU95eUQ0NWJqQ1hJVzd0eUprV2l1R1Jkek50OXNuNm1qR0tENjhyQ3QyVkduZ2dmSWtkV1JqYXA2S1RVeWlOSVA1elJZb3ZIOS1pUGZDbXNXNkVWX3RBM29TZDlvRg?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxOUk5WSlIzOWtNUjI4YjNjR0VYMVc1VU93aG9MWEhWRXhSTXA3NFowTGxOWkE5SXREcjNpdlJaWTMzTnBpbXdta0g4eEpoUW5wc0puVEdXa3duVmNtWnRxUU44VnExcmtNQ3hFNTFod0xyX0JIRW9UMG93VWc3Z1ZVQmVRajB1Y3dvQmZzY2htSnltUVRSU19kN2JzajNVbHplaXk5ZU1GMkg5d0dRRG4xNTZZLWU4a3NtTl9HMldrYXc1cm43UFBOamV2Sm52MHhDS24xanpNVjdOeGFreGVyeg?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQc3JmTWxuUHM0VkxqY0k3NUpSeHdYYXh5UjBoYkFzY0hvY0ZyWUxEY1FlSXpTMENHcDVYbU94Z3dVSlpyVjRORzFkSy1kMXNkVkhVTmdJLXE3NjEtN3F6ZXVabl8wX0NKQmc1SjFweDdFZkhxT3dBVzFBM2hDZW9QQ2Z5UlZHdkF1YXd2R2pldURPakF3LVJF?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNeXZoU1BOaU5scllNYk82MmJ1clZqRGlzeHJ5Ui11VnZnQ0E3ZENBbmZKanZNMDJwYW1hcGl4Y3dZYXdxdURVenlmazdaMjJNSlAyYXZXVk1xNkl5Q2otbmg2amE3YXBLeHlZYlNicUZ0ZDJjai1EcHR0X3NNSjQ2VFlKX2FwUVg1aWUya1h0R3JVT2dia1NWQVZyQVdFSVhiSGlPNndFOUtZNUwwRkhFNWtOUEZpa0kwQzhzUlprRQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQR3YzTlJiME9FSnRzTlk1eU9NODRvcUxGS1J4UUwzWDgwemhIZ3B5eGtKbWVXb3lzV0MyYjNqRm53b284U3VUc3o3azh4NDFUZ283U3VfVmtLWmI5bGhaQ3VnMERNMHRxbFA3THZvZllrWHRGM1lfR0dmOU9vSHJRS25rTXVyeWY1ZnNDT3NZdmw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxORjIteUVTMVVVQ0ZPNnlEdFFNVEdPZTJJZGU5RDRETE9Iemw1U25uMmdsdlZUa2FEcTQ0ZUxhUXhLcldHTkxVWUVDamE4YklOOXJFT2JnUzlBMm5oWlBEd0hnenNsS1VoeDJJU3ZwVExsM3dXMk1pR0dCUGVLbFNFeUgwNmZqSDFwM3RzX3Z2MUJYMVVjdEE?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxPcV92TTlhTEk2aXN4c2oyNkx3djJBa0xRenNaOWg2QkpCblAyd2xWR3dZVG1zUW01V0xLNU5kVTRxb0hBY2RJNFczRl9ZaWpWek1aOFdQZ0l3TG5DMW1udzR0SWNXY0FiSlhzQ0xLTnVuRjdDd0dhS3RvNE0wcnRuWGVjUmdYcVYxQnBqYkJMOGtTV3VxVmpvakZnblZTM1RnOGtCQWs1MGc3RHJBRzJodWZJWU1PR0E1Q08zNGdVTS1tendCUVFwal85cFRvYzc4Q1E?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNandoLW9NTmczdkt0b0RQZU9xQXRTQWduRWlqQWRIS010TmdyYXZNLTRJWWVDeDdFdEFXcEM3NE01R1Jtd0djbGhGUzJxOTJJNzF4b003SGRITElVOGtfc3FoQjJBM2VaTXd3VXlDdWZQN25OMVZ0Tlo5R3dHT2dxRUFHRWRpWTY1OVN0ZExpVE9NLTdpUjNvekpGTHYtbG1Jc1JUMTNhQ3BuR2ZIYW1MRg?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNeE5iX3pKN3A0b2dOdXRqeVhvYWVjUnFVUFBaUGdQQWJINFVZRGR6dUJaM2JMVnNOa01oVXc3TEFGalBsQzFjWmh2UmUxTmVDQWlieWdXaUlmbHI4eFppVV9sQjN3SW1Xb1ZYcnRselVpRmZnbFh1c2daM0NPTWcwc2tQdnczMTNKRDRNUHJManNKZHppTEdjbDAzcF96QU56Q1pNUGxvUGhNemNKSEZSdFFR?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPVElETy01aDFhZW0tTng4WnVoV2g3SXdOdU50YVRhbzJMOVJ1clJ4c2pNRHJGa2hjNFdiTWpuRUxlX01sbkY2bDZXZzdhaktJV1IwY1ZMWUR0YXdNXzB1NnYyMVR0LXdfRmJqQnhmdXE4clM1OHBtYVpZWExqLUFvNDVfRmdRNmJYb0Rqc0dHV1pmbEZZbUFv?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQcC1KZzhoNVRQa0ttN3RRejYwR1N5aHI1ZUZvX281UlAtRUluWmpBeTNSRlhmaWN2dWM1VUE4b3cxSGw0SW80dVRTMDAtZmNqcVhfR2p3LW5LczM4bklzTlNrNkRWOGpfTmVwc0VEQWMtaGN3MkZ0aUdOemVMUzFvdUs3NDkwZWpxLVg4OEVmSm4yZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
