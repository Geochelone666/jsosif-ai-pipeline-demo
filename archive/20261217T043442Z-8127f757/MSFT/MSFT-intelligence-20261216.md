# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:48:15.532756+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 8, 'ai': 9, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 422.2900 |
| Return 1D (%) | 0.0024 |
| Return 1W (%) | -7.7748 |
| Return 1M (%) | -18.3178 |
| Return YTD (%) | -11.9577 |
| Return 1Y (%) | -10.6215 |
| Annualized volatility (%) | 34.8849 |
| Beta vs SPY | 0.9468 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | -0.1519 |
| Downside deviation (rf=0, %) | 22.8376 |
| Sortino (rf=0) | -0.2321 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4205 |
| Tracking error vs SPY (%) | 31.6616 |
| P/E (trailing) | 22.04 |
| P/B | 6.67 |
| EV/EBITDA | 15.58 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 17.43 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.10 |
| MA50 | 504.4200 |
| Close vs MA50 (%) | -16.2821 |
| MA200 | 447.5481 |
| Close vs MA200 (%) | -5.6437 |
| RSI (14, Wilder) | 27.8252 |
| MACD (12,26) | -22.3004 |
| MACD signal (9) | -17.7484 |
| MACD histogram | -4.5520 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 422.2900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0024 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.7748 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -18.3178 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -11.9577 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -10.6215 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.8849 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8376 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2321 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4205 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6616 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9468 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1519 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.4300 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0955 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.0402 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 27.8252 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -4.5520 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.2821 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.6437 -> Clearly below the moving-average trend level.

## TAILWINDS

### Microsoft Stock Rises: What's Happening?
- Summary: Microsoft Stock Rises: What's Happening?
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1E1TmhheWszZVVRb0xTMjF4NEpycG9SVHJQVmxvZHplMXhkUXQ4NTZ0bkFhV1ZESWNfaldOMmNmaDNXYnotRmJRVHUtZ01Zc09BZHZQMDJpVl9JU05IaUJOcTZ2MFdhd1ZPSjhzVGhJMzVJOEZDdHlMb3B3UGw1S2ZiUm9yVXN2YzRiOUdOLTgyZW5kY05vX1VGeTFjcTA?oc=5>

### Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Summary: Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5>

## HEADWINDS

### Microsoft Stock (NASDAQ:MSFT) Slips amid Microsoft 365 Flaw Discovery
- Summary: Microsoft Stock (NASDAQ:MSFT) Slips amid Microsoft 365 Flaw Discovery
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNemxmWEVNVlpEaVo1eTNSQlFiVzhuVXdFR2w4X1NLNWJQU001STVhM3NDeEM3bTJJME9FeWZQcDJFLTU5T1hQS1BNbHlTcG1KY0FUMEVaeVdDWVhBZlg1Y3FSR0Z5YUdUUHlWYnlSS2ROVC1TZHdSOGNucDc3MUlkYUprcTA0NU5wTmM3Z3FLekdraGx4TGxUS0xvbXA?oc=5>

### Microsoft Stock (MSFT) Slips amid a GTA VI Achievement Ban Controversy
- Summary: Microsoft Stock (MSFT) Slips amid a GTA VI Achievement Ban Controversy
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQclRZZXI0YW5wY01WMlBkTFJReVpDXzN3WFlqMDAyeGFmUmJGNnBkNWRtcFFpQkhEQXVXYy1wTE8xRjdtOVd4ZUpqRm1ILThFV3N0YWh1XzBPODJrdUtXZDlLMnF1cTV2TUxfOU5ITXZ2TlRvLXJRWk53NHExZ0V0Y1Q4RURJZnJFX1kzZ2trMkdYcmdoeU93UmVGVlhiTk0?oc=5>

