# PFE Intelligence Report

- ticker: **PFE**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/PFE/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PFE/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:48:22.205877+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 0, 'ai': 9, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/PFE** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 6 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 45.45%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 26.7100 |
| Return 1D (%) | 0.9830 |
| Return 1W (%) | 2.6913 |
| Return 1M (%) | -6.1490 |
| Return YTD (%) | 14.4528 |
| Return 1Y (%) | 13.8584 |
| Annualized volatility (%) | 21.6467 |
| Beta vs SPY | 0.1979 |
| Max drawdown (%) | -15.9717 |
| Sharpe (rf=0) | 0.7099 |
| Downside deviation (rf=0, %) | 14.7210 |
| Sortino (rf=0) | 1.0439 |
| Historical VaR 95% (1D, %) | 2.1031 |
| Historical ES 95% (1D, %) | 2.8763 |
| Correlation vs SPY | 0.1449 |
| Tracking error vs SPY (%) | 24.9088 |
| P/E (trailing) | 38.71 |
| P/B | 1.71 |
| EV/EBITDA | 8.09 |
| Revenue growth (%) | -0.40 |
| Forward P/E (estimate) | 9.07 |
| Gross margin (%) | 74.90 |
| Operating margin (%) | 29.07 |
| Return on equity (%) | 4.47 |
| Free cash flow yield (%) | 8.54 |
| MA50 | 28.4613 |
| Close vs MA50 (%) | -6.1534 |
| MA200 | 26.4686 |
| Close vs MA200 (%) | 0.9121 |
| RSI (14, Wilder) | 41.9173 |
| MACD (12,26) | -0.6330 |
| MACD signal (9) | -0.5385 |
| MACD histogram | -0.0945 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PFE': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 26.7100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.9830 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.6913 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.1490 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.4528 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.8584 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 21.6467 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7210 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0439 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.8763 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1449 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.9088 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.1979 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.9717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7099 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.0718 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.8980 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 29.0660 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 4.4680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 8.5436 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.7101 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.9173 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0945 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.1534 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.9121 -> Slightly above the moving-average trend level.

## TAILWINDS

### Citi Remains a Hold on Pfizer (PFE)
- Summary: Citi maintains a Hold rating on Pfizer, indicating a neutral outlook for the stock.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQUzRuS2R2YnFLeHN1djZPQ3k4b3pPaHFnVTdZamZWVk1PbGw2YXhMdmplSXF6ZVBGaFM1b21pNV8xWEdsMW5nT3BqcTFhWUp3X1BnNTk1V1NaTXZ5dE1zYzRycmNZaWowUDQ0X19tQWRZNnZXRmtmTEsyYng2S3owMFJPRXJFQU16NC1qYzdRUEhsSlozRFluR2xlOFNDREZ1U1VzUDlHbTNJV1ZhbDJ6VTBScEZLZUxL?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Pfizer (PFE) Stock Looks About Right Despite ELREXFIO Trial Progress
- Summary: Pfizer’s stock appears fairly priced amid ongoing ELREXFIO trial progress.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOY3FjUmVqZXdwck5ZS2szWk9fMGhDTVdRTGVteTM5QmNZSU91aUdsVGlkNnZvdVpSWW4zQm9ZMzk5c09ucnFodHFKVTJydWZUa09pN08yUVBpV002TGJ3anVTM2M5Z1l1MUJhZWt1UFdxY2VUUDJtRUM5bzFGN1RfaEZaREhybnRrcXc1N1FtZGdWREktUGMxekw1aw?oc=5>

### Pfizer (PFE) Stock Looks About Right After Fresh Cancer Trial Data
- Summary: New cancer trial data suggests product performance aligns with expectations.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9kOWRPb2FEZFcxZGFZV2dBb0E2WDcxZWJtczdoY0pHM0hzRXdtUC00bGY4ZDFTbmxydWQ4NjhmVTdXNkZWYlI4QWxmbi1obTVGbmJidkZJQnY?oc=5>

