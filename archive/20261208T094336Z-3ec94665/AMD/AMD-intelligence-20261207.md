# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-07**
- Market data as_of: **2026-12-07**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-07**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-08T09:57:22.419598+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 2, 'ai': 6, 'unknown': 0, 'irrelevant': 16})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261207T060256Z-6cc7ce87/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 428.6900 |
| Return 1D (%) | -4.9763 |
| Return 1W (%) | 0.2127 |
| Return 1M (%) | -4.5319 |
| Return YTD (%) | 100.1728 |
| Return 1Y (%) | 96.6739 |
| Annualized volatility (%) | 76.8705 |
| Beta vs SPY | 3.3405 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.2531 |
| Downside deviation (rf=0, %) | 51.1103 |
| Sortino (rf=0) | 1.8847 |
| Historical VaR 95% (1D, %) | 7.4066 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6584 |
| Tracking error vs SPY (%) | 67.8605 |
| P/E (trailing) | 91.60 |
| P/B | 10.28 |
| EV/EBITDA | 62.51 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 24.35 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.04 |
| MA50 | 526.8572 |
| Close vs MA50 (%) | -18.6326 |
| MA200 | 441.5122 |
| Close vs MA200 (%) | -2.9042 |
| RSI (14, Wilder) | 42.8809 |
| MACD (12,26) | -21.4629 |
| MACD signal (9) | -22.4734 |
| MACD histogram | 1.0105 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 297, 'SPY': 297}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 428.6900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.9763 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.2127 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.5319 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 100.1728 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 96.6739 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 76.8705 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.1103 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8847 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.4066 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6584 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 67.8605 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3405 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2531 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.3489 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0369 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 91.6004 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.8809 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.0105 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -18.6326 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.9042 -> Slightly below the moving-average trend level.

## TAILWINDS

### AMD (AMD) Stock Could Trade Below Fair Value As Its 292% Run Continues
- Summary: Suggests AMD stock may be undervalued despite strong recent gains.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOU1ZYVWNhR1VrUGJpNFpMSVJaWkFaR0RfTkctRHR3TnczclVnNXE2UzRpb01ZZ2JSQUFOUXFCUmMtSk4wdnhranV2d0VldFFJU08wU0J3R1BMaS1mN2dkS1N2TEl4S012UlFOUnJzWFBOYXp1WGNHc1oyR1VrUGVuRndQYzUxX3YtSTBmNTlIS1UxVDJL?oc=5>

### Advanced Micro Devices, Inc. (AMD) Stock forecasts
- Summary: Analyst commentary on AMD stock performance and future prospects, discussing current price decline, potential buying opportunities, and forecast outlook.
- Date: 2026-12-05 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQdk1teEFzOXQ2ZUVXUUtDdG8xZ1BKNXFCYmlYREJFSkRIbnUwdWJJNDBaXy1sakJyMm96V1FyTzlFM2lJSVlXMDgyYlEtVUdock4zeHRJTlQ3NHFDWkQwT0RlMkxTaXdIeV83R3Y0RVJsMFlReDRRQTZWRmJYSW0xZ2dheWNwcW82UWtWRFJocFk?oc=5>

## HEADWINDS

### AMD Stock Sinks as OpenAI Misses Q4 Targets
- Summary: AMD Stock Sinks as OpenAI Misses Q4 Targets
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNYUstWHNWUGJvSUdLU3puc0RxTlF2Z0ZKcnBRbW1fZDFZQlRGTkNOV2dBZnhNNTdxUkMwSXg0N2VtcEg0Z1g2eTdJaV9PSk05SG1wUGlobzdsVVg0NmxqelNOLU16aWJiQl94MFJZZlNBV2xXNjJXb2RSN2RkTTZGN1RHNTVnODEwUW40SzJTbE1HSEVhUHNkaXphQ2lyUzZFQXo3Ti1fYw?oc=5>

### Weekly Recap: AMD warrant dilution and shares fall on OpenAI revenue fears
- Summary: Warrant dilution and share decline due to OpenAI revenue fears.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxNWVdNc2pOb2dXN0hfd2hxTFdtTWxGSkpzbUd2ZXFMOTRyV3FKWGUtQVhmcGNndzZHdkh4VWRCdWk2MXd0a25DMHR3aXdKVlJVeTdXbHFzMkl4UnhlT0E4TmlLWkpESnBCVm4td19Zak5NbG1jaTFoSzBPWjhNVnI3MnpUS1Z6bjlSVGkya2swTndhU0gzdkZhWXFkTDlwMnhxYkxOOFNmaXExWkVvX0hsWVMwZHJHMk00YWg4YjY4ZEZoa2ZSWm5ieXJNdVhpNGNn?oc=5>

