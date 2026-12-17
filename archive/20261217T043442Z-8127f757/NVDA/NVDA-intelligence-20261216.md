# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:35:00.413466+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 5, 'ai': 9, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 10 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 123.2800 |
| Return 1D (%) | 3.4055 |
| Return 1W (%) | -7.1827 |
| Return 1M (%) | -20.9190 |
| Return YTD (%) | -33.6375 |
| Return 1Y (%) | -30.3590 |
| Annualized volatility (%) | 53.7183 |
| Beta vs SPY | 2.4590 |
| Max drawdown (%) | -50.0876 |
| Sharpe (rf=0) | -0.4213 |
| Downside deviation (rf=0, %) | 34.0869 |
| Sortino (rf=0) | -0.6640 |
| Historical VaR 95% (1D, %) | 4.4086 |
| Historical ES 95% (1D, %) | 6.4509 |
| Correlation vs SPY | 0.7092 |
| Tracking error vs SPY (%) | 44.1049 |
| P/E (trailing) | 13.28 |
| P/B | 11.12 |
| EV/EBITDA | 12.01 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 7.42 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.61 |
| MA50 | 177.6801 |
| Close vs MA50 (%) | -30.6169 |
| MA200 | 198.8377 |
| Close vs MA200 (%) | -37.9997 |
| RSI (14, Wilder) | 33.0178 |
| MACD (12,26) | -15.2060 |
| MACD signal (9) | -15.0357 |
| MACD histogram | -0.1703 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 123.2800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.4055 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -7.1827 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -20.9190 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -33.6375 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -30.3590 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 53.7183 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.0869 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.6640 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4086 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4509 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7092 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.1049 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4590 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.0876 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.4213 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 7.4165 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.6139 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.2845 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 33.0178 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1703 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -30.6169 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -37.9997 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia Shares Edge Higher Overnight - Apple (NASDAQ:AAPL), Amazon.com (NASDAQ:AMZN)
- Summary: Nvidia Shares Edge Higher Overnight - Apple (NASDAQ:AAPL), Amazon.com (NASDAQ:AMZN)
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxQWUJidEI1YXhmMVlrWXNTRWZqRjZOczhHVW5QX0luaU1hNGRMWkcxWmQwai1xc1NRODJuSVNzbUFvRVJSMmRUb0FNX05ZNE81bFU0RzdMakRGQ3BOV1ZTYktoVzhCMUFDNVp4cnc4ZkJzT01MaHl1ZjdDdklqOUJrU2pRdE94T1VWNV9uRnk1eGdtbktVekZwZ1QzYTVrZzdaX083MWhwUlFtbG9hcW12X1RaWGVfZw?oc=5>

### History favors Nvidia bulls: The stock's past 50% drops all ended in recovery
- Summary: Past 50% drops ended in recovery, suggesting bullish trend.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxORk1FZm5WbmdkWGRaUnk0Y2dzSFpUMVBrOWZ4d0c5S3dNdUZ5X3Z3enFHRkZJek5xSno3WUhkaEFYVTVoazhveVRLbGVkdmFNSUtCRjE3STdmUjZ1VDNQZWJhcXpVTkVPcjRKcF9FeHphZUlKMXpxUGZaZG50M3pCdUo4bEpSZlFmSWFqR1lQcm1wRWFKaC1nNFFhODhxdkNKeU1LY0Z5OU9pRlRDbi1tYjhvbjZtaGhHVlNOdjFERV9ZU19KN3MxMDg2dkltSXRFN1RpUQ?oc=5>

### President Trump Just Delivered Fantastic News for Nvidia Stock Investors
- Summary: Positive news from President Trump boosts Nvidia investor sentiment.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOYktYd0VMZndYSzlOdDhNTWZUdTQzQUIzbkF4bEYxdlc2ZVZjclhfVTRvSzJvMVN2MkJ1N1BfV09aSE5HcUxvMm9ybndVdHFNNUhPa05LR19RVG5aM2JwX1ZEMkFrOXEtSmFTY280OGl4SWxITm8tT2hzZmtaRlNLQ01Wc1hZQUd6dDhqVUQ2OU93cWFuUjVudmNxM0F5OFQtcUE?oc=5>

