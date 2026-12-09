# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:51:18.141339+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 11, 'unknown': 0, 'irrelevant': 12})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 3, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 14 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 20.0%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 59.4600 |
| Return 1D (%) | 0.8138 |
| Return 1W (%) | -2.5565 |
| Return 1M (%) | -6.2293 |
| Return YTD (%) | -36.5828 |
| Return 1Y (%) | -38.5680 |
| Annualized volatility (%) | 35.4855 |
| Beta vs SPY | 0.3562 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -1.2014 |
| Downside deviation (rf=0, %) | 25.6450 |
| Sortino (rf=0) | -1.6623 |
| Historical VaR 95% (1D, %) | 3.2526 |
| Historical ES 95% (1D, %) | 4.9308 |
| Correlation vs SPY | 0.1518 |
| Tracking error vs SPY (%) | 36.4010 |
| P/E (trailing) | 17.04 |
| P/B | 8.34 |
| EV/EBITDA | 15.88 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 15.79 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.43 |
| MA50 | 64.3162 |
| Close vs MA50 (%) | -7.5505 |
| MA200 | 78.8959 |
| Close vs MA200 (%) | -24.6349 |
| RSI (14, Wilder) | 42.6579 |
| MACD (12,26) | -1.4877 |
| MACD signal (9) | -1.7259 |
| MACD histogram | 0.2383 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 59.4600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.8138 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -2.5565 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -6.2293 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -36.5828 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -38.5680 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.4855 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.6450 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.6623 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2526 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9308 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1518 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4010 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3562 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.2014 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.7854 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.4340 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 17.0372 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 42.6579 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.2383 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.5505 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -24.6349 -> Clearly below the moving-average trend level.

## TAILWINDS

### Netflix (NFLX) Stock May Be 32% Undervalued On New Film Label Hires
- Summary: New film label hires suggest potential upside, indicating undervaluation and growth prospects.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPQUlCTU5oYjBIb2R6Z3pBWHQ5NGpLa3hlTWhfdG5mYkFPQmRsdjdlMVJ1ZWRKQ0xfRm1aVWgyYzh6VUFqbmJybThmbXlhX3FXLVk5Ty1WdVZvTjZKb25qTEpxYllVM2JLbzBOcjhkc2FDc0hoQ1hMSjBJVnFZZ3d3LU93Tm43TUFjQXJvSUxiWGRSeTV4?oc=5>

### Can Netflix Stock Bounce Here As Growth Slows?
- Summary: Questioning whether Netflix can rebound amid slowing growth trends.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOXzZnWGdETl8wYnF4MHVWVTZqTnIyTm5yaTQ2YVRqMjlwZkpBVU4zOERhcHA2NUZkbVpORVk1aUZ4bXFuc3REamJtYTNUaGRUMk5LNXJoalkzQzBGUGJzZ3NrLURpdk53aDlUeHVhSTBmRi1aUm5ENmZlWHNwdklTcldEUXNUaEh1a1NKQW1WYmpzdWJpN0pMVWxnVEd5OF9mbWc3VnZyS1g3QQ?oc=5>

### Netflix Is a Once-in-a-Decade Opportunity at This Price
- Summary: Claims Netflix offers a rare investment opportunity at current valuation.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOOGlid3dPcllPZnhTdE9teXpxdFJUdzlmUEh0NFY0UnJoWXVsNzhDbkFBenV4eEZ0SFgyZ0dIakhwQ1ZaU1dtamdtMXFvTjBjTUkwaUw0VDdnYmdKTXNpTzhMb1c0VTdqZ0Q0Q0lrZ0I5em96QVZLS2NzdjRwS0dCWmtNT3Y2UksyMGJrZTBqYk90SzF0WGtCckM5bmY2OVNSZ3BfVQ?oc=5>

### Is Netflix Stock Ready For Single-Digit Growth?
- Summary: Speculation on modest future growth for Netflix.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5>

### Ad Growth Plans Could Be A Game Changer For Netflix Stock (NFLX)
- Summary: Netflix plans to boost ad revenue, potentially improving future earnings.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQUl9lSENTZ21RTDY4dWNHU0VHcHVJUkFLMTBScTVWbVN1cUYtc2plQUx0ZnRoSi1qemVIX2xaQ1N1aVNneVlXTlAydjZZMXZfRnVvdXktRnF1cmw0US13SjVqLWpfQWpnVC1sY1RWNGY0QkdzUTJ2Uzg2TFVoNXJNMEJZQjlGWDB5RTVsWkZBdTVWRzBZRWFMTGdB?oc=5>

