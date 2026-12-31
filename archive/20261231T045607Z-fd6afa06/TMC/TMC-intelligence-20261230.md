# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:12:47.861784+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 1, 'ai': 7, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 9 named publishers; 2 exact duplicates; 12 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2.3300 |
| Return 1D (%) | -2.9167 |
| Return 1W (%) | 10.9524 |
| Return 1M (%) | 13.1068 |
| Return YTD (%) | -62.2366 |
| Return 1Y (%) | -62.1138 |
| Annualized volatility (%) | 96.1599 |
| Beta vs SPY | 3.1127 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.5413 |
| Downside deviation (rf=0, %) | 63.6469 |
| Sortino (rf=0) | -0.8178 |
| Historical VaR 95% (1D, %) | 8.6844 |
| Historical ES 95% (1D, %) | 11.5949 |
| Correlation vs SPY | 0.5141 |
| Tracking error vs SPY (%) | 89.0435 |
| P/E (trailing) | N/A |
| P/B | -23.54 |
| EV/EBITDA | -5.18 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.38 |
| MA50 | 2.2087 |
| Close vs MA50 (%) | 5.4919 |
| MA200 | 3.9648 |
| Close vs MA200 (%) | -41.2332 |
| RSI (14, Wilder) | 54.2243 |
| MACD (12,26) | 0.0238 |
| MACD signal (9) | -0.0401 |
| MACD histogram | 0.0639 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2.3300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.9167 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 10.9524 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 13.1068 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -62.2366 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -62.1138 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 96.1599 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 63.6469 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8178 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.6844 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.5949 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5141 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 89.0435 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.1127 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.5413 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.3807 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.2243 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0639 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.4919 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -41.2332 -> Clearly below the moving-average trend level.

## TAILWINDS

### The Metals Company (TMC) Stock Is Up 14.1% Today: Rare-Earth Stocks Rally
- Summary: The Metals Company (TMC) Stock Is Up 14.1% Today: Rare-Earth Stocks Rally
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPcTlkaTFrRUxaWkVOejVsY1NQZlVzY1NjcTk2YjVSOEFCLVFSQ09GQTBYWng5QlRteFZqbnVwd3dDOVduN2xYM3JTcHNHMHMtVmE1ZWp4Q3dxWmpocVp2UnVUdGZMUU1YRHkyeGFnSEttY00zT1l5TlhONGg3WDZvd3VPVF84cXg4OWUxeHYxejl0eDFyV0xIWEVxdGZPMGJPVzlCWXp6cks2Zw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### TMC the metals company: Certified, But Not Yet Cleared To Dive
- Summary: TMC has received certification for deep‑sea mining but still awaits final clearance, indicating progress toward operational readiness.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQeE9vN3FTazAtTXppMjJTU1V4OFFRV09IRjlxbGtJbHNaQlExUUlDR0oxdzNoU2V2SGxZRTJFcWFkM2tGMHVNVnY4QnA2UHg2SlgyYTFyRFVEamU2SDA1UFhkSXUxWmtHd2M5a05nUjJ6b24xN3JmdUdxVjhtZDliU3BnNEZBSXJVVnZ4UUw5WmhseEdocFNfM2V3bXBUdw?oc=5>

### The Metals Company Falls 1% as Early Gains Fade
- Summary: TMC shares dip 1%, showing a slight pullback.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxPV3ZMTHZYNnJGRmk0aFNndFZzSUtKeElsMDlQS2pmbElTQXFCZlhNYnpSQWxQNjEyQXR4aE9kUmQ2M1lLVExqdWlkbWFzeXdITjFxalBnTTZ1cHo3RXRXUFVMb255bWl0dWxLcUpsWW5jbl9tZjZMR093Wk9pc2MtbTNOV1Q?oc=5>

### TMC Q3: A Leaner Path to First Production
- Summary: TMC reported Q3 results, outlining a streamlined approach to reach first production, signaling operational efficiency.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPNjFNc1lYaU5HaGg3QVpOcm9qN0NCcmxOSUkzVzVvS3V1NTBiTy1NcHhnY2VCTTlaWGhTNmtpZFBhX3h4cTVkbEV0Y3NtLTBqUVE4aWw4dzJXZWlsb3pmZ0Fnc3U3UEJ5WEFoUVhLbmtydUtTZGotUmN0emstOThPcDRldzNOS0xpeGtobVFUTTVKTEV6UmN5NmpjSQ?oc=5>

