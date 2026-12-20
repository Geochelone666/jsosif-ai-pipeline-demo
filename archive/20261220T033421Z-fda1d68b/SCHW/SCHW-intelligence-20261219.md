# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:43:33.283245+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 1, 'ai': 17, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **20** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 12.0%; oldest publication 2026-12-13

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 92.7800 |
| Return 1D (%) | 0.8917 |
| Return 1W (%) | 2.6782 |
| Return 1M (%) | 0.2377 |
| Return YTD (%) | -5.8875 |
| Return 1Y (%) | -3.2934 |
| Annualized volatility (%) | 26.2922 |
| Beta vs SPY | 0.4317 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | 0.0043 |
| Downside deviation (rf=0, %) | 19.7729 |
| Sortino (rf=0) | 0.0058 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2602 |
| Tracking error vs SPY (%) | 26.9369 |
| P/E (trailing) | 15.73 |
| P/B | 3.54 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 12.00 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 91.8449 |
| Close vs MA50 (%) | 1.0182 |
| MA200 | 95.8000 |
| Close vs MA200 (%) | -3.1524 |
| RSI (14, Wilder) | 52.5647 |
| MACD (12,26) | -0.3772 |
| MACD signal (9) | -0.3925 |
| MACD histogram | 0.0153 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 92.7800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8917 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.6782 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.2377 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.8875 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.2934 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.2922 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.7729 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0058 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2602 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.9369 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4317 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0043 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.0037 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.7254 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.5647 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0153 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.0182 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -3.1524 -> Slightly below the moving-average trend level.

## TAILWINDS

### Charles Schwab Stock Rises As Company Addresses Thinkorswim Outage
- Summary: Charles Schwab Stock Rises As Company Addresses Thinkorswim Outage
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOZXZBOXcwZXlNb2loTlVwb1QxRGtncFlFRnBpaVd0MTBrNUNoeXMtOEVpMHJiV3QxbUp2WGF3OExSNGVXTnRZRHowMFBZSmhTcktJRS05c050YVNWRElsZjFGT2xqaElmblFGcUNzU3k1NVJRYzlWUjdfUWxxUFc5T1BFblNEZl8yTmpKcERSZGZNQjFEd3pHNnd3MVA4TWJRMk1YdFZCTjItRThwSWVaeUVuRXVuRkpqdktFRU9vWG1ZVlJkSlE?oc=5>

### Charles Schwab: Take Advantage Of The New Interest Rate Environment With This Stock
- Summary: Schwab promotes a stock as a good buy in the current interest rate climate.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQb0tib3UzMV9rbFRMS1FOS3NvSXJhdVZKOUFLa2VaZndhSUE4akdaRmV3ZzRkUTVnRm5jMlhWTk9oZjdkZWZjQjZxSEc0MHVtV1AzOHhTUUx6N3BCTVNaY2Uwa01mYk9GRks4ZTZsbVhrTzQ0Q2dJYnpfZlRPMVl6QVEyT0FKZlU2UFFLTC1RTzBPOGxwWnZrblVubGZZNEprTTBDVWFuU2tXNEhsMl9iYmRyUkxKYlJHTjZ2by1YV2E?oc=5>

