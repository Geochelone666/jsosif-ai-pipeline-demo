# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:52:10.144225+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 12, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 407.4500 |
| Return 1D (%) | -6.9430 |
| Return 1W (%) | -16.9198 |
| Return 1M (%) | -20.9157 |
| Return YTD (%) | 90.2550 |
| Return 1Y (%) | 84.0168 |
| Annualized volatility (%) | 77.2232 |
| Beta vs SPY | 3.3087 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.1794 |
| Downside deviation (rf=0, %) | 51.5307 |
| Sortino (rf=0) | 1.7675 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6599 |
| Tracking error vs SPY (%) | 68.0517 |
| P/E (trailing) | 87.06 |
| P/B | 9.77 |
| EV/EBITDA | 59.38 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 23.14 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.09 |
| MA50 | 515.5984 |
| Close vs MA50 (%) | -20.9753 |
| MA200 | 444.7270 |
| Close vs MA200 (%) | -8.3820 |
| RSI (14, Wilder) | 41.0508 |
| MACD (12,26) | -23.8075 |
| MACD signal (9) | -22.7396 |
| MACD histogram | -1.0679 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 407.4500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -6.9430 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -16.9198 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -20.9157 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 90.2550 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 84.0168 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 77.2232 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.5307 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7675 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6599 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.0517 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3087 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1794 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.1425 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0910 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 87.0620 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.0508 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.0679 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -20.9753 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -8.3820 -> Clearly below the moving-average trend level.

## TAILWINDS

### Cathie Wood Just Bought $11 Million of Advanced Micro Devices Across 3 ARK Funds
- Summary: Cathie Wood invests $11M in AMD across ARK funds.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZ1RVeEdOWVM2d2x2bnVrNXlsTXdXVndKRXFEQzhzeVgtSzM0X1c4YVlYYlExOVNOekxvWmhpNmk0c3BQUjlNS1E3c1cxTEVrb01Pd0lldnhwWENmYXBncEMzTjVTMVI0VGdJZHVpRm1BcS1EUEE3SGVaaHBwQ0lSOXI5V0RBaDZ0VmJQX3ZGeGFmcnVSbFV0T2NCcHd5dU5EX3Q0ZFVXcE0?oc=5>

### What's Going On With AMD Stock Tuesday?
- Summary: General discussion of AMD stock performance on Tuesday.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5>

### December 23rd Options Now Available For Advanced Micro Devices (AMD)
- Summary: New options contracts for AMD become available on Dec 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5>

### Long-Term Signal Flashing For Struggling AMD Stock
- Summary: Technical signal suggests potential long-term upside for AMD stock.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5>

### Lisa Su Puts "Godmother Of AI" Fei-Fei Li In Charge Of AMD Research, As Cathie Wood Adds $10.83 Million More AMD Stock
- Summary: AMD appoints Fei-Fei Li to lead AI research and receives significant investment from Cathie Wood.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPZmQyNm5zNm1YOHZMLXpFblA4S05BMEdyeVpVbjl5aGtaVjdDZ3puUXAzOHFIVGlLVFY1eUdxZkhia0pMR2h2R3dyMjF6VXFnQ28xbG40VmFFVXhOQ016RXpNQ1N0a24ycDViX0VGdm4xOGI1WXZ5NzMtZTM5ZXVoLXlVZXR4bVZfOV9wSEV2bFQwYmQ0T05Td0VlbTFpMGZza0pLb1JVUWVURzFRaHI4VDF3Z0t6bEFobzEwR1dWbkFHbXJaXzlReXMwNEFmdlIwUERIS3FSRXpTZU10aldFYXBiODd5di00cXpvYnNVRQ?oc=5>

## HEADWINDS

### AMD Stock Is Falling Thursday: What's Going On?
- Summary: AMD Stock Is Falling Thursday: What's Going On?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPTWhGZFdsd2dDdHpQVzBhY0szdHBpMHBnRjdmRlVVRFdDN0RKc1lvY3JwQ2hwd2h6WXJWNEotangwakdtbDJLam5wRVB4eGgzMldUanV0eUlEU1NKQ1ZzUkVhZHp2LUN4UkdNclFIV1hVVlJyVU5xYjBjbnNNa1pVelltb1hUN01FYzVlMXdMV2Y3dV9NNGxqaXhOa0dCQQ?oc=5>

