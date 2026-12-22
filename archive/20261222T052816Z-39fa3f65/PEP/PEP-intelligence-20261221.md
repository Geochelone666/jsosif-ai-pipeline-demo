# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:41:00.403762+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 14, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 5, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 15 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 136.8300 |
| Return 1D (%) | -1.8225 |
| Return 1W (%) | -1.4264 |
| Return 1M (%) | -1.5959 |
| Return YTD (%) | -0.7058 |
| Return 1Y (%) | -3.8155 |
| Annualized volatility (%) | 22.3523 |
| Beta vs SPY | -0.1291 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | -0.0305 |
| Downside deviation (rf=0, %) | 15.0923 |
| Sortino (rf=0) | -0.0452 |
| Historical VaR 95% (1D, %) | 2.2257 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.0916 |
| Tracking error vs SPY (%) | 28.5628 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
| MA50 | 136.9263 |
| Close vs MA50 (%) | -0.0703 |
| MA200 | 139.6856 |
| Close vs MA200 (%) | -2.0443 |
| RSI (14, Wilder) | 47.9577 |
| MACD (12,26) | -0.2711 |
| MACD signal (9) | -0.0847 |
| MACD histogram | -0.1864 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 136.8300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.8225 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.4264 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.5959 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -0.7058 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.8155 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.3523 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 15.0923 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0452 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2257 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0916 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.5628 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1291 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0305 -> Negative risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.9577 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1864 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.0703 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.0443 -> Slightly below the moving-average trend level.

## TAILWINDS

### PepsiCo (PEP) Stock Could Trade At A Discount On Its 7% Slide
- Summary: Analysts suggest PEP may trade at a discount following a 7% decline, indicating potential undervaluation.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQakZtc1p4bkwyWGJ3STJHZkVBMENjdmp1bzg0Y0ZPWC0wTHlndnk0SXBwdDlic1lsLU9sRkh6UUlRbVphVldwNlFWLW9RZzUyc0NDRUM3Vmw3Q19wckQxRGdmU2tTQ1ZDeXpndFk1VG9HT29BeUVBV1ROcm43Zzhwd1RONGdOeXE4STFsM2hSWndRM0N6dXVwSnhB?oc=5>

### Coca-Cola or PepsiCo? Here's What $10,000 Invested in Each Could Be Worth by December 2027.
- Summary: Projected returns for $10,000 invested in PEP versus Coke through Dec 2027, highlighting potential upside.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPNXp3UElRRWoyeFNvUEEyV3JzZUpwbGloWElIdlBlcmQ5QXNPX205TUc1ZllVcFVMYThTNjFnRzdOanZnaEVwSk5xZWVxY0tjRWpnVm1oVHhxQWJvTWNuczZEZ3Y0NE54YURhQ0djeFliUzZYRzZvYmh2YU01eFJkSDF6QVNfRXAtYllRUjdvWVdlU0o2c01JS1d5a3V4ZDN1WlR6dWpTSUhnb25SV193Z0c5NGY5VmRsRmNPRjZiSzRLUmd0SUJPb2gzV09QZEU?oc=5>

### Coke Is Crushing Pepsi in 2026. Which Stock Should You Own in 2027?
- Summary: Comparison of Coke and PEP performance in 2026, advising investors on 2027 holdings.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNc2d4OXZKc1A3Smhtb0JZNWdHcTZ3UWRrRWpoQlB1Sjl5SEU2enRVVEZiNGVfdFhsTy1BVlNEdkhMNHB5SFhublA0eFFTc0JjYVh1NFdsZ1FfNFg5YVlHaWktVTFLN2ZyNFBCM0k0aEtrU2RRQnlrcEZVYTcyVFpwQUFjd1BoZjJrcU5ILTRpdnJjaVBzOW5NRGtVcXVwSkVsVTFqVkpyQUt3cmY2M1E?oc=5>

