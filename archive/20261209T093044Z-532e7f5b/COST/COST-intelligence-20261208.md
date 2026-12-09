# COST Intelligence Report

- ticker: **COST**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/COST/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/COST/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:43:22.424109+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 6, 'ai': 10, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/COST** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 14 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 13.64%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1085.8600 |
| Return 1D (%) | -0.9911 |
| Return 1W (%) | 0.8170 |
| Return 1M (%) | 5.9611 |
| Return YTD (%) | 30.2211 |
| Return 1Y (%) | 26.5266 |
| Annualized volatility (%) | 20.2272 |
| Beta vs SPY | -0.1720 |
| Max drawdown (%) | -18.1993 |
| Sharpe (rf=0) | 1.2691 |
| Downside deviation (rf=0, %) | 13.4233 |
| Sortino (rf=0) | 1.9124 |
| Historical VaR 95% (1D, %) | 2.0425 |
| Historical ES 95% (1D, %) | 2.6746 |
| Correlation vs SPY | -0.1286 |
| Tracking error vs SPY (%) | 26.7702 |
| P/E (trailing) | 52.31 |
| P/B | 13.44 |
| EV/EBITDA | 33.14 |
| Revenue growth (%) | 11.10 |
| Forward P/E (estimate) | 43.33 |
| Gross margin (%) | 12.77 |
| Operating margin (%) | 3.80 |
| Return on equity (%) | 28.40 |
| Free cash flow yield (%) | 1.40 |
| MA50 | 1005.0920 |
| Close vs MA50 (%) | 8.0359 |
| MA200 | 956.6234 |
| Close vs MA200 (%) | 13.5097 |
| RSI (14, Wilder) | 60.4800 |
| MACD (12,26) | 24.9168 |
| MACD signal (9) | 28.2931 |
| MACD histogram | -3.3763 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'COST': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1085.8600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.9911 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.8170 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 5.9611 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 30.2211 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.5266 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 20.2272 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 13.4233 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9124 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0425 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.6746 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1286 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 26.7702 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.1720 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -18.1993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.2691 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 43.3346 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 12.7660 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 3.7970 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 28.4020 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.4034 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 52.3054 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 60.4800 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.3763 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.0359 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.5097 -> Clearly above the moving-average trend level.

## TAILWINDS

### Costco Stock Is Gaining Friday: What's Going On?
- Summary: Costco Stock Is Gaining Friday: What's Going On?
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxPZFZGSnJSMXE3S1NzRWJQNEMwd3NqZVkzSEpSVi1zMEtHRWc5VXAtQTZYTHZ0ZVJVZW51UzZVcUluM2xCcURzS2hlUlVpazNsNTNYR0ZTeUNkQlFwbXVtWC1WWnJFSU1hbFNZRGMwUVVnN1ItRURNMkVzUVk4T2FJbVRmbnh6aFVCekRoMjVkbngxLXYwOW9wRXVLTmV6a3JUTDNJMGtyMGF1Zw?oc=5>

### Costco Stocks Rise 0.68% Ahead of Thursday's Earnings Test at 53 Times Earnings
- Summary: Costco Stocks Rise 0.68% Ahead of Thursday's Earnings Test at 53 Times Earnings
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxQb0RnX0plMUcwemdNZUVXNHhxejJQUko0MW5ERmhjdlFmcTFpa2NkeS1UR2RFS1JtY2cyY2ZxdTJCWk1BbHJPeGFUU3pNcXExMVdUdlF4RnVCX2hNVmdHQ0JhNm55X2ZCdlAwWWN1ZFdBaV9wVEtuOXIxc1ZyTzFaZlNEejAzNmdkNTg1eW11QWE5RW1mT2p5RTNzZ1VsTXhjTUlTdTdrYXQxSktudDVPLXZGaUE2ZXZ4NXkwT0sxcWcyVG1RQ2VrOHFwZEZiV1BsdlQ1Nw?oc=5>

### Costco shoppers stock up in November as tech outages factor in (COST:NASDAQ)
- Summary: Costco shoppers stock up in November as tech outages factor in (COST:NASDAQ)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQNU5Ja3AzVUJLbW9vbk51RGVWTllvdjZyMFIxaV9EWVpYenB4MjQ5cnpRbDJBaC1sY1FKRUQ0enJwaHFnUXZucWxjbDllYVhpZGtzdG1YZW0tdEZFbUVwelJXdnpvQk9XTXVqR0VLdVk2OGFndllqQ1AzZVdfNDVUSDl6TFp0aUQ3RkZCbm1XV3h1M3Q0NndudEd6dVZnVldKNmc?oc=5>

