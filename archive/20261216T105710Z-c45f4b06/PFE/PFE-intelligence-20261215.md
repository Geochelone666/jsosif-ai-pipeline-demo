# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:12:36.045788+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 6, 'ai': 14, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 11 named publishers; 1 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 27.9600 |
| Return 1D (%) | 0.5032 |
| Return 1W (%) | -3.3195 |
| Return 1M (%) | -3.2191 |
| Return YTD (%) | 19.8091 |
| Return 1Y (%) | 15.4061 |
| Annualized volatility (%) | 20.9535 |
| Beta vs SPY | 0.1871 |
| Max drawdown (%) | -15.7243 |
| Sharpe (rf=0) | 0.6869 |
| Downside deviation (rf=0, %) | 13.8868 |
| Sortino (rf=0) | 1.0364 |
| Historical VaR 95% (1D, %) | 2.0205 |
| Historical ES 95% (1D, %) | 2.6076 |
| Correlation vs SPY | 0.1378 |
| Tracking error vs SPY (%) | 24.2512 |
| P/E (trailing) | 38.54 |
| P/B | 1.70 |
| EV/EBITDA | 8.06 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.03 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.58 |
| MA50 | 28.7078 |
| Close vs MA50 (%) | -2.6048 |
| MA200 | 26.4477 |
| Close vs MA200 (%) | 5.7181 |
| RSI (14, Wilder) | 42.9257 |
| MACD (12,26) | -0.1589 |
| MACD signal (9) | -0.1128 |
| MACD histogram | -0.0461 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 27.9600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5032 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.3195 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.2191 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 19.8091 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 15.4061 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.9535 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.8868 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0364 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0205 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6076 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1378 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.2512 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1871 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.7243 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6869 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.0310 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.5821 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.5362 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.9257 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0461 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.6048 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.7181 -> Clearly above the moving-average trend level.

## TAILWINDS

### Pfizer, GSK, Astra, Novartis upgraded as HSBC previews healthcare in 2027
- Summary: Pfizer, GSK, Astra, Novartis upgraded as HSBC previews healthcare in 2027
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOOTY0bkRGdHNCWEFPS2JHMWxjSXNzaG5INzlLWTNUWDJrME96ZGE1TjVwWnlndUQtWTFUN2syXzlNbUwySlNqS3FJbWVtRTN2WV9TZnlXdmxuSlltS2tjVHkyZ3RDelhtMWEwU1dPNF9UMERrNUR5cV9tc3BCTEVIZE4tdXlTbHFT?oc=5>

### Pfizer upgraded by HSBC Securities with a new price target
- Summary: Pfizer upgraded by HSBC Securities with a new price target
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNQTc4RUF6YThLZEY3OW5VZ0o1QXpGemk5NTB4N0hLT1lZZjM5ZWh6MFlfSzB0WkZhS3c0ZUhubGY3ZDFvMmU4eEhZNzh2bW5GSC1mcC14U0tyR2hTLXNUQVV1YVNjbm1FWkhFOUpuUGhudUd2OWJoN3RTRkVua3BCXzBjWFoxazlXRmt4MngwOW1DZEdhT2lpejU1YlBRdk9sT2d3?oc=5>

### Pfizer Stock in Focus After Analyst Upgrade: What’s Happening?
- Summary: Analyst upgrade boosts investor confidence, potentially lifting Pfizer shares.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNbDNnbVlWS1d3Y01ZalZEWVZ3SkhSV2NYakpCcWc4RjdQSUJjR0E2eTNqMlowcUZXVDdPdzhIamQyQUpwWDVXOHV1OUM0Z2V6THJuR3QtYS1WenppUk1MbUNFdTViTjRhcWNMdHRHUTdXN1ZIY0xZbkE2QkRDYzFROE5GbzJzbzk1OGs0RDYyYVJGNkVUUXYzMGpEU1ZLTmtvYkEwdVhoOERxU0Nhcjh2TGJ5MWpHeXZ5UGpIdA?oc=5>

