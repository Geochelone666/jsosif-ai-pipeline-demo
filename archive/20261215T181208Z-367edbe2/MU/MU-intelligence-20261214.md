# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:30:56.786025+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'negative_sentiment_in_tailwinds': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 739.6500 |
| Return 1D (%) | -2.2597 |
| Return 1W (%) | 9.0736 |
| Return 1M (%) | -4.9672 |
| Return YTD (%) | 159.3430 |
| Return 1Y (%) | 207.0789 |
| Annualized volatility (%) | 89.1333 |
| Beta vs SPY | 3.4208 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.7278 |
| Downside deviation (rf=0, %) | 55.1503 |
| Sortino (rf=0) | 2.7924 |
| Historical VaR 95% (1D, %) | 7.6856 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5923 |
| Tracking error vs SPY (%) | 80.9520 |
| P/E (trailing) | 10.38 |
| P/B | 6.30 |
| EV/EBITDA | 7.34 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.79 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.33 |
| MA50 | 812.2653 |
| Close vs MA50 (%) | -8.9399 |
| MA200 | 794.1547 |
| Close vs MA200 (%) | -6.8632 |
| RSI (14, Wilder) | 50.0802 |
| MACD (12,26) | -18.6995 |
| MACD signal (9) | -33.5124 |
| MACD histogram | 14.8129 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 739.6500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.2597 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.0736 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.9672 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 159.3430 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 207.0789 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.1333 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.1503 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.7924 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6856 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5923 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9520 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4208 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.7278 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.7857 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3284 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.3781 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.0802 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 14.8129 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.9399 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.8632 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron Technology Stock Is Gaining Monday: What's Going On?
- Summary: Micron Technology Stock Is Gaining Monday: What's Going On?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPRGxfYUJDVklaQVBqWjJhQ2Q5SnJ3RVJaWTktMnA1dlZVdUppRl85M250Yzk1dWFnb3pJLTF0Nk13Q1JVVmlCemxiSFJ4ZkhvSGtlYnREMGw5MDJzekVWTHRheHRnLWY4TDhxSW9uTWpNMnFDb1lWN3Y4SmJ6c1J2VlpqbXhuUjh1a1FLeEdOYmZ3YUhCVU9ieUtuN3NweFVCYi1nM0hSUnp6c2lWblE?oc=5>

### Micron Likely to Beat Q1 Earnings Estimates: How to Play MU Stock?
- Summary: Analyst predicts Micron may exceed Q1 earnings estimates, suggesting potential upside for investors.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOOWt3dnZQX2RLMGU0LVU4SmVrclkyMnBhUVgzVllqMDIyNDRJaDktOXNWNkJGM3p2dmFtSXdhQnA3bTJTbE5jclY0ak5GYm1zNDZ1emFNajlVMUFKYUYzVVNVOTdERDVTNUZXRHFnUHlWS3VSTGlDVUt0T01vTUNDdnVxa0dlMjd2cDJkOXZyMUVEMGZm?oc=5>

### Micron Stock: 3 Crucial Things to Watch Ahead of the Memory Giant's Earnings
- Summary: Highlights key factors to monitor before Micron's earnings release, indicating possible positive market reaction.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTE9oS2luMjBScWF1d09jNDNWeGlYeWFLNm44NDFvWFVfaUx1dU1haGNrZmlQcmtRbVU4UmhFV2xzUHJFRmpmejF2WnMtTDlzUVJ5d24xeE9vR25FVmNtQjVHekx2aE5jLXFJZTFHQ0ZaNDlHa0RtMEdpUQ?oc=5>

### Micron Stock Has Become a Solid Buy After This Latest Development
- Summary: Recommends buying Micron stock following recent positive development, implying bullish outlook.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPcGtUbHplUVU4MFpXaG5uTi02LVFIUDBmRUNvRmR2U3hJM1Jpd0ptVVFvcHZOdHktMThkbDQzRjFwbk1hM092Q1lJUUxTY3g3OGJwbHFGVkZ0YjFEQmdLcmFHVWFzNXFQZ25sT24wTVJkVHl6MUV6ZEZPdmhPWW9iRVJGemRzbDFHLVVvY3NIaXZBSjZIWGhJLTgzQUc2elpGanlJTF90cjJMRFF0?oc=5>

