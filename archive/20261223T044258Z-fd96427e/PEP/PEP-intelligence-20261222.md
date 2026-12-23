# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:50:01.510960+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 1, 'ai': 17, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **10**; {'directional_claim_without_event_type': 4, 'low_uncalibrated_model_confidence': 6}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 15 named publishers; 1 exact duplicates; 22 HTTPS source links; largest publisher share 13.64%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 136.8300 |
| Return 1D (%) | -1.8225 |
| Return 1W (%) | -1.4264 |
| Return 1M (%) | -1.5959 |
| Return YTD (%) | -0.7058 |
| Return 1Y (%) | -3.8155 |
| Annualized volatility (%) | 22.3524 |
| Beta vs SPY | -0.1291 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | -0.0305 |
| Downside deviation (rf=0, %) | 15.0923 |
| Sortino (rf=0) | -0.0452 |
| Historical VaR 95% (1D, %) | 2.2257 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.0916 |
| Tracking error vs SPY (%) | 28.5628 |
| P/E (trailing) | 17.21 |
| P/B | 8.52 |
| EV/EBITDA | 12.03 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.27 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.77 |
| MA50 | 136.9263 |
| Close vs MA50 (%) | -0.0703 |
| MA200 | 139.6856 |
| Close vs MA200 (%) | -2.0443 |
| RSI (14, Wilder) | 47.9577 |
| MACD (12,26) | -0.2711 |
| MACD signal (9) | -0.0847 |
| MACD histogram | -0.1864 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 136.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.8225 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.4264 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.5959 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.7058 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.8155 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3524 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 15.0923 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0452 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2257 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0916 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.5628 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1291 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0305 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.2729 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.7675 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.2077 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.9577 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1864 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.0703 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.0443 -> Slightly below the moving-average trend level.

## TAILWINDS

### Coke Is Crushing Pepsi in 2026. Which Stock Should You Own in 2027?
- Summary: Comparison of Coke and PEP performance in 2026, advising investors on 2027 holdings.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNc2d4OXZKc1A3Smhtb0JZNWdHcTZ3UWRrRWpoQlB1Sjl5SEU2enRVVEZiNGVfdFhsTy1BVlNEdkhMNHB5SFhublA0eFFTc0JjYVh1NFdsZ1FfNFg5YVlHaWktVTFLN2ZyNFBCM0k0aEtrU2RRQnlrcEZVYTcyVFpwQUFjd1BoZjJrcU5ILTRpdnJjaVBzOW5NRGtVcXVwSkVsVTFqVkpyQUt3cmY2M1E?oc=5>

### Coca-Cola or PepsiCo? Here's What $10,000 Invested in Each Could Be Worth by December 2027.
- Summary: Projected returns for $10,000 invested in PEP versus Coke through Dec 2027, highlighting potential upside.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPNXp3UElRRWoyeFNvUEEyV3JzZUpwbGloWElIdlBlcmQ5QXNPX205TUc1ZllVcFVMYThTNjFnRzdOanZnaEVwSk5xZWVxY0tjRWpnVm1oVHhxQWJvTWNuczZEZ3Y0NE54YURhQ0djeFliUzZYRzZvYmh2YU01eFJkSDF6QVNfRXAtYllRUjdvWVdlU0o2c01JS1d5a3V4ZDN1WlR6dWpTSUhnb25SV193Z0c5NGY5VmRsRmNPRjZiSzRLUmd0SUJPb2gzV09QZEU?oc=5>

### PepsiCo (PEP) Stock Could Trade At A Discount On Its 7% Slide
- Summary: Analysts suggest PEP may trade at a discount following a 7% decline, indicating potential undervaluation.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQakZtc1p4bkwyWGJ3STJHZkVBMENjdmp1bzg0Y0ZPWC0wTHlndnk0SXBwdDlic1lsLU9sRkh6UUlRbVphVldwNlFWLW9RZzUyc0NDRUM3Vmw3Q19wckQxRGdmU2tTQ1ZDeXpndFk1VG9HT29BeUVBV1ROcm43Zzhwd1RONGdOeXE4STFsM2hSWndRM0N6dXVwSnhB?oc=5>

