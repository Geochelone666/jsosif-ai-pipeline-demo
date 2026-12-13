# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:39:02.796502+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 1, 'ai': 8, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/GIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **7**; {'directional_claim_without_event_type': 4, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 6 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 41.67%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 31.5400 |
| Return 1D (%) | -1.1595 |
| Return 1W (%) | -5.8788 |
| Return 1M (%) | -7.8047 |
| Return YTD (%) | -27.4924 |
| Return 1Y (%) | -27.0690 |
| Annualized volatility (%) | 31.6093 |
| Beta vs SPY | -0.4190 |
| Max drawdown (%) | -33.2524 |
| Sharpe (rf=0) | -0.8453 |
| Downside deviation (rf=0, %) | 22.1797 |
| Sortino (rf=0) | -1.2046 |
| Historical VaR 95% (1D, %) | 3.0349 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.2041 |
| Tracking error vs SPY (%) | 37.8827 |
| P/E (trailing) | N/A |
| P/B | 2.26 |
| EV/EBITDA | 8.80 |
| Revenue growth (%) | -2.80 |
| Forward P/E (estimate) | 10.11 |
| Gross margin (%) | 33.73 |
| Operating margin (%) | 15.62 |
| Return on equity (%) | -10.49 |
| Free cash flow yield (%) | 7.72 |
| MA50 | 33.6506 |
| Close vs MA50 (%) | -6.2720 |
| MA200 | 34.9268 |
| Close vs MA200 (%) | -9.6969 |
| RSI (14, Wilder) | 34.2901 |
| MACD (12,26) | -0.6185 |
| MACD signal (9) | -0.2457 |
| MACD histogram | -0.3729 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 31.5400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1595 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.8788 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.8047 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -27.4924 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -27.0690 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6093 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.1797 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.2046 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0349 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.2041 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.8827 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.4190 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -33.2524 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.8453 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.1053 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 33.7280 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.6240 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -10.4950 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.7242 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 34.2901 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3729 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.2720 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -9.6969 -> Clearly below the moving-average trend level.

## TAILWINDS

### Analysts Offer Insights on Consumer Goods Companies: General Mills (GIS), Procter & Gamble (PG) and Dollarama (OtherDLMAF)
- Summary: Analysts discuss General Mills alongside peers.
- Date: 2026-12-12 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipAJBVV95cUxPbEluYjR6elhFQW5IX0xiaTNOMHZmbHBDTFRjYkdiTlhiNGpibmZzV3BuLWhpcktpTmwwWm9tcEROM3FKdzZxa0dybkZNT3lnR2RrbU05VFE3My1WOE43YkJ2UExHbHYzYUxIanRId1ZkN1BFZE4ydHNVWTh0MGRtMk5wd0NQeGFoT2RSZzhSS0pOQ2NiemZCcmRWNWVabzRZUkI5Wlhvd2ZPaXBmQmxLTWZBYXBGZVJwMnRXTnktWlEtb0JjWVpxcG5wdWdUWDFhUFg3QzdldTVOMDZKSWhaZkdhN3NPakJTY1VrZmNvOFJJUERBTmtLYnFkMENJYjU1YThwdk1zT3M3SVRKOWlhMDRjOWFJSjlFelhaMkJ6N2JVZ0Nr?oc=5>

### Better Dividend Stock: General Mills vs. Amdocs
- Summary: Comparison of dividend yields between General Mills and Amdocs.
- Date: 2026-12-12 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE52azUyMmdIRXgxUXFwUlozM3lPTG16aHFFUWh5ZXNVRDZKNlFDRDVXRDRhSW1kYWpVNExiUlItQXNiS18yR3Yya19WTkQ4UHQyV0duVEFxUzExY3lTMFRTU0ZpWU9IM3FOdmF2Q0U2SnJXLW5ocHFnLTViQQ?oc=5>