### Is PepsiCo (PEP) Fairly Valued On Elliott Pressure And CEO Change Talk?
- Summary: Examines PEP valuation amid Elliott Investment Group pressure and CEO transition rumors.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxOWl9yR3FXR1pSNTc5SkZsWS1OUDRDUlFCTEVvVFdGMXhNQ2VpZm1rYV9na3pKRllqWk9XQ1ExNHFWZWF1d0dOeWRheFBZcDlRQXNJeGVpMm4wUG9lQ2c0OU5MWEM4Wk9oN1VmaDYwYWg5NnZzQnYtRFNEMjdjbGFoU3l4bUY0WlZDYl9MenN1bWpiSlhuSFpSMFVrVTg2eVdQNWV0UWx3LXotY2xacVZ3MzBuVVYySVRUWFBVM2lqcVVXNm40NVdoaThYYTVibk5XU3BGONIB2gFBVV95cUxQVy1YUXc2cUd0UVBSeDVqV19LZm0xVHhzVW5WQV96VkZDQ3hEaXBlX3d2S0dUeEdjczJpcU5DVWtGU2lLY01RTnU1ZWdTUVhIcUVPVFB0RXJLZWNPQ3E2V1RRdm5jT3R1ZjVNamt4dnRGd1VoUjZ1YnpNQkNhaWRueE1wZ1pCc0FWR0Z1aDlZLUJickM0RTE4eE1sZHl5akU5ODB3Ql9wbDZRM0NfcDFuZkozS25tRFJha19WdHZwUHRMcl9Fb3RQQVlYV2ZhbHdKdTA1X21NaHFBZw?oc=5>

### PepsiCo Stock: 3 Things to Know Before You Buy in 2027
- Summary: Key considerations for investors planning to purchase PEP shares in 2027.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPWUFWSjZCaTI0WmJsRkkzbUhUTFQxSEVUdlBDZldqcWlDMUVmdVI0UmpzUTc1eDhGZUdQRlFNQWpoRk1ab2wzczRzaGlrcUpsOVJYaGkzSmlNZ1V2VG5XQWJEbVhMQ2RNUjkxb0lZRVlJRlZReWFBOUQ4M1ZyYnc1SjRiSEw0d2JxTkkwZ2U4YTZWWXlwMlktNWlTMzg?oc=5>

## HEADWINDS

### PepsiCo (NASDAQ:PEP) Stock Falls 1.8% - Here's What Happened
- Summary: PepsiCo (NASDAQ:PEP) Stock Falls 1.8% - Here's What Happened
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNWGFwdEZWbUt6bFlTZFNORE1mTkIzcjlGZ0lMMjJGV2h6Rkh2aF9LdlpSUHI0V3llcjA1OHROWGdmbXRfaTJkd1YzRk9NbWRUUWkzN3dkRG5HemZ1UmJpSGgtbUFIWTBRaWdrenkyV0FVVGMwcG5ObWV1dHE4Z1o3N2Y1OXRfQ1JVOTk1VHA4RWJfVmRYZnNJazFqRmRsVVFDR0JGLUtXV0ZWUkxXbnVTclZCcw?oc=5>

### Activist investor Elliott ramps up pressure on PepsiCo, WSJ reports
- Summary: Elliott’s increased pressure may lead to management changes or shareholder disputes.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQcTlUcjRJSENWa3JqcnJyS1dacUpnRFdRQS0wYXZUQlA1VUVmRlFabGlQMXFaZ21uMkl3a3lSX2Z4NFI0T2xZdEtSSmVIQVhmbUNOR3RqX2s3cnJmSks1NDZlOEFIZnlaR3MxeWZQOGRmYk9tRXltSUFWVGVER3hySV9UWVB2N2ZDOHExVU1mUUpMbVNjbHJDLUUtMFZILV80Nld1akxmMVhZTVFZR2s0NEgtMUJmZGNMbzlWeUdycmJKZw?oc=5>

## CATALYSTS