### Stock Market Today, Dec. 16: Nvidia Rises After Beijing Readout on Expanded Chip Exports
- Summary: Nvidia shares rise following Beijing's expanded chip export readout.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxPRlB5ejVkRE5SZE1NQVlTRmlBb1ZvUkJrMTFHNmdBdTJtb3lVTGt5MkZaa2w4LTZmMVNwRGNLenpua0VFX24zRFVhTlhtU2JMMjV3QXJ0VVY1ZmJVeGxLNDA0RHhmTmtpS1FGVDlJUDNzYzE1Q1RvWUdnaEhYR2hRMHFWMWZDSEhDNWxsek1KbkF3WV8zNjkxd2N6d3JaX3pTN1VrVzBUZThqc2I4M2dhMWZ4NldPcmNyemp3T0ZYRlpFelVzMnB0dU16S1UxTXlRR1F2XzRsVk0xNktuZkV3?oc=5>

### Are Billionaire Investors Buying the Nvidia Dip? Here's What the Latest Filings Show
- Summary: Filings reveal billionaire investors purchasing Nvidia shares during dip.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxQWXluUExab2hTVVNHTXRta2t5U05iRFhpbVF1WEFmZUh1WnY3NVowSlU3d2JhZVotcUo0RzBEcG40MHdPRHRfeFdkNnFRTTFjY3YyWVp4RGpsME95cFhBSzFPVkJONmt0dDNjSE4ybFl0eENyZmRUN1BqRDc5Z0c0ZDZMYzlkSzlMTlRQVHYweHYyMG01bWtSSnJBYVI5b09JNVllN3N1cS1PeUZwYmRjYVdjNEpPanFibVhyaWRnSGc2cHc?oc=5>

## HEADWINDS

### Nvidia stock sinks further, erases 50% of its market cap value since October peak
- Summary: Nvidia stock sinks further, erases 50% of its market cap value since October peak
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQRVBVZTA4d0FMZFE2TFh1dGFXa01VdTJFdVpBbExjUWdVSWNuRlRsS2Q3VEFaSlZZcVdTTE9nM2plZktIQkVIcksxekZMWFhxczVKOWw1R0IzX3dGQ3NKLVd5N3RodlBYcGd3aVdNZUVCN0Q2aC1QSnVJNlBudUdDZ3hRUmpXNGR1MEhiSDF0OU1SdExoUUdrZTF4SzNSZHliWTRLdF9BNEJoeE85Rm04cEphVnIwNTVySHh1SQ?oc=5>

### Nvidia Stock Is Down 43% Since The Fed’s First Hike. Tech Spending Survived The Last Six
- Summary: Nvidia Stock Is Down 43% Since The Fed’s First Hike. Tech Spending Survived The Last Six
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxNajhTTll1MFRGMC1RaEhrdUtGSDVHNG5QY0NaU1phQkIzYndyZDAwdXY2R2dRT25uaUpaMlBIa29ZZ1ZEWV91WVJtZkMxZFlwMTVoTjVFUURMaDRGT2J0SFBUdVF1X0liVUFLSWJVV2VZWVBaMVFRMGlEZGtNeTl2LXlzSkNxdGlFV3RmUm82aEhEbFM5cnBzSXlmaWxRUGZPSVV4OTllZEtNQkFYaVA4RlN4eFlXYlRmUWtQeHlqWkE1VXVxMGxfT3R4YWlFaV95anJobDBwSnJtOWdqdFRUdA?oc=5>

### Nvidia Stock Is Down 33% in 2026. Is It a Buy Before the New Year?
- Summary: Nvidia Stock Is Down 33% in 2026. Is It a Buy Before the New Year?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFA0MnJmOUx5SC1EenZhcDVLTVFpNTJEclJFUGxlZkhnS2xZNFRZT3lQS2JnOU1NRlRHbE5WR2VRcUVSQkdnNmxfMkdGVFZyRERWZk14OHV3aGJ3VVNySmdxcm5YbTllSklXYVAyOF92alpwRnhCd210VDVMN2NBQQ?oc=5>

### Nvidia Stock Is Having One of the Worst Quarters in Its History. Here's My Take on the Stock Now.
- Summary: Nvidia Stock Is Having One of the Worst Quarters in Its History. Here's My Take on the Stock Now.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxPRGd5ODFMWkt4Mzl6R3FjYnJSUHpkNzNOTXRsSHBreHdfN2tNanh6c1h4THBOX0VPcTdJZEhheGJDT1ZTUmtEYk9ONE00aE4yemFlYjlHZTVlclhJYmRDVVlaZy1iZm9US0I5emNaa3gzbUo3VGhia3lSQjRteDk0QmNVczI2Q285bTBibENhTW1aVk5ieUg3b2RyZEFjQnZvUnI2VGRtS3BNNC1haWktWFZBMDBzMnlFSFBhcldCOElSQUhBQXJTeGdHSXM4ekRHSVdiNw?oc=5>

