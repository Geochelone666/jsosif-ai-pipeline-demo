# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:54:22.117950+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 1, 'ai': 11, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 11 named publishers; 1 exact duplicates; 18 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1051.3700 |
| Return 1D (%) | -0.2334 |
| Return 1W (%) | -0.0418 |
| Return 1M (%) | -2.6266 |
| Return YTD (%) | 26.0849 |
| Return 1Y (%) | 26.0849 |
| Annualized volatility (%) | 20.3270 |
| Beta vs SPY | -0.1045 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2466 |
| Downside deviation (rf=0, %) | 13.4890 |
| Sortino (rf=0) | 1.8785 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0817 |
| Tracking error vs SPY (%) | 26.8019 |
| P/E (trailing) | 47.96 |
| P/B | 19.55 |
| EV/EBITDA | 31.34 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 41.95 |
| Gross margin (%) | 12.64 |
| Operating margin (%) | 3.75 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.23 |
| MA50 | 1043.6599 |
| Close vs MA50 (%) | 0.7388 |
| MA200 | 962.7469 |
| Close vs MA200 (%) | 9.2052 |
| RSI (14, Wilder) | 50.9604 |
| MACD (12,26) | 0.3247 |
| MACD signal (9) | 0.9011 |
| MACD histogram | -0.5764 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1051.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2334 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.0418 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.6266 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.0849 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.0849 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.3270 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4890 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8785 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0817 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.8019 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1045 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2466 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 41.9469 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.6370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7480 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2268 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 47.9640 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.9604 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5764 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.7388 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.2052 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Stock (COST) Climbed 23% in 2026 — Here’s What Wall Street Sees Next
- Summary: Costco Stock (COST) Climbed 23% in 2026 — Here’s What Wall Street Sees Next
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPN1ZkU0RuVVZ2XzR2dTlPTXVsTTBURWdIVVdfblVGdXd6d3RfTFJ4a2pmSDVKR2t3ZmRaOG9oT01naXg3cVRGdmFMSXZzcDBreEtMUGdpaUZHd2NHYVlsNDIteGh0U05JakItd2NsUlJvc3hvdXZnTk9YQksyX0Rzc2NGbVZqb2pTWDhxVFdWV2dJRGhDZTJGNERn?oc=5>

### Costco Stock Is Facing a Crucial Year Ahead. Here’s Where It Could Be by the End of 2027
- Summary: Speculation on Costco’s stock trajectory through 2027, highlighting potential growth drivers and risks.
- Date: 2026-12-29 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPbEg2ZjlBMnR3ZVdOWjAzdTN3VjFGdEstZGQ3TDFtVTNOY0lld01qR3J0SDE2T2VJNTJfeUNJcDZKTXM1UEl0VnhyUFVJQVhOYWlRYThPdGl2RGFwUnducXoxSWFlejRCekh3dWJsS1EzQ1lIUExIY1otOGZuZS12enVQUC10dFdpeUlhSzNVMmd3aWJMeGx1VkliNjEzUy1feUs2Z285RnlmMEdEc04xdElmb2tQdWtYeUx1ZUVQcWoyWjRubjUwd1ZR?oc=5>

### Costco's Hot Dog Combo Still Costs $1.50, but $1,000 in the Stock a Decade Ago Has Grown to More Than $7,000
- Summary: Hot dog combo price unchanged, stock growth highlights value.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTC1TcVlQZ1RJSFduQWZPYzJuVDlBcUwyNzBXN2NEMDgzWjNLWWNVcWpqazAxaGNVcTVrczc1eDhIWE04eS10WkxOSWp6aERROUFSZTk3dUl2RkpabzNrXzJYOFFaTF9OSHNpMGdZaTRCX29wVW12Yy1IbkVCR0N6UWdXWTFzOVBWMnJUdl9tX1N4aGgySl9QZzdXcmxHZk94NUlKd2hLSWY2RVZBblZWVGYtOWhXS2JXQXlhUjhmcUJWUEtKOW92cUlyWDAyZTNTRFJoNWRXZUZFNTQ1Mmc?oc=5>