### Microsoft Stock (NASDAQ:MSFT) Slips amid Changes at the UK Atomic Energy Authority
- Summary: Microsoft Stock (NASDAQ:MSFT) Slips amid Changes at the UK Atomic Energy Authority
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPOWhqeFNJalhDc1hvSVotZWkxRzJ5bGVqY3NnbDRHanZKOHZ4T1lvOUY2bzdKb1NWc0xmeG9rUG8wVFpzUTZjLVdySjctaExVelZBVUpyZUVBa1Rya01vY211cDNhem9BMkh4WXAwaks2ZWFETmpZTVdVRlFCeExOa29Kd2tnSjBVbDBaa3Z3RFozYVVCN2RYd1NFLWNPekxMa3dTS2ZIWTdJdHVla0E?oc=5>

### Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Summary: Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_AFBVV95cUxPWkhSNHJjYTZzQ21kdXp6ejBVS3JTY3RxckJMRmp6MEVoaTdPUEIwUzhESHY4ZmdIWkRJQUdhMzB5TkhHWW5LbjlVUUU2bFJPdmtMZXV1MVJEZmwzNVdlQnZpXy1uQURyRnhTd0x6NGNjU0RrN3BNVm1LX0NJSlpIUzZtVU5yU0ZUZVk5cS14RzF5ZjFGQmpfV3dicEhxTkwydFU4eUtjV01pY3cxbGdBYURjc3dyMllVUVFxTHpWZlFaV0tfSmxpdEJPeC1mVm5XZHVXZFpVeENKWXVzNXhLVXNnV3lDN0hMa2FQbUpOTnhjXzY2LTV0QmFpc1Y?oc=5>

### Microsoft (MSFT) Stock May Be 44% Undervalued On Cyberattack Fallout
- Summary: Microsoft’s stock may be undervalued due to cyberattack fallout, suggesting a potential rebound.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOS0pzVFFkU1JjdFNOZVZHb1E2MHBySjdNZ2w0ZnhFUnVkcVVoSlppcmJZczhDeHJZRmVSaXdMdEU4NG0tS3JPNk5pd0V0bGFVZlRyS0c3RzV4Y1ByX2cyallzS0N3RjZCVnR3emlHMFJHVXNpeGpyVm5jcUQ1MkhLaWc3ellFYVVMUW83Y0N1Q2x6VHFsZi1KRVlNcTJvcmtFVFZQV0xReTVzYlprTzhVOWF0Rzh4TUlucEI4NnlCVEZGY3ZQelJF0gHMAUFVX3lxTE9fc1ZtR0pyRlBzXzEwQk83RFlVUDZCbzNFLUhuRXNaNWxxYjdVU0NvSngtT1R4YkxpTWdKUW9OeUFJRnBMXzhpMkQ1bi1USzNFenhGc19xQjFxN3N1S2lTTEpQWDhRdklDeWJZdE52eEJueW4yb21hdjVwZWNrN2t3TVEwZ09uUEM2X0xITGVncExqMGtrb0Y1MDJUREJlTnJFdlFwc09zQlRfTzV0ZXplVVRUd0RjdjFJeDVhRjcyRDFnSWN4amtnWTJrXw?oc=5>

### Microsoft Was the One Stock Retirees Never Worried About. It Just Fell 23% in Six Weeks
- Summary: Microsoft’s share price dropped 23% over six weeks, indicating short‑term weakness.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxNT05fMGNlVWNJakVnb2d1RWotbVZIdTM1WnhJRW1kaUFpdFp4TER0NmhNN1dWQUx2a0RhaWk1TlBkdGxVSV9uQlJJRHN0YlhQcjlVU1U1QXp4ZGsyRlB0aUdlZ3Via2RHQnBSdC1JbVQxd3E1R05fVUNfZFhqWGVYNFRRMVZWNHRadlE2dy0wdmg4QnNQUGExZ3RwemRudnVXZ3AwcWNQQ1NzcEF3aTZMdlpleDd6VkNXWk9NRl9iRkRBclZHTllDbg?oc=5>

