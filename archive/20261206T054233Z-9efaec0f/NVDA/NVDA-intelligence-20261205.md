# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:59:41.472911+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 9, 'ai': 9, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 7 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 54.55%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 138.8100 |
| Return 1D (%) | -7.8103 |
| Return 1W (%) | -7.6139 |
| Return 1M (%) | -30.5292 |
| Return YTD (%) | -25.2776 |
| Return 1Y (%) | -24.0063 |
| Annualized volatility (%) | 52.9131 |
| Beta vs SPY | 2.4519 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.2705 |
| Downside deviation (rf=0, %) | 33.0199 |
| Sortino (rf=0) | -0.4335 |
| Historical VaR 95% (1D, %) | 4.3609 |
| Historical ES 95% (1D, %) | 6.2663 |
| Correlation vs SPY | 0.6994 |
| Tracking error vs SPY (%) | 43.7102 |
| P/E (trailing) | 14.91 |
| P/B | 12.55 |
| EV/EBITDA | 13.51 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.36 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.96 |
| MA50 | 194.4150 |
| Close vs MA50 (%) | -28.6012 |
| MA200 | 201.2164 |
| Close vs MA200 (%) | -31.0146 |
| RSI (14, Wilder) | 34.6243 |
| MACD (12,26) | -13.4892 |
| MACD signal (9) | -14.6344 |
| MACD histogram | 1.1452 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 138.8100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -7.8103 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.6139 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -30.5292 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -25.2776 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.0063 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 52.9131 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.0199 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4335 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3609 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.2663 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6994 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.7102 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4519 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2705 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.3594 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.9608 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 14.9098 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.6243 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.1452 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -28.6012 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -31.0146 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia stock erases most of Jensen Huang return gains as Polymarket exit odds hit 40%
- Summary: Nvidia stock erases most of Jensen Huang return gains as Polymarket exit odds hit 40%
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNRkFvTC1QZjlBQWtucnJGbVR5T1VWdDVUdnB5OHpFMlFmUWVKT1R5b2x3cHA5WVV6Uk9PbVZwUHVyajBBYzUySUdsUjZBWk5XcVdMRUxvZnF0LUl6ZGxGZFlFLWQ2Q3M5ZEJlMHdCV0wzRXF2YV9HYmRsNWhLT2VqTzBhQVVVUGJCS3JQNzRTdTNpcGN3TXBSOEJsWFVNSDkxY2lFRnVjMjdHYklVOVhEdkRCRVNzUENHdTM2VjZvN1hmM0ZFQWpmcmFUNUZuS3dPMnFxeFJ0b1U?oc=5>

## HEADWINDS

### NVDA Stock Drops After-Hours: Nvidia’s Jensen Huang On Another Capitol Hill Hot Seat Next Week
- Summary: NVDA Stock Drops After-Hours: Nvidia’s Jensen Huang On Another Capitol Hill Hot Seat Next Week
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQUVdBQVNkdG5VczdTVkdTUEF2eEFlZmdNZG1RSTVsZi1CMWZndFpIMmIwbExRNUdDbTZ0TF85bEd2dC02TjJvQU44VFN6ek5iX0VXVWdZWkpFSHJmQXdsYUFfQW1BODBhWWNBdmFnbE9FNnd6OTRpV1M4WWp3NjlObV9pUUFMWW9Ob2F0aWpJaE9fMVR5OGxMc3VB?oc=5>

### Nvidia Stock Extends Retreat After Company Delays Quarterly Filing
- Summary: Nvidia Stock Extends Retreat After Company Delays Quarterly Filing
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxORk83ajBKVFhBaTFnMmVRcjVjOUt1OTFValJNay1XT0xvYkszYmxvUE9MeEJxMkxpQ3AyOC15VjlQS2VPNDRNNU55MFZoa3pyb1FqRG50WXZQdkl4ZVlYb2Z2dWd2UnNlY2FnckM2NlVpaTNhYUE0U21yaFlUelRKWGZ4T0t1SWxEcF9hVE9NcmFwTDVleFhyRjRmYkFmczBXTURBY0hicm90bHV2UFE?oc=5>

