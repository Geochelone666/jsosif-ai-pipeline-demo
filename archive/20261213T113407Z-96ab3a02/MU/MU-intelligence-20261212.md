# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:42:27.416944+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 18, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **10**; {'directional_claim_without_event_type': 5, 'low_uncalibrated_model_confidence': 3, 'positive_sentiment_in_headwinds': 2}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 8 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 756.7500 |
| Return 1D (%) | 6.6190 |
| Return 1W (%) | 4.0807 |
| Return 1M (%) | -6.7238 |
| Return YTD (%) | 165.3388 |
| Return 1Y (%) | 193.1244 |
| Annualized volatility (%) | 89.2352 |
| Beta vs SPY | 3.4434 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.6520 |
| Downside deviation (rf=0, %) | 55.4227 |
| Sortino (rf=0) | 2.6598 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5943 |
| Tracking error vs SPY (%) | 81.0347 |
| P/E (trailing) | 10.18 |
| P/B | 6.19 |
| EV/EBITDA | 7.51 |
| Revenue growth (%) | 379.30 |
| Forward P/E (estimate) | 3.72 |
| Gross margin (%) | 80.72 |
| Operating margin (%) | 74.59 |
| Return on equity (%) | 88.26 |
| Free cash flow yield (%) | 3.39 |
| MA50 | 818.9667 |
| Close vs MA50 (%) | -7.5970 |
| MA200 | 792.5168 |
| Close vs MA200 (%) | -4.5131 |
| RSI (14, Wilder) | 51.6463 |
| MACD (12,26) | -22.4158 |
| MACD signal (9) | -37.2156 |
| MACD histogram | 14.7999 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 756.7500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 6.6190 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.0807 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.7238 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 165.3388 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 193.1244 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.2352 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.4227 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.6598 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5943 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 81.0347 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.4434 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6520 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.7170 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 80.7160 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 74.5860 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 88.2600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.3929 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.1809 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.6463 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 14.7999 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.5970 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.5131 -> Slightly below the moving-average trend level.

## TAILWINDS

### Micron Technology (MU) Soars Ahead of This Multi-Billion-Dollar Move
- Summary: Micron’s stock rises ahead of a large buyback program.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPMnA4WVJPcmFIdjl2dW1wMjE5TnRmdUg2NnAyYmVjYjdUV1k0YzBVbVhTR3lwVVEwWVlyc3lka29pa2JORW9NVTlQbjNrc2s1aHdxVFZGcHNBSjlPckVDS0pCMHpRZXZZZ25taVRRMTdnWGxubHROS0N1YmVMVEt4RkNlOWo4Rkg2ZGtnTDk2V0NtNGhlU2JncWkyZThudw?oc=5>

### Is Micron Stock a Buy After Its 11% Jump?
- Summary: Micron shares jumped 11%, prompting buy‑side analysis.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidEFVX3lxTE11emgwRlBLQzVKVWtqa2ZaUFJSME9WQ2V0WjZUWDdHR1Q2OG1sYXZqTDg0b3hBV29CLThQMzB1V0FVYk92c1BVZUNfMjV1TTNhSHJGS21TT1RsZmhlUHUtcHAzVEZ0UVRqc2NWR1FkdWlGYlBy?oc=5>

### Micron Stock on the Move Ahead of Pivotal Week
- Summary: Micron shares are moving ahead of a pivotal week, indicating potential volatility.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxPYTd0bGlYR1F6czcyTWJGekhjNy1DRG1PLTdUaUwtc3JhWng2SXFrZ0hsWnJRU3p5ZHpnN2poYUF0em9WVXBJdTVLOVBHX2xwSUdWQllfeGNwWkVVWkhhV1ZxeUVqYnN4TEdtVlB5N1YxTWw2cllWZF81QU56RU12WnNMdw?oc=5>

### Micron Stock Rises. Its Next Big AI Bet Has Nothing to Do With Data Centers.
- Summary: Stock gains tied to AI initiative unrelated to data centers.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxOLXdxR2xkRTExSjF4SGhhSHFmVVlOZGlncGhqRVFuSUd0eXNOcWY0Mlc2TXhxWnBfeDFjaTJSZFBHanF1dEdCX3B0aGM1V09jVGE3eFRVdVpRSE5FcW1TS0NDQUxteFlYM185UXVJVlVMYXh4T1E1dnBySHVsTG1GeTFiMVJ6UQ?oc=5>

