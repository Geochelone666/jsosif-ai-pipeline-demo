# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:08:29.184652+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 18, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 59.7800 |
| Return 1D (%) | -0.6977 |
| Return 1W (%) | 0.6228 |
| Return 1M (%) | -5.7395 |
| Return YTD (%) | -36.2415 |
| Return 1Y (%) | -42.4971 |
| Annualized volatility (%) | 35.5648 |
| Beta vs SPY | 0.3516 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -1.3841 |
| Downside deviation (rf=0, %) | 25.8715 |
| Sortino (rf=0) | -1.9027 |
| Historical VaR 95% (1D, %) | 3.3240 |
| Historical ES 95% (1D, %) | 4.9433 |
| Correlation vs SPY | 0.1484 |
| Tracking error vs SPY (%) | 36.4929 |
| P/E (trailing) | 17.38 |
| P/B | 8.38 |
| EV/EBITDA | 15.97 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 15.86 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.38 |
| MA50 | 65.0298 |
| Close vs MA50 (%) | -8.0729 |
| MA200 | 79.1723 |
| Close vs MA200 (%) | -24.4938 |
| RSI (14, Wilder) | 41.3689 |
| MACD (12,26) | -1.5310 |
| MACD signal (9) | -1.8960 |
| MACD histogram | 0.3650 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 59.7800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6977 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.6228 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.7395 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -36.2415 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -42.4971 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.5648 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.8715 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.9027 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3240 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9433 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1484 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4929 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3516 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.3841 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.8617 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.3781 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.3779 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.3689 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3650 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.0729 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -24.4938 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix (NFLX) is Officially the #26 Stock Among Hedge Funds
- Summary: Netflix ranks 26th among hedge fund holdings, indicating strong institutional interest.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxObVNXeUlxY1dpWmNEY2ltQnhYNnU3dWxHM2VnekR6eDVaMVRzVFg3d04zUzg0SF80M2MzZ2tDTFZkNUg3T09PTENwWkR4OUpKN3Faam95cXlXRloyUFVMNUxfejNGeDIxVi1EaUc1TV9lemRYY3VzODNwUVBmV2F1QnZYeE1MRE1CenFyemlfSXZ6Yy1pWkh4VFlROU9XQQ?oc=5>

### Is Netflix Stock Ready For Single-Digit Growth?
- Summary: Speculation on modest future growth for Netflix.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5>

### Netflix (NFLX) Beats Stock Market Upswing: What Investors Need to Know
- Summary: Positive market sentiment as Netflix outperforms broader market, suggesting strong investor confidence.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5>

### Netflix (NFLX) Hires Pamela Abdy And Michael De Luca For New Film Label
- Summary: Netflix expands its film production with new executives, launching a dedicated label to boost original content.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmZ6M2FJM3pDU0h3aDkyVW8yNmNUXzA0QnN4V3E3UktjVW1xc3FYQldhekZFaFBOU0UzZ2NFNDIxdVRTUkhUNWc5czhvRlNyZG04UHBCa2tZSktfbERFZDRmZEZRdTdwbHJLMTVRVVlNZmZlV3BYdk9ZcVlZanhNME5BeW5VWmJwV3p2VGVzQ1Znd1NTdTA3NnNQYjJqUFk?oc=5>

## HEADWINDS

### Netflix (NASDAQ:NFLX) Stock Falls 1.3% - What's Next?
- Summary: Netflix (NASDAQ:NFLX) Stock Falls 1.3% - What's Next?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU9YeHRROHVhOHZhU0d2b0szLVJjVFMwczV4NDhLVGdNNFJseUFSZkFXSHlReF9pQXRLSmpza1FMZXdUTURZQ0lRUE9rTU1FNlhJaWtoazhJRjJJcGpmbG1zMkYtWlJaTFVUV0JpV2VIUUhTRFNPaWxCRThnczlkdTBSa3ByNXFZVkVzdEVLcS1ORXB4bllhWU5rZTkyZ0xGQy1fVjlNOFQ?oc=5>

