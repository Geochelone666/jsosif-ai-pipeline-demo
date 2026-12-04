# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T00:03:14.705868+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 15, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 60.2000 |
| Return 1D (%) | -1.3438 |
| Return 1W (%) | 1.3297 |
| Return 1M (%) | -3.4328 |
| Return YTD (%) | -35.7935 |
| Return 1Y (%) | -44.9474 |
| Annualized volatility (%) | 35.8764 |
| Beta vs SPY | 0.3450 |
| Max drawdown (%) | -48.1207 |
| Sharpe (rf=0) | -1.4905 |
| Downside deviation (rf=0, %) | 26.3294 |
| Sortino (rf=0) | -2.0309 |
| Historical VaR 95% (1D, %) | 3.3880 |
| Historical ES 95% (1D, %) | 5.0633 |
| Correlation vs SPY | 0.1444 |
| Tracking error vs SPY (%) | 36.8375 |
| P/E (trailing) | 17.28 |
| P/B | 8.38 |
| EV/EBITDA | 16.07 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 15.86 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.38 |
| MA50 | 65.2614 |
| Close vs MA50 (%) | -7.7556 |
| MA200 | 79.2633 |
| Close vs MA200 (%) | -24.0506 |
| RSI (14, Wilder) | 42.6379 |
| MACD (12,26) | -1.5920 |
| MACD signal (9) | -1.9873 |
| MACD histogram | 0.3953 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 60.2000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.3438 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.3297 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.4328 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -35.7935 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -44.9474 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.8764 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.3294 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -2.0309 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3880 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.0633 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1444 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.8375 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3450 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -48.1207 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.4905 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.8617 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.3781 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.2775 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.6379 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3953 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.7556 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -24.0506 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix (NFLX) is Officially the #26 Stock Among Hedge Funds
- Summary: Netflix ranks 26th among hedge fund holdings, indicating strong institutional interest.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxObVNXeUlxY1dpWmNEY2ltQnhYNnU3dWxHM2VnekR6eDVaMVRzVFg3d04zUzg0SF80M2MzZ2tDTFZkNUg3T09PTENwWkR4OUpKN3Faam95cXlXRloyUFVMNUxfejNGeDIxVi1EaUc1TV9lemRYY3VzODNwUVBmV2F1QnZYeE1MRE1CenFyemlfSXZ6Yy1pWkh4VFlROU9XQQ?oc=5>

### Netflix (NFLX) Beats Stock Market Upswing: What Investors Need to Know
- Summary: Positive market sentiment as Netflix outperforms broader market, suggesting strong investor confidence.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5>

### Netflix (NFLX) Hires Pamela Abdy And Michael De Luca For New Film Label
- Summary: Netflix expands its film production with new executives, launching a dedicated label to boost original content.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmZ6M2FJM3pDU0h3aDkyVW8yNmNUXzA0QnN4V3E3UktjVW1xc3FYQldhekZFaFBOU0UzZ2NFNDIxdVRTUkhUNWc5czhvRlNyZG04UHBCa2tZSktfbERFZDRmZEZRdTdwbHJLMTVRVVlNZmZlV3BYdk9ZcVlZanhNME5BeW5VWmJwV3p2VGVzQ1Znd1NTdTA3NnNQYjJqUFk?oc=5>

### Is Netflix Stock Ready For Single-Digit Growth?
- Summary: Speculation on modest future growth for Netflix.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5>

### Netflix (NASDAQ:NFLX) Stock Jumps 2% - Time to Buy?
- Summary: Netflix shares rise 2%, prompting buy‑side interest.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQZ3BiVE55OHFSQ182TzFMVjRCWE5KY3N2UkZmSjJOY1ltU2YyQWMzQUFmOGtacUZKdkEwNHpOSEN4WnB1NHQtWFFObXNMSEhMNkF1OFF4cDVUTng1WThxQXp6anpFbk84TXUzMG9aNkNSZ1ZBUnhDNHpnLXd0YU5xU1BOeDJTSTdtSURYTl9QY21ZWFFhYXhRd3FyUmR6VmJfVEFhWG4zOVQ?oc=5>

