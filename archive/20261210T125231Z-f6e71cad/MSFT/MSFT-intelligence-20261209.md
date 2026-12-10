# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:04:20.697325+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 7, 'ai': 11, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'short_term_price_move_in_structural_risks': 3}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 457.8900 |
| Return 1D (%) | -3.9821 |
| Return 1W (%) | -3.9136 |
| Return 1M (%) | -15.8490 |
| Return YTD (%) | -4.5356 |
| Return 1Y (%) | -6.1654 |
| Annualized volatility (%) | 34.7197 |
| Beta vs SPY | 0.9246 |
| Max drawdown (%) | -27.9702 |
| Sharpe (rf=0) | -0.0137 |
| Downside deviation (rf=0, %) | 22.5573 |
| Sortino (rf=0) | -0.0210 |
| Historical VaR 95% (1D, %) | 3.1018 |
| Historical ES 95% (1D, %) | 4.2335 |
| Correlation vs SPY | 0.4028 |
| Tracking error vs SPY (%) | 31.7987 |
| P/E (trailing) | 23.90 |
| P/B | 7.23 |
| EV/EBITDA | 16.87 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.92 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 513.1886 |
| Close vs MA50 (%) | -10.7755 |
| MA200 | 446.7050 |
| Close vs MA200 (%) | 2.5039 |
| RSI (14, Wilder) | 36.4754 |
| MACD (12,26) | -15.3354 |
| MACD signal (9) | -12.5136 |
| MACD histogram | -2.8218 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 457.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.9821 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.9136 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -15.8490 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.5356 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -6.1654 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.7197 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.5573 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0210 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1018 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2335 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4028 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7987 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9246 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.9702 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0137 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.9181 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0881 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.8982 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 36.4754 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.8218 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.7755 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.5039 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Summary: Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5>

### Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Summary: Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5>

### Microsoft Stock Jumps: What's Happening?
- Summary: Microsoft Stock Jumps: What's Happening?
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOaG9LRFo3THFDdlJRV2FDMmhjR05vMzZNNFB6RFp5UkpQN2J4emk2M2JSWUpPZVNuQUU5NW1uVmJIZTVTZncyczd1TTlJeXB1dlE2bXV2NWF0dmlVb1ppRWRzZUtPdUljc0ozQnZYR2RaQkNuYVg5cWcxaWlPbzVkLXZQOVNqc3ZaNFF4WWFHdnd5OGNMOGkwTEt1Z1ZsZWc?oc=5>

### Microsoft Stock Ticks Up as MSFT President Pitches AI Safety Law That Turns Cloud Giants into Gatekeepers
- Summary: MSFT president pitches AI safety law, shares tick up.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdlBIRFpycVlkN1A2OXIwSTJLb3AtaGZJcUk5U2ZPelZ4dDg1MU50eXVyOWxwNDhzYnVlSTg5MUdLSzFLMkFnczJ6c0hWVV9yM2NvaGtiQ1kzM0tKN09lUUVvcDBSZ2pTSmpZcVdWOUhOc2VJRkI3bHpQRnBhY3BKUHY0YTRMNERuX3RQUUNQcjV3c0lsdVhLMUJDOXVEeGNPcEg3UU1pZmVfVldRb20tUjlJWHFJZjRVOVZ5eW9uUHU5VkVJa0VKdldYeG54WDk3?oc=5>

### You Cannot Make AI Suffer, Says Microsoft; Microsoft Stock (NASDAQ:MSFT) Gains
- Summary: Microsoft stresses AI safety; shares rise.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQMWxjTVF5VnpQMVQ3T3NlS3VTbWxTbkpvalJFVG5zR05BbFhQOEsxRkVET1B6VFlZczkwRGx3UjVRUXpEZkJWVWxKcHQtc0tTWUQ3VG1iWm9oU0kyZjhGZ3FVYlMzSWJsM05zRzNPRXlhRGxkb3kzTEpCMzUyTEFMWmhhSFh3LWhzNUdqS0RhU09FM0hiMHZiVm5ndkRDRmtDMzdITU9R?oc=5>