## CATALYSTS

### AMD is under scrutiny over China, but analysts say it’s not another Nvidia
- Summary: AMD is under scrutiny over China, but analysts say it’s not another Nvidia
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMieEFVX3lxTE00TnFLRlh4ZnY5c2o2VFBiNzgyeFRSMmk2ckNENUgwdzA2YnN4RWlpTC1aS0UycFF1X2JmYXJsc245MjVnSTA2VFVSQ2RHdnc3MW9uUFY1NkxaSjk2MEE1WF9nbWlmbGxKV3A4RTdhV0JhMkY5clNIcdIBfkFVX3lxTE53UG5VUnktMjB4dDhuaUQ3VUozMXRpVFNOcl9Ram9ZNDRNUkJyN3p0Y3hDNmwxU0duSEZxVmZtYnVpQ184ejhBMTc0UkFYTThnUXB6NEhBb2owaWk5VG12RTN6TERLdkJTWC1mbmxzMmNHWG4wbjlSN0dyQ25qUQ?oc=5>

### Advanced Micro Devices, Inc. (AMD) Stock Forecasts
- Summary: Forecasts for AMD stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNa24xQnhZS01MbFhmeE5HMk5aS2VRMXB1d1IzeUtYTXR2R1pwU3NlRGZRS012ckZCeS1WVk5VTzZpWktZZHNWUk5YNzBrMXdWcG1LbE1CelpTYkdTenp4RTM2VkdEMFRyZ0lvQmpWbG9JczUyc01waF9TTkNmR0plMmNMSU80TmRTbjctNUln?oc=5>

### Jim Cramer Says Sell Nvidia Stock and Calls AMD "Such a Buy Here"
- Summary: Analyst praises AMD as a buy.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeUZDYnFnMGg3dmtERXlXb2o2NUFiOU9yVVRRWXYxSDNuTGIzbDVrc1Y1V01Hbkt4X1I0aDk5NW5ZQWEtdWhMZk1YTDVaMTc2d1dWSlNpNDNZaW5CZDNWcnJxSFd2eFZRdGpHempDWkxERWZoTm50Nk02UUtucVg0OU13ZGRlX3oxMENaSkFZeVJJNXhFcHVuVVRzZmlBWkpxeEZCNElwcEVtQ2s?oc=5>

### AMD vs. Dell: One Offers Explosive AI Growth, the Other a Bargain Valuation. Which Is the Better Buy for 2027?
- Summary: Comparison of AMD and Dell for 2027.
- Date: 2026-12-07 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxNZUR0d3hUdmFCYUVyT3VwVGN0VDVvbWVTQ1c1UVc3RHJWNTdzUE1CeWdiRWU0ZW0ycFRNZU5kMGN1QW5QcDhwYlByZ0w3MkNOUEVjMThPQm03WHZNWlE0R2lETV90WldGbEtEcVlOX0xjbDc2UFNfRFNsanpiNjkzWnl3X2h4dlBNeWNIZFZlMTBSeXNZaG53Q2h5d0tOVkpuWkZQZnhBM2twQ29hM2xtT3VFOXo0eUhxdTFHQnM3WGJ6dFRla3pHR3B5WUFzZWVPVERENDRzZHRRYThlYWJ3d3VPMU96V0g1VWNvODNrQQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **91.60** | **10.28** | **62.51** | **44.70** | **709,510,103,040.00 USD** | **96.67** |
| NVDA | 14.06 | 11.83 | 12.72 | 103.20 | 3,160,117,608,448.00 USD | -27.97 |
| INTC | N/A | 2.57 | 16.12 | 20.90 | 295,726,579,712.00 USD | 34.36 |
| AVGO | 37.60 | 14.86 | 29.02 | 85.50 | 1,480,875,442,176.00 USD | -19.91 |

Peers fetched as_of: 2026-12-07; AMD reuses existing data (market data as_of: 2026-12-07); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-07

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

