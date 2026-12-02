# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:12:40.590113+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 0, 'ai': 13, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 9 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 378.3200 |
| Return 1D (%) | 3.5444 |
| Return 1W (%) | 8.3391 |
| Return 1M (%) | -6.8476 |
| Return YTD (%) | 25.4713 |
| Return 1Y (%) | 32.8991 |
| Annualized volatility (%) | 46.1345 |
| Beta vs SPY | 2.3435 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.8488 |
| Downside deviation (rf=0, %) | 31.3728 |
| Sortino (rf=0) | 1.2481 |
| Historical VaR 95% (1D, %) | 4.3901 |
| Historical ES 95% (1D, %) | 6.3161 |
| Correlation vs SPY | 0.7628 |
| Tracking error vs SPY (%) | 36.0135 |
| P/E (trailing) | 23.42 |
| P/B | 71.89 |
| EV/EBITDA | 3.55 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 15.98 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 414.0022 |
| Close vs MA50 (%) | -8.6188 |
| MA200 | 402.2186 |
| Close vs MA200 (%) | -5.9417 |
| RSI (14, Wilder) | 49.1368 |
| MACD (12,26) | -15.6006 |
| MACD signal (9) | -17.5853 |
| MACD histogram | 1.9847 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 378.3200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.5444 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.3391 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.8476 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 25.4713 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 32.8991 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.1345 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.3728 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.2481 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3901 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3161 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7628 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.0135 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3435 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8488 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.9840 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.4212 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.1368 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.9847 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -8.6188 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.9417 -> Clearly below the moving-average trend level.

## TAILWINDS

### Taiwan Semiconductor Will Cross $200B in Annual Revenue Before ASML Reaches $60B—Making Foundry Scale the Faster Cash-Growth Bet
- Summary: TSMC projected to surpass $200B revenue, indicating strong growth potential.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi_wFBVV95cUxPQmZrMFkteEQxazJJN2NWTGNxa25DLTJOVi1zZ05HUnhOLVZMV1A5S25QZ0VxendxR01TLUZFamF0Q3JSTmNLc2lHY2VpdGhIQ0ZsTFNsNWl6bEdLNEFXbFRWanBuLUhVZnlQbmI2cThMTi02Yjd1X0VlMERVQ1NFd0VMU0V0QS0xOW1jVXR1ZmJhdENUci1DZEM3TzRoa3oyVmZYQlVDQ1pKV1l0MjAwYnFkTzB1cmFKZU9hUFdaTEp5TlowSWpVMG5PYm1hbjY3Z1NYQU5JYmd3VkZkTmVxNmoxUWZNemREbWptdTlDektxQzU4SVhhOFZzSksxdVk?oc=5>

### TSMC: Unlocking Margin Upside As 2nm Scales (NYSE:TSM)
- Summary: TSMC’s 2nm process scaling boosts margin potential, signaling stronger future earnings.
- Date: 2026-12-01 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNSUxPek1qWDlUUzR2Sm50V2pENHFTdUE0bm9RMlNrTGJlWllmaWw3d3IyM1V6VjEzWUh3MkEzMlhUYlFiWE9DMWtIZmthUGc3ejVNTEtvTi1OLXlPRjVLdHM5N1pyempYclhSaDUtSVdQX0Z5dS04SVRuZ3BobUlOcDY4YjNOWGtfVnNQbmxPTEMyUnM?oc=5>

## HEADWINDS

### The New Tariffs Spare Taiwan's Chips. What It Means for Taiwan Semiconductor and Apple Stock
- Summary: New tariffs do not affect TSMC, but market uncertainty remains.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQRVNlNTlfUXdPMloxRVBId2RGMHVmREdyNFpSc2JVVXRzbGFVSzdIWkVmRXBhNlREbTJhdXdiSThCQTRGd0ZhVjE2QlBRbTFNVnhnYTMwM25ZbV9xVHQ2VURjcEtpbE51aWFpZS16WjRGNEg4aDdONURvR21JUmRIVU9IcWpBeFNpdFhYOWJybHRIUmFLSmNvSGRidFE4eGtYOXQ5QzJRY29BdmFxMkVNMWdfMm5HdzZhTE5nYWplUlVOZm9zdWpxVlUtN3ZwNlU?oc=5>