### Netflix Stock Remains Near 52-Week Low as Shares Struggle to Recover
- Summary: Shares stuck near 52‑week low, indicating weak market sentiment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxOMHl3N2kyOUpFRnVrZmdfWFVyQk1IQ28telRsekc4M3JjUmdXQy0wSFNPdGVBVldHY202TFIwcy1JOUwtYlNmSTNlZmRoNmtiT1RRMXJ4Wms4Z3N4S0J6WkMyVUVZRXplR2dtMlJFRzR1enZkWW0xOTBua2lGczZTOHUxR1lSV256aENCendSNW5rOVdNZWRPOFB4cjdLcG9IRHI5VzZXay1MVVJSZ1lhZkxrTUZfWi1ZdVp3LXhPRU1mUjVlMUVzeQ?oc=5>

### Netflix Stock Is Headed for Its First Losing Year Since 2022. History Says What Usually Comes Next.
- Summary: Stock likely to decline next year, signaling potential earnings pressure.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxOc2ZwNU1UTEtkT012TEFrY3VucW1nX25FR0FBbUNseTlMZjAtMjc4Y2V2R2pDTlFPSEN2NWloejh3TGVGN2tOUzlJRE44b0R2VTNTajJsRnFvekN6SFZQc0t3Z1VDbmpXNldBVTItMGpudXJzNTlSZGViZmNZUERRYmIzelFYM3dGNzFpMi13UXJnc05TbHlKcmNBa05jSkhHZVNwTEZUMGZxY1dIcTdsaENDeWNGX2RSOFo2SVBGRFZhRjdmLVhGbVlyVm9DOHd6VXlPOGNHbw?oc=5>

### NFLX, AMZN, DIS, SKYD Stocks In Focus: UK Could Reportedly Make Netflix And Amazon Prime Subscribers Pay BBC License Fee
- Summary: Possible new licensing fee could increase operating costs for Netflix.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5>

### Netflix: Do Not Fixate On The Low ‘Engagement’ Growth (NASDAQ:NFLX)
- Summary: Netflix cautions against focusing on low engagement growth, signaling potential performance concerns.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5>

## CATALYSTS

### Netflix makes a big bet on films with a new label (NFLX:NASDAQ)
- Summary: Launch of new film label expands Netflix's content portfolio.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5>

### Netflix (NASDAQ:NFLX) Stock Jumps 1.1% - Should You Buy?
- Summary: Shares rise 1.1% following market activity.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5>

### NFLX Stock: Netflix Reportedly Recruits ‘Barbie’ And ‘Sinner’ Producers To Lead New Film Label
- Summary: Netflix hires high-profile producers to launch a new film label, potentially expanding its content portfolio.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5>

### Netflix (NFLX) director Susan E. Rice receives 1,024 stock options with a $61.02 exercise price.
- Summary: Netflix granted director Susan E. Rice 1,024 stock options at $61.02 each, enhancing executive compensation.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNTDdHdWVDaFZ3TjdzWFRxaDJVV3lPbW5lcWZTdXhzMGxYUVdEZk1uVGY5TXl2Vk8zZVNsMTFHb3Nwd1NEMFdMRDJTMkg5S0NOR3ZqRlh5SkxNR3JjV2FtYjgycllKN3AzZjRSZU1xeWlxY3pyRHZlbktyN245OFdISnd5RU9rSXoyd1hBaVl3TzhVV25OZm5tajFOVzZvQ1cxSzZUV1A4S1Y?oc=5>

### Netflix (NFLX) grants Bradford L. Smith 1,024 options exercisable at $61.02 per share.
- Summary: Netflix awarded Bradford L. Smith 1,024 options at $61.02 each, part of executive incentive plan.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPbmktUndQWS1nRDNZSy05WjBhQUt6WWlUZ1E4aHFXWm1UMWVWWXpPWkdxU2VVT21vQllPRGlhQ01ISmpZd3YzMVZ0RHBKUzgxbGkyTEVZUU5IT0I4Z0hFX0VuVk00RVBFQ2JseDZFSjU2UW1mTnlnbjJwV3pKWmowemROUkl4bkl6MnVYb3pKNEZSTlgxbG1fbVhKSWNkQ25VdUNkTU9sUzE?oc=5>

