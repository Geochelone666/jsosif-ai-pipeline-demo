# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-26**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-26**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-27T04:12:26.574416+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 11, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **20** exact headline/source/date matches; prior report **20261226T043053Z-d5633168/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 17 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 24.4400 |
| Return 1D (%) | 1.0753 |
| Return 1W (%) | 7.3814 |
| Return 1M (%) | 6.8182 |
| Return YTD (%) | 3.0841 |
| Return 1Y (%) | 3.8366 |
| Annualized volatility (%) | 29.0943 |
| Beta vs SPY | -0.2405 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.2767 |
| Downside deviation (rf=0, %) | 21.9524 |
| Sortino (rf=0) | 0.3667 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1311 |
| Tracking error vs SPY (%) | 34.9101 |
| P/E (trailing) | 13.07 |
| P/B | 1.55 |
| EV/EBITDA | 7.67 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 9.42 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.27 |
| MA50 | 22.4452 |
| Close vs MA50 (%) | 8.8874 |
| MA200 | 23.8275 |
| Close vs MA200 (%) | 2.5704 |
| RSI (14, Wilder) | 71.8561 |
| MACD (12,26) | 0.3839 |
| MACD signal (9) | 0.1986 |
| MACD histogram | 0.1853 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 24.4400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.0753 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 7.3814 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 6.8182 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 3.0841 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.8366 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.0943 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9524 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3667 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1311 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.9101 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2405 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2767 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.4200 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.2654 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.0695 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 71.8561 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1853 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.8874 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.5704 -> Slightly above the moving-average trend level.

## TAILWINDS

### What Is AT&T Stock’s Biggest Opportunity Now?
- Summary: Highlights potential growth drivers for AT&T.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOcVZVMDZHVGxqUERqbmYtUjZwUG4yZV9Oc2VFOFdXdVFQOWlvS29ONUZCUWpNOFlIM09OVEwwa1phWExuMmhCTi1wREN6RF9ISkFVUi1CNFRidF9BR3J4TU81Q01mTExWS2lTWW02dHd6NFN5TlE3N3QyZC1pVkRDQWNBX3FqaEtaRTFlQ2pzTnV2SWNpQ2VPWmtzbFZGZTRJX1BnZw?oc=5>

### AT&T (T) Gains As Market Dips: What You Should Know
- Summary: AT&T shares rise while broader market falls, indicating a positive short‑term market move for the company.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQWEZhWjlJMG9PajRFMVlDTE9sY0JVdUJTV1BueVY3TXJtcWd3OE40ZnI0bzhLejRRQTRscDlQWFVBTFc4VHRvNzZGTjczODJ1NTl2dnNpU0NOVVREQnNjUEtnaEl1Nk9NOTZCY2dMMEZYeU4wU2ZVQ0xwa3Q0dzh3Y2lnRllxLWo5a0NkQ195WQ?oc=5>

### AT&T, T-Mobile, and Verizon Joint Venture Selects AST SpaceMobile as First Strategic Direct-to-Device Satellite Partner to Help End Dead Zones
- Summary: AT&T joins a JV with T-Mobile and Verizon to partner with AST SpaceMobile, aiming to eliminate dead zones via satellite connectivity.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNVkc1bnRlbFo2Y3lmX1RkTGxjcFNNUlNuTzRQcDVJWk03Z1RqcVdwNVJVWU1TRGVLblZRS3VGZlprUGJRclVvY0dwd0lZdzFZS21HdmZVRlIyT1FfejBpOTJKSUFYUXYweUxScVZDMmhWTC1uVmhhbXNJa1NPLWtSMjZWd0czcVlIenJEUGdn?oc=5>

### AT&T, Verizon, and T-Mobile Just Put AST SpaceMobile on the Same Team
- Summary: AT&T partners with Verizon, T-Mobile, and AST SpaceMobile to expand satellite connectivity services.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQMEk1V2lyTEpIdFZPaDVpalZoaS1pX0FHUXNfZTB1YldreUE5WC1PQ2tiZTRjUUh2ZllLT3NpdW9aYXR6bHZGTVBVS1BhNUktUFRiVHVFZXIxNkliYUZLckpsbUVFbWZfUFJVVHZFNHlsLXpUb1FWUnFKWXA0cFhGWDJTX1FBemdNclJWNmFuMlVSb3VuTGs0WnNnQlA?oc=5>