### Does Studio Purchase Change The Bull Case For Netflix Stock (NFLX)?
- Summary: Studio acquisition may alter bullish outlook for Netflix.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPSW5QS1czaVA2WnMxS0Y1M1ZXOFJhMFpWTkotWXdnLURoX1hWWjdMNEZ0UTBja0dQUFc2WXkwZGZndFY3YXMyUDJ4SnRhdGhUakdab1VTZmpfLVgycUNMNmlZYWhjbVpwNkFTcFNoR1FjNkZzX2tjby1SZWdBdFNZcUpyTy1OZUZzeHpCWmpLVk9XR1JWaHhGV090X3N6VWlXMWJEeEZ0ZGRGSXo5WkpLTTlFYUhmcDhrRHBSSWxpSdIBxAFBVV95cUxQcUZqYWJsVlEwY1ZIY1Y5MDNPeFpzUVJPVjh1X2w5LXZqZEtULVA3ZWlHV0JmbDZOT0xQQjRELVVqV0tLNDNrYkNONGMzTnBPZHZtTVhSMFFtTGhJa0gwcDBSSnJxRU9ERVFLQzZhNFByMnVIVURxWGVoM2FINVFWNmVkUlBGblVTMjFUN2lidVc4dDVnSUNrRTJiRWh6UlBkdHRTUDkwdFJzMzR5YXhOOGZCbTdydW13UFYyV1VDR1FZdHh6?oc=5>

### Netflix (NFLX) Price Prediction: Neutral momentum, bullish pullback structure, and analyst upside still intact
- Summary: Analysts see neutral momentum with bullish pullback potential for Netflix.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNeW1JaTdZN0hiVkRHSU5XWVBLdXF4ZzVLWVBhZjZWMUhtVmoxMUNHa0RMY2xBUDJ5Wk5lMkhnVGlyb201bGhtTmlEVmQ2TDZIRXVsNDk4TE8zZmpHRlVRZmUyUVVNYTdHUldka3Y4Yl93SGpDUHRvZEoycDFrMHNFMk1ybkdYQnZRMlQ1c2RwQ0pWcnBWMVVoRm1yb29OeTgzR21JTjZ3ZlQyQWM?oc=5>

### Netflix (NFLX) Price Prediction: Rallying off lows, but resistance and volume still matter
- Summary: Netflix rallying from lows; resistance and volume remain key factors.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQaGFJX0NfUWQ5bTgxV1VLRi1IM0g2Q1pndDdLV3hhQVdtbENtWWE2LS1xck5yM0d0RG1kdHRTTUNGMnZDYk05dDRTWGpCZ2UtcjMyZk5QaDJxRGVER1NtTjV6S3VtS1NmZ0V5TFk0T1RHS2l3SVNzNmtocVRZczNlWlNuUTIyMzhxRW5KZzJSX3RtcUM1a1AxUEZqbkU?oc=5>

## HEADWINDS

### Netflix (NASDAQ:NFLX) Stock Falls 1.3% - What's Next?
- Summary: Netflix (NASDAQ:NFLX) Stock Falls 1.3% - What's Next?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU9YeHRROHVhOHZhU0d2b0szLVJjVFMwczV4NDhLVGdNNFJseUFSZkFXSHlReF9pQXRLSmpza1FMZXdUTURZQ0lRUE9rTU1FNlhJaWtoazhJRjJJcGpmbG1zMkYtWlJaTFVUV0JpV2VIUUhTRFNPaWxCRThnczlkdTBSa3ByNXFZVkVzdEVLcS1ORXB4bllhWU5rZTkyZ0xGQy1fVjlNOFQ?oc=5>

