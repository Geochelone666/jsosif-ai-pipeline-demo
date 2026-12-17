# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:36:22.227801+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 2, 'ai': 13, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 16 named publishers; 0 exact duplicates; 20 HTTPS source links; largest publisher share 15.0%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1.9300 |
| Return 1D (%) | 2.6596 |
| Return 1W (%) | -11.0599 |
| Return 1M (%) | -8.5308 |
| Return YTD (%) | -68.7196 |
| Return 1Y (%) | -71.9477 |
| Annualized volatility (%) | 93.5465 |
| Beta vs SPY | 3.2977 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.9006 |
| Downside deviation (rf=0, %) | 64.1143 |
| Sortino (rf=0) | -1.3140 |
| Historical VaR 95% (1D, %) | 8.7111 |
| Historical ES 95% (1D, %) | 11.7324 |
| Correlation vs SPY | 0.5462 |
| Tracking error vs SPY (%) | 86.0692 |
| P/E (trailing) | N/A |
| P/B | -19.49 |
| EV/EBITDA | -4.21 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.46 |
| MA50 | 2.3459 |
| Close vs MA50 (%) | -17.7288 |
| MA200 | 4.1422 |
| Close vs MA200 (%) | -53.4067 |
| RSI (14, Wilder) | 42.6890 |
| MACD (12,26) | -0.1150 |
| MACD signal (9) | -0.1186 |
| MACD histogram | 0.0036 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1.9300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.6596 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -11.0599 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.5308 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -68.7196 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -71.9477 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 93.5465 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 64.1143 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3140 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.7111 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.7324 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5462 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 86.0692 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2977 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9006 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.4596 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.6890 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0036 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -17.7288 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -53.4067 -> Clearly below the moving-average trend level.

## TAILWINDS

### TMC Shares Surge 13% as NOAA Clears First Deep-Sea Mining Application Under New U.S. Process
- Summary: TMC Shares Surge 13% as NOAA Clears First Deep-Sea Mining Application Under New U.S. Process
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTFBMWGhyWDZxNEE1SV9pSS16ZkQ2dTlUWHFzWWhkVUc4dUlabGNNNjA4VzB0aTcyWGVMLTdnMU53YmFVRHlUMERXYXJXd1M5akJKRmhTT0RSOHJZakduQ2Zzdno0cGxyNU56bnQ1ckFORy1CRFozaUE?oc=5>

### The Metals Company Rises 13% With Seabed Application Certification
- Summary: The Metals Company Rises 13% With Seabed Application Certification
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOYkFHcEYxYXBnWThLTVJVRk5yRTlweW1wU0dJRVN1YzVSLVZwZ09kdi1EcldtcDdwSC1oN2tKNjlzSVN3Wk1XUnJTUThZdldGU2F0bHV6M2h6YnFubnVKYlRlX3RNbnFqdWxrM1hBQUhaQklfbF83bEV1RFpvejJ6MER5M1Y?oc=5>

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

### Industry First: NOAA Certifies TMC USA’s Consolidated Application for a Commercial Deep-Sea Nodule Recovery Permit and an Exploration License
- Summary: TMC receives NOAA certification for deep-sea nodule recovery and exploration, enabling commercial operations.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6wJBVV95cUxPUDRPeEs5UVBVMFBabERFcldpSXU0OWg3UktTUWh2WmZaUVZ6WHhvaEFpWFpJandDMm9YenJiME0yNnRabUI1WFoxWk52SHdITWI0OHFKcUxNN2kyY2NCR0I1YUt3ZU03TDVLNG1YY0RvZFI1eG50S0pFSGZSdGczdTRuR2JhN2ZGTzYyekdjTE9tbG1YSUJfWV8yaDNMYWNHVWVkVVlKUmpMS2tFYWtmMU1mN0VqZnFTMDE2UzdyZjEtNnNjT0xNMFBxVXlHTXZuYk02UnBJZS1RNngyd2xKbDBSNFZTQkRybTc3VW4tQmFQVTR0Z29GRGhVRzFhRVc0VDlDSnFqZzVXam9lYV8xRVZDNGtUZlpGd3R0emRSQWV4T2dLdnFwNDdBdHg4cURZWVh2Q2E2Z1BDSXZ1dGhBbllnVWxTWjJsYkNWZU52WkpudUpTNThSc2ZxYnJMLXFCbE9ocktXUVgtYzg?oc=5>

