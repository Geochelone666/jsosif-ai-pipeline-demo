# TSM Intelligence Report

- ticker: **TSM**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/TSM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TSM/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:44:39.945990+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 14, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/TSM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 5}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 11 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-11-29

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 370.6100 |
| Return 1D (%) | -2.0380 |
| Return 1W (%) | 8.2579 |
| Return 1M (%) | -7.0291 |
| Return YTD (%) | 22.9142 |
| Return 1Y (%) | 28.2250 |
| Annualized volatility (%) | 46.1658 |
| Beta vs SPY | 2.3434 |
| Max drawdown (%) | -34.3948 |
| Sharpe (rf=0) | 0.7705 |
| Downside deviation (rf=0, %) | 31.4392 |
| Sortino (rf=0) | 1.1315 |
| Historical VaR 95% (1D, %) | 4.3901 |
| Historical ES 95% (1D, %) | 6.3161 |
| Correlation vs SPY | 0.7622 |
| Tracking error vs SPY (%) | 36.0547 |
| P/E (trailing) | 24.37 |
| P/B | 72.23 |
| EV/EBITDA | 3.46 |
| Revenue growth (%) | 50.90 |
| Forward P/E (estimate) | 16.06 |
| Gross margin (%) | 65.85 |
| Operating margin (%) | 57.96 |
| Return on equity (%) | 41.86 |
| Free cash flow yield (%) | N/A |
| MA50 | 412.3744 |
| Close vs MA50 (%) | -10.1278 |
| MA200 | 402.2649 |
| Close vs MA200 (%) | -7.8692 |
| RSI (14, Wilder) | 47.1792 |
| MACD (12,26) | -13.9923 |
| MACD signal (9) | -16.8667 |
| MACD histogram | 2.8745 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TSM': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 370.6100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.0380 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.2579 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.0291 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 22.9142 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 28.2250 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 46.1658 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 31.4392 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.1315 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.3901 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.3161 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7622 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.0547 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.3434 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -34.3948 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7705 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.0600 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 65.8460 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 57.9610 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 41.8600 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.3714 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.1792 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.8745 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.1278 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -7.8692 -> Clearly below the moving-average trend level.

## TAILWINDS

### TSMC: Unlocking Margin Upside As 2nm Scales (NYSE:TSM)
- Summary: TSMC’s 2nm process scaling boosts margin potential, signaling stronger future earnings.
- Date: 2026-12-01 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNSUxPek1qWDlUUzR2Sm50V2pENHFTdUE0bm9RMlNrTGJlWllmaWw3d3IyM1V6VjEzWUh3MkEzMlhUYlFiWE9DMWtIZmthUGc3ejVNTEtvTi1OLXlPRjVLdHM5N1pyempYclhSaDUtSVdQX0Z5dS04SVRuZ3BobUlOcDY4YjNOWGtfVnNQbmxPTEMyUnM?oc=5>

### TSM Stock Quote Price and Forecast
- Summary: Provides price forecast for TSM, indicating potential upside.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiT0FVX3lxTFBRUno5cWdRaTZJNFVEUWZFNEFWSnIyZXoxMXo0aEwwMHZsbUl0MERWcTVVZXl3QkR0Q2U1TFkwY0NfQ2NLRVRWNGluT3NmZUk?oc=5>

## HEADWINDS

### Taiwan Semiconductor Manufacturing (NYSE:TSM) Stock Price Down 1.8% - Here's What Happened
- Summary: Taiwan Semiconductor Manufacturing (NYSE:TSM) Stock Price Down 1.8% - Here's What Happened
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxPVnpsRnk4enVDSmVXQ2JJTnl2QXBfZ2RxWXZwOXpZOVRxb0prSnRRVnVob3FLcThSVkFEeU9pV2lSWGhOLTFoXzVOWngyZGhwMXN4alk4NF8yc0VpUkFjX1FoOVIxOUNVTXVwblJTcGMzbjBPNnI3MlItcTZNcEkwVlBTT3ZqUzQ3U2tWeGlPR1dOTnEzWVRlXzlFLW81emsxQTBmOXVycmx0bnJrWFFrSmNQU0lWQVNncllIOUlaQnZydnhNUjh4bDVWSGxYTS1HcmdIWElFSlVrNHM?oc=5>

