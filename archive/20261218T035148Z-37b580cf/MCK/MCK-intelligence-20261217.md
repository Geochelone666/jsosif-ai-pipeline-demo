# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:15:58.914482+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 9 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 11.11%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1030.8900 |
| Return 1D (%) | -0.5489 |
| Return 1W (%) | -4.6928 |
| Return 1M (%) | -5.4851 |
| Return YTD (%) | 26.1614 |
| Return 1Y (%) | 28.3154 |
| Annualized volatility (%) | 31.5225 |
| Beta vs SPY | -0.2170 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 0.9471 |
| Downside deviation (rf=0, %) | 18.0523 |
| Sortino (rf=0) | 1.6537 |
| Historical VaR 95% (1D, %) | 2.5316 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1087 |
| Tracking error vs SPY (%) | 36.7631 |
| P/E (trailing) | 26.86 |
| P/B | -29.98 |
| EV/EBITDA | 17.34 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 19.62 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 6.22 |
| MA50 | 1037.0819 |
| Close vs MA50 (%) | -0.5970 |
| MA200 | 887.8163 |
| Close vs MA200 (%) | 16.1152 |
| RSI (14, Wilder) | 42.0118 |
| MACD (12,26) | 2.0354 |
| MACD signal (9) | 9.8001 |
| MACD histogram | -7.7646 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1030.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.5489 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.6928 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.4851 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.1614 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 28.3154 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.5225 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.0523 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.6537 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5316 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1087 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.7631 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2170 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9471 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.6155 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.2195 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 26.8601 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.0118 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -7.7646 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.5970 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 16.1152 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson (MCK) Upgraded to Strong Buy: Here's Why
- Summary: McKesson (MCK) Upgraded to Strong Buy: Here's Why
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTFBCUEtjX1ZtQ1h6TmU2WDlrY21ZRHN0LUlfT3dnbzdCQ3RTb1BPTEdkOVhyb2UyVUNUMG4zcVJTZDFNMDhURVZJcjg5U2IxMFFkZlVJOTZyckF3YTBNTzE5ekIyZUk5QXVGbjR4Vk1nVWFha2R6T3FDZWNQSTB5NHc?oc=5>

### What Keeps McKesson (NYSE:MCK) in a 5.58% Band Width Following Its Raised Fiscal 2027 Outlook?
- Summary: McKesson raised its fiscal 2027 outlook, signaling stronger future performance.
- Date: 2026-12-15 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNN0dwMlp4WDJIa2wtNDVRNWdua3Q5Z1dzdVFJbUpfZVI0NDZta0MzOTczRV9oelc4ajdfRGhtUDYwQ1l5MWVDMjEwZkhiSVZUSURqZGc0bUQtMENKYmJfMV85TnpDMmdMb3R6NjJMdUVpSGZER3hrZEcxTTFuRDM5cWoyR29FNC1XazdyZmkwaW5QanYya3V6MEMzYzZPaUYwaTNsVkJBc3UyN3Q3S21JRVkzaHFWQ2hlWF9Td3NrZmpzTVpVLXc?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### McKesson (MCK) Receives a Buy from Morgan Stanley
- Summary: Morgan Stanley upgrades McKesson to a buy, citing strong earnings outlook and robust supply chain management.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxPX2hxV1hVUGtUc3dNT1Vud080ci1KdWNXeDY5dzZjX3plQmw2TTNXS0J6WlAxQkVmY25YdVZlUHZ1aVlrYVJKTk1WSzBUb2UtQ2h1aHNzTWo5YVg3WTNXRllHaVY1ZzI4ejF6MlBDY3RWdk4zN3gwa1V4YlA0WXNrYXN6aldVT1c3dkRlR3lCdERnQU1iT1RJRXJmMzdLdm5KUnVBR1hobEZQLWR5X2hZVU5QR3hScm1sclNMTGpiSnFtUjg1ZG5HWXBGNA?oc=5>

### McKesson executive sells $1.24 million in company stock
- Summary: An executive sold $1.24 million of McKesson shares, indicating a personal portfolio move.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPa2ZNTXBQM044LXBqSzY4OTBYTUNiUVh1RGcya0sxNWNjdjk1NFEwaDBFSk1ERWpvMmdkN0xnZEx5LUs0eGZMT2I5Umd1dlptTTE5Ykk5d2NmTW8xbHV6UXo2S2wxd2tLaC1oX2lsZGdWQ1lXM3h1MnZVOUloMVlxZWJTOGYzVEhiemNicjB0akhGMl9SQl9nRzdzbktqZlNtZlAtaVBudGh0dGpBemdJaGctdGFRLUVId0E?oc=5>

