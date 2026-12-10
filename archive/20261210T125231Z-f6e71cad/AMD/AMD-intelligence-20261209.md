# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:15:03.892600+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 1, 'ai': 13, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 10 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 34.78%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 437.8500 |
| Return 1D (%) | 4.5088 |
| Return 1W (%) | -4.3473 |
| Return 1M (%) | -13.9073 |
| Return YTD (%) | 104.4499 |
| Return 1Y (%) | 97.5679 |
| Annualized volatility (%) | 76.8743 |
| Beta vs SPY | 3.3336 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.2743 |
| Downside deviation (rf=0, %) | 51.0590 |
| Sortino (rf=0) | 1.9186 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6559 |
| Tracking error vs SPY (%) | 67.9197 |
| P/E (trailing) | 93.56 |
| P/B | 10.50 |
| EV/EBITDA | 63.86 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 24.87 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 1.02 |
| MA50 | 519.6846 |
| Close vs MA50 (%) | -15.7470 |
| MA200 | 443.7441 |
| Close vs MA200 (%) | -1.3283 |
| RSI (14, Wilder) | 44.8209 |
| MACD (12,26) | -22.1686 |
| MACD signal (9) | -22.4726 |
| MACD histogram | 0.3041 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 437.8500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 4.5088 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.3473 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -13.9073 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 104.4499 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 97.5679 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 76.8743 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.0590 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9186 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6559 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 67.9197 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.3336 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2743 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.8692 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0152 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 93.5577 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.8209 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3041 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -15.7470 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.3283 -> Slightly below the moving-average trend level.

## TAILWINDS

### What's Going On With AMD Stock Tuesday?
- Summary: General discussion of AMD stock performance on Tuesday.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5>

### Cathie Wood Just Bought $8 Million of Advanced Micro Devices
- Summary: Cathie Wood purchased $8M of AMD shares.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxPbms0OGZvTjZFOTNqUm9sTFVCb1pWWjZJNUYwNGNqMmV0UzhQOUc0WUd1aUZxX3pTZWRqNWtJclp0cWg4SENZNkpsbUpYTUtHM2dyV19rZHFlclFkcUZjb1poUWtJZlptV3VTcnRUOUx5Mjg1cUZqc0I0M3Q4QlkxZg?oc=5>

### December 23rd Options Now Available For Advanced Micro Devices (AMD)
- Summary: New options contracts for AMD become available on Dec 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5>

### Long-Term Signal Flashing For Struggling AMD Stock
- Summary: Technical signal suggests potential long-term upside for AMD stock.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5>

### Cathie Wood Just Bought $11 Million of Advanced Micro Devices Across 3 ARK Funds
- Summary: Cathie Wood invests $11M in AMD across ARK funds.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZ1RVeEdOWVM2d2x2bnVrNXlsTXdXVndKRXFEQzhzeVgtSzM0X1c4YVlYYlExOVNOekxvWmhpNmk0c3BQUjlNS1E3c1cxTEVrb01Pd0lldnhwWENmYXBncEMzTjVTMVI0VGdJZHVpRm1BcS1EUEE3SGVaaHBwQ0lSOXI5V0RBaDZ0VmJQX3ZGeGFmcnVSbFV0T2NCcHd5dU5EX3Q0ZFVXcE0?oc=5>

### Cathie Wood Scooped Up More Than $7 Million of AMD on Monday’s 5% Drop. Here’s What It Means for a 65-Year-Old With $250,000 in a Stock That Has Doubled This Year
- Summary: Cathie Wood adds $7M to AMD holdings after a dip.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNOFFzbDRZc3c3cjE4VkN2XzI5d3B6VnlMWnAxOEdxa1RhbzZLVldvak0zZ2N3RVY2dTJlcjB1dFVMMlZEOWlBeW5nSGVDV01FV2F6OVN4ZmlHSkQ4U2dTQnI5U0RnY2wxN21uN1pPS2FwTU5lRUNuZlhPYmtmSWFkTUpnQlNta2F3SHhsaVBLdDFuYk9XTlE?oc=5>

