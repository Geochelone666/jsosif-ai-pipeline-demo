# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-02**
- Market data as_of: **2026-12-02**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-02**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-03T23:50:09.732154+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 9, 'unknown': 0, 'irrelevant': 15})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261202T195833Z-601e3585/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 16 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 575.9600 |
| Return 1D (%) | 0.3904 |
| Return 1W (%) | -0.5800 |
| Return 1M (%) | 3.5694 |
| Return YTD (%) | 14.5847 |
| Return 1Y (%) | 13.6801 |
| Annualized volatility (%) | 15.1437 |
| Beta vs SPY | 0.0706 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 0.9257 |
| Downside deviation (rf=0, %) | 10.2489 |
| Sortino (rf=0) | 1.3679 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0700 |
| Tracking error vs SPY (%) | 20.5661 |
| P/E (trailing) | 16.08 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.18 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.30 |
| MA50 | 546.0142 |
| Close vs MA50 (%) | 5.4844 |
| MA200 | 505.1990 |
| Close vs MA200 (%) | 14.0066 |
| RSI (14, Wilder) | 58.0648 |
| MACD (12,26) | 7.5831 |
| MACD signal (9) | 10.3585 |
| MACD histogram | -2.7753 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 294, 'SPY': 294}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 575.9600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.3904 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5800 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 3.5694 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.5847 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 13.6801 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1437 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2489 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3679 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0700 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.5661 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0706 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.9257 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.1773 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2996 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.0778 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.0648 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.7753 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.4844 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 14.0066 -> Clearly above the moving-average trend level.

## TAILWINDS

### Berkshire Hathaway remains a high-quality, cash-generating business, UBS says (BRK.B:NYSE)
- Summary: UBS praises Berkshire’s cash generation and quality, suggesting continued strength.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOeGF5NmY4QzF5ejRicUIxTkFZWGtNNDlxcFpiNUdoaEJESmNRaDNXRDlZS0hGbXJHdXg3SnRUODVkMnVUdmlPZ3k3NXZPclJtX0N3bVc0VGpkNmdMbmxrczgyXzdib202Vzd5VlMyS0JFbXJJM05WbzZNamp4OFA4RGgxZmFEM3VPSWlGV1NHVlMxY3V1UlZZekZiV2U5TmQ3QmJVZkJIZ01aeXhHRDFadA?oc=5>

## HEADWINDS

### What happens to Berkshire’s ‘enormous’ cash pile after Warren Buffett’s death? Perhaps something he long avoided.
- Summary: Buffett’s death raises questions about future cash management, potentially weakening cash position.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQVkRJWm9YSlloTlhiNmZZQ0J1WEZHM1dkM1lXczZxRnFUZzI1SW00WGZLU0gwbGplWGRqblgxZUZkRjdzdVhqS1FOM3RxVTd0SVhGRG9pTnBMLWxMa202SVczYU12ZWtROWFXcWwzUWhQTHY3c3lqX2VWMm55R2IxOFFEUjNEby1WaERNNnNiUEJwUXZXYWVvT3ozaGF4Rjg4QkwxVy1mZHJHeTdDSGR5SnFTN2VpLVdwYWk5V3pJU01yUjE5WVZ2S2NxdzJLWVJsaWNXUU91VjZabmI4QVZvbHMwbmI?oc=5>

### Business and world leaders react to Warren Buffett’s death as Berkshire Hathaway shares dip
- Summary: Buffett’s death triggered share price decline, indicating market uncertainty.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPN3FKNmFvbi05SlBZdWwyX2ZzMUpEUGxENzZkbnIxMS12VTlUQUJuNW1iQWY2NGt3U2w5XzM4OTdRWDFmbGltbTJIZ0Q1bHdlbDBvRDJSUDhONkl6WkNVQWFNN2QtdzU3X25lSm1uMFhPeFlUVWM1LU1yel8tX0hudTlUWHpqSk5nUEhvWkRJaGlVU2pCQUVNbWtLYzJNQQ?oc=5>

### Warren Buffett Dead at 96: Will the Berkshire Hathaway Premium Now Fade?
- Summary: Warren Buffett’s death may trigger a decline in Berkshire Hathaway’s premium as investors reassess leadership and future strategy.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPcURnR3pjUWYwUEhxYThEbjRLdFhTcWVqdnljS0p0N05zcm9DWi1hVFBsZVZ5aUUtQU1TSDkwb1BXTTVKeVRMX3M5akp0blNSZHdncWFlMDVxZE5zdXdObk1aSXdYZ3hvbEVnVU94NFBRZU1WX0hWaU5nMU5ETGdpeHNUSUtiUkJ3Q2N6Q0hYSndmZzNEaDVUeExlMnEwQQ?oc=5>