### Netflix (NFLX) granted director Richard N. Barton options to buy 1,024 shares at $61.02 each.
- Summary: Netflix granted Richard N. Barton 1,024 options at $61.02, supporting director compensation.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPTjVobHgwOWswM0F0V0NObXlZM0NISTlYSm9zNTV3RzRNd3V3ZGZrSnc5YUhiLUxRVkVucWlENzdpLWFfOG1Zam1tQ2VhWEtuTE1Fc0RLanUteU9GQzg1UmJWLThZTmhhQW9QN3AwQVVVTEJRekVJSjBKT1A5TW16TmRTaTFDLVlvQzlDOEZqZHpod2gyWXhidy1GdGpoa0hySWFPNjhVc3Q?oc=5>

### Netflix (NFLX) awards director Strive Masiyiwa 1,025 stock options at a $61.02 exercise price.
- Summary: Netflix awarded Strive Masiyiwa 1,025 options at $61.02, part of executive remuneration.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdkxwVno0TmM2blVrQU02NmFFa2ZKdUtkNmdpdk83M1Q0ZDN6T1NvMDhWS1BEdEV3RWE0ZEd5RGdQYjc3aGhQbWFvQnBLQmdIRmhBWU1OSnNVamlsTDdtYm9RakVlYzR6MUpfb3l4WkszdV9oYldEaFJPd3pJRFlGT2p2SVNEd1loeDR2cjJ4dHItenJrQlV3aHJFb0E2QWhBUHRIa09XeHQ?oc=5>

### Netflix (NFLX) grants director Mathias Dopfner 1,025 options exercisable at $61.02 a share.
- Summary: Netflix granted Mathias Dopfner 1,025 options at $61.02, enhancing director incentives.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPWEpFMjZGRnJBb1NOc0s2R0pGdUdqRm8wUWdzUHZRTzlMbDhBejhLWnEzWi0yUHJjVTd5eW00VDUtZjc0ZGtuVmQ2Um5PSVZSV2Y0WGtZS25mMFYwYUNzMDdISklZQklKNFlMd0FyZFlHeUdUZzN6OEVVYkx3b1FhZ1RHWVptRkpwNk9QX1hkcVRDZGk5dGpVQzBMWXROcFd1ODRWM0R1T0o?oc=5>

### Netflix (NFLX) director Elinor Mertz gets 1,025 options to buy shares at $61.02 each.
- Summary: Director Elinor Mertz granted 1,025 stock options at $61.02 exercise price.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPeWh4U0t2VDRFSkQ2R1VrOERzUHoyblRKZlFGUUozMUl6VXdNT1hTejVvNXd2ekVTOUptMzFHdl9DN3EwdzAyajhLVW5TaEZnWXczWjRBSFhmUmlpZzFRVDhLWHVHNHFqZERyb0xPZG5Dbm9LUmx4VUs0eGI4UzRTQTQxa3d5Wjh5OS1EeS1JZlFJUG02RmhCNXFST1Z1Q0xVamNqQ2l1cjQ?oc=5>

### Netflix (NFLX) grants its chief accounting officer 1,195 options with a $61.02 exercise price.
- Summary: Chief accounting officer received 1,195 stock options at $61.02 exercise price.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPeWh1RFUyRkxFYld4ZFpfTDFHSThadjlZZ1A5RmJ3bjFRMUdvbE1SS3ptRnM2aGRmZFBLYURqbUExQUEwQ0VvVnBoTDBtSmhvNXBjdmVFME5XSzF2TmpYak5yNHkzQ0szRFZOb3dyU1JiU0R0NG1hWmg3N2EwWVVVQzlNaHFRNTZXeGlXR3gzM21uUnVKa0Jra1ppTURDMXVEc19PLXlQT1g?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.38** | **8.38** | **15.97** | **11.80** | **245,476,163,584.00 USD** | **-42.50** |
| DIS | 23.08 | 2.02 | 11.98 | 15.50 | 221,958,455,296.00 USD | 24.68 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.01 | 0.96 | 5.02 | -6.10 | 88,455,561,216.00 USD | 2.09 |

