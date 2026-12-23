# V Intelligence Report

- ticker: **V**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/V/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/V/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:54:13.223776+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 17, 'rule': 2, 'ai': 6, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/V** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 17 unique headlines; 13 named publishers; 0 exact duplicates; 17 HTTPS source links; largest publisher share 17.65%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 432.7000 |
| Return 1D (%) | 1.0486 |
| Return 1W (%) | 0.9354 |
| Return 1M (%) | 7.6716 |
| Return YTD (%) | 24.3489 |
| Return 1Y (%) | 24.8687 |
| Annualized volatility (%) | 22.8367 |
| Beta vs SPY | 0.3409 |
| Max drawdown (%) | -17.1805 |
| Sharpe (rf=0) | 1.0581 |
| Downside deviation (rf=0, %) | 14.7822 |
| Sortino (rf=0) | 1.6346 |
| Historical VaR 95% (1D, %) | 1.9972 |
| Historical ES 95% (1D, %) | 3.0086 |
| Correlation vs SPY | 0.2366 |
| Tracking error vs SPY (%) | 24.5255 |
| P/E (trailing) | 35.61 |
| P/B | 22.89 |
| EV/EBITDA | 25.53 |
| Revenue growth (%) | 13.20 |
| Forward P/E (estimate) | 25.61 |
| Gross margin (%) | 97.68 |
| Operating margin (%) | 66.31 |
| Return on equity (%) | 63.51 |
| Free cash flow yield (%) | 2.57 |
| MA50 | 417.7770 |
| Close vs MA50 (%) | 3.5720 |
| MA200 | 358.9048 |
| Close vs MA200 (%) | 20.5612 |
| RSI (14, Wilder) | 57.6253 |
| MACD (12,26) | 3.2079 |
| MACD signal (9) | 4.2978 |
| MACD histogram | -1.0899 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'V': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 432.7000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0486 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.9354 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 7.6716 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 24.3489 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 24.8687 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.8367 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.7822 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6346 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.9972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0086 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2366 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5255 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3409 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -17.1805 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0581 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.6074 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.6780 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.3070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 63.5070 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.5655 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 35.6104 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.6253 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.0899 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.5720 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 20.5612 -> Clearly above the moving-average trend level.

## TAILWINDS

### Visa Powers Higher After Earnings Beat; Stock Primed For Agentic Payments
- Summary: Visa Powers Higher After Earnings Beat; Stock Primed For Agentic Payments
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZG5EeXRIR1NWMFhjcnR5TDY3UTl2YXdDVE4zUk5ZZGRfZE10S3R1Zms3eFVCS1RveFdSZGEwSFF0bFA3RGNzRmJoUWU3cDIzM1lUek40Uk56djR2dzBWVmQ0ckU2UV94MUY2T2lEWkk5MWlkYWZnTnFiNjAybEpNcHJR?oc=5>

### Visa Stock (V) Gains 1.5% as 2026 U.S. Holiday Spending Grows 5% on 9.8% Online Sales Jump
- Summary: Visa Stock (V) Gains 1.5% as 2026 U.S. Holiday Spending Grows 5% on 9.8% Online Sales Jump
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQbGZLZHFDZzI0MktMUmRJTGtWbWdWcGxac1hlX1B0czBSZnRUNnQ3SUhVU05uNGVMNWh3TTgtcFB6SG1jalJsREZKQUhONjdzbXIydEtnTks3UEdNUjdVV1hxZEhzV2dZS0hRVEI1b1ZOaU00eWUxcnFDMWxOMDcxanJZQ2dHRlQ1VlFKbHdfak13NTd1SUJSOFh1dFpZTEsya1VOOGJpZHZzcXVybUg2clc3cEQ?oc=5>

### Visa (NYSE:V) Stock Price Up 1.4% - Time to Buy?
- Summary: Visa shares rise 1.4%, indicating positive market sentiment.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPTW1SS3lNNThzUHRVOWxJMFFpVVI0R0hoQzREYWx5Yk5ZeWlUTVo1Mnp1V0JqLU1GNlRUazNKRmxjeU5VTkw4eVdodE04aXp4SW9uSU5hNVJYMkpwd0NyQXNiNU1GS1hPZXFJT0RPNkNUMkpZZVZDM09HUnJyanoxLS1DbXA4VVNfaXRfODVBZ1Q2ZGJmU2NwdWd5MzhIekh5TUdB?oc=5>

