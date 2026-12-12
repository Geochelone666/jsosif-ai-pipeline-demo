# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:41:41.851238+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 4, 'ai': 8, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 420.2800 |
| Return 1D (%) | 3.1488 |
| Return 1W (%) | -6.8405 |
| Return 1M (%) | -23.9863 |
| Return YTD (%) | 96.2458 |
| Return 1Y (%) | 89.8027 |
| Annualized volatility (%) | 77.2728 |
| Beta vs SPY | 3.3117 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.2195 |
| Downside deviation (rf=0, %) | 51.5307 |
| Sortino (rf=0) | 1.8287 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6601 |
| Tracking error vs SPY (%) | 68.0971 |
| P/E (trailing) | 89.80 |
| P/B | 10.08 |
| EV/EBITDA | 59.38 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 23.87 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.06 |
| MA50 | 511.6894 |
| Close vs MA50 (%) | -17.8642 |
| MA200 | 445.8100 |
| Close vs MA200 (%) | -5.7267 |
| RSI (14, Wilder) | 43.2215 |
| MACD (12,26) | -23.7968 |
| MACD signal (9) | -22.9511 |
| MACD histogram | -0.8458 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 420.2800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.1488 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.8405 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -23.9863 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 96.2458 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 89.8027 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 77.2728 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.5307 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8287 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6601 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.0971 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3117 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2195 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.8712 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0577 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 89.8034 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.2215 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8458 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -17.8642 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.7267 -> Clearly below the moving-average trend level.

## TAILWINDS

### Advanced Micro Devices (NASDAQ:AMD) Stock Jumps 3.1% - What's Next?
- Summary: Advanced Micro Devices (NASDAQ:AMD) Stock Jumps 3.1% - What's Next?
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNMGNkaFVudjV6a3RFVFo3VFVySnJoSWNWWDhOd2FUQnBqcERtZnVXN29aWk5adDJSdTJqeU9BdTVhSHRQWFRHWDUwaXZkUlhfdC1NX3l2anc3Mm5pSWl4dW9Oa3V0a2g2UWJvbTlxdUU5SWw2Q2lKZHJpd1JlOFg2SWIwUjBDM3Zwdlg3QlNHbm5yVzZEQnN6MzJwWkpVR1htblB1NjRoLWhJRWlSZ0JROGZnN01VSWF4XzdJ?oc=5>

### Lisa Su Puts "Godmother Of AI" Fei-Fei Li In Charge Of AMD Research, As Cathie Wood Adds $10.83 Million More AMD Stock
- Summary: AMD appoints Fei-Fei Li to lead AI research and receives significant investment from Cathie Wood.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPZmQyNm5zNm1YOHZMLXpFblA4S05BMEdyeVpVbjl5aGtaVjdDZ3puUXAzOHFIVGlLVFY1eUdxZkhia0pMR2h2R3dyMjF6VXFnQ28xbG40VmFFVXhOQ016RXpNQ1N0a24ycDViX0VGdm4xOGI1WXZ5NzMtZTM5ZXVoLXlVZXR4bVZfOV9wSEV2bFQwYmQ0T05Td0VlbTFpMGZza0pLb1JVUWVURzFRaHI4VDF3Z0t6bEFobzEwR1dWbkFHbXJaXzlReXMwNEFmdlIwUERIS3FSRXpTZU10aldFYXBiODd5di00cXpvYnNVRQ?oc=5>

### December 23rd Options Now Available For Advanced Micro Devices (AMD)
- Summary: New options contracts for AMD become available on Dec 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5>

### What's Going On With AMD Stock Tuesday?
- Summary: General discussion of AMD stock performance on Tuesday.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5>

### Long-Term Signal Flashing For Struggling AMD Stock
- Summary: Technical signal suggests potential long-term upside for AMD stock.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5>

## HEADWINDS

### AMD Stock (AMD) Slips 6% Despite the Launch of a New AI Robotics Platform
- Summary: AMD Stock (AMD) Slips 6% Despite the Launch of a New AI Robotics Platform
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQX190SVBhWjZkUHRscWl1Tm5EbGxFaE45R2VGaTFfN1JsWnVuUU4ycjRXcHBwR2N0TTdYUnljVWw3Mnp3NzRyZmI0d25FeWZlWWZkWGdmRjdqdk5Hbk9welVoRW14TDlKUXpwSWk0MHprOWh4T3lZYWVwSS1VVndEc2pscWpyTkhtTi0zQ0VOc25xdkpSem41ZVJTaFJVR0RWOUE?oc=5>