### Microsoft Stock Just Fell 20% From Its Record High for the 15th Time Since 1986. History Says What Came Next.
- Summary: Microsoft shares dropped 20% from record high, marking 15th decline since 1986, indicating potential market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxPOXBGeDZYRV9obmQ1dy1vZ094ajczMkEyLU41MmtYRzBZRFAtMXdwR3czNUtTU0JZZm44YlZRdk1QbFFiZkxiM2ZZb2Y3azFCYTF6TTVPYnNqMzY2NHZNNDJ6NEY0TExPb3I4bzhvZ21QTVBVeFF4ZTZSeTYtbm9NWDV4V2VVRGgwN1JYbV9xU1R0NERTaDBSNTh6OGUwZnJHTTl3WGpVY1JwYlBKU0lXT1lpaG8tTkZLZVJoX3gtc1JxZlFBbjN4REVKQVpLa0lRdDg1SW9Pa0hjeEN3QVlXUlRpTQ?oc=5>

## CATALYSTS

### MSFT Stock: JPMorgan Adds Microsoft to Analyst Focus List With $625 Price Target
- Summary: MSFT Stock: JPMorgan Adds Microsoft to Analyst Focus List With $625 Price Target
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQdXhYXzZnOFhyWlRPY0Q2NExNN00xZ2dPUGJMdm82UVlUY2tTc3ZnSWo2blczRWNwYkh2MGlMSzNuZGw1eDVSbVdzVC13aHFrTUVxZXNoVTdYcW8xcnVZYjBOWTlZZDR4N3p1SHV3OXJQX3NKMFc4T0NucUxzdjhPazEyMEtHaWQzaVV2UXVHZVM1QmRvczhodzJGYUVPUzlMUGROaFJERFMwZmZpMjM0MWZXVjUzenhrc0HSAb8BQVVfeXFMT1dtUk54enVfTThWX2FKemxOS3NqN2g5TmdHc19vdlc1QzY5MjM2M2JTSkVEbGFFYVcyY2ljQUxGOUtqSjRzdE5UWU1yMkEzS1FTR2Nfc05va0RPVXU0WVNySEhPRkthZmJMY0lsUDhzdlVHWXQ3cEphSFBUMzJnN3BnQnA4MUtBUlM3MXZuTWRZWjB5N09wOW11OXI0djctQUdOT3YxS3RtQlBGODRQYUNtWVlUNkdfYUdmQ0tYZ2s?oc=5>

### Microsoft rises as JPMorgan adds to Analyst Focus List (MSFT)
- Summary: Microsoft rises as JPMorgan adds to Analyst Focus List (MSFT)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPS25oeU5NcHNmODdSMHdyelZxWmoyaDV2Rm03RWp5U19zTU1UM1hFOVdURnMtbzBaTkhET0ZDMXBSdUNkMjVwM19tMk56cG1UOGNPeE81OHBxaXBuTUN4UThZTVhaM19UcWZKcm50MDdjVERad2xqZENQb2syeWNCU0FWSkdiQ3Y1RHF1RFpTVldESlNjUWc0?oc=5>

### Microsoft (MSFT) Stock Moves -1.30%: What You Should Know
- Summary: Microsoft shares fell 1.3% amid market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5>

### 80 Million Active Weekly Copilot Users Helps Microsoft Stock (NASDAQ:MSFT) Tick Up
- Summary: Microsoft’s Copilot user base hits 80M weekly, boosting confidence in AI services.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPTVpCVi02Z1U3WFltaGhpY2gtWGQzSVlidnZhQjJ2SGxXZGJsSEtaYWxZSXBmeTBoeTFSenpSTlZqTV9CeENfcDh1NHpOTGJ1SkpITGxJdmk2TkpwYUdpZnNxdlZwRExseDQ1dHlSTEcwcUxPSjRkZGgtOWtoNkNteWJPS0J2UF9oeTdqVzljMWFGTVF2Y2RrU2RaU0JZa19CX0ZaZWs3VERveC1Sc2c?oc=5>

## RISKS

