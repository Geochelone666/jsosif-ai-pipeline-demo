# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:08:57.863458+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 6, 'ai': 10, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 156.6700 |
| Return 1D (%) | 2.7008 |
| Return 1W (%) | 0.8302 |
| Return 1M (%) | -23.4412 |
| Return YTD (%) | -15.7981 |
| Return 1Y (%) | -12.7138 |
| Annualized volatility (%) | 52.3046 |
| Beta vs SPY | 2.4218 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.0142 |
| Downside deviation (rf=0, %) | 31.9452 |
| Sortino (rf=0) | -0.0233 |
| Historical VaR 95% (1D, %) | 4.3052 |
| Historical ES 95% (1D, %) | 5.9994 |
| Correlation vs SPY | 0.6953 |
| Tracking error vs SPY (%) | 43.2319 |
| P/E (trailing) | 15.99 |
| P/B | 13.81 |
| EV/EBITDA | 15.28 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 9.20 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.69 |
| MA50 | 199.4688 |
| Close vs MA50 (%) | -21.4564 |
| MA200 | 202.1267 |
| Close vs MA200 (%) | -22.4892 |
| RSI (14, Wilder) | 41.7641 |
| MACD (12,26) | -14.4431 |
| MACD signal (9) | -15.7877 |
| MACD histogram | 1.3445 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 156.6700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.7008 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.8302 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -23.4412 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -15.7981 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -12.7138 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 52.3046 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.9452 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0233 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3052 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9994 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6953 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.2319 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4218 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0142 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.2031 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6894 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.9854 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.7641 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.3445 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -21.4564 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -22.4892 -> Clearly below the moving-average trend level.

## TAILWINDS

### NVDA Stock Surges 3% as Nvidia Teams Up With SpaceX to Bring AI Supercomputers to Space
- Summary: NVDA Stock Surges 3% as Nvidia Teams Up With SpaceX to Bring AI Supercomputers to Space
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOM1BEM25aRWJRYkFwMmlfb1dPNGVMMGl1NmdIMk03SklpUlRHdFgxZ2Etdy1hVnpncTJ4dkRMMFA5Yndvd2FybW5WajJRZDBld3lzUE5KQ1JiNzNSOXVfcXBrSFFVVEhnZF9nZlZaTTJnT2tHUjBjTGJqbWhXYVBRVnowanpCRDJXc0FiMFU3eVlONzNUWkVROGRUcFdrcHhva1dvVjJfV284eU52MTJ3THJlSnVlNHV6OFR3a011UnYxa2Y0czE0VUsyVmQyXzQ3X3RiUFJn?oc=5>

### Nvidia Stock (NVDA) Rises 1.4% as Chip Stocks Rally (Nov 30)
- Summary: Nvidia Stock (NVDA) Rises 1.4% as Chip Stocks Rally (Nov 30)
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5ueGpsQ2czMG1tQUh5cW5FMXI3cVJjdXRGVnc5SzFBWnpkd083M21GQ2N2Vy1yNi1nV3hBX2lkaDR1WVVkaEUwNW8tNU16LXluTHhzQVJTaVpZZjJ5a0pXSi0zZFBsZngxTTdEN1E2VjVwLXJUOFNNR0xDOFZsd1U?oc=5>

### Nvidia Stock (NVDA) Rises 0.8% to $150.49 (Nov 27)
- Summary: Nvidia Stock (NVDA) Rises 0.8% to $150.49 (Nov 27)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQTU9iM1dVRXE0OHNDbjBKbUVFVmhxaHhJcldYa2hBWmZaVWZMR0hrVzFfNi1GQkdXQThGeFNha1IxYXM0TU9pMlZBTDB4SkE3MjdSWUs2S25jUVNFbEtPUVFuVklzaGJxbGNNTHVjSl9MZG1mQmhsYm9maDlxZ0NZbA?oc=5>

## HEADWINDS

