# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T04:56:20.785634+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 10, 'ai': 8, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 36.36%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 223.8900 |
| Return 1D (%) | 0.0626 |
| Return 1W (%) | 1.3536 |
| Return 1M (%) | 0.7198 |
| Return YTD (%) | -14.1496 |
| Return 1Y (%) | -14.9327 |
| Annualized volatility (%) | 51.6251 |
| Beta vs SPY | -0.0209 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | -0.0556 |
| Downside deviation (rf=0, %) | 36.3069 |
| Sortino (rf=0) | -0.0790 |
| Historical VaR 95% (1D, %) | 4.7185 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0064 |
| Tracking error vs SPY (%) | 54.0969 |
| P/E (trailing) | 15.31 |
| P/B | 4.15 |
| EV/EBITDA | 10.36 |
| Revenue growth (%) | 3.70 |
| Forward P/E (estimate) | 14.29 |
| Gross margin (%) | 32.08 |
| Operating margin (%) | 16.48 |
| Return on equity (%) | 26.72 |
| Free cash flow yield (%) | 7.19 |
| MA50 | 240.0850 |
| Close vs MA50 (%) | -6.7455 |
| MA200 | 189.8800 |
| Close vs MA200 (%) | 17.9113 |
| RSI (14, Wilder) | 44.1381 |
| MACD (12,26) | -4.5975 |
| MACD signal (9) | -2.5508 |
| MACD histogram | -2.0467 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 223.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0626 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3536 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.7198 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -14.1496 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -14.9327 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 51.6251 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 36.3069 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0790 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7185 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0064 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 54.0969 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0209 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0556 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.2932 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0760 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.7200 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.1935 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.3140 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.1381 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.0467 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.7455 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 17.9113 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture in focus on back of Jefferies upgrade (ACN)
- Summary: Accenture in focus on back of Jefferies upgrade (ACN)
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxObmVmUlNyVVJpQlR1ajhXZW9xdjlaMC1WdXphY2licExUNzZFTFlQOTVCRzMzZFBxZUhnQm9IMGJBN0J6anN5ZENxTEFtZ2ZOTUl2czFXeXZOWTNUa3VxcVpwTlIwNFQ4dTg2ZHVEZmxhUTJKY0psWUxLWTEwb05CcEZra2RiSFB0d0JKZ0tn?oc=5>

### Accenture shares rise after Q1 beat on corporate AI spending (ACN)
- Summary: Accenture shares rise after Q1 beat on corporate AI spending (ACN)
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOZERWTWkwMjdIRkV0c3hERmJkR1dQa0tDN0JKYTdNeXlCSG9WYmlsRUNvNGZlZlNHWHBOSlFXU3BSaGlzaHR6M2NXV1NSb0V2ZzhoSjBUZTByOWNaTUxkMkUzeXB5bHlDN1pUNW00YTlrckVHRzQ1YkdfV0RHOVpfYlpkNGhVY0tYUmt4WmJxa2JuTWRULWdzUzhfSHlYVEk?oc=5>

### Accenture stock rises after quarterly earnings beat expectations
- Summary: Accenture stock rises after quarterly earnings beat expectations
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQMTBlTXBWZFlqTlFlYUQyRzhraUwyVDZxMkR3bzFFMURMQUpoMXVON0N5LXhZMzJNdm1jRVpvaWkyT1lKTlpqcm9vWDZjNzRrZ05RXzlUOU5vSWY5TUdQOFBZbXgzZ2xXdUxnaWt6S0s0d19aZE94YnNQUEVsbS1Kcm1RRVkyQVVIOE1vcVdhMTAwSnFUUG1yQUppOG5GR3FMamd0ckRabElBblNrdmJGRGZ0bjktNFFHZTdWSEdFdUFLbkFkQ1FLMlVKd1JKTzBU?oc=5>

### Accenture (ACN) Stock Could Be Trading At A Discount To Fair Value
- Summary: Accenture shares may be undervalued, suggesting potential upside.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNY2M1czZuQm54bVhCdzFieWFNclFtTEZXb1JOSjBMUkhsWlFPeDB6Y1Q4RVZiSlRnMjR6ZV9SVHRuaG1oYXFaaTljeWtpQUxRV19US1Mtc1BGUXlKTnRGdnZnTTdab21sX3FYV0VaazNHeUpwSnA1U1o1NEU3UkRwS1ZKWDRQZG0yNTNyT1p0czdUY202OWM3Zk8zTFZVekk?oc=5>

