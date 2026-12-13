# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:41:02.650622+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 9, 'rule': 1, 'ai': 5, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 9 unique headlines; 6 named publishers; 0 exact duplicates; 9 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-06

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1071.0000 |
| Return 1D (%) | -0.9846 |
| Return 1W (%) | -0.2608 |
| Return 1M (%) | -0.7274 |
| Return YTD (%) | 31.0701 |
| Return 1Y (%) | 31.8335 |
| Annualized volatility (%) | 31.5091 |
| Beta vs SPY | -0.2244 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 1.0336 |
| Downside deviation (rf=0, %) | 18.0119 |
| Sortino (rf=0) | 1.8082 |
| Historical VaR 95% (1D, %) | 2.5316 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1097 |
| Tracking error vs SPY (%) | 36.5580 |
| P/E (trailing) | 27.52 |
| P/B | -31.15 |
| EV/EBITDA | 17.98 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.38 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.99 |
| MA50 | 1026.7009 |
| Close vs MA50 (%) | 4.3147 |
| MA200 | 886.6878 |
| Close vs MA200 (%) | 20.7866 |
| RSI (14, Wilder) | 54.5039 |
| MACD (12,26) | 12.7910 |
| MACD signal (9) | 16.0590 |
| MACD histogram | -3.2680 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1071.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9846 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.2608 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.7274 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 31.0701 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 31.8335 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.5091 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.0119 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8082 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5316 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1097 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.5580 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2244 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0336 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.3798 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.9866 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 27.5180 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.5039 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.2680 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.3147 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 20.7866 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson (MCK) Upgraded to Strong Buy: Here's Why
- Summary: McKesson (MCK) Upgraded to Strong Buy: Here's Why
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTFBCUEtjX1ZtQ1h6TmU2WDlrY21ZRHN0LUlfT3dnbzdCQ3RTb1BPTEdkOVhyb2UyVUNUMG4zcVJTZDFNMDhURVZJcjg5U2IxMFFkZlVJOTZyckF3YTBNTzE5ekIyZUk5QXVGbjR4Vk1nVWFha2R6T3FDZWNQSTB5NHc?oc=5>

### Raised Guidance Might Change The Case For Investing In McKesson Stock (MCK)
- Summary: McKesson may revise its earnings outlook, potentially influencing investor sentiment.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxONmFGU1paOU9UdEplN2xCUWZUMElLUkhpMDlmR2Q0SGtlQzZrYzRVbWlKRGg1cmZsQWMyeXVQTTJZdHVpZ1RoT0xMakNOWU1IQk5USGN6aGtSdEliYzhYbzBudzZhaFFGQVBrWjRyNlotVzB1MldaQ3VqUW01ZzB0OWFxY1VZY2tFeXNzS0xnM0VNZ3I5WFpjNG9rbTV6SERFYWZwSG40ZF96WGFaOVFTaV9sb282OVRJMHRMNjJfcDJvUk5T0gHKAUFVX3lxTFB5TEthMDMtSVZfWWNQQkRHclpPWVllamlQOFhST1l6aXFoN3ZOa081NzVIVVAxbzFMLUtRSDZ3Qmt0U0tvN3pITTRpOTJ5aW9iWUlUeTYyalA4eWs4ci14U29qa2hqamllaDBqQVNUaGxzUVg4bWRtVzczaE16aTVBVlZheHpDTDBVOHF3TVcxcUh5cDQ3aVNnbzNzYjdwTW9ZVUhNSUNwMlBTYVZxUFRVeVdxbWw4NjFXOGhrOU82QXJ6X0tXdWtKU0E?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Is Earnings Upgrade Altering The Investment Case For McKesson Stock?
- Summary: McKesson’s earnings upgrade may shift investor perception, potentially boosting the stock’s outlook.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPam1aa2RUc2NSdldvWTdDQVRMRldfNWJweGVYRnMzMFB0TG53OVJXMkYyanBPWGl5N3FLTndkVkNwOXB3TnZBN2dtY1pZbXd5bVFYMjFDTjlLU0N5OTRhby1WWUNjbEgyWG8zQ3V2VVNzSmxuazRPS0RhSGZuQUFJMHItQnN5d3ZMb29ZeXBHYnJBTG4wZF9QTE1tUUd0bzFMXzRqeTJscEg4UQ?oc=5>

### McKesson (MCK) Receives a Buy from Morgan Stanley
- Summary: Morgan Stanley upgrades McKesson to a buy, citing strong earnings outlook and robust supply chain management.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxPX2hxV1hVUGtUc3dNT1Vud080ci1KdWNXeDY5dzZjX3plQmw2TTNXS0J6WlAxQkVmY25YdVZlUHZ1aVlrYVJKTk1WSzBUb2UtQ2h1aHNzTWo5YVg3WTNXRllHaVY1ZzI4ejF6MlBDY3RWdk4zN3gwa1V4YlA0WXNrYXN6aldVT1c3dkRlR3lCdERnQU1iT1RJRXJmMzdLdm5KUnVBR1hobEZQLWR5X2hZVU5QR3hScm1sclNMTGpiSnFtUjg1ZG5HWXBGNA?oc=5>

