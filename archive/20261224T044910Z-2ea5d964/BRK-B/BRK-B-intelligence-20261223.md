# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T04:59:51.938200+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 2, 'ai': 10, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 6 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 52.38%; oldest publication 2026-12-20

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 585.4200 |
| Return 1D (%) | 0.2140 |
| Return 1W (%) | 4.8820 |
| Return 1M (%) | 2.2818 |
| Return YTD (%) | 16.4667 |
| Return 1Y (%) | 16.9647 |
| Annualized volatility (%) | 15.1432 |
| Beta vs SPY | 0.1226 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.1147 |
| Downside deviation (rf=0, %) | 10.1156 |
| Sortino (rf=0) | 1.6687 |
| Historical VaR 95% (1D, %) | 1.4020 |
| Historical ES 95% (1D, %) | 2.0253 |
| Correlation vs SPY | 0.1282 |
| Tracking error vs SPY (%) | 20.4615 |
| P/E (trailing) | 16.20 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.66 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.22 |
| MA50 | 565.3034 |
| Close vs MA50 (%) | 3.5585 |
| MA200 | 510.9270 |
| Close vs MA200 (%) | 14.5800 |
| RSI (14, Wilder) | 62.6986 |
| MACD (12,26) | 2.9456 |
| MACD signal (9) | 1.9577 |
| MACD histogram | 0.9879 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 585.4200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2140 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.8820 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.2818 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 16.4667 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.9647 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1432 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.1156 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6687 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4020 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0253 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1282 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.4615 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1226 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1147 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.6576 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2191 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.2032 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.6986 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.9879 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.5585 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.5800 -> Clearly above the moving-average trend level.

## TAILWINDS

### The Lesser-Known Berkshire Hathaway Dividend Stocks Most Investors Overlook
- Summary: Highlights overlooked Berkshire dividend stocks, suggesting potential investment opportunities.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNUlFLZHdkcXpuTDMybzB1c1RqY0hPNWk3Y1RBMEZlSVFDeXBLNXY0LUh5Tno4b2t3WHRyV0w4VUdFZkdIei1ZSkhlX05nbHdkYV84d1NlXzNTWmsxSERxVHJHaXVKYllZLU1tQlpLR0JYX0VDa29fVVRmWGtHUkpycC10Qm9BS3hBYU5mU3dnaWU0amVVaWFoS2hBS1pIdk1DY1BkSVRQeWJ0WktLTnUzMEtnRGR6YXFBZE9n?oc=5>

## HEADWINDS

### Berkshire Hathaway Stock Fell Less Than the Nasdaq in Every Correction Since 1992. History Says It Usually Lags the Rebound.
- Summary: Berkshire Hathaway Stock Fell Less Than the Nasdaq in Every Correction Since 1992. History Says It Usually Lags the Rebound.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOV0puNUNqVVBObE1fNXlkNHhvd091c052dHZ5dG4waHExWTFsczdHNXIyUE4wZEZkR0lIUml6dHhVbllMSlk5QWlxSS1vWTJKdVhqS3VpVGh5YmppNkVHXzFQSmFZYk9DYWlvLVRaUHZFazJpNFFLVWFGU1JPOW1jeVdqYkotblp0emx3TFRTaUxfU1dPbHg5bGc3WC1yWUJqWTlVc0N1ZGZBaloxY0NhUWV5RE9XMjM0WTF3?oc=5>

### This Sector Has Been a Major Flop for Greg Abel's Berkshire Hathaway This Year
- Summary: Sector underperformance negatively impacts Berkshire's portfolio.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNM1NmRWxvZWx3YmxqcG01aEdIb3Rka29CUExaTnFFb2hUMkVPZTNmSHV5dnFzS2drYXpqU3BmdE9BOEkwanBCU0N0N2RpbG8tcmVVbF9kZnRiSGlvZ1IwVG10bHRtSlJpQTVNWkJzVUFVZ2hMZWp3UW1SVzBvQ1ZyQlBlSDFtLXA0cEw0Z3FQRnZIX0NFRHJOR3FOLUk2dTBkUGNnSVFQWXhJdC1FMENfczE2QU5UNnNyclNnVXJB?oc=5>