## HEADWINDS

### Tech Stocks Slide As Washington Seeks Tighter Grip On Chip Exports; Shopify, Visa Near Buy Points
- Summary: Visa stock near buy points amid tech slide, reflecting potential downside pressure.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQRlJRNk9UbElDbXBWbVp6bmJPYXNhQVpkanVnS0lWX1dnaU9ucXZpUWxsTS1oT1pudWd5V1hCekdNMC1vUm1ZdlZjbHJWZHpnNi0xOHRxUTlmVGJjbWg3MW42R1cyMlg4UjU1czRzSHlLNVQzUGxnMzdDdUt3M0JBckQwVjJzd3BSVEg1WkVwd0VrZVIyRU5Yd0hLTzFqMTRIU0lQd2F3?oc=5>

## CATALYSTS

### Visa vs. Mastercard: Which Payment Stock Looks Better Going Into 2027?
- Summary: Comparison of Visa and Mastercard prospects for 2027.
- Date: 2026-12-17 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOUlV1NjA3TnRGYTBBWGpyemlkc2xYcWtXVXZKM1ZOOXNBd3pKcmJDU0I2RDlKLUJuVFNuX3NKWWVZM2xXcjhLaEhzcGpDaFVPWVY2Wml5cngxa1Vhdk0zRE9USkN5SUNnNUpMbEhaVzdrM2lmWnVCRVJqU1o1dnNTdXp2alpEaUNtc0ZMUFBESVFTV2JYSEhETXd3?oc=5>

### What Visa (V) Got for Roughly $2.4 Billion
- Summary: Visa acquired a company for about $2.4 billion.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPcGk0cmwxa0lXV2xXQTR1Ri1kSk5RQzkxTUEwWjJ4cElDbWNKNVBwMEdlUlNPYjBTQ3N6Qm5YdHVyNlFYZjlSNUY3TW1NRWFNeDBMU2VFemx6Sk1sOXBXUWpHOUhoOTFEeVlvTDdmZzNMSGctOE9LYjJKZFFuSUVScjNrNHNWaWlhMTBOTUNn?oc=5>

### Visa Tokenized Stock (Backpack Securities): Funding, Investors, Team and Key Events
- Summary: Visa launches tokenized stock, expanding product offerings.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMid0FVX3lxTE9jNUJiQVFvMkRBQ25NT0Zuc3JLZXdjaS1EaUxCSl9pZHV1dW5RcENRRTFCYW5Ubi01dWcyUDhVY3JNSFg1RDJiTGJfMFYzT3VsZkxmalpuMEZFdTljTWV2YjJuR0cxdmZ0Qm5Xd3Z5dXAtY1puYnFR?oc=5>

### Visa Finds U.S. Holiday Retail Spending Rose 5% in 2026
- Summary: Visa reports 5% rise in holiday retail spending, supporting revenue outlook.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdi1oalk5bG54WmdrczUxalktSDV5Tm5zZmw1TTE3OTBHd0paZUtncnc4NnEteXlsaWhtLWU2TkpjZ0RYNUs1YW5EOUVkdXFnSExHSFVuZVhIcENURWtmTkZzN0NRWEVYMFlJdXFTVXRvaEtrcGFJRmZvRzBMSlN5YTBlT2RVQ09lVUJSbk53dFBjWjluRVJ5ME45M2ZaRnVvazkzcUpieE4yam96SUVzVXQtUk1UQmdTdnF3?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **V** | **35.61** | **22.89** | **25.53** | **13.20** | **817,905,336,320.00 USD** | **24.87** |
| MA | 35.05 | 86.51 | 25.93 | 14.00 | 583,583,465,472.00 USD | 15.90 |
| PYPL | 10.61 | 2.39 | 7.69 | 2.00 | 46,197,063,680.00 USD | -6.30 |
| AXP | 16.92 | 5.63 | N/A | 11.30 | 201,360,064,512.00 USD | -19.55 |