### Pfizer Reaffirms Full-Year 2026 Guidance and Provides Full-Year 2027 Guidance
- Summary: Pfizer confirms 2026 guidance and adds 2027 outlook, signaling continued revenue stability.
- Date: 2026-12-15 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNcjVya1lOX2Rna1cyR0p2OXFlOFR2blNGOWFEV3ZmeFJ3OTBpVUF2TDduNTc2VnNlek9uUDdxZXNwZFpZLTRjZjZpUUE3bVJUb29lRUJ5UE1wZDM3MVRMelRqdHlRLTNiSjFXY2JfdGZQWGd0czdEVmhaQktZeG0yYjVKdl9oVkhmUDNmWTlqcXVHY3ZYeVB5ZS0wTE1YWEhtWTFwSjNfLXdqclhUNmYzWG1GUndXOUpzX2JuNg?oc=5>

### Pfizer’s ELREXFIO Meets Phase 3 Myeloma Trial Goal
- Summary: ELREXFIO achieved primary endpoint in phase 3 myeloma study, supporting its commercial potential.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPUDNya29JeFd4eVBvYXlXNDV3ZXZkMWlFWFdOQ1RhZjlMalA3aUU2UklucGlRMENGLURyYVhEVF9lOFpjV0VBb3A3Y3BCYkZvQlM2Z25BU3pwaEZRNzV2R3AxRWlkLTRnWjRUemlEaXJyVThUUV9MQW1IRllqMVVELUo5UFB3V2FmQXJGTUJLQlJUMUdMbG9yanFjUXNWNDJ6ekctQTlFNjRoQ0MtNHJaQm9GLUdVTVZzOXNHNXlraw?oc=5>

### Pfizer’s ELREXFIO Meets Primary Endpoint and Outperforms Standard of Care in Phase 3 Study
- Summary: ELREXFIO surpassed standard of care in phase 3, meeting primary endpoint and boosting market prospects.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQM0w4Tk8wdExmc3VQU3ZYZkQtLVJGYUI5Y2NoQU5DTzVRRkJ5a1dBMHI2Q0lPX19xa3ItSzhvcXJUZlY3aGExWjlOeUU4T3NpdnBzT3kweEU1V1dBTll1TXh3V2liT2dLMGFpMnR5Tm5qSEVYMUQxNnM1YUZDa2p6eFJabjhUTkxWMW5VUUc3VnprcjNmWDk1MWowdDgzX0U2RTRod0tQSl91TnlHMDBsYlZuT2lFdw?oc=5>

## HEADWINDS

### Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Summary: Pfizer stock drops nearly 5% on 2027 warning, dragging healthcare sector down
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5>

### Pfizer Stock (PFE) Slips 3% Despite Positive Phase 3 Trial Data
- Summary: Pfizer Stock (PFE) Slips 3% Despite Positive Phase 3 Trial Data
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOTUJZRWRmOUJBR1FidTJuWGRoLUxMcHg0RUNmdl9RNHRWR01KNVRkOTEzQ3dnaTZ0MzNONHhxWUQ5aGF2UG9Wc25aMjJKSTVhVnVxNU1kSVduT2VZdmd3N1BKSUFRRVhQUnlwUFF2ZFljQ3ZOTkJVek5IRmpNUEM5bUV3SHBvTmo3MXVTWGZsN1FmbTBu?oc=5>

## CATALYSTS

### Pfizer (PFE) Stock Fair Value Edges Higher After Split Analyst Views
- Summary: Pfizer (PFE) Stock Fair Value Edges Higher After Split Analyst Views
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQdzdoa0k5dF92c2liblNoU1RramFPeFlFVkg3M2dTOFVLcWJXcF9DUEV1S3dOSkRsOFJfakk0SU9xQlpMUjdMNjlDOTFwX2FuN3k4N3RyOTBhSGQtMk5zeThnNXhKd01BM2pNQ01sQWpKd3pFSWt4SzVCUnJIVlZ6ellfQkNBZlo3c0VzZmJERmFNQThwckRr?oc=5>

### Pfizer Declares $0.43 per Share Q1 2027 Dividend
- Summary: Pfizer Declares $0.43 per Share Q1 2027 Dividend
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQejk0SV9TbGRsb2lMQUpuM2xLWjd5VUxJQWYzc2REOVRvNWVHLTIzdjc3OEUzRm1WTmp0bi1uTjFxdENlMFZXc05aWU9VVDd3bnZtVEVfZHdyVUtwVC1aRXhpZS1PdjF5WFpnQ01qZmZmN25GQXlON0VMTm5mbWhmc2lIaVRkaFl1UmxjQkx5dGNlQQ?oc=5>