### How to Play MSFT Stock as Microsoft Faces a Perfect Storm
- Summary: Analysts warn of potential challenges for MSFT amid market pressures.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQQThTTkJkSGtSVWtSc1N2R09CTzA4RWdNQkxNTllWMEdIejF1dG1QY3BQRGNzOGtYbnRSSlVSNS1WYWZxX2JyVzNPMGN6ZEV2VEFBdlcydmdzWEJRZUhySlk5Nm8xSnlBZElZVG9UQmFFZGc3QzhWYjJnLU5fdGdmNU9HOWVnUDJnT3luWDRnUl9yUlktTkJJa2xMRHVKYm53QXY0?oc=5>

### Microsoft Stock Called Oversold After Service Outages
- Summary: Service outages led to oversold sentiment on MSFT stock.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5>

### The Chip Morgan Stanley Flagged at Microsoft (MSFT)
- Summary: Morgan Stanley flagged chip-related concerns for MSFT.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNSEx1YzZhYXpFQVdtSEx4UDJpSWxjMWN6TVVKRGlDZk0waTB3LWFIRnlCNHladDNFb1AxbjFQdVpBRzFnNHpVSGlyaURkcEZWZXZVY0x6SFY2V0poaHRxSnNSa0xLLW5wejVJb2xOcF92RmFYTXo4TWhFY3U3OVBxSmxfYmlkd1VwNV9pNmhNWmlTcHI4cGRyRFZpRHgzS09yajRwdw?oc=5>

### 24% Microsoft Stock Crash Sparks a 2027 Bull Case as JPMorgan Sees AI Fears Overdone
- Summary: Microsoft shares fell 24%, raising concerns but also a bullish outlook.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxONV94WGlBaGZJNS1zOHc2QVd0enVjb2hybDBXakhVN0lVQjRkUXRTZ1J3UXEweWVwRlYwdGpvV3pOUVNkRERzNXlENzlGSm9fOWhrbUM3UGtua2VreWwzTWNidEJMX3B3dXVTOWNJVTdUenZkQkZHX3hSeThBSDNFaXFHbmhsQ0RDd1dXVjhsbW8tMVNCamN5R2hzaE0?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **22.04** | **6.67** | **15.58** | **18.80** | **3,136,007,700,480.00 USD** | **-10.62** |
| ORCL | 19.18 | 4.23 | 12.29 | 37.60 | 350,492,721,152.00 USD | -39.61 |
| GOOGL | 13.89 | 4.96 | 17.11 | 24.70 | 3,270,203,932,672.00 USD | -13.00 |
| AMZN | 19.91 | 4.41 | 15.77 | 12.10 | 2,706,420,269,056.00 USD | 12.46 |