## HEADWINDS

### AT&T (T) Is Retiring Copper Lines And Resetting The POTS Replacement Market
- Summary: Retirement of copper lines may reduce costs.
- Date: 2026-12-25 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPYzY1OEdGT1ZzdGtNRGFobkxEZVhfbFZycVJzbmt6YVNlOV9ncjRNaEk3SjVnWElzVzM1amthM1pOT3UySDJJZTg5cUFOcTBpMnR2ZWtTVENvRmxGSFlYTWkxWkFKT1lLMVZBZnlNbmxhaXFrTm5GOVBSS3JfUFkzNW8zU2p3bmZ2TkNOUjk4TQ?oc=5>

## CATALYSTS

### AT&T (T) Stock Looks Like A Bargain On Earnings
- Summary: AT&T (T) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNOWRDME02ZUZNU280dGFNb21qMDVKYkE3ZVFUZ2tEdUEtQXhaWFdYSV85TEJ1d3hOSVhkZm5DNmlHSWJEaEJUX3Jpd1NPY1RkZ1B4TC1YaldVUDVRb1NVb3UyVjVRc1NuN0JvQjE2M1ZFVldJR0FiSWlmdHNydXhlbk5mdmF4NzE5a19UMHVyclZ5UQ?oc=5>

### AT&T or Johnson & Johnson: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Summary: AT&T or Johnson & Johnson: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQbHpBbWw1WUprUXduNXI0Y19pWGQ1aFRER0FHOVNqN2Q0YjIwZXFWYnI0SUV0MzZGUmlqVXVVdlMya2cyOFoxRnVNU0xyS3R5dXVMdmtwVFpILW4tTTc1a1N3ZEs0VnpkV0o0WTRPeVI0UnJJc3JhQTZzZ3hrNFI5NXU0Y25rWjZyR202aW44X1ZSSW1wcTNMdndZelJNS1pqUm5jRTNpLUthc3VHUlhsdWQybTdKUnc?oc=5>

### AT&T or Newell Brands: The One Dividend Stock I’d Hold for the Next 10 Years
- Summary: AT&T or Newell Brands: The One Dividend Stock I’d Hold for the Next 10 Years
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPQzZpa2ZuUnpwdUhFVHhMc3VjWkNETjN4MjRDTUtMaW43dktsaVMzRW5rNTZVRDMxdlphQ2JPLXVxbW1IMWpSaWVidVl2VWxnM0htWGZ2Qjl4Z3p3SEk5cFBlU0ZNM2U0TlNrcmh6QkVaWGdVaVIzeXlpTGVRZVNwdHdVSzFsM3JtYlRaMnhLeXczMHlMQjRETldaZXV0U0hC?oc=5>

### Is AST SpaceMobile Stock a Buy After AT&T, Verizon, and T-Mobile's Joint Venture Picked It as a Satellite Partner?
- Summary: AT&T’s selection of AST SpaceMobile as a satellite partner may boost the company’s satellite strategy.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxORUpZRWRJNXFNNUtIdUwySzZFMjBXVElPRXpSWUQ0OTZYdTZwY3VxblMtYnpUUFFkcWNOTlVXR3NTeUdLb1gwYVJBVGdaWFhPLWxYOU5NVF92SzFJOFZJTWNDUmU1VzBUWVRZZDlNa1JiSWxwcmlpTGptY1VYSnI5TUFqcC1JNFhTNWt1WmJGRWZFNXdNU2xoOWU5Tno1ZFpGeWNPV1E4UzZyUGJybU1QU1JFYw?oc=5>