### Pfizer (PFE) Dips More Than Broader Market: What You Should Know
- Summary: Pfizer shares fell more than the broader market, indicating a short-term negative market reaction.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNeXFDbExjQ1BUQWRRLWFETWJqbC1nOWpwZWxaSnJCQVY1UGFuMlR0MU1kSkhOTW1la1lKQWxVa053cTItRmtQdjFpLUdCZHQyTWNEYlFMTmFHc1R6S3hERFdETmVLa1hseGZqWV9CaW1vU21yTzBzWnZ1bW9QUmVzc01ZbzNzdFNvcEpCdEp6X3pxQkJoX3V1Zw?oc=5>

### Why Pfizer Stock Dropped Today
- Summary: Pfizer stock experienced a decline today, reflecting a short-term negative market sentiment.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE1NNWtpMmFxdElocm9LWjE3QjkzVnVfVHFsTk1CNjE2Zzl0Smdkb0phNlZtSmdET1Ffc0ZwTWNudjlGeFVpbVNvZzlQcld3NEhRdnEtQVNSRVVLcWlRbHVwWnhqRGhYbm1rNTdBMWZ3MFZfUVNIcjFVYnZ2blh5UQ?oc=5>

### Why Pfizer (PFE) Stock Is Down Today
- Summary: Pfizer shares are down today, showing a short-term negative market movement.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTE85VW4xLWh5MHFpYkRXXzdhTm5rYk5PTVd0SEEwQVl4dnFNeHVyNGZraGl4VEZrNDk1UG9STjhYOGs4c3VObDk0Z0pZc0dPRFBJcWRVTDc4TEExYjBHT25tOWZYUDYtcHBOSVhvdFNBNkhUR0pRN2Y3dE5tODVldw?oc=5>

### Pfizer Inc. (PFE) is Attracting Investor Attention: Here is What You Should Know
- Summary: Pfizer is drawing investor interest, suggesting a short-term positive market outlook.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5>

### Pfizer, Inc. (PFE) Stock Forecasts
- Summary: Pfizer stock forecasts indicate potential short-term market movement.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPSXlXUnJSRjN0M2hDd0VpMi1HbTdhMWlrVG1pSWVkYTNQRXhpQjF1M0dESXlac1Zfck1COFQwUHMyanJVUjBRZWFrbW1rYlZMVEZPYXA2Q3lydGZXWFZGNVBreGllbUJZd2NPaDFsbVlwcEJfRTRXQlFuQkh5eW1ZdDVTWTM0enNVVTlXVA?oc=5>

### PFE Stock Hits 4-Month Low On $5B Patent Hit In FY2027: CEO Sees Return To Growth Toward End Of Decade
- Summary: Patent lawsuit hit pushes stock to 4‑month low, CEO expects growth rebound by decade end.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNMXBTRW9rczkteVF6U2tzRk1EUUxMcnVyWDlhT0JoXzN3LUJFUDVQUklLX2ZQUVY0Tk1ZQ1cxQzRWa25sQVk4Wk5HNUZZcjFIS1BoTVpNanpwN2NEOUlpbDROcHcyS3J5amhTU29JRlpvelZGSERfRHF6RXlORk5GQms1d3ZFdXpFTWNB?oc=5>

### Pfizer 2027 earnings outlook trails consensus (PFE:NYSE)
- Summary: 2027 earnings forecast below consensus, raising concerns about future profitability.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5>

### Pfizer Stock Flat (PFE) as 2027 Sales Forecast Shows Slow Return to Growth
- Summary: 2027 sales forecast signals sluggish growth, keeping stock flat.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQNzItVlRYMkg0MjA5R18xVk91YS1kTVhrOVdDYi0xNW1nYzJlclFMdUJYZmgwYWVxd1pTOUY0S2YyRTF4bEhDTkU1UkpTcnpZSFJMVjlXVzdFNVhrNkNTNlFtcDZOcmxkaUVWSjRVaTJDd3JmcFpGOE9TYWJaNW4xQlJEbW1fM0J5a2RVUGJybGJ4WHAwY1ZwbXV2ZWdZajV0RUJTUw?oc=5>

