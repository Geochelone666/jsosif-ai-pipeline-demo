# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T05:13:44.858063+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 19, 'rule': 0, 'ai': 13, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 19 unique headlines; 11 named publishers; 2 exact duplicates; 19 HTTPS source links; largest publisher share 26.32%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 26.4500 |
| Return 1D (%) | 0.6852 |
| Return 1W (%) | 3.7255 |
| Return 1M (%) | -3.4671 |
| Return YTD (%) | 13.3387 |
| Return 1Y (%) | 13.4298 |
| Annualized volatility (%) | 21.6337 |
| Beta vs SPY | 0.1961 |
| Max drawdown (%) | -15.9717 |
| Sharpe (rf=0) | 0.6927 |
| Downside deviation (rf=0, %) | 14.7210 |
| Sortino (rf=0) | 1.0180 |
| Historical VaR 95% (1D, %) | 2.1031 |
| Historical ES 95% (1D, %) | 2.8763 |
| Correlation vs SPY | 0.1436 |
| Tracking error vs SPY (%) | 24.9093 |
| P/E (trailing) | 37.79 |
| P/B | 1.69 |
| EV/EBITDA | 8.03 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.19 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.63 |
| MA50 | 28.5029 |
| Close vs MA50 (%) | -7.2025 |
| MA200 | 26.4651 |
| Close vs MA200 (%) | -0.0571 |
| RSI (14, Wilder) | 38.7370 |
| MACD (12,26) | -0.6746 |
| MACD signal (9) | -0.5149 |
| MACD histogram | -0.1597 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 26.4500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6852 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.7255 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.4671 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 13.3387 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.4298 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.6337 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7210 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0180 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.8763 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1436 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.9093 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1961 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.9717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6927 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.1863 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.6276 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 37.7857 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 38.7370 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1597 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.2025 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.0571 -> Slightly below the moving-average trend level.

## TAILWINDS

### Citi Remains a Hold on Pfizer (PFE)
- Summary: Citi maintains a Hold rating on Pfizer, indicating a neutral outlook for the stock.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQUzRuS2R2YnFLeHN1djZPQ3k4b3pPaHFnVTdZamZWVk1PbGw2YXhMdmplSXF6ZVBGaFM1b21pNV8xWEdsMW5nT3BqcTFhWUp3X1BnNTk1V1NaTXZ5dE1zYzRycmNZaWowUDQ0X19tQWRZNnZXRmtmTEsyYng2S3owMFJPRXJFQU16NC1qYzdRUEhsSlozRFluR2xlOFNDREZ1U1VzUDlHbTNJV1ZhbDJ6VTBScEZLZUxL?oc=5>

### Pfizer wins broader EU label for Talzenna plus Xtandi in prostate cancer
- Summary: Pfizer secured EU label extension for Talzenna and Xtandi, expanding prostate cancer treatment options.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNUmVmUHRrelhVRC1yT3ZOYXc2bEdNXzdHaFJZSHRYalB3S1JONnVEcWhhT2gzbzhOenAtX1NmZ29WNmlnMjdDd2VVQ0p3akdKTnB4WWN5NkR1aUxqTlNWcDNQajE1T0F4QTZhSW5nTGlpZDVLeWNLYWRoODcwSjRVRE02Mzg3Nk9icmlHQ2dGdHE?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Pfizer (PFE) Stock Looks About Right After Fresh Cancer Trial Data
- Summary: New cancer trial data suggests product performance aligns with expectations.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9kOWRPb2FEZFcxZGFZV2dBb0E2WDcxZWJtczdoY0pHM0hzRXdtUC00bGY4ZDFTbmxydWQ4NjhmVTdXNkZWYlI4QWxmbi1obTVGbmJidkZJQnY?oc=5>

