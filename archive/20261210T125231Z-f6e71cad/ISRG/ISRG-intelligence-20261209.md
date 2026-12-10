# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:02:00.945225+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 10, 'rule': 1, 'ai': 2, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 10 unique headlines; 7 named publishers; 0 exact duplicates; 10 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 412.6300 |
| Return 1D (%) | -2.4907 |
| Return 1W (%) | -1.8692 |
| Return 1M (%) | -10.4069 |
| Return YTD (%) | -27.1435 |
| Return 1Y (%) | -26.0692 |
| Annualized volatility (%) | 36.1563 |
| Beta vs SPY | 0.8470 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6561 |
| Downside deviation (rf=0, %) | 26.7591 |
| Sortino (rf=0) | -0.8865 |
| Historical VaR 95% (1D, %) | 3.3061 |
| Historical ES 95% (1D, %) | 5.1297 |
| Correlation vs SPY | 0.3543 |
| Tracking error vs SPY (%) | 33.8897 |
| P/E (trailing) | 50.88 |
| P/B | 8.95 |
| EV/EBITDA | 31.12 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 33.09 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.40 |
| MA50 | 429.9428 |
| Close vs MA50 (%) | -4.0268 |
| MA200 | 423.4306 |
| Close vs MA200 (%) | -2.5507 |
| RSI (14, Wilder) | 42.9619 |
| MACD (12,26) | -4.1294 |
| MACD signal (9) | -2.9829 |
| MACD histogram | -1.1465 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 412.6300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.4907 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.8692 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.4069 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -27.1435 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -26.0692 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.1563 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.7591 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8865 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3061 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1297 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3543 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.8897 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8470 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6561 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 33.0911 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4014 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 50.8792 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.9619 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.1465 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.0268 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.5507 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Intuitive Surgical Inc Stock (ISRG) Moved Down by 3.61% on Dec 9: What Investors Need To Know
- Summary: Intuitive Surgical Inc Stock (ISRG) Moved Down by 3.61% on Dec 9: What Investors Need To Know
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOMFRSaU1UcmJ3ZHBFUEEwYmx2WmNzcEIxWUFiYV82TmxsR2x4cEd0Z3BwZkpYQVZVc0FRN0s3bXhrT1JaTHpfWVZHRVpvbE8tc3hQWDQwTXBlQ1dOR3FiRUotaW8yd01zZzdsUXlESzFfQjNWTkJhbzA1WS1uV1lPU0ZFVmtfVkljU21r?oc=5>

## CATALYSTS

### Intuitive Surgical: Da Vinci Paints A Healthy Outlook, Shares Too Cheap (Rating Upgrade)
- Summary: Analyst upgrades rating, citing strong outlook and undervaluation of shares.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOcUZJRzgtWkxhZi03eURIbDJXTU5tU1EzUmhDY3BUSzROVDV4VDFhWlRwbXNweEV4WUxqNW45UEVQQlBsVV9hMXFGZGdRVUxIN2plQWhmVDd1LUNzRVBlS0w3OUoyVHI4Q2x5cUEyNG9GcFZoVV9qalV2dXlVa3lHWk1sZEJ0aXBWN2lJWnBEanRSbzlja296VjNHRS1BckV4bjRzdmhIa1NLMzVQV2pV?oc=5>