### Charles Schwab (SCHW) Stock May Be 34% Undervalued Despite Record New Assets
- Summary: Schwab’s stock may be undervalued by 34% amid record new assets, suggesting upside potential.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxNazVnNWcyd21STGpTSE4zUHFNWExLSTlmaUhBejNiQ0J5UTlCNXJuNEhiNGpzVG5vaW9IZjdUYlUzTDFic0RvaTB1eks3SU9kV240QlRvaC1la3Zzb1k3MWl6TkZRc0Q5azg2X3pYYXl3Yl83MjI0M3NGaGZYRFBwRVo1eE5BUF9sVjVFT19VVFc5VmdrWnF2MnVoc1dDTnJIcndrRVJHTEtRdGc5UDlkbU9uczJfWTJHdDJqVXRKMnRNQVVZb1k3SnZ6S0hzUER6NTEzQjIyZV9WUXd4WEHSAeMBQVVfeXFMTnF2Zk95YkN3dUZpbkVlMGRjeENXc1Rpemlxa2lMQVpKLTVEZm85X0dmTHdHcXg2T281U0ZRcXF0ZFVxWVFRaHFMSDBZcFdON3lSdWxTZ3ZwMVNtNzlKR0t1eEEySUNnTGZJaGdoaDFBM2ExWTJ4MmlGUkk2ZHFfa2Y0THdZXzlFVFBwNV9MSzdOUEM3cTI1N3pEYTBWck54VTRRNjg1XzZqQWg5TElKQUZhZ1VtNlo1TWxScU5tY2h0N25zRHpfdFU1SmZRSUFtSW9OeGVYc2xUaTQ1aWJDSGdWMms?oc=5>

### Charles Schwab’s Net New Assets Rose 85% In November
- Summary: Schwab reported a 85% increase in net new assets for November, indicating strong client inflows.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNa0VuSTRJUXo5M3ZCb1pJM09NcEJzUHV4blJZZ0xxNHJZU0NtSVN4LThTOHVtVTlIdDBCRFNSSkNSaTJZd1d1UmR5TkNFeGZ1QXVnOUhXUXpPR2VZTkNWeWlUNTBBT3FWTm1FZE9NVTd0Q3NMOEU0NVhZSnhvd2hzRkZ3WXZ6dm9ENEQ5LXVEb2dYZ9IBdkFVX3lxTFBBN2RlU1dnLWt6SnVFa1JfeGVoX2lPQng5XzJXQUZDaU1KMVJhVlVkSlA4cl9rQXV0UGNicGZfVV9hZDRCdmlGdllpUV9ZUGVWZVF0emtBQUZSbzNwdU92Q3AtSnZwNHpxS0tVcEEtUUJmR0Vac2c?oc=5>

### Charles Schwab (SCHW) Restores thinkorswim Desktop After Preventive Shutdown
- Summary: Schwab restores its thinkorswim desktop after a preventive shutdown, improving platform availability.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQeW5kT2ptb0RXVk9YYmhSa0htMVFhOFUzanZDdFpwNFdLM1lrNXNMc3BWZERVSlVLVWtxQmN5V2NPZzJ5bG9JbkFFQ2pIa0dES1RNTTg1T2djMTljN21CMC1jM1MwaGF0aEFXVlg3cVdXdFFId0EzR09XZS1mdXN5YkYwUWZZbVE3U1pTT0ExZDduNWl6NUNfU0FEYlRMMXhCNGdFSTIyY0ZyQU9VVlVIelotSQ?oc=5>

## HEADWINDS

### Thinkorswim Trading Outage Linked To Suspicious Activity, Schwab Says
- Summary: Schwab’s Thinkorswim platform experienced an outage linked to suspicious activity.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcVN3WHhUWDVDekdZZnJqN2RJSmVpbDBuVXBmbzR4ZkRJZF8zWUF6MEZjOW5aN2RFZ0FQVkR6RHpYTWxjbTF0RlNLa3ZZa1RON3Nmb01QWWpQd2ZJcERaQS1BdnBFNEhCMjN2c2l2cHVUbUZFZktoUzFSNkdDaW54RWNVbWJ6RzRNdU5aMHkyVUJHYTdwT1RvMw?oc=5>

### What You Need to Know About the Thinkorswim Outage That Took the Trading App Offline
- Summary: Thinkorswim trading app outage affecting Schwab users.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFB2b3hmMVJ4WEFUWF9mV2pGZ09YSzI3LUtwal9DcTlicmc2MU1DZGZyaFNsSkMzbXp4QmdSZU10VFRvZVV0NlYySkVnMDI5MnZ5VjFUZ00tcm0?oc=5>

