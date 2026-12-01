# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:27:12.467185+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 8, 'ai': 11, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 13 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 32.0%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 633.4700 |
| Return 1D (%) | 0.7170 |
| Return 1W (%) | 6.0023 |
| Return 1M (%) | 3.0049 |
| Return YTD (%) | -3.7857 |
| Return 1Y (%) | -1.9031 |
| Annualized volatility (%) | 42.7558 |
| Beta vs SPY | 1.3954 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.1921 |
| Downside deviation (rf=0, %) | 28.3842 |
| Sortino (rf=0) | 0.2893 |
| Historical VaR 95% (1D, %) | 3.9010 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4904 |
| Tracking error vs SPY (%) | 37.7325 |
| P/E (trailing) | 20.90 |
| P/B | 5.94 |
| EV/EBITDA | 14.21 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 17.82 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.04 |
| MA50 | 670.7042 |
| Close vs MA50 (%) | -5.5515 |
| MA200 | 626.5945 |
| Close vs MA200 (%) | 1.0973 |
| RSI (14, Wilder) | 51.3992 |
| MACD (12,26) | -12.3609 |
| MACD signal (9) | -16.4312 |
| MACD histogram | 4.0703 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 633.4700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7170 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.0023 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.0049 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.7857 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.9031 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.7558 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.3842 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2893 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9010 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4904 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.7325 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3954 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1921 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.8151 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0405 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.8997 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.3992 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.0703 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.5515 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.0973 -> Slightly above the moving-average trend level.

## TAILWINDS

### Meta Stock Climbs: What's Going On? - Meta Platforms (NASDAQ:META)
- Summary: Meta Stock Climbs: What's Going On? - Meta Platforms (NASDAQ:META)
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNbjFJTkRlT3l6WjFMc3hyNWNISGpoemg3S0FROWtKRnU3ck5YY2hTSzRQdnVVTnpabVR4M3d4NEdoVXMtdmdJU0ZkYk45cVBKdjNfSkpXX3VFQjhiZ3dtNVFYOVBtS2xJWFk4OHNxaXNnUWx5Vnh6WVZCUkhnSUx1eWo2UVJjdlMzR2d1R1pmRVJvM0tCNnJ0ZA?oc=5>

### Meta Platforms stock rallies as momentum signals support further gains amid short-term overheating risk
- Summary: Meta Platforms stock rallies as momentum signals support further gains amid short-term overheating risk
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPU0FnMFNjelVSVWJYMmUxM0QySHN6SURCMjZBVHVJM1JJY1IzRUFXYlFVekV2QnB6RUhIZlFrM1dDZ1lfWkZ4TUo0TzN0RkRIdVZieVlGN2pYX3d6SzgyYVg2UzdEQmVWUGstSDdDME1wYThELUFWM19VUkJEakdlMVYtcW40SlRSTTlB?oc=5>

### Meta Platforms Inc Stock (META) Moved Up by 3.52% on Nov 27: Facts Behind the Movement
- Summary: Meta Platforms Inc Stock (META) Moved Up by 3.52% on Nov 27: Facts Behind the Movement
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPamIxN3Z6LVNiZzBvVzUxZFVGLURpb094al9sNm9TckQ2RjlUNjZVdVVuNVBhUE1Gc3Y4ZUpwLUFwWEx2MTRIS1pGaVJVMGdOMnc1TGdtTXVJQ2hfX1FVNTZiTjc4a01RMDI0dUFMSV9MSjRwX0UxczQxc1NfUHNnMEU5aFpUM19iX1NF?oc=5>

### Meta Platforms stock rating reiterated by Citizens on data center growth
- Summary: Citizens reiterates positive rating citing data center expansion.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPRUtxNkowQWh2U1RhdFM1V2l4QTJOVmZYQldMdlljYWZaU0JocFQyRnJIakFPUXhlNzVNbVRsYUNkemJFR2xWd3hwbWt6YmI0Z24yaDBhck5BSGNkX1ZCbkk2ejRoWlYzZm5wUFFGbWpJMFlnQ3ZnLUt1MmlWWGVRb1BmNExOV3NSYXhvRWc2c2k0d2VjRDVvcnhsTHJwMXZqcHItSHJfXzdvdmlseUE4WXdjLWNsdDVHZXBaR01VNmVueW9Gd3JwOV9OLW8?oc=5>

