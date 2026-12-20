# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:45:26.071825+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 6, 'ai': 12, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 14 named publishers; 2 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2.1800 |
| Return 1D (%) | 19.7802 |
| Return 1W (%) | 12.3711 |
| Return 1M (%) | 26.0116 |
| Return YTD (%) | -64.6677 |
| Return 1Y (%) | -68.4971 |
| Annualized volatility (%) | 95.8176 |
| Beta vs SPY | 3.1869 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.7381 |
| Downside deviation (rf=0, %) | 64.3548 |
| Sortino (rf=0) | -1.0989 |
| Historical VaR 95% (1D, %) | 8.7111 |
| Historical ES 95% (1D, %) | 11.7324 |
| Correlation vs SPY | 0.5271 |
| Tracking error vs SPY (%) | 88.4960 |
| P/E (trailing) | N/A |
| P/B | -22.02 |
| EV/EBITDA | -4.82 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.41 |
| MA50 | 2.2869 |
| Close vs MA50 (%) | -4.6744 |
| MA200 | 4.1021 |
| Close vs MA200 (%) | -46.8568 |
| RSI (14, Wilder) | 51.4754 |
| MACD (12,26) | -0.0985 |
| MACD signal (9) | -0.1152 |
| MACD histogram | 0.0167 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2.1800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 19.7802 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 12.3711 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 26.0116 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -64.6677 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -68.4971 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 95.8176 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 64.3548 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.0989 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.7111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.7324 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5271 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 88.4960 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.1869 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.7381 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.4069 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.4754 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0167 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.6744 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -46.8568 -> Clearly below the moving-average trend level.

## TAILWINDS

### TMC The Metals Company (TMC) Stock Jumps 14.6% Today
- Summary: TMC The Metals Company (TMC) Stock Jumps 14.6% Today
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNZ1FBMDRmZmZoSi11MUFldG9BTGN6VU9zaTZWaXBpdWo0eDNpZVl6OEZ1WWE0SE5xS2FGOVF2Z05zVC04WmMyWUt2aGg2WmtIUlN1WURqTWtEb1prZk55TkJXT3VfeFlUMV9GR1ZpTjhQdlFac21NZDJ6Vk80Tjh1LVR5MXBsWGRRNjByN0h2YmM?oc=5>

### TMC shares jump 13% after NOAA certifies deep-sea mining application
- Summary: TMC shares jump 13% after NOAA certifies deep-sea mining application
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQUHpwNXp0STFYek1IVkU1MXdOZzJsNWFyUmp0SGh0TE90d1A2UExCcnRBYXlLVURiV0tWQ0ZEM1BqNTB6RjFtUWtsd2ZybHppc1h6OHV5Tm9pc1RnZXRyTklFai11MUFFcU55bU1NaWdPQ1NWeDcwWVo3YzN6eW9MSjNTbnZwcVZBcmJRbWs2MTdGdw?oc=5>

### The Metals Company Jumps 16% as Mining Shares Rally
- Summary: The Metals Company Jumps 16% as Mining Shares Rally
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNQTBJU0FDN3Q4T1dLTUJkSHRVU001OU5iNFpvelNpSURoZDBadVpkaGdzNFU1aGVRaHFaNFh2MGt2YkxEZGQ5SkxGYV9ZT2o1dHpXTnAyYWdteHp0b3N3TW5pRXFfYzZoZTc2eUdKdGJUTjBPSlkzWUZEMUVzR1dSVE9WMW8?oc=5>

### The Metals Company Rises 2% After Deep-Sea Application Certification
- Summary: The Metals Company Rises 2% After Deep-Sea Application Certification
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQZnhNSkZBRnVNdGJKT0xybWlUUG9aMTVRdkFzTVhrdWFBLTEwa1U1YWU1bVoxVXA4WmRMdkZteG81eGdPX3ZacVpFMjl4NmNDUkotaUd5b1FqUWt5enEyQVBuWHFxb1duODhCblRRaXM1UFNneUhhb1lOT2RoTnZLWjBTNUI?oc=5>

