# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:11:18.968061+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 6, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 6 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 41.67%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 93.4700 |
| Return 1D (%) | -1.5276 |
| Return 1W (%) | -1.9511 |
| Return 1M (%) | -0.3731 |
| Return YTD (%) | -5.1875 |
| Return 1Y (%) | -5.7910 |
| Annualized volatility (%) | 26.1854 |
| Beta vs SPY | 0.4267 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | -0.0970 |
| Downside deviation (rf=0, %) | 19.8137 |
| Sortino (rf=0) | -0.1282 |
| Historical VaR 95% (1D, %) | 2.5277 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2588 |
| Tracking error vs SPY (%) | 26.8818 |
| P/E (trailing) | 15.98 |
| P/B | 3.57 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 12.09 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 91.9121 |
| Close vs MA50 (%) | 1.6950 |
| MA200 | 95.8818 |
| Close vs MA200 (%) | -2.5154 |
| RSI (14, Wilder) | 51.4735 |
| MACD (12,26) | 0.6156 |
| MACD signal (9) | 0.3066 |
| MACD histogram | 0.3090 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 93.4700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.5276 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.9511 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.3731 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.1875 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.7910 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.1854 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.8137 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1282 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5277 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2588 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.8818 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4267 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0970 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.0930 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 15.9778 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 51.4735 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3090 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.6950 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -2.5154 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Charles Schwab (SCHW) Hit By Another Thinkorswim Outage, Is The Stock Still Cheap?
- Summary: Repeated Thinkorswim outages raise concerns about platform reliability and shareholder value.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPRm1WZWtFSjRReDg3TzJQWWR1Vmd2MHA2b2Z4UEgzRnljVUtQcHpBeGtMMlhBeXJQRlhOZ0RsdzNwMDVZaHNYWWtlYU1GcUY0SFNxQzhncnR5MXJwU2liWUNqVzF6bzVZcnhTZzhuTVNNVFUwNW1OUDlObV9CN3FyQmNFNHZ1MjIwdHhYLVpxMHR0T3J0dVpxSldBZ0g?oc=5>

## CATALYSTS

### Charles Schwab (SCHW) Stock Looks Like A Bargain On Earnings Power
- Summary: Charles Schwab (SCHW) Stock Looks Like A Bargain On Earnings Power
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQcXJhRDQ4VkJTcHdMU3k3bnNkNEpZYTBHR0RKZ3hzWS1FS1lJWkExWlJTck1DSVN0TjJicS1CNF92T0JSNXFBZ2x5UDg5eGFNb0ZhTEZ2T0QzN2lCdUJsclFiLU1nTXZXQkx2aHgxRVd5RE9lMGVNNkNEVU1ERVJhSVNGMFFETHhuajMxZ3NtRk5ZdXM0SWNYb1BuSGQ?oc=5>

### Charles Schwab Stock And 2 US Financials With Earnings Tied to Interest Rates
- Summary: Charles Schwab Stock And 2 US Financials With Earnings Tied to Interest Rates
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxQZWk5YUF6azM5NnJ3ZnJqSXlEX1ljQzNBMjVhS3ZDTVF3TTk0eDIweHVySkFtM1BvdVpUaXpRZXNOZGNZSHpPTTYtMUdRS0Nlb0ZPZEFjY1V5c2haUGRpcXhQVDFPeFAtVFJxWUJHM3FKTEJDNGNVV3VPSzc1NzFZcFhLMG9FLUZuc29qeHk4M3BDYzlCTlR1eVo3VW44RDRZaFdqQWluWE5IdW1keEpsWmQ2YktidVU0UVVuNm9DNEs3RlVoaFlmbl9wTWNIWVJDNDRHMnBWWXRzVjJS?oc=5>

### Charles Schwab (SCHW) Up 0.2%: GF Value $93.58 vs $95.54
- Summary: SCHW shares rose 0.2%.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPc0RhUW5qbUl6UnRPSkhJUGlTSDkxZ201Y3czRUdQT2N1T3BxckVTNGpnU2dxMklBb00zbkpZdFlRQ05RUkZGR3JmQ2NSRm9lZkk1MWk5T2JJMHlsQWdQZG1mMjV3R3J2cDhxSVBINk5JRGJZSVpYMGc2SWdIaFFxX09WRW8wTGtHSTUzRVU1bw?oc=5>

