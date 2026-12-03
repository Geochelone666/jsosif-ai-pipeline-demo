# J Intelligence Report

- ticker: **J**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/J/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/J/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:57:32.312646+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 2, 'ai': 4, 'unknown': 0})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/J** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 5 named publishers; 0 exact duplicates; 6 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 151.9100 |
| Return 1D (%) | 1.1722 |
| Return 1W (%) | 4.4127 |
| Return 1M (%) | -5.1985 |
| Return YTD (%) | 15.6263 |
| Return 1Y (%) | 13.4340 |
| Annualized volatility (%) | 32.9004 |
| Beta vs SPY | 0.7932 |
| Max drawdown (%) | -28.8516 |
| Sharpe (rf=0) | 0.5494 |
| Downside deviation (rf=0, %) | 23.3901 |
| Sortino (rf=0) | 0.7729 |
| Historical VaR 95% (1D, %) | 3.0531 |
| Historical ES 95% (1D, %) | 4.9389 |
| Correlation vs SPY | 0.3620 |
| Tracking error vs SPY (%) | 30.8258 |
| P/E (trailing) | 43.55 |
| P/B | 5.37 |
| EV/EBITDA | 13.83 |
| Revenue growth (%) | 49.40 |
| Forward P/E (estimate) | 16.36 |
| Gross margin (%) | 20.84 |
| Operating margin (%) | 7.96 |
| Return on equity (%) | 8.75 |
| Free cash flow yield (%) | 4.18 |
| MA50 | 147.2072 |
| Close vs MA50 (%) | 3.1947 |
| MA200 | 135.1132 |
| Close vs MA200 (%) | 12.4316 |
| RSI (14, Wilder) | 50.9639 |
| MACD (12,26) | -0.0380 |
| MACD signal (9) | 1.1616 |
| MACD histogram | -1.1996 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'J': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 151.9100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1722 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.4127 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.1985 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.6263 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.4340 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 32.9004 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 23.3901 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7729 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0531 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9389 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3620 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 30.8258 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7932 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8516 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.5494 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.3599 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 20.8420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 7.9570 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.7460 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.1834 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 43.5537 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.9639 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.1996 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.1947 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 12.4316 -> Clearly above the moving-average trend level.

## TAILWINDS

### Jacobs Wins Eight-Year Wastewater Upgrade Agreement in Denmark
- Summary: Jacobs Wins Eight-Year Wastewater Upgrade Agreement in Denmark
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQN0tTUWZ6WVUzdXdTRkl3T2lmeHUtOFF6dExCLVR4b3JPTUEwZzZYdzA1RnlpNzhnZjYzYk9kWWFkWkFjZ0xTbGZDN2xoeWFaNEM0VkZ5eXBKMkJjcHk2R3dkcWtqdk02bzhJQmZoRDVUTmFHUEtldmFESkExWVhIYS1KNDM4Y196T2F4YUxYcXdiSWhIRHpqZ1BDWElWVkFIRTFEX2E4MHJzenZrZWdERmtUWUcyQlQ2Qnc?oc=5>

### Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Summary: Jacobs selected for advanced wastewater treatment upgrade in Denmark
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOSEl1a1p5NXVPVUlub3JfdThlaDFKN1hpTFM5MnpQMlR4T1pxb3hiQ0tiZ1dYQ0tya0xsanBkUlFmTDBiVENKdHVQc201dzlCWFVLZFhHMDFQSERqczNCWnBKWTdSZXJ4MVMtV1E3SWxjXy11cEM3Mm9fZEtHM3oyZmxBeUt5OWFXdFVXTnNGZHlJRk1QMEEzVWhTQlN6NTl4b1dfZlJOX3VpZzZMYWlpVQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### J: Jacobs Solutions Inc. filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: Jacobs Solutions filed an 8-K detailing leadership changes and financial statements.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPbzRwdFg2SzdaNWx2OU1VZTdLR2NkYVFzRDRqT2RuT1FtY0R5dlhhanh6X0g5NzRUaDBTenpTd3FCeUd3UkdDdFB1YkZ0VDBKdnRhb1N5MDZqZWNIeS1pR1FpSlBlVE1BUmRFNjluV21IVE9GempscHVfN3NsWldPcWV0dUtnSnpySDB1OENCc2RGMFJremdDWDJFZ0k4aldMV21FTUdhUlVNVDNmTk1V?oc=5>

### Wrapped Jacobs Solutions Tokenized Stock (xStock): Funding, Investors, Team and Key Events
- Summary: Jacobs Solutions launched tokenized stock, offering new investment avenues and highlighting key team members.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOZ2Rfcmx3cS1DVFdWU2ZqeEtIS0Ewa1J3ZTBHQzdaVk1lb3FfMkFId0pHMWFoQzJPSzNuWXRhRDFoMDJzSmJxRUtaT1dqMndpZG42OThpRWNFbjdJZG41cEY0VnpQS2t6eUZvanVCcmM2QWNka25XNUk4bjI5b0JtUQ?oc=5>

