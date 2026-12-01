# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:33:09.824685+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 16, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-11-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 152.5500 |
| Return 1D (%) | 1.3689 |
| Return 1W (%) | -7.5735 |
| Return 1M (%) | -25.4545 |
| Return YTD (%) | -18.0124 |
| Return 1Y (%) | -13.6071 |
| Annualized volatility (%) | 52.3386 |
| Beta vs SPY | 2.4191 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.0663 |
| Downside deviation (rf=0, %) | 32.0091 |
| Sortino (rf=0) | -0.1084 |
| Historical VaR 95% (1D, %) | 4.3086 |
| Historical ES 95% (1D, %) | 5.9994 |
| Correlation vs SPY | 0.6945 |
| Tracking error vs SPY (%) | 43.2758 |
| P/E (trailing) | 17.00 |
| P/B | 14.31 |
| EV/EBITDA | 14.87 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 9.53 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.60 |
| MA50 | 200.8830 |
| Close vs MA50 (%) | -24.0603 |
| MA200 | 202.2553 |
| Close vs MA200 (%) | -24.5755 |
| RSI (14, Wilder) | 39.3229 |
| MACD (12,26) | -15.5673 |
| MACD signal (9) | -16.1238 |
| MACD histogram | 0.5565 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 152.5500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.3689 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.5735 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -25.4545 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -18.0124 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -13.6071 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 52.3386 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.0091 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1084 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3086 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.9994 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6945 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 43.2758 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4191 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0663 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.5313 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5968 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.0000 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.3229 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5565 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -24.0603 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -24.5755 -> Clearly below the moving-average trend level.

## TAILWINDS

### How NVDA Stock Rises To $235?
- Summary: Stock price climbs to $235, indicating positive market sentiment.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOUS1mRGtoWk5mOXlsY1ZLa2V0bW81UjlQOWpDMk5kbHNJaGdZbW5Gc3hBYVZRb2MyRURhd3Vqei13V2lDc1NqT1dvdEJEdjhNU05td3ptOHc2bDdOMU5Gc1ZUS1luQmhCc3l0SFVpdkMxR3dNUjMtQnhhWUFXMDFnaGdLWGpCZFFySUtQMUFGR2hndw?oc=5>

## HEADWINDS

### NVIDIA Just Dropped 31% in a Month. Will NVDA Stock Hit $125 or $200 First?
- Summary: NVIDIA Just Dropped 31% in a Month. Will NVDA Stock Hit $125 or $200 First?
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNM1Bja1BxWDc0aEdqbmV4Q01STV9qcTFZd1JpN2N1Rlp3N0dCclpxOEtKUEN2ODlrRVgtaHljYXlweHgtbjdfUDZ0dlZjdkw0anFSSF9ZajhUV1RjZGNnZzFnVVl3TUtOVXVXdi02a3psbW9Gb3Y3ZTdPdmN6MUlaV1E3ZDV3OUlPVWlGNGZRMm12NWI2WUhzU21MTDhsZUVzcW1mNzhVMUo1RGllMlJ6bUlyc0M?oc=5>

### NVIDIA Is Down 28% in a Month Despite Cathie Wood’s 25% Return Forecast as Jensen Huang Heads to Congress: Is NVDA Stock a Buy or Sell Now?
- Summary: Shares fell 28% amid political and analyst expectations, signaling a negative market move.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOOVJqbTRBUHN3YnVzOXpxdEVCTTB3TjlhclFZT1JvQUxLNXpQVGxwRGlDeTN4dXpUNWtOM1g5c05hRFkzUzN6N2dXX0M1dmRvdW9xSzNWYlM0aXdLUExSNkdBeUpRTzRETFBrRTRCOW1Hc0oyVklHaF9jYi1BNWtMbTZ1V3VKenNOUE5hVDhkME1RdGwyNlc4ZQ?oc=5>

