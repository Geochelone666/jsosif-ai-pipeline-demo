# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:50:03.747077+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 4, 'ai': 12, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'directional_claim_without_event_type': 3}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 13 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 23.81%; oldest publication 2026-12-15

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
| P/E (trailing) | 107.89 |
| P/B | 12.11 |
| EV/EBITDA | 73.73 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 28.68 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.88 |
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
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 28.6798 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.8803 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 107.8932 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.2457 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 12.4804 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.6365 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.2424 -> Clearly above the moving-average trend level.

## TAILWINDS

### AMD Stock $513: Week Ahead After a 23% Three-Day Rally
- Summary: AMD Stock $513: Week Ahead After a 23% Three-Day Rally
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNVlc3amJiS0pZbG9PcnBpMWRscmhwSWNKcVlOekdqT0VudHpGMnpUTFlxTzBjWm1PWkRlZFJLckRueDRzUXJpeHpDdElQemh5eTlqdHZGR2Q2VF9ydHR0ZnJrV19DeTNTdEEyT3ZpSkcyZHRCdWVvNlF1WVJVTXljaGp6a3dOQ2t0enZYa3U1SUhDZ0FlN3BWMXhNRTlWbjFyOGFKMm1qYWt2eloyYVNZ?oc=5>

### AMD Stock Pulls Back After 22% Two-Day Surge: What's Going On?
- Summary: AMD Stock Pulls Back After 22% Two-Day Surge: What's Going On?
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPQnFkX2VkdEUtTkxKRXZ5c28wTTZtYnpMZ0dvNlJIdzJDWXk0ZWlqSHdGdE1uZHBVOEl6NWVmeHNFVmlFU2plSEo2Q3c5UloydlV6bmlWY0N3dTdaTHJfTkJiekxlWlJOQ1RZR3dNOGlwdHRUWm5nOU1QUTVhVHktaU9iRlhBQ2dxLUIwVHNsVkhSMFlCM3lPQV9OZi13bUNyUnhmN2hzcnNYcEZiajR6eUNGbnJlSk5xcERN?oc=5>

### AMD Stock Is Gaining Thursday: What's Going On?
- Summary: AMD Stock Is Gaining Thursday: What's Going On?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQQV93RzdLZEE5T0V0Z0JveDdTSVJ3U3Z1bkdmZlNNcW1sWm9kRkZhcWx5NlozUWVaV1pjamtKdUwxczYxMzdNa3A0aDBfcUV0WTM2WDcwZG1hQnUzUHRxMkxDcTBnWTZKMkN0eVk2cURDZTJ1amhfWGVlNXFFLVROTGJva3FUWnlEemZyWXFTSnVHMUNET0dBSENobWdhUQ?oc=5>

### Advanced Micro Devices (NASDAQ:AMD) Stock Falls 1.5% - Should You Sell?
- Summary: AMD shares dropped 1.5%, prompting sell‑side analysis.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxObFFESEUwenhJUUZRaEZpd3dybzEtdEJSUldnc3VwUzd0MktZN2tpaDF6SW1DUExWSkZOdHpnREJuRTJKODlZVFBZeTJQQ3BLdkhGb3VEZ040QkthMnZxenphR1lBdnplTkk2dndsZ1JkX0tWR2hZT3NZc1RGZnpZSWNlR09aTzllcXZpSmZPc2VrdURiNnU1aHpxUF9hWkxUblZtTzFOYWNiVHZNY0ljYTFRdnhFZkZPVy1qdUtiVjA4QQ?oc=5>

### Why Advanced Micro Devices Stock Is Up Today
- Summary: AMD shares rose today, citing positive market sentiment.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5>

### Why Advanced Micro Devices Just Jumped Again
- Summary: AMD shares surged again, reflecting short‑term momentum.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNZE5zRWNvX3JmOXNkZHdCUnlxQzgyZXBKWkpvV1E0LWZWY1FESk1XcnlMRTByeWlmZXROa3NXOHhaX3NOV0Fib0pST1cwczBXYTNKREpHdlRncnFpZXl3R25sOEhKWU9mdFNYblNjMXNrRUEydUdnUHh3Q2RycFBiSkt6bXFvay05bXppUF92OEI?oc=5>

