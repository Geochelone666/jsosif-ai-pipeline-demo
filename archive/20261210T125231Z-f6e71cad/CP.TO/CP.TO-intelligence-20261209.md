# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T12:59:17.374844+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 17 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 12.0%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 132.3700 |
| Return 1D (%) | 0.7535 |
| Return 1W (%) | -3.1179 |
| Return 1M (%) | -0.1885 |
| Return YTD (%) | 31.8391 |
| Return 1Y (%) | 31.9132 |
| Annualized volatility (%) | 22.0747 |
| Beta vs SPY | 0.3383 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.3702 |
| Downside deviation (rf=0, %) | 14.6677 |
| Sortino (rf=0) | 2.0622 |
| Historical VaR 95% (1D, %) | 1.8654 |
| Historical ES 95% (1D, %) | 2.9852 |
| Correlation vs SPY | 0.2312 |
| Tracking error vs SPY (%) | 23.8759 |
| P/E (trailing) | 30.57 |
| P/B | 2.52 |
| EV/EBITDA | 16.76 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 22.39 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.38 |
| MA50 | 128.5484 |
| Close vs MA50 (%) | 2.9729 |
| MA200 | 122.6904 |
| Close vs MA200 (%) | 7.8894 |
| RSI (14, Wilder) | 50.3009 |
| MACD (12,26) | 1.3464 |
| MACD signal (9) | 1.7593 |
| MACD histogram | -0.4128 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 132.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.7535 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.1179 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.1885 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 31.8391 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 31.9132 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.0747 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.6677 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.0622 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8654 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.9852 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2312 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.8759 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3383 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.3702 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.3854 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3779 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 30.5704 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.3009 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4128 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.9729 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 7.8894 -> Clearly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Summary: Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxQQk5jYjIySGtYVEZ1TXplRHNfSHllQXR6QzA4X1U5TXJLWHk2Yzl0Mng2R1JEZmdJVlRoRWpyVkNrbThvM3FQUEloRFBjQVMzclpqWWM0cm4tYmtxMnBBb0gzS011VmdrT3JjN0tNaXpzNExFX3NpOVUxUVFjTmF2ZjRRSnFVRFFnYWNJWFhUYWU3eDRQMXBZYU15VVRac1JfZ3VvWnY4cjV3bmdoQy1iV1F5Nk9Tc1VsZ0l2YTNTYzF5N19qbjVJbDlTMmZQMmpKWUFzNUowS1hXemxmbUt0dFREc0FtVmZxV1FCdnN2MWpUUQ?oc=5>

### CPKC reaches 25 tentative labor deals covering 1,500 US workers By Investing.com
- Summary: CPKC secures 25 labor agreements, reducing potential strike risk and stabilizing operations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.92
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPVVpjMkowVXIxY1VuZkY4VExBT04xNGRFWVFXX25GX2Y5d0VMLXZacWw1RVNNVGFhQnE1UFNSSUZsM2dYYk5XNWhFU0RvWTQ3Uzl0aE1FdDJnd01UakcwcUQ1ZGthanVrNTNQeXpKNDJVZ2JnNzZpNzJ6aVZNbVNrOXNuWmdYZlRSeVJTRFJ4cHYxM0pSTmlsMmZTNjBfbjJxRl81TXB3WDJKN0hJOFNEbTBGOTJ0UHVQa3lBZW9hMVQ?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Sees Grain Transportation Demand Climb
- Summary: CP expects increased grain transport demand, boosting freight volumes.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPUVFKdkxxaFpmV0hoR2QydGk1VG8xazQxZDM0cTZWb2JmY2xleUpGenBDM2lsakhWYnNWa1VlT1l0TUhwZnFYc2RrUlFLQlVSdVVSUjkxeHpFS1k3b3BZTFlSeW8zclM3WWpaak9jRExfYU9YS1BwVkhTUVJEeklsc3NpbUJEVkQwNU1WOFdWaVg3N0ZCRGVoM3VyUW1FTHNvczV1T1JqQWY1X2Z6dEJ0MnNGUVB1OHFGV05B?oc=5>

