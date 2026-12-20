# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:37:55.003134+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 4, 'ai': 13, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 11 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 52.0%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 806.3700 |
| Return 1D (%) | -6.2153 |
| Return 1W (%) | 6.5570 |
| Return 1M (%) | 14.3349 |
| Return YTD (%) | 182.7371 |
| Return 1Y (%) | 224.7982 |
| Annualized volatility (%) | 89.1281 |
| Beta vs SPY | 3.2634 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.7692 |
| Downside deviation (rf=0, %) | 55.2695 |
| Sortino (rf=0) | 2.8530 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8712 |
| Correlation vs SPY | 0.5802 |
| Tracking error vs SPY (%) | 80.9687 |
| P/E (trailing) | 7.76 |
| P/B | 4.96 |
| EV/EBITDA | 5.44 |
| Revenue growth (%) | 366.30 |
| Forward P/E (estimate) | 3.91 |
| Gross margin (%) | 84.64 |
| Operating margin (%) | 79.70 |
| Return on equity (%) | 104.48 |
| Free cash flow yield (%) | 4.81 |
| MA50 | 791.8361 |
| Close vs MA50 (%) | 1.8355 |
| MA200 | 802.2659 |
| Close vs MA200 (%) | 0.5116 |
| RSI (14, Wilder) | 54.6958 |
| MACD (12,26) | 6.8511 |
| MACD signal (9) | -14.4625 |
| MACD histogram | 21.3136 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 806.3700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -6.2153 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 6.5570 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 14.3349 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 182.7371 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 224.7982 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.1281 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.2695 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.8530 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8712 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5802 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9687 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2634 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.7692 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.9136 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 84.6390 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 79.6950 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 104.4760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8061 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 7.7558 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.6958 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 21.3136 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.8355 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.5116 -> Slightly above the moving-average trend level.

## TAILWINDS

### Micron stock surges on expanded deal with Apple ahead of highly anticipated earnings
- Summary: Micron expands partnership with Apple, boosting investor confidence and stock price ahead of earnings.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.95
- Sources: <https://news.google.com/rss/articles/CBMi4gFBVV95cUxPUFpDZVJ1NkIzaEduR3lReUpxWndLZXQwNi01NWlGRHJSZkJZNHFaQlhUdFBwRUYtVlFNSm8zV3RRNktBSmFoLS0wR1lpRWpfU3JpOUl3MFVFTFlWSzZ6RlpwNy1pT3NOM3dxdXRCZ3pLdnFhNDFMbHotMHNYSTRSdXdmcS1HQlpkcm5vS1dvRHMyU1NrX043akdWdEdSeVhmb3FpMXJrZk5VRDFKS09laWpSNC1tVUdudU4wRVJYOXR0azlTMklBQXN2Tm9VU1puLUFqNDhWcjlFNHNfRmhZRkFn?oc=5>

### Micron CEO Sanjay Mehrotra Just Delivered Fantastic News to Shareholders. But the Stock Is Down Anyway.
- Summary: CEO delivers positive news, likely earnings or guidance, but shares remain down.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxOMEt3V2NoNEpsbS1PUnZoMnN0OGVjT185UDl2MG14V2hwM3c5c3RVc3FBSHBWM01zNHJFSUVCRk5RX2dEOGRIV3lZRFF1UHdianNpbnM3ZHdMajRjajZLSW1xOFhrSy01WGlZOVZkQkZqUzg5a3liQUFNRVkybmxWREYwVlpid0lQU2hlYmtQcjFVblVrZzB3OWtwYXViSWFudFExZzF5c2x4SFp1RXRfaGlaSEREUGVpYWs5N1VpT24yRzQzd0cydWZsaTQyQU5MNHdJX1BQZlZudGJw?oc=5>

## HEADWINDS

### MU Stock Drops 5% After-Hours: Micron Posts Another Record Quarter, But $68B Revenue Outlook And Near-Term Demand Concerns Spook Wall Street
- Summary: MU Stock Drops 5% After-Hours: Micron Posts Another Record Quarter, But $68B Revenue Outlook And Near-Term Demand Concerns Spook Wall Street
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxONmhsb3c2cFRhSzhVRFBqeU16Y2pOU1NkaG9Oc1NFLUQ5cEgxaHBHYzZhZzdkS1pjZ3JFTXpjeXhac2FmNVU1N3hlTHp0Ym12ZlpiVUdLSGZhbGhvRnBaMnZQa0ZCMUx0SkJPUnNGWEdGVWtiZUZJaF9EWHpCWmlqTEJMREtuc3pLR3dlRDdTNlg?oc=5>

