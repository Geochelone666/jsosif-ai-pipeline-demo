# DIS Intelligence Report

- ticker: **DIS**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/DIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/DIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:02:27.901505+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 14, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/DIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 13 named publishers; 0 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 126.3700 |
| Return 1D (%) | 0.1030 |
| Return 1W (%) | -3.8201 |
| Return 1M (%) | 8.9035 |
| Return YTD (%) | 12.7956 |
| Return 1Y (%) | 15.9971 |
| Annualized volatility (%) | 26.4965 |
| Beta vs SPY | 0.4819 |
| Max drawdown (%) | -20.2451 |
| Sharpe (rf=0) | 0.6943 |
| Downside deviation (rf=0, %) | 17.6368 |
| Sortino (rf=0) | 1.0430 |
| Historical VaR 95% (1D, %) | 2.3418 |
| Historical ES 95% (1D, %) | 3.3566 |
| Correlation vs SPY | 0.2873 |
| Tracking error vs SPY (%) | 26.6668 |
| P/E (trailing) | 22.45 |
| P/B | 1.96 |
| EV/EBITDA | 11.71 |
| Revenue growth (%) | 15.50 |
| Forward P/E (estimate) | 14.72 |
| Gross margin (%) | 38.02 |
| Operating margin (%) | 16.57 |
| Return on equity (%) | 9.13 |
| Free cash flow yield (%) | 3.45 |
| MA50 | 118.4913 |
| Close vs MA50 (%) | 6.6492 |
| MA200 | 105.0590 |
| Close vs MA200 (%) | 20.2848 |
| RSI (14, Wilder) | 53.9267 |
| MACD (12,26) | 3.0921 |
| MACD signal (9) | 3.9851 |
| MACD histogram | -0.8930 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'DIS': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 126.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.1030 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.8201 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 8.9035 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.7956 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 15.9971 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.4965 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.6368 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0430 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.3418 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3566 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2873 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.6668 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4819 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.2451 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6943 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 14.7247 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 38.0230 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 16.5650 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.1270 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.4522 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 22.4458 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.9267 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8930 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.6492 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 20.2848 -> Clearly above the moving-average trend level.

## TAILWINDS

### Disney (DIS) Stock Looks Fairly Valued As Its 43% Run Continues
- Summary: Positive valuation view supports stock, suggesting continued growth momentum.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTEo3M2pLUE9MOE1IZzNBZnlobmNzZGZlWXEwVVFuNzVpdmVwdW9sZi1FZEFKRXF5NzdQVU1PUXBvZVo2UWpLejByRXU3Q0J3b0d5amxlblFKV0hvS0lRTkhVZU9TMVFJUC12NjlKYjRGel9UaUlNX2R6Y1R3WExRajVtNG1ZRDU1dXVTdFlDQWpZM0NUOUFUMTJrWWxZejZBMEpxODk2eF9vOWF0SllqUjNDcDdRNXNrQUFuaW83bHhQUdIBxwFBVV95cUxPUHpsRjhEWHVBT1EwWVVXenBYb1NkNnY1MEdqeFpnSVNhSExBeU5PQTNVRm1iMEg5SHlLM25sTWF2ZUNWQUEwYmZDNGY4SC1XcjF6ZW82QkVabnAwdmZvQ21xaUFJMGtXZTl6VElWaW1fdnRzQnZGZXBVSUlSUjJPRWI1RElrYVk1QkNhQmRFaTFQcnZiQ0VVNlN0V1B4WnRVbU5iZTI0cVhvT01JaFZDaVVvVEtWLU1qemRncTdVZEwxY0ZFRlhF?oc=5>

