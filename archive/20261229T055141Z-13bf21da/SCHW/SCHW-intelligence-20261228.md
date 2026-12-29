# SCHW Intelligence Report

- ticker: **SCHW**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/SCHW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/SCHW/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:58:01.199934+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 14, 'rule': 2, 'ai': 4, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/SCHW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 14 unique headlines; 7 named publishers; 1 exact duplicates; 14 HTTPS source links; largest publisher share 35.71%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 95.2000 |
| Return 1D (%) | -0.3559 |
| Return 1W (%) | 1.2335 |
| Return 1M (%) | 1.2120 |
| Return YTD (%) | -3.4327 |
| Return 1Y (%) | -5.3093 |
| Annualized volatility (%) | 26.2024 |
| Beta vs SPY | 0.4228 |
| Max drawdown (%) | -22.5253 |
| Sharpe (rf=0) | -0.0561 |
| Downside deviation (rf=0, %) | 19.8061 |
| Sortino (rf=0) | -0.0742 |
| Historical VaR 95% (1D, %) | 2.5289 |
| Historical ES 95% (1D, %) | 3.9438 |
| Correlation vs SPY | 0.2562 |
| Tracking error vs SPY (%) | 26.9358 |
| P/E (trailing) | 16.27 |
| P/B | 3.63 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 16.90 |
| Forward P/E (estimate) | 12.32 |
| Gross margin (%) | 97.51 |
| Operating margin (%) | 51.11 |
| Return on equity (%) | 21.11 |
| Free cash flow yield (%) | N/A |
| MA50 | 91.7624 |
| Close vs MA50 (%) | 3.7462 |
| MA200 | 95.8641 |
| Close vs MA200 (%) | -0.6927 |
| RSI (14, Wilder) | 58.6227 |
| MACD (12,26) | 0.6261 |
| MACD signal (9) | 0.1144 |
| MACD histogram | 0.5118 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'SCHW': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 95.2000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.3559 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.2335 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.2120 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.4327 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.3093 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 26.2024 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 19.8061 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0742 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5289 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9438 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2562 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.9358 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4228 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -22.5253 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0561 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.3168 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 97.5060 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 51.1070 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 21.1130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.2735 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.6227 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5118 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.7462 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.6927 -> Slightly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### What Charles Schwab (SCHW)'s Thinkorswim Outages Mean For Shareholders
- Summary: Service outages on Thinkorswim platform negatively impact shareholders' experience and confidence.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQZjJId19LcGVhdHNkX3JTSnlETTAyVDdRUlNEX1EzUnNuRjVKVFM1VFNrM1hSM2NLS3NXT3RCWWdUNDVoaGhyRThtdXVyY1dYNEM5Z0xHVE90LVZqTWRmQTBJM1pITDBGQ3ZnaVNZZnladEU3V3d2RE1abnUtdEg1LTRKalZxdFQ1SjZmRDFxZzZKMG9sT1Uyc3FLVXNiZGlxZzItX2I4MA?oc=5>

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

## RISKS

### Charles Schwab (SCHW): Exited Over Deposit Impact Uncertainty from Financial Agents
- Summary: Schwab reports uncertainty over deposit impact from financial agents, signaling potential liquidity concerns.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQdnBIbjE3TnZBRm1YdkY4aWs1cWlETlBRd1BlamZwYUNWa0JxZkdUNXc2ejVrODByU0tUd1JFenFwY2U5MHhscVlaUHhsamR2WkJzZEcxZ0FacUhrdDZTU3FDTDZPS2VhSlpQN1hqWGtuQmhfWDBETjFaUGRsQXo2M2pmV1MtbmpNSUxMNVN4NzZJS21rTHl1Q0Zzd2w?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **SCHW** | **16.27** | **3.63** | **N/A** | **16.90** | **164,315,922,432.00 USD** | **-5.31** |
| IBKR | 30.76 | 5.96 | N/A | 13.50 | 139,408,277,504.00 USD | 24.28 |
| HOOD | 32.81 | 6.65 | N/A | 11.80 | 66,483,269,632.00 USD | -37.50 |
| LPLA | 14.43 | 3.42 | N/A | 17.80 | 19,786,364,928.00 USD | -31.46 |

Peers fetched as_of: 2026-12-28; SCHW reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-15
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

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

- https://news.google.com/rss/articles/CBMipwFBVV95cUxQZjJId19LcGVhdHNkX3JTSnlETTAyVDdRUlNEX1EzUnNuRjVKVFM1VFNrM1hSM2NLS3NXT3RCWWdUNDVoaGhyRThtdXVyY1dYNEM5Z0xHVE90LVZqTWRmQTBJM1pITDBGQ3ZnaVNZZnladEU3V3d2RE1abnUtdEg1LTRKalZxdFQ1SjZmRDFxZzZKMG9sT1Uyc3FLVXNiZGlxZzItX2I4MA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPRm1WZWtFSjRReDg3TzJQWWR1Vmd2MHA2b2Z4UEgzRnljVUtQcHpBeGtMMlhBeXJQRlhOZ0RsdzNwMDVZaHNYWWtlYU1GcUY0SFNxQzhncnR5MXJwU2liWUNqVzF6bzVZcnhTZzhuTVNNVFUwNW1OUDlObV9CN3FyQmNFNHZ1MjIwdHhYLVpxMHR0T3J0dVpxSldBZ0g?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQcXJhRDQ4VkJTcHdMU3k3bnNkNEpZYTBHR0RKZ3hzWS1FS1lJWkExWlJTck1DSVN0TjJicS1CNF92T0JSNXFBZ2x5UDg5eGFNb0ZhTEZ2T0QzN2lCdUJsclFiLU1nTXZXQkx2aHgxRVd5RE9lMGVNNkNEVU1ERVJhSVNGMFFETHhuajMxZ3NtRk5ZdXM0SWNYb1BuSGQ?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxQZWk5YUF6azM5NnJ3ZnJqSXlEX1ljQzNBMjVhS3ZDTVF3TTk0eDIweHVySkFtM1BvdVpUaXpRZXNOZGNZSHpPTTYtMUdRS0Nlb0ZPZEFjY1V5c2haUGRpcXhQVDFPeFAtVFJxWUJHM3FKTEJDNGNVV3VPSzc1NzFZcFhLMG9FLUZuc29qeHk4M3BDYzlCTlR1eVo3VW44RDRZaFdqQWluWE5IdW1keEpsWmQ2YktidVU0UVVuNm9DNEs3RlVoaFlmbl9wTWNIWVJDNDRHMnBWWXRzVjJS?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPc0RhUW5qbUl6UnRPSkhJUGlTSDkxZ201Y3czRUdQT2N1T3BxckVTNGpnU2dxMklBb00zbkpZdFlRQ05RUkZGR3JmQ2NSRm9lZkk1MWk5T2JJMHlsQWdQZG1mMjV3R3J2cDhxSVBINk5JRGJZSVpYMGc2SWdIaFFxX09WRW8wTGtHSTUzRVU1bw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQdnBIbjE3TnZBRm1YdkY4aWs1cWlETlBRd1BlamZwYUNWa0JxZkdUNXc2ejVrODByU0tUd1JFenFwY2U5MHhscVlaUHhsamR2WkJzZEcxZ0FacUhrdDZTU3FDTDZPS2VhSlpQN1hqWGtuQmhfWDBETjFaUGRsQXo2M2pmV1MtbmpNSUxMNVN4NzZJS21rTHl1Q0Zzd2w?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