### The Metals Company Rises 13% With Seabed Application Certification
- Summary: The Metals Company Rises 13% With Seabed Application Certification
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOYkFHcEYxYXBnWThLTVJVRk5yRTlweW1wU0dJRVN1YzVSLVZwZ09kdi1EcldtcDdwSC1oN2tKNjlzSVN3Wk1XUnJTUThZdldGU2F0bHV6M2h6YnFubnVKYlRlX3RNbnFqdWxrM1hBQUhaQklfbF83bEV1RFpvejJ6MER5M1Y?oc=5>

### TMC Shares Surge 13% as NOAA Clears First Deep-Sea Mining Application Under New U.S. Process
- Summary: TMC Shares Surge 13% as NOAA Clears First Deep-Sea Mining Application Under New U.S. Process
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTFBMWGhyWDZxNEE1SV9pSS16ZkQ2dTlUWHFzWWhkVUc4dUlabGNNNjA4VzB0aTcyWGVMLTdnMU53YmFVRHlUMERXYXJXd1M5akJKRmhTT0RSOHJZakduQ2Zzdno0cGxyNU56bnQ1ckFORy1CRFozaUE?oc=5>

### TMC the metals company Inc. Announces NOAA Certification of USA-A Deep-Sea Nodule Application
- Summary: TMC receives NOAA certification for its USA‑A deep‑sea nodule application, supporting future exploration and extraction.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPS2RwVzZXdW42SDFScnBKOFJwWnpscC1NaGg3NHR1OXdPR0xuTUVBRVRWUElCdFd3aE5UbUxYSDRHVnN1RnhkQlM2MjJsMFoyVEpuWldhYTZiVGpNdHQxTmU0V0h0enFmcl80VVlVRTQ2bnpjUVpjUkRjbTdRVUhnMGYwQVdqbTk0MEpWZlV6OUd6bnBjdEN5T042QnVvc210T1E3a2lqUFBVV1RkSzB5d25pa3FjQQ?oc=5>

### TMC the metals company gets NOAA certification for its USA‑A nodule application
- Summary: TMC secures NOAA certification for its USA‑A nodule application, enabling deeper ocean resource development.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTEFZQ3pkaVdPaFo2QmpIcWtERGx3MzJEXzhUaF82bWV2WnBTUGRSUHhMOHdjam90Xzl2M2p6dFRLMkpINEI1UTYxMWM3R2hkVW43OHNyNXBJT09CMW1IWUlTSV90X0JGS0t1cjhRZ01URzBnX2ZRNjZ0NXQ2YldRdEFHRGlsM2NIWV9B?oc=5>

### TMC jumps after NOAA certified its deep-sea permit application (TMC:NASDAQ)
- Summary: TMC's stock rises after NOAA certifies its deep-sea permit, signaling regulatory approval for mining operations.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOcHgtazMtM3NoS2RIRVF6ZnVlSTVEeHZLcVFOMEdTREJPVWs2TkJMWGQzWkxQQ1lqS0t0Q3hJUkhwZVFqZ3JfV1FTZExXVzBrdTlDc00xV3Z4a0ZGcVBnUWFaNllGSFljalYyOHZ3czRWdmlaLXFMSUJzV19NR3lBSk1TdE1TUFRqd3JrcnB2RDlIWTZGQnNxLTBDTjVVYWhmd0dyc2dOTENGcDU4RkE1Ujh3?oc=5>

### Why is TMC the metals company stock surging today? By Investing.com
- Summary: Investing.com reports TMC stock surge, reflecting positive market sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPQ1RLel9kYVZzemdxN0dqT091dDlaQmNUS2hCLWhwSWc4czhoVVlrdXhxWlpIa1VEWjRaS2c1Y2l2ZGo4XzRrYWZTazlGamt2OGtIZ1hDWkhGeE9UemRRMV9EbFVaOVF3ZVd2ZUIxR21Nckp0bWwxSG1VUXZBQnAxOUItQlZKeWFLeExhSEtNOTF6VDF5VEJNMWZlRVh5ZzJXdks1bHpOclFOV3dEbFpZ?oc=5>

