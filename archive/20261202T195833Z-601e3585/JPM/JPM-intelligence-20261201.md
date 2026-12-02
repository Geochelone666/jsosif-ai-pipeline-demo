# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-01**
- Market data as_of: **2026-12-01**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-02T20:02:36.802089+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 1, 'ai': 13, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261201T140841Z-f5e3bf44/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'directional_claim_without_event_type': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 11 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-11-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 324.1100 |
| Return 1D (%) | 0.5585 |
| Return 1W (%) | 2.2107 |
| Return 1M (%) | -3.8363 |
| Return YTD (%) | 2.5238 |
| Return 1Y (%) | 6.9378 |
| Annualized volatility (%) | 23.0354 |
| Beta vs SPY | 0.7604 |
| Max drawdown (%) | -15.4717 |
| Sharpe (rf=0) | 0.4074 |
| Downside deviation (rf=0, %) | 16.6917 |
| Sortino (rf=0) | 0.5623 |
| Historical VaR 95% (1D, %) | 2.4552 |
| Historical ES 95% (1D, %) | 3.3659 |
| Correlation vs SPY | 0.4957 |
| Tracking error vs SPY (%) | 20.3273 |
| P/E (trailing) | 13.59 |
| P/B | 2.46 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.69 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 333.3631 |
| Close vs MA50 (%) | -2.7757 |
| MA200 | 323.2229 |
| Close vs MA200 (%) | 0.2745 |
| RSI (14, Wilder) | 44.7007 |
| MACD (12,26) | -4.9646 |
| MACD signal (9) | -4.1537 |
| MACD histogram | -0.8109 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 293, 'SPY': 293}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 324.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5585 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.2107 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.8363 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 2.5238 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.9378 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 23.0354 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6917 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5623 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.4552 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.3659 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4957 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.3273 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7604 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -15.4717 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4074 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.6895 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.5949 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 44.7007 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8109 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.7757 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.2745 -> Slightly above the moving-average trend level.

## TAILWINDS

### JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Summary: JPMorgan Chase & Co. (JPM) Outpaces Stock Market Gains: What You Should Know
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5>

### JPMorgan Chase & Co. (JPM) is Officially the #15 Stock Among Hedge Funds
- Summary: JPM ranks 15th among hedge fund holdings, indicating strong investor confidence.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPaC1vakNmTGU1RHM4SFFqUFpkd0pfNXdhRHp2QWNBbWMtMmo4X0tONVhkbWMzRkIzWFF0MXRZbnRUdEs4NnZpNDR0UGVWenYxb24tV3RSLXhEZnBTdUEyeTFOQ2x1aFNuR2pVQ1lQYjV3dUd1bXQzWF8yZnBJa0Ywcm13NTE5OXNXeXN3OExoV3luM0xJZ2NKXzA4VlExQQ?oc=5>

### JPMorgan Chase (JPM) Stock Still Looks Like A Bargain On Its 122% Run
- Summary: Stock appears undervalued, suggesting potential upside.
- Date: 2026-11-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPQzVkNFFCMi1sUzRfQkxuRzdhLWRjaGw2N3N6ZEY3OU9EX0JLLUNRQktEekxYM1JmUlc3TWFGaXZFY0ZlbjNtdHoyVTc4WTdyaDl1eVFkVUlacXFSMHYwNWxNYjlVUTM3WHBjbVBiUnFRRlJoTWlWamF1UlROZVkzbGpwMTlLLUh6V0hJa1dZVlNqdVdER2xFOS1Xbw?oc=5>

### JP Morgan Chase & (JPM): JPMorgan sets 5-year S&P 500 futures barrier notes, 70% barrier
- Summary: Launch of new barrier notes tied to S&P 500 futures, offering structured exposure.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxNZzZBSHVsMTAwdmNTOFA2clhsRVcwd2dTb3czb3l5cm94QXZ2QkZ1UWF1QWtBWEtkQjQ0V2ZGWWM2SG9VRHJONFEwY1hISm5uSUFadS1tZTFwQWl2NGtzQ1hLOVhDa2F5ai1mUXZVck1NZHpBZEhHdktaUlUtb0VDRUMxczRoZTZQOHZZ?oc=5>

