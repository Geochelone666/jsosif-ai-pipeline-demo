# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:38:09.230554+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 11, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 418.9600 |
| Return 1D (%) | -2.2697 |
| Return 1W (%) | -9.6485 |
| Return 1M (%) | -6.6987 |
| Return YTD (%) | 95.6294 |
| Return 1Y (%) | 89.4803 |
| Annualized volatility (%) | 76.7626 |
| Beta vs SPY | 3.3331 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.2202 |
| Downside deviation (rf=0, %) | 51.0590 |
| Sortino (rf=0) | 1.8344 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6568 |
| Tracking error vs SPY (%) | 67.7944 |
| P/E (trailing) | 89.52 |
| P/B | 10.05 |
| EV/EBITDA | 61.08 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 23.80 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.06 |
| MA50 | 523.0790 |
| Close vs MA50 (%) | -19.9050 |
| MA200 | 442.6240 |
| Close vs MA200 (%) | -5.3463 |
| RSI (14, Wilder) | 41.7333 |
| MACD (12,26) | -22.8495 |
| MACD signal (9) | -22.5487 |
| MACD histogram | -0.3009 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 418.9600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.2697 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -9.6485 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.6987 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 95.6294 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 89.4803 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 76.7626 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.0590 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8344 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6568 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 67.7944 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3331 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2202 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.7962 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0610 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 89.5214 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.7333 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3009 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -19.9050 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.3463 -> Clearly below the moving-average trend level.

## TAILWINDS

### What's Going On With AMD Stock Tuesday?
- Summary: General discussion of AMD stock performance on Tuesday.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5>

### Advanced Micro Devices (AMD) Is Highlighted In A New Terminal AI Chip Report
- Summary: AMD featured in new AI chip report.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNT1VYZEIzdEJiYUZ2eTNGZzJCc1ItUmlXM1lDNml1b0Q2ejFPeFc1by1UQVRjSUpucDZTdHZKc2FPQW9kYVlNTC10OVZSQ2wwM250dW9tdHpGdFFyWlN6TDVTbmJ4Z0ppWG5mOVJmZWJ1RE5ET05yd2hQdk1BODk0UDZJdTR5ZW9aakVyeVlEb3psYnVoWkgzcFVzbkxRUGNhZV9FbA?oc=5>

### Cathie Wood Just Bought $8 Million of Advanced Micro Devices
- Summary: Cathie Wood purchased $8M of AMD shares.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxPbms0OGZvTjZFOTNqUm9sTFVCb1pWWjZJNUYwNGNqMmV0UzhQOUc0WUd1aUZxX3pTZWRqNWtJclp0cWg4SENZNkpsbUpYTUtHM2dyV19rZHFlclFkcUZjb1poUWtJZlptV3VTcnRUOUx5Mjg1cUZqc0I0M3Q4QlkxZg?oc=5>

### 'It Is Such a Buy Here,' Says Jim Cramer of AMD as He Tells Investors to Sell NVIDIA. Here's What It Means for a 65-Year-Old With $100,000 in AMD
- Summary: Jim Cramer recommends buying AMD, selling NVIDIA.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwJBVV95cUxQSmFfVnJTT0hveTlVYlZsVzlGdnBMVG1MdzVwM2U3aDdHbnNRcjU1elFBdDdTZC1GajBmclA3aGxxWi04aHRlTGNVekFxZTNnbFowXzN5U3h6Y242NmFJeUZxUE9sU0NzV1Y1R2hveEsxbGZlY0V3V1l3NkxtUWtQSC1hMVpsd0pVYXFIb2x5ckxtWnY2aWFLTUl4ZmpIeXJocDAtT095OHJqWXB2bWh6amdkSGZ2X1hDOS1MWGhEQXB3b0RSRmZMaHItbTVrYmNVRDVVY2pZblB0YWMyb0s2QUY2TGdkT1Z6TW5EMGdoYXdjV1BUajdPSmNEYk5zUndzRDJoek8yRDZyNDBNUm5n?oc=5>

### Long-Term Signal Flashing For Struggling AMD Stock
- Summary: Technical signal suggests potential long-term upside for AMD stock.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5>

### December 23rd Options Now Available For Advanced Micro Devices (AMD)
- Summary: New options contracts for AMD become available on Dec 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### AMD is under scrutiny over China, but analysts say it’s not another Nvidia
- Summary: AMD is under scrutiny over China, but analysts say it’s not another Nvidia
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTE00TnFLRlh4ZnY5c2o2VFBiNzgyeFRSMmk2ckNENUgwdzA2YnN4RWlpTC1aS0UycFF1X2JmYXJsc245MjVnSTA2VFVSQ2RHdnc3MW9uUFY1NkxaSjk2MEE1WF9nbWlmbGxKV3A4RTdhV0JhMkY5clNIcdIBfkFVX3lxTE53UG5VUnktMjB4dDhuaUQ3VUozMXRpVFNOcl9Ram9ZNDRNUkJyN3p0Y3hDNmwxU0duSEZxVmZtYnVpQ184ejhBMTc0UkFYTThnUXB6NEhBb2owaWk5VG12RTN6TERLdkJTWC1mbmxzMmNHWG4wbjlSN0dyQ25qUQ?oc=5>