### Did New COO Appointment Just Shift Jacobs Solutions (J) Investment Narrative?
- Summary: Jacobs Solutions appoints new COO, potentially altering investment outlook.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVHpSZllWWTFmZFdIUDg2aGtackpKWmo0bFZkNV93Zjl4VkpOTTVjNV9iemVTb214NDQ1aGJrREFjWjhBNEVWQkZjSUxjR0N0QXRMdEJCbm5DRWdqU0lmZ3lwWXQ5aXFIdXdYRjgxS3pXeG1Sd2dMVlpfY09waC0wSWN3TzJnQmNib1NLUlNkd3lBNXpwYTdqQUtsNA?oc=5>

### Jacobs Solutions (NYSE:J) Stock Forecast & Analyst Predictions
- Summary: Analysts provide stock forecasts for Jacobs Solutions.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **J** | **43.55** | **5.37** | **13.83** | **49.40** | **17,908,275,200.00 USD** | **13.43** |
| ACM | 29.46 | 4.69 | 13.65 | -7.10 | 10,777,537,536.00 USD | -16.53 |
| FLR | N/A | 2.62 | 11.54 | 10.50 | 6,674,554,368.00 USD | 18.41 |
| KBR | 10.66 | 2.62 | 10.02 | 5.00 | 4,624,416,256.00 USD | -16.11 |

Peers fetched as_of: 2026-12-02; J reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-23
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-23
- Revenue (latest available single quarter): 4,142,644,000.00 USD; period 2018-06-30/2018-09-28; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 136,553,000.00 USD; period 2026-03-28/2026-06-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/52988/000162828026075495/jec-20261002.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiugFBVV95cUxQN0tTUWZ6WVUzdXdTRkl3T2lmeHUtOFF6dExCLVR4b3JPTUEwZzZYdzA1RnlpNzhnZjYzYk9kWWFkWkFjZ0xTbGZDN2xoeWFaNEM0VkZ5eXBKMkJjcHk2R3dkcWtqdk02bzhJQmZoRDVUTmFHUEtldmFESkExWVhIYS1KNDM4Y196T2F4YUxYcXdiSWhIRHpqZ1BDWElWVkFIRTFEX2E4MHJzenZrZWdERmtUWUcyQlQ2Qnc?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOSEl1a1p5NXVPVUlub3JfdThlaDFKN1hpTFM5MnpQMlR4T1pxb3hiQ0tiZ1dYQ0tya0xsanBkUlFmTDBiVENKdHVQc201dzlCWFVLZFhHMDFQSERqczNCWnBKWTdSZXJ4MVMtV1E3SWxjXy11cEM3Mm9fZEtHM3oyZmxBeUt5OWFXdFVXTnNGZHlJRk1QMEEzVWhTQlN6NTl4b1dfZlJOX3VpZzZMYWlpVQ?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPbzRwdFg2SzdaNWx2OU1VZTdLR2NkYVFzRDRqT2RuT1FtY0R5dlhhanh6X0g5NzRUaDBTenpTd3FCeUd3UkdDdFB1YkZ0VDBKdnRhb1N5MDZqZWNIeS1pR1FpSlBlVE1BUmRFNjluV21IVE9GempscHVfN3NsWldPcWV0dUtnSnpySDB1OENCc2RGMFJremdDWDJFZ0k4aldMV21FTUdhUlVNVDNmTk1V?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOZ2Rfcmx3cS1DVFdWU2ZqeEtIS0Ewa1J3ZTBHQzdaVk1lb3FfMkFId0pHMWFoQzJPSzNuWXRhRDFoMDJzSmJxRUtaT1dqMndpZG42OThpRWNFbjdJZG41cEY0VnpQS2t6eUZvanVCcmM2QWNka25XNUk4bjI5b0JtUQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVHpSZllWWTFmZFdIUDg2aGtackpKWmo0bFZkNV93Zjl4VkpOTTVjNV9iemVTb214NDQ1aGJrREFjWjhBNEVWQkZjSUxjR0N0QXRMdEJCbm5DRWdqU0lmZ3lwWXQ5aXFIdXdYRjgxS3pXeG1Sd2dMVlpfY09waC0wSWN3TzJnQmNib1NLUlNkd3lBNXpwYTdqQUtsNA?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOMV83SkRuTDR6MWxud1dTSUcwUzZvUVo0LVN5RW5uYjZvR1dyUUpVc0tleVVUQjNmZFl3XzlkaFdvTlRxaEJOSjd1azVySGh5UXpyX0xPRlFYRkdrQmRaU0NsdkV2UTYzNDJ6S3MzdnpfVFVqMjlVcS02NUNfU0NJZFpUTjFlVFNIenc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