### The Metals Royalty Company congratulates Metals Company on NOAA certification
- Summary: TMC’s NOAA certification is celebrated by a royalty partner, highlighting industry support.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNaDIxazZhNVNGU3I0NWZxc0U3Z3pjc0trMFM2YVlveFVrQTBKV2J4eUg4V3FUZEFSSU9TNFBiYzNvVUVFZG5mRDFLWG1obTlPejVycU9fYnNJOElTZWwzVUh1RmdqMEwzSkNTSVNVUlB6TU5fbkFkWXFHcDRoSlkxaDQzV0k1MGFrQ2IzRVVmTVNuaERqZHh5emt2S0MxM0ZkS2RBcUIwMzRsLVdla25RSF9sSUZSWEVYMHUyZXNrdVNubnM2QlE?oc=5>

### Industry First: NOAA Certifies TMC USA’s Consolidated Application...
- Summary: Duplicate NOAA certification announcement for TMC’s deep-sea operations.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxPMzBIOFRTbXlLUEZ1bEZyNDdPU2dSVG83cGFHbGo0SlY5YWR0ZTJUMmUyQTAyOFlWN0xmZkRfellDbkhQQmJ0V3pIMkdySU44RDFvbXY4b1ZKZktsV3hnY1V2S2pmUmZZOVpjLVdxdnJmelV5WUdhRmllT25WUl9iNFZuMG1wUnBBU2UtWlBydEZ4Z0MyRDFzT3M4NDFZeDNJc1hiYWhtMWU3VVMxNHV5Zk9B?oc=5>

### The Metals Company Gets NOAA Certification for Deep-Sea Bid
- Summary: TMC secures NOAA approval for deep-sea nodule recovery bid.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNNnFTRVBIUUc5dzJ2bF9sWWcwbFZ1UU1ha2xnbzl5ZWxGbzVHaUsxejJaMmN4cjY3U1lfektJT0JmVXZHbUZ5TmF6ZE5aLTB5b3lGb281clhHLWxKN1hmZmZXb1hCWGRoY2RVLTZFWFlJUVJzYkpjdjNiS05iT1dsWmNDX0xFYnBTODd0TXBCNEFmeURRNmJ6LVMyNUNFckF2UElCVmJwNHk0ckhiWko2VG0wWE1CYXFlS2VHcF9XNA?oc=5>

### The Metals Royalty Company Congratulates TMC on NOAA Certification of the First Application for a Commercial Deep-Sea Nodule Recovery Permit Under U.S. Law
- Summary: TMC receives NOAA certification for first commercial deep-sea nodule recovery permit, marking a regulatory milestone and opening new exploration opportunities.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPVUl3cndEcVpueUdac0dDMHhmakZ1MGltaXYwb3BSTHpRV2xYSnJRMjFRRnh0cnBOQXZKV2J6THY2NmsxT3FObi1KSG9ISVBDWk92eTl2U0lVX0JHeDNQV1drZlZSV2NESVJtM0JDbm8xYjVpdkNHeGdSRmxrdTVVWW1KRkQzVExDZFdadnkydzlLMG5MZVZPVXhmWC1Zdw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Earnings Flash (TMC) TMC the metals company Posts Q3 Per-Share Loss $0.06, vs. FactSet Est. of $0.07 Loss
- Summary: Q3 earnings miss: TMC reports a $0.06 per-share loss versus a $0.07 loss estimate, indicating weaker profitability.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxQLV84OTRneUlWTk1VaFpNTXhrQjZPdFVWZGp3NEEwTy1SU0RJODJDeHE2YW9yRE1BY0ItQjhmSV9JVERJOWZ5YzhMamNBM2J3MjFnSF8zRlQ0eS1xdzMtbFAtZXR1a1V3RklTeXV2S2psN2E4ejNZak03Umdyc1kxSFVKTTR5dmFzZWxLZzlZNmNUSGlNN2lrVVFUdDBJanhDU0gzOC12My1vQjIxNTAwRVFFUTdITkxDeXo2SUVUWjJtbkVSZk1FbUs1N0tOa0VfWDF1c1hEUnpfOUN5cTRZ?oc=5>