### Meta Wants 10% of AMD. That Alone Is a Compelling Reason to Buy the Stock
- Summary: Meta seeks 10% stake in AMD, boosting confidence.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOSy0wNVpqZENCRDJkMXJ3TC1JS3JQRHpDcldwalNuWXpsalh1NGhBRTR3WDktWU5tQndkVGd0SUVmdk5sY19pZ3B6TC1FR2tyVkpCZkVCNUZ6YXU5NW1IRVdGTXZBT2pmLVVuZ1hOYkdpbklPSXlLaTdLci1aWmZWc1dFelZTNzE5VmZkMkJ6VTR5aGEzR203T0NxcmRxQWpsU2xFazN1UWxjR3FGU2tuLW5NUXVpZw?oc=5>

### Advanced Micro Devices (NASDAQ:AMD) Shares Climb 4.5% - Time to Buy?
- Summary: AMD shares rise 4.5%, prompting buying interest.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPV0JKMm9IVUU3Tm1OS3IyU1ROSUw5RHhrMDJvQjgyZkhmQVBGeTJUdU1welVzTG1Ib3VIejFZNUFPVGNORXZpdVA3Q1YyU3JGTUo2Mm9OdktqWHk2S2QwVkZtckl5T2RBVEJRSG1oclZjd1V1dGpaNXRpVEU3VF9HRkdXMVhzT1JXczd4aE5JRzlSX1hmSVVMT2dsYXdSZ0RWYTlSdDd3ZHljTGFuYTBpd2lXWUFtdVBQVkdPTjVR?oc=5>

### Cathie Wood’s ARK sells Cloudflare stock, buys AMD shares
- Summary: ARK divests Cloudflare, purchases AMD shares.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxNQ25lc1IzLWlfSEtRRThZQkV6MGxjRnhCamFTT0JZSjdtV1JwejgxSF8yeVRrZjQ2UlZBT3R3d09tVV8zWGo0RDJZSjZBWW02dUZQYjFNLWk2Tmd0RzVFbFJQcTFhckxPOUtnTVN0VGJpQ1FET3Rfa3ZoNVBHZ2dvcW40eDd1Mzl0dEdGeEZrOFZ2ZFUzYjJzSUpxbUlsbFBYeW12Vk9xZnVESW5uWkhXbW1B?oc=5>

## HEADWINDS

### AMD Stocks Fall 4.98% as OpenAI Revenue Doubts Hit Its 6-Gigawatt Order Book
- Summary: AMD Stocks Fall 4.98% as OpenAI Revenue Doubts Hit Its 6-Gigawatt Order Book
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQVFlLTUVhSFFEYmpETjBoM1hEWTM4MjUxR0xvNXI4T1hKTVhFdzdQSTd6Zk8ya0tsb0hTcVdxSEE3c3lkNzhGcFF5QUJZdTN0X3Nyc0pvaXJ3amFINE9Jai1GeVh1djNmYjRxU2FVZ0I0elo3U0FlaE5uRHNqQ21Icy1EMXVjNHVQVTJJWkRn?oc=5>

### Advanced Micro Devices (AMD): A Data Center Pivot With Weak Gaming and Client Sales
- Summary: AMD pivots to data center focus amid weak gaming and client sales, signaling strategic shift.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPMExuV0ZuUXRXTmtWd1g0T0trZHZ4ZmtCWWg0NDloR2lBRVExRjUxTzFLUmJjZmNVNXkyazRCM0o1a1BBazRnVGIzWHRCYkwxTXlveEJ6cXJaRTFQd0UtUGhNTmhxWUVQeXJOZVQ1RlV4QS1XZDNqaWFsSURzb0RXNm1UQ0c3clZOZWhEVE9pV21QNWwwVkhTaFc3LVg?oc=5>

## CATALYSTS

### Cathie Wood Makes Surprising Move on SpaceX, AMD Stocks
- Summary: Cathie Wood reportedly purchased AMD shares, indicating a bullish stance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQQlNTNzFtSDhpRUpwdkh2Q05kX3Z5Wm43OWpzRXZ0X21Nbm9sNnF0UUxPc1NxU21FZGlwZkl6UXlYUTRiZzlnQ09Ud2VBckZ1aDRpZDVGN3N4ZTFBczVsSHhjVmU2UlpVeDVrLWlKVmJwRTdhQU9Dam5haTRicDR0aTZPQTRFWDZBWEItc3F0OXNnMl9GZEJ0cVIyb3EtdzNLX2RaS0dzUFpiUWZON3l4LWtUbGQ?oc=5>

