# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:07:28.439390+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 0, 'ai': 14, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 14 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 462.1700 |
| Return 1D (%) | 0.0715 |
| Return 1W (%) | 0.4259 |
| Return 1M (%) | -5.1375 |
| Return YTD (%) | -3.6432 |
| Return 1Y (%) | -4.4062 |
| Annualized volatility (%) | 35.2639 |
| Beta vs SPY | 0.9726 |
| Max drawdown (%) | -27.2993 |
| Sharpe (rf=0) | 0.0448 |
| Downside deviation (rf=0, %) | 22.8483 |
| Sortino (rf=0) | 0.0691 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4380 |
| Tracking error vs SPY (%) | 31.7038 |
| P/E (trailing) | 24.12 |
| P/B | 7.30 |
| EV/EBITDA | 17.02 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.08 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 490.9226 |
| Close vs MA50 (%) | -5.8568 |
| MA200 | 450.0634 |
| Close vs MA200 (%) | 2.6900 |
| RSI (14, Wilder) | 47.7373 |
| MACD (12,26) | -7.5706 |
| MACD signal (9) | -12.2298 |
| MACD histogram | 4.6591 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 462.1700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0715 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.4259 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.1375 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.6432 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.4062 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.2639 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8483 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0691 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4380 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7038 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9726 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.2993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0448 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.0760 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0872 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.1216 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.7373 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.6591 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.8568 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.6900 -> Slightly above the moving-average trend level.

## TAILWINDS

### Why Microsoft (MSFT) Outpaced the Stock Market Today
- Summary: Microsoft's stock outperformed the broader market, indicating strong investor confidence and positive market sentiment.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5>

### Better-Than-Expected Earnings Reaffirm Growth Prospects in Microsoft Corp. (MSFT)
- Summary: Microsoft reported better-than-expected earnings, reinforcing growth outlook.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5>

### Why Is Microsoft Stock Up? MSFT Rises 1.4% as Tech Climbs (Dec 24)
- Summary: Microsoft shares rise 1.4% as broader tech sector gains, indicating positive market sentiment.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOZGhjS3lnWl9vUDlyZm1TZEZPdFdtME1jWmkzLUItelBqeXpSaURDUXpSbTVVdm1ES2N4ZkhjMGxzT0xRelBiU2hpY201a2xHZXdxRjFkc2pGaWV0S3Y0MldRUUx3V1FsWHRYNlN0Nm80eVZ4Tk40TEcyS2JOdU8tU1ZrbkM?oc=5>

### “A Battle Between Humanity and AI” in 2027? Microsoft Stock (NASDAQ:MSFT) Notches Up
- Summary: Microsoft stock rises amid AI hype, indicating positive market sentiment.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOTElRWUZZSENkY2R3MVJPaDBEZElfdzRvdFlsV21HOUJRT3Baa3VqdkxvQUVTTl9BSTBEdjJyWmJhaXFscUxRb0tXd2dOSkdmbW1MakpCaUk5Y2FtSjRvQjZyT1NDNkNua3JxU1RSeVRHb0Jsd1lpZ0l3a2MyeGhjMlJFYXlLaVVfSzU1a3ZkRUoycHIwSlMxZTM5ai10MlpZVHF6dENCa1B3NVV0?oc=5>

### Microsoft’s AI Monetization Push Is Gaining Momentum. Hedge Funds Are Taking Notice
- Summary: Microsoft is accelerating AI monetization, attracting hedge fund interest.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPSzFUdF9YX0RQQWVidVJpaG55dmt4R2c2Z3NmM3RfdWtqc0VQdnlWYlFRMlo5NDFJOVZZVThpcXMzQURncFZWSlBlQTF1MzVrd1NWQ21pZE83ZWZDQlBzdUZZa2NKckhGRWJrNVkxbFdnSnNMODdHczJkaXRfQXNKQ2FwMU8ySXZQa0F4OVZMbFZ5d3JOa0RPampfSi1ONmJYY1QtVQ?oc=5>

## HEADWINDS