### The New Tariffs Spare Taiwan's Chips. What It Means for Taiwan Semiconductor and Apple Stock
- Summary: New tariffs do not affect TSMC, but market uncertainty remains.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQRVNlNTlfUXdPMloxRVBId2RGMHVmREdyNFpSc2JVVXRzbGFVSzdIWkVmRXBhNlREbTJhdXdiSThCQTRGd0ZhVjE2QlBRbTFNVnhnYTMwM25ZbV9xVHQ2VURjcEtpbE51aWFpZS16WjRGNEg4aDdONURvR21JUmRIVU9IcWpBeFNpdFhYOWJybHRIUmFLSmNvSGRidFE4eGtYOXQ5QzJRY29BdmFxMkVNMWdfMm5HdzZhTE5nYWplUlVOZm9zdWpxVlUtN3ZwNlU?oc=5>

### Taiwan Semiconductor is Down 10% in 6 Months: This Wall Street Desk Says 165% Gains to Come
- Summary: TSM shares fell 10% over six months, raising concerns about near-term performance.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOTnZ2UEp2TkFKVnVuYzNSRXcyMFJ4SU5KazlsQU10RDVZNmJhYmtXTnBRYmJ4bUxjWk5JLS1yNEg1dVlhNjFjcXptRmxFRzZHVGNtU0Q1bWQ1cGRfOUZQc19GMUhQam9xRmNSUGVuSlZJNngySndpdm0ybkpMR0c0aWYzUWtlYW9HVE5lM3JZU1ZvTVZwWXdTWmRoQQ?oc=5>

### Qualcomm vs. Taiwan Semiconductor Manufacturing: Which Chip Stock Is a Better Buy for 2027?
- Summary: Comparison suggests TSM may lag behind competitors, potentially deterring investors.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxQdDlrdnlQRXMwMENMU1JIR18tZFB6b1JoX25ZUERScHZ6SkZxMDhOdnNMa0NzZUJfY3FlWWZpRWhab1hJaC1TUlRZdHczaHR0Y0NQZ0prNXplcUJXZzVsM21qcmNJUGNPVnRQRmRmV3hOallLRmR4c1l4WUd1NTZ5SGxsUnpMb3BRc19qUHpXTnVwU0J2Rk41X21yNUxrc0YxZzlNamRqZTh1WW5FTmRGU29CODZVSmhLVFRzMl90LWRyR3RzTE1pTTFBb2dsUzhTSlFYWmdTZjI?oc=5>

### Buffett's TSMC puzzle: out of the stock, not out of Arizona
- Summary: Highlights uncertainty around TSMC's future, possibly dampening investor confidence.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPd0pMRkc1amZ5TjBPMlF4aFFLbFFmT21MSUx1WjJWTkc1MC1DcmFtV3R4SEhWQnVXUXB1bDZ1VkFsZ24wMVZTNTktV0pxQ1Q1V092OHpISW42VEJxNlRIZWRNTUlmb09obW5CZFBBR002dkVHOVlZTjNNRjJZWFkybmdoZnVpUQ?oc=5>

### Taiwan Semiconductor Is Up 24% This Year but It's Lagging Behind Intel and AMD. Could TSM Stock Catch Up and Hit $500 in 2027?
- Summary: Despite gains, TSM lags peers, raising doubts about reaching $500 target.
- Date: 2026-12-02 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5>

## CATALYSTS

