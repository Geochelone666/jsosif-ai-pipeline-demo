# PEP Intelligence Report

- ticker: **PEP**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/PEP/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/PEP/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:52:21.667475+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 2, 'ai': 4, 'unknown': 0, 'irrelevant': 17})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/PEP** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 13 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-12-09

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 136.1000 |
| Return 1D (%) | -0.9173 |
| Return 1W (%) | -0.2638 |
| Return 1M (%) | -6.0580 |
| Return YTD (%) | -1.2356 |
| Return 1Y (%) | -5.7347 |
| Annualized volatility (%) | 22.1608 |
| Beta vs SPY | -0.1528 |
| Max drawdown (%) | -25.2176 |
| Sharpe (rf=0) | -0.1575 |
| Downside deviation (rf=0, %) | 15.0006 |
| Sortino (rf=0) | -0.2327 |
| Historical VaR 95% (1D, %) | 2.2237 |
| Historical ES 95% (1D, %) | 2.7033 |
| Correlation vs SPY | -0.1068 |
| Tracking error vs SPY (%) | 28.3632 |
| P/E (trailing) | 17.47 |
| P/B | 8.33 |
| EV/EBITDA | 11.81 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 15.85 |
| Gross margin (%) | 54.33 |
| Operating margin (%) | 16.05 |
| Return on equity (%) | 52.19 |
| Free cash flow yield (%) | 4.88 |
| MA50 | 136.1534 |
| Close vs MA50 (%) | -0.0392 |
| MA200 | 139.9529 |
| Close vs MA200 (%) | -2.7530 |
| RSI (14, Wilder) | 45.8891 |
| MACD (12,26) | -0.3974 |
| MACD signal (9) | 0.1222 |
| MACD histogram | -0.5197 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'PEP': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 136.1000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9173 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.2638 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.0580 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.2356 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.7347 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1608 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 15.0006 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.2327 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.2237 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.7033 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1068 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 28.3632 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1528 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -25.2176 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1575 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.8511 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3270 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.0460 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 52.1870 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8764 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.4711 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.8891 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.5197 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.0392 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.7530 -> Slightly below the moving-average trend level.

## TAILWINDS

### PepsiCo (PEP) Shares Jump 4% on Report Its Board Is Weighing a CEO Replacement
- Summary: PepsiCo (PEP) Shares Jump 4% on Report Its Board Is Weighing a CEO Replacement
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPb0NyQW9UWEIzMVBZVzFsb1hUd0lrWjZGeEgtel96MWpWQllDWHk3R0ZVRTJ0alRyRFZVZUYzNHRLUG9VUmxoQmRjaDFEVG9ob29BU3VmNWtVekNKRkI5dWI5WThhX2JGRzMxZnJMX0tVYlB0cDljRl9rQW5tbF9pVnJUOGpEaV9fVnZMd18xcDFqLU1PSGxtbGJsQkF5MVdpeWxJZHFfb0xuS2o5MXQ4SUszc2Y?oc=5>

### PepsiCo Stock Looks Undervalued: Is It a Smart Buy or Risky Bet?
- Summary: Analysts discuss whether PepsiCo’s current valuation represents a buying opportunity or a potential risk, highlighting market sentiment and valuation metrics.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNekR3cUI5SEx4emFkUC02ZkxfdGc3VUdvZVBOTHhiaU1fb1Z5aThEQXV4NmtydlYxZTd6OVVvUHF2RUNwdTJyTXh0WVBPNmlJUmRraDN3S0VpNkZIckwtLUJzdnNvZC15M1BQNTZySEJLTWdZcVhJYXoxRkxrc0JNSEZNWFhILVJhblJfcWtYY1QwUnM?oc=5>

## HEADWINDS

### PepsiCo (PEP) Board Reportedly Eyes CEO Replacement as Stock Falls 32% from 2023 Peak
- Summary: PepsiCo (PEP) Board Reportedly Eyes CEO Replacement as Stock Falls 32% from 2023 Peak
- Date: 2026-12-13 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOcmJNMmhDa1VoOC1vUDNYaW9hMHRtTW5NdlRseExlQl9FaGtQR0JIVnJ4ajRKQV9ld2s0Qlk3M0t4ZVpVWG45OVdPNE1SZ3RQVndXaDBteVRqMktyLTRFNm9ZUGhfTS1KVE5lTzQxdDJIVTFYa2ZXUkxITGZmMTYxY3pUTFl4ZWVwOEItSFZySV9pRmkzN0FEOVNXSlJYZ1NHWkNCV2E0aFVib1VJMjFYdEJ3?oc=5>

## CATALYSTS

No items in this run

## RISKS

### PepsiCo rises as potential leadership change puts turnaround in focus
- Summary: Potential leadership change could drive turnaround, high impact.
- Date: 2026-12-14 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5>

