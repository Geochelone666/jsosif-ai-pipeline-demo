# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-15**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-15**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-16T11:11:03.159919+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 11, 'unknown': 1, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **2** exact headline/source/date matches; prior report **20261215T181208Z-367edbe2/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'low_uncalibrated_model_confidence': 2, 'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 10 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 123.6200 |
| Return 1D (%) | -3.0659 |
| Return 1W (%) | -5.5398 |
| Return 1M (%) | -23.9683 |
| Return YTD (%) | -33.4545 |
| Return 1Y (%) | -29.0896 |
| Annualized volatility (%) | 53.6052 |
| Beta vs SPY | 2.4515 |
| Max drawdown (%) | -48.2455 |
| Sharpe (rf=0) | -0.4057 |
| Downside deviation (rf=0, %) | 33.9675 |
| Sortino (rf=0) | -0.6403 |
| Historical VaR 95% (1D, %) | 4.4097 |
| Historical ES 95% (1D, %) | 6.4509 |
| Correlation vs SPY | 0.7058 |
| Tracking error vs SPY (%) | 44.0884 |
| P/E (trailing) | 13.28 |
| P/B | 10.76 |
| EV/EBITDA | 11.61 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 7.17 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 2.70 |
| MA50 | 182.3776 |
| Close vs MA50 (%) | -32.2176 |
| MA200 | 199.4307 |
| Close vs MA200 (%) | -38.0136 |
| RSI (14, Wilder) | 31.1230 |
| MACD (12,26) | -15.2121 |
| MACD signal (9) | -14.8691 |
| MACD histogram | -0.3430 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 123.6200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.0659 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.5398 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -23.9683 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -33.4545 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -29.0896 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 53.6052 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9675 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.6403 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4097 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4509 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7058 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.0884 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4515 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -48.2455 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.4057 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 7.1722 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.7029 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.2762 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 31.1230 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3430 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -32.2176 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -38.0136 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

### Nvidia Stock Is Down 46%. Is It a No-Brainer Buy at $127 or a Value Trap?
- Summary: Nvidia Stock Is Down 46%. Is It a No-Brainer Buy at $127 or a Value Trap?
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOVHp5eWtwMlRna2h3ZDI3MHVXRWUycFJaN2M4c0VBOVVUNmVBZU9YdG1lWTBUaHdoVGpwT0UwckpWNllCT25oQmxjV29LamhNbEV1ZFhsSExVODg5d1lLUTNTNjdOaWVWUFVXNDl2b0RjVGN3bjdRSnRTZVdsbFprNXUwZUxTSXIyRVVRbXUxYzFONFY1WkJXSlVVMnpIb2VESmxrTFRkU3pkeFVmVXp5Q0E0REw1dw?oc=5>

### Nvidia stock forecast 2027: Wall Street cuts targets as NVDA hits new lows
- Summary: Nvidia stock forecast 2027: Wall Street cuts targets as NVDA hits new lows
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNRWVhRlJ6VDMxbC1rbkZjYktpQzhlTURKUzRKV1VaYmFWUHJlRkJjTDdrek80UGEwanlfdWM0UVh1OXN0bWhCMThiNHYzVmpoWHR4cVV6dmNSRTdSQmZTTHhJd2dlQV93S2pYTVZaMzZTeXkydGctMWdGcHMxMUlMMmpfbi05cVlSbUNMMUdsVWE1MFlzSHlOanQ2TXc5Vml6Z1E?oc=5>

### Nvidia (NVDA) Stock Fair Value Edges Lower As Analyst Views Split On AI And Risk
- Summary: Nvidia (NVDA) Stock Fair Value Edges Lower As Analyst Views Split On AI And Risk
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOSExhUmZndGxkQjNzdnAyOUhQQjVITXd0WnRSNVFXbktELVdyZkVvdm9vWHZneXBIZXg0SU95eUQ0NWJqQ1hJVzd0eUprV2l1R1Jkek50OXNuNm1qR0tENjhyQ3QyVkduZ2dmSWtkV1JqYXA2S1RVeWlOSVA1elJZb3ZIOS1pUGZDbXNXNkVWX3RBM29TZDlvRg?oc=5>

## CATALYSTS

### NVIDIA’s Earnings Aren’t the Problem—It’s the Growing Cost of Lost Trust
- Summary: NVIDIA’s Earnings Aren’t the Problem—It’s the Growing Cost of Lost Trust
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQNU1reUNtckJHX1lma3BHclQxN3FybWxXYnJiLUdPOGlkcE1STzRxcjdaT2dSNmQ5dll4T3llVFNhcVdjRURBbVU3S21TQVhXYU5rSEhHRDNPZ0V3ekUyOXR6OFlwOXRITHBrYjdEWDZnZENleUFmd2dKVkQ1eWtpUVJyc3BiV3IwQUk2ZWFvb0FYR2tjbmpJNHY5UQ?oc=5>

