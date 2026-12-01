# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:26:43.794526+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 5, 'rule': 2, 'ai': 1, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 5 unique headlines; 3 named publishers; 0 exact duplicates; 5 HTTPS source links; largest publisher share 60.0%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1076.6400 |
| Return 1D (%) | 0.0911 |
| Return 1W (%) | 2.6917 |
| Return 1M (%) | 8.2507 |
| Return YTD (%) | 31.6453 |
| Return 1Y (%) | 22.6710 |
| Annualized volatility (%) | 31.7781 |
| Beta vs SPY | -0.2012 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 0.8879 |
| Downside deviation (rf=0, %) | 18.3443 |
| Sortino (rf=0) | 1.5381 |
| Historical VaR 95% (1D, %) | 2.5765 |
| Historical ES 95% (1D, %) | 3.6033 |
| Correlation vs SPY | -0.0951 |
| Tracking error vs SPY (%) | 36.4204 |
| P/E (trailing) | 27.77 |
| P/B | -31.31 |
| EV/EBITDA | 18.07 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.52 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.96 |
| MA50 | 992.4054 |
| Close vs MA50 (%) | 8.4879 |
| MA200 | 881.9822 |
| Close vs MA200 (%) | 22.0705 |
| RSI (14, Wilder) | 59.7670 |
| MACD (12,26) | 22.6073 |
| MACD signal (9) | 27.8061 |
| MACD histogram | -5.1988 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1076.6400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.0911 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.6917 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 8.2507 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 31.6453 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 22.6710 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.7781 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.3443 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5381 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5765 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.6033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0951 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4204 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2012 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8879 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.5240 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.9552 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.7699 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 59.7670 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -5.1988 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.4879 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.0705 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson Keeps Gaining on Earnings Growth, Expanding Treatments
- Summary: McKesson Keeps Gaining on Earnings Growth, Expanding Treatments
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNR2VkeUVmU01KRXhFVVA5Q3hRRE16cGlZMEpoOUgyODZWTWdGYXJBVWFtZ2VULTRabWlkMThwWHFSeTRNLWsxR0p1WnZCQUNESFUzLVJveW9HV29yejN0cEc4ZmtoUk1naDJVQTc5RVpHdHczSm9pR0Y3MU9EUFZCRVJqOVdOSTd6TjFMbFVDb000ODc2blR6YjZsT2hWcVhDT3dRNk9uTjNINWVkblZXbnkyWQ?oc=5>

### Do Wall Street Analysts Like McKesson Stock?
- Summary: Wall Street analysts discuss McKesson’s stock performance and potential upside.
- Date: 2026-11-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOc1h0YnprSHlCSXBvX3ZJYV8xTUhNMDlPRTFVSElBQ01pY01Jb3ozWFhkUll0MDlsNndoa05nWTBjYzBpV1pWSHBzZ2VLYU83N040WmFYZDhRZTU3akFoRVFLQWwxTnpEeExpLU5VTTlFenJxRU84dF9rYnZuS2VYMzA2eUdDMHN0QlV1Uko3b0VkUS1SdS16LVlqLXNIZkVWNHc?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### McKesson (MCK) Earnings Beat Keeps Fair Value In Focus
- Summary: McKesson (MCK) Earnings Beat Keeps Fair Value In Focus
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNYzU1bnRib3liX2lHXy1jc01jQ0czZ2w1RWJ4cmN0MWNwM1RtOFhrMlBoUDhfOHFOS0ZKVUF0Y2VFaGF4aWphdEt0YlF4OGJLcDJUQ1dDMTNZZlVrdkIwdGdYMHFuc3lBYUVZNTBuYTNfeG1sa2hTZ0kxUF94WjhOV2lGbWk1aDEzR0s4MGRLbUN0Yk1rVnpKNUZVRzdJa3ZQUk9QNWczUWpVamxtdDFsenZ4bTlpWk93MGfSAb8BQVVfeXFMUGVicUxJOXBzaWVjY2E1WS1GN3FSSFlyOVg1VDBFeFVTOVpIdElwZThMSXlublRvLW9iZjQzbkdZOXFzRC02UFFOalk4eXk5S0FGWTZ2aDhuTW11b3ZNRDNFb3J4WFBRSFY3eEFHRDRFT2NZM3pDMWpSUkVLLVNhU2k1MGFsUlVjRFBrSnZtRmR4SnRHeS01eWpBOWZUWmN0dXZKdDhURVZvMWtOZTVTbDVaZkQ1cE9VQU5hYU0tUzg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **27.77** | **-31.31** | **18.07** | **7.60** | **124,305,260,544.00 USD** | **22.67** |
| COR | 19.43 | 19.09 | 13.11 | 5.50 | 66,413,985,792.00 USD | -4.70 |
| CAH | 36.33 | -21.54 | 15.64 | 5.50 | 64,905,482,240.00 USD | 33.55 |
| CNC | 22.48 | 1.48 | 5.33 | 0.20 | 32,946,776,064.00 USD | 69.17 |

Peers fetched as_of: 2026-11-30; MCK reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 29,980,000,000.00 USD; period 2011-04-01/2011-06-30; fiscal year/reporting period 2011/Q1
- Net income (latest available single quarter): 1,218,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/927653/000092765326000281/mck-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxNR2VkeUVmU01KRXhFVVA5Q3hRRE16cGlZMEpoOUgyODZWTWdGYXJBVWFtZ2VULTRabWlkMThwWHFSeTRNLWsxR0p1WnZCQUNESFUzLVJveW9HV29yejN0cEc4ZmtoUk1naDJVQTc5RVpHdHczSm9pR0Y3MU9EUFZCRVJqOVdOSTd6TjFMbFVDb000ODc2blR6YjZsT2hWcVhDT3dRNk9uTjNINWVkblZXbnkyWQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOc1h0YnprSHlCSXBvX3ZJYV8xTUhNMDlPRTFVSElBQ01pY01Jb3ozWFhkUll0MDlsNndoa05nWTBjYzBpV1pWSHBzZ2VLYU83N040WmFYZDhRZTU3akFoRVFLQWwxTnpEeExpLU5VTTlFenJxRU84dF9rYnZuS2VYMzA2eUdDMHN0QlV1Uko3b0VkUS1SdS16LVlqLXNIZkVWNHc?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNYzU1bnRib3liX2lHXy1jc01jQ0czZ2w1RWJ4cmN0MWNwM1RtOFhrMlBoUDhfOHFOS0ZKVUF0Y2VFaGF4aWphdEt0YlF4OGJLcDJUQ1dDMTNZZlVrdkIwdGdYMHFuc3lBYUVZNTBuYTNfeG1sa2hTZ0kxUF94WjhOV2lGbWk1aDEzR0s4MGRLbUN0Yk1rVnpKNUZVRzdJa3ZQUk9QNWczUWpVamxtdDFsenZ4bTlpWk93MGfSAb8BQVVfeXFMUGVicUxJOXBzaWVjY2E1WS1GN3FSSFlyOVg1VDBFeFVTOVpIdElwZThMSXlublRvLW9iZjQzbkdZOXFzRC02UFFOalk4eXk5S0FGWTZ2aDhuTW11b3ZNRDNFb3J4WFBRSFY3eEFHRDRFT2NZM3pDMWpSUkVLLVNhU2k1MGFsUlVjRFBrSnZtRmR4SnRHeS01eWpBOWZUWmN0dXZKdDhURVZvMWtOZTVTbDVaZkQ1cE9VQU5hYU0tUzg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
