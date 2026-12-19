# ENB Intelligence Report

- ticker: **ENB**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/ENB/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ENB/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:59:16.524877+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/ENB** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 6 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 47.4900 |
| Return 1D (%) | 2.8145 |
| Return 1W (%) | 1.6917 |
| Return 1M (%) | 1.5177 |
| Return YTD (%) | 4.7831 |
| Return 1Y (%) | 7.2267 |
| Annualized volatility (%) | 18.6816 |
| Beta vs SPY | -0.0063 |
| Max drawdown (%) | -19.8462 |
| Sharpe (rf=0) | 0.4681 |
| Downside deviation (rf=0, %) | 12.9924 |
| Sortino (rf=0) | 0.6731 |
| Historical VaR 95% (1D, %) | 1.8065 |
| Historical ES 95% (1D, %) | 2.5284 |
| Correlation vs SPY | -0.0053 |
| Tracking error vs SPY (%) | 24.5614 |
| P/E (trailing) | 22.30 |
| P/B | 2.45 |
| EV/EBITDA | 13.09 |
| Revenue growth (%) | 44.00 |
| Forward P/E (estimate) | 21.51 |
| Gross margin (%) | 30.20 |
| Operating margin (%) | 12.82 |
| Return on equity (%) | 9.85 |
| Free cash flow yield (%) | N/A |
| MA50 | 47.2383 |
| Close vs MA50 (%) | 0.5328 |
| MA200 | 50.4789 |
| Close vs MA200 (%) | -5.9211 |
| RSI (14, Wilder) | 52.2716 |
| MACD (12,26) | -0.1800 |
| MACD signal (9) | -0.0261 |
| MACD histogram | -0.1539 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ENB': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 47.4900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.8145 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.6917 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.5177 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 4.7831 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 7.2267 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 18.6816 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 12.9924 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6731 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8065 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.5284 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0053 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.5614 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.0063 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.8462 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4681 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.5135 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 30.1950 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 12.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.8490 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.2958 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 52.2716 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1539 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.5328 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.9211 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Enbridge Just Raised Its Dividend for the 32nd Year in a Row. Here's What $10,000 Invested Will Pay You in 2027.
- Summary: Enbridge Just Raised Its Dividend for the 32nd Year in a Row. Here's What $10,000 Invested Will Pay You in 2027.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxPOFZLMUhoeTNKR0RJTXhZM3Y1Y0l4ZnVrT2U1RG8zQkRCMVd4RWVtbVBUb3BPRl8tQmVuUEtDU2Ftd29QSllGeVl4aGFLckZmOWEzdVhxT2kxcFVXMXg0QktUZ1VHRGlZY1Q4ak9GN3VKVG9wZGRnalRRTkFpN1dscjRZaGRsQmdkMHRlZVYwVXozNXJKMlpUb1pKMXBOV282U0VVX1VBejg0Ql80ckh4dFYyY0s3eVpOZFhOOUs5b1pZU1FDYlZnUHFYRjZlLUYwQUk1Z0oxQmJ1SGMzclI3cmtIb1Y?oc=5>

### Enbridge: Accretive Crude Acquisitions Support 6% Yield And Upside In 2027 (NYSE:ENB)
- Summary: Enbridge plans accretive crude acquisitions to boost 6% yield and upside by 2027.
- Date: 2026-12-16 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxQbkRzeFYxWnZJcF9EM1ZxSVhqNFVWcDdWNVVaYVAwTTZhUWt3TURZME8wQ1ZSaFFNMDVNVl92WEZCMk54emthSU1NakQ2RmRVRGlkWW9jRzNFNFJyOGtBTEYtMU1VZnZfSUdJa3dQSF9vbXhBbDZER2MwUEFybnNkVXB6Z1BlV015X3RZclJNSUlnYmYxclNVZmZ6cDMxbllIVnNrbkRDVmJGVzFNeld5NHpXUldEQlkxME03WDRB?oc=5>

### Enbridge Note Exchange Wins Westcoast Noteholder Approval | ENB SEC Filing - Form CB/A
- Summary: Enbridge’s note exchange plan received approval from Westcoast noteholders, enabling the company to restructure debt and potentially improve financial flexibility.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNS2ZiTHZoczNGXzJzU01zTWloV2NlaHA0UkVfZlVNczV2QkpWVWVHRjA1U1JwWm9aeld3QVYyMHZVTmRGWmFqWkpwbWtmZUQyN0J2UW0xekRfd3Vva1d6blctb21WV2ZWcmotcF9Ma0E0Tzlxb3lzSlc1Q2hzVFV4NDlFNTBnQnhBckRxejdCTkRlQTg?oc=5>

### Enbridge (ENB) Gains As Market Dips: What You Should Know
- Summary: Enbridge shares rise as broader market falls, indicating a positive short‑term reaction to market conditions.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gFBVV95cUxQMnhaNE5zUnkwdG9wUEdrNjRLdWliMjI3X1VfRVh0T0ExMWhqNmI5clBlU0s2a01VWHZ5TW93cnI0X3B6anZLOWZjTFVSUkhpUUVscUdodFdnVUZrWGZHR3h4QzJYSzVpM0NzQmg0WUlrXzdXWWR6QmNLSUt5S1JsR2ZEZm5Yb0FFT01KZmktOWV3SVU2OVl5UmpWN1pqX1RMWmJWMFVWb20wcVUtMWtUbGJnMXN3aGZLR1U5Z1c3LVlkYU1xSnl3UXd4dlNLTDUwZVE?oc=5>