### AMD's Rising Embedded Sales: Can Strong Design Wins Fuel Growth?
- Summary: Embedded sales growth may boost AMD's future revenue.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNQVR1M0NFQ1p1RXB5c2lIM2FNQ3VYbjdUYzFWQnpra3Vfd2JmRXlEWXFCT1I3Z1ZuMTBqRFYtVDdKNXhnUFg1VWs4LUVaZFotMjIxYXNLTWRWRW92VmtsaU41ZW5DM1RPbUJzaUc4cjVYZzZLa2ZvNFVwekM5cmk4SU5fME0wTXdFMkNVZ2ZXd2tZMUR2S3R2M2w2OURtbUk?oc=5>

### Should You Buy AMD Stock After China Said the U.S. Is Willing to Export More Chips?
- Summary: China's export willingness could lift AMD demand.
- Date: 2026-12-18 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPWTRPdGJETDd0MENPNmwwVnFQN0ZtQXNleTJhX1JUNkJnLTR4SkZwWTN2eTdFeVRjYVZvSm5RNXpKOUlvbzBjSmxmNDR1aGQ2UUxwQVVYTzBTT05PdGROZ1M4YlR5YUpIcVJmUGJxcDZUbjd2ckg2bzY3QTd1eWFjX2RXU1p5UHgtMkM4aWtsOVcxWUVGaEZXMm1ZWWstUUR5aHFaQw?oc=5>

## HEADWINDS

### AMD Stock Falls 2.4% on China Chip Curbs Despite 'Not Material' China GPU Sales
- Summary: AMD Stock Falls 2.4% on China Chip Curbs Despite 'Not Material' China GPU Sales
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxNelJwY0FqeVp3enNrdW1JUGZMcHc5N0xkTkp1N1NGcHpYS0twUGFrM0k0a0E1R1oyd25IRV9Jb3RpeHdfTWp4TzlESm1jaEs0MW1SNUg2aDBSYkFaSnFIamlkclAzVG1KWER2MzZ1RzNiV2FCV1BhUmVyWjFOLVNlem9BaUlLVDdYaW1XZ1hfck00YnNSZmVNNDJGTzNHelRTc0hzTUNfcXgtWm8yTnB5VWhSR3pLVWxLcTdITmtCVGFNZGJya25UbnJ3c2E5ZDE0SlE?oc=5>

### What Is Going on With AMD Stock on Monday?
- Summary: Investors question AMD's recent price movement on Monday.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5>

### AMD Stock Dips 3% Despite Rumors of a Delayed GPU Price Increase
- Summary: AMD shares fell 3% amid rumors of postponed GPU pricing.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQOHQxRUtPWTRxWmRrWHVaZXlZUUpCcGFCYTBYM0xWOHVlc2dhYkJ5bXUyVVVocDNfZGZWb25uWjF4SmxWaFlSMkVEOTRaR1F0OEZzRlpBUUYwNkJoNl9Yb0t2dnhicXNrQVB6YkNkRVNzOTZvX1l5QmxDV2EtNjVER2oxWU5EallEY05BQlB3TUpqbm03U280bg?oc=5>

### Cathie Wood's ARK Boosted Its AMD Stake by 14% in Two Weeks. The Chip Stock Just Fell 3% Today After an 18% Weekly Surge
- Summary: ARK increased AMD holdings, but the stock dropped 3% after a weekly surge.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxPb1BtdWtIUjVkV19ONVlIeGhDeWdNUzFPT2h4aTQ3bUgwU1dqX1k2cWxvRGg0cWZCNGJISGVuRmdrLS1GYUtjTkl5YXNsbGFFdkdfMXA4akpjeTNET3pqMmw3aUFDSEt5SjVCWWlOemRiSXVLWkN5OUQyY1VocUFhUkNKT2ZSWkNlZndCRFc0SEFuYkxnXy1kUlh4VjZEbnlueXFtSllIc3FMUTR2ODY2NW4yOUFKa3FvWENjMWtCUnIyVWFMeDF0cWd4eks0RHFSYmVmNXBqSWRkV05fMDNlaHpoQWdUaW9mTVlhZ1ZTTUc?oc=5>

## CATALYSTS

