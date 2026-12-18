# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:00:13.660403+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 8, 'ai': 4, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 42.86%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1019.7000 |
| Return 1D (%) | 0.6107 |
| Return 1W (%) | -4.3720 |
| Return 1M (%) | -5.5612 |
| Return YTD (%) | 22.2869 |
| Return 1Y (%) | 22.2430 |
| Annualized volatility (%) | 20.2692 |
| Beta vs SPY | -0.1140 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.0961 |
| Downside deviation (rf=0, %) | 13.4994 |
| Sortino (rf=0) | 1.6458 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6503 |
| Correlation vs SPY | -0.0888 |
| Tracking error vs SPY (%) | 26.7823 |
| P/E (trailing) | 46.52 |
| P/B | 18.96 |
| EV/EBITDA | 29.77 |
| Revenue growth (%) | 12.60 |
| Forward P/E (estimate) | 40.68 |
| Gross margin (%) | 12.73 |
| Operating margin (%) | 3.84 |
| Return on equity (%) | 35.96 |
| Free cash flow yield (%) | 4.40 |
| MA50 | 1024.9359 |
| Close vs MA50 (%) | -0.5109 |
| MA200 | 959.0846 |
| Close vs MA200 (%) | 6.3201 |
| RSI (14, Wilder) | 39.3847 |
| MACD (12,26) | -1.3443 |
| MACD signal (9) | 11.5534 |
| MACD histogram | -12.8976 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1019.7000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6107 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.3720 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.5612 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 22.2869 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.2430 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.2692 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4994 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6458 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6503 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0888 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7823 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1140 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0961 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 40.6834 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7300 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.8410 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 35.9580 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.3977 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 46.5192 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.3847 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -12.8976 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.5109 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 6.3201 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Summary: Costco's Earnings Jumped 26%. Is the Stock a Buy Before 2027?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQOVk1MmVoMzNtUmctcFBZTGlVaElqZndLMXJHclh2ekZuenhYbzY3TGtvWWFxOU5JUEU1VTRxWG9wcmQwWjRZajlaenVDN2pmVk1QeXFpYzgyUnZaX0JXTmpkUUxyLTg1eEw5ZFJvXzZDb1p4MTlYeHZkdzBuSE1rSDFxck04bnJoQl9nT3RYcVJsdFM5ZTUydlRmUFFOUlNhUUE?oc=5>

### Costco (COST) Stock Cools As Q1 Results Meet Tariff And Valuation Risks
- Summary: Q1 earnings met expectations but tariff and valuation risks temper enthusiasm.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5>

## HEADWINDS

### Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Summary: Costco Stock Cools as Jefferies Downgrades on Valuation. How to Play COST Here.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQbG9xY0thMDJtQmRBRlVpUThrRnUxVDg3TDFYbFdoel9UdkFva2czYndOMzlwUmVNOXgtUkRTbHJxR0NWSnNLa29OZWNJaVNkb242Z19iSExIUnJZeTVJSjZVQ3B2cHJ5bUJVaEh3c3p6SFJjbXBkckhZbExlOUQwUHhYaGc4NC1DYkwyTXZvenFZQUJUdzVPVllZdmJ6dHpVR29HTXkyQQ?oc=5>

### Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Summary: Costco Stock Falls As Investors Digest Earnings Beat, Surging Sales
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5>

### Costco Stock Gets a Downgrade. Why Its Rally May Have Run Out of Road.
- Summary: Costco Stock Gets a Downgrade. Why Its Rally May Have Run Out of Road.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE9yNWFpbGc3OWo1ZGFJUmwydkFUUzNMR1pBZnRydXUwQUJmR2hvY1JXRkwxTGd6RGk5YXpiQWtRX0dTUHB4eW95QWlQUEpmTnlDcXVUUnM5TDZMdHc4OC1wVExtUTNjd1oyUjN6blVFS0stbTdLaGVzdnpn?oc=5>

## CATALYSTS

### Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Summary: Costco Just Reported Earnings. Is Now a Good Time to Buy the Stock?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNbVNFWl9sY212ckZMdF96NV9Ob2JIUVB3RG9lb0dqUVFHQV9LSkthc1VXZFhkcTdNM3hCelk5ODdxMUtmRGdEbTF6NnluUV96OGJ4S2w3OTRzWWJpVF9CZ1UyWlpVTXZiNDluTkI1aVJuMUt1WEJNZDgtUnd2aHpreVIzNTIyY1hEQUxTWjRpc24wTnlLYnhMLU44Nk5TLWQzVDdDbDNiTGtRRmtt?oc=5>

### Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Summary: Costco Stock Faces Reality Check After Worst Week Since May – Here’s What Analysts See Ahead
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQek1rWWhPX0ZUeDloZDRlaXFMRXNxTjU5UzRRdW5ZTXl1N05KNW1CNHZHbzNxbjlLQUtPVmIySkIzMjViRTVMYmNpWjV0Q3Z0NVc4ZUxZX19UMDhQeFVDVl9QSGNYbGQwN2xOZjdwRVFYQ1NyME9VcndOd2JYT0E4T29oUlY1bjJ3QmR4ZnYwWmwyU29mejNici1odVBNQQ?oc=5>

