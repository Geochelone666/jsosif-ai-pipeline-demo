# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:56:28.121266+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 7 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 36.0%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 141.8500 |
| Return 1D (%) | 0.0141 |
| Return 1W (%) | 0.2899 |
| Return 1M (%) | -5.5906 |
| Return YTD (%) | -23.6412 |
| Return 1Y (%) | -25.2563 |
| Annualized volatility (%) | 55.1177 |
| Beta vs SPY | 2.4963 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.2489 |
| Downside deviation (rf=0, %) | 34.2295 |
| Sortino (rf=0) | -0.4008 |
| Historical VaR 95% (1D, %) | 4.5053 |
| Historical ES 95% (1D, %) | 6.4650 |
| Correlation vs SPY | 0.7193 |
| Tracking error vs SPY (%) | 45.0649 |
| P/E (trailing) | 15.24 |
| P/B | 12.80 |
| EV/EBITDA | 13.84 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 8.52 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.27 |
| MA50 | 165.5159 |
| Close vs MA50 (%) | -14.2982 |
| MA200 | 197.3580 |
| Close vs MA200 (%) | -28.1255 |
| RSI (14, Wilder) | 47.4567 |
| MACD (12,26) | -6.6539 |
| MACD signal (9) | -10.1847 |
| MACD histogram | 3.5308 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 141.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0141 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.2899 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.5906 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -23.6412 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -25.2563 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 55.1177 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.2295 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.4008 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.5053 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4650 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7193 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 45.0649 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4963 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.2489 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.5243 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2717 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.2363 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.4567 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.5308 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -14.2982 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -28.1255 -> Clearly below the moving-average trend level.

## TAILWINDS

### Not Nvidia. Not Broadcom. This Is the AI Chip Stock I Would Buy and Hold for the Next 10 Years
- Summary: Author recommends holding NVDA for long-term growth, citing AI chip dominance.
- Date: 2026-12-28 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxPa2tJYzdoUlE2eTFhQUxXeXBmbjJFM1RGQzRDY1lQZ1NWbkxfWDRBdmtIbVVkTXdRVFZwUkVTWnppbFN4ZTQwR0ZCZUE5akJFaG9yV2hld0M0a1pQcE5MZTBrR0VHNi1CSG4tVmpnX05uRmVsakptVEpEdUxNMDhadE01Qzk4TTV0MXRqSFZrVnhEaUtjOXVvdXRRcmFjdFUwT1FxamNkbUE2TXM1bTJ5RU1Ic3NJMEpWeGM2a1QzTVVNQzFJR3NHbHNLd2owVGRC?oc=5>

### A Once-in-a-Decade Investment Opportunity: How a $10,000 Investment in Nvidia Made Now Could Double Your Money by the End of 2027
- Summary: Article projects NVDA shares doubling by 2027, highlighting investment potential.
- Date: 2026-12-28 | Impact: high | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigwJBVV95cUxPSG1OM29Jcmg5VEhXVTlSYkQ2Z1JmYVk1OE10TjJsdFd1NFV0MVZ1NWpiX3R1WUxLU2hCajc1bnViSTJQbV9yTDFXbXJlOU0wN3I1MnBacTdpWXlqMG9TVmdGM085UUNWNmcxbXkzaGdVcEdJT0VqSG1NX09KRm5zSWVBa2tFaTE3dTNLQkR1emtCTEc3aVZuZkhrYi1rSXB2dU00UlVpX09hN1JnZFptRFl2T3hoNjY4T0pXUzRYOVhqaG5sVVVaS3REOGxPOEFZVThSZzZ3cG10bkt6Z2lhNWJnU2QtVlRqXzhmUXltNmZHeGxZdHRXbGRmalY2YkNFTktB?oc=5>

### Here is What to Know Beyond Why NVIDIA Corporation (NVDA) is a Trending Stock
- Summary: Explains factors driving NVDA's popularity and market interest.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxNOWVHdEVRV1dIeGg2T09vejkyY1VsdTRxTVdHMmV4M3RXdDFnMTd3X3BLb1NaMmhzRlJ4bnFqNVpmbUlHbnkyVExfUS1QTDk5WTRabEdJeGhpUUVFc3ZfMkJDTXI5NU9LV3U5Ym8xLUhfWDVTdzlSckxGaW9YNUo0Nk1ERzR5dDllcU90OWVNWXVHWDZJYmxsVGlFSXBDUURS?oc=5>

### Dear Nvidia Stock Fans, Mark Your Calendars for January 1
- Summary: Announces a significant NVDA event scheduled for January 1.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxORDduUTBQdnhKV1l4Q0NZdDZ5QWZhVWRoX0NseTMzYkR2RkNRRXo1VHIzai1JSGtxb21JeURYckl6d2NtZy14SUxzVExDTVNqMFNRaGF5VDU2WXFvZEJxMDU4Wnh4U1N6TE1GNXhReWh2WVRwRlctRGgyOUVLbUVxaDZyRTBhTDlxZGZ3VUFkX1ViSlBqNTk3a2toazM3eWhMRHc?oc=5>