### Costco (COST) Stock May Look Fully Priced Following Tariff Refund Price Cuts
- Summary: Tariff refunds may boost Costco stock, suggesting potential upside.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxONWlmb1llb05DeHRJSE9aYk1MaEhNSkZHc21ILXdMRGJaTUpsaHBrV2Z4RV91S3Z0Q0IzUmpHQkx3VXRwSzdnOGE4dzA4QXlKYlh1VG1CVWZJUEhUbXl2VWVCVVdIQ1FRRHdTclFZRFN5aUgxbV94UVdsdksyUmFLMnFNOTZfNi1IZ3hTdG1mazVmNDF6OEE?oc=5>

### Costco Wholesale Corp (COST) Stock Price, Quote, News & History
- Summary: Provides current stock price and historical data.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwJBVV95cUxNby05NERESjM4U3M0WHhkNnFGMTdORzQ0LW1KcmZkdkVJMHdCTU1Ud01ucHZNQ3EzNGxLSTVwM1ZWckRQM0hMb2JmZzM4eTlEaDNJUzZpT0RsUTJMdWFsY2Myc09kbXM2TkROdHR1UlRtdTFNaWl5STU5T21GLVktbENNVU5QNHlfNVpCQzNvU1dGX1pZZWZjaWJZLV9qbHZZOC01R3l4U0NSUXpxV0J0YXJ1MVgtLXlwN2g5eFR3SmJuVW5tM002c0JtdTRFVjdoQm1BeEtobnUzRHp3MW5VUHN4azBPdVR4ZGtHNnhOSEF3WTVMbUdBQVIxbGhMMXE1blJCOTZSUEJzd0UydE9oZ2FqVXhZNHVvUW5FRzJSYVV4ejNfSUNicGtBWDdqUHM?oc=5>

### Costco’s Hot Dog Combo Still Costs $1.50, but $1,000 in the Stock a Decade Ago Has Grown to More Than $7,000
- Summary: Hot dog combo price unchanged, stock growth highlights value.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwJBVV95cUxNamtOWUp1Q3I0Q1QwbkVoVXlkVWFNT3ozdFpfd0dFWGFXWXRBVGFzQVgxNWpBcGtSN0VGUlZFWTdVc3ZHRmJTenVLdEo5Z0FnWFd2UWRsVU51RER3NnVxQXFaeGR6ZXRNNkRlZ1pmekphSlFjekE3NkN4a1MxVU9XV2tXUDNpamNYWlAybHBfMGtlaHJNRnlPYmw2S055XzE4Rzd0SEhKR0hrdUZadU9jRFBxdHVmUThjQVpYUnNjLUZPTFdlNlQtT2p4aFVmVFRibG0tenhHc2JTMUE2aHZscEpUbXFkcGhRNkNWT09zQ0xKXzlGeFE3U05xVG1fNnlwSWJBTG9CalNCVjE5TE1ld0NrRQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Is It Too Late To Buy Costco Stock?
- Summary: Questions the timing of investing in Costco stock, reflecting market sentiment.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOWEhvd1UyREVITHYtci1FRjVES1pRdUVOVXY0QlRCTHZTOVFub05aS2FZWjNDNXpfcGNJRGlUMndhRWw2Rkp4bVMycW1sSkhfWWtPS05jdE9UNkF6M3lLQ1dhdjNiT0xwYk5FalJNa0N5OXhYejFMLWdzb185NGxaNkFtYTJtcUYyaldhbmFGRVp5T2w2NllpZkZLcw?oc=5>