### AST SpaceMobile Stock Jumps 26% After AT&T, Verizon and T-Mobile Pick It as Their Satellite Partner
- Summary: AT&T joins a satellite partnership with AST SpaceMobile, boosting its strategic position in satellite communications and potentially expanding its service offerings.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTS1NMGpCbnlFV2E2d1B1UHh0aUE4NEg2RDI1d1JCekRMQ1ZJVTZ6elc2Vmx2bXljWlFZcXlFaHFBdTRKV1dIT3Jvc3lLY1Fya3pjaml4cVZXY0FOXzEtZi1Semt3NExBX0x6ZTFRTnJicXlfZzRHQUJtb25QZUlQcmVscW5tVEl2c0hkS1Z3V2V3WUhkM1pHdE56eFhuaUYyb2w4akdJa0VqWnZnaXpnT0xLQk5LVUZ5OGFWTDBidjNDczdiNklVZVVLamUwcTJJSHoxcV8wbw?oc=5>

### AT&T agrees to $75M cybersecurity investment (T)
- Summary: AT&T will invest $75 million to enhance cybersecurity capabilities, strengthening its security posture and expanding services.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNcUZVam5iV2RCWGVTNUY2TGZ4YjFpNGFKN19wOVFpeGJ2RzluSE5MTkFjdjl2UmQwb0Y0aWMxTUM0N3hRLUdXVFJBM2NyUWJuZHkyd0otMjMtTHZ3Uk5NZGVlVXQ2bGFIZEg1QUc4T2lfYV83SmlEY3RqX3ladWxxWHpNV183Rzg?oc=5>

### AST SpaceMobile Stock Rallies After AT&T, T-Mobile, Verizon JV Selects It As First Satellite Partner
- Summary: AT&T, T-Mobile, and Verizon select AST SpaceMobile as their first satellite partner, signaling a new joint venture in satellite services.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgJBVV95cUxPbVJ2dHF2aDZBTUY1MXRrZ0RNaERJXzVPLWdpRzR1RVdFeVhFNW9feWczSkZoY0NMS0w5czVNSk9KOFZ0RDNIZ29CTzFSYlg1QzJuQUczTlFBUlB3SXdhNEJ2UlRaOUVHZHR0SVJqTkZQdURZR3NTTFZTeUZDVjFVZnhZLWNpVW85Nm4tN0hLaWJmRVlLa0w4el9xZXBMOTJRcFR3WEFOSHRiZjh5bEtOU0RudzBubm1KN25VamxuOWk4M0NiQmQtY0RmZVBwM21EdnV1QnI4VzdUOWx2Wm1yczJ6ZlRLLUpWRmp3T0dYVHJJRE1idHVva1hTMGJYUS1oN1czOWd2c2RKTDdOTXJYQUh0c0FaY3dJdUpTRDl5Tkh2ZDRZOTktSnV3?oc=5>

### AT&T (T) Up 1.1%: GF Value $25.89 vs $24.44
- Summary: Stock price rise indicates positive market sentiment.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE1HU2dMWVNJeldkaGctTm9IbHpMMGxZendYU1NBT2tPZ3QxdnhiMGR5RzVtTmNEbXdaVDRaTEFfT1FGeDd2QVMwUXlRam1mN3RNTEtkRGU5U0dON2QwSmRaYVBPNXdlM0NkaHRGRzdxTHZmY1B1X3h2X19OclM?oc=5>

## RISKS

### Broadcom, AT&T face UVA lawsuit over semiconductor patents (T)
- Summary: AT&T faces a lawsuit over semiconductor patents, presenting a legal risk to the company.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQRldoaVVTM1IwZ0tIcHB3eGRoaWRDaUhTdzdIbFk2eHZPZUJ1a3B6T1I5MjZzZXZEVURzc0VpeE5mdGtyRVdNMGRiQXROU2xrY0ZneFRpc0s2aEpqZzdmMnJwaFJWd3ZZcy1pNXRPb2ZNbi1GODVtRExYM29RRzFxVktCRkZERGNHREVpX0tYQmhGTEl2NlZ6ejhn?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **13.07** | **1.55** | **7.67** | **5.30** | **164,639,424,512.00 USD** | **3.84** |
| VZ | 13.02 | 2.01 | 7.77 | 1.50 | 212,576,452,608.00 USD | 35.67 |
| TMUS | 17.03 | 3.26 | 8.38 | 7.40 | 183,137,632,256.00 USD | -11.11 |
| BCE | 11.48 | 1.31 | 7.32 | 2.20 | 19,592,368,128.00 USD | -3.71 |