### General Mills vs. Chevron: Which Dividend Stock Pays You More in 10 Years?
- Summary: Long‑term dividend comparison between General Mills and Chevron.
- Date: 2026-12-12 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNY1gzbXp2QU1FNEV4dmowUW9pX0Z4RktwMlVHVVEzMXJfRXgwQm9pUXg0aG9jVk1WUWJGUXlYc1h5VEtZeTF0eE4yaGdxajJyQUVIRTY3RC1ILVg4R0ZRZW5MSHJvWERGVGRaN0tJeEtxUTdMUTlZc01vdHF5Ql9MdHVMaDUtQUZGZldRODdiTUdyRFBTNFBJVHhfVkJpdw?oc=5>

## HEADWINDS

### Has General Mills (GIS) Fallen Into A Discount After Its 44% Drop?
- Summary: A 44% share decline raises concerns about a discount to fair value.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxON0JLMUEwNElTeU9CTkNqWDVRSGtfTTVOTFdabFBNRDFEMVFsZVF4WjJ2cWVua3ZwYzJKSmMybUhoR09HWWdZSS0zcHRWdzBGSmpBQ0poRi12UkhkenNlTzJXc012X1JtUldQTHBoNDI1UThEdW9wdTQ1RmlnVmRNcERKRkZTVlY2dUpTdW9HREVHVFBwWHoyM3ZhLXh3cWc?oc=5>

### Is General Mills (GIS) Trading At A Discount After Its New Shake Launch?
- Summary: New shake launch may not lift shares, suggesting a discount persists.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxObnVWNURRbVVYTkVqa2lqQ1VjRFJ4dDdnV2wyRnpTdEZUSTlDR2JEWFV6Ti1ESzA0MzQ2MEc3WGUzWlFuUDVCdDFHbUNLSmRVTDRnMU9MTjIzMllKUk1Gc21QaTZqUklaZnhtOXBDRGtGOWdpUXJ2Z1NENTVJRXJVeXY5ODdNNUFDVFNpcXVMbTZDSlRrMGtnOUxRUklkbTQxX21MMmFxb2Etd01VNTVOVlA1MWpydjZsZGppOXFqNGtwU2d4WGRuX0tFcWo2T2hrZkYwOGpXTk5UZ9IB3wFBVV95cUxOYXRyU05mbElrTnVrZHVhVENEZWRudHplNFV6dFJpQ2wwRVZpbF9BVWVIakFvSV9rX0hnTmU0bmg1ZFRHQnlqSVhFcXJRTHY2VWx0d196V3F3WmM3U29UUjdkMXM1QnNFN0hVc254bkJhSWswNER4ZXBGLXNadXBEelBaREhCbUJhVjFHVXJKaVNjRGRJUWFVRVZNWDRoRGxmNGU3Q2VPbkx5TFlCVHpNZTU0Qzg4aWY4VE13X3Jzdkc4OEQtbXJqM2t0MDg5djFLSzFNNEpBaHZHUF9xYm9Z?oc=5>

### General Mills Stock: Is GIS Underperforming the Consumer Staples Sector?
- Summary: Questioning General Mills' performance relative to sector.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxNdVNFQmxoUEdHVHhKQS1VOFVZLTI4eS1ZTWttd205dDVNdC1LX3d4ekU0NzU4WnYtZjh3Q2ZCWm9lSWFtdzVRbHRZVWtleno2V2R2SkVsSkdDTHVTMzFyQUVpV2NIT0tYTGR4Ty13WVR3WHJrNC1TSkE1b3otQkRkal9vYjRuUHFlSXctemVBRC02MzJNalVxQkxZM0p6akU3M1FBSEpEdktBS0dFUzY4b0V5YWE?oc=5>

### General Mills (NYSE:GIS) Slips on the S&P 500 as Food Stocks Fade
- Summary: General Mills shares decline as food stocks weaken.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQWWVpVXlRQXB1WWdsWjRjdW1KLWVFc1RaQXhNVkUwVVNGLWhpY050dFdVRFlSTnVIQmRzbkRGUXRQLUlMX2ZRZ2x1U0tqa2pRT2x6UWYzOHBFTWpXeF9NMkhzU3dpNFl5TGdnZ3hFTGc3OWRFWDVTeW5Ta0JUNUxlTThiclc0Q09qT3hvc20xYXgtdzQwTVM3Nmowbw?oc=5>

