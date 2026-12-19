# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:56:28.247356+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 20, 'rule': 7, 'ai': 8, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 20 unique headlines; 10 named publishers; 5 exact duplicates; 20 HTTPS source links; largest publisher share 40.0%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1041.0200 |
| Return 1D (%) | 2.0908 |
| Return 1W (%) | -0.7494 |
| Return 1M (%) | -2.4033 |
| Return YTD (%) | 24.8437 |
| Return 1Y (%) | 25.5352 |
| Annualized volatility (%) | 20.3567 |
| Beta vs SPY | -0.0998 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2235 |
| Downside deviation (rf=0, %) | 13.4866 |
| Sortino (rf=0) | 1.8467 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0777 |
| Tracking error vs SPY (%) | 26.7514 |
| P/E (trailing) | 47.49 |
| P/B | 19.36 |
| EV/EBITDA | 31.02 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 41.53 |
| Gross margin (%) | 12.64 |
| Operating margin (%) | 3.75 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.27 |
| MA50 | 1027.3432 |
| Close vs MA50 (%) | 1.3313 |
| MA200 | 959.5326 |
| Close vs MA200 (%) | 8.4924 |
| RSI (14, Wilder) | 47.4263 |
| MACD (12,26) | -1.8594 |
| MACD signal (9) | 8.8708 |
| MACD histogram | -10.7303 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1041.0200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.0908 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.7494 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.4033 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.8437 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 25.5352 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.3567 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4866 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8467 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0777 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7514 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0998 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2235 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 41.5340 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.6370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7480 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2688 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 47.4918 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.4263 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -10.7303 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.3313 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 8.4924 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Summary: Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQOVk1MmVoMzNtUmctcFBZTGlVaElqZndLMXJHclh2ekZuenhYbzY3TGtvWWFxOU5JUEU1VTRxWG9wcmQwWjRZajlaenVDN2pmVk1QeXFpYzgyUnZaX0JXTmpkUUxyLTg1eEw5ZFJvXzZDb1p4MTlYeHZkdzBuSE1rSDFxck04bnJoQl9nT3RYcVJsdFM5ZTUydlRmUFFOUlNhUUE?oc=5>

### Costco (COST) Stock Cools As Q1 Results Meet Tariff And Valuation Risks
- Summary: Q1 earnings met expectations but tariff and valuation risks temper enthusiasm.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5>

### Earnings Beat Tests The Costco Stock Case
- Summary: Costco's earnings beat suggests strong performance, supporting the stock case.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNd01jOV92cXJLWlU5REVKYXZDOGdzVF9OckxLRnh5MkdvOVVPNDM1YXNmMkpFUG9tYjI3S2ppck9oT2FEQWJCZ1ZOd1NWT09OYzJJTlhZb0JfWE1aWXYwcklnQnJidEI4TUNlSG13SWNLRm1BUHFKSG05RjlhVTFTT2NxaTV3WHVEbVBvYTFZSHJ6eV9EWDBfRmthazZGQQ?oc=5>

## HEADWINDS

### Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Summary: Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPWW9VUjRXN0pzQXgzMTZRUFZFQ0VOWXNLMVhVMjF5NGhKZkFqc1VYeDdWc1pWLTZNNmxzRmdLdzY1amZZV2RyOFVsaGg1VHI2YnNqUUxndVZ4eUR2M3lyM0JLeEFHdTdwNjBwZ3dfOUZLQjFTWjdKWC1KaUVuNDlwODBsLUJqRl9hMDhybGwySzM4QndmWXFSQWtTdWhFUUhxNDdHRDBWYWZYWmUxUDlZV1BZQ0N6MGZxQUhKcVVR?oc=5>

### Costco Stock Gets a Downgrade. Why Its Rally May Have Run Out of Road.
- Summary: Costco Stock Gets a Downgrade. Why Its Rally May Have Run Out of Road.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE9yNWFpbGc3OWo1ZGFJUmwydkFUUzNMR1pBZnRydXUwQUJmR2hvY1JXRkwxTGd6RGk5YXpiQWtRX0dTUHB4eW95QWlQUEpmTnlDcXVUUnM5TDZMdHc4OC1wVExtUTNjd1oyUjN6blVFS0stbTdLaGVzdnpn?oc=5>

### Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Summary: Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5>