### AMD Stock Is Falling Thursday: What's Going On?
- Summary: AMD Stock Is Falling Thursday: What's Going On?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPTWhGZFdsd2dDdHpQVzBhY0szdHBpMHBnRjdmRlVVRFdDN0RKc1lvY3JwQ2hwd2h6WXJWNEotangwakdtbDJLam5wRVB4eGgzMldUanV0eUlEU1NKQ1ZzUkVhZHp2LUN4UkdNclFIV1hVVlJyVU5xYjBjbnNNa1pVelltb1hUN01FYzVlMXdMV2Y3dV9NNGxqaXhOa0dCQQ?oc=5>

### Advanced Micro Devices (AMD) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: AMD shares fell more than the broader market, indicating a negative market reaction.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQT3RsWjVkcGo4SFJic2MyYmhlTDZIQi0yUXY3bWNpYkFyZms4czNpNFptVENsZHpVdzZWTmZxajZpNnpLWDR1TW9JNXRWVTFvNDRDaFdJN1JVSTZFVkp1ZEx3V21HcndHZF9wM29Ka3g0bDJNR1hKakw4V2JVQjRiUWNJT1RSRHd5NGMwcTJWRkdFRDd6eGk3M3VTNFJRWFN2?oc=5>

## CATALYSTS

### Advanced Micro Devices (AMD) Lands $8.2 Billion AI Deal With Fei Fei Li Startup
- Summary: Advanced Micro Devices (AMD) Lands $8.2 Billion AI Deal With Fei Fei Li Startup
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNa1hNZmtmUlgzaXV1N21CdDhydmJQZ1laSEZPRkZhT3E2VEhJVkk5Zml6aFphRjlyM3ZYcFVFSEdwcWVXMFFPLTdvbkFaSFVUS3IzT1VUb3g4VHYzdnRvNFc3WExCYnV3TEpNNWJkd3pxM3FTTjhGZXZUWDVDWVppT0RMRDJlSGpyT2lGZ0VrQm9DWmdkQ1ZNMjFxYks?oc=5>

### Advanced Micro Devices (AMD) Stock Price and Data
- Summary: Provides current AMD stock price and related data.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5>

### Why Advanced Micro Devices Stock Was Falling Today
- Summary: AMD shares dropped today, reflecting market concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPNFVucWpHNGYxUE4xWDFXdkMtdXg0a1ZtZzdzbXhoR1N2MlJtMjhQX1RGNWhrbzNwSDVqTXBBNV9qSm5WczZQWlR0N2JsSWl0V2dZOTBnNUVuTE5Vc3B0Y0JNY096WWx5SW5FR2xrMEdGcXljc04yRElnNkhIS2tmcmFOSGNfeVY1aXc?oc=5>

## RISKS

### Prediction: This Will Be AMD's Stock Price by the End of 2027
- Summary: Analyst forecast for AMD's 2027 price.
- Date: 2026-12-11 | Impact: low | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNcnNzTnpHOXVSNUg3Q2ZJX3NHc000T25vOWctcFpiVURxX09Kdm14c3RQNGhtdnpfQXk2c3FJQVFQdXdJYzU3Z0ptYlpEQ0l6d1ViNXI4WUIxUnUyOUdNWXYxUWhxU3paN1BDVVhFUHl0M3N1bzlDMGZVTlR6bGNYMkIzbTQwbXhZTFZmT0hzTWNoTy1rV3cwNDhTTkdXOW9sdDRyLTB3?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **89.80** | **10.08** | **59.38** | **44.70** | **695,590,977,536.00 USD** | **89.80** |
| NVDA | 13.70 | 11.51 | 12.14 | 103.20 | 3,060,719,943,680.00 USD | -29.24 |
| INTC | N/A | 2.53 | 15.47 | 20.90 | 290,464,759,808.00 USD | 38.32 |
| AVGO | 44.52 | 16.80 | 24.59 | 96.70 | 1,674,589,372,416.00 USD | -13.03 |

