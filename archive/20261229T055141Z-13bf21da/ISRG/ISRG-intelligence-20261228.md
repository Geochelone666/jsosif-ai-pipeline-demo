# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:10:01.269262+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 8 named publishers; 1 exact duplicates; 11 HTTPS source links; largest publisher share 18.18%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 436.4000 |
| Return 1D (%) | -0.4290 |
| Return 1W (%) | 1.5120 |
| Return 1M (%) | 1.4459 |
| Return YTD (%) | -22.9465 |
| Return 1Y (%) | -24.4734 |
| Annualized volatility (%) | 36.5590 |
| Beta vs SPY | 0.8501 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.5778 |
| Downside deviation (rf=0, %) | 27.1298 |
| Sortino (rf=0) | -0.7786 |
| Historical VaR 95% (1D, %) | 3.3751 |
| Historical ES 95% (1D, %) | 5.1883 |
| Correlation vs SPY | 0.3693 |
| Tracking error vs SPY (%) | 34.0582 |
| P/E (trailing) | 52.77 |
| P/B | 9.46 |
| EV/EBITDA | 32.96 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 35.00 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.27 |
| MA50 | 431.0404 |
| Close vs MA50 (%) | 1.2434 |
| MA200 | 418.7697 |
| Close vs MA200 (%) | 4.2100 |
| RSI (14, Wilder) | 57.6990 |
| MACD (12,26) | 1.7984 |
| MACD signal (9) | -2.0305 |
| MACD histogram | 3.8290 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 436.4000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.4290 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.5120 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.4459 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -22.9465 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -24.4734 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.5590 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 27.1298 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.7786 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3751 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1883 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3693 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.0582 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8501 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.5778 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 35.0012 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.2706 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 52.7690 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.6990 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.8290 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.2434 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 4.2100 -> Slightly above the moving-average trend level.

## TAILWINDS

### Intuitive Surgical (ISRG), Why Is It Drawing Fresh Attention Now?
- Summary: Intuitive Surgical gains renewed investor interest, prompting analysis of its growth prospects and market position.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPOTVIQ0Zhb21PdG0xbFhLQ194RlpFZENDUzFCajFkX1E3Q2JoLV9iWUFQdGlWNUlKWWpvTmFLNlFGdWNvbm95RmE4SW1RNUc4LXh0ekRpUzJNY3ljRHFkazRzUDR3RGdxNUNjc2F4YUV4SFltZkVMSWU4cHhDLUgzdEQwSzkzUHg5cHEyZFV3ZTFTb1N2YnYybk8tVk5iSjNnSWc?oc=5>

### ISRG Invests in AI and Digital Surgery: Can It Boost Revenues?
- Summary: ISRG invests in AI and digital surgery to enhance revenue streams.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPY0xYTHlhVzFrc216UGVwWUxnMlpWQUVVNEpPYl9pWm84RG5jTGNsLUc0anFNaW9rVm5IeVVmLTYyak9yNkJuZ2dMcFRQSk1mdzJxbzVpUWdQbkY0SlJ5M1EzbXVPb2RIUUFzcWk2aFVka05rMm1uLXBNNUtQRHMtbnFBa0hPWVItQ0VQTm5ZRkstSHM?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### How Investors May Respond To Intuitive Surgical (ISRG) Growth Outlook And Litigation Risk
- Summary: ISRG’s growth outlook and litigation risk may influence investor sentiment and valuation.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQNTVPSzFGX0RETXdWZTJGNGI4SFFMSFphR2lCNFhRaEFWN2JaNm8tQVRFcEZRcUNUUlJ3eW5Za2lCTUd0Qml5cllfOGFTM1laLUFiM1lwMWVncHI0MElyZHZVcGZNZTRWc041QmVEZEtxWnBobVN1d1FhbWdpS3JxZ25XcHhTRjVnclR6elZMRndObnNIeEtyMlozRTJuakd5d1R5a1RFbWhlSmJPcjFfNUJMdmU0Y0xJWkhHYTBuRU45bjZTTEdjc0djT3B0c3J2SWUtMNIB2gFBVV95cUxQVWJZYjR1eEhiQ19Mbm9mRGZtdnRZQWltOHlhTVJYa2VaZmhUVWhyUGlsTmRCa05CalVUZUFxcVV5NklKSXZoVWJvUXRERGZRUF9Gb2JFQ29MQVU4Mkdwdmp4TDVYUHB6TXpMYUpIdTdFbTczaXdWbGVidDdtUFpiTEVaa3l2c3FpVGVGSGY3V2xHb0w3YTlTaTdQLWMzUlozS1VjbHM1QjRuRFBFWTlwaGw3TndCZ3B6LXhFMVlya3MzWmRpUTZZRTQyclJZNGFQR3VaU2RUeFlMdw?oc=5>

## RISKS