### Schwab takes 'thinkorswim' desktop offline after finding activity warranting review (SCHW)
- Summary: Schwab temporarily takes thinkorswim offline due to activity requiring review, disrupting service.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOYjhlZVRpTWhOcWV6ejV1dkhuUGExZkJxT1dWWFlRNExsS0dFVUc2Y3RoYWNaOHc2SU1YMGROZWphbnQ4U1RBa3IwVmFKdjk5aU4tdzFZZlgyRWlXQUdmOWFsN1NYT0lOd1lwNTd3WlNSWWtDaVVsRmNra1l2T2RQYWNJWkpPYlZOdkJrOFpzVXp0R2RfTEdJVzU2ajE3WHZZOW40c20zZ1BXaVdGd3E2NXluc1JsckxUWVFJ?oc=5>

### Charles Schwab’s Thinkorswim Platform Faces Outage – Company Says Other Trading Platforms Available, Retail Flags Hacking Concerns
- Summary: Thinkorswim outage with hacking concerns; alternative platforms offered.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOZmhnOXdfVG5QOVhyXzFjdHdpNHEwM09jZXRXTEdlWWZOUWxJdVlfY3ZHNnZrRTJqLWRIcTFtN0VyRVBvZFA4ZVZNZ181QWNNdlFieGRaRFREdVRzUGFaNVZYU2pwRGlHNVk3Vy1hTlRKR25kYXpaVzRGRjlCcWlYY3llTFlpdkJWeENXaHlQRVcwZ1hsU01LUGw4blRQZkxYaXlEY3pfblJ1Zw?oc=5>

### Charles Schwab Stock And Other Financials Tied Closely To Fed Rate Shifts
- Summary: Schwab’s performance is closely linked to Fed rate changes, potentially exposing it to market volatility.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxPTkpzc2FCWFhDelN2eG45NTVUQnlsR0RISlR2SHJsUmNHOG15c2JucHNzNXJ6UTZ6T2o3MDBTOU1hcC1QMWhUYUhUeVdnc0loRDJsUnkyLWJDZm1xQWpNRDZHU1JwUGtZWklhOWZ3NW9WcEo0RGZabUlObHVHZm9KbkJvcjlmdGh3RUNQdjNBczFwVzVwQTNVZ2tJZUZ4ODBkNnowbnBMSjlZNHZ1OEVaR0w1LUIxc1hWXzRHOG9sUmpWMjdSTlZXbktxaG45aHVJNGlZcFZnZnVoczNrWXfSAeMBQVVfeXFMTUtubTVSZzJ2THMycG5Jd0RSbk1ZajZZMlJIdGtET291WEZXRXBuM0p6VDFvZktBRXg0OGhRckp0Q0ZpVERYREt6eUloMkxCWUJkMlFYcUZHWFRCcC12S1V1QlludGNHZk84NzZoclhTa19fVVdNLVNKd1lPaHR0cFRBNmpOTWN5VnlMdTRQaDVhS0pSdE9jSGN1ckoyaW15LVZFV2RVVW8yakZOU01Ec0xyUFlwTXVISTBQSVJoQWMtWVRYNUFJVjQzMVV1Rzd1aFk3UmFjV1RnWWE5N0pEenNWeFU?oc=5>

### Charles Schwab’s (SCHW) ‘Thinkorswim’ Trading Platform Hit by Outage
- Summary: Thinkorswim platform outage reported by Schwab.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPOHl4Ty14bnBNeEh4RWZvbFNEejhYcnJhcGJMcFExSkpvdUxFb3h1bGthZE1veVFfZl8yM0daX2RVMEVKdzN4MEF3RVY3cFY2RUxrSzRaZHVtUDJCVDB5a01mQVJTbmlLT05WbUlkd0IxeEdPVDhZUXhiZlU2cEFpYmxzby1HRDFGZTM5UzF3Y1pjYUpSX3dScw?oc=5>