### Costco (COST) Gets a Buy from Telsey Advisory
- Summary: Analyst upgrade to buy may lift investor sentiment and stock price.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPRkJTRzVRV1RsVnZXcmRtUzBXNlR6TjFnOWZxaGVZQ2dhYXZPNUZWUndfZUJSdTFiN3dHakhVRW9Jc2NUdDdnenlHTHptT1ZwWlBHLVRMakp3NVVLX1cxekdJYjFMNEktZmdZd09McWVwTEw2NnZ2LXZqZHVyOW8xR2tnZFloX1hXWmlkamZKY0luUUZ4d1JmclRBTDl5VDdiU2xvTV9KYmxwMXhkTzhCMXdtT1RwOW9yS081MDNGMG54cWJ3UGhj?oc=5>

### Costco Stock (COST) Gets a Buy Rating from Telsey Ahead of December Sales Data — Here’s Why
- Summary: Telsey upgrades Costco to buy, citing strong December sales prospects and solid fundamentals.
- Date: 2026-12-31 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPYkNyU01XaHlnVVRlOER3M2V2ODRuajdJb1BxRkp1bHJyazJERTJIQjVmd3Q2ZlJKR1g0bTVDVklKRWJJSTJ3Sm5jN2hsalJCb0NOVlBzS3h6Z0tUa29ZdVQwdTgycUhpWDQwbXFjNmo0Mi1QVGpqemZuejJVajVhaDhZcUk3UTl3bllwaV9uX1RZMW1pamlLbWpnc3BqN0oyYVBkdGlpR1FzRVI4dHRuM1JUNmtFd0k?oc=5>

### Costco Wholesale (COST) Up 0.4% and Still Undervalued
- Summary: Costco shares rose 0.4%, analysts note undervaluation.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOVFI0dEdKRXpRaGh5d3RsYTBBTVB5anY1Y0I0TzVGa0o1WkR0S0xsRjZ3Qk1wMFQ0b3ZPM3Rpa0tfblh0SmN5Vjk0dm9SYmMwR1Z1N1h1WVFmNjQ1Tms0WnR5bXNXZUJGOEowU2hKcTRBU3Z4d1ZRM1FZQ2JnRTlDamNnLU5RLU0ydGx3TkRtaTRLZw?oc=5>

### Can Costco's AI-Powered Digital Push Unlock Its Next Growth Phase?
- Summary: Costco explores AI-driven digital initiatives to boost member engagement and sales, potentially driving future growth.
- Date: 2026-12-28 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOcUxIMjRXcWlJNWs5MHdya1pBUTg5QnRkNjZHSmJGM1B4OXdwQ3drNXpMS1VlT3BvSk5qb3NiUkwwS3RJdGJReXI1ZUlYdlZ1RkFRYno2WTE0T1h3bG5BakJEWW1RWkpDQzlodkJCcUFlWXBJY3A2YlhFMW9VR1RTaTJ3R28wOFAyTHV5a3Z5bzIzUm9jTW1uQ0lUWWNNUUNtRUVnY2JKNGxpNXB4WFlFNGFwaTlEWE5aOGh4eWxR?oc=5>

### Is Costco a Buy Below $1,100?
- Summary: Analyst discussion on whether Costco is a buy below $1,100, indicating potential upside for investors.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOZ1Y1UjF4WGU4bUJMYXdKcDBaUzNObnpJTHNHZ2JYMWdnMDRvVnJQcnNKdThHcUEyZGZRbXk4SVZBalA5OHNDcXhSajB3MU11SEk2MWRrX1JYRTBna0taSURLOG5fejZyYTZ1Q1JqN3NmMzZyWktMX0NYTFI1cHVhQXRXR3Bxdmt6U0ZyOEJzOHI?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **47.96** | **19.55** | **31.34** | **12.60** | **466,569,887,744.00 USD** | **26.08** |
| WMT | 47.03 | 9.74 | 22.93 | 5.20 | 975,634,694,144.00 USD | 11.52 |
| TGT | 14.27 | 3.87 | 9.67 | 7.10 | 71,057,874,944.00 USD | 66.15 |
| BJ | 18.32 | 4.95 | 14.21 | 17.50 | 11,916,445,696.00 USD | 4.81 |