### Is PepsiCo (PEP) Fairly Valued On Elliott Pressure And CEO Change Talk?
- Summary: Examines PEP valuation amid Elliott Investment Group pressure and CEO transition rumors.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxOWl9yR3FXR1pSNTc5SkZsWS1OUDRDUlFCTEVvVFdGMXhNQ2VpZm1rYV9na3pKRllqWk9XQ1ExNHFWZWF1d0dOeWRheFBZcDlRQXNJeGVpMm4wUG9lQ2c0OU5MWEM4Wk9oN1VmaDYwYWg5NnZzQnYtRFNEMjdjbGFoU3l4bUY0WlZDYl9MenN1bWpiSlhuSFpSMFVrVTg2eVdQNWV0UWx3LXotY2xacVZ3MzBuVVYySVRUWFBVM2lqcVVXNm40NVdoaThYYTVibk5XU3BGONIB2gFBVV95cUxQVy1YUXc2cUd0UVBSeDVqV19LZm0xVHhzVW5WQV96VkZDQ3hEaXBlX3d2S0dUeEdjczJpcU5DVWtGU2lLY01RTnU1ZWdTUVhIcUVPVFB0RXJLZWNPQ3E2V1RRdm5jT3R1ZjVNamt4dnRGd1VoUjZ1YnpNQkNhaWRueE1wZ1pCc0FWR0Z1aDlZLUJickM0RTE4eE1sZHl5akU5ODB3Ql9wbDZRM0NfcDFuZkozS25tRFJha19WdHZwUHRMcl9Fb3RQQVlYV2ZhbHdKdTA1X21NaHFBZw?oc=5>

### Elliott Is Turning Up the Pressure on PepsiCo. Should You Buy PEP Stock Now?
- Summary: Analyst Elliott urges investors to consider buying PepsiCo stock amid rising pressure.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQaDFCUWZHVjVURHVvMF9iMFdiQUtIb2xQTGdkZXhVRWp6aWs1ZzgwN2Z3QmYtenVYYWE0YVZ4QVhxdGU1blJabTZrOE5KNlY2WlBPSFBsUUpkQS1nLWJkcGxwZTVTRFN3eWoyZ2lUYnE3VVMzTWxERnVsWXJlNExSdXhPdXk3QTd5S3oxV3IzTDh1MW9JYkx1VnJ4bUNud1lYc0lkeEtrWmk1T2w5SW9MZUlnSnNnS3V4aUE?oc=5>

### Better Buy in 2027: Coca-Cola (KO) or PepsiCo (PEP)?
- Summary: Comparison of PepsiCo and Coca-Cola for 2027 investment decisions.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOemxvb3J1RDVnT0pxN2lMcklESWRoNkZIN091M2FOYzB5alN0WHUxdWhITlpRVVVSMkJnOW9ZNHNkdXdZQmRDQ0NVNnEtenVLdFVjTGVuR1c4N0xoMWZISWEya25OQS1LRUNhbHAyLUhSenB4Rm1ydk84SW9tQzBEZ003Zk1kcV8wUWdSR3JVM2ZhdFU?oc=5>

### PepsiCo Vs. Coca-Cola: Buy The Coke Hiding Inside Pepsi (NASDAQ:PEP)
- Summary: Analysis of PepsiCo’s hidden Coca-Cola-like value for investors.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPTVVOYVBHTEFfNWI5bkVLS0dyNlZSeUtQdTE4cjl3Uy1OeGZOOG5zWnRsVHVPeEFlV1hJQ0dvUlpWVVRNZ0ZoZDFpLUhEWnJ3ci1fMWZDbDBla2pLVzdEOThWemxSd192cDRfV3FwVnlmMWM4bmFQNklPZ3VoV2p6Nnk1ZTdHVzcyUW92U0RpM0VROVRfVXJkWktR?oc=5>