## HEADWINDS

### Netflix Stock Is Down 45%. Is It Time to Press Play?
- Summary: Netflix Stock Is Down 45%. Is It Time to Press Play?
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPckhXbTd4MVRtNFZqR3EyZkhQQlFIVVhZYml1N3FnbnhMWHpLYkY3V3J0WDRJME9qZ1hIeGs0ZlBGXzEwakZlakw3SzEwUnF6RThtQVhhZk9YdWVOaUs4UGUxVG9KUExiYTRlNnY5eGJ2aEkzSjlyNkRwV3NJcmZCbDE1WnlpYU85bnRHQV9HUWhGQnpaWlBN?oc=5>

### Netflix (NFLX) Suffers a Larger Drop Than the General Market: Key Insights
- Summary: Stock underperformed market, signaling potential weakness.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQTnhvSHVhdVp0bGx1SEgzQm12ek9mMEdOdDhBdnhMYUtHd2VKUTFPeXJ5cnpPUnh1TW41UGVVZ3hDaS1tSUJTaTVmX1dpWWpFSktxRDdyT0g0aHJBVzhDVU1hMERqN3JLbVVIbXVnMWpYLWg1eGpXRmsxXzRrbWk3S09iTlE2R0N1Q0FubU9EX0Y2bW1wY29xMkFkVC1RZw?oc=5>

### 3 Movie Theater Stocks to Buy While Netflix (NFLX) Wallows
- Summary: Commentary suggests Netflix is underperforming compared to movie theater stocks.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE9heUVReGJmWW52VUlaYjBaQk03OHlqWGVNdERObXp2WXMwOGFVNVFiQXh6ZXV2Qm9US1h2d3RFNl9MV3dhVW1BMF96bHNtSndfSV9nSEZxMmY1NjRRME54OUNET2d1eGQxVXVpS3FISlJKVmo0ZEFQOFgyLVJzT0k?oc=5>

### Netflix’s Ad Revenue Missed Its Own Forecast. Sarandos Says 80% Growth Is “Not Too Bad”
- Summary: Ad revenue fell short of expectations, indicating weaker performance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNY0tma3VoSUlQNENLd0gyUFN3VzZ6VVhEVlhqX1NqYm1TUks5QTRoajl4WGpaanBFNk5iZmk0M2lINEt4R0RtOVFUbjZnMEg5NnNCd19OaWEwNkN2MjhXbHNyeXp0a2hfOG5FMXlGdnNpTVRmYnZhaTNQcklXeWo1ZndpVmN1cS1lZW5NMUZIcWhMbXJMYzhQc24tSHQwYkpyZVYtOTZsWUZXOHF1eTNXVERvYkFoQTdqNm5RTk4xYkQ2NGJo?oc=5>

### Netflix Stock (NFLX) Gets a Hold Rating from Stifel as “Better U.S. Content Execution Will Take Time”
- Summary: Stifel downgrades Netflix to Hold, citing content execution delays.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQN2pMS0Rpc21ZQkFtRl80X2lHOXNtOFVxVVg0V3RCVE90am5MN1Q2N0dDd25qU3FVMEdSb2VmRXBkTDdEcHljT3VlYnBHY2Uyam9rZ1hPajdoa2xoV1NoZ3hQMVQ0NjFPSFNwMGNkakt3amlGR3RTeVVtQmw5LUZyUzM2c29IbDY3ZlhIOFp3QmpCVHlLQ2RmTExCdUxlMFBJNkNvTW5qVmFzeXhNelNEWDIzNHhyWHFLVmZaVkU4dGtQemJQ?oc=5>

## CATALYSTS

### Netflix (NASDAQ: NFLX) Stock Trades Near A Decade-Low Valuation As $4.8B Buyback Signals Management Confidence
- Summary: Netflix (NASDAQ: NFLX) Stock Trades Near A Decade-Low Valuation As $4.8B Buyback Signals Management Confidence
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxQOE9mcW81VUYtR0FGYzhjUFBPcEdlQ2pKbzRUN1FqRU93ZUxMYWNBYkFRVllMZ1JsdlZjZU0ybHRqZWF0RTc3WW1rQUxUY1BRbUx5QVRtZVRXY1B3UlB2UmxGbjRQb01YRHI3eDZ2LXR5WUdwM200Q0Q1a19TVEVWMzBoVkRfYk52dUVzdWZMaUVIZjRSdUZoakNVRE44TkNLS282NE84OUpUNzctYW9MMlpIMTU1eGdscjNwQlhRN1pkNV9qRWhJdzBfeEVCeUJlMUNUV195Q3hhY0xkd3g0OXAxazNucG9HWkdV?oc=5>