### Charles Schwab (SCHW) Stock May Be 30% Undervalued After Platform Restoration
- Summary: Schwab’s stock may be undervalued by 30% following platform restoration, suggesting potential upside for investors.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxNcTNmSmNuTDB6Uy1EbFdhUWM0NUlYdkVGOExDZmRqWThyYTg2cDI4Q2FKRExfOFZ2aGViSWV4dnY5LURHZzBqNjI0MTNMT1FiNW9YRjJxWi1OWE9xdk02alBvRXN1MzRNRm1VT2pna1RiZnJCOWxHM2xXOEg5b1lHRmNKd0RuaHdRUk5zXzZMME9HTWxlbTJXZlg2cW1rdWgxME9kVE96em5weFpDRWJrRkxuLWJBVGg3Y05ZajRYZkN5QjZsQnhId1M5X2NHWHpSOVY3UG12OGlCTmIxb1E?oc=5>

### Charles Schwab (SCHW) Short Interest, Short Volume & Money Flow
- Summary: Short interest and money flow data indicate current market sentiment toward Schwab shares.
- Date: 2026-12-25 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiVkFVX3lxTE5NemRLOG9XRjUwT2k1N2ZQbExKcTFFeTVleWtGUHV5bnpJMHNyMU9ldmVITzA4dkVCYmVwZkFTMnI1V3N1Q292akxSdkk5OHZXSHAyQ0JR?oc=5>

### Charles Schwab Warns Stock Market Investors to Expect Less in 2027
- Summary: Schwab cautions investors that market returns may be lower in 2027, signaling a potential downturn.
- Date: 2026-12-27 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOQzVUaUhUck1CMG93Ny1OSXJDMjZjUFpJZlI1cE1EanJyOGpydUVIMUVWWWJsZjZ5ZUYtVTRCMzNJLU9qS0pvMlpuNkFvOVo3b3RTSnhxaGZUeDZYQUFSdE9tdHhMV0lZRWVSd3JyLVA4ck41a3M3SGU2Nk5KbDkwd1duQXdiMEg0SGpGV2N6UWlIU0xGT05idTl1bU10eHc?oc=5>

## RISKS

### Charles Schwab (SCHW): Exited Over Deposit Impact Uncertainty from Financial Agents
- Summary: Schwab reports uncertainty over deposit impact from financial agents, signaling potential liquidity concerns.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQdnBIbjE3TnZBRm1YdkY4aWs1cWlETlBRd1BlamZwYUNWa0JxZkdUNXc2ejVrODByU0tUd1JFenFwY2U5MHhscVlaUHhsamR2WkJzZEcxZ0FacUhrdDZTU3FDTDZPS2VhSlpQN1hqWGtuQmhfWDBETjFaUGRsQXo2M2pmV1MtbmpNSUxMNVN4NzZJS21rTHl1Q0Zzd2w?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **15.98** | **3.57** | **N/A** | **16.90** | **161,329,938,432.00 USD** | **-5.79** |
| IBKR | 30.61 | 5.85 | N/A | 13.50 | 136,631,025,664.00 USD | 23.97 |
| HOOD | 32.39 | 6.33 | N/A | 11.80 | 63,286,525,952.00 USD | -39.13 |
| LPLA | 14.16 | 3.33 | N/A | 17.80 | 19,235,055,616.00 USD | -31.07 |