### TSMC Stock: My Price Target After Its 51% Revenue Growth
- Summary: TSMC Stock: My Price Target After Its 51% Revenue Growth
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNWXJXWjFQUGNpbXNGME0tblRXRU51dnBEaDNXRjJMOTYxY2JCVk94VDM0Vnh0VjJ1OVFoQndhdWQxZ2F3TmJqanZQVmxJTlktdnRNWTZva2VsNzBiQWMtQWlfN1NfMDJNcWptSDltRkVmcWVRVU02Yk5yY1Q0eUVaRzdFTzRlSlRfTmwwR0o0NGZNOExjTkczazhQVVQ2dVU?oc=5>

### Why TSMC Stock Is Climbing Today Ahead of Trump’s Arizona Plant Visit?
- Summary: TSM stock price rises ahead of Trump’s visit to the Arizona plant, reflecting positive market sentiment.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) is Officially the #6 Stock Among Hedge Funds
- Summary: Hedge funds rank TSM as their sixth most held stock, indicating strong institutional interest.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5>

### Taiwan Semiconductor's Selloff Looks Familiar. Here's What Happened Last Time We Said Buy the Fear.
- Summary: TSM shares fell, reflecting market volatility and investor sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOUGlEV0VpcG1lYVljMUxxWnRESFF2a1IybE5VejhtVGdzQkhmN2Z2WFRuNURGR3MtLXZETXFITXZDU185eF80b3B2N1hPWVBXSXpRd3hWRkY3X2c3QjdHMkNaQU9oQjJsQXJDcHctcndJU3lvUXo1Q3Mzd2IxSkVsc2J2bFRvZ3kydVRveFd2VHU1Rkw1QVZ4MU9iZFI0Q3FaYUkxbVpQNHBUd1pXSVRyenZ0S19KSWVMenBLUXZjYnp3eDl4Rzc4Rk5wdWxvOVBZUjNFM19B?oc=5>

### Why Taiwan Semiconductor Manufacturing (TSM) Stock Rose Today
- Summary: TSM shares rose today, driving market optimism.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPU1FRcWdfT0ZhRUI2Ni1DQ0Z1MTlnN29WMUstVm9vYXZZSnRXSTBSa1pZaVFYMGt2VTE5UjRhMXNTZDdOampUc2xIWTFsSS1qWFNXMFFqV0dyWlZ6V1pwaV9NS3B6MldPMkhzSHlWUHhseWxRMzZ3alZUZldEbENTTlU2U1YzVEgwdFRvTDYwRkU5Z1JMNWpYZndWRndHMmc?oc=5>

### TSMC Is Over 24% Off Its High. I'd Buy the Dip.
- Summary: TSMC shares are 24% below peak, prompting a buy call.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOeVNTakY0d1Y4TUZhd3FoTnZZbVRTc0dIVEh3WWM2STJuT3BMdlkwUHJRV09BQlpBa3pET3ZGLXdJNDRSUXlXaGpBV2JYcTY1RTB6R1ZqbzZJNDJtN1hMOVRLejBiRTVvVU5Hdm1fY3E5bFdVSTNaTUo1RWM3ZkhUXzJCNDl5cUV3T2twSzNPMA?oc=5>

### Taiwan Semiconductor Manufacturing (TSM) Reached Version 0.9 Of Its A14 Process Kit
- Summary: TSM announced it has achieved version 0.9 of its A14 process kit, marking a milestone in its manufacturing roadmap.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQNDR1OXBiSUtBUlRvWFBzTXlEc1NoYU9NeERlZlRQUTZpVVVOZmJ2VmtCRlVBakN6WU9BWnhxS2hYbUV1aTVydndZeUVCNWlUQS1JUEI4MEFNUW1ubHhIQ1hNN2ExbFV1Tll5SWRzT0FXQUtrVlc2OWpBR0hLaGstSXUxcGJ5dEJXS0lEUzRUTk1QMkw4MlZUbk4tYWQwSTB6b3MxVlBqWTR6Q1U?oc=5>

## RISKS