### NVIDIA Falls 19% YTD: Why Investors Should Hold NVDA Stock for Now
- Summary: NVIDIA Falls 19% YTD: Why Investors Should Hold NVDA Stock for Now
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQekNtUnN6Zmk3VFVkd09STEFNOWRMdEZkZGtNYjdweGVoN1hRRnFVbFFZRFZxOXBlc2ZjdC1lVjNFRlp5Nl9vVXRCYk9Kc2ZyX1pJck85T2ZLaDFqVWxJQi1WaVJVT1RMN1RYU2ZLSHBlT3lBWVRRODNQSzhKTTVjTkFjNzJ6SjFCZkMwb2c0YUhMSjQyX040OXVnX0hFa05nYjU3TFBXTjg?oc=5>

## CATALYSTS

### Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Summary: Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5>

### NVDA Stock Faces A $150 Test, Analyst Warns — Here Are The Key Levels To Watch As Jensen Huang Heads To Congress
- Summary: NVDA Stock Faces A $150 Test, Analyst Warns — Here Are The Key Levels To Watch As Jensen Huang Heads To Congress
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_gFBVV95cUxQcG9ZXzQ0Uk44YzN2OWRPc1FlZ0E0TFJqR2l0NHF1RDV5c0tDQU5hakhqdElCbzQyWDUwRllJYW5kWmNXZE1DR1otdXdMSHFnZUNqSmNYdHlsZVVMMXFNalZFak9aSlhwekZHZVdwOU1FVHViemNrZ0M1Snloa0NhYm53VTVVQ0tJWmh3VWdUWEplSU9oTmZDdG14NE93aXZHWVNSSHFtWGZlXzRwT0RUSjh5dklESVJNTF94M2dzQTZaaTNaOTRRRHg3ZTg0OEFsb01TalBrVkF4SVU2Z0lneUNrSHpBcllXRTJEeWw0Q2RoX0JLR2pFLXVVaTVWUQ?oc=5>

### Nvidia: CEO Shake-Up Adds Risk, But Valuation And AI Opportunity Remain Compelling
- Summary: Article discusses CEO changes, noting risks but strong valuation and AI prospects for NVDA.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOZTZpU3U2cGVsVHgxWS1xTWx6QTJ4SmhoeTBtZmttNjdPZ2ppTXlSNWxPQ0hmOFlEbTBUS01WT08xMGdjblotNnZSaUNDVmNlZExnTElvSk0zckJjX3FyUnhhV2Z1MXNwYlBwZ1ViNXJwQTVjYW5zRXVLNi1aNF9NNmx5RGJrT3BPQVplazRIcmlicXM3MGJEaW02X1J1Y1hLLWp4Njd6SzFkcmYyUW93SW1aVmQtRmQwb1dvY1pB?oc=5>

### NVIDIA Is Testing the $150 Floor. Could NVDA Stock Break Below the 52-Week Low of $124.50?
- Summary: NVIDIA’s stock may fall below its 52‑week low, testing a $150 floor.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQQnV4Vk1OLTBfLWQzbnVnWnlrN2pyLTJvYkI2SUtjS0hCdG5IQ2Fwb1JuZk5PWGRBUnpPVFpsTnQxTUZVR0h6cUdTTnk5c0FncWJMWVRta2p0SHlUSjhaNjFGOHVfRlREWm90d0pFcW9VRjdBTFVLQi02a1F2eWNPa0RuaHh2S2NsTzhkbXk1WDduRWliUnFlSFFEQQ?oc=5>

### 3 Vanguard ETFs to Buy for Nvidia (NVDA) Exposure After Today’s Jensen Huang House Interview
- Summary: Investors consider buying Vanguard ETFs after Jensen Huang’s interview.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxObGFSeTNoQTM0Z0pLVFhaTGRLSVN5ZFRwNmxkOGdtNEFaWFpiRDFxeWFla3hOVFE4b2ZjamdjOU5mTFlTbDdlTkQtdG44VUJiVmdjWGFTVHVWVk4tWnFvd3Z1eGZvc2hGQXlObjY1WTdSMVZtTjIxWVlMUXQ3V3hhS2RfeldMa2RuVEFOam9RakgyVnQxaHdIWXVLeC1TVVhndE9fYUMyMl9ORTE3YjhqYi0zejVnMUE3cXdn?oc=5>

