# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:39:33.065012+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 11, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-18

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.4400 |
| Return 1D (%) | 0.1558 |
| Return 1W (%) | 14.4151 |
| Return 1M (%) | 12.8543 |
| Return YTD (%) | -23.8619 |
| Return 1Y (%) | -21.5440 |
| Annualized volatility (%) | 54.8521 |
| Beta vs SPY | 2.4890 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.2134 |
| Downside deviation (rf=0, %) | 33.9395 |
| Sortino (rf=0) | -0.3448 |
| Historical VaR 95% (1D, %) | 4.4097 |
| Historical ES 95% (1D, %) | 6.4509 |
| Correlation vs SPY | 0.7193 |
| Tracking error vs SPY (%) | 44.8232 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 172.1663 |
| Close vs MA50 (%) | -17.8469 |
| MA200 | 198.2295 |
| Close vs MA200 (%) | -28.6484 |
| RSI (14, Wilder) | 46.2874 |
| MACD (12,26) | -10.5648 |
| MACD signal (9) | -13.4805 |
| MACD histogram | 2.9157 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.4400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1558 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 14.4151 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 12.8543 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -23.8619 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -21.5440 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 54.8521 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9395 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.3448 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4097 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4509 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7193 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.8232 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4890 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2134 -> Negative risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.2874 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.9157 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -17.8469 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.6484 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia Stock $141: Senate Passes Chip Bills, House Next
- Summary: Legislative progress on chip bills potentially benefiting NVIDIA.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPZ3pyZFhibjJZc0h4YVFuRUZUUGtTT3JxcVJWa0w1bThUTjhQU2NuVmZaNlNYNWlhdFRrdG9QQ2VveVlKMEkzVW5HR0s2XzVyX1V3VmxPbnZGNGkxQmdWQ1kyNVhsOUZ3MDFJV3d5MUZiYTBNS3RMdUN0SjYwdnJpRi10Uk5EMzRCR3BqMHZ6U1R3SFNMby1sUFZkUG40dW9KR1BqZWJFMFVWYjdDUEJvS3FkdzF0VVdtM05CSQ?oc=5>

### Morning Bid: Nvidia aims for sleeper hit of the holidays
- Summary: Nvidia is expected to perform strongly during the holiday season, boosting investor confidence.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTFA2WnM1YS1uZzFGR04zZFNEdzlCWnVWMVcxZVlFNjlWSW0xOVFWcEJodmhPem1OUVUtOEtjYnM1bVNRWTIwem5HUlJQYU0tT25QOXEyY21uYlZ1MkE3Z1hOY1dwTHp5bkl6REdfeWFidU9NWkxMUXY0NzBzM25tM3M?oc=5>

### Michael Burry Switches to Nvidia Calls as NVDA Stock Rebounds Nearly 20%
- Summary: Burry’s shift to Nvidia calls signals renewed bullish sentiment after a 20% stock rebound.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNb3hJZXhaV09TS0QxM2Z2MUN5aGJaOWxYdTI0TWRBd09oUnVPdmVnNkhyYi1QcWdUUXJ0emVjNVMwMUl5VU9SYUc0UEsyMHFDV2NlNkxEYXdfQldNRG5DeGFwYlB2V0xfUFhXNEFOWWZDUWdjVlI4QjlZajZ3NGR1ZFk3cm5SRVVEenVKOFF1M0ZvaVhkeVVXR05kd2V3VlhWbFFzRTZ2MVEyMnRaX3c?oc=5>

### ‘As NVIDIA Goes, Goes the Market,’ Says Suze Orman. NVDA Stock Surged 11% Last Week as Bernstein Touted Its Chip Rental Plan
- Summary: Suze Orman’s endorsement and Bernstein’s plan highlight Nvidia’s market momentum, driving a 11% surge.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwJBVV95cUxOaGhoQWo0RjJBZ2pWZGZUNm85N1k1WHFzTzJPUHhCYWNCMThzdVFMVG1nZzB3eUtuai0wWEpwUDlLeml4RHJPT3oxdmU4SkliNUxmdmk3Z1FxMHZzQ0c1ZThNdnl6RE53WmZKb1lTdlpFV3lXWlk3QVNqNWVsZDVnVHM5dU5rTGdSMk9DMWVKbXV5by1WQmlKMGxBNkVyM1g2cW5HNEM4OWs1RF9zV3lZbVI3NU1nV2RoR0tiQVdoSEFxY2xTcXA4T3FVRWZkenFUS3dyVG41QVBSVTllQXlRRDNVMmNjbm94N0p0RXBsZjlSZ3Q5RzRoU3Nsb09wRkI1d1ZscXNDVVlmT2NWY2J4eVhSZkM0ZFp3dlMwQmpwWVVyRjFSXy16dFNHbw?oc=5>