### Nvidia stock declines 3%, erasing 50% of its market cap value since October peak
- Summary: Nvidia shares fell 3%, wiping half of its market‑cap gains since October's peak.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxQRVBVZTA4d0FMZFE2TFh1dGFXa01VdTJFdVpBbExjUWdVSWNuRlRsS2Q3VEFaSlZZcVdTTE9nM2plZktIQkVIcksxekZMWFhxczVKOWw1R0IzX3dGQ3NKLVd5N3RodlBYcGd3aVdNZUVCN0Q2aC1QSnVJNlBudUdDZ3hRUmpXNGR1MEhiSDF0OU1SdExoUUdrZTF4SzNSZHliWTRLdF9BNEJoeE85Rm04cEphVnIwNTVySHh1SQ?oc=5>

### History Suggests This Is What Happens to Nvidia Stock After a 47% Plunge
- Summary: Historical data indicates Nvidia stock tends to rebound after a 47% drop.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNUFdrTDl3UjlkbmItVU1Yb1NfelVvaDhPMlZXdGkzdmNYQTZ0b2gwT3ZaVXQ3TldpYlhKVUtoNkhVbFpVMTI5NE04anNhSEY1a091eURsbzk5eUNfYXk5Ync1emFGTl95bDY0cGJxdURMSFVLY2JLMUlIWnlJdVF1QkVxclNWZEV2VlBtc195NXo1Wk04MGNBUm1HbXYxTDBaR0NN?oc=5>

### Nvidia: Indicator? Bargain? Falling Knife?
- Summary: Analysts debate whether Nvidia’s current price signals a bargain or a warning.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxOcVNUNGUzV2lWb3o3R1F5SVJyZ0Q1S056akEybEtlOGNpcWtmbUhOLUp2WGx2RUluckVXWFMzMDdVZUsyaTc4SjFlcGNTTERadEw5UHFCd2NVdmd0ejNDRHd1TjdMY1MxbTRUSG5iMkZGQ0xmT0UxLVlValo1NTlsVjFkcVZwQQ?oc=5>

### Nvidia Stock (NVDA) Sinks to 52-Week Low, Erasing All the Gains Since CEO Jensen Huang Returned
- Summary: NVDA shares hit a 52‑week low, erasing gains since CEO Huang’s return.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNdXNCYzJuZms5UjJNUVgyX0xWel9fNEhwMkVsMGJWQndNSWlxMzdmYXlDS2NpY0N5MGtGSERkTXE2Q1FSRE90MmMtdTUtdmZjcDk5ZEV0dU1KVXlyZHBibEhOOUdhTmY4bEZ0T1llbmpUWU9lRi1naDlzVjJFTl9nNkoxYTNnLWpZc08tbHA2T0Q0V2JNcFRYRVlsMVVQYjZKeWtTanliNFhZTEdsMlIwaWlQRmVZWHZBT09sLVlKNA?oc=5>

### Is Nvidia Stock a Buy After Hitting Its Lowest Price Since May 2025?
- Summary: Investors question if Nvidia’s lowest price since May 2025 is a buying opportunity.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPLXRRWERKLTA3elo0X2E1WFZ5a0poZGtrbE82WC0wcDktZnRadm5hUHR1MWVxVGo3YnRWQU1hZU9MZnVwYWw5VDhEUXVhTDV5MTlySGI3MzNrRkFIQVoxTnJvbzlIT3BvMnd6OUMzOHJ2Ny1vNkhJOUFYQ25UWG9JS3FJUDJZZkJsSnU0RGtFMzdPTlV3Z2t4TEJRNjVfQlZKMXNzbGhnbHE2Z01ZQ3Zn?oc=5>

### Nvidia Stock Hits New Low On Relaxed Chip Financing
- Summary: Nvidia shares fall to a new low amid concerns over relaxed chip financing terms.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNM1BxSmc3NUFXS1R2eXEybG9TUVl5MjlRNkdVZXBDdUpObGRyUWRNMmlzRUVtTGRISlJCNEozM1VmNlZab3BoUTh3cUxBQVF3ZXlScFJfUlhXZmFkVV90THdna2ZYY3FxLUpYVE5uR0hMY3lPd3BXcVVCTE9LMHlNY3dVQ3Ntb0hIbmlabHhmbw?oc=5>

