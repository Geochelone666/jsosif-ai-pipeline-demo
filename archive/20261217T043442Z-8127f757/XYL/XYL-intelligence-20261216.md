# XYL Intelligence Report

- ticker: **XYL**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/XYL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/XYL/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:40:46.533986+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 8, 'rule': 0, 'ai': 5, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/XYL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **5**; {'directional_claim_without_event_type': 5}
- RSS source audit (metadata only, not article fact-checking): 8 unique headlines; 5 named publishers; 0 exact duplicates; 8 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 90.7900 |
| Return 1D (%) | -1.7424 |
| Return 1W (%) | -8.4501 |
| Return 1M (%) | -4.9356 |
| Return YTD (%) | -32.2860 |
| Return 1Y (%) | -32.9848 |
| Annualized volatility (%) | 31.0234 |
| Beta vs SPY | 0.5292 |
| Max drawdown (%) | -38.9486 |
| Sharpe (rf=0) | -1.1356 |
| Downside deviation (rf=0, %) | 25.4243 |
| Sortino (rf=0) | -1.3857 |
| Historical VaR 95% (1D, %) | 3.0031 |
| Historical ES 95% (1D, %) | 5.1009 |
| Correlation vs SPY | 0.2643 |
| Tracking error vs SPY (%) | 30.7969 |
| P/E (trailing) | 20.13 |
| P/B | 2.04 |
| EV/EBITDA | 11.90 |
| Revenue growth (%) | -3.00 |
| Forward P/E (estimate) | 15.64 |
| Gross margin (%) | 39.32 |
| Operating margin (%) | 15.51 |
| Return on equity (%) | 9.76 |
| Free cash flow yield (%) | 5.81 |
| MA50 | 98.0793 |
| Close vs MA50 (%) | -7.4321 |
| MA200 | 110.3108 |
| Close vs MA200 (%) | -17.6962 |
| RSI (14, Wilder) | 33.0060 |
| MACD (12,26) | -1.0298 |
| MACD signal (9) | -0.4635 |
| MACD histogram | -0.5663 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'XYL': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 90.7900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.7424 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -8.4501 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.9356 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -32.2860 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -32.9848 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.0234 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.4243 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.3857 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1009 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2643 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.7969 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5292 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -38.9486 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.1356 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.6359 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 39.3200 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.5090 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.7560 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.8132 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.1308 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 33.0060 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5663 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.4321 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -17.6962 -> Clearly below the moving-average trend level.

## TAILWINDS

### Xylem (XYL) Stock Could Be Undervalued On Its 31% YTD Fall
- Summary: Analysts suggest XYL may be undervalued after a 31% year‑to‑date decline.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmctZWtJdENpLTItOWphbjhvd09RQVQxRTNYVmtKS1VOUlozZ21CNGNVbURkOEQwUWp4WXNJS2RBenpFTmsxVUcyNVZRRERRTTBWeXZ2dmw2enVpUXRGbDNibGdfQzBFR3Zqcl91cW05aGtkZXFLZzVsRTI0UjR5YWVyV3FKc2xwYlhNcmxhaUdadGlCNUo2NkNFOFUyMjQ?oc=5>

### Xylem (XYL) Looks Undervalued, Is The Pullback A Bargain?
- Summary: Investors question if XYL’s pullback represents a buying opportunity.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFBBdDJkSVRsd0lONnJleUthYlVfVjRRNHlkSXBoMlVOODBQWjloV01sZDVvV1VKbDJuYUY2Tkl2RjhNLUV0bGpZZ2ZUQVpPVl9ubXBHdUhOMS0zWVJud3BRMzRRNFMxZjNuWVBnZlV1cWRMWk9GVXpkaXQtQ3g4ZWMxX05TUHR6WmtUUWkyZ2MwTUxvOEJrNXJXYWZ5bmlkeHRn?oc=5>

### Xylem (NYSE:XYL) Stock Forecast & Analyst Predictions
- Summary: Analyst forecasts and predictions for XYL’s stock performance.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE5xa2pia216MXpBQTd6Zzh4bnVLaWRtS213VDRqazJkZWpXWG5vRFhQeGdiazFJaW8ySUdGS2tUSzdSZUNDNHo2WVpYNHUwZHh3OTVXRnJrUk9KdE9qcXNjU1h5ZGQxQ01iUk1XOTNqQ01kVzJhNGc?oc=5>

### Xylem Inc (XYL) Stock Down 3.1% -- Now Undervalued? GF Score: 89/100
- Summary: XYL’s recent decline and GF score raise questions about undervaluation.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNZlVGTG03TFVJdDY5RzNPcFA1NUh6T2IxYzcyd2tlakRYa2l5ZU1US0hmc3VmUUEyYmgtdU8xN0ZSV0xJS3ZzYUtfQkY2SVNBdEFMOTZXNDdkcVNCZmpGeFVmTUs3cWlObUJwajNiUHRoeVhzNlVZczBSTEVHUkk1ZTVFWkh2c1E3VG91aDJtcE8xUEI4YzRfcDhBcTVIdw?oc=5>