## HEADWINDS

### Meta Shares Sink 23% From Peak as $145 Billion AI Bet Tests Investors' Patience
- Summary: Meta Shares Sink 23% From Peak as $145 Billion AI Bet Tests Investors' Patience
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE5kdjFnQXFaWWQwdmFOMUpXRmcwbkhxZnRSZHhqZFNMUm92UVVSUktFbzk1SjF3U2hhb1otOENUbHNWU3BjbHFsZnozYUxIQTROUlNpamxhcmN0eEluMVkxcWJCTDdyQ2hybE1VRHpxem1nNE1FNFE?oc=5>

### Meta appeases EC with new measures to stop illegal content (META:NASDAQ)
- Summary: Meta implements new content controls to satisfy European Commission.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPSkZaZi1OelZtUFBRdEl1bGdwYUtUUTA4Qk83WG1OX19CcW9SZ21vanpWSFY2V0VjQ3RCdW90bDJBakRCc3pmczk0NFduYWhhVHIzS2ZnUmRTZmNVRV9XcUhLZWNaVkNEZXd3VW9ya0w1UFBYYUtTUG1LbGRMWURPcHd2RXB3VWtyc0dCOUVMbnljajE1TF9hZ0tzd1A?oc=5>

### Meta Platforms, Inc. $META Stock: New York State Common Retirement Fund Trims Position
- Summary: NY State fund reduces Meta stake, indicating investor concern.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxQLWNPVW1PQUdDdE9keTFaSjd6SUFraFpfMnNadkVXWk9OQlRPeVdwVkNYSlc4Y2sydEYwNF9SU0dUVFVCV3Raa19BZWhpNlhOWnBpaUNSWU9xY3VWQlZ5U09PMThsbVJ4YmlzbWtYTkgwRGpwN3RLaXZlWWtza25tVERCaXdFb0ladFo1SWM1MXB6Nmh2ZWNCRUlPa0dyM0dzV3VtdHRoamZuQmV5TWZZZEtJemk5Q091Q01RdnlvU2ZEUTBaaThSSWFkWGh4NC03SFN5Z0JjWFlKNFE?oc=5>

### Meta Platforms, Inc. $META Stock: MRP Capital Investments LLC Trims Stake
- Summary: MRP Capital cuts Meta holdings, reflecting potential downside view.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxNMWtFcTBVdEpmeGloZDhHSUZRUmlKYUk3UEN1eXRLcS1MSHdHb2pDNFlPU0F2RU5OVERvd19EOWFTWWJWVjlzVG1BRlUzUDNDY2RtTlI0NWZiVFF5OUpUaVJPYXQ4RUpPREVzVzZHTFFyaGlrWWdOeldTRVN3dnhTdEluUmdLOHRBT1hyMjdScld2eWRYSmxHa09DM091SlM0OXRCT3Q5WFh4d2tMWWpNR1Zlakc4Ymk3MXotNXpiTzQtOG5qbzB0Q09R?oc=5>

## CATALYSTS

### Meta Stock: Why the Class C Dividend Is Suddenly on Hold
- Summary: Meta Stock: Why the Class C Dividend Is Suddenly on Hold
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQLW9TWmZrYWFDRzhiMFlSalR6YnlFekhNQ2FlSXExUFNMak5uWlZ0OUpWMmFwQThvR1M4VWFEcTN5Wk1hUmI4Rk44cU1UU2xQWDExQ1BjMHdnNkdOcWpScWVqT2hwTzRDazVNY3M0bzB0aGlTNlRCVlQyYzQwMHpuMTItdXl4MmxDcS1Zek9WUkhBZXhjeTlmSFRHNVlZWXRa?oc=5>