## HEADWINDS

### Nvidia Stock Is Down 41% From Its Peak. Here's the Price I'd Start Buying More.
- Summary: Nvidia Stock Is Down 41% From Its Peak. Here's the Price I'd Start Buying More.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPYXB0andfckFaY0pJR284OGZzQy1pdURsZjlFRDVVdWlsYmlEZG8ybWxROTlRcFhQSWRha3RvcTR5cDFKZEQwdEIta0RiTkNHdlQtalJCZTFJbjVfWmI4bUhlRkM3VWlsR21KYkxFYmdteS15MDVreVdVc2xuaUJPZVo2R19yd2ttVmdBbTFsY1FsR2R1X2haNHZWZXBUVV82ZUw1bnFpVjVfb2pRVnpnblRyRXFWQzlKRHNv?oc=5>

### Nvidia Lost a Notch on Its Credit Rating and Faces New China Limits. Why NVDA Stock Investors Shouldn’t Ignore Either
- Summary: Credit rating downgrade and new China restrictions could limit growth and increase borrowing costs.
- Date: 2026-12-26 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxOSktla0F3SEp1bU95ZEdPdGNpOENsVUFOQkhwYzVBcG9LbVJkU2wtRGg2a0lhOEJwV05qU2txUDExZkJnN0JvbDg2NndWbWd6c09RUXFCaGxpRGRjZ2tmVU1Zc1VwRV9mSG1oU1p2dXFSOG12SWFvR0pxOU16dzZXaEd3VjJkV2hHZlRiUTRBcWZfRnVLdmdHUkxJckRBLURjQ3N3anVobl9RemNuYlZsVnhkcExEREJyX1BEOGxzNGV0czFIaEtTbGxvT0V0SlByX2dzb1NoQ1VzbEJHekVKXzR3UXRQU1k3bzQ1RUVEM0o?oc=5>

### Trump Warned the Chip Bill Could Hurt Stocks Like Nvidia ‘Very Substantially.’ He’s Letting It Become Law Anyway. What It Means for NVDA Investors.
- Summary: Trump warns chip bill may significantly harm Nvidia’s stock, indicating potential regulatory risk for the company.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwJBVV95cUxPNmpHc2tpREFvdmNGYlNDRm5oSHZMWG55R1BrUkFNcW5EUU1mVjl3U0dqMHpLS0dXLWZGZXFpTHU2TXR4SGFpN0R1SkZlLWNncWVLNDlxMFNKajItVHZZcHZ1UmowSW8tV0lUSnUzeGpFdld0ZWJYSmJPbjhIbVV2N2FvSE1vcmhhdk1NZGVjLU1DSHc0VGkwOGNQdkEwN0lUR0JPM0hqN2NBallTdUpPWURBbTRFbmFSTW15WmFtdk9uQ0ZlTXRnRGJjaHhwSHlQaFRRT2ZlaUdsSFMza0RIX3NfQzZMQy1DNTlGdzdlX013YmE5Vi1NbzdJekdaVUZ3OXhQRFdfQkZvelhMZ2ZtVmVZNA?oc=5>

## CATALYSTS

### Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Summary: Nvidia (NVDA) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5>

### One Nvidia Supplier Just Made a Move That Could Boost NVDA Stock in 2027
- Summary: Supplier action may lift NVDA shares in 2027.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMiaEFVX3lxTE53WmltUk82d2o0ZTRWbFB5RnlsUktUVG5WTUhfQXF4aDNvYll2Vmd1bzhWX3BmMkM5ZWxKMk9kX1AxUGNHYTVlSlc1NVJINTZDM3pEU2FJbzhJMlRiRkhCOGhheVlhbUVt?oc=5>

### NVIDIA (NVDA): Underweight Stance Detracts as AI Infrastructure Demand Fuels Share Rally
- Summary: Analyst underweight stance amid strong AI demand, suggesting mixed outlook.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOZjFYTGFWU1FvOU9nbGY5bHcwRzNFQjhubWt4LWhib1RjZGRjRHVQS0RtWkl6UkZlR3BKNl9MMjlZNUs2UEdwTjFSOGNSMFJ1TWxVVjJRSTVkREh5RkFJV05CNmdSMjRUNzRLSGp2R0lRRV9xdmoyRVFWMWVMU2JRaXJtSjFXZFJyT2thRWdlblUtQV9JMnJ1Vk1qWkpfdWowNkdQa0U3Zw?oc=5>