### Costco Remains A Favorite Dividend Growth Stock, Still A Sell At 46x Earnings (COST)
- Summary: Costco Remains A Favorite Dividend Growth Stock, Still A Sell At 46x Earnings (COST)
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT05GeTZTTTVxN3pXZjdJSlZWSnhkTFYwcGN4ZVI2VFlxV3dMdGlSc3FJM3NrVFFPWXlOc0RhLWtBQmlVMGNscFBPbVNBc0hPeko2Uk9jME9lV2JiTmp1dUlaQnpwY21ERmlMYVJldmp6WjdVZG1HeFJNOXZnanozZjc5VFp3a1ZDLTNxTjRWdWk4ZThCMXBZc2c3UExyYlNLcjZMTWJCc25jX0E?oc=5>

### Costco Is Launching Its Own Line of Prebiotic Sodas. What This Means for COST Stock.
- Summary: Costco Is Launching Its Own Line of Prebiotic Sodas. What This Means for COST Stock.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNdmI3cG53QnQ4aFVHX3hMdHdCUnNtSHZMY2xoNE0zR2p3UkVPQ2Y2NUFYYVlkblRmTUZKMWpqUjkwc2Z3TW9iakRqVTJMSWxBWi1lempGb2pPNmgxbF80Um8tQjR5akhnTC1SWWNUaWR4TXd3NWNlcG0zVFVNaGhqeUtXUkRiWldiWlZsVUN3cEtsZFBXN2JodDFtUFZIWmR0Rnc?oc=5>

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
| **COST** | **46.52** | **18.96** | **29.77** | **12.60** | **452,543,873,024.00 USD** | **22.24** |
| WMT | 43.52 | 9.71 | 22.39 | 5.20 | 951,166,631,936.00 USD | 4.73 |
| TGT | 15.57 | 4.02 | 9.99 | 7.10 | 73,882,992,640.00 USD | 71.26 |
| BJ | 18.94 | 4.93 | 14.18 | 17.50 | 11,884,873,728.00 USD | 2.52 |