### Micron Is Down 36% From Its High. History Suggests a $5,000 Investment Now Will Be Worth This Much by the End of 2027.
- Summary: Long‑term bullish projection based on historical performance.
- Date: 2026-12-12 | Impact: high | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxNSjZ1WmpyeUNCXzVrVkctZGdUQ1VBTTFLbVFmbzZHcVJwLWFnUHFXNW41aU9mYnB0RXhFZ3F0UWxjZ0ZnWUxqRnRpMDhqLTA3Wjh1QVZ0bUVaOHphcGNrc1VfdUNaTXo5RW00WlJiOENjTDRhZUhUakhuQ29URkppdlBJUVdEb0NoSU5MaC16S1VnM0JaNmw5ZURuVHlnWjJYS0VBLXZWT203OVF6RmhzNGtKQ29VYlBOejhyQWEyOXg3OTBFb05XLVY5UFo4U2JVQzYtUVZjUU9nNmI0cFRoa3J0QkQ2MVRGVENQSQ?oc=5>

### Prediction: This Is How Micron Technology Stock Will Do in 2027
- Summary: Forecast of future stock performance for 2027.
- Date: 2026-12-08 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZjllaTc3bnBVME83RU10d3lYUV82VzJKamxzUWhTMEpwZkY5WGRXdzNGUHNuY0Izc1UzQWdPT3dFdFhDWjhHWDRxVFZjdENON0NrcVpSM0RXdjJuNTBnVEtQME40N0xFcXNfWTlvSzZyVjJqelhIRTZMV2VVMk1Zc18yNXJzOHJZN0FsaTluUVFtWFlvQXNFc0dlTHVxS3RwZkNrRXF6NFg?oc=5>

### Where Will Micron Stock Be in 3 Years?
- Summary: Speculation on future Micron stock price over three years.
- Date: 2026-12-11 | Impact: medium | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMid0FVX3lxTE5IQ3JiUHJkQXA3Z0ZxNXhFWGpOUml0UHgwMVlRWWx2WjUxZ1pCVFp6T2hVX2JpY0RvNkdrdjZ4TUIxaEF0cENILUFnSF9XRDBRYVpqZU9lV1NpZmJ4NThuU0FKeW9wMm9zZkNnRUhJZDh3MGR6ZGl3?oc=5>

### Why Micron Stock Was Up Today
- Summary: Explains today's positive price movement for Micron.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiakFVX3lxTE80TDRRb2ZYa3dfeHl2NGQtbEVMZmVpUXdIWFAtUGpZc0thMFg3dUJHempHS2RCd2ZuOVViaFgxMVhEVW5UOThyRnloaDlpUm9vT1NlczJUOTZqUWdJRkxSME1pZXZzemRyU0E?oc=5>

### Micron Is Up 187% in a Year. Bernstein Says That’s Enough
- Summary: Highlights Micron's significant yearly gain and analyst endorsement.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQaFNvb0ZUR3JHbEZzbk91SlVmSDNFV3lIVHFGY3VoeTZUaFdmVm1vX0xqQlhIcmtHOHVqaDhJYWlKaFRacjREZXJfU2ZVTGVjbzl0a1NEMFRNa25EZmNLbzNFTDI5UWZkYVBRUHh3Yy1hNWlZc2VRRmFNWTU4YWFyMjl2Y0hvXzdKcFRNLWwxSnFLRUFiektRQzZ0OXJlUQ?oc=5>

### Why Micron Stock Popped Again Today
- Summary: Details reasons behind today's price surge for Micron.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOdzA4MUhoMTNXaUw5RTlFMHNXYnB2S1plYnRoYXRUZE9udFJaaldGLVljbUFjN2cza2JNZkNVanJsV0JJbDBDdzZlQzFDUDZta0pYY2gzejIzeGlnX0dqMUJfM1dWeU95akdGQTRrZTdTNWN3RWs3UWlUUHhPeHU1UVBDb0w?oc=5>

## HEADWINDS

