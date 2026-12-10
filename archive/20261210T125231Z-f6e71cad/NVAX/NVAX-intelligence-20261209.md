# NVAX Intelligence Report

- ticker: **NVAX**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/NVAX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVAX/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:06:20.202143+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 4, 'rule': 0, 'ai': 1, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/NVAX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 4 unique headlines; 4 named publishers; 0 exact duplicates; 4 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 7.9100 |
| Return 1D (%) | 0.3807 |
| Return 1W (%) | -4.3531 |
| Return 1M (%) | -27.3646 |
| Return YTD (%) | 17.7083 |
| Return 1Y (%) | 18.7688 |
| Annualized volatility (%) | 73.5625 |
| Beta vs SPY | 1.8873 |
| Max drawdown (%) | -41.7317 |
| Sharpe (rf=0) | 0.5902 |
| Downside deviation (rf=0, %) | 44.0539 |
| Sortino (rf=0) | 0.9855 |
| Historical VaR 95% (1D, %) | 6.0826 |
| Historical ES 95% (1D, %) | 8.3779 |
| Correlation vs SPY | 0.3881 |
| Tracking error vs SPY (%) | 69.1133 |
| P/E (trailing) | N/A |
| P/B | -6.02 |
| EV/EBITDA | -17.59 |
| Revenue growth (%) | -3.00 |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | 5.30 |
| Operating margin (%) | -16.98 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 0.90 |
| MA50 | 9.8162 |
| Close vs MA50 (%) | -19.4189 |
| MA200 | 9.2710 |
| Close vs MA200 (%) | -14.6806 |
| RSI (14, Wilder) | 38.9286 |
| MACD (12,26) | -0.4722 |
| MACD signal (9) | -0.5430 |
| MACD histogram | 0.0708 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVAX': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 7.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3807 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.3531 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -27.3646 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 17.7083 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 18.7688 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 73.5625 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 44.0539 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9855 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 6.0826 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 8.3779 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3881 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 69.1133 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.8873 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -41.7317 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5902 -> Modest risk-adjusted return.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 5.2970 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: -16.9770 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9007 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 38.9286 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0708 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -19.4189 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -14.6806 -> Clearly below the moving-average trend level.

## TAILWINDS

### Novavax (NVAX) Leans On Licensing Growth, Is The 43% Undervaluation Still Compelling?
- Summary: Novavax highlights licensing growth, questioning if 43% undervaluation remains attractive.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxNcndXWUpLN0Z1bVVWTGlHZThsVGJDb1RDWjFpbjdXbm04WlhxXzV1NzhOZ0tRTEtzTGZfNXVRckxtbko1RjFPVUhlYks3MG5PalE1VEM0YjFYVlI1Ukt3aWNFTWUwTHVieHRZTjdHQzAwWnQ0VDRVajdfRGJTLU5ZTUFrNnU2dmRER1I4OW1tajNRQkpoUU5yTDd3a0ZFMWZabzFyZW1IdGM3TW9NMHhQOG90ZE5XdHBmZFllNHNtYzRtc3ZVQ01uc2ppcFlRc0dIZ2E4cjhrMVnSAd4BQVVfeXFMTm9wWXhFd1hseXZ4dTNwVmJrSmdCQ19ZTGlJanVRX0k1N29nM2czdXNZT2VVYnViM2c2R1ZiNEtMLU1jdGQ4SEdwS2F3LVFOdDVhZFhTZGVVNVFhOEQzUkozVXg0VzR5RmY3S3g2ekN5bjIzdEJQMGEwWGFNTkVXMmxYQ0ZLUzVDZUlJOW4wdndzNDk3eTgxX3ZaM0JXalJ2OWtha3ZLNVFxazhnVmN6ZG43RXlEQkoyYklNbmtFQ0ZpMEtobEJlRDhfdmFDLWlGb3gyU212WmRVdlNGa1ln?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

No items in this run

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVAX** | **N/A** | **-6.02** | **-17.59** | **-3.00** | **1,305,221,248.00 USD** | **18.77** |
| MRNA | N/A | 14.79 | -56.29 | 29.20 | 101,300,903,936.00 USD | 786.54 |
| BNTX | N/A | 1.15 | -9.31 | -15.10 | 22,794,516,480.00 USD | -4.08 |
| GSK | 18.28 | 4.10 | 10.74 | 4.00 | 103,535,017,984.00 USD | 12.55 |

Peers fetched as_of: 2026-12-09; NVAX reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-05
- Next expected earnings: 2027-02-25 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-05
- Revenue (latest available single quarter): 68,298,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): -31,376,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1000694/000100069426000022/nvax-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2AFBVV95cUxNcndXWUpLN0Z1bVVWTGlHZThsVGJDb1RDWjFpbjdXbm04WlhxXzV1NzhOZ0tRTEtzTGZfNXVRckxtbko1RjFPVUhlYks3MG5PalE1VEM0YjFYVlI1Ukt3aWNFTWUwTHVieHRZTjdHQzAwWnQ0VDRVajdfRGJTLU5ZTUFrNnU2dmRER1I4OW1tajNRQkpoUU5yTDd3a0ZFMWZabzFyZW1IdGM3TW9NMHhQOG90ZE5XdHBmZFllNHNtYzRtc3ZVQ01uc2ppcFlRc0dIZ2E4cjhrMVnSAd4BQVVfeXFMTm9wWXhFd1hseXZ4dTNwVmJrSmdCQ19ZTGlJanVRX0k1N29nM2czdXNZT2VVYnViM2c2R1ZiNEtMLU1jdGQ4SEdwS2F3LVFOdDVhZFhTZGVVNVFhOEQzUkozVXg0VzR5RmY3S3g2ekN5bjIzdEJQMGEwWGFNTkVXMmxYQ0ZLUzVDZUlJOW4wdndzNDk3eTgxX3ZaM0JXalJ2OWtha3ZLNVFxazhnVmN6ZG43RXlEQkoyYklNbmtFQ0ZpMEtobEJlRDhfdmFDLWlGb3gyU212WmRVdlNGa1ln?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