### Charles Schwab (SCHW) Takes thinkorswim Desktop App Offline for Security Review
- Summary: Schwab pulls thinkorswim offline for a security review, affecting user access.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPbkYtckVlVk1fTWlOTlhsUmdYcjdNUzRNTV9LdzBBYWFsX3BSV3dMVWFKS2thclRFM1J6U3YxZ05uQ0VsVVBOcFlCLXpNZ0xYeUhtdlhQcmJwX2taRGxLMkJ4bHpYdF9NQ3ExTjd2b3A2NE9iZnM0d1U0S2h6MTJZdS1qeEp0UmtWTXRtXzdlTnF6Qmt1SEdWcmROTkJvNXdkSzZQTThfWHhUcV9sdEJxWDJhcURrcUU?oc=5>

## CATALYSTS

### Charles Schwab's November results: Record $74.6B in net new assets
- Summary: Schwab reported record net new assets of $74.6B in November, indicating strong client inflows and growth.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQMjBuRVlteDA2TUZ6VjBQMkJFekdIdE9CTDBOT0wxM1dnZlF0WW41NXVFVzUyMkFkc3djX0JRVlMwX1F6bjAtZzNjVUVia0hleWxMMlZuUFlJVjg1d1d0bEhwa0x2cUlPazVwMHl5SVNRNC0yWDRNTXI2LWZVbHdWQ0Iya3R5YlpVekZWYnBEMklCVGxsdjRPSENwTi1hUW9ramc?oc=5>

### Charles Schwab’s (SCHW) Net New Assets Surged 85% to a Record High in November
- Summary: Net new assets surged 85% to record high in November, showing robust inflows.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNT2VmLWdNajY2OS1Tcnd4VkQtOVdhdXIzbGpGdkhJNDFPSlNmZFhSR3pXYTRwYlp0bTY1MU1FaUp0ZXAzcG5qNHoxd1hGWnpKeDhGZU5GVW9kejY1X0pGcF9tcWNYbE43OVNwMDFmZnR1dXExVnRuWXI5UlJfMDNmcjhvd1Q0c2xXQ3N0ZVA0M0J1dGlKaGJCNHg2dXZIZ09wU0NDWjdfdw?oc=5>

## RISKS

### What Is Charles Schwab (SCHW) Saying About Its Thinkorswim Desktop Outage?
- Summary: Schwab addresses the Thinkorswim desktop outage, explaining causes and remediation steps.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPYlhCSVUxWDJ2WGg1YmJhNXBKRFAtQ0liaVlhSXdOVVFNT0FJVEw5U3pYRHVESFFsZ2d1aE9RTC1EUndXM2VhMGEtWDJRVXBHdkpXYVpVWThEVmNJdU5UeU9waFNHeHFoSzZUOEM0MEl3THNsM1J0VmZlSU5ETGJOWndnWnk0NEN5aklYSnJ4VG8?oc=5>

### Charles Schwab (SCHW) Gets a Hold from BMO Capital
- Summary: Schwab receives a regulatory hold from BMO Capital, potentially restricting certain operations.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxPUjVVSGFDeGY1MUMyZk03M1B1enRQMXlka0tfaUFlYjlRbUZyWURuRHNsLUNTTm1fWFZ4TUFQendTZ2thencyT295NjNGRlJvYTJjNlhFQ1VRMXh1NldYUW51TDJiX1FCNm9FOHpWa1cwMUZ6TmEtTG9vMDNCT3kwalYwZm40LU4td2lCeHBsQlZjSXBiNHVFWlA0cWk0allSVW9rR2JkVmpobWJCZWpiVGRnRDdsSFNHWkpoQmVwemZvcGFPVEFNLXAzSmQ3dk55?oc=5>