### Taiwan Semiconductor Manufacturing (NYSE:TSM) Stock May Be Reasonable After New Export Curbs
- Summary: New export curbs may limit TSM’s sales, creating a potential downside.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPa1JvdC0wSGFvVjBwYUYzVlhoX2FHMkdLMUdUUUtibHZhUmJzWkxoT24wQlBjeGZfWGxydF92YnAxN3BDRl9VdkFtTVRiY0tyc1ZjS1RYWE16NUN1X2ZDLW1SRW9vYmdxSmhFMzU5UmdJSV81RE9XOGNIWEYwZFJCMm1OWTFzWS1hckRybm9MVXZLUV9HVTRNZmZRNVdMNDlhVkprUC1DYTBKOHdv?oc=5>

## CATALYSTS

### Why TSMC Stock Is Climbing Today Ahead of Trump’s Arizona Plant Visit?
- Summary: TSM stock price rises ahead of Trump’s visit to the Arizona plant, reflecting positive market sentiment.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) is Officially the #6 Stock Among Hedge Funds
- Summary: Hedge funds rank TSM as their sixth most held stock, indicating strong institutional interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5>

### TSMC: Starting To Look Like A Buy Again (Rating Upgrade) (NYSE:TSM)
- Summary: Analyst upgrade signals renewed confidence in TSMC’s prospects, potentially boosting investor sentiment.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQQnd3NWV0Z0NKOFNuTXktdTI0S05UZDluc2V1UVJld3YtZU1oRXpSZFRNSWVZNnhFZlhkOGlUX05zcTY2VTVGcHhJbkVvM1JrYWEyRDVwaHFPWTZvVGpFbUd6NU11cVE4TFVJLVBWdGZvV1ZmSHJWelAwSU1UbjM3MF9KVWFUS0c4MVJRdzljeTg?oc=5>

### Why Taiwan Semiconductor Manufacturing (TSM) Stock Rose Today
- Summary: TSM shares rose today, driving market optimism.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPU1FRcWdfT0ZhRUI2Ni1DQ0Z1MTlnN29WMUstVm9vYXZZSnRXSTBSa1pZaVFYMGt2VTE5UjRhMXNTZDdOampUc2xIWTFsSS1qWFNXMFFqV0dyWlZ6V1pwaV9NS3B6MldPMkhzSHlWUHhseWxRMzZ3alZUZldEbENTTlU2U1YzVEgwdFRvTDYwRkU5Z1JMNWpYZndWRndHMmc?oc=5>

### Trump Is Heading to Arizona to Break Ground on TSMC’s Newest Chip Plant
- Summary: Trump to break ground on TSMC’s new chip plant in Arizona.
- Date: 2026-11-27 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQbXBCM01wNWZqejdvRVNVNWZwQW1fNWVTb2J2dGo5aFpJZ2lVWmtrNUVvNnZaRThlX3NlYkstSjF3T2JBSy1KRDFILWt2TFJ2cW1mMEpaV3hXVzNieURJODcwNHdtTV8weTlKZWp1c3VIalRIOVZfbHdqOEtNVW04Tl9vR3RFVWJKNEhHUXNwaUdZYXhjNUtQVjZ3WnZkdEFzSnpXQVlNc2RNNk9SRl9WVC1SN0Q?oc=5>

### TSMC Stocks Climb 4.19% as Foundry Share Hits 75% Before Trump's Arizona Visit
- Summary: TSMC shares rose 4.19% ahead of Trump’s Arizona visit.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxOa1BIU01FaGtiTVJKUU9FWC00bHNZY1Boby1EUVJ4OXdsdlJiUk5PaldnRlZvWkhyT0N2M2lqemJpbmlrMFBYMl9iaXRlMEhZMWpRTDMwa2RhdjVxQkUydUJGd0JuNTBkN3NQN3h4NzJxM2lnUzVEbmZkbXU4ZVVFRnh3TDhZMGlMV1pjZ05Za2d0RERBVlJTRUhCVklxWHdPcndZYkxybWFMUEpsNTJTbTZDQXB4QmtXM2JFQndmWEtvWTdMRDJsampCaEc0aWExcXc?oc=5>

### Taiwan Semiconductor's Selloff Looks Familiar. Here's What Happened Last Time We Said Buy the Fear.
- Summary: TSM shares fell, reflecting market volatility and investor sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOUGlEV0VpcG1lYVljMUxxWnRESFF2a1IybE5VejhtVGdzQkhmN2Z2WFRuNURGR3MtLXZETXFITXZDU185eF80b3B2N1hPWVBXSXpRd3hWRkY3X2c3QjdHMkNaQU9oQjJsQXJDcHctcndJU3lvUXo1Q3Mzd2IxSkVsc2J2bFRvZ3kydVRveFd2VHU1Rkw1QVZ4MU9iZFI0Q3FaYUkxbVpQNHBUd1pXSVRyenZ0S19KSWVMenBLUXZjYnp3eDl4Rzc4Rk5wdWxvOVBZUjNFM19B?oc=5>

