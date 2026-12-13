# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:34:36.682943+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 7, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 13 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 13.64%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 252.3900 |
| Return 1D (%) | 1.0004 |
| Return 1W (%) | -0.8369 |
| Return 1M (%) | -5.1771 |
| Return YTD (%) | 9.3449 |
| Return 1Y (%) | 9.6014 |
| Annualized volatility (%) | 34.9086 |
| Beta vs SPY | 1.2479 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.4344 |
| Downside deviation (rf=0, %) | 21.6755 |
| Sortino (rf=0) | 0.6996 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5506 |
| Tracking error vs SPY (%) | 29.3906 |
| P/E (trailing) | 20.08 |
| P/B | 4.45 |
| EV/EBITDA | 15.89 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.09 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.27 |
| MA50 | 256.4914 |
| Close vs MA50 (%) | -1.5990 |
| MA200 | 248.6304 |
| Close vs MA200 (%) | 1.5121 |
| RSI (14, Wilder) | 46.6826 |
| MACD (12,26) | -0.7235 |
| MACD signal (9) | -0.0968 |
| MACD histogram | -0.6267 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 252.3900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0004 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.8369 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.1771 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 9.3449 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 9.6014 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9086 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.6755 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6996 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5506 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.3906 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2479 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4344 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.0886 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2726 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.0788 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.6826 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.6267 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.5990 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 1.5121 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Pops: What's Going On?
- Summary: Amazon Stock Pops: What's Going On?
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNamtKT1N4Yk8wMkJXVGw2M29hQ1FjTmNxMDNkSExhay1IaFZfMkFCaVV5UE5RSzJ2NFhUcVdLZzRsUDEwVUE0b2x5T2NiMEtRNHYteHBITWJRa3NPQ1AxblRoaWRnS0w4Zm9JTlNXcXNobF81em1LemNUYTM2TFhpTWdhVzdGSlBYNEo4M1gxREVJRjAyWWlBMm9zdw?oc=5>

### Amazon Stock (AMZN) Rises 1.6% After Stifel Starts Coverage (Dec 8)
- Summary: Amazon Stock (AMZN) Rises 1.6% After Stifel Starts Coverage (Dec 8)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTFBaSVVPVm5VcXRrd1YyU2U3RXJ3eUZ1eEFrYnVETHU0ejY0T0dIa3V5VjluTHRXbG14eVZKc3g1NVJEclRxYmZxTVpiaDg1LVkwNVJVZG5nUTZselAyMGRWLWo5bk1XbldMUkpyUEJYZGl4UE9rZFMwYmVjdFpOMW8?oc=5>

### What's Going On With Amazon Stock Thursday?
- Summary: Discussion of Amazon's current stock performance and market sentiment.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPRm9kRlRHbVNLTDhtZ1hsRl9CUlJ2X0xuVmpmQUZxSXkzWWtEWmxoUjRYZE1QU0ZIc1EtNDJkNUNGWmNmcnNzSVVBMERuMGdveXFFLVJVdDlwYTVnbEUtamsybm5BNFl1QkdWTThnd1lrRWUzeU9MSk1IaUhUQzJEU3VpVU1KVlJTT1NDdEVXUm84SlNVZ1E4Sktab3c?oc=5>

## HEADWINDS

### Amazon Stock Is Down 9% From Its High. Here's the Price at Which I'd Buy.
- Summary: Amazon Stock Is Down 9% From Its High. Here's the Price at Which I'd Buy.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOWDBxQmg4ckMtTXBPbnhQQlVIWXlOaHZGQzdUYTIweU1oOEZhek5GSGZ0M3FNejNqMENMc2RwYTA0dHU0LWdjRGZWdWFleUd5b01JV1Y5d0YzN3NNZzdVZjhLa3ZZWlBrQ0wwV2RBQ2k4eGVHU3Q1dS1PNy1COGhucjduUnZVT2FQMi1QbndlRFJ3VTA?oc=5>

## CATALYSTS

### Amazon.com (AMZN), What Is Behind The Fresh Attention?
- Summary: Analysis explores recent market focus on Amazon, highlighting potential growth drivers.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5>

### Why Amazon Was Named Top Pick For 2027 Amid AI Debate
- Summary: Analyst ranks Amazon as 2027 top pick, citing AI strategy and market position.
- Date: 2026-12-08 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5>