### Nvidia Stock: Wall Street Sees 61% Upside from Here as Valuation Looks Attractive
- Summary: Wall Street expects a 61% upside, valuing Nvidia attractively.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNclBKTGR5WnhRcjdLaUcwck5VbDN0ZzlWNllrR1RseVpldUx3R0x5S3h1QWV5ZHc2UUNuc1JtVXJyaWtvZ2RXRzlybzVLRXVzaEZmQXhOS2tpREtnTy01M3ZnUERZUnFyVHBvNlQwd3BWeDNTT1lVa3JOdDhHLTliQ1J2X1VjUlhqc3JpQjNBWGM0dlVmUXRkTkw5M2Ixa19YeXF0V1VHdXNpelNXQWwwcExrLTd2djFsbFZrd00xajQ?oc=5>

## RISKS

### Nvidia's Biggest Threat: When Customers Become Competitors (Rating Upgrade) (NASDAQ:NVDA)
- Summary: Rating upgrade highlights threat of customers becoming competitors.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQSkFJUjRsSS10U1lUeEJGdTVCQm9Cb0hNNWwxbk00eXdxQ3dDLVQ1dEd2Sk1RbVNWOGVxRkdZekxtME9mSzVJNDItMlZDRXZ5NEJLZlR3SmhPcG8xMGVDejVRN3RPWGlQSTBFV0djRElHZzFfa3dJX2ZpNmhldHctekp5cXZuckJXRmRZWm1BaVpIMUVRUWtDWU1pSVN2WGU4cEI3eE05bWlKNnB2S214cw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **15.24** | **12.80** | **13.84** | **103.20** | **3,404,400,164,864.00 USD** | **-25.26** |
| AMD | 103.45 | 11.61 | 70.67 | 44.70 | 801,266,925,568.00 USD | 125.19 |
| AVGO | 43.41 | 17.19 | 30.71 | 96.70 | 1,933,300,596,736.00 USD | 15.61 |
| INTC | N/A | 2.70 | 16.90 | 20.90 | 310,608,592,896.00 USD | 61.44 |

Peers fetched as_of: 2026-12-28; NVDA reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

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