### PepsiCo, Inc. Market Cap – NASDAQ:PEP
- Summary: Report on PepsiCo’s current market capitalization.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTE5OTTZKUjJMTXp5YzFaTy1paEhGZ2FVdE5DWmJ3RV9OWHVLRFU5bVNDaXBrUUJ6WHd6dEdtTG5oRnZuMU5WTjduYXhnLUIwQ1dIdVJmdTM2d1JTcDVlZDlHdTA1Y1FKSDd6WXdmNC04S2stUkV6SEF2bA?oc=5>

### PepsiCo Stock: 3 Things to Know Before You Buy in 2027
- Summary: Key considerations for buying PepsiCo stock in 2027.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE41a3NPN21wREZYSXJYSmt5VVYta3hzYkpMbFZYaDJoZldVVFdEMU9Jcm0wUFhYRmlBNTk1U0szZFM5OFJtOWYtY1ROSGcwVUs3YzBvV21lbzk0UlBxTUlSb05sZlppbFlmUDZhQ1JOMVdmTDdEVmdYeDQwRVo?oc=5>

## HEADWINDS

### Activist investor Elliott ramps up pressure on PepsiCo, WSJ reports
- Summary: Elliott’s increased pressure may lead to management changes or shareholder disputes.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQcTlUcjRJSENWa3JqcnJyS1dacUpnRFdRQS0wYXZUQlA1VUVmRlFabGlQMXFaZ21uMkl3a3lSX2Z4NFI0T2xZdEtSSmVIQVhmbUNOR3RqX2s3cnJmSks1NDZlOEFIZnlaR3MxeWZQOGRmYk9tRXltSUFWVGVER3hySV9UWVB2N2ZDOHExVU1mUUpMbVNjbHJDLUUtMFZILV80Nld1akxmMVhZTVFZR2s0NEgtMUJmZGNMbzlWeUdycmJKZw?oc=5>

## CATALYSTS

### PepsiCo or Spire: The One Dividend Stock I’d Hold for the Next 20 Years
- Summary: PepsiCo or Spire: The One Dividend Stock I’d Hold for the Next 20 Years
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNb2hyb2pxQS1kS3JRbFhZY1VSbktDMnZITUxwSnNXakNQRGo0TU4xd0hsVkJWQjVDVDBvVlVSZGFtR3NnY3dTdVoxSHE5RWJoejdEbFh4dUcwVm52WmdmdmVlMURnVWZBSmFDYlVMbFV2SUxRdWx0ZVd3TjdpVllVaURHQ190Y2RlbjRHN1FVWGNjTWZlTl9uT19zODZOQQ?oc=5>

### What Will Decide PepsiCo Stock Before Spring
- Summary: Analysts discuss factors influencing PepsiCo’s stock performance ahead of spring, focusing on earnings outlook and market conditions.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOWEtLQTh3cEtka3RlT2pYTEFOZmx4anlnbm9IeTlhNlZrZ21TZXdwMXduNVEwSGV0NVBVa0MzZ2pJS21WbEVqbmlCYi13dXFjSmlNLTh2X0VNSUpCTlprNzdENFNJUFZpM2JiNEtUQ0dtVnBramt4TlNXSXQyY3YxR0pyU1BXOGlNb0VRdmw5YmpYaU9vcjFHdEMxREpQQ3BnTk0wY25Waw?oc=5>

### Activist Elliott increasing pressure on PepsiCo - WSJ (PEP)
- Summary: Elliott Management intensifies its campaign against PepsiCo, seeking changes in governance and strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPMGxHLXRpbVlKaHZyVllJeWxJR0J4eWItSk9Yek9TTk5Cek8zT0xHRTgwcEF3Wjh4RjdOZkpFVXc3UVdWTjItMTBMSks0d3NsSkxpaVlJdUppNy1Hdk4zcmhnWlFvdUlRRElLU1RjQ0g5V1l3aHFvenNZeTFuWWRWYV9RUzFfZWR1U1dUeEZsRnYtOVE?oc=5>

