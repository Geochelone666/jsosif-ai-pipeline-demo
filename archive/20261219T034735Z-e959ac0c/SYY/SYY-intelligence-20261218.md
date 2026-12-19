# SYY Intelligence Report

- ticker: **SYY**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/SYY/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SYY/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T04:06:04.375178+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 11, 'ai': 6, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/SYY** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 8 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 43.48%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 78.6600 |
| Return 1D (%) | 3.7184 |
| Return 1W (%) | 0.6526 |
| Return 1M (%) | 0.9497 |
| Return YTD (%) | 9.8380 |
| Return 1Y (%) | 7.8189 |
| Annualized volatility (%) | 29.8078 |
| Beta vs SPY | 0.2518 |
| Max drawdown (%) | -23.9798 |
| Sharpe (rf=0) | 0.4061 |
| Downside deviation (rf=0, %) | 22.6190 |
| Sortino (rf=0) | 0.5352 |
| Historical VaR 95% (1D, %) | 2.2631 |
| Historical ES 95% (1D, %) | 4.3645 |
| Correlation vs SPY | 0.1338 |
| Tracking error vs SPY (%) | 31.8305 |
| P/E (trailing) | 21.09 |
| P/B | 9.57 |
| EV/EBITDA | 11.28 |
| Revenue growth (%) | 2.80 |
| Forward P/E (estimate) | 14.57 |
| Gross margin (%) | 18.54 |
| Operating margin (%) | 4.13 |
| Return on equity (%) | 58.74 |
| Free cash flow yield (%) | 6.22 |
| MA50 | 79.7660 |
| Close vs MA50 (%) | -1.3866 |
| MA200 | 78.7279 |
| Close vs MA200 (%) | -0.0862 |
| RSI (14, Wilder) | 48.1281 |
| MACD (12,26) | -0.6737 |
| MACD signal (9) | -0.1570 |
| MACD histogram | -0.5167 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SYY': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 78.6600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.7184 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6526 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.9497 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.8380 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.8189 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.8078 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.6190 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5352 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2631 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.3645 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1338 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.8305 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.2518 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -23.9798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4061 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.5740 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 18.5430 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 4.1330 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.7360 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.2177 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.0885 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.1281 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5167 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.3866 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.0862 -> Slightly below the moving-average trend level.

## TAILWINDS

### Sysco (SYY) Stock Jumps 4.5% Today Alongside Food Distributors
- Summary: Sysco (SYY) Stock Jumps 4.5% Today Alongside Food Distributors
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPYnZrSEt5ZTdDV0sydnNNdGVyRGhZZ3E4RWZMay1wVXlfam8zdU5RRGNERUU4Zm10RENSX19tVzZiRDBkWkQ1eEdKTGdEWHo5MkRQWFNJWFFWeW9IbHlxbE42cWZCNHZGbXFpMVBtRXc5TUdfdWlobDFTZHpKT3hQbDluWVRwUGRvQUJXcjlZTE9ScENzQW1xc3NCY1E4Zw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Sysco Completes Acquisition of Jetro Restaurant Depot
- Summary: Sysco Completes Acquisition of Jetro Restaurant Depot
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNRVl6dUdTZWZGUXoyMDJLUVZNWjFRaUJrRWZHbGtRX3BNOWNVem9kVW9ZME9wUURPb3BQT1hLN2x4Nkp6blhCYXhlUUNiRjNrWnpZdEtmSE1sNkw5MFNzQ2J4Y0xRa2o1RDltTUZiQ3RFZzFFbjZKSXEyV1RyeDA1ajgyWkdiaUpXbHNrc1BQdzI4RVh1NEJtZWtmWlNGV3lLSGFfTE5qVTZYcENJczg1Z0xmVThWMExRTElZQkZPLU5VeXlJR3dUWERWZ1BaaFczT2xwWUVB?oc=5>

