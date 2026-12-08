# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:54:19.489805+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 3, 'ai': 13, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 24.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 340.8000 |
| Return 1D (%) | -4.9134 |
| Return 1W (%) | -6.7247 |
| Return 1M (%) | -9.2265 |
| Return YTD (%) | 13.0276 |
| Return 1Y (%) | 16.8590 |
| Annualized volatility (%) | 46.7231 |
| Beta vs SPY | 2.3677 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.5169 |
| Downside deviation (rf=0, %) | 32.2205 |
| Sortino (rf=0) | 0.7496 |
| Historical VaR 95% (1D, %) | 4.4890 |
| Historical ES 95% (1D, %) | 6.3679 |
| Correlation vs SPY | 0.7678 |
| Tracking error vs SPY (%) | 36.4091 |
| P/E (trailing) | 22.09 |
| P/B | 65.46 |
| EV/EBITDA | 3.12 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 14.55 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 406.9130 |
| Close vs MA50 (%) | -16.2475 |
| MA200 | 402.2178 |
| Close vs MA200 (%) | -15.2698 |
| RSI (14, Wilder) | 40.1769 |
| MACD (12,26) | -13.0803 |
| MACD signal (9) | -14.7185 |
| MACD histogram | 1.6381 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 340.8000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.9134 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.7247 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -9.2265 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.0276 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.8590 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.7231 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 32.2205 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7496 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4890 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3679 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7678 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4091 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3677 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5169 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.5546 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.0868 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 40.1769 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.6381 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -16.2475 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -15.2698 -> Clearly below the moving-average trend level.

## TAILWINDS

### Taiwan Semiconductor Is Up 24% This Year. Can TSM Stock Hit Wall Street's $590 Target by 2028?
- Summary: Duplicate of previous forecast, reinforcing bullish outlook.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5>

### Apple and Nvidia Can't Make Their Chips Without This Foundry Company. Here's Why Its Stock Could Soar.
- Summary: TSMC’s role as foundry for Apple and Nvidia boosts demand, supporting future growth.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxPUzU4SmQzUklZY3U2cTFpazlRNmxOMHVvUEtyWTE4VXhHMG9mcndoMVhsRFZ6R1d6YkhqYmtlOWswODk3MnVrMERfbUphaEJsTGRPSkhRQWtlcTJhUmV0RnI2MmluTTFrTUh3b2hHX1JVUzBPSzFfcjA5T1FNRmtWRkw5NWlsWHRYN1FqSl9RSlM4NjlXZ3E2dFN3TURzWDVrN2dzb0thOTMyc3RDaGVvSTFkSGtGVzBjalRBV3F6dlBGR1ZEZFpnUWVpcXhacF9wMmJXX0NNZ0cxU1E?oc=5>

### Not Nvidia. Not Broadcom. This Is the Artificial Intelligence (AI) Chip Stock Wall Street Is Underestimating for 2027.
- Summary: Wall Street underestimates AI chip stock, suggesting upside potential for TSMC.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi7AFBVV95cUxPYm5sNjFwY2VPUWRkSWZxTkM1eEFTUVVsdmNvSHd2eWlPUktQR1ZTWkQyZHdsVDYyUlVtVzk2T0M1eExlbFF4SER0UVY4VFRlNnNxQ3NRODVvdzJtWXhtUmQyOVVIMXc5OUp2YlU0S1hkaWFSTEdHVFhLZnlDMWxtVTR6VzFrTlpmak9HTFZyUXdMSXBZZVZRR3BMY0VIUDZxcHVZQ1RkQkNlcDdvUGtsMUNFckhwNGZ2TXVMLWFPT2hZMk5tQ01WMnhvU3NWd0tQV1V0UGZsUGdVWUpiWFJvX1JrSzRwRGVXaUZhcg?oc=5>