### Is Accenture Stock Undervalued If Cash Grows Again?
- Summary: Analysts question Accenture's valuation relative to potential cash growth.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQTU5xWEFkS2JFX2JwaFFHb3JJTURIZUstSk1GMVRQQjlIUE5sNVVSZ3hIWU9ITnM1dkdBTF8ya2ZVZXNuT3FWUVVfRlhRRTd0eC1Pcm5MVjNBWThwT0QxbGRwS3pXUUt1MXdZSVdnOWx6elp4aTVScjByU19uRlJyS01iREl5RGZTYm1tUHIyT2V4cTJKem0xaEM1V3hYcFVVcjJvOGdIQWlrMDBsSkdj?oc=5>

### Why Is Accenture Stock Surging Thursday? - Accenture (NYSE:ACN)
- Summary: Stock price rises, indicating positive market sentiment.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPeW1vOWRCdnJCTmtXblF1bmpjNDItVm5ZVmZrWE8tTE5pbTgtbVdhMVRKTWxNWV85OF83Qzc1OGR6YTF5NExQMnhudnNJeTVGUFZKYVhXazBpQWZ0cDZ0U0xpRl9PWkltblYzQTNXU3RhT0IwSVBOWHY2YW85VndJaGZRbjR6ODNfeXBlcmNWRHc1eTBqTURESUtmay1LaGo3dlE?oc=5>

## HEADWINDS

### ACN Stock Falls After Earnings. Is AI Eating Accenture’s Business?
- Summary: ACN Stock Falls After Earnings. Is AI Eating Accenture’s Business?
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOQnc2bl8yR1NKS2pHUHJVcEtrQldxTmJNY0xFelFyV0pCbHFmQkp1bnFTVzdLVU5MeWFBWGRuakc0c3pxOEVMcnRmNVJFVkJOeVNSdXYtbFM2MUx0azEzT2UzRFlDa3NZVmR4RUxsRWRBRndaY3RXVjg0T0dkTUF5ZWV2OU1JcjQ3ZXoyUWtvbmVyQ25nc1FMbjhhT3V4alpqSFpnRXhqempTTlE?oc=5>

### Accenture (ACN) Stock Falls After Q1 Earnings Lift Margins
- Summary: Accenture (ACN) Stock Falls After Q1 Earnings Lift Margins
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFBZM2lGcXljT3hoOC11RUlFSUExcWpuSjkyd19lNllMWVlNSi1GSDItZEJaczFCWkxVaUtIY3FQRk9SU28xTENPWlNkZFJOZzItMnhDSTVBUkw?oc=5>

### Accenture (ACN) Stock Falls Despite Strong Q1 Earnings Results
- Summary: Accenture (ACN) Stock Falls Despite Strong Q1 Earnings Results
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNbWp5cTBnRXkzQWFTRkFGMlk1cGdXa3hLRXNNUDRIWGV0TW9nT0FpUFlQS1FlUGJVTm9HcU05cW1NSG5jQWdKa21aTkY4WHEwNHFsdi1Hc0VqY2wyTkI0RjI0MERZVnJjbWk1b3lvUFhFNnFXWnhtNlZDV1FJY3F5VkFlUHF4WERYN2l6emU1VXlDX290clFSbWluOG4tWUE?oc=5>

## CATALYSTS

### Accenture (ACN) Stock Sees Modest Fair Value Lift After AI And Q4 Revisions
- Summary: Accenture (ACN) Stock Sees Modest Fair Value Lift After AI And Q4 Revisions
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOdmZkMU83RFFTbUFTZkM3YW1TYmo0RV96MHE2T1phNWJsb1VJR1p6NFIyVHRocjczVV9DdUVoNkJodi1hZ3pGNHNmOWwyZi1lUmJUU19uMDMycVp6SU1nSVVYcnplTnEwMGRfUmZtcnNtTDUzdkNUa0M0MTBndktsYmRhNnVHbFNZUFdzX2xwWGlvVFNjNERCOVA2Zjk?oc=5>