### Sysco 10% Owner Sells 66,725,133 Shares After Merger Close
- Summary: Sysco 10% Owner Sells 66,725,133 Shares After Merger Close
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQNks3dHUwd2lkTksxYnJnNVo4Zm5KcDI5T014a3dreWh0OHpsWHAzMEFzU01ua1pqRUgxZ3RmUGJPYUpPWkJkR2UtTTlzQjYyNUJ6YTJlNUJwS0I1SkNjLWw4WGV0RTVfZHFEa1VGU1kxMW8zVGQxVUhCTlBtakRnOG51OWpVOXFrUW9RY0lBbUhoSDVqQk5aLVNPd1VHSndNWEd1cnhBWUhQX1lzOWpOUmd3?oc=5>

### Sysco Holdings SVP, CCO Garrett Reports Merger Conversion
- Summary: Sysco Holdings SVP, CCO Garrett Reports Merger Conversion
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQaE5PSTNUaHlzRWJmMDRoV29zSV8yY0p0a2lrM3pqZWgyUmhpOVVsVGh3QTJQcU1MaUI1aFhMblpjdkpZTkhBVm02TDBnaEh6ekN6cmRCdk9TZVp2SGt3LUNoRHlxQW5MWmM3aEg5TzBJSm5rMnZfNjFDWl9Id0Rnc3ZXd1hxR0FiemJfRDlGZ3RDTmp5VVZWRjZBYzZWenpQalBXdWNEVkRqYUJjWkJUV3l3?oc=5>

### Sysco Holdings’ Ondrof Acquires 5,320 Shares in Merger
- Summary: Sysco Holdings’ Ondrof Acquires 5,320 Shares in Merger
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPekszNG9haGhSbHlCdVNmQ2hvUndlZ3hYdHYyVEk0VHA5Nm95N2hObV9wemhnQWI2VG1OZTVNbmxSMXpCZnRwQld6a2UzMWJHYkdkWndXb1pPOUhVUF9SN2xBMWhscnRIZy15VTdabkZQc0dpQnRrUENVS0xJQzM5a1lLOTVpbzJFdUw5clk3Q09PVW1zT3ZsdXp5anlqN2FiSzhRanZ1WWdwSVVnTXc5SzRB?oc=5>

### Sysco Holdings SVP Higgs Acquires 37,828.18 Shares in Mergers
- Summary: Sysco Holdings SVP Higgs Acquires 37,828.18 Shares in Mergers
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNRmFDck1zTktWdkNHWmNQUklObVRGcXg1bTU1MExUQ3R2OTRJdkNSWEt0bkJLcWQzQXgxVjlKTmg4QmtfNWlqZEZLd0d0YXktUHFseGR4SWhsZFNuMkF1Y2J1LWR1YUZBVFlyYmJkR0hLblY2RVBYSWgtUHM3NEFRRUR3V0VQS3JCNjJzNWRUdkhpQ3g1aUdjaWJZZ0ZzQTNjbG1hczd5N1F3U0Y0dVBOMDV3?oc=5>

### Sysco’s DeBiase Disposes of 11,810.794 Shares in Merger
- Summary: Sysco’s DeBiase Disposes of 11,810.794 Shares in Merger
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQdjhPQmZHeDJmS3lrUVpLQzFSYVVMOFU2Qm51RjZDWTd2VkZDRG5ZUjE0ZlpmN1M1cjh5eUxadVEzUGt2VURFRElTOUoxdkg2NGVuY1hyTUdhQ05KNGVhN3oxVmhCLWF6SGhiVUlEUXRQQ1hCWUlaWktlSmJySUdweTIyYXhVSlhrRTI5SzFDMG4wRG1Rd0hNblNvNXJfZjFIa1NUQUZB?oc=5>

### Sysco’s Higgs Disposes of 23,709.18 Shares in Merger
- Summary: Sysco’s Higgs Disposes of 23,709.18 Shares in Merger
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPR2pYMDRORzRKNDJsak5Lemh2dEd3UHR4c0NZWno0SmNmMzZFa1NjZ2NGd2FUZ2p4SXozVDZPeHZZWUw2YlZZWUpHS215c094RF9FaGhudjI0VGl6Y1NCTVFxWG9JZWdmY2V4R3JnUk1SZzdIOWdOUHlWUkZWT01KeV9kWEVfZmgwRFRva05ULWhuODhIbVN2c2xEckdsNTBxYkpNUS13?oc=5>