Peers fetched as_of: 2026-12-16; MSFT reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1E1TmhheWszZVVRb0xTMjF4NEpycG9SVHJQVmxvZHplMXhkUXQ4NTZ0bkFhV1ZESWNfaldOMmNmaDNXYnotRmJRVHUtZ01Zc09BZHZQMDJpVl9JU05IaUJOcTZ2MFdhd1ZPSjhzVGhJMzVJOEZDdHlMb3B3UGw1S2ZiUm9yVXN2YzRiOUdOLTgyZW5kY05vX1VGeTFjcTA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNemxmWEVNVlpEaVo1eTNSQlFiVzhuVXdFR2w4X1NLNWJQU001STVhM3NDeEM3bTJJME9FeWZQcDJFLTU5T1hQS1BNbHlTcG1KY0FUMEVaeVdDWVhBZlg1Y3FSR0Z5YUdUUHlWYnlSS2ROVC1TZHdSOGNucDc3MUlkYUprcTA0NU5wTmM3Z3FLekdraGx4TGxUS0xvbXA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQclRZZXI0YW5wY01WMlBkTFJReVpDXzN3WFlqMDAyeGFmUmJGNnBkNWRtcFFpQkhEQXVXYy1wTE8xRjdtOVd4ZUpqRm1ILThFV3N0YWh1XzBPODJrdUtXZDlLMnF1cTV2TUxfOU5ITXZ2TlRvLXJRWk53NHExZ0V0Y1Q4RURJZnJFX1kzZ2trMkdYcmdoeU93UmVGVlhiTk0?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPOWhqeFNJalhDc1hvSVotZWkxRzJ5bGVqY3NnbDRHanZKOHZ4T1lvOUY2bzdKb1NWc0xmeG9rUG8wVFpzUTZjLVdySjctaExVelZBVUpyZUVBa1Rya01vY211cDNhem9BMkh4WXAwaks2ZWFETmpZTVdVRlFCeExOa29Kd2tnSjBVbDBaa3Z3RFozYVVCN2RYd1NFLWNPekxMa3dTS2ZIWTdJdHVla0E?oc=5
- https://news.google.com/rss/articles/CBMi_AFBVV95cUxPWkhSNHJjYTZzQ21kdXp6ejBVS3JTY3RxckJMRmp6MEVoaTdPUEIwUzhESHY4ZmdIWkRJQUdhMzB5TkhHWW5LbjlVUUU2bFJPdmtMZXV1MVJEZmwzNVdlQnZpXy1uQURyRnhTd0x6NGNjU0RrN3BNVm1LX0NJSlpIUzZtVU5yU0ZUZVk5cS14RzF5ZjFGQmpfV3dicEhxTkwydFU4eUtjV01pY3cxbGdBYURjc3dyMllVUVFxTHpWZlFaV0tfSmxpdEJPeC1mVm5XZHVXZFpVeENKWXVzNXhLVXNnV3lDN0hMa2FQbUpOTnhjXzY2LTV0QmFpc1Y?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOS0pzVFFkU1JjdFNOZVZHb1E2MHBySjdNZ2w0ZnhFUnVkcVVoSlppcmJZczhDeHJZRmVSaXdMdEU4NG0tS3JPNk5pd0V0bGFVZlRyS0c3RzV4Y1ByX2cyallzS0N3RjZCVnR3emlHMFJHVXNpeGpyVm5jcUQ1MkhLaWc3ellFYVVMUW83Y0N1Q2x6VHFsZi1KRVlNcTJvcmtFVFZQV0xReTVzYlprTzhVOWF0Rzh4TUlucEI4NnlCVEZGY3ZQelJF0gHMAUFVX3lxTE9fc1ZtR0pyRlBzXzEwQk83RFlVUDZCbzNFLUhuRXNaNWxxYjdVU0NvSngtT1R4YkxpTWdKUW9OeUFJRnBMXzhpMkQ1bi1USzNFenhGc19xQjFxN3N1S2lTTEpQWDhRdklDeWJZdE52eEJueW4yb21hdjVwZWNrN2t3TVEwZ09uUEM2X0xITGVncExqMGtrb0Y1MDJUREJlTnJFdlFwc09zQlRfTzV0ZXplVVRUd0RjdjFJeDVhRjcyRDFnSWN4amtnWTJrXw?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxNT05fMGNlVWNJakVnb2d1RWotbVZIdTM1WnhJRW1kaUFpdFp4TER0NmhNN1dWQUx2a0RhaWk1TlBkdGxVSV9uQlJJRHN0YlhQcjlVU1U1QXp4ZGsyRlB0aUdlZ3Via2RHQnBSdC1JbVQxd3E1R05fVUNfZFhqWGVYNFRRMVZWNHRadlE2dy0wdmg4QnNQUGExZ3RwemRudnVXZ3AwcWNQQ1NzcEF3aTZMdlpleDd6VkNXWk9NRl9iRkRBclZHTllDbg?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPOXBGeDZYRV9obmQ1dy1vZ094ajczMkEyLU41MmtYRzBZRFAtMXdwR3czNUtTU0JZZm44YlZRdk1QbFFiZkxiM2ZZb2Y3azFCYTF6TTVPYnNqMzY2NHZNNDJ6NEY0TExPb3I4bzhvZ21QTVBVeFF4ZTZSeTYtbm9NWDV4V2VVRGgwN1JYbV9xU1R0NERTaDBSNTh6OGUwZnJHTTl3WGpVY1JwYlBKU0lXT1lpaG8tTkZLZVJoX3gtc1JxZlFBbjN4REVKQVpLa0lRdDg1SW9Pa0hjeEN3QVlXUlRpTQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQdXhYXzZnOFhyWlRPY0Q2NExNN00xZ2dPUGJMdm82UVlUY2tTc3ZnSWo2blczRWNwYkh2MGlMSzNuZGw1eDVSbVdzVC13aHFrTUVxZXNoVTdYcW8xcnVZYjBOWTlZZDR4N3p1SHV3OXJQX3NKMFc4T0NucUxzdjhPazEyMEtHaWQzaVV2UXVHZVM1QmRvczhodzJGYUVPUzlMUGROaFJERFMwZmZpMjM0MWZXVjUzenhrc0HSAb8BQVVfeXFMT1dtUk54enVfTThWX2FKemxOS3NqN2g5TmdHc19vdlc1QzY5MjM2M2JTSkVEbGFFYVcyY2ljQUxGOUtqSjRzdE5UWU1yMkEzS1FTR2Nfc05va0RPVXU0WVNySEhPRkthZmJMY0lsUDhzdlVHWXQ3cEphSFBUMzJnN3BnQnA4MUtBUlM3MXZuTWRZWjB5N09wOW11OXI0djctQUdOT3YxS3RtQlBGODRQYUNtWVlUNkdfYUdmQ0tYZ2s?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPS25oeU5NcHNmODdSMHdyelZxWmoyaDV2Rm03RWp5U19zTU1UM1hFOVdURnMtbzBaTkhET0ZDMXBSdUNkMjVwM19tMk56cG1UOGNPeE81OHBxaXBuTUN4UThZTVhaM19UcWZKcm50MDdjVERad2xqZENQb2syeWNCU0FWSkdiQ3Y1RHF1RFpTVldESlNjUWc0?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPTVpCVi02Z1U3WFltaGhpY2gtWGQzSVlidnZhQjJ2SGxXZGJsSEtaYWxZSXBmeTBoeTFSenpSTlZqTV9CeENfcDh1NHpOTGJ1SkpITGxJdmk2TkpwYUdpZnNxdlZwRExseDQ1dHlSTEcwcUxPSjRkZGgtOWtoNkNteWJPS0J2UF9oeTdqVzljMWFGTVF2Y2RrU2RaU0JZa19CX0ZaZWs3VERveC1Sc2c?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQQThTTkJkSGtSVWtSc1N2R09CTzA4RWdNQkxNTllWMEdIejF1dG1QY3BQRGNzOGtYbnRSSlVSNS1WYWZxX2JyVzNPMGN6ZEV2VEFBdlcydmdzWEJRZUhySlk5Nm8xSnlBZElZVG9UQmFFZGc3QzhWYjJnLU5fdGdmNU9HOWVnUDJnT3luWDRnUl9yUlktTkJJa2xMRHVKYm53QXY0?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNSEx1YzZhYXpFQVdtSEx4UDJpSWxjMWN6TVVKRGlDZk0waTB3LWFIRnlCNHladDNFb1AxbjFQdVpBRzFnNHpVSGlyaURkcEZWZXZVY0x6SFY2V0poaHRxSnNSa0xLLW5wejVJb2xOcF92RmFYTXo4TWhFY3U3OVBxSmxfYmlkd1VwNV9pNmhNWmlTcHI4cGRyRFZpRHgzS09yajRwdw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxONV94WGlBaGZJNS1zOHc2QVd0enVjb2hybDBXakhVN0lVQjRkUXRTZ1J3UXEweWVwRlYwdGpvV3pOUVNkRERzNXlENzlGSm9fOWhrbUM3UGtua2VreWwzTWNidEJMX3B3dXVTOWNJVTdUenZkQkZHX3hSeThBSDNFaXFHbmhsQ0RDd1dXVjhsbW8tMVNCamN5R2hzaE0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
