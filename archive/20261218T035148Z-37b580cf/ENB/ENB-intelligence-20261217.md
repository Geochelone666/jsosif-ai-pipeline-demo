# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:03:43.020732+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 7, 'rule': 1, 'ai': 2, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 7 unique headlines; 6 named publishers; 0 exact duplicates; 7 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 46.1900 |
| Return 1D (%) | 1.4496 |
| Return 1W (%) | -3.3884 |
| Return 1M (%) | -2.0361 |
| Return YTD (%) | 1.9147 |
| Return 1Y (%) | 3.8471 |
| Annualized volatility (%) | 18.4767 |
| Beta vs SPY | -0.0238 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.2972 |
| Downside deviation (rf=0, %) | 12.9994 |
| Sortino (rf=0) | 0.4224 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5284 |
| Correlation vs SPY | -0.0204 |
| Tracking error vs SPY (%) | 24.5523 |
| P/E (trailing) | 21.89 |
| P/B | 2.38 |
| EV/EBITDA | 12.92 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 20.92 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.2062 |
| Close vs MA50 (%) | -2.1526 |
| MA200 | 50.5002 |
| Close vs MA200 (%) | -8.5349 |
| RSI (14, Wilder) | 41.7633 |
| MACD (12,26) | -0.2443 |
| MACD signal (9) | 0.0124 |
| MACD histogram | -0.2567 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 46.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.4496 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.3884 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.0361 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 1.9147 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 3.8471 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.4767 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.9994 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.4224 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5284 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0204 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5523 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0238 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2972 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.9245 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.8910 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 41.7633 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2567 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.1526 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -8.5349 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Enbridge Just Raised Its Dividend for the 32nd Year in a Row. Here's What $10,000 Invested Will Pay You in 2027.
- Summary: Enbridge Just Raised Its Dividend for the 32nd Year in a Row. Here's What $10,000 Invested Will Pay You in 2027.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxPOFZLMUhoeTNKR0RJTXhZM3Y1Y0l4ZnVrT2U1RG8zQkRCMVd4RWVtbVBUb3BPRl8tQmVuUEtDU2Ftd29QSllGeVl4aGFLckZmOWEzdVhxT2kxcFVXMXg0QktUZ1VHRGlZY1Q4ak9GN3VKVG9wZGRnalRRTkFpN1dscjRZaGRsQmdkMHRlZVYwVXozNXJKMlpUb1pKMXBOV282U0VVX1VBejg0Ql80ckh4dFYyY0s3eVpOZFhOOUs5b1pZU1FDYlZnUHFYRjZlLUYwQUk1Z0oxQmJ1SGMzclI3cmtIb1Y?oc=5>

### Enbridge Note Exchange Wins Westcoast Noteholder Approval | ENB SEC Filing - Form CB/A
- Summary: Enbridge’s note exchange plan received approval from Westcoast noteholders, enabling the company to restructure debt and potentially improve financial flexibility.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNS2ZiTHZoczNGXzJzU01zTWloV2NlaHA0UkVfZlVNczV2QkpWVWVHRjA1U1JwWm9aeld3QVYyMHZVTmRGWmFqWkpwbWtmZUQyN0J2UW0xekRfd3Vva1d6blctb21WV2ZWcmotcF9Ma0E0Tzlxb3lzSlc1Q2hzVFV4NDlFNTBnQnhBckRxejdCTkRlQTg?oc=5>

### Enbridge: Accretive Crude Acquisitions Support 6% Yield And Upside In 2027 (NYSE:ENB)
- Summary: Enbridge plans accretive crude acquisitions to boost 6% yield and upside by 2027.
- Date: 2026-12-16 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQbkRzeFYxWnZJcF9EM1ZxSVhqNFVWcDdWNVVaYVAwTTZhUWt3TURZME8wQ1ZSaFFNMDVNVl92WEZCMk54emthSU1NakQ2RmRVRGlkWW9jRzNFNFJyOGtBTEYtMU1VZnZfSUdJa3dQSF9vbXhBbDZER2MwUEFybnNkVXB6Z1BlV015X3RZclJNSUlnYmYxclNVZmZ6cDMxbllIVnNrbkRDVmJGVzFNeld5NHpXUldEQlkxME03WDRB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **21.89** | **2.38** | **12.92** | **44.00** | **103,049,887,744.00 USD** | **3.85** |
| TRP.TO | 25.08 | 3.79 | 16.83 | 8.80 | 96,925,990,912.00 CAD | 30.16 |
| KMI | 19.04 | 2.24 | 13.61 | 9.30 | 70,819,069,952.00 USD | 23.78 |
| EPD | 11.84 | 2.57 | 10.62 | 49.30 | 78,155,366,400.00 USD | 20.15 |

Peers fetched as_of: 2026-12-17; ENB reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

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
- Filing date: 2026-11-06
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/895728/000119312526450714/enb-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi5AFBVV95cUxPOFZLMUhoeTNKR0RJTXhZM3Y1Y0l4ZnVrT2U1RG8zQkRCMVd4RWVtbVBUb3BPRl8tQmVuUEtDU2Ftd29QSllGeVl4aGFLckZmOWEzdVhxT2kxcFVXMXg0QktUZ1VHRGlZY1Q4ak9GN3VKVG9wZGRnalRRTkFpN1dscjRZaGRsQmdkMHRlZVYwVXozNXJKMlpUb1pKMXBOV282U0VVX1VBejg0Ql80ckh4dFYyY0s3eVpOZFhOOUs5b1pZU1FDYlZnUHFYRjZlLUYwQUk1Z0oxQmJ1SGMzclI3cmtIb1Y?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNS2ZiTHZoczNGXzJzU01zTWloV2NlaHA0UkVfZlVNczV2QkpWVWVHRjA1U1JwWm9aeld3QVYyMHZVTmRGWmFqWkpwbWtmZUQyN0J2UW0xekRfd3Vva1d6blctb21WV2ZWcmotcF9Ma0E0Tzlxb3lzSlc1Q2hzVFV4NDlFNTBnQnhBckRxejdCTkRlQTg?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQbkRzeFYxWnZJcF9EM1ZxSVhqNFVWcDdWNVVaYVAwTTZhUWt3TURZME8wQ1ZSaFFNMDVNVl92WEZCMk54emthSU1NakQ2RmRVRGlkWW9jRzNFNFJyOGtBTEYtMU1VZnZfSUdJa3dQSF9vbXhBbDZER2MwUEFybnNkVXB6Z1BlV015X3RZclJNSUlnYmYxclNVZmZ6cDMxbllIVnNrbkRDVmJGVzFNeld5NHpXUldEQlkxME03WDRB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