### Why Charles Schwab (SCHW) Is Getting Attention Today
- Summary: Schwab is in focus due to recent operational and regulatory developments.
- Date: 2026-12-19 | Impact: low | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOcEVaWFlvR01kejZ4MUJjOWx5V0pWMnZ4VHIxR3RVWFdVS283ZGE0TjN3ODJSZVkwT00zbXk0aHJESFJRa19RcmRKdHduS2lwcjJZUmN5a000OFpCLXpZcHM3eG5saVA0cjRrOS1uZDZKdUR3dDBwUExNbVZIbzBtbzhEelRZbVp6UUt2Vk1uUk85WEZPUXo5cnBfdXd5anpvTnBOOEQtWmx1UkFJV1hoaFNyU0k3cmFjaTBOdUFkbkFwZ0tjN0JJYlFUWW1xNjNL0gHWAUFVX3lxTE1TbHd5SzlzazBBd2ZsbUVRUDhSZmlydkJpbGRVdVM2bHNXb2tHM0dEVHNtYXNXc29ISGRqMFZMekVvUmVKVW1ZWUdmMnlrZlVBMnBNM3BNejIwdVA4eHI4anQ2dWlHakl5cVRzWVRTeUI4MDhaMjhqMFRuWkNKYzRKMTJBbkwzY0VsVmppSHlqemJFVGhNRG1WaTJERVV1RUljNGY3c0Q1Ym1NMXVqU3NJQnNBQ3ViOUFVMllhOHEzSC14bWdpWjhScnZOVklIU0ZleTRwLWc?oc=5>

### Charles Schwab Investigates Suspicious Activity As Thinkorswim Desktop Outage Enters Second Day: Retail Traders Report Mixed Results
- Summary: Schwab investigates suspicious activity amid ongoing Thinkorswim outage, with mixed trader reports.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAJBVV95cUxNaWZuT0hiOUpSYjJYYUoyaWVLRVJJLTlyLTFCclIyLWNxZWJ5T3h1TFU1Q3dnUF8xSld5cHc0XzR0bkx5c2UzeFZSTnBHTXBvcnd6MFcwMHkyeGJBTlh3YXhvUmxRY1NrU0FVelJTZGlob2hnRUpsMnZDUTlzSVhkcWlhX1M1ZVBWWGc5b3k2ejNReG81d0M3QUZDRDhyYjhtSzROMDQ2NVRYV0dFQ01BWXFrVXhDUmdOdHFsQnVsc1ZIN1FHOW5US1RJM3pXN0VycEtrVHNmcjVUN0FUeDljS3RIZzBFUmlxbnMtNFAtRFUwbmdaMkprTVpuQVB3YTU0TTY2VmNkUXA4VHlsM1J5b3hvZnpKZzZGSUNFOA?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.73** | **3.54** | **N/A** | **16.90** | **160,138,985,472.00 USD** | **-3.29** |
| IBKR | 31.06 | 5.93 | N/A | 13.50 | 138,641,555,456.00 USD | 29.92 |
| HOOD | 33.40 | 6.59 | N/A | 11.80 | 65,861,931,008.00 USD | -37.57 |
| LPLA | 14.08 | 3.37 | N/A | 17.80 | 19,476,447,232.00 USD | -28.82 |