### Can TSM's Manufacturing Expansion Boost Its Future Growth Prospects?
- Summary: TSM plans to expand manufacturing capacity, potentially enhancing future growth.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxONHBQRmpfMXgtUy1KLXZVY0ZORE5zSFhZZEtFYU1US1hPUFphNEt5eWYxcnVkUzUxRWF5WjFteUE2YTZWUFduR2ZnMlhLZ2V0NVpNQWVzY1UzdGlaeVQ3c0JpMXhBQ1JLWUt4UFNTMTMwbmlMeU9WeTR2YjE4c3NzZkhCZF9wUXlpU0Zrc3hYUW45TXd4NWpyN2RuUkJjenM?oc=5>

## HEADWINDS

### Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Summary: Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5>

### TSMC Falls 4% on Nvidia’s Taiwan Shipment Review: Strategist Says Taiwan Is “In the Firing Line”
- Summary: TSMC Falls 4% on Nvidia’s Taiwan Shipment Review: Strategist Says Taiwan Is “In the Firing Line”
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPdmFLamVtUUtZa1NfU3NYdWE4X1hRVEl2a3ZwemdOUkdhU1NYeWRPOGhsSExpWFpHbEdzTktrdE16OWxTbVZOcXVfbUtQWXc5TGQycTNSNUs0SVFpLUl0amNzUmplZFZlbmVBWlNLVy0zcXFsZnFlSjhxSHdUajdMZHdtTUp4QmxSMTBmRUtEeXNOc1FHWVE?oc=5>

### TSMC Stocks Fall 5.22% as Nvidia's Taiwan Shipment Review Hits Taipei
- Summary: TSMC Stocks Fall 5.22% as Nvidia's Taiwan Shipment Review Hits Taipei
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxQZXpQOXViX0drMXVPTW9WRDNPWTN6ZlZZX1ZlZGRKcUtZbDFPYlJqZE8xMDY3M2EzbjFYYktuVzEtVnVBWFBwZnMwZlJGUzN1VXNoMGRfbjl1a0RhZldvc3FsSHlxV2prYU5IU21XVVZaZV9IZVpJb1gtWEtwSlVhc3BWbklFbFZkWFF6TWE1UzdKZ2pFWVBvSFZOQjM5NTdmaTdfWkJpMXMwVnJEaDF0NU1LeC1Wa3ZnckFZdmdWbjhrQTdyT1VR?oc=5>

### TSMC Is Down 26% From Its October High, but C.C. Wei Doesn’t Have “Any More Wafers to Share”
- Summary: TSM shares fell 26% from peak; CEO indicates limited wafer supply.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPWm5MaWdBWDJudVl2RkJRUVY4Y04yQzBTaG9kQkpWMVBzTnlLVHBHZ3pHNmdwNlJzVm5OZ1owUFFxeTlQUTNWSWlkeEpFOXF0VVgwOEduc1hQUXFBNEI5TEVNMERSUDFnMWxlZTJSRkdwUUZNU3V5T1hHWTRPazhXUHRiU1A3dnJ6bGtxQzAtU3RPeVZzU1NJUEg4UUtUbkhVS29UVW1OWkRUbzliYVRHUmp3?oc=5>

### Taiwan Semiconductor Is Up 24% This Year but It's Lagging Behind Intel and AMD. Could TSM Stock Catch Up and Hit $500 in 2027?
- Summary: Despite gains, TSM lags peers, raising doubts about reaching $500 target.
- Date: 2026-12-02 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5>

### Can TSMC (TSM) Keep AI Growth Ahead of Its Rising Investment Bill?
- Summary: TSMC faces challenge balancing AI growth with rising investment costs.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNZWFKSFc5ZHNOdFpQSU16RkNncS1uNmNIeWZxa29ZTG92ZDk1TGlCSERoQUE2RXcwUkFlaXQ2YXV0UmhwNVlUUHB4ZXMtWGdUdHgwc3dmUHB6bWVuTWdCTndqbEhKSDdOSGxNdTc0U1lZRmR6NWR1Nm9FaXpCOEhhZkZ3RVBXZUUyTFNtMFB5c0Q?oc=5>