### The Microsoft Outage Just Gave Costco Stock a Major Boost. Here’s Why COST Bulls Are Excited.
- Summary: A Microsoft outage caused a surge in Costco shares, boosting investor sentiment and driving a short‑term price rally.
- Date: 2026-12-06 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxNRWROT1B4aFAzWmJEbXFfWmdCRWMxUmlxeFFyQ1VPcjFzbzg0aGhxNHVycmViODRkTFRuaGRyeW9uV0Y3MGlOSHd4eVE3U2V4R3N5bUNpejJMZUFub2dTZG4zckVVUFVDd2M5NDFySngxQjNhOGRpSU0wSFZXWVhJR005R29VRnlYT1ZpekRNSW5CYmFxakk1RXFYdUlkZWctN3R4ZC13WjBTSmw3dUJfM0RKUVZSLTVXY1c0dzFoeGxjWXlxYVd3V1BnNVVMYkE?oc=5>

### Bank of America Spots Major Advantage for Costco Stock
- Summary: Bank of America identifies a key advantage for Costco, implying positive outlook.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxOMWlyUmRYLWJuTGg4cTRGY0ZNSTJFMzBUdHVyY1hUTTVyZ0xYdXMxNkdZTDRkV0hvNWRqM3E3cW0wRTVjY01fd2MxYUlkeFI5MWRxLUpmdjdCeUxsRC12UXhXNk1yUzRILWU4TGNQbnNfdTlDWUR0d3lZcGx6Y1J4MHFIN3ZVaDBJVlB0RVhIWFJWMkdjb1UzcHFQN0VzdUs1Y0R3NTF3VHJYOWhnQzF5RWNhbGE?oc=5>

### Costco's stock run follows a fee hike, new rules and strong sales
- Summary: Fee hike, new rules, and strong sales drive recent stock performance.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNbWctSTkwWnpfcWN6cERMY09RbDY1RnBrMlNnZWNqcENpS1hWc3k5ak9RT2VFVmE4T0l4THd5N3Z4SWtCNTZhWEt0Sl8zOUdJWWcxY3o2RGg4UHdmS0I4M0JzYTRmU2pYc3hvQVluNUszVVN4enNBMUZOSGJ1THRITFF4SjhuaEc0Vjhwem1vTWFfNW8?oc=5>

### As Nvidia and Other AI Stocks Bleed Red for 2026, Powerhouse Costco Stock Is Up More Than 25%
- Summary: Costco shares surged over 25% amid broader AI stock decline, indicating strong investor confidence.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQY2dUTzRyT05wZjZHVnY0eFZVdUhRNlgxZ21hMi1BYWJ0RF9PYUNSZHdpNkZ2RTJIcnpmbVBRQmNUQjNxd2ltSmYyeUV3eE9NT0FhQkVyRGdhc2hhZnhEenN0MG9zVGtCS1ZWdGlaa1BOOEdmMUN4S0RnWkYtbjJaa05DM1FjSHJBZHNDbHpDWWxDTllobTZYUWMwMDhsMk5NcWVHN1AyY2I2UG9ZZ0Z2a0lpdTBmNWdhQlRNeDM0V1VDYUhKVjViaXo2SzFLNDBB?oc=5>

### How Much Do Costco Memberships Really Contribute to Profit?
- Summary: An analysis examines the profitability impact of Costco memberships, assessing revenue contribution and margin implications.
- Date: 2026-12-06 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQc09NWThISXloSDlfTTktb0xEMFRBd2pDSTUtWUVLNV9wWjB1QThPTWw3YVNiUGdMVEFPYlJMWWEyY2pidEFUeTc1V0xuWUJaMnFiY2w0cVdMVzgyYmt0S0tnWkk0V2RDSzltaGdDcDVQNXo0UWpXNXcwTlFlQnd4dEQ3ZlE0ckVzc0RrNW5EaTkxbDU5b2lUcXdYc3NjaU9UTXdj?oc=5>

## HEADWINDS