### Warren Buffett’s Death Marks the End of an Era for Berkshire Hathaway and Its Shareholders
- Summary: The passing of Buffett signals a potential shift in Berkshire’s governance and investor sentiment, possibly affecting share value.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxONTFJYnBZVnlDOGYxWmZlSlB5ak5mQ1phSTl3TGhlME1rUHJWb3Qxd1VFai11NmluYVBRamNWREd4R3huRHpxb1MwY3ROelVKeG9xclJianNBd3FLN3F6SG9QVjNYMEN5YTQwN1habUE2UE9DOUhnZ0tIQnRZNVdSRV9jRlhRR2huYWt4eUNOdW9nNkJvTms1WTlwRHRpOTBLcWtYN1RqeGVab2REaVE?oc=5>

### Why Warren Buffett thought Berkshire Hathaway’s stock would rise when he died
- Summary: Buffett’s belief that the stock would rise posthumously suggests market expectations of continued performance, but uncertainty remains.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOVFZabnotTkxrY3hYRVluVTdWZDdQN1ptUGU1cWxXVEVTTC1uUnYtRjJBRFVJaTRqTEsxZ2RMdm9jOHRtMkplTHpFRXFIalRoYXNVSEk4WEhHTUVHSC1wX1VPeXVGdWtLbWRCbkplWXUxa3dzeDV4ZF9vMmd1MzdvYnlXa0lHZTdvNElTRW1sU2FpV24zdlhDNDY3WjdDN0pfZWRkNUJ0QjJBTGxQdlM1ZlgwQ19fUXhaY2NjRFMtXzRJTXNYcWYyVTNTN1Z5MUFp?oc=5>

## CATALYSTS

### Learn Why The Bull Case For Berkshire Hathaway (BRK.A) Could Change Following Operating Earnings Strength
- Summary: Analysis of potential shift in Berkshire’s bull case due to operating earnings strength.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOMzg5d1B4eS0zbXo4Y2lEdGRfUlZfV2QteEJpaUMydGhQYnFmWHpRaHVCTERybmhjLTdJb01rVkczR3JkVUdHcTFfcl8zNlBqRkVmQnNEOVREU2pfbVAwUHpGNW41dWNBRm1wTVNWQTZMUXpaTW56OUxwZXo2Q25oekFXUEVOV244RS0yd0V3bkJKOWY4bHkxYnR3?oc=5>

### Warren Buffett Owned $156 Billion of Berkshire Hathaway Stock. Here’s Exactly Where It Goes Now
- Summary: Warren Buffett’s holdings of Berkshire stock total $156 billion, with allocations across various sectors and companies.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNM3FKczJBLWMwQnZQaUhIcHJaeU9xdnpYT3U2Q3UxRmxqYUpwTnBBVmJJZ1ZoS3Z3dWhwcFZVNEtSNEJaeV9jcmpTSzhWaGpOSE9oWDQyMUFvSmc5WGlmdUFwd05EV0ZEYUVuSEVEU0FsaEluZF9hRWRkclRPSG1YQzh6bFhtYlIzb1o1NGdMZERPWm05NzdnODVoa0JpQQ?oc=5>

## RISKS

### Berkshire Hathaway Stock Falls After Warren Buffett’s Death—Contrary To His 2017 Prediction
- Summary: Berkshire shares dropped post‑death, contradicting Buffett’s earlier forecast of a rise.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxQUnNVRHlLellhMDBIZDRfSkwyTlBoS1dHRVoxazU2TzlpWS1LUDAyOS1EWjE2dnIwbUJvUzFmVDkzZW5Ta2tqdW5VTnAwdGpJYXZnbTFNVGJUem13N25hS2NoMHFTVEF0cHBVZWRVdENCYndwUEwxMG10WjA0YlRXYl9nTVdGbVJyVWpWNExQbFJPYmxMc2tvMnZ1NlJ5MW02QWVjQW1wMnhmS2E5X2EzMUdQLTl5bTE3Q3ZTMzBkVzktdDg?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.08** | **0.00** | **-2.04** | **11.20** | **1,220,451,368,960.00 USD** | **13.68** |
| MKL | 13.64 | 1.27 | 7.99 | -11.20 | 23,444,303,872.00 USD | -5.23 |
| FFH.TO | 10.10 | 1.46 | 8.91 | 1.90 | 57,422,499,840.00 CAD | 18.03 |
| L | 14.96 | 1.20 | 8.58 | 1.90 | 21,866,614,784.00 USD | 2.96 |