### Nvidia stock drops amid renewed AI trade jitters
- Summary: Nvidia stock drops amid renewed AI trade jitters
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPVS1UYURrWlR3WjZ6M1hscmstNnJsQ0txYUkxUmFNZUNkelBuT2V5azBlU3BtbFRxR2RPYWtFcVY4Q0d6alQyTXlJLWY4UHJwQWd2eGg2eFY1bEFhVE1DbWppMDRrTHpDSnBEZkZlVE5Ld3pfXzVoaDNUWkZVWTlkYWhxZURNaXdHSXMtV19na0t3c2ozVXR2dzR0QmJiX1VnNHpHNmtDV080Tzd0?oc=5>

### NVDA Stock Tumbles Overnight: Morningstar Says Nvidia’s November Selloff Sent Shockwaves Through ETFs
- Summary: NVDA Stock Tumbles Overnight: Morningstar Says Nvidia’s November Selloff Sent Shockwaves Through ETFs
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOOWpwcmNlaGs4TW4xN1R3OVhXN0VBcU0tQURqbTdvc3Q2SlhnT255ZEotVDFTbjZ5U3dxaFNKSjJkVE1NUlBRZTBORS1YdUlWdUZqWjB1RXNiTW9LX0hRdHF4bGxNdmFSQlQyQVlJLXNRU2NUVmdtc0U1VWE2dG1rdkZrSTh4Y21qUWh3MVRYVEVHZENFMUtlZmktSXMxVGRPV3Rnc3RvRXo?oc=5>

### Nvidia (NVDA) Stock Fell Again — and It's Fallen by 34% Over the Past 3 Months. Is It Finally a Bargain?
- Summary: Nvidia (NVDA) Stock Fell Again — and It's Fallen by 34% Over the Past 3 Months. Is It Finally a Bargain?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPZGlONXZlMmEyQzFGcy1ZQ1RnWVFRMUJHQWVnb2FTSEZrV0ZuZ0x2QWhBQkVIQjJzT0xxZmRzV2FtRmItWDFhaFhnSVlheHhDMWN0WmljaFBBcFV2Vjk0dEMwelgtaElaV05kZW40c2RuZkxrX1VuakZxNmxlSm1SSzFIeHcwNm12TW56WjEzUWExWFdSV0dLcFZfUExPeUJsd2RaSTJXd1hhTTZ1a2ZiVW9fQ0lacGc?oc=5>

### Nvidia Stock Is Down More Than 40%. Is It Time to Load Up?
- Summary: Nvidia Stock Is Down More Than 40%. Is It Time to Load Up?
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE4zdHBMNmoxdkdmZWlLYWU4eTdSaEFJVjNkR041YWNVOFZvdmZiekVfd2RQTm8tZnpLNDZBV1hHdkdsdEQwbDJDQU1FeHpXTFpxUW5EdTlZNWZqWDlLVVZsRnF0SGdGOS1DdEZLNFpXMnpMRmRjdEVrUnN3?oc=5>

### Nvidia Shares Fall More Than 3% as OpenAI Revenue Concerns Renew Scrutiny of AI Investment Returns
- Summary: Nvidia Shares Fall More Than 3% as OpenAI Revenue Concerns Renew Scrutiny of AI Investment Returns
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOMHdfRXZNQVNZNmZVYnFMVlF6UzhrUzRUZENSVUtPdElXRkhQR0NLV041U1prbS1KaHliSnMzX1NaNVd3MG5aWXlRR3Iwa3FFWnNXOHFFNjVwRWNqT2o5Mmw4bjRaX2xzanZiU2RlWWs4UEd2enRheUtRYjlYeXIwbldGbjY5bFRMYXkyczdiUmFVbjg?oc=5>

