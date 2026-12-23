# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:55:27.099490+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 9, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 19 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 504.9400 |
| Return 1D (%) | -1.5404 |
| Return 1W (%) | 23.6083 |
| Return 1M (%) | 18.9802 |
| Return YTD (%) | 135.7770 |
| Return 1Y (%) | 136.5834 |
| Annualized volatility (%) | 78.2251 |
| Beta vs SPY | 3.2577 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.4924 |
| Downside deviation (rf=0, %) | 51.2106 |
| Sortino (rf=0) | 2.2797 |
| Historical VaR 95% (1D, %) | 7.4066 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6602 |
| Tracking error vs SPY (%) | 68.7981 |
| P/E (trailing) | 101.63 |
| P/B | 11.41 |
| EV/EBITDA | 69.42 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 26.96 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.93 |
| MA50 | 491.9690 |
| Close vs MA50 (%) | 2.6365 |
| MA200 | 453.9099 |
| Close vs MA200 (%) | 11.2424 |
| RSI (14, Wilder) | 56.2457 |
| MACD (12,26) | -2.5072 |
| MACD signal (9) | -14.9877 |
| MACD histogram | 12.4804 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 504.9400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.5404 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 23.6083 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 18.9802 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 135.7770 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 136.5834 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.2251 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.2106 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.2797 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.4066 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6602 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.7981 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2577 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4924 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 26.9627 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9346 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 101.6325 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.2457 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 12.4804 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.6365 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.2424 -> Clearly above the moving-average trend level.

## TAILWINDS

### AMD Stock Draws Higher Target From Mizuho On AI Server Strength While LRCX, SMCI See Sharp Price Cuts
- Summary: AMD Stock Draws Higher Target From Mizuho On AI Server Strength While LRCX, SMCI See Sharp Price Cuts
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQak9zYmVYN0JFWmRkQUItNnp5LU9xamNBTFRuMWNYVm1QVTV2dGN2ZkJ1ZFEtVURKQXViV1hxbzRSNE53YTlwN01QMTNCbFZzb1hHbDVKWXVJLXhRT3hkTkMyRU5MLTR2eU8tM2tta2NYZEVDQ1pVUm9tX1NYQlJRMHEzZ3p1bEZRUTJxclN3N3BuWXBMZTRWS1d3?oc=5>

### What Advanced Micro Devices (AMD) Holders Bought Into Before A 121% Run
- Summary: Investors bought AMD shares before a 121% run, indicating bullish sentiment.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxNWmhsY1JGZ1R0LUJST3V1N0V2ZHZvX2pKd0l0c2Rjbk84OGxua3VvN0xfdUxaVWlKZ3dvVW1KUFJfUXloWnl4QjFwd0g5MFBNbV82WmlXNnNnTHZmYll4enJRRXFxbnEtcUdnLXd4d0VKenJiZjQ4aFRGaXN5c3E5UkJrNkRMR195a2hwTzY5TFhPNGx3OUdrUjc3MGJiakZTTWdXMlBpdW8tMFhZUW9pV0VNN241QlE0bG5seFhVODNWeUR6bzZTWkgtOFlJZ3ZxQkZkLXhWX25TbWp4MFN30gHkAUFVX3lxTE9nWDlTUElIU09TRUNEX00xVzZjTXkxQjlyM0ppTndHNm5VT3JYOUZDd08wLVFvN3VRUGZvbXBBOFNaaVppbTdjLXFCb2k4bjB4c1YzVTdBcVZMbXp1a0FoakFqSDEzS18tNEhHYjI3Z1dPUkg2Z2d2LTBKV25UT28yd2Q0UDRlSWd0eUJRZFhmd3VYTm1URl9aWXlfd3FhUVRYSTFwRTltMkY2NUV1SWJ0V2pGTHJiV0VHTEtrb2w5aUU5M2I0bjdHQURLYnpUTzZ6WW1Qc2xWRzctTDV4MW1BdTUwTw?oc=5>

## HEADWINDS