Peers fetched as_of: 2026-12-19; SCHW reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-06
- Revenue (latest available single quarter): 7,171,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,906,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/316709/000031670926000038/schw-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMixgFBVV95cUxOZXZBOXcwZXlNb2loTlVwb1QxRGtncFlFRnBpaVd0MTBrNUNoeXMtOEVpMHJiV3QxbUp2WGF3OExSNGVXTnRZRHowMFBZSmhTcktJRS05c050YVNWRElsZjFGT2xqaElmblFGcUNzU3k1NVJRYzlWUjdfUWxxUFc5T1BFblNEZl8yTmpKcERSZGZNQjFEd3pHNnd3MVA4TWJRMk1YdFZCTjItRThwSWVaeUVuRXVuRkpqdktFRU9vWG1ZVlJkSlE?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQb0tib3UzMV9rbFRMS1FOS3NvSXJhdVZKOUFLa2VaZndhSUE4akdaRmV3ZzRkUTVnRm5jMlhWTk9oZjdkZWZjQjZxSEc0MHVtV1AzOHhTUUx6N3BCTVNaY2Uwa01mYk9GRks4ZTZsbVhrTzQ0Q2dJYnpfZlRPMVl6QVEyT0FKZlU2UFFLTC1RTzBPOGxwWnZrblVubGZZNEprTTBDVWFuU2tXNEhsMl9iYmRyUkxKYlJHTjZ2by1YV2E?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxNazVnNWcyd21STGpTSE4zUHFNWExLSTlmaUhBejNiQ0J5UTlCNXJuNEhiNGpzVG5vaW9IZjdUYlUzTDFic0RvaTB1eks3SU9kV240QlRvaC1la3Zzb1k3MWl6TkZRc0Q5azg2X3pYYXl3Yl83MjI0M3NGaGZYRFBwRVo1eE5BUF9sVjVFT19VVFc5VmdrWnF2MnVoc1dDTnJIcndrRVJHTEtRdGc5UDlkbU9uczJfWTJHdDJqVXRKMnRNQVVZb1k3SnZ6S0hzUER6NTEzQjIyZV9WUXd4WEHSAeMBQVVfeXFMTnF2Zk95YkN3dUZpbkVlMGRjeENXc1Rpemlxa2lMQVpKLTVEZm85X0dmTHdHcXg2T281U0ZRcXF0ZFVxWVFRaHFMSDBZcFdON3lSdWxTZ3ZwMVNtNzlKR0t1eEEySUNnTGZJaGdoaDFBM2ExWTJ4MmlGUkk2ZHFfa2Y0THdZXzlFVFBwNV9MSzdOUEM3cTI1N3pEYTBWck54VTRRNjg1XzZqQWg5TElKQUZhZ1VtNlo1TWxScU5tY2h0N25zRHpfdFU1SmZRSUFtSW9OeGVYc2xUaTQ1aWJDSGdWMms?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNa0VuSTRJUXo5M3ZCb1pJM09NcEJzUHV4blJZZ0xxNHJZU0NtSVN4LThTOHVtVTlIdDBCRFNSSkNSaTJZd1d1UmR5TkNFeGZ1QXVnOUhXUXpPR2VZTkNWeWlUNTBBT3FWTm1FZE9NVTd0Q3NMOEU0NVhZSnhvd2hzRkZ3WXZ6dm9ENEQ5LXVEb2dYZ9IBdkFVX3lxTFBBN2RlU1dnLWt6SnVFa1JfeGVoX2lPQng5XzJXQUZDaU1KMVJhVlVkSlA4cl9rQXV0UGNicGZfVV9hZDRCdmlGdllpUV9ZUGVWZVF0emtBQUZSbzNwdU92Q3AtSnZwNHpxS0tVcEEtUUJmR0Vac2c?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQeW5kT2ptb0RXVk9YYmhSa0htMVFhOFUzanZDdFpwNFdLM1lrNXNMc3BWZERVSlVLVWtxQmN5V2NPZzJ5bG9JbkFFQ2pIa0dES1RNTTg1T2djMTljN21CMC1jM1MwaGF0aEFXVlg3cVdXdFFId0EzR09XZS1mdXN5YkYwUWZZbVE3U1pTT0ExZDduNWl6NUNfU0FEYlRMMXhCNGdFSTIyY0ZyQU9VVlVIelotSQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcVN3WHhUWDVDekdZZnJqN2RJSmVpbDBuVXBmbzR4ZkRJZF8zWUF6MEZjOW5aN2RFZ0FQVkR6RHpYTWxjbTF0RlNLa3ZZa1RON3Nmb01QWWpQd2ZJcERaQS1BdnBFNEhCMjN2c2l2cHVUbUZFZktoUzFSNkdDaW54RWNVbWJ6RzRNdU5aMHkyVUJHYTdwT1RvMw?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFB2b3hmMVJ4WEFUWF9mV2pGZ09YSzI3LUtwal9DcTlicmc2MU1DZGZyaFNsSkMzbXp4QmdSZU10VFRvZVV0NlYySkVnMDI5MnZ5VjFUZ00tcm0?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOYjhlZVRpTWhOcWV6ejV1dkhuUGExZkJxT1dWWFlRNExsS0dFVUc2Y3RoYWNaOHc2SU1YMGROZWphbnQ4U1RBa3IwVmFKdjk5aU4tdzFZZlgyRWlXQUdmOWFsN1NYT0lOd1lwNTd3WlNSWWtDaVVsRmNra1l2T2RQYWNJWkpPYlZOdkJrOFpzVXp0R2RfTEdJVzU2ajE3WHZZOW40c20zZ1BXaVdGd3E2NXluc1JsckxUWVFJ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOZmhnOXdfVG5QOVhyXzFjdHdpNHEwM09jZXRXTEdlWWZOUWxJdVlfY3ZHNnZrRTJqLWRIcTFtN0VyRVBvZFA4ZVZNZ181QWNNdlFieGRaRFREdVRzUGFaNVZYU2pwRGlHNVk3Vy1hTlRKR25kYXpaVzRGRjlCcWlYY3llTFlpdkJWeENXaHlQRVcwZ1hsU01LUGw4blRQZkxYaXlEY3pfblJ1Zw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxPTkpzc2FCWFhDelN2eG45NTVUQnlsR0RISlR2SHJsUmNHOG15c2JucHNzNXJ6UTZ6T2o3MDBTOU1hcC1QMWhUYUhUeVdnc0loRDJsUnkyLWJDZm1xQWpNRDZHU1JwUGtZWklhOWZ3NW9WcEo0RGZabUlObHVHZm9KbkJvcjlmdGh3RUNQdjNBczFwVzVwQTNVZ2tJZUZ4ODBkNnowbnBMSjlZNHZ1OEVaR0w1LUIxc1hWXzRHOG9sUmpWMjdSTlZXbktxaG45aHVJNGlZcFZnZnVoczNrWXfSAeMBQVVfeXFMTUtubTVSZzJ2THMycG5Jd0RSbk1ZajZZMlJIdGtET291WEZXRXBuM0p6VDFvZktBRXg0OGhRckp0Q0ZpVERYREt6eUloMkxCWUJkMlFYcUZHWFRCcC12S1V1QlludGNHZk84NzZoclhTa19fVVdNLVNKd1lPaHR0cFRBNmpOTWN5VnlMdTRQaDVhS0pSdE9jSGN1ckoyaW15LVZFV2RVVW8yakZOU01Ec0xyUFlwTXVISTBQSVJoQWMtWVRYNUFJVjQzMVV1Rzd1aFk3UmFjV1RnWWE5N0pEenNWeFU?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPOHl4Ty14bnBNeEh4RWZvbFNEejhYcnJhcGJMcFExSkpvdUxFb3h1bGthZE1veVFfZl8yM0daX2RVMEVKdzN4MEF3RVY3cFY2RUxrSzRaZHVtUDJCVDB5a01mQVJTbmlLT05WbUlkd0IxeEdPVDhZUXhiZlU2cEFpYmxzby1HRDFGZTM5UzF3Y1pjYUpSX3dScw?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPbkYtckVlVk1fTWlOTlhsUmdYcjdNUzRNTV9LdzBBYWFsX3BSV3dMVWFKS2thclRFM1J6U3YxZ05uQ0VsVVBOcFlCLXpNZ0xYeUhtdlhQcmJwX2taRGxLMkJ4bHpYdF9NQ3ExTjd2b3A2NE9iZnM0d1U0S2h6MTJZdS1qeEp0UmtWTXRtXzdlTnF6Qmt1SEdWcmROTkJvNXdkSzZQTThfWHhUcV9sdEJxWDJhcURrcUU?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQMjBuRVlteDA2TUZ6VjBQMkJFekdIdE9CTDBOT0wxM1dnZlF0WW41NXVFVzUyMkFkc3djX0JRVlMwX1F6bjAtZzNjVUVia0hleWxMMlZuUFlJVjg1d1d0bEhwa0x2cUlPazVwMHl5SVNRNC0yWDRNTXI2LWZVbHdWQ0Iya3R5YlpVekZWYnBEMklCVGxsdjRPSENwTi1hUW9ramc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNT2VmLWdNajY2OS1Tcnd4VkQtOVdhdXIzbGpGdkhJNDFPSlNmZFhSR3pXYTRwYlp0bTY1MU1FaUp0ZXAzcG5qNHoxd1hGWnpKeDhGZU5GVW9kejY1X0pGcF9tcWNYbE43OVNwMDFmZnR1dXExVnRuWXI5UlJfMDNmcjhvd1Q0c2xXQ3N0ZVA0M0J1dGlKaGJCNHg2dXZIZ09wU0NDWjdfdw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPYlhCSVUxWDJ2WGg1YmJhNXBKRFAtQ0liaVlhSXdOVVFNT0FJVEw5U3pYRHVESFFsZ2d1aE9RTC1EUndXM2VhMGEtWDJRVXBHdkpXYVpVWThEVmNJdU5UeU9waFNHeHFoSzZUOEM0MEl3THNsM1J0VmZlSU5ETGJOWndnWnk0NEN5aklYSnJ4VG8?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxPUjVVSGFDeGY1MUMyZk03M1B1enRQMXlka0tfaUFlYjlRbUZyWURuRHNsLUNTTm1fWFZ4TUFQendTZ2thencyT295NjNGRlJvYTJjNlhFQ1VRMXh1NldYUW51TDJiX1FCNm9FOHpWa1cwMUZ6TmEtTG9vMDNCT3kwalYwZm40LU4td2lCeHBsQlZjSXBiNHVFWlA0cWk0allSVW9rR2JkVmpobWJCZWpiVGRnRDdsSFNHWkpoQmVwemZvcGFPVEFNLXAzSmQ3dk55?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOcEVaWFlvR01kejZ4MUJjOWx5V0pWMnZ4VHIxR3RVWFdVS283ZGE0TjN3ODJSZVkwT00zbXk0aHJESFJRa19RcmRKdHduS2lwcjJZUmN5a000OFpCLXpZcHM3eG5saVA0cjRrOS1uZDZKdUR3dDBwUExNbVZIbzBtbzhEelRZbVp6UUt2Vk1uUk85WEZPUXo5cnBfdXd5anpvTnBOOEQtWmx1UkFJV1hoaFNyU0k3cmFjaTBOdUFkbkFwZ0tjN0JJYlFUWW1xNjNL0gHWAUFVX3lxTE1TbHd5SzlzazBBd2ZsbUVRUDhSZmlydkJpbGRVdVM2bHNXb2tHM0dEVHNtYXNXc29ISGRqMFZMekVvUmVKVW1ZWUdmMnlrZlVBMnBNM3BNejIwdVA4eHI4anQ2dWlHakl5cVRzWVRTeUI4MDhaMjhqMFRuWkNKYzRKMTJBbkwzY0VsVmppSHlqemJFVGhNRG1WaTJERVV1RUljNGY3c0Q1Ym1NMXVqU3NJQnNBQ3ViOUFVMllhOHEzSC14bWdpWjhScnZOVklIU0ZleTRwLWc?oc=5
- https://news.google.com/rss/articles/CBMinAJBVV95cUxNaWZuT0hiOUpSYjJYYUoyaWVLRVJJLTlyLTFCclIyLWNxZWJ5T3h1TFU1Q3dnUF8xSld5cHc0XzR0bkx5c2UzeFZSTnBHTXBvcnd6MFcwMHkyeGJBTlh3YXhvUmxRY1NrU0FVelJTZGlob2hnRUpsMnZDUTlzSVhkcWlhX1M1ZVBWWGc5b3k2ejNReG81d0M3QUZDRDhyYjhtSzROMDQ2NVRYV0dFQ01BWXFrVXhDUmdOdHFsQnVsc1ZIN1FHOW5US1RJM3pXN0VycEtrVHNmcjVUN0FUeDljS3RIZzBFUmlxbnMtNFAtRFUwbmdaMkprTVpuQVB3YTU0TTY2VmNkUXA4VHlsM1J5b3hvZnpKZzZGSUNFOA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
