# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:54:44.076661+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 10, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 10 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 249.8900 |
| Return 1D (%) | -2.9742 |
| Return 1W (%) | -3.4354 |
| Return 1M (%) | -7.7454 |
| Return YTD (%) | 8.2618 |
| Return 1Y (%) | 7.8134 |
| Annualized volatility (%) | 34.9029 |
| Beta vs SPY | 1.2464 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.3871 |
| Downside deviation (rf=0, %) | 21.6852 |
| Sortino (rf=0) | 0.6230 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5500 |
| Tracking error vs SPY (%) | 29.3965 |
| P/E (trailing) | 19.88 |
| P/B | 4.40 |
| EV/EBITDA | 15.74 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 22.86 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.29 |
| MA50 | 256.4082 |
| Close vs MA50 (%) | -2.5421 |
| MA200 | 248.4080 |
| Close vs MA200 (%) | 0.5966 |
| RSI (14, Wilder) | 44.5495 |
| MACD (12,26) | -0.4484 |
| MACD signal (9) | 0.0599 |
| MACD histogram | -0.5083 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 249.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.9742 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.4354 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.7454 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 8.2618 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.8134 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9029 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.6852 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6230 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5500 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.3965 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2464 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3871 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 22.8599 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2854 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 19.8799 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.5495 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5083 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.5421 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.5966 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Pops: What's Going On?
- Summary: Amazon Stock Pops: What's Going On?
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNamtKT1N4Yk8wMkJXVGw2M29hQ1FjTmNxMDNkSExhay1IaFZfMkFCaVV5UE5RSzJ2NFhUcVdLZzRsUDEwVUE0b2x5T2NiMEtRNHYteHBITWJRa3NPQ1AxblRoaWRnS0w4Zm9JTlNXcXNobF81em1LemNUYTM2TFhpTWdhVzdGSlBYNEo4M1gxREVJRjAyWWlBMm9zdw?oc=5>

### Amazon: Trainium Now Has Two Marquee Customers (NASDAQ:AMZN)
- Summary: Amazon announces two major customers for its Trainium AI chip, boosting its AI infrastructure portfolio.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOYXd4MDByRWlZNUdtSTNSdTAtZ29vSFJUbVpUUFUyR0hydWpMRGZZbTNwdEhTRmRqN2k5VHg2dW9nbElZbFNrLVladUpDVmF6UkdjUEpoWlBPX3A2X2NSX0N1dVRJbUJrTXBIRjI1akx1dzU3MndRR1dBZk9NRTJ2ZkZkOWxxRW1hbXFsaUN0WQ?oc=5>

### TD Cowen Names AMZN Stock Its Top 2027 Mega-Cap Internet Pick — Here’s What The Analyst Expects
- Summary: TD Cowen ranks Amazon as its top 2027 mega-cap internet pick, highlighting strong growth prospects and robust earnings outlook.
- Date: 2026-12-07 | Impact: high | Horizon: long | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5>

### Amazon (AMZN) Stock May Be A Bargain After $13B AI Notes Sale
- Summary: Amazon’s stock appears undervalued following a $13B AI notes sale, suggesting potential upside for investors.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5>

### Amazon seeing 'healthy' demand for cloud, AI; agent adoption still early: Susquehanna (AMZN:NASDAQ)
- Summary: Strong demand for AWS and AI services indicates growth prospects, though agent adoption remains nascent.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNeTBlMmtMOW5DNUNTWEVxUzZXZ0RMZjhUWTJnU3FIR0p4TmNtaVlkM0pEQjdHQ0JPWFVNRXBmeV81SXZhZHN2RlQxSEZ0VmEtU2JUZUhYQVcyQmI1NHJNZTV1TlduaW96LWhmemZkQUFjSkFGNXYwRmxaTDVFVWtVOEVTcU9lNWtvQjQzenVjeS10LTBFb2E2UW5nWTE4bV9QRjY4SGpjUllCVHVlMzBLcGptcG5pTnlLVnc?oc=5>