Peers fetched as_of: 2026-12-30; SCHW reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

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
- Filing date: 2026-11-06
- Revenue (latest available single quarter): 7,171,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 2,906,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/316709/000031670926000038/schw-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxPRm1WZWtFSjRReDg3TzJQWWR1Vmd2MHA2b2Z4UEgzRnljVUtQcHpBeGtMMlhBeXJQRlhOZ0RsdzNwMDVZaHNYWWtlYU1GcUY0SFNxQzhncnR5MXJwU2liWUNqVzF6bzVZcnhTZzhuTVNNVFUwNW1OUDlObV9CN3FyQmNFNHZ1MjIwdHhYLVpxMHR0T3J0dVpxSldBZ0g?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQcXJhRDQ4VkJTcHdMU3k3bnNkNEpZYTBHR0RKZ3hzWS1FS1lJWkExWlJTck1DSVN0TjJicS1CNF92T0JSNXFBZ2x5UDg5eGFNb0ZhTEZ2T0QzN2lCdUJsclFiLU1nTXZXQkx2aHgxRVd5RE9lMGVNNkNEVU1ERVJhSVNGMFFETHhuajMxZ3NtRk5ZdXM0SWNYb1BuSGQ?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxQZWk5YUF6azM5NnJ3ZnJqSXlEX1ljQzNBMjVhS3ZDTVF3TTk0eDIweHVySkFtM1BvdVpUaXpRZXNOZGNZSHpPTTYtMUdRS0Nlb0ZPZEFjY1V5c2haUGRpcXhQVDFPeFAtVFJxWUJHM3FKTEJDNGNVV3VPSzc1NzFZcFhLMG9FLUZuc29qeHk4M3BDYzlCTlR1eVo3VW44RDRZaFdqQWluWE5IdW1keEpsWmQ2YktidVU0UVVuNm9DNEs3RlVoaFlmbl9wTWNIWVJDNDRHMnBWWXRzVjJS?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPc0RhUW5qbUl6UnRPSkhJUGlTSDkxZ201Y3czRUdQT2N1T3BxckVTNGpnU2dxMklBb00zbkpZdFlRQ05RUkZGR3JmQ2NSRm9lZkk1MWk5T2JJMHlsQWdQZG1mMjV3R3J2cDhxSVBINk5JRGJZSVpYMGc2SWdIaFFxX09WRW8wTGtHSTUzRVU1bw?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxNcTNmSmNuTDB6Uy1EbFdhUWM0NUlYdkVGOExDZmRqWThyYTg2cDI4Q2FKRExfOFZ2aGViSWV4dnY5LURHZzBqNjI0MTNMT1FiNW9YRjJxWi1OWE9xdk02alBvRXN1MzRNRm1VT2pna1RiZnJCOWxHM2xXOEg5b1lHRmNKd0RuaHdRUk5zXzZMME9HTWxlbTJXZlg2cW1rdWgxME9kVE96em5weFpDRWJrRkxuLWJBVGg3Y05ZajRYZkN5QjZsQnhId1M5X2NHWHpSOVY3UG12OGlCTmIxb1E?oc=5
- https://news.google.com/rss/articles/CBMiVkFVX3lxTE5NemRLOG9XRjUwT2k1N2ZQbExKcTFFeTVleWtGUHV5bnpJMHNyMU9ldmVITzA4dkVCYmVwZkFTMnI1V3N1Q292akxSdkk5OHZXSHAyQ0JR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOQzVUaUhUck1CMG93Ny1OSXJDMjZjUFpJZlI1cE1EanJyOGpydUVIMUVWWWJsZjZ5ZUYtVTRCMzNJLU9qS0pvMlpuNkFvOVo3b3RTSnhxaGZUeDZYQUFSdE9tdHhMV0lZRWVSd3JyLVA4ck41a3M3SGU2Nk5KbDkwd1duQXdiMEg0SGpGV2N6UWlIU0xGT05idTl1bU10eHc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQdnBIbjE3TnZBRm1YdkY4aWs1cWlETlBRd1BlamZwYUNWa0JxZkdUNXc2ejVrODByU0tUd1JFenFwY2U5MHhscVlaUHhsamR2WkJzZEcxZ0FacUhrdDZTU3FDTDZPS2VhSlpQN1hqWGtuQmhfWDBETjFaUGRsQXo2M2pmV1MtbmpNSUxMNVN4NzZJS21rTHl1Q0Zzd2w?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