### Taiwan shares slide as Nvidia shipment review deepens AI concerns (EWT:NYSEARCA)
- Summary: Nvidia shipment review pressures Taiwan shares, potentially impacting TSMC.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQVnRjWnduMEFyTHRwODBwUDNqd0lLeDNlQ3FJaVV2cktHTmQ4ZkdFRkxKZnhwWThfUmkzeVUwTjB6bHhZb1ZpUktxd01KQWVBZTJFQ3ZXb1M3cW9kLVdrdE9KV0kxU0V4RzhmUGpyUmhKR3RxbmswRkhCMGJXTG5xYVVzNEVMUmlGczJHcFAtTlpySmpjdkJBY0s3ZURNSjVuUFRhTVNn?oc=5>

### Taiwan Semiconductor vs. Broadcom: One Bottleneck Separates Foundry Scale From Custom AI Chips
- Summary: Foundry bottleneck limits TSMC's custom AI chip production.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxNSEFLeWRCODVSLVJCbGVsZHI5bDFVdHJ4Wm9femJhYWkzSWdwRDhrUDZuRW93MWYxT2MyYU1OZHQyY2l4amctN0R5eHUtU3RUa0RnYm9FNzNkbU1RNUVPd21GeFhGeWJfR0lCR1VGM2RseUxaQXF5ZGhWNWhrZGlmQWVIYnhESHB3NDNtb0t0dDZfekdueW9ySzBIcHBGOGh0UUlRLVRLVjRWSUhMeTJSVnpvaXRrWGNBSVlGbkFsOVdxRlhMazNXUFNQSElQczVVMkE?oc=5>

## CATALYSTS

### SK Hynix, TSMC Reportedly Look to Cut Dependence on Nvidia Amid Jensen Huang's Woes
- Summary: TSMC seeks to reduce reliance on Nvidia, potentially limiting future revenue streams.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNbXM1X3BkYzA3dV8xWFRMYkFQdzl1bWx0V2p5UkdVZjJ3bFNUWUxOR3JsX04xS1RKbVd3ejF1blk5RzVQSkhueGF3SkY4SmdqcVVWd3ZNTXFsTkRsbGQwa184RkFWeWFHR3VtRE9fbzJ0YUZ4OGVfb2RVVmFOZGpla0x2U0VXZE0wYU45cHYzMXVqdUttSklQU29aR0hvOE5Qbk9DQkJhQUxHalVfaG50dlB6SC05NmY4eFM3OS12R2tfYU9P?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) is Officially the #6 Stock Among Hedge Funds
- Summary: Hedge funds rank TSM as their sixth most held stock, indicating strong institutional interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5>

### TSMC Stocks Slide 2.62% as China Curbs and Nvidia Scrutiny Rattle Chips
- Summary: TSMC shares fell 2.62% amid China restrictions and Nvidia scrutiny, reflecting market concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNNUM3NkE1d3hxRE9TREdoN19XakxtMi1ZOU1MdjMxV091eEhtbTJGeGFwMmRtYlpDZ05IaUtJZmxKSm1Va3ZGV2FTUDhueXRYeF9LWXlZUlNIQm16WmxJN0YtZGFzdE1UWTdqWDMzNU9WU010N1o4RDUxMWJhTjNFYlcwcEtPOW52alNTSWtsQXQ?oc=5>

