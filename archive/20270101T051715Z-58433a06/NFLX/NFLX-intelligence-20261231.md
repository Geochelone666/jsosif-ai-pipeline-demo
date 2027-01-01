# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-31**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-31**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-01T05:20:10.231888+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 5, 'ai': 15, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261231T045607Z-fd6afa06/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 10 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 62.3400 |
| Return 1D (%) | 0.0963 |
| Return 1W (%) | -4.9550 |
| Return 1M (%) | 1.2342 |
| Return YTD (%) | -33.5111 |
| Return 1Y (%) | -33.5111 |
| Annualized volatility (%) | 35.9914 |
| Beta vs SPY | 0.4305 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -0.9592 |
| Downside deviation (rf=0, %) | 25.7591 |
| Sortino (rf=0) | -1.3402 |
| Historical VaR 95% (1D, %) | 3.2526 |
| Historical ES 95% (1D, %) | 4.9209 |
| Correlation vs SPY | 0.1900 |
| Tracking error vs SPY (%) | 36.4753 |
| P/E (trailing) | 18.02 |
| P/B | 8.74 |
| EV/EBITDA | 16.63 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 16.59 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 9.95 |
| MA50 | 61.8042 |
| Close vs MA50 (%) | 0.8669 |
| MA200 | 76.3346 |
| Close vs MA200 (%) | -18.3332 |
| RSI (14, Wilder) | 51.1068 |
| MACD (12,26) | 0.4970 |
| MACD signal (9) | 0.1884 |
| MACD histogram | 0.3085 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 62.3400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0963 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.9550 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.2342 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -33.5111 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -33.5111 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.9914 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.7591 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3402 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2526 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9209 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1900 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4753 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4305 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9592 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.5868 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 9.9519 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 18.0173 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.1068 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3085 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.8669 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -18.3332 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix Stock Rides A 7-Day Winning Streak To A 12% Gain
- Summary: Netflix Stock Rides A 7-Day Winning Streak To A 12% Gain
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNMTBhcjdiYm9nOU9lYlByZ0xlajIzTjR3VUhoMlNSR0NOdGI2MFJDZEFnUV9oVVo1SkpkU2FfcjNKckdYQlN0NThjUVJPTlNaOHpXRHpuSlJ0ODJDWlZPVTNaU1prTnNCOTlwQlZkWEV3bWY2N1VSazFfbElpUDlsa2c0ZmcwcTlISktFR3kyVUNJUmNocnVIZjFmZ1NqN1VzNko2eWhFdTg1ZmxJemJnZ0RGUk8yZFU?oc=5>

### 6 Green Days In A Row: Netflix Stock Is Up 11%
- Summary: Netflix shares rose 11% over six consecutive days, indicating strong short‑term momentum.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPYmNYcUlWaHExNnhmWjRVY0xFZG82TnNneC0zbkJpQWpGemFLaG9ZTHlZSVAzQ2FfNWY1cl9KRU1QSGNZYU1mM0Y5bFcwbG03cTV1SkhOVE5zZ2FxaWp1UjZxVkM1VGsxNHZmblgzR3pjRlZGUGJfWjk2UElNaUlwMmltbHBRS1FOcERaaWF5YUY1dGFJN1JCSEFGeDJnWWJZb2tmRzVWRUo?oc=5>

### Netflix Dominates Christmas with Record-Breaking NFL Viewership: Could Stock Start 2027 on High Note?
- Summary: Record NFL viewership during Christmas boosts Netflix’s content appeal, potentially lifting stock in 2027.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxOaDduN09ZTU5Kd09KazYzQUNLNlRsUVJxcEI5b2ltWWNkUmhjMVFwUmEycUs2OWd5RVVBZEM2dGFSMlZ4VTlLemdPa0VFdmRJTTlrcW9SbzVBSmF3eEY2U1h5UnlhbXpNYmRSNi1FLU5IY3hXSS1ia1ZhZjFRb25fcWJvMmttZWpFNTAxdGVfVk9rUlNfRTE1RWw4NHpOcFBRZkZwd20zTUpCMmR4aFJtZlRFMmRaQTVDWmxfR2xLb3F5VE5NSkl0N19pRHNSWUlpVXFBQTlSRl82NHQxWlpONXgtQTlGUkNuNHA5TVdQaw?oc=5>