Peers fetched as_of: 2026-12-11; AMD reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNMGNkaFVudjV6a3RFVFo3VFVySnJoSWNWWDhOd2FUQnBqcERtZnVXN29aWk5adDJSdTJqeU9BdTVhSHRQWFRHWDUwaXZkUlhfdC1NX3l2anc3Mm5pSWl4dW9Oa3V0a2g2UWJvbTlxdUU5SWw2Q2lKZHJpd1JlOFg2SWIwUjBDM3Zwdlg3QlNHbm5yVzZEQnN6MzJwWkpVR1htblB1NjRoLWhJRWlSZ0JROGZnN01VSWF4XzdJ?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxPZmQyNm5zNm1YOHZMLXpFblA4S05BMEdyeVpVbjl5aGtaVjdDZ3puUXAzOHFIVGlLVFY1eUdxZkhia0pMR2h2R3dyMjF6VXFnQ28xbG40VmFFVXhOQ016RXpNQ1N0a24ycDViX0VGdm4xOGI1WXZ5NzMtZTM5ZXVoLXlVZXR4bVZfOV9wSEV2bFQwYmQ0T05Td0VlbTFpMGZza0pLb1JVUWVURzFRaHI4VDF3Z0t6bEFobzEwR1dWbkFHbXJaXzlReXMwNEFmdlIwUERIS3FSRXpTZU10aldFYXBiODd5di00cXpvYnNVRQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQX190SVBhWjZkUHRscWl1Tm5EbGxFaE45R2VGaTFfN1JsWnVuUU4ycjRXcHBwR2N0TTdYUnljVWw3Mnp3NzRyZmI0d25FeWZlWWZkWGdmRjdqdk5Hbk9welVoRW14TDlKUXpwSWk0MHprOWh4T3lZYWVwSS1VVndEc2pscWpyTkhtTi0zQ0VOc25xdkpSem41ZVJTaFJVR0RWOUE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPTWhGZFdsd2dDdHpQVzBhY0szdHBpMHBnRjdmRlVVRFdDN0RKc1lvY3JwQ2hwd2h6WXJWNEotangwakdtbDJLam5wRVB4eGgzMldUanV0eUlEU1NKQ1ZzUkVhZHp2LUN4UkdNclFIV1hVVlJyVU5xYjBjbnNNa1pVelltb1hUN01FYzVlMXdMV2Y3dV9NNGxqaXhOa0dCQQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQT3RsWjVkcGo4SFJic2MyYmhlTDZIQi0yUXY3bWNpYkFyZms4czNpNFptVENsZHpVdzZWTmZxajZpNnpLWDR1TW9JNXRWVTFvNDRDaFdJN1JVSTZFVkp1ZEx3V21HcndHZF9wM29Ka3g0bDJNR1hKakw4V2JVQjRiUWNJT1RSRHd5NGMwcTJWRkdFRDd6eGk3M3VTNFJRWFN2?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNa1hNZmtmUlgzaXV1N21CdDhydmJQZ1laSEZPRkZhT3E2VEhJVkk5Zml6aFphRjlyM3ZYcFVFSEdwcWVXMFFPLTdvbkFaSFVUS3IzT1VUb3g4VHYzdnRvNFc3WExCYnV3TEpNNWJkd3pxM3FTTjhGZXZUWDVDWVppT0RMRDJlSGpyT2lGZ0VrQm9DWmdkQ1ZNMjFxYks?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPNFVucWpHNGYxUE4xWDFXdkMtdXg0a1ZtZzdzbXhoR1N2MlJtMjhQX1RGNWhrbzNwSDVqTXBBNV9qSm5WczZQWlR0N2JsSWl0V2dZOTBnNUVuTE5Vc3B0Y0JNY096WWx5SW5FR2xrMEdGcXljc04yRElnNkhIS2tmcmFOSGNfeVY1aXc?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQU2NsN1dOY0REVzd1b0k4YklXZ0FOM2ZjUDJpYTNsZWxxTEhGVGJ4Y01ISnpmdFlrbmVFUnhIX1UxZmdqSWtpTVVEZTBGSE1qeUpCdjd6ZGdwY2Y0b2ZreVhORzBtcnA1VklLc3h3aWtYaTBzNGF6VjVkeU9GbXF1UDNsdTFJUjNzWU9ra2ZPdU1YMzY3SDBVVA?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNcnNzTnpHOXVSNUg3Q2ZJX3NHc000T25vOWctcFpiVURxX09Kdm14c3RQNGhtdnpfQXk2c3FJQVFQdXdJYzU3Z0ptYlpEQ0l6d1ViNXI4WUIxUnUyOUdNWXYxUWhxU3paN1BDVVhFUHl0M3N1bzlDMGZVTlR6bGNYMkIzbTQwbXhZTFZmT0hzTWNoTy1rV3cwNDhTTkdXOW9sdDRyLTB3?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNN05NS0d4LUFqdlRZWXVrZm9ZUnhtcVJWbnNIS29pd1hMUmN3QmduamJsU1pFN2FJOTRqckpwemQ2dVJpcnVpcXhRSjA3eHBZSnY2OUFaZFFnSXZQZ09mZlhud1pFTHdGRmJwdVdyM0pEOVlOeVplNWlqY1J6NjAzQmowU1NiaEZMNng2a2FRMTM5UzVzNHI3QlFSUnE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