Peers fetched as_of: 2026-12-22; V reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-01-26 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 5,840,000,000.00 USD; period 2019-04-01/2019-06-30; fiscal year/reporting period 2019/Q3
- Net income (latest available single quarter): 5,628,000,000.00 USD; period 2026-04-01/2026-06-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1403161/000140316126000134/v-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZG5EeXRIR1NWMFhjcnR5TDY3UTl2YXdDVE4zUk5ZZGRfZE10S3R1Zms3eFVCS1RveFdSZGEwSFF0bFA3RGNzRmJoUWU3cDIzM1lUek40Uk56djR2dzBWVmQ0ckU2UV94MUY2T2lEWkk5MWlkYWZnTnFiNjAybEpNcHJR?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQbGZLZHFDZzI0MktMUmRJTGtWbWdWcGxac1hlX1B0czBSZnRUNnQ3SUhVU05uNGVMNWh3TTgtcFB6SG1jalJsREZKQUhONjdzbXIydEtnTks3UEdNUjdVV1hxZEhzV2dZS0hRVEI1b1ZOaU00eWUxcnFDMWxOMDcxanJZQ2dHRlQ1VlFKbHdfak13NTd1SUJSOFh1dFpZTEsya1VOOGJpZHZzcXVybUg2clc3cEQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPTW1SS3lNNThzUHRVOWxJMFFpVVI0R0hoQzREYWx5Yk5ZeWlUTVo1Mnp1V0JqLU1GNlRUazNKRmxjeU5VTkw4eVdodE04aXp4SW9uSU5hNVJYMkpwd0NyQXNiNU1GS1hPZXFJT0RPNkNUMkpZZVZDM09HUnJyanoxLS1DbXA4VVNfaXRfODVBZ1Q2ZGJmU2NwdWd5MzhIekh5TUdB?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQRlJRNk9UbElDbXBWbVp6bmJPYXNhQVpkanVnS0lWX1dnaU9ucXZpUWxsTS1oT1pudWd5V1hCekdNMC1vUm1ZdlZjbHJWZHpnNi0xOHRxUTlmVGJjbWg3MW42R1cyMlg4UjU1czRzSHlLNVQzUGxnMzdDdUt3M0JBckQwVjJzd3BSVEg1WkVwd0VrZVIyRU5Yd0hLTzFqMTRIU0lQd2F3?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOUlV1NjA3TnRGYTBBWGpyemlkc2xYcWtXVXZKM1ZOOXNBd3pKcmJDU0I2RDlKLUJuVFNuX3NKWWVZM2xXcjhLaEhzcGpDaFVPWVY2Wml5cngxa1Vhdk0zRE9USkN5SUNnNUpMbEhaVzdrM2lmWnVCRVJqU1o1dnNTdXp2alpEaUNtc0ZMUFBESVFTV2JYSEhETXd3?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPcGk0cmwxa0lXV2xXQTR1Ri1kSk5RQzkxTUEwWjJ4cElDbWNKNVBwMEdlUlNPYjBTQ3N6Qm5YdHVyNlFYZjlSNUY3TW1NRWFNeDBMU2VFemx6Sk1sOXBXUWpHOUhoOTFEeVlvTDdmZzNMSGctOE9LYjJKZFFuSUVScjNrNHNWaWlhMTBOTUNn?oc=5
- https://news.google.com/rss/articles/CBMid0FVX3lxTE9jNUJiQVFvMkRBQ25NT0Zuc3JLZXdjaS1EaUxCSl9pZHV1dW5RcENRRTFCYW5Ubi01dWcyUDhVY3JNSFg1RDJiTGJfMFYzT3VsZkxmalpuMEZFdTljTWV2YjJuR0cxdmZ0Qm5Xd3Z5dXAtY1puYnFR?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOdi1oalk5bG54WmdrczUxalktSDV5Tm5zZmw1TTE3OTBHd0paZUtncnc4NnEteXlsaWhtLWU2TkpjZ0RYNUs1YW5EOUVkdXFnSExHSFVuZVhIcENURWtmTkZzN0NRWEVYMFlJdXFTVXRvaEtrcGFJRmZvRzBMSlN5YTBlT2RVQ09lVUJSbk53dFBjWjluRVJ5ME45M2ZaRnVvazkzcUpieE4yam96SUVzVXQtUk1UQmdTdnF3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