### Ross Gerber Calls Micron Stock 'Opportunity of the Next Decade': Here’s Why
- Summary: Analyst Ross Gerber labels Micron a long-term opportunity, supporting a positive investment thesis.
- Date: 2026-12-14 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxNMDk3VF9CVklQWFYzVjBkaVhNbXctdXZKX1ljQ2VHdkZRS21DeUJWY1VSSXRsQ3c1NUstYkZoakc2WHBRYlpFbEFsdV9pT3VadE9kWjdrckpqLU41TlI0OTNNeTkyZ20zQVFtZFQyeHA4UmhwYlAxY1Q2bFpJaHpRaHhib0tkRHhlT3FxSzhuSTlHMnZjRTQ0QTlKdEd4Y285TzZDOS1sazFtVWZMU3QxS3BBLUo2Zl80U3kxSmVWZC0tZS1zbkx1V0I3UUh1VUt5dXc?oc=5>

### Micron Stock Is Down 28% Since June. Should You Buy the Dip?
- Summary: Questions whether the current dip presents a buying opportunity, suggesting potential upside if price recovers.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxQU0MyLVVMa2dCU19tZy1DZVpSbkY5N2xxNnM3R1pUQ2NBUy1DcXoxOXVnRjlwUmR0clhpQ01aSEQ5ZXRSenhfRnBQc0Z5eHVNR0l6MEluUGtnVkV2dVVvV2ZjamYwa2I0YkpycUlITF83eDY0eFNrV0ZqN1RwVGRYVExR?oc=5>

### Micron Can Finally Buy Back Its Stock. Should You?
- Summary: Micron announces stock buyback program, signaling confidence and potential share value support.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQUVNYY05Wc1ZEVFN0VHlnQzJ0WDFPc0RJVU5JRU1BcWJKc0RBU3hYUktINUVua256RTZJLWo5bVFzTkVUa1ZUd0VnNHc2V3FnbS14MWRNN0lLaThHZ2RteU9DTUpxUVh1VHY1c21fZXBfV3UxMXRpd3FDVTZzS3pJbk4zN0xvUy1OVFN2QjVfc3lQWkc3N0VZTll3?oc=5>

### Micron: Strong Buy Beyond The Memory Pricing Supercycle (NASDAQ:MU)
- Summary: Analyst upgrades Micron to strong buy, citing long‑term upside beyond current pricing cycle.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPckMzdk9SWFlocWpNYldyODR2MWJhVmgzZzYtRFM3V05nZ2pCX0RkNVFSQWFzOTJDbFM1NFA5dGdUdFNNVEoxQzBhMjFzM3htNzJiWktaWVF1ZURjU0NlbUdDdVZBMWdyRFlFcEtuODFoM3dEMnZxcDlZeDdBcEx0eGpqallrcWRESUdMeEI2VHVQQkNqMlRWVDRtTQ?oc=5>

### Micron likely to beat estimates amid strong contract pricing, Wedbush says (MU)
- Summary: Positive earnings outlook from Wedbush.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNY2RDYU40anE1aVRXaDN3d0dpYUU0VGRGN214dEFWTl9JR21jb0lIN09pTFRtT2huM1BxV0NmU19SLTViYjdDdXZMRkNhU2VzTDRGTzdNZW1QSVNCZzdvSHN4ajB6Z0xOc3JvR1FtOGRReGhHeTZ0NkhwYnNxZnJIbURydlJLdVFkZUctRlNfX2pqSDllbF9hNDZaa2hJVjhMYVhEZ1F6NllQdmRZNjQ5dQ?oc=5>

### Micron FQ1 2027 Earnings: Two Factual Signs Of A Potential Memory Glut (NASDAQ:MU)
- Summary: Potential memory glut noted for Q1 2027 earnings.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQam9KelNWT3k0bEFYemtiUHBReU9Za0ZVY09kYXd2dWRtMnNYVEJRN2tadWNKOEdQVHRUVm1rZjdGRGJScXVraXdpR2FjWDdVZVhfYnNVcjdSaTdDcW11c2UtQko3T2JXaDRuWFo1cmpEMUFzZGtXZUJGbGxWOVRmcWxvalhfY0NiVDlocHJWcjZRNGVfakdUancwZ2Q3RC1jTFoxWWc5cXFKSTJ4Y3Qw?oc=5>