### Disney extends Jimmy Kimmel Live another year (DIS)
- Summary: Renewal of popular show strengthens content lineup and audience retention.
- Date: 2026-12-16 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNk4wbFM5b0NSSDFMMTI1OHVITElQdV81XzVWSmVXeFY0VDNrVjJUS2dmODBXQWo1TnVkai1IUzdtaEVRRmxrMmpfRGdEVktoc1hSY2hyMDFCZ0ZsVjhvMzBadUFfM2lhR3V4dXlHX09GdzNnOVBNTVZabkpzeEhfa2k2eTY5SGFILV9n?oc=5>

### Investors Heavily Search The Walt Disney Company (DIS): Here is What You Need to Know
- Summary: High investor search activity signals growing interest in Disney.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQLU5fX3VJdHc5RlR5OVNETEM4ZEdWUjZvbEtkNnZNdzlqUHBmTENNNW43M1pLRDRmRTZiOHFKWHpQRllyU1hYbGJCWU1nRXJUM2dTMlA1LWZIUEIyNzRKdGZJVkRQYlR5UE9nTG5xOTFTQnZNNlVEbkdGVmUtX3lWZThuMFNxdjFHeTNjR2N6YzJNZEJiWjJGYVRFeHJtTHg1d1lF?oc=5>

## HEADWINDS

### Rotten 'Avengers: Doomsday' Reviews Lash Disney Stock; Skydance Jumps
- Summary: Poor reviews hurt Disney’s film reputation, pressuring stock performance.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5>

### 'Avengers: Doomsday' hits record-low 42% on Rotten Tomatoes — Disney stock drops nearly 6% in 48 hours as analysts weigh in
- Summary: Low ratings trigger stock decline, signaling weak market reception.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOU3hsaERQR2lzYm9lLWJWV0VLM1BCb2dBY2RMRExzTk5lV3loM3otSjhnUmtKN3FjbzhGc2JQOVpFRW5RZEhJaEhLNGo3WU9FZjl6RDFJTUlFVFFWM1NTcU53NFdDdElLLVd6dHAxYl9WdC05QWhDQ2xwcjlaUnFwcTFOVTNfeEdaajdHeQ?oc=5>

### Disney stock drops after 'Avengers: Doomsday' scores a record low on Rotten Tomatoes
- Summary: Poor film rating led to a sharp decline in Disney shares.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5>

## CATALYSTS

### Is Walt Disney (DIS) Cheap On Its New Partnerships Push?
- Summary: Disney’s new partnership initiatives may be undervalued, suggesting potential upside for investors.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5>

### Disney sees more opportunities in the Fortnite ecosystem (DIS:NYSE)
- Summary: Disney identifies growth prospects within Fortnite, indicating product expansion.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQUGJmRFJweDRQWEczTnBqMFZZT3A4ZS1lY3NUa01oOUZPZm9BVjRXd2lUWmtUUlNNMlpUUHhIMzkxYUJncjhhcHd3bUx2VlM1b2ptbWpXVUVYbGZDOEtwMS1JY21xaEdQTG9UeEl3VTk1N1J3aGIycE1MOFAxT2lURHJ5WXZiZFBVU1FhS3FpSEhvREM3Ul9xSA?oc=5>

### Disney SEVP Gutierrez Receives 57,584 Shares at Vesting
- Summary: Executive receives vested shares, routine equity award.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNbnlhMVd0c0h3cjFtT05xSGVNb1UzOHBFQ0lrZktpRlRFUHVxQWJRTzh1N29UYnMyMm9wSWMzQ05lbFRXaWQwNHNmb3hLSFNZZHBjVkdsUkpsazNzTWN1bGMxd0Q3VFZZZDZ4LVJfWWI5Z1V3aEZfWlBuZ21KdXFOWl9LMkk0VVdkdm9ONEVFNFBDd3ZoRFRZdXNwR3J3bzdtVEZQcjlIdVl4cm8?oc=5>

