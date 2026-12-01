# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:21:49.860807+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 3, 'ai': 5, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **0** exact headline/source/date matches; prior report **N/A** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 7 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 22.22%; oldest publication 2026-11-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 34.3900 |
| Return 1D (%) | -4.0725 |
| Return 1W (%) | -1.9390 |
| Return 1M (%) | 0.2916 |
| Return YTD (%) | -20.9405 |
| Return 1Y (%) | -22.3598 |
| Annualized volatility (%) | 31.5721 |
| Beta vs SPY | -0.4327 |
| Max drawdown (%) | -33.2524 |
| Sharpe (rf=0) | -0.6322 |
| Downside deviation (rf=0, %) | 22.0243 |
| Sortino (rf=0) | -0.9062 |
| Historical VaR 95% (1D, %) | 3.0361 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.2059 |
| Tracking error vs SPY (%) | 37.6554 |
| P/E (trailing) | N/A |
| P/B | 2.47 |
| EV/EBITDA | 9.25 |
| Revenue growth (%) | -2.80 |
| Forward P/E (estimate) | 10.95 |
| Gross margin (%) | 33.73 |
| Operating margin (%) | 15.62 |
| Return on equity (%) | -10.49 |
| Free cash flow yield (%) | 7.08 |
| MA50 | 33.7525 |
| Close vs MA50 (%) | 1.8889 |
| MA200 | 35.3857 |
| Close vs MA200 (%) | -2.8139 |
| RSI (14, Wilder) | 48.1757 |
| MACD (12,26) | 0.3607 |
| MACD signal (9) | 0.3471 |
| MACD histogram | 0.0136 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 34.3900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.0725 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.9390 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.2916 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -20.9405 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -22.3598 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.5721 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.0243 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.9062 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0361 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.2059 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.6554 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.4327 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -33.2524 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6322 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.9531 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 33.7280 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.6240 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -10.4950 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.0841 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.1757 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0136 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.8889 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.8139 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### General Mills Slides as Dividend Concerns and Analyst Downgrade Weigh on Shares
- Summary: General Mills Slides as Dividend Concerns and Analyst Downgrade Weigh on Shares
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQRy1KLS1ZUTZfQ1lUbTJGbUxvdkV6dU9XVExpX0xGQzFJeF91OWZxSTFsTDltVE96RDM4NEtWQ2ZDLVVGbGlTQkpoeUIwNjB2YUNUWnQzbTZpVzB5SzhlbWhnVS1NT0NQcFJ0eGNTZFV0cWJXbFBPLU1VdTJ1MlVuU2tla2ViamJhZ1dNSnFxS1JMeG40dVJTNkEyMmhQQ0djak9ockwwM2pHTjNoMHkwZlB3?oc=5>

## CATALYSTS

### General Mills (GIS) Stock Looks Fairly Valued On Sales Today
- Summary: General Mills (GIS) Stock Looks Fairly Valued On Sales Today
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPVWhIWDdadjV1RXVtckYyWkRaa3FwLU56RUY0c1ZfLTNqVnZTLUZQNVJzUHlFWFhhSk81RVNIM2R3dExvN0VrcklMMVZiRFNCYWJuUEdzZ2dHaFY5alI3S2dsa1NreDNNVTJnS05lXzhVQlUyU1pOU3BtQ0dNX1ZKS3k3NGdDWE5YaWZSRERCQ0tCZEVJa0FsMWpn?oc=5>

### General Mills (NYSE:GIS) Stock Purchased by Rep. Harriet M. Hageman
- Summary: General Mills (NYSE:GIS) Stock Purchased by Rep. Harriet M. Hageman
- Date: 2026-11-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPRDVRMGd2Sm5IM3hqVGxtZEFvbXZrbU05RE1Sbkhtb2FJM0Y2YmlEcjJWM052bmNrV0s1cFk5YkdYdTZwT0tOZ1RoTlNXMEx5OWNzRm1wWU9UVG8tMG02cWRkTFNyc2pqRmMwMEg3aXNZTmJSR0Rtd2w5VFlQNW9fRFlpT281aTFKUjR5a0N2ZzJwdWtLZmNjSG5EeHc4ZG1Pd2tROTZLX2ZlbHJITll2bTRaXzV1ME5TeFJaY1ZiT2x2WndZ?oc=5>

### General Mills stock forecast: Downside risk remains with $33.55 support in focus
- Summary: Analysts warn of downside risk, highlighting $33.55 support level for GIS shares.
- Date: 2026-11-30 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPbDNvRDJfR0VXSURieGthamdJbmdzeDRxdDBCenN1ZDNWSUo3V05XT0tBRHFOeUdtcXp5c2wyRlZDa2E5RzVOcy14X0JpaXpNZjlSY1dmd3hNYWpSVm5EOFI0SVNIcHA2dmgxMHFUQzBIb0I4U1BEWXczQkx3U0VFNWFHdlVjcXhCMVFOZ3JR?oc=5>

