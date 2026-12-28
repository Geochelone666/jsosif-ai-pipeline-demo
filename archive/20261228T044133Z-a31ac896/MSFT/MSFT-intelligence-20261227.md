# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-27**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-27**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-28T04:47:25.217193+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 12, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **18** exact headline/source/date matches; prior report **20261227T041147Z-f08cca7a/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 32.0%; oldest publication 2026-12-20

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 466.6300 |
| Return 1D (%) | 1.3950 |
| Return 1W (%) | 6.2454 |
| Return 1M (%) | -5.9460 |
| Return YTD (%) | -2.7134 |
| Return 1Y (%) | -3.5905 |
| Annualized volatility (%) | 35.2561 |
| Beta vs SPY | 0.9753 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | 0.0689 |
| Downside deviation (rf=0, %) | 22.8366 |
| Sortino (rf=0) | 0.1064 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4385 |
| Tracking error vs SPY (%) | 31.6875 |
| P/E (trailing) | 24.35 |
| P/B | 7.37 |
| EV/EBITDA | 17.18 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.22 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 495.1462 |
| Close vs MA50 (%) | -5.7592 |
| MA200 | 449.0758 |
| Close vs MA200 (%) | 3.9090 |
| RSI (14, Wilder) | 49.7948 |
| MACD (12,26) | -11.3276 |
| MACD signal (9) | -15.7919 |
| MACD histogram | 4.4643 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 466.6300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.3950 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.2454 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.9460 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.7134 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.5905 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.2561 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8366 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1064 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4385 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6875 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9753 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0689 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.2221 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0864 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.3544 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.7948 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.4643 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.7592 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.9090 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock Climbs 9.0% On A 6-Day Winning Streak
- Summary: Microsoft Stock Climbs 9.0% On A 6-Day Winning Streak
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQWl9WNlJEaXBsZTMwdjBvWUttRmlrSmV3TmZzWGtQa3ZGMHBBXzBqaWhuUzJqNm5rMHBqWGFTRC1nbzBrZ3MzaW1RWmJSNTBzelI4M1JHa0lVNUdKbXh2azl6VEhkRnhrQnl3MEZ2elBndTNnZzd6ZnAzYjA5SW9uQ2ZXZTRhYW9tU3Bjak53YzZmZ01oVjFsaWdpRHc0bUdxZGFsYlNER2NWTVlQcVVKLTV3Zw?oc=5>

### Why Microsoft (MSFT) Outpaced the Stock Market Today
- Summary: Microsoft's stock outperformed the broader market, indicating strong investor confidence and positive market sentiment.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5>

### What's Going On With Microsoft Stock Thursday?
- Summary: Investors are evaluating recent developments affecting Microsoft stock, reflecting market uncertainty and potential volatility.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQd1gxTURLY3dhYVg4bkl2NWdFbXNCMnhtOFVWZVlPOFRuay1uRXRpY19kMHNibGhNTFoxMGVyaGdkRUFCS29rNUp5UmQ4T2IyQkRyVlhpZlNCWkdJUGN0bFFzOUlMSUdLLWZmdlpuWVlXRE9HRTJvZHE5SC1PVmQ1OGV2U2ZqaG91QWtuV2lORGpScEVsWVBVQTVsZFpwblJheGZfT1pfNndPTkE?oc=5>

### Azure Cloud Strength and AI Adoption Propel Microsoft (MSFT) to Top Portfolio Contributor
- Summary: Azure cloud growth and AI adoption boost MSFT’s portfolio contribution.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOTGdQMDNZUldIUEM1WmowMmVjUElfbkNNZ0xWTFd1aUJJOS1HZE1lTGhYLUVEbUNONUlVYzVSX0RMcVBWSHNJWTNlcTFTSnM0RzM5SVBYQThpdElBT1BaNmVndWFXY3JtV3l4eTNjSWxSLTI3SmFob0dRZi1nSEFYY3hvZXYydERMMmJkZGlCRWltMy1NcHZRbXpvRHVZQQ?oc=5>

### Microsoft Corporation (MSFT) Is Expanding Its AI Infrastructure as Azure Growth Accelerates
- Summary: Microsoft expands AI infrastructure, boosting Azure growth.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQVFFsZFZLUXdPRTd3aVJNai1WdnlwMG1tYU9zSWlvMUVKbDZQdWdFelhPRzRQcWRsVG0wS0hXZEJxbk91V2I3VjNyY0tmWEZZekR6U1Z2cURXc2E2cXdQajdUQVFUemtlRDBjeEVDcUNNVnVoV0FHMFJDLXZGOVhsaFFpUE5HU2hYLUVKQWk3VnRoeEhCNTBVVlUxLXNibmFqSGV3Y3RR?oc=5>