### Nvidia Stock: The Selloff Is Overdone - Above-Average Gains Ahead (NASDAQ:NVDA)
- Summary: Selloff deemed overdone, suggesting future gains.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNWlBjQnNzNTNxckhNclFFN244T0RYbUFUM3l4NDJCbXhtNmJaRlFMOW1IYXBuSl8weUZHWHZFLWY1b0RLZ1ExSUhGeFp5V1hGcWlOMGxOLVlqUFY5WksxY0duSTRQejFMUHl1ZllnY1hvdGFnQnV2Z3VRZWZhQ2NSZkRVUG1zV1hPVlItS1pGeS0wWUxTVG5vX1FueU16RDFIZ09tOWpn?oc=5>

## CATALYSTS

### Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Summary: Nvidia (NVDA) Stock Fair Value Falls After Analysts Reassess Leadership And Regulatory Risks
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5>

### Jensen Huang Is Back. Nvidia’s (NVDA) Bull Case Remains
- Summary: Bull case for NVDA remains strong, indicating potential upside.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPNlZGTzVZUW5pNEFCczVoQjZCY1YxNzJqMU5VZE1HT1R3TnZkY0ZpUnl6d1RZd0xUTWdJakpYMDBPZUx1eGNFN3RpakgwY2tiVDdoWS1Ud1pVVS1KY3NLZFRLV1ZoVTZmZV9UWG9YaHJBLW9MY09kMFp4Qk1LLWFGdERCMkp1cndRMGRPVWlBZzVMT2NFdUNxSVhn?oc=5>

### Jensen Huang Is Back as Nvidia CEO. His $500 Billion AI Financing Plan Still Hasn’t Deployed a Single Dollar. What It Means for NVDA Stock.
- Summary: Huang returns as CEO; AI financing plan pending deployment, raising questions about future capital strategy.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigJBVV95cUxPVjhFV25qTkx1YnVKRXoxY0lKZkNWZWhtd3JUZ3VnRUlsZkNiNkpIOThmVFVqbnBjczgxVnY3TnQ2Z0FRcWMtRUQ2LTE2X0hnaXZVcHBVMm9mU0lyZEhMMV9KaDRCNnhYSEtVWkxQQ21vaGVtYVVHbFAyQTB5YklzbnA0eTJ4eWotSUJnaFZYTnVDN1lQUDVleWVSRjFnMjRfbnZjVHFmckZ5LUpIU25LUmFPQUhxOF9SbFN3cVdRMnAwbTNWUUI1RFlpZjVCQkFwWXRlTlZWUW1GS04wMGJNR2h4MVBuTWg0NzFKYkRCcXN3UTZMYmRWUUpFYmpWRDdLVlFIazQyaVdjUQ?oc=5>

### Nvidia Gets Another Trump Boost. It’s Not Enough to Overcome the Congressional Overhang.
- Summary: Political support for Nvidia noted, but deemed insufficient to offset congressional concerns.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE9pdVAySm9hblJGNzR4dUZYMnJtMnZzbnI4YkhmVmxyaVVLVVZuZ0pkaV9qY01sX09tbmNqTUp4VzVVWnhtNEZXVHFhamJQMjBveUNhWWxNX290dVROODNjc0lNTENFd0h0NldWTjNlX3FRU1E4WVdzQTV5alA?oc=5>

### Should You Buy Nvidia Stock Now That Jensen Huang Is Back?
- Summary: Investors consider buying Nvidia shares amid CEO return.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOUmF3VEVLT29CRHNqTnl2RGF1VEh6cUxTVzlvMjA5aWJtWnNzcVJNdl9LWktDclRUUUIwVWVsMzZQTzNCZmEtbERyaWRNSER2WmoyelFLcUhQenVhZTNsNko4Wk8zMjdWc1huaTRvQ3NuWFotQ0pyTnRxT04yOGxjMnRrTWp2UWt3YlB5c0kzODU1d0RLTTQw?oc=5>