### Export Control Reform Puts TMC The Metals Stock In Focus
- Summary: Export control changes spotlight TMC, potentially affecting its market position.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPX1dFMTVSNWViVk9ZVlNwbjBSTkNzRmhhZ0pKQXdNaWtaMVN4YXpkZl9GRDhaNm9jU2REd1AtMzZQOWhkSExkaDhZWjc1VElMaVFXLVlTNW92NkJyMXA2UWRpQXREMmM5d3JNT1Bicjl2b1NYNGtTblRYMmI2QmNZME16RVhpMFBVenJ6RTlrWVBKOE1sWlh2dkdnTQ?oc=5>

### Why Investors Dumped TMC the metals company (TMC) Ahead of 2027
- Summary: Investors sold TMC shares before 2027, indicating concerns about future performance.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOVHhFbVI1ZUhoUlVMWERaSWFodkJLaGRXMV9iUEV2bmJhVHNxVjFjcnE0aERZMXV2SEdHenhORXlsNXRCTThLM3RHX2pKY3hQTTJYTlFxZ240ajUyRldyVlVMLXpNUXQ3NnVrTFhPalBjdlY5bDNlTUNINzk1TkNScEVrYUhuekFIR1I3cWRIMGx2clBRNXNHOFd4VTE?oc=5>

### Why Is TMC Stock Gaining Tuesday?
- Summary: TMC shares rose on Tuesday, reflecting positive market sentiment.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQVk56SHNWbFZqcXVIQW5yQ09Gc1hxX2IxRU8xQXluSDVsSzJJdy11eFAxZGlPV1Q4NmotY3VrTTNLM0N5Wk9vNDNWMmhsQUZiNk45NHZsc1V6emx2aGpzQ0NBa0l4NlpNc0xNb3NhTzJERVJNS1JTWmRoSjAzeVd4UDJ3bEE5UnR5eFA3QXRhUm5qajJCcjdn?oc=5>

### Why The Metals Company Stock Rocketed Higher Today
- Summary: TMC stock surged today, suggesting strong investor interest.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPQmVabGZldGRWbDljYUtkSW01RUVjZHJROFRBMlZrYmUtSTlIZ3ZuNi1OXzRzS2FXckJReDEwSlhvcE85T0NBYnVqYVdpT0tYbWlIUU16TGZINFY2YTYzLW1sb250Mno4YmJNUWV0SWJXSkNUbDFieUVrVk1DTTRqVWMxU1pnbnBqdTA4ZmNlb3BLcm92NTh4TktVLXFrUQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-23.54** | **-5.18** | **N/A** | **1,318,763,520.00 USD** | **-62.11** |
| MP | N/A | 3.84 | 121.23 | 190.90 | 7,496,167,936.00 USD | -16.63 |
| LAC | 3.29 | 0.28 | -21.18 | N/A | 433,934,944.00 USD | -73.92 |
| VALE | 59.19 | 1.04 | 1.84 | -3.90 | 40,302,084,096.00 USD | -25.65 |