### Bezos’ Amazon Leo vs. Musk’s Starlink: Amazon Just Booked 120 Rocket Launches to Catch Up. Why Investors Are Still Underrating AMZN Stock’s Space Business.
- Summary: Amazon’s new Leo launch program aims to compete with Starlink, signaling growth in its space business.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAJBVV95cUxPRHNfSUdITklZMGpGbEpIc3ZBYmVtQU44aFlwTFdNUm1fdFB5MDlaOHNROUF5ckNvd1dsWDF2WnhIaVFMNmQ2Nm5uRjNDUUFQRmlWOW41X2I2Q0tXZEMyc1dNaW5Mb0hyejlwVXF3T1ltVjRmeWRNVGNtSi1iUEM5alN6anFuTVlhWlJsd3JLZjNGWjdjeUpIaXE5Zk84WFFOSjEwcUtKYjJ1ZEEySjltbG4tZDBNdTVCLTNtUG5vd1VxR21ERTIzYWNmSGpnUElyUUpqX3o4TjYzUFEwR1oxWDlNMGF0R1k5OGlWQV9RbmN0ZVhvalRhajRtYWRvcUFCQWpRVkRSd0RHckdxc3ZpcmdPY2NDR3hiSTZONQ?oc=5>

### Amazon Paid $3.5B for One Medical; in AMZN Stock, $9.22B Now
- Summary: Amazon's acquisition of One Medical for $3.5B, valuing the deal at $9.22B in AMZN shares.
- Date: 2026-12-12 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxORDQ5N0w4dW43X1RQOGZLekJIbEtaUms5SFdwVDRvWnNhVmk3MHJOaGJuWEk0MDZUUHVNb0hRdlBkWFpJeTNsTUdGTnc3MFpab3h6eW9nRTlmcVQtSGpNMHBYX2J2bzhvRVBGMUc1SlNVaU81NGphNTZIcHFBdzhDYy1VNmtUdTRpRlhVYg?oc=5>

### Amazon plans multiple AI-powered devices to take Alexa beyond the home (AMZN:NASDAQ)
- Summary: Amazon announces new AI devices expanding Alexa beyond home use, signaling product innovation and potential market growth.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQTWhGeWQ4TENWSUFqdEZBMGxwTzlIdVFSSG5uSjhRYXFoaENGTkJnQWxMTzNvSnZkR3VHQUhOTWlob2c4UGdjUV95Ny1rUUxKb1NLSGNJelFvbWh6dk92ejBESnBfZ1dxTkhRdm9uVm9JSGlhendaVnJiNmZ4Y2VheGkyUEFDeWFlR0FkWTRHLU9razdYakNya0laMVpFdGJSQjhBaGVqQ244dG9R?oc=5>

### Should Same Day Grocery Expansion Require Action From Amazon (AMZN) Investors?
- Summary: Amazon's same-day grocery expansion could influence investor decisions, potentially boosting demand and operational efficiency.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPMFNWd3hhS2x0SDV2RkhoVnphNEVQUEUxQU1kTVI2SmFFU3BRZ0I3azBhc0xXTVc5UHFBS2QwTHA1YThoUjhybURpaE1IcW05UmE0MWd2eFBfWjRXb1RaTEhLYnJoZURXN3VEOVE1OG1YdV9ocHJsS0NtZG5lNnJKWjhPbk5ZY2Q5LV9rYzV0bTJtcU4zaE5pNkRNX2tTZ0Vz?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **20.08** | **4.45** | **15.89** | **12.10** | **2,729,127,968,768.00 USD** | **9.60** |
| WMT | 47.21 | 9.82 | 23.09 | 5.20 | 983,236,411,392.00 USD | 8.61 |
| MSFT | 22.96 | 6.94 | 16.22 | 18.80 | 3,266,857,140,224.00 USD | -8.26 |
| GOOGL | 14.19 | 5.01 | 17.30 | 24.70 | 3,305,241,837,568.00 USD | -13.71 |

