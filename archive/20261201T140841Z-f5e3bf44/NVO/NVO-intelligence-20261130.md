# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:35:52.571755+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 3, 'ai': 2, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 5 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 41.1400 |
| Return 1D (%) | 0.1704 |
| Return 1W (%) | 5.1099 |
| Return 1M (%) | 2.8500 |
| Return YTD (%) | -15.1066 |
| Return 1Y (%) | -12.4746 |
| Annualized volatility (%) | 44.9394 |
| Beta vs SPY | 0.8901 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.0273 |
| Downside deviation (rf=0, %) | 33.6154 |
| Sortino (rf=0) | -0.0365 |
| Historical VaR 95% (1D, %) | 3.1068 |
| Historical ES 95% (1D, %) | 6.9779 |
| Correlation vs SPY | 0.2976 |
| Tracking error vs SPY (%) | 42.9347 |
| P/E (trailing) | 10.46 |
| P/B | 5.58 |
| EV/EBITDA | 1.49 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 11.79 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 39.3574 |
| Close vs MA50 (%) | 4.5293 |
| MA200 | 42.1195 |
| Close vs MA200 (%) | -2.3255 |
| RSI (14, Wilder) | 55.3830 |
| MACD (12,26) | 0.1509 |
| MACD signal (9) | 0.0746 |
| MACD histogram | 0.0763 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 41.1400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1704 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.1099 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.8500 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -15.1066 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -12.4746 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.9394 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.6154 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0365 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1068 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.9779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2976 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.9347 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8901 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0273 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.7895 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 10.4571 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.3830 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0763 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.5293 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.3255 -> Slightly below the moving-average trend level.

## TAILWINDS

### Novo Nordisk Just Raised Its Outlook for the Third Time This Year. Is the Comeback Real?
- Summary: Novo Nordisk Just Raised Its Outlook for the Third Time This Year. Is the Comeback Real?
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxOSHNFYTFBc1F2X1U3S3VSSVJJVmptZVVlT2hmOHBBVlZsRHRTcm1DY0MwMFVqUHU3SWd4akVYb3J4cDdMdmU0Rk5hdVdOeWtBR2JnT25EdVFvbzRrRDdzeDAxVk9sWjNJdEFvZC1PRXlIaHVjMkkyblVveGNXYnhVTFkzZnlidS1Ka09PRVFDV3Z0X0NSZnNZeTlXTFdCc0tGdVdBMHBTWktYN0w3cUtiT1JRZ3R0NUhGMVVrZlFTeDZWeDg3YWgteA?oc=5>

### Novo Nordisk stock rises as buyer support drives momentum higher
- Summary: Novo Nordisk stock rises as buyer support drives momentum higher
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOdUFicUo2TTNlNkxRLS1IMFJIYTBqalR2cWluRmtEQW1vUlZLSlZjMlZScE42VGRsbUlrQ1dsXzRfNzQ0ZWxjNlpjOXVxamR4anZLZGlpd2FjempBamRJV3BxVE9MVlJPY0R0bXV0US02MmFGTmhaaWNqZDNtR1hqWDJ2LVFoNDZjTlBIaw?oc=5>

### Novo Nordisk stock advances as weak momentum tempers recent gains
- Summary: Novo Nordisk stock advances as weak momentum tempers recent gains
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPMk1tMTY4QmtJRGpxWllQZTZRNlpIeDN5enNfdDk3c043TVpTTlRsbEZjU0EwRVJFaktPX0ZkVm1mdjlXZ0FOd2JCbXlXdE5WTDJmWTR5c2tqa1h0cUswTUJZVGJONHBVMHV3LUF2UXJNM3hROWNVN0p4WXVLektDNFRueWxoc1VkQjZsSQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Novo Nordisk wins FDA Sogroya indication: NVO gains momentum
- Summary: FDA approval of Sogroya expands Novo Nordisk’s product portfolio, boosting market confidence.
- Date: 2026-11-25 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNLXVhN29zLTItTC1tUV92bzRNdEdxdG9HR3dXNmdvdldlMGo4dW5nZjQwZHhkUHRjd0NaQllZMXlCUXRBZzk1eVpiZ3NEREp6WlVRWS1NN19TaEozaF9KbDVMendub2RVRERpb3g1MldwNzR4THdRQTFESWl1bm1pcGJKZndYejBQYUlyeA?oc=5>