### Nvidia Stock (NVDA) Sinks to 52-Week Low, Erasing All the Gains Since CEO Jensen Huang Returned
- Summary: Stock fell to 52‑week low, wiping out gains since CEO return.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNdXNCYzJuZms5UjJNUVgyX0xWel9fNEhwMkVsMGJWQndNSWlxMzdmYXlDS2NpY0N5MGtGSERkTXE2Q1FSRE90MmMtdTUtdmZjcDk5ZEV0dU1KVXlyZHBibEhOOUdhTmY4bEZ0T1llbmpUWU9lRi1naDlzVjJFTl9nNkoxYTNnLWpZc08tbHA2T0Q0V2JNcFRYRVlsMVVQYjZKeWtTanliNFhZTEdsMlIwaWlQRmVZWHZBT09sLVlKNA?oc=5>

### Nvidia Is Now Down More Than 50%. History Says This Is What Happens Next
- Summary: Stock down over 50%, historical pattern indicates further decline.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNNXhrLUdXX1F3cTVWUzFhWmh2VEtLczB4S3ZRTnphc0Z4QmFNWERxdWdJU2V5VmVYaExOY21IT01mS3dVWjJTVnJkVmlFYWhUVE5EWE1vdW5Eb2hqdlowdkNOM082c25FS1F3clN3MFFNcThHSUp4c09WVzROOVdxc1NEdkVLMTNGaFZ2VXp2TzhZZw?oc=5>

## CATALYSTS

### Michael Burry Swapped His Last NVIDIA Puts for Long-Dated Calls. Today NVDA Stock Is Up 4%, Even as Burry Warns of an 'Extended Bear Market'
- Summary: Burry's trade shift and stock rise indicate market movement.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwJBVV95cUxQbWZXeHlMYjdZMDYyS2c4cnV3NWFTcWp0cG83Z3VUSHdsbS1KRWItUkFGZl9EcFVIR21Yd1RweVpGRWNEUXdXQzRlQThuQVhKVEF4LTRodjZxbmdDRFcyclNleFo0cXBPck1vSkJzRkI0YTQwcTUzQ0JLWmtuUnZRb0R3MkIyZmZ5NnZ6dmR6NUJ5QkYtOHA3NUVEekM0SklLdGU5MGJvTjZJa2l3TVQ2ZWlscG0zSmN3NXdnSmZ5eE9qWGI1NXJ6TmFmQlkxd1dmUGtoSUt2RjJraXlURng5cEJTbzJyUFAwUVgwcnNfT0tnejNWbkhtdEhnOGlFUDB1S3E2cUhQa056OVE?oc=5>

## RISKS

### Nvidia Stock Hits New Lows Amid 30% Drop In 2026; Is Nvidia A Buy Now?
- Summary: Nvidia shares fell 30% in 2026, raising buy concerns.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxPY0E1S0FhYlM1WHVGb2dWNTdFcVNkbDhHdjIzZzIxeC1wNnpvQ284TG5kOE1JRXhFN3REVDc1WXYzSU5taktqRHhCMDU5Sld6cTFEa1Mza0RqeHAyUGRVNE5oMXRqTExDSVpWbE15UFA4RG9zTEk2VlE2SktqVVQ4eg?oc=5>

### Nvidia: Indicator? Bargain? Falling Knife?
- Summary: Uncertain signals suggest potential downside risk.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxOcVNUNGUzV2lWb3o3R1F5SVJyZ0Q1S056akEybEtlOGNpcWtmbUhOLUp2WGx2RUluckVXWFMzMDdVZUsyaTc4SjFlcGNTTERadEw5UHFCd2NVdmd0ejNDRHd1TjdMY1MxbTRUSG5iMkZGQ0xmT0UxLVlValo1NTlsVjFkcVZwQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **13.28** | **11.12** | **12.01** | **103.20** | **2,958,719,975,424.00 USD** | **-30.36** |
| AMD | 97.10 | 10.90 | 66.30 | 44.70 | 752,144,613,376.00 USD | 117.26 |
| AVGO | 38.53 | 15.32 | 27.43 | 96.70 | 1,721,752,879,104.00 USD | 6.46 |
| INTC | N/A | 2.48 | 15.57 | 20.90 | 285,149,757,440.00 USD | 43.80 |