### The Metals Royalty Company Congratulates TMC on NOAA Certification of the First Application for a Commercial Deep-Sea Nodule Recovery Permit Under U.S. Law
- Summary: TMC receives NOAA certification for first commercial deep-sea nodule recovery permit, marking a regulatory milestone and opening new exploration opportunities.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPVUl3cndEcVpueUdac0dDMHhmakZ1MGltaXYwb3BSTHpRV2xYSnJRMjFRRnh0cnBOQXZKV2J6THY2NmsxT3FObi1KSG9ISVBDWk92eTl2U0lVX0JHeDNQV1drZlZSV2NESVJtM0JDbm8xYjVpdkNHeGdSRmxrdTVVWW1KRkQzVExDZFdadnkydzlLMG5MZVZPVXhmWC1Zdw?oc=5>

### The Metals Company Gets NOAA Certification for Deep-Sea Bid
- Summary: TMC secures NOAA approval for deep-sea nodule recovery bid.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNNnFTRVBIUUc5dzJ2bF9sWWcwbFZ1UU1ha2xnbzl5ZWxGbzVHaUsxejJaMmN4cjY3U1lfektJT0JmVXZHbUZ5TmF6ZE5aLTB5b3lGb281clhHLWxKN1hmZmZXb1hCWGRoY2RVLTZFWFlJUVJzYkpjdjNiS05iT1dsWmNDX0xFYnBTODd0TXBCNEFmeURRNmJ6LVMyNUNFckF2UElCVmJwNHk0ckhiWko2VG0wWE1CYXFlS2VHcF9XNA?oc=5>

### TMC Stock: An Insider Bought $1.9 Million Under $2 a Share
- Summary: Insider purchase of $1.9M indicates confidence in TMC’s future, potentially boosting investor sentiment.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxONkU1eW1PdEpLdExPRTZVQUMyYlU5R1FjVFQzOWZhR1RQcHdjbXZ0ZHBBSm5nOVNlOUk0OHZISmxCWjRUWEo4b1cwdjl0bEdWeDhFMUx0ekYyYkdMX243aTdLRWNkN0M3NFJXVjljeFprY3hzQnZRaWpvc0JBQi1IbjZCWjZfUlBIZXl6SHFzajNmaVd6MnhvNTdWZi1SSE5l?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TMC the metals company says NOAA certifies its consolidated USA-A deep-sea application
- Summary: NOAA certifies TMC’s consolidated USA-A deep‑sea application, enabling commercial nodule recovery under U.S. law.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5>

### TMC the metals Co Director Hess Gets 2.5M Stock Options
- Summary: Director Hess receives 2.5M stock options, boosting ownership incentives.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNY2hEaVNzQi1VREpqT0xNbVY0cFNkbDhRS2pMd0l5S3drZkNIRmF5OFhtQTVOV01zNzZrRGhnNFR3YmdDbTRTU0NpSGNfeGUyV2FTWldkN0lHRG5Sa1ZhYW1qb3NsdHJNOVZ3NW42dElpMUhvRzVjWHZGVUowdmtaOGRyT3FMZkNZR1hRREF6MVlEMFNTVTgyQU5TMHBrRHppeVFIRzhsa3lDcWtGNG1GRzZKcWU?oc=5>

### TMC Is One Step Closer to Deep-Sea Mining—What Could It Mean for the Stock?
- Summary: Progress toward deep‑sea mining signals potential revenue growth and operational expansion.
- Date: 2026-12-19 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOeE9jU0pDYXVoc0FMVUFHRE50WUFQQ2lWZDU2TVViQThuRGY3WlFrdnVlSFUzaWhCYm54X242LVdrTEFDeUxQTDB3THhmdktXamlVWmhuemNOM1VpZUZjOU9reWhkQmh1RWZ3cTRHUWltejZjdWVndUpFLXhhcmtiVXVkUjZlSGpKc21mdk9oQ1RGQTg?oc=5>