### Is the master plan at PepsiCo to split into two companies? (PEP:NASDAQ)
- Summary: Speculation that PepsiCo may split into two entities, potentially affecting shareholder value.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNS09qM2gxd2dla09lZDQxRmZwRFpsSlVmcEpLanB0XzRadEVVbHpyUW5jR0RrWGxIMGh2SGdZcmd3dGpUR1JXMTU3X29YS3J4SzZackNBclJfTWtTNHRGaFVNUm40dTRXNFFaU2d5ZjF2ZEFEMzdybjFSWDMzMGJlYzcyOTB0SnZJX0VCUUQ4SWZqRWZkT2dNb1k2SQ?oc=5>

### PepsiCo Stock (PEP) Climbs 3% amid Report That Board May Replace CEO Ramon Laguarta
- Summary: Board may replace CEO Ramon Laguarta, potentially impacting leadership stability.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQYi1yYkhabW5jV0dXZ1ZURkl3TlladjJfLXU4WjYyOVJiUzh1cVFmQkdGaDRva0pNdk00RVNQYlhLTXpmS1NyZFBhRE1kTVhoZUtZNkNhRnh2b0NUM2U3cVlEVk9NZXVyX051dXU5VzNLdkVlRWtoeGdqUm9GZDVUM1BHeVdwSktHLTh4YUI5ZmhPZmFQZWRCOTVyMVRaRkY2cmZaUUFGMmdrc0lZ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **PEP** | **17.47** | **8.33** | **11.81** | **5.60** | **185,469,075,456.00 USD** | **-5.73** |
| KO | 27.31 | 10.72 | 24.58 | 7.40 | 400,679,174,144.00 USD | 35.68 |
| MNST | 39.95 | 8.74 | 27.66 | 16.70 | 86,013,075,456.00 USD | 16.64 |
| KDP | 29.13 | 1.73 | 15.61 | 70.60 | 46,154,792,960.00 USD | 16.68 |

Peers fetched as_of: 2026-12-16; PEP reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-08
- Next expected earnings: 2027-02-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMitAFBVV95cUxPb0NyQW9UWEIzMVBZVzFsb1hUd0lrWjZGeEgtel96MWpWQllDWHk3R0ZVRTJ0alRyRFZVZUYzNHRLUG9VUmxoQmRjaDFEVG9ob29BU3VmNWtVekNKRkI5dWI5WThhX2JGRzMxZnJMX0tVYlB0cDljRl9rQW5tbF9pVnJUOGpEaV9fVnZMd18xcDFqLU1PSGxtbGJsQkF5MVdpeWxJZHFfb0xuS2o5MXQ4SUszc2Y?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNekR3cUI5SEx4emFkUC02ZkxfdGc3VUdvZVBOTHhiaU1fb1Z5aThEQXV4NmtydlYxZTd6OVVvUHF2RUNwdTJyTXh0WVBPNmlJUmRraDN3S0VpNkZIckwtLUJzdnNvZC15M1BQNTZySEJLTWdZcVhJYXoxRkxrc0JNSEZNWFhILVJhblJfcWtYY1QwUnM?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOcmJNMmhDa1VoOC1vUDNYaW9hMHRtTW5NdlRseExlQl9FaGtQR0JIVnJ4ajRKQV9ld2s0Qlk3M0t4ZVpVWG45OVdPNE1SZ3RQVndXaDBteVRqMktyLTRFNm9ZUGhfTS1KVE5lTzQxdDJIVTFYa2ZXUkxITGZmMTYxY3pUTFl4ZWVwOEItSFZySV9pRmkzN0FEOVNXSlJYZ1NHWkNCV2E0aFVib1VJMjFYdEJ3?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQTnhFNFp0Q0k4cW50OXd2ekd4S2x2RFN6eWtuV01wdTFSQ01qM2JKc2EzSWNGcnpWemFaSEJjTXlCeEd0YWlncVRxemR6V0x4elE3bkZGdC1fVEhYMWl5TVZaZWhudklpSHY5S1VLSXZYU19VYlh2UGFuVGI5X2ZaQkhsazYtbEtUbWNZS3BZUEN1QVgtSVJGckxEZXFua2lEekFoMkhCWHhuTnc?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNS09qM2gxd2dla09lZDQxRmZwRFpsSlVmcEpLanB0XzRadEVVbHpyUW5jR0RrWGxIMGh2SGdZcmd3dGpUR1JXMTU3X29YS3J4SzZackNBclJfTWtTNHRGaFVNUm40dTRXNFFaU2d5ZjF2ZEFEMzdybjFSWDMzMGJlYzcyOTB0SnZJX0VCUUQ4SWZqRWZkT2dNb1k2SQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQYi1yYkhabW5jV0dXZ1ZURkl3TlladjJfLXU4WjYyOVJiUzh1cVFmQkdGaDRva0pNdk00RVNQYlhLTXpmS1NyZFBhRE1kTVhoZUtZNkNhRnh2b0NUM2U3cVlEVk9NZXVyX051dXU5VzNLdkVlRWtoeGdqUm9GZDVUM1BHeVdwSktHLTh4YUI5ZmhPZmFQZWRCOTVyMVRaRkY2cmZaUUFGMmdrc0lZ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