### Microsoft Stock Dips Amid SpaceX Spending Forecast: What's Going On? - Microsoft (NASDAQ:MSFT)
- Summary: Microsoft shares dip following SpaceX's spending forecast, suggesting market concerns over related costs.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQdDF2Rk81dFc2TGdlTS1CQmJ5Yk1fb1I4YUlyVkpTVlNpZmstQV9TSG90YWlVeHNpeTg4MXdTZUhmTE1Oa0dDd3ByczRnVC12MkY5aVdjbHVSNmRCUDBHWVI1ODlPakRUNHRjZkhpQTNDN0dXR21iWXB2ejJDdFZwRlNFaERtQjlNNkJLX19FT3RQcVYxd0JtVFFmdlhESHBsTUd0STV4NkFXMUZ0QlZLSWxsQ3FROF9WRHBnYkMtRUNHTjZO?oc=5>

### Microsoft's Own Leaders Are Worried About AI. Should Stock Investors Be?
- Summary: Leadership concerns about AI pose potential risks to Microsoft’s outlook.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMib0FVX3lxTE95blhvT2M3QVkwZ2ZIdHR2aU5EWVpTbHlwNTN1R09wSlgtYmtMbk9SRTAxVUdKdXFEaWhlZW51M0JDdXVEaUZIc0NhNjRpVVZ3cTB0eFh6TTZDYllNYTJnR1NkZzBoekRfcTRCQVowTQ?oc=5>

### ETFs Are Net Sellers of Microsoft (MSFT) on Dec. 28
- Summary: ETFs are selling Microsoft shares, indicating negative sentiment.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPUWMzb1VqczJxZGhQSWtJQnFIemd3NGZuODJmUmdlOVEwLTlYb2E1WjdDM3lXU2JoRWdscG5CaGV4Qmd1YkgwMU9zcTZPQ2dpZ0k1V3R2MzdPVDhHU2FfNTRoMkxxTng4Nldmb0lNcERGVzNsaHV5X2RoT2tybHZpcUx1QjRSRmRacE5ncXh1c3M?oc=5>

## CATALYSTS

### 7 Green Days In A Row: Microsoft Stock Is Up 11%
- Summary: Microsoft stock rose 11% over seven days, indicating strong short‑term momentum.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5>

### Microsoft Fell By 10% In 3 Months: Wells Fargo Expects 60% Growth From Here
- Summary: Microsoft’s share price dropped 10% over three months, while Wells Fargo forecasts 60% growth ahead.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi7gFBVV95cUxOeVhFUG5mWWI0VzNCRmtCeFpqenhWSEk2M1FfOFp5aHhocXVza2pXdUpZSGxtNXNBN0xDVmpsTGoxd1gybkxOOHlNdVJUWnh3bDcwMGh6M3RacWtOZ1V1MW1UekFWUGpDbnJQVlpQUlhvMmFVVG56OVN0azBEdHhWY09Hbktyb1N0U3JuX1NaUVQyZ3lMMDJqek1DeF9nTDcxOW9oY25BTVh5eHk2WmJMbmRDXy1sRm9CbHAydXg1WnVzZXpJQTBzV09uVGJvTmJVWkUyaGUwWFZHRllNd1NNY29udURnVmhsM25qa2ln?oc=5>

### Will Dividends and Buybacks Keep Microsoft Stock Appealing Amid Capex?
- Summary: Microsoft may continue dividends and buybacks to attract investors amid capital expenditures.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQS3JyMEI2QWF6OENOOVY4VjNRdFZoZ01penZzYjhweUU3UTZYWW9iaDZ5T1ZtSVZUMkJyeWV5Vk9xNjVPM0FEV3pjcVh4TDFPdlNnVU44R3NjMHltMFNUeHVlcE5abVNxTjZvMHRMM1ZubUt3NXp0dnJhR3Z3MG1lT2pZMUdaT2VDUWhoNjZWX2dhaldVRTViSmRFMEhobkJFdjdF?oc=5>

### Can Azure Lift Microsoft Stock as Cloud Growth Faces Scrutiny?
- Summary: Azure’s performance could drive future stock gains amid scrutiny.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOcUY4ZndyTEFsWmc0Nk96Vi1PeWhrOFdadTFPTHFoZkJiOGg2WG81enRsQkVZUmhLMEhHUTd6Z2xiT0NoRXpmTzZST1VBV1dSaXI5RUFjZ3ZVSHdYVF9KeVF5UDBGVWdNeVdBQnU4bW1vMDZ2MHZuYWNoWUZESzY3QUltRU5RWWRlbGhvVWY3OTVYeE9vYlVWMFNDNUM5MXh3ci1xcXc3RThxOHdGVUNSU0V3YTk1WHhL?oc=5>