### Intuitive Surgical (ISRG) Stock May Be 10% Undervalued Despite AI Surgery Growth
- Summary: Analysts suggest ISRG stock may be undervalued by 10% amid AI surgery growth, indicating potential upside for investors.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNRXNXRlZtSkxDRVU0amRVa1hxNUdvMlRoYzNGZG9RWjYyVEFpMER0bmxzeFg0ekM2OFRJT0VHekFaX3lycXRUU1RzV1d3aHA0cFd6TF84emNtbURuVTRnUGtmSmk0czVGSzRkbnN0NVJ4cHp0X2ptS2hVYmNSWXNmQUFmZHF3S19pZldXNXhnaEdkN0FObkZ5OENhREdFRnR6LTVaazFXd3VKZFdyMEw4ZGJCREtvX1VfV2pYcURwcGJIZ2o2V0ZpX1ZLb3ViVVhEVDVaNNIB2gFBVV95cUxOTUxZYXhUenpwcmZWWU0wN0d0UmdTREVhajduM3VZVTI3YlNvdHltNXNtamE2bDJZbnRoLXdBLWg1T0JHdEstRndPREdibTRsNHNKLWJpLVZCcXNGZTdmTU9OWS1aSjFnTEU2bC02YjVJVmNlWU04NVZHRUdlQ1pFczhsa1lTVFMwdUhxWVZZNm5vbXdyVWNCcEpKYnV3aWRkY2cxd0w4Z3BmTzZyUEZVS0NaVFlKSkhmY1NOWFRWWXVaZE9MMDhXcnI3QW1tSkNSS1l1VTVMMEdLZw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ISRG** | **50.88** | **8.95** | **31.12** | **21.70** | **143,035,596,800.00 USD** | **-26.07** |
| MDT | 22.85 | 2.37 | 13.03 | 4.50 | 114,054,774,784.00 USD | -3.55 |
| SYK | 32.57 | 4.96 | 17.12 | 7.60 | 116,434,345,984.00 USD | -11.45 |
| BSX | 18.59 | 2.48 | 13.50 | 1.40 | 63,588,392,960.00 USD | -52.59 |

Peers fetched as_of: 2026-12-09; ISRG reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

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
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 3,048,700,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 522,800,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1035267/000103526726000071/isrg-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOMFRSaU1UcmJ3ZHBFUEEwYmx2WmNzcEIxWUFiYV82TmxsR2x4cEd0Z3BwZkpYQVZVc0FRN0s3bXhrT1JaTHpfWVZHRVpvbE8tc3hQWDQwTXBlQ1dOR3FiRUotaW8yd01zZzdsUXlESzFfQjNWTkJhbzA1WS1uV1lPU0ZFVmtfVkljU21r?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOcUZJRzgtWkxhZi03eURIbDJXTU5tU1EzUmhDY3BUSzROVDV4VDFhWlRwbXNweEV4WUxqNW45UEVQQlBsVV9hMXFGZGdRVUxIN2plQWhmVDd1LUNzRVBlS0w3OUoyVHI4Q2x5cUEyNG9GcFZoVV9qalV2dXlVa3lHWk1sZEJ0aXBWN2lJWnBEanRSbzlja296VjNHRS1BckV4bjRzdmhIa1NLMzVQV2pV?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNRXNXRlZtSkxDRVU0amRVa1hxNUdvMlRoYzNGZG9RWjYyVEFpMER0bmxzeFg0ekM2OFRJT0VHekFaX3lycXRUU1RzV1d3aHA0cFd6TF84emNtbURuVTRnUGtmSmk0czVGSzRkbnN0NVJ4cHp0X2ptS2hVYmNSWXNmQUFmZHF3S19pZldXNXhnaEdkN0FObkZ5OENhREdFRnR6LTVaazFXd3VKZFdyMEw4ZGJCREtvX1VfV2pYcURwcGJIZ2o2V0ZpX1ZLb3ViVVhEVDVaNNIB2gFBVV95cUxOTUxZYXhUenpwcmZWWU0wN0d0UmdTREVhajduM3VZVTI3YlNvdHltNXNtamE2bDJZbnRoLXdBLWg1T0JHdEstRndPREdibTRsNHNKLWJpLVZCcXNGZTdmTU9OWS1aSjFnTEU2bC02YjVJVmNlWU04NVZHRUdlQ1pFczhsa1lTVFMwdUhxWVZZNm5vbXdyVWNCcEpKYnV3aWRkY2cxd0w4Z3BmTzZyUEZVS0NaVFlKSkhmY1NOWFRWWXVaZE9MMDhXcnI3QW1tSkNSS1l1VTVMMEdLZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