### Pfizer's $5 Billion Patent Cliff Bites As 2027 Guidance Disappoints (NYSE:PFE)
- Summary: Pfizer’s 2027 earnings guidance falls short, driven by a $5B patent cliff, raising doubts about revenue growth.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQdERSdEpoTnUtQTgwYmlSc1FGcTUwbEw0a3E1cDJqcVF2akRyOTdGSDBEQ0ZCQmJNemRrSE9icHZCQkw1cUlmb2tTOTRJaHk5ZE52VWxpNWlva1hLYTh1a25WYlN1ckM5RzJxY1U5YjBORk12WWJKeGpqRUV1WVdFZ2ppa3lraTJxS3dWRkZ6OHFDTVg5N2NEZGpUd2tKSnFuWHZGdzJzSTQ?oc=5>

### Pfizer Inc. (PFE) ELREXFIO: Phase III Trials and Expansion Opportunities in Multiple Myeloma - Slideshow
- Summary: Pfizer presented Phase III trial data for ELREXFIO, highlighting expansion prospects in multiple myeloma.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaEFzNlVpMWI4cjRfXy05MDNoSXREOUpGckU1NmJoanhIM0Z2YWJCV2FTMzdJeUVnU3FTLWNNQVpENHNDYXNWd1lEdnhKT3RFM25KRl84VFVfSGs0YnlWVDB4SEVaQS1YR3BPMUhlTTJpTEVPZFl2WWgwSHFSNW5ub3BVdzRRMzhQQk9NSXNacWViSDg5T1N6SW5rZnJvdngwNmh2cWh3cHdOM0s2N0tfaHlYejJJZ0RaMXdIR2hkTkR4Rk9kUmYtbw?oc=5>

### TD Cowen Sticks to Their Hold Rating for Pfizer (PFE)
- Summary: Analyst maintains hold rating.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxQclNIV195bkY1SWh2a1VMR21Jd1E5MmE2cFRBbE1QQmt1cmEyZ3FGZWJ4Q0QtNlM1Xzh0UVl3WWlzblBURjV2Y24yMFJoTFFVYnQxeFJqWlBoM1pCM083Rk1EM2F6MVpzOFdEellMSDFiN0ZBd2tncG5kODlVczgtSFRlTFJSdWVHMXhqSWxhTHVwRXprNm9yVEV0SGhNVVN1OUhmV2U0WnRYNk81MFFEV01wVTA1dHBUcG5NNGhyQWtQTjhDVWJrdW53WmRmZDVRM1lj?oc=5>

### Pfizer (PFE) Receives a Hold from UBS
- Summary: Analyst maintains hold rating.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQUWdiYmpiMDNfNFVxT1diRGVRd0RsSG9OWjFwemJqeWRocVd0c3R2THRmd3E0VkdQRDFUak56ZTBhRV9vNDJtdllRaGpHeUF4T2Jhc3VxdnJGQzZqMk4ySVNkTjNEaXNrWEJuUERMWVRBenRiTWo2U1RNUzg2dndCMW96MVBzbG5HRVJYYk9HOHpzQ19DWlJIQ19rOHkyU18zei1kTkttQm9xUnVnU0hNTjVZektUbGo2UFk4?oc=5>

### Pfizer (PFE) Stock Looks About Right Despite ELREXFIO Trial Progress
- Summary: Pfizer’s stock appears fairly priced amid ongoing ELREXFIO trial progress.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOY3FjUmVqZXdwck5ZS2szWk9fMGhDTVdRTGVteTM5QmNZSU91aUdsVGlkNnZvdVpSWW4zQm9ZMzk5c09ucnFodHFKVTJydWZUa09pN08yUVBpV002TGJ3anVTM2M5Z1l1MUJhZWt1UFdxY2VUUDJtRUM5bzFGN1RfaEZaREhybnRrcXc1N1FtZGdWREktUGMxekw1aw?oc=5>