### Advanced Micro Devices (AMD) Stock Price and Data
- Summary: Provides current AMD stock price and related data.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5>

### AMD Forecasts “A Decline” Across Every SKU in Crucial Market. In Other Words: Micron’s Pricing Has a Real Cost
- Summary: AMD projects a decline across all key SKUs, citing Micron's pricing impact.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPX0pUQ2JvSktiM0dXRlR1T3I4R1hSeVYtdEdjY05Mckd2VzBJNUR5OGNCTjNzVXNpZ3dWa2JveDZEbnJjWnBRcFloanBJLVFRZFhVcVlSRHg1U1AtYjRRa2dreTNwNXdyS1VWQ1Riay1mbHl0LUQ2SDJVc2NzbnFEQzQ1akF2RVhUZzg5MnNRLWk4OFNXZ3Z0bzY4T0pRNE5E?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **93.56** | **10.50** | **63.86** | **44.70** | **724,670,480,384.00 USD** | **97.57** |
| NVDA | 13.95 | 12.01 | 12.92 | 103.20 | 3,207,204,700,160.00 USD | -27.91 |
| INTC | N/A | 2.66 | 16.65 | 20.90 | 305,878,237,184.00 USD | 42.10 |
| AVGO | 40.15 | 15.15 | 24.12 | 96.70 | 1,510,233,341,952.00 USD | -21.55 |

