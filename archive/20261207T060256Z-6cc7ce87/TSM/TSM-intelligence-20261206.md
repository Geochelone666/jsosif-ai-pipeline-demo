# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-06**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-06**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-07T06:16:15.772652+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 15, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261206T054233Z-9efaec0f/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 4}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 358.4100 |
| Return 1D (%) | -4.6909 |
| Return 1W (%) | 1.4349 |
| Return 1M (%) | -9.4352 |
| Return YTD (%) | 18.8680 |
| Return 1Y (%) | 23.6484 |
| Annualized volatility (%) | 46.4168 |
| Beta vs SPY | 2.3515 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.6902 |
| Downside deviation (rf=0, %) | 31.7771 |
| Sortino (rf=0) | 1.0082 |
| Historical VaR 95% (1D, %) | 4.4654 |
| Historical ES 95% (1D, %) | 6.3346 |
| Correlation vs SPY | 0.7646 |
| Tracking error vs SPY (%) | 36.2084 |
| P/E (trailing) | 23.23 |
| P/B | 68.84 |
| EV/EBITDA | 3.33 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 15.31 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 409.1092 |
| Close vs MA50 (%) | -12.3926 |
| MA200 | 402.3521 |
| Close vs MA200 (%) | -10.9213 |
| RSI (14, Wilder) | 44.1964 |
| MACD (12,26) | -11.9554 |
| MACD signal (9) | -15.1280 |
| MACD histogram | 3.1726 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 358.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.6909 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.4349 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -9.4352 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 18.8680 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 23.6484 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.4168 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.7771 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0082 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4654 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3346 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7646 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.2084 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3515 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6902 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.3067 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.2281 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.1964 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.1726 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.3926 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -10.9213 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC: Healthy Balance Sheet, 30%+ FCF Margin, And 20x P/E Make It A Buy (TSM)
- Summary: Analyst praises TSMC’s strong balance sheet, high free‑cash‑flow margin, and attractive valuation, recommending a buy.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOY1JlRE5TUHZRRlFvQXR5YnZhc3lsODI5QUFJazZqUEplc2VKTjZYMXNqOGNkcEFnbjZvZzJqQVNFR0E3NHBtQUdTM2l0Y2dlOVNzMjFEUV8xLTlRSzBoNGFrLUZzTVYycUpjNTRnVjNsZG5HNzI1bFZYLVMyazRTNDFXRkNxT001TGNwUmNkNjd1MGU0U1JfUnIxX0Jqd1lULXI5d1Y1bW9ZS2NlWmxpd29tRkF5QWVLSTNB?oc=5>

### Taiwan Semiconductor Is Up 24% This Year. Can TSM Stock Hit Wall Street's $590 Target by 2028?
- Summary: Duplicate of previous forecast, reinforcing bullish outlook.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5>

### Taiwan Semiconductor Is Up 24% This Year. Can TSM Stock Hit Wall Street’s $590 Target by 2028?
- Summary: Year‑to‑date gains raise question of reaching $590 target by 2028.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPZkM3SFktelJqSlJzNFlJU240eVFvdU1pTUprRmczbUhQMmVHYVNwSW5td053X2lYNnhITE5QSUE0a0x1TmduVi1xeElWVG13TzhxaXdIN1MwdlRZa3IxRTdPVWZMbG9LREJUTUR5elRjZ0R5blo1ZUJ1TnNxVXJibS1zczNfVVJxUFNxQ2NUSFA1dXNFVjc1MU9uRFc0Sk0?oc=5>

### Apple and Nvidia Can't Make Their Chips Without This Foundry Company. Here's Why Its Stock Could Soar.
- Summary: TSMC’s role as foundry for Apple and Nvidia boosts demand, supporting future growth.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxPUzU4SmQzUklZY3U2cTFpazlRNmxOMHVvUEtyWTE4VXhHMG9mcndoMVhsRFZ6R1d6YkhqYmtlOWswODk3MnVrMERfbUphaEJsTGRPSkhRQWtlcTJhUmV0RnI2MmluTTFrTUh3b2hHX1JVUzBPSzFfcjA5T1FNRmtWRkw5NWlsWHRYN1FqSl9RSlM4NjlXZ3E2dFN3TURzWDVrN2dzb0thOTMyc3RDaGVvSTFkSGtGVzBjalRBV3F6dlBGR1ZEZFpnUWVpcXhacF9wMmJXX0NNZ0cxU1E?oc=5>