### If There's a Market Crash in 2027, Here's the Warren Buffett Advice I'm Following
- Summary: Warns of potential 2027 crash, advising caution.
- Date: 2026-12-22 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOQ3ZQUndHUlQ3MExQcjlHM3lpM1ZnUDF2RVh1QnhUVFYxLThlOEZheS1XYko2RVNuTWNzLXVXV3FhOVJMTE1CVVB6dlhOZDNOczhmaGhvX0xma0NpSktXVmpOSjBVREJZXzliRUp5djV3dmY0SFBWU0JDbnJGX0t0ZDV4cUI0ZTlVaFZMNVZybGdIRFR5cWpxSllldw?oc=5>

## CATALYSTS

### Berkshire Hathaway (BRK.A) Is Turning Rate Hikes Into Bigger Buybacks
- Summary: Berkshire Hathaway (BRK.A) Is Turning Rate Hikes Into Bigger Buybacks
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQeENzQXVsSjQxZzRTdUFpWmwyakhHZU9vVl9ERGFobGFTVktaemwtLXg4NjFicVJMTk15b0dTdEk3WF8wV0s2WjVzR3RIR0ZCSWprT2JYN2toTnZ6Snlyc1p2dXRhZzNwSi0tMFp2U2I5dVM4cVpuR1dWckg1a2p2RWVKVzg5VGJ0RWttRWdnRUh1a09UMVh5REU1dS1WR2Z0bGc?oc=5>

### Berkshire boosts stake in Delta Air Lines to 10.6% (BRK.B)
- Summary: Berkshire boosts stake in Delta Air Lines to 10.6%.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxONzh0OXVxMHZUYjdDdFNnZmlqajhTUG9KRkxjU3d1SERUWThTX1hxM3hkOVpjRjd0SjhLZkxTSmlrWHRiWjhiTTQzczVfNFROb1ppTUEzVzNDY0o5WC1FMUJwVEJPS2ZTcWZMaGpGVEZBbURRckFOMExTbi1jV1AzVUhsZVZEdw?oc=5>

### Berkshire Hathaway now owns 10% of Delta Air Lines
- Summary: Berkshire now owns 10% of Delta Air Lines.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5>

### Berkshire Buys More Delta Shares: What Makes the Airline Stand Out?
- Summary: Berkshire Hathaway increased its stake in Delta Air Lines, signaling confidence in the airline’s performance and potential for future growth.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQYk92R0J3QUdiT0lNWndwMGlQRFB4V3J4VDlGbm9sT01BZ0FVMXBPVUxsZzlaaXl4b2hUbHJSZUNUOThyRkxtVEd2NVBZZUFYNzlPT0lqaVVOWi04N3ZZNDVyQklPdzcwX0swT3VDMmd6RkREQXF4SlNGMVRyNWZ2anJWX3BHWlNMRXBOeFEydmV5U2phdW9ONzloQTVCUQ?oc=5>

### Warren Buffett Bought Mastercard 15 Years Ago and Sold It All This Year. $5,000 Invested Then Is Now Worth This
- Summary: Buffett sold all Mastercard shares this year.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxNVlFNaFhBS2lIRUkyZFctaEh3eXhVQU95UExWZm1nWkVXQzBzNVhMVzY4UTBfQUhkUXZMMHBlZnQ2R01iTlBzQXJkcjM0WUgza2VWUW1KRkZ5bzFCZVcwaWdvNWp2VDNnbVFLSnpWWkdVQ0RuWVQtaEF5SlR6QjhZNzZ2MWFoeGFORWRuMkhheGQwZ3hYNGd2NHZHMVA3SnQtNnNOYThfU1Y2MVpIMEY5Ry1MTElBRmUza0VuV040SjVWVkpJSzdoR1BvSTZkYmc3cmNDMzJQTXpyR3JtcmVFbDgyemFqLXlrSjgw?oc=5>

### Buffett Gave Berkshire Shares, Not Cash. Should You?
- Summary: Buffett distributed Berkshire shares instead of cash, prompting investors to evaluate the move.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQa0pFWTJtWlkwTTdiX1Z6akJ0RDcyVk1DV1o2dXM5U1hyVVd4VHFlN3BFUjhuYkR6X2M1VFdfOW0yY3JjZzd6RHZsWnZsSWtYWlBtUC1CNm5ObS16RFFZYkpqdXc3VjJUdDNvbzI3RzNoUDVmbjV1SGxRWVR5MjgwWjR4ekdBNmU3cnlHNHo2ZkVSa3dZUU1GcDV3SXJ0M0E?oc=5>