Peers fetched as_of: 2027-01-01; COST reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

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

- https://news.google.com/rss/articles/CBMimgFBVV95cUxPN1ZkU0RuVVZ2XzR2dTlPTXVsTTBURWdIVVdfblVGdXd6d3RfTFJ4a2pmSDVKR2t3ZmRaOG9oT01naXg3cVRGdmFMSXZzcDBreEtMUGdpaUZHd2NHYVlsNDIteGh0U05JakItd2NsUlJvc3hvdXZnTk9YQksyX0Rzc2NGbVZqb2pTWDhxVFdWV2dJRGhDZTJGNERn?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPbEg2ZjlBMnR3ZVdOWjAzdTN3VjFGdEstZGQ3TDFtVTNOY0lld01qR3J0SDE2T2VJNTJfeUNJcDZKTXM1UEl0VnhyUFVJQVhOYWlRYThPdGl2RGFwUnducXoxSWFlejRCekh3dWJsS1EzQ1lIUExIY1otOGZuZS12enVQUC10dFdpeUlhSzNVMmd3aWJMeGx1VkliNjEzUy1feUs2Z285RnlmMEdEc04xdElmb2tQdWtYeUx1ZUVQcWoyWjRubjUwd1ZR?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTC1TcVlQZ1RJSFduQWZPYzJuVDlBcUwyNzBXN2NEMDgzWjNLWWNVcWpqazAxaGNVcTVrczc1eDhIWE04eS10WkxOSWp6aERROUFSZTk3dUl2RkpabzNrXzJYOFFaTF9OSHNpMGdZaTRCX29wVW12Yy1IbkVCR0N6UWdXWTFzOVBWMnJUdl9tX1N4aGgySl9QZzdXcmxHZk94NUlKd2hLSWY2RVZBblZWVGYtOWhXS2JXQXlhUjhmcUJWUEtKOW92cUlyWDAyZTNTRFJoNWRXZUZFNTQ1Mmc?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxONWlmb1llb05DeHRJSE9aYk1MaEhNSkZHc21ILXdMRGJaTUpsaHBrV2Z4RV91S3Z0Q0IzUmpHQkx3VXRwSzdnOGE4dzA4QXlKYlh1VG1CVWZJUEhUbXl2VWVCVVdIQ1FRRHdTclFZRFN5aUgxbV94UVdsdksyUmFLMnFNOTZfNi1IZ3hTdG1mazVmNDF6OEE?oc=5
- https://news.google.com/rss/articles/CBMirwJBVV95cUxNby05NERESjM4U3M0WHhkNnFGMTdORzQ0LW1KcmZkdkVJMHdCTU1Ud01ucHZNQ3EzNGxLSTVwM1ZWckRQM0hMb2JmZzM4eTlEaDNJUzZpT0RsUTJMdWFsY2Myc09kbXM2TkROdHR1UlRtdTFNaWl5STU5T21GLVktbENNVU5QNHlfNVpCQzNvU1dGX1pZZWZjaWJZLV9qbHZZOC01R3l4U0NSUXpxV0J0YXJ1MVgtLXlwN2g5eFR3SmJuVW5tM002c0JtdTRFVjdoQm1BeEtobnUzRHp3MW5VUHN4azBPdVR4ZGtHNnhOSEF3WTVMbUdBQVIxbGhMMXE1blJCOTZSUEJzd0UydE9oZ2FqVXhZNHVvUW5FRzJSYVV4ejNfSUNicGtBWDdqUHM?oc=5
- https://news.google.com/rss/articles/CBMikwJBVV95cUxNamtOWUp1Q3I0Q1QwbkVoVXlkVWFNT3ozdFpfd0dFWGFXWXRBVGFzQVgxNWpBcGtSN0VGUlZFWTdVc3ZHRmJTenVLdEo5Z0FnWFd2UWRsVU51RER3NnVxQXFaeGR6ZXRNNkRlZ1pmekphSlFjekE3NkN4a1MxVU9XV2tXUDNpamNYWlAybHBfMGtlaHJNRnlPYmw2S055XzE4Rzd0SEhKR0hrdUZadU9jRFBxdHVmUThjQVpYUnNjLUZPTFdlNlQtT2p4aFVmVFRibG0tenhHc2JTMUE2aHZscEpUbXFkcGhRNkNWT09zQ0xKXzlGeFE3U05xVG1fNnlwSWJBTG9CalNCVjE5TE1ld0NrRQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOWEhvd1UyREVITHYtci1FRjVES1pRdUVOVXY0QlRCTHZTOVFub05aS2FZWjNDNXpfcGNJRGlUMndhRWw2Rkp4bVMycW1sSkhfWWtPS05jdE9UNkF6M3lLQ1dhdjNiT0xwYk5FalJNa0N5OXhYejFMLWdzb185NGxaNkFtYTJtcUYyaldhbmFGRVp5T2w2NllpZkZLcw?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPRkJTRzVRV1RsVnZXcmRtUzBXNlR6TjFnOWZxaGVZQ2dhYXZPNUZWUndfZUJSdTFiN3dHakhVRW9Jc2NUdDdnenlHTHptT1ZwWlBHLVRMakp3NVVLX1cxekdJYjFMNEktZmdZd09McWVwTEw2NnZ2LXZqZHVyOW8xR2tnZFloX1hXWmlkamZKY0luUUZ4d1JmclRBTDl5VDdiU2xvTV9KYmxwMXhkTzhCMXdtT1RwOW9yS081MDNGMG54cWJ3UGhj?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPYkNyU01XaHlnVVRlOER3M2V2ODRuajdJb1BxRkp1bHJyazJERTJIQjVmd3Q2ZlJKR1g0bTVDVklKRWJJSTJ3Sm5jN2hsalJCb0NOVlBzS3h6Z0tUa29ZdVQwdTgycUhpWDQwbXFjNmo0Mi1QVGpqemZuejJVajVhaDhZcUk3UTl3bllwaV9uX1RZMW1pamlLbWpnc3BqN0oyYVBkdGlpR1FzRVI4dHRuM1JUNmtFd0k?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOVFI0dEdKRXpRaGh5d3RsYTBBTVB5anY1Y0I0TzVGa0o1WkR0S0xsRjZ3Qk1wMFQ0b3ZPM3Rpa0tfblh0SmN5Vjk0dm9SYmMwR1Z1N1h1WVFmNjQ1Tms0WnR5bXNXZUJGOEowU2hKcTRBU3Z4d1ZRM1FZQ2JnRTlDamNnLU5RLU0ydGx3TkRtaTRLZw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOcUxIMjRXcWlJNWs5MHdya1pBUTg5QnRkNjZHSmJGM1B4OXdwQ3drNXpMS1VlT3BvSk5qb3NiUkwwS3RJdGJReXI1ZUlYdlZ1RkFRYno2WTE0T1h3bG5BakJEWW1RWkpDQzlodkJCcUFlWXBJY3A2YlhFMW9VR1RTaTJ3R28wOFAyTHV5a3Z5bzIzUm9jTW1uQ0lUWWNNUUNtRUVnY2JKNGxpNXB4WFlFNGFwaTlEWE5aOGh4eWxR?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOZ1Y1UjF4WGU4bUJMYXdKcDBaUzNObnpJTHNHZ2JYMWdnMDRvVnJQcnNKdThHcUEyZGZRbXk4SVZBalA5OHNDcXhSajB3MU11SEk2MWRrX1JYRTBna0taSURLOG5fejZyYTZ1Q1JqN3NmMzZyWktMX0NYTFI1cHVhQXRXR3Bxdmt6U0ZyOEJzOHI?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