### Micron Technology Stock Is Falling Thursday: What's Going On?
- Summary: Micron Technology Stock Is Falling Thursday: What's Going On?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlpxbzYzb2YtVzFFZVQ2amFyNlZqRXZ5VW5BdVR1WUd4NERMa2ZjSzRIcm11WElqeThkMGJvRHdCTDhxWnJkRlJuX01UQmxCUXphM0NtbHdkSUhFYzNHSWYzd0dPVnA2TUVDaHJLVkVzQnFFRFVicHFwRjhtREZwcW5sb0VoZlBMLWxJc1pWU1Y1OTEwYUhta1FCMXRZTk1XdzE0Rm9YTWlaLThCcnpkS01oSQ?oc=5>

### Micron Technology climbs 7% as semiconductor stocks move higher (MU:NASDAQ)
- Summary: Stock price rise due to broader market movement.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQcFE4ZkVhSTdyZGtuSFZWMGlRelFwYlJfeVhBelFiYi1LUF9ndUJ0NGtxdmhXOXVac1FXME92X2VVQnJES0pVejNQVHZCTjBkNlUyTjhRNk0zSk9MRWZUWjZvdmR5SHB6Z09TaXVYV0pfbmttNEhVWVhRamtYZjhnUm1DMk5BNC1wQkp0ZjVPdWVCZFpZTXpUZTlaZjdGdk15ZWZJd2I4YXB5QXlH?oc=5>

### Why Micron Stock Suddenly Popped Today
- Summary: Sudden price increase attributed to market factors.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPOXJmenNCSDRobEVpOC1UVzBvYVdaaWliRHlfQXE4UHpqMjBqdURadjRtT2hiUlByMTZCX1J2YTgyWjFjTlUzSVdRWVd0ejdjQUFjeFVwTTJfd0J2SDd3ZUJGZGVSSmlpQ3pJd3lKcUZnSmlzSEhMaE53Q0l5RUR3UjRZZ1BWVzMtNHBKR1RZVGcxLUlFTnA2M01zNENRQQ?oc=5>

### Stock Market Today, Dec. 10: Why Micron Stock Fell 4% Today Despite a Massive $35 Billion Buyback
- Summary: Micron’s shares fell despite a large buyback, signaling a negative market reaction.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxOU0R1MXNOWERSUUFqc3MzR1dOdjdlWGhmbkMwRWowS3pEZGRib2oyeFE1MUE0aUk2MDFIUmhvRUw1S3BkMld6WWw3R2lnSTNLYm80NnpndHNITndzaEM3aUh2WEN6YUthRUR4NmMzb2pCNTVmemxmVk9LRGRuQ1hPbktLOFdObkM2R2RUSmFQaEhmTkpxS0V3TVBRYkFPSHEzRTVOU3RpT0VaRXVFQ0NRVHBKbVB4ZVB5NTduWTBHZDMxSkhsTmk0clNqdHVkNzZhenNvUGpsZTMzS3IwMUFEZFhlaTJleDkxTy1TOQ?oc=5>

### Micron Faces ‘Limited’ Memory Oversupply Risk Amid Strong AI Demand, Says RBC — Firm Cuts MU Stock Price Target By 33%
- Summary: RBC cuts price target due to limited oversupply risk amid AI demand.
- Date: 2026-12-09 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOQWcwa0p3RTBiTUhiekNEVXVsVkxJSGRMZXdaTDdqQUk5MnZqS1FvWENHSTBMV0pNMTZKZDBtVjR3Mlp3dno4M2IzaDd6YzRlaXNpN19CTnRLZkZ1bWFuczhNR3V4OHdDd1ctUVVtS0ZUMXEzOGkzUlBiT1dMdEFZRVctS0NfU2dDRUJLSjNxZVNvLURuZTQyVTZIenZqSDMyRTgzbDJB?oc=5>

## CATALYSTS

### Micron Technology Will Likely Share Great News Next Week (Earnings Preview) (NASDAQ:MU)
- Summary: Anticipated earnings announcement expected to be favorable.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNcDRQOUYtTFpVaXdNejZITS1GTmJGZENva3Zsb2JvUmpPRnhyWnhNazBMcUNhY3QwSlFEUnV5WGV3a2ZCcENpcnV0OUNSdk9GSlNROVhvSk5XR1FqWmlfU29YU1ZBTk50YTF0ZnBRd0ZlU2xOTDd6NkRVOWhpcnd2cnlwLUFTOWk0ZmFkWG5OMEM5b09IZ19LZFZqRU1fU2xPd0J6OGxoSy1YdWZMNnFHZFpUMlI?oc=5>