## HEADWINDS

### Netflix (NFLX) Cut Its 2026 Ad Revenue Forecast. Can 15 New Markets Help in 2027?
- Summary: Netflix (NFLX) Cut Its 2026 Ad Revenue Forecast. Can 15 New Markets Help in 2027?
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQODlqc2JTRXZweDRYbTB4Mnh2bkVnVGVwTVBhRG84VTVrSkp5NDJ0WjZjVjY3dTgzS1lzcmlvR1NJWlJRTFBBVjJISG5lWV9wQV9ZT2lfWF9FX3duUExsRXEyMk5COG1wclRobWQtMDg0WURrVkU3VUhYeVFuXzRwSXNZYnFneHBtRzFKYzVYdF9rM0U?oc=5>

### Netflix Makes NFL History with 36 Million Christmas Day Viewers — but NFLX Stock Faces Warning
- Summary: Netflix Makes NFL History with 36 Million Christmas Day Viewers — but NFLX Stock Faces Warning
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQaUpKa09DSXdmWEJhSTZTRnhIUnJoOFN1d1lFWEpEMEJsaWdMNXRxWFYyQVRtRThyRW0waTMyY1NGZENBNXd4U1QwbTRIUzZxUUFIZG92dDY5V2FxcEhQWURrNGNlMmlBTEVtQ2pCNmJtcHdxV1U0V1N6ZmVXNWRiaTVId1NXeTB6VkRqbVFveEJ3M2h2cGlQbE9xSENWMmo2M2UtcUtIcnhIblp4VkxvN0daVTc0QU4xNTM0VE9uNA?oc=5>

### Netflix (NASDAQ:NFLX) Stock Edges Lower Premarket as Futures Slip Ahead of Fourth-Quarter Report
- Summary: Netflix (NASDAQ:NFLX) Stock Edges Lower Premarket as Futures Slip Ahead of Fourth-Quarter Report
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNSUx1VFpqeS1RWEdnTHdmRWw2M2ttVTRMdXRBTnh1SEVTZkIwckEzaFZxV01rZ2pZa0FPbXFORXhBY3U2NXN2d1QzV0Mwclk1YVVfRVdFdHA4SzVPRUZGUmJIcGZEdnNGLTl4ODVsbkxPeGY3aVd4MWpHS3J6N1NtS1BRc3RkUEJ5cDVNeVNHTDNuUk5UYk14TzhqSjFkdVRyREZtcW00bEh2TGFFTHZyZUo4cGNJeTVoOTF6Ull4ZzJpVmhMSVE?oc=5>

### Michael Burry flags Netflix growth concerns; favors Broadcom amid Nvidia woes (NFLX)
- Summary: Analyst warns of Netflix growth concerns.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaFEwMW9HdWs0RGFxY1JUVE5jVjROMjFDaXFMVmpQbWJZRlpRNzA5ZUFzWW55M0FtSGZnRDFJYzVJQkh2NmFKblVLLWhkYk85MklXLWtxRmk0d2toTVBxLWY2ZzJJMGo3b0FnYzBpc001LTFDOEt3dDVRY0RoRDFGQlI1YnJXaVZyNl8zWFhWSWg4c0VRbS1rQndYMWFDVU9Bd3hzdHFtbXAwcGstT25feFJETl8?oc=5>

### Everything that's gone wrong for Netflix this year
- Summary: Multiple operational and financial setbacks have impacted Netflix’s performance this year.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxPLV9CRHJaR1pBVHV1YUExc011MC1vbWxZNE5aRV9tVUZuUkI5ZXV5YVRPODNtcEk2MU4yQXdmd1ZKOGEtM09GSHRfdmcyUEIxdVE4TDZjQjMtSlZ4azBWTTZmU29tR0xqQXpEWTJLdHpxT2tjazNZaXVOdkktV0NxOTFjVkxiVUplbmZpTEVJdnVyY21yMVhkd3o4b3RaWEF0OHhobWdsdWVtUjlkUWFPMUhrMA?oc=5>

