# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:58:47.317557+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 5, 'ai': 16, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 129.1800 |
| Return 1D (%) | -2.4099 |
| Return 1W (%) | -5.6116 |
| Return 1M (%) | -2.8576 |
| Return YTD (%) | 28.6619 |
| Return 1Y (%) | 26.0933 |
| Annualized volatility (%) | 22.1299 |
| Beta vs SPY | 0.3526 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.1625 |
| Downside deviation (rf=0, %) | 14.8652 |
| Sortino (rf=0) | 1.7306 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2449 |
| Tracking error vs SPY (%) | 23.8410 |
| P/E (trailing) | 29.83 |
| P/B | 2.46 |
| EV/EBITDA | 16.43 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 21.87 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.44 |
| MA50 | 128.7080 |
| Close vs MA50 (%) | 0.3667 |
| MA200 | 122.7534 |
| Close vs MA200 (%) | 5.2354 |
| RSI (14, Wilder) | 42.4151 |
| MACD (12,26) | 0.8845 |
| MACD signal (9) | 1.5843 |
| MACD histogram | -0.6998 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 129.1800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.4099 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.6116 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.8576 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 28.6619 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.0933 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1299 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8652 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7306 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2449 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.8410 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3526 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1625 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.8660 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4366 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.8337 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.4151 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6998 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.3667 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.2354 -> Clearly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Summary: Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxQQk5jYjIySGtYVEZ1TXplRHNfSHllQXR6QzA4X1U5TXJLWHk2Yzl0Mng2R1JEZmdJVlRoRWpyVkNrbThvM3FQUEloRFBjQVMzclpqWWM0cm4tYmtxMnBBb0gzS011VmdrT3JjN0tNaXpzNExFX3NpOVUxUVFjTmF2ZjRRSnFVRFFnYWNJWFhUYWU3eDRQMXBZYU15VVRac1JfZ3VvWnY4cjV3bmdoQy1iV1F5Nk9Tc1VsZ0l2YTNTYzF5N19qbjVJbDlTMmZQMmpKWUFzNUowS1hXemxmbUt0dFREc0FtVmZxV1FCdnN2MWpUUQ?oc=5>

### CPKC reaches 25 tentative collective bargaining agreements in the U.S.
- Summary: CPKC secures 25 tentative labor agreements in the U.S., strengthening workforce stability.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNUm5BUUlZVlZFb0dUYWZzT1g5VWJ1eVB2WEFnUG5RYzQxby1PTW1XVmhYTEJ2dlJsWks2V0FVWktLUHlzSTh3Sm91NjJSOEMwYWVNSTFpQlJ0WDhtR1E1NUNfZ1pHZnFKd3BPMzJnSk1qTTBRLXpLVElHc3dyUkRVSFFRZ0pNd0Z1cVE?oc=5>

### Record Grain, Rising Earnings: Where Could Canadian Pacific Kansas City (TSX:CP) Go According to Analysts in the S&P/TSX 60?
- Summary: Analysts project growth for CPKC amid record grain and earnings, suggesting upward trajectory.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNUm1pcFNxVWlRclNkMFhLaTE2RjNzUXlOUmlKQkJCUlNtX0JEZDlYaVFqeXBjTFFzU3M4NFdCTkdXQjhZNFpnaldHYXphQ21OUWFUUnQ3OFJYYnNpV0JGY2JFNnRRZndGZFJBZFFtdTdEOERPSl9UU3YyR2VvVTRiRmZEUGZkSmNzRGVSbzJHTk9XS0tCaWcyaDF0a0FPUmRxVGlrLWtWUFo1M3ZQcUhRa21TZ21STVBGcHo3b2NLOFNzSlRmdmptLUltVm9DcUhhbzRVakxPMmdaVUtMbE5LZ2Nn?oc=5>

### CPKC reaches 25 tentative labor deals covering 1,500 US workers By Investing.com
- Summary: CPKC secures 25 labor agreements, reducing potential strike risk and stabilizing operations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.92
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPVVpjMkowVXIxY1VuZkY4VExBT04xNGRFWVFXX25GX2Y5d0VMLXZacWw1RVNNVGFhQnE1UFNSSUZsM2dYYk5XNWhFU0RvWTQ3Uzl0aE1FdDJnd01UakcwcUQ1ZGthanVrNTNQeXpKNDJVZ2JnNzZpNzJ6aVZNbVNrOXNuWmdYZlRSeVJTRFJ4cHYxM0pSTmlsMmZTNjBfbjJxRl81TXB3WDJKN0hJOFNEbTBGOTJ0UHVQa3lBZW9hMVQ?oc=5>

