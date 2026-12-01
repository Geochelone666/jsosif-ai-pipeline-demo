# ACN Intelligence Report

- ticker: **ACN**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/ACN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ACN/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:12:37.897963+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 3, 'ai': 6, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/ACN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 10 named publishers; 0 exact duplicates; 13 HTTPS source links; largest publisher share 15.38%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 238.3500 |
| Return 1D (%) | -1.4431 |
| Return 1W (%) | 7.2248 |
| Return 1M (%) | -7.7021 |
| Return YTD (%) | -8.6049 |
| Return 1Y (%) | -1.9148 |
| Annualized volatility (%) | 50.5164 |
| Beta vs SPY | -0.0071 |
| Max drawdown (%) | -56.5068 |
| Sharpe (rf=0) | 0.1565 |
| Downside deviation (rf=0, %) | 35.3813 |
| Sortino (rf=0) | 0.2234 |
| Historical VaR 95% (1D, %) | 4.7187 |
| Historical ES 95% (1D, %) | 6.8166 |
| Correlation vs SPY | -0.0021 |
| Tracking error vs SPY (%) | 52.7339 |
| P/E (trailing) | 17.47 |
| P/B | 4.50 |
| EV/EBITDA | 10.66 |
| Revenue growth (%) | 6.20 |
| Forward P/E (estimate) | 14.98 |
| Gross margin (%) | 32.05 |
| Operating margin (%) | 16.42 |
| Return on equity (%) | 26.02 |
| Free cash flow yield (%) | 7.59 |
| MA50 | 225.7337 |
| Close vs MA50 (%) | 5.5890 |
| MA200 | 187.3417 |
| Close vs MA200 (%) | 27.2274 |
| RSI (14, Wilder) | 51.1142 |
| MACD (12,26) | 0.3856 |
| MACD signal (9) | 2.5370 |
| MACD histogram | -2.1514 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ACN': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 238.3500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4431 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.2248 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -7.7021 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -8.6049 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.9148 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.5164 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 35.3813 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2234 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7187 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.8166 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0021 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 52.7339 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0071 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -56.5068 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1565 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.9770 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.0500 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.4190 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 26.0250 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.5883 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.4743 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.1142 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.1514 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.5890 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 27.2274 -> Clearly above the moving-average trend level.

## TAILWINDS

### Accenture PLC Stock (ACN) Moved Up by 4.94% on Nov 25: What Investors Need To Know
- Summary: Accenture PLC Stock (ACN) Moved Up by 4.94% on Nov 25: What Investors Need To Know
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQZkQ0MU9HT1VGd1k0aGh2ZGJNOHNHeElHUXlBRWNaNDNnZnVtcUIzNzU0VGkzbzhqSnZKdmJObWZrd0ZMQ2VyXzlERDV4MS1OdFRJZ05HOFdVNHN3MTBlaFlQdU5UNFY0cE44YVBNUmlqNHNqMjZ1aFh0MEhKdXNTRkx0dklWbDloMnc?oc=5>

### Auchan Retail, Accenture and Vusion Reinvent Everyday Store Operations with AI
- Summary: Accenture partners with Auchan Retail and Vusion to integrate AI into store operations, enhancing efficiency and customer experience.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNR2dRNWs1OGlzMmx0TjhnU3Z3M1JmZ3UySzZ6LTBMWVUtUkZCU1VPbWFicjFsTWY0NmludFlwNUpPb1FjWjZRdUl0c2hJR0NRVFJZdGlSSnp6emQyV0pMR0NxSDJnaU01Rm1adkxhblFfcXQyVUszVUszNmlxZWtvcVVDaGRLcWYyanpYbFdRY0dhWHhvRk9RWHFFMUdLOEV4U2F4SDlqTTFkLW1wQjVTMEJteXdCRlRj?oc=5>

### Accenture Joins Forces with Databricks on Lakehouse Lab
- Summary: Accenture collaborates with Databricks to develop a Lakehouse Lab, combining data engineering and analytics capabilities.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNQmtuOV9OeEhaSk8xVjlWVy1IMHEyUk4tMUNxbnF4LThZVmxtZEVlYkRMMnVMQkEzcU9OSzNfS0ZZX05pX0hQbnpXdGoxSEotZ3VQMjBuekxEZzFNY0VjVDlpM1RLM3pxQ0YtMnVtNUpFdzdVaTVBSGZxSEZmZUUtc1ZkeFVGaUZMU1FndkNR?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Accenture to Acquire 70% of IAV in AI Engineering Push; ACN Stoc
- Summary: Accenture to Acquire 70% of IAV in AI Engineering Push; ACN Stoc
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxPbGl6THZMd1ZfOThjNkVSZ0tKbzRRSmVoNklKTWxXODhicjdkdWs1aW9BN1piMjlvUGJGMkVtczJmT0dZZHlZWW5yeHYxSUMwTmtXdDcwQ2lqYW1yU2U0UXdGTkVKaGFDa0tkNGNwQjhtcGJjWFhlWmVhQXBuS3Q5X011V05YNF94WmpUakstYnpKZ29ZX0tqdFc5clRWeGJiYlpsajdTc29zcFdCbDVhNQ?oc=5>