### Netflix CEO sees long runway for double-digit growth, margin expansion with streaming (NFLX:NASDAQ)
- Summary: CEO projects sustained double‑digit growth and margin expansion via streaming.
- Date: 2026-12-07 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNalVMRThsLTZmNmdOSFNUa1hrdTNIakRIWS1lXy1CWU9XVjhPY2VxZy1sNV9ZTHVJb1JaSUFoOEdnMWd3VzVLUVpSdms4aHRibkdIckpsRWpkeVoxZENwWmhvV0dyR3NpQmdTV1d0ZjJ5Y0xPbTRraVpZMmZRaXRkamlidHd2MHp6M2s5NkZYYVdPQW5mLVJLaWs3UXlCekdmM3BBMVJjaWxoRGN4VzQ4ZFIxTnhtMFZYRVdFOTU4Zw?oc=5>

### NFLX Stock: Netflix Reportedly Recruits ‘Barbie’ And ‘Sinner’ Producers To Lead New Film Label
- Summary: Netflix hires high‑profile producers to launch a new film label.
- Date: 2026-12-01 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **17.04** | **8.34** | **15.88** | **11.80** | **244,162,134,016.00 USD** | **-38.57** |
| DIS | 23.59 | 2.07 | 12.22 | 15.50 | 227,287,531,520.00 USD | 25.43 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 7.96 | 1.05 | 5.27 | -6.10 | 96,977,977,344.00 USD | 15.20 |