### ISRG Faces ASC Competition: Can Its Ecosystem Protect Market Leadership?
- Summary: ISRG confronts competition from ambulatory surgery centers, potentially threatening its market dominance.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNamNoVVdjazFnbzl1MEl6MDZMU0JOcHBBQjVKUFk5Sk9vZGVvZXJ1SDEyNm9DYjBzN1ZSR1JIMmhHSGl4cmlLRHNHbUF3NjhmVkN0dkItQ1UxWHN6WXpWdldjZ053NWtUbTVGZURTdFhDeGRwRGNrc3VXS1MxVC1zb3RGamIza0Jpck1qRHJNM25rbWoxanA4WmwzV1FlSVVleW92QVRIc3F5dElVSVE4ckhFOWd1QTNDQWZmaU5rNmVONVlt?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **52.77** | **9.46** | **32.96** | **21.70** | **151,275,307,008.00 USD** | **-24.47** |
| MDT | 18.03 | 2.43 | 13.10 | 4.50 | 114,741,551,104.00 USD | 0.19 |
| SYK | 31.87 | 4.86 | 16.79 | 7.60 | 113,917,976,576.00 USD | -14.59 |
| BSX | 19.85 | 2.66 | 14.32 | 1.40 | 68,183,224,320.00 USD | -51.03 |

Peers fetched as_of: 2026-12-28; ISRG reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxPOTVIQ0Zhb21PdG0xbFhLQ194RlpFZENDUzFCajFkX1E3Q2JoLV9iWUFQdGlWNUlKWWpvTmFLNlFGdWNvbm95RmE4SW1RNUc4LXh0ekRpUzJNY3ljRHFkazRzUDR3RGdxNUNjc2F4YUV4SFltZkVMSWU4cHhDLUgzdEQwSzkzUHg5cHEyZFV3ZTFTb1N2YnYybk8tVk5iSjNnSWc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPY0xYTHlhVzFrc216UGVwWUxnMlpWQUVVNEpPYl9pWm84RG5jTGNsLUc0anFNaW9rVm5IeVVmLTYyak9yNkJuZ2dMcFRQSk1mdzJxbzVpUWdQbkY0SlJ5M1EzbXVPb2RIUUFzcWk2aFVka05rMm1uLXBNNUtQRHMtbnFBa0hPWVItQ0VQTm5ZRkstSHM?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxPOTZjTzRVcUxJUzhCREl3VDc3TndqWDN4ekxhRzN5bW1ycEFQelN0NzVSN2RWNTEtN3JZbTlEeG04QTNCZnd5TTV4UHVHeVkzak9vdlBWYXh3dGJWQ1g0UnNINDBvLUtJRnprMkN4SjBMME5wWGRNZ3d4WkVNcXFZSXJ5amdlZG1fMnVVcVFuV2dwcHN0SDNCRU9teGZZdjFSeGxRRXBqQ2RSUTlTenFFMTdnSDdfdTg?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQNTVPSzFGX0RETXdWZTJGNGI4SFFMSFphR2lCNFhRaEFWN2JaNm8tQVRFcEZRcUNUUlJ3eW5Za2lCTUd0Qml5cllfOGFTM1laLUFiM1lwMWVncHI0MElyZHZVcGZNZTRWc041QmVEZEtxWnBobVN1d1FhbWdpS3JxZ25XcHhTRjVnclR6elZMRndObnNIeEtyMlozRTJuakd5d1R5a1RFbWhlSmJPcjFfNUJMdmU0Y0xJWkhHYTBuRU45bjZTTEdjc0djT3B0c3J2SWUtMNIB2gFBVV95cUxQVWJZYjR1eEhiQ19Mbm9mRGZtdnRZQWltOHlhTVJYa2VaZmhUVWhyUGlsTmRCa05CalVUZUFxcVV5NklKSXZoVWJvUXRERGZRUF9Gb2JFQ29MQVU4Mkdwdmp4TDVYUHB6TXpMYUpIdTdFbTczaXdWbGVidDdtUFpiTEVaa3l2c3FpVGVGSGY3V2xHb0w3YTlTaTdQLWMzUlozS1VjbHM1QjRuRFBFWTlwaGw3TndCZ3B6LXhFMVlya3MzWmRpUTZZRTQyclJZNGFQR3VaU2RUeFlMdw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNamNoVVdjazFnbzl1MEl6MDZMU0JOcHBBQjVKUFk5Sk9vZGVvZXJ1SDEyNm9DYjBzN1ZSR1JIMmhHSGl4cmlLRHNHbUF3NjhmVkN0dkItQ1UxWHN6WXpWdldjZ053NWtUbTVGZURTdFhDeGRwRGNrc3VXS1MxVC1zb3RGamIza0Jpck1qRHJNM25rbWoxanA4WmwzV1FlSVVleW92QVRIc3F5dElVSVE4ckhFOWd1QTNDQWZmaU5rNmVONVlt?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