### Advanced Micro Devices (NASDAQ:AMD) Stock Price Down 5.8% - What's Next?
- Summary: Advanced Micro Devices (NASDAQ:AMD) Stock Price Down 5.8% - What's Next?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQdVlISDhTa2dXM2xfVGlMTHlZeVZ1WUg3dzQ4R1FQY2RCYW9iU1BfdU5Rc3cwNklDejhRWXNtaHVTeTZlSGxycndmdVhZTlM5enpRYXJjWW1qVHhiQXpobGVHWkpCSXhZRWRsS19XSS1JVUNTNTF3MC1oMGhDSHc0aUg5cENWVUk1bmhHak9YY1B0dFdkMlVDcnpEU1NoOVBNdG5zVENOYVQ1SWVmOVhhMWxxVW9TZGx3dF9pNm0wOU1LZw?oc=5>

### AMD Stock Slides 5% Premarket After the House Passes S.6088 China Chip Curbs, 331-0
- Summary: AMD Stock Slides 5% Premarket After the House Passes S.6088 China Chip Curbs, 331-0
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMicEFVX3lxTFA0OWhkamdwaUNNZDM5NXlpMTloUENHay00MkN4MkMySFJPM3pmd3ZjbUNlODZKT0w5SzB5MVVMZ2pBbllYOGY4TzRRZC1qeHlqbjljYXV5ZkpPTk5sZC1NQk8wRjVPMmRTTzFYbnU5dHU?oc=5>

### AMD Stock Falls — What's at Stake as AI Chip Export Bill Reaches Trump's Desk?
- Summary: AMD Stock Falls — What's at Stake as AI Chip Export Bill Reaches Trump's Desk?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNSkx1N2dIVV95Y0VfWGZMSnB2eEE0bzROQlFWN3Nyak9acUhYUE5QclhpTld1SXp4d003NWNzcDFkSFZXamt2UE9nd29EUUZtcTVxUTlfVnZHakN0MGFESnRqeXhNWUNEQjE0b29zVFRKU0puWm5hcGFFMHdjYnByMTJtZGtISkRURlY0LVRub1kxQl9NT1NZRnRmWTNTNnVtQjRDZ1VZVnAza1dkbFRmM0lYZUlySmkwc3I2UkxKdUczd1NN?oc=5>

### Cathie Wood's ARK Boosted Its AMD Stake by 14% in Two Weeks. The Chip Stock Just Fell 3% Today After an 18% Weekly Surge
- Summary: ARK increased AMD holdings, but the stock dropped 3% after a weekly surge.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxPb1BtdWtIUjVkV19ONVlIeGhDeWdNUzFPT2h4aTQ3bUgwU1dqX1k2cWxvRGg0cWZCNGJISGVuRmdrLS1GYUtjTkl5YXNsbGFFdkdfMXA4akpjeTNET3pqMmw3aUFDSEt5SjVCWWlOemRiSXVLWkN5OUQyY1VocUFhUkNKT2ZSWkNlZndCRFc0SEFuYkxnXy1kUlh4VjZEbnlueXFtSllIc3FMUTR2ODY2NW4yOUFKa3FvWENjMWtCUnIyVWFMeDF0cWd4eks0RHFSYmVmNXBqSWRkV05fMDNlaHpoQWdUaW9mTVlhZ1ZTTUc?oc=5>

### Advanced Micro Devices declines 7% as tech stocks lose ground (AMD)
- Summary: AMD shares fell 7% amid broader tech sell‑off, reflecting market volatility.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVgtWXp1RjFUWVpvVGhlUG1VUW9jMXF0ZnVVeWVuXzQ4Ujh0bkVUVWxnaHZxY1N3UUFuNkZwc0QxMFNsQk5XMnJ3bl9rVGRteGRXdTktZ3Nuc0RuSUZYdWhNWEM2bkRTbGxDR0dGeW5oczhaTjY4a1E4R2syU0trSGxwZlBjOEFPbUlSRGNQRUc4bXZyMWFjNW05NUx2OEE?oc=5>

### Advanced Micro Devices (AMD) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: AMD stock dropped more than the market, indicating sector‑specific weakness.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTVcwWGZNZC1OSnhaSEdEaWxEYUMxU1ZlTFZCcHdfMHVmN2pTVWhNQzVCdG4xQkM2VDdJdGtHd2otQm80STNvTnEyNVpSSXJEVGhSRUNCYzhzQl94MTVXLVg5YnpjRzVHeTlINzZjOFloLUhjTmFfMFZ4amY0M1FJd2dMUWgtNnZ1by1N?oc=5>