### Sysco’s Schott Disposes of 27,425 Shares in Merger
- Summary: Sysco’s Schott Disposes of 27,425 Shares in Merger
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNbS03T2t1WUhzckJLcnc1cmVkTGFpQnNfczVmRzVveWxBUFZEYnJFVW1hM1REbXN5QlhPV2llc2J3bTljSXR1Wlh5U2tHX2UtZDVlTzhzUFQ3em93WjNJd1l4ci1rLUsyckdQVWZqNzk2NFdfMzlWOXIwZUJyMGd4anpwN1g3RkgyeG1EM1F0aHRSaU1yWlRGdUViekZQbUw1V05IOVJn?oc=5>

### Sysco’s Advani Reports 13,595.158 Shares Converted in Merger
- Summary: Sysco’s Advani Reports 13,595.158 Shares Converted in Merger
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPYkJla2xYWXlHOVR2eXZPbTRqeER5TnBWeGxfVEl0U0RFS3AwLXFnblZDNDRKXzV4SjVWbDg4UHd1UmFNWmthOHk4REg3VFhWeDZ0OUJabV9rTEVob1BMOVZfRmcwMGlMWE1MblQ0R1NrZzlfU3ZjbnA3N1VrRDZTQzZ5TWozandnT3p2UFFYR0hyV0hXLVBBWEc0V0t4dEpwNEVDaGpR?oc=5>

### Sysco Director Disposes of 8,418 Shares in Merger
- Summary: Sysco Director Disposes of 8,418 Shares in Merger
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPUGdBdURUejlOYmFROXFHNTJVZFJWaE8wQTBQMFBWUVBCeVNTcTVObEhYS2RhY1FaLVVzbzFkOE5Wb2pmODM3WE80aWxWaGtIZkJuRGdDRU5vMFVzeWZleFhLNFJKZEFab3ZZMlE5MHdac0ZPa1E0bVY0WmgxdlA3ZTlDdEpvc0VRWTVhSFFyby1va3hWeUJfcXNHVnhzTm51TDJKTHFR?oc=5>

### Sysco (SYY): New insider Melissa Kersey claimed no ownership of stock in the company (SEC Form 3)
- Summary: Insider Melissa Kersey disclosed no stock ownership.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNUkZmOFpXZDh5TEozY1VndWx0UFVnOVpVSXBXNlZOUV9KSHNId1U5clQ5TkNMb19FcDF4VHdKZGFKVHIzdXdLU3FVdmJ6dUNiQnkzU29NVjFnbDA0cTJMaElNWHR0OEtqd2lJV3NoSkZaeUw5LVE0VVZIR1ZZRGhlRDdwMEcxUC1lVGZhOTVCYUhMdjJpVFRzblptUWIxdnptcmdFaw?oc=5>

### SYY: Sysco Corporation filed SEC Form 8-K: Completion of...
- Summary: Sysco filed an 8-K reporting a completion event.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOM2pmN0dqYWxtSDBtanZ1d1dESEI0WWZMLW82WHFIMXlldHpRSjk4TkN4RjlsUUhDZTl4QzlRdE1nTUtYTldDdzdaenRnQVJKSFZxLUFWR05HdVo1c2ZQOWRPWk1IcE96djdDODlnUE9mSk1mY0NFM0dqMGwzMzVRWE11Mll0MFlhQkxBaE44RkQ3ZUxZX0dzS2dyNXlQaVROLWhPbUFQcDFVYml5?oc=5>

### Sysco Holdings (SYY) executive Kersey returned to the company 23,381 shares
- Summary: Executive Kersey repurchased 23,381 shares of Sysco stock.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOR2h5SXQ3N0czVTFsRGVraWxxLVFKc0ExNEhJWmNtcno1N2g1a1ltcG9VbWJBZmpYZTc4dUNtZS12TTgyRW8xYkNzbXptMDNFcWNBeElVVUhGVTBIODNQelFNWDA4eDU3aFZic1d3WmNvYW02VXlDNVhEYUxFWHhnX1ZIZ2lNZVZBQWZid2MtYTNTay1DbnNqUHd0S0p5aksz?oc=5>