### Accenture Earnings Preview: Options Traders Brace for a 9% Swing in ACN Stock
- Summary: Accenture Earnings Preview: Options Traders Brace for a 9% Swing in ACN Stock
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPMTdYN2U5enN6eUJ5UUNDSnRvbWlGZnhSZzRmZUc1dVhsbnUtTEd2ZWNIVHZqTTFHRTNBekQ1X3FOblZXdkxZZ2VRdVgxamYya1QxMUx3MWZncGJ2NXFVS1dqeExXNUNKNzFjT01QTUNvSVVvTXgxMWU1R01Bem05VHhEVkdwTWU2NGE3NW9EZGtfYi1OWTJuRUZQMHVSMjlCWno1NlBtS1Z3VWhD?oc=5>

### Accenture (ACN) Q1 Earnings and Revenues Surpass Estimates
- Summary: Accenture (ACN) Q1 Earnings and Revenues Surpass Estimates
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNeFdGQjdwTEFQcXdQQk9oUVdFVjU2d2ZRWDNsdER5UnRBaTdwSUhDWE1DclVaQUk5U1V1Yml0REhQNDVuRkVNbURILTNmeTR2cGVfdFdPbEhwZmZuUFUwdVNyMnV1SlllTE16ckVGWUUzSkNzdUFxRVQ2Y1hfaUNNVzB6cUZsWWVjU0V0RDZWcUFvZTcxWFJKOFdVY2g4U1dp?oc=5>

### Accenture Earnings, Revenue, Bookings Top Wall Street Targets
- Summary: Accenture Earnings, Revenue, Bookings Top Wall Street Targets
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQMEk5dWFyNFdDZU1ncjVCZG1GUGZYbFBXNml6cEpERmVrbkJfWEdxWU5NWHBEV1N5ZXNJVmU0cXJqWC1tMjBxM2NXT2FRTDMwZkJVeEJvMnV4c2V3b2h6ZzNMX0Z0d1JXWjJrLU1KTlRaN29JNHc0V1Z6YTJ5bVlMMWNEckh4Wmc5YzlXUFNWNklyckNnVjF4Nw?oc=5>

### What Accenture (ACN) Said on Its Q1 Earnings Call
- Summary: Accenture reported Q1 earnings, detailing revenue growth, margin expansion, and guidance for the next quarter.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQU2VEQjR6WkRVYk94eXRzaGpVdEZoSTBMUlpOenNiRU1XMXRKdUNqa2R5MEZDMEFhNk1rSHR3dXFSbU5mZ29uVDJlR3NSeHp6WXdFcVJFRXZDODJtUzRyLUR1R190TTE1TldWaDFkaVMwN2ZYN01EMi01M2M3eU0teHR2YnpqblN4Z2JxWlREZW5IOVR1c09tLTNwcw?oc=5>

### Earnings Hold Firm Could Be A Game Changer For Accenture (ACN)
- Summary: Accenture’s earnings remain strong, potentially boosting investor confidence and stock performance.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPSGw4dVdfcVlXdWhkUkRNYWNSc0xjZWlucm9hQ2hFR3BmczQyUmFGTEd4UmZUY3lLekVmaXVfM2k4UmxMVWtsT2FCcHFfSGNuMDRMUjRJVXJHbXpTYUd3MU5aWVF0S25hejNMakZpZjQycS1yNTVwZjhWY0RXcGgtUjJrLWt5YklLWXQtS3hfb0V2VFY1eEZjMFFn?oc=5>

### Accenture (ACN) Reliance on International Sales: What Investors Need to Know
- Summary: Highlights Accenture’s dependence on global markets, informing investment decisions.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxObzZBVDNaNjJqYkZVZmlHb1ZzQlVyOE5PV0ZEWUhBMmlfSmdaTDFhZnJDMjNrVkpxUHJGb3hkOElsMTBqYmVWTDhyZktiZ1o5TnhIOTFTYlA0bWtPUFBPUUt1VWdIQlliNXJBYzdqd1ViOTVkRGV1cVJfY25ubDAzdkExcWRpVGRQbjY0RUdmenQ3ZnI2VzFiYzUxenJaTnJ3SGhFOEVfQlZ3YkZEcTN6VXU2TUE3c04yVThoZEtvZ1ZnVmNVV1V0Y19RZnlEVHQtV3NLaTc1RzlhUU9GYUJaRHkyRQ?oc=5>