### Micron Rises 3% as JPMorgan Sees $1.5 Trillion Memory Cash Windfall
- Summary: Micron shares up 3% after JPMorgan highlights a $1.5 trillion memory cash windfall.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxORENxV3A2eTF1RkI5TnNMSTY0aXBLUmt5STFNWUwzSmFLdWhhQzdoRjQ1VFFVZi02UjFJSVJwSmd2YkdPN0xNSHJDSDFrcnRTYlpnYTUtTWFaUG5VOFJ3U3lxb21EcFZONk9JVzBIM0RBRnFDLXdNY3hjdVEwalFmMVgwdVk0cVNXNUZUOTRZRWdwakJxc3c?oc=5>

## HEADWINDS

### MU Stock Warning: Why This Analyst Just Downgraded Micron Stock
- Summary: MU Stock Warning: Why This Analyst Just Downgraded Micron Stock
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQOEdrM0wyZ3BXTm5FQThHUVFNNm5WdklBM3RlLTFJQWJBOUZMRHREcFN1aWxveG5HQlkxQ19zV3lvZ25JLTU1VWZ0VncyWVFsczhKR2xORGdhdlpwTl83MXF5dkFtWlRaLTdNUUp1aVdjT3JIZGpOaUNRdW1TTFlya2s0STl2NTVNZGZra1pxeDY2MTd3dWRVLWZBazNfNEhZdmJ6cTlJbS0tZw?oc=5>

### Why Are Micron Technology Analysts Slashing Price Targets Ahead of Q1 Earnings?
- Summary: Analysts cut price targets for Micron ahead of Q1 earnings, indicating potential downside pressure.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6AFBVV95cUxQQ2Y5SS1keHBFRENaNzUyNXY3UHlCeVVzcE1vVklPQ2dNanNwOGhwbGdNNkxoV1NhaWdyWDVWYnBaYUFjZHEzdjhyNEpEdHRxbmVFWTlWVERxZndsQm16RGRQTWUyekFqcTVHNG1vNnl3STloT2ljWldGSmVoZGltNUNVMGptWUNoNElrZ2lrS1hjb2RHbmpyWW1aaDlJNVNROTdqdUZYY0Utd0lBell3dmJ1ZmgzUG45bVN2MWpoTXdXVHgzUlpYVjdzT0VveG9ockxMaENmQkNsT2ljYmNiT21KbW56Q2RS?oc=5>

### 1 Analyst Sees Micron at $760. Another Sees $3,000. Why December 17 Will Be a Make-or-Break Day for MU Stock.
- Summary: Wide analyst price target range creates uncertainty; December 17 earnings could be pivotal for Micron’s stock direction.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxNWElER2xMc1VXQXo5Vko2Tm9rU0hyUE0wTTc5TlJFcTFQMG1aRVd3dElqYXJJN0FVeERmLXB4Q3dhZzBoaVk0UEhfeno3MHVjM2l2YUZ0aFB2UHctMWx4a3BjRW5Lcy1IWFVacjg2SDNfelo4T2oyQ0tQRmkwUWQtbnFLSFdySHBfaEhYY1hacFU1LUxRSGJ3TkRGTkpuVlNIc3U1czVXVmxzT25YdmNDZ0x2bHFqY0NmaVViOHI5VFlNUVdERXdZRExlWGhnWEt2MGtieGhwNm9rVm0tQU1oaHJB?oc=5>

### Micron Heads Into Q1 Earnings After A Wave Of Price Target Cuts (NASDAQ:MU)
- Summary: Price target cuts precede Q1 earnings.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPYXZTV05pUnJJU0NmTlAxVUNwSG5zU0ptX1E3c2lpS05jUFc1V29TMDFMeWNNVXNWM2xEWWQ5b3kydDNHbGl4NWM0TWZBV1RvcG5wcFF4VHdJWEZfdG9BMTVoSGFza3pYYlBSeW56dEFuT3F5cTNkMzBENHZRYWZILWtjTGhIYWs4Z1dnMUNRUm9HV1FPMU5OUzVxNE5ZSFVjb0dMY040aw?oc=5>

## CATALYSTS

### Options Traders Snag Micron Stock Options Before Earnings
- Summary: Options activity before earnings indicates market interest.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNWnRnaFBLcFBLMmNFeHBEZEdIcEc4M3d2cnktMUNIYXBWQW5aSzlEUUZVWXMxVFB5dzJ4U3ppY01ZR2RfS3JXenlpTEQzTXRrM1ZNVjlTcDNCNFlySXN4dHRGeVAtOVo3eTNCSVlHYXJIY2FIekd1M0NlcTlpUDliMzdjYmY2N0ZzMEFLaHl5dlJ4UQ?oc=5>