### Xylem (XYL) Could Be 39% Undervalued If Its Water Growth Story Holds
- Summary: Potential 39% undervaluation if XYL’s water growth narrative remains valid.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxOQVB4ZlhiNDdZaDlVX3o2akZTMXVmWlhwa014X05BS2s4c0doZ0RRUG1BTllXWHZ6LXlMNVNhUkY2VV82akpUSEgtWjh4OUI2YnpfemNRX19Oc1REaUdnSVU4VloxelRkZ0Z2QXR2RUtxMWpDUTJjLUlodlBTM0g0N29KWVNoRjI4djIyYXBrZ0RHLTh3LUljTW5xTmM5NTc0NTJyLVRpajFzV21tMHV4VjFZZUdydVRCZ3dkSTBUa0RhYTDSAcgBQVVfeXFMUDVEMlZiT1V4a2Q4UUE1YzVsb0I4MkRqYzdvYVQ3OUg4Ulg5RjNXT3BTWWgzVWF6Y19XeDZqRmdCVDlvZWZ3RDlEbF9SdThkUGZaSzg4cWxBZDlTNGd4Mk9xVWhIMmtoYWhKbGM2dXVROUhtelo0M0dHWGU4dF9xWjdLUzJkaF8tU3VWMHhBNndXbEpPWldBRFRwU1psUF9QWXMwUHlKQy1MN0phU0JSM2NmLWVwLW1fZTEyR3dEd2N3WUd6T05nRGc?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **XYL** | **20.13** | **2.04** | **11.90** | **-3.00** | **20,821,286,912.00 USD** | **-32.98** |
| AOS | 16.92 | 4.40 | 10.82 | -0.20 | 8,020,782,080.00 USD | -10.10 |
| PH | 32.07 | 7.20 | 22.12 | 17.90 | 115,035,586,560.00 USD | 5.18 |
| DOV | 22.41 | 3.35 | 13.84 | 7.50 | 25,546,786,816.00 USD | -1.33 |

Peers fetched as_of: 2026-12-16; XYL reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-27
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-27
- Revenue (latest available single quarter): 2,201,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 291,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1524472/000152447226000148/xyl-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinwFBVV95cUxPVmctZWtJdENpLTItOWphbjhvd09RQVQxRTNYVmtKS1VOUlozZ21CNGNVbURkOEQwUWp4WXNJS2RBenpFTmsxVUcyNVZRRERRTTBWeXZ2dmw2enVpUXRGbDNibGdfQzBFR3Zqcl91cW05aGtkZXFLZzVsRTI0UjR5YWVyV3FKc2xwYlhNcmxhaUdadGlCNUo2NkNFOFUyMjQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOTFBBdDJkSVRsd0lONnJleUthYlVfVjRRNHlkSXBoMlVOODBQWjloV01sZDVvV1VKbDJuYUY2Tkl2RjhNLUV0bGpZZ2ZUQVpPVl9ubXBHdUhOMS0zWVJud3BRMzRRNFMxZjNuWVBnZlV1cWRMWk9GVXpkaXQtQ3g4ZWMxX05TUHR6WmtUUWkyZ2MwTUxvOEJrNXJXYWZ5bmlkeHRn?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE5xa2pia216MXpBQTd6Zzh4bnVLaWRtS213VDRqazJkZWpXWG5vRFhQeGdiazFJaW8ySUdGS2tUSzdSZUNDNHo2WVpYNHUwZHh3OTVXRnJrUk9KdE9qcXNjU1h5ZGQxQ01iUk1XOTNqQ01kVzJhNGc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNZlVGTG03TFVJdDY5RzNPcFA1NUh6T2IxYzcyd2tlakRYa2l5ZU1US0hmc3VmUUEyYmgtdU8xN0ZSV0xJS3ZzYUtfQkY2SVNBdEFMOTZXNDdkcVNCZmpGeFVmTUs3cWlObUJwajNiUHRoeVhzNlVZczBSTEVHUkk1ZTVFWkh2c1E3VG91aDJtcE8xUEI4YzRfcDhBcTVIdw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOQVB4ZlhiNDdZaDlVX3o2akZTMXVmWlhwa014X05BS2s4c0doZ0RRUG1BTllXWHZ6LXlMNVNhUkY2VV82akpUSEgtWjh4OUI2YnpfemNRX19Oc1REaUdnSVU4VloxelRkZ0Z2QXR2RUtxMWpDUTJjLUlodlBTM0g0N29KWVNoRjI4djIyYXBrZ0RHLTh3LUljTW5xTmM5NTc0NTJyLVRpajFzV21tMHV4VjFZZUdydVRCZ3dkSTBUa0RhYTDSAcgBQVVfeXFMUDVEMlZiT1V4a2Q4UUE1YzVsb0I4MkRqYzdvYVQ3OUg4Ulg5RjNXT3BTWWgzVWF6Y19XeDZqRmdCVDlvZWZ3RDlEbF9SdThkUGZaSzg4cWxBZDlTNGd4Mk9xVWhIMmtoYWhKbGM2dXVROUhtelo0M0dHWGU4dF9xWjdLUzJkaF8tU3VWMHhBNndXbEpPWldBRFRwU1psUF9QWXMwUHlKQy1MN0phU0JSM2NmLWVwLW1fZTEyR3dEd2N3WUd6T05nRGc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
