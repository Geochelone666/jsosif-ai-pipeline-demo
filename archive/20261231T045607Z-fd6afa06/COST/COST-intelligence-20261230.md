# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:01:31.006156+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 0, 'ai': 12, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 11 named publishers; 2 exact duplicates; 18 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1053.8300 |
| Return 1D (%) | -0.2839 |
| Return 1W (%) | 0.6937 |
| Return 1M (%) | -2.3988 |
| Return YTD (%) | 26.3799 |
| Return 1Y (%) | 25.8967 |
| Annualized volatility (%) | 20.3301 |
| Beta vs SPY | -0.1042 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2390 |
| Downside deviation (rf=0, %) | 13.4924 |
| Sortino (rf=0) | 1.8669 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0814 |
| Tracking error vs SPY (%) | 26.7978 |
| P/E (trailing) | 48.08 |
| P/B | 19.60 |
| EV/EBITDA | 31.42 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 42.05 |
| Gross margin (%) | 12.64 |
| Operating margin (%) | 3.75 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.22 |
| MA50 | 1041.9526 |
| Close vs MA50 (%) | 1.1399 |
| MA200 | 962.3129 |
| Close vs MA200 (%) | 9.5101 |
| RSI (14, Wilder) | 52.0250 |
| MACD (12,26) | 0.2068 |
| MACD signal (9) | 1.0452 |
| MACD histogram | -0.8383 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1053.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2839 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6937 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.3988 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.3799 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.8967 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.3301 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4924 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8669 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0814 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7978 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1042 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2390 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 42.0451 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.6370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7480 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2169 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 48.0762 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.0250 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8383 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.1399 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.5101 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco (COST) Stock May Look Fully Priced Following Tariff Refund Price Cuts
- Summary: Tariff refunds may boost Costco stock, suggesting potential upside.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxONWlmb1llb05DeHRJSE9aYk1MaEhNSkZHc21ILXdMRGJaTUpsaHBrV2Z4RV91S3Z0Q0IzUmpHQkx3VXRwSzdnOGE4dzA4QXlKYlh1VG1CVWZJUEhUbXl2VWVCVVdIQ1FRRHdTclFZRFN5aUgxbV94UVdsdksyUmFLMnFNOTZfNi1IZ3hTdG1mazVmNDF6OEE?oc=5>

### Costco's Hot Dog Combo Still Costs $1.50, but $1,000 in the Stock a Decade Ago Has Grown to More Than $7,000
- Summary: Hot dog combo price unchanged, stock growth highlights value.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTC1TcVlQZ1RJSFduQWZPYzJuVDlBcUwyNzBXN2NEMDgzWjNLWWNVcWpqazAxaGNVcTVrczc1eDhIWE04eS10WkxOSWp6aERROUFSZTk3dUl2RkpabzNrXzJYOFFaTF9OSHNpMGdZaTRCX29wVW12Yy1IbkVCR0N6UWdXWTFzOVBWMnJUdl9tX1N4aGgySl9QZzdXcmxHZk94NUlKd2hLSWY2RVZBblZWVGYtOWhXS2JXQXlhUjhmcUJWUEtKOW92cUlyWDAyZTNTRFJoNWRXZUZFNTQ1Mmc?oc=5>

### COST Stock Investors — And Costco Shoppers — Get a Surprise From Tariff Refunds
- Summary: Tariff refunds surprise investors and shoppers, supporting stock.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNN1BKR3hXckRsWDRFR3BFMTMwR1JvZU9yRVQybmFNRFNpWmdfNTdLLXRnNnBfUUMyNkVwMXdVcVBBemRObTlRTWxjbEV5dG54YUZTeHBaWWpCZlE3YS05QVVPWGhYYUppcG1VbmR1eTZlSHFwai1FWWlQaDhsejJ0VERlYnFlY3UzUzJacTBwM0VaMVhjdlZfRE5CbGVuSWYxWFZRVWpid25KX0UyMXB3LVJfR0VoeTc0N0FF?oc=5>