### Pfizer Reaffirms 2026 Guidance, Issues 2027 Outlook
- Summary: Pfizer confirms 2026 outlook and releases 2027 guidance, indicating stable expectations.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNbGcycGx0V0JsMnZFX3BxazNPM3YxRU5LakFsTEtYaEhUcXZOSkdTeVRUVkFCeVBvc3NEVDB5dmplYTZBRkFoa2Y0aVd3Z0p1SUtHVlVnZTk3eHFsTVRJQkNtdzRRVktfUF8yVE1QbjNwVTBja2llWkUyU2ZkS1FYa3JKZ0NidEYzTGUxSVhXR19WdW1EeGJLdEQwQnRPU2NJbkJrV2h6bnJaa3J5Wm44TFFvR2JRZzlnYmpKQkh0X0I4S0dFVVlfX3c4bF9jSk0?oc=5>

## RISKS

### Pfizer Just Announced Terrible News. Here's Why I'm Still Bullish on the Stock
- Summary: Pfizer releases unfavorable news, yet bullish stance maintained.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQUm1jeXdfSkhzckI4MkY1bDcxVGgxazVYWWZDazhxS3VWazUyb0xmckJnb2pBbnhYTXJJMkk5ZHNFSlJibm5VcmhyMEp1eE01VjI1VEZzMkVsVGtfWkp3NnhEY2praUxyWUN5b0FTSUQxTmR1bnpQN1Fod2EyYXFUcHFUa1g0cVNONEVCLWdpTWVnUHN1dnpsOHZoZ2VEMDA5VVZBS0kxZ284MGszaDN6cEVRS2FpaUFva3FLeQ?oc=5>

### Why Pfizer (PFE) Stock Is Down Today: Analysts Cut Price Targets
- Summary: Analysts lowered price targets, dampening investor sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQb0ozZlUxWGFrT1FBMFFjWVJBRngtaDVXT09xeXdXcXJNNkV0QTlFOE5McVJVbzg5dkdyOHJXOXc5aEZsaG9GUTJMQjE2LS14WmowUHJkaW1XcGxTc1p5dXJjZGRxcmJvM2NWQUxvaWtTc0xOX2dYR1pwcWg4TVkxR1hNd3NWV2t0Tk1JMnBvRjJDRmxtTWMyQnprTG02V0pJSmc?oc=5>

### PFE Down 5% on Soft 2027 Outlook, Expects $5B Hit From Patent Losses
- Summary: Pfizer shares fell 5% after issuing a weak 2027 outlook and warning of a $5B patent loss hit.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOS3JpWWVFRWRQQm1QNGdQMGZXU1RVdnJ4X1EtdHZYSTlkSmtydXdtOW9NaEw1MVg1Z1BaakQxbnBsR2JDY2lDZzhKRlQwamJJaUZSZjVYRW5EY0tKLXU1VGFmMmVDaVl4RHI1cmNnTy1YZDdGNXJtSndkM2dKekFMUVFZeVBCY0ZvanBEX3BYNWtLOGxsRWZhRklSeFdlMG9xWlY3b1dRM0l4ZDVFdlNOdTNIcWhUQTVZbDFSdQ?oc=5>

### Why Pfizer Stock Keeps Dropping
- Summary: Stock decline noted.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMicEFVX3lxTE1pX0ZiMHR2UWtUU0pacmo3OHc1N2pJLUpCRlY1UDRIc2xFZi1KNHBCRFUybE5lR3h5M2F2QUNfY1o5dXVpOUc0c0FLZUFyYkdhZGQyNWdMSV9ETGlqWDJEdzZyaHRhTkpjZU9qalRNYWw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **37.79** | **1.69** | **8.03** | **-0.40** | **150,761,144,320.00 USD** | **13.43** |
| MRK | 139.27 | 7.58 | 13.03 | 4.70 | 339,908,100,096.00 USD | 34.83 |
| JNJ | 39.17 | 7.56 | 18.67 | 5.90 | 616,680,718,336.00 USD | 27.12 |
| LLY | 43.38 | 29.42 | 26.43 | 38.60 | 1,184,004,964,352.00 USD | 24.79 |