### PepsiCo (PEP) Stock May Trade Below Fair Value After CEO Review
- Summary: Post-CEO review, analysts predict PepsiCo shares could trade below fair value due to perceived undervaluation.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxONzVfYnNtVkQ5UlctNWttVDFOZDFTdFVFN3JyN0YycWhQclVacHFfaHNlLWI1c1VTdUhQZDJmd0sxb3lTWjNFOFV5TFduX3ZteWltU1R6M096a0c1VmdZcnpzTUc3akJRVXk3a0pDZlFheXdhOGxPUU5TOFNHNkUwUjZ0RFdGZF8tWEVzdEJiRS1JNkxrQnBET1B1eGpZZ2pYOTlEN19VZEk4Wk9IY2hiNHVVcUFmb3Jxak8tUnZlYnUzUzBpVS1hSmxHaTgyeFd4enllUNIB2gFBVV95cUxPMVZQUVNnWEV0RzRaZU04RmVkem9PcVk0bVdxeWlZR3NtT3BrWXBSWl85Rjk5SFl3cm5Bazc0bEExX3hwNGFobUR1UDhFellsb0lNMVRYZnl0cHRKenA1LThQNDY3RDJJbzVUNnRXUks3U0hfeDJFXzBicTRQandPb1RtNHFrXzE0aUNCblRNUlBnT01ncmNFcm9xb1pQblRBLS1sRDFZcnRtRkd1OXBUQlF5enBORnprdnFpZjhwbWkyWnI1MnFmMkU1WWNRVUtlWGtiQm45R2RnQQ?oc=5>

### PEP Stock: Elliott Escalates PepsiCo Campaign, CEO Review
- Summary: Elliott escalates pressure while a CEO review is underway, signaling potential strategic shifts at PepsiCo.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNVDdlNENUcDRHVHRuUk11S0dBaFNoQnNZcV9walpJSFkzZ3VSVzNYZzZlTXdsdjZOQWR3NkVvdzIwMHg3Z0VWSGpoNm9ZZzF2MlJ3MVppMW1wdm9oMW9GbVVuYUlQQ0xBbW5fNmZrRDRRdmV1OXpOZjdoejZ1OUJCUFVJc0R3NmpKcW9DNi0yMUlXUlA4a0ZTbndR?oc=5>

### A stock slump, an activist, and the CEO’s wife in meetings: PepsiCo’s succession question gets urgent
- Summary: PepsiCo faces urgent succession concerns amid stock slump and activist pressure, prompting leadership discussions.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTy0tMHdOMG1lUFdMcjJHWEFnVmVqNW40TlczbzZ2elVZRVA2MlE0dmdXd3FOYW5TalNIT1ZNdnRWSS1iam5LYnhVN19hTGNsOWZtY0N4VUNJaGd4b3hETTNRSTJ4SzhMeFh6bkhmZjN3cVYzclhlOXJDOXZXNkJ2VFpTOExnSFlpcEhR?oc=5>

### BTIG Research initiated coverage on PepsiCo
- Summary: BTIG Research has started covering PepsiCo, potentially influencing investor perception and valuation.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOVFE0NFpDQUk4VFVWUHJzYW9EWHZBdnRfcC1NNzdneHRneWota1ZvUEg1Zk9BNXBmNC1jMFNTeUZ6T2VPb2haWUFzNmZDWk05aF9mX1hQQ3VXanRsM3JNbzhSNmJnY2xEeDdRZXl4SUdtT1d5QTNHc0plbmtNNmRDMXlhcWtpd3g1TVo5YmczMA?oc=5>

### Will Poppi Acquisition Help PepsiCo Capture the Prebiotic Soda Market?
- Summary: PepsiCo plans to acquire Poppi, a prebiotic soda brand, potentially expanding its health-focused beverage lineup.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPMEcxeGtPODZ0R1ZxTjRqUEFrcS03WE5TNjNqUE5nUmxwU0Q1RUo2TjJpajVEempYYzkxX19ZT0JLRXYyeXhIOEx0MW9MNG93UnpTVmM2eF9fbXN4WlpFRzBFWFpMTGRqUHFSc0pFaWEwdTlsci1iQm5Da1cwY1ItOU5hX0xVM0xTeGk3UTh4eFFpeGhLamZ0bURoWUMzT1RKbS1UMFI4cjBzU3RCc3Y1Rmw1blRwcVBLcTM3c29aTHBUb1k?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.21** | **8.52** | **12.03** | **5.60** | **189,707,206,656.00 USD** | **-3.82** |
| KO | 27.35 | 10.74 | 24.61 | 7.40 | 401,281,449,984.00 USD | 35.75 |
| MNST | 40.11 | 8.86 | 28.04 | 16.70 | 87,148,429,312.00 USD | 14.27 |
| KDP | 29.29 | 1.76 | 15.73 | 70.60 | 46,840,049,664.00 USD | 20.69 |