### JP Morgan Chase & (JPM): JPMorgan launches voluntary program for standing proxy votes
- Summary: Introduction of voluntary proxy voting program to enhance shareholder engagement.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxOTUhITTFQTlVjdWRiX29pVm1fX1FkQkVFN0hURFFRbFFKZUVwdjgySWdfb0NReWdlVk5QazlROUFfSVNJcU9vNG1vWnFSbFhic2k3Nm5qR3BJZWZvNVZCd0txOWtjQ19Fd1ptNm93OWhuNnJpVjE0ZUloOGRlaVRYUG0xXy1XbVRUT3p0VmpUUEE?oc=5>

### JP Morgan Chase & (JPM): JPMorgan prices iShares Bitcoin ETF auto-callable notes
- Summary: Pricing of auto-callable notes linked to iShares Bitcoin ETF, expanding crypto-related offerings.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQU2RhZnp3RVpwMUdKTjI1TlJFWWEzczZYbm1FTy1ETzlVbTVnYlNXZDhhZDlCbjhkcW0wYlJKWFp1SERJZ19nZ09RN082dUdrQ0xJOUtvWFlVRDFQWnJWS0dsNGdMeTJMQndCa3N5ZTZCTHEwa2oxSnBZTklFeHNDbXNLcUIxalV3M3dN?oc=5>

## HEADWINDS

### Jefferies Financial Group Issues Pessimistic Forecast for JPMorgan Chase & Co. (NYSE:JPM) Stock Price
- Summary: Analyst forecast predicts weaker future earnings, potentially dampening investor sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi7wFBVV95cUxPV01CMjJ5bEd4MDY0Q1lDWENhS2I0MklUbUZ6ZnRiem5sWnFTUEItV0g1LVZWZzVHdHdKYW4zTmtGQXFMdDhyenBKS2dRYkhsMkk2M0JwdkxRUDNlLWgxbDRfamVhNW1tOGd6eG8wc3Y3dTlaU1U1cktoU3ZIcEZUaE1FV0oxQkhUSC1Nd3ZTQnVjOWxhenJRYTFkc0p5dWhpY0VrMnFOYWlQLVdyM3R5d3ZqX1JJWjRLRkJieWxhSHY4QlVNWmNRRWZoRy1MTG9xc1hSOVltWHFiczhIWUUzTWIzczFZdWw2Sm1SSzd1SQ?oc=5>

### JPM: SEC Form FWP filed by JP Morgan Chase & Co.
- Summary: Regulatory filing of Form FWP, indicating compliance activity with no immediate market impact.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPdnBjX2FFLWk0QUZyRUNLb2VBNzByNk1MV0NSZWYxRzl2U2F0a0dLLVZ2TlNaS05XNU5QVWpzSHZUOTBENWF2WmVGR0x0SW41ako2NDYweGh1d19Xc2tWMjQzRU1YeFphemtqcHpoSFpaUDZ5d2I0NmlZYm4zaEU5Z0dyckRydnIzcnow?oc=5>

## CATALYSTS

### Is JP Morgan Chase & Company Stock Underperforming the S&P 500?
- Summary: Analysis of JPM stock performance relative to S&P 500.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5>

### JPMorgan Chase (JPM) Issues Fresh Bonds, Is The Stock Still Undervalued?
- Summary: JPM issued new bonds, raising capital and potentially affecting valuation.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5>