Peers fetched as_of: 2026-12-03; NFLX reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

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
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOaEZGWnVIVjdSdUNFNjNDa29udFlOTjRZcEtKN0hWM09jajViXzVQcUphMF9FdTFiVm1Bc2lLWWVXN3JMbXJ5STRPWHVTcGd2UUp5Skg0dF9EVjBCc2VOM0E5Y3ZuOWxkcFRiVHczakVzUXc0bjdSc1M3amZOdEVVU3g0MHVjc0gzNXQ5a0RnY29KY1Y0aWI0Rm04a0M?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmZ6M2FJM3pDU0h3aDkyVW8yNmNUXzA0QnN4V3E3UktjVW1xc3FYQldhekZFaFBOU0UzZ2NFNDIxdVRTUkhUNWc5czhvRlNyZG04UHBCa2tZSktfbERFZDRmZEZRdTdwbHJLMTVRVVlNZmZlV3BYdk9ZcVlZanhNME5BeW5VWmJwV3p2VGVzQ1Znd1NTdTA3NnNQYjJqUFk?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNVU9YeHRROHVhOHZhU0d2b0szLVJjVFMwczV4NDhLVGdNNFJseUFSZkFXSHlReF9pQXRLSmpza1FMZXdUTURZQ0lRUE9rTU1FNlhJaWtoazhJRjJJcGpmbG1zMkYtWlJaTFVUV0JpV2VIUUhTRFNPaWxCRThnczlkdTBSa3ByNXFZVkVzdEVLcS1ORXB4bllhWU5rZTkyZ0xGQy1fVjlNOFQ?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxOMHl3N2kyOUpFRnVrZmdfWFVyQk1IQ28telRsekc4M3JjUmdXQy0wSFNPdGVBVldHY202TFIwcy1JOUwtYlNmSTNlZmRoNmtiT1RRMXJ4Wms4Z3N4S0J6WkMyVUVZRXplR2dtMlJFRzR1enZkWW0xOTBua2lGczZTOHUxR1lSV256aENCendSNW5rOVdNZWRPOFB4cjdLcG9IRHI5VzZXay1MVVJSZ1lhZkxrTUZfWi1ZdVp3LXhPRU1mUjVlMUVzeQ?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxOc2ZwNU1UTEtkT012TEFrY3VucW1nX25FR0FBbUNseTlMZjAtMjc4Y2V2R2pDTlFPSEN2NWloejh3TGVGN2tOUzlJRE44b0R2VTNTajJsRnFvekN6SFZQc0t3Z1VDbmpXNldBVTItMGpudXJzNTlSZGViZmNZUERRYmIzelFYM3dGNzFpMi13UXJnc05TbHlKcmNBa05jSkhHZVNwTEZUMGZxY1dIcTdsaENDeWNGX2RSOFo2SVBGRFZhRjdmLVhGbVlyVm9DOHd6VXlPOGNHbw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOT2VIajd4VEpyMlhhNHFMaW1KZE01RWMzYmJnMHE0TFlBM081RnZfeDN4NjZDMi0wVXJQWHhVUVg1QVNQM1pxWmR4U0djSmNzZ0ZKaW1xeTBraUVMWnFXbXo4MkVBTnYzWTltUEVTOFloVWpmeE50blJKWTY1QUtGV3hmUkhXVlR0b2xtcGtoUGV3V3VxdTFaUg?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPWUF4c1h4a2NoY1lEUmljZjZEYmlwTUJXZUYwdFFRR3JjckJoMURwZExMQU5iNTlrNW5ERHRDME5HUEJNWklPVnp5Ni1UOW05TlpYeXN2TTJ2ZzlJTHNUUHoycndJS3pISDE3V2xKR2ZaZzNMZ2hYRUZKckhVQm1BM2IybVlESkxGSW45a0xNTmdpRldFZVE?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNaUYyNXBfUC1MclVVU2d4Y2pxNHBldVJZNG8tX2ZPNklZWFNZNnZobXF0LXJfNkc0UV9kVDRXcldUMGxma2dZZmVfWkNsRmF1MHlGWUVsa05MYzdaZk5Qc0c2ZkVqaHBpS1VjZnBCOVdybFV3MDdSYjFLNUlCQWJxcGpqeTh5bEhnaDAxZVMyRlo?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOTGxiNm9kMUFxN0ZSUlVsTFFraDhxRUxvalRyNE5LNXlzSFAtM0lWY01IS1UyQjVlVFhmeXBLTzRySnJGTkR2blRGOGJ5SVVicXJGYjh4UkpLZDgzQm9PSjE2NGFNMmVCTFloS2VQUFd4Z1RNdXlzZDNtbVBEY1hGam1ieGllbDdlZF9KdF8yRFZpSzZRN3VvYW1jb2s0eGlicmdVLXlJdE9VbEI3Z1E?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNTDdHdWVDaFZ3TjdzWFRxaDJVV3lPbW5lcWZTdXhzMGxYUVdEZk1uVGY5TXl2Vk8zZVNsMTFHb3Nwd1NEMFdMRDJTMkg5S0NOR3ZqRlh5SkxNR3JjV2FtYjgycllKN3AzZjRSZU1xeWlxY3pyRHZlbktyN245OFdISnd5RU9rSXoyd1hBaVl3TzhVV25OZm5tajFOVzZvQ1cxSzZUV1A4S1Y?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPbmktUndQWS1nRDNZSy05WjBhQUt6WWlUZ1E4aHFXWm1UMWVWWXpPWkdxU2VVT21vQllPRGlhQ01ISmpZd3YzMVZ0RHBKUzgxbGkyTEVZUU5IT0I4Z0hFX0VuVk00RVBFQ2JseDZFSjU2UW1mTnlnbjJwV3pKWmowemROUkl4bkl6MnVYb3pKNEZSTlgxbG1fbVhKSWNkQ25VdUNkTU9sUzE?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPTjVobHgwOWswM0F0V0NObXlZM0NISTlYSm9zNTV3RzRNd3V3ZGZrSnc5YUhiLUxRVkVucWlENzdpLWFfOG1Zam1tQ2VhWEtuTE1Fc0RLanUteU9GQzg1UmJWLThZTmhhQW9QN3AwQVVVTEJRekVJSjBKT1A5TW16TmRTaTFDLVlvQzlDOEZqZHpod2gyWXhidy1GdGpoa0hySWFPNjhVc3Q?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOdkxwVno0TmM2blVrQU02NmFFa2ZKdUtkNmdpdk83M1Q0ZDN6T1NvMDhWS1BEdEV3RWE0ZEd5RGdQYjc3aGhQbWFvQnBLQmdIRmhBWU1OSnNVamlsTDdtYm9RakVlYzR6MUpfb3l4WkszdV9oYldEaFJPd3pJRFlGT2p2SVNEd1loeDR2cjJ4dHItenJrQlV3aHJFb0E2QWhBUHRIa09XeHQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPWEpFMjZGRnJBb1NOc0s2R0pGdUdqRm8wUWdzUHZRTzlMbDhBejhLWnEzWi0yUHJjVTd5eW00VDUtZjc0ZGtuVmQ2Um5PSVZSV2Y0WGtZS25mMFYwYUNzMDdISklZQklKNFlMd0FyZFlHeUdUZzN6OEVVYkx3b1FhZ1RHWVptRkpwNk9QX1hkcVRDZGk5dGpVQzBMWXROcFd1ODRWM0R1T0o?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPeWh4U0t2VDRFSkQ2R1VrOERzUHoyblRKZlFGUUozMUl6VXdNT1hTejVvNXd2ekVTOUptMzFHdl9DN3EwdzAyajhLVW5TaEZnWXczWjRBSFhmUmlpZzFRVDhLWHVHNHFqZERyb0xPZG5Dbm9LUmx4VUs0eGI4UzRTQTQxa3d5Wjh5OS1EeS1JZlFJUG02RmhCNXFST1Z1Q0xVamNqQ2l1cjQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPeWh1RFUyRkxFYld4ZFpfTDFHSThadjlZZ1A5RmJ3bjFRMUdvbE1SS3ptRnM2aGRmZFBLYURqbUExQUEwQ0VvVnBoTDBtSmhvNXBjdmVFME5XSzF2TmpYak5yNHkzQ0szRFZOb3dyU1JiU0R0NG1hWmg3N2EwWVVVQzlNaHFRNTZXeGlXR3gzM21uUnVKa0Jra1ppTURDMXVEc19PLXlQT1g?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