### Costco Wholesale Corp (COST) Stock Price, Quote, News & History
- Summary: Provides current stock price and historical data.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwJBVV95cUxNby05NERESjM4U3M0WHhkNnFGMTdORzQ0LW1KcmZkdkVJMHdCTU1Ud01ucHZNQ3EzNGxLSTVwM1ZWckRQM0hMb2JmZzM4eTlEaDNJUzZpT0RsUTJMdWFsY2Myc09kbXM2TkROdHR1UlRtdTFNaWl5STU5T21GLVktbENNVU5QNHlfNVpCQzNvU1dGX1pZZWZjaWJZLV9qbHZZOC01R3l4U0NSUXpxV0J0YXJ1MVgtLXlwN2g5eFR3SmJuVW5tM002c0JtdTRFVjdoQm1BeEtobnUzRHp3MW5VUHN4azBPdVR4ZGtHNnhOSEF3WTVMbUdBQVIxbGhMMXE1blJCOTZSUEJzd0UydE9oZ2FqVXhZNHVvUW5FRzJSYVV4ejNfSUNicGtBWDdqUHM?oc=5>

### Costco’s Hot Dog Combo Still Costs $1.50, but $1,000 in the Stock a Decade Ago Has Grown to More Than $7,000
- Summary: Hot dog combo price unchanged, stock growth highlights value.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwJBVV95cUxNamtOWUp1Q3I0Q1QwbkVoVXlkVWFNT3ozdFpfd0dFWGFXWXRBVGFzQVgxNWpBcGtSN0VGUlZFWTdVc3ZHRmJTenVLdEo5Z0FnWFd2UWRsVU51RER3NnVxQXFaeGR6ZXRNNkRlZ1pmekphSlFjekE3NkN4a1MxVU9XV2tXUDNpamNYWlAybHBfMGtlaHJNRnlPYmw2S055XzE4Rzd0SEhKR0hrdUZadU9jRFBxdHVmUThjQVpYUnNjLUZPTFdlNlQtT2p4aFVmVFRibG0tenhHc2JTMUE2aHZscEpUbXFkcGhRNkNWT09zQ0xKXzlGeFE3U05xVG1fNnlwSWJBTG9CalNCVjE5TE1ld0NrRQ?oc=5>

### Costco Director Denman Gifts 150 Shares to Charity
- Summary: Director Donates 150 shares to charity, reflecting goodwill and corporate responsibility.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPLWdmTTMtV2tuZXFYT01BS2JVc2JfdUFZQ0o2aHBlXzBCMEJTY0dIZWZxazFqVThCeWdZd0pXaUlZMktaVVc0LWthYXRyZEl2dzNuOHJvM3lRdlhtRXlnZ2M2RExhX2NiZ1BLVmw0SDN0eDIzOF9tYUloa2hUXy1nbWE0RXk5S05udWIwa19nUDdET2o5NURUM09uSVpqcWJxNEh5M25DVjJfa0I2TWRROThGUnlhUQ?oc=5>

## HEADWINDS

### Michael Burry Is Now Short Costco and Apple. Wall Street’s Safest Stocks Have a Valuation Problem
- Summary: Burry’s short position signals potential valuation concerns for Costco.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPMDdMRjd4dnBGT3JrMVU4dTNzaUlKNjIyeGY3eWJxZlhLM1NJNkpUdjFFWV94VkRzQi15R1pFbGwzTHZMTmZGendxOENndmd4MkFxcF96cjN2THlJRVNMZzFlWXpudUprNGp4N1VRRTZlcUhxSV9qMUdoVl9jTzVyMElvYjF3Uy1hYi15MndELS1rdVYwc2NMZm9vSQ?oc=5>

## CATALYSTS

### Is It Too Late To Buy Costco Stock?
- Summary: Questions the timing of investing in Costco stock, reflecting market sentiment.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOWEhvd1UyREVITHYtci1FRjVES1pRdUVOVXY0QlRCTHZTOVFub05aS2FZWjNDNXpfcGNJRGlUMndhRWw2Rkp4bVMycW1sSkhfWWtPS05jdE9UNkF6M3lLQ1dhdjNiT0xwYk5FalJNa0N5OXhYejFMLWdzb185NGxaNkFtYTJtcUYyaldhbmFGRVp5T2w2NllpZkZLcw?oc=5>