Peers fetched as_of: 2026-12-22; PEP reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirgFBVV95cUxNc2d4OXZKc1A3Smhtb0JZNWdHcTZ3UWRrRWpoQlB1Sjl5SEU2enRVVEZiNGVfdFhsTy1BVlNEdkhMNHB5SFhublA0eFFTc0JjYVh1NFdsZ1FfNFg5YVlHaWktVTFLN2ZyNFBCM0k0aEtrU2RRQnlrcEZVYTcyVFpwQUFjd1BoZjJrcU5ILTRpdnJjaVBzOW5NRGtVcXVwSkVsVTFqVkpyQUt3cmY2M1E?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPNXp3UElRRWoyeFNvUEEyV3JzZUpwbGloWElIdlBlcmQ5QXNPX205TUc1ZllVcFVMYThTNjFnRzdOanZnaEVwSk5xZWVxY0tjRWpnVm1oVHhxQWJvTWNuczZEZ3Y0NE54YURhQ0djeFliUzZYRzZvYmh2YU01eFJkSDF6QVNfRXAtYllRUjdvWVdlU0o2c01JS1d5a3V4ZDN1WlR6dWpTSUhnb25SV193Z0c5NGY5VmRsRmNPRjZiSzRLUmd0SUJPb2gzV09QZEU?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQakZtc1p4bkwyWGJ3STJHZkVBMENjdmp1bzg0Y0ZPWC0wTHlndnk0SXBwdDlic1lsLU9sRkh6UUlRbVphVldwNlFWLW9RZzUyc0NDRUM3Vmw3Q19wckQxRGdmU2tTQ1ZDeXpndFk1VG9HT29BeUVBV1ROcm43Zzhwd1RONGdOeXE4STFsM2hSWndRM0N6dXVwSnhB?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxOWl9yR3FXR1pSNTc5SkZsWS1OUDRDUlFCTEVvVFdGMXhNQ2VpZm1rYV9na3pKRllqWk9XQ1ExNHFWZWF1d0dOeWRheFBZcDlRQXNJeGVpMm4wUG9lQ2c0OU5MWEM4Wk9oN1VmaDYwYWg5NnZzQnYtRFNEMjdjbGFoU3l4bUY0WlZDYl9MenN1bWpiSlhuSFpSMFVrVTg2eVdQNWV0UWx3LXotY2xacVZ3MzBuVVYySVRUWFBVM2lqcVVXNm40NVdoaThYYTVibk5XU3BGONIB2gFBVV95cUxQVy1YUXc2cUd0UVBSeDVqV19LZm0xVHhzVW5WQV96VkZDQ3hEaXBlX3d2S0dUeEdjczJpcU5DVWtGU2lLY01RTnU1ZWdTUVhIcUVPVFB0RXJLZWNPQ3E2V1RRdm5jT3R1ZjVNamt4dnRGd1VoUjZ1YnpNQkNhaWRueE1wZ1pCc0FWR0Z1aDlZLUJickM0RTE4eE1sZHl5akU5ODB3Ql9wbDZRM0NfcDFuZkozS25tRFJha19WdHZwUHRMcl9Fb3RQQVlYV2ZhbHdKdTA1X21NaHFBZw?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQaDFCUWZHVjVURHVvMF9iMFdiQUtIb2xQTGdkZXhVRWp6aWs1ZzgwN2Z3QmYtenVYYWE0YVZ4QVhxdGU1blJabTZrOE5KNlY2WlBPSFBsUUpkQS1nLWJkcGxwZTVTRFN3eWoyZ2lUYnE3VVMzTWxERnVsWXJlNExSdXhPdXk3QTd5S3oxV3IzTDh1MW9JYkx1VnJ4bUNud1lYc0lkeEtrWmk1T2w5SW9MZUlnSnNnS3V4aUE?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOemxvb3J1RDVnT0pxN2lMcklESWRoNkZIN091M2FOYzB5alN0WHUxdWhITlpRVVVSMkJnOW9ZNHNkdXdZQmRDQ0NVNnEtenVLdFVjTGVuR1c4N0xoMWZISWEya25OQS1LRUNhbHAyLUhSenB4Rm1ydk84SW9tQzBEZ003Zk1kcV8wUWdSR3JVM2ZhdFU?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPTVVOYVBHTEFfNWI5bkVLS0dyNlZSeUtQdTE4cjl3Uy1OeGZOOG5zWnRsVHVPeEFlV1hJQ0dvUlpWVVRNZ0ZoZDFpLUhEWnJ3ci1fMWZDbDBla2pLVzdEOThWemxSd192cDRfV3FwVnlmMWM4bmFQNklPZ3VoV2p6Nnk1ZTdHVzcyUW92U0RpM0VROVRfVXJkWktR?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTE5OTTZKUjJMTXp5YzFaTy1paEhGZ2FVdE5DWmJ3RV9OWHVLRFU5bVNDaXBrUUJ6WHd6dEdtTG5oRnZuMU5WTjduYXhnLUIwQ1dIdVJmdTM2d1JTcDVlZDlHdTA1Y1FKSDd6WXdmNC04S2stUkV6SEF2bA?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE41a3NPN21wREZYSXJYSmt5VVYta3hzYkpMbFZYaDJoZldVVFdEMU9Jcm0wUFhYRmlBNTk1U0szZFM5OFJtOWYtY1ROSGcwVUs3YzBvV21lbzk0UlBxTUlSb05sZlppbFlmUDZhQ1JOMVdmTDdEVmdYeDQwRVo?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPWUFWSjZCaTI0WmJsRkkzbUhUTFQxSEVUdlBDZldqcWlDMUVmdVI0UmpzUTc1eDhGZUdQRlFNQWpoRk1ab2wzczRzaGlrcUpsOVJYaGkzSmlNZ1V2VG5XQWJEbVhMQ2RNUjkxb0lZRVlJRlZReWFBOUQ4M1ZyYnc1SjRiSEw0d2JxTkkwZ2U4YTZWWXlwMlktNWlTMzg?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQcTlUcjRJSENWa3JqcnJyS1dacUpnRFdRQS0wYXZUQlA1VUVmRlFabGlQMXFaZ21uMkl3a3lSX2Z4NFI0T2xZdEtSSmVIQVhmbUNOR3RqX2s3cnJmSks1NDZlOEFIZnlaR3MxeWZQOGRmYk9tRXltSUFWVGVER3hySV9UWVB2N2ZDOHExVU1mUUpMbVNjbHJDLUUtMFZILV80Nld1akxmMVhZTVFZR2s0NEgtMUJmZGNMbzlWeUdycmJKZw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNb2hyb2pxQS1kS3JRbFhZY1VSbktDMnZITUxwSnNXakNQRGo0TU4xd0hsVkJWQjVDVDBvVlVSZGFtR3NnY3dTdVoxSHE5RWJoejdEbFh4dUcwVm52WmdmdmVlMURnVWZBSmFDYlVMbFV2SUxRdWx0ZVd3TjdpVllVaURHQ190Y2RlbjRHN1FVWGNjTWZlTl9uT19zODZOQQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOWEtLQTh3cEtka3RlT2pYTEFOZmx4anlnbm9IeTlhNlZrZ21TZXdwMXduNVEwSGV0NVBVa0MzZ2pJS21WbEVqbmlCYi13dXFjSmlNLTh2X0VNSUpCTlprNzdENFNJUFZpM2JiNEtUQ0dtVnBramt4TlNXSXQyY3YxR0pyU1BXOGlNb0VRdmw5YmpYaU9vcjFHdEMxREpQQ3BnTk0wY25Waw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPMGxHLXRpbVlKaHZyVllJeWxJR0J4eWItSk9Yek9TTk5Cek8zT0xHRTgwcEF3Wjh4RjdOZkpFVXc3UVdWTjItMTBMSks0d3NsSkxpaVlJdUppNy1Hdk4zcmhnWlFvdUlRRElLU1RjQ0g5V1l3aHFvenNZeTFuWWRWYV9RUzFfZWR1U1dUeEZsRnYtOVE?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxONzVfYnNtVkQ5UlctNWttVDFOZDFTdFVFN3JyN0YycWhQclVacHFfaHNlLWI1c1VTdUhQZDJmd0sxb3lTWjNFOFV5TFduX3ZteWltU1R6M096a0c1VmdZcnpzTUc3akJRVXk3a0pDZlFheXdhOGxPUU5TOFNHNkUwUjZ0RFdGZF8tWEVzdEJiRS1JNkxrQnBET1B1eGpZZ2pYOTlEN19VZEk4Wk9IY2hiNHVVcUFmb3Jxak8tUnZlYnUzUzBpVS1hSmxHaTgyeFd4enllUNIB2gFBVV95cUxPMVZQUVNnWEV0RzRaZU04RmVkem9PcVk0bVdxeWlZR3NtT3BrWXBSWl85Rjk5SFl3cm5Bazc0bEExX3hwNGFobUR1UDhFellsb0lNMVRYZnl0cHRKenA1LThQNDY3RDJJbzVUNnRXUks3U0hfeDJFXzBicTRQandPb1RtNHFrXzE0aUNCblRNUlBnT01ncmNFcm9xb1pQblRBLS1sRDFZcnRtRkd1OXBUQlF5enBORnprdnFpZjhwbWkyWnI1MnFmMkU1WWNRVUtlWGtiQm45R2RnQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNVDdlNENUcDRHVHRuUk11S0dBaFNoQnNZcV9walpJSFkzZ3VSVzNYZzZlTXdsdjZOQWR3NkVvdzIwMHg3Z0VWSGpoNm9ZZzF2MlJ3MVppMW1wdm9oMW9GbVVuYUlQQ0xBbW5fNmZrRDRRdmV1OXpOZjdoejZ1OUJCUFVJc0R3NmpKcW9DNi0yMUlXUlA4a0ZTbndR?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTy0tMHdOMG1lUFdMcjJHWEFnVmVqNW40TlczbzZ2elVZRVA2MlE0dmdXd3FOYW5TalNIT1ZNdnRWSS1iam5LYnhVN19hTGNsOWZtY0N4VUNJaGd4b3hETTNRSTJ4SzhMeFh6bkhmZjN3cVYzclhlOXJDOXZXNkJ2VFpTOExnSFlpcEhR?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOVFE0NFpDQUk4VFVWUHJzYW9EWHZBdnRfcC1NNzdneHRneWota1ZvUEg1Zk9BNXBmNC1jMFNTeUZ6T2VPb2haWUFzNmZDWk05aF9mX1hQQ3VXanRsM3JNbzhSNmJnY2xEeDdRZXl4SUdtT1d5QTNHc0plbmtNNmRDMXlhcWtpd3g1TVo5YmczMA?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPMEcxeGtPODZ0R1ZxTjRqUEFrcS03WE5TNjNqUE5nUmxwU0Q1RUo2TjJpajVEempYYzkxX19ZT0JLRXYyeXhIOEx0MW9MNG93UnpTVmM2eF9fbXN4WlpFRzBFWFpMTGRqUHFSc0pFaWEwdTlsci1iQm5Da1cwY1ItOU5hX0xVM0xTeGk3UTh4eFFpeGhLamZ0bURoWUMzT1RKbS1UMFI4cjBzU3RCc3Y1Rmw1blRwcVBLcTM3c29aTHBUb1k?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