### Advanced Micro Devices(AMD) Stock Price Today | Quotes & News
- Summary: Current AMD price reflects recent decline, showing market sentiment.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMimwJBVV95cUxQaGl3V2pLX01DdERVQUlwUW80QmcxR0JMZFZBQW9Dcm53VDR6RXhfLXVPbGRhbkY0UEFXYzJMSDlRRHF1cjBrUzZITnctUDFqNkFhMFpuV3pLUE5nR0hSOEZkdENXV0czVDZTT25zQlVGN3pYMkZGcFhSVmNWcmt3QjZCbHdBcjVNT1pYQWxrMmxrOTAxUjh6eVUzdUlnMUdSdmFkbm9lbjJ5Tkw1aWVfeVpleGdlaGxqV2VSZ0E4Y3MzYnVYdERnS2xXTm1YeGlzZ092QzJVbVhpOTYzbnR1NEpwbS00LXdUX0s2Yll1aTY0UXBmWTFFN1c2TWlrTDJ6VnBqamJLOUxpVFJuM2hqalRrYUM0ZExUU3NV?oc=5>

### AMD (NASDAQ:AMD) Stock Plunges 6% as US Congress Passes Sweeping China Chip Export Bill
- Summary: AMD shares fell 6% after Congress passed a China chip export bill, negatively impacting the stock.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE1pYzgzRVJIUWV3NGt0ZXBqZmRQWjUtMmJpUm1la1Njckt2RVQ1b0lOZ3BzYWFzLXJ2N2xPeFhtMjd1d043V2YtaUsycTlwWkNCSFduSzZFdm5CM3JPdWcwd2VUN0xNVG5BYmlQWHRwakxEd3ZVd21OX1hkY1M?oc=5>

### Advanced Micro Devices (AMD) Down 5.8% but Still Overvalued
- Summary: AMD shares dropped 5.8%, yet analysts still view the stock as overvalued.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQOHR1dTU1Y0NHR2RUWm9tWlZ6czRlM2owZHlYRV9iMUpLbW1MVWIyMEhVbHlVclkxcTNMUWxjRGxkdWRlcEItdTJOSWtSNVU5dVRuZWJHd0RRMVRIM3VhR0U4MWZRTDdnM3NDcGFzMTFOVEY0OVowWXpmelI2YU5IdUI5cW51a1Y0QWRCdXozd013Q04zRGg1WHhn?oc=5>

## CATALYSTS

### Why Advanced Micro Devices Just Jumped Again
- Summary: AMD stock surged, reflecting positive market sentiment and potential growth expectations.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxPd3NKT2FZUEZoeF9EY0p5bEZxU0NSdTRyNUcyWnFJMjV6VWtoLXNMd05fWnZ0ZGtrdmd6d0tVek11UFlUNVNDTVQ4MFlLazdSbi00OUdsWnZSVjdCbmpPamNYVF9tc2RDMnJvOWtUcXNNQlc0NkJ3dEhVVmlILXU3Z1pB?oc=5>

## RISKS

### AMD: Another Victim Of The AI Balance Sheet Crisis (NASDAQ:AMD)
- Summary: AMD faces financial strain amid AI market downturn, raising concerns about its balance sheet.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPc25DOHg4b2tObkthQmZGbnRpMTNnT1N4ZmhUNVViejNyUTdPRnhnVGd5ZENGZlJoNWdpaWNrLXVoTGhDaFZxZ2dRa19XSFFHR2JZbEVHRG5mOWpybXExLUxSSDRvTXJ6R0U0UDkzalRIUWdpdGhXc1dyR3NtMC1VbFhiZGxQdWFpcEpzU0oxRWFOT1dY?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **101.63** | **11.41** | **69.42** | **44.70** | **787,215,417,344.00 USD** | **136.58** |
| NVDA | 15.19 | 12.18 | 13.15 | 103.20 | 3,238,319,882,240.00 USD | -21.54 |
| INTC | N/A | 2.63 | 16.46 | 20.90 | 302,264,025,088.00 USD | 60.78 |
| AVGO | 41.78 | 16.54 | 29.58 | 96.70 | 1,860,679,761,920.00 USD | 18.55 |