### Meta Stock And 2 AI Infrastructure Picks With Quality Growth Earnings
- Summary: Meta Stock And 2 AI Infrastructure Picks With Quality Growth Earnings
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPTDg2NmlUTXBTejA0d3VGbGN1TldUanJjdThEbjZEdzA4Nmd6NGkteE1NbDR0bkJrampEdldXZW9OSVBPWlRXTk50UV9zZU5ON2JKSzRsMmowckg3WjBnazdSeVpuSW0xcVRLbzBSMzFYQ0V0V090UGNNbEJ5aTJxYk9Cd0FDLXRxWFRla0tIZFR6Qm1QVW9TZS14akprR1hMcVEzVFJqOVZDZnRrQTdOcmxWUUM2LXFiQ0NiLV9DU09iVi05QjFHaFB30gHPAUFVX3lxTE1Nd3pKTnE1ZUxrY0hKMkNEREhLcVFZbGxXa2hnckc5aWc3ZW11NTd3NWRFdl96UnFJbEZPNmY3OFIwUTl6emtFVEVQZ0ZVTE5vS1FmTHFBQVFSOVBlUTdpYVpWNVAwQS1lNy1jWGhkcFFwM19qZl8yRWFwVlZlNTA0Qm9qZHNBTzI0LWN1ejdXMjFUWmF6cDNHOGVnMjRnOW93WGlIclRtUWpGRUtLdFlqWWtydThYYmdoUkJ6V2ZvN3FtWWhCdm5OaFRsSnZYTQ?oc=5>

### Meta Platforms, Inc. $META Stock: Castleark Management LLC Increases Stake
- Summary: Meta Platforms, Inc. $META Stock: Castleark Management LLC Increases Stake
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQUlZ0RmtuaWFNU0w0UmdNZ2NVSnpRdXdLb0VsbnlmblhjUmtTRlkwdlBkOVYzUC1JdS00clZYa0N5VWFiV1Z3UU1LOURXMHVuSlMyWnlOc1BLSEtBdUtkOXdOc0xFLUpaVHMwOF9nUnJ3S0RLTGgza1ZqWVc4YUpxdlJaNjFPV0p5UGUzd21CdjZ4bXhKNGduaTVGdHdFekJJUWw3dlhFZ09rOXZjOE5Fc1gyTHVWRU9xVUlXU2hiT1p5cDZwVVZIbmdTOA?oc=5>

### Meta Platforms, Inc. $META Stock Purchased by Arrow Capital Management LLC
- Summary: Meta Platforms, Inc. $META Stock Purchased by Arrow Capital Management LLC
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQN2hHdll3U2JSVE9sNlVscVhiZVUwdGJwY0l4N1BDVWhocngtVUtkM05uMjBNRDg0NDhobllWNkcybFdKSXVIT25SN1NObmlDaEF5elYyTXNGQkp2VERFekhrMHQ4OG5mMlkzZUt3N3BzWUZXcWhmemdNYnhGengwMlEzRWVmZjVHcFYyTnZyOTdaeU1HbFhMTDdtWHhDeHYtSG82TjQwaHE3ODJVckRPTkNlakxZTEpDYlNWbjFZdzFWUlpBYjVEZnpIN1c?oc=5>

### Meta Platforms: Looking Beyond Capex, At Efficiency Gains For 2027 (Upgrade)
- Summary: Analyst upgrade citing future efficiency gains for Meta.
- Date: 2026-11-28 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOcTFMZ1ZlRXQyalcxODFFdXNNZnJZRU80VThPTVRMb0R2VXdjX3E1Z3RvelpWdnJZYUJnQ1pMUS01cTZOOFhfalJ5aXFHLXg3WnlJaGtqNDAtT2dmVWpFQmNDS1BuZGh4QWpnaW5RS0RiWXBrckQ5a0tNcUM5bmV2dG5PYWZXR0lTSVdYQWZlcW5PbWxDcVY0WEJjcHZQSVN4bDNtby1oaS0zak93UC1IcjBNdi1HaXhfOENONg?oc=5>

### Meta’s Alexandr Wang Flags Muse Growth: Reports Say Muse Placed 53% Of Agentic AI Orders During Black Friday Week
- Summary: Muse AI platform drives 53% of agentic orders during Black Friday.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiggJBVV95cUxQbUk2X1U4ekF1MGNMUzBFRHZyaGZIYlUwSjlIT2IyMzhIaHExWVZTNFpyUzNwY012akNXdGczeVJaNVBzZ3ppNm53cXJ1MXZXS1pOUjJZbE84YUhTRnVoS3loN0F5X3VaRkUtV2RzM2xaU1Z6X19GcWtUQUEtUjI1dXI5NGFpREpKVEYySWhxcW9iWXVUSjM0UzR5cGJfSEMtOVQ0SnZ4azlJeGxBaUUyUFdzQ21Vbmg5MUsyZjlrbTczaW9yaElTU3FrT0Q1dVFlc2dpS281TzhxSXVTcFJRZHFNeTBiSThZd29ZTklYMFU0MVJ2OWlVOTJWZHlqdkVZQlE?oc=5>