### How Is CPKC's (TSX:CP) Unique Network Supporting Its Rising Dividend?
- Summary: CPKC's unique network may underpin its increasing dividend, signaling financial strength.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOMktuMno3QlczVnFWdU9ObTJRRDZEbk4tOUhrS1NvS1dSV0xNZ1ZDUElvNFRTVDRXN1l6andBaUxwYkZEZVhRRUc3ZjlwZTRramNydU1PLS1fVUVQQWE0ZnB0d1JiZkNtX2YxTVdfRHN5X3hCbUNqUkFQRTNNcHB5aE1ranM3WXROb282bUs2akFuLVhpWEdIdW9oV2xIcWVCUnNxbVBsQQ?oc=5>

### CPKC reaches 25 tentative collective bargaining agreements in the U.S.
- Summary: CPKC secures 25 tentative labor agreements in the U.S., strengthening workforce stability.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNUm5BUUlZVlZFb0dUYWZzT1g5VWJ1eVB2WEFnUG5RYzQxby1PTW1XVmhYTEJ2dlJsWks2V0FVWktLUHlzSTh3Sm91NjJSOEMwYWVNSTFpQlJ0WDhtR1E1NUNfZ1pHZnFKd3BPMzJnSk1qTTBRLXpLVElHc3dyUkRVSFFRZ0pNd0Z1cVE?oc=5>

### Record Grain, Rising Earnings: Where Could Canadian Pacific Kansas City (TSX:CP) Go According to Analysts in the S&P/TSX 60?
- Summary: Analysts project growth for CPKC amid record grain and earnings, suggesting upward trajectory.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNUm1pcFNxVWlRclNkMFhLaTE2RjNzUXlOUmlKQkJCUlNtX0JEZDlYaVFqeXBjTFFzU3M4NFdCTkdXQjhZNFpnaldHYXphQ21OUWFUUnQ3OFJYYnNpV0JGY2JFNnRRZndGZFJBZFFtdTdEOERPSl9UU3YyR2VvVTRiRmZEUGZkSmNzRGVSbzJHTk9XS0tCaWcyaDF0a0FPUmRxVGlrLWtWUFo1M3ZQcUhRa21TZ21STVBGcHo3b2NLOFNzSlRmdmptLUltVm9DcUhhbzRVakxPMmdaVUtMbE5LZ2Nn?oc=5>

### One grain facility won CPKC’s safety-and-efficiency award for a second year running.
- Summary: CPKC grain facility receives consecutive safety-and-efficiency award, highlighting operational excellence.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQekdYdGhGRGdITlUtLW5GdXhJRlFSNHVuRzctblRtWFB5dmJuMjlEUlROUGZyZlBESENEaHRJRTdKZkRiT0xyemo3MVp6M09mUUE2NkVsWlRSRGI2eFdCcU9ncElvMEJqOUZ0WkVLYjUxYWk3RHA3VjJELWZfTEpTbTMyMENyaU9tNV9jTXpZTXFGLTZVZEhvM3Y1eVlielVXRlE?oc=5>

## HEADWINDS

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

### About 1,400 railroad workers could get higher wages and better benefits under tentative CPKC agreements.
- Summary: CPKC negotiating higher wages and benefits for 1,400 workers under tentative agreements.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPZDVXaE1fSTRNbHpkakktVkprUjBnclVXZmxRT1YyZU1lU3FROUdRXzlfVndDQVRwSXhsMkNKMDMxbXR2ZEFOUWxoQ1g4ZnMyLTlSdlF1UkZ3aDYtYjQ1TUJQZmZoSGpkc1I3alA0QjdCYml0eU1xd3hFYkdGdnFBV2hLVFJYaS1INWlLanNNOGZPNzdpUkZyTWU4WTVtNEJrOGpqYklnNTFWYmhWZmZiNmI5NXk2RlFCUFBTdQ?oc=5>