## HEADWINDS

### Nvidia Stock Fell 50% in 10 Weeks. Here’s How Long It Could Take to Recover, According to History.
- Summary: Nvidia Stock Fell 50% in 10 Weeks. Here’s How Long It Could Take to Recover, According to History.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNSWQ1TElKNEFyR18wVU1VNjZ3ZlVTMFo5RVJaZkJWa0V6bklUbndKQUR6MTVBX1NxRUM4c2ZyaWtPanE2UnltYjZuelZDeWpvY3RBMnhYQmpJSHJJT3Jyblo0MVFVRXcxME45SXd5WW1FRjMzNTY0X2M1T3NfdHdBWGozMTgycUFxbUhjb0hsMzEtVzlJZWRVaFhjM0Z1V0lkR2VaWlF6Ylo?oc=5>

### Prediction: Nvidia Stock Will Be Here 1 Year From Now
- Summary: Speculative forecast of NVIDIA's stock price a year ahead.
- Date: 2026-12-21 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQbFFvdGhqX2tCanB0NUJtN1hVTXFBMjZjaUVVeHc2d21wQkFjVXp4WGdiWGYwZ09WY1lmM011SUNmb09FdzN5a20yZGJLWTEyR05ucFRleUJFY1NnSDFvY3A0eUVUd3ZVZng4MnktaU1nUm0tZFVKTW1VY1JXekxjTldFRlhObFRRc25VSFJBc0VuU2xzRlgtQ3g3dw?oc=5>

### Nvidia Stock Faces Another Test as Senate Passes Chip Export Curbs
- Summary: Senate export curbs threaten Nvidia’s chip sales, creating regulatory risk for the company.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNNE1oNnhDdTdNSHltcVZJTzVZNFYyNkhwc2t4NkNWRUxkeTFvVk0ycW5HR0Q4QUVkdFpic2pKTnUxWUpfTWJrbF9Rb2FjS2s2TERKbk9DX29WLXh5MWRuMFZFaDdMS3BuQk5iRmhoemppM1VWeEhNOS1VOGJoekhUYzBzSFYwZ0sycEE?oc=5>

### Nvidia Stock's Biggest Risk in 2027: Its Top Customers Are Building Their Own AI Chips
- Summary: Customers developing in-house AI chips may reduce Nvidia's revenue, posing a long‑term risk.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxQTEFhTEY1UzhwbGhiQllpeDgycmtNQTc2VHdfZTZ0YzBHQVpXWmFnSnhUaUFIaFNiUV9pR21tQ3lmV0ExWVdkdmducER3bU9tZjJuaEczc3dMcDIyS3dXSXhqd1lGOVFTVXZnMU12VHdtbnBFQldCaDF5UC1oVVM2eWxZWGNDTFBVNTFjMGppMWE2am5GcVJXR3ZYQ2NvSjdjcENudkFEQXlDR285NWpPalJMUlNZR09vbUQ5MU1fbEczUzVtZWpj?oc=5>

### Nvidia stock faces 'a lot of headwinds' heading into 2027, tech investor Dan Niles says
- Summary: Investor highlights multiple challenges for Nvidia through 2027, indicating potential downside.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxQUUFCNDdaMGdhUzNNQ1M0THlvWVJyRmFjWnpoZzgxX0ZTajI4MGlQU214cGZSSjNHTTFSTnlJdEoyb0ZfeGdTOWVKM05FaXY5OU5qcVctMmh1cVctR0VHMEJXUUd2N21PT0htajhTOTVrTWlvV1J3QldnSWZSY2VXNnplcTMteFZ1LWtkdXdsNGpBdVdRSldxc1NhYkl6QXd1MExsV0dPMU03dFJaVmppZjAzYlJUUmczcGlnYkFmZ0lHdld1T0NQcGdOdjVBeEJjbFVra3hzel90TVNF?oc=5>

