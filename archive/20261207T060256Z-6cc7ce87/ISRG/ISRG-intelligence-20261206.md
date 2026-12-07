# ISRG Intelligence Report

- ticker: **ISRG**
- Report as_of: **2026-12-06**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/ISRG/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ISRG/key-statistics/
- AI analysis snapshot as_of: **2026-12-06**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-07T06:08:45.570746+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 0, 'ai': 4, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261206T054233Z-9efaec0f/ISRG** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 7 named publishers; 0 exact duplicates; 11 HTTPS source links; largest publisher share 36.36%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 421.6300 |
| Return 1D (%) | 0.6277 |
| Return 1W (%) | -1.9875 |
| Return 1M (%) | -12.5430 |
| Return YTD (%) | -25.5544 |
| Return 1Y (%) | -25.8516 |
| Annualized volatility (%) | 36.1375 |
| Beta vs SPY | 0.8508 |
| Max drawdown (%) | -43.9960 |
| Sharpe (rf=0) | -0.6485 |
| Downside deviation (rf=0, %) | 26.7224 |
| Sortino (rf=0) | -0.8770 |
| Historical VaR 95% (1D, %) | 3.3061 |
| Historical ES 95% (1D, %) | 5.1297 |
| Correlation vs SPY | 0.3553 |
| Tracking error vs SPY (%) | 33.8543 |
| P/E (trailing) | 51.99 |
| P/B | 9.14 |
| EV/EBITDA | 31.82 |
| Revenue growth (%) | 21.70 |
| Forward P/E (estimate) | 33.81 |
| Gross margin (%) | 66.64 |
| Operating margin (%) | 31.70 |
| Return on equity (%) | 17.93 |
| Free cash flow yield (%) | 2.35 |
| MA50 | 429.4832 |
| Close vs MA50 (%) | -1.8285 |
| MA200 | 424.6058 |
| Close vs MA200 (%) | -0.7008 |
| RSI (14, Wilder) | 46.8309 |
| MACD (12,26) | -3.6386 |
| MACD signal (9) | -2.1700 |
| MACD histogram | -1.4686 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ISRG': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 421.6300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.6277 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.9875 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -12.5430 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -25.5544 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -25.8516 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 36.1375 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 26.7224 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.8770 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.3061 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.1297 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3553 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 33.8543 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.8508 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.9960 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6485 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 33.8128 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 66.6420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.7020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 17.9320 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.3501 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 51.9889 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 46.8309 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.4686 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.8285 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.7008 -> Slightly below the moving-average trend level.

## TAILWINDS

### Zacks.com featured highlights include Intuitive Surgical, Fabrinet and RTX
- Summary: Zacks.com highlighted Intuitive Surgical among other companies.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQcjJ0MkExaTN3ZnJ2SERGeDdCN2ROYUFxWGFCVzZZQ2FrOTU1M0xZYnRnZmlkWTVfUFpuRmVsOTZ5UnhZNkRLcld4ckdtWDlBZS00TnVUQ29XNk9LOTNzNHBoTFphRmM3d2hEX29fMXBXMHBGZVBpWUdSbWNObXFHRGVNaXB2UFJWWjl2ZjVQQ3JKb1FmTE90TnJQWFJrZ3YzMXhiU203RQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Intuitive Surgical (ISRG) Stock May Be 11% Undervalued Following AI Surgery Growth News
- Summary: ISRG stock may be undervalued due to AI surgery growth prospects.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPeUdWdnBxSk0wUWNMRzl3N29pNGFlTmtFOHhlM2phZFY5R3BHMmQxVG5HNWtYSVBZbVZQTE85cWw5N0RaVHctV0RCRjFYNVlZTjdpSU1jaWllUTJncG4tOTdiaDRockt5Q3o4UDNGdHFYRkhVdHVHWV80V1NaTFdMMHZSZTRPVHdjeEpjblJPdTVWT1FWSGtYN0w4WjhnSnM?oc=5>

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
| **ISRG** | **51.99** | **9.14** | **31.82** | **21.70** | **146,155,388,928.00 USD** | **-25.85** |
| MDT | 23.11 | 2.40 | 13.15 | 4.50 | 115,354,746,880.00 USD | -4.72 |
| SYK | 33.68 | 5.13 | 17.65 | 7.60 | 120,408,760,320.00 USD | -12.23 |
| BSX | 18.97 | 2.54 | 13.78 | 1.40 | 65,182,814,208.00 USD | -53.98 |

Peers fetched as_of: 2026-12-06; ISRG reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-06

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

- https://news.google.com/rss/articles/CBMipwFBVV95cUxQcjJ0MkExaTN3ZnJ2SERGeDdCN2ROYUFxWGFCVzZZQ2FrOTU1M0xZYnRnZmlkWTVfUFpuRmVsOTZ5UnhZNkRLcld4ckdtWDlBZS00TnVUQ29XNk9LOTNzNHBoTFphRmM3d2hEX29fMXBXMHBGZVBpWUdSbWNObXFHRGVNaXB2UFJWWjl2ZjVQQ3JKb1FmTE90TnJQWFJrZ3YzMXhiU203RQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPeUdWdnBxSk0wUWNMRzl3N29pNGFlTmtFOHhlM2phZFY5R3BHMmQxVG5HNWtYSVBZbVZQTE85cWw5N0RaVHctV0RCRjFYNVlZTjdpSU1jaWllUTJncG4tOTdiaDRockt5Q3o4UDNGdHFYRkhVdHVHWV80V1NaTFdMMHZSZTRPVHdjeEpjblJPdTVWT1FWSGtYN0w4WjhnSnM?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOcUZJRzgtWkxhZi03eURIbDJXTU5tU1EzUmhDY3BUSzROVDV4VDFhWlRwbXNweEV4WUxqNW45UEVQQlBsVV9hMXFGZGdRVUxIN2plQWhmVDd1LUNzRVBlS0w3OUoyVHI4Q2x5cUEyNG9GcFZoVV9qalV2dXlVa3lHWk1sZEJ0aXBWN2lJWnBEanRSbzlja296VjNHRS1BckV4bjRzdmhIa1NLMzVQV2pV?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNRXNXRlZtSkxDRVU0amRVa1hxNUdvMlRoYzNGZG9RWjYyVEFpMER0bmxzeFg0ekM2OFRJT0VHekFaX3lycXRUU1RzV1d3aHA0cFd6TF84emNtbURuVTRnUGtmSmk0czVGSzRkbnN0NVJ4cHp0X2ptS2hVYmNSWXNmQUFmZHF3S19pZldXNXhnaEdkN0FObkZ5OENhREdFRnR6LTVaazFXd3VKZFdyMEw4ZGJCREtvX1VfV2pYcURwcGJIZ2o2V0ZpX1ZLb3ViVVhEVDVaNNIB2gFBVV95cUxOTUxZYXhUenpwcmZWWU0wN0d0UmdTREVhajduM3VZVTI3YlNvdHltNXNtamE2bDJZbnRoLXdBLWg1T0JHdEstRndPREdibTRsNHNKLWJpLVZCcXNGZTdmTU9OWS1aSjFnTEU2bC02YjVJVmNlWU04NVZHRUdlQ1pFczhsa1lTVFMwdUhxWVZZNm5vbXdyVWNCcEpKYnV3aWRkY2cxd0w4Z3BmTzZyUEZVS0NaVFlKSkhmY1NOWFRWWXVaZE9MMDhXcnI3QW1tSkNSS1l1VTVMMEdLZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