## RISKS

### How Tanker Attacks Will Impact Enbridge (TSX:ENB) Stock Investors
- Summary: Tanker attacks threaten Enbridge operations, potentially harming investor confidence and stock value.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxONGwtc3hUSWhsVHRISHVmTkg3djh6NUV3X1Ryc3czX0x6YUZpS1JmVGdxVnVMNkI2Wl9zdDB5ellBS18zZlcyYXRyUThqbWxaWFgxQkNfQzk0dEdBMHFvYUo1WWZENEhhTTNCZnZiZHpSU2V3d2JXMV9iUmFLZTlvYk4zNnVVYWFaWkZnMFd2TXlYN0laOE9ubENPQ0diSWtQYjNFMjQzNUttME1vd0ZTbUt1dGZ4NGtoQTBST2Yyc25XTG5Fak1N0gHMAUFVX3lxTFBOanQ0Z0FieTBrZ0dscG0wWjNURktTWVhjazVqTndOLS1CQ3cxaS1WeldCbjA1YjhBWjFjRUwyOVR4X250TnYwUmZCVERrUmFZa2QxYVVndnM0d2dWdGU5TnJZQWdEMkpfVUN6UnZ1QVQyMHhndTV5ZXkxRnJxUTMzdHN3WGVfeWYtWXpJZ0JZZHlpQWk0eFIyWEVmd3h2QXYyMWJQa0ZuQXlzTHJRQ0pSZUlSQW5tYU5mbDdtMFlOTmJVRDFLMGRZYVhDdw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ENB** | **22.30** | **2.45** | **13.09** | **44.00** | **105,950,199,808.00 USD** | **7.23** |
| TRP.TO | 25.90 | 3.91 | 17.14 | 8.80 | 100,092,968,960.00 CAD | 34.31 |
| KMI | 19.60 | 2.29 | 13.82 | 9.30 | 72,467,578,880.00 USD | 28.16 |
| EPD | 12.09 | 2.63 | 10.77 | 49.30 | 79,772,819,456.00 USD | 22.75 |

Peers fetched as_of: 2026-12-18; ENB reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-06
- Next expected earnings: 2027-02-12 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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
- https://news.google.com/rss/articles/CBMivgFBVV95cUxQbkRzeFYxWnZJcF9EM1ZxSVhqNFVWcDdWNVVaYVAwTTZhUWt3TURZME8wQ1ZSaFFNMDVNVl92WEZCMk54emthSU1NakQ2RmRVRGlkWW9jRzNFNFJyOGtBTEYtMU1VZnZfSUdJa3dQSF9vbXhBbDZER2MwUEFybnNkVXB6Z1BlV015X3RZclJNSUlnYmYxclNVZmZ6cDMxbllIVnNrbkRDVmJGVzFNeld5NHpXUldEQlkxME03WDRB?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNS2ZiTHZoczNGXzJzU01zTWloV2NlaHA0UkVfZlVNczV2QkpWVWVHRjA1U1JwWm9aeld3QVYyMHZVTmRGWmFqWkpwbWtmZUQyN0J2UW0xekRfd3Vva1d6blctb21WV2ZWcmotcF9Ma0E0Tzlxb3lzSlc1Q2hzVFV4NDlFNTBnQnhBckRxejdCTkRlQTg?oc=5
- https://news.google.com/rss/articles/CBMi0gFBVV95cUxQMnhaNE5zUnkwdG9wUEdrNjRLdWliMjI3X1VfRVh0T0ExMWhqNmI5clBlU0s2a01VWHZ5TW93cnI0X3B6anZLOWZjTFVSUkhpUUVscUdodFdnVUZrWGZHR3h4QzJYSzVpM0NzQmg0WUlrXzdXWWR6QmNLSUt5S1JsR2ZEZm5Yb0FFT01KZmktOWV3SVU2OVl5UmpWN1pqX1RMWmJWMFVWb20wcVUtMWtUbGJnMXN3aGZLR1U5Z1c3LVlkYU1xSnl3UXd4dlNLTDUwZVE?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxONGwtc3hUSWhsVHRISHVmTkg3djh6NUV3X1Ryc3czX0x6YUZpS1JmVGdxVnVMNkI2Wl9zdDB5ellBS18zZlcyYXRyUThqbWxaWFgxQkNfQzk0dEdBMHFvYUo1WWZENEhhTTNCZnZiZHpSU2V3d2JXMV9iUmFLZTlvYk4zNnVVYWFaWkZnMFd2TXlYN0laOE9ubENPQ0diSWtQYjNFMjQzNUttME1vd0ZTbUt1dGZ4NGtoQTBST2Yyc25XTG5Fak1N0gHMAUFVX3lxTFBOanQ0Z0FieTBrZ0dscG0wWjNURktTWVhjazVqTndOLS1CQ3cxaS1WeldCbjA1YjhBWjFjRUwyOVR4X250TnYwUmZCVERrUmFZa2QxYVVndnM0d2dWdGU5TnJZQWdEMkpfVUN6UnZ1QVQyMHhndTV5ZXkxRnJxUTMzdHN3WGVfeWYtWXpJZ0JZZHlpQWk0eFIyWEVmd3h2QXYyMWJQa0ZuQXlzTHJRQ0pSZUlSQW5tYU5mbDdtMFlOTmJVRDFLMGRZYVhDdw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
