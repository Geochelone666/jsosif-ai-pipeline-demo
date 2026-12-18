# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:16:59.460411+00:00**
- AI status: **N/A: AI unavailable: Groq HTTP 429; check account limits and retry guidance**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 8, 'ai': 6, 'unknown': 8, 'irrelevant': 2})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 439.2000 |
| Return 1D (%) | 4.0044 |
| Return 1W (%) | -0.5435 |
| Return 1M (%) | -13.0751 |
| Return YTD (%) | -8.4322 |
| Return 1Y (%) | -6.9898 |
| Annualized volatility (%) | 35.1172 |
| Beta vs SPY | 0.9636 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | -0.0348 |
| Downside deviation (rf=0, %) | 22.8376 |
| Sortino (rf=0) | -0.0535 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4335 |
| Tracking error vs SPY (%) | 31.6517 |
| P/E (trailing) | 22.92 |
| P/B | 6.93 |
| EV/EBITDA | 16.19 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.13 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 502.6292 |
| Close vs MA50 (%) | -12.6195 |
| MA200 | 447.7302 |
| Close vs MA200 (%) | -1.9052 |
| RSI (14, Wilder) | 37.1692 |
| MACD (12,26) | -21.4565 |
| MACD signal (9) | -18.4900 |
| MACD histogram | -2.9664 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 439.2000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.0044 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5435 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -13.0751 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.4322 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -6.9898 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.1172 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8376 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0535 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4335 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6517 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9636 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0348 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.1279 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0918 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.9228 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 37.1692 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.9664 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.6195 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.9052 -> Slightly below the moving-average trend level.

## TAILWINDS

### Microsoft Reportedly Invited to Sign Super Intelligence Accords, Microsoft Stock (NASDAQ:MSFT) Gains
- Summary: Microsoft Reportedly Invited to Sign Super Intelligence Accords, Microsoft Stock (NASDAQ:MSFT) Gains
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOZVJxQnUwQmtIR05nMXNNSEdTdUJxTTh4NEFQcGI3TEhOYk1TdTlpTmNjWnpSWHd0N2Uyb2VNLUJ1c2ttZjFoTXpxamJkZk5mLUdpUUVQZ0NKWFc3b0duUXQtMUc0cm9pc2dDOE5aQW4tdlJOVk1VMlJIOGNTVnBreGc4bThoLWRsd3VBbmhjQ3JXdlRaeDh2RmlGcDdHd0pyYnlzVmR0VE5RWEdOYzltcmVBWHpzbU9EY05WSUtYWWtiUQ?oc=5>

### Microsoft Stock Is Morgan Stanley’s Top Software Pick for 2027 and It’s a Bold Choice
- Summary: Microsoft Stock Is Morgan Stanley’s Top Software Pick for 2027 and It’s a Bold Choice
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPX29mTTZKREtHbGt1ekFaRnhBeDFNbU1aZWc4SjNpVi1mWWRqNUJSSUU1UkZuemFFdThaSjNHRl9CejYwd3NOcVREWWhRQmk3d1YzbnFLSVVlVi1YbUVNczAtSVJHbVBFVTY1OXVKWjFscW9rSHN3Qkl2bFZPLUR6dE9XOEVfWVA5R0hqWko2TlpXeC1Q?oc=5>

### Microsoft Stock Rises: What's Happening?
- Summary: Microsoft Stock Rises: What's Happening?
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1E1TmhheWszZVVRb0xTMjF4NEpycG9SVHJQVmxvZHplMXhkUXQ4NTZ0bkFhV1ZESWNfaldOMmNmaDNXYnotRmJRVHUtZ01Zc09BZHZQMDJpVl9JU05IaUJOcTZ2MFdhd1ZPSjhzVGhJMzVJOEZDdHlMb3B3UGw1S2ZiUm9yVXN2YzRiOUdOLTgyZW5kY05vX1VGeTFjcTA?oc=5>

## HEADWINDS

### Microsoft Stock (NASDAQ:MSFT) Slips amid Microsoft 365 Flaw Discovery
- Summary: Microsoft Stock (NASDAQ:MSFT) Slips amid Microsoft 365 Flaw Discovery
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNemxmWEVNVlpEaVo1eTNSQlFiVzhuVXdFR2w4X1NLNWJQU001STVhM3NDeEM3bTJJME9FeWZQcDJFLTU5T1hQS1BNbHlTcG1KY0FUMEVaeVdDWVhBZlg1Y3FSR0Z5YUdUUHlWYnlSS2ROVC1TZHdSOGNucDc3MUlkYUprcTA0NU5wTmM3Z3FLekdraGx4TGxUS0xvbXA?oc=5>