### Costco Stock Has One Thing Left To Prove
- Summary: Uncertainty remains, potentially hindering stock momentum.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPclRjQ3JWVlNwRE9OSHJwMGhEVHFiaG11Nkh5M2U4cDU4V1VkODJVSXhGMldkVFNtaE8zbjlNVHlPOXYtSEt5a0RXVHNFRHk1WjkzZjJJMFl0R1BYRjg1X2lyYUNyV3I3ajA4MmM4MXFZNlBPNFNJTUZsOW96MklBSGxWNFc2U05ET1dTUFdmYWUwMUJ5OFYwdzc2c2xUTHVMRUp3?oc=5>

### Costco (COST) Stock Looks Overvalued On Its 101% Five Year Run
- Summary: Overvaluation concerns may stall further gains.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxQeHpQVzRySU1LcTdyT0Z0YUx0VGlsNkY1Rkl4Sl9OM3JFZ0JRR3ozTXk4UjZ3SGhNbDdFZXdCUFRWMUQzM0FOQWJ4ekZ4VVlKV1VfNng5Zlh6T0QtNTBXd3JLUUdPNzF2YlBwamRGaV8wc1E4SW5SWlFzejFoZTNTZEUzWmZDSXItWHB1a2lBejNvM2JYUzMwRmRZWWRud2FIRkhobzRlZGM0QkRVYW1nQjN6V25DOVdTMGhTTmYtY3gtbTMwVHZnQ29mREJvQUNXNkVobHdMdnJFNUpF0gHiAUFVX3lxTE1sUWhoTDA5aGlOQTVnbGtYSlIxWFZsRGp4UkVGRTBRenlwMmM0bENjNzB4NGlUdUNjclRLUXVsemVQbmxDOXRyNkNPc3FjbWh5YnZGSFhEYUhqYWxZTmE5ckFxSXFfeFB0aWlPVGs3d01yTDhlMkx3Z2c4LXpEd05ZNGFYVmtGYXBmNTNGYmt0OGdhWFF0UkRJSEk0ZVp5UnM3ZWRwQjJ6cTNWbFRPb19idDkwNlZ6WVktMTduX0FFRml5QW9VXy1nSFVGcDZOb0tZVnZjdFVLS0dzYnNSamtkSnc?oc=5>

### What Could Stall Costco Stock's Run?
- Summary: Potential factors could impede the stock's upward trajectory.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQS3JJRlhfNWxYTW56aF9Ib0hrUk5mekRGYmJBYUFJVzJTWGU3YjRsWlBfdzc1YjFpdEVwdXltMWFsYk5BM3dsc3B3VmY5OXdfazVCcnMtbms5YjJrelBSX3pVd19ZMUlFczBkUktzZWk1ZVphRDVVcGh1YVFYUjF5RVdDRk8wa1VUaUpsZGQ0LV9NY1RyWDltTDhB?oc=5>

## CATALYSTS

### Costco Just Paid Its Biggest Special Dividend Ever. History Says What the Stock Did After the Last 3.
- Summary: Costco Just Paid Its Biggest Special Dividend Ever. History Says What the Stock Did After the Last 3.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQa1pGWklHOThtSzZjVTRfajFFdXY2dVpyVFI1RnZ6b2JURmMzMWJWdFZ5TXhRTW53RENNSERrMWN6QVY1Rzc2SDRYdDgwNHhFWkdfbWxoRktTX2Z5VmllSWYwNmUwQjNpaHJIemktZGFmT0huRW9tNzR0QzQtLVlxNk12Xy1pVkRJV2xfVkFfTWJvOUFEd1hlbmlaQW5VX0hCWVQ1SFVNMHNBd3BDT1RQOGxwWUowZ0g2NzJvT3c3bVpVN3NjUHItSU9iTkh5bFF6QzRCb1l5SnpRQQ?oc=5>

### Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Summary: Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQek1rWWhPX0ZUeDloZDRlaXFMRXNxTjU5UzRRdW5ZTXl1N05KNW1CNHZHbzNxbjlLQUtPVmIySkIzMjViRTVMYmNpWjV0Q3Z0NVc4ZUxZX19UMDhQeFVDVl9QSGNYbGQwN2xOZjdwRVFYQ1NyME9VcndOd2JYT0E4T29oUlY1bjJ3QmR4ZnYwWmwyU29mejNici1odVBNQQ?oc=5>

### Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Summary: Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNbVNFWl9sY212ckZMdF96NV9Ob2JIUVB3RG9lb0dqUVFHQV9LSkthc1VXZFhkcTdNM3hCelk5ODdxMUtmRGdEbTF6NnluUV96OGJ4S2w3OTRzWWJpVF9CZ1UyWlpVTXZiNDluTkI1aVJuMUt1WEJNZDgtUnd2aHpreVIzNTIyY1hEQUxTWjRpc24wTnlLYnhMLU44Nk5TLWQzVDdDbDNiTGtRRmtt?oc=5>

### Costco Is Outlining a New Growth Plan. What That Means for COST Stock Investors Here.
- Summary: Details Costco’s new growth strategy and its potential benefits for shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzVyckkwUzdaUFF1eDUxOHpEY0wyRllrdHNIakZZQkJIWF9DT3c3eGVpXzNRRDFlWFhCZndTTHlnZWVDbEdTdDlxX3dSWnZPS2Q2a3JCVlJIY2Z4OG5XdmtnTDVPbDI5WC12UGF2MEltYy1JaU4zU1cyVzBBSzdlNkV6Y0lJcDlTUUpJXzF4WEhOMm1PNVJkWnVUejltQ1N1UWptZExyWDg2R1N1cWNIMG9ubVJ6eDg0cGdwUFhyZlczMUlpUVE?oc=5>

### Costco (COST) Members Keep Renewing. Is the Stock Worth Its Premium Price?
- Summary: Examines member renewal rates and their implications for Costco’s stock valuation.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOT0tCV1JkWnY2ZGdfYWNSenF6V29BRjFRLVN1a3hjQ2NteEJoaVU0RjFqaWpDVy1QeF92bGFuLTdNQl9oMUhpdDR4VHlZcF9QYmp6UUF2OXlDX0NwTnNNUHdxRUFCN085VEg5ZVRxTUJEU2hIVWxITGR5SURTRGxFSmJ6X0s3N2dYU3AxN24wRURUN1k3Qi1uY3pmeTBGR0U?oc=5>

### Is Costco (COST)’s Premium Price Tag Still Worth Paying?
- Summary: Questions the value of Costco’s premium pricing strategy and its impact on investor perception.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNSFlzZDh3d3ZHNC04UFlONVZsOUFqS1BFVW9MUVdGbW9HYUpLWDNzNm5GcVlEbGp2c2hVcXVPam5SWEtHM0Ftd2NyYzdiazRodVFUbk5hejAwWWpzLVdFVlBkY0stcFJzVk9kRHZDN280MlF0aXpReUd6LUFCdkZVeUc4T09NX09Gc1hSbkFBVGtFYjkteDNMN3VR?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **47.49** | **19.36** | **31.02** | **12.60** | **461,976,829,952.00 USD** | **25.54** |
| WMT | 44.12 | 9.85 | 22.68 | 5.20 | 964,311,252,992.00 USD | 6.94 |
| TGT | 15.92 | 4.11 | 10.17 | 7.10 | 75,530,969,088.00 USD | 74.29 |
| BJ | 19.06 | 4.96 | 14.26 | 17.50 | 11,963,172,864.00 USD | 0.36 |