Peers fetched as_of: 2026-12-23; PFE reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 16,583,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,242,000,000.00 USD; period 2026-06-29/2026-09-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/78003/000007800326000127/pfe-20260927.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQUzRuS2R2YnFLeHN1djZPQ3k4b3pPaHFnVTdZamZWVk1PbGw2YXhMdmplSXF6ZVBGaFM1b21pNV8xWEdsMW5nT3BqcTFhWUp3X1BnNTk1V1NaTXZ5dE1zYzRycmNZaWowUDQ0X19tQWRZNnZXRmtmTEsyYng2S3owMFJPRXJFQU16NC1qYzdRUEhsSlozRFluR2xlOFNDREZ1U1VzUDlHbTNJV1ZhbDJ6VTBScEZLZUxL?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNUmVmUHRrelhVRC1yT3ZOYXc2bEdNXzdHaFJZSHRYalB3S1JONnVEcWhhT2gzbzhOenAtX1NmZ29WNmlnMjdDd2VVQ0p3akdKTnB4WWN5NkR1aUxqTlNWcDNQajE1T0F4QTZhSW5nTGlpZDVLeWNLYWRoODcwSjRVRE02Mzg3Nk9icmlHQ2dGdHE?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9kOWRPb2FEZFcxZGFZV2dBb0E2WDcxZWJtczdoY0pHM0hzRXdtUC00bGY4ZDFTbmxydWQ4NjhmVTdXNkZWYlI4QWxmbi1obTVGbmJidkZJQnY?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQdERSdEpoTnUtQTgwYmlSc1FGcTUwbEw0a3E1cDJqcVF2akRyOTdGSDBEQ0ZCQmJNemRrSE9icHZCQkw1cUlmb2tTOTRJaHk5ZE52VWxpNWlva1hLYTh1a25WYlN1ckM5RzJxY1U5YjBORk12WWJKeGpqRUV1WVdFZ2ppa3lraTJxS3dWRkZ6OHFDTVg5N2NEZGpUd2tKSnFuWHZGdzJzSTQ?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaEFzNlVpMWI4cjRfXy05MDNoSXREOUpGckU1NmJoanhIM0Z2YWJCV2FTMzdJeUVnU3FTLWNNQVpENHNDYXNWd1lEdnhKT3RFM25KRl84VFVfSGs0YnlWVDB4SEVaQS1YR3BPMUhlTTJpTEVPZFl2WWgwSHFSNW5ub3BVdzRRMzhQQk9NSXNacWViSDg5T1N6SW5rZnJvdngwNmh2cWh3cHdOM0s2N0tfaHlYejJJZ0RaMXdIR2hkTkR4Rk9kUmYtbw?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxQclNIV195bkY1SWh2a1VMR21Jd1E5MmE2cFRBbE1QQmt1cmEyZ3FGZWJ4Q0QtNlM1Xzh0UVl3WWlzblBURjV2Y24yMFJoTFFVYnQxeFJqWlBoM1pCM083Rk1EM2F6MVpzOFdEellMSDFiN0ZBd2tncG5kODlVczgtSFRlTFJSdWVHMXhqSWxhTHVwRXprNm9yVEV0SGhNVVN1OUhmV2U0WnRYNk81MFFEV01wVTA1dHBUcG5NNGhyQWtQTjhDVWJrdW53WmRmZDVRM1lj?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQUWdiYmpiMDNfNFVxT1diRGVRd0RsSG9OWjFwemJqeWRocVd0c3R2THRmd3E0VkdQRDFUak56ZTBhRV9vNDJtdllRaGpHeUF4T2Jhc3VxdnJGQzZqMk4ySVNkTjNEaXNrWEJuUERMWVRBenRiTWo2U1RNUzg2dndCMW96MVBzbG5HRVJYYk9HOHpzQ19DWlJIQ19rOHkyU18zei1kTkttQm9xUnVnU0hNTjVZektUbGo2UFk4?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOY3FjUmVqZXdwck5ZS2szWk9fMGhDTVdRTGVteTM5QmNZSU91aUdsVGlkNnZvdVpSWW4zQm9ZMzk5c09ucnFodHFKVTJydWZUa09pN08yUVBpV002TGJ3anVTM2M5Z1l1MUJhZWt1UFdxY2VUUDJtRUM5bzFGN1RfaEZaREhybnRrcXc1N1FtZGdWREktUGMxekw1aw?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNbGcycGx0V0JsMnZFX3BxazNPM3YxRU5LakFsTEtYaEhUcXZOSkdTeVRUVkFCeVBvc3NEVDB5dmplYTZBRkFoa2Y0aVd3Z0p1SUtHVlVnZTk3eHFsTVRJQkNtdzRRVktfUF8yVE1QbjNwVTBja2llWkUyU2ZkS1FYa3JKZ0NidEYzTGUxSVhXR19WdW1EeGJLdEQwQnRPU2NJbkJrV2h6bnJaa3J5Wm44TFFvR2JRZzlnYmpKQkh0X0I4S0dFVVlfX3c4bF9jSk0?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQUm1jeXdfSkhzckI4MkY1bDcxVGgxazVYWWZDazhxS3VWazUyb0xmckJnb2pBbnhYTXJJMkk5ZHNFSlJibm5VcmhyMEp1eE01VjI1VEZzMkVsVGtfWkp3NnhEY2praUxyWUN5b0FTSUQxTmR1bnpQN1Fod2EyYXFUcHFUa1g0cVNONEVCLWdpTWVnUHN1dnpsOHZoZ2VEMDA5VVZBS0kxZ284MGszaDN6cEVRS2FpaUFva3FLeQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQb0ozZlUxWGFrT1FBMFFjWVJBRngtaDVXT09xeXdXcXJNNkV0QTlFOE5McVJVbzg5dkdyOHJXOXc5aEZsaG9GUTJMQjE2LS14WmowUHJkaW1XcGxTc1p5dXJjZGRxcmJvM2NWQUxvaWtTc0xOX2dYR1pwcWg4TVkxR1hNd3NWV2t0Tk1JMnBvRjJDRmxtTWMyQnprTG02V0pJSmc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOS3JpWWVFRWRQQm1QNGdQMGZXU1RVdnJ4X1EtdHZYSTlkSmtydXdtOW9NaEw1MVg1Z1BaakQxbnBsR2JDY2lDZzhKRlQwamJJaUZSZjVYRW5EY0tKLXU1VGFmMmVDaVl4RHI1cmNnTy1YZDdGNXJtSndkM2dKekFMUVFZeVBCY0ZvanBEX3BYNWtLOGxsRWZhRklSeFdlMG9xWlY3b1dRM0l4ZDVFdlNOdTNIcWhUQTVZbDFSdQ?oc=5
- https://news.google.com/rss/articles/CBMicEFVX3lxTE1pX0ZiMHR2UWtUU0pacmo3OHc1N2pJLUpCRlY1UDRIc2xFZi1KNHBCRFUybE5lR3h5M2F2QUNfY1o5dXVpOUc0c0FLZUFyYkdhZGQyNWdMSV9ETGlqWDJEdzZyaHRhTkpjZU9qalRNYWw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE9TcGtwWmxLakxXUk5PRE1QZ2h4eXh5RWhfWUlIb0Q4d3FXME1OVUptYk9iakUwWkc0ak1SNThuX3hqUE4zZzUwVEJtRC1PVHNmT29USjNCRmRPa2d4SG0yTHFacXV6bklpNmtRdFI0U2twdzJoTEl6RXBNNXh1ZFU?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