### Microsoft Stock (MSFT) Slips amid a GTA VI Achievement Ban Controversy
- Summary: Microsoft Stock (MSFT) Slips amid a GTA VI Achievement Ban Controversy
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQclRZZXI0YW5wY01WMlBkTFJReVpDXzN3WFlqMDAyeGFmUmJGNnBkNWRtcFFpQkhEQXVXYy1wTE8xRjdtOVd4ZUpqRm1ILThFV3N0YWh1XzBPODJrdUtXZDlLMnF1cTV2TUxfOU5ITXZ2TlRvLXJRWk53NHExZ0V0Y1Q4RURJZnJFX1kzZ2trMkdYcmdoeU93UmVGVlhiTk0?oc=5>

### Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Summary: Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_AFBVV95cUxPWkhSNHJjYTZzQ21kdXp6ejBVS3JTY3RxckJMRmp6MEVoaTdPUEIwUzhESHY4ZmdIWkRJQUdhMzB5TkhHWW5LbjlVUUU2bFJPdmtMZXV1MVJEZmwzNVdlQnZpXy1uQURyRnhTd0x6NGNjU0RrN3BNVm1LX0NJSlpIUzZtVU5yU0ZUZVk5cS14RzF5ZjFGQmpfV3dicEhxTkwydFU4eUtjV01pY3cxbGdBYURjc3dyMllVUVFxTHpWZlFaV0tfSmxpdEJPeC1mVm5XZHVXZFpVeENKWXVzNXhLVXNnV3lDN0hMa2FQbUpOTnhjXzY2LTV0QmFpc1Y?oc=5>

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

### 80 Million Active Weekly Copilot Users Helps Microsoft Stock (NASDAQ:MSFT) Tick Up
- Summary: Microsoft’s Copilot user base hits 80M weekly, boosting confidence in AI services.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPTVpCVi02Z1U3WFltaGhpY2gtWGQzSVlidnZhQjJ2SGxXZGJsSEtaYWxZSXBmeTBoeTFSenpSTlZqTV9CeENfcDh1NHpOTGJ1SkpITGxJdmk2TkpwYUdpZnNxdlZwRExseDQ1dHlSTEcwcUxPSjRkZGgtOWtoNkNteWJPS0J2UF9oeTdqVzljMWFGTVF2Y2RrU2RaU0JZa19CX0ZaZWs3VERveC1Sc2c?oc=5>

### Microsoft (MSFT) Stock Moves -1.30%: What You Should Know
- Summary: Microsoft shares fell 1.3% amid market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5>

## RISKS

### How to Play MSFT Stock as Microsoft Faces a Perfect Storm
- Summary: Analysts warn of potential challenges for MSFT amid market pressures.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQQThTTkJkSGtSVWtSc1N2R09CTzA4RWdNQkxNTllWMEdIejF1dG1QY3BQRGNzOGtYbnRSSlVSNS1WYWZxX2JyVzNPMGN6ZEV2VEFBdlcydmdzWEJRZUhySlk5Nm8xSnlBZElZVG9UQmFFZGc3QzhWYjJnLU5fdGdmNU9HOWVnUDJnT3luWDRnUl9yUlktTkJJa2xMRHVKYm53QXY0?oc=5>

### Microsoft Stock Called Oversold After Service Outages
- Summary: Service outages led to oversold sentiment on MSFT stock.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5>