### U.S. Stock Market Movements | Microsoft (MSFT.US) Rises Over 3% in Early Trading; Executives State Proprietary Models Intentionally Lag Behind OpenAI and Anthropic
- Summary: Microsoft shares jump 3% early, executives note slower AI model rollout.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOaXNockVhdUpaWlAxY3o3QlBZdUhrTmZpaDI5TVQ0ajlwN0ExS1R5cjVBS05aU1pfcHF0NHVBYWRrWTJPUVlUOXBCT2kyR1lLTkZZYm5EYWVOaGplQmwxMGJWei1RakVhUURvQy1MYlBzc2hBa0hqZWZkLVprY0F5aXI5bWpuQUplSmY3RWNRZWtPTGZTX0toR3A4eTduWEFYZ0VxTQ?oc=5>

### December 23rd Options Now Available For Microsoft (MSFT)
- Summary: Options for MSFT become available starting December 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5>

## HEADWINDS

### Microsoft shares fall as Cleveland Research highlights Microsoft 365, Copilot concerns (MSFT:NASDAQ)
- Summary: Microsoft shares fall as Cleveland Research highlights Microsoft 365, Copilot concerns (MSFT:NASDAQ)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOOTZiUndhWk8wVWZLanQ4VllqTjVob2dYQ3E4V2dRUUlUamQxUGFkLTZpeHhrZk4ybkF5Ykl2Nkh0SVY3eVFGcmxMWGZfX3pCQzhjOXZ4LUxpZ19IaGJ6dU5NUFlJU0pzZXV3UHRVVE9udF9OdWUwcnhZQXRMNk00Uk53SmZINDZ3dGFwRlMycGl0eWFZYUtn?oc=5>

### Microsoft Stock Falls Wednesday: What's Going On?
- Summary: Microsoft Stock Falls Wednesday: What's Going On?
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNaDFuby1VVnFUdl9IVUpsLUI2LV9sQVRGN25kcmdZQmd2dG1uV3ZwdVdMNktEM1N3NHA0WUZ5ckQtRHpTV1d3bXM1ajFMZDhDM2pnNjVUWXhTZnZuS0M1NEJZU0ZCUXJMYmoxVWoxRVY2c1pUSUtLVzRtRzE5R2VtU1NuTTAtUEZLb3lleU0zRWJxZFdUTWNDS1FTcHRXcFBteGN5cEFOSnFhQ1U?oc=5>

### Microsoft Stock (NASDAQ:MSFT) Sinks as it Warns About New AI-Only Language: Neuralese
- Summary: Microsoft Stock (NASDAQ:MSFT) Sinks as it Warns About New AI-Only Language: Neuralese
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQMTRLTXQ2S1hTV3Z3WDBHd1dyR3pfWVBBVmxGek0xZ3pZR3RwcU4zRlQtRmhUUnJVSEZ2eWEzMjEzM3dQOHU2QmQzbXNjV09PZHJEWm1JSF9TNTc0dGFFRVpnVUZsM0xZNllwTEpoQjRMOVl3aDFRYXg4Q2sxTjE3Q2dCUE1vMi1nSkQ0aVlBejZvdmc2Z1Njak9POTBfV1JSbWlYanVqSFNsM0pselR6UA?oc=5>

## CATALYSTS

### Microsoft Pays Its Next Dividend on Dec. 10. Here's What $10,000 in the Stock Pays a Year.
- Summary: Microsoft Pays Its Next Dividend on Dec. 10. Here's What $10,000 in the Stock Pays a Year.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOV2ZLeXJUSmlNeVZPY0RwQTVZWGpidDk0R2hCOUJzWTFJbUFnNnZiWEh5bkRpcVRHUWI1YklaMXU4UzRaN3RxYlpZREt1YTNLYkI3dFJEZUROVXh6eDZCMWkwQjNvSFQyb2dfVUVWTTVSa2lfOUY3MS10RllFelJ1TjEzV05lVU5ubE1kY1FYb3h6eURRTG9lUktqZ2FvUUtGU3kyLUJZNEhHS1VCaVdyR2tvNk5SN2ZHU3VHOVhSaDRJYWpNQzRVQXZJVVY?oc=5>