### NVDA Stock Alert: What to Know as Nvidia Places New Compliance Chief Under Jensen Huang
- Summary: NVIDIA appoints a new compliance chief under CEO Jensen Huang.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQbXBVLTNKZnpzcVR4UG9fdzR5aG1BdXJJYkt2aVY2NFhFZ0pzQjlUS3RvOExQRXNZUko2QmNtMkJUVDFtVDllN2ZCQ2FwMW0tdWdoVmxULVh4LXJITGlrak1ka2g5R21uSGNzLUlVMExWbFFmZWxEXzJSc1BSUThYVklWMF9PejNlN01kcnB4RHJiRWZYMjNaNA?oc=5>

### Own Nvidia by Dec. 2 to Qualify for Its Dec. 23 Dividend. Here's How Many Shares You'd Need for $1,000 in Yearly Dividends.
- Summary: Investors can qualify for NVDA’s Dec. 23 dividend by owning shares before Dec. 2, requiring a specific number of shares for $1,000 annual dividends.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi9wFBVV95cUxPakZKWDFnRkIwdVZFUnNfYk1xUzdaQmhhcjJoWGx6d0k3ZVhyZk42WXE1TmRZMUFUUFRjdzlSWWR6NHJ6NHUtS1loeHVBU2hTYlBsTHVXV3NDYkpMa2I1MG9icWFjeHdzYTc3RVpCelVNWFdZNFlDbWdhRUxuSnpSUGg4RzB1MTQ5cko1OFFUYU1VU0JKaW4xRTFBSUlMSVBEQzcyMDB1RUVNUW1URE5zU0IxT3VMM0RHMG1ZOEpKZ0ZULVBxZFNmT3hVWkY4RmxSTXpHRjhCY0JiYWVrRnNtZDM2c01hazlhYV9PdHpCb2tMbEVOOWw0?oc=5>

### Nvidia, AI Trade Helping Stock Futures Start December Strong
- Summary: NVDA’s AI-related trades are boosting stock futures, indicating positive momentum for the company’s shares in December.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQRGJaajJlemlzUUR1dW93UUpLQ1JTY2NKR3I3aFNXMjlVcFIzOWYtaDhJZ2ItRE9uX0pKdUxKdVQ2SkdUZndJeURjalljczVod24wckN2aVhfUUY2Wmk2QUZTRElPbnVRdEJqbUtsUjdZWFQ5RWM3UDhLN2xVbWRJdnFmMXFLLVlheVplVEo0V3FnZ2VfTVdhUFJ5bkNCRGJWZWNRN2VsRHJqRU5vWXB3clJrVU5URy1QZUI4ZQ?oc=5>

### Why Is Nvidia (NVDA) Tied To A $44 Billion Space AI Build?
- Summary: NVDA is involved in a $44B space AI project, highlighting its expansion into aerospace AI technologies.
- Date: 2026-11-29 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNNFgxVXNGN1kydkYwbmVuQTlHV0g1elZKMWNYenhJdjZjUVJLSkM2b1hzZHBCcWEtcWtLR0xraDBmSVJSRDlwWUI1U1JPcDltblNwRnZPOXduYW1pbUk1U3ZkanFfU3BQYjdDY3ZPMHZYZWh1cE44QWVOS04zVFJRSmt3M1pCaVJmZkh2dkZaZ2g?oc=5>

### Trump Reportedly ‘Serious’ About US Stake In Nvidia Ahead Of Jensen Huang’s Capitol Hill Appearance
- Summary: Trump’s interest in a US stake in NVDA precedes CEO Huang’s Capitol Hill testimony, suggesting potential regulatory scrutiny.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQQTZ0N09UQUkySXF0Zy12by0tQlU1aFVsN3BsX0tMS0NJbHVBZEpGTlIzbjhUOTZjRjhFazVFbDVIYUl0Tm8ydHBKTG1EQks1SThSSnV3eGVSVm4waTBRbC1WOEJoTnp6R1BScjFudkFMNWlwR3RPZmlSQVRHbEFIUkx6OFBMTWpFUUFOWEFyUWJ3STZ1dUotMEFET1U5bDQ?oc=5>