Peers fetched as_of: 2026-12-12; AMZN reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-12

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxNamtKT1N4Yk8wMkJXVGw2M29hQ1FjTmNxMDNkSExhay1IaFZfMkFCaVV5UE5RSzJ2NFhUcVdLZzRsUDEwVUE0b2x5T2NiMEtRNHYteHBITWJRa3NPQ1AxblRoaWRnS0w4Zm9JTlNXcXNobF81em1LemNUYTM2TFhpTWdhVzdGSlBYNEo4M1gxREVJRjAyWWlBMm9zdw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTFBaSVVPVm5VcXRrd1YyU2U3RXJ3eUZ1eEFrYnVETHU0ejY0T0dIa3V5VjluTHRXbG14eVZKc3g1NVJEclRxYmZxTVpiaDg1LVkwNVJVZG5nUTZselAyMGRWLWo5bk1XbldMUkpyUEJYZGl4UE9rZFMwYmVjdFpOMW8?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPRm9kRlRHbVNLTDhtZ1hsRl9CUlJ2X0xuVmpmQUZxSXkzWWtEWmxoUjRYZE1QU0ZIc1EtNDJkNUNGWmNmcnNzSVVBMERuMGdveXFFLVJVdDlwYTVnbEUtamsybm5BNFl1QkdWTThnd1lrRWUzeU9MSk1IaUhUQzJEU3VpVU1KVlJTT1NDdEVXUm84SlNVZ1E4Sktab3c?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOWGZ3dFAzVWNlVm40VXdCbGFyMTlpZ0hEeHh2ZTZhNkVLcGh5RVZoMjd1ZDRrcVA5b3YtT3VCMnJOZkJ0eW5OLV9acEs5aElEQUttQmpmZmxlanVDWEVTTDNGeDB1S1dVQW80VXNIQ2psNEo4alFEUVZXRmpRY3Q1RlRSQlM4MFlmdDQzZFQ2YTFNLU1zbEhSck9pX0N2TERUd0xB?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOWDBxQmg4ckMtTXBPbnhQQlVIWXlOaHZGQzdUYTIweU1oOEZhek5GSGZ0M3FNejNqMENMc2RwYTA0dHU0LWdjRGZWdWFleUd5b01JV1Y5d0YzN3NNZzdVZjhLa3ZZWlBrQ0wwV2RBQ2k4eGVHU3Q1dS1PNy1COGhucjduUnZVT2FQMi1QbndlRFJ3VTA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5
- https://news.google.com/rss/articles/CBMinAJBVV95cUxPRHNfSUdITklZMGpGbEpIc3ZBYmVtQU44aFlwTFdNUm1fdFB5MDlaOHNROUF5ckNvd1dsWDF2WnhIaVFMNmQ2Nm5uRjNDUUFQRmlWOW41X2I2Q0tXZEMyc1dNaW5Mb0hyejlwVXF3T1ltVjRmeWRNVGNtSi1iUEM5alN6anFuTVlhWlJsd3JLZjNGWjdjeUpIaXE5Zk84WFFOSjEwcUtKYjJ1ZEEySjltbG4tZDBNdTVCLTNtUG5vd1VxR21ERTIzYWNmSGpnUElyUUpqX3o4TjYzUFEwR1oxWDlNMGF0R1k5OGlWQV9RbmN0ZVhvalRhajRtYWRvcUFCQWpRVkRSd0RHckdxc3ZpcmdPY2NDR3hiSTZONQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxORDQ5N0w4dW43X1RQOGZLekJIbEtaUms5SFdwVDRvWnNhVmk3MHJOaGJuWEk0MDZUUHVNb0hRdlBkWFpJeTNsTUdGTnc3MFpab3h6eW9nRTlmcVQtSGpNMHBYX2J2bzhvRVBGMUc1SlNVaU81NGphNTZIcHFBdzhDYy1VNmtUdTRpRlhVYg?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQTWhGeWQ4TENWSUFqdEZBMGxwTzlIdVFSSG5uSjhRYXFoaENGTkJnQWxMTzNvSnZkR3VHQUhOTWlob2c4UGdjUV95Ny1rUUxKb1NLSGNJelFvbWh6dk92ejBESnBfZ1dxTkhRdm9uVm9JSGlhendaVnJiNmZ4Y2VheGkyUEFDeWFlR0FkWTRHLU9razdYakNya0laMVpFdGJSQjhBaGVqQ244dG9R?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPMFNWd3hhS2x0SDV2RkhoVnphNEVQUEUxQU1kTVI2SmFFU3BRZ0I3azBhc0xXTVc5UHFBS2QwTHA1YThoUjhybURpaE1IcW05UmE0MWd2eFBfWjRXb1RaTEhLYnJoZURXN3VEOVE1OG1YdV9ocHJsS0NtZG5lNnJKWjhPbk5ZY2Q5LV9rYzV0bTJtcU4zaE5pNkRNX2tTZ0Vz?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