### Costco (COST) Paid $944 for Its Own Stock; Now Near $1,057
- Summary: Costco repurchased shares at $944, boosting share price to ~$1,057.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxNb2FtaFd5MzBVN09pSHNsY3BDWVQxcjd0WEltWTdQMGVJa0lQSl9KUzVxSEtiZ1hyUnlBMkl5cmpVZTF3aWREMDNXMVdTUVozU2RYMHpzR0twdzJOZTdFV2xwUlFOcVg0RkZuTmgxQ1N0R1Q0anRQVTVMNTZUaHUxWWpyMA?oc=5>

### Costco Wholesale (COST) Up 0.4% and Still Undervalued
- Summary: Costco shares rose 0.4%, analysts note undervaluation.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOVFI0dEdKRXpRaGh5d3RsYTBBTVB5anY1Y0I0TzVGa0o1WkR0S0xsRjZ3Qk1wMFQ0b3ZPM3Rpa0tfblh0SmN5Vjk0dm9SYmMwR1Z1N1h1WVFmNjQ1Tms0WnR5bXNXZUJGOEowU2hKcTRBU3Z4d1ZRM1FZQ2JnRTlDamNnLU5RLU0ydGx3TkRtaTRLZw?oc=5>

### Can Costco's AI-Powered Digital Push Unlock Its Next Growth Phase?
- Summary: Costco explores AI-driven digital initiatives to boost member engagement and sales, potentially driving future growth.
- Date: 2026-12-28 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOcUxIMjRXcWlJNWs5MHdya1pBUTg5QnRkNjZHSmJGM1B4OXdwQ3drNXpMS1VlT3BvSk5qb3NiUkwwS3RJdGJReXI1ZUlYdlZ1RkFRYno2WTE0T1h3bG5BakJEWW1RWkpDQzlodkJCcUFlWXBJY3A2YlhFMW9VR1RTaTJ3R28wOFAyTHV5a3Z5bzIzUm9jTW1uQ0lUWWNNUUNtRUVnY2JKNGxpNXB4WFlFNGFwaTlEWE5aOGh4eWxR?oc=5>

## RISKS

### Costco Stock Is Facing a Crucial Year Ahead. Here’s Where It Could Be by the End of 2027
- Summary: Future outlook highlights potential challenges through 2027.
- Date: 2026-12-29 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPbEg2ZjlBMnR3ZVdOWjAzdTN3VjFGdEstZGQ3TDFtVTNOY0lld01qR3J0SDE2T2VJNTJfeUNJcDZKTXM1UEl0VnhyUFVJQVhOYWlRYThPdGl2RGFwUnducXoxSWFlejRCekh3dWJsS1EzQ1lIUExIY1otOGZuZS12enVQUC10dFdpeUlhSzNVMmd3aWJMeGx1VkliNjEzUy1feUs2Z285RnlmMEdEc04xdElmb2tQdWtYeUx1ZUVQcWoyWjRubjUwd1ZR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **48.08** | **19.60** | **31.42** | **12.60** | **467,661,553,664.00 USD** | **25.90** |
| WMT | 47.06 | 9.75 | 22.94 | 5.20 | 976,347,398,144.00 USD | 11.09 |
| TGT | 14.40 | 3.90 | 9.74 | 7.10 | 71,718,887,424.00 USD | 68.24 |
| BJ | 18.13 | 4.89 | 14.09 | 17.50 | 11,793,947,648.00 USD | 3.66 |