### Microsoft (MSFT) Stock Sinks As Market Gains: What You Should Know
- Summary: MSFT shares fell while the broader market rose, indicating a short‑term sell‑off.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5>

### Microsoft (MSFT) Urges Congress To Pass A Bipartisan AI Safety Law
- Summary: Microsoft calls for bipartisan AI safety legislation.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNT0I3MUNPQUE2UHk0N0VycWRBZ0dTRWt2RkVwX3dTal9CQXJyYWZQZFhSbjREeVdLRHFJLUFJMmF5dFljNXVGMVFPVWdIZ1Ewb3p1UDY3eW1GMlRrSWNWNkFTRWllVzhNc3BsV2phdVJkY2lXajAtVXJ5Uml2WFJSSVVuNjhEbUtGV3pFZmpPcnRwSHpaanNMcVJaV0txd1U?oc=5>

### Microsoft Jumps On AI Cloud Safety Roadmap; Is Microsoft A Buy Now?
- Summary: Microsoft announces AI cloud safety roadmap, boosting investor confidence.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5>

### Accelerating Demand Across Enterprise AI Infrastructure Buildout Strengthens Microsoft Corp. (MSFT)
- Summary: Microsoft sees rising demand for enterprise AI infrastructure, boosting its business prospects.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOVXVVUGV4dmRHMGJWN0xPb2xqNTRJQW0yTjIwc0wyWElPNGlqaFVkNEVfd2hRTnd4N2pwRzhzNndhSjJKVUdXeTJ1Sks3ODMxZ21mbDNQZC1oTTNCdmpRWHN6bnZFR2dFYTZvNWhRSi10NG9va2Jfd2hMM0ljV1BaQ3l3cjBScTN0b0NkVVN0c0NocERLdUVmVmRTQ09WLUtGTDIxZW1sYw?oc=5>

## RISKS

### Why Is Microsoft (NASDAQ:MSFT) Stock Falling Today? Shares Drop Over 4% Amid China AI Access Concerns
- Summary: MSFT shares fell 4% due to China AI access worries.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFAyYmY5TTExaVVycXAyWlBla0FWYk1qbXBDN0p6QW54eDFwU29SSXlhUkFrNHd2LVI2VWFWczZ6WWNhT1N0Y3JxSVdjVVRJSEVoa1BrNHRxbTU4bkoySFFMaGl2eEs3LUtOX09BNFVuc3Z3N0RhT0FyOThzNnAxUQ?oc=5>

### Why is Microsoft stock sliding today?
- Summary: MSFT shares sliding amid market concerns.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNMUQ3cVdjNzNSRlRvbzlnMmsyMFpNUEllVGZXMXMxRnJFM1k0M1J4M1BHMURnU0JIYTVWLURBTUpndWhEbFdmZXhYdjVHNnNBa016Vmg4M2NGOFlNeFhQUXRWclZWU3UycDc2QktEVWFuZjl5ajJOREpXM2xlVFItNENSamRRdkloVks4bklmaXpSWEVSV0xCWjJzU1FLR1k?oc=5>

### Why Is Microsoft Stock Down? MSFT Against the Nasdaq-100
- Summary: MSFT stock down versus Nasdaq-100 index.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiYkFVX3lxTFBwWnpQYlkyWVR0ajZrWkd5WGJuUVdSVEYtRUUtbEl4YVNpVDlfaElEajBRUGF4RGFvMXRPSVV4a0drRDRuLXBmazBMYkNpT2FLX0JHOUVvYjh2emQ1eEk0OTVR?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **23.90** | **7.23** | **16.87** | **18.80** | **3,400,380,186,624.00 USD** | **-6.17** |
| ORCL | 15.24 | 4.86 | 12.72 | 29.60 | 309,744,304,128.00 USD | -54.55 |
| GOOGL | 14.92 | 5.27 | 18.20 | 24.70 | 3,473,546,674,176.00 USD | -10.65 |
| AMZN | 20.49 | 4.54 | 16.20 | 12.10 | 2,784,923,484,160.00 USD | 13.00 |

