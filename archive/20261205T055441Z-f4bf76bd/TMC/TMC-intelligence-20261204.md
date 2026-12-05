# TMC Intelligence Report

- ticker: **TMC**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/TMC/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/TMC/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T06:06:16.076298+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 2, 'ai': 6, 'unknown': 0})
- AI model(s) actually used: **N/A (no successful AI classification call)**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/TMC** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 5 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-11-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 2.3000 |
| Return 1D (%) | -6.5041 |
| Return 1W (%) | 9.0047 |
| Return 1M (%) | -0.4329 |
| Return YTD (%) | -62.7229 |
| Return 1Y (%) | -70.5128 |
| Annualized volatility (%) | 94.3057 |
| Beta vs SPY | 3.3040 |
| Max drawdown (%) | -83.8983 |
| Sharpe (rf=0) | -0.8326 |
| Downside deviation (rf=0, %) | 64.6662 |
| Sortino (rf=0) | -1.2142 |
| Historical VaR 95% (1D, %) | 8.8909 |
| Historical ES 95% (1D, %) | 11.9998 |
| Correlation vs SPY | 0.5288 |
| Tracking error vs SPY (%) | 87.2708 |
| P/E (trailing) | N/A |
| P/B | -23.23 |
| EV/EBITDA | -5.11 |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 0.00 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.39 |
| MA50 | 2.6315 |
| Close vs MA50 (%) | -12.5974 |
| MA200 | 4.3120 |
| Close vs MA200 (%) | -46.6602 |
| RSI (14, Wilder) | 50.7422 |
| MACD (12,26) | -0.0980 |
| MACD signal (9) | -0.2025 |
| MACD histogram | 0.1045 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'TMC': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 2.3000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -6.5041 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.0047 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.4329 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -62.7229 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -70.5128 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 94.3057 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 64.6662 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.2142 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 8.8909 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 11.9998 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5288 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 87.2708 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3040 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -83.8983 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.8326 -> Negative risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.3857 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.7422 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1045 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -12.5974 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -46.6602 -> Clearly below the moving-average trend level.

## TAILWINDS

### TMC the metals company (NASDAQ:TMC) Penny Stock Gains 15% as NOAA Targets a Mid-December Certification Decision
- Summary: TMC the metals company (NASDAQ:TMC) Penny Stock Gains 15% as NOAA Targets a Mid-December Certification Decision
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxQV1VoUzNsYVdzeWVsVS1pV1dRSTVKWmFyNUJTYjRfVHNBTXJsYlBXV1RvRUJQckNPbjQzUDBjZTluN1dweGNFUzQtRTJfaWt5UklLWjhscWFETDZfT3JhYWt5Nm5GYW1xOEthUnU3RGg1T2JpRk1xSkN0VVJNRVhNUlZTdU11cmluWmZJcjM5U1pxem8xRzFneUdLUnBqZ3V1NnRVb0dta0JtcXcxbUZMNHVoMXhsbDdWVWxiWmhpSXNmTEFKMGlkeGttVFJPZEpqTkpHdUNNUnFzZw?oc=5>

### The Metals Company (NASDAQ:TMC) Stock: Mining Rally Powers a Materials-Driven Rotation
- Summary: The Metals Company (NASDAQ:TMC) Stock: Mining Rally Powers a Materials-Driven Rotation
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQMmx2TEdkYzg5cE80MEFZNmpVTVJWVkdZLXY1bVF3VTZqY3JrRkN2VzRhTWI4NE1GN3p6NGc0UEE3WTFMY1ZQd0trNEZxcjFvcWdUb0oxZ2pqbDF0NWVLYTRaY19UOVVsZFhMTk9SWkprOVRMRU0wUFc2VElQYkRQX2FDcXlKeG9MYXl6QWgtYWNBcE5NbnVEanRUbHFWLXI2Q0Z2OE9Rdk50N2Y3V1FCZFZleTE?oc=5>

### The Metals Company Jumps 14% Today
- Summary: Stock surged 14% today, reflecting positive market sentiment.
- Date: 2026-12-01 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQc0JCV2xGR3lBLTFPb29SdFZWQU5LUEJHZmNZTjVOajc0QUZGX0VteXRwU09ZZFJTRGJVOTdWbGR4Q0JKNE5JRWxuOW9vZFd2V195T1dlYWxZX19Kckp5M1N5bExCT082UkRPQVM1SXAwS3U1ZnBtTWlBWmlvdmV1V01VOW0?oc=5>

## HEADWINDS