### TSMC Is Over 24% Off Its High. I'd Buy the Dip.
- Summary: TSMC stock is 24% below peak; buy recommendation.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOeVNTakY0d1Y4TUZhd3FoTnZZbVRTc0dIVEh3WWM2STJuT3BMdlkwUHJRV09BQlpBa3pET3ZGLXdJNDRSUXlXaGpBV2JYcTY1RTB6R1ZqbzZJNDJtN1hMOVRLejBiRTVvVU5Hdm1fY3E5bFdVSTNaTUo1RWM3ZkhUXzJCNDl5cUV3T2twSzNPMA?oc=5>

### Taiwan Semiconductor is Down 10% in 6 Months: This Wall Street Desk Says 165% Gains to Come
- Summary: TSMC down 10% over 6 months; analyst predicts 165% upside.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOTnZ2UEp2TkFKVnVuYzNSRXcyMFJ4SU5KazlsQU10RDVZNmJhYmtXTnBRYmJ4bUxjWk5JLS1yNEg1dVlhNjFjcXptRmxFRzZHVGNtU0Q1bWQ1cGRfOUZQc19GMUhQam9xRmNSUGVuSlZJNngySndpdm0ybkpMR0c0aWYzUWtlYW9HVE5lM3JZU1ZvTVZwWXdTWmRoQQ?oc=5>

## HEADWINDS

### Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Summary: Taiwan Semiconductor Manufacturing Company Limited (TSM): Profit Is Soaring While the Stock Falls
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5>

### TSMC Is Down 26% From Its October High, but C.C. Wei Doesn’t Have “Any More Wafers to Share”
- Summary: TSM shares fell 26% from peak; CEO indicates limited wafer supply.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPWm5MaWdBWDJudVl2RkJRUVY4Y04yQzBTaG9kQkpWMVBzTnlLVHBHZ3pHNmdwNlJzVm5OZ1owUFFxeTlQUTNWSWlkeEpFOXF0VVgwOEduc1hQUXFBNEI5TEVNMERSUDFnMWxlZTJSRkdwUUZNU3V5T1hHWTRPazhXUHRiU1A3dnJ6bGtxQzAtU3RPeVZzU1NJUEg4UUtUbkhVS29UVW1OWkRUbzliYVRHUmp3?oc=5>

### Why is Taiwan Semiconductor Manufacturing stock sliding today?
- Summary: TSM stock is declining today; reasons unclear.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNSllyTHJkWEJybU5ONmc3b01MNG5WbERvSWxfUmVFXzNuOVlnRE5aLWl5dExyZTh3YzFqeU5TR2hCME9HMnVpS1paVVc0T254REF4UzNsYnJFUERTcGV6VTNWb2FMcFliNkptcEVZQXY1ZVZwX0U0VlRzY2JLcTN1QjBfTjhtZXhEUzAxblg1dW1nSm5tTzZfSzFXeVVHdWdmaTRGTi1pN1lRWnl5S1JZWGR2MEo3amk2NWFSVllCckI?oc=5>

### Qualcomm vs. Taiwan Semiconductor Manufacturing: Which Chip Stock Is a Better Buy for 2027?
- Summary: Comparison suggests TSM may lag behind competitors, potentially deterring investors.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxQdDlrdnlQRXMwMENMU1JIR18tZFB6b1JoX25ZUERScHZ6SkZxMDhOdnNMa0NzZUJfY3FlWWZpRWhab1hJaC1TUlRZdHczaHR0Y0NQZ0prNXplcUJXZzVsM21qcmNJUGNPVnRQRmRmV3hOallLRmR4c1l4WUd1NTZ5SGxsUnpMb3BRc19qUHpXTnVwU0J2Rk41X21yNUxrc0YxZzlNamRqZTh1WW5FTmRGU29CODZVSmhLVFRzMl90LWRyR3RzTE1pTTFBb2dsUzhTSlFYWmdTZjI?oc=5>

### Taiwan Semiconductor Is Up 24% This Year but It's Lagging Behind Intel and AMD. Could TSM Stock Catch Up and Hit $500 in 2027?
- Summary: Despite gains, TSM lags peers, raising doubts about reaching $500 target.
- Date: 2026-12-02 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5>