### Nvidia stock falls ahead of Jensen Huang's testimony before Congress
- Summary: Nvidia stock falls ahead of Jensen Huang's testimony before Congress
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOMkhYN1p4ZEVZM1dySWE4LTMxMV9LcC1HTVlHRTg4LUVtOEZpR0VNLVR0OGVmVHh2SFNpbFJHcnh2NzJJeW04LTVKOElIdWZwd3VEYzFRYzJaYkNrWkN6SUtpbkxWc2V1cktkNlp5T1RIbGpUdnkybkJRNF8zd2ZMNHBkQ2RtZzBxazRUWnFKc0dCcTdaVkM0ckNocUg4NFh5QkZkRkllRkFPZXNmbzlmYlRwUXJKSFE1dXpubGhLeXB4UQ?oc=5>

### Nvidia Stock (NVDA) Dives over 7% Despite Praise from Goldman Sachs
- Summary: NVDA shares fell 7% despite Goldman Sachs praise.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPZUJTRXdUZTQ1YUZyYW5FVkhCU29uXzM3T1BlME9TNUVOTWIzXzdMQi1YSDNGZTFmekR1SjJkN0Z6anh5YlhPajFlSmtQNnJhbEhlQVJFcFNPdHVyNmJLVkxqSFY0NDBCdHY2d0VXUjNZR3o4VUt6VHdVQW0zTHMyT3FpV0pxaWQxUEtqeDNpUVBYNm1aUXk5bDQtMmo?oc=5>

### Why Nvidia Stock Is Down Today and Broadcom, Oracle and AMD Are Falling With It After a Report That OpenAI’s Revenue Stalled at $50 Billion
- Summary: NVDA shares dropped amid OpenAI revenue stall report.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNUzdVSmg1dzd5blVScHktcWo3d2pVY09KYU1MNE82R0dsMHlZaTM1cEh6cmlYNldVNDVDcGxybnFHUEpJdTJSZlZabTZVUW92cFlBYzFwXzhwZ1Y0bVlnUmxobzBELXQxLW56X1JCYXVGWkRGQXlDb19IamtCdDhHVlhuNW1vVk9VajNUZFJyek85QTcyMnRr?oc=5>

### Sen. Elizabeth Warren Suggests Breaking Up Nvidia. What a Split Would Mean for NVDA Stock — and for the Broader Market.
- Summary: Senator proposes breaking up Nvidia, potentially impacting its stock and market presence.
- Date: 2026-12-04 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxQMlBtWEFuU0JCZF81dGV1dUx2a2NUdDFyQVBtdlBsckk2V0lTWktmeDJQR3lQRHZ0TGd6cS1fTVJ1ZUpfX0FXdlVjb21wWk5COVJ4eWM2em11NktDSmV6M1NzcnJNQk91YUVqdjJ6NG9PeFBFOW1FNkoxZ3JKOWdHOHN6d09Zb0pLR2ozek9lZ3hsdzFwRUZNRDFuSTFVZzhTUnJ5WGxwOTF0WUtvajZaNFdYdUxoZ2c1a0xaYkdFZzhtYV9VOWx5MG9qa21iZndtWjlmeklYOUpfVkE4UnNUWFNDREFwdzhIQkFOZ01TRQ?oc=5>

### NVDA Stock Drops On Another 10-Q Delay: ‘No Explanation Will Make It Look Good,’ Says Futurum Chief Analyst
- Summary: NVDA stock fell due to a delayed 10-Q filing, raising investor concerns.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQMnNrRjlfQ1pyZWRKUHlEbVo2TnlIZ2V0QU1oTkYtSFYxM3J0XzFvZnJia05WcTljMDBwMVNod180ejdKbUtWWlpZaVBmcE9lOW4tbHE2blNmMmRxUjZrai0tVFdWSjY3LW9yTXJPbDNwY1dZTEhjaElCUndDam5saHdBZGlTb21ZQXRaZkhpWnhHcmRVZnlZ?oc=5>