### JPMorgan: A Sector Sell-Off Left It Priced At The Floor (NYSE:JPM)
- Summary: Sector downturn has pushed JPM to lowest price levels.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQVXBIdEQwcjBQOTdSVHFCTGoxWGNXbGlaN2hpcmlQcEo0WGlIRTJqZnM2dGlVT0NaT0lkem9Zc0d0N3dFX2ttdXFSOUhjMENCTlNUQ19XZVBFV25vNUh2M2Fab1pBcTAxQVhnbHlXVXNTZERheE5wY21fTjhHN2I2QXdmOGZIYm5CR1ZqYmdmY0RaZzVxZ1o0MDJuOA?oc=5>

### JPMorgan Chase (JPM) After Its Bond Sale, Is The Undervalued Story Still Intact?
- Summary: Post-bond sale, market questions if JPM remains undervalued.
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxPYzg1MFZlV3dSWFBxd2FNNllVeVM1NkRITVpiNnFKY0tTRFZrbkQtR1E1YVpnMXVSQWRWSTNlbmNnN2gwVDJITFRDQ2xHcThQLXVYQnNKZGlvZXhaZnRnNzBGQ09jTlhnUlNrWkV0aExobzA1UlNlR0g1ZUxYT3lYd2Z0TThVaTZUMVJ1YlZQdl9odGVrUGh1dDNPdkM4elI1Y2lmWDMydmphemRtWnpiYjNMWllTVFIxVlUzLVdXcDlaWUpHbUHSAcsBQVVfeXFMTV9zNWNuMDQ5cXJZaDg3UVRiY1BxV0Z6VndMUDBqU1Q3cWl6bFVmWjJ2SHBvOE1nRVUxTGJyNHNoeG5RYmlIZ1VWZWw5MXdzU3cweWVkWmhKT2xiVTBOYkFhSGUtek01bExwbmg1MUJCYk5XcjlzQmdxR2tFR2dSWmFtU2QwNGc4SUxhU3pKNlJxRU1zRmk5YThPcFhZMEVKR3dsMXpqREJaeVlWRGpabjE2THBiQncySGlQT3U5TkJIblFROGJHZF96S28?oc=5>

### JPMorgan shareholders can enroll to follow board recommendations and still cast their own votes.
- Summary: Shareholders may follow board recommendations while voting independently.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5>

### JP Morgan Chase & (JPM): JPMorgan notes tied to iShares Bitcoin Trust ETF, 3-year autocall
- Summary: JPMorgan launches 3‑year autocall notes linked to iShares Bitcoin Trust ETF, offering structured exposure to Bitcoin.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQYXJBaTRjUlFiUFBPMGI3U2RKcm95YmVPTURHTDdkLWRWZ3hnU01FZ1ZmNFpXTDlQNW12ZEk4VlVOTEgyc1JrcmU0elZMLTY1dzNUV0k5R3ZNeWhjTEo0aU5TQmE4Tm1YX00xNDJ6WG1OMHRwajBrZjdWVXZxQXRqaElkQnV5NmtSTUpn?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.59** | **2.46** | **N/A** | **10.20** | **865,383,481,344.00 USD** | **6.94** |
| BAC | 11.63 | 1.24 | N/A | 3.40 | 337,109,712,896.00 USD | -6.58 |
| C | 11.47 | 1.03 | N/A | 8.00 | 197,962,448,896.00 USD | 18.38 |
| WFC | 11.60 | 1.56 | N/A | 0.40 | 246,962,225,152.00 USD | -2.43 |