### Nvidia Just Had Its Best Day Since 2003. History Says This Is What Happens Next.
- Summary: NVDA’s stock reached its highest level since 2003, signaling a potential trend reversal and future upside.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPNXNaSUZ4ekJ5SU9zMmJDb1NXRkdIeXJOMHhaeXJkbHV5NWRmN3JrUU9qekUxcXFQT3VfdXJyV3dyWEV3eEItNEJIS1RqN2g3SFJmX1FFSlZ4SElzT0FaaVpSVXFHSUNPRDFHOURiR1dHaHdRUjZHR1lEM2xuQXZ6N2RMR1JuLUEyUHlmWnMyMDRnWWY3NjJGY0pXOG45Uk85UHZpZ203elBQMktIWUViS1lsTHdlTzR2VFdXekNR?oc=5>

## RISKS

### UPDATE IN LAWSUIT: Extended Time Frame - Investors With Losses of Over $1 MILLION in NVIDIA Corporation (NASDAQ: NVDA) Shares Purchased Between December 19, 2024 and November 8, 2026 Should Contact the Shareholders Foundation
- Summary: Lawsuit extended, affecting investors with significant losses.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi5gJBVV95cUxPV2diVURLdmUzMVd2OUlReWM1QmFyZ2NNUjNoQmp3WnpEUWh2S2UxTzBLOVpOWmtWM1FBZEpWTm9DRnhDdHgtaERVQ1RpY3pNbnRIVGpJbmV6RTlGeFVSVzVZdnhMRGFJZmZYYXVvWHBOMzdfNkY2MUh2UnlOcE1HMHpUc2tuM1VKYXZhdnEtd25lcThGWUFWVUx6S2t2SWtua0Nwcm56THAyZ20wbldlM0NIc21XS1RBaHYySjduVWpwU2MxRmUwSFlRUkhhSXBiUWVzSnVscm11YzNIajIxc0R2S1ozd0JVTVZfYWt0eTkyWk5zQkdxdG1yUUIzRzJkUDgyRWpoTW9GNTVBOHg0V2h2cXNqY0taa0FndE40MFFEVzVoMm9PRHJ2a1dGQmdZdmVNbGh4T25tT29GenUwMjZka0NpRG41Q0pyT1pheWpiaFQtRjBiVGdWR3pIZzd4bHdqc3VR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **15.99** | **13.81** | **15.28** | **103.20** | **3,690,144,727,040.00 USD** | **-12.71** |
| AMD | 99.48 | 11.16 | 67.66 | 44.70 | 770,524,053,504.00 USD | 111.00 |
| AVGO | 43.88 | 16.45 | 31.91 | 85.50 | 1,640,123,727,872.00 USD | -10.80 |
| INTC | N/A | 2.85 | 18.04 | 20.90 | 327,669,743,616.00 USD | 56.31 |