### Canadian Pacific Kansas City reaches 25 tentative collective bargaining pacts
- Summary: CPKC reached 25 tentative collective bargaining pacts, improving labor negotiations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQdGhlVTZBWnUwQ3B6VDNSa3l3OWloNGNZNjJsaEFBcHBWUGFnd3p2LUNSZkxFZDFlcXlaaHlkYkpOblNkMEpxVlRZZFJpQmZMaEVUY1NyRUdSY2phQUJqRG9OWjJHNmVXdWpObnlFOFZUcEhwVUhsWWhtMzJEMEZKUy1JeGhLZG4wMWJ6LXM3Q292dC1GcHRKd0RjaVpuU21rTWhrVURiS1pfZ0lESVlZT1VKd1JwVHN1MWRhdlNvVWxwQzREcmc?oc=5>

### Form 8K CANADIAN PACIFIC KANSAS CITY LTD/CN For: 3 December By Investing.com
- Summary: CP.TO filed a Form 8-K on December 3, 2023, disclosing regulatory information.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNZXptQVFTcHRsUXcwOG1HUUpycXFxSWtzLUVRNk9aMG5hSkFxbGQ5am9USkl3M3UwX3RIdmYwb2hVYU8zUG44a2NMaW0taDBocEsyYlRTQ2FkeURhNXlMTzRMVWtNYmdQRTFVWUZLUUttVHIwTVdBZzcweVNaOFNMeUZTR3kzdEVOc19OZFc3WWY3cTFEWExZUUdiR1lZR2I4Sk43ZWN6Y1piMTl0TExSeUZiTWJkMW5BMmc?oc=5>

### Canadian Pacific Kansas City Reaches 25 Tentative Labor Agreements in The US
- Summary: CP.TO reached 25 tentative labor agreements in the U.S., potentially stabilizing workforce relations.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxNX0Q1ZzNCMndqUnluWkV0eHpUQzlZcDNlY3ZpcmxNM2tCOUI4X0lpRk5ObzBMTXpuME51M0NIZDMyVlBDV2NEcGJnS1gtV05Xck1mQWdMSUZPazRsbmVON2dxalBXTVU2RTlzVWszdmdNYmhTZDdIcTRudk1YNk9nSHFaNXo4V2pUNlVfemRQY01YaDBLR1NxTV9wc24yRUhXa0Q3SURzcmptd3NmVzhSaVdDVjB3MER6U3N6UHp3d1lSY1dyMkZKMA?oc=5>

### Canadian Pacific Kansas City stock outlook: Sellers remain in control below resistance
- Summary: Analysts note sellers dominate CP.TO shares, keeping price below resistance levels.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNdWVZXzBjQ00zOVc2LW5QQy1xcWhEakJNenpIMURGUm5nYVlQa3hiaVlkbGpGd01XTEd0UVk0OERlUk5maXZWOGlTM0s5c0pHUmNxVTRWNXIyR1R4ckV3bWJoRGF6cVhnNm8wOHRQS1Bjbnh2M1BxOVZFM3h2S1ZhQl9BM2p2d2E3UEE?oc=5>

### Jefferies downgrades Canadian Pacific Kansas City stock rating to Hold on valuation
- Summary: Jefferies downgraded CP.TO to Hold, citing valuation concerns.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxOcWhUMFJUZDZ1ZEFNNWo2WThoQk9YTVJfSTlIX0Rrc2oxY1duVENlQU84OWwtaHFiLTdhZldoa0pGZ1N3cDFXemlwSWQ5OEE3OUhDT2c2aGV2S3NaZDZOb1BZX0VCWnZnbVB2TlMyX2QwdG9ibE1IQ05wNTJVMjhrbmczVXlIaFVhenBKYVFzcmdhSm9fNGIwdExScVYzNjdOZlFJcnRSTktNWHJ2c1RFR1lkTFFCTjVGUUo0RUhqeFFpaHg0d1ptTTB0MF9mVXFCT0xuam5pU3hTZGZm?oc=5>