### Meta Platforms, Inc. $META Stock Position Boosted by Bamco Inc. NY
- Summary: Bamco Inc. increased its Meta stake, indicating confidence in the company.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFhocV9BeFZnVHhFMmc5T1lOdkRxUklzUzVaVHJFTjFlZDdXaUJJa1F1X2V3TG9qaTZlbmRKZ0h4bU5qVXBZS3hkaFRidE9jR25fYkp6dGMwWFVRWFJ4TVhidHktWnZXSTYyS2RFQnU2OEt6bGxuUncxWVZoYzlDeXZYVE1KUk9UclNqWEgwbWE0V0tDWVctM2FqeGZHc3ZDZGg0b0l5REVxcWVGQXgtV0xJeVQzZDhFbmdiUVVwa2I?oc=5>

### Meta Platforms (NASDAQ:META) Stock Price Up 3.2% - Time to Buy?
- Summary: Meta shares rose 3.2%, suggesting a potential buying opportunity.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNMzR4cjhpMHNZRDJ6QlhPM3NkSlRCMzFwUThDZ3RCZ0VuaGFRSm1HUHVBN1BaSVJ5eUF3bXVNUDRyZmJkVnltMFNhRW0yeU9aM2dPYmp1MGV0clY0TGxYcGduakpsN01sZWhPUFhERU9vUnhHRUNrV2IycDA5cEE2OXAzVW1uTjZGcFd0cFNHYVBPbkhpR2tBOFhGdW1PTno3X1NkNm9QeXQ3eGFqMTJIenlWYkJpbGM?oc=5>

### Meta Platforms, Inc. $META Stock: Aspen Grove Capital LLC Trims Position
- Summary: Aspen Grove Capital reduced its Meta holdings, possibly signaling a shift in outlook.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxNejZiLU5FRHJiTVE3YWotMmNaMkRNWHcyZXhYRkg0V21PRWROYV94bE1zTFYxQmoyTXgzbkhNUm1FWXBTWi02Z01rWDBNYnlIcWVHOUt5eUNCU2t3eVk0Q1JPbXhLajY2d3gzdFFTRXhsRjJ5MDJYT244VU5yZ0M4eUh4OW9TdmlZdkNPbTlHcm5kUVh4ZmEtLW5LcklhWHZ5VEVKaHRDdU1lbE0wektoNWsyb2JUaDFGT3czQ3Vrb0JMZ0lJUjlqeA?oc=5>

### Meta Platforms, Inc. $META Stock: Modern Wealth Management LLC Grows Holdings
- Summary: Modern Wealth Management increased its Meta stake, reflecting bullish sentiment.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQRmZ5a3UySjRXcXFabFBYdWFDYzlYNXl1Z0wwb05mYUQwSlNGTE43VjZ3NF96U19Hcy1BMFZITkVxTllQX2J5aUYwMmQtYnVtdkQ0eUhBSGJuY3ZNR0NFeE9rSUZoeW9QWEpncEpGWVdkWmZiRUFEN05RNUJtZHFLVVNhbzVRcVhmdjN5RU1GVDl5aDJTb2tmY1RhQXBENlE2RFpnWkh5ZlVZUktWREd6ZnRqN0I0OU05MWFVR1Jtbk9pQk4yamdYdlRTdWpVa2M?oc=5>

## RISKS

