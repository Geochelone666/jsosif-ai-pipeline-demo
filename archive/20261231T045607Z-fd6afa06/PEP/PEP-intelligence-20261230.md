# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:10:48.164109+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 16, 'rule': 4, 'ai': 4, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 16 unique headlines; 8 named publishers; 1 exact duplicates; 16 HTTPS source links; largest publisher share 31.25%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 138.7800 |
| Return 1D (%) | -2.1643 |
| Return 1W (%) | -0.6586 |
| Return 1M (%) | -1.3517 |
| Return YTD (%) | 0.7092 |
| Return 1Y (%) | 0.2622 |
| Annualized volatility (%) | 22.4269 |
| Beta vs SPY | -0.1128 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | 0.1231 |
| Downside deviation (rf=0, %) | 15.0489 |
| Sortino (rf=0) | 0.1834 |
| Historical VaR 95% (1D, %) | 2.1996 |
| Historical ES 95% (1D, %) | 2.6966 |
| Correlation vs SPY | -0.0799 |
| Tracking error vs SPY (%) | 28.4975 |
| P/E (trailing) | 17.46 |
| P/B | 8.49 |
| EV/EBITDA | 12.00 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 16.23 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.78 |
| MA50 | 138.4134 |
| Close vs MA50 (%) | 0.2648 |
| MA200 | 139.2549 |
| Close vs MA200 (%) | -0.3410 |
| RSI (14, Wilder) | 50.2252 |
| MACD (12,26) | 0.6314 |
| MACD signal (9) | 0.3292 |
| MACD histogram | 0.3021 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 138.7800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.1643 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.6586 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.3517 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.7092 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 0.2622 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.4269 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 15.0489 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1834 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.1996 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6966 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.0799 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.4975 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1128 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1231 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 16.2257 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.7823 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.4566 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 50.2252 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3021 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.2648 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.3410 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Summary: PepsiCo Downgraded, Coca-Cola Price Target Raised As Freedom Broker Plays Down Weight-Loss Drug Fears
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5>

### PepsiCo Stock Has Little Room to Run -- Wall Street Slaps It With a Downgrade
- Summary: PepsiCo Stock Has Little Room to Run -- Wall Street Slaps It With a Downgrade
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxPS05JV2M0cHA0SUhoR1lZQURjM21KRzhJYVBIT1hmUmpEeGRGU2JpRGxUZlRqSWhrZGhKR1lEbGRqNG1CaVpDWm9tVEVEeEZ5RmhKZFh5cWFzbVhPOURVTDVfcUY3QkUzYVdUSWk5NXl6ckRoWWlCNFcxMERsZXV5Z2xpaWE2VlRMV2ZxdmlweVo3Q2huNW4wX0N2bGRBSVBVMk5HX0xWeXB1UFpROS12c0NRRVRrd3lCT3dIMFNvaDhiRlhvejVsVW0wbEE5cGc?oc=5>

### PepsiCo Stock Gets a Downgrade amid ‘Expanding Adoption of GLP-1 Medications’
- Summary: PepsiCo Stock Gets a Downgrade amid ‘Expanding Adoption of GLP-1 Medications’
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNU3JwMF9jcndvMGxqMnl1UkJHaENXTnVNdGdCNmY3VEFYMGpOVVFIb0U3d2NseEZialczS1h1VGZzdTN4Nmt5VzFqaEJCOGNkNk1WdF80SmpKdFlldm42ZTE5NC1PMDJRRC0xVFNBYjYwRVVSQjhYSm9Wd2l2VDVrNXgxbHpUMTRfVkgwd1NmUXJnTkJsNFVUSVZzSDdmNUVOcm9DM3R3?oc=5>

## CATALYSTS