### Sysco Director Brutto Returns Shares in Mergers
- Summary: Director Brutto repurchased shares during merger activity.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPLXFUeld0LXMtM0x6SlpmbEhqRDh2eWJiVmFGRU9iS0VTazgzVEt6N1N5dlppeHJkOVVPY0h3MmUtemxURU5ISmVVeXlwTUloRmhHVWtsSUpoblhKbmhPT1FxN21NMl9tcDA2MkZQcjY5azB2UnJKc3g1WVY5MU9KaUt6ZVljR0xNOGF3ak1pdXhJSmVZQXVPVHRCWDVzSTVXVDg1YjVR?oc=5>

### Sysco Holdings (SYY) director Talton returned to the company 13,182.5 shares
- Summary: Director Talton repurchased 13,182.5 shares of Sysco stock.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOSFhOUGFoOS1DRjhsMTdWdkplc1JvQXpNYWRrQ0h2dXBJRnBjb3pGclpVV1FmM05wU2k1NlJiVVF2YUFjTmpKWGJfbUxVRWh6UUdIVkNZdmozSThuU255Mk1mbGFKbEtTRjhETG5mczBvSGxlSHV6NFlfenprX09zRVQ5dmFabkxTWW9MTmZMMm1jY3p5RmZreUNqU3p0MEQwdU9qNkxvMXRHZHVTZlkw?oc=5>

### Sysco Holdings (SYY) director Paul returned to the company 15,814 shares
- Summary: Director Paul repurchased 15,814 shares of Sysco stock.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOaXVCdjBJQUd3WmpEMlMzTjJ1a3YtU2NpTjh6bnExQkJsNFZXb1gzQWR0eS1KQmszS2FsSmFsLU5nZXNmY3hUMzZyX09IRGRQaTY3R082OHl2UW4wTGcyUUU2cGFoZ2xGTk4tTzdSQmJZNzQyNDJlNllLVjM5SzRrS0k4ZXB2WjRHZzc2X0J6eEhRMWFqUTJDQXJSWlJ3QzcydFZkbm00SlR1SDg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SYY** | **21.09** | **9.57** | **11.28** | **2.80** | **38,722,019,328.00 USD** | **7.82** |
| USFD | 30.80 | 5.46 | 15.22 | 2.10 | 23,669,766,144.00 USD | 43.70 |
| PFGC | 44.46 | 3.46 | 14.45 | 5.50 | 17,607,174,144.00 USD | 21.80 |
| CHEF | 50.64 | 7.01 | 21.54 | 11.20 | 5,128,621,568.00 USD | 86.06 |