### Accenture plc (ACN) Stock Forecasts
- Summary: Provides analysts’ projections for Accenture’s future stock performance.
- Date: 2026-12-19 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNbGtkN1hleUxqMGRjTmpDRHN1M3NQS0l5MkxEczYwSFBqRU9JN0ZJUE5ab2NHZXM3d2VHdnMyM2tHNjFlZjlydjlwbkowQmZkeUlNWFMzeWdmUzRpMUIyS0l5MHNGQ1djNmhMaFFMV3daelYwWlZaeVZOMG5WMThRMWJtalVMVjVoWWd3SGE0dGE?oc=5>

### Why Accenture (ACN) Stock Is Up Today: Jefferies Upgrade to Buy
- Summary: Jefferies upgrades Accenture to Buy, driving a positive market reaction.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOalgxMUM1bTRCbUF0ZnRENllPT2t0SWZiWEcyVVNsd1VaSVZncUNGVUlITzlkX0dFNTFpOHJwLV9LZHVNLXJxaVQ3bDllaHA5MFNEcWZnMVVKMHlaM05nbTRhZVlSbkhpQjR5NjdDaDlOUGptQk4taWZ0VTh3MjZyN2lLdTFIbWRPSlhuUmllSHdvSEx3ZzFXS1dZcnRmemxF?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **15.31** | **4.15** | **10.36** | **3.70** | **132,047,929,344.00 USD** | **-14.93** |
| IBM | 23.90 | 7.45 | 19.33 | 4.70 | 264,709,423,104.00 USD | -5.27 |
| CTSH | 10.94 | 1.82 | 6.64 | 4.60 | 26,696,658,944.00 USD | -28.25 |
| INFY | 14.78 | 9.38 | 19.18 | 1.40 | 48,486,404,096.00 USD | -34.15 |