## HEADWINDS

### Amazon Stock Is Down 9% From Its High. Here's the Price at Which I'd Buy.
- Summary: Amazon Stock Is Down 9% From Its High. Here's the Price at Which I'd Buy.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxOWDBxQmg4ckMtTXBPbnhQQlVIWXlOaHZGQzdUYTIweU1oOEZhek5GSGZ0M3FNejNqMENMc2RwYTA0dHU0LWdjRGZWdWFleUd5b01JV1Y5d0YzN3NNZzdVZjhLa3ZZWlBrQ0wwV2RBQ2k4eGVHU3Q1dS1PNy1COGhucjduUnZVT2FQMi1QbndlRFJ3VTA?oc=5>

## CATALYSTS

### Amazon plans to launch portable AI gadgets in 2027
- Summary: Amazon plans to launch portable AI gadgets in 2027
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPZmhwUXlSMldpdzV4V1MwQmJCNm1PQnNrSUNoVUpiVGZIMHJhLU1IS3U2d1gwUV9KVkZaNTJmaVNRS0hpb2xCMjI0eUE0RlZIblVKQ0pzMkxCOVdsMXRWemZWcjhjc3g1MWl3X0FrZnRIcUdwTkhzcTEtLWd4TlNub2ZPZTdfZHJabFVBLUI5bVFrSjhhejFXXzEyZk4zcXg2ZlJCSnRjaUloNzl6Wk1v?oc=5>

### Amazon.com (AMZN), What Is Behind The Fresh Attention?
- Summary: Analysis explores recent market focus on Amazon, highlighting potential growth drivers.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5>

### How to Play AMZN Stock as Amazon Rolls Out Project C2
- Summary: Amazon launches Project C2, a new AI initiative, potentially boosting future revenue streams.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNd1NldHF1UmhkdVlDSUNYaEdvbEwydnBHWEdjRjJaekxIVWxzZndwMHFOQy0tcW1GOFJCMGw4cE5SQzVWLUVneEI1SzVlaWJuUGhTMmVHbDlrbWxOWHlIaW00d3ZDdFNVR1BucUJKVXFnekZJMEx3UEtsRkdQNE8yWDRmR2g4eDc1cDFiTE1VUlRadms3MnZzRw?oc=5>

### Why Amazon Was Named Top Pick For 2027 Amid AI Debate
- Summary: Analyst ranks Amazon as 2027 top pick, citing AI strategy and market position.
- Date: 2026-12-08 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5>

### Amazon Keeps Making Progress With Trainium (NASDAQ:AMZN)
- Summary: Amazon continues development of Trainium, its custom AI chip, enhancing machine learning capabilities.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNaU1aODlVcWRodzdBSmp0ZlNiMEFfQUlLZ0JXSGdwZFVESVczbXBHV0ZVaXBNWXAxOHhIMXRFOXJNX2xSYXFFSHdqYkJOM0VUbjlqRmlVc0dRWUVGakN3MG5vZDFESEVRWHFvN2RNR04wR0tmRVJPUE9id2JKbFpzN1NQZmtiNFI4eW4w?oc=5>

### Amazon: AWS re:Invent Catalysts For Sale At 20x P/E Only (NASDAQ:AMZN)
- Summary: AWS re:Invent presents sale opportunities at attractive multiples, signaling potential value creation.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQODhMc0duc0ZSbUhiQ2FQUUxHR3RhRy1wbWZQRGtZNzhwc24wVXdBcWVXOTF1cGtWeWxfOG1vZUx4VVphYWpzYjNXWWxhdEJyM05obVhUVDVmVTY0X0hFYXZjZHloTkpWNnk4WXo1djg5UlpydjhCR1pSejg4bmRHUDFuN3ZrM2JaRDZzYXlJdEJrNThudVVIV1B3?oc=5>