### Greg Abel Plans to Put His Entire Salary Into Berkshire Stock Every Year. Are Shares Still a Buy?
- Summary: Berkshire executive Greg Abel intends to invest his full salary in Berkshire stock annually.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNQVQxQjdKOUxjSEd3OGR4YVcxRGpYbUd5dXFOeTR4cTAxMjJBTHJJdENjT0tPaHg3eGVBZVE2Nzg0VFZWZ1d4WWdBUkIyYkExY2s1ejNwTW94cFdKWUJLQURWWlhjam5IcmJsRjFCU2RiVFNaMDNrWE5HX1F1OG1PVDg1QVRFdmgwRkZzV0J4eHpseC1FekE?oc=5>

### Berkshire Hathaway Stock Hasn’t Had a Losing Year Since 2015
- Summary: Berkshire stock has posted positive returns every year since 2015, indicating strong performance.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOcjJHM2JSMkRJeEstSHIycWZub3luTHJEV0wxZ0pvN2YzSnBTNFQxallPeG9ET1VDRDhHZjc3SlNHSlp1MWE3aFlCQXVNc2hiY0UwOHc0RmdOLUhSbG9IQXFaQzhsUXF3MXI4QlBicDNReG5IaV93azVtTE50RGJTcHlvZWpmSFhCMVl3MDBUTWxpR183VlBiZGFULVpYQVhsbThtN2xR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.20** | **0.00** | **-2.04** | **11.20** | **1,243,736,047,616.00 USD** | **16.96** |
| MKL | 13.12 | 1.23 | 7.60 | -11.20 | 22,783,674,368.00 USD | -14.87 |
| FFH.TO | 11.24 | 1.56 | 9.40 | 1.90 | 61,201,866,752.00 CAD | 15.78 |
| L | 14.43 | 1.17 | 8.32 | 1.90 | 21,324,650,496.00 USD | -1.69 |