### AMD Stock (AMD) Slips 6% Despite the Launch of a New AI Robotics Platform
- Summary: AMD Stock (AMD) Slips 6% Despite the Launch of a New AI Robotics Platform
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQX190SVBhWjZkUHRscWl1Tm5EbGxFaE45R2VGaTFfN1JsWnVuUU4ycjRXcHBwR2N0TTdYUnljVWw3Mnp3NzRyZmI0d25FeWZlWWZkWGdmRjdqdk5Hbk9welVoRW14TDlKUXpwSWk0MHprOWh4T3lZYWVwSS1VVndEc2pscWpyTkhtTi0zQ0VOc25xdkpSem41ZVJTaFJVR0RWOUE?oc=5>

### Advanced Micro Devices (AMD): A Data Center Pivot With Weak Gaming and Client Sales
- Summary: AMD pivots to data center focus amid weak gaming and client sales, signaling strategic shift.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPMExuV0ZuUXRXTmtWd1g0T0trZHZ4ZmtCWWg0NDloR2lBRVExRjUxTzFLUmJjZmNVNXkyazRCM0o1a1BBazRnVGIzWHRCYkwxTXlveEJ6cXJaRTFQd0UtUGhNTmhxWUVQeXJOZVQ1RlV4QS1XZDNqaWFsSURzb0RXNm1UQ0c3clZOZWhEVE9pV21QNWwwVkhTaFc3LVg?oc=5>

### Advanced Micro Devices (AMD) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: AMD shares fell more than the broader market, indicating a negative market reaction.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxQT3RsWjVkcGo4SFJic2MyYmhlTDZIQi0yUXY3bWNpYkFyZms4czNpNFptVENsZHpVdzZWTmZxajZpNnpLWDR1TW9JNXRWVTFvNDRDaFdJN1JVSTZFVkp1ZEx3V21HcndHZF9wM29Ka3g0bDJNR1hKakw4V2JVQjRiUWNJT1RSRHd5NGMwcTJWRkdFRDd6eGk3M3VTNFJRWFN2?oc=5>

### AMD Sinks 7% on AI Financing Fears After Nscale Pauses Anthropic’s $45 Billion Data Center
- Summary: AMD shares dropped 7% amid concerns over AI financing after Nscale halted a large data center project.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQREFja3k3Q2pRYkVQT2lpNzQ3VEtfdnpUektFcVo1ZjhyQnljUm5MT0dpUy0ybUFEZzJ1c2JUYVdCZGFsZ1lqaTkySlhqYmF4YVYxc2t5V29FcW54WHlaZnA1MGV5WDZ6a1MxVEtKM2d1eENTOUo3c2h5UW1rdU5WWWhrMU9ROVNrMG8wY0NPOGJDdk5aRGliR1hEb1Y5eVN0Q0FYTVVIdFlLSUZlUzZjeXMwWQ?oc=5>

## CATALYSTS

### Advanced Micro Devices (AMD) Stock Price and Data
- Summary: Provides current AMD stock price and related data.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5>

### Cathie Wood makes a surprising shift from Nvidia to AMD
- Summary: Cathie Wood’s ARK Invest shifts investment focus from Nvidia to AMD, buying AMD shares and selling NVDA holdings, signaling confidence in AMD’s prospects.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPZUNqLU5mOWpRRnhOV2VfRGtUYnN4OGJIRjNtbXNvVktEcndvZkkyMThESnJUZHVkZy0yZ1JNRlB3eTQ4MHJzRUxNUlBia0tWdExzbXJuZjB5bzR3bWJ0bG9FWk1nc05GN3ItUXBEUVc2amxOekJLZTFaR3dNWWNQalhfbGM4ZHdCRTAxclA1bzRVTXo1UEpSa3pQTjZwdmpuMHZXUXVHa0pFVlpWUkxrN1YyUDc2dw?oc=5>