### Microsoft, Palantir, Apple, CrowdStrike and Amazon are Dan Ives’ top tech picks for 2027 (MSFT)
- Summary: Analyst Dan Ives names Microsoft among top tech picks for 2027.
- Date: 2026-12-30 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOaFdWTHpoeUdhQ0hBZDFLLWV2VXZkRnpCYTF6UG5aMTlpSjN0N3QyWDJrRUpMZlBrd3hDWkpHWXI3VzExX3RQWjJzdHZaNlhLbF9iTWlfNTR2NnhqRmZjekJLWXNPOVBQUDNxMWN2WjZRNnVwUTV1VzZFQXpaTkpub0hIQ1NLd1FkOTdVd3F2bEcwdWV2aF9CV1kzTld1TEZjRktLRUczQlJJUVE4aEM5cG9oTGtNblB6VDFMVDF3TQ?oc=5>

## RISKS

### Microsoft's Valuation Has Compressed For Good Reason (NASDAQ:MSFT)
- Summary: Valuation compression may signal downside risk for investors.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOcURMQzVLUHdwemZrekozR3RpS1FGQ0dwWkp4RWZ5V2VnWEw4UXdWeUpVdFNVQTV0dlY2dlpoVERLdVA0MHZqaU1JZlNVdHQwOUJTSDlpZklaZTNtV21tWHVJSUVnSjBhWXotXzZ5VTJBOHlRQlo3NnlvVzd4WlQ3S0x6dlZ1TnI0RnF2MUFkN0dVV2tSb2hv?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.12** | **7.30** | **17.02** | **18.80** | **3,432,164,360,192.00 USD** | **-4.41** |
| ORCL | 19.35 | 4.67 | 12.98 | 37.60 | 356,076,093,440.00 USD | -41.72 |
| GOOGL | 14.73 | 5.26 | 18.17 | 24.70 | 3,467,522,342,912.00 USD | -9.89 |
| AMZN | 21.98 | 4.79 | 17.04 | 12.10 | 2,939,443,478,528.00 USD | 16.91 |