## CATALYSTS

### Taiwan Semiconductor Manufacturing (TSM) is Officially the #6 Stock Among Hedge Funds
- Summary: Hedge funds rank TSM as their sixth most held stock, indicating strong institutional interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5>

### TSMC Stocks Slide 2.62% as China Curbs and Nvidia Scrutiny Rattle Chips
- Summary: TSMC shares fell 2.62% amid China restrictions and Nvidia scrutiny, reflecting market concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNNUM3NkE1d3hxRE9TREdoN19XakxtMi1ZOU1MdjMxV091eEhtbTJGeGFwMmRtYlpDZ05IaUtJZmxKSm1Va3ZGV2FTUDhueXRYeF9LWXlZUlNIQm16WmxJN0YtZGFzdE1UWTdqWDMzNU9WU010N1o4RDUxMWJhTjNFYlcwcEtPOW52alNTSWtsQXQ?oc=5>

### Taiwan Semiconductor Has No Real Rival, and That's Why It's a No-Brainer Buy
- Summary: Analyst endorses TSMC as a strong buy due to lack of competition.
- Date: 2026-12-05 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPTUZLbktiMzBQYUdZem54UnBVb3J0UEVUT2lBOEVpZlVKYWkzdXM4eGgxOTlLellXclhZRlhnUlRHUWUzdkpQQkF1SEZEbzVRWjBtRkV0aElZYjdXQzVtUHd1Z3NtME8zTnA4bU51US0zMERUTlJ4Y0k4ZEhJQ0dVV2NmeVlJSmJ5QmJVSFZQSDBUNjhnUVZCbkNaVXp4aUt6U0hVUFRHbHJVOUE?oc=5>

### SK Hynix, TSMC Reportedly Look to Cut Dependence on Nvidia Amid Jensen Huang's Woes
- Summary: TSMC seeks to reduce reliance on Nvidia, potentially limiting future revenue streams.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNbXM1X3BkYzA3dV8xWFRMYkFQdzl1bWx0V2p5UkdVZjJ3bFNUWUxOR3JsX04xS1RKbVd3ejF1blk5RzVQSkhueGF3SkY4SmdqcVVWd3ZNTXFsTkRsbGQwa184RkFWeWFHR3VtRE9fbzJ0YUZ4OGVfb2RVVmFOZGpla0x2U0VXZE0wYU45cHYzMXVqdUttSklQU29aR0hvOE5Qbk9DQkJhQUxHalVfaG50dlB6SC05NmY4eFM3OS12R2tfYU9P?oc=5>

### Prediction: This Will Be Taiwan Semiconductor's Stock Price by the End of 2027
- Summary: Forecast projects TSMC’s stock price trajectory through 2027.
- Date: 2026-12-03 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQMHpXY25VODZXTEt2d3FSc3ZTcHdsWExYVmhoZWEtREFhV0IwRDZwRkJmcGpSbl95UzJTelV6RF9sVVJ5S2h5aERfUEpmVkNrNVcwdTF3eTdvc0gzQUI2VG1QX1dzd0J4OVhEbEtnbWlHYllqYnZ6V2ZmNjFRdFJjZWpYRXM0dDl0MS1MUGRnVHRWX0ZzMnNJU2xzdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **23.23** | **68.84** | **3.33** | **50.90** | **1,858,883,813,376.00 USD** | **23.65** |
| UMC | 13.06 | 2.39 | -0.31 | 25.60 | 34,782,859,264.00 USD | 78.95 |
| GFS | 110.26 | 1.80 | 10.34 | 12.50 | 21,511,948,288.00 USD | 3.09 |
| INTC | N/A | 2.70 | 16.92 | 20.90 | 310,980,640,768.00 USD | 44.47 |

Peers fetched as_of: 2026-12-06; TSM reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-06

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

- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOY1JlRE5TUHZRRlFvQXR5YnZhc3lsODI5QUFJazZqUEplc2VKTjZYMXNqOGNkcEFnbjZvZzJqQVNFR0E3NHBtQUdTM2l0Y2dlOVNzMjFEUV8xLTlRSzBoNGFrLUZzTVYycUpjNTRnVjNsZG5HNzI1bFZYLVMyazRTNDFXRkNxT001TGNwUmNkNjd1MGU0U1JfUnIxX0Jqd1lULXI5d1Y1bW9ZS2NlWmxpd29tRkF5QWVLSTNB?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPbW1CalpqdEZzaXRZRUR5b3kyUmNGc0xjZWU3eEs5cXZURmY4TWg5X29pc0J0U1dTSUx6REpBX3hPb09DaVh1S3RXbDg3US13YnkxRUxKamRzSVpCN1BVaTFNRldHQTBMTTZISVNiWGN3QllpWHd1U0dBdWZaSjNYSkNZVGNiMG9QcDlLemlKMEtMYXd2WXBfLUZRcTMzbHpwQ09QZlVjWXFrQWtMUE9KZk5MdDBBUXViVUNXaEkzbFF3U2ozZDFLRFZBeXJoQQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPZkM3SFktelJqSlJzNFlJU240eVFvdU1pTUprRmczbUhQMmVHYVNwSW5td053X2lYNnhITE5QSUE0a0x1TmduVi1xeElWVG13TzhxaXdIN1MwdlRZa3IxRTdPVWZMbG9LREJUTUR5elRjZ0R5blo1ZUJ1TnNxVXJibS1zczNfVVJxUFNxQ2NUSFA1dXNFVjc1MU9uRFc0Sk0?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxPUzU4SmQzUklZY3U2cTFpazlRNmxOMHVvUEtyWTE4VXhHMG9mcndoMVhsRFZ6R1d6YkhqYmtlOWswODk3MnVrMERfbUphaEJsTGRPSkhRQWtlcTJhUmV0RnI2MmluTTFrTUh3b2hHX1JVUzBPSzFfcjA5T1FNRmtWRkw5NWlsWHRYN1FqSl9RSlM4NjlXZ3E2dFN3TURzWDVrN2dzb0thOTMyc3RDaGVvSTFkSGtGVzBjalRBV3F6dlBGR1ZEZFpnUWVpcXhacF9wMmJXX0NNZ0cxU1E?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOeVNTakY0d1Y4TUZhd3FoTnZZbVRTc0dIVEh3WWM2STJuT3BMdlkwUHJRV09BQlpBa3pET3ZGLXdJNDRSUXlXaGpBV2JYcTY1RTB6R1ZqbzZJNDJtN1hMOVRLejBiRTVvVU5Hdm1fY3E5bFdVSTNaTUo1RWM3ZkhUXzJCNDl5cUV3T2twSzNPMA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOTnZ2UEp2TkFKVnVuYzNSRXcyMFJ4SU5KazlsQU10RDVZNmJhYmtXTnBRYmJ4bUxjWk5JLS1yNEg1dVlhNjFjcXptRmxFRzZHVGNtU0Q1bWQ1cGRfOUZQc19GMUhQam9xRmNSUGVuSlZJNngySndpdm0ybkpMR0c0aWYzUWtlYW9HVE5lM3JZU1ZvTVZwWXdTWmRoQQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOalJLbmJFcER5eFdJdDM0c0dLNlhlOHNpeEIyZlAyZVFCZ0xaY3JMVllpT3Etd2J6cEV2b2M1bW5SbXI4SUVuSnpCZlA2bkpYNWVIbXNZMEJWeHU0VURuZ1UzTEM1dmxyeUxNMW53eWhNWl92WXdTMmpwdG51bExvMlV0R0NvTzI2Ykw4bC05ZGo2RU9iQm9jdmVXYXNCZFpNaGkwbk1OQmxTMWxNQlRZSEVTa1Zhdw?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPWm5MaWdBWDJudVl2RkJRUVY4Y04yQzBTaG9kQkpWMVBzTnlLVHBHZ3pHNmdwNlJzVm5OZ1owUFFxeTlQUTNWSWlkeEpFOXF0VVgwOEduc1hQUXFBNEI5TEVNMERSUDFnMWxlZTJSRkdwUUZNU3V5T1hHWTRPazhXUHRiU1A3dnJ6bGtxQzAtU3RPeVZzU1NJUEg4UUtUbkhVS29UVW1OWkRUbzliYVRHUmp3?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNSllyTHJkWEJybU5ONmc3b01MNG5WbERvSWxfUmVFXzNuOVlnRE5aLWl5dExyZTh3YzFqeU5TR2hCME9HMnVpS1paVVc0T254REF4UzNsYnJFUERTcGV6VTNWb2FMcFliNkptcEVZQXY1ZVZwX0U0VlRzY2JLcTN1QjBfTjhtZXhEUzAxblg1dW1nSm5tTzZfSzFXeVVHdWdmaTRGTi1pN1lRWnl5S1JZWGR2MEo3amk2NWFSVllCckI?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQdDlrdnlQRXMwMENMU1JIR18tZFB6b1JoX25ZUERScHZ6SkZxMDhOdnNMa0NzZUJfY3FlWWZpRWhab1hJaC1TUlRZdHczaHR0Y0NQZ0prNXplcUJXZzVsM21qcmNJUGNPVnRQRmRmV3hOallLRmR4c1l4WUd1NTZ5SGxsUnpMb3BRc19qUHpXTnVwU0J2Rk41X21yNUxrc0YxZzlNamRqZTh1WW5FTmRGU29CODZVSmhLVFRzMl90LWRyR3RzTE1pTTFBb2dsUzhTSlFYWmdTZjI?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNNUM3NkE1d3hxRE9TREdoN19XakxtMi1ZOU1MdjMxV091eEhtbTJGeGFwMmRtYlpDZ05IaUtJZmxKSm1Va3ZGV2FTUDhueXRYeF9LWXlZUlNIQm16WmxJN0YtZGFzdE1UWTdqWDMzNU9WU010N1o4RDUxMWJhTjNFYlcwcEtPOW52alNTSWtsQXQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPTUZLbktiMzBQYUdZem54UnBVb3J0UEVUT2lBOEVpZlVKYWkzdXM4eGgxOTlLellXclhZRlhnUlRHUWUzdkpQQkF1SEZEbzVRWjBtRkV0aElZYjdXQzVtUHd1Z3NtME8zTnA4bU51US0zMERUTlJ4Y0k4ZEhJQ0dVV2NmeVlJSmJ5QmJVSFZQSDBUNjhnUVZCbkNaVXp4aUt6U0hVUFRHbHJVOUE?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPUmdLbXV2cjF6WGZndTN4Qzg2RjhZQmNXcE5kQ3NDVmpRbl8tclJHeFFpcjBVd29GLW4wX1lOa1E2bkhKYmxaMzExSTQtS2N2Q3F1a0JwX0VhemJ5NWFYNVRjWFRwS0ZIT1NKdGdGcUdEZzFPblFPckdUVVpzam5WNnRtS1VXN0xGQjdMdkNEMzVqUS1GbXp6UV84SThfeG9j?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNbXM1X3BkYzA3dV8xWFRMYkFQdzl1bWx0V2p5UkdVZjJ3bFNUWUxOR3JsX04xS1RKbVd3ejF1blk5RzVQSkhueGF3SkY4SmdqcVVWd3ZNTXFsTkRsbGQwa184RkFWeWFHR3VtRE9fbzJ0YUZ4OGVfb2RVVmFOZGpla0x2U0VXZE0wYU45cHYzMXVqdUttSklQU29aR0hvOE5Qbk9DQkJhQUxHalVfaG50dlB6SC05NmY4eFM3OS12R2tfYU9P?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQMHpXY25VODZXTEt2d3FSc3ZTcHdsWExYVmhoZWEtREFhV0IwRDZwRkJmcGpSbl95UzJTelV6RF9sVVJ5S2h5aERfUEpmVkNrNVcwdTF3eTdvc0gzQUI2VG1QX1dzd0J4OVhEbEtnbWlHYllqYnZ6V2ZmNjFRdFJjZWpYRXM0dDl0MS1MUGRnVHRWX0ZzMnNJU2xzdw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNS2N2VlNmYUZkQmlvX19sMElRWElCTjdCTUZwZzFXc0JyaHBrV3dBVEhnOTN1QlV6ZXcwb3NtekxJV1BlYUdhdUpxLWc0YTkyb1kxYVV3UEwxcjNhRXA0RzV1UERJM19xd0ZQSmhkR3pSaUwxcFpYNDh4dDlXZHFXejUtRnpNSi1nN0NCa2VGakUzMHozeXlKWEFkQ19zTzJOUS1SdjJaQ0ZNdUFnMUh3Rk03MEo0a29RYlJkcA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