## HEADWINDS

### Canadian Pacific Kansas City Ltd. downgraded by Jefferies with a new price target
- Summary: Canadian Pacific Kansas City Ltd. downgraded by Jefferies with a new price target
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPWU5uOFNtME9yTXJ1MXhDaElmeXpYQlFsQzNCaGo5S00tc1Njb21Fc29zbzBJWTh6U3Z4b0Z1S2YxZklJT2VEOXN4cW1OeHhEUEo3U04yVkdBdDdOamE2X1RmazNEVGhmdG85dGlvaW9sN082ZTdydEZ6SVdKZy1mWlZ2eUcxQ3ZYdDI3Y0VxYzRGLXM0YVYwcVJqSFRsR3BrQjFoWUNJMXhmUQ?oc=5>

### Canadian Pacific Kansas City stock trades lower as seller pressure weighs and weak momentum persists
- Summary: Canadian Pacific Kansas City stock trades lower as seller pressure weighs and weak momentum persists
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQMm5yTDU5U2podG5WSFhCRXJUbjBYbEFOaFBjLWtNcXpjcDZ5VEtzRkVEZ1pkUnBiaEloT1kyZGNYTW11cjN2X3psOEVrbVVUU25oVDNwa0taMUFHY2JjOFlRZFpRM2dpV1E5d3VHVlNiYWxyYTluc1Z1dlQtN2dtZHg2Z09Ja3Z1RldDSnp3?oc=5>

### Canadian Pacific Kansas City stock forecast: Downward pressure likely to persist near key support
- Summary: Canadian Pacific Kansas City stock forecast: Downward pressure likely to persist near key support
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPQlNWenNpdW5USGd4enJ0c2tMdkZDN29QdFBTTUo3UTRVM2g1MGIzSFU1dVF4OERvYkdEUFR6NVVrblAyVTY3bGh2RjExemtaRzZPRy1malRUT20yenVsVW44UVRQb0wxMklQMjJ4U1JpWGhtMF8tM3lQZHFhdjRLTkktNWZDcXRPMGhpaUpCNA?oc=5>

### Canadian Pacific Kansas City stock trades flat while buyer support limits downside pressure
- Summary: Canadian Pacific Kansas City stock trades flat while buyer support limits downside pressure
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNVDJHZFdDaXZjd3ZlekVMR1h1UG4zdnJXMDRGU3UwNy0yb1pqQzh5X2Y2QlIta1dpUUtjOEpFLUFQbHlqcXZ2MUNHcng3Rjg4OWdlNlRSbUUyWUR5TDd6YjE4bE8ydV9NUTgwV0g5X2pKTS1VTDExM0U5cERELWdMd0NWOGZjODVJbEp5UHhIb3NoVXFB?oc=5>

### Jefferies Downgrades CPKC (CP:CA) to Hold, Cuts Target to C$142.50
- Summary: Jefferies downgrades CPKC to Hold, lowering target price, indicating negative outlook.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxOMzAxenFCRkFVNE50VVAtMWxqbG9NdVlnb2NYSXpPT3FyczNrQjJIa2dwWjRmd0dFMXpDZ1V1aWtoU2dud2JDNWd0eGVCQ1dKNDh4bG9pdGxEUlJBb1RnT2tRX3RQYjNNc244NHhTR2lnZHpDWlNoSUhORnpsc0dabl9WLTVvSmFBU19Cd0tTX0h5RzBGSGlKQjBudkRGTGlOWWtDNnFUUFNqZnkxS0NyOWZDaUUxWC00LUdwNWxmS3pWVThHbFF4LTIwRFF3amtEQzB0TXRQVG5qbEFlV1d3?oc=5>

## CATALYSTS