### What Will Decide PepsiCo Stock Before Spring
- Summary: Analysts discuss factors influencing PepsiCo’s stock performance ahead of spring, focusing on earnings outlook and market conditions.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOWEtLQTh3cEtka3RlT2pYTEFOZmx4anlnbm9IeTlhNlZrZ21TZXdwMXduNVEwSGV0NVBVa0MzZ2pJS21WbEVqbmlCYi13dXFjSmlNLTh2X0VNSUpCTlprNzdENFNJUFZpM2JiNEtUQ0dtVnBramt4TlNXSXQyY3YxR0pyU1BXOGlNb0VRdmw5YmpYaU9vcjFHdEMxREpQQ3BnTk0wY25Waw?oc=5>

### Activist Elliott increasing pressure on PepsiCo - WSJ (PEP)
- Summary: Elliott Management intensifies its campaign against PepsiCo, seeking changes in governance and strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPMGxHLXRpbVlKaHZyVllJeWxJR0J4eWItSk9Yek9TTk5Cek8zT0xHRTgwcEF3Wjh4RjdOZkpFVXc3UVdWTjItMTBMSks0d3NsSkxpaVlJdUppNy1Hdk4zcmhnWlFvdUlRRElLU1RjQ0g5V1l3aHFvenNZeTFuWWRWYV9RUzFfZWR1U1dUeEZsRnYtOVE?oc=5>

### PepsiCo (PEP) Stock May Trade Below Fair Value After CEO Review
- Summary: Post-CEO review, analysts predict PepsiCo shares could trade below fair value due to perceived undervaluation.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxONzVfYnNtVkQ5UlctNWttVDFOZDFTdFVFN3JyN0YycWhQclVacHFfaHNlLWI1c1VTdUhQZDJmd0sxb3lTWjNFOFV5TFduX3ZteWltU1R6M096a0c1VmdZcnpzTUc3akJRVXk3a0pDZlFheXdhOGxPUU5TOFNHNkUwUjZ0RFdGZF8tWEVzdEJiRS1JNkxrQnBET1B1eGpZZ2pYOTlEN19VZEk4Wk9IY2hiNHVVcUFmb3Jxak8tUnZlYnUzUzBpVS1hSmxHaTgyeFd4enllUNIB2gFBVV95cUxPMVZQUVNnWEV0RzRaZU04RmVkem9PcVk0bVdxeWlZR3NtT3BrWXBSWl85Rjk5SFl3cm5Bazc0bEExX3hwNGFobUR1UDhFellsb0lNMVRYZnl0cHRKenA1LThQNDY3RDJJbzVUNnRXUks3U0hfeDJFXzBicTRQandPb1RtNHFrXzE0aUNCblRNUlBnT01ncmNFcm9xb1pQblRBLS1sRDFZcnRtRkd1OXBUQlF5enBORnprdnFpZjhwbWkyWnI1MnFmMkU1WWNRVUtlWGtiQm45R2RnQQ?oc=5>

### PEP Stock: Elliott Escalates PepsiCo Campaign, CEO Review
- Summary: Elliott escalates pressure while a CEO review is underway, signaling potential strategic shifts at PepsiCo.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNVDdlNENUcDRHVHRuUk11S0dBaFNoQnNZcV9walpJSFkzZ3VSVzNYZzZlTXdsdjZOQWR3NkVvdzIwMHg3Z0VWSGpoNm9ZZzF2MlJ3MVppMW1wdm9oMW9GbVVuYUlQQ0xBbW5fNmZrRDRRdmV1OXpOZjdoejZ1OUJCUFVJc0R3NmpKcW9DNi0yMUlXUlA4a0ZTbndR?oc=5>

### BTIG Research initiated coverage on PepsiCo
- Summary: BTIG Research has started covering PepsiCo, potentially influencing investor perception and valuation.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOVFE0NFpDQUk4VFVWUHJzYW9EWHZBdnRfcC1NNzdneHRneWota1ZvUEg1Zk9BNXBmNC1jMFNTeUZ6T2VPb2haWUFzNmZDWk05aF9mX1hQQ3VXanRsM3JNbzhSNmJnY2xEeDdRZXl4SUdtT1d5QTNHc0plbmtNNmRDMXlhcWtpd3g1TVo5YmczMA?oc=5>