### Here's what Jim Cramer says Nvidia must do after the stock hit a 1-year low
- Summary: Jim Cramer advises Nvidia to take actions after its stock fell to a 1‑year low, highlighting potential strategies to regain investor confidence.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPOGJNQXl4Z1M1U3kwSU9TaWZCbm5RYXhlcXFuWnE5ejhJajNweS1qLU9qQklvUEE1VG9CTUJ1a3FleFNvOGgwdUtXazZDek9GdkpGRjVMcDdNcEhKSnl3M2FQNHdtX29ucW1yaVlnSmE4VnEyZXJPSUU0UnFlUXRQTTdTd1FuOERUNnZ6dElsZkhNR2kySk54dVRlS3E4cWIzMWRTRHlIYmEwbFlfZXNZVnNGTDd1Szk1UUh4VF9YMW9QY2s?oc=5>

### What Is Going On With NVIDIA Stock on Tuesday?
- Summary: A query into the factors influencing Nvidia's stock performance on a specific Tuesday, reflecting market volatility and investor interest.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPenJkdzNLOHNKQUtDRFZDWU8yUVdJbFZZX2xmMFNHV3ZpamNmNVRETFQxRWlSVlI2ejNrUFI2S1VYNlVaZk9rcWQwVWlvcWU2MEgwRjVXbkJmNWw3YTEyTGJXVUx4d1JWWE1XRkFkMi0xaWZhMEdhdWJIODZvdms3bHVJZnZoRzJ1RHdNZHFiTVBiU2JONms2dHFRRHh2NkJZZUE?oc=5>

### BofA Sees a Durable Edge at Nvidia (NVDA). What Is It?
- Summary: BofA analysts highlight Nvidia’s sustained competitive advantage, citing strong growth prospects and market leadership.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPR2NLdEcyU1dZd3pYYTZsVWRMSTY3bGZ0WGY5bm1IY2VVaVdxX1FxeUx6T1dYaXN2Z2NzY3lUQnBZVlFTNjBsRnJHWlZMTU8tRnZOdjZSMjFOYklwSjRxQWFNX3BYTW1NVUN4S2NRenVRU3REYUFUQzhCVXU1aGNraGNQR1Q1ZmJualVQc1kwQW5oZ3B1dF8tSndB?oc=5>

## RISKS

### Nvidia Stock Hits New Lows Amid 30% Drop In 2026; Is Nvidia A Buy Now?
- Summary: Nvidia shares fell 30% in 2026, raising buy concerns.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxPY0E1S0FhYlM1WHVGb2dWNTdFcVNkbDhHdjIzZzIxeC1wNnpvQ284TG5kOE1JRXhFN3REVDc1WXYzSU5taktqRHhCMDU5Sld6cTFEa1Mza0RqeHAyUGRVNE5oMXRqTExDSVpWbE15UFA4RG9zTEk2VlE2SktqVVQ4eg?oc=5>

### Stock Market Today, Dec. 15: Why Nvidia Stock Plunged Today as AMD and Broadcom Bucked the Semiconductor Sell-Off
- Summary: Nvidia stock drops sharply as broader semiconductor sell-off continues.
- Date: 2026-12-15 | Impact: low | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMigAJBVV95cUxNdHZRTVhzU2Y0QUtrZ2VHU21ZYnNLQ1R2MUVIc283QmVFeUgzbDFjczRFSFhBVnNibTlDZWU3cTl3SnlIRnVGRW5LSmVRMkRfcElMeXlqWWhQUkdQMG5zckFsSUQtVXJpNVRYa3ZfX2xSVzhwOVQ4YWxYSEtYQ0Z5UXBCdWlXQlF6bUdPX3RWRWRfN1NRUnpYOGcwVTFYY0QwYnhZOW9WQWJUd3MtRWFqTTk2YzlvTWREOXhKcW9hWUY2ekZPQV9EY0lMZ3c4RU5GNEM5RFZGVElNd00wZzdPcjllYVZ6SjQ4aXlSNUNablB6bFpmXzBHZFdEa0JDRmdM?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **13.28** | **10.76** | **11.61** | **103.20** | **2,861,280,002,048.00 USD** | **-29.09** |
| AMD | 88.84 | 9.97 | 60.61 | 44.70 | 688,159,719,424.00 USD | 93.80 |
| AVGO | 37.59 | 14.87 | 26.63 | 96.70 | 1,670,531,907,584.00 USD | -2.56 |
| INTC | N/A | 2.37 | 14.92 | 20.90 | 272,765,796,352.00 USD | 37.16 |