### Jefferies cuts CSX, Canadian Pacific Kansas City to Hold, upgrades Landstar
- Summary: Jefferies downgrades CSX and holds Canadian Pacific Kansas City, while upgrading Landstar.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxNVFZtNGtnbjVEYXkyN0FiVzdPX1pQZVdVRjFlRnNOZUgxdS14RGxROTBjOGlSMEdyN2RkMzk5U010R2gwNHFraW50eFIwT05XTmVadU9UVkNaQXVuQl94ZXEwYXRPTC1xUlZ3R0RWSUxPMWlrTTJER1NxRk1fdkU0WmwzV25jeUFNcHk2cUV4VTFsNkhuUnNLV0RyY3ZjSWVRSk5sT3k2VGtXTk9vV1Y5eXhRakFFV1g2V0FzX2U1eE5ETFN3dnY0djhB?oc=5>

### Canadian Pacific Kansas City Reaches 25 Tentative Labor Agreements in The US
- Summary: CP.TO reached 25 tentative labor agreements in the U.S., potentially stabilizing workforce relations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxNX0Q1ZzNCMndqUnluWkV0eHpUQzlZcDNlY3ZpcmxNM2tCOUI4X0lpRk5ObzBMTXpuME51M0NIZDMyVlBDV2NEcGJnS1gtV05Xck1mQWdMSUZPazRsbmVON2dxalBXTVU2RTlzVWszdmdNYmhTZDdIcTRudk1YNk9nSHFaNXo4V2pUNlVfemRQY01YaDBLR1NxTV9wc24yRUhXa0Q3SURzcmptd3NmVzhSaVdDVjB3MER6U3N6UHp3d1lSY1dyMkZKMA?oc=5>

### Jefferies downgrades Canadian Pacific Kansas City stock rating to Hold on valuation
- Summary: Jefferies downgraded CP.TO to Hold, citing valuation concerns.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxOcWhUMFJUZDZ1ZEFNNWo2WThoQk9YTVJfSTlIX0Rrc2oxY1duVENlQU84OWwtaHFiLTdhZldoa0pGZ1N3cDFXemlwSWQ5OEE3OUhDT2c2aGV2S3NaZDZOb1BZX0VCWnZnbVB2TlMyX2QwdG9ibE1IQ05wNTJVMjhrbmczVXlIaFVhenBKYVFzcmdhSm9fNGIwdExScVYzNjdOZlFJcnRSTktNWHJ2c1RFR1lkTFFCTjVGUUo0RUhqeFFpaHg0d1ptTTB0MF9mVXFCT0xuam5pU3hTZGZm?oc=5>

### Canadian Pacific Kansas City stock outlook: Sellers remain in control below resistance
- Summary: Analysts note sellers dominate CP.TO shares, keeping price below resistance levels.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNdWVZXzBjQ00zOVc2LW5QQy1xcWhEakJNenpIMURGUm5nYVlQa3hiaVlkbGpGd01XTEd0UVk0OERlUk5maXZWOGlTM0s5c0pHUmNxVTRWNXIyR1R4ckV3bWJoRGF6cVhnNm8wOHRQS1Bjbnh2M1BxOVZFM3h2S1ZhQl9BM2p2d2E3UEE?oc=5>

### About 1,400 railroad workers could get higher wages and better benefits under tentative CPKC agreements.
- Summary: CPKC negotiating higher wages and benefits for 1,400 workers under tentative agreements.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPZDVXaE1fSTRNbHpkakktVkprUjBnclVXZmxRT1YyZU1lU3FROUdRXzlfVndDQVRwSXhsMkNKMDMxbXR2ZEFOUWxoQ1g4ZnMyLTlSdlF1UkZ3aDYtYjQ1TUJQZmZoSGpkc1I3alA0QjdCYml0eU1xd3hFYkdGdnFBV2hLVFJYaS1INWlLanNNOGZPNzdpUkZyTWU4WTVtNEJrOGpqYklnNTFWYmhWZmZiNmI5NXk2RlFCUFBTdQ?oc=5>

### Canadian Pacific Kansas City reaches 25 tentative collective bargaining pacts
- Summary: CPKC reached 25 tentative collective bargaining pacts, improving labor negotiations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQdGhlVTZBWnUwQ3B6VDNSa3l3OWloNGNZNjJsaEFBcHBWUGFnd3p2LUNSZkxFZDFlcXlaaHlkYkpOblNkMEpxVlRZZFJpQmZMaEVUY1NyRUdSY2phQUJqRG9OWjJHNmVXdWpObnlFOFZUcEhwVUhsWWhtMzJEMEZKUy1JeGhLZG4wMWJ6LXM3Q292dC1GcHRKd0RjaVpuU21rTWhrVURiS1pfZ0lESVlZT1VKd1JwVHN1MWRhdlNvVWxwQzREcmc?oc=5>