### A stock slump, an activist, and the CEO’s wife in meetings: PepsiCo’s succession question gets urgent
- Summary: PepsiCo faces urgent succession concerns amid stock slump and activist pressure, prompting leadership discussions.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTy0tMHdOMG1lUFdMcjJHWEFnVmVqNW40TlczbzZ2elVZRVA2MlE0dmdXd3FOYW5TalNIT1ZNdnRWSS1iam5LYnhVN19hTGNsOWZtY0N4VUNJaGd4b3hETTNRSTJ4SzhMeFh6bkhmZjN3cVYzclhlOXJDOXZXNkJ2VFpTOExnSFlpcEhR?oc=5>

## RISKS

### Is PepsiCo's CEO on his way out? Here's what we know
- Summary: Potential CEO departure raises uncertainty about PepsiCo's leadership stability.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOSDd4TkNwMHM1M0dSckxyb2llLW5kYzFBT25iNUNxQ0JubDlGTVJBSWZqQWZWcnR2VTVvTEJKNlFZellNdGwwT3FzT21hMlhmaVA1MGVwcHQ4dm1Gc1g3NEVnWFI2MGVIQ3JSZUVXcV9wWmV1RG5xMzlwaXZ6cE1nOGVNbEw5ZFJmLUR6UVR3SFRfY0hEbHY4?oc=5>

### PepsiCo rises as potential leadership change puts turnaround in focus
- Summary: Potential leadership change could drive turnaround, high impact.
- Date: 2026-12-14 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **-3.82** |
| KO | N/A | N/A | N/A | N/A | N/A unknown currency | 35.75 |
| MNST | N/A | N/A | N/A | N/A | N/A unknown currency | 14.27 |
| KDP | N/A | N/A | N/A | N/A | N/A unknown currency | 20.69 |