### Netflix Stock Is Down 36% in 2026. Can Its Disney Partnership Make It a Buy Again?
- Summary: Netflix Stock Is Down 36% in 2026. Can Its Disney Partnership Make It a Buy Again?
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbkYwVFpLZ0tDaWRLYl84YUp2eEdtNEp2TzdudWhkc1YzOUdrT1hmbnYtSmxmalprTXlxaXlZSlBJejUxTjhfNWJOTm56bGlaRndRWHU4Vzlkc0JBVDA0dGdGU3F6TVIxSWFHeTM3cHVnR3F5aS1QTFZENzhDNFhLQ1dJYXpZMFNBSkJEZHBOTlFlNTFCUGZ1bTJsTWZZbUlxTmNWZTBMT3VIRkhUWEhLeElKRWtvNklCdmhCelk1Sno?oc=5>

### Netflix Stock Is Headed for Its First Losing Year Since 2022. History Says What Usually Comes Next.
- Summary: Stock likely to decline next year, signaling potential earnings pressure.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxOc2ZwNU1UTEtkT012TEFrY3VucW1nX25FR0FBbUNseTlMZjAtMjc4Y2V2R2pDTlFPSEN2NWloejh3TGVGN2tOUzlJRE44b0R2VTNTajJsRnFvekN6SFZQc0t3Z1VDbmpXNldBVTItMGpudXJzNTlSZGViZmNZUERRYmIzelFYM3dGNzFpMi13UXJnc05TbHlKcmNBa05jSkhHZVNwTEZUMGZxY1dIcTdsaENDeWNGX2RSOFo2SVBGRFZhRjdmLVhGbVlyVm9DOHd6VXlPOGNHbw?oc=5>

### Netflix: Do Not Fixate On The Low ‘Engagement’ Growth (NASDAQ:NFLX)
- Summary: Netflix cautions against focusing on low engagement growth, signaling potential performance concerns.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5>

### NFLX, AMZN, DIS, SKYD Stocks In Focus: UK Could Reportedly Make Netflix And Amazon Prime Subscribers Pay BBC License Fee
- Summary: Possible new licensing fee could increase operating costs for Netflix.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5>

### Netflix Stock Remains Near 52-Week Low as Shares Struggle to Recover
- Summary: Shares stuck near 52‑week low, indicating weak market sentiment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxOMHl3N2kyOUpFRnVrZmdfWFVyQk1IQ28telRsekc4M3JjUmdXQy0wSFNPdGVBVldHY202TFIwcy1JOUwtYlNmSTNlZmRoNmtiT1RRMXJ4Wms4Z3N4S0J6WkMyVUVZRXplR2dtMlJFRzR1enZkWW0xOTBua2lGczZTOHUxR1lSV256aENCendSNW5rOVdNZWRPOFB4cjdLcG9IRHI5VzZXay1MVVJSZ1lhZkxrTUZfWi1ZdVp3LXhPRU1mUjVlMUVzeQ?oc=5>

## CATALYSTS

### Netflix (NFLX) Launches New Film Label with Former Warner Bros. Executives
- Summary: Netflix (NFLX) Launches New Film Label with Former Warner Bros. Executives
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNSzFWUTFtLWEzQ1FOb0VEQU5JZjJOY3hhSnlBWmFoWFlWdVV4RHRER2k2Si1mZmNBR2tPcXNDOGNnWS1FZndEXzM1Z0pVUnRJOEV0NDFMZ1NWekVyQ1hqNXhubTU0ZW01aHloUFlMUnJzX190V2xRY0dreFFqVlVhS3NQMUI1bUFqYXd4UjZFWnZIMUVZUXBHOVVIRE11a3EzWjdR?oc=5>

### Netflix makes a big bet on films with a new label (NFLX:NASDAQ)
- Summary: Launch of new film label expands Netflix's content portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5>

### Netflix (NASDAQ:NFLX) Stock Jumps 1.1% - Should You Buy?
- Summary: Shares rise 1.1% following market activity.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5>