### 24% Microsoft Stock Crash Sparks a 2027 Bull Case as JPMorgan Sees AI Fears Overdone
- Summary: Microsoft shares fell 24%, raising concerns but also a bullish outlook.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxONV94WGlBaGZJNS1zOHc2QVd0enVjb2hybDBXakhVN0lVQjRkUXRTZ1J3UXEweWVwRlYwdGpvV3pOUVNkRERzNXlENzlGSm9fOWhrbUM3UGtua2VreWwzTWNidEJMX3B3dXVTOWNJVTdUenZkQkZHX3hSeThBSDNFaXFHbmhsQ0RDd1dXVjhsbW8tMVNCamN5R2hzaE0?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **22.92** | **6.93** | **16.19** | **18.80** | **3,261,584,637,952.00 USD** | **-6.99** |
| ORCL | 20.48 | 4.94 | 13.50 | 37.60 | 376,765,054,976.00 USD | -31.85 |
| GOOGL | 14.62 | 5.22 | 18.03 | 24.70 | 3,441,336,516,608.00 USD | -5.41 |
| AMZN | 20.64 | 4.57 | 16.31 | 12.10 | 2,805,252,227,072.00 USD | 17.25 |

Peers fetched as_of: 2026-12-17; MSFT reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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

- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOZVJxQnUwQmtIR05nMXNNSEdTdUJxTTh4NEFQcGI3TEhOYk1TdTlpTmNjWnpSWHd0N2Uyb2VNLUJ1c2ttZjFoTXpxamJkZk5mLUdpUUVQZ0NKWFc3b0duUXQtMUc0cm9pc2dDOE5aQW4tdlJOVk1VMlJIOGNTVnBreGc4bThoLWRsd3VBbmhjQ3JXdlRaeDh2RmlGcDdHd0pyYnlzVmR0VE5RWEdOYzltcmVBWHpzbU9EY05WSUtYWWtiUQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPX29mTTZKREtHbGt1ekFaRnhBeDFNbU1aZWc4SjNpVi1mWWRqNUJSSUU1UkZuemFFdThaSjNHRl9CejYwd3NOcVREWWhRQmk3d1YzbnFLSVVlVi1YbUVNczAtSVJHbVBFVTY1OXVKWjFscW9rSHN3Qkl2bFZPLUR6dE9XOEVfWVA5R0hqWko2TlpXeC1Q?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNM1E1TmhheWszZVVRb0xTMjF4NEpycG9SVHJQVmxvZHplMXhkUXQ4NTZ0bkFhV1ZESWNfaldOMmNmaDNXYnotRmJRVHUtZ01Zc09BZHZQMDJpVl9JU05IaUJOcTZ2MFdhd1ZPSjhzVGhJMzVJOEZDdHlMb3B3UGw1S2ZiUm9yVXN2YzRiOUdOLTgyZW5kY05vX1VGeTFjcTA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNemxmWEVNVlpEaVo1eTNSQlFiVzhuVXdFR2w4X1NLNWJQU001STVhM3NDeEM3bTJJME9FeWZQcDJFLTU5T1hQS1BNbHlTcG1KY0FUMEVaeVdDWVhBZlg1Y3FSR0Z5YUdUUHlWYnlSS2ROVC1TZHdSOGNucDc3MUlkYUprcTA0NU5wTmM3Z3FLekdraGx4TGxUS0xvbXA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQclRZZXI0YW5wY01WMlBkTFJReVpDXzN3WFlqMDAyeGFmUmJGNnBkNWRtcFFpQkhEQXVXYy1wTE8xRjdtOVd4ZUpqRm1ILThFV3N0YWh1XzBPODJrdUtXZDlLMnF1cTV2TUxfOU5ITXZ2TlRvLXJRWk53NHExZ0V0Y1Q4RURJZnJFX1kzZ2trMkdYcmdoeU93UmVGVlhiTk0?oc=5
- https://news.google.com/rss/articles/CBMi_AFBVV95cUxPWkhSNHJjYTZzQ21kdXp6ejBVS3JTY3RxckJMRmp6MEVoaTdPUEIwUzhESHY4ZmdIWkRJQUdhMzB5TkhHWW5LbjlVUUU2bFJPdmtMZXV1MVJEZmwzNVdlQnZpXy1uQURyRnhTd0x6NGNjU0RrN3BNVm1LX0NJSlpIUzZtVU5yU0ZUZVk5cS14RzF5ZjFGQmpfV3dicEhxTkwydFU4eUtjV01pY3cxbGdBYURjc3dyMllVUVFxTHpWZlFaV0tfSmxpdEJPeC1mVm5XZHVXZFpVeENKWXVzNXhLVXNnV3lDN0hMa2FQbUpOTnhjXzY2LTV0QmFpc1Y?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxPOXBGeDZYRV9obmQ1dy1vZ094ajczMkEyLU41MmtYRzBZRFAtMXdwR3czNUtTU0JZZm44YlZRdk1QbFFiZkxiM2ZZb2Y3azFCYTF6TTVPYnNqMzY2NHZNNDJ6NEY0TExPb3I4bzhvZ21QTVBVeFF4ZTZSeTYtbm9NWDV4V2VVRGgwN1JYbV9xU1R0NERTaDBSNTh6OGUwZnJHTTl3WGpVY1JwYlBKU0lXT1lpaG8tTkZLZVJoX3gtc1JxZlFBbjN4REVKQVpLa0lRdDg1SW9Pa0hjeEN3QVlXUlRpTQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQUWRBaGhKV2dHVThBemxIdnZSdy1kaWNuTXUtNjBxcmpVTFlBTjFjUnlfel9kczVWN2VDUTZNNGRXV1hmcnBIdTZjV3hvamtlbXowbHR1WHNvdjBSUDQzanlYSkpzOEFkaEszUWxmU3RpVU55ajJwQ3BoYlZaVlBud1dwdHh4MFVUYTdqZzh5WW9vb1I1RWJtMQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQdXhYXzZnOFhyWlRPY0Q2NExNN00xZ2dPUGJMdm82UVlUY2tTc3ZnSWo2blczRWNwYkh2MGlMSzNuZGw1eDVSbVdzVC13aHFrTUVxZXNoVTdYcW8xcnVZYjBOWTlZZDR4N3p1SHV3OXJQX3NKMFc4T0NucUxzdjhPazEyMEtHaWQzaVV2UXVHZVM1QmRvczhodzJGYUVPUzlMUGROaFJERFMwZmZpMjM0MWZXVjUzenhrc0HSAb8BQVVfeXFMT1dtUk54enVfTThWX2FKemxOS3NqN2g5TmdHc19vdlc1QzY5MjM2M2JTSkVEbGFFYVcyY2ljQUxGOUtqSjRzdE5UWU1yMkEzS1FTR2Nfc05va0RPVXU0WVNySEhPRkthZmJMY0lsUDhzdlVHWXQ3cEphSFBUMzJnN3BnQnA4MUtBUlM3MXZuTWRZWjB5N09wOW11OXI0djctQUdOT3YxS3RtQlBGODRQYUNtWVlUNkdfYUdmQ0tYZ2s?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPS25oeU5NcHNmODdSMHdyelZxWmoyaDV2Rm03RWp5U19zTU1UM1hFOVdURnMtbzBaTkhET0ZDMXBSdUNkMjVwM19tMk56cG1UOGNPeE81OHBxaXBuTUN4UThZTVhaM19UcWZKcm50MDdjVERad2xqZENQb2syeWNCU0FWSkdiQ3Y1RHF1RFpTVldESlNjUWc0?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPTVpCVi02Z1U3WFltaGhpY2gtWGQzSVlidnZhQjJ2SGxXZGJsSEtaYWxZSXBmeTBoeTFSenpSTlZqTV9CeENfcDh1NHpOTGJ1SkpITGxJdmk2TkpwYUdpZnNxdlZwRExseDQ1dHlSTEcwcUxPSjRkZGgtOWtoNkNteWJPS0J2UF9oeTdqVzljMWFGTVF2Y2RrU2RaU0JZa19CX0ZaZWs3VERveC1Sc2c?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQQThTTkJkSGtSVWtSc1N2R09CTzA4RWdNQkxNTllWMEdIejF1dG1QY3BQRGNzOGtYbnRSSlVSNS1WYWZxX2JyVzNPMGN6ZEV2VEFBdlcydmdzWEJRZUhySlk5Nm8xSnlBZElZVG9UQmFFZGc3QzhWYjJnLU5fdGdmNU9HOWVnUDJnT3luWDRnUl9yUlktTkJJa2xMRHVKYm53QXY0?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxONV94WGlBaGZJNS1zOHc2QVd0enVjb2hybDBXakhVN0lVQjRkUXRTZ1J3UXEweWVwRlYwdGpvV3pOUVNkRERzNXlENzlGSm9fOWhrbUM3UGtua2VreWwzTWNidEJMX3B3dXVTOWNJVTdUenZkQkZHX3hSeThBSDNFaXFHbmhsQ0RDd1dXVjhsbW8tMVNCamN5R2hzaE0?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