### Accenture plc (ACN) Stock: Launches Lakehouse Lab With Databricks to Advance Federal AI
- Summary: Accenture plc (ACN) Stock: Launches Lakehouse Lab With Databricks to Advance Federal AI
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxOT3VUZUV0Z0ZPY1ZwcldVR0d3eThFZnNsUFp6cFpVaEVLLWhyZU1Day1vSU5iRFNYVXlJRzFRNkxGel9CY2VyWWlKTDdUS3Q5T2YxMDhTMmMzcF9qcHJ6X2VxSTE2bG00czRsak4xTDZkMVRwQ1d3X2VqODg0R0Rhb2otUjh3SkdHSEpGZUVkR3Z5RC1jaTBlc2U0VUo2aS1NSVl6RWhZUTQ3UzF4?oc=5>

### Accenture Bets On AI Engineering As IAV Targets New Industries
- Summary: Accenture partners with IAV to expand AI engineering into new sectors.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOTVBsNFFnSmpSdUJ2azZaRmpMUE1LWHNyZHFPYmJyeTN5M0dOc1YxRHpnakRNajZYaW5kWmMzTFBEcUZ5dnJOWFFoa0ZrQkhrS0diUWxLSDU2MkswZFdUSHkyVWJpRno2emQxOUp2WEdqQy1IQ0JzYkxOaHlXdjJKMnB1RHBlQ2RoSzI1RzNUb3YtckFWOFQwMkJPMkpZWGEtRXFCQ3RsbEl2Zmo1aFJOR082TzhNaDR6eW02eQ?oc=5>

### Volkswagen and Accenture plan to expand IAV’s AI engineering work beyond cars.
- Summary: Accenture and Volkswagen collaborate to broaden IAV AI engineering beyond automotive.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxObWpDckZUWG4tbVJYbnNjYmtlNjRxWnpiVGtYZWoySjZyQ2duWVVyeU9HZTFVRDRRZDdtY2Fjc2hSalVjLVhvUk1kaXN1Q2JkWlJTOUpEd0dCWTFNTXM4QUlNVHhEMnlzcWFTMlBCRzhPQXlFUUEyTmMwSWdkVUN4YjY2VnVyWEM3ZFFWanM4RFR6TDVsYmE5TWExd3lfYXdQU2VfN1pIWnZwclhCWC1NaU1ZMzlNODJxU0xzbA?oc=5>

### Accenture's new federal data capability draws on more than 600 cleared engineers
- Summary: Accenture launches federal data capability leveraging 600+ cleared engineers.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxNTmU3c2I1Y3pLbUlSQ2xzRURxM2dsUS1EdmJ2VkpkV201MVYxdkVBZHN6TXBVTzFMMk1pRV9lUTU3X0dVYlpIM3pRT1VWN1JZR0JuM214cnhfSjdROUg3a3hFaVNncUo2SUtpMnYxSDhVUWxPc0pXUWVPTTU4SDZoOHJDZk5wVkFiYVVxMWkxU204aVduQVMxdU5ZT2FYMVBUeGdNVFlKbkF6LXMza2pzVDBuam1adw?oc=5>

### M&A News: Accenture Stock (ACN) Reverses Despite Buying 70% Stake in Volkswagen’s AI Engineering Firm
- Summary: Accenture’s acquisition of a 70% stake in Volkswagen’s AI firm backfires, causing stock reversal and investor concern.
- Date: 2026-11-30 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNNngydzVQblVmaTFicDZmMHpLc1o2WFNfbVg0WVN2dHVXaVo0ei1uaUxxYzRmSWJEV1JLNC1jekFxa2FTTUZmbmZhSENCaTBpaVdKUkZUTlR0RUpZMWVUOFpiOERvZkQ3b3ZqZUVuZlJtQ0xjYm4yUmhrWDlUeDdOOFExT1VuZXF6SzZNNmRfRENhSUo4NGxOb1BQLTBVRzhSc0N6TXZCNG5nalNGcXZaTEIwQ1Y0ZEtqWVMtSnMxUHBFOVE?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ACN** | **17.47** | **4.50** | **10.66** | **6.20** | **140,802,277,376.00 USD** | **-1.91** |
| IBM | 20.54 | 6.52 | 17.35 | 4.70 | 231,781,433,344.00 USD | -18.35 |
| CTSH | 11.57 | 1.93 | 7.04 | 4.60 | 28,337,258,496.00 USD | -16.52 |
| INFY | 15.99 | 10.15 | 20.80 | 1.40 | 52,452,372,480.00 USD | -24.31 |