### TSMC says Arizona investment remains at $265 billion, contradicting Trump By Investing.com
- Summary: TSMC confirms $265B Arizona investment, maintaining commitment.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbWdzQlEtN0puczBTaXpCVUtqLXhfQVlQNTdMcVVQa19CR3BFMjR5UG0zTWZ1d3N4V1NKTGdQc2h2UDQ2VjJZMHNQN05HNnJWcGEtVlRqYVBYSnNVTUJSTE42REVwaHFGdVlBbUFtMWM0X3ZOYk5iVE9rc05pSHBBZFB3RDFWLUpfbk83N2oyX3F1YjdKUXZyTGJSbzJwR1QwV2s1WEpZX2l3T3ZUUjdZWndKTkFBUTE4MWx2SUtnZFA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **22.09** | **65.46** | **3.12** | **50.90** | **1,767,549,960,192.00 USD** | **16.86** |
| UMC | 12.52 | 2.29 | -0.33 | 25.60 | 33,350,330,368.00 USD | 68.37 |
| GFS | 103.97 | 1.70 | 9.74 | 12.50 | 20,285,560,832.00 USD | -6.20 |
| INTC | N/A | 2.57 | 16.12 | 20.90 | 295,726,579,712.00 USD | 34.36 |

Peers fetched as_of: 2026-12-07; TSM reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxPUzU4SmQzUklZY3U2cTFpazlRNmxOMHVvUEtyWTE4VXhHMG9mcndoMVhsRFZ6R1d6YkhqYmtlOWswODk3MnVrMERfbUphaEJsTGRPSkhRQWtlcTJhUmV0RnI2MmluTTFrTUh3b2hHX1JVUzBPSzFfcjA5T1FNRmtWRkw5NWlsWHRYN1FqSl9RSlM4NjlXZ3E2dFN3TURzWDVrN2dzb0thOTMyc3RDaGVvSTFkSGtGVzBjalRBV3F6dlBGR1ZEZFpnUWVpcXhacF9wMmJXX0NNZ0cxU1E?oc=5
- https://news.google.com/rss/articles/CBMi7AFBVV95cUxPYm5sNjFwY2VPUWRkSWZxTkM1eEFTUVVsdmNvSHd2eWlPUktQR1ZTWkQyZHdsVDYyUlVtVzk2T0M1eExlbFF4SER0UVY4VFRlNnNxQ3NRODVvdzJtWXhtUmQyOVVIMXc5OUp2YlU0S1hkaWFSTEdHVFhLZnlDMWxtVTR6VzFrTlpmak9HTFZyUXdMSXBZZVZRR3BMY0VIUDZxcHVZQ1RkQkNlcDdvUGtsMUNFckhwNGZ2TXVMLWFPT2hZMk5tQ01WMnhvU3NWd0tQV1V0UGZsUGdVWUpiWFJvX1JrSzRwRGVXaUZhcg?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxONHBQRmpfMXgtUy1KLXZVY0ZORE5zSFhZZEtFYU1US1hPUFphNEt5eWYxcnVkUzUxRWF5WjFteUE2YTZWUFduR2ZnMlhLZ2V0NVpNQWVzY1UzdGlaeVQ3c0JpMXhBQ1JLWUt4UFNTMTMwbmlMeU9WeTR2YjE4c3NzZkhCZF9wUXlpU0Zrc3hYUW45TXd4NWpyN2RuUkJjenM?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPdmFLamVtUUtZa1NfU3NYdWE4X1hRVEl2a3ZwemdOUkdhU1NYeWRPOGhsSExpWFpHbEdzTktrdE16OWxTbVZOcXVfbUtQWXc5TGQycTNSNUs0SVFpLUl0amNzUmplZFZlbmVBWlNLVy0zcXFsZnFlSjhxSHdUajdMZHdtTUp4QmxSMTBmRUtEeXNOc1FHWVE?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxQZXpQOXViX0drMXVPTW9WRDNPWTN6ZlZZX1ZlZGRKcUtZbDFPYlJqZE8xMDY3M2EzbjFYYktuVzEtVnVBWFBwZnMwZlJGUzN1VXNoMGRfbjl1a0RhZldvc3FsSHlxV2prYU5IU21XVVZaZV9IZVpJb1gtWEtwSlVhc3BWbklFbFZkWFF6TWE1UzdKZ2pFWVBvSFZOQjM5NTdmaTdfWkJpMXMwVnJEaDF0NU1LeC1Wa3ZnckFZdmdWbjhrQTdyT1VR?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPWm5MaWdBWDJudVl2RkJRUVY4Y04yQzBTaG9kQkpWMVBzTnlLVHBHZ3pHNmdwNlJzVm5OZ1owUFFxeTlQUTNWSWlkeEpFOXF0VVgwOEduc1hQUXFBNEI5TEVNMERSUDFnMWxlZTJSRkdwUUZNU3V5T1hHWTRPazhXUHRiU1A3dnJ6bGtxQzAtU3RPeVZzU1NJUEg4UUtUbkhVS29UVW1OWkRUbzliYVRHUmp3?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZWFKSFc5ZHNOdFpQSU16RkNncS1uNmNIeWZxa29ZTG92ZDk1TGlCSERoQUE2RXcwUkFlaXQ2YXV0UmhwNVlUUHB4ZXMtWGdUdHgwc3dmUHB6bWVuTWdCTndqbEhKSDdOSGxNdTc0U1lZRmR6NWR1Nm9FaXpCOEhhZkZ3RVBXZUUyTFNtMFB5c0Q?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQVnRjWnduMEFyTHRwODBwUDNqd0lLeDNlQ3FJaVV2cktHTmQ4ZkdFRkxKZnhwWThfUmkzeVUwTjB6bHhZb1ZpUktxd01KQWVBZTJFQ3ZXb1M3cW9kLVdrdE9KV0kxU0V4RzhmUGpyUmhKR3RxbmswRkhCMGJXTG5xYVVzNEVMUmlGczJHcFAtTlpySmpjdkJBY0s3ZURNSjVuUFRhTVNn?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxNSEFLeWRCODVSLVJCbGVsZHI5bDFVdHJ4Wm9femJhYWkzSWdwRDhrUDZuRW93MWYxT2MyYU1OZHQyY2l4amctN0R5eHUtU3RUa0RnYm9FNzNkbU1RNUVPd21GeFhGeWJfR0lCR1VGM2RseUxaQXF5ZGhWNWhrZGlmQWVIYnhESHB3NDNtb0t0dDZfekdueW9ySzBIcHBGOGh0UUlRLVRLVjRWSUhMeTJSVnpvaXRrWGNBSVlGbkFsOVdxRlhMazNXUFNQSElQczVVMkE?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNbXM1X3BkYzA3dV8xWFRMYkFQdzl1bWx0V2p5UkdVZjJ3bFNUWUxOR3JsX04xS1RKbVd3ejF1blk5RzVQSkhueGF3SkY4SmdqcVVWd3ZNTXFsTkRsbGQwa184RkFWeWFHR3VtRE9fbzJ0YUZ4OGVfb2RVVmFOZGpla0x2U0VXZE0wYU45cHYzMXVqdUttSklQU29aR0hvOE5Qbk9DQkJhQUxHalVfaG50dlB6SC05NmY4eFM3OS12R2tfYU9P?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNNUM3NkE1d3hxRE9TREdoN19XakxtMi1ZOU1MdjMxV091eEhtbTJGeGFwMmRtYlpDZ05IaUtJZmxKSm1Va3ZGV2FTUDhueXRYeF9LWXlZUlNIQm16WmxJN0YtZGFzdE1UWTdqWDMzNU9WU010N1o4RDUxMWJhTjNFYlcwcEtPOW52alNTSWtsQXQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQbWdzQlEtN0puczBTaXpCVUtqLXhfQVlQNTdMcVVQa19CR3BFMjR5UG0zTWZ1d3N4V1NKTGdQc2h2UDQ2VjJZMHNQN05HNnJWcGEtVlRqYVBYSnNVTUJSTE42REVwaHFGdVlBbUFtMWM0X3ZOYk5iVE9rc05pSHBBZFB3RDFWLUpfbk83N2oyX3F1YjdKUXZyTGJSbzJwR1QwV2s1WEpZX2l3T3ZUUjdZWndKTkFBUTE4MWx2SUtnZFA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