### Microsoft Corporation (MSFT) Outperformed on Accelerated Azure Cloud Business
- Summary: Microsoft's Azure cloud revenue grew faster than expected, boosting overall earnings.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPSVVZeTNDdVQ3U0k2U0NlR09uNElnbVduQkxmTEpDSi1QbC13Sm84emMwRndQUWUxUnhqUExDZzJLTXEzQzd2VmRJSG1QNEVtZWJzemlRcTg5MGhENEg1YmxNMjdjZHhDSWlIaDI4WDNVQ3FFS3BESWREWU1SOEwxeUI0WG9jVDFNRkZ3OEl6X2R5YnhVNXhUTmdyd1VsZ19SZlVHeWRuOHdqaDVHV3lwZTFfWF9MaDQ?oc=5>

## HEADWINDS

### What's Going on With Microsoft Stock on Tuesday? - Microsoft (NASDAQ:MSFT)
- Summary: Uncertain short‑term stock movement.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNcjBJS2s0TjFUZGhMZkZWNnFVT1JMVEhrLTR1SUtER3JyNU1Tb1BQVU0welE1VE5rRWlpNTNGOGMtbXFQV21jMzJNbDRyc0tSRkh1Y2hHX00wWUtqSTJzY2FvaUVOd3pCZXR4Vnd5bENFMnpyU01JVVQ2Q1k2ZDlXVkx1VkVfY285LVNqWW5CVWp3emtoWV8wRmo3d3lGYjN4dzlmRFJWSWd4cFh3Smc?oc=5>

### Why Is Microsoft (MSFT) Named In The White House Offshoring Crackdown?
- Summary: Government scrutiny over offshoring practices may limit future expansion.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNNVpLR3o3Y2ZvbWZ3MEI0VEQxN1VXd08wN19YNTRlY0JYeXFacDFOZmJ5TjVnbFp6eGZELXRJU2sxQ01BOU9TUXBZMElsbVFDTl9MakJpVVZtbm1UNkkwcmdaRVpkU0ZiSFczbTdKbUJ0YXZHMDNhV1F3S3NHYUlWel9BTDNsMXRLS1pwWU1BbU1lbFE0NkJ3WVN0SmZ2ME1EZDN6RjViMlNWUDFuZ29qSXFCakRscWtISWtvOUlBaHdCNlVrUUcw0gHMAUFVX3lxTE1rSlFEaTZOM043ZHVpRkVpRU9aU1Rtbi1BcF9DVkVHNVl1a0NtaTRQUGVRZXJQdm5ZYlNyQTBQNHlfZzdxbTNCbzQ5cWVacW94LU5ZSXRkeGh6bFZtS201MTFRNF8xVko2VGExcHl5ZzBodTN4XzZvaGxveFZNYkxRaVJhZVNOTWl2OUhncnN3TklLOS03OUlFTWhYZzdnMHBQN1FaZGJqQ204SHo3RnJ6RTFwb2hCLWVmZHQwRnJjSE9DcVRIRUlIQ1d1VQ?oc=5>

## CATALYSTS

### Microsoft (NASDAQ: MSFT) Bosch Cockpit AI Deal Sharpens Valuation Debate As Stock Trades 11% Above Estimated Fair Value
- Summary: Microsoft (NASDAQ: MSFT) Bosch Cockpit AI Deal Sharpens Valuation Debate As Stock Trades 11% Above Estimated Fair Value
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxQUUlJR1hESW9iQzdBd1plVXp2NnhBUVRua1hpU2VYOEtyYjRRMklDRWhkenVxd2hIUE5iQ1B4NTZHSGZVNkI0b3hpYmtaTnNUOGY5YnJDeHAtNWZZeVV6bjJDd2k0YkZvVXFxdTBJTTRIQldma05wekQzLUpEYXZFbVVNVDRidlFCMVoyVHM3MmxkNTl4c3BsRE1fdnEwcGxwNDdxZHlJM0hIVmtOOHFaVTg0R2d1UTRwdC02TmtUbENLRW9fSzVXR1RiSlBCUlVYM1RoQ3dJUFFzN0V1Z3UwNDFaNDlyVUVzUzRwblhubWdsbFJreGtJ?oc=5>

### 7 Green Days In A Row: Microsoft Stock Is Up 11%
- Summary: Microsoft stock rose 11% over seven days, indicating strong short‑term momentum.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5>