Peers fetched as_of: 2026-12-16; NVDA reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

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
- Filing date: 2026-12-09
- Revenue (latest available single quarter): 115,844,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- Net income (latest available single quarter): 65,287,000,000.00 USD; period 2026-07-27/2026-10-25; fiscal year/reporting period 2027/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMitgFBVV95cUxQWUJidEI1YXhmMVlrWXNTRWZqRjZOczhHVW5QX0luaU1hNGRMWkcxWmQwai1xc1NRODJuSVNzbUFvRVJSMmRUb0FNX05ZNE81bFU0RzdMakRGQ3BOV1ZTYktoVzhCMUFDNVp4cnc4ZkJzT01MaHl1ZjdDdklqOUJrU2pRdE94T1VWNV9uRnk1eGdtbktVekZwZ1QzYTVrZzdaX083MWhwUlFtbG9hcW12X1RaWGVfZw?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxORk1FZm5WbmdkWGRaUnk0Y2dzSFpUMVBrOWZ4d0c5S3dNdUZ5X3Z3enFHRkZJek5xSno3WUhkaEFYVTVoazhveVRLbGVkdmFNSUtCRjE3STdmUjZ1VDNQZWJhcXpVTkVPcjRKcF9FeHphZUlKMXpxUGZaZG50M3pCdUo4bEpSZlFmSWFqR1lQcm1wRWFKaC1nNFFhODhxdkNKeU1LY0Z5OU9pRlRDbi1tYjhvbjZtaGhHVlNOdjFERV9ZU19KN3MxMDg2dkltSXRFN1RpUQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOYktYd0VMZndYSzlOdDhNTWZUdTQzQUIzbkF4bEYxdlc2ZVZjclhfVTRvSzJvMVN2MkJ1N1BfV09aSE5HcUxvMm9ybndVdHFNNUhPa05LR19RVG5aM2JwX1ZEMkFrOXEtSmFTY280OGl4SWxITm8tT2hzZmtaRlNLQ01Wc1hZQUd6dDhqVUQ2OU93cWFuUjVudmNxM0F5OFQtcUE?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxNZUlkTUdRamRNRmJ2ZnB4ZXpzSGVyQ0twVThFTG5VUjJWNzR1dEZhakIyTjN6dEFFVEppNk9uNXNKNnU5NlNzbExCc2syWXB6UUJLa09hcVltUkthRDRsVnZ4bzNHLUpSU3drUnhPTk5WY0tQaC1xYjB5ckJnWTVnTFM1dGlkbm1CY2F0T0RCQnlVZERVVl9fbjQtV0Y3ZjBhRWl6aTNTWVVyX05RMXFiTjFtQ015Zw?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxPRlB5ejVkRE5SZE1NQVlTRmlBb1ZvUkJrMTFHNmdBdTJtb3lVTGt5MkZaa2w4LTZmMVNwRGNLenpua0VFX24zRFVhTlhtU2JMMjV3QXJ0VVY1ZmJVeGxLNDA0RHhmTmtpS1FGVDlJUDNzYzE1Q1RvWUdnaEhYR2hRMHFWMWZDSEhDNWxsek1KbkF3WV8zNjkxd2N6d3JaX3pTN1VrVzBUZThqc2I4M2dhMWZ4NldPcmNyemp3T0ZYRlpFelVzMnB0dU16S1UxTXlRR1F2XzRsVk0xNktuZkV3?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxQWXluUExab2hTVVNHTXRta2t5U05iRFhpbVF1WEFmZUh1WnY3NVowSlU3d2JhZVotcUo0RzBEcG40MHdPRHRfeFdkNnFRTTFjY3YyWVp4RGpsME95cFhBSzFPVkJONmt0dDNjSE4ybFl0eENyZmRUN1BqRDc5Z0c0ZDZMYzlkSzlMTlRQVHYweHYyMG01bWtSSnJBYVI5b09JNVllN3N1cS1PeUZwYmRjYVdjNEpPanFibVhyaWRnSGc2cHc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQRVBVZTA4d0FMZFE2TFh1dGFXa01VdTJFdVpBbExjUWdVSWNuRlRsS2Q3VEFaSlZZcVdTTE9nM2plZktIQkVIcksxekZMWFhxczVKOWw1R0IzX3dGQ3NKLVd5N3RodlBYcGd3aVdNZUVCN0Q2aC1QSnVJNlBudUdDZ3hRUmpXNGR1MEhiSDF0OU1SdExoUUdrZTF4SzNSZHliWTRLdF9BNEJoeE85Rm04cEphVnIwNTVySHh1SQ?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxNajhTTll1MFRGMC1RaEhrdUtGSDVHNG5QY0NaU1phQkIzYndyZDAwdXY2R2dRT25uaUpaMlBIa29ZZ1ZEWV91WVJtZkMxZFlwMTVoTjVFUURMaDRGT2J0SFBUdVF1X0liVUFLSWJVV2VZWVBaMVFRMGlEZGtNeTl2LXlzSkNxdGlFV3RmUm82aEhEbFM5cnBzSXlmaWxRUGZPSVV4OTllZEtNQkFYaVA4RlN4eFlXYlRmUWtQeHlqWkE1VXVxMGxfT3R4YWlFaV95anJobDBwSnJtOWdqdFRUdA?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFA0MnJmOUx5SC1EenZhcDVLTVFpNTJEclJFUGxlZkhnS2xZNFRZT3lQS2JnOU1NRlRHbE5WR2VRcUVSQkdnNmxfMkdGVFZyRERWZk14OHV3aGJ3VVNySmdxcm5YbTllSklXYVAyOF92alpwRnhCd210VDVMN2NBQQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxPRGd5ODFMWkt4Mzl6R3FjYnJSUHpkNzNOTXRsSHBreHdfN2tNanh6c1h4THBOX0VPcTdJZEhheGJDT1ZTUmtEYk9ONE00aE4yemFlYjlHZTVlclhJYmRDVVlaZy1iZm9US0I5emNaa3gzbUo3VGhia3lSQjRteDk0QmNVczI2Q285bTBibENhTW1aVk5ieUg3b2RyZEFjQnZvUnI2VGRtS3BNNC1haWktWFZBMDBzMnlFSFBhcldCOElSQUhBQXJTeGdHSXM4ekRHSVdiNw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNdXNCYzJuZms5UjJNUVgyX0xWel9fNEhwMkVsMGJWQndNSWlxMzdmYXlDS2NpY0N5MGtGSERkTXE2Q1FSRE90MmMtdTUtdmZjcDk5ZEV0dU1KVXlyZHBibEhOOUdhTmY4bEZ0T1llbmpUWU9lRi1naDlzVjJFTl9nNkoxYTNnLWpZc08tbHA2T0Q0V2JNcFRYRVlsMVVQYjZKeWtTanliNFhZTEdsMlIwaWlQRmVZWHZBT09sLVlKNA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNNXhrLUdXX1F3cTVWUzFhWmh2VEtLczB4S3ZRTnphc0Z4QmFNWERxdWdJU2V5VmVYaExOY21IT01mS3dVWjJTVnJkVmlFYWhUVE5EWE1vdW5Eb2hqdlowdkNOM082c25FS1F3clN3MFFNcThHSUp4c09WVzROOVdxc1NEdkVLMTNGaFZ2VXp2TzhZZw?oc=5
- https://news.google.com/rss/articles/CBMiiwJBVV95cUxQbWZXeHlMYjdZMDYyS2c4cnV3NWFTcWp0cG83Z3VUSHdsbS1KRWItUkFGZl9EcFVIR21Yd1RweVpGRWNEUXdXQzRlQThuQVhKVEF4LTRodjZxbmdDRFcyclNleFo0cXBPck1vSkJzRkI0YTQwcTUzQ0JLWmtuUnZRb0R3MkIyZmZ5NnZ6dmR6NUJ5QkYtOHA3NUVEekM0SklLdGU5MGJvTjZJa2l3TVQ2ZWlscG0zSmN3NXdnSmZ5eE9qWGI1NXJ6TmFmQlkxd1dmUGtoSUt2RjJraXlURng5cEJTbzJyUFAwUVgwcnNfT0tnejNWbkhtdEhnOGlFUDB1S3E2cUhQa056OVE?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxPY0E1S0FhYlM1WHVGb2dWNTdFcVNkbDhHdjIzZzIxeC1wNnpvQ284TG5kOE1JRXhFN3REVDc1WXYzSU5taktqRHhCMDU5Sld6cTFEa1Mza0RqeHAyUGRVNE5oMXRqTExDSVpWbE15UFA4RG9zTEk2VlE2SktqVVQ4eg?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxOcVNUNGUzV2lWb3o3R1F5SVJyZ0Q1S056akEybEtlOGNpcWtmbUhOLUp2WGx2RUluckVXWFMzMDdVZUsyaTc4SjFlcGNTTERadEw5UHFCd2NVdmd0ejNDRHd1TjdMY1MxbTRUSG5iMkZGQ0xmT0UxLVlValo1NTlsVjFkcVZwQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