Peers fetched as_of: 2026-11-30; ACN reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-01
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-16
- Revenue (latest available single quarter): 18,679,110,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- Net income (latest available single quarter): 1,991,267,000.00 USD; period 2026-06-01/2026-08-31; fiscal year/reporting period 2026/FY
- SEC link: https://www.sec.gov/Archives/edgar/data/1467373/000146737326000049/acn-20260831.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiigFBVV95cUxQZkQ0MU9HT1VGd1k0aGh2ZGJNOHNHeElHUXlBRWNaNDNnZnVtcUIzNzU0VGkzbzhqSnZKdmJObWZrd0ZMQ2VyXzlERDV4MS1OdFRJZ05HOFdVNHN3MTBlaFlQdU5UNFY0cE44YVBNUmlqNHNqMjZ1aFh0MEhKdXNTRkx0dklWbDloMnc?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNR2dRNWs1OGlzMmx0TjhnU3Z3M1JmZ3UySzZ6LTBMWVUtUkZCU1VPbWFicjFsTWY0NmludFlwNUpPb1FjWjZRdUl0c2hJR0NRVFJZdGlSSnp6emQyV0pMR0NxSDJnaU01Rm1adkxhblFfcXQyVUszVUszNmlxZWtvcVVDaGRLcWYyanpYbFdRY0dhWHhvRk9RWHFFMUdLOEV4U2F4SDlqTTFkLW1wQjVTMEJteXdCRlRj?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNQmtuOV9OeEhaSk8xVjlWVy1IMHEyUk4tMUNxbnF4LThZVmxtZEVlYkRMMnVMQkEzcU9OSzNfS0ZZX05pX0hQbnpXdGoxSEotZ3VQMjBuekxEZzFNY0VjVDlpM1RLM3pxQ0YtMnVtNUpFdzdVaTVBSGZxSEZmZUUtc1ZkeFVGaUZMU1FndkNR?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxPbGl6THZMd1ZfOThjNkVSZ0tKbzRRSmVoNklKTWxXODhicjdkdWs1aW9BN1piMjlvUGJGMkVtczJmT0dZZHlZWW5yeHYxSUMwTmtXdDcwQ2lqYW1yU2U0UXdGTkVKaGFDa0tkNGNwQjhtcGJjWFhlWmVhQXBuS3Q5X011V05YNF94WmpUakstYnpKZ29ZX0tqdFc5clRWeGJiYlpsajdTc29zcFdCbDVhNQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxOT3VUZUV0Z0ZPY1ZwcldVR0d3eThFZnNsUFp6cFpVaEVLLWhyZU1Day1vSU5iRFNYVXlJRzFRNkxGel9CY2VyWWlKTDdUS3Q5T2YxMDhTMmMzcF9qcHJ6X2VxSTE2bG00czRsak4xTDZkMVRwQ1d3X2VqODg0R0Rhb2otUjh3SkdHSEpGZUVkR3Z5RC1jaTBlc2U0VUo2aS1NSVl6RWhZUTQ3UzF4?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOTVBsNFFnSmpSdUJ2azZaRmpMUE1LWHNyZHFPYmJyeTN5M0dOc1YxRHpnakRNajZYaW5kWmMzTFBEcUZ5dnJOWFFoa0ZrQkhrS0diUWxLSDU2MkswZFdUSHkyVWJpRno2emQxOUp2WEdqQy1IQ0JzYkxOaHlXdjJKMnB1RHBlQ2RoSzI1RzNUb3YtckFWOFQwMkJPMkpZWGEtRXFCQ3RsbEl2Zmo1aFJOR082TzhNaDR6eW02eQ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxObWpDckZUWG4tbVJYbnNjYmtlNjRxWnpiVGtYZWoySjZyQ2duWVVyeU9HZTFVRDRRZDdtY2Fjc2hSalVjLVhvUk1kaXN1Q2JkWlJTOUpEd0dCWTFNTXM4QUlNVHhEMnlzcWFTMlBCRzhPQXlFUUEyTmMwSWdkVUN4YjY2VnVyWEM3ZFFWanM4RFR6TDVsYmE5TWExd3lfYXdQU2VfN1pIWnZwclhCWC1NaU1ZMzlNODJxU0xzbA?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNTmU3c2I1Y3pLbUlSQ2xzRURxM2dsUS1EdmJ2VkpkV201MVYxdkVBZHN6TXBVTzFMMk1pRV9lUTU3X0dVYlpIM3pRT1VWN1JZR0JuM214cnhfSjdROUg3a3hFaVNncUo2SUtpMnYxSDhVUWxPc0pXUWVPTTU4SDZoOHJDZk5wVkFiYVVxMWkxU204aVduQVMxdU5ZT2FYMVBUeGdNVFlKbkF6LXMza2pzVDBuam1adw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNNngydzVQblVmaTFicDZmMHpLc1o2WFNfbVg0WVN2dHVXaVo0ei1uaUxxYzRmSWJEV1JLNC1jekFxa2FTTUZmbmZhSENCaTBpaVdKUkZUTlR0RUpZMWVUOFpiOERvZkQ3b3ZqZUVuZlJtQ0xjYm4yUmhrWDlUeDdOOFExT1VuZXF6SzZNNmRfRENhSUo4NGxOb1BQLTBVRzhSc0N6TXZCNG5nalNGcXZaTEIwQ1Y0ZEtqWVMtSnMxUHBFOVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