Peers fetched as_of: 2026-12-23; BRK-B reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNUlFLZHdkcXpuTDMybzB1c1RqY0hPNWk3Y1RBMEZlSVFDeXBLNXY0LUh5Tno4b2t3WHRyV0w4VUdFZkdIei1ZSkhlX05nbHdkYV84d1NlXzNTWmsxSERxVHJHaXVKYllZLU1tQlpLR0JYX0VDa29fVVRmWGtHUkpycC10Qm9BS3hBYU5mU3dnaWU0amVVaWFoS2hBS1pIdk1DY1BkSVRQeWJ0WktLTnUzMEtnRGR6YXFBZE9n?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOV0puNUNqVVBObE1fNXlkNHhvd091c052dHZ5dG4waHExWTFsczdHNXIyUE4wZEZkR0lIUml6dHhVbllMSlk5QWlxSS1vWTJKdVhqS3VpVGh5YmppNkVHXzFQSmFZYk9DYWlvLVRaUHZFazJpNFFLVWFGU1JPOW1jeVdqYkotblp0emx3TFRTaUxfU1dPbHg5bGc3WC1yWUJqWTlVc0N1ZGZBaloxY0NhUWV5RE9XMjM0WTF3?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNM1NmRWxvZWx3YmxqcG01aEdIb3Rka29CUExaTnFFb2hUMkVPZTNmSHV5dnFzS2drYXpqU3BmdE9BOEkwanBCU0N0N2RpbG8tcmVVbF9kZnRiSGlvZ1IwVG10bHRtSlJpQTVNWkJzVUFVZ2hMZWp3UW1SVzBvQ1ZyQlBlSDFtLXA0cEw0Z3FQRnZIX0NFRHJOR3FOLUk2dTBkUGNnSVFQWXhJdC1FMENfczE2QU5UNnNyclNnVXJB?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOQ3ZQUndHUlQ3MExQcjlHM3lpM1ZnUDF2RVh1QnhUVFYxLThlOEZheS1XYko2RVNuTWNzLXVXV3FhOVJMTE1CVVB6dlhOZDNOczhmaGhvX0xma0NpSktXVmpOSjBVREJZXzliRUp5djV3dmY0SFBWU0JDbnJGX0t0ZDV4cUI0ZTlVaFZMNVZybGdIRFR5cWpxSllldw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQeENzQXVsSjQxZzRTdUFpWmwyakhHZU9vVl9ERGFobGFTVktaemwtLXg4NjFicVJMTk15b0dTdEk3WF8wV0s2WjVzR3RIR0ZCSWprT2JYN2toTnZ6Snlyc1p2dXRhZzNwSi0tMFp2U2I5dVM4cVpuR1dWckg1a2p2RWVKVzg5VGJ0RWttRWdnRUh1a09UMVh5REU1dS1WR2Z0bGc?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxONzh0OXVxMHZUYjdDdFNnZmlqajhTUG9KRkxjU3d1SERUWThTX1hxM3hkOVpjRjd0SjhLZkxTSmlrWHRiWjhiTTQzczVfNFROb1ppTUEzVzNDY0o5WC1FMUJwVEJPS2ZTcWZMaGpGVEZBbURRckFOMExTbi1jV1AzVUhsZVZEdw?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNZktzeTk2VG5ELVpDcm9fbi1WWUd3cC1PLW9QcHF5Mm9uVFB0TXZnNTdRaVQ5dFNDbFFVLVd5YjFfZm5jS2FCVHlKSFNHdnkxUFlfVWNWemk3Qjd5SE0wb0x2THNqeGlHT2JGZlhad3JQd3MtVkpscXk5bVNrNG9sMDNZZjNfUEplajluNU40Ym5ZbGRBOEtsZVN5NTlNam5hOWdrekVwaEM5VGJFVkNtYURFcw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQYk92R0J3QUdiT0lNWndwMGlQRFB4V3J4VDlGbm9sT01BZ0FVMXBPVUxsZzlaaXl4b2hUbHJSZUNUOThyRkxtVEd2NVBZZUFYNzlPT0lqaVVOWi04N3ZZNDVyQklPdzcwX0swT3VDMmd6RkREQXF4SlNGMVRyNWZ2anJWX3BHWlNMRXBOeFEydmV5U2phdW9ONzloQTVCUQ?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxNVlFNaFhBS2lIRUkyZFctaEh3eXhVQU95UExWZm1nWkVXQzBzNVhMVzY4UTBfQUhkUXZMMHBlZnQ2R01iTlBzQXJkcjM0WUgza2VWUW1KRkZ5bzFCZVcwaWdvNWp2VDNnbVFLSnpWWkdVQ0RuWVQtaEF5SlR6QjhZNzZ2MWFoeGFORWRuMkhheGQwZ3hYNGd2NHZHMVA3SnQtNnNOYThfU1Y2MVpIMEY5Ry1MTElBRmUza0VuV040SjVWVkpJSzdoR1BvSTZkYmc3cmNDMzJQTXpyR3JtcmVFbDgyemFqLXlrSjgw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQa0pFWTJtWlkwTTdiX1Z6akJ0RDcyVk1DV1o2dXM5U1hyVVd4VHFlN3BFUjhuYkR6X2M1VFdfOW0yY3JjZzd6RHZsWnZsSWtYWlBtUC1CNm5ObS16RFFZYkpqdXc3VjJUdDNvbzI3RzNoUDVmbjV1SGxRWVR5MjgwWjR4ekdBNmU3cnlHNHo2ZkVSa3dZUU1GcDV3SXJ0M0E?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNQVQxQjdKOUxjSEd3OGR4YVcxRGpYbUd5dXFOeTR4cTAxMjJBTHJJdENjT0tPaHg3eGVBZVE2Nzg0VFZWZ1d4WWdBUkIyYkExY2s1ejNwTW94cFdKWUJLQURWWlhjam5IcmJsRjFCU2RiVFNaMDNrWE5HX1F1OG1PVDg1QVRFdmgwRkZzV0J4eHpseC1FekE?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQeDI3NUFCSHNGV2RLVjV3aW1xdmlQTnhTLUlHM1NxendKZkFNU2N5Q0wwTGIyTGNCSUlHN2dhMlZ1OXZFcUFHaEhlaFZJMmFNUTN1VWtNZGhqV1JZbVJ1TjRzQjhNc25DbUU3RS1jSEJBMVdlYVpSSUd5VHJGazJrRmdmWlM5MlRoMDJzdURnRUZrUmd1VnBnX2ZaMjYzYlZTOUdKejE1MFJEVnBBNG9RRzJmTmtUMVNF?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOcjJHM2JSMkRJeEstSHIycWZub3luTHJEV0wxZ0pvN2YzSnBTNFQxallPeG9ET1VDRDhHZjc3SlNHSlp1MWE3aFlCQXVNc2hiY0UwOHc0RmdOLUhSbG9IQXFaQzhsUXF3MXI4QlBicDNReG5IaV93azVtTE50RGJTcHlvZWpmSFhCMVl3MDBUTWxpR183VlBiZGFULVpYQVhsbThtN2xR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