Peers fetched as_of: 2026-12-02; BRK-B reuses existing data (market data as_of: 2026-12-02); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-02

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMisAFBVV95cUxOeGF5NmY4QzF5ejRicUIxTkFZWGtNNDlxcFpiNUdoaEJESmNRaDNXRDlZS0hGbXJHdXg3SnRUODVkMnVUdmlPZ3k3NXZPclJtX0N3bVc0VGpkNmdMbmxrczgyXzdib202Vzd5VlMyS0JFbXJJM05WbzZNamp4OFA4RGgxZmFEM3VPSWlGV1NHVlMxY3V1UlZZekZiV2U5TmQ3QmJVZkJIZ01aeXhHRDFadA?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQVkRJWm9YSlloTlhiNmZZQ0J1WEZHM1dkM1lXczZxRnFUZzI1SW00WGZLU0gwbGplWGRqblgxZUZkRjdzdVhqS1FOM3RxVTd0SVhGRG9pTnBMLWxMa202SVczYU12ZWtROWFXcWwzUWhQTHY3c3lqX2VWMm55R2IxOFFEUjNEby1WaERNNnNiUEJwUXZXYWVvT3ozaGF4Rjg4QkwxVy1mZHJHeTdDSGR5SnFTN2VpLVdwYWk5V3pJU01yUjE5WVZ2S2NxdzJLWVJsaWNXUU91VjZabmI4QVZvbHMwbmI?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPN3FKNmFvbi05SlBZdWwyX2ZzMUpEUGxENzZkbnIxMS12VTlUQUJuNW1iQWY2NGt3U2w5XzM4OTdRWDFmbGltbTJIZ0Q1bHdlbDBvRDJSUDhONkl6WkNVQWFNN2QtdzU3X25lSm1uMFhPeFlUVWM1LU1yel8tX0hudTlUWHpqSk5nUEhvWkRJaGlVU2pCQUVNbWtLYzJNQQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPcURnR3pjUWYwUEhxYThEbjRLdFhTcWVqdnljS0p0N05zcm9DWi1hVFBsZVZ5aUUtQU1TSDkwb1BXTTVKeVRMX3M5akp0blNSZHdncWFlMDVxZE5zdXdObk1aSXdYZ3hvbEVnVU94NFBRZU1WX0hWaU5nMU5ETGdpeHNUSUtiUkJ3Q2N6Q0hYSndmZzNEaDVUeExlMnEwQQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxONTFJYnBZVnlDOGYxWmZlSlB5ak5mQ1phSTl3TGhlME1rUHJWb3Qxd1VFai11NmluYVBRamNWREd4R3huRHpxb1MwY3ROelVKeG9xclJianNBd3FLN3F6SG9QVjNYMEN5YTQwN1habUE2UE9DOUhnZ0tIQnRZNVdSRV9jRlhRR2huYWt4eUNOdW9nNkJvTms1WTlwRHRpOTBLcWtYN1RqeGVab2REaVE?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOVFZabnotTkxrY3hYRVluVTdWZDdQN1ptUGU1cWxXVEVTTC1uUnYtRjJBRFVJaTRqTEsxZ2RMdm9jOHRtMkplTHpFRXFIalRoYXNVSEk4WEhHTUVHSC1wX1VPeXVGdWtLbWRCbkplWXUxa3dzeDV4ZF9vMmd1MzdvYnlXa0lHZTdvNElTRW1sU2FpV24zdlhDNDY3WjdDN0pfZWRkNUJ0QjJBTGxQdlM1ZlgwQ19fUXhaY2NjRFMtXzRJTXNYcWYyVTNTN1Z5MUFp?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOMzg5d1B4eS0zbXo4Y2lEdGRfUlZfV2QteEJpaUMydGhQYnFmWHpRaHVCTERybmhjLTdJb01rVkczR3JkVUdHcTFfcl8zNlBqRkVmQnNEOVREU2pfbVAwUHpGNW41dWNBRm1wTVNWQTZMUXpaTW56OUxwZXo2Q25oekFXUEVOV244RS0yd0V3bkJKOWY4bHkxYnR3?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNM3FKczJBLWMwQnZQaUhIcHJaeU9xdnpYT3U2Q3UxRmxqYUpwTnBBVmJJZ1ZoS3Z3dWhwcFZVNEtSNEJaeV9jcmpTSzhWaGpOSE9oWDQyMUFvSmc5WGlmdUFwd05EV0ZEYUVuSEVEU0FsaEluZF9hRWRkclRPSG1YQzh6bFhtYlIzb1o1NGdMZERPWm05NzdnODVoa0JpQQ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxQUnNVRHlLellhMDBIZDRfSkwyTlBoS1dHRVoxazU2TzlpWS1LUDAyOS1EWjE2dnIwbUJvUzFmVDkzZW5Ta2tqdW5VTnAwdGpJYXZnbTFNVGJUem13N25hS2NoMHFTVEF0cHBVZWRVdENCYndwUEwxMG10WjA0YlRXYl9nTVdGbVJyVWpWNExQbFJPYmxMc2tvMnZ1NlJ5MW02QWVjQW1wMnhmS2E5X2EzMUdQLTl5bTE3Q3ZTMzBkVzktdDg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