### Will Superintelligence Change Meta? Alexandr Wang’s AI Warning Explained for META Investors.
- Summary: AI warning suggests potential future changes to Meta’s operations.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNOWRuUkFscVZPblNnS1l4ME9ZUVNIZ2k5NWNGZkxkQm9ET05CR0d0RlI5WEZ0SzdNaWNKZGx2SGRKVUV4Vll4azJNZzJKRTNWeFloNzdZVGhXTVF4OGdxdkE1SDlpdE9IcWFnb2RwZ0RFdjdzUW1scTlTRXI5bmphOUw4SjdiS2xyaHh3aUhZR0hQWG4wb2tGT3NtdlBaUmJpcmhiR2xPOFQ5cVk?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **20.90** | **5.94** | **14.21** | **26.10** | **1,619,302,023,168.00 USD** | **-1.90** |
| GOOGL | 15.41 | 5.50 | 19.04 | 24.70 | 3,628,696,862,720.00 USD | -7.57 |
| SNAP | N/A | 4.12 | 55.93 | 14.30 | 9,237,185,536.00 USD | -30.34 |
| PINS | 83.62 | 3.70 | 37.95 | 11.90 | 11,510,301,696.00 USD | -23.16 |

Peers fetched as_of: 2026-11-30; META reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimAFBVV95cUxNbjFJTkRlT3l6WjFMc3hyNWNISGpoemg3S0FROWtKRnU3ck5YY2hTSzRQdnVVTnpabVR4M3d4NEdoVXMtdmdJU0ZkYk45cVBKdjNfSkpXX3VFQjhiZ3dtNVFYOVBtS2xJWFk4OHNxaXNnUWx5Vnh6WVZCUkhnSUx1eWo2UVJjdlMzR2d1R1pmRVJvM0tCNnJ0ZA?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPU0FnMFNjelVSVWJYMmUxM0QySHN6SURCMjZBVHVJM1JJY1IzRUFXYlFVekV2QnB6RUhIZlFrM1dDZ1lfWkZ4TUo0TzN0RkRIdVZieVlGN2pYX3d6SzgyYVg2UzdEQmVWUGstSDdDME1wYThELUFWM19VUkJEakdlMVYtcW40SlRSTTlB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPamIxN3Z6LVNiZzBvVzUxZFVGLURpb094al9sNm9TckQ2RjlUNjZVdVVuNVBhUE1Gc3Y4ZUpwLUFwWEx2MTRIS1pGaVJVMGdOMnc1TGdtTXVJQ2hfX1FVNTZiTjc4a01RMDI0dUFMSV9MSjRwX0UxczQxc1NfUHNnMEU5aFpUM19iX1NF?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPRUtxNkowQWh2U1RhdFM1V2l4QTJOVmZYQldMdlljYWZaU0JocFQyRnJIakFPUXhlNzVNbVRsYUNkemJFR2xWd3hwbWt6YmI0Z24yaDBhck5BSGNkX1ZCbkk2ejRoWlYzZm5wUFFGbWpJMFlnQ3ZnLUt1MmlWWGVRb1BmNExOV3NSYXhvRWc2c2k0d2VjRDVvcnhsTHJwMXZqcHItSHJfXzdvdmlseUE4WXdjLWNsdDVHZXBaR01VNmVueW9Gd3JwOV9OLW8?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE5kdjFnQXFaWWQwdmFOMUpXRmcwbkhxZnRSZHhqZFNMUm92UVVSUktFbzk1SjF3U2hhb1otOENUbHNWU3BjbHFsZnozYUxIQTROUlNpamxhcmN0eEluMVkxcWJCTDdyQ2hybE1VRHpxem1nNE1FNFE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPSkZaZi1OelZtUFBRdEl1bGdwYUtUUTA4Qk83WG1OX19CcW9SZ21vanpWSFY2V0VjQ3RCdW90bDJBakRCc3pmczk0NFduYWhhVHIzS2ZnUmRTZmNVRV9XcUhLZWNaVkNEZXd3VW9ya0w1UFBYYUtTUG1LbGRMWURPcHd2RXB3VWtyc0dCOUVMbnljajE1TF9hZ0tzd1A?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxQLWNPVW1PQUdDdE9keTFaSjd6SUFraFpfMnNadkVXWk9OQlRPeVdwVkNYSlc4Y2sydEYwNF9SU0dUVFVCV3Raa19BZWhpNlhOWnBpaUNSWU9xY3VWQlZ5U09PMThsbVJ4YmlzbWtYTkgwRGpwN3RLaXZlWWtza25tVERCaXdFb0ladFo1SWM1MXB6Nmh2ZWNCRUlPa0dyM0dzV3VtdHRoamZuQmV5TWZZZEtJemk5Q091Q01RdnlvU2ZEUTBaaThSSWFkWGh4NC03SFN5Z0JjWFlKNFE?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxNMWtFcTBVdEpmeGloZDhHSUZRUmlKYUk3UEN1eXRLcS1MSHdHb2pDNFlPU0F2RU5OVERvd19EOWFTWWJWVjlzVG1BRlUzUDNDY2RtTlI0NWZiVFF5OUpUaVJPYXQ4RUpPREVzVzZHTFFyaGlrWWdOeldTRVN3dnhTdEluUmdLOHRBT1hyMjdScld2eWRYSmxHa09DM091SlM0OXRCT3Q5WFh4d2tMWWpNR1Zlakc4Ymk3MXotNXpiTzQtOG5qbzB0Q09R?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQLW9TWmZrYWFDRzhiMFlSalR6YnlFekhNQ2FlSXExUFNMak5uWlZ0OUpWMmFwQThvR1M4VWFEcTN5Wk1hUmI4Rk44cU1UU2xQWDExQ1BjMHdnNkdOcWpScWVqT2hwTzRDazVNY3M0bzB0aGlTNlRCVlQyYzQwMHpuMTItdXl4MmxDcS1Zek9WUkhBZXhjeTlmSFRHNVlZWXRa?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPTDg2NmlUTXBTejA0d3VGbGN1TldUanJjdThEbjZEdzA4Nmd6NGkteE1NbDR0bkJrampEdldXZW9OSVBPWlRXTk50UV9zZU5ON2JKSzRsMmowckg3WjBnazdSeVpuSW0xcVRLbzBSMzFYQ0V0V090UGNNbEJ5aTJxYk9Cd0FDLXRxWFRla0tIZFR6Qm1QVW9TZS14akprR1hMcVEzVFJqOVZDZnRrQTdOcmxWUUM2LXFiQ0NiLV9DU09iVi05QjFHaFB30gHPAUFVX3lxTE1Nd3pKTnE1ZUxrY0hKMkNEREhLcVFZbGxXa2hnckc5aWc3ZW11NTd3NWRFdl96UnFJbEZPNmY3OFIwUTl6emtFVEVQZ0ZVTE5vS1FmTHFBQVFSOVBlUTdpYVpWNVAwQS1lNy1jWGhkcFFwM19qZl8yRWFwVlZlNTA0Qm9qZHNBTzI0LWN1ejdXMjFUWmF6cDNHOGVnMjRnOW93WGlIclRtUWpGRUtLdFlqWWtydThYYmdoUkJ6V2ZvN3FtWWhCdm5OaFRsSnZYTQ?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQUlZ0RmtuaWFNU0w0UmdNZ2NVSnpRdXdLb0VsbnlmblhjUmtTRlkwdlBkOVYzUC1JdS00clZYa0N5VWFiV1Z3UU1LOURXMHVuSlMyWnlOc1BLSEtBdUtkOXdOc0xFLUpaVHMwOF9nUnJ3S0RLTGgza1ZqWVc4YUpxdlJaNjFPV0p5UGUzd21CdjZ4bXhKNGduaTVGdHdFekJJUWw3dlhFZ09rOXZjOE5Fc1gyTHVWRU9xVUlXU2hiT1p5cDZwVVZIbmdTOA?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQN2hHdll3U2JSVE9sNlVscVhiZVUwdGJwY0l4N1BDVWhocngtVUtkM05uMjBNRDg0NDhobllWNkcybFdKSXVIT25SN1NObmlDaEF5elYyTXNGQkp2VERFekhrMHQ4OG5mMlkzZUt3N3BzWUZXcWhmemdNYnhGengwMlEzRWVmZjVHcFYyTnZyOTdaeU1HbFhMTDdtWHhDeHYtSG82TjQwaHE3ODJVckRPTkNlakxZTEpDYlNWbjFZdzFWUlpBYjVEZnpIN1c?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOcTFMZ1ZlRXQyalcxODFFdXNNZnJZRU80VThPTVRMb0R2VXdjX3E1Z3RvelpWdnJZYUJnQ1pMUS01cTZOOFhfalJ5aXFHLXg3WnlJaGtqNDAtT2dmVWpFQmNDS1BuZGh4QWpnaW5RS0RiWXBrckQ5a0tNcUM5bmV2dG5PYWZXR0lTSVdYQWZlcW5PbWxDcVY0WEJjcHZQSVN4bDNtby1oaS0zak93UC1IcjBNdi1HaXhfOENONg?oc=5
- https://news.google.com/rss/articles/CBMiggJBVV95cUxQbUk2X1U4ekF1MGNMUzBFRHZyaGZIYlUwSjlIT2IyMzhIaHExWVZTNFpyUzNwY012akNXdGczeVJaNVBzZ3ppNm53cXJ1MXZXS1pOUjJZbE84YUhTRnVoS3loN0F5X3VaRkUtV2RzM2xaU1Z6X19GcWtUQUEtUjI1dXI5NGFpREpKVEYySWhxcW9iWXVUSjM0UzR5cGJfSEMtOVQ0SnZ4azlJeGxBaUUyUFdzQ21Vbmg5MUsyZjlrbTczaW9yaElTU3FrT0Q1dVFlc2dpS281TzhxSXVTcFJRZHFNeTBiSThZd29ZTklYMFU0MVJ2OWlVOTJWZHlqdkVZQlE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQMFhocV9BeFZnVHhFMmc5T1lOdkRxUklzUzVaVHJFTjFlZDdXaUJJa1F1X2V3TG9qaTZlbmRKZ0h4bU5qVXBZS3hkaFRidE9jR25fYkp6dGMwWFVRWFJ4TVhidHktWnZXSTYyS2RFQnU2OEt6bGxuUncxWVZoYzlDeXZYVE1KUk9UclNqWEgwbWE0V0tDWVctM2FqeGZHc3ZDZGg0b0l5REVxcWVGQXgtV0xJeVQzZDhFbmdiUVVwa2I?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNMzR4cjhpMHNZRDJ6QlhPM3NkSlRCMzFwUThDZ3RCZ0VuaGFRSm1HUHVBN1BaSVJ5eUF3bXVNUDRyZmJkVnltMFNhRW0yeU9aM2dPYmp1MGV0clY0TGxYcGduakpsN01sZWhPUFhERU9vUnhHRUNrV2IycDA5cEE2OXAzVW1uTjZGcFd0cFNHYVBPbkhpR2tBOFhGdW1PTno3X1NkNm9QeXQ3eGFqMTJIenlWYkJpbGM?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxNejZiLU5FRHJiTVE3YWotMmNaMkRNWHcyZXhYRkg0V21PRWROYV94bE1zTFYxQmoyTXgzbkhNUm1FWXBTWi02Z01rWDBNYnlIcWVHOUt5eUNCU2t3eVk0Q1JPbXhLajY2d3gzdFFTRXhsRjJ5MDJYT244VU5yZ0M4eUh4OW9TdmlZdkNPbTlHcm5kUVh4ZmEtLW5LcklhWHZ5VEVKaHRDdU1lbE0wektoNWsyb2JUaDFGT3czQ3Vrb0JMZ0lJUjlqeA?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQRmZ5a3UySjRXcXFabFBYdWFDYzlYNXl1Z0wwb05mYUQwSlNGTE43VjZ3NF96U19Hcy1BMFZITkVxTllQX2J5aUYwMmQtYnVtdkQ0eUhBSGJuY3ZNR0NFeE9rSUZoeW9QWEpncEpGWVdkWmZiRUFEN05RNUJtZHFLVVNhbzVRcVhmdjN5RU1GVDl5aDJTb2tmY1RhQXBENlE2RFpnWkh5ZlVZUktWREd6ZnRqN0I0OU05MWFVR1Jtbk9pQk4yamdYdlRTdWpVa2M?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNOWRuUkFscVZPblNnS1l4ME9ZUVNIZ2k5NWNGZkxkQm9ET05CR0d0RlI5WEZ0SzdNaWNKZGx2SGRKVUV4Vll4azJNZzJKRTNWeFloNzdZVGhXTVF4OGdxdkE1SDlpdE9IcWFnb2RwZ0RFdjdzUW1scTlTRXI5bmphOUw4SjdiS2xyaHh3aUhZR0hQWG4wb2tGT3NtdlBaUmJpcmhiR2xPOFQ5cVk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