### Amazon plans multiple AI-powered devices to take Alexa beyond the home (AMZN:NASDAQ)
- Summary: New Alexa devices aim to expand into non‑home markets, boosting product portfolio.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQTWhGeWQ4TENWSUFqdEZBMGxwTzlIdVFSSG5uSjhRYXFoaENGTkJnQWxMTzNvSnZkR3VHQUhOTWlob2c4UGdjUV95Ny1rUUxKb1NLSGNJelFvbWh6dk92ejBESnBfZ1dxTkhRdm9uVm9JSGlhendaVnJiNmZ4Y2VheGkyUEFDeWFlR0FkWTRHLU9razdYakNya0laMVpFdGJSQjhBaGVqQ244dG9R?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **19.88** | **4.40** | **15.74** | **12.10** | **2,702,095,155,200.00 USD** | **7.81** |
| WMT | 45.15 | 10.08 | 23.17 | 5.20 | 986,799,800,320.00 USD | 11.03 |
| MSFT | 23.05 | 6.97 | 16.28 | 18.80 | 3,279,407,546,368.00 USD | -6.96 |
| GOOGL | 14.36 | 5.07 | 17.50 | 24.70 | 3,343,722,217,472.00 USD | -14.83 |

Peers fetched as_of: 2026-12-10; AMZN reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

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
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxNamtKT1N4Yk8wMkJXVGw2M29hQ1FjTmNxMDNkSExhay1IaFZfMkFCaVV5UE5RSzJ2NFhUcVdLZzRsUDEwVUE0b2x5T2NiMEtRNHYteHBITWJRa3NPQ1AxblRoaWRnS0w4Zm9JTlNXcXNobF81em1LemNUYTM2TFhpTWdhVzdGSlBYNEo4M1gxREVJRjAyWWlBMm9zdw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQWG4xZkk2eG9EbGlTNGNZc3hsOXNSMTg3MnRWMlVNeHBDMGRTWW9hMWdER2lhQVZCU2NsRHdmZ0lMdkNJV3VwQktFaGFQMFQyUEZaR0ZBbGhyNFd1LTc1ZkNqeFlUWmo0SzZmT3RrdnNzak4xajVFR0RtaVE4dnFNZlM2M0swMmtZb1BOVExka0hrV21YbVVn?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOYXd4MDByRWlZNUdtSTNSdTAtZ29vSFJUbVpUUFUyR0hydWpMRGZZbTNwdEhTRmRqN2k5VHg2dW9nbElZbFNrLVladUpDVmF6UkdjUEpoWlBPX3A2X2NSX0N1dVRJbUJrTXBIRjI1akx1dzU3MndRR1dBZk9NRTJ2ZkZkOWxxRW1hbXFsaUN0WQ?oc=5
- https://news.google.com/rss/articles/CBMi6gFBVV95cUxQbUt0RGUyTUhHRGFKOGpaLWRYdnRYYlI5dTdzYU51UWJOcExLeWhmWHdGcXZsOEdlTklPS0FNdlJlczFQTHFUZ1RSaHZCZFdjN1FhOWlTdGpKeXk4N0ZYZE9pRVM4VU5XRUFLWTQ5dm5mOGZ5cVRJd3pLaFJ0c2hQOGNiNlFPNXZfR2JwVG9MT2VtU1dYaTBMalpCbDZEVDg4eW9jV1dWVm1EdDZnemtvczEwUTRfMEt1RWMyelN1T1BBMC1NdVF0N214X0YzTmgxanNfbzhCV1pGOHRPeWszcHh1UlYxdWNEeHc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNeTBlMmtMOW5DNUNTWEVxUzZXZ0RMZjhUWTJnU3FIR0p4TmNtaVlkM0pEQjdHQ0JPWFVNRXBmeV81SXZhZHN2RlQxSEZ0VmEtU2JUZUhYQVcyQmI1NHJNZTV1TlduaW96LWhmemZkQUFjSkFGNXYwRmxaTDVFVWtVOEVTcU9lNWtvQjQzenVjeS10LTBFb2E2UW5nWTE4bV9QRjY4SGpjUllCVHVlMzBLcGptcG5pTnlLVnc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxOWDBxQmg4ckMtTXBPbnhQQlVIWXlOaHZGQzdUYTIweU1oOEZhek5GSGZ0M3FNejNqMENMc2RwYTA0dHU0LWdjRGZWdWFleUd5b01JV1Y5d0YzN3NNZzdVZjhLa3ZZWlBrQ0wwV2RBQ2k4eGVHU3Q1dS1PNy1COGhucjduUnZVT2FQMi1QbndlRFJ3VTA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPZmhwUXlSMldpdzV4V1MwQmJCNm1PQnNrSUNoVUpiVGZIMHJhLU1IS3U2d1gwUV9KVkZaNTJmaVNRS0hpb2xCMjI0eUE0RlZIblVKQ0pzMkxCOVdsMXRWemZWcjhjc3g1MWl3X0FrZnRIcUdwTkhzcTEtLWd4TlNub2ZPZTdfZHJabFVBLUI5bVFrSjhhejFXXzEyZk4zcXg2ZlJCSnRjaUloNzl6Wk1v?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNZnZlSnBVbXRtRHF0dDdmNWxCS1RCOHNnLTBKMXZCWXI5M3VCSVBSajk5S0ZOWjJqVTZ2TEkyV0FueGJGc2RIVkY2bUtKMy1jY0t1VlpyYTFXUEJoMHdSQk9GUU5NN1N5RjRJTU9OVFpleS1tMV9qVF94QlJGWkkxS1hGQks0VE5hbFZ5LXlFZi00WE0wMEhQYg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNd1NldHF1UmhkdVlDSUNYaEdvbEwydnBHWEdjRjJaekxIVWxzZndwMHFOQy0tcW1GOFJCMGw4cE5SQzVWLUVneEI1SzVlaWJuUGhTMmVHbDlrbWxOWHlIaW00d3ZDdFNVR1BucUJKVXFnekZJMEx3UEtsRkdQNE8yWDRmR2g4eDc1cDFiTE1VUlRadms3MnZzRw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxNVXFneVRYRnhHekFnMmJqWlhSOVAxaUFlVzBNUG55a1RUOTF1Wkl0V1hKWWlsZDZKZWw5TnUtYnE2YTdCRlo2X0s4ZjVKRlNQVmE1N3FHb3F3Qks1RFRJLXRrWVFGLURMcm4yNUFTT3FFNHY5eXJBTlZTU3VaZkVoVlFGa3k?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNaU1aODlVcWRodzdBSmp0ZlNiMEFfQUlLZ0JXSGdwZFVESVczbXBHV0ZVaXBNWXAxOHhIMXRFOXJNX2xSYXFFSHdqYkJOM0VUbjlqRmlVc0dRWUVGakN3MG5vZDFESEVRWHFvN2RNR04wR0tmRVJPUE9id2JKbFpzN1NQZmtiNFI4eW4w?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQODhMc0duc0ZSbUhiQ2FQUUxHR3RhRy1wbWZQRGtZNzhwc24wVXdBcWVXOTF1cGtWeWxfOG1vZUx4VVphYWpzYjNXWWxhdEJyM05obVhUVDVmVTY0X0hFYXZjZHloTkpWNnk4WXo1djg5UlpydjhCR1pSejg4bmRHUDFuN3ZrM2JaRDZzYXlJdEJrNThudVVIV1B3?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQTWhGeWQ4TENWSUFqdEZBMGxwTzlIdVFSSG5uSjhRYXFoaENGTkJnQWxMTzNvSnZkR3VHQUhOTWlob2c4UGdjUV95Ny1rUUxKb1NLSGNJelFvbWh6dk92ejBESnBfZ1dxTkhRdm9uVm9JSGlhendaVnJiNmZ4Y2VheGkyUEFDeWFlR0FkWTRHLU9razdYakNya0laMVpFdGJSQjhBaGVqQ244dG9R?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