Peers fetched as_of: 2026-12-18; SYY reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 21,744,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 526,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/96021/000009602126000050/syy-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMingFBVV95cUxPYnZrSEt5ZTdDV0sydnNNdGVyRGhZZ3E4RWZMay1wVXlfam8zdU5RRGNERUU4Zm10RENSX19tVzZiRDBkWkQ1eEdKTGdEWHo5MkRQWFNJWFFWeW9IbHlxbE42cWZCNHZGbXFpMVBtRXc5TUdfdWlobDFTZHpKT3hQbDluWVRwUGRvQUJXcjlZTE9ScENzQW1xc3NCY1E4Zw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNRVl6dUdTZWZGUXoyMDJLUVZNWjFRaUJrRWZHbGtRX3BNOWNVem9kVW9ZME9wUURPb3BQT1hLN2x4Nkp6blhCYXhlUUNiRjNrWnpZdEtmSE1sNkw5MFNzQ2J4Y0xRa2o1RDltTUZiQ3RFZzFFbjZKSXEyV1RyeDA1ajgyWkdiaUpXbHNrc1BQdzI4RVh1NEJtZWtmWlNGV3lLSGFfTE5qVTZYcENJczg1Z0xmVThWMExRTElZQkZPLU5VeXlJR3dUWERWZ1BaaFczT2xwWUVB?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQSDh5UDhHVTZCRURyMVhMSXROS0JDWWNIQ2VlTFRQUHdDMFhYWENWMHJOTGktZ2o0dnV0SlFjRHZVaG5nclp4c1JFeFEzcXZxLU84UWVXVllXenVpZWlUVVQtZTFjTTMzOThlUm0zM2lFV192aXc2cW56S0xvVndmd0p1S0RnUmNSekZfTTlFX0tFV1VPTlQ4c0ZWd0d3RFdoM0Q4?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQNks3dHUwd2lkTksxYnJnNVo4Zm5KcDI5T014a3dreWh0OHpsWHAzMEFzU01ua1pqRUgxZ3RmUGJPYUpPWkJkR2UtTTlzQjYyNUJ6YTJlNUJwS0I1SkNjLWw4WGV0RTVfZHFEa1VGU1kxMW8zVGQxVUhCTlBtakRnOG51OWpVOXFrUW9RY0lBbUhoSDVqQk5aLVNPd1VHSndNWEd1cnhBWUhQX1lzOWpOUmd3?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQaE5PSTNUaHlzRWJmMDRoV29zSV8yY0p0a2lrM3pqZWgyUmhpOVVsVGh3QTJQcU1MaUI1aFhMblpjdkpZTkhBVm02TDBnaEh6ekN6cmRCdk9TZVp2SGt3LUNoRHlxQW5MWmM3aEg5TzBJSm5rMnZfNjFDWl9Id0Rnc3ZXd1hxR0FiemJfRDlGZ3RDTmp5VVZWRjZBYzZWenpQalBXdWNEVkRqYUJjWkJUV3l3?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPekszNG9haGhSbHlCdVNmQ2hvUndlZ3hYdHYyVEk0VHA5Nm95N2hObV9wemhnQWI2VG1OZTVNbmxSMXpCZnRwQld6a2UzMWJHYkdkWndXb1pPOUhVUF9SN2xBMWhscnRIZy15VTdabkZQc0dpQnRrUENVS0xJQzM5a1lLOTVpbzJFdUw5clk3Q09PVW1zT3ZsdXp5anlqN2FiSzhRanZ1WWdwSVVnTXc5SzRB?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNRmFDck1zTktWdkNHWmNQUklObVRGcXg1bTU1MExUQ3R2OTRJdkNSWEt0bkJLcWQzQXgxVjlKTmg4QmtfNWlqZEZLd0d0YXktUHFseGR4SWhsZFNuMkF1Y2J1LWR1YUZBVFlyYmJkR0hLblY2RVBYSWgtUHM3NEFRRUR3V0VQS3JCNjJzNWRUdkhpQ3g1aUdjaWJZZ0ZzQTNjbG1hczd5N1F3U0Y0dVBOMDV3?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQdjhPQmZHeDJmS3lrUVpLQzFSYVVMOFU2Qm51RjZDWTd2VkZDRG5ZUjE0ZlpmN1M1cjh5eUxadVEzUGt2VURFRElTOUoxdkg2NGVuY1hyTUdhQ05KNGVhN3oxVmhCLWF6SGhiVUlEUXRQQ1hCWUlaWktlSmJySUdweTIyYXhVSlhrRTI5SzFDMG4wRG1Rd0hNblNvNXJfZjFIa1NUQUZB?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPR2pYMDRORzRKNDJsak5Lemh2dEd3UHR4c0NZWno0SmNmMzZFa1NjZ2NGd2FUZ2p4SXozVDZPeHZZWUw2YlZZWUpHS215c094RF9FaGhudjI0VGl6Y1NCTVFxWG9JZWdmY2V4R3JnUk1SZzdIOWdOUHlWUkZWT01KeV9kWEVfZmgwRFRva05ULWhuODhIbVN2c2xEckdsNTBxYkpNUS13?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNbS03T2t1WUhzckJLcnc1cmVkTGFpQnNfczVmRzVveWxBUFZEYnJFVW1hM1REbXN5QlhPV2llc2J3bTljSXR1Wlh5U2tHX2UtZDVlTzhzUFQ3em93WjNJd1l4ci1rLUsyckdQVWZqNzk2NFdfMzlWOXIwZUJyMGd4anpwN1g3RkgyeG1EM1F0aHRSaU1yWlRGdUViekZQbUw1V05IOVJn?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPYkJla2xYWXlHOVR2eXZPbTRqeER5TnBWeGxfVEl0U0RFS3AwLXFnblZDNDRKXzV4SjVWbDg4UHd1UmFNWmthOHk4REg3VFhWeDZ0OUJabV9rTEVob1BMOVZfRmcwMGlMWE1MblQ0R1NrZzlfU3ZjbnA3N1VrRDZTQzZ5TWozandnT3p2UFFYR0hyV0hXLVBBWEc0V0t4dEpwNEVDaGpR?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPUGdBdURUejlOYmFROXFHNTJVZFJWaE8wQTBQMFBWUVBCeVNTcTVObEhYS2RhY1FaLVVzbzFkOE5Wb2pmODM3WE80aWxWaGtIZkJuRGdDRU5vMFVzeWZleFhLNFJKZEFab3ZZMlE5MHdac0ZPa1E0bVY0WmgxdlA3ZTlDdEpvc0VRWTVhSFFyby1va3hWeUJfcXNHVnhzTm51TDJKTHFR?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNUkZmOFpXZDh5TEozY1VndWx0UFVnOVpVSXBXNlZOUV9KSHNId1U5clQ5TkNMb19FcDF4VHdKZGFKVHIzdXdLU3FVdmJ6dUNiQnkzU29NVjFnbDA0cTJMaElNWHR0OEtqd2lJV3NoSkZaeUw5LVE0VVZIR1ZZRGhlRDdwMEcxUC1lVGZhOTVCYUhMdjJpVFRzblptUWIxdnptcmdFaw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOM2pmN0dqYWxtSDBtanZ1d1dESEI0WWZMLW82WHFIMXlldHpRSjk4TkN4RjlsUUhDZTl4QzlRdE1nTUtYTldDdzdaenRnQVJKSFZxLUFWR05HdVo1c2ZQOWRPWk1IcE96djdDODlnUE9mSk1mY0NFM0dqMGwzMzVRWE11Mll0MFlhQkxBaE44RkQ3ZUxZX0dzS2dyNXlQaVROLWhPbUFQcDFVYml5?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOR2h5SXQ3N0czVTFsRGVraWxxLVFKc0ExNEhJWmNtcno1N2g1a1ltcG9VbWJBZmpYZTc4dUNtZS12TTgyRW8xYkNzbXptMDNFcWNBeElVVUhGVTBIODNQelFNWDA4eDU3aFZic1d3WmNvYW02VXlDNVhEYUxFWHhnX1ZIZ2lNZVZBQWZid2MtYTNTay1DbnNqUHd0S0p5aksz?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPLXFUeld0LXMtM0x6SlpmbEhqRDh2eWJiVmFGRU9iS0VTazgzVEt6N1N5dlppeHJkOVVPY0h3MmUtemxURU5ISmVVeXlwTUloRmhHVWtsSUpoblhKbmhPT1FxN21NMl9tcDA2MkZQcjY5azB2UnJKc3g1WVY5MU9KaUt6ZVljR0xNOGF3ak1pdXhJSmVZQXVPVHRCWDVzSTVXVDg1YjVR?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOSFhOUGFoOS1DRjhsMTdWdkplc1JvQXpNYWRrQ0h2dXBJRnBjb3pGclpVV1FmM05wU2k1NlJiVVF2YUFjTmpKWGJfbUxVRWh6UUdIVkNZdmozSThuU255Mk1mbGFKbEtTRjhETG5mczBvSGxlSHV6NFlfenprX09zRVQ5dmFabkxTWW9MTmZMMm1jY3p5RmZreUNqU3p0MEQwdU9qNkxvMXRHZHVTZlkw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOaXVCdjBJQUd3WmpEMlMzTjJ1a3YtU2NpTjh6bnExQkJsNFZXb1gzQWR0eS1KQmszS2FsSmFsLU5nZXNmY3hUMzZyX09IRGRQaTY3R082OHl2UW4wTGcyUUU2cGFoZ2xGTk4tTzdSQmJZNzQyNDJlNllLVjM5SzRrS0k4ZXB2WjRHZzc2X0J6eEhRMWFqUTJDQXJSWlJ3QzcydFZkbm00SlR1SDg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