### Backlog and Capital Spending Put Canadian Pacific Kansas City Limited in Focus (TSX:CP)
- Summary: Highlights strong backlog and capital spending, indicating potential growth opportunities for CP.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPNlZVNk9FVXEyVktlQmZmdVBiSDlTNVdkUm4zaHdLYXJlX2hXQzQzUkFVV3NZQmI3dC1oTWVmcXhTQUVKUHQwTVhjMFprcTBHRXgyUndxdmtVY0k3SXBhU2dCNEJveFlYVjJMX0laQkt0bjQ4Z1JqR0luT0hOMUJIdFhVRThDbWJJSUdKSGxBaDdpR2NCZDV4R0N0bzlMamRheURRYzdabk4yNG1xWmhqVlZYTHdMMGJQMHlEZg?oc=5>

### Canadian Pacific Kansas City (CP) Stock Forecast and Price Target 2026 $CP
- Summary: Analyst forecast sets 2026 price target, reflecting expectations for CP's future performance.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE0xbk84NjVMX1ZDWENSeDZoYzVYb0xkRHh1bHppV2l6STBLMFNkeTlHR1gwdUY3NUIwcFFsVUxhZUtZbnZkLWRiWnBSb0RkNjNycTRMTGprN0NfdnRGOW1jSA?oc=5>

### S&P/TSX Composite Index: Large Cap Value Stock Watch — Canadian Pacific Kansas City Limited (TSX:CP) in Focus
- Summary: CP highlighted in TSX index watch, signaling investor interest in its value proposition.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxPaVJXN0xWRFNhTHNqT3ZudnhPSVAxT3Q4amRmN1BjNkFqajl2cmZHWWR4SUZYemxDRlNNNjg3cTM2eC0wM2VWMkh3TVFlZzJWVFg5YTRKeHpfNXM0T3drTTVVZk5LenptXzY2SFlTSlNaUWpWSjEwSUJNamVfVWg5UVp0akdoVy1qX29abUZKeEFiX0w1Y2x3RFJJd1lFOTdQY1NnQko1d0d0NWpUa0hiREo1U0ZJdnRtNm11U19xbWwwekFkZTFJZU1rSFNFTzFsVHVJ?oc=5>

### Canadian Pacific price target raised to C$150 from C$135 at Morgan Stanley
- Summary: Morgan Stanley lifts CP price target, indicating bullish outlook.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQX3dMenE0UE9TRUUwQUFrZHpJYno0cVRwRk94RkJCM1RwSUpUOHNhd3Nya2RkT3JmcWp1WHh4dU5kbDIwWUlhc2tnVXJZZkwtQnNOeks5U0pCa3lzNmRsV2JnTXFRcmJNTWdDY21uRENkWnpkRFpxZGs1OWtPX2ZhRTRIeEFxd05ENkpfUE5CU3BVU2RUS1EzMjhDZFJibDh0bzBhQ0JYa2dYWFMzZ2kwdDFTVl8wbHdRQ1Z3cEt5Zw?oc=5>

### Why Did Canadian Pacific Kansas City (TSX:CP) Fall 2.486% on December 8, 2026?
- Summary: Explores factors behind CP's share decline, suggesting short-term headwinds.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNMjRLeEZrRWlNdzVEcm5oSWY2YVBuTHdFN0R6TTBQNjFOZFo5RkhHYUhORWw0clNsMUt6aFpGZU00TDNpRXY3WFRhei05ci1lRmx3S0c2Y2p6TWE1RzkwV2pvZkNiTFRaZE9vZDdQS0FBTnI4RlBIS1JDeUQ2aGlFNnkzYjMtRENSTG15aUhja1RUWXpFSzJmc1dLX1lGV3RmRG5QRmhuSlpoSHM?oc=5>

## RISKS