Peers fetched as_of: 2026-12-01; NVDA reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-08-26
- Revenue (latest available single quarter): 96,221,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 59,688,000,000.00 USD; period 2026-04-27/2026-07-26; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000075/nvda-20260726.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOM1BEM25aRWJRYkFwMmlfb1dPNGVMMGl1NmdIMk03SklpUlRHdFgxZ2Etdy1hVnpncTJ4dkRMMFA5Yndvd2FybW5WajJRZDBld3lzUE5KQ1JiNzNSOXVfcXBrSFFVVEhnZF9nZlZaTTJnT2tHUjBjTGJqbWhXYVBRVnowanpCRDJXc0FiMFU3eVlONzNUWkVROGRUcFdrcHhva1dvVjJfV284eU52MTJ3THJlSnVlNHV6OFR3a011UnYxa2Y0czE0VUsyVmQyXzQ3X3RiUFJn?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5ueGpsQ2czMG1tQUh5cW5FMXI3cVJjdXRGVnc5SzFBWnpkd083M21GQ2N2Vy1yNi1nV3hBX2lkaDR1WVVkaEUwNW8tNU16LXluTHhzQVJTaVpZZjJ5a0pXSi0zZFBsZngxTTdEN1E2VjVwLXJUOFNNR0xDOFZsd1U?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQTU9iM1dVRXE0OHNDbjBKbUVFVmhxaHhJcldYa2hBWmZaVWZMR0hrVzFfNi1GQkdXQThGeFNha1IxYXM0TU9pMlZBTDB4SkE3MjdSWUs2S25jUVNFbEtPUVFuVklzaGJxbGNNTHVjSl9MZG1mQmhsYm9maDlxZ0NZbA?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQekNtUnN6Zmk3VFVkd09STEFNOWRMdEZkZGtNYjdweGVoN1hRRnFVbFFZRFZxOXBlc2ZjdC1lVjNFRlp5Nl9vVXRCYk9Kc2ZyX1pJck85T2ZLaDFqVWxJQi1WaVJVT1RMN1RYU2ZLSHBlT3lBWVRRODNQSzhKTTVjTkFjNzJ6SjFCZkMwb2c0YUhMSjQyX040OXVnX0hFa05nYjU3TFBXTjg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxQcG9ZXzQ0Uk44YzN2OWRPc1FlZ0E0TFJqR2l0NHF1RDV5c0tDQU5hakhqdElCbzQyWDUwRllJYW5kWmNXZE1DR1otdXdMSHFnZUNqSmNYdHlsZVVMMXFNalZFak9aSlhwekZHZVdwOU1FVHViemNrZ0M1Snloa0NhYm53VTVVQ0tJWmh3VWdUWEplSU9oTmZDdG14NE93aXZHWVNSSHFtWGZlXzRwT0RUSjh5dklESVJNTF94M2dzQTZaaTNaOTRRRHg3ZTg0OEFsb01TalBrVkF4SVU2Z0lneUNrSHpBcllXRTJEeWw0Q2RoX0JLR2pFLXVVaTVWUQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOZTZpU3U2cGVsVHgxWS1xTWx6QTJ4SmhoeTBtZmttNjdPZ2ppTXlSNWxPQ0hmOFlEbTBUS01WT08xMGdjblotNnZSaUNDVmNlZExnTElvSk0zckJjX3FyUnhhV2Z1MXNwYlBwZ1ViNXJwQTVjYW5zRXVLNi1aNF9NNmx5RGJrT3BPQVplazRIcmlicXM3MGJEaW02X1J1Y1hLLWp4Njd6SzFkcmYyUW93SW1aVmQtRmQwb1dvY1pB?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQQnV4Vk1OLTBfLWQzbnVnWnlrN2pyLTJvYkI2SUtjS0hCdG5IQ2Fwb1JuZk5PWGRBUnpPVFpsTnQxTUZVR0h6cUdTTnk5c0FncWJMWVRta2p0SHlUSjhaNjFGOHVfRlREWm90d0pFcW9VRjdBTFVLQi02a1F2eWNPa0RuaHh2S2NsTzhkbXk1WDduRWliUnFlSFFEQQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPdTh0R0d6TEtGdHV5dkpUQU00TmZSelkteUV6aE5qUEllZ2V6dHRGeHVERkV4OWkxSk42MmNIR1pDNXo4bkl6OEpXU3pUQWFyYVVCSzFDQUlfWUJDanNFQkdtNnlaMnBScFVVVFU1cnpZa3htWjlRYnc4d0tfN2JCZjdkSzVSTW1EZUNyZHItM1MxTTdUZGlYOU1vb0hFV1g1c2tSbTlsSk5kUWxUNU1mMG1nX3dxX2d3MEdTQkNWSTJsNUZRYUl6b3NB?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxObGFSeTNoQTM0Z0pLVFhaTGRLSVN5ZFRwNmxkOGdtNEFaWFpiRDFxeWFla3hOVFE4b2ZjamdjOU5mTFlTbDdlTkQtdG44VUJiVmdjWGFTVHVWVk4tWnFvd3Z1eGZvc2hGQXlObjY1WTdSMVZtTjIxWVlMUXQ3V3hhS2RfeldMa2RuVEFOam9RakgyVnQxaHdIWXVLeC1TVVhndE9fYUMyMl9ORTE3YjhqYi0zejVnMUE3cXdn?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQbXBVLTNKZnpzcVR4UG9fdzR5aG1BdXJJYkt2aVY2NFhFZ0pzQjlUS3RvOExQRXNZUko2QmNtMkJUVDFtVDllN2ZCQ2FwMW0tdWdoVmxULVh4LXJITGlrak1ka2g5R21uSGNzLUlVMExWbFFmZWxEXzJSc1BSUThYVklWMF9PejNlN01kcnB4RHJiRWZYMjNaNA?oc=5
- https://news.google.com/rss/articles/CBMi9wFBVV95cUxPakZKWDFnRkIwdVZFUnNfYk1xUzdaQmhhcjJoWGx6d0k3ZVhyZk42WXE1TmRZMUFUUFRjdzlSWWR6NHJ6NHUtS1loeHVBU2hTYlBsTHVXV3NDYkpMa2I1MG9icWFjeHdzYTc3RVpCelVNWFdZNFlDbWdhRUxuSnpSUGg4RzB1MTQ5cko1OFFUYU1VU0JKaW4xRTFBSUlMSVBEQzcyMDB1RUVNUW1URE5zU0IxT3VMM0RHMG1ZOEpKZ0ZULVBxZFNmT3hVWkY4RmxSTXpHRjhCY0JiYWVrRnNtZDM2c01hazlhYV9PdHpCb2tMbEVOOWw0?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQRGJaajJlemlzUUR1dW93UUpLQ1JTY2NKR3I3aFNXMjlVcFIzOWYtaDhJZ2ItRE9uX0pKdUxKdVQ2SkdUZndJeURjalljczVod24wckN2aVhfUUY2Wmk2QUZTRElPbnVRdEJqbUtsUjdZWFQ5RWM3UDhLN2xVbWRJdnFmMXFLLVlheVplVEo0V3FnZ2VfTVdhUFJ5bkNCRGJWZWNRN2VsRHJqRU5vWXB3clJrVU5URy1QZUI4ZQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNNFgxVXNGN1kydkYwbmVuQTlHV0g1elZKMWNYenhJdjZjUVJLSkM2b1hzZHBCcWEtcWtLR0xraDBmSVJSRDlwWUI1U1JPcDltblNwRnZPOXduYW1pbUk1U3ZkanFfU3BQYjdDY3ZPMHZYZWh1cE44QWVOS04zVFJRSmt3M1pCaVJmZkh2dkZaZ2g?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQQTZ0N09UQUkySXF0Zy12by0tQlU1aFVsN3BsX0tMS0NJbHVBZEpGTlIzbjhUOTZjRjhFazVFbDVIYUl0Tm8ydHBKTG1EQks1SThSSnV3eGVSVm4waTBRbC1WOEJoTnp6R1BScjFudkFMNWlwR3RPZmlSQVRHbEFIUkx6OFBMTWpFUUFOWEFyUWJ3STZ1dUotMEFET1U5bDQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPNXNaSUZ4ekJ5SU9zMmJDb1NXRkdIeXJOMHhaeXJkbHV5NWRmN3JrUU9qekUxcXFQT3VfdXJyV3dyWEV3eEItNEJIS1RqN2g3SFJmX1FFSlZ4SElzT0FaaVpSVXFHSUNPRDFHOURiR1dHaHdRUjZHR1lEM2xuQXZ6N2RMR1JuLUEyUHlmWnMyMDRnWWY3NjJGY0pXOG45Uk85UHZpZ203elBQMktIWUViS1lsTHdlTzR2VFdXekNR?oc=5
- https://news.google.com/rss/articles/CBMi5gJBVV95cUxPV2diVURLdmUzMVd2OUlReWM1QmFyZ2NNUjNoQmp3WnpEUWh2S2UxTzBLOVpOWmtWM1FBZEpWTm9DRnhDdHgtaERVQ1RpY3pNbnRIVGpJbmV6RTlGeFVSVzVZdnhMRGFJZmZYYXVvWHBOMzdfNkY2MUh2UnlOcE1HMHpUc2tuM1VKYXZhdnEtd25lcThGWUFWVUx6S2t2SWtua0Nwcm56THAyZ20wbldlM0NIc21XS1RBaHYySjduVWpwU2MxRmUwSFlRUkhhSXBiUWVzSnVscm11YzNIajIxc0R2S1ozd0JVTVZfYWt0eTkyWk5zQkdxdG1yUUIzRzJkUDgyRWpoTW9GNTVBOHg0V2h2cXNqY0taa0FndE40MFFEVzVoMm9PRHJ2a1dGQmdZdmVNbGh4T25tT29GenUwMjZka0NpRG41Q0pyT1pheWpiaFQtRjBiVGdWR3pIZzd4bHdqc3VR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