### Is Canadian Pacific Kansas City (TSX:CP) Fully Priced Following Its Grain Network Awards?
- Summary: Questioning if CP.TO’s grain network awards fully reflect in current pricing.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxObEtERWZmVTNEX0JrTXBaLTdqMU1XbGJHejhDNjJqd1p4XzlYQi1GS0hCQl94aUczM2kwTUVlNTBIdW52RGU1WVhwdm1PbFVRcVI1d0tLNnZnYi1HUnpMQVFsdW56aXhITDQwOTFZUUZIWV83QldNNThKZTAwQk4tY25oNzZhNUU1U1hKTENwLTRLZzRVSmlpb0hsZzYxUQ?oc=5>

## RISKS

### CPKC Reaches 25 Tentative U.S. Union Deals, Covering About 1,570 Workers
- Summary: CPKC has reached 25 tentative U.S. union agreements covering roughly 1,570 workers.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPckdZTnhLVEZqVVZLeUZXMXg2QjAzS0M2aHE4UVdaT3FQZ2d5Y3NRWGZoZDl5LXFTX1IwYUFrMTZTV1VmaG5DanVLZnRwZl9wZ0Q0S1lvdEdDdENJQ1puaVExQWtIWFlXblVaUjE4dlF4ZzhJeVY3UERTX1lHcERGaDFwZjNBOG80cG1QQVNLdUh2QQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **30.57** | **2.52** | **16.76** | **15.20** | **115,212,001,280.00 CAD** | **31.91** |
| CNR.TO | 22.58 | 4.90 | 13.89 | 14.60 | 107,388,280,832.00 CAD | 35.25 |
| UNP | 22.93 | 7.91 | 15.22 | 15.30 | 174,145,077,248.00 USD | 29.08 |
| NSC | 27.64 | 4.43 | 15.47 | 13.60 | 74,071,842,816.00 USD | 15.83 |