### Micron’s CEO Sees the Memory Supply Shortage Lasting Through 2028. Here’s What That Means for the Stock.
- Summary: CEO forecasts prolonged memory supply shortage through 2028, implying sustained demand and potential pricing power for Micron.
- Date: 2026-12-10 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxONVl4TE1ORzJUTXVpZ296VmRZQzRsOHNob2hoMmhfX2pwb1dZVDB1cVRTWWM0Ym8tNUVOenJYQjFhR3kycGVHOFpTOTlGelZiODFwb1dVZDNNVXo2Vkg3LVFBbXZPdFRkaFBza2Z4OXI0WWVrdlJUeGllWnNHcVhhdEtSRm1YbDdyNDc4Z3p3UUdNbUlreXgyUHRR?oc=5>

### Prediction: Micron Technology Will Announce a Stock Split on Dec. 17
- Summary: Anticipated stock split scheduled for December 17.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQMW1LWHlwSGdCdlYyVW9QWXJmUEY3Z3hMRkg5ZU1yQ3l3aml1OFpham5SMUV5MGhKY1ZwRnFwR25tSjRBTHJGY182N0p1b0IzTmd0UGxqeEhxOE8zM21HSF94aHpwOUoxdmdzelZuNm1mUUIyeDRDZUV1VUo0Uk1fNExRalR2YlFoTDl6NHBlNnFndUdjWGFTRk0zWHZqZzBJSlAzdWNsVHlaR3Zx?oc=5>

### Micron Stock Is Waiting on Buybacks. What Happens When They Come.
- Summary: Awaiting potential buyback activity.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **10.18** | **6.19** | **7.51** | **379.30** | **858,861,535,232.00 USD** | **193.12** |
| WDC | 10.69 | 12.16 | 17.96 | 55.50 | 113,753,104,384.00 USD | 62.59 |
| STX | 26.72 | 33.90 | 20.18 | 61.00 | 116,970,569,728.00 USD | 66.49 |
| NXPI | 19.30 | 5.25 | 13.17 | 19.30 | 63,517,351,936.00 USD | 10.57 |

Peers fetched as_of: 2026-12-12; MU reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-30
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-12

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