### Micron: The Buyback Party Has Started Ahead Of Q1 FY27 Earnings (NASDAQ:MU)
- Summary: Micron initiates share buyback program ahead of Q1 FY27 earnings release.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPVkJHdUxqUmpqSW42aUlzMHNYSW9UaDVKR0kxV3BNQzYyZndRSUV4M0J4M3ZRd3lKU0RtUmNSMGkzNnJtdnRFVndhN2JUS1RhellyR2lpRFd2akdFLUlVSHNhVHpFMkVFcEM2TmNBYVRoZUZZMEVhSGF6SFJFTmYxVk43SGZISEk1aTVfY0VHQjBTeU00QTdrX042amNFSmFEVEgzb2JR?oc=5>

## RISKS

### Micron Is Down More Than 25% Since Early June, but $1,000 From Five Years Ago Is Still Worth More Than $8,500
- Summary: Stock decline of over 25% since early June.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxORWRueVF2NENCVXdIdk1oS1VjQkJsSy1oLTZSemdJZ3lqRlR1N3llUllXM3VKZkYtVmtTdHlUcFZGNERpZGZ1VW1JdFFQbkhXd01VUS1PbGhRTVlRTjk1Tmxzb05JWjN3UzRGVnBnMHcwY1hFejBUNU0tbW5VYW5mcWVqcnpwMXlWY2QwaWI4V3o1UkdQR25EOTFXQmF5aFY3NThxN0ROb0RHdmg3MXFDUTA0NUFGR29YUUhZUFN0YVJ5VWtpN3JpZFVQc2FrOER2cUVkZlBQc3k2Rl9lSU42eA?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **10.38** | **6.30** | **7.34** | **379.30** | **875,493,982,208.00 USD** | **207.08** |
| WDC | 11.41 | 12.98 | 18.64 | 55.50 | 121,449,185,280.00 USD | 79.12 |
| STX | 27.65 | 35.07 | 20.81 | 61.00 | 121,029,197,824.00 USD | 83.84 |
| NXPI | 19.39 | 5.14 | 12.63 | 19.30 | 62,105,853,952.00 USD | 7.24 |