### TMC the metals Co Director Hess Gets 2.5M Stock Options
- Summary: Director Hess receives 2.5M stock options, boosting ownership incentives.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNY2hEaVNzQi1VREpqT0xNbVY0cFNkbDhRS2pMd0l5S3drZkNIRmF5OFhtQTVOV01zNzZrRGhnNFR3YmdDbTRTU0NpSGNfeGUyV2FTWldkN0lHRG5Sa1ZhYW1qb3NsdHJNOVZ3NW42dElpMUhvRzVjWHZGVUowdmtaOGRyT3FMZkNZR1hRREF6MVlEMFNTVTgyQU5TMHBrRHppeVFIRzhsa3lDcWtGNG1GRzZKcWU?oc=5>

### Independent Director of TMC the metals Picks Up 48% More Stock
- Summary: Director purchases additional shares, indicating confidence in company prospects.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxPVEx3dTF2YXFWN1JHV0M5VVlRdVg4bmgzci1FX013MlVPbGx2TWhaQWtNaWdGYllYQjUzRVVRTUhPS3NHVXBONV90eTcxSG9JQTVvZmNTTUNvQ1BFNHJPbTBsbTJsTHMyTzBKT2dkVlZEMU1iblJlejRXRmxJVU8zRzJtTWZWTEdVLXpFb0pLWU1UVF9UajlLc0V3TzdzTEJ1WlhIYzdyOWhZM3NCczk3eXRlcWxXbmZjYzhocGg5RzNCdlotUnJfTTc5SjhhUdIB0wFBVV95cUxQbjE3Y2hmNWNXVWl5OUtFX2RBbXhyUW9jV0ItQ04zVzJQN0dUbTB3bkJnLTJRcXM0OFZqOXRwajVpcGV5X0FuLUJ1eGlDYzFpZmZLN3BfcXp0cHlHa2VQN0xueFpXdzdaaXN3TEc0MHpzLWl6djNuLWFORndxeTFGLTdBbFUxNkN5VlowU3FWZTVxZWlfOVIwZENFbXNkREJONjRhQ3pCRVF2S255Ulk5RUZxVUpkdDV5amJVUzBNWVI2UFBfZ2lqSEFVeVFOb1RNQzlN?oc=5>

### Form 4 TMC the metals Co Inc. For: 12 October By Investing.com
- Summary: Insider filing of a Form 4 transaction by TMC, indicating a recent share trade.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPUDNkZWxzWENJV2wyRXlFZWZJeWtYcDBodzM1eEFBWEVndk1scVlLSE1iQVllemdZU0tCd1ZqeGN2a1dSX3pzOVNvd2NtdWhnMG8tcldYeWZJRWxGZ1F5bzNtNUJmVFl6VXhOUmRSejk2akdveEVmY3BtMndHMmNlOFBZeE4zSGw4eGxEUmotNmJ2ZDczRWlnZzJSTnUzTTBqMU1CMmhkNA?oc=5>

### TMC the metals company says NOAA certifies its consolidated USA-A deep-sea application
- Summary: NOAA certifies TMC’s consolidated USA-A deep‑sea application, enabling commercial nodule recovery under U.S. law.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-19.49** | **-4.21** | **N/A** | **1,092,366,336.00 USD** | **-71.95** |
| MP | N/A | 2.97 | 93.97 | 190.90 | 5,797,274,624.00 USD | -39.12 |
| LAC | 2.94 | 0.25 | -20.47 | N/A | 388,654,784.00 USD | -78.45 |
| VALE | 59.00 | 1.04 | 1.84 | -3.90 | 40,174,407,680.00 USD | -23.67 |