### Wells Fargo rethinks AMD, Micron stocks ahead of 2027
- Summary: Wells Fargo signals a downgrade or reduced confidence in AMD’s prospects.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQSnFhM3g0WTlnYXVFY0RNcXFKeV9EaXZCRTd1amlPLW00X3gyQU9SaWJraHRva1BISlpET2ZrYnVHb2c4NHV1dFp4U3lUaTIyaERNOGtkRWt6WVNONEpiQ01icnlBREgxWmdWZllaajNfQ2RYczA5V3lOMjZyLU9yLVk3d0NPTy1DeWIzeHlaZw?oc=5>

### Why Is Advanced Micro Devices Stock Falling Today?
- Summary: Article discusses factors causing AMD stock decline today.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPUG4tdUo1Q1UyRFpqRk9pZV9OWTN5bE1DbkJCT3FXRVZxRmlLNWpONk9jRDZJTG13VkZUVFRzZFZiRVptay1aVkpEbTV3WVg1VS1FanRycXRpZTA4cjJILWwtdDZGQWxkTVBnTWJvUjRiMW91OHFPUUIyYXRhQWdkZXoxRjI4ZDQ4MG1WUFpVdXVzWFVITlp1S2djVWNwdw?oc=5>

### Cantor Fitzgerald’s Top 3 Chip Stocks for 2027 -- and the 1 Stock on the List I’d Dump
- Summary: Cantor Fitzgerald recommends AMD as a top chip stock for 2027, highlighting its growth potential.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQQjJ2S28wTmdlQWdsa1JXZF9ZTzdGd05aa2tVT2VXQnJaVlQ0d3J2eHpsM19jS1Y0VFZQbzhFRC1yRnFsLXdGWjB2a1YzR1BPZmp1a0ZtNFFuR3ROczV2allYNktpZkZMcVI1cGZFQmpwRmk0RnlTbm05N0RQSjRfUFR5T1d3RjdnVkxjN2I5S3FfZGc?oc=5>

## RISKS

### AMD: Another Victim Of The AI Balance Sheet Crisis (NASDAQ:AMD)
- Summary: AMD faces financial strain amid AI market downturn, raising concerns about its balance sheet.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPc25DOHg4b2tObkthQmZGbnRpMTNnT1N4ZmhUNVViejNyUTdPRnhnVGd5ZENGZlJoNWdpaWNrLXVoTGhDaFZxZ2dRa19XSFFHR2JZbEVHRG5mOWpybXExLUxSSDRvTXJ6R0U0UDkzalRIUWdpdGhXc1dyR3NtMC1VbFhiZGxQdWFpcEpzU0oxRWFOT1dY?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **107.89** | **12.11** | **73.73** | **44.70** | **835,708,846,080.00 USD** | **136.58** |
| NVDA | 15.19 | 12.76 | 13.80 | 103.20 | 3,394,560,065,536.00 USD | -21.54 |
| INTC | N/A | 2.74 | 17.11 | 20.90 | 314,648,002,560.00 USD | 60.78 |
| AVGO | 42.71 | 16.98 | 30.39 | 96.70 | 1,912,585,977,856.00 USD | 18.55 |

Peers fetched as_of: 2026-12-21; AMD reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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