Peers fetched as_of: 2026-12-17; COST reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-10
- Next expected earnings: 2027-03-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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
- https://news.google.com/rss/articles/CBMingFBVV95cUxPRkJfblB3MVRKNjVuWVZVUjN4ekcxb201c3Q5ekZRQzNPdGVMNmhJMmY4S05BMVRxNWdTamZRSVFzNDM1a2ExQnktOEJ6MHpBcGVLcDloYy10eHRTRVZaRzBkMHlJb2N1SEpCMWhWNEpPLXNwclYzeHlGNEtKcWdrb0FzV3ZLQ0ttSlU1cDBrSlhTVEgyV1VBaVRJSmJQZw?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOS1ZjdkdVeHpmemlhcDRFdmtOdl90TEg1Ymk5OWZXampnVmdNQXJmbTdRb3h3Q25qOUxqQ3NybU5Hbmp5Zk5takFtRTduWlEzLVRwQ2JjV0hFUDV4ZXN4WkNpMWJzQzFDSzhURE4xMmZvY0Nfc2hzTE94eTNEalIwWEhtWTVkUENjaEJyOVBTUTI0MVRsN0E?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQbG9xY0thMDJtQmRBRlVpUThrRnUxVDg3TDFYbFdoel9UdkFva2czYndOMzlwUmVNOXgtUkRTbHJxR0NWSnNLa29OZWNJaVNkb242Z19iSExIUnJZeTVJSjZVQ3B2cHJ5bUJVaEh3c3p6SFJjbXBkckhZbExlOUQwUHhYaGc4NC1DYkwyTXZvenFZQUJUdzVPVllZdmJ6dHpVR29HTXkyQQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNRHhQRjM2OFp2NjFsbl9GdnBtOHdJWThaak5EMXRPWjZSaGYyNlptVGxBNkJTWlpkTlpBM2t0OXEzZ1RfdldacnR3WTlqeGdrdTBpVnBKV095M292ai1TdFlwZzBYSmZrc1VEdy15THRDYkY5eV8wYjRmYXBQVWV6dlNWN0NocDktLXNheG1EazBjc3oy?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE9yNWFpbGc3OWo1ZGFJUmwydkFUUzNMR1pBZnRydXUwQUJmR2hvY1JXRkwxTGd6RGk5YXpiQWtRX0dTUHB4eW95QWlQUEpmTnlDcXVUUnM5TDZMdHc4OC1wVExtUTNjd1oyUjN6blVFS0stbTdLaGVzdnpn?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNbVNFWl9sY212ckZMdF96NV9Ob2JIUVB3RG9lb0dqUVFHQV9LSkthc1VXZFhkcTdNM3hCelk5ODdxMUtmRGdEbTF6NnluUV96OGJ4S2w3OTRzWWJpVF9CZ1UyWlpVTXZiNDluTkI1aVJuMUt1WEJNZDgtUnd2aHpreVIzNTIyY1hEQUxTWjRpc24wTnlLYnhMLU44Nk5TLWQzVDdDbDNiTGtRRmtt?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNc01kcjgyRFNDUXoyQ0VoOTJjTnpvMDlfNW1vZmx4c3ROVzkzNnNuWGJHaXRLVlN0MFBzdVhTRjJzMld3Q0RoRVQyQ0xuUnVCSmwxRkpVUVRXcGpjVHBFcXBKdVFBSEFrWVZ5VzFKZG1PaTNCYmt2UTN0WGdobHRQeElLWFNtWTI3anpoYVhRU0RlZ1hRUWY2ZldUc3JabHhPZkp1U3d3UFlKMXU3YVpZOTR1dlBJb3M5UEJpOUZINEl0UjV4N2U3aTNtTTdNeDhFYnZ0aExBT2JpZ3hnTWhCa1RyZ0w?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQek1rWWhPX0ZUeDloZDRlaXFMRXNxTjU5UzRRdW5ZTXl1N05KNW1CNHZHbzNxbjlLQUtPVmIySkIzMjViRTVMYmNpWjV0Q3Z0NVc4ZUxZX19UMDhQeFVDVl9QSGNYbGQwN2xOZjdwRVFYQ1NyME9VcndOd2JYT0E4T29oUlY1bjJ3QmR4ZnYwWmwyU29mejNici1odVBNQQ?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxPeUpGVndXY3FIbHBhU0syNVUtWTBfcktjcV8xTUM4Ym43UE9FTl9xWVdwNndKbllTRTN0cWR4WTI0aWRMdjAzeGozVkNyaXhydnRsSDZnY3A0M3lZMjRoQWdHWjZBX3l2d2c5MEtCbldfM2FiZEdaaXlWQW1UTHl2TjJic1NicngwVWtCZFEtb2FuTjlMUHdBNUxOM2sxTFR5bThzZnFhaURNa09pMEFnb0k4YTFLS3VadWEwZm9GcGIwLWEyMl9jSmY2SGx3MXV0OGhSYlJVSkMtRTExTmFDLXNYMXZHdw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPT05GeTZTTTVxN3pXZjdJSlZWSnhkTFYwcGN4ZVI2VFlxV3dMdGlSc3FJM3NrVFFPWXlOc0RhLWtBQmlVMGNscFBPbVNBc0hPeko2Uk9jME9lV2JiTmp1dUlaQnpwY21ERmlMYVJldmp6WjdVZG1HeFJNOXZnanozZjc5VFp3a1ZDLTNxTjRWdWk4ZThCMXBZc2c3UExyYlNLcjZMTWJCc25jX0E?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNdmI3cG53QnQ4aFVHX3hMdHdCUnNtSHZMY2xoNE0zR2p3UkVPQ2Y2NUFYYVlkblRmTUZKMWpqUjkwc2Z3TW9iakRqVTJMSWxBWi1lempGb2pPNmgxbF80Um8tQjR5akhnTC1SWWNUaWR4TXd3NWNlcG0zVFVNaGhqeUtXUkRiWldiWlZsVUN3cEtsZFBXN2JodDFtUFZIWmR0Rnc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQZzVyckkwUzdaUFF1eDUxOHpEY0wyRllrdHNIakZZQkJIWF9DT3c3eGVpXzNRRDFlWFhCZndTTHlnZWVDbEdTdDlxX3dSWnZPS2Q2a3JCVlJIY2Z4OG5XdmtnTDVPbDI5WC12UGF2MEltYy1JaU4zU1cyVzBBSzdlNkV6Y0lJcDlTUUpJXzF4WEhOMm1PNVJkWnVUejltQ1N1UWptZExyWDg2R1N1cWNIMG9ubVJ6eDg0cGdwUFhyZlczMUlpUVE?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOT0tCV1JkWnY2ZGdfYWNSenF6V29BRjFRLVN1a3hjQ2NteEJoaVU0RjFqaWpDVy1QeF92bGFuLTdNQl9oMUhpdDR4VHlZcF9QYmp6UUF2OXlDX0NwTnNNUHdxRUFCN085VEg5ZVRxTUJEU2hIVWxITGR5SURTRGxFSmJ6X0s3N2dYU3AxN24wRURUN1k3Qi1uY3pmeTBGR0U?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNSFlzZDh3d3ZHNC04UFlONVZsOUFqS1BFVW9MUVdGbW9HYUpLWDNzNm5GcVlEbGp2c2hVcXVPam5SWEtHM0Ftd2NyYzdiazRodVFUbk5hejAwWWpzLVdFVlBkY0stcFJzVk9kRHZDN280MlF0aXpReUd6LUFCdkZVeUc4T09NX09Gc1hSbkFBVGtFYjkteDNMN3VR?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