Peers fetched as_of: 2026-12-09; AMD reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiowFBVV95cUxPbGxoOS1vbWZ4czZQVkJHR2lfM0o5b1JrZEVmVFNMRTgwQTluQ2pLLXl5alZpaTQyUWduWWRkazZqSGF2MmwyOUt6TDdkc25jbjlBZW5VRl9QNm1nNl9URW4ta1R4NDViVy0zSWhEMUt0OEpvMTExd2F3RVI0dEZwVWxfSTNoTzRKSDdCLVFmZ3RZWkVGc3BpYjJwaEhlQ0FfQzVB?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxPbms0OGZvTjZFOTNqUm9sTFVCb1pWWjZJNUYwNGNqMmV0UzhQOUc0WUd1aUZxX3pTZWRqNWtJclp0cWg4SENZNkpsbUpYTUtHM2dyV19rZHFlclFkcUZjb1poUWtJZlptV3VTcnRUOUx5Mjg1cUZqc0I0M3Q4QlkxZg?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQZFMzYXpyZ3Q2QzFwMjlRclY2SnkwWTU1V3U1VERQWW02SFJmT0w3cENuZFIzMXh5aWltRms0cmdBTVk1akpYTXlIaU5iVWxrM091N0tQdW9hWktYTTgzZEpyVVYzUnpRbTl4dzhTTGd1N0djNm93c19TMS1VWWcwbTZHMWJ6QldLRzJ0MTRubWp0dUNjc2lIY19n?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdTE2Y3JoZ3dtZUJtOXZ5bW51Q1NuRWdFeTZBeGc2clUyZHRaTFpQNC04a2RaOFR6Vm5fVnZMcUFPcEszcjNNaXY2MTJKZWlxSDhORjRTZDc2VFYzYWJMTm5heUhRZUpJYmFHaHk0MTJ0VUhHV3NXVWZYVDdXc055YklBQ0duVkFvMm9EdU9MTkh6dDV4SzFtR2lzOXNhYnozSjJR?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPZ1RVeEdOWVM2d2x2bnVrNXlsTXdXVndKRXFEQzhzeVgtSzM0X1c4YVlYYlExOVNOekxvWmhpNmk0c3BQUjlNS1E3c1cxTEVrb01Pd0lldnhwWENmYXBncEMzTjVTMVI0VGdJZHVpRm1BcS1EUEE3SGVaaHBwQ0lSOXI5V0RBaDZ0VmJQX3ZGeGFmcnVSbFV0T2NCcHd5dU5EX3Q0ZFVXcE0?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNOFFzbDRZc3c3cjE4VkN2XzI5d3B6VnlMWnAxOEdxa1RhbzZLVldvak0zZ2N3RVY2dTJlcjB1dFVMMlZEOWlBeW5nSGVDV01FV2F6OVN4ZmlHSkQ4U2dTQnI5U0RnY2wxN21uN1pPS2FwTU5lRUNuZlhPYmtmSWFkTUpnQlNta2F3SHhsaVBLdDFuYk9XTlE?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOSy0wNVpqZENCRDJkMXJ3TC1JS3JQRHpDcldwalNuWXpsalh1NGhBRTR3WDktWU5tQndkVGd0SUVmdk5sY19pZ3B6TC1FR2tyVkpCZkVCNUZ6YXU5NW1IRVdGTXZBT2pmLVVuZ1hOYkdpbklPSXlLaTdLci1aWmZWc1dFelZTNzE5VmZkMkJ6VTR5aGEzR203T0NxcmRxQWpsU2xFazN1UWxjR3FGU2tuLW5NUXVpZw?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPV0JKMm9IVUU3Tm1OS3IyU1ROSUw5RHhrMDJvQjgyZkhmQVBGeTJUdU1welVzTG1Ib3VIejFZNUFPVGNORXZpdVA3Q1YyU3JGTUo2Mm9OdktqWHk2S2QwVkZtckl5T2RBVEJRSG1oclZjd1V1dGpaNXRpVEU3VF9HRkdXMVhzT1JXczd4aE5JRzlSX1hmSVVMT2dsYXdSZ0RWYTlSdDd3ZHljTGFuYTBpd2lXWUFtdVBQVkdPTjVR?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxNQ25lc1IzLWlfSEtRRThZQkV6MGxjRnhCamFTT0JZSjdtV1JwejgxSF8yeVRrZjQ2UlZBT3R3d09tVV8zWGo0RDJZSjZBWW02dUZQYjFNLWk2Tmd0RzVFbFJQcTFhckxPOUtnTVN0VGJpQ1FET3Rfa3ZoNVBHZ2dvcW40eDd1Mzl0dEdGeEZrOFZ2ZFUzYjJzSUpxbUlsbFBYeW12Vk9xZnVESW5uWkhXbW1B?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQVFlLTUVhSFFEYmpETjBoM1hEWTM4MjUxR0xvNXI4T1hKTVhFdzdQSTd6Zk8ya0tsb0hTcVdxSEE3c3lkNzhGcFF5QUJZdTN0X3Nyc0pvaXJ3amFINE9Jai1GeVh1djNmYjRxU2FVZ0I0elo3U0FlaE5uRHNqQ21Icy1EMXVjNHVQVTJJWkRn?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPMExuV0ZuUXRXTmtWd1g0T0trZHZ4ZmtCWWg0NDloR2lBRVExRjUxTzFLUmJjZmNVNXkyazRCM0o1a1BBazRnVGIzWHRCYkwxTXlveEJ6cXJaRTFQd0UtUGhNTmhxWUVQeXJOZVQ1RlV4QS1XZDNqaWFsSURzb0RXNm1UQ0c3clZOZWhEVE9pV21QNWwwVkhTaFc3LVg?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQQlNTNzFtSDhpRUpwdkh2Q05kX3Z5Wm43OWpzRXZ0X21Nbm9sNnF0UUxPc1NxU21FZGlwZkl6UXlYUTRiZzlnQ09Ud2VBckZ1aDRpZDVGN3N4ZTFBczVsSHhjVmU2UlpVeDVrLWlKVmJwRTdhQU9Dam5haTRicDR0aTZPQTRFWDZBWEItc3F0OXNnMl9GZEJ0cVIyb3EtdzNLX2RaS0dzUFpiUWZON3l4LWtUbGQ?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE1MeW5tQnNKMVc1SW9XeTlYYV95cXkyaXpzYTR4VGxndEhhYmFxa0RzcFV0cUF0d3RRazQzTmo2ejlQNWwxWmszbUxxR3lPTFpBZGgzTVF5MUZ2NEVGN0FRMGZhay1KaUtsYmNQdC13dFFlTnNUU1pNNTVB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPX0pUQ2JvSktiM0dXRlR1T3I4R1hSeVYtdEdjY05Mckd2VzBJNUR5OGNCTjNzVXNpZ3dWa2JveDZEbnJjWnBRcFloanBJLVFRZFhVcVlSRHg1U1AtYjRRa2dreTNwNXdyS1VWQ1Riay1mbHl0LUQ2SDJVc2NzbnFEQzQ1akF2RVhUZzg5MnNRLWk4OFNXZ3Z0bzY4T0pRNE5E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