### Can TSM's Revenues Withstand Stiff U.S. Export Control Pressures?
- Summary: TSM may face revenue decline due to U.S. export controls limiting access to key markets.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOWXNDVThIS3Joa0dydjZuekJIbjRrZ0xFaHJsOFFxNFlSQ2g2Q3Z0akxrSFlBdER0R1lrOWlGWnNTOVlnQjBZTUMxYk9zMkV2RDB2UWU1cEpVQ0tuLVYyaEhrb25XRkdQdnhpLWdiY0tnSy1LTkR5a3BhNGhrdzZRZDFUOWd6azg5LWV4Z3lZa1hvU185Y0picHhGZ2stSjFxTXF3d1l5cTNBRWRsVjVxT3lRYi04dkE4U2Vz?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TSM** | **24.37** | **72.23** | **3.46** | **50.90** | **1,950,373,117,952.00 USD** | **28.22** |
| UMC | 13.65 | 2.50 | -0.30 | 25.60 | 36,287,778,816.00 USD | 82.59 |
| GFS | 117.49 | 1.92 | 10.68 | 12.50 | 22,922,293,248.00 USD | 7.70 |
| INTC | N/A | 2.91 | 18.18 | 20.90 | 335,163,883,520.00 USD | 39.18 |

Peers fetched as_of: 2026-12-02; TSM reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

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