### Michael Burry Is Shorting Costco on Valuation Concerns. How You Should View COST Stock Now.
- Summary: Investor Burry’s short position signals valuation worries, potentially dampening market sentiment.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOWUtNcXJMQU1fYzBRX01jUDBjVmRiV1FvVTZxYXlsRHkyay00a0RrS1NwS0FuNDYzblVLWHRua0dES2t5ck1OUmJyTnN1RGFXREtxQXBJdVdVYkNVOXRTdkhRenVTSnJ0ZVdhR1ZvR0RXbGt1NUVUM1A1M2J3bHFJZDlqNXRnMUtYdzFwcXZnVGtJMno1NnJqN3EtcnpQR01SMGxUVW5lUy1aYzdRemZyc3c4YzIyQnpiN3JrX3hXNnUzLVhxSlJmMkZKdEZ5QQ?oc=5>

## CATALYSTS

### Costco Stock Is Near a Record at 53 Times Earnings. Time to Take Profits Before Thursday?
- Summary: Costco Stock Is Near a Record at 53 Times Earnings. Time to Take Profits Before Thursday?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQbmNZQ3JzVlBKbS1fWWp5RkIwZ0hHNXpHZjYwbU50Z1RDaWZIOTFkNGVIc3VBNE9qSW5QMXlWLTY4ay1JSmZBLUxkc2JYN1I1SXVDOGN2NzhTQlFIeDB5bnltcmV4ZEE1NE5vQkdQdFVmdmFkVUNGUUJOYmtpemp1ZUlsSjJ0Zm5kYjNJQWZWZm9FbDhBZUNpYm83WHZfWWhYSnU5c3RNeWJ4Wm9icTNLV2hxZDdpczNJT190V0lTS09QNEtIbUtWcjFudw?oc=5>

### COSTCO Q1 2027 Earnings Preview: Recent $COST Insider Trading, Hedge Fund Activity, and More
- Summary: COSTCO Q1 2027 Earnings Preview: Recent $COST Insider Trading, Hedge Fund Activity, and More
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizgFBVV95cUxOUXgySkRHTFJUeWxDNTBCS1ZmYlNrTklSNDRaM0E0RjRYVW1MdGtBdXhmZnYzSGZyNmdRemdvVWlad0Z6LWttNUhhUG9fVFRLOWNjOXpqQUZabjRWODI4Z3NmMEp5RW9CcEVJamVQS3RjQW9UNUNNRXVWc1UtTkVUcmRwdEVjNFVDaTdQX0I2MnpRYXV6dDlGWjdzNG5wbG5rM0RzUnV5OFkwYWczSDhCOU5RQXUwak5teGk2MXVPeEhuVjZJbFRWS2hrbEVuUQ?oc=5>

### Costco Stock (COST) Faces Valuation Test as Retailer Heads into Q1 Earnings
- Summary: Costco Stock (COST) Faces Valuation Test as Retailer Heads into Q1 Earnings
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPdEMtaVd6ZllEWkZFN2JkT2ZKbGE2OVdlc2lGMnRDWVRHQVdDNzFQTmJ6WHozVFZQUW9CM1R3S3pRbW1FMnE2VTg3YU40TjRzajlVTkNTbG52VUVfV29lallUSGV0elFmVndqeHdrcFpfUWl6eHlQUWc0bWp2cXl6NDg4RGt2U0NlTUtjS2RVSzVHM1pNUHlHdXpwM1A3aDB6aXZXdmp3?oc=5>

### Seeking Clues to Costco (COST) Q1 Earnings? A Peek Into Wall Street Projections for Key Metrics
- Summary: Wall Street projections for Q1 key metrics provide earnings insight.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOTGxhLUd4Y3hNMTFvRl84T1VjLUFxTFJ4SnpSSVFPdHVlN1FURDBnMTJrbkVIaXBvMmhyeUNXZFE2TVNNSkp0R3J0NHVjcGpSVVpGVEZQZFU3dlBSYlpOSHR1UXdxRXdDeEg0YWVZWk5jdUdhUG93c2tVenFYV2JTdXhPeXhTYkpEMi05QWpwN1BXQWlHeEljbFg4NDFhaWotdUtsRExJZlN6cTNmYmpR?oc=5>