### NFLX Stock: Netflix Reportedly Recruits ‘Barbie’ And ‘Sinner’ Producers To Lead New Film Label
- Summary: Netflix hires prominent producers to launch a new film label, potentially boosting content pipeline.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.28** | **8.38** | **16.07** | **11.80** | **245,476,163,584.00 USD** | **-44.95** |
| DIS | 23.08 | 2.02 | 11.98 | 15.50 | 221,958,455,296.00 USD | 27.11 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 7.88 | 0.96 | 5.06 | -6.10 | 88,455,561,216.00 USD | 5.22 |

Peers fetched as_of: 2026-12-02; NFLX reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMingFBVV95cUxObVNXeUlxY1dpWmNEY2ltQnhYNnU3dWxHM2VnekR6eDVaMVRzVFg3d04zUzg0SF80M2MzZ2tDTFZkNUg3T09PTENwWkR4OUpKN3Faam95cXlXRloyUFVMNUxfejNGeDIxVi1EaUc1TV9lemRYY3VzODNwUVBmV2F1QnZYeE1MRE1CenFyemlfSXZ6Yy1pWkh4VFlROU9XQQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmZ6M2FJM3pDU0h3aDkyVW8yNmNUXzA0QnN4V3E3UktjVW1xc3FYQldhekZFaFBOU0UzZ2NFNDIxdVRTUkhUNWc5czhvRlNyZG04UHBCa2tZSktfbERFZDRmZEZRdTdwbHJLMTVRVVlNZmZlV3BYdk9ZcVlZanhNME5BeW5VWmJwV3p2VGVzQ1Znd1NTdTA3NnNQYjJqUFk?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQZ3BiVE55OHFSQ182TzFMVjRCWE5KY3N2UkZmSjJOY1ltU2YyQWMzQUFmOGtacUZKdkEwNHpOSEN4WnB1NHQtWFFObXNMSEhMNkF1OFF4cDVUTng1WThxQXp6anpFbk84TXUzMG9aNkNSZ1ZBUnhDNHpnLXd0YU5xU1BOeDJTSTdtSURYTl9QY21ZWFFhYXhRd3FyUmR6VmJfVEFhWG4zOVQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPSW5QS1czaVA2WnMxS0Y1M1ZXOFJhMFpWTkotWXdnLURoX1hWWjdMNEZ0UTBja0dQUFc2WXkwZGZndFY3YXMyUDJ4SnRhdGhUakdab1VTZmpfLVgycUNMNmlZYWhjbVpwNkFTcFNoR1FjNkZzX2tjby1SZWdBdFNZcUpyTy1OZUZzeHpCWmpLVk9XR1JWaHhGV090X3N6VWlXMWJEeEZ0ZGRGSXo5WkpLTTlFYUhmcDhrRHBSSWxpSdIBxAFBVV95cUxQcUZqYWJsVlEwY1ZIY1Y5MDNPeFpzUVJPVjh1X2w5LXZqZEtULVA3ZWlHV0JmbDZOT0xQQjRELVVqV0tLNDNrYkNONGMzTnBPZHZtTVhSMFFtTGhJa0gwcDBSSnJxRU9ERVFLQzZhNFByMnVIVURxWGVoM2FINVFWNmVkUlBGblVTMjFUN2lidVc4dDVnSUNrRTJiRWh6UlBkdHRTUDkwdFJzMzR5YXhOOGZCbTdydW13UFYyV1VDR1FZdHh6?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNeW1JaTdZN0hiVkRHSU5XWVBLdXF4ZzVLWVBhZjZWMUhtVmoxMUNHa0RMY2xBUDJ5Wk5lMkhnVGlyb201bGhtTmlEVmQ2TDZIRXVsNDk4TE8zZmpHRlVRZmUyUVVNYTdHUldka3Y4Yl93SGpDUHRvZEoycDFrMHNFMk1ybkdYQnZRMlQ1c2RwQ0pWcnBWMVVoRm1yb29OeTgzR21JTjZ3ZlQyQWM?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQaGFJX0NfUWQ5bTgxV1VLRi1IM0g2Q1pndDdLV3hhQVdtbENtWWE2LS1xck5yM0d0RG1kdHRTTUNGMnZDYk05dDRTWGpCZ2UtcjMyZk5QaDJxRGVER1NtTjV6S3VtS1NmZ0V5TFk0T1RHS2l3SVNzNmtocVRZczNlWlNuUTIyMzhxRW5KZzJSX3RtcUM1a1AxUEZqbkU?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU9YeHRROHVhOHZhU0d2b0szLVJjVFMwczV4NDhLVGdNNFJseUFSZkFXSHlReF9pQXRLSmpza1FMZXdUTURZQ0lRUE9rTU1FNlhJaWtoazhJRjJJcGpmbG1zMkYtWlJaTFVUV0JpV2VIUUhTRFNPaWxCRThnczlkdTBSa3ByNXFZVkVzdEVLcS1ORXB4bllhWU5rZTkyZ0xGQy1fVjlNOFQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPbkYwVFpLZ0tDaWRLYl84YUp2eEdtNEp2TzdudWhkc1YzOUdrT1hmbnYtSmxmalprTXlxaXlZSlBJejUxTjhfNWJOTm56bGlaRndRWHU4Vzlkc0JBVDA0dGdGU3F6TVIxSWFHeTM3cHVnR3F5aS1QTFZENzhDNFhLQ1dJYXpZMFNBSkJEZHBOTlFlNTFCUGZ1bTJsTWZZbUlxTmNWZTBMT3VIRkhUWEhLeElKRWtvNklCdmhCelk1Sno?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOc2ZwNU1UTEtkT012TEFrY3VucW1nX25FR0FBbUNseTlMZjAtMjc4Y2V2R2pDTlFPSEN2NWloejh3TGVGN2tOUzlJRE44b0R2VTNTajJsRnFvekN6SFZQc0t3Z1VDbmpXNldBVTItMGpudXJzNTlSZGViZmNZUERRYmIzelFYM3dGNzFpMi13UXJnc05TbHlKcmNBa05jSkhHZVNwTEZUMGZxY1dIcTdsaENDeWNGX2RSOFo2SVBGRFZhRjdmLVhGbVlyVm9DOHd6VXlPOGNHbw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxOMHl3N2kyOUpFRnVrZmdfWFVyQk1IQ28telRsekc4M3JjUmdXQy0wSFNPdGVBVldHY202TFIwcy1JOUwtYlNmSTNlZmRoNmtiT1RRMXJ4Wms4Z3N4S0J6WkMyVUVZRXplR2dtMlJFRzR1enZkWW0xOTBua2lGczZTOHUxR1lSV256aENCendSNW5rOVdNZWRPOFB4cjdLcG9IRHI5VzZXay1MVVJSZ1lhZkxrTUZfWi1ZdVp3LXhPRU1mUjVlMUVzeQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNSzFWUTFtLWEzQ1FOb0VEQU5JZjJOY3hhSnlBWmFoWFlWdVV4RHRER2k2Si1mZmNBR2tPcXNDOGNnWS1FZndEXzM1Z0pVUnRJOEV0NDFMZ1NWekVyQ1hqNXhubTU0ZW01aHloUFlMUnJzX190V2xRY0dreFFqVlVhS3NQMUI1bUFqYXd4UjZFWnZIMUVZUXBHOVVIRE11a3EzWjdR?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5
- https://news.google.com/rss/articles/CBMi6AFBVV95cUxORkFtUHBZLUZIdVUwVXo3dHk1TGIyY3pIR2wwQ2VvN1BDWEU0Z0RFUlRJM3JOMW13eXVWbXpKc0lGZFpULXVfLXFRRVJ6b0RId2sxbFowdHpKWUFnOEYzUHpkY3F2VnRoSXlBemhlMG9oMGx0cTUyZ0Vkc1dPWlFURGc1SU5qaXJkcXZpRGRmaDFYRlRwbXg5LUdac2hhRnlFSzRqamR0M0ItM25yTV9WQUZLc1E3MS1VTlFodUZXdlMwMEd0eGhEUDcyblpKYURzazR1R2pMTmoyVjRxMWxrX0pEZnBIUjB3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