Peers fetched as_of: 2026-12-21; PEP reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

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
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQakZtc1p4bkwyWGJ3STJHZkVBMENjdmp1bzg0Y0ZPWC0wTHlndnk0SXBwdDlic1lsLU9sRkh6UUlRbVphVldwNlFWLW9RZzUyc0NDRUM3Vmw3Q19wckQxRGdmU2tTQ1ZDeXpndFk1VG9HT29BeUVBV1ROcm43Zzhwd1RONGdOeXE4STFsM2hSWndRM0N6dXVwSnhB?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPNXp3UElRRWoyeFNvUEEyV3JzZUpwbGloWElIdlBlcmQ5QXNPX205TUc1ZllVcFVMYThTNjFnRzdOanZnaEVwSk5xZWVxY0tjRWpnVm1oVHhxQWJvTWNuczZEZ3Y0NE54YURhQ0djeFliUzZYRzZvYmh2YU01eFJkSDF6QVNfRXAtYllRUjdvWVdlU0o2c01JS1d5a3V4ZDN1WlR6dWpTSUhnb25SV193Z0c5NGY5VmRsRmNPRjZiSzRLUmd0SUJPb2gzV09QZEU?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNc2d4OXZKc1A3Smhtb0JZNWdHcTZ3UWRrRWpoQlB1Sjl5SEU2enRVVEZiNGVfdFhsTy1BVlNEdkhMNHB5SFhublA0eFFTc0JjYVh1NFdsZ1FfNFg5YVlHaWktVTFLN2ZyNFBCM0k0aEtrU2RRQnlrcEZVYTcyVFpwQUFjd1BoZjJrcU5ILTRpdnJjaVBzOW5NRGtVcXVwSkVsVTFqVkpyQUt3cmY2M1E?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxOWl9yR3FXR1pSNTc5SkZsWS1OUDRDUlFCTEVvVFdGMXhNQ2VpZm1rYV9na3pKRllqWk9XQ1ExNHFWZWF1d0dOeWRheFBZcDlRQXNJeGVpMm4wUG9lQ2c0OU5MWEM4Wk9oN1VmaDYwYWg5NnZzQnYtRFNEMjdjbGFoU3l4bUY0WlZDYl9MenN1bWpiSlhuSFpSMFVrVTg2eVdQNWV0UWx3LXotY2xacVZ3MzBuVVYySVRUWFBVM2lqcVVXNm40NVdoaThYYTVibk5XU3BGONIB2gFBVV95cUxQVy1YUXc2cUd0UVBSeDVqV19LZm0xVHhzVW5WQV96VkZDQ3hEaXBlX3d2S0dUeEdjczJpcU5DVWtGU2lLY01RTnU1ZWdTUVhIcUVPVFB0RXJLZWNPQ3E2V1RRdm5jT3R1ZjVNamt4dnRGd1VoUjZ1YnpNQkNhaWRueE1wZ1pCc0FWR0Z1aDlZLUJickM0RTE4eE1sZHl5akU5ODB3Ql9wbDZRM0NfcDFuZkozS25tRFJha19WdHZwUHRMcl9Fb3RQQVlYV2ZhbHdKdTA1X21NaHFBZw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPWUFWSjZCaTI0WmJsRkkzbUhUTFQxSEVUdlBDZldqcWlDMUVmdVI0UmpzUTc1eDhGZUdQRlFNQWpoRk1ab2wzczRzaGlrcUpsOVJYaGkzSmlNZ1V2VG5XQWJEbVhMQ2RNUjkxb0lZRVlJRlZReWFBOUQ4M1ZyYnc1SjRiSEw0d2JxTkkwZ2U4YTZWWXlwMlktNWlTMzg?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxOa0JGdFVvcGp4QXVvNmtMTm1Pdk1NLXdad3U3aGdRY182b0NjVjl6X0dqWExUTzBhbV9CNVlyazFRRDVrcktIUFVXTkNXXzZxSmtGMFVkYjVKeVFDSW1GVjcwZGwycGcwekZSWlBfUkFIX0cxQXotYzVGWFJyQlZ3TXNpemhCU2VXVWMyWE4zelBQUFF5SGE0YXBzcU5nUkp2MGJnQ08zUUkxMjlUOWZULXlKanNfeDd0dUZjTWNNdXhaXzR3MFZKLS1abjBiQ3ltNF9F?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNWGFwdEZWbUt6bFlTZFNORE1mTkIzcjlGZ0lMMjJGV2h6Rkh2aF9LdlpSUHI0V3llcjA1OHROWGdmbXRfaTJkd1YzRk9NbWRUUWkzN3dkRG5HemZ1UmJpSGgtbUFIWTBRaWdrenkyV0FVVGMwcG5ObWV1dHE4Z1o3N2Y1OXRfQ1JVOTk1VHA4RWJfVmRYZnNJazFqRmRsVVFDR0JGLUtXV0ZWUkxXbnVTclZCcw?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQcTlUcjRJSENWa3JqcnJyS1dacUpnRFdRQS0wYXZUQlA1VUVmRlFabGlQMXFaZ21uMkl3a3lSX2Z4NFI0T2xZdEtSSmVIQVhmbUNOR3RqX2s3cnJmSks1NDZlOEFIZnlaR3MxeWZQOGRmYk9tRXltSUFWVGVER3hySV9UWVB2N2ZDOHExVU1mUUpMbVNjbHJDLUUtMFZILV80Nld1akxmMVhZTVFZR2s0NEgtMUJmZGNMbzlWeUdycmJKZw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOWEtLQTh3cEtka3RlT2pYTEFOZmx4anlnbm9IeTlhNlZrZ21TZXdwMXduNVEwSGV0NVBVa0MzZ2pJS21WbEVqbmlCYi13dXFjSmlNLTh2X0VNSUpCTlprNzdENFNJUFZpM2JiNEtUQ0dtVnBramt4TlNXSXQyY3YxR0pyU1BXOGlNb0VRdmw5YmpYaU9vcjFHdEMxREpQQ3BnTk0wY25Waw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPMGxHLXRpbVlKaHZyVllJeWxJR0J4eWItSk9Yek9TTk5Cek8zT0xHRTgwcEF3Wjh4RjdOZkpFVXc3UVdWTjItMTBMSks0d3NsSkxpaVlJdUppNy1Hdk4zcmhnWlFvdUlRRElLU1RjQ0g5V1l3aHFvenNZeTFuWWRWYV9RUzFfZWR1U1dUeEZsRnYtOVE?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxONzVfYnNtVkQ5UlctNWttVDFOZDFTdFVFN3JyN0YycWhQclVacHFfaHNlLWI1c1VTdUhQZDJmd0sxb3lTWjNFOFV5TFduX3ZteWltU1R6M096a0c1VmdZcnpzTUc3akJRVXk3a0pDZlFheXdhOGxPUU5TOFNHNkUwUjZ0RFdGZF8tWEVzdEJiRS1JNkxrQnBET1B1eGpZZ2pYOTlEN19VZEk4Wk9IY2hiNHVVcUFmb3Jxak8tUnZlYnUzUzBpVS1hSmxHaTgyeFd4enllUNIB2gFBVV95cUxPMVZQUVNnWEV0RzRaZU04RmVkem9PcVk0bVdxeWlZR3NtT3BrWXBSWl85Rjk5SFl3cm5Bazc0bEExX3hwNGFobUR1UDhFellsb0lNMVRYZnl0cHRKenA1LThQNDY3RDJJbzVUNnRXUks3U0hfeDJFXzBicTRQandPb1RtNHFrXzE0aUNCblRNUlBnT01ncmNFcm9xb1pQblRBLS1sRDFZcnRtRkd1OXBUQlF5enBORnprdnFpZjhwbWkyWnI1MnFmMkU1WWNRVUtlWGtiQm45R2RnQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNVDdlNENUcDRHVHRuUk11S0dBaFNoQnNZcV9walpJSFkzZ3VSVzNYZzZlTXdsdjZOQWR3NkVvdzIwMHg3Z0VWSGpoNm9ZZzF2MlJ3MVppMW1wdm9oMW9GbVVuYUlQQ0xBbW5fNmZrRDRRdmV1OXpOZjdoejZ1OUJCUFVJc0R3NmpKcW9DNi0yMUlXUlA4a0ZTbndR?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOVFE0NFpDQUk4VFVWUHJzYW9EWHZBdnRfcC1NNzdneHRneWota1ZvUEg1Zk9BNXBmNC1jMFNTeUZ6T2VPb2haWUFzNmZDWk05aF9mX1hQQ3VXanRsM3JNbzhSNmJnY2xEeDdRZXl4SUdtT1d5QTNHc0plbmtNNmRDMXlhcWtpd3g1TVo5YmczMA?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOTy0tMHdOMG1lUFdMcjJHWEFnVmVqNW40TlczbzZ2elVZRVA2MlE0dmdXd3FOYW5TalNIT1ZNdnRWSS1iam5LYnhVN19hTGNsOWZtY0N4VUNJaGd4b3hETTNRSTJ4SzhMeFh6bkhmZjN3cVYzclhlOXJDOXZXNkJ2VFpTOExnSFlpcEhR?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOSDd4TkNwMHM1M0dSckxyb2llLW5kYzFBT25iNUNxQ0JubDlGTVJBSWZqQWZWcnR2VTVvTEJKNlFZellNdGwwT3FzT21hMlhmaVA1MGVwcHQ4dm1Gc1g3NEVnWFI2MGVIQ3JSZUVXcV9wWmV1RG5xMzlwaXZ6cE1nOGVNbEw5ZFJmLUR6UVR3SFRfY0hEbHY4?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