### AMD Stock Dodges Nvidia’s China Export Crisis as Top Analysts Back Its PC Chip Cushion
- Summary: AMD Stock Dodges Nvidia’s China Export Crisis as Top Analysts Back Its PC Chip Cushion
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOSExvMGpwV3F5QVpWR3JXNGdJUnJYdkE3Q2RrRkJuSnUyeG95OGE1Vm5tTnFGSU1lclBVX1RCS2dPRi10RnVOdEd1ZUY1ZTNLMXRwWTI2WUpPeWY5SlVYbjhXU2VZN3dLWGo3UkI5aGRwcG1aeEozbFBoN3QwQ1d6eFJQTkswZ0tDY1FPLVloNWNramF1VjBpSmxhSjV1X25lZWNqb3U5VWE2QnEtODRUaTNUQ1Qxdw?oc=5>

### Cathie Wood Makes Surprising Move on SpaceX, AMD Stocks
- Summary: Cathie Wood reportedly purchased AMD shares, indicating a bullish stance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQQlNTNzFtSDhpRUpwdkh2Q05kX3Z5Wm43OWpzRXZ0X21Nbm9sNnF0UUxPc1NxU21FZGlwZkl6UXlYUTRiZzlnQ09Ud2VBckZ1aDRpZDVGN3N4ZTFBczVsSHhjVmU2UlpVeDVrLWlKVmJwRTdhQU9Dam5haTRicDR0aTZPQTRFWDZBWEItc3F0OXNnMl9GZEJ0cVIyb3EtdzNLX2RaS0dzUFpiUWZON3l4LWtUbGQ?oc=5>

### Advanced Micro Devices (AMD) Stock Price and Data
- Summary: Provides current AMD stock price and related data.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5>

### Why Advanced Micro Devices Stock Is Down Today
- Summary: Explains reasons behind today's decline in AMD stock price.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxQdFhtVmpiMGpIUlRKOU1MNzhfUk5nU3VDU0UteXBMQnhKZjhXMC1Hd0w4T1BTajNrZTVqTWROeWl0SnhicWVLNkF6N0thRklyNF9WRVEyR0tPX3diQXJfbjZ5Y3F1eTRDa01hQUFQamkzcjA0VXlCVWkwaDByYXZvY3laWQ?oc=5>

### Advanced Micro Devices, Inc. (AMD) Stock Forecasts
- Summary: Presents future projections for AMD stock performance.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPeHF1RzFLRGJobS1nY1FKTkhsTlkzYVA3QWY2VldDc3pZdXRhcXJVRjBLUlZwMl90Yk05WEFxa2RldFA5QnJFUGExUURkaml1Z1BOMnl0anoydE5GYU1sSDlvSjhWOV94eFFLY0pjX25zVHdCUEF5SFBoZWtTbnpzcUt3RWVEa0hsOV9lUWhsRTk?oc=5>

### Is AMD Stock’s Slide A Bargain Or A Warning?
- Summary: Analyzes whether AMD's recent slide represents a buying opportunity or a warning sign.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQSTZPTlVvOEdqSmk5N050eXJwc2xzcks1TkdVX1hjc19adFNneUxzcmM3d0FRQTNBV1RjcFpTVzlobXc0VjFVZ2Utdm9WZXlGVmpLYVdNekc4cnc2clFxS2FMdm5tSkhrekl5VUp4ZkVuX1pSai1mZE81MmEwSDVITVhPbVNvWDN0eXpoVkpmQ3R0YWQzRHRXVVotMXZlRkdvNUdzVw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **89.52** | **10.05** | **61.08** | **44.70** | **693,406,269,440.00 USD** | **89.48** |
| NVDA | 14.05 | 11.74 | 12.62 | 103.20 | 3,135,729,303,552.00 USD | -29.74 |
| INTC | N/A | 2.56 | 16.04 | 20.90 | 294,185,238,528.00 USD | 37.34 |
| AVGO | 39.60 | 14.94 | 29.18 | 85.50 | 1,489,563,549,696.00 USD | -21.63 |