### PepsiCo Has Raised Its Dividend for 54 Straight Years but Its Financial Cushion Is Getting Thinner
- Summary: PepsiCo Has Raised Its Dividend for 54 Straight Years but Its Financial Cushion Is Getting Thinner
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwJBVV95cUxQTUtQbzJWbnpyNDJfSTQ4dEFBZDh0ZUNNaDUxc0oxLWNRYjUyMkN5bHU3eXNOV0Z3cHR3WWR4dXdDTy1lSkJoSTdDc1hWdlJLRG1iUGdQNmY1NG5QZ0p4TVZud29Kb3VJZUh3VTRJVnFPcnlJN0tBZG9uOUFRdUJrVEx1aVQxajJKbjNJY01YQXkxWlN6VE5TWjZjR1d1ZlUyQjJka1ZpRUp4SE84cEtiRHZVZjV0V2EwanYwN0htazNYSmVadnczM05DcUUxZTMySE9Temw4UjZHWmhLYlRIdVEtaGhyaUNmRnBsXzY5S0hhQ2ZfckVZNDZzMmFfX0ozM2FXZHNxVzlwSktLLWs4?oc=5>

### Should You Buy PepsiCo Stock At A Discount?
- Summary: Guidance on buying PepsiCo shares at a discount.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5>

### Does Elliott Pressure Change The Bull Case For PepsiCo Stock (PEP)?
- Summary: Elliott’s commentary on PepsiCo’s valuation and future prospects.
- Date: 2026-12-29 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQbzRabzhQbC1iMEZmdTcyLTVsOVdtOVZPejJ4U2tPc2FJbko0MW0xYXVVRFJWNDBldUNreXRuRTJyRmczR3F0R1BPUW5LZFMxV28xcU9KZFNPZFQya1VsLW5SQ1UwUGdoSldYMVAyb0s0andCWUQ2aUd3TFpZMjRZRVhQMjFXalFGc0hGR05qbV9hMHM5di1KUzlYVE4wNm8?oc=5>

### PepsiCo vs. Coca-Cola: Which Giant Has the Competitive Edge?
- Summary: Comparative review of PepsiCo and Coca-Cola’s market positions.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOblRYU3dncTRoU1o0MkhjZDdlT0IzWlBSUDlxdzZ2MC1icXBNUEpGcEt5YjhOZUhrNkJMVWRidm1RY0ZGcjgzOVVrSnJPaW84eWhYQUNLdHd1MFRmbmNENy1uTkxmem90RGpCaFR2eWVkQUZ3Y1hfdXRkRFV5RW9lcHJoWUI2cXpTMUY1RldSRW5UbDAwbUE?oc=5>

### Better Dividend Stock for Retirees: PepsiCo vs. Constellation Brands
- Summary: Dividend comparison between PepsiCo and Constellation Brands for retirees.
- Date: 2026-12-26 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQMllPZjBFbEc4dHFOQlozVHk2bjJGSGNSS0U4SW9ramR0bzRqTk9kYWFrd096YXI3YTFzb3dlR0NnMW9VbGFVMEUzSWJSSU0za0RNbDNTTWJuTWxzaTlsSHIyZU91MzZoVUFMdnFmbjhZUW1jRnM2emF4b2g1RktmWG1sNjYyOExDc1NpeGJDU0RJUTZoVWVJSE5TUF9DQkRSS3dHZHpB?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.46** | **8.49** | **12.00** | **5.60** | **189,121,216,512.00 USD** | **0.26** |
| KO | 27.60 | 10.83 | 24.82 | 7.40 | 404,852,015,104.00 USD | 37.68 |
| MNST | 39.94 | 8.74 | 27.66 | 16.70 | 85,993,496,576.00 USD | 13.50 |
| KDP | 29.81 | 1.77 | 15.81 | 70.60 | 47,239,778,304.00 USD | 21.29 |