### PFE: Pfizer Inc. filed SEC Form 8-K: Regulation FD Disclosure, Financial Statements and Exhibits
- Summary: SEC filing discloses financial statements and exhibits, no immediate market impact.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOUjRBMFpqTHExTmVacTE0aFdkZ2I4Q3FadDdiNlZJWFpUVl9UbWI4Q3Bzemlhc3JDb0FRZmQ1MWJOTDNlUHU0ZDFvMmM0cVRwSHV3eDRORVpSNmdQWmFzSzBJOTRUSDkxSlA5VUlGMkhDbUVFU3RLVlFWUFh1S3lRcWdzSHlZRGVHQU9fUnlWRmhYV1EwS2Y2S2JHOGY2MWFxeE5mRmZOVWVHYlk?oc=5>

## RISKS

### Pfizer (PFE) Stock Slides as Market Rises: Facts to Know Before You Trade
- Summary: Pfizer shares fell while the broader market rose, indicating a short‑term negative market move for the company.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQeWNHekdTbnVhMXJXcU1QZkc0dVVoZkpBY2I4cXpqcHF1dlVmZUxRRG9WS1Nvb19mSXN5c3lsNnJSaW9FVVJqdnBkRHVYUDl0eGpXRzIxSk9iZTloMjFVZzVQSGlSQnA3Z1BCeDZNRkFyWTN2cnFzZHY4em52NF8tcUc0WXgxeXFrekp6cEtpS05XaGc0M01za1NXZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **38.54** | **1.70** | **8.06** | **-0.40** | **151,559,110,656.00 USD** | **15.41** |
| MRK | 137.31 | 7.47 | 12.87 | 4.70 | 335,125,512,192.00 USD | 42.64 |
| JNJ | 39.39 | 7.55 | 18.63 | 5.90 | 615,477,018,624.00 USD | 25.26 |
| LLY | 44.25 | 29.82 | 26.78 | 38.60 | 1,200,261,038,080.00 USD | 33.49 |