### Here’s How Much Traders Expect Nvidia Stock to Move This Week
- Summary: Analysts forecast weekly price movement for Nvidia shares.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOZngxUXFvY0YwUTBYTFY1ME5IWlJPTkVYU2xJZVBQR3lSa19FRVFkNjJuZG1qX0FDTU9zS0Q2YXFldVNlMjdLQzREc2ZSMGp5MjNPTTdFRmFsT2wzckdqRl9aNFJnRnlrMHlBYW10RGJrSkhINWJxZktoUmxUS2VhbHdRUjlWaWFEYXZUZmhVVEI5MDhvODM0bFhaZ2tnU0VMemdCQlZzTQ?oc=5>

### Morgan Stanley adjusts its investment strategy for the semiconductor sector, replacing NVIDIA (NVDA.US) with Broadcom (AVGO.US) as its top pick. The $505 price target implies an upside potential of over 61%.
- Summary: Morgan Stanley shifts top pick from NVDA to Broadcom, citing a $505 target and 61% upside potential.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQRm9sZVJRenhCN3lubnJPUE14UDZsNERIaTNrX1Q5ZDRxNUdnUlVUUTdxamY1NGx3ek5aaTJVLTZOMENObF95NS16ZnhVM0hwUDVzOEVoS19PMnZta3dIaVFBS1BqVkNkcVVVLXpOeWkzb2xUOE54UkxXV2JfaUlxR1hwS01jMWNYaV9zVVdMTnZuNEw4RFpOenRMSnJxalZXcEZoT2xQT3BNalFwcjdfNG5zcGgwUVc2TUtN?oc=5>

### AMD Versus NVDA Stock: AMD Is Coming For Nvidia’s AI Crown In 2027, Says Beth Kindig — Analyst Sees Two Chipmakers Heading For A Showdown
- Summary: Analyst predicts AMD will challenge NVDA for AI dominance by 2027.
- Date: 2026-11-29 | Impact: medium | Horizon: long | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPSGZNSU9GU1pCRTU4cDBnNDJ0M3R4V3BodlFUbnlEbUhyamlURXp3dVFrZVVWUlhDZTdsYnRHZHlsZXdKSHoxTEpIWEd2MjExVVV1WlBBaENrbkZ0TUVEMTFleEpMLVJReU9uX3YzcDdSZm1UQmxEZFhKR21OZEVlVXJTWWdfUTlCZ1A4U2hOU29BdlVt?oc=5>

### After Jensen Huang's Return as CEO, Here's My Prediction for Nvidia Stock by the End of the Year
- Summary: Author forecasts NVDA stock performance following CEO Jensen Huang’s return.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxPZUpVY0xtcjdCcFNTZFE5emRXQW5jWXQyM3VEU0xFWnVRdzVVVkNDZjJQU0V1NzA0d1ZIMjRpbjdhVEt6eWdqSkgwMG91Z2lGUkRjaGM1V0xKREVNejFaSzBWVHVFRGtacmJrZldQbWdMVlFiSXVIZmlnUlRiUlB6ZVNHeUFSenNtVEZxcUZLZVp3NzlFVUxfNjc3OERoY2NPLWt1VnNsU05CREhUeFV2UzI0TkFKWjl5aElSWm5ZT2VQWlZBTkZ3ZDhQSm1uS3Niamc?oc=5>

### Nvidia: CEO Shake-Up Adds Risk, But Valuation And AI Opportunity Remain Compelling
- Summary: Article discusses CEO changes, noting risks but strong valuation and AI prospects for NVDA.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOZTZpU3U2cGVsVHgxWS1xTWx6QTJ4SmhoeTBtZmttNjdPZ2ppTXlSNWxPQ0hmOFlEbTBUS01WT08xMGdjblotNnZSaUNDVmNlZExnTElvSk0zckJjX3FyUnhhV2Z1MXNwYlBwZ1ViNXJwQTVjYW5zRXVLNi1aNF9NNmx5RGJrT3BPQVplazRIcmlicXM3MGJEaW02X1J1Y1hLLWp4Njd6SzFkcmYyUW93SW1aVmQtRmQwb1dvY1pB?oc=5>