- https://news.google.com/rss/articles/CBMingFBVV95cUxPMnA4WVJPcmFIdjl2dW1wMjE5TnRmdUg2NnAyYmVjYjdUV1k0YzBVbVhTR3lwVVEwWVlyc3lka29pa2JORW9NVTlQbjNrc2s1aHdxVFZGcHNBSjlPckVDS0pCMHpRZXZZZ25taVRRMTdnWGxubHROS0N1YmVMVEt4RkNlOWo4Rkg2ZGtnTDk2V0NtNGhlU2JncWkyZThudw?oc=5
- https://news.google.com/rss/articles/CBMidEFVX3lxTE11emgwRlBLQzVKVWtqa2ZaUFJSME9WQ2V0WjZUWDdHR1Q2OG1sYXZqTDg0b3hBV29CLThQMzB1V0FVYk92c1BVZUNfMjV1TTNhSHJGS21TT1RsZmhlUHUtcHAzVEZ0UVRqc2NWR1FkdWlGYlBy?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPYTd0bGlYR1F6czcyTWJGekhjNy1DRG1PLTdUaUwtc3JhWng2SXFrZ0hsWnJRU3p5ZHpnN2poYUF0em9WVXBJdTVLOVBHX2xwSUdWQllfeGNwWkVVWkhhV1ZxeUVqYnN4TEdtVlB5N1YxTWw2cllWZF81QU56RU12WnNMdw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxOLXdxR2xkRTExSjF4SGhhSHFmVVlOZGlncGhqRVFuSUd0eXNOcWY0Mlc2TXhxWnBfeDFjaTJSZFBHanF1dEdCX3B0aGM1V09jVGE3eFRVdVpRSE5FcW1TS0NDQUxteFlYM185UXVJVlVMYXh4T1E1dnBySHVsTG1GeTFiMVJ6UQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxNSjZ1WmpyeUNCXzVrVkctZGdUQ1VBTTFLbVFmbzZHcVJwLWFnUHFXNW41aU9mYnB0RXhFZ3F0UWxjZ0ZnWUxqRnRpMDhqLTA3Wjh1QVZ0bUVaOHphcGNrc1VfdUNaTXo5RW00WlJiOENjTDRhZUhUakhuQ29URkppdlBJUVdEb0NoSU5MaC16S1VnM0JaNmw5ZURuVHlnWjJYS0VBLXZWT203OVF6RmhzNGtKQ29VYlBOejhyQWEyOXg3OTBFb05XLVY5UFo4U2JVQzYtUVZjUU9nNmI0cFRoa3J0QkQ2MVRGVENQSQ?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNZjllaTc3bnBVME83RU10d3lYUV82VzJKamxzUWhTMEpwZkY5WGRXdzNGUHNuY0Izc1UzQWdPT3dFdFhDWjhHWDRxVFZjdENON0NrcVpSM0RXdjJuNTBnVEtQME40N0xFcXNfWTlvSzZyVjJqelhIRTZMV2VVMk1Zc18yNXJzOHJZN0FsaTluUVFtWFlvQXNFc0dlTHVxS3RwZkNrRXF6NFg?oc=5
- https://news.google.com/rss/articles/CBMid0FVX3lxTE5IQ3JiUHJkQXA3Z0ZxNXhFWGpOUml0UHgwMVlRWWx2WjUxZ1pCVFp6T2hVX2JpY0RvNkdrdjZ4TUIxaEF0cENILUFnSF9XRDBRYVpqZU9lV1NpZmJ4NThuU0FKeW9wMm9zZkNnRUhJZDh3MGR6ZGl3?oc=5
- https://news.google.com/rss/articles/CBMiakFVX3lxTE80TDRRb2ZYa3dfeHl2NGQtbEVMZmVpUXdIWFAtUGpZc0thMFg3dUJHempHS2RCd2ZuOVViaFgxMVhEVW5UOThyRnloaDlpUm9vT1NlczJUOTZqUWdJRkxSME1pZXZzemRyU0E?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxONmJ6dGthTHhFRDE5WVNKMUhrbk1ybGR6Tkp3WHpvck1RQ2JaQ1hmeUJfMlU4N2tJMjlhbTl2VUxtYzBQdkljYktpRjAwdGdSTV9CLW9jbUhsbkN2a2lkYVphZjlaNXYxXzNDS0R2REpwa2owLUFSZ2kyWFA4YzRmZFByNHhjMjdQUDVEbDNIMHc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQaFNvb0ZUR3JHbEZzbk91SlVmSDNFV3lIVHFGY3VoeTZUaFdmVm1vX0xqQlhIcmtHOHVqaDhJYWlKaFRacjREZXJfU2ZVTGVjbzl0a1NEMFRNa25EZmNLbzNFTDI5UWZkYVBRUHh3Yy1hNWlZc2VRRmFNWTU4YWFyMjl2Y0hvXzdKcFRNLWwxSnFLRUFiektRQzZ0OXJlUQ?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOdzA4MUhoMTNXaUw5RTlFMHNXYnB2S1plYnRoYXRUZE9udFJaaldGLVljbUFjN2cza2JNZkNVanJsV0JJbDBDdzZlQzFDUDZta0pYY2gzejIzeGlnX0dqMUJfM1dWeU95akdGQTRrZTdTNWN3RWs3UWlUUHhPeHU1UVBDb0w?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPMnBwcmthQ3JZV2VXVGtxNlFDUzRIYjczamVDQjZjYXdwQko3a1FEOVRhRVpWeFM1VVNNdURPeW04MTN3RFRxX0ZXRjBrXy0yVTJ1U3FYejVqbVpkeW0wUlN2RDNtUXE2QlZPUVhrYW9uWDJHUW9ycFY0VkVFSXk1YlltenNjaXlmWlk3dGRLSFpicmJqY2VFWlZB?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxOMlpxbzYzb2YtVzFFZVQ2amFyNlZqRXZ5VW5BdVR1WUd4NERMa2ZjSzRIcm11WElqeThkMGJvRHdCTDhxWnJkRlJuX01UQmxCUXphM0NtbHdkSUhFYzNHSWYzd0dPVnA2TUVDaHJLVkVzQnFFRFVicHFwRjhtREZwcW5sb0VoZlBMLWxJc1pWU1Y1OTEwYUhta1FCMXRZTk1XdzE0Rm9YTWlaLThCcnpkS01oSQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQcFE4ZkVhSTdyZGtuSFZWMGlRelFwYlJfeVhBelFiYi1LUF9ndUJ0NGtxdmhXOXVac1FXME92X2VVQnJES0pVejNQVHZCTjBkNlUyTjhRNk0zSk9MRWZUWjZvdmR5SHB6Z09TaXVYV0pfbmttNEhVWVhRamtYZjhnUm1DMk5BNC1wQkp0ZjVPdWVCZFpZTXpUZTlaZjdGdk15ZWZJd2I4YXB5QXlH?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPOXJmenNCSDRobEVpOC1UVzBvYVdaaWliRHlfQXE4UHpqMjBqdURadjRtT2hiUlByMTZCX1J2YTgyWjFjTlUzSVdRWVd0ejdjQUFjeFVwTTJfd0J2SDd3ZUJGZGVSSmlpQ3pJd3lKcUZnSmlzSEhMaE53Q0l5RUR3UjRZZ1BWVzMtNHBKR1RZVGcxLUlFTnA2M01zNENRQQ?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxOU0R1MXNOWERSUUFqc3MzR1dOdjdlWGhmbkMwRWowS3pEZGRib2oyeFE1MUE0aUk2MDFIUmhvRUw1S3BkMld6WWw3R2lnSTNLYm80NnpndHNITndzaEM3aUh2WEN6YUthRUR4NmMzb2pCNTVmemxmVk9LRGRuQ1hPbktLOFdObkM2R2RUSmFQaEhmTkpxS0V3TVBRYkFPSHEzRTVOU3RpT0VaRXVFQ0NRVHBKbVB4ZVB5NTduWTBHZDMxSkhsTmk0clNqdHVkNzZhenNvUGpsZTMzS3IwMUFEZFhlaTJleDkxTy1TOQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOQWcwa0p3RTBiTUhiekNEVXVsVkxJSGRMZXdaTDdqQUk5MnZqS1FvWENHSTBMV0pNMTZKZDBtVjR3Mlp3dno4M2IzaDd6YzRlaXNpN19CTnRLZkZ1bWFuczhNR3V4OHdDd1ctUVVtS0ZUMXEzOGkzUlBiT1dMdEFZRVctS0NfU2dDRUJLSjNxZVNvLURuZTQyVTZIenZqSDMyRTgzbDJB?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNcDRQOUYtTFpVaXdNejZITS1GTmJGZENva3Zsb2JvUmpPRnhyWnhNazBMcUNhY3QwSlFEUnV5WGV3a2ZCcENpcnV0OUNSdk9GSlNROVhvSk5XR1FqWmlfU29YU1ZBTk50YTF0ZnBRd0ZlU2xOTDd6NkRVOWhpcnd2cnlwLUFTOWk0ZmFkWG5OMEM5b09IZ19LZFZqRU1fU2xPd0J6OGxoSy1YdWZMNnFHZFpUMlI?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxONVl4TE1ORzJUTXVpZ296VmRZQzRsOHNob2hoMmhfX2pwb1dZVDB1cVRTWWM0Ym8tNUVOenJYQjFhR3kycGVHOFpTOTlGelZiODFwb1dVZDNNVXo2Vkg3LVFBbXZPdFRkaFBza2Z4OXI0WWVrdlJUeGllWnNHcVhhdEtSRm1YbDdyNDc4Z3p3UUdNbUlreXgyUHRR?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQMW1LWHlwSGdCdlYyVW9QWXJmUEY3Z3hMRkg5ZU1yQ3l3aml1OFpham5SMUV5MGhKY1ZwRnFwR25tSjRBTHJGY182N0p1b0IzTmd0UGxqeEhxOE8zM21HSF94aHpwOUoxdmdzelZuNm1mUUIyeDRDZUV1VUo0Uk1fNExRalR2YlFoTDl6NHBlNnFndUdjWGFTRk0zWHZqZzBJSlAzdWNsVHlaR3Zx?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTFBwVkxmdlRDaWtteHlJci1mSmZoWWM0WkNlVWlQVG5yUEpZdzNXQ3g4VUwybEE2aHprVVhRZXBscTk3XzI1TW9BTlVVaElaM1FZMUxEbjFGVHAxRUpTZnFNUWZHZm94cUtwYjdKZFJBM0NLaS1aSUFDWQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