### Microsoft: The Market Is Mispricing Copilot (NASDAQ:MSFT)
- Summary: Market mispricing of Copilot product.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNWDY2VC1ocFNRMVk1Y1ZNVGg4MW5PbDRQVkJZa04tZ3IyaThqTkJUSXhNY0Y5cWRvMDZjNGlpSnVSZnZvR0VlcTEyZGxFbThxZjdhb2ZqWjJISXcyaUZoRllMOU9EdHNBWVlBY3NzU1E4ZHZxMEhhQ2pjeFRPSjhfOFB0NDBvLXlubGtF?oc=5>

### Microsoft (MSFT) Stock May Be 39% Discounted Following Quantum Safe Security Push
- Summary: Stock may be 39% discounted after quantum safe security push.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5>

### Microsoft's Nadella calls for multinational cooperation on AI risks
- Summary: CEO urges global AI risk collaboration, signaling regulatory engagement.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOczFVaVZUSE9hQUR5ekNLcFREbW9QQ285MWgwVUNyb0hRYWNZQ0d6bkRTRUE3LV9qSHdINEZ2T0xRUVg3T3hpQmNtNktRUnRaV1ZCRVA1M0gxM0tCVFc4ckVnYl8wcDN6X09fY2ozUFJqR2FZOWtUTXNnQ01wX0xCYWRKM3BwMkJ1MHRoX0xhRFVDVk1tUkdFbF9WNmhRQkE?oc=5>

## RISKS

### How Investors Are Reacting To Microsoft (MSFT) AI Cyber Threat Warning
- Summary: Investors react to AI cyber threat warning for Microsoft, indicating potential security concerns.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPR1pJRnIwMEEtYWVFaV84d3c4X0hDX2k4c3J1MlQ1XzV5bG1yaGJBZTVERHg4b2x5Rjg5Z0tfY0hSMnFJMnRjUTFWalI0dms3TnY5X1oxMG5pOUxvekNiSmZGdktFdEctX3lhMVp2WlBCTEhHcjBxcTJXYWRNVlVwbW9DNkMxS2c5U1Q5SXRpM0xwcHdIR0lnVlBsSFZUNjZQTl9F?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.35** | **7.37** | **17.18** | **18.80** | **3,465,285,206,016.00 USD** | **-3.59** |
| ORCL | 20.48 | 4.94 | 13.50 | 37.60 | 376,859,230,208.00 USD | -38.40 |
| GOOGL | 15.31 | 5.46 | 18.89 | 24.70 | 3,601,035,427,840.00 USD | -6.49 |
| AMZN | 22.17 | 4.83 | 17.18 | 12.10 | 2,965,070,413,824.00 USD | 18.00 |

Peers fetched as_of: 2026-12-27; MSFT reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-27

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