### Costco Q1 Preview: Top Line Known, Membership Fees and Margins in Focus
- Summary: Preview of Q1 focusing on top line, fees, and margins.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPS3VzSXhfcUQ0M1FRdHFROUtqSVNNcldjV2t3Y3U1M0R3bXRzZmljRjVnc2dWQU5zcWc3a1pXaXItSUstdWQxX2dyZVY1OEZSV0pYN0dCazRmUlFDcHB0a29KTXdoSUFRRGZVdDRwRVlBbzIxV0dXSWM5aEJtaXhlSFhHczF6S0F4SnZyRk9xQy12a0g4U1MzeC1Bd295Vk16Nmo2dVh3VVNYd2FfYl85TUtjZVplbVlSNlU0ejdjLTFMMjY1UGhzWXFR?oc=5>

### Costco Has Beaten the Market for Years. Can It Keep Going in 2027?
- Summary: Analysts question if Costco can sustain its outperformance into 2027, highlighting potential challenges and opportunities.
- Date: 2026-12-05 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeHl4TkVqd2lNUnNMUkhGXzduNkYyXzAyTVRfLTdKbzRscTRIWDdHdVl6VUhwYmhCbUlicmpsUUx5UmRxWTkzNnJ3MXNkR0gyZnYyRlBGZEt1bS1HbWtlbTlnbVdBZERLTkFlUlo2TVpYVmtMdFVtSXRBTVNfRWZ1cHhDLVRIOEJOSl9fcDkwNHRINjRTMjhPSENTcWpWUU1pZHBuQTUzNHlUYXc?oc=5>

### A special cash dividend at Costco (COST) triggered a required 236-stock-unit adjustment for EVP Javier Polit.
- Summary: Costco announced a special cash dividend, prompting a 236‑stock‑unit adjustment for EVP Javier Polit.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNSndWeloyazVYY0dkRTJmZ0lkMjdXVjB0ZllRbGM2bzdBVldhd09xa2NhdUpoek5IUzlwQWdjN0c5QXU1MXY5Y2hLakJCM0pHN1FQRDl6TTVPZDY3QmRtVkQzczh1dW1VQjZlQmpYRkVVTDlFTTROZjNXMGZINmpsNy11d3UtbDh3VmhYMmtyWndqRzdJWjVFb1JFSmdqN0NYb3Jkck5qeDg0UG9YVXhfcGxyUHY5Z2RvWFlF?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **COST** | **52.31** | **13.44** | **33.14** | **11.10** | **481,176,420,352.00 USD** | **26.53** |
| WMT | 45.76 | 10.21 | 23.46 | 5.20 | 1,000,181,923,840.00 USD | 12.16 |
| TGT | 16.60 | 4.28 | 10.52 | 7.10 | 78,632,255,488.00 USD | 93.12 |
| BJ | 19.97 | 5.38 | 15.24 | 17.50 | 12,965,891,072.00 USD | 12.24 |