### Micron Technology Shares Fall 6% as Second-Quarter Revenue Outlook Falls Short of Some Analyst Expectations
- Summary: Micron Technology Shares Fall 6% as Second-Quarter Revenue Outlook Falls Short of Some Analyst Expectations
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOTld0NFNfZXpEU3ZPNm05ZUIydXpUUjNYeGNQaUdYNGhlVzZncUhreWxkVTQ1VlYtS3BCMko2Zm1FSVRvRFlJQ1QxanFXZWJzOXNIT3BxTWNuS0Q5aTFySE1ieHpqM0t5dkh1a1VEajNQQXdIeXUzdDlSTUVOakxudG1Rd0oxX2ZNYW9QNkplcXFvdnVmY0VDd0xRX3Q?oc=5>

### Micron Stock Slips Despite Record Q1 Earnings, Revenue: Details
- Summary: Despite record Q1 earnings, Micron's stock slipped, indicating market skepticism.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5>

### Micron (MU) Stock Could Trade At A Discount On Cash Flow
- Summary: Micron shares may trade at discount relative to cash flow, indicating valuation risk.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNOC1Ua0NyYzFSWUpOM2diYzFhdEFHZGV1UzEwZTVEWGtBSWk2cjVhdkZuWG5lQklwQUZJQ0FpVnM4b2s3bG1OUW1EamhzUmM0a1ppb3JsWC1xM2RrVGoxUEN3V1VlbWtvLUIzWXRkNTFFMDkxbW93ZWJuQUVxTlBiSTNneVROUGQ1Rm1LVmlDTGFiUzFGRHBV?oc=5>

### Micron stock falls despite handily topping estimates amid high expectations
- Summary: Micron's stock fell despite earnings beating estimates, reflecting high expectations.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxPanhINTgweExfc3N4VTFrWXRkSEg4czB2dVdjZGpVamUtcHlUX1N1M2dRVVByakhWRG44MU9EUDBZcjVXcWl0ZF9meld2RkdPUkxKV0FvV3ppMmZ4cmxOX3pLR1NPRDM0TjVZb2FtZ1BQc01FanFHTzBpeUN3WWtKYmpITkpfQTFhRFlrR2dVUE85QlBJelRnd09OeFp4aDlBRk5NTXNRQjBlWFR3ZW56allPZU9Ud2tfcmxuQWthTkJ1NXR0ZHJFTXQyRHdoUG5ZdUpfaEdR?oc=5>

### Micron shares drop despite record quarter, strong outlook
- Summary: Shares dropped even though quarter was record and outlook strong.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQVHpld3dxdkJHNkV3enF4endkWlllZUhTd040QXNfYV9JQ0ZEUHhXTF9qSzMzenRNNDZuYVlzb3BmUFJDNFUtYUlMdmtTQXAtTDhlSUdNdFlDRTVDbjBuT1Fld280bHEwS1gxSGNsU0FKX2ZUQ284S0NiWHgwanN6SjJNbk1oSk80WExydnpZYnFoVGRDS3RoRQ?oc=5>

### Micron Stock Falls 5% Despite Record Quarter and $36 Billion Buyback
- Summary: Stock fell 5% despite record quarter and large buyback.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPSWIzdTJJOGhtUmdVYzdINnM5RkFrbTNhV0VDODRRRTZwY1ZSVUhScU1MamNTTzJ5T3pEOF9XclFTdkZMYmNHMF9FZW1pd0QxalowQmlHTXdQbmpkOWhUZndxWEpKb3JUMXNpNkRZWC1EMTJpdGFWYWtBZHBMS25KXzZzemtqOW9EQlFXbnF4dEFRMnU3bzdVcg?oc=5>

### Micron Stock (MU) Faces Wells Fargo Downgrade Ahead of Q1 Earnings; Price Target Slashed to $860
- Summary: Wells Fargo downgrades MU, slashing price target, signaling negative outlook.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPYzJNcG95STI4TGlJM0xGUWIxT3RTNl9UMVczdTlJLUF6NEcwQ3gtNDdPb29jSEFQU3JaN1dBaVpFSFhYMG82RTlmTkEzMzdVNl92bnVtbVpPZjk5TnRUNHpiVzAwZHlmR0RrR3dhX3RZdzlqUzg0bk9GYW90UGxfcEpDOS1UNUpZQUd1M2FjcTMwb1BkcEtR?oc=5>