Peers fetched as_of: 2026-12-08; NFLX reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-19 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilAFBVV95cUxPQUlCTU5oYjBIb2R6Z3pBWHQ5NGpLa3hlTWhfdG5mYkFPQmRsdjdlMVJ1ZWRKQ0xfRm1aVWgyYzh6VUFqbmJybThmbXlhX3FXLVk5Ty1WdVZvTjZKb25qTEpxYllVM2JLbzBOcjhkc2FDc0hoQ1hMSjBJVnFZZ3d3LU93Tm43TUFjQXJvSUxiWGRSeTV4?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOXzZnWGdETl8wYnF4MHVWVTZqTnIyTm5yaTQ2YVRqMjlwZkpBVU4zOERhcHA2NUZkbVpORVk1aUZ4bXFuc3REamJtYTNUaGRUMk5LNXJoalkzQzBGUGJzZ3NrLURpdk53aDlUeHVhSTBmRi1aUm5ENmZlWHNwdklTcldEUXNUaEh1a1NKQW1WYmpzdWJpN0pMVWxnVEd5OF9mbWc3VnZyS1g3QQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOOGlid3dPcllPZnhTdE9teXpxdFJUdzlmUEh0NFY0UnJoWXVsNzhDbkFBenV4eEZ0SFgyZ0dIakhwQ1ZaU1dtamdtMXFvTjBjTUkwaUw0VDdnYmdKTXNpTzhMb1c0VTdqZ0Q0Q0lrZ0I5em96QVZLS2NzdjRwS0dCWmtNT3Y2UksyMGJrZTBqYk90SzF0WGtCckM5bmY2OVNSZ3BfVQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxQRF9BQmpqQUZBb2FCcE9lcDFTUlN2amtNeXgtWks0anN3WV8zZEtjWmJNdlVodzJBMUEtRVo0c21yVllZMmFRb2VLSlUzSjBYVjQwVGl2SzNVYk1kd2pfclRTRFBIaFhFN0NpSjBXQXdTa0t1eU5nd0NmcDVCMjVxUWhwUVlSTk1pNXF1RWt2eVpFWUJhckx4WXU5WDNaaUgyUVpONDhmeHZJQnM?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQUl9lSENTZ21RTDY4dWNHU0VHcHVJUkFLMTBScTVWbVN1cUYtc2plQUx0ZnRoSi1qemVIX2xaQ1N1aVNneVlXTlAydjZZMXZfRnVvdXktRnF1cmw0US13SjVqLWpfQWpnVC1sY1RWNGY0QkdzUTJ2Uzg2TFVoNXJNMEJZQjlGWDB5RTVsWkZBdTVWRzBZRWFMTGdB?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPckhXbTd4MVRtNFZqR3EyZkhQQlFIVVhZYml1N3FnbnhMWHpLYkY3V3J0WDRJME9qZ1hIeGs0ZlBGXzEwakZlakw3SzEwUnF6RThtQVhhZk9YdWVOaUs4UGUxVG9KUExiYTRlNnY5eGJ2aEkzSjlyNkRwV3NJcmZCbDE1WnlpYU85bnRHQV9HUWhGQnpaWlBN?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQTnhvSHVhdVp0bGx1SEgzQm12ek9mMEdOdDhBdnhMYUtHd2VKUTFPeXJ5cnpPUnh1TW41UGVVZ3hDaS1tSUJTaTVmX1dpWWpFSktxRDdyT0g0aHJBVzhDVU1hMERqN3JLbVVIbXVnMWpYLWg1eGpXRmsxXzRrbWk3S09iTlE2R0N1Q0FubU9EX0Y2bW1wY29xMkFkVC1RZw?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE9heUVReGJmWW52VUlaYjBaQk03OHlqWGVNdERObXp2WXMwOGFVNVFiQXh6ZXV2Qm9US1h2d3RFNl9MV3dhVW1BMF96bHNtSndfSV9nSEZxMmY1NjRRME54OUNET2d1eGQxVXVpS3FISlJKVmo0ZEFQOFgyLVJzT0k?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNY0tma3VoSUlQNENLd0gyUFN3VzZ6VVhEVlhqX1NqYm1TUks5QTRoajl4WGpaanBFNk5iZmk0M2lINEt4R0RtOVFUbjZnMEg5NnNCd19OaWEwNkN2MjhXbHNyeXp0a2hfOG5FMXlGdnNpTVRmYnZhaTNQcklXeWo1ZndpVmN1cS1lZW5NMUZIcWhMbXJMYzhQc24tSHQwYkpyZVYtOTZsWUZXOHF1eTNXVERvYkFoQTdqNm5RTk4xYkQ2NGJo?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQN2pMS0Rpc21ZQkFtRl80X2lHOXNtOFVxVVg0V3RCVE90am5MN1Q2N0dDd25qU3FVMEdSb2VmRXBkTDdEcHljT3VlYnBHY2Uyam9rZ1hPajdoa2xoV1NoZ3hQMVQ0NjFPSFNwMGNkakt3amlGR3RTeVVtQmw5LUZyUzM2c29IbDY3ZlhIOFp3QmpCVHlLQ2RmTExCdUxlMFBJNkNvTW5qVmFzeXhNelNEWDIzNHhyWHFLVmZaVkU4dGtQemJQ?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxQOE9mcW81VUYtR0FGYzhjUFBPcEdlQ2pKbzRUN1FqRU93ZUxMYWNBYkFRVllMZ1JsdlZjZU0ybHRqZWF0RTc3WW1rQUxUY1BRbUx5QVRtZVRXY1B3UlB2UmxGbjRQb01YRHI3eDZ2LXR5WUdwM200Q0Q1a19TVEVWMzBoVkRfYk52dUVzdWZMaUVIZjRSdUZoakNVRE44TkNLS282NE84OUpUNzctYW9MMlpIMTU1eGdscjNwQlhRN1pkNV9qRWhJdzBfeEVCeUJlMUNUV195Q3hhY0xkd3g0OXAxazNucG9HWkdV?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNalVMRThsLTZmNmdOSFNUa1hrdTNIakRIWS1lXy1CWU9XVjhPY2VxZy1sNV9ZTHVJb1JaSUFoOEdnMWd3VzVLUVpSdms4aHRibkdIckpsRWpkeVoxZENwWmhvV0dyR3NpQmdTV1d0ZjJ5Y0xPbTRraVpZMmZRaXRkamlidHd2MHp6M2s5NkZYYVdPQW5mLVJLaWs3UXlCekdmM3BBMVJjaWxoRGN4VzQ4ZFIxTnhtMFZYRVdFOTU4Zw?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNWHlnU1dJZHgtWnhwQjg1ZkR4XzdValZXRDY1RFl0azc2R1N5cnpNOXowa1l5SDZ6cTA4NWJrZ09iMkFHQUQ0SHkyMklWc29Kc3ZxV25od0ROSmZKX3Z3VWxXaHRUNGVmYUV5Um1HMVpFUE95anp5ZG9pLVN2TVNMbmtta1pJc1ljdTZ4NnpQd2lTd1pfR2t3SHIyVlBXNFNhVHNGVGxHV0NsblpISnJfUHdTdmM3R0tPcE11OXZ4bm5jaVFKNHhnZHFPNGNsVGpCZFBEYzFPeDdTdjZEUWVpelZOb2s?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