### TMC The Metals (TMC) Stock Looks Hard To Pin Down On Permit Progress
- Summary: Stock volatility due to uncertain permit progress.
- Date: 2026-12-02 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOWk0wYVlrUHpVdVJLUFh6ckw2bnphaHJQalFkOTREamlFQ21adEJtMVI5b3pGWEVKbFpNTWxKMDBUMmxxX0M1bGUtVWQ1dGpGWm9XR3JCSkgxNk1KbG00ZU9oTmVwTmNMOFhOYWVpSU9DanRYZ1NqNkgzd0gyVTRVaHM5LTRENTQ2Tk9fSVBDRGVDYTBZNXc?oc=5>

### Insiders Sold US$2.4m Of TMC the Metals Stock Possibly Sending Warning Sign
- Summary: Insider sales of $2.4m may signal a warning sign for the company.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNOE9uLVFuNGZhdzZodUdOTjRLOGp6c2JQOVhBTGZPMGlGUzZfX1dUbVhPQmxNMkYyMkdDNHY0TEV5NlJaNnlTaEliLW1ValVRa2VFRVhZQU80OFp3Y0xDRXp1T1MyajFoR29YWEVCMWduMXhEWWkwNlFWWjhCcVZyeVdhNVFVcUI3dFdubml2eTRpRlE?oc=5>

## CATALYSTS

### TMC the Metals Company (NASDAQ:TMC) Stock Sees Unusual Volume: Third Quarter 2026 Results, NOAA Permitting Update and Offshore Plan
- Summary: Unusual volume tied to Q3 2026 results, NOAA permitting, and offshore plan.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxNOUJieDVkelVONnJuc0RCZ0JPYnZRSnJaM1JuUmo0dXZ5OU9uQzdibVFfRTFQM2VJaTAxMGVBODNrc0tIQS0zZFNFZFJ1UzJOZDlZTzFQRmxOb0FlbThJVWxwcnpwNW9NUVBnNHJjQWNTaXFzUm50WjQ3cS1fT2NMbGZ0MnZUSzZQTXJQeGV4X0U4TTF3MGgwWEFwbTEzdUoxZVE0VXIwNkIzM2x3aUUzRWE2OVZMeHJIS2FhYi11RDE4T1lwQzlaTjJyQzdhVEY3eTJwdzdxaEMta1FMbU9Jb09lb0ZaR0ZDWGpEZV9xbw?oc=5>

### Why TMC the Metals Company (NASDAQ:TMC) Jumped on the Nasdaq Composite: Deep-Sea Metals Stocks Rallied
- Summary: TMC’s stock surged, contributing to a broader rally in deep‑sea metals shares on the Nasdaq Composite.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxNc2NERC12akF3bFMtajZ4Y1pWLTlmdHQ1SU95SDBobG5vSWhNZ2NPSmtaNjB5Z2FHdnh4VnJGZEtnRDVBeDd5S0podk04VG9MV0xhWXBYcEVJeVdpMjB4aUhaUjk3VXpWeExTOVZoX2Yxc1hHNEF6VjZfakFhOENZWDJ0Qnh6cmhhcU8xdHFfVGtONmZ5M0R1Z1lZaDlBYzBBc0x5U252MHdMZ1FJVnNUNk1RZi1zUFZxTE41aU9NNG5Cd2F3cTNRd1hn?oc=5>

## RISKS

### With NOAA Certification Decision Expected by Mid-December, TMC the metals company (NASDAQ:TMC) Penny Stock Climbs 15%
- Summary: Awaiting NOAA certification decision; stock climbs 15% amid anticipation.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxQeXNfaXZhY0d0NlVmc2NVNnB5NkpSRnhSek5mQllqb0ZRekItZ1VKeVc2UnRSTm5CS1hheEdfVWNoUUJXSmswRWQ0RFNLSDVNeVAtOVZRMnJqUWM2N0pzU2d4eUpkSTRhNk1PYVY0YkhNcEVIREdxcGw2ZFVheFE1WWRMYjk2dVpOSEZwOUYwUmlzLXRVaTJNUU00SE94bmpQWmJVbllxbVhpazJfR3B4TnVWUWRKNWEyWVhXVW9PQVF5Q1JoZW5zbDJQaGNZRWZGcVJTX3V2ZXZoTHBn?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **TMC** | **N/A** | **-23.23** | **-5.11** | **N/A** | **1,301,783,808.00 USD** | **-70.51** |
| MP | N/A | 3.62 | 114.39 | 190.90 | 7,070,107,648.00 USD | -35.83 |
| LAC | 3.36 | 0.30 | -21.53 | N/A | 456,575,072.00 USD | -77.76 |
| VALE | 60.18 | 1.12 | 1.89 | -3.90 | 43,536,461,824.00 USD | -18.30 |