- https://news.google.com/rss/articles/CBMi0AFBVV95cUxPa2tJYzdoUlE2eTFhQUxXeXBmbjJFM1RGQzRDY1lQZ1NWbkxfWDRBdmtIbVVkTXdRVFZwUkVTWnppbFN4ZTQwR0ZCZUE5akJFaG9yV2hld0M0a1pQcE5MZTBrR0VHNi1CSG4tVmpnX05uRmVsakptVEpEdUxNMDhadE01Qzk4TTV0MXRqSFZrVnhEaUtjOXVvdXRRcmFjdFUwT1FxamNkbUE2TXM1bTJ5RU1Ic3NJMEpWeGM2a1QzTVVNQzFJR3NHbHNLd2owVGRC?oc=5
- https://news.google.com/rss/articles/CBMigwJBVV95cUxPSG1OM29Jcmg5VEhXVTlSYkQ2Z1JmYVk1OE10TjJsdFd1NFV0MVZ1NWpiX3R1WUxLU2hCajc1bnViSTJQbV9yTDFXbXJlOU0wN3I1MnBacTdpWXlqMG9TVmdGM085UUNWNmcxbXkzaGdVcEdJT0VqSG1NX09KRm5zSWVBa2tFaTE3dTNLQkR1emtCTEc3aVZuZkhrYi1rSXB2dU00UlVpX09hN1JnZFptRFl2T3hoNjY4T0pXUzRYOVhqaG5sVVVaS3REOGxPOEFZVThSZzZ3cG10bkt6Z2lhNWJnU2QtVlRqXzhmUXltNmZHeGxZdHRXbGRmalY2YkNFTktB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxNOWVHdEVRV1dIeGg2T09vejkyY1VsdTRxTVdHMmV4M3RXdDFnMTd3X3BLb1NaMmhzRlJ4bnFqNVpmbUlHbnkyVExfUS1QTDk5WTRabEdJeGhpUUVFc3ZfMkJDTXI5NU9LV3U5Ym8xLUhfWDVTdzlSckxGaW9YNUo0Nk1ERzR5dDllcU90OWVNWXVHWDZJYmxsVGlFSXBDUURS?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxORDduUTBQdnhKV1l4Q0NZdDZ5QWZhVWRoX0NseTMzYkR2RkNRRXo1VHIzai1JSGtxb21JeURYckl6d2NtZy14SUxzVExDTVNqMFNRaGF5VDU2WXFvZEJxMDU4Wnh4U1N6TE1GNXhReWh2WVRwRlctRGgyOUVLbUVxaDZyRTBhTDlxZGZ3VUFkX1ViSlBqNTk3a2toazM3eWhMRHc?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPYXB0andfckFaY0pJR284OGZzQy1pdURsZjlFRDVVdWlsYmlEZG8ybWxROTlRcFhQSWRha3RvcTR5cDFKZEQwdEIta0RiTkNHdlQtalJCZTFJbjVfWmI4bUhlRkM3VWlsR21KYkxFYmdteS15MDVreVdVc2xuaUJPZVo2R19yd2ttVmdBbTFsY1FsR2R1X2haNHZWZXBUVV82ZUw1bnFpVjVfb2pRVnpnblRyRXFWQzlKRHNv?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxOSktla0F3SEp1bU95ZEdPdGNpOENsVUFOQkhwYzVBcG9LbVJkU2wtRGg2a0lhOEJwV05qU2txUDExZkJnN0JvbDg2NndWbWd6c09RUXFCaGxpRGRjZ2tmVU1Zc1VwRV9mSG1oU1p2dXFSOG12SWFvR0pxOU16dzZXaEd3VjJkV2hHZlRiUTRBcWZfRnVLdmdHUkxJckRBLURjQ3N3anVobl9RemNuYlZsVnhkcExEREJyX1BEOGxzNGV0czFIaEtTbGxvT0V0SlByX2dzb1NoQ1VzbEJHekVKXzR3UXRQU1k3bzQ1RUVEM0o?oc=5
- https://news.google.com/rss/articles/CBMikwJBVV95cUxPNmpHc2tpREFvdmNGYlNDRm5oSHZMWG55R1BrUkFNcW5EUU1mVjl3U0dqMHpLS0dXLWZGZXFpTHU2TXR4SGFpN0R1SkZlLWNncWVLNDlxMFNKajItVHZZcHZ1UmowSW8tV0lUSnUzeGpFdld0ZWJYSmJPbjhIbVV2N2FvSE1vcmhhdk1NZGVjLU1DSHc0VGkwOGNQdkEwN0lUR0JPM0hqN2NBallTdUpPWURBbTRFbmFSTW15WmFtdk9uQ0ZlTXRnRGJjaHhwSHlQaFRRT2ZlaUdsSFMza0RIX3NfQzZMQy1DNTlGdzdlX013YmE5Vi1NbzdJekdaVUZ3OXhQRFdfQkZvelhMZ2ZtVmVZNA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQeDYxc1RyN0VhOG8tRjY4SFNpN250YWU5MzMxeXJuekEzVEhZWkw1SzRlWXdZRFRvLUw5T0RJa2xTUUR5empaMWt5YW9DWk1RZDIyQ1p0TnBicUMzSWM2V0hGS1dRR1hrVnFrOFBUUHNPNXZsOU51UkI0MU9oNjR6WUlUTVhyb253bURpWG1wMi1ZUm1CbDhSdDk1U1k?oc=5
- https://news.google.com/rss/articles/CBMiaEFVX3lxTE53WmltUk82d2o0ZTRWbFB5RnlsUktUVG5WTUhfQXF4aDNvYll2Vmd1bzhWX3BmMkM5ZWxKMk9kX1AxUGNHYTVlSlc1NVJINTZDM3pEU2FJbzhJMlRiRkhCOGhheVlhbUVt?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOZjFYTGFWU1FvOU9nbGY5bHcwRzNFQjhubWt4LWhib1RjZGRjRHVQS0RtWkl6UkZlR3BKNl9MMjlZNUs2UEdwTjFSOGNSMFJ1TWxVVjJRSTVkREh5RkFJV05CNmdSMjRUNzRLSGp2R0lRRV9xdmoyRVFWMWVMU2JRaXJtSjFXZFJyT2thRWdlblUtQV9JMnJ1Vk1qWkpfdWowNkdQa0U3Zw?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNclBKTGR5WnhRcjdLaUcwck5VbDN0ZzlWNllrR1RseVpldUx3R0x5S3h1QWV5ZHc2UUNuc1JtVXJyaWtvZ2RXRzlybzVLRXVzaEZmQXhOS2tpREtnTy01M3ZnUERZUnFyVHBvNlQwd3BWeDNTT1lVa3JOdDhHLTliQ1J2X1VjUlhqc3JpQjNBWGM0dlVmUXRkTkw5M2Ixa19YeXF0V1VHdXNpelNXQWwwcExrLTd2djFsbFZrd00xajQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQSkFJUjRsSS10U1lUeEJGdTVCQm9Cb0hNNWwxbk00eXdxQ3dDLVQ1dEd2Sk1RbVNWOGVxRkdZekxtME9mSzVJNDItMlZDRXZ5NEJLZlR3SmhPcG8xMGVDejVRN3RPWGlQSTBFV0djRElHZzFfa3dJX2ZpNmhldHctekp5cXZuckJXRmRZWm1BaVpIMUVRUWtDWU1pSVN2WGU4cEI3eE05bWlKNnB2S214cw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