## RISKS

### Will Vision Warning Labels Change Novo Nordisk's (CPSE:NOVO B) Narrative
- Summary: Regulatory warning labels may alter Novo Nordisk’s market perception and sales prospects.
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNelo4VWJlNjVYNjlndzY4S2lYSmJlZ0tQMFU5Q0tRYi1PTnVRbFJlNnA5YUtkVE0zR1A0M0RjS19odTdod3lEU0p5NHI0Y1Y2aENvN2tGaTk3SnltOTZTVnhKc2draWtnQUpsZF90U2RhOGtILUt3eEloYWY1V2tlbUl2cEs4UE9idk5rR2tqcHZEMVRNb2R1R1Jn?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **10.46** | **5.58** | **1.49** | **5.60** | **182,417,113,088.00 USD** | **-12.47** |
| LLY | 45.75 | 31.20 | 27.68 | 38.60 | 1,255,629,783,040.00 USD | 30.43 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 28.87 | 1.64 | 8.92 | 15.70 | 119,940,571,136.00 EUR | 20.60 |

Peers fetched as_of: 2026-11-30; NVO reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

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

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiyAFBVV95cUxOSHNFYTFBc1F2X1U3S3VSSVJJVmptZVVlT2hmOHBBVlZsRHRTcm1DY0MwMFVqUHU3SWd4akVYb3J4cDdMdmU0Rk5hdVdOeWtBR2JnT25EdVFvbzRrRDdzeDAxVk9sWjNJdEFvZC1PRXlIaHVjMkkyblVveGNXYnhVTFkzZnlidS1Ka09PRVFDV3Z0X0NSZnNZeTlXTFdCc0tGdVdBMHBTWktYN0w3cUtiT1JRZ3R0NUhGMVVrZlFTeDZWeDg3YWgteA?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOdUFicUo2TTNlNkxRLS1IMFJIYTBqalR2cWluRmtEQW1vUlZLSlZjMlZScE42VGRsbUlrQ1dsXzRfNzQ0ZWxjNlpjOXVxamR4anZLZGlpd2FjempBamRJV3BxVE9MVlJPY0R0bXV0US02MmFGTmhaaWNqZDNtR1hqWDJ2LVFoNDZjTlBIaw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPMk1tMTY4QmtJRGpxWllQZTZRNlpIeDN5enNfdDk3c043TVpTTlRsbEZjU0EwRVJFaktPX0ZkVm1mdjlXZ0FOd2JCbXlXdE5WTDJmWTR5c2tqa1h0cUswTUJZVGJONHBVMHV3LUF2UXJNM3hROWNVN0p4WXVLektDNFRueWxoc1VkQjZsSQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNLXVhN29zLTItTC1tUV92bzRNdEdxdG9HR3dXNmdvdldlMGo4dW5nZjQwZHhkUHRjd0NaQllZMXlCUXRBZzk1eVpiZ3NEREp6WlVRWS1NN19TaEozaF9KbDVMendub2RVRERpb3g1MldwNzR4THdRQTFESWl1bm1pcGJKZndYejBQYUlyeA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNelo4VWJlNjVYNjlndzY4S2lYSmJlZ0tQMFU5Q0tRYi1PTnVRbFJlNnA5YUtkVE0zR1A0M0RjS19odTdod3lEU0p5NHI0Y1Y2aENvN2tGaTk3SnltOTZTVnhKc2draWtnQUpsZF90U2RhOGtILUt3eEloYWY1V2tlbUl2cEs4UE9idk5rR2tqcHZEMVRNb2R1R1Jn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