- https://news.google.com/rss/articles/CBMiswFBVV95cUxQWl9WNlJEaXBsZTMwdjBvWUttRmlrSmV3TmZzWGtQa3ZGMHBBXzBqaWhuUzJqNm5rMHBqWGFTRC1nbzBrZ3MzaW1RWmJSNTBzelI4M1JHa0lVNUdKbXh2azl6VEhkRnhrQnl3MEZ2elBndTNnZzd6ZnAzYjA5SW9uQ2ZXZTRhYW9tU3Bjak53YzZmZ01oVjFsaWdpRHc0bUdxZGFsYlNER2NWTVlQcVVKLTV3Zw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQd1gxTURLY3dhYVg4bkl2NWdFbXNCMnhtOFVWZVlPOFRuay1uRXRpY19kMHNibGhNTFoxMGVyaGdkRUFCS29rNUp5UmQ4T2IyQkRyVlhpZlNCWkdJUGN0bFFzOUlMSUdLLWZmdlpuWVlXRE9HRTJvZHE5SC1PVmQ1OGV2U2ZqaG91QWtuV2lORGpScEVsWVBVQTVsZFpwblJheGZfT1pfNndPTkE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOTGdQMDNZUldIUEM1WmowMmVjUElfbkNNZ0xWTFd1aUJJOS1HZE1lTGhYLUVEbUNONUlVYzVSX0RMcVBWSHNJWTNlcTFTSnM0RzM5SVBYQThpdElBT1BaNmVndWFXY3JtV3l4eTNjSWxSLTI3SmFob0dRZi1nSEFYY3hvZXYydERMMmJkZGlCRWltMy1NcHZRbXpvRHVZQQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQVFFsZFZLUXdPRTd3aVJNai1WdnlwMG1tYU9zSWlvMUVKbDZQdWdFelhPRzRQcWRsVG0wS0hXZEJxbk91V2I3VjNyY0tmWEZZekR6U1Z2cURXc2E2cXdQajdUQVFUemtlRDBjeEVDcUNNVnVoV0FHMFJDLXZGOVhsaFFpUE5HU2hYLUVKQWk3VnRoeEhCNTBVVlUxLXNibmFqSGV3Y3RR?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPSVVZeTNDdVQ3U0k2U0NlR09uNElnbVduQkxmTEpDSi1QbC13Sm84emMwRndQUWUxUnhqUExDZzJLTXEzQzd2VmRJSG1QNEVtZWJzemlRcTg5MGhENEg1YmxNMjdjZHhDSWlIaDI4WDNVQ3FFS3BESWREWU1SOEwxeUI0WG9jVDFNRkZ3OEl6X2R5YnhVNXhUTmdyd1VsZ19SZlVHeWRuOHdqaDVHV3lwZTFfWF9MaDQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNcjBJS2s0TjFUZGhMZkZWNnFVT1JMVEhrLTR1SUtER3JyNU1Tb1BQVU0welE1VE5rRWlpNTNGOGMtbXFQV21jMzJNbDRyc0tSRkh1Y2hHX00wWUtqSTJzY2FvaUVOd3pCZXR4Vnd5bENFMnpyU01JVVQ2Q1k2ZDlXVkx1VkVfY285LVNqWW5CVWp3emtoWV8wRmo3d3lGYjN4dzlmRFJWSWd4cFh3Smc?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNNVpLR3o3Y2ZvbWZ3MEI0VEQxN1VXd08wN19YNTRlY0JYeXFacDFOZmJ5TjVnbFp6eGZELXRJU2sxQ01BOU9TUXBZMElsbVFDTl9MakJpVVZtbm1UNkkwcmdaRVpkU0ZiSFczbTdKbUJ0YXZHMDNhV1F3S3NHYUlWel9BTDNsMXRLS1pwWU1BbU1lbFE0NkJ3WVN0SmZ2ME1EZDN6RjViMlNWUDFuZ29qSXFCakRscWtISWtvOUlBaHdCNlVrUUcw0gHMAUFVX3lxTE1rSlFEaTZOM043ZHVpRkVpRU9aU1Rtbi1BcF9DVkVHNVl1a0NtaTRQUGVRZXJQdm5ZYlNyQTBQNHlfZzdxbTNCbzQ5cWVacW94LU5ZSXRkeGh6bFZtS201MTFRNF8xVko2VGExcHl5ZzBodTN4XzZvaGxveFZNYkxRaVJhZVNOTWl2OUhncnN3TklLOS03OUlFTWhYZzdnMHBQN1FaZGJqQ204SHo3RnJ6RTFwb2hCLWVmZHQwRnJjSE9DcVRIRUlIQ1d1VQ?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxQUUlJR1hESW9iQzdBd1plVXp2NnhBUVRua1hpU2VYOEtyYjRRMklDRWhkenVxd2hIUE5iQ1B4NTZHSGZVNkI0b3hpYmtaTnNUOGY5YnJDeHAtNWZZeVV6bjJDd2k0YkZvVXFxdTBJTTRIQldma05wekQzLUpEYXZFbVVNVDRidlFCMVoyVHM3MmxkNTl4c3BsRE1fdnEwcGxwNDdxZHlJM0hIVmtOOHFaVTg0R2d1UTRwdC02TmtUbENLRW9fSzVXR1RiSlBCUlVYM1RoQ3dJUFFzN0V1Z3UwNDFaNDlyVUVzUzRwblhubWdsbFJreGtJ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNWDY2VC1ocFNRMVk1Y1ZNVGg4MW5PbDRQVkJZa04tZ3IyaThqTkJUSXhNY0Y5cWRvMDZjNGlpSnVSZnZvR0VlcTEyZGxFbThxZjdhb2ZqWjJISXcyaUZoRllMOU9EdHNBWVlBY3NzU1E4ZHZxMEhhQ2pjeFRPSjhfOFB0NDBvLXlubGtF?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOczFVaVZUSE9hQUR5ekNLcFREbW9QQ285MWgwVUNyb0hRYWNZQ0d6bkRTRUE3LV9qSHdINEZ2T0xRUVg3T3hpQmNtNktRUnRaV1ZCRVA1M0gxM0tCVFc4ckVnYl8wcDN6X09fY2ozUFJqR2FZOWtUTXNnQ01wX0xCYWRKM3BwMkJ1MHRoX0xhRFVDVk1tUkdFbF9WNmhRQkE?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPR1pJRnIwMEEtYWVFaV84d3c4X0hDX2k4c3J1MlQ1XzV5bG1yaGJBZTVERHg4b2x5Rjg5Z0tfY0hSMnFJMnRjUTFWalI0dms3TnY5X1oxMG5pOUxvekNiSmZGdktFdEctX3lhMVp2WlBCTEhHcjBxcTJXYWRNVlVwbW9DNkMxS2c5U1Q5SXRpM0xwcHdIR0lnVlBsSFZUNjZQTl9F?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