Peers fetched as_of: 2026-12-08; COST reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-24
- Next expected earnings: 2026-12-10 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-10-07
- Revenue (latest available single quarter): 69,597,000,000.00 USD; period 2025-11-24/2026-02-15; fiscal year/reporting period 2026/Q2
- Net income (latest available single quarter): 2,192,000,000.00 USD; period 2026-02-16/2026-05-10; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/909832/000090983226000093/cost-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiqgFBVV95cUxPZFZGSnJSMXE3S1NzRWJQNEMwd3NqZVkzSEpSVi1zMEtHRWc5VXAtQTZYTHZ0ZVJVZW51UzZVcUluM2xCcURzS2hlUlVpazNsNTNYR0ZTeUNkQlFwbXVtWC1WWnJFSU1hbFNZRGMwUVVnN1ItRURNMkVzUVk4T2FJbVRmbnh6aFVCekRoMjVkbngxLXYwOW9wRXVLTmV6a3JUTDNJMGtyMGF1Zw?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxQb0RnX0plMUcwemdNZUVXNHhxejJQUko0MW5ERmhjdlFmcTFpa2NkeS1UR2RFS1JtY2cyY2ZxdTJCWk1BbHJPeGFUU3pNcXExMVdUdlF4RnVCX2hNVmdHQ0JhNm55X2ZCdlAwWWN1ZFdBaV9wVEtuOXIxc1ZyTzFaZlNEejAzNmdkNTg1eW11QWE5RW1mT2p5RTNzZ1VsTXhjTUlTdTdrYXQxSktudDVPLXZGaUE2ZXZ4NXkwT0sxcWcyVG1RQ2VrOHFwZEZiV1BsdlQ1Nw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQNU5Ja3AzVUJLbW9vbk51RGVWTllvdjZyMFIxaV9EWVpYenB4MjQ5cnpRbDJBaC1sY1FKRUQ0enJwaHFnUXZucWxjbDllYVhpZGtzdG1YZW0tdEZFbUVwelJXdnpvQk9XTXVqR0VLdVk2OGFndllqQ1AzZVdfNDVUSDl6TFp0aUQ3RkZCbm1XV3h1M3Q0NndudEd6dVZnVldKNmc?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxNRWROT1B4aFAzWmJEbXFfWmdCRWMxUmlxeFFyQ1VPcjFzbzg0aGhxNHVycmViODRkTFRuaGRyeW9uV0Y3MGlOSHd4eVE3U2V4R3N5bUNpejJMZUFub2dTZG4zckVVUFVDd2M5NDFySngxQjNhOGRpSU0wSFZXWVhJR005R29VRnlYT1ZpekRNSW5CYmFxakk1RXFYdUlkZWctN3R4ZC13WjBTSmw3dUJfM0RKUVZSLTVXY1c0dzFoeGxjWXlxYVd3V1BnNVVMYkE?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxOMWlyUmRYLWJuTGg4cTRGY0ZNSTJFMzBUdHVyY1hUTTVyZ0xYdXMxNkdZTDRkV0hvNWRqM3E3cW0wRTVjY01fd2MxYUlkeFI5MWRxLUpmdjdCeUxsRC12UXhXNk1yUzRILWU4TGNQbnNfdTlDWUR0d3lZcGx6Y1J4MHFIN3ZVaDBJVlB0RVhIWFJWMkdjb1UzcHFQN0VzdUs1Y0R3NTF3VHJYOWhnQzF5RWNhbGE?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNbWctSTkwWnpfcWN6cERMY09RbDY1RnBrMlNnZWNqcENpS1hWc3k5ak9RT2VFVmE4T0l4THd5N3Z4SWtCNTZhWEt0Sl8zOUdJWWcxY3o2RGg4UHdmS0I4M0JzYTRmU2pYc3hvQVluNUszVVN4enNBMUZOSGJ1THRITFF4SjhuaEc0Vjhwem1vTWFfNW8?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQY2dUTzRyT05wZjZHVnY0eFZVdUhRNlgxZ21hMi1BYWJ0RF9PYUNSZHdpNkZ2RTJIcnpmbVBRQmNUQjNxd2ltSmYyeUV3eE9NT0FhQkVyRGdhc2hhZnhEenN0MG9zVGtCS1ZWdGlaa1BOOEdmMUN4S0RnWkYtbjJaa05DM1FjSHJBZHNDbHpDWWxDTllobTZYUWMwMDhsMk5NcWVHN1AyY2I2UG9ZZ0Z2a0lpdTBmNWdhQlRNeDM0V1VDYUhKVjViaXo2SzFLNDBB?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQc09NWThISXloSDlfTTktb0xEMFRBd2pDSTUtWUVLNV9wWjB1QThPTWw3YVNiUGdMVEFPYlJMWWEyY2pidEFUeTc1V0xuWUJaMnFiY2w0cVdMVzgyYmt0S0tnWkk0V2RDSzltaGdDcDVQNXo0UWpXNXcwTlFlQnd4dEQ3ZlE0ckVzc0RrNW5EaTkxbDU5b2lUcXdYc3NjaU9UTXdj?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOWUtNcXJMQU1fYzBRX01jUDBjVmRiV1FvVTZxYXlsRHkyay00a0RrS1NwS0FuNDYzblVLWHRua0dES2t5ck1OUmJyTnN1RGFXREtxQXBJdVdVYkNVOXRTdkhRenVTSnJ0ZVdhR1ZvR0RXbGt1NUVUM1A1M2J3bHFJZDlqNXRnMUtYdzFwcXZnVGtJMno1NnJqN3EtcnpQR01SMGxUVW5lUy1aYzdRemZyc3c4YzIyQnpiN3JrX3hXNnUzLVhxSlJmMkZKdEZ5QQ?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQbmNZQ3JzVlBKbS1fWWp5RkIwZ0hHNXpHZjYwbU50Z1RDaWZIOTFkNGVIc3VBNE9qSW5QMXlWLTY4ay1JSmZBLUxkc2JYN1I1SXVDOGN2NzhTQlFIeDB5bnltcmV4ZEE1NE5vQkdQdFVmdmFkVUNGUUJOYmtpemp1ZUlsSjJ0Zm5kYjNJQWZWZm9FbDhBZUNpYm83WHZfWWhYSnU5c3RNeWJ4Wm9icTNLV2hxZDdpczNJT190V0lTS09QNEtIbUtWcjFudw?oc=5
- https://news.google.com/rss/articles/CBMizgFBVV95cUxOUXgySkRHTFJUeWxDNTBCS1ZmYlNrTklSNDRaM0E0RjRYVW1MdGtBdXhmZnYzSGZyNmdRemdvVWlad0Z6LWttNUhhUG9fVFRLOWNjOXpqQUZabjRWODI4Z3NmMEp5RW9CcEVJamVQS3RjQW9UNUNNRXVWc1UtTkVUcmRwdEVjNFVDaTdQX0I2MnpRYXV6dDlGWjdzNG5wbG5rM0RzUnV5OFkwYWczSDhCOU5RQXUwak5teGk2MXVPeEhuVjZJbFRWS2hrbEVuUQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPdEMtaVd6ZllEWkZFN2JkT2ZKbGE2OVdlc2lGMnRDWVRHQVdDNzFQTmJ6WHozVFZQUW9CM1R3S3pRbW1FMnE2VTg3YU40TjRzajlVTkNTbG52VUVfV29lallUSGV0elFmVndqeHdrcFpfUWl6eHlQUWc0bWp2cXl6NDg4RGt2U0NlTUtjS2RVSzVHM1pNUHlHdXpwM1A3aDB6aXZXdmp3?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOTGxhLUd4Y3hNMTFvRl84T1VjLUFxTFJ4SnpSSVFPdHVlN1FURDBnMTJrbkVIaXBvMmhyeUNXZFE2TVNNSkp0R3J0NHVjcGpSVVpGVEZQZFU3dlBSYlpOSHR1UXdxRXdDeEg0YWVZWk5jdUdhUG93c2tVenFYV2JTdXhPeXhTYkpEMi05QWpwN1BXQWlHeEljbFg4NDFhaWotdUtsRExJZlN6cTNmYmpR?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPS3VzSXhfcUQ0M1FRdHFROUtqSVNNcldjV2t3Y3U1M0R3bXRzZmljRjVnc2dWQU5zcWc3a1pXaXItSUstdWQxX2dyZVY1OEZSV0pYN0dCazRmUlFDcHB0a29KTXdoSUFRRGZVdDRwRVlBbzIxV0dXSWM5aEJtaXhlSFhHczF6S0F4SnZyRk9xQy12a0g4U1MzeC1Bd295Vk16Nmo2dVh3VVNYd2FfYl85TUtjZVplbVlSNlU0ejdjLTFMMjY1UGhzWXFR?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxPeHl4TkVqd2lNUnNMUkhGXzduNkYyXzAyTVRfLTdKbzRscTRIWDdHdVl6VUhwYmhCbUlicmpsUUx5UmRxWTkzNnJ3MXNkR0gyZnYyRlBGZEt1bS1HbWtlbTlnbVdBZERLTkFlUlo2TVpYVmtMdFVtSXRBTVNfRWZ1cHhDLVRIOEJOSl9fcDkwNHRINjRTMjhPSENTcWpWUU1pZHBuQTUzNHlUYXc?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNSndWeloyazVYY0dkRTJmZ0lkMjdXVjB0ZllRbGM2bzdBVldhd09xa2NhdUpoek5IUzlwQWdjN0c5QXU1MXY5Y2hLakJCM0pHN1FQRDl6TTVPZDY3QmRtVkQzczh1dW1VQjZlQmpYRkVVTDlFTTROZjNXMGZINmpsNy11d3UtbDh3VmhYMmtyWndqRzdJWjVFb1JFSmdqN0NYb3Jkck5qeDg0UG9YVXhfcGxyUHY5Z2RvWFlF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