Peers fetched as_of: 2026-12-30; PEP reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-08
- Revenue (latest available single quarter): 25,274,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,048,000,000.00 USD; period 2026-06-14/2026-09-05; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/77476/000007747626000048/pep-20260905.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMioAFBVV95cUxOaVR5azNXbEJIZWI3cmRKRENaUTZGRFl2WktBZTFGVFAxVU5hcXRkWk52YllqYnN4Tkk2RXowb1ZGTUhVU0pmclZmdVBINlZ2NmM2Q2JZWW5RMGd5cTdsMzBZeTkzcGR3V2lPam04SVFUOXI5WHExTndwOVo0LUFGU2Qtemc1cXdETnQxNkpKWGdjdEZFRm44QlFYTjU1Rkd1?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxPS05JV2M0cHA0SUhoR1lZQURjM21KRzhJYVBIT1hmUmpEeGRGU2JpRGxUZlRqSWhrZGhKR1lEbGRqNG1CaVpDWm9tVEVEeEZ5RmhKZFh5cWFzbVhPOURVTDVfcUY3QkUzYVdUSWk5NXl6ckRoWWlCNFcxMERsZXV5Z2xpaWE2VlRMV2ZxdmlweVo3Q2huNW4wX0N2bGRBSVBVMk5HX0xWeXB1UFpROS12c0NRRVRrd3lCT3dIMFNvaDhiRlhvejVsVW0wbEE5cGc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNU3JwMF9jcndvMGxqMnl1UkJHaENXTnVNdGdCNmY3VEFYMGpOVVFIb0U3d2NseEZialczS1h1VGZzdTN4Nmt5VzFqaEJCOGNkNk1WdF80SmpKdFlldm42ZTE5NC1PMDJRRC0xVFNBYjYwRVVSQjhYSm9Wd2l2VDVrNXgxbHpUMTRfVkgwd1NmUXJnTkJsNFVUSVZzSDdmNUVOcm9DM3R3?oc=5
- https://news.google.com/rss/articles/CBMijwJBVV95cUxQTUtQbzJWbnpyNDJfSTQ4dEFBZDh0ZUNNaDUxc0oxLWNRYjUyMkN5bHU3eXNOV0Z3cHR3WWR4dXdDTy1lSkJoSTdDc1hWdlJLRG1iUGdQNmY1NG5QZ0p4TVZud29Kb3VJZUh3VTRJVnFPcnlJN0tBZG9uOUFRdUJrVEx1aVQxajJKbjNJY01YQXkxWlN6VE5TWjZjR1d1ZlUyQjJka1ZpRUp4SE84cEtiRHZVZjV0V2EwanYwN0htazNYSmVadnczM05DcUUxZTMySE9Temw4UjZHWmhLYlRIdVEtaGhyaUNmRnBsXzY5S0hhQ2ZfckVZNDZzMmFfX0ozM2FXZHNxVzlwSktLLWs4?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOVXNmUV9tbi11UHprQjlNY18yc2g0aGdONTFDd0piTFZyRHk5dW5tTFZSenBRYVlfUGJvc0YwV25xeGdydnFWUFl6SkRRZEowYnRUMEdnM2RELWJUb3Zoc3hWQ1ZSOVFJTkJLSTBfb01Ld0ticXZvQmY1TDFfa3ViOW9HR0plVHpyNzRtaVpLTFpVX1JQT2ZnZG00aEZqeUtndEVUVw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQbzRabzhQbC1iMEZmdTcyLTVsOVdtOVZPejJ4U2tPc2FJbko0MW0xYXVVRFJWNDBldUNreXRuRTJyRmczR3F0R1BPUW5LZFMxV28xcU9KZFNPZFQya1VsLW5SQ1UwUGdoSldYMVAyb0s0andCWUQ2aUd3TFpZMjRZRVhQMjFXalFGc0hGR05qbV9hMHM5di1KUzlYVE4wNm8?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOblRYU3dncTRoU1o0MkhjZDdlT0IzWlBSUDlxdzZ2MC1icXBNUEpGcEt5YjhOZUhrNkJMVWRidm1RY0ZGcjgzOVVrSnJPaW84eWhYQUNLdHd1MFRmbmNENy1uTkxmem90RGpCaFR2eWVkQUZ3Y1hfdXRkRFV5RW9lcHJoWUI2cXpTMUY1RldSRW5UbDAwbUE?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQMllPZjBFbEc4dHFOQlozVHk2bjJGSGNSS0U4SW9ramR0bzRqTk9kYWFrd096YXI3YTFzb3dlR0NnMW9VbGFVMEUzSWJSSU0za0RNbDNTTWJuTWxzaTlsSHIyZU91MzZoVUFMdnFmbjhZUW1jRnM2emF4b2g1RktmWG1sNjYyOExDc1NpeGJDU0RJUTZoVWVJSE5TUF9DQkRSS3dHZHpB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