Peers fetched as_of: 2026-12-04; TMC reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-12
- Next expected earnings: 2027-03-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMi2gFBVV95cUxQV1VoUzNsYVdzeWVsVS1pV1dRSTVKWmFyNUJTYjRfVHNBTXJsYlBXV1RvRUJQckNPbjQzUDBjZTluN1dweGNFUzQtRTJfaWt5UklLWjhscWFETDZfT3JhYWt5Nm5GYW1xOEthUnU3RGg1T2JpRk1xSkN0VVJNRVhNUlZTdU11cmluWmZJcjM5U1pxem8xRzFneUdLUnBqZ3V1NnRVb0dta0JtcXcxbUZMNHVoMXhsbDdWVWxiWmhpSXNmTEFKMGlkeGttVFJPZEpqTkpHdUNNUnFzZw?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQMmx2TEdkYzg5cE80MEFZNmpVTVJWVkdZLXY1bVF3VTZqY3JrRkN2VzRhTWI4NE1GN3p6NGc0UEE3WTFMY1ZQd0trNEZxcjFvcWdUb0oxZ2pqbDF0NWVLYTRaY19UOVVsZFhMTk9SWkprOVRMRU0wUFc2VElQYkRQX2FDcXlKeG9MYXl6QWgtYWNBcE5NbnVEanRUbHFWLXI2Q0Z2OE9Rdk50N2Y3V1FCZFZleTE?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQc0JCV2xGR3lBLTFPb29SdFZWQU5LUEJHZmNZTjVOajc0QUZGX0VteXRwU09ZZFJTRGJVOTdWbGR4Q0JKNE5JRWxuOW9vZFd2V195T1dlYWxZX19Kckp5M1N5bExCT082UkRPQVM1SXAwS3U1ZnBtTWlBWmlvdmV1V01VOW0?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOWk0wYVlrUHpVdVJLUFh6ckw2bnphaHJQalFkOTREamlFQ21adEJtMVI5b3pGWEVKbFpNTWxKMDBUMmxxX0M1bGUtVWQ1dGpGWm9XR3JCSkgxNk1KbG00ZU9oTmVwTmNMOFhOYWVpSU9DanRYZ1NqNkgzd0gyVTRVaHM5LTRENTQ2Tk9fSVBDRGVDYTBZNXc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNOE9uLVFuNGZhdzZodUdOTjRLOGp6c2JQOVhBTGZPMGlGUzZfX1dUbVhPQmxNMkYyMkdDNHY0TEV5NlJaNnlTaEliLW1ValVRa2VFRVhZQU80OFp3Y0xDRXp1T1MyajFoR29YWEVCMWduMXhEWWkwNlFWWjhCcVZyeVdhNVFVcUI3dFdubml2eTRpRlE?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxNOUJieDVkelVONnJuc0RCZ0JPYnZRSnJaM1JuUmo0dXZ5OU9uQzdibVFfRTFQM2VJaTAxMGVBODNrc0tIQS0zZFNFZFJ1UzJOZDlZTzFQRmxOb0FlbThJVWxwcnpwNW9NUVBnNHJjQWNTaXFzUm50WjQ3cS1fT2NMbGZ0MnZUSzZQTXJQeGV4X0U4TTF3MGgwWEFwbTEzdUoxZVE0VXIwNkIzM2x3aUUzRWE2OVZMeHJIS2FhYi11RDE4T1lwQzlaTjJyQzdhVEY3eTJwdzdxaEMta1FMbU9Jb09lb0ZaR0ZDWGpEZV9xbw?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxNc2NERC12akF3bFMtajZ4Y1pWLTlmdHQ1SU95SDBobG5vSWhNZ2NPSmtaNjB5Z2FHdnh4VnJGZEtnRDVBeDd5S0podk04VG9MV0xhWXBYcEVJeVdpMjB4aUhaUjk3VXpWeExTOVZoX2Yxc1hHNEF6VjZfakFhOENZWDJ0Qnh6cmhhcU8xdHFfVGtONmZ5M0R1Z1lZaDlBYzBBc0x5U252MHdMZ1FJVnNUNk1RZi1zUFZxTE41aU9NNG5Cd2F3cTNRd1hn?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxQeXNfaXZhY0d0NlVmc2NVNnB5NkpSRnhSek5mQllqb0ZRekItZ1VKeVc2UnRSTm5CS1hheEdfVWNoUUJXSmswRWQ0RFNLSDVNeVAtOVZRMnJqUWM2N0pzU2d4eUpkSTRhNk1PYVY0YkhNcEVIREdxcGw2ZFVheFE1WWRMYjk2dVpOSEZwOUYwUmlzLXRVaTJNUU00SE94bmpQWmJVbllxbVhpazJfR3B4TnVWUWRKNWEyWVhXVW9PQVF5Q1JoZW5zbDJQaGNZRWZGcVJTX3V2ZXZoTHBn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