Peers fetched as_of: 2026-12-22; AMD reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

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

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQak9zYmVYN0JFWmRkQUItNnp5LU9xamNBTFRuMWNYVm1QVTV2dGN2ZkJ1ZFEtVURKQXViV1hxbzRSNE53YTlwN01QMTNCbFZzb1hHbDVKWXVJLXhRT3hkTkMyRU5MLTR2eU8tM2tta2NYZEVDQ1pVUm9tX1NYQlJRMHEzZ3p1bEZRUTJxclN3N3BuWXBMZTRWS1d3?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxNWmhsY1JGZ1R0LUJST3V1N0V2ZHZvX2pKd0l0c2Rjbk84OGxua3VvN0xfdUxaVWlKZ3dvVW1KUFJfUXloWnl4QjFwd0g5MFBNbV82WmlXNnNnTHZmYll4enJRRXFxbnEtcUdnLXd4d0VKenJiZjQ4aFRGaXN5c3E5UkJrNkRMR195a2hwTzY5TFhPNGx3OUdrUjc3MGJiakZTTWdXMlBpdW8tMFhZUW9pV0VNN241QlE0bG5seFhVODNWeUR6bzZTWkgtOFlJZ3ZxQkZkLXhWX25TbWp4MFN30gHkAUFVX3lxTE9nWDlTUElIU09TRUNEX00xVzZjTXkxQjlyM0ppTndHNm5VT3JYOUZDd08wLVFvN3VRUGZvbXBBOFNaaVppbTdjLXFCb2k4bjB4c1YzVTdBcVZMbXp1a0FoakFqSDEzS18tNEhHYjI3Z1dPUkg2Z2d2LTBKV25UT28yd2Q0UDRlSWd0eUJRZFhmd3VYTm1URl9aWXlfd3FhUVRYSTFwRTltMkY2NUV1SWJ0V2pGTHJiV0VHTEtrb2w5aUU5M2I0bjdHQURLYnpUTzZ6WW1Qc2xWRzctTDV4MW1BdTUwTw?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQdVlISDhTa2dXM2xfVGlMTHlZeVZ1WUg3dzQ4R1FQY2RCYW9iU1BfdU5Rc3cwNklDejhRWXNtaHVTeTZlSGxycndmdVhZTlM5enpRYXJjWW1qVHhiQXpobGVHWkpCSXhZRWRsS19XSS1JVUNTNTF3MC1oMGhDSHc0aUg5cENWVUk1bmhHak9YY1B0dFdkMlVDcnpEU1NoOVBNdG5zVENOYVQ1SWVmOVhhMWxxVW9TZGx3dF9pNm0wOU1LZw?oc=5
- https://news.google.com/rss/articles/CBMicEFVX3lxTFA0OWhkamdwaUNNZDM5NXlpMTloUENHay00MkN4MkMySFJPM3pmd3ZjbUNlODZKT0w5SzB5MVVMZ2pBbllYOGY4TzRRZC1qeHlqbjljYXV5ZkpPTk5sZC1NQk8wRjVPMmRTTzFYbnU5dHU?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNSkx1N2dIVV95Y0VfWGZMSnB2eEE0bzROQlFWN3Nyak9acUhYUE5QclhpTld1SXp4d003NWNzcDFkSFZXamt2UE9nd29EUUZtcTVxUTlfVnZHakN0MGFESnRqeXhNWUNEQjE0b29zVFRKU0puWm5hcGFFMHdjYnByMTJtZGtISkRURlY0LVRub1kxQl9NT1NZRnRmWTNTNnVtQjRDZ1VZVnAza1dkbFRmM0lYZUlySmkwc3I2UkxKdUczd1NN?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxPb1BtdWtIUjVkV19ONVlIeGhDeWdNUzFPT2h4aTQ3bUgwU1dqX1k2cWxvRGg0cWZCNGJISGVuRmdrLS1GYUtjTkl5YXNsbGFFdkdfMXA4akpjeTNET3pqMmw3aUFDSEt5SjVCWWlOemRiSXVLWkN5OUQyY1VocUFhUkNKT2ZSWkNlZndCRFc0SEFuYkxnXy1kUlh4VjZEbnlueXFtSllIc3FMUTR2ODY2NW4yOUFKa3FvWENjMWtCUnIyVWFMeDF0cWd4eks0RHFSYmVmNXBqSWRkV05fMDNlaHpoQWdUaW9mTVlhZ1ZTTUc?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUVgtWXp1RjFUWVpvVGhlUG1VUW9jMXF0ZnVVeWVuXzQ4Ujh0bkVUVWxnaHZxY1N3UUFuNkZwc0QxMFNsQk5XMnJ3bl9rVGRteGRXdTktZ3Nuc0RuSUZYdWhNWEM2bkRTbGxDR0dGeW5oczhaTjY4a1E4R2syU0trSGxwZlBjOEFPbUlSRGNQRUc4bXZyMWFjNW05NUx2OEE?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTVcwWGZNZC1OSnhaSEdEaWxEYUMxU1ZlTFZCcHdfMHVmN2pTVWhNQzVCdG4xQkM2VDdJdGtHd2otQm80STNvTnEyNVpSSXJEVGhSRUNCYzhzQl94MTVXLVg5YnpjRzVHeTlINzZjOFloLUhjTmFfMFZ4amY0M1FJd2dMUWgtNnZ1by1N?oc=5
- https://news.google.com/rss/articles/CBMimwJBVV95cUxQaGl3V2pLX01DdERVQUlwUW80QmcxR0JMZFZBQW9Dcm53VDR6RXhfLXVPbGRhbkY0UEFXYzJMSDlRRHF1cjBrUzZITnctUDFqNkFhMFpuV3pLUE5nR0hSOEZkdENXV0czVDZTT25zQlVGN3pYMkZGcFhSVmNWcmt3QjZCbHdBcjVNT1pYQWxrMmxrOTAxUjh6eVUzdUlnMUdSdmFkbm9lbjJ5Tkw1aWVfeVpleGdlaGxqV2VSZ0E4Y3MzYnVYdERnS2xXTm1YeGlzZ092QzJVbVhpOTYzbnR1NEpwbS00LXdUX0s2Yll1aTY0UXBmWTFFN1c2TWlrTDJ6VnBqamJLOUxpVFJuM2hqalRrYUM0ZExUU3NV?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE1pYzgzRVJIUWV3NGt0ZXBqZmRQWjUtMmJpUm1la1Njckt2RVQ1b0lOZ3BzYWFzLXJ2N2xPeFhtMjd1d043V2YtaUsycTlwWkNCSFduSzZFdm5CM3JPdWcwd2VUN0xNVG5BYmlQWHRwakxEd3ZVd21OX1hkY1M?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQOHR1dTU1Y0NHR2RUWm9tWlZ6czRlM2owZHlYRV9iMUpLbW1MVWIyMEhVbHlVclkxcTNMUWxjRGxkdWRlcEItdTJOSWtSNVU5dVRuZWJHd0RRMVRIM3VhR0U4MWZRTDdnM3NDcGFzMTFOVEY0OVowWXpmelI2YU5IdUI5cW51a1Y0QWRCdXozd013Q04zRGg1WHhn?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxPd3NKT2FZUEZoeF9EY0p5bEZxU0NSdTRyNUcyWnFJMjV6VWtoLXNMd05fWnZ0ZGtrdmd6d0tVek11UFlUNVNDTVQ4MFlLazdSbi00OUdsWnZSVjdCbmpPamNYVF9tc2RDMnJvOWtUcXNNQlc0NkJ3dEhVVmlILXU3Z1pB?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPc25DOHg4b2tObkthQmZGbnRpMTNnT1N4ZmhUNVViejNyUTdPRnhnVGd5ZENGZlJoNWdpaWNrLXVoTGhDaFZxZ2dRa19XSFFHR2JZbEVHRG5mOWpybXExLUxSSDRvTXJ6R0U0UDkzalRIUWdpdGhXc1dyR3NtMC1VbFhiZGxQdWFpcEpzU0oxRWFOT1dY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