## CATALYSTS

### General Mills (GIS) Unveils Harry Potter Inspired CheeriOwls Cereal
- Summary: General Mills (GIS) Unveils Harry Potter Inspired CheeriOwls Cereal
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQQ1AzdnQ5ODRMLW92dVVYUHlqTHhjUmMzN05oXzdmUjdYYzIxYnZwQl9fYmtBSENBajB5Q1FVaWs1Y2lfWDFSMHJ5OVJjeWtwNV96VGM4NEpoMkpRRkZaNnFLc2FvQlE1QTM2M3prbGt3LU0xUWMyNHl4c1RxdldMY0dYVkhFam9mOUFRUjdveTJldnhGd0xCdkpHR2M?oc=5>

### General Mills (GIS) Launches Harry Potter Cereal, Is It Still 13% Below Fair Value?
- Summary: New Harry Potter cereal launch could boost sales, but shares remain 13% below fair value.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPXzQxMEpPQWJYemM0UUVoNkt2cVN4bHJvbGVTelFCQ3hva3hmeHFiSTVTa0dMWFliU2FpemZhdjg0ejM5Q2gydTEtZ2J3WV9haEJfdkxVWmZRZm01dlZNMS1JQm5QVHdicExXTzdYdVFrY0Jjd1ZEMnFhcHRQUEhKbENTN1phZkgyQ29tekhaMzJiQlFtY1diVGl5aFJJQQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **2.26** | **8.80** | **-2.80** | **16,864,032,768.00 USD** | **-27.07** |
| KHC | N/A | 0.81 | 8.39 | -2.00 | 29,086,676,992.00 USD | 7.64 |
| CPB | 22.72 | 1.69 | 9.30 | -1.30 | 6,520,570,880.00 USD | -18.38 |
| SJM | 59.20 | 2.36 | 9.56 | -2.00 | 13,928,273,920.00 USD | 34.17 |