Peers fetched as_of: 2026-12-15; PFE reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOOTY0bkRGdHNCWEFPS2JHMWxjSXNzaG5INzlLWTNUWDJrME96ZGE1TjVwWnlndUQtWTFUN2syXzlNbUwySlNqS3FJbWVtRTN2WV9TZnlXdmxuSlltS2tjVHkyZ3RDelhtMWEwU1dPNF9UMERrNUR5cV9tc3BCTEVIZE4tdXlTbHFT?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNQTc4RUF6YThLZEY3OW5VZ0o1QXpGemk5NTB4N0hLT1lZZjM5ZWh6MFlfSzB0WkZhS3c0ZUhubGY3ZDFvMmU4eEhZNzh2bW5GSC1mcC14U0tyR2hTLXNUQVV1YVNjbm1FWkhFOUpuUGhudUd2OWJoN3RTRkVua3BCXzBjWFoxazlXRmt4MngwOW1DZEdhT2lpejU1YlBRdk9sT2d3?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNbDNnbVlWS1d3Y01ZalZEWVZ3SkhSV2NYakpCcWc4RjdQSUJjR0E2eTNqMlowcUZXVDdPdzhIamQyQUpwWDVXOHV1OUM0Z2V6THJuR3QtYS1WenppUk1MbUNFdTViTjRhcWNMdHRHUTdXN1ZIY0xZbkE2QkRDYzFROE5GbzJzbzk1OGs0RDYyYVJGNkVUUXYzMGpEU1ZLTmtvYkEwdVhoOERxU0Nhcjh2TGJ5MWpHeXZ5UGpIdA?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNcjVya1lOX2Rna1cyR0p2OXFlOFR2blNGOWFEV3ZmeFJ3OTBpVUF2TDduNTc2VnNlek9uUDdxZXNwZFpZLTRjZjZpUUE3bVJUb29lRUJ5UE1wZDM3MVRMelRqdHlRLTNiSjFXY2JfdGZQWGd0czdEVmhaQktZeG0yYjVKdl9oVkhmUDNmWTlqcXVHY3ZYeVB5ZS0wTE1YWEhtWTFwSjNfLXdqclhUNmYzWG1GUndXOUpzX2JuNg?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPUDNya29JeFd4eVBvYXlXNDV3ZXZkMWlFWFdOQ1RhZjlMalA3aUU2UklucGlRMENGLURyYVhEVF9lOFpjV0VBb3A3Y3BCYkZvQlM2Z25BU3pwaEZRNzV2R3AxRWlkLTRnWjRUemlEaXJyVThUUV9MQW1IRllqMVVELUo5UFB3V2FmQXJGTUJLQlJUMUdMbG9yanFjUXNWNDJ6ekctQTlFNjRoQ0MtNHJaQm9GLUdVTVZzOXNHNXlraw?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxQM0w4Tk8wdExmc3VQU3ZYZkQtLVJGYUI5Y2NoQU5DTzVRRkJ5a1dBMHI2Q0lPX19xa3ItSzhvcXJUZlY3aGExWjlOeUU4T3NpdnBzT3kweEU1V1dBTll1TXh3V2liT2dLMGFpMnR5Tm5qSEVYMUQxNnM1YUZDa2p6eFJabjhUTkxWMW5VUUc3VnprcjNmWDk1MWowdDgzX0U2RTRod0tQSl91TnlHMDBsYlZuT2lFdw?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxNU3ZucDNtcEltQXdWZzc3b3g4OHc1TzZRblgxNmN2dHBqaUtNR3hVMS1taVUwV25ObEpWTk5xOHllSDRUYjdkVnFfSV81VE10Uzlob0txZzNnc2doNjF4eE5BZE5KYzNpdVdrM2htSWhUNnNKSTRrWDYyNUo1WUM5c3Q2QzVTS2Y5OTVqa2NrLW1TSWdzOEl4MEJlRWkzUHJWdUdmV0dCWWU5bkVmNnl3Slh0cWF1QWROS0M2VFBsVE45WXlNRFZJbktxMDhRZ2YxQkdJOS13?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOTUJZRWRmOUJBR1FidTJuWGRoLUxMcHg0RUNmdl9RNHRWR01KNVRkOTEzQ3dnaTZ0MzNONHhxWUQ5aGF2UG9Wc25aMjJKSTVhVnVxNU1kSVduT2VZdmd3N1BKSUFRRVhQUnlwUFF2ZFljQ3ZOTkJVek5IRmpNUEM5bUV3SHBvTmo3MXVTWGZsN1FmbTBu?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQdzdoa0k5dF92c2liblNoU1RramFPeFlFVkg3M2dTOFVLcWJXcF9DUEV1S3dOSkRsOFJfakk0SU9xQlpMUjdMNjlDOTFwX2FuN3k4N3RyOTBhSGQtMk5zeThnNXhKd01BM2pNQ01sQWpKd3pFSWt4SzVCUnJIVlZ6ellfQkNBZlo3c0VzZmJERmFNQThwckRr?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQejk0SV9TbGRsb2lMQUpuM2xLWjd5VUxJQWYzc2REOVRvNWVHLTIzdjc3OEUzRm1WTmp0bi1uTjFxdENlMFZXc05aWU9VVDd3bnZtVEVfZHdyVUtwVC1aRXhpZS1PdjF5WFpnQ01qZmZmN25GQXlON0VMTm5mbWhmc2lIaVRkaFl1UmxjQkx5dGNlQQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNeXFDbExjQ1BUQWRRLWFETWJqbC1nOWpwZWxaSnJCQVY1UGFuMlR0MU1kSkhOTW1la1lKQWxVa053cTItRmtQdjFpLUdCZHQyTWNEYlFMTmFHc1R6S3hERFdETmVLa1hseGZqWV9CaW1vU21yTzBzWnZ1bW9QUmVzc01ZbzNzdFNvcEpCdEp6X3pxQkJoX3V1Zw?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTE1NNWtpMmFxdElocm9LWjE3QjkzVnVfVHFsTk1CNjE2Zzl0Smdkb0phNlZtSmdET1Ffc0ZwTWNudjlGeFVpbVNvZzlQcld3NEhRdnEtQVNSRVVLcWlRbHVwWnhqRGhYbm1rNTdBMWZ3MFZfUVNIcjFVYnZ2blh5UQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQcVNheEJ1Y29LeEUyR3UxT0lKdHBGbElRaEVSSGp5MHhGeUgxTVJHaUdNbzBrTWY5eUhEa0ZmMmdJQWxCU3lqZ0VKbU1QUDBnSm9jSGdFT2UyMzYtelNhNmdPdzBmbm5OMWZ5bll2ZHVTTW5qeHRtRWY1bVZYZy1JMktWUGZEN09faGVGcnRxOW12TzMyS3BJRGhxRQ?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTE85VW4xLWh5MHFpYkRXXzdhTm5rYk5PTVd0SEEwQVl4dnFNeHVyNGZraGl4VEZrNDk1UG9STjhYOGs4c3VObDk0Z0pZc0dPRFBJcWRVTDc4TEExYjBHT25tOWZYUDYtcHBOSVhvdFNBNkhUR0pRN2Y3dE5tODVldw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPQmF4aXFGOF9TZDVVVFdWX3pWV2VpSWMxR1AzbEJuZENSaUdYaXc5dUVMU1lQUzNUekhxYlpTQU13U3BqaHNyVmtSdmdIc2RqaTloWDdzTmNuU2tsY2ZNblM4RFpKSVdwbHdLZ3UzRnRLOWM4X1FvWHVTM2JkNDk5cWJ4aVhXZnNWa2hzTm5TcVhmNVJpZ2U2YVlybnlPcXM1?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPSXlXUnJSRjN0M2hDd0VpMi1HbTdhMWlrVG1pSWVkYTNQRXhpQjF1M0dESXlac1Zfck1COFQwUHMyanJVUjBRZWFrbW1rYlZMVEZPYXA2Q3lydGZXWFZGNVBreGllbUJZd2NPaDFsbVlwcEJfRTRXQlFuQkh5eW1ZdDVTWTM0enNVVTlXVA?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNMXBTRW9rczkteVF6U2tzRk1EUUxMcnVyWDlhT0JoXzN3LUJFUDVQUklLX2ZQUVY0Tk1ZQ1cxQzRWa25sQVk4Wk5HNUZZcjFIS1BoTVpNanpwN2NEOUlpbDROcHcyS3J5amhTU29JRlpvelZGSERfRHF6RXlORk5GQms1d3ZFdXpFTWNB?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPeFdFcEJOVjF2Vnl6TzhkdnEzMmlRNVkyVmVQdkV0ZjlTVS12SVlHUlFlazlXNlZFNkVZSEpLZ1hndkxnSDNIWEFtdjh5Q09XaHRxNFdTUy0xQjJKRlczT2tQak9iSWxhUEs1cU1keUFGOFdEU1hSbmh1b2xpLUlrc3QwUlpVa0NxcTJR?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQNzItVlRYMkg0MjA5R18xVk91YS1kTVhrOVdDYi0xNW1nYzJlclFMdUJYZmgwYWVxd1pTOUY0S2YyRTF4bEhDTkU1UkpTcnpZSFJMVjlXVzdFNVhrNkNTNlFtcDZOcmxkaUVWSjRVaTJDd3JmcFpGOE9TYWJaNW4xQlJEbW1fM0J5a2RVUGJybGJ4WHAwY1ZwbXV2ZWdZajV0RUJTUw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOUjRBMFpqTHExTmVacTE0aFdkZ2I4Q3FadDdiNlZJWFpUVl9UbWI4Q3Bzemlhc3JDb0FRZmQ1MWJOTDNlUHU0ZDFvMmM0cVRwSHV3eDRORVpSNmdQWmFzSzBJOTRUSDkxSlA5VUlGMkhDbUVFU3RLVlFWUFh1S3lRcWdzSHlZRGVHQU9fUnlWRmhYV1EwS2Y2S2JHOGY2MWFxeE5mRmZOVWVHYlk?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQeWNHekdTbnVhMXJXcU1QZkc0dVVoZkpBY2I4cXpqcHF1dlVmZUxRRG9WS1Nvb19mSXN5c3lsNnJSaW9FVVJqdnBkRHVYUDl0eGpXRzIxSk9iZTloMjFVZzVQSGlSQnA3Z1BCeDZNRkFyWTN2cnFzZHY4em52NF8tcUc0WXgxeXFrekp6cEtpS05XaGc0M01za1NXZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