### Cathie Wood’s ARK Invest Buys AMD, RKLB, and More; Offloads NVDA Shares
- Summary: ARK Invest purchases AMD and other stocks while divesting NVDA shares, indicating a strategic shift toward AMD and other growth opportunities.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQZzdLZkx0djN0TUc5U1VTWDZNbkU1Tmwya3FsLUhWa05XN1ZKbzA4VFJlc0FPREpoaGluOU1vSjNCdEFPU3hqaTZDUUJoM1lsUjViMDVfVzFZUUNnYURzdnFvN0dncVV6ODFCQ2VSa21IVF9ZZS0xSlhNUXY0U0d5eWFfZHFselZWWVN4VC10Qng2WEtYc3hvSENkbnEwUQ?oc=5>

### Why Advanced Micro Devices Stock Was Falling Today
- Summary: AMD shares dropped today, reflecting market volatility and investor concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOTkQ1TUYyQnZmUFNYai1RdTRmRGFrSkVmc2JUT2tBempMRkF5c3VjTzFkRVd5aDQ2NFJGQ1d2aXhUSm15dnFuVHJ5c283b2lWUS1QWXhBV3JVcDREa2lkY08yVVVVNDl4QlRvRWFLM2NidWkybno2VXRCNlBuLW9TVnFyM25uOURKclVOd0V0OFAwdnZrY2ZjcUx3SHR0UQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **87.06** | **9.77** | **59.38** | **44.70** | **674,356,527,104.00 USD** | **84.02** |
| NVDA | 13.49 | 11.33 | 12.14 | 103.20 | 3,013,680,037,888.00 USD | -31.40 |
| INTC | N/A | 2.46 | 15.47 | 20.90 | 283,183,185,920.00 USD | 30.65 |
| AVGO | 34.66 | 13.71 | 24.59 | 96.70 | 1,540,259,446,784.00 USD | -21.29 |

Peers fetched as_of: 2026-12-10; AMD reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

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

- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZ1RVeEdOWVM2d2x2bnVrNXlsTXdXVndKRXFEQzhzeVgtSzM0X1c4YVlYYlExOVNOekxvWmhpNmk0c3BQUjlNS1E3c1cxTEVrb01Pd0lldnhwWENmYXBncEMzTjVTMVI0VGdJZHVpRm1BcS1EUEE3SGVaaHBwQ0lSOXI5V0RBaDZ0VmJQX3ZGeGFmcnVSbFV0T2NCcHd5dU5EX3Q0ZFVXcE0?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxPZmQyNm5zNm1YOHZMLXpFblA4S05BMEdyeVpVbjl5aGtaVjdDZ3puUXAzOHFIVGlLVFY1eUdxZkhia0pMR2h2R3dyMjF6VXFnQ28xbG40VmFFVXhOQ016RXpNQ1N0a24ycDViX0VGdm4xOGI1WXZ5NzMtZTM5ZXVoLXlVZXR4bVZfOV9wSEV2bFQwYmQ0T05Td0VlbTFpMGZza0pLb1JVUWVURzFRaHI4VDF3Z0t6bEFobzEwR1dWbkFHbXJaXzlReXMwNEFmdlIwUERIS3FSRXpTZU10aldFYXBiODd5di00cXpvYnNVRQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPTWhGZFdsd2dDdHpQVzBhY0szdHBpMHBnRjdmRlVVRFdDN0RKc1lvY3JwQ2hwd2h6WXJWNEotangwakdtbDJLam5wRVB4eGgzMldUanV0eUlEU1NKQ1ZzUkVhZHp2LUN4UkdNclFIV1hVVlJyVU5xYjBjbnNNa1pVelltb1hUN01FYzVlMXdMV2Y3dV9NNGxqaXhOa0dCQQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQX190SVBhWjZkUHRscWl1Tm5EbGxFaE45R2VGaTFfN1JsWnVuUU4ycjRXcHBwR2N0TTdYUnljVWw3Mnp3NzRyZmI0d25FeWZlWWZkWGdmRjdqdk5Hbk9welVoRW14TDlKUXpwSWk0MHprOWh4T3lZYWVwSS1VVndEc2pscWpyTkhtTi0zQ0VOc25xdkpSem41ZVJTaFJVR0RWOUE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPMExuV0ZuUXRXTmtWd1g0T0trZHZ4ZmtCWWg0NDloR2lBRVExRjUxTzFLUmJjZmNVNXkyazRCM0o1a1BBazRnVGIzWHRCYkwxTXlveEJ6cXJaRTFQd0UtUGhNTmhxWUVQeXJOZVQ1RlV4QS1XZDNqaWFsSURzb0RXNm1UQ0c3clZOZWhEVE9pV21QNWwwVkhTaFc3LVg?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxQT3RsWjVkcGo4SFJic2MyYmhlTDZIQi0yUXY3bWNpYkFyZms4czNpNFptVENsZHpVdzZWTmZxajZpNnpLWDR1TW9JNXRWVTFvNDRDaFdJN1JVSTZFVkp1ZEx3V21HcndHZF9wM29Ka3g0bDJNR1hKakw4V2JVQjRiUWNJT1RSRHd5NGMwcTJWRkdFRDd6eGk3M3VTNFJRWFN2?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxQREFja3k3Q2pRYkVQT2lpNzQ3VEtfdnpUektFcVo1ZjhyQnljUm5MT0dpUy0ybUFEZzJ1c2JUYVdCZGFsZ1lqaTkySlhqYmF4YVYxc2t5V29FcW54WHlaZnA1MGV5WDZ6a1MxVEtKM2d1eENTOUo3c2h5UW1rdU5WWWhrMU9ROVNrMG8wY0NPOGJDdk5aRGliR1hEb1Y5eVN0Q0FYTVVIdFlLSUZlUzZjeXMwWQ?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPZUNqLU5mOWpRRnhOV2VfRGtUYnN4OGJIRjNtbXNvVktEcndvZkkyMThESnJUZHVkZy0yZ1JNRlB3eTQ4MHJzRUxNUlBia0tWdExzbXJuZjB5bzR3bWJ0bG9FWk1nc05GN3ItUXBEUVc2amxOekJLZTFaR3dNWWNQalhfbGM4ZHdCRTAxclA1bzRVTXo1UEpSa3pQTjZwdmpuMHZXUXVHa0pFVlpWUkxrN1YyUDc2dw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQZzdLZkx0djN0TUc5U1VTWDZNbkU1Tmwya3FsLUhWa05XN1ZKbzA4VFJlc0FPREpoaGluOU1vSjNCdEFPU3hqaTZDUUJoM1lsUjViMDVfVzFZUUNnYURzdnFvN0dncVV6ODFCQ2VSa21IVF9ZZS0xSlhNUXY0U0d5eWFfZHFselZWWVN4VC10Qng2WEtYc3hvSENkbnEwUQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOTkQ1TUYyQnZmUFNYai1RdTRmRGFrSkVmc2JUT2tBempMRkF5c3VjTzFkRVd5aDQ2NFJGQ1d2aXhUSm15dnFuVHJ5c283b2lWUS1QWXhBV3JVcDREa2lkY08yVVVVNDl4QlRvRWFLM2NidWkybno2VXRCNlBuLW9TVnFyM25uOURKclVOd0V0OFAwdnZrY2ZjcUx3SHR0UQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQU2NsN1dOY0REVzd1b0k4YklXZ0FOM2ZjUDJpYTNsZWxxTEhGVGJ4Y01ISnpmdFlrbmVFUnhIX1UxZmdqSWtpTVVEZTBGSE1qeUpCdjd6ZGdwY2Y0b2ZreVhORzBtcnA1VklLc3h3aWtYaTBzNGF6VjVkeU9GbXF1UDNsdTFJUjNzWU9ra2ZPdU1YMzY3SDBVVA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