## RISKS

### Warning for TSMC: SemiAnalysis Sees “Order Cancellations and Freezes” After a US Rule on Chinese Chip Designers
- Summary: US rule may lead to order cancellations, posing revenue risk.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxOMkxSaG5nb2NkYjNYbXNQSDdsR25QLVQ4eGNwUVh0cHpHa3lrbUZRampBOUp3eWt1WnRBaF9zRnZfV2thbHlLc21XZTNMTTNld1NQUFZab3ZDT1ZXc252Qjl4aDcyLUt4dUtBYnF2aTd5Ri1WcTNrcFFCQjBRY01nZG5FQnBUYzEySnZVdFlsSm5ocWpveWFBN0lMa0Q5S2thN1lzMVEyMkhUZUUwZ3VfRTRKdzdJS0M1ZWZMazdhMDVfeTk0c3lZcG9lVkk4STk1RDRya2hyS1R2dDAtTXF4Qg?oc=5>

### Can TSM's Revenues Withstand Stiff U.S. Export Control Pressures?
- Summary: TSM may face revenue decline due to U.S. export controls limiting access to key markets.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOWXNDVThIS3Joa0dydjZuekJIbjRrZ0xFaHJsOFFxNFlSQ2g2Q3Z0akxrSFlBdER0R1lrOWlGWnNTOVlnQjBZTUMxYk9zMkV2RDB2UWU1cEpVQ0tuLVYyaEhrb25XRkdQdnhpLWdiY0tnSy1LTkR5a3BhNGhrdzZRZDFUOWd6azg5LWV4Z3lZa1hvU185Y0picHhGZ2stSjFxTXF3d1l5cTNBRWRsVjVxT3lRYi04dkE4U2Vz?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **23.42** | **71.89** | **3.55** | **50.90** | **1,941,141,192,704.00 USD** | **32.90** |
| UMC | 13.30 | 2.43 | -0.30 | 25.60 | 35,347,357,696.00 USD | 97.57 |
| GFS | 107.97 | 1.87 | 10.87 | 12.50 | 22,270,078,976.00 USD | 13.29 |
| INTC | N/A | 2.85 | 18.04 | 20.90 | 327,590,019,072.00 USD | 56.31 |