### A Once-in-a-Generation Opportunity: Here's Why I'm Buying Nvidia Stock Now
- Summary: Investor highlights NVDA as a unique buying opportunity.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxPUW9ZZXdvU0tDbmhjSFlMOVpxTEU0X1FnNE95Sl91RTdjWlVZSWp5al9WS2dnMWtzOTk2SUpwMmlsQTU3OGFsUXFSYm9QVDZNaTF3UE1zdmhHWWFMeWowdUFmOHQ3UkxsdFBpcTB2YUFuTkRuTnVtY0xwT1E1MnBqU2VUZEJONkFUZ1dTSjNxMlBxbU9DeExkNXBhNjJUQzJIOEYwejRTRlVZM2ZCQTlIRUpORHNyWlE?oc=5>

### Nvidia Vaults Higher As Jensen Huang Returns As CEO; Is Nvidia Stock A Sell Now?
- Summary: Nvidia shares rise after CEO Jensen Huang returns, prompting speculation on stock valuation and potential sell signals.
- Date: 2026-11-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPVDN0OTZ2VUpyYWZPcDFwa2dsSWJtakNDQ0dqM2lrdEgwd0dKOXdzM3MwNTlVUDNZMmg0V0hOcVY5WDRaWEVteDNUdTdzSGEySmZmYWd5MWliZnVKOU8ySnh2TVp4MTJvWkpERTJNclF0OW1Ic0F6M2FVMjN5ajluV1BqVWg4OGtHWndWYQ?oc=5>

## RISKS

### "AI Stock Guru" Turns Bearish on NVIDIA (NVDA.US): Component Costs Squeeze Gross Margins, "Current Model Won't Last More Than a Few Years"
- Summary: Analyst bearish due to cost pressures and model sustainability concerns.
- Date: 2026-11-30 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOMmpOMmxyc1BzNk9JcFhKNVNpSlc3NWliN3NUR2x0YVBKeXowTERGODNlZU9sc01pV3lGZ2d3blozMUN2SUhvQWVSZGRMQmg4WUZLY0hCSm1XVDBQR21vTnF1VE8xOFhVTEJNX3FEYzZ1VjB2TlZxQjlNT1d0ZnVXYjFhRjFpdGlCZmJFano3RzMyYUtpS2IwZFlpYzFwSUstcTFMa2F0Zw?oc=5>

### UPDATE IN LAWSUIT: Extended Time Frame - Investors With Losses of Over $1 MILLION in NVIDIA Corporation (NASDAQ: NVDA) Shares Purchased Between December 19, 2024 and November 8, 2026 Should Contact the Shareholders Foundation
- Summary: Lawsuit extended, affecting investors with significant losses.
- Date: 2026-11-30 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi5gJBVV95cUxPV2diVURLdmUzMVd2OUlReWM1QmFyZ2NNUjNoQmp3WnpEUWh2S2UxTzBLOVpOWmtWM1FBZEpWTm9DRnhDdHgtaERVQ1RpY3pNbnRIVGpJbmV6RTlGeFVSVzVZdnhMRGFJZmZYYXVvWHBOMzdfNkY2MUh2UnlOcE1HMHpUc2tuM1VKYXZhdnEtd25lcThGWUFWVUx6S2t2SWtua0Nwcm56THAyZ20wbldlM0NIc21XS1RBaHYySjduVWpwU2MxRmUwSFlRUkhhSXBiUWVzSnVscm11YzNIajIxc0R2S1ozd0JVTVZfYWt0eTkyWk5zQkdxdG1yUUIzRzJkUDgyRWpoTW9GNTVBOHg0V2h2cXNqY0taa0FndE40MFFEVzVoMm9PRHJ2a1dGQmdZdmVNbGh4T25tT29GenUwMjZka0NpRG41Q0pyT1pheWpiaFQtRjBiVGdWR3pIZzd4bHdqc3VR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **17.00** | **14.31** | **14.87** | **103.20** | **3,821,745,733,632.00 USD** | **-13.61** |
| AMD | 93.35 | 10.48 | 62.37 | 44.70 | 723,048,660,992.00 USD | 96.65 |
| AVGO | 42.56 | 15.96 | 30.30 | 85.50 | 1,590,812,213,248.00 USD | -18.92 |
| INTC | N/A | 2.78 | 17.11 | 20.90 | 319,325,208,576.00 USD | 45.96 |