Peers fetched as_of: 2026-12-16; TMC reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMidkFVX3lxTFBMWGhyWDZxNEE1SV9pSS16ZkQ2dTlUWHFzWWhkVUc4dUlabGNNNjA4VzB0aTcyWGVMLTdnMU53YmFVRHlUMERXYXJXd1M5akJKRmhTT0RSOHJZakduQ2Zzdno0cGxyNU56bnQ1ckFORy1CRFozaUE?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOYkFHcEYxYXBnWThLTVJVRk5yRTlweW1wU0dJRVN1YzVSLVZwZ09kdi1EcldtcDdwSC1oN2tKNjlzSVN3Wk1XUnJTUThZdldGU2F0bHV6M2h6YnFubnVKYlRlX3RNbnFqdWxrM1hBQUhaQklfbF83bEV1RFpvejJ6MER5M1Y?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPS2RwVzZXdW42SDFScnBKOFJwWnpscC1NaGg3NHR1OXdPR0xuTUVBRVRWUElCdFd3aE5UbUxYSDRHVnN1RnhkQlM2MjJsMFoyVEpuWldhYTZiVGpNdHQxTmU0V0h0enFmcl80VVlVRTQ2bnpjUVpjUkRjbTdRVUhnMGYwQVdqbTk0MEpWZlV6OUd6bnBjdEN5T042QnVvc210T1E3a2lqUFBVV1RkSzB5d25pa3FjQQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTEFZQ3pkaVdPaFo2QmpIcWtERGx3MzJEXzhUaF82bWV2WnBTUGRSUHhMOHdjam90Xzl2M2p6dFRLMkpINEI1UTYxMWM3R2hkVW43OHNyNXBJT09CMW1IWUlTSV90X0JGS0t1cjhRZ01URzBnX2ZRNjZ0NXQ2YldRdEFHRGlsM2NIWV9B?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOcHgtazMtM3NoS2RIRVF6ZnVlSTVEeHZLcVFOMEdTREJPVWs2TkJMWGQzWkxQQ1lqS0t0Q3hJUkhwZVFqZ3JfV1FTZExXVzBrdTlDc00xV3Z4a0ZGcVBnUWFaNllGSFljalYyOHZ3czRWdmlaLXFMSUJzV19NR3lBSk1TdE1TUFRqd3JrcnB2RDlIWTZGQnNxLTBDTjVVYWhmd0dyc2dOTENGcDU4RkE1Ujh3?oc=5
- https://news.google.com/rss/articles/CBMi6wJBVV95cUxPUDRPeEs5UVBVMFBabERFcldpSXU0OWg3UktTUWh2WmZaUVZ6WHhvaEFpWFpJandDMm9YenJiME0yNnRabUI1WFoxWk52SHdITWI0OHFKcUxNN2kyY2NCR0I1YUt3ZU03TDVLNG1YY0RvZFI1eG50S0pFSGZSdGczdTRuR2JhN2ZGTzYyekdjTE9tbG1YSUJfWV8yaDNMYWNHVWVkVVlKUmpMS2tFYWtmMU1mN0VqZnFTMDE2UzdyZjEtNnNjT0xNMFBxVXlHTXZuYk02UnBJZS1RNngyd2xKbDBSNFZTQkRybTc3VW4tQmFQVTR0Z29GRGhVRzFhRVc0VDlDSnFqZzVXam9lYV8xRVZDNGtUZlpGd3R0emRSQWV4T2dLdnFwNDdBdHg4cURZWVh2Q2E2Z1BDSXZ1dGhBbllnVWxTWjJsYkNWZU52WkpudUpTNThSc2ZxYnJMLXFCbE9ocktXUVgtYzg?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNaDIxazZhNVNGU3I0NWZxc0U3Z3pjc0trMFM2YVlveFVrQTBKV2J4eUg4V3FUZEFSSU9TNFBiYzNvVUVFZG5mRDFLWG1obTlPejVycU9fYnNJOElTZWwzVUh1RmdqMEwzSkNTSVNVUlB6TU5fbkFkWXFHcDRoSlkxaDQzV0k1MGFrQ2IzRVVmTVNuaERqZHh5emt2S0MxM0ZkS2RBcUIwMzRsLVdla25RSF9sSUZSWEVYMHUyZXNrdVNubnM2QlE?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxPMzBIOFRTbXlLUEZ1bEZyNDdPU2dSVG83cGFHbGo0SlY5YWR0ZTJUMmUyQTAyOFlWN0xmZkRfellDbkhQQmJ0V3pIMkdySU44RDFvbXY4b1ZKZktsV3hnY1V2S2pmUmZZOVpjLVdxdnJmelV5WUdhRmllT25WUl9iNFZuMG1wUnBBU2UtWlBydEZ4Z0MyRDFzT3M4NDFZeDNJc1hiYWhtMWU3VVMxNHV5Zk9B?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNNnFTRVBIUUc5dzJ2bF9sWWcwbFZ1UU1ha2xnbzl5ZWxGbzVHaUsxejJaMmN4cjY3U1lfektJT0JmVXZHbUZ5TmF6ZE5aLTB5b3lGb281clhHLWxKN1hmZmZXb1hCWGRoY2RVLTZFWFlJUVJzYkpjdjNiS05iT1dsWmNDX0xFYnBTODd0TXBCNEFmeURRNmJ6LVMyNUNFckF2UElCVmJwNHk0ckhiWko2VG0wWE1CYXFlS2VHcF9XNA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPVUl3cndEcVpueUdac0dDMHhmakZ1MGltaXYwb3BSTHpRV2xYSnJRMjFRRnh0cnBOQXZKV2J6THY2NmsxT3FObi1KSG9ISVBDWk92eTl2U0lVX0JHeDNQV1drZlZSV2NESVJtM0JDbm8xYjVpdkNHeGdSRmxrdTVVWW1KRkQzVExDZFdadnkydzlLMG5MZVZPVXhmWC1Zdw?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxQLV84OTRneUlWTk1VaFpNTXhrQjZPdFVWZGp3NEEwTy1SU0RJODJDeHE2YW9yRE1BY0ItQjhmSV9JVERJOWZ5YzhMamNBM2J3MjFnSF8zRlQ0eS1xdzMtbFAtZXR1a1V3RklTeXV2S2psN2E4ejNZak03Umdyc1kxSFVKTTR5dmFzZWxLZzlZNmNUSGlNN2lrVVFUdDBJanhDU0gzOC12My1vQjIxNTAwRVFFUTdITkxDeXo2SUVUWjJtbkVSZk1FbUs1N0tOa0VfWDF1c1hEUnpfOUN5cTRZ?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNY2hEaVNzQi1VREpqT0xNbVY0cFNkbDhRS2pMd0l5S3drZkNIRmF5OFhtQTVOV01zNzZrRGhnNFR3YmdDbTRTU0NpSGNfeGUyV2FTWldkN0lHRG5Sa1ZhYW1qb3NsdHJNOVZ3NW42dElpMUhvRzVjWHZGVUowdmtaOGRyT3FMZkNZR1hRREF6MVlEMFNTVTgyQU5TMHBrRHppeVFIRzhsa3lDcWtGNG1GRzZKcWU?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxPVEx3dTF2YXFWN1JHV0M5VVlRdVg4bmgzci1FX013MlVPbGx2TWhaQWtNaWdGYllYQjUzRVVRTUhPS3NHVXBONV90eTcxSG9JQTVvZmNTTUNvQ1BFNHJPbTBsbTJsTHMyTzBKT2dkVlZEMU1iblJlejRXRmxJVU8zRzJtTWZWTEdVLXpFb0pLWU1UVF9UajlLc0V3TzdzTEJ1WlhIYzdyOWhZM3NCczk3eXRlcWxXbmZjYzhocGg5RzNCdlotUnJfTTc5SjhhUdIB0wFBVV95cUxQbjE3Y2hmNWNXVWl5OUtFX2RBbXhyUW9jV0ItQ04zVzJQN0dUbTB3bkJnLTJRcXM0OFZqOXRwajVpcGV5X0FuLUJ1eGlDYzFpZmZLN3BfcXp0cHlHa2VQN0xueFpXdzdaaXN3TEc0MHpzLWl6djNuLWFORndxeTFGLTdBbFUxNkN5VlowU3FWZTVxZWlfOVIwZENFbXNkREJONjRhQ3pCRVF2S255Ulk5RUZxVUpkdDV5amJVUzBNWVI2UFBfZ2lqSEFVeVFOb1RNQzlN?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPUDNkZWxzWENJV2wyRXlFZWZJeWtYcDBodzM1eEFBWEVndk1scVlLSE1iQVllemdZU0tCd1ZqeGN2a1dSX3pzOVNvd2NtdWhnMG8tcldYeWZJRWxGZ1F5bzNtNUJmVFl6VXhOUmRSejk2akdveEVmY3BtMndHMmNlOFBZeE4zSGw4eGxEUmotNmJ2ZDczRWlnZzJSTnUzTTBqMU1CMmhkNA?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPOHIwV1FnaHBvT1MzNzNoTEExd1RDLV82Tkw5ZEpLWmMxTTJUQU9mTS1RRnlNSkIyT2JoNC1lTEVBcTh6MjBNazRuN05tWFNkdUh1RDZfQkRDWVZncm9wOTJURVpMcUtwVTc3LUxaU1JFcjZPTnlkWUFvVkxNODBZU0lnUEY0Z3dZMFBRbHpaaDlfTGdKRkR4Uk96VkZyZFhQcldwMGl2SEs0aTRuMGVKWFh0QVM0UWFCaFl1VGltaDNFcHZHRlBEcmZZbjUtb1pHZkRFQjNR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