### General Mills, Inc. (GIS) Stock Forecasts
- Summary: Forecasts suggest modest upside potential for GIS stock in the near term.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxPN2lCcExuNFVnZm53eDNVeUpTYlQyVUlNUFBTN2VDMGpyRUhOd0s0eG9xQ1VJVURXbWlhLTJwUE84X1B1Z1NWa21QbmtnWTVSWXdFN00wV2c3akdKVTAzcDRpZ056S2tydC1vMDNWdVUyZERkcXluaHdNVXVaYVhaUnVINTBLbG9v?oc=5>

### Why General Mills (GIS) Is Back In The Spotlight
- Summary: Analysts praise GIS for strong brand presence and growth prospects.
- Date: 2026-11-25 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOSEpOWTlQQkFlTHd3czNwbXZ4bU9WWXlDYVR4ajA2bWt3TzBSVjhZNkVmYlc5blk0VnhkR1haZWM3d0tpMG5fX21TRk9GYkN3S1FROVBJci1OMTFKbV9NWldpbTJDbUQ1blBROENVY0VHZ3JFeUZubWxDb19oS0RqTEZNcFRyUjJpRmJhMm5aYjQtSUFvR0FBUGlCN0FPOXBJSjM0S3paazJSN2pZYzZOcXpuYlNiakU5R0g4Y25LT05VUFl0cF9ZZlpR0gHPAUFVX3lxTE9pRVNhY1NJSVpnS3o5eFczV2pLZUQ1MTQ4cXZ5YnNPcVg4c1VDWjQ1cFFZdTVFUmtYRmt1Nk5iWFhwVTdKYWs5N3FOZ2o0ZzNSd3RvSHprOWpUYUZ2UzhYeTYwZXFSRHc5eWpmZnp5bExsNGlLZlJHdl9tNnZ5U3piTFBtT0dib0x3T0JSakhSSzJRd2E0b3Z3aXFuTy02ak1LZERxRS1MZHl4REZxSzRRTFFJamUzcjVxZDFacWZGanZhdXRRXzFLaDIteWdUOA?oc=5>

### General Mills (NYSE:GIS) Stock Purchase Reported by Rep. Harriet M. Hageman
- Summary: Rep. Hageman purchased GIS shares, indicating institutional interest.
- Date: 2026-11-25 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxOa1hDOXZqLV81Z2lyMGduVUM2c1ZsZWEwV3h0OXQ3bGZzXzdHc3lGc21KaEp3OTllMTJITFJVUkEzV3EzMTZXbmZLb3ZkNWJJSDZabkpQNlV4NFZ2Uk0zZTdFc3hXV0dsOVR2Q3k2d1RWdk5lOVh0MWJ6NjhpSEN3ZUdCUE91b3NBcXh1OTJndjJvR2NKWEpZSGp1cTlVUzRGdkpZcnI3cHBRMWhLUXBQLUYyV21BZXJnOFNFUWwxbC13VGY3aDJOd2hxT0RkV2M?oc=5>

### Cinnamon Toast Crunch Goes Big on Snacking with New Big Squares, Now Three Times the Size
- Summary: General Mills launches larger Cinnamon Toast Crunch squares to boost snacking appeal.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNRHU3eUlITm56d0poOS1Cblh5RnBKVzNDeExnZlBackFfTjlmbzFKQ0ZnRmdQNVV0dlpJNjgxVk04UXNYZG81NExWVWQwNGhOc2g3Z2IwRmhoVTdYbTg4MWFTazBpanBneUlRMTZNY2Z2Y196RXkxSlZZQkp5d1ZHcHhKbFUzSkM0UUdfNXRyZ0dXSl9IQnpGU3hReUc1Rmc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **2.47** | **9.25** | **-2.80** | **18,387,890,176.00 USD** | **-22.36** |
| KHC | N/A | 0.83 | 8.56 | -2.00 | 30,010,064,896.00 USD | 4.52 |
| CPB | 18.34 | 1.86 | 8.97 | -7.90 | 7,180,934,144.00 USD | -16.15 |
| SJM | 60.96 | 2.42 | 9.58 | -2.00 | 13,952,874,496.00 USD | 30.19 |

Peers fetched as_of: 2026-11-30; GIS reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-23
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