Peers fetched as_of: 2026-12-15; NVDA reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-15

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

- https://news.google.com/rss/articles/CBMitgFBVV95cUxOVHp5eWtwMlRna2h3ZDI3MHVXRWUycFJaN2M4c0VBOVVUNmVBZU9YdG1lWTBUaHdoVGpwT0UwckpWNllCT25oQmxjV29LamhNbEV1ZFhsSExVODg5d1lLUTNTNjdOaWVWUFVXNDl2b0RjVGN3bjdRSnRTZVdsbFprNXUwZUxTSXIyRVVRbXUxYzFONFY1WkJXSlVVMnpIb2VESmxrTFRkU3pkeFVmVXp5Q0E0REw1dw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNRWVhRlJ6VDMxbC1rbkZjYktpQzhlTURKUzRKV1VaYmFWUHJlRkJjTDdrek80UGEwanlfdWM0UVh1OXN0bWhCMThiNHYzVmpoWHR4cVV6dmNSRTdSQmZTTHhJd2dlQV93S2pYTVZaMzZTeXkydGctMWdGcHMxMUlMMmpfbi05cVlSbUNMMUdsVWE1MFlzSHlOanQ2TXc5Vml6Z1E?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOSExhUmZndGxkQjNzdnAyOUhQQjVITXd0WnRSNVFXbktELVdyZkVvdm9vWHZneXBIZXg0SU95eUQ0NWJqQ1hJVzd0eUprV2l1R1Jkek50OXNuNm1qR0tENjhyQ3QyVkduZ2dmSWtkV1JqYXA2S1RVeWlOSVA1elJZb3ZIOS1pUGZDbXNXNkVWX3RBM29TZDlvRg?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQNU1reUNtckJHX1lma3BHclQxN3FybWxXYnJiLUdPOGlkcE1STzRxcjdaT2dSNmQ5dll4T3llVFNhcVdjRURBbVU3S21TQVhXYU5rSEhHRDNPZ0V3ekUyOXR6OFlwOXRITHBrYjdEWDZnZENleUFmd2dKVkQ1eWtpUVJyc3BiV3IwQUk2ZWFvb0FYR2tjbmpJNHY5UQ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxQRVBVZTA4d0FMZFE2TFh1dGFXa01VdTJFdVpBbExjUWdVSWNuRlRsS2Q3VEFaSlZZcVdTTE9nM2plZktIQkVIcksxekZMWFhxczVKOWw1R0IzX3dGQ3NKLVd5N3RodlBYcGd3aVdNZUVCN0Q2aC1QSnVJNlBudUdDZ3hRUmpXNGR1MEhiSDF0OU1SdExoUUdrZTF4SzNSZHliWTRLdF9BNEJoeE85Rm04cEphVnIwNTVySHh1SQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNUFdrTDl3UjlkbmItVU1Yb1NfelVvaDhPMlZXdGkzdmNYQTZ0b2gwT3ZaVXQ3TldpYlhKVUtoNkhVbFpVMTI5NE04anNhSEY1a091eURsbzk5eUNfYXk5Ync1emFGTl95bDY0cGJxdURMSFVLY2JLMUlIWnlJdVF1QkVxclNWZEV2VlBtc195NXo1Wk04MGNBUm1HbXYxTDBaR0NN?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPd2RucHJYRmI4OE5lSXEwOVhiNkhHMDJBb3pHNWQ0ZzY5Z3VkMDhaaWFpcVBvaFQ2ZjZSMEZxOHUyWjNtX0NraWg1UEFVNkY2LTU4ODhDZU42TF9ZY1U5LS1HUnJja28xVFlSdF9SbmJYQWRyaDJQZGI1UDExX3VjcnpRX280VVBKa2pMOW1PUGxVajB0?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxOcVNUNGUzV2lWb3o3R1F5SVJyZ0Q1S056akEybEtlOGNpcWtmbUhOLUp2WGx2RUluckVXWFMzMDdVZUsyaTc4SjFlcGNTTERadEw5UHFCd2NVdmd0ejNDRHd1TjdMY1MxbTRUSG5iMkZGQ0xmT0UxLVlValo1NTlsVjFkcVZwQQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNdXNCYzJuZms5UjJNUVgyX0xWel9fNEhwMkVsMGJWQndNSWlxMzdmYXlDS2NpY0N5MGtGSERkTXE2Q1FSRE90MmMtdTUtdmZjcDk5ZEV0dU1KVXlyZHBibEhOOUdhTmY4bEZ0T1llbmpUWU9lRi1naDlzVjJFTl9nNkoxYTNnLWpZc08tbHA2T0Q0V2JNcFRYRVlsMVVQYjZKeWtTanliNFhZTEdsMlIwaWlQRmVZWHZBT09sLVlKNA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPLXRRWERKLTA3elo0X2E1WFZ5a0poZGtrbE82WC0wcDktZnRadm5hUHR1MWVxVGo3YnRWQU1hZU9MZnVwYWw5VDhEUXVhTDV5MTlySGI3MzNrRkFIQVoxTnJvbzlIT3BvMnd6OUMzOHJ2Ny1vNkhJOUFYQ25UWG9JS3FJUDJZZkJsSnU0RGtFMzdPTlV3Z2t4TEJRNjVfQlZKMXNzbGhnbHE2Z01ZQ3Zn?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNYWwwWFF6SVRUeWtZbDlmUm85SnJiRHJiREVhRTUtUmxLYzJxSUZIbzhFQUVFS2dDSFdNTzFsNTNhc3hEaHpFbFU0QVIxYVg0c0J0R2VWSGR3emxGcDZwTmtZS2dqS3BVN2oxQlAwd2Vma2U2cm9vN0tIdXpxTGpWNTJqamxkajVXcUtXc0ppUnhEdw?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNM1BxSmc3NUFXS1R2eXEybG9TUVl5MjlRNkdVZXBDdUpObGRyUWRNMmlzRUVtTGRISlJCNEozM1VmNlZab3BoUTh3cUxBQVF3ZXlScFJfUlhXZmFkVV90THdna2ZYY3FxLUpYVE5uR0hMY3lPd3BXcVVCTE9LMHlNY3dVQ3Ntb0hIbmlabHhmbw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPOGJNQXl4Z1M1U3kwSU9TaWZCbm5RYXhlcXFuWnE5ejhJajNweS1qLU9qQklvUEE1VG9CTUJ1a3FleFNvOGgwdUtXazZDek9GdkpGRjVMcDdNcEhKSnl3M2FQNHdtX29ucW1yaVlnSmE4VnEyZXJPSUU0UnFlUXRQTTdTd1FuOERUNnZ6dElsZkhNR2kySk54dVRlS3E4cWIzMWRTRHlIYmEwbFlfZXNZVnNGTDd1Szk1UUh4VF9YMW9QY2s?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPenJkdzNLOHNKQUtDRFZDWU8yUVdJbFZZX2xmMFNHV3ZpamNmNVRETFQxRWlSVlI2ejNrUFI2S1VYNlVaZk9rcWQwVWlvcWU2MEgwRjVXbkJmNWw3YTEyTGJXVUx4d1JWWE1XRkFkMi0xaWZhMEdhdWJIODZvdms3bHVJZnZoRzJ1RHdNZHFiTVBiU2JONms2dHFRRHh2NkJZZUE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPR2NLdEcyU1dZd3pYYTZsVWRMSTY3bGZ0WGY5bm1IY2VVaVdxX1FxeUx6T1dYaXN2Z2NzY3lUQnBZVlFTNjBsRnJHWlZMTU8tRnZOdjZSMjFOYklwSjRxQWFNX3BYTW1NVUN4S2NRenVRU3REYUFUQzhCVXU1aGNraGNQR1Q1ZmJualVQc1kwQW5oZ3B1dF8tSndB?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxPY0E1S0FhYlM1WHVGb2dWNTdFcVNkbDhHdjIzZzIxeC1wNnpvQ284TG5kOE1JRXhFN3REVDc1WXYzSU5taktqRHhCMDU5Sld6cTFEa1Mza0RqeHAyUGRVNE5oMXRqTExDSVpWbE15UFA4RG9zTEk2VlE2SktqVVQ4eg?oc=5
- https://news.google.com/rss/articles/CBMigAJBVV95cUxNdHZRTVhzU2Y0QUtrZ2VHU21ZYnNLQ1R2MUVIc283QmVFeUgzbDFjczRFSFhBVnNibTlDZWU3cTl3SnlIRnVGRW5LSmVRMkRfcElMeXlqWWhQUkdQMG5zckFsSUQtVXJpNVRYa3ZfX2xSVzhwOVQ4YWxYSEtYQ0Z5UXBCdWlXQlF6bUdPX3RWRWRfN1NRUnpYOGcwVTFYY0QwYnhZOW9WQWJUd3MtRWFqTTk2YzlvTWREOXhKcW9hWUY2ekZPQV9EY0lMZ3c4RU5GNEM5RFZGVElNd00wZzdPcjllYVZ6SjQ4aXlSNUNablB6bFpmXzBHZFdEa0JDRmdM?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