Peers fetched as_of: 2026-12-23; ACN reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-18 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-17
- Revenue (latest available single quarter): 19,436,395,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 2,439,118,000.00 USD; period 2026-09-01/2026-11-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000057/acn-20261130.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijgFBVV95cUxObmVmUlNyVVJpQlR1ajhXZW9xdjlaMC1WdXphY2licExUNzZFTFlQOTVCRzMzZFBxZUhnQm9IMGJBN0J6anN5ZENxTEFtZ2ZOTUl2czFXeXZOWTNUa3VxcVpwTlIwNFQ4dTg2ZHVEZmxhUTJKY0psWUxLWTEwb05CcEZra2RiSFB0d0JKZ0tn?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOZERWTWkwMjdIRkV0c3hERmJkR1dQa0tDN0JKYTdNeXlCSG9WYmlsRUNvNGZlZlNHWHBOSlFXU3BSaGlzaHR6M2NXV1NSb0V2ZzhoSjBUZTByOWNaTUxkMkUzeXB5bHlDN1pUNW00YTlrckVHRzQ1YkdfV0RHOVpfYlpkNGhVY0tYUmt4WmJxa2JuTWRULWdzUzhfSHlYVEk?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQMTBlTXBWZFlqTlFlYUQyRzhraUwyVDZxMkR3bzFFMURMQUpoMXVON0N5LXhZMzJNdm1jRVpvaWkyT1lKTlpqcm9vWDZjNzRrZ05RXzlUOU5vSWY5TUdQOFBZbXgzZ2xXdUxnaWt6S0s0d19aZE94YnNQUEVsbS1Kcm1RRVkyQVVIOE1vcVdhMTAwSnFUUG1yQUppOG5GR3FMamd0ckRabElBblNrdmJGRGZ0bjktNFFHZTdWSEdFdUFLbkFkQ1FLMlVKd1JKTzBU?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNY2M1czZuQm54bVhCdzFieWFNclFtTEZXb1JOSjBMUkhsWlFPeDB6Y1Q4RVZiSlRnMjR6ZV9SVHRuaG1oYXFaaTljeWtpQUxRV19US1Mtc1BGUXlKTnRGdnZnTTdab21sX3FYV0VaazNHeUpwSnA1U1o1NEU3UkRwS1ZKWDRQZG0yNTNyT1p0czdUY202OWM3Zk8zTFZVekk?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQTU5xWEFkS2JFX2JwaFFHb3JJTURIZUstSk1GMVRQQjlIUE5sNVVSZ3hIWU9ITnM1dkdBTF8ya2ZVZXNuT3FWUVVfRlhRRTd0eC1Pcm5MVjNBWThwT0QxbGRwS3pXUUt1MXdZSVdnOWx6elp4aTVScjByU19uRlJyS01iREl5RGZTYm1tUHIyT2V4cTJKem0xaEM1V3hYcFVVcjJvOGdIQWlrMDBsSkdj?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPeW1vOWRCdnJCTmtXblF1bmpjNDItVm5ZVmZrWE8tTE5pbTgtbVdhMVRKTWxNWV85OF83Qzc1OGR6YTF5NExQMnhudnNJeTVGUFZKYVhXazBpQWZ0cDZ0U0xpRl9PWkltblYzQTNXU3RhT0IwSVBOWHY2YW85VndJaGZRbjR6ODNfeXBlcmNWRHc1eTBqTURESUtmay1LaGo3dlE?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOQnc2bl8yR1NKS2pHUHJVcEtrQldxTmJNY0xFelFyV0pCbHFmQkp1bnFTVzdLVU5MeWFBWGRuakc0c3pxOEVMcnRmNVJFVkJOeVNSdXYtbFM2MUx0azEzT2UzRFlDa3NZVmR4RUxsRWRBRndaY3RXVjg0T0dkTUF5ZWV2OU1JcjQ3ZXoyUWtvbmVyQ25nc1FMbjhhT3V4alpqSFpnRXhqempTTlE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOS185SjNFeGRva24wRkJ6enFSeWYyNTZnanlPNnRTWE5CT21JUUV6MmdwVjZDOVE1Qk41RDFReWktY1lIbVVuTHZ1SEFibVJ0OVBuaXVUZEF2bU1qdjJyQXZlbUs2QkxrTmVFSHBZWjVtUl9yYURhLVp0Y1ZSMlhuclRFZDE0ZnBRZWJaSXNEMnAyREtvcUN3?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFBZM2lGcXljT3hoOC11RUlFSUExcWpuSjkyd19lNllMWVlNSi1GSDItZEJaczFCWkxVaUtIY3FQRk9SU28xTENPWlNkZFJOZzItMnhDSTVBUkw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNbWp5cTBnRXkzQWFTRkFGMlk1cGdXa3hLRXNNUDRIWGV0TW9nT0FpUFlQS1FlUGJVTm9HcU05cW1NSG5jQWdKa21aTkY4WHEwNHFsdi1Hc0VqY2wyTkI0RjI0MERZVnJjbWk1b3lvUFhFNnFXWnhtNlZDV1FJY3F5VkFlUHF4WERYN2l6emU1VXlDX290clFSbWluOG4tWUE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOdmZkMU83RFFTbUFTZkM3YW1TYmo0RV96MHE2T1phNWJsb1VJR1p6NFIyVHRocjczVV9DdUVoNkJodi1hZ3pGNHNmOWwyZi1lUmJUU19uMDMycVp6SU1nSVVYcnplTnEwMGRfUmZtcnNtTDUzdkNUa0M0MTBndktsYmRhNnVHbFNZUFdzX2xwWGlvVFNjNERCOVA2Zjk?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPMTdYN2U5enN6eUJ5UUNDSnRvbWlGZnhSZzRmZUc1dVhsbnUtTEd2ZWNIVHZqTTFHRTNBekQ1X3FOblZXdkxZZ2VRdVgxamYya1QxMUx3MWZncGJ2NXFVS1dqeExXNUNKNzFjT01QTUNvSVVvTXgxMWU1R01Bem05VHhEVkdwTWU2NGE3NW9EZGtfYi1OWTJuRUZQMHVSMjlCWno1NlBtS1Z3VWhD?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNeFdGQjdwTEFQcXdQQk9oUVdFVjU2d2ZRWDNsdER5UnRBaTdwSUhDWE1DclVaQUk5U1V1Yml0REhQNDVuRkVNbURILTNmeTR2cGVfdFdPbEhwZmZuUFUwdVNyMnV1SlllTE16ckVGWUUzSkNzdUFxRVQ2Y1hfaUNNVzB6cUZsWWVjU0V0RDZWcUFvZTcxWFJKOFdVY2g4U1dp?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQMEk5dWFyNFdDZU1ncjVCZG1GUGZYbFBXNml6cEpERmVrbkJfWEdxWU5NWHBEV1N5ZXNJVmU0cXJqWC1tMjBxM2NXT2FRTDMwZkJVeEJvMnV4c2V3b2h6ZzNMX0Z0d1JXWjJrLU1KTlRaN29JNHc0V1Z6YTJ5bVlMMWNEckh4Wmc5YzlXUFNWNklyckNnVjF4Nw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQU2VEQjR6WkRVYk94eXRzaGpVdEZoSTBMUlpOenNiRU1XMXRKdUNqa2R5MEZDMEFhNk1rSHR3dXFSbU5mZ29uVDJlR3NSeHp6WXdFcVJFRXZDODJtUzRyLUR1R190TTE1TldWaDFkaVMwN2ZYN01EMi01M2M3eU0teHR2YnpqblN4Z2JxWlREZW5IOVR1c09tLTNwcw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPSGw4dVdfcVlXdWhkUkRNYWNSc0xjZWlucm9hQ2hFR3BmczQyUmFGTEd4UmZUY3lLekVmaXVfM2k4UmxMVWtsT2FCcHFfSGNuMDRMUjRJVXJHbXpTYUd3MU5aWVF0S25hejNMakZpZjQycS1yNTVwZjhWY0RXcGgtUjJrLWt5YklLWXQtS3hfb0V2VFY1eEZjMFFn?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxObzZBVDNaNjJqYkZVZmlHb1ZzQlVyOE5PV0ZEWUhBMmlfSmdaTDFhZnJDMjNrVkpxUHJGb3hkOElsMTBqYmVWTDhyZktiZ1o5TnhIOTFTYlA0bWtPUFBPUUt1VWdIQlliNXJBYzdqd1ViOTVkRGV1cVJfY25ubDAzdkExcWRpVGRQbjY0RUdmenQ3ZnI2VzFiYzUxenJaTnJ3SGhFOEVfQlZ3YkZEcTN6VXU2TUE3c04yVThoZEtvZ1ZnVmNVV1V0Y19RZnlEVHQtV3NLaTc1RzlhUU9GYUJaRHkyRQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNbGtkN1hleUxqMGRjTmpDRHN1M3NQS0l5MkxEczYwSFBqRU9JN0ZJUE5ab2NHZXM3d2VHdnMyM2tHNjFlZjlydjlwbkowQmZkeUlNWFMzeWdmUzRpMUIyS0l5MHNGQ1djNmhMaFFMV3daelYwWlZaeVZOMG5WMThRMWJtalVMVjVoWWd3SGE0dGE?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPVHQzZ2VZdzRxYXBuaF9udC1Qd2NFZ2d3MWFURGdiR2tYdTBsOVFWSVl5TmZfSEhoQ25uZllLVkZIN2NnVGlBNWpjR0pud2NKQlMtOWxuWG13bnliNEY5dmxDT08tNlV1TTdXeDBaUjJxMzhZMGVQeFpRb2cteDBKYUdpdG1tQW80MmRHOA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOalgxMUM1bTRCbUF0ZnRENllPT2t0SWZiWEcyVVNsd1VaSVZncUNGVUlITzlkX0dFNTFpOHJwLV9LZHVNLXJxaVQ3bDllaHA5MFNEcWZnMVVKMHlaM05nbTRhZVlSbkhpQjR5NjdDaDlOUGptQk4taWZ0VTh3MjZyN2lLdTFIbWRPSlhuUmllSHdvSEx3ZzFXS1dZcnRmemxF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