### Is McKesson (MCK) a Buy as Wall Street Analysts Look Optimistic?
- Summary: Wall Street analysts view McKesson favorably, recommending a buy based on projected revenue growth and cost efficiencies.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQOHVZWDFOTW5heDF1eEZfMTU4enFrVzZkTlVmb3c2TVoyX2pxQjVqUjU5LThQeEdUdVFFVld4QnRfb3UyenduSHR4OEo1T2locC1EdzRDMUtDc0pYWG53dXg4NU5icTFSNDd6V3QyVk9raFlaV1N0bWlWTjdGV3VNNy1HaVczQ2h6WE5iTllVeUJjMTFpRl9MSQ?oc=5>

## RISKS

### McKesson (MCK) Stock Could Be 44% Undervalued Despite Fresh $3B Loan News
- Summary: Despite a $3B loan, McKesson’s stock may be undervalued, raising concerns about market perception and potential liquidity issues.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMVowZTlrVS1kMUNiN0xKOWwzdkEtNjJNWk1VZjNtQUctZlNBaEh3WlN3WXdVcGQ3a1NsaGtneEg0Y0VrYlpORGJ5eEdxdFlMZ3N5aDNTcGp3dHNlblpKMFhJLUZ4UFhQQTVjUkluU0NjTmpPRXJNQlVzbHljc2hoV1A3RzZsX0lWYzNKSm5remVDWmRISXppc01SUW9rdURwUVRJeW5LYVk2cVYyYms5MVdoLUk3dlV0ZlVHUFh5ak1DOG8?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **27.52** | **-31.15** | **17.98** | **7.60** | **123,654,086,656.00 USD** | **31.83** |
| COR | 20.15 | 19.80 | 13.54 | 5.50 | 68,864,172,032.00 USD | 5.82 |
| CAH | 34.58 | -20.50 | 14.93 | 5.50 | 61,780,516,864.00 USD | 36.05 |
| CNC | 20.92 | 1.36 | 4.73 | 0.20 | 30,144,690,176.00 USD | 50.49 |

Peers fetched as_of: 2026-12-12; MCK reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-12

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
- https://news.google.com/rss/articles/CBMixAFBVV95cUxONmFGU1paOU9UdEplN2xCUWZUMElLUkhpMDlmR2Q0SGtlQzZrYzRVbWlKRGg1cmZsQWMyeXVQTTJZdHVpZ1RoT0xMakNOWU1IQk5USGN6aGtSdEliYzhYbzBudzZhaFFGQVBrWjRyNlotVzB1MldaQ3VqUW01ZzB0OWFxY1VZY2tFeXNzS0xnM0VNZ3I5WFpjNG9rbTV6SERFYWZwSG40ZF96WGFaOVFTaV9sb282OVRJMHRMNjJfcDJvUk5T0gHKAUFVX3lxTFB5TEthMDMtSVZfWWNQQkRHclpPWVllamlQOFhST1l6aXFoN3ZOa081NzVIVVAxbzFMLUtRSDZ3Qmt0U0tvN3pITTRpOTJ5aW9iWUlUeTYyalA4eWs4ci14U29qa2hqamllaDBqQVNUaGxzUVg4bWRtVzczaE16aTVBVlZheHpDTDBVOHF3TVcxcUh5cDQ3aVNnbzNzYjdwTW9ZVUhNSUNwMlBTYVZxUFRVeVdxbWw4NjFXOGhrOU82QXJ6X0tXdWtKU0E?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPam1aa2RUc2NSdldvWTdDQVRMRldfNWJweGVYRnMzMFB0TG53OVJXMkYyanBPWGl5N3FLTndkVkNwOXB3TnZBN2dtY1pZbXd5bVFYMjFDTjlLU0N5OTRhby1WWUNjbEgyWG8zQ3V2VVNzSmxuazRPS0RhSGZuQUFJMHItQnN5d3ZMb29ZeXBHYnJBTG4wZF9QTE1tUUd0bzFMXzRqeTJscEg4UQ?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxPX2hxV1hVUGtUc3dNT1Vud080ci1KdWNXeDY5dzZjX3plQmw2TTNXS0J6WlAxQkVmY25YdVZlUHZ1aVlrYVJKTk1WSzBUb2UtQ2h1aHNzTWo5YVg3WTNXRllHaVY1ZzI4ejF6MlBDY3RWdk4zN3gwa1V4YlA0WXNrYXN6aldVT1c3dkRlR3lCdERnQU1iT1RJRXJmMzdLdm5KUnVBR1hobEZQLWR5X2hZVU5QR3hScm1sclNMTGpiSnFtUjg1ZG5HWXBGNA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQOHVZWDFOTW5heDF1eEZfMTU4enFrVzZkTlVmb3c2TVoyX2pxQjVqUjU5LThQeEdUdVFFVld4QnRfb3UyenduSHR4OEo1T2locC1EdzRDMUtDc0pYWG53dXg4NU5icTFSNDd6V3QyVk9raFlaV1N0bWlWTjdGV3VNNy1HaVczQ2h6WE5iTllVeUJjMTFpRl9MSQ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNMVowZTlrVS1kMUNiN0xKOWwzdkEtNjJNWk1VZjNtQUctZlNBaEh3WlN3WXdVcGQ3a1NsaGtneEg0Y0VrYlpORGJ5eEdxdFlMZ3N5aDNTcGp3dHNlblpKMFhJLUZ4UFhQQTVjUkluU0NjTmpPRXJNQlVzbHljc2hoV1A3RzZsX0lWYzNKSm5remVDWmRISXppc01SUW9rdURwUVRJeW5LYVk2cVYyYms5MVdoLUk3dlV0ZlVHUFh5ak1DOG8?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