Peers fetched as_of: 2026-11-30; NVDA reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMikgFBVV95cUxOUS1mRGtoWk5mOXlsY1ZLa2V0bW81UjlQOWpDMk5kbHNJaGdZbW5Gc3hBYVZRb2MyRURhd3Vqei13V2lDc1NqT1dvdEJEdjhNU05td3ptOHc2bDdOMU5Gc1ZUS1luQmhCc3l0SFVpdkMxR3dNUjMtQnhhWUFXMDFnaGdLWGpCZFFySUtQMUFGR2hndw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNM1Bja1BxWDc0aEdqbmV4Q01STV9qcTFZd1JpN2N1Rlp3N0dCclpxOEtKUEN2ODlrRVgtaHljYXlweHgtbjdfUDZ0dlZjdkw0anFSSF9ZajhUV1RjZGNnZzFnVVl3TUtOVXVXdi02a3psbW9Gb3Y3ZTdPdmN6MUlaV1E3ZDV3OUlPVWlGNGZRMm12NWI2WUhzU21MTDhsZUVzcW1mNzhVMUo1RGllMlJ6bUlyc0M?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOOVJqbTRBUHN3YnVzOXpxdEVCTTB3TjlhclFZT1JvQUxLNXpQVGxwRGlDeTN4dXpUNWtOM1g5c05hRFkzUzN6N2dXX0M1dmRvdW9xSzNWYlM0aXdLUExSNkdBeUpRTzRETFBrRTRCOW1Hc0oyVklHaF9jYi1BNWtMbTZ1V3VKenNOUE5hVDhkME1RdGwyNlc4ZQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNWlBjQnNzNTNxckhNclFFN244T0RYbUFUM3l4NDJCbXhtNmJaRlFMOW1IYXBuSl8weUZHWHZFLWY1b0RLZ1ExSUhGeFp5V1hGcWlOMGxOLVlqUFY5WksxY0duSTRQejFMUHl1ZllnY1hvdGFnQnV2Z3VRZWZhQ2NSZkRVUG1zV1hPVlItS1pGeS0wWUxTVG5vX1FueU16RDFIZ09tOWpn?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQMm9pLVhQZmpyYU9BaFMzX1hIRk1jdDNIblcxQXFHVjh3SXZhZUFlRVhNRmhNaDlZYkJFVUotS3Bvbm53VGYzbjIwcUYwdVhHbzJEWWhWdG5jdjlmN1IwWTg3UlZ2TmNFR3YxWTZ2dFdQU21kMkFydFBTTERwXzNuLVZOV2VpTkU1d3oxaUdOYTk0eS0yejVDMw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPNlZGTzVZUW5pNEFCczVoQjZCY1YxNzJqMU5VZE1HT1R3TnZkY0ZpUnl6d1RZd0xUTWdJakpYMDBPZUx1eGNFN3RpakgwY2tiVDdoWS1Ud1pVVS1KY3NLZFRLV1ZoVTZmZV9UWG9YaHJBLW9MY09kMFp4Qk1LLWFGdERCMkp1cndRMGRPVWlBZzVMT2NFdUNxSVhn?oc=5
- https://news.google.com/rss/articles/CBMiigJBVV95cUxPVjhFV25qTkx1YnVKRXoxY0lKZkNWZWhtd3JUZ3VnRUlsZkNiNkpIOThmVFVqbnBjczgxVnY3TnQ2Z0FRcWMtRUQ2LTE2X0hnaXZVcHBVMm9mU0lyZEhMMV9KaDRCNnhYSEtVWkxQQ21vaGVtYVVHbFAyQTB5YklzbnA0eTJ4eWotSUJnaFZYTnVDN1lQUDVleWVSRjFnMjRfbnZjVHFmckZ5LUpIU25LUmFPQUhxOF9SbFN3cVdRMnAwbTNWUUI1RFlpZjVCQkFwWXRlTlZWUW1GS04wMGJNR2h4MVBuTWg0NzFKYkRCcXN3UTZMYmRWUUpFYmpWRDdLVlFIazQyaVdjUQ?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE9pdVAySm9hblJGNzR4dUZYMnJtMnZzbnI4YkhmVmxyaVVLVVZuZ0pkaV9qY01sX09tbmNqTUp4VzVVWnhtNEZXVHFhamJQMjBveUNhWWxNX290dVROODNjc0lNTENFd0h0NldWTjNlX3FRU1E4WVdzQTV5alA?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOUmF3VEVLT29CRHNqTnl2RGF1VEh6cUxTVzlvMjA5aWJtWnNzcVJNdl9LWktDclRUUUIwVWVsMzZQTzNCZmEtbERyaWRNSER2WmoyelFLcUhQenVhZTNsNko4Wk8zMjdWc1huaTRvQ3NuWFotQ0pyTnRxT04yOGxjMnRrTWp2UWt3YlB5c0kzODU1d0RLTTQw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOWVFwQV9icnFDWDJlTGQ2YU1XT2VzUGtLM1NCVXh5WXRneVhGa3JVSEdLaE50U01oR0VFeUdEckxRNWVoY2JIUUhqNXBuSkhFR2pjM1ZwQUVvVk45OFdCZG1ybEIyZHJ3LUtlOXVXWTZIbzRwdlhaeE12aW8ycUU0WTJEaWZHUW5tbTkxZHpIZzJxNTlWdHVUUy16bHd1LU40alE?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOZngxUXFvY0YwUTBYTFY1ME5IWlJPTkVYU2xJZVBQR3lSa19FRVFkNjJuZG1qX0FDTU9zS0Q2YXFldVNlMjdLQzREc2ZSMGp5MjNPTTdFRmFsT2wzckdqRl9aNFJnRnlrMHlBYW10RGJrSkhINWJxZktoUmxUS2VhbHdRUjlWaWFEYXZUZmhVVEI5MDhvODM0bFhaZ2tnU0VMemdCQlZzTQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQRm9sZVJRenhCN3lubnJPUE14UDZsNERIaTNrX1Q5ZDRxNUdnUlVUUTdxamY1NGx3ek5aaTJVLTZOMENObF95NS16ZnhVM0hwUDVzOEVoS19PMnZta3dIaVFBS1BqVkNkcVVVLXpOeWkzb2xUOE54UkxXV2JfaUlxR1hwS01jMWNYaV9zVVdMTnZuNEw4RFpOenRMSnJxalZXcEZoT2xQT3BNalFwcjdfNG5zcGgwUVc2TUtN?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPSGZNSU9GU1pCRTU4cDBnNDJ0M3R4V3BodlFUbnlEbUhyamlURXp3dVFrZVVWUlhDZTdsYnRHZHlsZXdKSHoxTEpIWEd2MjExVVV1WlBBaENrbkZ0TUVEMTFleEpMLVJReU9uX3YzcDdSZm1UQmxEZFhKR21OZEVlVXJTWWdfUTlCZ1A4U2hOU29BdlVt?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxPZUpVY0xtcjdCcFNTZFE5emRXQW5jWXQyM3VEU0xFWnVRdzVVVkNDZjJQU0V1NzA0d1ZIMjRpbjdhVEt6eWdqSkgwMG91Z2lGUkRjaGM1V0xKREVNejFaSzBWVHVFRGtacmJrZldQbWdMVlFiSXVIZmlnUlRiUlB6ZVNHeUFSenNtVEZxcUZLZVp3NzlFVUxfNjc3OERoY2NPLWt1VnNsU05CREhUeFV2UzI0TkFKWjl5aElSWm5ZT2VQWlZBTkZ3ZDhQSm1uS3Niamc?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOZTZpU3U2cGVsVHgxWS1xTWx6QTJ4SmhoeTBtZmttNjdPZ2ppTXlSNWxPQ0hmOFlEbTBUS01WT08xMGdjblotNnZSaUNDVmNlZExnTElvSk0zckJjX3FyUnhhV2Z1MXNwYlBwZ1ViNXJwQTVjYW5zRXVLNi1aNF9NNmx5RGJrT3BPQVplazRIcmlicXM3MGJEaW02X1J1Y1hLLWp4Njd6SzFkcmYyUW93SW1aVmQtRmQwb1dvY1pB?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPUW9ZZXdvU0tDbmhjSFlMOVpxTEU0X1FnNE95Sl91RTdjWlVZSWp5al9WS2dnMWtzOTk2SUpwMmlsQTU3OGFsUXFSYm9QVDZNaTF3UE1zdmhHWWFMeWowdUFmOHQ3UkxsdFBpcTB2YUFuTkRuTnVtY0xwT1E1MnBqU2VUZEJONkFUZ1dTSjNxMlBxbU9DeExkNXBhNjJUQzJIOEYwejRTRlVZM2ZCQTlIRUpORHNyWlE?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPVDN0OTZ2VUpyYWZPcDFwa2dsSWJtakNDQ0dqM2lrdEgwd0dKOXdzM3MwNTlVUDNZMmg0V0hOcVY5WDRaWEVteDNUdTdzSGEySmZmYWd5MWliZnVKOU8ySnh2TVp4MTJvWkpERTJNclF0OW1Ic0F6M2FVMjN5ajluV1BqVWg4OGtHWndWYQ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOMmpOMmxyc1BzNk9JcFhKNVNpSlc3NWliN3NUR2x0YVBKeXowTERGODNlZU9sc01pV3lGZ2d3blozMUN2SUhvQWVSZGRMQmg4WUZLY0hCSm1XVDBQR21vTnF1VE8xOFhVTEJNX3FEYzZ1VjB2TlZxQjlNT1d0ZnVXYjFhRjFpdGlCZmJFano3RzMyYUtpS2IwZFlpYzFwSUstcTFMa2F0Zw?oc=5
- https://news.google.com/rss/articles/CBMi5gJBVV95cUxPV2diVURLdmUzMVd2OUlReWM1QmFyZ2NNUjNoQmp3WnpEUWh2S2UxTzBLOVpOWmtWM1FBZEpWTm9DRnhDdHgtaERVQ1RpY3pNbnRIVGpJbmV6RTlGeFVSVzVZdnhMRGFJZmZYYXVvWHBOMzdfNkY2MUh2UnlOcE1HMHpUc2tuM1VKYXZhdnEtd25lcThGWUFWVUx6S2t2SWtua0Nwcm56THAyZ20wbldlM0NIc21XS1RBaHYySjduVWpwU2MxRmUwSFlRUkhhSXBiUWVzSnVscm11YzNIajIxc0R2S1ozd0JVTVZfYWt0eTkyWk5zQkdxdG1yUUIzRzJkUDgyRWpoTW9GNTVBOHg0V2h2cXNqY0taa0FndE40MFFEVzVoMm9PRHJ2a1dGQmdZdmVNbGh4T25tT29GenUwMjZka0NpRG41Q0pyT1pheWpiaFQtRjBiVGdWR3pIZzd4bHdqc3VR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