### Industry First: NOAA Certifies TMC USA’s Consolidated Application for a Commercial Deep-Sea Nodule Recovery Permit and an Exploration License
- Summary: NOAA certification marks a regulatory milestone, enabling commercial deep‑sea mining operations.
- Date: 2026-12-15 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNZ0FCQ3hUbDktOXVjQjZaWnd6Y2k3TG9HMndNQmU2YmdFVU5id0JPa0NMSjBmaDJIX0NKVTN4Ul81dlpDYW5jTHhINjFVOHBMQ0lhdkozTWt1dVZNLUFhZEhKS01vRTAtQmtuQmliT1BhcXpBaXpaanljNVkycU1EajNhR01aMFZxdFE2WnktQ29nU21j?oc=5>

### TMC Metals Moves Closer To Deep-Sea Mining After Major NOAA Milestone
- Summary: Further NOAA approval advances TMC’s deep‑sea mining project timeline.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPMDU3aXFGMXJGR1NlZjlGV3JfbTJJMEVOM3VRLW1tTVpaMEl3T0ZRTlJHc2h5dHRUbk9xbTgydmtTZ0ZLeG1YODJuNGFSOVJlS2cwZG5pVmJfZzZ4NVVpQXc1T3Jrd05JSTBONVpYUXJRZDg5UnFyR1dXS3FNZ0pxQUtSam1adldZMnZrNER0djVWbkEzeThPTkNBZllhVzFHSHA2QWhIZTRqQks0Q1dGNXFidUFPaU5Sa3liU0Y4MXNIb3ZBU2FJ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-22.02** | **-4.82** | **N/A** | **1,233,864,704.00 USD** | **-68.50** |
| MP | N/A | 3.21 | 101.38 | 190.90 | 6,258,988,544.00 USD | -32.53 |
| LAC | 3.03 | 0.26 | -20.65 | N/A | 399,974,816.00 USD | -76.55 |
| VALE | 60.38 | 1.06 | 1.85 | -3.90 | 41,110,675,456.00 USD | -22.20 |