Peers fetched as_of: 2026-12-18; COST reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-16
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,514,000,000.00 USD; period 2026-08-31/2026-11-22; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000185/cost-20261122.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxQOVk1MmVoMzNtUmctcFBZTGlVaElqZndLMXJHclh2ekZuenhYbzY3TGtvWWFxOU5JUEU1VTRxWG9wcmQwWjRZajlaenVDN2pmVk1QeXFpYzgyUnZaX0JXTmpkUUxyLTg1eEw5ZFJvXzZDb1p4MTlYeHZkdzBuSE1rSDFxck04bnJoQl9nT3RYcVJsdFM5ZTUydlRmUFFOUlNhUUE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNQzVxdDR5Uk1WZ2JDTmxEcnZtYm52WVcwQklwYWFBQk5BQVZwVzR6My1EbjBNdkhjY2daRlJoLTlRQlpGY29iOVFoZlhSRmNlTXBKc1prTTFNWXJkMnB2MlloRS1EYnVpVi1Kb0tsUjlIemx2MjUySEQ0N0VDMUNUeXZZcnVVY0JMN2tIZml0VzRyNnVDT3hpOWFlR1k0UQ?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNd01jOV92cXJLWlU5REVKYXZDOGdzVF9OckxLRnh5MkdvOVVPNDM1YXNmMkpFUG9tYjI3S2ppck9oT2FEQWJCZ1ZOd1NWT09OYzJJTlhZb0JfWE1aWXYwcklnQnJidEI4TUNlSG13SWNLRm1BUHFKSG05RjlhVTFTT2NxaTV3WHVEbVBvYTFZSHJ6eV9EWDBfRmthazZGQQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPWW9VUjRXN0pzQXgzMTZRUFZFQ0VOWXNLMVhVMjF5NGhKZkFqc1VYeDdWc1pWLTZNNmxzRmdLdzY1amZZV2RyOFVsaGg1VHI2YnNqUUxndVZ4eUR2M3lyM0JLeEFHdTdwNjBwZ3dfOUZLQjFTWjdKWC1KaUVuNDlwODBsLUJqRl9hMDhybGwySzM4QndmWXFSQWtTdWhFUUhxNDdHRDBWYWZYWmUxUDlZV1BZQ0N6MGZxQUhKcVVR?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE9yNWFpbGc3OWo1ZGFJUmwydkFUUzNMR1pBZnRydXUwQUJmR2hvY1JXRkwxTGd6RGk5YXpiQWtRX0dTUHB4eW95QWlQUEpmTnlDcXVUUnM5TDZMdHc4OC1wVExtUTNjd1oyUjN6blVFS0stbTdLaGVzdnpn?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPclRjQ3JWVlNwRE9OSHJwMGhEVHFiaG11Nkh5M2U4cDU4V1VkODJVSXhGMldkVFNtaE8zbjlNVHlPOXYtSEt5a0RXVHNFRHk1WjkzZjJJMFl0R1BYRjg1X2lyYUNyV3I3ajA4MmM4MXFZNlBPNFNJTUZsOW96MklBSGxWNFc2U05ET1dTUFdmYWUwMUJ5OFYwdzc2c2xUTHVMRUp3?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxQeHpQVzRySU1LcTdyT0Z0YUx0VGlsNkY1Rkl4Sl9OM3JFZ0JRR3ozTXk4UjZ3SGhNbDdFZXdCUFRWMUQzM0FOQWJ4ekZ4VVlKV1VfNng5Zlh6T0QtNTBXd3JLUUdPNzF2YlBwamRGaV8wc1E4SW5SWlFzejFoZTNTZEUzWmZDSXItWHB1a2lBejNvM2JYUzMwRmRZWWRud2FIRkhobzRlZGM0QkRVYW1nQjN6V25DOVdTMGhTTmYtY3gtbTMwVHZnQ29mREJvQUNXNkVobHdMdnJFNUpF0gHiAUFVX3lxTE1sUWhoTDA5aGlOQTVnbGtYSlIxWFZsRGp4UkVGRTBRenlwMmM0bENjNzB4NGlUdUNjclRLUXVsemVQbmxDOXRyNkNPc3FjbWh5YnZGSFhEYUhqYWxZTmE5ckFxSXFfeFB0aWlPVGs3d01yTDhlMkx3Z2c4LXpEd05ZNGFYVmtGYXBmNTNGYmt0OGdhWFF0UkRJSEk0ZVp5UnM3ZWRwQjJ6cTNWbFRPb19idDkwNlZ6WVktMTduX0FFRml5QW9VXy1nSFVGcDZOb0tZVnZjdFVLS0dzYnNSamtkSnc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQS3JJRlhfNWxYTW56aF9Ib0hrUk5mekRGYmJBYUFJVzJTWGU3YjRsWlBfdzc1YjFpdEVwdXltMWFsYk5BM3dsc3B3VmY5OXdfazVCcnMtbms5YjJrelBSX3pVd19ZMUlFczBkUktzZWk1ZVphRDVVcGh1YVFYUjF5RVdDRk8wa1VUaUpsZGQ0LV9NY1RyWDltTDhB?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQa1pGWklHOThtSzZjVTRfajFFdXY2dVpyVFI1RnZ6b2JURmMzMWJWdFZ5TXhRTW53RENNSERrMWN6QVY1Rzc2SDRYdDgwNHhFWkdfbWxoRktTX2Z5VmllSWYwNmUwQjNpaHJIemktZGFmT0huRW9tNzR0QzQtLVlxNk12Xy1pVkRJV2xfVkFfTWJvOUFEd1hlbmlaQW5VX0hCWVQ1SFVNMHNBd3BDT1RQOGxwWUowZ0g2NzJvT3c3bVpVN3NjUHItSU9iTkh5bFF6QzRCb1l5SnpRQQ?oc=5
- https://news.google.com/rss/articles/CBMikgJBVV95cUxPakFhMkdXcWhNVmdMcUpvMk0xWnpTOTB1S0lweGtYYlVSQnN6NWhXZWpiQlVlb2Q1bHhaSGZKYkl3SXpXZDJobWlhZWNVU0VoQ0FuWldmWnc4RXhRQUszdS1nVDRSckJvYXlOTmNDQzRncGhyY21yYXYySkgyeUNxbURIN19WejNXOHpyUmhhcTdCSWN6OGF3dmQ4MDlYUUFDeEVoRE1yeXJzYUlad3NYUEdISldVYUJFZTlOUTVtdzJNUmRiRzlUQmhxRlp2MndkQnNOMzllRmItUzlTRWJhNm1STGh5T3FfYnM4SjdhLS1ZLTNxa09SSkI5TElNdGdRRzVnY3B3U2dielZKdUl2NVVB?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQek1rWWhPX0ZUeDloZDRlaXFMRXNxTjU5UzRRdW5ZTXl1N05KNW1CNHZHbzNxbjlLQUtPVmIySkIzMjViRTVMYmNpWjV0Q3Z0NVc4ZUxZX19UMDhQeFVDVl9QSGNYbGQwN2xOZjdwRVFYQ1NyME9VcndOd2JYT0E4T29oUlY1bjJ3QmR4ZnYwWmwyU29mejNici1odVBNQQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNbVNFWl9sY212ckZMdF96NV9Ob2JIUVB3RG9lb0dqUVFHQV9LSkthc1VXZFhkcTdNM3hCelk5ODdxMUtmRGdEbTF6NnluUV96OGJ4S2w3OTRzWWJpVF9CZ1UyWlpVTXZiNDluTkI1aVJuMUt1WEJNZDgtUnd2aHpreVIzNTIyY1hEQUxTWjRpc24wTnlLYnhMLU44Nk5TLWQzVDdDbDNiTGtRRmtt?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNQmRHNFcwdUEwZ0ZkX29DWXVpX3g0WkVjTG5WTXVxWUVjNkQ5RDNPaWlkOWM1WjNpRFIyNmduZlRyNkdkYjE3WU5DT2hib3JjR1U4SEVfSDJyRW5TNk9sNWhrRFE2WnNnN0NTcFFMZUIzVFh0N2wxYXhSOXJUbUFqMVRoaTNPQ01jd0F4UWpvYW9JSkdyZHAtOFlENnRmM2c?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzVyckkwUzdaUFF1eDUxOHpEY0wyRllrdHNIakZZQkJIWF9DT3c3eGVpXzNRRDFlWFhCZndTTHlnZWVDbEdTdDlxX3dSWnZPS2Q2a3JCVlJIY2Z4OG5XdmtnTDVPbDI5WC12UGF2MEltYy1JaU4zU1cyVzBBSzdlNkV6Y0lJcDlTUUpJXzF4WEhOMm1PNVJkWnVUejltQ1N1UWptZExyWDg2R1N1cWNIMG9ubVJ6eDg0cGdwUFhyZlczMUlpUVE?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOT0tCV1JkWnY2ZGdfYWNSenF6V29BRjFRLVN1a3hjQ2NteEJoaVU0RjFqaWpDVy1QeF92bGFuLTdNQl9oMUhpdDR4VHlZcF9QYmp6UUF2OXlDX0NwTnNNUHdxRUFCN085VEg5ZVRxTUJEU2hIVWxITGR5SURTRGxFSmJ6X0s3N2dYU3AxN24wRURUN1k3Qi1uY3pmeTBGR0U?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNSFlzZDh3d3ZHNC04UFlONVZsOUFqS1BFVW9MUVdGbW9HYUpLWDNzNm5GcVlEbGp2c2hVcXVPam5SWEtHM0Ftd2NyYzdiazRodVFUbk5hejAwWWpzLVdFVlBkY0stcFJzVk9kRHZDN280MlF0aXpReUd6LUFCdkZVeUc4T09NX09Gc1hSbkFBVGtFYjkteDNMN3VR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