## CATALYSTS

### Nvidia (NVDA) Unveils AI Chip Revenue Sharing As Senate Passes Export Curbs
- Summary: Nvidia (NVDA) Unveils AI Chip Revenue Sharing As Senate Passes Export Curbs
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNV29pd1JSUmxXUHhtUThoTWVqVnZVMXJpSEdMRDRKTFlvSnY3cGtjSkp1V3NreTMxYy1iekRlb3lxcVJYaWlMMTNIVndkb21tbWpUblRTMkI5VGp2dWUxOFV0VjJ0azN2TFg5b2RpSWtEZlR2Z3NNWEpVN0liamNsUkxaTm9MRXRJWnZiOUhPWVhFVkU4THc?oc=5>

### NVDA Stock Alert: How to Play Nvidia as New York AG Launches an Investigation
- Summary: NVDA Stock Alert: How to Play Nvidia as New York AG Launches an Investigation
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPNm01Mzd0bGpqYUxCREExaXpLd09BU256VUlDUkx2cTVSdEpwNlpQdUlwYUdzdFFpa0JLVkhWeDkya19Wa3BwSU5OWG1Cam9HcGxqZHQwY0Q1eW5EMW5FRGx0aGZRdHc4UHRwOVZSbFBwSW52S3RXaUVGbXZ5LUNpY0lxQXVOSDdpeXZSM1U4cDJvaUF6WmRtY1hUc0JqRzRiNmVFamZ5S3E2NUpxNmVPNkl4Qnp6SkxLa2tyeQ?oc=5>

### Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Summary: Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5>

### Wells Fargo resets Nvidia stock price target
- Summary: Wells Fargo has updated its price target for NVIDIA, indicating a revised outlook for the company's stock.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNRnNoQ1dYeFA4bzRuVkFoMTdtb0l3eTJJSVJQSzV3R0VxVzNzTmhkNi03VE41WFJLLVplWi1UbHpNTFZLYkxSZFlPeTFhd28wdThpTWdtZTFSTUtoczFyY2s3Nk5UTzlUNDlxeVYyUGEyOUVVaW41U1ExRUktbDFfTnJfV2VsbEFGbnpiVDg4TFc?oc=5>

### Nvidia stock just added $700 billion in six days, and the bulls have a new argument
- Summary: Reports of a $700B market cap increase over six days, cited as bullish evidence.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNTXdZdVVRWmRSd19pTFZacnlHOUJOa0lsM25WZGJFTjAzcHA0UlQxSk93U2daLUd4WlhndWl6YVc3MHVxQk0zMVRpZ3pwNHQ2WGJHbmlOd0NWWXBLVk9GOUp6eDlKT0FqLU1CNHZVdEpWWkpsM1lua19mSGhuTC00R0xoR0x3dUxDejJXbkp0MWNuc05QM25WYkFRRERQSXZUZm1ZY3ZQb3VXVG95ZFBybk8yU3UydEJ2a3JMT1NXU1lZQjB4V3FPcW9PRk1MWnhqTHVUTQ?oc=5>

## RISKS

### Nvidia Stock Is on Track to Do Something It Has Never Done in Its 27-Year History.
- Summary: Claim of unprecedented performance trajectory for NVIDIA.
- Date: 2026-12-21 | Impact: low | Horizon: medium | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQY09nT2JwU3B5QU1iU0FyOVlJdExzUkNMM1hUZ09ibnNsZGtNbkpDbnFodTRZaVNWWXQ3VjUtSkFHNnVBZUpObE9EMmtnYkFpLWZwbl82LS0tYm1ZTlcxWHJ3N2pOQkRRcmlXeXBBZUhkM0RIMVJXSWVfWERyMW9fZFR3NVJDeXZTS2xaTnotZWFrQVhaUG5pcjk3NmNSMFR2WF9hVnpsdGhBeWZuOWhaOFVtYVZXOVFsMWdfaFVreGZYUQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **-21.54** |
| AMD | N/A | N/A | N/A | N/A | N/A unknown currency | 136.58 |
| AVGO | N/A | N/A | N/A | N/A | N/A unknown currency | 18.55 |
| INTC | N/A | N/A | N/A | N/A | N/A unknown currency | 60.78 |