Peers fetched as_of: 2026-12-30; TMC reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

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
- Filing date: 2026-11-12
- Revenue (latest available single quarter): 410,000.00 USD; period 2024-04-01/2024-06-30; fiscal year/reporting period 2024/Q2
- Net income (latest available single quarter): -28,361,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1798562/000162828026073463/tmc-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPcTlkaTFrRUxaWkVOejVsY1NQZlVzY1NjcTk2YjVSOEFCLVFSQ09GQTBYWng5QlRteFZqbnVwd3dDOVduN2xYM3JTcHNHMHMtVmE1ZWp4Q3dxWmpocVp2UnVUdGZMUU1YRHkyeGFnSEttY00zT1l5TlhONGg3WDZvd3VPVF84cXg4OWUxeHYxejl0eDFyV0xIWEVxdGZPMGJPVzlCWXp6cks2Zw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQeE9vN3FTazAtTXppMjJTU1V4OFFRV09IRjlxbGtJbHNaQlExUUlDR0oxdzNoU2V2SGxZRTJFcWFkM2tGMHVNVnY4QnA2UHg2SlgyYTFyRFVEamU2SDA1UFhkSXUxWmtHd2M5a05nUjJ6b24xN3JmdUdxVjhtZDliU3BnNEZBSXJVVnZ4UUw5WmhseEdocFNfM2V3bXBUdw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxPV3ZMTHZYNnJGRmk0aFNndFZzSUtKeElsMDlQS2pmbElTQXFCZlhNYnpSQWxQNjEyQXR4aE9kUmQ2M1lLVExqdWlkbWFzeXdITjFxalBnTTZ1cHo3RXRXUFVMb255bWl0dWxLcUpsWW5jbl9tZjZMR093Wk9pc2MtbTNOV1Q?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPNjFNc1lYaU5HaGg3QVpOcm9qN0NCcmxOSUkzVzVvS3V1NTBiTy1NcHhnY2VCTTlaWGhTNmtpZFBhX3h4cTVkbEV0Y3NtLTBqUVE4aWw4dzJXZWlsb3pmZ0Fnc3U3UEJ5WEFoUVhLbmtydUtTZGotUmN0emstOThPcDRldzNOS0xpeGtobVFUTTVKTEV6UmN5NmpjSQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPX1dFMTVSNWViVk9ZVlNwbjBSTkNzRmhhZ0pKQXdNaWtaMVN4YXpkZl9GRDhaNm9jU2REd1AtMzZQOWhkSExkaDhZWjc1VElMaVFXLVlTNW92NkJyMXA2UWRpQXREMmM5d3JNT1Bicjl2b1NYNGtTblRYMmI2QmNZME16RVhpMFBVenJ6RTlrWVBKOE1sWlh2dkdnTQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOVHhFbVI1ZUhoUlVMWERaSWFodkJLaGRXMV9iUEV2bmJhVHNxVjFjcnE0aERZMXV2SEdHenhORXlsNXRCTThLM3RHX2pKY3hQTTJYTlFxZ240ajUyRldyVlVMLXpNUXQ3NnVrTFhPalBjdlY5bDNlTUNINzk1TkNScEVrYUhuekFIR1I3cWRIMGx2clBRNXNHOFd4VTE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQVk56SHNWbFZqcXVIQW5yQ09Gc1hxX2IxRU8xQXluSDVsSzJJdy11eFAxZGlPV1Q4NmotY3VrTTNLM0N5Wk9vNDNWMmhsQUZiNk45NHZsc1V6emx2aGpzQ0NBa0l4NlpNc0xNb3NhTzJERVJNS1JTWmRoSjAzeVd4UDJ3bEE5UnR5eFA3QXRhUm5qajJCcjdn?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPOVpHZzNTNHlWcDFFSEp5Mkh2SmdBYVk5ZnctV2xjOWNNTmdXbnA1WGdnVUhDdnVNZXZ6aHM5YWtERV84SkJKVTZHcXFMTTg4MldFenh3SGhMVms4bG9ieVNuN25UbXljcnBnS2Vqek0wUnlxa3pOLTB4OGp5YmxKN0FWeWxKODg4Ni1tWHlmOWlOM3I3Rnc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPQmVabGZldGRWbDljYUtkSW01RUVjZHJROFRBMlZrYmUtSTlIZ3ZuNi1OXzRzS2FXckJReDEwSlhvcE85T0NBYnVqYVdpT0tYbWlIUU16TGZINFY2YTYzLW1sb250Mno4YmJNUWV0SWJXSkNUbDFieUVrVk1DTTRqVWMxU1pnbnBqdTA4ZmNlb3BLcm92NTh4TktVLXFrUQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOVTgzdEJOeUdqY0hpeDdtOElHa3dITHVMbmVVaHo3dkg4cEdsZWMyakc4OE1Ec2Vmblh6TVo3ZHU5T2VKal9zdmJmeUd0NHY2SDZkNFloY3gtcVVoUTV0LVE1MnZndUZiUlFZaWN1QlJ5UEJTV1dsNzByNzdvcEVzcTRQZVVNNlZhaWRkcU1zWVl6cnhBdzRXdnFvVlFrVGM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
