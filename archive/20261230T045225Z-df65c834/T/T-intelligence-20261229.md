# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T04:54:04.089313+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 2, 'ai': 3, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 8 named publishers; 1 exact duplicates; 13 HTTPS source links; largest publisher share 23.08%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 24.4100 |
| Return 1D (%) | -0.2859 |
| Return 1W (%) | 1.9207 |
| Return 1M (%) | 5.1702 |
| Return YTD (%) | 2.9576 |
| Return 1Y (%) | 3.2486 |
| Annualized volatility (%) | 29.0926 |
| Beta vs SPY | -0.2395 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.2571 |
| Downside deviation (rf=0, %) | 21.9543 |
| Sortino (rf=0) | 0.3407 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1305 |
| Tracking error vs SPY (%) | 34.9019 |
| P/E (trailing) | 13.05 |
| P/B | 1.55 |
| EV/EBITDA | 7.67 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 9.41 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.27 |
| MA50 | 22.4842 |
| Close vs MA50 (%) | 8.5651 |
| MA200 | 23.8059 |
| Close vs MA200 (%) | 2.5376 |
| RSI (14, Wilder) | 70.5905 |
| MACD (12,26) | 0.4754 |
| MACD signal (9) | 0.2928 |
| MACD histogram | 0.1827 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 24.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2859 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.9207 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.1702 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.9576 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.2486 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 29.0926 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9543 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3407 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1305 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.9019 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2395 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2571 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 9.4084 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.2744 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.0535 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 70.5905 -> Overbought momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1827 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.5651 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.5376 -> Slightly above the moving-average trend level.

## TAILWINDS

### What Is AT&T Stock’s Biggest Opportunity Now?
- Summary: Explores potential growth drivers for AT&T stock, highlighting opportunities for investors.
- Date: 2026-12-24 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOcVZVMDZHVGxqUERqbmYtUjZwUG4yZV9Oc2VFOFdXdVFQOWlvS29ONUZCUWpNOFlIM09OVEwwa1phWExuMmhCTi1wREN6RF9ISkFVUi1CNFRidF9BR3J4TU81Q01mTExWS2lTWW02dHd6NFN5TlE3N3QyZC1pVkRDQWNBX3FqaEtaRTFlQ2pzTnV2SWNpQ2VPWmtzbFZGZTRJX1BnZw?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### AT&T (T) Stock Looks Like A Bargain On Earnings
- Summary: AT&T (T) Stock Looks Like A Bargain On Earnings
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNOWRDME02ZUZNU280dGFNb21qMDVKYkE3ZVFUZ2tEdUEtQXhaWFdYSV85TEJ1d3hOSVhkZm5DNmlHSWJEaEJUX3Jpd1NPY1RkZ1B4TC1YaldVUDVRb1NVb3UyVjVRc1NuN0JvQjE2M1ZFVldJR0FiSWlmdHNydXhlbk5mdmF4NzE5a19UMHVyclZ5UQ?oc=5>

### AT&T or Johnson & Johnson: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Summary: AT&T or Johnson & Johnson: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQbHpBbWw1WUprUXduNXI0Y19pWGQ1aFRER0FHOVNqN2Q0YjIwZXFWYnI0SUV0MzZGUmlqVXVVdlMya2cyOFoxRnVNU0xyS3R5dXVMdmtwVFpILW4tTTc1a1N3ZEs0VnpkV0o0WTRPeVI0UnJJc3JhQTZzZ3hrNFI5NXU0Y25rWjZyR202aW44X1ZSSW1wcTNMdndZelJNS1pqUm5jRTNpLUthc3VHUlhsdWQybTdKUnc?oc=5>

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
| **T** | **13.05** | **1.55** | **7.67** | **5.30** | **164,437,311,488.00 USD** | **3.25** |
| VZ | 13.12 | 2.01 | 7.78 | 1.50 | 213,239,578,624.00 USD | 35.56 |
| TMUS | 16.55 | 3.24 | 8.35 | 7.40 | 181,771,173,888.00 USD | -13.57 |
| BCE | 11.44 | 1.31 | 7.31 | 2.20 | 19,527,092,224.00 USD | -5.55 |

Peers fetched as_of: 2026-12-29; T reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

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
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNOWRDME02ZUZNU280dGFNb21qMDVKYkE3ZVFUZ2tEdUEtQXhaWFdYSV85TEJ1d3hOSVhkZm5DNmlHSWJEaEJUX3Jpd1NPY1RkZ1B4TC1YaldVUDVRb1NVb3UyVjVRc1NuN0JvQjE2M1ZFVldJR0FiSWlmdHNydXhlbk5mdmF4NzE5a19UMHVyclZ5UQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQbHpBbWw1WUprUXduNXI0Y19pWGQ1aFRER0FHOVNqN2Q0YjIwZXFWYnI0SUV0MzZGUmlqVXVVdlMya2cyOFoxRnVNU0xyS3R5dXVMdmtwVFpILW4tTTc1a1N3ZEs0VnpkV0o0WTRPeVI0UnJJc3JhQTZzZ3hrNFI5NXU0Y25rWjZyR202aW44X1ZSSW1wcTNMdndZelJNS1pqUm5jRTNpLUthc3VHUlhsdWQybTdKUnc?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE1HU2dMWVNJeldkaGctTm9IbHpMMGxZendYU1NBT2tPZ3QxdnhiMGR5RzVtTmNEbXdaVDRaTEFfT1FGeDd2QVMwUXlRam1mN3RNTEtkRGU5U0dON2QwSmRaYVBPNXdlM0NkaHRGRzdxTHZmY1B1X3h2X19OclM?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQRldoaVVTM1IwZ0tIcHB3eGRoaWRDaUhTdzdIbFk2eHZPZUJ1a3B6T1I5MjZzZXZEVURzc0VpeE5mdGtyRVdNMGRiQXROU2xrY0ZneFRpc0s2aEpqZzdmMnJwaFJWd3ZZcy1pNXRPb2ZNbi1GODVtRExYM29RRzFxVktCRkZERGNHREVpX0tYQmhGTEl2NlZ6ejhn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