Peers fetched as_of: 2026-12-30; COST reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-16
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,514,000,000.00 USD; period 2026-08-31/2026-11-22; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000185/cost-20261122.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilgFBVV95cUxONWlmb1llb05DeHRJSE9aYk1MaEhNSkZHc21ILXdMRGJaTUpsaHBrV2Z4RV91S3Z0Q0IzUmpHQkx3VXRwSzdnOGE4dzA4QXlKYlh1VG1CVWZJUEhUbXl2VWVCVVdIQ1FRRHdTclFZRFN5aUgxbV94UVdsdksyUmFLMnFNOTZfNi1IZ3hTdG1mazVmNDF6OEE?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTC1TcVlQZ1RJSFduQWZPYzJuVDlBcUwyNzBXN2NEMDgzWjNLWWNVcWpqazAxaGNVcTVrczc1eDhIWE04eS10WkxOSWp6aERROUFSZTk3dUl2RkpabzNrXzJYOFFaTF9OSHNpMGdZaTRCX29wVW12Yy1IbkVCR0N6UWdXWTFzOVBWMnJUdl9tX1N4aGgySl9QZzdXcmxHZk94NUlKd2hLSWY2RVZBblZWVGYtOWhXS2JXQXlhUjhmcUJWUEtKOW92cUlyWDAyZTNTRFJoNWRXZUZFNTQ1Mmc?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNN1BKR3hXckRsWDRFR3BFMTMwR1JvZU9yRVQybmFNRFNpWmdfNTdLLXRnNnBfUUMyNkVwMXdVcVBBemRObTlRTWxjbEV5dG54YUZTeHBaWWpCZlE3YS05QVVPWGhYYUppcG1VbmR1eTZlSHFwai1FWWlQaDhsejJ0VERlYnFlY3UzUzJacTBwM0VaMVhjdlZfRE5CbGVuSWYxWFZRVWpid25KX0UyMXB3LVJfR0VoeTc0N0FF?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFBOM2dhNGNmR0pNVEdQSVItbU94eXByMFc4MXAtZG14Sm02aDhLU21BU1RDaDZtSTBBcExvc2lhZDROdnhwMGs5YTFfaDdZd2JLTjcydy1zcWg?oc=5
- https://news.google.com/rss/articles/CBMirwJBVV95cUxNby05NERESjM4U3M0WHhkNnFGMTdORzQ0LW1KcmZkdkVJMHdCTU1Ud01ucHZNQ3EzNGxLSTVwM1ZWckRQM0hMb2JmZzM4eTlEaDNJUzZpT0RsUTJMdWFsY2Myc09kbXM2TkROdHR1UlRtdTFNaWl5STU5T21GLVktbENNVU5QNHlfNVpCQzNvU1dGX1pZZWZjaWJZLV9qbHZZOC01R3l4U0NSUXpxV0J0YXJ1MVgtLXlwN2g5eFR3SmJuVW5tM002c0JtdTRFVjdoQm1BeEtobnUzRHp3MW5VUHN4azBPdVR4ZGtHNnhOSEF3WTVMbUdBQVIxbGhMMXE1blJCOTZSUEJzd0UydE9oZ2FqVXhZNHVvUW5FRzJSYVV4ejNfSUNicGtBWDdqUHM?oc=5
- https://news.google.com/rss/articles/CBMikwJBVV95cUxNamtOWUp1Q3I0Q1QwbkVoVXlkVWFNT3ozdFpfd0dFWGFXWXRBVGFzQVgxNWpBcGtSN0VGUlZFWTdVc3ZHRmJTenVLdEo5Z0FnWFd2UWRsVU51RER3NnVxQXFaeGR6ZXRNNkRlZ1pmekphSlFjekE3NkN4a1MxVU9XV2tXUDNpamNYWlAybHBfMGtlaHJNRnlPYmw2S055XzE4Rzd0SEhKR0hrdUZadU9jRFBxdHVmUThjQVpYUnNjLUZPTFdlNlQtT2p4aFVmVFRibG0tenhHc2JTMUE2aHZscEpUbXFkcGhRNkNWT09zQ0xKXzlGeFE3U05xVG1fNnlwSWJBTG9CalNCVjE5TE1ld0NrRQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPLWdmTTMtV2tuZXFYT01BS2JVc2JfdUFZQ0o2aHBlXzBCMEJTY0dIZWZxazFqVThCeWdZd0pXaUlZMktaVVc0LWthYXRyZEl2dzNuOHJvM3lRdlhtRXlnZ2M2RExhX2NiZ1BLVmw0SDN0eDIzOF9tYUloa2hUXy1nbWE0RXk5S05udWIwa19nUDdET2o5NURUM09uSVpqcWJxNEh5M25DVjJfa0I2TWRROThGUnlhUQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPMDdMRjd4dnBGT3JrMVU4dTNzaUlKNjIyeGY3eWJxZlhLM1NJNkpUdjFFWV94VkRzQi15R1pFbGwzTHZMTmZGendxOENndmd4MkFxcF96cjN2THlJRVNMZzFlWXpudUprNGp4N1VRRTZlcUhxSV9qMUdoVl9jTzVyMElvYjF3Uy1hYi15MndELS1rdVYwc2NMZm9vSQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOWEhvd1UyREVITHYtci1FRjVES1pRdUVOVXY0QlRCTHZTOVFub05aS2FZWjNDNXpfcGNJRGlUMndhRWw2Rkp4bVMycW1sSkhfWWtPS05jdE9UNkF6M3lLQ1dhdjNiT0xwYk5FalJNa0N5OXhYejFMLWdzb185NGxaNkFtYTJtcUYyaldhbmFGRVp5T2w2NllpZkZLcw?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxNb2FtaFd5MzBVN09pSHNsY3BDWVQxcjd0WEltWTdQMGVJa0lQSl9KUzVxSEtiZ1hyUnlBMkl5cmpVZTF3aWREMDNXMVdTUVozU2RYMHpzR0twdzJOZTdFV2xwUlFOcVg0RkZuTmgxQ1N0R1Q0anRQVTVMNTZUaHUxWWpyMA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOVFI0dEdKRXpRaGh5d3RsYTBBTVB5anY1Y0I0TzVGa0o1WkR0S0xsRjZ3Qk1wMFQ0b3ZPM3Rpa0tfblh0SmN5Vjk0dm9SYmMwR1Z1N1h1WVFmNjQ1Tms0WnR5bXNXZUJGOEowU2hKcTRBU3Z4d1ZRM1FZQ2JnRTlDamNnLU5RLU0ydGx3TkRtaTRLZw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOcUxIMjRXcWlJNWs5MHdya1pBUTg5QnRkNjZHSmJGM1B4OXdwQ3drNXpMS1VlT3BvSk5qb3NiUkwwS3RJdGJReXI1ZUlYdlZ1RkFRYno2WTE0T1h3bG5BakJEWW1RWkpDQzlodkJCcUFlWXBJY3A2YlhFMW9VR1RTaTJ3R28wOFAyTHV5a3Z5bzIzUm9jTW1uQ0lUWWNNUUNtRUVnY2JKNGxpNXB4WFlFNGFwaTlEWE5aOGh4eWxR?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPbEg2ZjlBMnR3ZVdOWjAzdTN3VjFGdEstZGQ3TDFtVTNOY0lld01qR3J0SDE2T2VJNTJfeUNJcDZKTXM1UEl0VnhyUFVJQVhOYWlRYThPdGl2RGFwUnducXoxSWFlejRCekh3dWJsS1EzQ1lIUExIY1otOGZuZS12enVQUC10dFdpeUlhSzNVMmd3aWJMeGx1VkliNjEzUy1feUs2Z285RnlmMEdEc04xdElmb2tQdWtYeUx1ZUVQcWoyWjRubjUwd1ZR?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxOLTNEZTNpZ0VDdWN5WUVtX0laOVFVblNQdHUzRDZYdW5Ydk1NSjZpbC1oWGU1dnFOS2UwZ3NuMEpIQ0ZXRHhqRHVtUFMydWVWQlRGdnM3clBqOV9OUmw3R0ltMGhQb19RZXZHd1NKaHI0bFdKYXItRjFaeUdYYmw1cW9FQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