## CATALYSTS

### MU stock closes down 6.2% on Friday despite Micron earnings beat and record $63.6B quarter
- Summary: MU stock closes down 6.2% on Friday despite Micron earnings beat and record $63.6B quarter
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxNbGZhNnN1aGZrRExvWER5ZHVIbHRwNjhvUFlHbXpld1hNOFJvUm5YZzE3SkdEQ1lYWVN3RDMwdkdGX2NTcFN2UVozekdpa24zM1E0QWZPUVNHNXFQQkNLUTJGbU5kRVFNUU9OYW11aDRheDNBeVRPZ1JOWE5UcXh1Sm5jMHd1a1dlVXgzcW91a0t6V3ZGX1lIWGY3XzBlakFvTTdETWhHV3Z2ajMxLWVjQktCcw?oc=5>

### Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5>

### Micron Likely to Beat Q1 Earnings Estimates: How to Play MU Stock?
- Summary: Expected earnings beat may boost stock; trading strategies discussed.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOOWt3dnZQX2RLMGU0LVU4SmVrclkyMnBhUVgzVllqMDIyNDRJaDktOXNWNkJGM3p2dmFtSXdhQnA3bTJTbE5jclY0ak5GYm1zNDZ1emFNajlVMUFKYUYzVVNVOTdERDVTNUZXRHFnUHlWS3VSTGlDVUt0T01vTUNDdnVxa0dlMjd2cDJkOXZyMUVEMGZm?oc=5>

### Micron Technology Q1 2027 Earnings Call: Live updates of $MU Earnings, Stock Forecast
- Summary: Live earnings call providing real-time updates and forecasts.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOaWw2SF9ndFV2OFJ4ZUp3R1UwOFM3dkxFQzV1bHRHLTBNcHQ0ai1wTHFGSWNtMVk0MndqVXZkZkNYcG95VWNhMXEzMzluR1U3OWdJSDN4NVFDOXpEbEFHRHkxTXpwTGlXVGkteHk2M3owR0g3SW1KYXgzR1BNUmYzd0hWZE1CTUJwaTRFUWFpOFdLZUVuZzUwV2lONTIxV2NR?oc=5>

### Why Goldman Sachs Upgraded Micron (MU) Despite a Lower Target
- Summary: Goldman Sachs raised Micron’s rating, signaling confidence despite a lower price target, potentially boosting investor sentiment.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPMGFRZXN3RTdzenNNNjJuZm5xSmFZcU5WNnpvUTVCeFBPeFZDWVB1NEloN1ZPbXc0RFdNclhENWF5NFJfSjRmaFZ0b2ZNMmdoRV94WUNDbVBqdXFOYnNsVXBVbk9HdUlEN1dKWU5iQTBZX3BnZk5ER0VtRThTMEpTaVN1TG45b2c2WTVXaEdhUFdrNDlwOHFJc1I5eWRiMXM?oc=5>

### Micron Tops Views On AI-Driven Demand, But Stock Drops Late
- Summary: Micron reports strong AI demand but shares fall later in the session.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxQOVJjdU5Uc09kcHQteVZRYmJ3R3A4MlcxTHVPcjNwUl9JdWZHSHNNSXFaZnM5OVBjQVVHRklyRHVUdVpWeERVZjQzeFVjNjFJd2xlcUxlZWFNVHRMaGhrV290amVHZlFxcTB1Tk44bF9ydUsyQWlxUmtQUEY4ZXpEOUZMMDh0SjBMZEE?oc=5>