### Can NFLX's Global Growth Strategy Sustain Double-Digit Revenue Gains?
- Summary: Uncertainty about sustaining revenue growth may hinder expansion.
- Date: 2026-12-29 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNXzRxbTBvTzYwbHp4eW9UMXJiTE05elpzY0M2cG56RUJpQzJMaFlDaThQR0dmR1E3Sm5yLWVUNFBwYmZReWdfSGEzQXB4RGNPTWJhQW0xUDRIa3ZlNWNhN203TGxnN0lPemRYTHFkU2FOU3JkRzNxQWdFS19pRTVvb2xTTDVTbnZidU43Z3ZPY3FWdnluWlladDBVaVZTSHk5dm5UdGJpRkhRRGJKeXFSRW80akY5YmVTWnV1T01KOGdkdw?oc=5>

### 'Netflix And Chill' Doesn’t Apply To Investors For A While (NASDAQ:NFLX)
- Summary: Investor sentiment appears cautious, suggesting potential short-term stock pressure.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQNDBEODc4WUhTcGhKT1FKbVhWdTJraFZiVHVJUlFlTUU3ZTBDeTRSUXBUaFlsbmVpSHJxM1RyWWZ0ODhpR3poRi0xMG91Ync2d2J5emxzU2hUb3RlbkprME9JbDlXeDlSQVpMbTZ5SjJvRHkwZk1jeWVrTjFyT0kteEVLMzh3VVZqT3dvTHdGT0xPVzJQUlBZOV8wcE8?oc=5>

### Bill Ackman Dumped Netflix at $22.62 in 2022. It’s $64.60 Now, and Cheap Again
- Summary: A major investor sold shares, indicating possible negative perception of value.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOaDRjRThyRHpRUU80OGhNTG1TRGlWaGdVaUNkOVVGQm52WTJGQUh2X01nQ01JV0dhaWM0TzZoQW02LU9qbi1rU2NyNGhFTzU0Ql85QWdldHR2ejVmT2NydllCYUV4dXAtVVI3Szg1U0pueDVPZkw3Wm5CYnFJbmtsWnRmdDFwcnZrSGVlZVpma25LSmw5UEl2bkxB?oc=5>

## CATALYSTS

### Netflix, Disney Now Trade At Nearly Identical Forward Earnings Multiples After 2026 Role Reversal
- Summary: Netflix, Disney Now Trade At Nearly Identical Forward Earnings Multiples After 2026 Role Reversal
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9AFBVV95cUxPUVBZTmJ3Y2diVS10NWhFblRIMXB3bU4teHpqd3lNVDF4M29qZDVNdjA5b2RSbThIZElLT1RYMVEydU84MEE1ODdaODVRNkNfNnNQZTExTHU2eGh1eWZUWmI5YkJKT1RiYXVlTU1JeFB1TnRlOWw3dV9xbFlaa3l3eWFYN3BXSmJlWjVqUFNJSThvTUVGZFFhdl9QcUVfMjFYenYzMUZXVlBlc2MxVi12UDk3SEdCWFhodmdKWU0xcF9UUFRVenNqNkIzTXV5QWlGOXkxZ2UwZ1NUdDZnQjYtNFZrQThGT2hMUzFydG9NZDdBV3Vr?oc=5>

### Netflix Is Down Over 30% This Year but Here’s What $1,000 Invested 10 Years Ago Is Worth Today
- Summary: Analysis of Netflix's long-term performance and investment value over a decade.
- Date: 2026-12-30 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOdEhiN0pxYklJWHVSSk9Ham5BTVNWY3BrVklMYlRmU2M0Um1RR1NYTGZRY053RTRwVWN0NHUwY0c4NE9ZOHFybVBLUTFyXzU0bjBuMkVLQzR2RUhaX0ItN2d1Nm5XSTlvZld5eFRSSTVUTUpiby1TemNvLVhUMldYeXlrb3NFS1RyWXN5UGtlZGk?oc=5>