- https://news.google.com/rss/articles/CBMirwFBVV95cUxNVlc3amJiS0pZbG9PcnBpMWRscmhwSWNKcVlOekdqT0VudHpGMnpUTFlxTzBjWm1PWkRlZFJLckRueDRzUXJpeHpDdElQemh5eTlqdHZGR2Q2VF9ydHR0ZnJrV19DeTNTdEEyT3ZpSkcyZHRCdWVvNlF1WVJVTXljaGp6a3dOQ2t0enZYa3U1SUhDZ0FlN3BWMXhNRTlWbjFyOGFKMm1qYWt2eloyYVNZ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPQnFkX2VkdEUtTkxKRXZ5c28wTTZtYnpMZ0dvNlJIdzJDWXk0ZWlqSHdGdE1uZHBVOEl6NWVmeHNFVmlFU2plSEo2Q3c5UloydlV6bmlWY0N3dTdaTHJfTkJiekxlWlJOQ1RZR3dNOGlwdHRUWm5nOU1QUTVhVHktaU9iRlhBQ2dxLUIwVHNsVkhSMFlCM3lPQV9OZi13bUNyUnhmN2hzcnNYcEZiajR6eUNGbnJlSk5xcERN?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQQV93RzdLZEE5T0V0Z0JveDdTSVJ3U3Z1bkdmZlNNcW1sWm9kRkZhcWx5NlozUWVaV1pjamtKdUwxczYxMzdNa3A0aDBfcUV0WTM2WDcwZG1hQnUzUHRxMkxDcTBnWTZKMkN0eVk2cURDZTJ1amhfWGVlNXFFLVROTGJva3FUWnlEemZyWXFTSnVHMUNET0dBSENobWdhUQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxObFFESEUwenhJUUZRaEZpd3dybzEtdEJSUldnc3VwUzd0MktZN2tpaDF6SW1DUExWSkZOdHpnREJuRTJKODlZVFBZeTJQQ3BLdkhGb3VEZ040QkthMnZxenphR1lBdnplTkk2dndsZ1JkX0tWR2hZT3NZc1RGZnpZSWNlR09aTzllcXZpSmZPc2VrdURiNnU1aHpxUF9hWkxUblZtTzFOYWNiVHZNY0ljYTFRdnhFZkZPVy1qdUtiVjA4QQ?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNbDcyZW9xcHY0VmdhQ0YwNjZVUFRRTHJNbGlKNVpBeWtRbWJJMmtXMTdHWnZJTlFRdVd4cmJZOW0wSEhDc2QwSndYaFZMUE1jTUhQR05LeWtMbEpfa2VTYWl3N3V1SXRuMWZidGFlNXpyWFpqbnBOZ3BRazRkMWJ6bEVxb1FUb1lNSWtyTllUaEI?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZE5zRWNvX3JmOXNkZHdCUnlxQzgyZXBKWkpvV1E0LWZWY1FESk1XcnlMRTByeWlmZXROa3NXOHhaX3NOV0Fib0pST1cwczBXYTNKREpHdlRncnFpZXl3R25sOEhKWU9mdFNYblNjMXNrRUEydUdnUHh3Q2RycFBiSkt6bXFvay05bXppUF92OEI?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxPd3NKT2FZUEZoeF9EY0p5bEZxU0NSdTRyNUcyWnFJMjV6VWtoLXNMd05fWnZ0ZGtrdmd6d0tVek11UFlUNVNDTVQ4MFlLazdSbi00OUdsWnZSVjdCbmpPamNYVF9tc2RDMnJvOWtUcXNNQlc0NkJ3dEhVVmlILXU3Z1pB?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNQVR1M0NFQ1p1RXB5c2lIM2FNQ3VYbjdUYzFWQnpra3Vfd2JmRXlEWXFCT1I3Z1ZuMTBqRFYtVDdKNXhnUFg1VWs4LUVaZFotMjIxYXNLTWRWRW92VmtsaU41ZW5DM1RPbUJzaUc4cjVYZzZLa2ZvNFVwekM5cmk4SU5fME0wTXdFMkNVZ2ZXd2tZMUR2S3R2M2w2OURtbUk?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPWTRPdGJETDd0MENPNmwwVnFQN0ZtQXNleTJhX1JUNkJnLTR4SkZwWTN2eTdFeVRjYVZvSm5RNXpKOUlvbzBjSmxmNDR1aGQ2UUxwQVVYTzBTT05PdGROZ1M4YlR5YUpIcVJmUGJxcDZUbjd2ckg2bzY3QTd1eWFjX2RXU1p5UHgtMkM4aWtsOVcxWUVGaEZXMm1ZWWstUUR5aHFaQw?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxNelJwY0FqeVp3enNrdW1JUGZMcHc5N0xkTkp1N1NGcHpYS0twUGFrM0k0a0E1R1oyd25IRV9Jb3RpeHdfTWp4TzlESm1jaEs0MW1SNUg2aDBSYkFaSnFIamlkclAzVG1KWER2MzZ1RzNiV2FCV1BhUmVyWjFOLVNlem9BaUlLVDdYaW1XZ1hfck00YnNSZmVNNDJGTzNHelRTc0hzTUNfcXgtWm8yTnB5VWhSR3pLVWxLcTdITmtCVGFNZGJya25UbnJ3c2E5ZDE0SlE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPd0JRSGNFanJCcDhjSVpTM1piYzBxdC1OWFZKc1oxeU9vbGFLbWVNNVJnZF9qVWcwSmt2VUlDMkhrU3VRaDI5TUhkVVV1VnhyR3BpLWIyV2ZFcmRXcy1uWXZLVEc5ay1tVTRob0Itc29wQzRKQVpNUVJBQ3p1aGVRMUctZVlVNUpJV3hqREFTYW53VXRibzVGTkk4bmg?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNaGxDWWNFWE12OGFhc3Y4YjZwU3lHbk9vZ0tRY3lSSmxULXBKVW1NUF9hOU1ERGxuc3BsV0xTTkxNbHVucUp0SWFJTG1GVjV0dXU4aE5JVDh4ZnpPM1pOempUdHRVX1dUNDl6TkdfNmh4MHpCZ0ZON1JvYW1LLTA2ajI1dmRvZUtaWlcxNlMwZE1vVVVvQ0VPc0ZTSnF2ZUJDdlE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQOHQxRUtPWTRxWmRrWHVaZXlZUUpCcGFCYTBYM0xWOHVlc2dhYkJ5bXUyVVVocDNfZGZWb25uWjF4SmxWaFlSMkVEOTRaR1F0OEZzRlpBUUYwNkJoNl9Yb0t2dnhicXNrQVB6YkNkRVNzOTZvX1l5QmxDV2EtNjVER2oxWU5EallEY05BQlB3TUpqbm03U280bg?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxPb1BtdWtIUjVkV19ONVlIeGhDeWdNUzFPT2h4aTQ3bUgwU1dqX1k2cWxvRGg0cWZCNGJISGVuRmdrLS1GYUtjTkl5YXNsbGFFdkdfMXA4akpjeTNET3pqMmw3aUFDSEt5SjVCWWlOemRiSXVLWkN5OUQyY1VocUFhUkNKT2ZSWkNlZndCRFc0SEFuYkxnXy1kUlh4VjZEbnlueXFtSllIc3FMUTR2ODY2NW4yOUFKa3FvWENjMWtCUnIyVWFMeDF0cWd4eks0RHFSYmVmNXBqSWRkV05fMDNlaHpoQWdUaW9mTVlhZ1ZTTUc?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQSnFhM3g0WTlnYXVFY0RNcXFKeV9EaXZCRTd1amlPLW00X3gyQU9SaWJraHRva1BISlpET2ZrYnVHb2c4NHV1dFp4U3lUaTIyaERNOGtkRWt6WVNONEpiQ01icnlBREgxWmdWZllaajNfQ2RYczA5V3lOMjZyLU9yLVk3d0NPTy1DeWIzeHlaZw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPUG4tdUo1Q1UyRFpqRk9pZV9OWTN5bE1DbkJCT3FXRVZxRmlLNWpONk9jRDZJTG13VkZUVFRzZFZiRVptay1aVkpEbTV3WVg1VS1FanRycXRpZTA4cjJILWwtdDZGQWxkTVBnTWJvUjRiMW91OHFPUUIyYXRhQWdkZXoxRjI4ZDQ4MG1WUFpVdXVzWFVITlp1S2djVWNwdw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQQjJ2S28wTmdlQWdsa1JXZF9ZTzdGd05aa2tVT2VXQnJaVlQ0d3J2eHpsM19jS1Y0VFZQbzhFRC1yRnFsLXdGWjB2a1YzR1BPZmp1a0ZtNFFuR3ROczV2allYNktpZkZMcVI1cGZFQmpwRmk0RnlTbm05N0RQSjRfUFR5T1d3RjdnVkxjN2I5S3FfZGc?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPc25DOHg4b2tObkthQmZGbnRpMTNnT1N4ZmhUNVViejNyUTdPRnhnVGd5ZENGZlJoNWdpaWNrLXVoTGhDaFZxZ2dRa19XSFFHR2JZbEVHRG5mOWpybXExLUxSSDRvTXJ6R0U0UDkzalRIUWdpdGhXc1dyR3NtMC1VbFhiZGxQdWFpcEpzU0oxRWFOT1dY?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