Peers fetched as_of: 2026-12-01; TSM reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMi_wFBVV95cUxPQmZrMFkteEQxazJJN2NWTGNxa25DLTJOVi1zZ05HUnhOLVZMV1A5S25QZ0VxendxR01TLUZFamF0Q3JSTmNLc2lHY2VpdGhIQ0ZsTFNsNWl6bEdLNEFXbFRWanBuLUhVZnlQbmI2cThMTi02Yjd1X0VlMERVQ1NFd0VMU0V0QS0xOW1jVXR1ZmJhdENUci1DZEM3TzRoa3oyVmZYQlVDQ1pKV1l0MjAwYnFkTzB1cmFKZU9hUFdaTEp5TlowSWpVMG5PYm1hbjY3Z1NYQU5JYmd3VkZkTmVxNmoxUWZNemREbWptdTlDektxQzU4SVhhOFZzSksxdVk?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNSUxPek1qWDlUUzR2Sm50V2pENHFTdUE0bm9RMlNrTGJlWllmaWw3d3IyM1V6VjEzWUh3MkEzMlhUYlFiWE9DMWtIZmthUGc3ejVNTEtvTi1OLXlPRjVLdHM5N1pyempYclhSaDUtSVdQX0Z5dS04SVRuZ3BobUlOcDY4YjNOWGtfVnNQbmxPTEMyUnM?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQRVNlNTlfUXdPMloxRVBId2RGMHVmREdyNFpSc2JVVXRzbGFVSzdIWkVmRXBhNlREbTJhdXdiSThCQTRGd0ZhVjE2QlBRbTFNVnhnYTMwM25ZbV9xVHQ2VURjcEtpbE51aWFpZS16WjRGNEg4aDdONURvR21JUmRIVU9IcWpBeFNpdFhYOWJybHRIUmFLSmNvSGRidFE4eGtYOXQ5QzJRY29BdmFxMkVNMWdfMm5HdzZhTE5nYWplUlVOZm9zdWpxVlUtN3ZwNlU?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPa1JvdC0wSGFvVjBwYUYzVlhoX2FHMkdLMUdUUUtibHZhUmJzWkxoT24wQlBjeGZfWGxydF92YnAxN3BDRl9VdkFtTVRiY0tyc1ZjS1RYWE16NUN1X2ZDLW1SRW9vYmdxSmhFMzU5UmdJSV81RE9XOGNIWEYwZFJCMm1OWTFzWS1hckRybm9MVXZLUV9HVTRNZmZRNVdMNDlhVkprUC1DYTBKOHdv?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQQnd3NWV0Z0NKOFNuTXktdTI0S05UZDluc2V1UVJld3YtZU1oRXpSZFRNSWVZNnhFZlhkOGlUX05zcTY2VTVGcHhJbkVvM1JrYWEyRDVwaHFPWTZvVGpFbUd6NU11cVE4TFVJLVBWdGZvV1ZmSHJWelAwSU1UbjM3MF9KVWFUS0c4MVJRdzljeTg?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPU1FRcWdfT0ZhRUI2Ni1DQ0Z1MTlnN29WMUstVm9vYXZZSnRXSTBSa1pZaVFYMGt2VTE5UjRhMXNTZDdOampUc2xIWTFsSS1qWFNXMFFqV0dyWlZ6V1pwaV9NS3B6MldPMkhzSHlWUHhseWxRMzZ3alZUZldEbENTTlU2U1YzVEgwdFRvTDYwRkU5Z1JMNWpYZndWRndHMmc?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQbXBCM01wNWZqejdvRVNVNWZwQW1fNWVTb2J2dGo5aFpJZ2lVWmtrNUVvNnZaRThlX3NlYkstSjF3T2JBSy1KRDFILWt2TFJ2cW1mMEpaV3hXVzNieURJODcwNHdtTV8weTlKZWp1c3VIalRIOVZfbHdqOEtNVW04Tl9vR3RFVWJKNEhHUXNwaUdZYXhjNUtQVjZ3WnZkdEFzSnpXQVlNc2RNNk9SRl9WVC1SN0Q?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxOa1BIU01FaGtiTVJKUU9FWC00bHNZY1Boby1EUVJ4OXdsdlJiUk5PaldnRlZvWkhyT0N2M2lqemJpbmlrMFBYMl9iaXRlMEhZMWpRTDMwa2RhdjVxQkUydUJGd0JuNTBkN3NQN3h4NzJxM2lnUzVEbmZkbXU4ZVVFRnh3TDhZMGlMV1pjZ05Za2d0RERBVlJTRUhCVklxWHdPcndZYkxybWFMUEpsNTJTbTZDQXB4QmtXM2JFQndmWEtvWTdMRDJsampCaEc0aWExcXc?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOUGlEV0VpcG1lYVljMUxxWnRESFF2a1IybE5VejhtVGdzQkhmN2Z2WFRuNURGR3MtLXZETXFITXZDU185eF80b3B2N1hPWVBXSXpRd3hWRkY3X2c3QjdHMkNaQU9oQjJsQXJDcHctcndJU3lvUXo1Q3Mzd2IxSkVsc2J2bFRvZ3kydVRveFd2VHU1Rkw1QVZ4MU9iZFI0Q3FaYUkxbVpQNHBUd1pXSVRyenZ0S19KSWVMenBLUXZjYnp3eDl4Rzc4Rk5wdWxvOVBZUjNFM19B?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxOMkxSaG5nb2NkYjNYbXNQSDdsR25QLVQ4eGNwUVh0cHpHa3lrbUZRampBOUp3eWt1WnRBaF9zRnZfV2thbHlLc21XZTNMTTNld1NQUFZab3ZDT1ZXc252Qjl4aDcyLUt4dUtBYnF2aTd5Ri1WcTNrcFFCQjBRY01nZG5FQnBUYzEySnZVdFlsSm5ocWpveWFBN0lMa0Q5S2thN1lzMVEyMkhUZUUwZ3VfRTRKdzdJS0M1ZWZMazdhMDVfeTk0c3lZcG9lVkk4STk1RDRya2hyS1R2dDAtTXF4Qg?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOWXNDVThIS3Joa0dydjZuekJIbjRrZ0xFaHJsOFFxNFlSQ2g2Q3Z0akxrSFlBdER0R1lrOWlGWnNTOVlnQjBZTUMxYk9zMkV2RDB2UWU1cEpVQ0tuLVYyaEhrb25XRkdQdnhpLWdiY0tnSy1LTkR5a3BhNGhrdzZRZDFUOWd6azg5LWV4Z3lZa1hvU185Y0picHhGZ2stSjFxTXF3d1l5cTNBRWRsVjVxT3lRYi04dkE4U2Vz?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