### Disney Sr EVP Roeder Awarded Stock Units and Options
- Summary: Senior executive granted stock units and options.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPTW1ma1V4a2VNMkpOSWRWZ2k2UVJlOVJoTFFqNGRvVzI1UGs4eFdnYV8ycmpPb29qNVRfVGkydUYwMjl3dTBncnlOb0lfQzZzbUIyRDVfQkN6dmwyM3B5blRrdFNmYnJRcUtIaGFCZHdZcnJfN1FCeGJUem90NmpXaUpLOUt3YTMtT0tTWHJQU3ZuMzE3MndmaDZieWYyaTZCTzUwNGFXd2VsQnM?oc=5>

### Disney Director Iger Receives 150,935 Shares on Vesting
- Summary: Board director receives vested shares.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQSTlLcDd4SXFISjVWMVd4enJXeW96ZVpsemFicHQwcVNRYzc0RTN5QzdncXBMVWl5VWVoNjBmQkRPNUswMlg5a3hTSnR4UnRmUWlvUjNmWjdtdFNseEJBeG91REkyY19ZZDZQMENGZk9WOUtVdXNYSjBTTUZpWkR6M2xGZkNtQXFTNHE3LUxnRlNSTVd6T19MSko3Y2ExQWFkM1RRQlVZZzFFVzQ?oc=5>

### Disney Officer Coleman Proposes to Sell About 3,429 Shares | DIS SEC Filing - Form 144
- Summary: Officer proposes sale of shares, routine filing.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPM3BtRDRPWjdJbzl1TTBoZ3h6bnBzdW9EcEx3MGpjSEZBelZlUDdGVWNwRjAydmdNVnVuRExmVi1EOTlxMzk4RXhJemVDYXByZ3J1b3ppWVc3clNQQllUanc1TnBPa0pHX0FIUFdIM3hRVDJIdHFRaHdNV3NSQXJPb3Y0VllfaVduRmo5UVJBRXp0OHNp?oc=5>

### Erste Group upgrades Walt Disney stock rating on earnings growth outlook
- Summary: Rating upgrade signals positive earnings outlook, boosting investor confidence.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQZGRhUEtUM2Q1cDBjM0k0N1lxRDViajc4cWtFb2NzTEZXSU1yZVB2TUJNUHVSY0VZTUNoMkN1TUdOek50YmlEQkpFbWRFVm1zSDVXWTFaVjhQbzA1UUlPZDJ0NjJsZmZLU0FHTXVfclZNR2VPc2RBdFRFZTNVVTlHLVZyeU5uMUM4TXJoRXdOQk9ZT01zeDRNYVFVMmlfQXVuSW1xNFRUUzVuSDdabzNJMThGY1daQkg5YzBqejFsOXRPREtFcnk4emJhNXI?oc=5>

## RISKS

### Walt Disney (DIS) Falls More Steeply Than Broader Market: What Investors Need to Know
- Summary: Disney’s stock decline outpaces the market, indicating heightened risk for shareholders.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOUlBudk9JcWo5SnRsbDcwYTRuYmZKU3dMQ3JMU2phbHM2M0ZSN2dZLV9ZZEU5Tkh4dGJwMjQ3YzJBUnd5YlVQUEQ4ZlZ3NFNLWWJVbDVPRE1rQVlfSmpWTTBDTHIwa2gwQmdKU0V5cjl1cnF3b2VRbEJZcUs4WGVnbUNLakd5NGREeTZCU2JTSzgxdmlyY1E?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **DIS** | **22.45** | **1.96** | **11.71** | **15.50** | **215,843,717,120.00 USD** | **16.00** |
| NFLX | 17.23 | 8.48 | 16.15 | 11.80 | 248,350,588,928.00 USD | -36.20 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| PSKY | N/A | 0.93 | 7.95 | 0.90 | 10,992,190,464.00 USD | N/A |