Peers fetched as_of: 2026-12-21; NVDA reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMivAFBVV95cUxPZ3pyZFhibjJZc0h4YVFuRUZUUGtTT3JxcVJWa0w1bThUTjhQU2NuVmZaNlNYNWlhdFRrdG9QQ2VveVlKMEkzVW5HR0s2XzVyX1V3VmxPbnZGNGkxQmdWQ1kyNVhsOUZ3MDFJV3d5MUZiYTBNS3RMdUN0SjYwdnJpRi10Uk5EMzRCR3BqMHZ6U1R3SFNMby1sUFZkUG40dW9KR1BqZWJFMFVWYjdDUEJvS3FkdzF0VVdtM05CSQ?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTFA2WnM1YS1uZzFGR04zZFNEdzlCWnVWMVcxZVlFNjlWSW0xOVFWcEJodmhPem1OUVUtOEtjYnM1bVNRWTIwem5HUlJQYU0tT25QOXEyY21uYlZ1MkE3Z1hOY1dwTHp5bkl6REdfeWFidU9NWkxMUXY0NzBzM25tM3M?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNb3hJZXhaV09TS0QxM2Z2MUN5aGJaOWxYdTI0TWRBd09oUnVPdmVnNkhyYi1QcWdUUXJ0emVjNVMwMUl5VU9SYUc0UEsyMHFDV2NlNkxEYXdfQldNRG5DeGFwYlB2V0xfUFhXNEFOWWZDUWdjVlI4QjlZajZ3NGR1ZFk3cm5SRVVEenVKOFF1M0ZvaVhkeVVXR05kd2V3VlhWbFFzRTZ2MVEyMnRaX3c?oc=5
- https://news.google.com/rss/articles/CBMiqwJBVV95cUxOaGhoQWo0RjJBZ2pWZGZUNm85N1k1WHFzTzJPUHhCYWNCMThzdVFMVG1nZzB3eUtuai0wWEpwUDlLeml4RHJPT3oxdmU4SkliNUxmdmk3Z1FxMHZzQ0c1ZThNdnl6RE53WmZKb1lTdlpFV3lXWlk3QVNqNWVsZDVnVHM5dU5rTGdSMk9DMWVKbXV5by1WQmlKMGxBNkVyM1g2cW5HNEM4OWs1RF9zV3lZbVI3NU1nV2RoR0tiQVdoSEFxY2xTcXA4T3FVRWZkenFUS3dyVG41QVBSVTllQXlRRDNVMmNjbm94N0p0RXBsZjlSZ3Q5RzRoU3Nsb09wRkI1d1ZscXNDVVlmT2NWY2J4eVhSZkM0ZFp3dlMwQmpwWVVyRjFSXy16dFNHbw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNSWQ1TElKNEFyR18wVU1VNjZ3ZlVTMFo5RVJaZkJWa0V6bklUbndKQUR6MTVBX1NxRUM4c2ZyaWtPanE2UnltYjZuelZDeWpvY3RBMnhYQmpJSHJJT3Jyblo0MVFVRXcxME45SXd5WW1FRjMzNTY0X2M1T3NfdHdBWGozMTgycUFxbUhjb0hsMzEtVzlJZWRVaFhjM0Z1V0lkR2VaWlF6Ylo?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQbFFvdGhqX2tCanB0NUJtN1hVTXFBMjZjaUVVeHc2d21wQkFjVXp4WGdiWGYwZ09WY1lmM011SUNmb09FdzN5a20yZGJLWTEyR05ucFRleUJFY1NnSDFvY3A0eUVUd3ZVZng4MnktaU1nUm0tZFVKTW1VY1JXekxjTldFRlhObFRRc25VSFJBc0VuU2xzRlgtQ3g3dw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNNUVrQnZnMVhUeFZ3c3lra3RkOEowM2hGRE5reUtIeTB1NXBycGxsRmw0OEJxMW02MVlWa00tdXBFNXMtNmtqTWs3ZGlhdGdmVWFKbmdtSzM4OUI2czZtZk9NMzZNalNReHZCNnR2QjQ2LWRzSnRLYUdnVjhHQVBuSGh5bWNGMXJOeVR3TWFidktSLXhjYVRLS1N3?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNNE1oNnhDdTdNSHltcVZJTzVZNFYyNkhwc2t4NkNWRUxkeTFvVk0ycW5HR0Q4QUVkdFpic2pKTnUxWUpfTWJrbF9Rb2FjS2s2TERKbk9DX29WLXh5MWRuMFZFaDdMS3BuQk5iRmhoemppM1VWeEhNOS1VOGJoekhUYzBzSFYwZ0sycEE?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxQTEFhTEY1UzhwbGhiQllpeDgycmtNQTc2VHdfZTZ0YzBHQVpXWmFnSnhUaUFIaFNiUV9pR21tQ3lmV0ExWVdkdmducER3bU9tZjJuaEczc3dMcDIyS3dXSXhqd1lGOVFTVXZnMU12VHdtbnBFQldCaDF5UC1oVVM2eWxZWGNDTFBVNTFjMGppMWE2am5GcVJXR3ZYQ2NvSjdjcENudkFEQXlDR285NWpPalJMUlNZR09vbUQ5MU1fbEczUzVtZWpj?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxQUUFCNDdaMGdhUzNNQ1M0THlvWVJyRmFjWnpoZzgxX0ZTajI4MGlQU214cGZSSjNHTTFSTnlJdEoyb0ZfeGdTOWVKM05FaXY5OU5qcVctMmh1cVctR0VHMEJXUUd2N21PT0htajhTOTVrTWlvV1J3QldnSWZSY2VXNnplcTMteFZ1LWtkdXdsNGpBdVdRSldxc1NhYkl6QXd1MExsV0dPMU03dFJaVmppZjAzYlJUUmczcGlnYkFmZ0lHdld1T0NQcGdOdjVBeEJjbFVra3hzel90TVNF?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNV29pd1JSUmxXUHhtUThoTWVqVnZVMXJpSEdMRDRKTFlvSnY3cGtjSkp1V3NreTMxYy1iekRlb3lxcVJYaWlMMTNIVndkb21tbWpUblRTMkI5VGp2dWUxOFV0VjJ0azN2TFg5b2RpSWtEZlR2Z3NNWEpVN0liamNsUkxaTm9MRXRJWnZiOUhPWVhFVkU4THc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPNm01Mzd0bGpqYUxCREExaXpLd09BU256VUlDUkx2cTVSdEpwNlpQdUlwYUdzdFFpa0JLVkhWeDkya19Wa3BwSU5OWG1Cam9HcGxqZHQwY0Q1eW5EMW5FRGx0aGZRdHc4UHRwOVZSbFBwSW52S3RXaUVGbXZ5LUNpY0lxQXVOSDdpeXZSM1U4cDJvaUF6WmRtY1hUc0JqRzRiNmVFamZ5S3E2NUpxNmVPNkl4Qnp6SkxLa2tyeQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNRnNoQ1dYeFA4bzRuVkFoMTdtb0l3eTJJSVJQSzV3R0VxVzNzTmhkNi03VE41WFJLLVplWi1UbHpNTFZLYkxSZFlPeTFhd28wdThpTWdtZTFSTUtoczFyY2s3Nk5UTzlUNDlxeVYyUGEyOUVVaW41U1ExRUktbDFfTnJfV2VsbEFGbnpiVDg4TFc?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNTXdZdVVRWmRSd19pTFZacnlHOUJOa0lsM25WZGJFTjAzcHA0UlQxSk93U2daLUd4WlhndWl6YVc3MHVxQk0zMVRpZ3pwNHQ2WGJHbmlOd0NWWXBLVk9GOUp6eDlKT0FqLU1CNHZVdEpWWkpsM1lua19mSGhuTC00R0xoR0x3dUxDejJXbkp0MWNuc05QM25WYkFRRERQSXZUZm1ZY3ZQb3VXVG95ZFBybk8yU3UydEJ2a3JMT1NXU1lZQjB4V3FPcW9PRk1MWnhqTHVUTQ?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQY09nT2JwU3B5QU1iU0FyOVlJdExzUkNMM1hUZ09ibnNsZGtNbkpDbnFodTRZaVNWWXQ3VjUtSkFHNnVBZUpObE9EMmtnYkFpLWZwbl82LS0tYm1ZTlcxWHJ3N2pOQkRRcmlXeXBBZUhkM0RIMVJXSWVfWERyMW9fZFR3NVJDeXZTS2xaTnotZWFrQVhaUG5pcjk3NmNSMFR2WF9hVnpsdGhBeWZuOWhaOFVtYVZXOVFsMWdfaFVreGZYUQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