Peers fetched as_of: 2026-12-01; JPM reuses existing data (market data as_of: 2026-12-01); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-01

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQa01VV2lJTWEyWm1WRTJGZnA4eUQzQUhrUFRLZ1ZETmQ3NnJ1RFdrTnBzQ1BoZVpSelUyZUNaM0JUblpBUHhvRG9FZ0NxYmNjYThCQjRIby10V09SQURmWFFvNmRqV0k5TUQzR0JqbHdkWHg2R0JHNW5hYVVMWnlnLUtLX1Z4MXltRjFDejRwRWFWeEdMMDhQTUVOYw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPaC1vakNmTGU1RHM4SFFqUFpkd0pfNXdhRHp2QWNBbWMtMmo4X0tONVhkbWMzRkIzWFF0MXRZbnRUdEs4NnZpNDR0UGVWenYxb24tV3RSLXhEZnBTdUEyeTFOQ2x1aFNuR2pVQ1lQYjV3dUd1bXQzWF8yZnBJa0Ywcm13NTE5OXNXeXN3OExoV3luM0xJZ2NKXzA4VlExQQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPQzVkNFFCMi1sUzRfQkxuRzdhLWRjaGw2N3N6ZEY3OU9EX0JLLUNRQktEekxYM1JmUlc3TWFGaXZFY0ZlbjNtdHoyVTc4WTdyaDl1eVFkVUlacXFSMHYwNWxNYjlVUTM3WHBjbVBiUnFRRlJoTWlWamF1UlROZVkzbGpwMTlLLUh6V0hJa1dZVlNqdVdER2xFOS1Xbw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxNZzZBSHVsMTAwdmNTOFA2clhsRVcwd2dTb3czb3l5cm94QXZ2QkZ1UWF1QWtBWEtkQjQ0V2ZGWWM2SG9VRHJONFEwY1hISm5uSUFadS1tZTFwQWl2NGtzQ1hLOVhDa2F5ai1mUXZVck1NZHpBZEhHdktaUlUtb0VDRUMxczRoZTZQOHZZ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxOTUhITTFQTlVjdWRiX29pVm1fX1FkQkVFN0hURFFRbFFKZUVwdjgySWdfb0NReWdlVk5QazlROUFfSVNJcU9vNG1vWnFSbFhic2k3Nm5qR3BJZWZvNVZCd0txOWtjQ19Fd1ptNm93OWhuNnJpVjE0ZUloOGRlaVRYUG0xXy1XbVRUT3p0VmpUUEE?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQU2RhZnp3RVpwMUdKTjI1TlJFWWEzczZYbm1FTy1ETzlVbTVnYlNXZDhhZDlCbjhkcW0wYlJKWFp1SERJZ19nZ09RN082dUdrQ0xJOUtvWFlVRDFQWnJWS0dsNGdMeTJMQndCa3N5ZTZCTHEwa2oxSnBZTklFeHNDbXNLcUIxalV3M3dN?oc=5
- https://news.google.com/rss/articles/CBMi7wFBVV95cUxPV01CMjJ5bEd4MDY0Q1lDWENhS2I0MklUbUZ6ZnRiem5sWnFTUEItV0g1LVZWZzVHdHdKYW4zTmtGQXFMdDhyenBKS2dRYkhsMkk2M0JwdkxRUDNlLWgxbDRfamVhNW1tOGd6eG8wc3Y3dTlaU1U1cktoU3ZIcEZUaE1FV0oxQkhUSC1Nd3ZTQnVjOWxhenJRYTFkc0p5dWhpY0VrMnFOYWlQLVdyM3R5d3ZqX1JJWjRLRkJieWxhSHY4QlVNWmNRRWZoRy1MTG9xc1hSOVltWHFiczhIWUUzTWIzczFZdWw2Sm1SSzd1SQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPdnBjX2FFLWk0QUZyRUNLb2VBNzByNk1MV0NSZWYxRzl2U2F0a0dLLVZ2TlNaS05XNU5QVWpzSHZUOTBENWF2WmVGR0x0SW41ako2NDYweGh1d19Xc2tWMjQzRU1YeFphemtqcHpoSFpaUDZ5d2I0NmlZYm4zaEU5Z0dyckRydnIzcnow?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOYlpyWHRSeVduSnNPd3JuWEU5YmFqbWc2NU5vbkxIWk5YX0hBUlZPMXhSTXhvVjM0dVhxajFaNGZId0RKX29MZ00zUlpELTBGVnE4d2k5LWJtSjJhVS1QNElBdEdMcGEzcW41NzJvQll1YXRWWmNUcVFnM3ZKUmRfd1ZodUN0WUdmLXRv?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPN2hxQk1zbDBGYi1zWnJ4aDlZRmRHdWFURUQ0aC1zTnNrMHljMy1sUktWWFhfa3BCR0xvaDZveUxZVkdDRUNES0dNczg2OXZzNnphb3BIYUdVS2JCeHFqV29IUVdVN2xTZkhBdXdFZDlGdzNiVWNwUS1YMnVmeUZJTk85R0pCTTFaUkppS2UwQUdnaDM0X0JyRUtjOHZTQ0o1THlFR2VUOA?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQMWxyb2k4QmNJakNGQ0RWVTBwb0F2azRSeS1MaHNZX2ZKV2Jzd1hfVE9GTHdoLVpBeTNPUFdHQmtnLTMtZWZELTBBUnFMTkVkU1FmZWJhUWIzel8yVTBkdDkzUHVkWExtTXczU2ZMdnV0bXVvbmJaendsNEU1OVhqU2NkeUhyVjJ2TlRoWGZBYmE3NDRESEtXaVZyRmg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQVXBIdEQwcjBQOTdSVHFCTGoxWGNXbGlaN2hpcmlQcEo0WGlIRTJqZnM2dGlVT0NaT0lkem9Zc0d0N3dFX2ttdXFSOUhjMENCTlNUQ19XZVBFV25vNUh2M2Fab1pBcTAxQVhnbHlXVXNTZERheE5wY21fTjhHN2I2QXdmOGZIYm5CR1ZqYmdmY0RaZzVxZ1o0MDJuOA?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxPYzg1MFZlV3dSWFBxd2FNNllVeVM1NkRITVpiNnFKY0tTRFZrbkQtR1E1YVpnMXVSQWRWSTNlbmNnN2gwVDJITFRDQ2xHcThQLXVYQnNKZGlvZXhaZnRnNzBGQ09jTlhnUlNrWkV0aExobzA1UlNlR0g1ZUxYT3lYd2Z0TThVaTZUMVJ1YlZQdl9odGVrUGh1dDNPdkM4elI1Y2lmWDMydmphemRtWnpiYjNMWllTVFIxVlUzLVdXcDlaWUpHbUHSAcsBQVVfeXFMTV9zNWNuMDQ5cXJZaDg3UVRiY1BxV0Z6VndMUDBqU1Q3cWl6bFVmWjJ2SHBvOE1nRVUxTGJyNHNoeG5RYmlIZ1VWZWw5MXdzU3cweWVkWmhKT2xiVTBOYkFhSGUtek01bExwbmg1MUJCYk5XcjlzQmdxR2tFR2dSWmFtU2QwNGc4SUxhU3pKNlJxRU1zRmk5YThPcFhZMEVKR3dsMXpqREJaeVlWRGpabjE2THBiQncySGlQT3U5TkJIblFROGJHZF96S28?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxQV29KTHVJQWdmMFlGdi1hV0x3YnhidmMtRFpPQWh6UldIYmhnQ0lPYi1fXzJQRnU5NjZENlVsN056RTNmU3RYMnA1ZWpibkhnMTVjNG9ETUgzVmpwbUt0M0lKWGRRMzk4elNXdEdsU2IwODljTnhxSWNfd0VkZVZnSDk3dWg0VGlfM2NaUFl5VWhXVXJEeTBSZkJmaGxldXVZaFhPVFhPSQ?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQYXJBaTRjUlFiUFBPMGI3U2RKcm95YmVPTURHTDdkLWRWZ3hnU01FZ1ZmNFpXTDlQNW12ZEk4VlVOTEgyc1JrcmU0elZMLTY1dzNUV0k5R3ZNeWhjTEo0aU5TQmE4Tm1YX00xNDJ6WG1OMHRwajBrZjdWVXZxQXRqaElkQnV5NmtSTUpn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