### TD Cowen Sticks to Their Hold Rating for Pfizer (PFE)
- Summary: Analyst maintains hold rating.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxQclNIV195bkY1SWh2a1VMR21Jd1E5MmE2cFRBbE1QQmt1cmEyZ3FGZWJ4Q0QtNlM1Xzh0UVl3WWlzblBURjV2Y24yMFJoTFFVYnQxeFJqWlBoM1pCM083Rk1EM2F6MVpzOFdEellMSDFiN0ZBd2tncG5kODlVczgtSFRlTFJSdWVHMXhqSWxhTHVwRXprNm9yVEV0SGhNVVN1OUhmV2U0WnRYNk81MFFEV01wVTA1dHBUcG5NNGhyQWtQTjhDVWJrdW53WmRmZDVRM1lj?oc=5>

### Pfizer (PFE) Receives a Hold from UBS
- Summary: Analyst maintains hold rating.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQUWdiYmpiMDNfNFVxT1diRGVRd0RsSG9OWjFwemJqeWRocVd0c3R2THRmd3E0VkdQRDFUak56ZTBhRV9vNDJtdllRaGpHeUF4T2Jhc3VxdnJGQzZqMk4ySVNkTjNEaXNrWEJuUERMWVRBenRiTWo2U1RNUzg2dndCMW96MVBzbG5HRVJYYk9HOHpzQ19DWlJIQ19rOHkyU18zei1kTkttQm9xUnVnU0hNTjVZektUbGo2UFk4?oc=5>

### Pfizer Has Huge, Unusual Call Options Activity - Is PFE Too Cheap?
- Summary: Reports of significant call option activity suggest market speculation on PFE’s valuation.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPMHc3bXEyTlRzVlVfQTRVNXBmWGtoa2RRc0pMVG5JWUYyWElmbk1YNVQ2emdyMlA0aFJXV1k0M0JOUDdXRlZHU05TSE9hbnRWS0RXMGNGWXV3VDdiR2pDTlQzMElqakhkSGxYcXliYVBiRXloU2pQT29BNzV4VlVVQjFGRVFKRVJoZHpsREd2bld3ZTVfR2p3cmRtTHFtSndDV1RiWkVvU0Zidw?oc=5>

### Pfizer, Inc. (PFE) Stock Forecasts
- Summary: Analysts predict future stock performance for Pfizer.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxOWlJKdDFnTTZtY09hRDVHTm1wam8wd000OFFRRHliOVFZcWlNSDY1RWdROFRwbGJwbHBsaFBpNlpzSEplMUZwcVpBbXJyb1dFU1VuVU1JU01pR2luajJfRDAyZ19uaWpJc2R0WVNLd29iMlJVQUlkSTRZcUUwTDMzOVZibWRPbUZu?oc=5>

### Pfizer (PFE) Receives a Buy from Jefferies
- Summary: Jefferies upgrades Pfizer to a buy rating.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPNUxsaFFGWEdMUU02akJHMjVnWF9PR1BaMWVidlB3WkdvdmY4a3l1c3JjWjVad2c1NEhra2RqSF8taUE5YWlwNHNWdERhM08zcmpiYUdpcE1RTWx2dk5waC0wWHc3cmthNThOYW9aSFNGWmo3bmhveGdFZmxESWdnTFFpV0U1clNPaFQtbG50bXdHb3dHTEl5WFd1Z2xzR1pmWjZENkpNcjhSWEFTQ1BqZFdZYUVKbXdZa2JHTGREbzl0dw?oc=5>

### Pfizer, Inc. (PFE) Stock forecasts
- Summary: Analysts forecast Pfizer's stock outlook.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQVzJVYUpVWnNEaDJ3Tko1LWNvcWFHR1ZsQ244UFUwdUxLS21aN2kwNjhmbTUtZUxqTWpKOFRwcnMyRkY2NVpsVnc5c0o2Nk0wcW9xaXhzd2x0aGNxWWpPTVJySWRWR2YzWGU0WU9VNFcyajNuWnNpZ1pWTTB6bnFrQWlmc0NUZjNfQUt3ZA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PFE** | **38.71** | **1.71** | **8.09** | **-0.40** | **152,243,093,504.00 USD** | **13.86** |
| MRK | 138.86 | 7.63 | 13.11 | 4.70 | 342,324,019,200.00 USD | 33.99 |
| JNJ | 39.11 | 7.61 | 18.78 | 5.90 | 620,508,348,416.00 USD | 26.68 |
| LLY | 43.81 | 29.87 | 26.82 | 38.60 | 1,202,336,563,200.00 USD | 26.09 |