Peers fetched as_of: 2026-12-26; T reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-26

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxOcVZVMDZHVGxqUERqbmYtUjZwUG4yZV9Oc2VFOFdXdVFQOWlvS29ONUZCUWpNOFlIM09OVEwwa1phWExuMmhCTi1wREN6RF9ISkFVUi1CNFRidF9BR3J4TU81Q01mTExWS2lTWW02dHd6NFN5TlE3N3QyZC1pVkRDQWNBX3FqaEtaRTFlQ2pzTnV2SWNpQ2VPWmtzbFZGZTRJX1BnZw?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQWEZhWjlJMG9PajRFMVlDTE9sY0JVdUJTV1BueVY3TXJtcWd3OE40ZnI0bzhLejRRQTRscDlQWFVBTFc4VHRvNzZGTjczODJ1NTl2dnNpU0NOVVREQnNjUEtnaEl1Nk9NOTZCY2dMMEZYeU4wU2ZVQ0xwa3Q0dzh3Y2lnRllxLWo5a0NkQ195WQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNVkc1bnRlbFo2Y3lmX1RkTGxjcFNNUlNuTzRQcDVJWk03Z1RqcVdwNVJVWU1TRGVLblZRS3VGZlprUGJRclVvY0dwd0lZdzFZS21HdmZVRlIyT1FfejBpOTJKSUFYUXYweUxScVZDMmhWTC1uVmhhbXNJa1NPLWtSMjZWd0czcVlIenJEUGdn?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMEk1V2lyTEpIdFZPaDVpalZoaS1pX0FHUXNfZTB1YldreUE5WC1PQ2tiZTRjUUh2ZllLT3NpdW9aYXR6bHZGTVBVS1BhNUktUFRiVHVFZXIxNkliYUZLckpsbUVFbWZfUFJVVHZFNHlsLXpUb1FWUnFKWXA0cFhGWDJTX1FBemdNclJWNmFuMlVSb3VuTGs0WnNnQlA?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPYzY1OEdGT1ZzdGtNRGFobkxEZVhfbFZycVJzbmt6YVNlOV9ncjRNaEk3SjVnWElzVzM1amthM1pOT3UySDJJZTg5cUFOcTBpMnR2ZWtTVENvRmxGSFlYTWkxWkFKT1lLMVZBZnlNbmxhaXFrTm5GOVBSS3JfUFkzNW8zU2p3bmZ2TkNOUjk4TQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOWRDME02ZUZNU280dGFNb21qMDVKYkE3ZVFUZ2tEdUEtQXhaWFdYSV85TEJ1d3hOSVhkZm5DNmlHSWJEaEJUX3Jpd1NPY1RkZ1B4TC1YaldVUDVRb1NVb3UyVjVRc1NuN0JvQjE2M1ZFVldJR0FiSWlmdHNydXhlbk5mdmF4NzE5a19UMHVyclZ5UQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQbHpBbWw1WUprUXduNXI0Y19pWGQ1aFRER0FHOVNqN2Q0YjIwZXFWYnI0SUV0MzZGUmlqVXVVdlMya2cyOFoxRnVNU0xyS3R5dXVMdmtwVFpILW4tTTc1a1N3ZEs0VnpkV0o0WTRPeVI0UnJJc3JhQTZzZ3hrNFI5NXU0Y25rWjZyR202aW44X1ZSSW1wcTNMdndZelJNS1pqUm5jRTNpLUthc3VHUlhsdWQybTdKUnc?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPQzZpa2ZuUnpwdUhFVHhMc3VjWkNETjN4MjRDTUtMaW43dktsaVMzRW5rNTZVRDMxdlphQ2JPLXVxbW1IMWpSaWVidVl2VWxnM0htWGZ2Qjl4Z3p3SEk5cFBlU0ZNM2U0TlNrcmh6QkVaWGdVaVIzeXlpTGVRZVNwdHdVSzFsM3JtYlRaMnhLeXczMHlMQjRETldaZXV0U0hC?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxORUpZRWRJNXFNNUtIdUwySzZFMjBXVElPRXpSWUQ0OTZYdTZwY3VxblMtYnpUUFFkcWNOTlVXR3NTeUdLb1gwYVJBVGdaWFhPLWxYOU5NVF92SzFJOFZJTWNDUmU1VzBUWVRZZDlNa1JiSWxwcmlpTGptY1VYSnI5TUFqcC1JNFhTNWt1WmJGRWZFNXdNU2xoOWU5Tno1ZFpGeWNPV1E4UzZyUGJybU1QU1JFYw?oc=5
- https://news.google.com/rss/articles/CBMi1wFBVV95cUxPTS1NMGpCbnlFV2E2d1B1UHh0aUE4NEg2RDI1d1JCekRMQ1ZJVTZ6elc2Vmx2bXljWlFZcXlFaHFBdTRKV1dIT3Jvc3lLY1Fya3pjaml4cVZXY0FOXzEtZi1Semt3NExBX0x6ZTFRTnJicXlfZzRHQUJtb25QZUlQcmVscW5tVEl2c0hkS1Z3V2V3WUhkM1pHdE56eFhuaUYyb2w4akdJa0VqWnZnaXpnT0xLQk5LVUZ5OGFWTDBidjNDczdiNklVZVVLamUwcTJJSHoxcV8wbw?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNcUZVam5iV2RCWGVTNUY2TGZ4YjFpNGFKN19wOVFpeGJ2RzluSE5MTkFjdjl2UmQwb0Y0aWMxTUM0N3hRLUdXVFJBM2NyUWJuZHkyd0otMjMtTHZ3Uk5NZGVlVXQ2bGFIZEg1QUc4T2lfYV83SmlEY3RqX3ladWxxWHpNV183Rzg?oc=5
- https://news.google.com/rss/articles/CBMiqgJBVV95cUxPbVJ2dHF2aDZBTUY1MXRrZ0RNaERJXzVPLWdpRzR1RVdFeVhFNW9feWczSkZoY0NMS0w5czVNSk9KOFZ0RDNIZ29CTzFSYlg1QzJuQUczTlFBUlB3SXdhNEJ2UlRaOUVHZHR0SVJqTkZQdURZR3NTTFZTeUZDVjFVZnhZLWNpVW85Nm4tN0hLaWJmRVlLa0w4el9xZXBMOTJRcFR3WEFOSHRiZjh5bEtOU0RudzBubm1KN25VamxuOWk4M0NiQmQtY0RmZVBwM21EdnV1QnI4VzdUOWx2Wm1yczJ6ZlRLLUpWRmp3T0dYVHJJRE1idHVva1hTMGJYUS1oN1czOWd2c2RKTDdOTXJYQUh0c0FaY3dJdUpTRDl5Tkh2ZDRZOTktSnV3?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE1HU2dMWVNJeldkaGctTm9IbHpMMGxZendYU1NBT2tPZ3QxdnhiMGR5RzVtTmNEbXdaVDRaTEFfT1FGeDd2QVMwUXlRam1mN3RNTEtkRGU5U0dON2QwSmRaYVBPNXdlM0NkaHRGRzdxTHZmY1B1X3h2X19OclM?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQRldoaVVTM1IwZ0tIcHB3eGRoaWRDaUhTdzdIbFk2eHZPZUJ1a3B6T1I5MjZzZXZEVURzc0VpeE5mdGtyRVdNMGRiQXROU2xrY0ZneFRpc0s2aEpqZzdmMnJwaFJWd3ZZcy1pNXRPb2ZNbi1GODVtRExYM29RRzFxVktCRkZERGNHREVpX0tYQmhGTEl2NlZ6ejhn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