Peers fetched as_of: 2026-12-19; TMC reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-12
- Revenue (latest available single quarter): 410,000.00 USD; period 2024-04-01/2024-06-30; fiscal year/reporting period 2024/Q2
- Net income (latest available single quarter): -28,361,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1798562/000162828026073463/tmc-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZ1FBMDRmZmZoSi11MUFldG9BTGN6VU9zaTZWaXBpdWo0eDNpZVl6OEZ1WWE0SE5xS2FGOVF2Z05zVC04WmMyWUt2aGg2WmtIUlN1WURqTWtEb1prZk55TkJXT3VfeFlUMV9GR1ZpTjhQdlFac21NZDJ6Vk80Tjh1LVR5MXBsWGRRNjByN0h2YmM?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQUHpwNXp0STFYek1IVkU1MXdOZzJsNWFyUmp0SGh0TE90d1A2UExCcnRBYXlLVURiV0tWQ0ZEM1BqNTB6RjFtUWtsd2ZybHppc1h6OHV5Tm9pc1RnZXRyTklFai11MUFFcU55bU1NaWdPQ1NWeDcwWVo3YzN6eW9MSjNTbnZwcVZBcmJRbWs2MTdGdw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNQTBJU0FDN3Q4T1dLTUJkSHRVU001OU5iNFpvelNpSURoZDBadVpkaGdzNFU1aGVRaHFaNFh2MGt2YkxEZGQ5SkxGYV9ZT2o1dHpXTnAyYWdteHp0b3N3TW5pRXFfYzZoZTc2eUdKdGJUTjBPSlkzWUZEMUVzR1dSVE9WMW8?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQZnhNSkZBRnVNdGJKT0xybWlUUG9aMTVRdkFzTVhrdWFBLTEwa1U1YWU1bVoxVXA4WmRMdkZteG81eGdPX3ZacVpFMjl4NmNDUkotaUd5b1FqUWt5enEyQVBuWHFxb1duODhCblRRaXM1UFNneUhhb1lOT2RoTnZLWjBTNUI?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOYkFHcEYxYXBnWThLTVJVRk5yRTlweW1wU0dJRVN1YzVSLVZwZ09kdi1EcldtcDdwSC1oN2tKNjlzSVN3Wk1XUnJTUThZdldGU2F0bHV6M2h6YnFubnVKYlRlX3RNbnFqdWxrM1hBQUhaQklfbF83bEV1RFpvejJ6MER5M1Y?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTFBMWGhyWDZxNEE1SV9pSS16ZkQ2dTlUWHFzWWhkVUc4dUlabGNNNjA4VzB0aTcyWGVMLTdnMU53YmFVRHlUMERXYXJXd1M5akJKRmhTT0RSOHJZakduQ2Zzdno0cGxyNU56bnQ1ckFORy1CRFozaUE?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPS2RwVzZXdW42SDFScnBKOFJwWnpscC1NaGg3NHR1OXdPR0xuTUVBRVRWUElCdFd3aE5UbUxYSDRHVnN1RnhkQlM2MjJsMFoyVEpuWldhYTZiVGpNdHQxTmU0V0h0enFmcl80VVlVRTQ2bnpjUVpjUkRjbTdRVUhnMGYwQVdqbTk0MEpWZlV6OUd6bnBjdEN5T042QnVvc210T1E3a2lqUFBVV1RkSzB5d25pa3FjQQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTEFZQ3pkaVdPaFo2QmpIcWtERGx3MzJEXzhUaF82bWV2WnBTUGRSUHhMOHdjam90Xzl2M2p6dFRLMkpINEI1UTYxMWM3R2hkVW43OHNyNXBJT09CMW1IWUlTSV90X0JGS0t1cjhRZ01URzBnX2ZRNjZ0NXQ2YldRdEFHRGlsM2NIWV9B?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOcHgtazMtM3NoS2RIRVF6ZnVlSTVEeHZLcVFOMEdTREJPVWs2TkJMWGQzWkxQQ1lqS0t0Q3hJUkhwZVFqZ3JfV1FTZExXVzBrdTlDc00xV3Z4a0ZGcVBnUWFaNllGSFljalYyOHZ3czRWdmlaLXFMSUJzV19NR3lBSk1TdE1TUFRqd3JrcnB2RDlIWTZGQnNxLTBDTjVVYWhmd0dyc2dOTENGcDU4RkE1Ujh3?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPQ1RLel9kYVZzemdxN0dqT091dDlaQmNUS2hCLWhwSWc4czhoVVlrdXhxWlpIa1VEWjRaS2c1Y2l2ZGo4XzRrYWZTazlGamt2OGtIZ1hDWkhGeE9UemRRMV9EbFVaOVF3ZVd2ZUIxR21Nckp0bWwxSG1VUXZBQnAxOUItQlZKeWFLeExhSEtNOTF6VDF5VEJNMWZlRVh5ZzJXdks1bHpOclFOV3dEbFpZ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPVUl3cndEcVpueUdac0dDMHhmakZ1MGltaXYwb3BSTHpRV2xYSnJRMjFRRnh0cnBOQXZKV2J6THY2NmsxT3FObi1KSG9ISVBDWk92eTl2U0lVX0JHeDNQV1drZlZSV2NESVJtM0JDbm8xYjVpdkNHeGdSRmxrdTVVWW1KRkQzVExDZFdadnkydzlLMG5MZVZPVXhmWC1Zdw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNNnFTRVBIUUc5dzJ2bF9sWWcwbFZ1UU1ha2xnbzl5ZWxGbzVHaUsxejJaMmN4cjY3U1lfektJT0JmVXZHbUZ5TmF6ZE5aLTB5b3lGb281clhHLWxKN1hmZmZXb1hCWGRoY2RVLTZFWFlJUVJzYkpjdjNiS05iT1dsWmNDX0xFYnBTODd0TXBCNEFmeURRNmJ6LVMyNUNFckF2UElCVmJwNHk0ckhiWko2VG0wWE1CYXFlS2VHcF9XNA?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxONkU1eW1PdEpLdExPRTZVQUMyYlU5R1FjVFQzOWZhR1RQcHdjbXZ0ZHBBSm5nOVNlOUk0OHZISmxCWjRUWEo4b1cwdjl0bEdWeDhFMUx0ekYyYkdMX243aTdLRWNkN0M3NFJXVjljeFprY3hzQnZRaWpvc0JBQi1IbjZCWjZfUlBIZXl6SHFzajNmaVd6MnhvNTdWZi1SSE5l?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE9GV1Bsa0E3cWZzZTVIMFhTVHdfZVlQTXFwWUduOE1kdnZCbVZMTDRlSlBGWTdIOVRjR3lXclhHSlpOTTJwcV9lRzEwSjBDNk5PN3lGN0ZFVkdQNjY3M1ZkUlJFSmVpV3pEQ24yazFQR0U1RzY1TzgzVlBHVlc?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNY2hEaVNzQi1VREpqT0xNbVY0cFNkbDhRS2pMd0l5S3drZkNIRmF5OFhtQTVOV01zNzZrRGhnNFR3YmdDbTRTU0NpSGNfeGUyV2FTWldkN0lHRG5Sa1ZhYW1qb3NsdHJNOVZ3NW42dElpMUhvRzVjWHZGVUowdmtaOGRyT3FMZkNZR1hRREF6MVlEMFNTVTgyQU5TMHBrRHppeVFIRzhsa3lDcWtGNG1GRzZKcWU?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOeE9jU0pDYXVoc0FMVUFHRE50WUFQQ2lWZDU2TVViQThuRGY3WlFrdnVlSFUzaWhCYm54X242LVdrTEFDeUxQTDB3THhmdktXamlVWmhuemNOM1VpZUZjOU9reWhkQmh1RWZ3cTRHUWltejZjdWVndUpFLXhhcmtiVXVkUjZlSGpKc21mdk9oQ1RGQTg?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNZ0FCQ3hUbDktOXVjQjZaWnd6Y2k3TG9HMndNQmU2YmdFVU5id0JPa0NMSjBmaDJIX0NKVTN4Ul81dlpDYW5jTHhINjFVOHBMQ0lhdkozTWt1dVZNLUFhZEhKS01vRTAtQmtuQmliT1BhcXpBaXpaanljNVkycU1EajNhR01aMFZxdFE2WnktQ29nU21j?oc=5
- https://news.google.com/rss/articles/CBMi6wJBVV95cUxPUDRPeEs5UVBVMFBabERFcldpSXU0OWg3UktTUWh2WmZaUVZ6WHhvaEFpWFpJandDMm9YenJiME0yNnRabUI1WFoxWk52SHdITWI0OHFKcUxNN2kyY2NCR0I1YUt3ZU03TDVLNG1YY0RvZFI1eG50S0pFSGZSdGczdTRuR2JhN2ZGTzYyekdjTE9tbG1YSUJfWV8yaDNMYWNHVWVkVVlKUmpMS2tFYWtmMU1mN0VqZnFTMDE2UzdyZjEtNnNjT0xNMFBxVXlHTXZuYk02UnBJZS1RNngyd2xKbDBSNFZTQkRybTc3VW4tQmFQVTR0Z29GRGhVRzFhRVc0VDlDSnFqZzVXam9lYV8xRVZDNGtUZlpGd3R0emRSQWV4T2dLdnFwNDdBdHg4cURZWVh2Q2E2Z1BDSXZ1dGhBbllnVWxTWjJsYkNWZU52WkpudUpTNThSc2ZxYnJMLXFCbE9ocktXUVgtYzg?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPMDU3aXFGMXJGR1NlZjlGV3JfbTJJMEVOM3VRLW1tTVpaMEl3T0ZRTlJHc2h5dHRUbk9xbTgydmtTZ0ZLeG1YODJuNGFSOVJlS2cwZG5pVmJfZzZ4NVVpQXc1T3Jrd05JSTBONVpYUXJRZDg5UnFyR1dXS3FNZ0pxQUtSam1adldZMnZrNER0djVWbkEzeThPTkNBZllhVzFHSHA2QWhIZTRqQks0Q1dGNXFidUFPaU5Sa3liU0Y4MXNIb3ZBU2FJ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