Peers fetched as_of: 2026-12-24; PFE reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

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
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOY3FjUmVqZXdwck5ZS2szWk9fMGhDTVdRTGVteTM5QmNZSU91aUdsVGlkNnZvdVpSWW4zQm9ZMzk5c09ucnFodHFKVTJydWZUa09pN08yUVBpV002TGJ3anVTM2M5Z1l1MUJhZWt1UFdxY2VUUDJtRUM5bzFGN1RfaEZaREhybnRrcXc1N1FtZGdWREktUGMxekw1aw?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9kOWRPb2FEZFcxZGFZV2dBb0E2WDcxZWJtczdoY0pHM0hzRXdtUC00bGY4ZDFTbmxydWQ4NjhmVTdXNkZWYlI4QWxmbi1obTVGbmJidkZJQnY?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxQclNIV195bkY1SWh2a1VMR21Jd1E5MmE2cFRBbE1QQmt1cmEyZ3FGZWJ4Q0QtNlM1Xzh0UVl3WWlzblBURjV2Y24yMFJoTFFVYnQxeFJqWlBoM1pCM083Rk1EM2F6MVpzOFdEellMSDFiN0ZBd2tncG5kODlVczgtSFRlTFJSdWVHMXhqSWxhTHVwRXprNm9yVEV0SGhNVVN1OUhmV2U0WnRYNk81MFFEV01wVTA1dHBUcG5NNGhyQWtQTjhDVWJrdW53WmRmZDVRM1lj?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQUWdiYmpiMDNfNFVxT1diRGVRd0RsSG9OWjFwemJqeWRocVd0c3R2THRmd3E0VkdQRDFUak56ZTBhRV9vNDJtdllRaGpHeUF4T2Jhc3VxdnJGQzZqMk4ySVNkTjNEaXNrWEJuUERMWVRBenRiTWo2U1RNUzg2dndCMW96MVBzbG5HRVJYYk9HOHpzQ19DWlJIQ19rOHkyU18zei1kTkttQm9xUnVnU0hNTjVZektUbGo2UFk4?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPMHc3bXEyTlRzVlVfQTRVNXBmWGtoa2RRc0pMVG5JWUYyWElmbk1YNVQ2emdyMlA0aFJXV1k0M0JOUDdXRlZHU05TSE9hbnRWS0RXMGNGWXV3VDdiR2pDTlQzMElqakhkSGxYcXliYVBiRXloU2pQT29BNzV4VlVVQjFGRVFKRVJoZHpsREd2bld3ZTVfR2p3cmRtTHFtSndDV1RiWkVvU0Zidw?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxOWlJKdDFnTTZtY09hRDVHTm1wam8wd000OFFRRHliOVFZcWlNSDY1RWdROFRwbGJwbHBsaFBpNlpzSEplMUZwcVpBbXJyb1dFU1VuVU1JU01pR2luajJfRDAyZ19uaWpJc2R0WVNLd29iMlJVQUlkSTRZcUUwTDMzOVZibWRPbUZu?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPNUxsaFFGWEdMUU02akJHMjVnWF9PR1BaMWVidlB3WkdvdmY4a3l1c3JjWjVad2c1NEhra2RqSF8taUE5YWlwNHNWdERhM08zcmpiYUdpcE1RTWx2dk5waC0wWHc3cmthNThOYW9aSFNGWmo3bmhveGdFZmxESWdnTFFpV0U1clNPaFQtbG50bXdHb3dHTEl5WFd1Z2xzR1pmWjZENkpNcjhSWEFTQ1BqZFdZYUVKbXdZa2JHTGREbzl0dw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQVzJVYUpVWnNEaDJ3Tko1LWNvcWFHR1ZsQ244UFUwdUxLS21aN2kwNjhmbTUtZUxqTWpKOFRwcnMyRkY2NVpsVnc5c0o2Nk0wcW9xaXhzd2x0aGNxWWpPTVJySWRWR2YzWGU0WU9VNFcyajNuWnNpZ1pWTTB6bnFrQWlmc0NUZjNfQUt3ZA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