### Netflix: What We Can Expect From The New Chief Content Officer (NASDAQ:NFLX)
- Summary: Speculation on the impact of Netflix's new Chief Content Officer on strategy.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQYjFjempLX0lUODNPWVlEUjVPaEZCY2E3bkxGX0MzcF96bFFWNlNRNG9ZaVlUdV9QVVhuYUlXR1k0NHJKRFZCWkFBY3N5Q0ozaExsZU5VU01icHBCdzAzS3Bxbkc0Z0dUU1hLbjh4bnhzVjlRdEd4VEVKTUZLdy1lRzVCa090SmhGeWhZOGlJWjBOZXhjQ3RyTTd0SEo4NjNIcXoybg?oc=5>

### Netflix, Inc. (NFLX) Stock Forecasts
- Summary: Various forecasts predicting Netflix stock performance.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQUWdWNS1zYVU0aXp4dkR4c3NFcjV3VVJvTml4dE9SM2I0Y1J3aTFfVVgtbENhU1EzX3V6cnpmbE9PWWd5ajY3Y0J4dGV3RmxRZE1QQXFNcXlVVkQ1cUM2dVFnQWktUUJjVmRVc1I5c0VOc3dsaVFSc3RzOGo4VUVSVF96QjN3ZkVNU1l3?oc=5>

### Is Netflix (NFLX) a Bargain After 2.4% Drop?
- Summary: Evaluation of Netflix as a buying opportunity following a recent price decline.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNZktpTjc3WTNab3VCX2JBaGpkcko3SUh5SFZtZTltMS16YW5WMkpFZms4eHN1VlhfanUtWTl0Wkk2SUR6MlJrT0VCSXJrd3F0dEM1YV91a0QyUllPeGZHYWRpeW1ELVVuUEpOWXU1MUdPNU1ZNEJTR09tTDdTcWlNQ2Q5MW0?oc=5>

### Netflix (NFLX) Could Chase A Risky Acquisition As Growth Slows
- Summary: Potential acquisition could drive growth but carries risk due to slowing organic expansion.
- Date: 2026-12-31 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOMHlQRmtKYjNoVmRJSG8waC04VkdRaW1UVUtKWEo4ZTJXeVdzQXVMTWg1S1BDdGd3eGlmbFRRT2JJZkhNaWtaNld2RmFtMGtpRUxtLTlHaDJ0YTViTkJYWUgxRDA2bWYzaFlfd2RTTXNlRW80cVI1cEE4SHExdzJwdjNXT0xfcXVBZXFhSGU3TTVCam1MZ2J0UUpRTQ?oc=5>

### Netflix: The Streaming Race Is Entering Its Appointment TV Era
- Summary: Netflix signals shift toward appointment TV, expanding content strategy and viewer engagement.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNb1ZuUm9kc1hyYlo3LTRJTEpPTmlkREhCcEhuQ1BIeW91TU5mcVlDMUZtbEoxYXFTaHRsS0dXVkJwSFduZnJSWjlua3VMeHRVbzI5ZEhCSUFPamRlNGJUMFk4NHdCajNtN25uUl90Y0RmS2o3Ym1oR0ZkWFRGMjJnSFhSNUphVTg5cEQ5XzBWeTY3QVdNTjJBaWszMVFWNzlTelR5MQ?oc=5>

## RISKS

### Michael Burry Warns Netflix Could Make A 'Big Dumb Deal' After Warner Bros Discovery Setback — Turns Bullish On Broadcom
- Summary: Potential risky acquisition could strain finances.
- Date: 2026-12-26 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQXzdCUkF3dVBkakVNYlRIWTBrM3hZV3BCVFVzM25zckc0bi1BcFRiMmxjRTBFc3RIZE83ejRlSkJRSW1fcWktU0luNFlVakdZLW9EcGRRY0RiM1FRQzZwRkktMmRRUXlpRy1ZS3VZS01lbDZHX3pxQXJRd1VnQS1YcVJMb0hpaUFIWEV2TFV5aWIxTlhPOUhjYmRPWjhoMDQ?oc=5>