### CPKC Reaches 25 Tentative U.S. Union Deals, Covering About 1,570 Workers
- Summary: CPKC has reached 25 tentative U.S. union agreements covering roughly 1,570 workers.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPckdZTnhLVEZqVVZLeUZXMXg2QjAzS0M2aHE4UVdaT3FQZ2d5Y3NRWGZoZDl5LXFTX1IwYUFrMTZTV1VmaG5DanVLZnRwZl9wZ0Q0S1lvdEdDdENJQ1puaVExQWtIWFlXblVaUjE4dlF4ZzhJeVY3UERTX1lHcERGaDFwZjNBOG80cG1QQVNLdUh2QQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **29.83** | **2.46** | **16.43** | **15.20** | **112,435,486,720.00 CAD** | **26.09** |
| CNR.TO | 22.04 | 4.80 | 13.66 | 14.60 | 105,211,363,328.00 CAD | 32.33 |
| UNP | 22.93 | 7.68 | 14.84 | 15.30 | 169,111,781,376.00 USD | 23.27 |
| NSC | 26.93 | 4.31 | 15.14 | 13.60 | 72,171,585,536.00 USD | 11.04 |

Peers fetched as_of: 2026-12-10; CP.TO reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi8gFBVV95cUxQQk5jYjIySGtYVEZ1TXplRHNfSHllQXR6QzA4X1U5TXJLWHk2Yzl0Mng2R1JEZmdJVlRoRWpyVkNrbThvM3FQUEloRFBjQVMzclpqWWM0cm4tYmtxMnBBb0gzS011VmdrT3JjN0tNaXpzNExFX3NpOVUxUVFjTmF2ZjRRSnFVRFFnYWNJWFhUYWU3eDRQMXBZYU15VVRac1JfZ3VvWnY4cjV3bmdoQy1iV1F5Nk9Tc1VsZ0l2YTNTYzF5N19qbjVJbDlTMmZQMmpKWUFzNUowS1hXemxmbUt0dFREc0FtVmZxV1FCdnN2MWpUUQ?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNUm5BUUlZVlZFb0dUYWZzT1g5VWJ1eVB2WEFnUG5RYzQxby1PTW1XVmhYTEJ2dlJsWks2V0FVWktLUHlzSTh3Sm91NjJSOEMwYWVNSTFpQlJ0WDhtR1E1NUNfZ1pHZnFKd3BPMzJnSk1qTTBRLXpLVElHc3dyUkRVSFFRZ0pNd0Z1cVE?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNUm1pcFNxVWlRclNkMFhLaTE2RjNzUXlOUmlKQkJCUlNtX0JEZDlYaVFqeXBjTFFzU3M4NFdCTkdXQjhZNFpnaldHYXphQ21OUWFUUnQ3OFJYYnNpV0JGY2JFNnRRZndGZFJBZFFtdTdEOERPSl9UU3YyR2VvVTRiRmZEUGZkSmNzRGVSbzJHTk9XS0tCaWcyaDF0a0FPUmRxVGlrLWtWUFo1M3ZQcUhRa21TZ21STVBGcHo3b2NLOFNzSlRmdmptLUltVm9DcUhhbzRVakxPMmdaVUtMbE5LZ2Nn?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPVVpjMkowVXIxY1VuZkY4VExBT04xNGRFWVFXX25GX2Y5d0VMLXZacWw1RVNNVGFhQnE1UFNSSUZsM2dYYk5XNWhFU0RvWTQ3Uzl0aE1FdDJnd01UakcwcUQ1ZGthanVrNTNQeXpKNDJVZ2JnNzZpNzJ6aVZNbVNrOXNuWmdYZlRSeVJTRFJ4cHYxM0pSTmlsMmZTNjBfbjJxRl81TXB3WDJKN0hJOFNEbTBGOTJ0UHVQa3lBZW9hMVQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPWU5uOFNtME9yTXJ1MXhDaElmeXpYQlFsQzNCaGo5S00tc1Njb21Fc29zbzBJWTh6U3Z4b0Z1S2YxZklJT2VEOXN4cW1OeHhEUEo3U04yVkdBdDdOamE2X1RmazNEVGhmdG85dGlvaW9sN082ZTdydEZ6SVdKZy1mWlZ2eUcxQ3ZYdDI3Y0VxYzRGLXM0YVYwcVJqSFRsR3BrQjFoWUNJMXhmUQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQMm5yTDU5U2podG5WSFhCRXJUbjBYbEFOaFBjLWtNcXpjcDZ5VEtzRkVEZ1pkUnBiaEloT1kyZGNYTW11cjN2X3psOEVrbVVUU25oVDNwa0taMUFHY2JjOFlRZFpRM2dpV1E5d3VHVlNiYWxyYTluc1Z1dlQtN2dtZHg2Z09Ja3Z1RldDSnp3?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPQlNWenNpdW5USGd4enJ0c2tMdkZDN29QdFBTTUo3UTRVM2g1MGIzSFU1dVF4OERvYkdEUFR6NVVrblAyVTY3bGh2RjExemtaRzZPRy1malRUT20yenVsVW44UVRQb0wxMklQMjJ4U1JpWGhtMF8tM3lQZHFhdjRLTkktNWZDcXRPMGhpaUpCNA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNVDJHZFdDaXZjd3ZlekVMR1h1UG4zdnJXMDRGU3UwNy0yb1pqQzh5X2Y2QlIta1dpUUtjOEpFLUFQbHlqcXZ2MUNHcng3Rjg4OWdlNlRSbUUyWUR5TDd6YjE4bE8ydV9NUTgwV0g5X2pKTS1VTDExM0U5cERELWdMd0NWOGZjODVJbEp5UHhIb3NoVXFB?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxOMzAxenFCRkFVNE50VVAtMWxqbG9NdVlnb2NYSXpPT3FyczNrQjJIa2dwWjRmd0dFMXpDZ1V1aWtoU2dud2JDNWd0eGVCQ1dKNDh4bG9pdGxEUlJBb1RnT2tRX3RQYjNNc244NHhTR2lnZHpDWlNoSUhORnpsc0dabl9WLTVvSmFBU19Cd0tTX0h5RzBGSGlKQjBudkRGTGlOWWtDNnFUUFNqZnkxS0NyOWZDaUUxWC00LUdwNWxmS3pWVThHbFF4LTIwRFF3amtEQzB0TXRQVG5qbEFlV1d3?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxNVFZtNGtnbjVEYXkyN0FiVzdPX1pQZVdVRjFlRnNOZUgxdS14RGxROTBjOGlSMEdyN2RkMzk5U010R2gwNHFraW50eFIwT05XTmVadU9UVkNaQXVuQl94ZXEwYXRPTC1xUlZ3R0RWSUxPMWlrTTJER1NxRk1fdkU0WmwzV25jeUFNcHk2cUV4VTFsNkhuUnNLV0RyY3ZjSWVRSk5sT3k2VGtXTk9vV1Y5eXhRakFFV1g2V0FzX2U1eE5ETFN3dnY0djhB?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxNX0Q1ZzNCMndqUnluWkV0eHpUQzlZcDNlY3ZpcmxNM2tCOUI4X0lpRk5ObzBMTXpuME51M0NIZDMyVlBDV2NEcGJnS1gtV05Xck1mQWdMSUZPazRsbmVON2dxalBXTVU2RTlzVWszdmdNYmhTZDdIcTRudk1YNk9nSHFaNXo4V2pUNlVfemRQY01YaDBLR1NxTV9wc24yRUhXa0Q3SURzcmptd3NmVzhSaVdDVjB3MER6U3N6UHp3d1lSY1dyMkZKMA?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxOcWhUMFJUZDZ1ZEFNNWo2WThoQk9YTVJfSTlIX0Rrc2oxY1duVENlQU84OWwtaHFiLTdhZldoa0pGZ1N3cDFXemlwSWQ5OEE3OUhDT2c2aGV2S3NaZDZOb1BZX0VCWnZnbVB2TlMyX2QwdG9ibE1IQ05wNTJVMjhrbmczVXlIaFVhenBKYVFzcmdhSm9fNGIwdExScVYzNjdOZlFJcnRSTktNWHJ2c1RFR1lkTFFCTjVGUUo0RUhqeFFpaHg0d1ptTTB0MF9mVXFCT0xuam5pU3hTZGZm?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNdWVZXzBjQ00zOVc2LW5QQy1xcWhEakJNenpIMURGUm5nYVlQa3hiaVlkbGpGd01XTEd0UVk0OERlUk5maXZWOGlTM0s5c0pHUmNxVTRWNXIyR1R4ckV3bWJoRGF6cVhnNm8wOHRQS1Bjbnh2M1BxOVZFM3h2S1ZhQl9BM2p2d2E3UEE?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPZDVXaE1fSTRNbHpkakktVkprUjBnclVXZmxRT1YyZU1lU3FROUdRXzlfVndDQVRwSXhsMkNKMDMxbXR2ZEFOUWxoQ1g4ZnMyLTlSdlF1UkZ3aDYtYjQ1TUJQZmZoSGpkc1I3alA0QjdCYml0eU1xd3hFYkdGdnFBV2hLVFJYaS1INWlLanNNOGZPNzdpUkZyTWU4WTVtNEJrOGpqYklnNTFWYmhWZmZiNmI5NXk2RlFCUFBTdQ?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQdGhlVTZBWnUwQ3B6VDNSa3l3OWloNGNZNjJsaEFBcHBWUGFnd3p2LUNSZkxFZDFlcXlaaHlkYkpOblNkMEpxVlRZZFJpQmZMaEVUY1NyRUdSY2phQUJqRG9OWjJHNmVXdWpObnlFOFZUcEhwVUhsWWhtMzJEMEZKUy1JeGhLZG4wMWJ6LXM3Q292dC1GcHRKd0RjaVpuU21rTWhrVURiS1pfZ0lESVlZT1VKd1JwVHN1MWRhdlNvVWxwQzREcmc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPNlZVNk9FVXEyVktlQmZmdVBiSDlTNVdkUm4zaHdLYXJlX2hXQzQzUkFVV3NZQmI3dC1oTWVmcXhTQUVKUHQwTVhjMFprcTBHRXgyUndxdmtVY0k3SXBhU2dCNEJveFlYVjJMX0laQkt0bjQ4Z1JqR0luT0hOMUJIdFhVRThDbWJJSUdKSGxBaDdpR2NCZDV4R0N0bzlMamRheURRYzdabk4yNG1xWmhqVlZYTHdMMGJQMHlEZg?oc=5
- https://news.google.com/rss/articles/CBMiYEFVX3lxTE0xbk84NjVMX1ZDWENSeDZoYzVYb0xkRHh1bHppV2l6STBLMFNkeTlHR1gwdUY3NUIwcFFsVUxhZUtZbnZkLWRiWnBSb0RkNjNycTRMTGprN0NfdnRGOW1jSA?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxPaVJXN0xWRFNhTHNqT3ZudnhPSVAxT3Q4amRmN1BjNkFqajl2cmZHWWR4SUZYemxDRlNNNjg3cTM2eC0wM2VWMkh3TVFlZzJWVFg5YTRKeHpfNXM0T3drTTVVZk5LenptXzY2SFlTSlNaUWpWSjEwSUJNamVfVWg5UVp0akdoVy1qX29abUZKeEFiX0w1Y2x3RFJJd1lFOTdQY1NnQko1d0d0NWpUa0hiREo1U0ZJdnRtNm11U19xbWwwekFkZTFJZU1rSFNFTzFsVHVJ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQX3dMenE0UE9TRUUwQUFrZHpJYno0cVRwRk94RkJCM1RwSUpUOHNhd3Nya2RkT3JmcWp1WHh4dU5kbDIwWUlhc2tnVXJZZkwtQnNOeks5U0pCa3lzNmRsV2JnTXFRcmJNTWdDY21uRENkWnpkRFpxZGs1OWtPX2ZhRTRIeEFxd05ENkpfUE5CU3BVU2RUS1EzMjhDZFJibDh0bzBhQ0JYa2dYWFMzZ2kwdDFTVl8wbHdRQ1Z3cEt5Zw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNMjRLeEZrRWlNdzVEcm5oSWY2YVBuTHdFN0R6TTBQNjFOZFo5RkhHYUhORWw0clNsMUt6aFpGZU00TDNpRXY3WFRhei05ci1lRmx3S0c2Y2p6TWE1RzkwV2pvZkNiTFRaZE9vZDdQS0FBTnI4RlBIS1JDeUQ2aGlFNnkzYjMtRENSTG15aUhja1RUWXpFSzJmc1dLX1lGV3RmRG5QRmhuSlpoSHM?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPckdZTnhLVEZqVVZLeUZXMXg2QjAzS0M2aHE4UVdaT3FQZ2d5Y3NRWGZoZDl5LXFTX1IwYUFrMTZTV1VmaG5DanVLZnRwZl9wZ0Q0S1lvdEdDdENJQ1puaVExQWtIWFlXblVaUjE4dlF4ZzhJeVY3UERTX1lHcERGaDFwZjNBOG80cG1QQVNLdUh2QQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