Peers fetched as_of: 2026-12-14; MU reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-09
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 28,243,000,000.00 USD; period 2026-02-27/2026-05-28; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000023/mu-20260903.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMirgFBVV95cUxPRGxfYUJDVklaQVBqWjJhQ2Q5SnJ3RVJaWTktMnA1dlZVdUppRl85M250Yzk1dWFnb3pJLTF0Nk13Q1JVVmlCemxiSFJ4ZkhvSGtlYnREMGw5MDJzekVWTHRheHRnLWY4TDhxSW9uTWpNMnFDb1lWN3Y4SmJ6c1J2VlpqbXhuUjh1a1FLeEdOYmZ3YUhCVU9ieUtuN3NweFVCYi1nM0hSUnp6c2lWblE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPQkFLRVhiV1RjRVoxQ3VVOFE0Uko0SERwZXRQckZ6ZGl4WVg5Qk5DRnN4cEE4ZDdXZjVhMUlvUnRMcmZ5YXdaMHhFZUY5NjYwb2toVnp4MGJfOXp6d1RHUHdUVXV2a3RxU0otTWxVU2tvUzJQME9FendxVVd4NEdtdmtITzFKSUU4UFNBRlZrUUcyMHduR3kzU3p0MW1NT3JSaDNQSFFSSUNnWW5Sa0k2S21PQ1NRNVU?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOOWt3dnZQX2RLMGU0LVU4SmVrclkyMnBhUVgzVllqMDIyNDRJaDktOXNWNkJGM3p2dmFtSXdhQnA3bTJTbE5jclY0ak5GYm1zNDZ1emFNajlVMUFKYUYzVVNVOTdERDVTNUZXRHFnUHlWS3VSTGlDVUt0T01vTUNDdnVxa0dlMjd2cDJkOXZyMUVEMGZm?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOZGxXczdlWU03cHBWcVVVbGhzVHdJYWdTdXNTbnNMdEpmQkdzTDg4TjlFOHY3eVhwWUpSaWFEbkFDZHlfVzcwY0lTTk10WTJwWW04NzNnYkJISUVzUjFvNHRqaXNHY2JKWmhnOGlkaGRQdzhuMG1WTHg0ZHUtUDhRZTNCWkt6Vm1SbzNETWRCYlZYRE9rMWh6YWFsSnpzWWVnODI1V2RsWGQ?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTE9oS2luMjBScWF1d09jNDNWeGlYeWFLNm44NDFvWFVfaUx1dU1haGNrZmlQcmtRbVU4UmhFV2xzUHJFRmpmejF2WnMtTDlzUVJ5d24xeE9vR25FVmNtQjVHekx2aE5jLXFJZTFHQ0ZaNDlHa0RtMEdpUQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPcGtUbHplUVU4MFpXaG5uTi02LVFIUDBmRUNvRmR2U3hJM1Jpd0ptVVFvcHZOdHktMThkbDQzRjFwbk1hM092Q1lJUUxTY3g3OGJwbHFGVkZ0YjFEQmdLcmFHVWFzNXFQZ25sT24wTVJkVHl6MUV6ZEZPdmhPWW9iRVJGemRzbDFHLVVvY3NIaXZBSjZIWGhJLTgzQUc2elpGanlJTF90cjJMRFF0?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxNMDk3VF9CVklQWFYzVjBkaVhNbXctdXZKX1ljQ2VHdkZRS21DeUJWY1VSSXRsQ3c1NUstYkZoakc2WHBRYlpFbEFsdV9pT3VadE9kWjdrckpqLU41TlI0OTNNeTkyZ20zQVFtZFQyeHA4UmhwYlAxY1Q2bFpJaHpRaHhib0tkRHhlT3FxSzhuSTlHMnZjRTQ0QTlKdEd4Y285TzZDOS1sazFtVWZMU3QxS3BBLUo2Zl80U3kxSmVWZC0tZS1zbkx1V0I3UUh1VUt5dXc?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxQU0MyLVVMa2dCU19tZy1DZVpSbkY5N2xxNnM3R1pUQ2NBUy1DcXoxOXVnRjlwUmR0clhpQ01aSEQ5ZXRSenhfRnBQc0Z5eHVNR0l6MEluUGtnVkV2dVVvV2ZjamYwa2I0YkpycUlITF83eDY0eFNrV0ZqN1RwVGRYVExR?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQUVNYY05Wc1ZEVFN0VHlnQzJ0WDFPc0RJVU5JRU1BcWJKc0RBU3hYUktINUVua256RTZJLWo5bVFzTkVUa1ZUd0VnNHc2V3FnbS14MWRNN0lLaThHZ2RteU9DTUpxUVh1VHY1c21fZXBfV3UxMXRpd3FDVTZzS3pJbk4zN0xvUy1OVFN2QjVfc3lQWkc3N0VZTll3?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPckMzdk9SWFlocWpNYldyODR2MWJhVmgzZzYtRFM3V05nZ2pCX0RkNVFSQWFzOTJDbFM1NFA5dGdUdFNNVEoxQzBhMjFzM3htNzJiWktaWVF1ZURjU0NlbUdDdVZBMWdyRFlFcEtuODFoM3dEMnZxcDlZeDdBcEx0eGpqallrcWRESUdMeEI2VHVQQkNqMlRWVDRtTQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNY2RDYU40anE1aVRXaDN3d0dpYUU0VGRGN214dEFWTl9JR21jb0lIN09pTFRtT2huM1BxV0NmU19SLTViYjdDdXZMRkNhU2VzTDRGTzdNZW1QSVNCZzdvSHN4ajB6Z0xOc3JvR1FtOGRReGhHeTZ0NkhwYnNxZnJIbURydlJLdVFkZUctRlNfX2pqSDllbF9hNDZaa2hJVjhMYVhEZ1F6NllQdmRZNjQ5dQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQam9KelNWT3k0bEFYemtiUHBReU9Za0ZVY09kYXd2dWRtMnNYVEJRN2tadWNKOEdQVHRUVm1rZjdGRGJScXVraXdpR2FjWDdVZVhfYnNVcjdSaTdDcW11c2UtQko3T2JXaDRuWFo1cmpEMUFzZGtXZUJGbGxWOVRmcWxvalhfY0NiVDlocHJWcjZRNGVfakdUancwZ2Q3RC1jTFoxWWc5cXFKSTJ4Y3Qw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxORENxV3A2eTF1RkI5TnNMSTY0aXBLUmt5STFNWUwzSmFLdWhhQzdoRjQ1VFFVZi02UjFJSVJwSmd2YkdPN0xNSHJDSDFrcnRTYlpnYTUtTWFaUG5VOFJ3U3lxb21EcFZONk9JVzBIM0RBRnFDLXdNY3hjdVEwalFmMVgwdVk0cVNXNUZUOTRZRWdwakJxc3c?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQOEdrM0wyZ3BXTm5FQThHUVFNNm5WdklBM3RlLTFJQWJBOUZMRHREcFN1aWxveG5HQlkxQ19zV3lvZ25JLTU1VWZ0VncyWVFsczhKR2xORGdhdlpwTl83MXF5dkFtWlRaLTdNUUp1aVdjT3JIZGpOaUNRdW1TTFlya2s0STl2NTVNZGZra1pxeDY2MTd3dWRVLWZBazNfNEhZdmJ6cTlJbS0tZw?oc=5
- https://news.google.com/rss/articles/CBMi6AFBVV95cUxQQ2Y5SS1keHBFRENaNzUyNXY3UHlCeVVzcE1vVklPQ2dNanNwOGhwbGdNNkxoV1NhaWdyWDVWYnBaYUFjZHEzdjhyNEpEdHRxbmVFWTlWVERxZndsQm16RGRQTWUyekFqcTVHNG1vNnl3STloT2ljWldGSmVoZGltNUNVMGptWUNoNElrZ2lrS1hjb2RHbmpyWW1aaDlJNVNROTdqdUZYY0Utd0lBell3dmJ1ZmgzUG45bVN2MWpoTXdXVHgzUlpYVjdzT0VveG9ockxMaENmQkNsT2ljYmNiT21KbW56Q2RS?oc=5
- https://news.google.com/rss/articles/CBMi4gFBVV95cUxNWElER2xMc1VXQXo5Vko2Tm9rU0hyUE0wTTc5TlJFcTFQMG1aRVd3dElqYXJJN0FVeERmLXB4Q3dhZzBoaVk0UEhfeno3MHVjM2l2YUZ0aFB2UHctMWx4a3BjRW5Lcy1IWFVacjg2SDNfelo4T2oyQ0tQRmkwUWQtbnFLSFdySHBfaEhYY1hacFU1LUxRSGJ3TkRGTkpuVlNIc3U1czVXVmxzT25YdmNDZ0x2bHFqY0NmaVViOHI5VFlNUVdERXdZRExlWGhnWEt2MGtieGhwNm9rVm0tQU1oaHJB?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPYXZTV05pUnJJU0NmTlAxVUNwSG5zU0ptX1E3c2lpS05jUFc1V29TMDFMeWNNVXNWM2xEWWQ5b3kydDNHbGl4NWM0TWZBV1RvcG5wcFF4VHdJWEZfdG9BMTVoSGFza3pYYlBSeW56dEFuT3F5cTNkMzBENHZRYWZILWtjTGhIYWs4Z1dnMUNRUm9HV1FPMU5OUzVxNE5ZSFVjb0dMY040aw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNWnRnaFBLcFBLMmNFeHBEZEdIcEc4M3d2cnktMUNIYXBWQW5aSzlEUUZVWXMxVFB5dzJ4U3ppY01ZR2RfS3JXenlpTEQzTXRrM1ZNVjlTcDNCNFlySXN4dHRGeVAtOVo3eTNCSVlHYXJIY2FIekd1M0NlcTlpUDliMzdjYmY2N0ZzMEFLaHl5dlJ4UQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPVkJHdUxqUmpqSW42aUlzMHNYSW9UaDVKR0kxV3BNQzYyZndRSUV4M0J4M3ZRd3lKU0RtUmNSMGkzNnJtdnRFVndhN2JUS1RhellyR2lpRFd2akdFLUlVSHNhVHpFMkVFcEM2TmNBYVRoZUZZMEVhSGF6SFJFTmYxVk43SGZISEk1aTVfY0VHQjBTeU00QTdrX042amNFSmFEVEgzb2JR?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxORWRueVF2NENCVXdIdk1oS1VjQkJsSy1oLTZSemdJZ3lqRlR1N3llUllXM3VKZkYtVmtTdHlUcFZGNERpZGZ1VW1JdFFQbkhXd01VUS1PbGhRTVlRTjk1Tmxzb05JWjN3UzRGVnBnMHcwY1hFejBUNU0tbW5VYW5mcWVqcnpwMXlWY2QwaWI4V3o1UkdQR25EOTFXQmF5aFY3NThxN0ROb0RHdmg3MXFDUTA0NUFGR29YUUhZUFN0YVJ5VWtpN3JpZFVQc2FrOER2cUVkZlBQc3k2Rl9lSU42eA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