### What Micron Technology (MU) Said on Its Q1 Earnings Call
- Summary: Details from Micron's Q1 earnings call.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOTXZHc19FZ29MQWp4NmVmd08xTXJCeEM4emMxY3VYeUpIZGduYzVfcDlhQUx6eXl3U01pSUVpbTZ5dWxWcUF5X0lhYmt1WGxDOUlxVjlLTktORllvdVVvTjFzd3ctaGxOaTVFOHlhc0VTcUhmcUtBaVp0bTJLRVJRT3BHSXpWTW1IcUxNakstN1BDUWpXTkZWMA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **7.76** | **4.96** | **5.44** | **366.30** | **911,726,346,240.00 USD** | **224.80** |
| WDC | 13.37 | 14.61 | 21.59 | 55.50 | 136,665,423,872.00 USD | 108.95 |
| STX | 32.17 | 40.82 | 24.25 | 61.00 | 140,851,806,208.00 USD | 111.37 |
| NXPI | 21.53 | 5.70 | 14.18 | 19.30 | 68,959,174,656.00 USD | 25.31 |

Peers fetched as_of: 2026-12-19; MU reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-19

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-18
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 47,211,000,000.00 USD; period 2026-09-04/2026-12-03; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000044/mu-20261203.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi4gFBVV95cUxPUFpDZVJ1NkIzaEduR3lReUpxWndLZXQwNi01NWlGRHJSZkJZNHFaQlhUdFBwRUYtVlFNSm8zV3RRNktBSmFoLS0wR1lpRWpfU3JpOUl3MFVFTFlWSzZ6RlpwNy1pT3NOM3dxdXRCZ3pLdnFhNDFMbHotMHNYSTRSdXdmcS1HQlpkcm5vS1dvRHMyU1NrX043akdWdEdSeVhmb3FpMXJrZk5VRDFKS09laWpSNC1tVUdudU4wRVJYOXR0azlTMklBQXN2Tm9VU1puLUFqNDhWcjlFNHNfRmhZRkFn?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxOMEt3V2NoNEpsbS1PUnZoMnN0OGVjT185UDl2MG14V2hwM3c5c3RVc3FBSHBWM01zNHJFSUVCRk5RX2dEOGRIV3lZRFF1UHdianNpbnM3ZHdMajRjajZLSW1xOFhrSy01WGlZOVZkQkZqUzg5a3liQUFNRVkybmxWREYwVlpid0lQU2hlYmtQcjFVblVrZzB3OWtwYXViSWFudFExZzF5c2x4SFp1RXRfaGlaSEREUGVpYWs5N1VpT24yRzQzd0cydWZsaTQyQU5MNHdJX1BQZlZudGJw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxONmhsb3c2cFRhSzhVRFBqeU16Y2pOU1NkaG9Oc1NFLUQ5cEgxaHBHYzZhZzdkS1pjZ3JFTXpjeXhac2FmNVU1N3hlTHp0Ym12ZlpiVUdLSGZhbGhvRnBaMnZQa0ZCMUx0SkJPUnNGWEdGVWtiZUZJaF9EWHpCWmlqTEJMREtuc3pLR3dlRDdTNlg?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOTld0NFNfZXpEU3ZPNm05ZUIydXpUUjNYeGNQaUdYNGhlVzZncUhreWxkVTQ1VlYtS3BCMko2Zm1FSVRvRFlJQ1QxanFXZWJzOXNIT3BxTWNuS0Q5aTFySE1ieHpqM0t5dkh1a1VEajNQQXdIeXUzdDlSTUVOakxudG1Rd0oxX2ZNYW9QNkplcXFvdnVmY0VDd0xRX3Q?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNOC1Ua0NyYzFSWUpOM2diYzFhdEFHZGV1UzEwZTVEWGtBSWk2cjVhdkZuWG5lQklwQUZJQ0FpVnM4b2s3bG1OUW1EamhzUmM0a1ppb3JsWC1xM2RrVGoxUEN3V1VlbWtvLUIzWXRkNTFFMDkxbW93ZWJuQUVxTlBiSTNneVROUGQ1Rm1LVmlDTGFiUzFGRHBV?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxPanhINTgweExfc3N4VTFrWXRkSEg4czB2dVdjZGpVamUtcHlUX1N1M2dRVVByakhWRG44MU9EUDBZcjVXcWl0ZF9meld2RkdPUkxKV0FvV3ppMmZ4cmxOX3pLR1NPRDM0TjVZb2FtZ1BQc01FanFHTzBpeUN3WWtKYmpITkpfQTFhRFlrR2dVUE85QlBJelRnd09OeFp4aDlBRk5NTXNRQjBlWFR3ZW56allPZU9Ud2tfcmxuQWthTkJ1NXR0ZHJFTXQyRHdoUG5ZdUpfaEdR?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQVHpld3dxdkJHNkV3enF4endkWlllZUhTd040QXNfYV9JQ0ZEUHhXTF9qSzMzenRNNDZuYVlzb3BmUFJDNFUtYUlMdmtTQXAtTDhlSUdNdFlDRTVDbjBuT1Fld280bHEwS1gxSGNsU0FKX2ZUQ284S0NiWHgwanN6SjJNbk1oSk80WExydnpZYnFoVGRDS3RoRQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPSWIzdTJJOGhtUmdVYzdINnM5RkFrbTNhV0VDODRRRTZwY1ZSVUhScU1MamNTTzJ5T3pEOF9XclFTdkZMYmNHMF9FZW1pd0QxalowQmlHTXdQbmpkOWhUZndxWEpKb3JUMXNpNkRZWC1EMTJpdGFWYWtBZHBMS25KXzZzemtqOW9EQlFXbnF4dEFRMnU3bzdVcg?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxPYzJNcG95STI4TGlJM0xGUWIxT3RTNl9UMVczdTlJLUF6NEcwQ3gtNDdPb29jSEFQU3JaN1dBaVpFSFhYMG82RTlmTkEzMzdVNl92bnVtbVpPZjk5TnRUNHpiVzAwZHlmR0RrR3dhX3RZdzlqUzg0bk9GYW90UGxfcEpDOS1UNUpZQUd1M2FjcTMwb1BkcEtR?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxNbGZhNnN1aGZrRExvWER5ZHVIbHRwNjhvUFlHbXpld1hNOFJvUm5YZzE3SkdEQ1lYWVN3RDMwdkdGX2NTcFN2UVozekdpa24zM1E0QWZPUVNHNXFQQkNLUTJGbU5kRVFNUU9OYW11aDRheDNBeVRPZ1JOWE5UcXh1Sm5jMHd1a1dlVXgzcW91a0t6V3ZGX1lIWGY3XzBlakFvTTdETWhHV3Z2ajMxLWVjQktCcw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOOWt3dnZQX2RLMGU0LVU4SmVrclkyMnBhUVgzVllqMDIyNDRJaDktOXNWNkJGM3p2dmFtSXdhQnA3bTJTbE5jclY0ak5GYm1zNDZ1emFNajlVMUFKYUYzVVNVOTdERDVTNUZXRHFnUHlWS3VSTGlDVUt0T01vTUNDdnVxa0dlMjd2cDJkOXZyMUVEMGZm?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOaWw2SF9ndFV2OFJ4ZUp3R1UwOFM3dkxFQzV1bHRHLTBNcHQ0ai1wTHFGSWNtMVk0MndqVXZkZkNYcG95VWNhMXEzMzluR1U3OWdJSDN4NVFDOXpEbEFHRHkxTXpwTGlXVGkteHk2M3owR0g3SW1KYXgzR1BNUmYzd0hWZE1CTUJwaTRFUWFpOFdLZUVuZzUwV2lONTIxV2NR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPMGFRZXN3RTdzenNNNjJuZm5xSmFZcU5WNnpvUTVCeFBPeFZDWVB1NEloN1ZPbXc0RFdNclhENWF5NFJfSjRmaFZ0b2ZNMmdoRV94WUNDbVBqdXFOYnNsVXBVbk9HdUlEN1dKWU5iQTBZX3BnZk5ER0VtRThTMEpTaVN1TG45b2c2WTVXaEdhUFdrNDlwOHFJc1I5eWRiMXM?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxQOVJjdU5Uc09kcHQteVZRYmJ3R3A4MlcxTHVPcjNwUl9JdWZHSHNNSXFaZnM5OVBjQVVHRklyRHVUdVpWeERVZjQzeFVjNjFJd2xlcUxlZWFNVHRMaGhrV290amVHZlFxcTB1Tk44bF9ydUsyQWlxUmtQUEY4ZXpEOUZMMDh0SjBMZEE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOTXZHc19FZ29MQWp4NmVmd08xTXJCeEM4emMxY3VYeUpIZGduYzVfcDlhQUx6eXl3U01pSUVpbTZ5dWxWcUF5X0lhYmt1WGxDOUlxVjlLTktORllvdVVvTjFzd3ctaGxOaTVFOHlhc0VTcUhmcUtBaVp0bTJLRVJRT3BHSXpWTW1IcUxNakstN1BDUWpXTkZWMA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