### Is Nvidia (NVDA) Entering Its Biggest Governance Crisis Yet?
- Summary: Questioning whether Nvidia faces a major governance crisis, implying potential instability.
- Date: 2026-12-05 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQQ2JrZVBjWlNwTFMtdjdlelpVNzQ2ZERUd3I0SVdycGl6LTZsMWY0eUFHWDNFbVhyOHcxZXNjb0pFS0VCR0F4LXlvZE04VFBJUkVFN19PaE1lcHVTNmlkY0pnUWRUbkdNdEZvRDN3dzFkSHFtVTU1SlRwdi1mbzdwQWtWUkdRY3FtVVlLbTRadG9MLW1VcVZIZzNXd2FLOVBRaXFFY3FUVQ?oc=5>

### Why Nvidia Stock Just Dropped Again
- Summary: Explains recent decline in Nvidia's stock price, highlighting market volatility.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE1NN3pOejdnay0tS21scFotZnpBRjBSdll0NVJrNjUyTjJNUGNVQWNMalBwVWZHMEhYMzQza1hualRjRFdWUEF6OWhCUldfblNDRkNVMnBsQzVhS0JUR0ItbU9lekFpbVNJZUdZMHJiRHpPaWpOWWc?oc=5>

## CATALYSTS

### Nvidia at $145 or Alphabet at $285: Which AI Stock Could Turn $1,000 Into More Money by 2036?
- Summary: Comparison of AI stocks, potential long-term upside for Nvidia.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxOS2V2Y0N3TWVjSFVnbHBSMnFDY2RHZnBjRGV6OEpzRkRydHRGckIyTW8tMFlmRzJDSEJ4bFRTY0d5T3hFbDVMRkMzWVc1R0lVZHp0YndrMU5mTGdXaDlzV0FTdzQ2dUtNM1Q4Ry1XOVFWdHNUYkVZb292VmxLeEhMZVJCNy1oWmpZb2U0R3duSnlGVlF3andHTnBWNW5abFFuWUhjc2hxMWFlZDRFMG9sU0RiT29iZWhRczBJMndJV09TemVZUEJIUC1WbDNUYTNRT05BQnVGVQ?oc=5>

### Trump Is Serious About a U.S. Government Stake in Nvidia. Earnings Are Still Driving NVDA Stock for Now, Not Washington.
- Summary: Possible government stake, but earnings remain primary driver.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxOTEtYdmxrQWpsa3FSYy1aYS1kVXkxbVQ0SUtfdjZkdTkwb19kQlhRcEhIWGZmRXJLOUF4M0swSi0xWDlqQlFxcnpaMFpITXpTOU5pTUVDaHdzaDNlX0N0SllvcjJqZFhxZGt5bUpvcU50VFA4NmNHVDFIcXVfNUhERUxCc2doNkpZMnNzMmNSZlJKRVlYd2dhanJRSlQ0RUFHcnJvV0czeTVXekJOd2JKb3g3Wks1ZlltdEhEUmZOZFUwcVpZdFd5eEZtbllhbE5BTkZUVFNrRlhMSjZfSHRCYzNERlY2RWRDNkVqUXNZUTluUQ?oc=5>

## RISKS

### A US government stake in Nvidia would cost more than $300 billion: Chart of the Day
- Summary: US government stake could cost over $300B, raising regulatory and financial concerns for Nvidia.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQcGFtQ3F0Z01pV3ZtUFpzb0pjbVNiemd0LWNjeWZjLUVCYXQxbi10WUtsZG90c3pEcnhBdF8yQWoyMlN0MVlURGlrX1lKa0gzeDJlYlk0SUhVWjF5LTBaaVVjR2lIUVRtWFlVeDFEc0FXRkZfaDBJdm90emdLM1dielozT3NuWEV5U3h1ZDRaZU1HNjR6SXRQSFVib0JJU1JUcDhzQjBmV2VERFVFbkxsYV9fRUY4Y2tvSXFhZUh3ZDF4RmRKTWhDYUk1MFZhb2pwNFpONg?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **14.91** | **12.55** | **13.51** | **103.20** | **3,351,845,011,456.00 USD** | **-24.01** |
| AMD | 96.40 | 10.82 | 65.81 | 44.70 | 746,666,328,064.00 USD | 108.88 |
| AVGO | 38.45 | 15.19 | 29.65 | 85.50 | 1,514,099,965,952.00 USD | -16.14 |
| INTC | N/A | 2.70 | 16.92 | 20.90 | 310,980,640,768.00 USD | 44.47 |