Peers fetched as_of: 2026-12-09; CP.TO reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPVVpjMkowVXIxY1VuZkY4VExBT04xNGRFWVFXX25GX2Y5d0VMLXZacWw1RVNNVGFhQnE1UFNSSUZsM2dYYk5XNWhFU0RvWTQ3Uzl0aE1FdDJnd01UakcwcUQ1ZGthanVrNTNQeXpKNDJVZ2JnNzZpNzJ6aVZNbVNrOXNuWmdYZlRSeVJTRFJ4cHYxM0pSTmlsMmZTNjBfbjJxRl81TXB3WDJKN0hJOFNEbTBGOTJ0UHVQa3lBZW9hMVQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPUVFKdkxxaFpmV0hoR2QydGk1VG8xazQxZDM0cTZWb2JmY2xleUpGenBDM2lsakhWYnNWa1VlT1l0TUhwZnFYc2RrUlFLQlVSdVVSUjkxeHpFS1k3b3BZTFlSeW8zclM3WWpaak9jRExfYU9YS1BwVkhTUVJEeklsc3NpbUJEVkQwNU1WOFdWaVg3N0ZCRGVoM3VyUW1FTHNvczV1T1JqQWY1X2Z6dEJ0MnNGUVB1OHFGV05B?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOMktuMno3QlczVnFWdU9ObTJRRDZEbk4tOUhrS1NvS1dSV0xNZ1ZDUElvNFRTVDRXN1l6andBaUxwYkZEZVhRRUc3ZjlwZTRramNydU1PLS1fVUVQQWE0ZnB0d1JiZkNtX2YxTVdfRHN5X3hCbUNqUkFQRTNNcHB5aE1ranM3WXROb282bUs2akFuLVhpWEdIdW9oV2xIcWVCUnNxbVBsQQ?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNUm5BUUlZVlZFb0dUYWZzT1g5VWJ1eVB2WEFnUG5RYzQxby1PTW1XVmhYTEJ2dlJsWks2V0FVWktLUHlzSTh3Sm91NjJSOEMwYWVNSTFpQlJ0WDhtR1E1NUNfZ1pHZnFKd3BPMzJnSk1qTTBRLXpLVElHc3dyUkRVSFFRZ0pNd0Z1cVE?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNUm1pcFNxVWlRclNkMFhLaTE2RjNzUXlOUmlKQkJCUlNtX0JEZDlYaVFqeXBjTFFzU3M4NFdCTkdXQjhZNFpnaldHYXphQ21OUWFUUnQ3OFJYYnNpV0JGY2JFNnRRZndGZFJBZFFtdTdEOERPSl9UU3YyR2VvVTRiRmZEUGZkSmNzRGVSbzJHTk9XS0tCaWcyaDF0a0FPUmRxVGlrLWtWUFo1M3ZQcUhRa21TZ21STVBGcHo3b2NLOFNzSlRmdmptLUltVm9DcUhhbzRVakxPMmdaVUtMbE5LZ2Nn?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQekdYdGhGRGdITlUtLW5GdXhJRlFSNHVuRzctblRtWFB5dmJuMjlEUlROUGZyZlBESENEaHRJRTdKZkRiT0xyemo3MVp6M09mUUE2NkVsWlRSRGI2eFdCcU9ncElvMEJqOUZ0WkVLYjUxYWk3RHA3VjJELWZfTEpTbTMyMENyaU9tNV9jTXpZTXFGLTZVZEhvM3Y1eVlielVXRlE?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPQlNWenNpdW5USGd4enJ0c2tMdkZDN29QdFBTTUo3UTRVM2g1MGIzSFU1dVF4OERvYkdEUFR6NVVrblAyVTY3bGh2RjExemtaRzZPRy1malRUT20yenVsVW44UVRQb0wxMklQMjJ4U1JpWGhtMF8tM3lQZHFhdjRLTkktNWZDcXRPMGhpaUpCNA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNVDJHZFdDaXZjd3ZlekVMR1h1UG4zdnJXMDRGU3UwNy0yb1pqQzh5X2Y2QlIta1dpUUtjOEpFLUFQbHlqcXZ2MUNHcng3Rjg4OWdlNlRSbUUyWUR5TDd6YjE4bE8ydV9NUTgwV0g5X2pKTS1VTDExM0U5cERELWdMd0NWOGZjODVJbEp5UHhIb3NoVXFB?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxOMzAxenFCRkFVNE50VVAtMWxqbG9NdVlnb2NYSXpPT3FyczNrQjJIa2dwWjRmd0dFMXpDZ1V1aWtoU2dud2JDNWd0eGVCQ1dKNDh4bG9pdGxEUlJBb1RnT2tRX3RQYjNNc244NHhTR2lnZHpDWlNoSUhORnpsc0dabl9WLTVvSmFBU19Cd0tTX0h5RzBGSGlKQjBudkRGTGlOWWtDNnFUUFNqZnkxS0NyOWZDaUUxWC00LUdwNWxmS3pWVThHbFF4LTIwRFF3amtEQzB0TXRQVG5qbEFlV1d3?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxNVFZtNGtnbjVEYXkyN0FiVzdPX1pQZVdVRjFlRnNOZUgxdS14RGxROTBjOGlSMEdyN2RkMzk5U010R2gwNHFraW50eFIwT05XTmVadU9UVkNaQXVuQl94ZXEwYXRPTC1xUlZ3R0RWSUxPMWlrTTJER1NxRk1fdkU0WmwzV25jeUFNcHk2cUV4VTFsNkhuUnNLV0RyY3ZjSWVRSk5sT3k2VGtXTk9vV1Y5eXhRakFFV1g2V0FzX2U1eE5ETFN3dnY0djhB?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPZDVXaE1fSTRNbHpkakktVkprUjBnclVXZmxRT1YyZU1lU3FROUdRXzlfVndDQVRwSXhsMkNKMDMxbXR2ZEFOUWxoQ1g4ZnMyLTlSdlF1UkZ3aDYtYjQ1TUJQZmZoSGpkc1I3alA0QjdCYml0eU1xd3hFYkdGdnFBV2hLVFJYaS1INWlLanNNOGZPNzdpUkZyTWU4WTVtNEJrOGpqYklnNTFWYmhWZmZiNmI5NXk2RlFCUFBTdQ?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQdGhlVTZBWnUwQ3B6VDNSa3l3OWloNGNZNjJsaEFBcHBWUGFnd3p2LUNSZkxFZDFlcXlaaHlkYkpOblNkMEpxVlRZZFJpQmZMaEVUY1NyRUdSY2phQUJqRG9OWjJHNmVXdWpObnlFOFZUcEhwVUhsWWhtMzJEMEZKUy1JeGhLZG4wMWJ6LXM3Q292dC1GcHRKd0RjaVpuU21rTWhrVURiS1pfZ0lESVlZT1VKd1JwVHN1MWRhdlNvVWxwQzREcmc?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNZXptQVFTcHRsUXcwOG1HUUpycXFxSWtzLUVRNk9aMG5hSkFxbGQ5am9USkl3M3UwX3RIdmYwb2hVYU8zUG44a2NMaW0taDBocEsyYlRTQ2FkeURhNXlMTzRMVWtNYmdQRTFVWUZLUUttVHIwTVdBZzcweVNaOFNMeUZTR3kzdEVOc19OZFc3WWY3cTFEWExZUUdiR1lZR2I4Sk43ZWN6Y1piMTl0TExSeUZiTWJkMW5BMmc?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxNX0Q1ZzNCMndqUnluWkV0eHpUQzlZcDNlY3ZpcmxNM2tCOUI4X0lpRk5ObzBMTXpuME51M0NIZDMyVlBDV2NEcGJnS1gtV05Xck1mQWdMSUZPazRsbmVON2dxalBXTVU2RTlzVWszdmdNYmhTZDdIcTRudk1YNk9nSHFaNXo4V2pUNlVfemRQY01YaDBLR1NxTV9wc24yRUhXa0Q3SURzcmptd3NmVzhSaVdDVjB3MER6U3N6UHp3d1lSY1dyMkZKMA?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNdWVZXzBjQ00zOVc2LW5QQy1xcWhEakJNenpIMURGUm5nYVlQa3hiaVlkbGpGd01XTEd0UVk0OERlUk5maXZWOGlTM0s5c0pHUmNxVTRWNXIyR1R4ckV3bWJoRGF6cVhnNm8wOHRQS1Bjbnh2M1BxOVZFM3h2S1ZhQl9BM2p2d2E3UEE?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxOcWhUMFJUZDZ1ZEFNNWo2WThoQk9YTVJfSTlIX0Rrc2oxY1duVENlQU84OWwtaHFiLTdhZldoa0pGZ1N3cDFXemlwSWQ5OEE3OUhDT2c2aGV2S3NaZDZOb1BZX0VCWnZnbVB2TlMyX2QwdG9ibE1IQ05wNTJVMjhrbmczVXlIaFVhenBKYVFzcmdhSm9fNGIwdExScVYzNjdOZlFJcnRSTktNWHJ2c1RFR1lkTFFCTjVGUUo0RUhqeFFpaHg0d1ptTTB0MF9mVXFCT0xuam5pU3hTZGZm?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxObEtERWZmVTNEX0JrTXBaLTdqMU1XbGJHejhDNjJqd1p4XzlYQi1GS0hCQl94aUczM2kwTUVlNTBIdW52RGU1WVhwdm1PbFVRcVI1d0tLNnZnYi1HUnpMQVFsdW56aXhITDQwOTFZUUZIWV83QldNNThKZTAwQk4tY25oNzZhNUU1U1hKTENwLTRLZzRVSmlpb0hsZzYxUQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPckdZTnhLVEZqVVZLeUZXMXg2QjAzS0M2aHE4UVdaT3FQZ2d5Y3NRWGZoZDl5LXFTX1IwYUFrMTZTV1VmaG5DanVLZnRwZl9wZ0Q0S1lvdEdDdENJQ1puaVExQWtIWFlXblVaUjE4dlF4ZzhJeVY3UERTX1lHcERGaDFwZjNBOG80cG1QQVNLdUh2QQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