Peers fetched as_of: 2026-12-08; AMD reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNT1VYZEIzdEJiYUZ2eTNGZzJCc1ItUmlXM1lDNml1b0Q2ejFPeFc1by1UQVRjSUpucDZTdHZKc2FPQW9kYVlNTC10OVZSQ2wwM250dW9tdHpGdFFyWlN6TDVTbmJ4Z0ppWG5mOVJmZWJ1RE5ET05yd2hQdk1BODk0UDZJdTR5ZW9aakVyeVlEb3psYnVoWkgzcFVzbkxRUGNhZV9FbA?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxPbms0OGZvTjZFOTNqUm9sTFVCb1pWWjZJNUYwNGNqMmV0UzhQOUc0WUd1aUZxX3pTZWRqNWtJclp0cWg4SENZNkpsbUpYTUtHM2dyV19rZHFlclFkcUZjb1poUWtJZlptV3VTcnRUOUx5Mjg1cUZqc0I0M3Q4QlkxZg?oc=5
- https://news.google.com/rss/articles/CBMijwJBVV95cUxQSmFfVnJTT0hveTlVYlZsVzlGdnBMVG1MdzVwM2U3aDdHbnNRcjU1elFBdDdTZC1GajBmclA3aGxxWi04aHRlTGNVekFxZTNnbFowXzN5U3h6Y242NmFJeUZxUE9sU0NzV1Y1R2hveEsxbGZlY0V3V1l3NkxtUWtQSC1hMVpsd0pVYXFIb2x5ckxtWnY2aWFLTUl4ZmpIeXJocDAtT095OHJqWXB2bWh6amdkSGZ2X1hDOS1MWGhEQXB3b0RSRmZMaHItbTVrYmNVRDVVY2pZblB0YWMyb0s2QUY2TGdkT1Z6TW5EMGdoYXdjV1BUajdPSmNEYk5zUndzRDJoek8yRDZyNDBNUm5n?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTE00TnFLRlh4ZnY5c2o2VFBiNzgyeFRSMmk2ckNENUgwdzA2YnN4RWlpTC1aS0UycFF1X2JmYXJsc245MjVnSTA2VFVSQ2RHdnc3MW9uUFY1NkxaSjk2MEE1WF9nbWlmbGxKV3A4RTdhV0JhMkY5clNIcdIBfkFVX3lxTE53UG5VUnktMjB4dDhuaUQ3VUozMXRpVFNOcl9Ram9ZNDRNUkJyN3p0Y3hDNmwxU0duSEZxVmZtYnVpQ184ejhBMTc0UkFYTThnUXB6NEhBb2owaWk5VG12RTN6TERLdkJTWC1mbmxzMmNHWG4wbjlSN0dyQ25qUQ?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOSExvMGpwV3F5QVpWR3JXNGdJUnJYdkE3Q2RrRkJuSnUyeG95OGE1Vm5tTnFGSU1lclBVX1RCS2dPRi10RnVOdEd1ZUY1ZTNLMXRwWTI2WUpPeWY5SlVYbjhXU2VZN3dLWGo3UkI5aGRwcG1aeEozbFBoN3QwQ1d6eFJQTkswZ0tDY1FPLVloNWNramF1VjBpSmxhSjV1X25lZWNqb3U5VWE2QnEtODRUaTNUQ1Qxdw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQQlNTNzFtSDhpRUpwdkh2Q05kX3Z5Wm43OWpzRXZ0X21Nbm9sNnF0UUxPc1NxU21FZGlwZkl6UXlYUTRiZzlnQ09Ud2VBckZ1aDRpZDVGN3N4ZTFBczVsSHhjVmU2UlpVeDVrLWlKVmJwRTdhQU9Dam5haTRicDR0aTZPQTRFWDZBWEItc3F0OXNnMl9GZEJ0cVIyb3EtdzNLX2RaS0dzUFpiUWZON3l4LWtUbGQ?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxQdFhtVmpiMGpIUlRKOU1MNzhfUk5nU3VDU0UteXBMQnhKZjhXMC1Hd0w4T1BTajNrZTVqTWROeWl0SnhicWVLNkF6N0thRklyNF9WRVEyR0tPX3diQXJfbjZ5Y3F1eTRDa01hQUFQamkzcjA0VXlCVWkwaDByYXZvY3laWQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPejR0dTlQQUpBcGpZZDNJb1ozU1B3MUtZNkJoLUFNRWxkQVhNQlJBTU1ua0cwWGkxbFc4TWxjd3ZObFJDODRvRVNRVFFmRU4wWFRhd09sVnJkeksyemw0SzZIYzM5aTdLNGEzM1lVbkUxU2RkTzRrQno4eXpJclU5WUY2Uno0RlZHVzhjQllwU3hQc0Z5TTZnNmJRSks4UQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPeHF1RzFLRGJobS1nY1FKTkhsTlkzYVA3QWY2VldDc3pZdXRhcXJVRjBLUlZwMl90Yk05WEFxa2RldFA5QnJFUGExUURkaml1Z1BOMnl0anoydE5GYU1sSDlvSjhWOV94eFFLY0pjX25zVHdCUEF5SFBoZWtTbnpzcUt3RWVEa0hsOV9lUWhsRTk?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQSTZPTlVvOEdqSmk5N050eXJwc2xzcks1TkdVX1hjc19adFNneUxzcmM3d0FRQTNBV1RjcFpTVzlobXc0VjFVZ2Utdm9WZXlGVmpLYVdNekc4cnc2clFxS2FMdm5tSkhrekl5VUp4ZkVuX1pSai1mZE81MmEwSDVITVhPbVNvWDN0eXpoVkpmQ3R0YWQzRHRXVVotMXZlRkdvNUdzVw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