Peers fetched as_of: 2026-12-17; DIS reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-17
- Revenue (latest available single quarter): 25,248,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,638,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1744489/000174448926000066/dis-20261003.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiwgFBVV95cUxPTEo3M2pLUE9MOE1IZzNBZnlobmNzZGZlWXEwVVFuNzVpdmVwdW9sZi1FZEFKRXF5NzdQVU1PUXBvZVo2UWpLejByRXU3Q0J3b0d5amxlblFKV0hvS0lRTkhVZU9TMVFJUC12NjlKYjRGel9UaUlNX2R6Y1R3WExRajVtNG1ZRDU1dXVTdFlDQWpZM0NUOUFUMTJrWWxZejZBMEpxODk2eF9vOWF0SllqUjNDcDdRNXNrQUFuaW83bHhQUdIBxwFBVV95cUxPUHpsRjhEWHVBT1EwWVVXenBYb1NkNnY1MEdqeFpnSVNhSExBeU5PQTNVRm1iMEg5SHlLM25sTWF2ZUNWQUEwYmZDNGY4SC1XcjF6ZW82QkVabnAwdmZvQ21xaUFJMGtXZTl6VElWaW1fdnRzQnZGZXBVSUlSUjJPRWI1RElrYVk1QkNhQmRFaTFQcnZiQ0VVNlN0V1B4WnRVbU5iZTI0cVhvT01JaFZDaVVvVEtWLU1qemRncTdVZEwxY0ZFRlhF?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPNk4wbFM5b0NSSDFMMTI1OHVITElQdV81XzVWSmVXeFY0VDNrVjJUS2dmODBXQWo1TnVkai1IUzdtaEVRRmxrMmpfRGdEVktoc1hSY2hyMDFCZ0ZsVjhvMzBadUFfM2lhR3V4dXlHX09GdzNnOVBNTVZabkpzeEhfa2k2eTY5SGFILV9n?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQLU5fX3VJdHc5RlR5OVNETEM4ZEdWUjZvbEtkNnZNdzlqUHBmTENNNW43M1pLRDRmRTZiOHFKWHpQRllyU1hYbGJCWU1nRXJUM2dTMlA1LWZIUEIyNzRKdGZJVkRQYlR5UE9nTG5xOTFTQnZNNlVEbkdGVmUtX3lWZThuMFNxdjFHeTNjR2N6YzJNZEJiWjJGYVRFeHJtTHg1d1lF?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQczRmNWVJODBmeWM4QmdDSkN0amdoRVg0bXZwQTBXaWpFYzY4RTJlQUJncjBtUzgtejhFVHAyR2tyZ1JHRnBuR3JhM2NUUHUwV084cTczcHQydXpFM1lWVy1JNlVKUFY0Q1otcWhSTjNBWktfUXZlblJUSURJa3V4Nk5rSjA1Z09kQmY2b1J3REFCWmpFTUFyMlBkTTBIakpiNTl6cGFseE9kSkgxVnc?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOU3hsaERQR2lzYm9lLWJWV0VLM1BCb2dBY2RMRExzTk5lV3loM3otSjhnUmtKN3FjbzhGc2JQOVpFRW5RZEhJaEhLNGo3WU9FZjl6RDFJTUlFVFFWM1NTcU53NFdDdElLLVd6dHAxYl9WdC05QWhDQ2xwcjlaUnFwcTFOVTNfeEdaajdHeQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOSElqd2lhc1NoWWlmMWFpNkFIN3A3ZXZ3OXRWRnVYVDhRM3FvUHJVOGY1ckZOREJkblFfVFpDMzNyZEdoblF1ZEVyUURmUnk5TDhzWmtqZHJ6RjR5WXgtQXZjSTFmZ21TYTYwN2RnVmdaRjh3VWVucnhTa1hIb0Jhd1kteE9JNkNpLW9JRjZSSWRtemdSNXd6S3ZvUk9pYXhMTTQw?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOSk5TZ1laUlh6ZU05LWdQTFV1M3FKSXBZOENZeTQzZzdpS05Yd1ppaVNmRktMdTVjX25YZzQ5UXo2TVZ5SHNIc052d2doMGN4dDNFOHUtMmRuV1dVcDZIZFROVWwxa2NiWkFyX19nT3pGZUIzTmlUb29uSXQtZDlZR2ttRS1tX1M4aE1RN2hvQmM5cTlxa0RNeWVqRWNtZnh5?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQUGJmRFJweDRQWEczTnBqMFZZT3A4ZS1lY3NUa01oOUZPZm9BVjRXd2lUWmtUUlNNMlpUUHhIMzkxYUJncjhhcHd3bUx2VlM1b2ptbWpXVUVYbGZDOEtwMS1JY21xaEdQTG9UeEl3VTk1N1J3aGIycE1MOFAxT2lURHJ5WXZiZFBVU1FhS3FpSEhvREM3Ul9xSA?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNbnlhMVd0c0h3cjFtT05xSGVNb1UzOHBFQ0lrZktpRlRFUHVxQWJRTzh1N29UYnMyMm9wSWMzQ05lbFRXaWQwNHNmb3hLSFNZZHBjVkdsUkpsazNzTWN1bGMxd0Q3VFZZZDZ4LVJfWWI5Z1V3aEZfWlBuZ21KdXFOWl9LMkk0VVdkdm9ONEVFNFBDd3ZoRFRZdXNwR3J3bzdtVEZQcjlIdVl4cm8?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPTW1ma1V4a2VNMkpOSWRWZ2k2UVJlOVJoTFFqNGRvVzI1UGs4eFdnYV8ycmpPb29qNVRfVGkydUYwMjl3dTBncnlOb0lfQzZzbUIyRDVfQkN6dmwyM3B5blRrdFNmYnJRcUtIaGFCZHdZcnJfN1FCeGJUem90NmpXaUpLOUt3YTMtT0tTWHJQU3ZuMzE3MndmaDZieWYyaTZCTzUwNGFXd2VsQnM?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQSTlLcDd4SXFISjVWMVd4enJXeW96ZVpsemFicHQwcVNRYzc0RTN5QzdncXBMVWl5VWVoNjBmQkRPNUswMlg5a3hTSnR4UnRmUWlvUjNmWjdtdFNseEJBeG91REkyY19ZZDZQMENGZk9WOUtVdXNYSjBTTUZpWkR6M2xGZkNtQXFTNHE3LUxnRlNSTVd6T19MSko3Y2ExQWFkM1RRQlVZZzFFVzQ?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPM3BtRDRPWjdJbzl1TTBoZ3h6bnBzdW9EcEx3MGpjSEZBelZlUDdGVWNwRjAydmdNVnVuRExmVi1EOTlxMzk4RXhJemVDYXByZ3J1b3ppWVc3clNQQllUanc1TnBPa0pHX0FIUFdIM3hRVDJIdHFRaHdNV3NSQXJPb3Y0VllfaVduRmo5UVJBRXp0OHNp?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQZGRhUEtUM2Q1cDBjM0k0N1lxRDViajc4cWtFb2NzTEZXSU1yZVB2TUJNUHVSY0VZTUNoMkN1TUdOek50YmlEQkpFbWRFVm1zSDVXWTFaVjhQbzA1UUlPZDJ0NjJsZmZLU0FHTXVfclZNR2VPc2RBdFRFZTNVVTlHLVZyeU5uMUM4TXJoRXdOQk9ZT01zeDRNYVFVMmlfQXVuSW1xNFRUUzVuSDdabzNJMThGY1daQkg5YzBqejFsOXRPREtFcnk4emJhNXI?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOUlBudk9JcWo5SnRsbDcwYTRuYmZKU3dMQ3JMU2phbHM2M0ZSN2dZLV9ZZEU5Tkh4dGJwMjQ3YzJBUnd5YlVQUEQ4ZlZ3NFNLWWJVbDVPRE1rQVlfSmpWTTBDTHIwa2gwQmdKU0V5cjl1cnF3b2VRbEJZcUs4WGVnbUNLakd5NGREeTZCU2JTSzgxdmlyY1E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
