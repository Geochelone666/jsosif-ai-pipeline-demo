# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:35:17.141657+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 1, 'ai': 5, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 10 named publishers; 0 exact duplicates; 14 HTTPS source links; largest publisher share 21.43%; oldest publication 2026-12-12

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1058.9700 |
| Return 1D (%) | 2.7239 |
| Return 1W (%) | -1.1233 |
| Return 1M (%) | -2.2625 |
| Return YTD (%) | 29.5978 |
| Return 1Y (%) | 31.1535 |
| Annualized volatility (%) | 31.6282 |
| Beta vs SPY | -0.2017 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 1.0145 |
| Downside deviation (rf=0, %) | 18.0523 |
| Sortino (rf=0) | 1.7774 |
| Historical VaR 95% (1D, %) | 2.5316 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1011 |
| Tracking error vs SPY (%) | 36.7800 |
| P/E (trailing) | 27.31 |
| P/B | -30.80 |
| EV/EBITDA | 17.79 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.15 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 6.05 |
| MA50 | 1039.6725 |
| Close vs MA50 (%) | 1.8561 |
| MA200 | 888.4685 |
| Close vs MA200 (%) | 19.1905 |
| RSI (14, Wilder) | 51.6387 |
| MACD (12,26) | 2.1019 |
| MACD signal (9) | 8.2604 |
| MACD histogram | -6.1585 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1058.9700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.7239 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.1233 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.2625 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 29.5978 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 31.1535 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6282 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.0523 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7774 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5316 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1011 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.7800 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2017 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0145 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.1498 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 6.0546 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.3142 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.6387 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -6.1585 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.8561 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 19.1905 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson (MCK) Stock Up 4.1% Today Along With Drug Distribution Peers
- Summary: McKesson (MCK) Stock Up 4.1% Today Along With Drug Distribution Peers
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPek9DbnE1RzBNdXNiWnVoOFlNUmpTRFhXd1lYT0NTWnlsUDY4c2VUZjZfaVNOQzVrc1cyeHVOcG9vekxxZ3daemNqamhYamdkalBYU09WOGNUT1lYMEtEb0xIMFVzeHlZdWkzRTV2WDVVRm5qVTNUbV8wc2libU5FMlZ5RndnQWJ6LVlkaGVpRmNvVWRWNllORkxKUmZySjVYX1BpczFnaw?oc=5>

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

### Can Strategic Divestitures and the Precision Medicine Deal Unlock Value for McKesson (MCK)?
- Summary: Potential divestiture and precision medicine partnership could unlock value for McKesson.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxOT01uRUFWWndDMExzZzNqVFgzaUdfWXdfY2xER0FmdERUUkVuYlgtcnRyalZHeVREMENfamNlX2dLbldnMFdUOVF1azBXbWVMbnR5NVVmWlYwaXZMWjU4ZVdubmNkQjVUTWY3UnpDMFZ2bzJVNjd2LUFzbHNfak95VnpOMjNnZTU2Y2NjMHdKb1ZzM0p0cVZILWlyak13RVRfTkExcnF1UTl2WjQ?oc=5>

## RISKS

### McKesson (MCK) Stock Could Be 44% Undervalued Despite Fresh $3B Loan News
- Summary: Despite a $3B loan, McKesson’s stock may be undervalued, raising concerns about market perception and potential liquidity issues.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMVowZTlrVS1kMUNiN0xKOWwzdkEtNjJNWk1VZjNtQUctZlNBaEh3WlN3WXdVcGQ3a1NsaGtneEg0Y0VrYlpORGJ5eEdxdFlMZ3N5aDNTcGp3dHNlblpKMFhJLUZ4UFhQQTVjUkluU0NjTmpPRXJNQlVzbHljc2hoV1A3RzZsX0lWYzNKSm5remVDWmRISXppc01SUW9rdURwUVRJeW5LYVk2cVYyYms5MVdoLUk3dlV0ZlVHUFh5ak1DOG8?oc=5>

### McKesson (MCK) Rises After Antitrust Lawsuit But Undervalued Narrative Still Holds
- Summary: Antitrust lawsuit against McKesson may pose regulatory risk.
- Date: 2026-12-19 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPczZTdGFOWDhTTkJ3QmNlVHRNOWVpb0UtNEhDSTlHY0tFVHlnX1AxUTFUeWhJNjczYXgtRGFxWi1BNENiV1paLUQyZVJNT0ZGZWhzV010cTE3QUxsVzhTaUlEQmhZdUc1dWozblpmM3o5Qnp5VkVJcS0xYmJLWEs2bkxHQkM0dXYzOTZYQnAzMEt1bVBRSVZfdEJFbWZpdFVmbVR5VjlZSHV4M0x4a3FIOWxocVhZdFVwNThhekJQR0h0WE1r0gHKAUFVX3lxTE8zQ3BWXzBfNUItSzc2S2M0Qzg4UFNfYTFxZm1oeU5JWkRocm84dTBUYVFaaHYteFlfRUpYU1R4NEc2R19rcDlVLTRQY2RkMzZXRXlTdV94RlJhM1k2aWRvUDFPUUN4QXA4bHRkaG45T00xVkI0RHdKMng3M3EwLXJjNEVyU1BiWTJzaTg0TUIwRlFCT2JZM0pMNmxua29zRlA0c21pbTNDQXlUVHdKOGhvYzZzV1lMWE5qSjhONnpYejhrTmUwY3VQZVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **27.31** | **-30.80** | **17.79** | **7.60** | **122,265,141,248.00 USD** | **31.15** |
| COR | 19.47 | 19.26 | 13.21 | 5.50 | 67,000,352,768.00 USD | 4.15 |
| CAH | 34.70 | -20.57 | 14.97 | 5.50 | 61,990,854,656.00 USD | 35.98 |
| CNC | 21.21 | 1.39 | 4.89 | 0.20 | 30,867,488,768.00 USD | 58.98 |