- Form: 10-Q
- Filing date: 2026-09-23
- Revenue (latest available single quarter): 4,389,500,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 397,000,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/40704/000162828026063201/gis-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisgFBVV95cUxQRy1KLS1ZUTZfQ1lUbTJGbUxvdkV6dU9XVExpX0xGQzFJeF91OWZxSTFsTDltVE96RDM4NEtWQ2ZDLVVGbGlTQkpoeUIwNjB2YUNUWnQzbTZpVzB5SzhlbWhnVS1NT0NQcFJ0eGNTZFV0cWJXbFBPLU1VdTJ1MlVuU2tla2ViamJhZ1dNSnFxS1JMeG40dVJTNkEyMmhQQ0djak9ockwwM2pHTjNoMHkwZlB3?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPVWhIWDdadjV1RXVtckYyWkRaa3FwLU56RUY0c1ZfLTNqVnZTLUZQNVJzUHlFWFhhSk81RVNIM2R3dExvN0VrcklMMVZiRFNCYWJuUEdzZ2dHaFY5alI3S2dsa1NreDNNVTJnS05lXzhVQlUyU1pOU3BtQ0dNX1ZKS3k3NGdDWE5YaWZSRERCQ0tCZEVJa0FsMWpn?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPRDVRMGd2Sm5IM3hqVGxtZEFvbXZrbU05RE1Sbkhtb2FJM0Y2YmlEcjJWM052bmNrV0s1cFk5YkdYdTZwT0tOZ1RoTlNXMEx5OWNzRm1wWU9UVG8tMG02cWRkTFNyc2pqRmMwMEg3aXNZTmJSR0Rtd2w5VFlQNW9fRFlpT281aTFKUjR5a0N2ZzJwdWtLZmNjSG5EeHc4ZG1Pd2tROTZLX2ZlbHJITll2bTRaXzV1ME5TeFJaY1ZiT2x2WndZ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPbDNvRDJfR0VXSURieGthamdJbmdzeDRxdDBCenN1ZDNWSUo3V05XT0tBRHFOeUdtcXp5c2wyRlZDa2E5RzVOcy14X0JpaXpNZjlSY1dmd3hNYWpSVm5EOFI0SVNIcHA2dmgxMHFUQzBIb0I4U1BEWXczQkx3U0VFNWFHdlVjcXhCMVFOZ3JR?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxPN2lCcExuNFVnZm53eDNVeUpTYlQyVUlNUFBTN2VDMGpyRUhOd0s0eG9xQ1VJVURXbWlhLTJwUE84X1B1Z1NWa21QbmtnWTVSWXdFN00wV2c3akdKVTAzcDRpZ056S2tydC1vMDNWdVUyZERkcXluaHdNVXVaYVhaUnVINTBLbG9v?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOSEpOWTlQQkFlTHd3czNwbXZ4bU9WWXlDYVR4ajA2bWt3TzBSVjhZNkVmYlc5blk0VnhkR1haZWM3d0tpMG5fX21TRk9GYkN3S1FROVBJci1OMTFKbV9NWldpbTJDbUQ1blBROENVY0VHZ3JFeUZubWxDb19oS0RqTEZNcFRyUjJpRmJhMm5aYjQtSUFvR0FBUGlCN0FPOXBJSjM0S3paazJSN2pZYzZOcXpuYlNiakU5R0g4Y25LT05VUFl0cF9ZZlpR0gHPAUFVX3lxTE9pRVNhY1NJSVpnS3o5eFczV2pLZUQ1MTQ4cXZ5YnNPcVg4c1VDWjQ1cFFZdTVFUmtYRmt1Nk5iWFhwVTdKYWs5N3FOZ2o0ZzNSd3RvSHprOWpUYUZ2UzhYeTYwZXFSRHc5eWpmZnp5bExsNGlLZlJHdl9tNnZ5U3piTFBtT0dib0x3T0JSakhSSzJRd2E0b3Z3aXFuTy02ak1LZERxRS1MZHl4REZxSzRRTFFJamUzcjVxZDFacWZGanZhdXRRXzFLaDIteWdUOA?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxOa1hDOXZqLV81Z2lyMGduVUM2c1ZsZWEwV3h0OXQ3bGZzXzdHc3lGc21KaEp3OTllMTJITFJVUkEzV3EzMTZXbmZLb3ZkNWJJSDZabkpQNlV4NFZ2Uk0zZTdFc3hXV0dsOVR2Q3k2d1RWdk5lOVh0MWJ6NjhpSEN3ZUdCUE91b3NBcXh1OTJndjJvR2NKWEpZSGp1cTlVUzRGdkpZcnI3cHBRMWhLUXBQLUYyV21BZXJnOFNFUWwxbC13VGY3aDJOd2hxT0RkV2M?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNRHU3eUlITm56d0poOS1Cblh5RnBKVzNDeExnZlBackFfTjlmbzFKQ0ZnRmdQNVV0dlpJNjgxVk04UXNYZG81NExWVWQwNGhOc2g3Z2IwRmhoVTdYbTg4MWFTazBpanBneUlRMTZNY2Z2Y196RXkxSlZZQkp5d1ZHcHhKbFUzSkM0UUdfNXRyZ0dXSl9IQnpGU3hReUc1Rmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