Peers fetched as_of: 2026-12-12; GIS reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-23
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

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
- Filing date: 2026-09-23
- Revenue (latest available single quarter): 4,389,500,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 397,000,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/40704/000162828026063201/gis-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAJBVV95cUxPbEluYjR6elhFQW5IX0xiaTNOMHZmbHBDTFRjYkdiTlhiNGpibmZzV3BuLWhpcktpTmwwWm9tcEROM3FKdzZxa0dybkZNT3lnR2RrbU05VFE3My1WOE43YkJ2UExHbHYzYUxIanRId1ZkN1BFZE4ydHNVWTh0MGRtMk5wd0NQeGFoT2RSZzhSS0pOQ2NiemZCcmRWNWVabzRZUkI5Wlhvd2ZPaXBmQmxLTWZBYXBGZVJwMnRXTnktWlEtb0JjWVpxcG5wdWdUWDFhUFg3QzdldTVOMDZKSWhaZkdhN3NPakJTY1VrZmNvOFJJUERBTmtLYnFkMENJYjU1YThwdk1zT3M3SVRKOWlhMDRjOWFJSjlFelhaMkJ6N2JVZ0Nr?oc=5
- https://news.google.com/rss/articles/CBMie0FVX3lxTE52azUyMmdIRXgxUXFwUlozM3lPTG16aHFFUWh5ZXNVRDZKNlFDRDVXRDRhSW1kYWpVNExiUlItQXNiS18yR3Yya19WTkQ4UHQyV0duVEFxUzExY3lTMFRTU0ZpWU9IM3FOdmF2Q0U2SnJXLW5ocHFnLTViQQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNY1gzbXp2QU1FNEV4dmowUW9pX0Z4RktwMlVHVVEzMXJfRXgwQm9pUXg0aG9jVk1WUWJGUXlYc1h5VEtZeTF0eE4yaGdxajJyQUVIRTY3RC1ILVg4R0ZRZW5MSHJvWERGVGRaN0tJeEtxUTdMUTlZc01vdHF5Ql9MdHVMaDUtQUZGZldRODdiTUdyRFBTNFBJVHhfVkJpdw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxON0JLMUEwNElTeU9CTkNqWDVRSGtfTTVOTFdabFBNRDFEMVFsZVF4WjJ2cWVua3ZwYzJKSmMybUhoR09HWWdZSS0zcHRWdzBGSmpBQ0poRi12UkhkenNlTzJXc012X1JtUldQTHBoNDI1UThEdW9wdTQ1RmlnVmRNcERKRkZTVlY2dUpTdW9HREVHVFBwWHoyM3ZhLXh3cWc?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxObnVWNURRbVVYTkVqa2lqQ1VjRFJ4dDdnV2wyRnpTdEZUSTlDR2JEWFV6Ti1ESzA0MzQ2MEc3WGUzWlFuUDVCdDFHbUNLSmRVTDRnMU9MTjIzMllKUk1Gc21QaTZqUklaZnhtOXBDRGtGOWdpUXJ2Z1NENTVJRXJVeXY5ODdNNUFDVFNpcXVMbTZDSlRrMGtnOUxRUklkbTQxX21MMmFxb2Etd01VNTVOVlA1MWpydjZsZGppOXFqNGtwU2d4WGRuX0tFcWo2T2hrZkYwOGpXTk5UZ9IB3wFBVV95cUxOYXRyU05mbElrTnVrZHVhVENEZWRudHplNFV6dFJpQ2wwRVZpbF9BVWVIakFvSV9rX0hnTmU0bmg1ZFRHQnlqSVhFcXJRTHY2VWx0d196V3F3WmM3U29UUjdkMXM1QnNFN0hVc254bkJhSWswNER4ZXBGLXNadXBEelBaREhCbUJhVjFHVXJKaVNjRGRJUWFVRVZNWDRoRGxmNGU3Q2VPbkx5TFlCVHpNZTU0Qzg4aWY4VE13X3Jzdkc4OEQtbXJqM2t0MDg5djFLSzFNNEpBaHZHUF9xYm9Z?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxNdVNFQmxoUEdHVHhKQS1VOFVZLTI4eS1ZTWttd205dDVNdC1LX3d4ekU0NzU4WnYtZjh3Q2ZCWm9lSWFtdzVRbHRZVWtleno2V2R2SkVsSkdDTHVTMzFyQUVpV2NIT0tYTGR4Ty13WVR3WHJrNC1TSkE1b3otQkRkal9vYjRuUHFlSXctemVBRC02MzJNalVxQkxZM0p6akU3M1FBSEpEdktBS0dFUzY4b0V5YWE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQWWVpVXlRQXB1WWdsWjRjdW1KLWVFc1RaQXhNVkUwVVNGLWhpY050dFdVRFlSTnVIQmRzbkRGUXRQLUlMX2ZRZ2x1U0tqa2pRT2x6UWYzOHBFTWpXeF9NMkhzU3dpNFl5TGdnZ3hFTGc3OWRFWDVTeW5Ta0JUNUxlTThiclc0Q09qT3hvc20xYXgtdzQwTVM3Nmowbw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQQ1AzdnQ5ODRMLW92dVVYUHlqTHhjUmMzN05oXzdmUjdYYzIxYnZwQl9fYmtBSENBajB5Q1FVaWs1Y2lfWDFSMHJ5OVJjeWtwNV96VGM4NEpoMkpRRkZaNnFLc2FvQlE1QTM2M3prbGt3LU0xUWMyNHl4c1RxdldMY0dYVkhFam9mOUFRUjdveTJldnhGd0xCdkpHR2M?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPXzQxMEpPQWJYemM0UUVoNkt2cVN4bHJvbGVTelFCQ3hva3hmeHFiSTVTa0dMWFliU2FpemZhdjg0ejM5Q2gydTEtZ2J3WV9haEJfdkxVWmZRZm01dlZNMS1JQm5QVHdicExXTzdYdVFrY0Jjd1ZEMnFhcHRQUEhKbENTN1phZkgyQ29tekhaMzJiQlFtY1diVGl5aFJJQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