### Netflix Stock: How Much Upside Is Left Heading Into 2027?
- Summary: Uncertainty about remaining upside introduces risk to future valuation.
- Date: 2026-12-30 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPX3FLY296WFJOVkJXX256Tk5ET0gxajBIMldsamhqN2h4T3NuZTNpd3pka0MyN09weW8zeTRETHpkeTJIYjF2alJmMlR2OG9LYlpRMHBUTjlsWUpjSXc3eFBOZHlrSUQtTHRVZm94REdhN0lZazJvYVI2a1NnMktwTVFxSHIzSVFEMUhmZm5VUVFQRzdoWHlkdEhDbDVwekNaY2d1MnU4M0xRX3hYZ0VtU05DVFM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **18.02** | **8.74** | **16.63** | **11.80** | **255,988,367,360.00 USD** | **-33.51** |
| DIS | 23.64 | 2.07 | 12.22 | 15.50 | 227,372,908,544.00 USD | 18.82 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.63 | 1.05 | 5.27 | -6.10 | 96,853,696,512.00 USD | 2.60 |

Peers fetched as_of: 2026-12-31; NFLX reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-31

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitwFBVV95cUxNMTBhcjdiYm9nOU9lYlByZ0xlajIzTjR3VUhoMlNSR0NOdGI2MFJDZEFnUV9oVVo1SkpkU2FfcjNKckdYQlN0NThjUVJPTlNaOHpXRHpuSlJ0ODJDWlZPVTNaU1prTnNCOTlwQlZkWEV3bWY2N1VSazFfbElpUDlsa2c0ZmcwcTlISktFR3kyVUNJUmNocnVIZjFmZ1NqN1VzNko2eWhFdTg1ZmxJemJnZ0RGUk8yZFU?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPYmNYcUlWaHExNnhmWjRVY0xFZG82TnNneC0zbkJpQWpGemFLaG9ZTHlZSVAzQ2FfNWY1cl9KRU1QSGNZYU1mM0Y5bFcwbG03cTV1SkhOVE5zZ2FxaWp1UjZxVkM1VGsxNHZmblgzR3pjRlZGUGJfWjk2UElNaUlwMmltbHBRS1FOcERaaWF5YUY1dGFJN1JCSEFGeDJnWWJZb2tmRzVWRUo?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxOaDduN09ZTU5Kd09KazYzQUNLNlRsUVJxcEI5b2ltWWNkUmhjMVFwUmEycUs2OWd5RVVBZEM2dGFSMlZ4VTlLemdPa0VFdmRJTTlrcW9SbzVBSmF3eEY2U1h5UnlhbXpNYmRSNi1FLU5IY3hXSS1ia1ZhZjFRb25fcWJvMmttZWpFNTAxdGVfVk9rUlNfRTE1RWw4NHpOcFBRZkZwd20zTUpCMmR4aFJtZlRFMmRaQTVDWmxfR2xLb3F5VE5NSkl0N19pRHNSWUlpVXFBQTlSRl82NHQxWlpONXgtQTlGUkNuNHA5TVdQaw?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxOYkVad0ZSaHZRdWNDcHhzelZtX3NyX185RVYzQWdTN1hBNFVpNXpwOVo4Y2Z5WWVsczI0ZlhCY1VWTGpLQXpfZFhSak9ROGxFaFRESGVhUzhHWXU4aFdFRlBINmxENGR6Mzd3OXFlQ2Q3cFhIcGhWSGNnaFlyNHVRMmt3eDA0LURRS2xWNGU3aFd4anpHUkp3UmhRQUgwbWl1cGE4WXYtTkt0YVFhUjN1UjdodUJRZmdkMEJZbFVUUWVleWIybTRBRGZUQXZ5N210bTZZSjFMNUxlOWNSWkxMMHZnM25WRURvX09QYTVzRQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQODlqc2JTRXZweDRYbTB4Mnh2bkVnVGVwTVBhRG84VTVrSkp5NDJ0WjZjVjY3dTgzS1lzcmlvR1NJWlJRTFBBVjJISG5lWV9wQV9ZT2lfWF9FX3duUExsRXEyMk5COG1wclRobWQtMDg0WURrVkU3VUhYeVFuXzRwSXNZYnFneHBtRzFKYzVYdF9rM0U?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQaUpKa09DSXdmWEJhSTZTRnhIUnJoOFN1d1lFWEpEMEJsaWdMNXRxWFYyQVRtRThyRW0waTMyY1NGZENBNXd4U1QwbTRIUzZxUUFIZG92dDY5V2FxcEhQWURrNGNlMmlBTEVtQ2pCNmJtcHdxV1U0V1N6ZmVXNWRiaTVId1NXeTB6VkRqbVFveEJ3M2h2cGlQbE9xSENWMmo2M2UtcUtIcnhIblp4VkxvN0daVTc0QU4xNTM0VE9uNA?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNSUx1VFpqeS1RWEdnTHdmRWw2M2ttVTRMdXRBTnh1SEVTZkIwckEzaFZxV01rZ2pZa0FPbXFORXhBY3U2NXN2d1QzV0Mwclk1YVVfRVdFdHA4SzVPRUZGUmJIcGZEdnNGLTl4ODVsbkxPeGY3aVd4MWpHS3J6N1NtS1BRc3RkUEJ5cDVNeVNHTDNuUk5UYk14TzhqSjFkdVRyREZtcW00bEh2TGFFTHZyZUo4cGNJeTVoOTF6Ull4ZzJpVmhMSVE?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaFEwMW9HdWs0RGFxY1JUVE5jVjROMjFDaXFMVmpQbWJZRlpRNzA5ZUFzWW55M0FtSGZnRDFJYzVJQkh2NmFKblVLLWhkYk85MklXLWtxRmk0d2toTVBxLWY2ZzJJMGo3b0FnYzBpc001LTFDOEt3dDVRY0RoRDFGQlI1YnJXaVZyNl8zWFhWSWg4c0VRbS1rQndYMWFDVU9Bd3hzdHFtbXAwcGstT25feFJETl8?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxPLV9CRHJaR1pBVHV1YUExc011MC1vbWxZNE5aRV9tVUZuUkI5ZXV5YVRPODNtcEk2MU4yQXdmd1ZKOGEtM09GSHRfdmcyUEIxdVE4TDZjQjMtSlZ4azBWTTZmU29tR0xqQXpEWTJLdHpxT2tjazNZaXVOdkktV0NxOTFjVkxiVUplbmZpTEVJdnVyY21yMVhkd3o4b3RaWEF0OHhobWdsdWVtUjlkUWFPMUhrMA?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNXzRxbTBvTzYwbHp4eW9UMXJiTE05elpzY0M2cG56RUJpQzJMaFlDaThQR0dmR1E3Sm5yLWVUNFBwYmZReWdfSGEzQXB4RGNPTWJhQW0xUDRIa3ZlNWNhN203TGxnN0lPemRYTHFkU2FOU3JkRzNxQWdFS19pRTVvb2xTTDVTbnZidU43Z3ZPY3FWdnluWlladDBVaVZTSHk5dm5UdGJpRkhRRGJKeXFSRW80akY5YmVTWnV1T01KOGdkdw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQNDBEODc4WUhTcGhKT1FKbVhWdTJraFZiVHVJUlFlTUU3ZTBDeTRSUXBUaFlsbmVpSHJxM1RyWWZ0ODhpR3poRi0xMG91Ync2d2J5emxzU2hUb3RlbkprME9JbDlXeDlSQVpMbTZ5SjJvRHkwZk1jeWVrTjFyT0kteEVLMzh3VVZqT3dvTHdGT0xPVzJQUlBZOV8wcE8?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOaDRjRThyRHpRUU80OGhNTG1TRGlWaGdVaUNkOVVGQm52WTJGQUh2X01nQ01JV0dhaWM0TzZoQW02LU9qbi1rU2NyNGhFTzU0Ql85QWdldHR2ejVmT2NydllCYUV4dXAtVVI3Szg1U0pueDVPZkw3Wm5CYnFJbmtsWnRmdDFwcnZrSGVlZVpma25LSmw5UEl2bkxB?oc=5
- https://news.google.com/rss/articles/CBMi9AFBVV95cUxPUVBZTmJ3Y2diVS10NWhFblRIMXB3bU4teHpqd3lNVDF4M29qZDVNdjA5b2RSbThIZElLT1RYMVEydU84MEE1ODdaODVRNkNfNnNQZTExTHU2eGh1eWZUWmI5YkJKT1RiYXVlTU1JeFB1TnRlOWw3dV9xbFlaa3l3eWFYN3BXSmJlWjVqUFNJSThvTUVGZFFhdl9QcUVfMjFYenYzMUZXVlBlc2MxVi12UDk3SEdCWFhodmdKWU0xcF9UUFRVenNqNkIzTXV5QWlGOXkxZ2UwZ1NUdDZnQjYtNFZrQThGT2hMUzFydG9NZDdBV3Vr?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOdEhiN0pxYklJWHVSSk9Ham5BTVNWY3BrVklMYlRmU2M0Um1RR1NYTGZRY053RTRwVWN0NHUwY0c4NE9ZOHFybVBLUTFyXzU0bjBuMkVLQzR2RUhaX0ItN2d1Nm5XSTlvZld5eFRSSTVUTUpiby1TemNvLVhUMldYeXlrb3NFS1RyWXN5UGtlZGk?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQYjFjempLX0lUODNPWVlEUjVPaEZCY2E3bkxGX0MzcF96bFFWNlNRNG9ZaVlUdV9QVVhuYUlXR1k0NHJKRFZCWkFBY3N5Q0ozaExsZU5VU01icHBCdzAzS3Bxbkc0Z0dUU1hLbjh4bnhzVjlRdEd4VEVKTUZLdy1lRzVCa090SmhGeWhZOGlJWjBOZXhjQ3RyTTd0SEo4NjNIcXoybg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQUWdWNS1zYVU0aXp4dkR4c3NFcjV3VVJvTml4dE9SM2I0Y1J3aTFfVVgtbENhU1EzX3V6cnpmbE9PWWd5ajY3Y0J4dGV3RmxRZE1QQXFNcXlVVkQ1cUM2dVFnQWktUUJjVmRVc1I5c0VOc3dsaVFSc3RzOGo4VUVSVF96QjN3ZkVNU1l3?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNZktpTjc3WTNab3VCX2JBaGpkcko3SUh5SFZtZTltMS16YW5WMkpFZms4eHN1VlhfanUtWTl0Wkk2SUR6MlJrT0VCSXJrd3F0dEM1YV91a0QyUllPeGZHYWRpeW1ELVVuUEpOWXU1MUdPNU1ZNEJTR09tTDdTcWlNQ2Q5MW0?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOMHlQRmtKYjNoVmRJSG8waC04VkdRaW1UVUtKWEo4ZTJXeVdzQXVMTWg1S1BDdGd3eGlmbFRRT2JJZkhNaWtaNld2RmFtMGtpRUxtLTlHaDJ0YTViTkJYWUgxRDA2bWYzaFlfd2RTTXNlRW80cVI1cEE4SHExdzJwdjNXT0xfcXVBZXFhSGU3TTVCam1MZ2J0UUpRTQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNb1ZuUm9kc1hyYlo3LTRJTEpPTmlkREhCcEhuQ1BIeW91TU5mcVlDMUZtbEoxYXFTaHRsS0dXVkJwSFduZnJSWjlua3VMeHRVbzI5ZEhCSUFPamRlNGJUMFk4NHdCajNtN25uUl90Y0RmS2o3Ym1oR0ZkWFRGMjJnSFhSNUphVTg5cEQ5XzBWeTY3QVdNTjJBaWszMVFWNzlTelR5MQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQXzdCUkF3dVBkakVNYlRIWTBrM3hZV3BCVFVzM25zckc0bi1BcFRiMmxjRTBFc3RIZE83ejRlSkJRSW1fcWktU0luNFlVakdZLW9EcGRRY0RiM1FRQzZwRkktMmRRUXlpRy1ZS3VZS01lbDZHX3pxQXJRd1VnQS1YcVJMb0hpaUFIWEV2TFV5aWIxTlhPOUhjYmRPWjhoMDQ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPX3FLY296WFJOVkJXX256Tk5ET0gxajBIMldsamhqN2h4T3NuZTNpd3pka0MyN09weW8zeTRETHpkeTJIYjF2alJmMlR2OG9LYlpRMHBUTjlsWUpjSXc3eFBOZHlrSUQtTHRVZm94REdhN0lZazJvYVI2a1NnMktwTVFxSHIzSVFEMUhmZm5VUVFQRzdoWHlkdEhDbDVwekNaY2d1MnU4M0xRX3hYZ0VtU05DVFM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