Peers fetched as_of: 2026-12-09; MSFT reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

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
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOa0gwSU9aQnA0b3NCMy1HS1AtM3F6b0RiUWhYOENucFNWa3Z6M1FEQ05DcG9wSFhqMUtfQktTQmZjd1ZSQmV6VWQ3TnRYbVFKa0d4WmswUnFiM1Juc0pSZWd1N05jRm00S09Kc2hZTm53UWRpUC13UU8xbE1SWEhwcHpuU1M?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOaG9LRFo3THFDdlJRV2FDMmhjR05vMzZNNFB6RFp5UkpQN2J4emk2M2JSWUpPZVNuQUU5NW1uVmJIZTVTZncyczd1TTlJeXB1dlE2bXV2NWF0dmlVb1ppRWRzZUtPdUljc0ozQnZYR2RaQkNuYVg5cWcxaWlPbzVkLXZQOVNqc3ZaNFF4WWFHdnd5OGNMOGkwTEt1Z1ZsZWc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPTVAwVjE1Ui1WVXEzZ1dmNW44U3Awd0IxVWRqTjQ0S2tjLXMwZmxrVDJNQUlfMzMyS2Vvai13cUYwbjd5T3ZGS3IwNjliZ2NPVS1Qa0pPSW5fMUNybTRRLXdmU3VrNTlTWG1sWGltQWNBNDhyREdwTjdaX3JTRXJKZHZHbXc4bUJhWUl5cFYyR2dJRjJLTy1acDZRQmtiUQ?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdlBIRFpycVlkN1A2OXIwSTJLb3AtaGZJcUk5U2ZPelZ4dDg1MU50eXVyOWxwNDhzYnVlSTg5MUdLSzFLMkFnczJ6c0hWVV9yM2NvaGtiQ1kzM0tKN09lUUVvcDBSZ2pTSmpZcVdWOUhOc2VJRkI3bHpQRnBhY3BKUHY0YTRMNERuX3RQUUNQcjV3c0lsdVhLMUJDOXVEeGNPcEg3UU1pZmVfVldRb20tUjlJWHFJZjRVOVZ5eW9uUHU5VkVJa0VKdldYeG54WDk3?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQMWxjTVF5VnpQMVQ3T3NlS3VTbWxTbkpvalJFVG5zR05BbFhQOEsxRkVET1B6VFlZczkwRGx3UjVRUXpEZkJWVWxKcHQtc0tTWUQ3VG1iWm9oU0kyZjhGZ3FVYlMzSWJsM05zRzNPRXlhRGxkb3kzTEpCMzUyTEFMWmhhSFh3LWhzNUdqS0RhU09FM0hiMHZiVm5ndkRDRmtDMzdITU9R?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOaXNockVhdUpaWlAxY3o3QlBZdUhrTmZpaDI5TVQ0ajlwN0ExS1R5cjVBS05aU1pfcHF0NHVBYWRrWTJPUVlUOXBCT2kyR1lLTkZZYm5EYWVOaGplQmwxMGJWei1RakVhUURvQy1MYlBzc2hBa0hqZWZkLVprY0F5aXI5bWpuQUplSmY3RWNRZWtPTGZTX0toR3A4eTduWEFYZ0VxTQ?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOOTZiUndhWk8wVWZLanQ4VllqTjVob2dYQ3E4V2dRUUlUamQxUGFkLTZpeHhrZk4ybkF5Ykl2Nkh0SVY3eVFGcmxMWGZfX3pCQzhjOXZ4LUxpZ19IaGJ6dU5NUFlJU0pzZXV3UHRVVE9udF9OdWUwcnhZQXRMNk00Uk53SmZINDZ3dGFwRlMycGl0eWFZYUtn?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNaDFuby1VVnFUdl9IVUpsLUI2LV9sQVRGN25kcmdZQmd2dG1uV3ZwdVdMNktEM1N3NHA0WUZ5ckQtRHpTV1d3bXM1ajFMZDhDM2pnNjVUWXhTZnZuS0M1NEJZU0ZCUXJMYmoxVWoxRVY2c1pUSUtLVzRtRzE5R2VtU1NuTTAtUEZLb3lleU0zRWJxZFdUTWNDS1FTcHRXcFBteGN5cEFOSnFhQ1U?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQMTRLTXQ2S1hTV3Z3WDBHd1dyR3pfWVBBVmxGek0xZ3pZR3RwcU4zRlQtRmhUUnJVSEZ2eWEzMjEzM3dQOHU2QmQzbXNjV09PZHJEWm1JSF9TNTc0dGFFRVpnVUZsM0xZNllwTEpoQjRMOVl3aDFRYXg4Q2sxTjE3Q2dCUE1vMi1nSkQ0aVlBejZvdmc2Z1Njak9POTBfV1JSbWlYanVqSFNsM0pselR6UA?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOV2ZLeXJUSmlNeVZPY0RwQTVZWGpidDk0R2hCOUJzWTFJbUFnNnZiWEh5bkRpcVRHUWI1YklaMXU4UzRaN3RxYlpZREt1YTNLYkI3dFJEZUROVXh6eDZCMWkwQjNvSFQyb2dfVUVWTTVSa2lfOUY3MS10RllFelJ1TjEzV05lVU5ubE1kY1FYb3h6eURRTG9lUktqZ2FvUUtGU3kyLUJZNEhHS1VCaVdyR2tvNk5SN2ZHU3VHOVhSaDRJYWpNQzRVQXZJVVY?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNT0I3MUNPQUE2UHk0N0VycWRBZ0dTRWt2RkVwX3dTal9CQXJyYWZQZFhSbjREeVdLRHFJLUFJMmF5dFljNXVGMVFPVWdIZ1Ewb3p1UDY3eW1GMlRrSWNWNkFTRWllVzhNc3BsV2phdVJkY2lXajAtVXJ5Uml2WFJSSVVuNjhEbUtGV3pFZmpPcnRwSHpaanNMcVJaV0txd1U?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOVXVVUGV4dmRHMGJWN0xPb2xqNTRJQW0yTjIwc0wyWElPNGlqaFVkNEVfd2hRTnd4N2pwRzhzNndhSjJKVUdXeTJ1Sks3ODMxZ21mbDNQZC1oTTNCdmpRWHN6bnZFR2dFYTZvNWhRSi10NG9va2Jfd2hMM0ljV1BaQ3l3cjBScTN0b0NkVVN0c0NocERLdUVmVmRTQ09WLUtGTDIxZW1sYw?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFAyYmY5TTExaVVycXAyWlBla0FWYk1qbXBDN0p6QW54eDFwU29SSXlhUkFrNHd2LVI2VWFWczZ6WWNhT1N0Y3JxSVdjVVRJSEVoa1BrNHRxbTU4bkoySFFMaGl2eEs3LUtOX09BNFVuc3Z3N0RhT0FyOThzNnAxUQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNMUQ3cVdjNzNSRlRvbzlnMmsyMFpNUEllVGZXMXMxRnJFM1k0M1J4M1BHMURnU0JIYTVWLURBTUpndWhEbFdmZXhYdjVHNnNBa016Vmg4M2NGOFlNeFhQUXRWclZWU3UycDc2QktEVWFuZjl5ajJOREpXM2xlVFItNENSamRRdkloVks4bklmaXpSWEVSV0xCWjJzU1FLR1k?oc=5
- https://news.google.com/rss/articles/CBMiYkFVX3lxTFBwWnpQYlkyWVR0ajZrWkd5WGJuUVdSVEYtRUUtbEl4YVNpVDlfaElEajBRUGF4RGFvMXRPSVV4a0drRDRuLXBmazBMYkNpT2FLX0JHOUVvYjh2emQ1eEk0OTVR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