Peers fetched as_of: 2026-12-19; MCK reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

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

- https://news.google.com/rss/articles/CBMipwFBVV95cUxPek9DbnE1RzBNdXNiWnVoOFlNUmpTRFhXd1lYT0NTWnlsUDY4c2VUZjZfaVNOQzVrc1cyeHVOcG9vekxxZ3daemNqamhYamdkalBYU09WOGNUT1lYMEtEb0xIMFVzeHlZdWkzRTV2WDVVRm5qVTNUbV8wc2libU5FMlZ5RndnQWJ6LVlkaGVpRmNvVWRWNllORkxKUmZySjVYX1BpczFnaw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNN0dwMlp4WDJIa2wtNDVRNWdua3Q5Z1dzdVFJbUpfZVI0NDZta0MzOTczRV9oelc4ajdfRGhtUDYwQ1l5MWVDMjEwZkhiSVZUSURqZGc0bUQtMENKYmJfMV85TnpDMmdMb3R6NjJMdUVpSGZER3hrZEcxTTFuRDM5cWoyR29FNC1XazdyZmkwaW5QanYya3V6MEMzYzZPaUYwaTNsVkJBc3UyN3Q3S21JRVkzaHFWQ2hlWF9Td3NrZmpzTVpVLXc?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPX2hxV1hVUGtUc3dNT1Vud080ci1KdWNXeDY5dzZjX3plQmw2TTNXS0J6WlAxQkVmY25YdVZlUHZ1aVlrYVJKTk1WSzBUb2UtQ2h1aHNzTWo5YVg3WTNXRllHaVY1ZzI4ejF6MlBDY3RWdk4zN3gwa1V4YlA0WXNrYXN6aldVT1c3dkRlR3lCdERnQU1iT1RJRXJmMzdLdm5KUnVBR1hobEZQLWR5X2hZVU5QR3hScm1sclNMTGpiSnFtUjg1ZG5HWXBGNA?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxOT01uRUFWWndDMExzZzNqVFgzaUdfWXdfY2xER0FmdERUUkVuYlgtcnRyalZHeVREMENfamNlX2dLbldnMFdUOVF1azBXbWVMbnR5NVVmWlYwaXZMWjU4ZVdubmNkQjVUTWY3UnpDMFZ2bzJVNjd2LUFzbHNfak95VnpOMjNnZTU2Y2NjMHdKb1ZzM0p0cVZILWlyak13RVRfTkExcnF1UTl2WjQ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMVowZTlrVS1kMUNiN0xKOWwzdkEtNjJNWk1VZjNtQUctZlNBaEh3WlN3WXdVcGQ3a1NsaGtneEg0Y0VrYlpORGJ5eEdxdFlMZ3N5aDNTcGp3dHNlblpKMFhJLUZ4UFhQQTVjUkluU0NjTmpPRXJNQlVzbHljc2hoV1A3RzZsX0lWYzNKSm5remVDWmRISXppc01SUW9rdURwUVRJeW5LYVk2cVYyYms5MVdoLUk3dlV0ZlVHUFh5ak1DOG8?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPczZTdGFOWDhTTkJ3QmNlVHRNOWVpb0UtNEhDSTlHY0tFVHlnX1AxUTFUeWhJNjczYXgtRGFxWi1BNENiV1paLUQyZVJNT0ZGZWhzV010cTE3QUxsVzhTaUlEQmhZdUc1dWozblpmM3o5Qnp5VkVJcS0xYmJLWEs2bkxHQkM0dXYzOTZYQnAzMEt1bVBRSVZfdEJFbWZpdFVmbVR5VjlZSHV4M0x4a3FIOWxocVhZdFVwNThhekJQR0h0WE1r0gHKAUFVX3lxTE8zQ3BWXzBfNUItSzc2S2M0Qzg4UFNfYTFxZm1oeU5JWkRocm84dTBUYVFaaHYteFlfRUpYU1R4NEc2R19rcDlVLTRQY2RkMzZXRXlTdV94RlJhM1k2aWRvUDFPUUN4QXA4bHRkaG45T00xVkI0RHdKMng3M3EwLXJjNEVyU1BiWTJzaTg0TUIwRlFCT2JZM0pMNmxua29zRlA0c21pbTNDQXlUVHdKOGhvYzZzV1lMWE5qSjhONnpYejhrTmUwY3VQZVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