- https://news.google.com/rss/articles/CBMikwFBVV95cUxNSUxPek1qWDlUUzR2Sm50V2pENHFTdUE0bm9RMlNrTGJlWllmaWw3d3IyM1V6VjEzWUh3MkEzMlhUYlFiWE9DMWtIZmthUGc3ejVNTEtvTi1OLXlPRjVLdHM5N1pyempYclhSaDUtSVdQX0Z5dS04SVRuZ3BobUlOcDY4YjNOWGtfVnNQbmxPTEMyUnM?oc=5
- https://news.google.com/rss/articles/CBMiT0FVX3lxTFBRUno5cWdRaTZJNFVEUWZFNEFWSnIyZXoxMXo0aEwwMHZsbUl0MERWcTVVZXl3QkR0Q2U1TFkwY0NfQ2NLRVRWNGluT3NmZUk?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxPVnpsRnk4enVDSmVXQ2JJTnl2QXBfZ2RxWXZwOXpZOVRxb0prSnRRVnVob3FLcThSVkFEeU9pV2lSWGhOLTFoXzVOWngyZGhwMXN4alk4NF8yc0VpUkFjX1FoOVIxOUNVTXVwblJTcGMzbjBPNnI3MlItcTZNcEkwVlBTT3ZqUzQ3U2tWeGlPR1dOTnEzWVRlXzlFLW81emsxQTBmOXVycmx0bnJrWFFrSmNQU0lWQVNncllIOUlaQnZydnhNUjh4bDVWSGxYTS1HcmdIWElFSlVrNHM?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxQRVNlNTlfUXdPMloxRVBId2RGMHVmREdyNFpSc2JVVXRzbGFVSzdIWkVmRXBhNlREbTJhdXdiSThCQTRGd0ZhVjE2QlBRbTFNVnhnYTMwM25ZbV9xVHQ2VURjcEtpbE51aWFpZS16WjRGNEg4aDdONURvR21JUmRIVU9IcWpBeFNpdFhYOWJybHRIUmFLSmNvSGRidFE4eGtYOXQ5QzJRY29BdmFxMkVNMWdfMm5HdzZhTE5nYWplUlVOZm9zdWpxVlUtN3ZwNlU?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOTnZ2UEp2TkFKVnVuYzNSRXcyMFJ4SU5KazlsQU10RDVZNmJhYmtXTnBRYmJ4bUxjWk5JLS1yNEg1dVlhNjFjcXptRmxFRzZHVGNtU0Q1bWQ1cGRfOUZQc19GMUhQam9xRmNSUGVuSlZJNngySndpdm0ybkpMR0c0aWYzUWtlYW9HVE5lM3JZU1ZvTVZwWXdTWmRoQQ?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxNeW1KNzYzMkFSWGRPbWtyVTFZVVhUMlZDa2RGb1lCaGdpOWFCQWdCYndXOWhTbk5ncHB0SEFZSHVlOG9RVjMtV0E4WnB6NjlWdHNBbzJ0NTJzTzFYanEyV2lzVkZXb1RPQmF3YWM4TWMwTU16RHRvUHJaTldSZjhPRWdHMlFnbzdXWjNNSlJycEJKbVc1N0k2Q1l2OWhyNEhQLWZwaVNjbXZpQ0k4b3RLT25rVktjV3ZyOEJDSUZMZDR4NkpGUHlzWFhFZXY?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxQdDlrdnlQRXMwMENMU1JIR18tZFB6b1JoX25ZUERScHZ6SkZxMDhOdnNMa0NzZUJfY3FlWWZpRWhab1hJaC1TUlRZdHczaHR0Y0NQZ0prNXplcUJXZzVsM21qcmNJUGNPVnRQRmRmV3hOallLRmR4c1l4WUd1NTZ5SGxsUnpMb3BRc19qUHpXTnVwU0J2Rk41X21yNUxrc0YxZzlNamRqZTh1WW5FTmRGU29CODZVSmhLVFRzMl90LWRyR3RzTE1pTTFBb2dsUzhTSlFYWmdTZjI?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPd0pMRkc1amZ5TjBPMlF4aFFLbFFmT21MSUx1WjJWTkc1MC1DcmFtV3R4SEhWQnVXUXB1bDZ1VkFsZ24wMVZTNTktV0pxQ1Q1V092OHpISW42VEJxNlRIZWRNTUlmb09obW5CZFBBR002dkVHOVlZTjNNRjJZWFkybmdoZnVpUQ?oc=5
- https://news.google.com/rss/articles/CBMi-AFBVV95cUxNU1ZIRE9wN0tfTHA1S0hZeHpHeXBhREdnU080Qll0a2RfZFlfVG1LcE45Y0tsdDM3Uy1uTTh2Q0ZrdjZRbS01U3JTSEQ4UEVLMGg2YU9Zbk80bUhWalM3aTJWVHpGV1hZMVc1anFuQVpyR0hkMGZNRTROUGNxQ0JERFZLQTFYS3BTOG4ycnV6emVoQ1JkdXhWYjZTbHZfRGZWcUNvOVAyX2lFc1FGMnNKWGlkT2tOTl9UaHNhREhWbFJ3aUlsVDYybElRdzV2cWFoZmV2WmN3VzRhMlBGSHgwUDZ0eXZDbjEtdHlaRzc1MkZibDFvVmc5eA?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNWXJXWjFQUGNpbXNGME0tblRXRU51dnBEaDNXRjJMOTYxY2JCVk94VDM0Vnh0VjJ1OVFoQndhdWQxZ2F3TmJqanZQVmxJTlktdnRNWTZva2VsNzBiQWMtQWlfN1NfMDJNcWptSDltRkVmcWVRVU02Yk5yY1Q0eUVaRzdFTzRlSlRfTmwwR0o0NGZNOExjTkczazhQVVQ2dVU?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNYVJRQVlVLVQ1a3BtR05ETk1hVWpfMlc5U0x4Y2l1QmRzYy1xMW9McjV6c2ZJZnVCMHRxS1ZNQWlIUmZabGVicGt4VmtWYWViVHZITjRmS1hnWllBQkhNMWJJek5GNXlJMHJ3Ym9HWTVobVFwSHVNQUhTeW9BQ0NZRXR5RzFxUWF4aDB5dnk3RThmY3l4a0xub0tjZjkwRjAzSXRuaWRiUE9Pc1Y2VV9vMzNkcXRqTW1GREl4NXd3?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQaUk3aWxrRUsxMm9rZGZCV0dUeWFHaFFqOGZINmUxVWowNkluNk90a0pJSk9XSkVudDdJTVVjVGNPeWQ5RU90enF6MUJvQ0tEdmg3UUdPWV9MdmQxaFozTjAwbUV5a1FpS1VqSGJOU2NxTDNHOHdCMXQ4WWVGLUdkbGJUbjFKTFhsMWw3aG0teUZnalFnd1d5M2xpVlFxYm10SURKelhlcHZhNm13WWcwSEdudmM?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOUGlEV0VpcG1lYVljMUxxWnRESFF2a1IybE5VejhtVGdzQkhmN2Z2WFRuNURGR3MtLXZETXFITXZDU185eF80b3B2N1hPWVBXSXpRd3hWRkY3X2c3QjdHMkNaQU9oQjJsQXJDcHctcndJU3lvUXo1Q3Mzd2IxSkVsc2J2bFRvZ3kydVRveFd2VHU1Rkw1QVZ4MU9iZFI0Q3FaYUkxbVpQNHBUd1pXSVRyenZ0S19KSWVMenBLUXZjYnp3eDl4Rzc4Rk5wdWxvOVBZUjNFM19B?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPU1FRcWdfT0ZhRUI2Ni1DQ0Z1MTlnN29WMUstVm9vYXZZSnRXSTBSa1pZaVFYMGt2VTE5UjRhMXNTZDdOampUc2xIWTFsSS1qWFNXMFFqV0dyWlZ6V1pwaV9NS3B6MldPMkhzSHlWUHhseWxRMzZ3alZUZldEbENTTlU2U1YzVEgwdFRvTDYwRkU5Z1JMNWpYZndWRndHMmc?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOeVNTakY0d1Y4TUZhd3FoTnZZbVRTc0dIVEh3WWM2STJuT3BMdlkwUHJRV09BQlpBa3pET3ZGLXdJNDRSUXlXaGpBV2JYcTY1RTB6R1ZqbzZJNDJtN1hMOVRLejBiRTVvVU5Hdm1fY3E5bFdVSTNaTUo1RWM3ZkhUXzJCNDl5cUV3T2twSzNPMA?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPaG92STFnSnl3YzdvTHMtdzUtSlg2ZEdTbTRMWWpaTUNKRmx1MUhCdmg1RFN6YzUxNVBNQ1BsWURMQ3dYVWhBLWhEMmpxdHFRbW5GOGNJdFdkQ1NhcFJpdkEwNllMbllIcUFERUtPV181N1g2aXNGOVV5Ul9RUy0xYmN1dTBxYmoydXkxR1FPRHA5eTFVRGJtNjB6bjRwQThsSEE4?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQNDR1OXBiSUtBUlRvWFBzTXlEc1NoYU9NeERlZlRQUTZpVVVOZmJ2VmtCRlVBakN6WU9BWnhxS2hYbUV1aTVydndZeUVCNWlUQS1JUEI4MEFNUW1ubHhIQ1hNN2ExbFV1Tll5SWRzT0FXQUtrVlc2OWpBR0hLaGstSXUxcGJ5dEJXS0lEUzRUTk1QMkw4MlZUbk4tYWQwSTB6b3MxVlBqWTR6Q1U?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOWXNDVThIS3Joa0dydjZuekJIbjRrZ0xFaHJsOFFxNFlSQ2g2Q3Z0akxrSFlBdER0R1lrOWlGWnNTOVlnQjBZTUMxYk9zMkV2RDB2UWU1cEpVQ0tuLVYyaEhrb25XRkdQdnhpLWdiY0tnSy1LTkR5a3BhNGhrdzZRZDFUOWd6azg5LWV4Z3lZa1hvU185Y0picHhGZ2stSjFxTXF3d1l5cTNBRWRsVjVxT3lRYi04dkE4U2Vz?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