- https://news.google.com/rss/articles/CBMilAFBVV95cUxOU1ZYVWNhR1VrUGJpNFpMSVJaWkFaR0RfTkctRHR3TnczclVnNXE2UzRpb01ZZ2JSQUFOUXFCUmMtSk4wdnhranV2d0VldFFJU08wU0J3R1BMaS1mN2dkS1N2TEl4S012UlFOUnJzWFBOYXp1WGNHc1oyR1VrUGVuRndQYzUxX3YtSTBmNTlIS1UxVDJL?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQdk1teEFzOXQ2ZUVXUUtDdG8xZ1BKNXFCYmlYREJFSkRIbnUwdWJJNDBaXy1sakJyMm96V1FyTzlFM2lJSVlXMDgyYlEtVUdock4zeHRJTlQ3NHFDWkQwT0RlMkxTaXdIeV83R3Y0RVJsMFlReDRRQTZWRmJYSW0xZ2dheWNwcW82UWtWRFJocFk?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNYUstWHNWUGJvSUdLU3puc0RxTlF2Z0ZKcnBRbW1fZDFZQlRGTkNOV2dBZnhNNTdxUkMwSXg0N2VtcEg0Z1g2eTdJaV9PSk05SG1wUGlobzdsVVg0NmxqelNOLU16aWJiQl94MFJZZlNBV2xXNjJXb2RSN2RkTTZGN1RHNTVnODEwUW40SzJTbE1HSEVhUHNkaXphQ2lyUzZFQXo3Ti1fYw?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxNWVdNc2pOb2dXN0hfd2hxTFdtTWxGSkpzbUd2ZXFMOTRyV3FKWGUtQVhmcGNndzZHdkh4VWRCdWk2MXd0a25DMHR3aXdKVlJVeTdXbHFzMkl4UnhlT0E4TmlLWkpESnBCVm4td19Zak5NbG1jaTFoSzBPWjhNVnI3MnpUS1Z6bjlSVGkya2swTndhU0gzdkZhWXFkTDlwMnhxYkxOOFNmaXExWkVvX0hsWVMwZHJHMk00YWg4YjY4ZEZoa2ZSWm5ieXJNdVhpNGNn?oc=5
- https://news.google.com/rss/articles/CBMieEFVX3lxTE00TnFLRlh4ZnY5c2o2VFBiNzgyeFRSMmk2ckNENUgwdzA2YnN4RWlpTC1aS0UycFF1X2JmYXJsc245MjVnSTA2VFVSQ2RHdnc3MW9uUFY1NkxaSjk2MEE1WF9nbWlmbGxKV3A4RTdhV0JhMkY5clNIcdIBfkFVX3lxTE53UG5VUnktMjB4dDhuaUQ3VUozMXRpVFNOcl9Ram9ZNDRNUkJyN3p0Y3hDNmwxU0duSEZxVmZtYnVpQ184ejhBMTc0UkFYTThnUXB6NEhBb2owaWk5VG12RTN6TERLdkJTWC1mbmxzMmNHWG4wbjlSN0dyQ25qUQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNa24xQnhZS01MbFhmeE5HMk5aS2VRMXB1d1IzeUtYTXR2R1pwU3NlRGZRS012ckZCeS1WVk5VTzZpWktZZHNWUk5YNzBrMXdWcG1LbE1CelpTYkdTenp4RTM2VkdEMFRyZ0lvQmpWbG9JczUyc01waF9TTkNmR0plMmNMSU80TmRTbjctNUln?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPeHF1RzFLRGJobS1nY1FKTkhsTlkzYVA3QWY2VldDc3pZdXRhcXJVRjBLUlZwMl90Yk05WEFxa2RldFA5QnJFUGExUURkaml1Z1BOMnl0anoydE5GYU1sSDlvSjhWOV94eFFLY0pjX25zVHdCUEF5SFBoZWtTbnpzcUt3RWVEa0hsOV9lUWhsRTk?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeUZDYnFnMGg3dmtERXlXb2o2NUFiOU9yVVRRWXYxSDNuTGIzbDVrc1Y1V01Hbkt4X1I0aDk5NW5ZQWEtdWhMZk1YTDVaMTc2d1dWSlNpNDNZaW5CZDNWcnJxSFd2eFZRdGpHempDWkxERWZoTm50Nk02UUtucVg0OU13ZGRlX3oxMENaSkFZeVJJNXhFcHVuVVRzZmlBWkpxeEZCNElwcEVtQ2s?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxNZUR0d3hUdmFCYUVyT3VwVGN0VDVvbWVTQ1c1UVc3RHJWNTdzUE1CeWdiRWU0ZW0ycFRNZU5kMGN1QW5QcDhwYlByZ0w3MkNOUEVjMThPQm03WHZNWlE0R2lETV90WldGbEtEcVlOX0xjbDc2UFNfRFNsanpiNjkzWnl3X2h4dlBNeWNIZFZlMTBSeXNZaG53Q2h5d0tOVkpuWkZQZnhBM2twQ29hM2xtT3VFOXo0eUhxdTFHQnM3WGJ6dFRla3pHR3B5WUFzZWVPVERENDRzZHRRYThlYWJ3d3VPMU96V0g1VWNvODNrQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