Peers fetched as_of: 2026-12-30; MSFT reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOZGhjS3lnWl9vUDlyZm1TZEZPdFdtME1jWmkzLUItelBqeXpSaURDUXpSbTVVdm1ES2N4ZkhjMGxzT0xRelBiU2hpY201a2xHZXdxRjFkc2pGaWV0S3Y0MldRUUx3V1FsWHRYNlN0Nm80eVZ4Tk40TEcyS2JOdU8tU1ZrbkM?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOTElRWUZZSENkY2R3MVJPaDBEZElfdzRvdFlsV21HOUJRT3Baa3VqdkxvQUVTTl9BSTBEdjJyWmJhaXFscUxRb0tXd2dOSkdmbW1MakpCaUk5Y2FtSjRvQjZyT1NDNkNua3JxU1RSeVRHb0Jsd1lpZ0l3a2MyeGhjMlJFYXlLaVVfSzU1a3ZkRUoycHIwSlMxZTM5ai10MlpZVHF6dENCa1B3NVV0?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPSzFUdF9YX0RQQWVidVJpaG55dmt4R2c2Z3NmM3RfdWtqc0VQdnlWYlFRMlo5NDFJOVZZVThpcXMzQURncFZWSlBlQTF1MzVrd1NWQ21pZE83ZWZDQlBzdUZZa2NKckhGRWJrNVkxbFdnSnNMODdHczJkaXRfQXNKQ2FwMU8ySXZQa0F4OVZMbFZ5d3JOa0RPampfSi1ONmJYY1QtVQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQdDF2Rk81dFc2TGdlTS1CQmJ5Yk1fb1I4YUlyVkpTVlNpZmstQV9TSG90YWlVeHNpeTg4MXdTZUhmTE1Oa0dDd3ByczRnVC12MkY5aVdjbHVSNmRCUDBHWVI1ODlPakRUNHRjZkhpQTNDN0dXR21iWXB2ejJDdFZwRlNFaERtQjlNNkJLX19FT3RQcVYxd0JtVFFmdlhESHBsTUd0STV4NkFXMUZ0QlZLSWxsQ3FROF9WRHBnYkMtRUNHTjZO?oc=5
- https://news.google.com/rss/articles/CBMib0FVX3lxTE95blhvT2M3QVkwZ2ZIdHR2aU5EWVpTbHlwNTN1R09wSlgtYmtMbk9SRTAxVUdKdXFEaWhlZW51M0JDdXVEaUZIc0NhNjRpVVZ3cTB0eFh6TTZDYllNYTJnR1NkZzBoekRfcTRCQVowTQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPUWMzb1VqczJxZGhQSWtJQnFIemd3NGZuODJmUmdlOVEwLTlYb2E1WjdDM3lXU2JoRWdscG5CaGV4Qmd1YkgwMU9zcTZPQ2dpZ0k1V3R2MzdPVDhHU2FfNTRoMkxxTng4Nldmb0lNcERGVzNsaHV5X2RoT2tybHZpcUx1QjRSRmRacE5ncXh1c3M?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5
- https://news.google.com/rss/articles/CBMi7gFBVV95cUxOeVhFUG5mWWI0VzNCRmtCeFpqenhWSEk2M1FfOFp5aHhocXVza2pXdUpZSGxtNXNBN0xDVmpsTGoxd1gybkxOOHlNdVJUWnh3bDcwMGh6M3RacWtOZ1V1MW1UekFWUGpDbnJQVlpQUlhvMmFVVG56OVN0azBEdHhWY09Hbktyb1N0U3JuX1NaUVQyZ3lMMDJqek1DeF9nTDcxOW9oY25BTVh5eHk2WmJMbmRDXy1sRm9CbHAydXg1WnVzZXpJQTBzV09uVGJvTmJVWkUyaGUwWFZHRllNd1NNY29udURnVmhsM25qa2ln?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQS3JyMEI2QWF6OENOOVY4VjNRdFZoZ01penZzYjhweUU3UTZYWW9iaDZ5T1ZtSVZUMkJyeWV5Vk9xNjVPM0FEV3pjcVh4TDFPdlNnVU44R3NjMHltMFNUeHVlcE5abVNxTjZvMHRMM1ZubUt3NXp0dnJhR3Z3MG1lT2pZMUdaT2VDUWhoNjZWX2dhaldVRTViSmRFMEhobkJFdjdF?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOcUY4ZndyTEFsWmc0Nk96Vi1PeWhrOFdadTFPTHFoZkJiOGg2WG81enRsQkVZUmhLMEhHUTd6Z2xiT0NoRXpmTzZST1VBV1dSaXI5RUFjZ3ZVSHdYVF9KeVF5UDBGVWdNeVdBQnU4bW1vMDZ2MHZuYWNoWUZESzY3QUltRU5RWWRlbGhvVWY3OTVYeE9vYlVWMFNDNUM5MXh3ci1xcXc3RThxOHdGVUNSU0V3YTk1WHhL?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOaFdWTHpoeUdhQ0hBZDFLLWV2VXZkRnpCYTF6UG5aMTlpSjN0N3QyWDJrRUpMZlBrd3hDWkpHWXI3VzExX3RQWjJzdHZaNlhLbF9iTWlfNTR2NnhqRmZjekJLWXNPOVBQUDNxMWN2WjZRNnVwUTV1VzZFQXpaTkpub0hIQ1NLd1FkOTdVd3F2bEcwdWV2aF9CV1kzTld1TEZjRktLRUczQlJJUVE4aEM5cG9oTGtNblB6VDFMVDF3TQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOcURMQzVLUHdwemZrekozR3RpS1FGQ0dwWkp4RWZ5V2VnWEw4UXdWeUpVdFNVQTV0dlY2dlpoVERLdVA0MHZqaU1JZlNVdHQwOUJTSDlpZklaZTNtV21tWHVJSUVnSjBhWXotXzZ5VTJBOHlRQlo3NnlvVzd4WlQ3S0x6dlZ1TnI0RnF2MUFkN0dVV2tSb2hv?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