Peers fetched as_of: 2026-12-05; NVDA reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-08-26
- Revenue (latest available single quarter): 96,221,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 59,688,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNRkFvTC1QZjlBQWtucnJGbVR5T1VWdDVUdnB5OHpFMlFmUWVKT1R5b2x3cHA5WVV6Uk9PbVZwUHVyajBBYzUySUdsUjZBWk5XcVdMRUxvZnF0LUl6ZGxGZFlFLWQ2Q3M5ZEJlMHdCV0wzRXF2YV9HYmRsNWhLT2VqTzBhQVVVUGJCS3JQNzRTdTNpcGN3TXBSOEJsWFVNSDkxY2lFRnVjMjdHYklVOVhEdkRCRVNzUENHdTM2VjZvN1hmM0ZFQWpmcmFUNUZuS3dPMnFxeFJ0b1U?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQUVdBQVNkdG5VczdTVkdTUEF2eEFlZmdNZG1RSTVsZi1CMWZndFpIMmIwbExRNUdDbTZ0TF85bEd2dC02TjJvQU44VFN6ek5iX0VXVWdZWkpFSHJmQXdsYUFfQW1BODBhWWNBdmFnbE9FNnd6OTRpV1M4WWp3NjlObV9pUUFMWW9Ob2F0aWpJaE9fMVR5OGxMc3VB?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxORk83ajBKVFhBaTFnMmVRcjVjOUt1OTFValJNay1XT0xvYkszYmxvUE9MeEJxMkxpQ3AyOC15VjlQS2VPNDRNNU55MFZoa3pyb1FqRG50WXZQdkl4ZVlYb2Z2dWd2UnNlY2FnckM2NlVpaTNhYUE0U21yaFlUelRKWGZ4T0t1SWxEcF9hVE9NcmFwTDVleFhyRjRmYkFmczBXTURBY0hicm90bHV2UFE?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPVS1UYURrWlR3WjZ6M1hscmstNnJsQ0txYUkxUmFNZUNkelBuT2V5azBlU3BtbFRxR2RPYWtFcVY4Q0d6alQyTXlJLWY4UHJwQWd2eGg2eFY1bEFhVE1DbWppMDRrTHpDSnBEZkZlVE5Ld3pfXzVoaDNUWkZVWTlkYWhxZURNaXdHSXMtV19na0t3c2ozVXR2dzR0QmJiX1VnNHpHNmtDV080Tzd0?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOOWpwcmNlaGs4TW4xN1R3OVhXN0VBcU0tQURqbTdvc3Q2SlhnT255ZEotVDFTbjZ5U3dxaFNKSjJkVE1NUlBRZTBORS1YdUlWdUZqWjB1RXNiTW9LX0hRdHF4bGxNdmFSQlQyQVlJLXNRU2NUVmdtc0U1VWE2dG1rdkZrSTh4Y21qUWh3MVRYVEVHZENFMUtlZmktSXMxVGRPV3Rnc3RvRXo?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPZGlONXZlMmEyQzFGcy1ZQ1RnWVFRMUJHQWVnb2FTSEZrV0ZuZ0x2QWhBQkVIQjJzT0xxZmRzV2FtRmItWDFhaFhnSVlheHhDMWN0WmljaFBBcFV2Vjk0dEMwelgtaElaV05kZW40c2RuZkxrX1VuakZxNmxlSm1SSzFIeHcwNm12TW56WjEzUWExWFdSV0dLcFZfUExPeUJsd2RaSTJXd1hhTTZ1a2ZiVW9fQ0lacGc?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPTmk4dUkzdzhiRWlXSDRwMFI4ZDJBS3p0Tkg1MzNmaWJVeW5KcFFOQW1kVDJDRy1tUWc0V3RrRTJMazd1WjBJQS03TEs2eW9qMTJFczBJdVh0aHJ0X1FMZGxxOTNGS0c0cnMwbzdWTlF3N2tuX0tkSzlJdkFaZ0ZzMDhJVzR6NF9TcWJlM0prV1g5RUxQd1BRZA?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE4zdHBMNmoxdkdmZWlLYWU4eTdSaEFJVjNkR041YWNVOFZvdmZiekVfd2RQTm8tZnpLNDZBV1hHdkdsdEQwbDJDQU1FeHpXTFpxUW5EdTlZNWZqWDlLVVZsRnF0SGdGOS1DdEZLNFpXMnpMRmRjdEVrUnN3?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOMHdfRXZNQVNZNmZVYnFMVlF6UzhrUzRUZENSVUtPdElXRkhQR0NLV041U1prbS1KaHliSnMzX1NaNVd3MG5aWXlRR3Iwa3FFWnNXOHFFNjVwRWNqT2o5Mmw4bjRaX2xzanZiU2RlWWs4UEd2enRheUtRYjlYeXIwbldGbjY5bFRMYXkyczdiUmFVbjg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOMkhYN1p4ZEVZM1dySWE4LTMxMV9LcC1HTVlHRTg4LUVtOEZpR0VNLVR0OGVmVHh2SFNpbFJHcnh2NzJJeW04LTVKOElIdWZwd3VEYzFRYzJaYkNrWkN6SUtpbkxWc2V1cktkNlp5T1RIbGpUdnkybkJRNF8zd2ZMNHBkQ2RtZzBxazRUWnFKc0dCcTdaVkM0ckNocUg4NFh5QkZkRkllRkFPZXNmbzlmYlRwUXJKSFE1dXpubGhLeXB4UQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPZUJTRXdUZTQ1YUZyYW5FVkhCU29uXzM3T1BlME9TNUVOTWIzXzdMQi1YSDNGZTFmekR1SjJkN0Z6anh5YlhPajFlSmtQNnJhbEhlQVJFcFNPdHVyNmJLVkxqSFY0NDBCdHY2d0VXUjNZR3o4VUt6VHdVQW0zTHMyT3FpV0pxaWQxUEtqeDNpUVBYNm1aUXk5bDQtMmo?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNRkZRV2FucjBQRFc0RUpCbVRoOVFKaUltMF9RUGNEc0NtSk9ucERmQzNSLTVDYWItaGo1QWxfOFJlVnJ4R3NCXzkzVThDd0dWdi1kaWlvdkVaNmVnMmVjXzd6YTV5SVVER3k4YmpRNmpEQi1uSnEtS19Fdnh6YzI1bGJ2cThEZGY2bjlnWDhXNkRqbjhVTXY0eQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNUzdVSmg1dzd5blVScHktcWo3d2pVY09KYU1MNE82R0dsMHlZaTM1cEh6cmlYNldVNDVDcGxybnFHUEpJdTJSZlZabTZVUW92cFlBYzFwXzhwZ1Y0bVlnUmxobzBELXQxLW56X1JCYXVGWkRGQXlDb19IamtCdDhHVlhuNW1vVk9VajNUZFJyek85QTcyMnRr?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxQMlBtWEFuU0JCZF81dGV1dUx2a2NUdDFyQVBtdlBsckk2V0lTWktmeDJQR3lQRHZ0TGd6cS1fTVJ1ZUpfX0FXdlVjb21wWk5COVJ4eWM2em11NktDSmV6M1NzcnJNQk91YUVqdjJ6NG9PeFBFOW1FNkoxZ3JKOWdHOHN6d09Zb0pLR2ozek9lZ3hsdzFwRUZNRDFuSTFVZzhTUnJ5WGxwOTF0WUtvajZaNFdYdUxoZ2c1a0xaYkdFZzhtYV9VOWx5MG9qa21iZndtWjlmeklYOUpfVkE4UnNUWFNDREFwdzhIQkFOZ01TRQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQMnNrRjlfQ1pyZWRKUHlEbVo2TnlIZ2V0QU1oTkYtSFYxM3J0XzFvZnJia05WcTljMDBwMVNod180ejdKbUtWWlpZaVBmcE9lOW4tbHE2blNmMmRxUjZrai0tVFdWSjY3LW9yTXJPbDNwY1dZTEhjaElCUndDam5saHdBZGlTb21ZQXRaZkhpWnhHcmRVZnlZ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQQ2JrZVBjWlNwTFMtdjdlelpVNzQ2ZERUd3I0SVdycGl6LTZsMWY0eUFHWDNFbVhyOHcxZXNjb0pFS0VCR0F4LXlvZE04VFBJUkVFN19PaE1lcHVTNmlkY0pnUWRUbkdNdEZvRDN3dzFkSHFtVTU1SlRwdi1mbzdwQWtWUkdRY3FtVVlLbTRadG9MLW1VcVZIZzNXd2FLOVBRaXFFY3FUVQ?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE1NN3pOejdnay0tS21scFotZnpBRjBSdll0NVJrNjUyTjJNUGNVQWNMalBwVWZHMEhYMzQza1hualRjRFdWUEF6OWhCUldfblNDRkNVMnBsQzVhS0JUR0ItbU9lekFpbVNJZUdZMHJiRHpPaWpOWWc?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOS2V2Y0N3TWVjSFVnbHBSMnFDY2RHZnBjRGV6OEpzRkRydHRGckIyTW8tMFlmRzJDSEJ4bFRTY0d5T3hFbDVMRkMzWVc1R0lVZHp0YndrMU5mTGdXaDlzV0FTdzQ2dUtNM1Q4Ry1XOVFWdHNUYkVZb292VmxLeEhMZVJCNy1oWmpZb2U0R3duSnlGVlF3andHTnBWNW5abFFuWUhjc2hxMWFlZDRFMG9sU0RiT29iZWhRczBJMndJV09TemVZUEJIUC1WbDNUYTNRT05BQnVGVQ?oc=5
- https://news.google.com/rss/articles/CBMi8gFBVV95cUxOTEtYdmxrQWpsa3FSYy1aYS1kVXkxbVQ0SUtfdjZkdTkwb19kQlhRcEhIWGZmRXJLOUF4M0swSi0xWDlqQlFxcnpaMFpITXpTOU5pTUVDaHdzaDNlX0N0SllvcjJqZFhxZGt5bUpvcU50VFA4NmNHVDFIcXVfNUhERUxCc2doNkpZMnNzMmNSZlJKRVlYd2dhanJRSlQ0RUFHcnJvV0czeTVXekJOd2JKb3g3Wks1ZlltdEhEUmZOZFUwcVpZdFd5eEZtbllhbE5BTkZUVFNrRlhMSjZfSHRCYzNERlY2RWRDNkVqUXNZUTluUQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQcGFtQ3F0Z01pV3ZtUFpzb0pjbVNiemd0LWNjeWZjLUVCYXQxbi10WUtsZG90c3pEcnhBdF8yQWoyMlN0MVlURGlrX1lKa0gzeDJlYlk0SUhVWjF5LTBaaVVjR2lIUVRtWFlVeDFEc0FXRkZfaDBJdm90emdLM1dielozT3NuWEV5U3h1ZDRaZU1HNjR6SXRQSFVib0JJU1JUcDhzQjBmV2VERFVFbkxsYV9fRUY4Y2tvSXFhZUh3ZDF4RmRKTWhDYUk1MFZhb2pwNFpONg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