## RISKS

### McKesson (MCK) Stock Could Be 44% Undervalued Despite Fresh $3B Loan News
- Summary: Despite a $3B loan, McKesson’s stock may be undervalued, raising concerns about market perception and potential liquidity issues.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMVowZTlrVS1kMUNiN0xKOWwzdkEtNjJNWk1VZjNtQUctZlNBaEh3WlN3WXdVcGQ3a1NsaGtneEg0Y0VrYlpORGJ5eEdxdFlMZ3N5aDNTcGp3dHNlblpKMFhJLUZ4UFhQQTVjUkluU0NjTmpPRXJNQlVzbHljc2hoV1A3RzZsX0lWYzNKSm5remVDWmRISXppc01SUW9rdURwUVRJeW5LYVk2cVYyYms5MVdoLUk3dlV0ZlVHUFh5ak1DOG8?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **26.86** | **-29.98** | **17.34** | **7.60** | **119,023,124,480.00 USD** | **28.32** |
| COR | 19.46 | 19.12 | 13.13 | 5.50 | 66,511,077,376.00 USD | 2.67 |
| CAH | 34.20 | -20.27 | 14.77 | 5.50 | 61,100,978,176.00 USD | 34.47 |
| CNC | 21.38 | 1.39 | 4.87 | 0.20 | 30,808,082,432.00 USD | 60.10 |

Peers fetched as_of: 2026-12-17; MCK reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 29,980,000,000.00 USD; period 2011-04-01/2011-06-30; fiscal year/reporting period 2011/Q1
- Net income (latest available single quarter): 1,218,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/927653/000092765326000281/mck-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMif0FVX3lxTFBCUEtjX1ZtQ1h6TmU2WDlrY21ZRHN0LUlfT3dnbzdCQ3RTb1BPTEdkOVhyb2UyVUNUMG4zcVJTZDFNMDhURVZJcjg5U2IxMFFkZlVJOTZyckF3YTBNTzE5ekIyZUk5QXVGbjR4Vk1nVWFha2R6T3FDZWNQSTB5NHc?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNN0dwMlp4WDJIa2wtNDVRNWdua3Q5Z1dzdVFJbUpfZVI0NDZta0MzOTczRV9oelc4ajdfRGhtUDYwQ1l5MWVDMjEwZkhiSVZUSURqZGc0bUQtMENKYmJfMV85TnpDMmdMb3R6NjJMdUVpSGZER3hrZEcxTTFuRDM5cWoyR29FNC1XazdyZmkwaW5QanYya3V6MEMzYzZPaUYwaTNsVkJBc3UyN3Q3S21JRVkzaHFWQ2hlWF9Td3NrZmpzTVpVLXc?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPX2hxV1hVUGtUc3dNT1Vud080ci1KdWNXeDY5dzZjX3plQmw2TTNXS0J6WlAxQkVmY25YdVZlUHZ1aVlrYVJKTk1WSzBUb2UtQ2h1aHNzTWo5YVg3WTNXRllHaVY1ZzI4ejF6MlBDY3RWdk4zN3gwa1V4YlA0WXNrYXN6aldVT1c3dkRlR3lCdERnQU1iT1RJRXJmMzdLdm5KUnVBR1hobEZQLWR5X2hZVU5QR3hScm1sclNMTGpiSnFtUjg1ZG5HWXBGNA?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPa2ZNTXBQM044LXBqSzY4OTBYTUNiUVh1RGcya0sxNWNjdjk1NFEwaDBFSk1ERWpvMmdkN0xnZEx5LUs0eGZMT2I5Umd1dlptTTE5Ykk5d2NmTW8xbHV6UXo2S2wxd2tLaC1oX2lsZGdWQ1lXM3h1MnZVOUloMVlxZWJTOGYzVEhiemNicjB0akhGMl9SQl9nRzdzbktqZlNtZlAtaVBudGh0dGpBemdJaGctdGFRLUVId0E?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMVowZTlrVS1kMUNiN0xKOWwzdkEtNjJNWk1VZjNtQUctZlNBaEh3WlN3WXdVcGQ3a1NsaGtneEg0Y0VrYlpORGJ5eEdxdFlMZ3N5aDNTcGp3dHNlblpKMFhJLUZ4UFhQQTVjUkluU0NjTmpPRXJNQlVzbHljc2hoV1A3RzZsX0lWYzNKSm5remVDWmRISXppc01SUW9rdURwUVRJeW5LYVk2cVYyYms5MVdoLUk3dlV0ZlVHUFh5ak1DOG8?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
