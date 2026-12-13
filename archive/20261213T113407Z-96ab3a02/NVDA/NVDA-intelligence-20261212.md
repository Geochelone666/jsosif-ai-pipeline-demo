# NVDA Intelligence Report

- ticker: **NVDA**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/NVDA/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVDA/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:44:03.938519+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 8, 'ai': 8, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/NVDA** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 8 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 41.67%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 127.5300 |
| Return 1D (%) | 1.5609 |
| Return 1W (%) | -8.1262 |
| Return 1M (%) | -26.4757 |
| Return YTD (%) | -31.3497 |
| Return 1Y (%) | -29.2363 |
| Annualized volatility (%) | 53.5157 |
| Beta vs SPY | 2.4520 |
| Max drawdown (%) | -47.5297 |
| Sharpe (rf=0) | -0.3949 |
| Downside deviation (rf=0, %) | 33.9186 |
| Sortino (rf=0) | -0.6231 |
| Historical VaR 95% (1D, %) | 4.4086 |
| Historical ES 95% (1D, %) | 6.4509 |
| Correlation vs SPY | 0.7056 |
| Tracking error vs SPY (%) | 44.0220 |
| P/E (trailing) | 13.70 |
| P/B | 11.51 |
| EV/EBITDA | 12.34 |
| Revenue growth (%) | 103.20 |
| Forward P/E (estimate) | 7.66 |
| Gross margin (%) | 74.92 |
| Operating margin (%) | 66.08 |
| Return on equity (%) | 117.36 |
| Free cash flow yield (%) | 3.21 |
| MA50 | 184.5768 |
| Close vs MA50 (%) | -30.9068 |
| MA200 | 199.6951 |
| Close vs MA200 (%) | -36.1376 |
| RSI (14, Wilder) | 32.6447 |
| MACD (12,26) | -15.0851 |
| MACD signal (9) | -14.7833 |
| MACD histogram | -0.3018 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVDA': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 127.5300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5609 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -8.1262 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -26.4757 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -31.3497 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -29.2363 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 53.5157 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.9186 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.6231 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.4086 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.4509 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.7056 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 44.0220 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.4520 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.5297 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.3949 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 7.6587 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 74.9210 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 66.0820 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 117.3640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 3.2129 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.6982 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 32.6447 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.3018 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -30.9068 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -36.1376 -> Clearly below the moving-average trend level.

## TAILWINDS

### Nvidia stock pops as chip sector attempts to rebound
- Summary: Nvidia stock pops as chip sector attempts to rebound
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOWWs5MEkyVVBOdU1DUVJxU3J5NGl1ZE9zMXJYcndRQVloeXZwRzB4cWJkQXhDMmFBZGZfTDhlNXdoUm5kWVJuY3MyY2hwVl9NZVY1bHNXSHl6cTh1RWdLZVAzREtjcXozcTRFQlVQY0c4UzQ1UmhyRTlqT3o4MnZ3aHpRcnYwYmF0REpGampOb0NOMGkzMklIVDAyS2hReVE3aTNRMl9xdFc0SXRvRVVHajRn?oc=5>

### Nvidia and Apple Stocks: Wall Street Says to Buy 1 and Avoid the Other in 2027
- Summary: Wall Street recommends buying Nvidia, indicating bullish sentiment for the company.
- Date: 2026-12-10 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNaG1QN0lldTZTQkJEbUdKS1JQemdLdERHMzFRXzg1QXlZZnMyRklzSVNVYmpDVnVvcElzSGZjYVUyNFEtcjFQYzFIX3ZTa3o5NlNKV3N2VC1sbVVPYjNaOWZuZ0pIRTBkSUx3WVdfbUxpRktXcUxxOEhzckdWMGJIdmQwOGQtb09lNzM2ekg4R0Jmb2hBNjhjbUJ6cnltMTNhUThwVFVNMk00c3REcFFzLU1uWjA1c1RxRGdlZ0lB?oc=5>

### Nvidia: 10-Q Filing Overcomes One of Many Steps Needed to Resolve the Company's Turmoil
- Summary: Positive 10-Q filing suggests progress in resolving company issues.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQeXRQMlBnT2FCUVQxU3BuVzhFcnNhYkdhZTZjZk1TYnRVbXpnV3NvdGJBRllpaHlScU11U2J1eHVuOUt4eFJrOHJibC1COTZXQzcyU0h3U3hIN05qcWhMUlZMbWtNYWxrTVlLVEUxb01ubVNOcThQNmM1eTM2cVVSc0s4QkUyTWI0ajVWOV9la2Q1QkdOek1WZElPVmdTdDBTeDA3VHQ5eVdxUTBuZDd6QV83TXpCbzh0VXNn?oc=5>

### What's Going On With NVIDIA Stock Friday?
- Summary: Analysis of recent price movements and market sentiment for Nvidia on Friday.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNMTFEdy1kY2dWRGd1RnhxcXlMNGp2elRLM3pZblpLS3NuSGZxbTdpYjR1NkVJTGJia3pBN2J0Q2RERUxUYk9kYkhGSXNvNEd3dnViYUJUblNfXzNSYTh5WktLbE81XzYzbVF5WUZuOUtjVWFDYWJQQTdtUE81MTRHcV9JTkxTeC1rOWNKOVJEOVZHcU5jRXBfdVNWOWFFTk1hUVVlZQ?oc=5>

### Nvidia stock tests a 13-year floor at a valuation not seen since 2008
- Summary: Nvidia shares hit a low not seen in 13 years, indicating a potential market correction.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPdWltTW9fV201REpzYzB0SmQwSDFtVmNoQTZjZjF3MFB4emdZSTV4dFVlVmhoLXlydl9ucExTLTZjRnFSRmQwQkE4cXpNZThfS24zNEUtSmtfRmI3aWxZaDVLblhZR1pVUXU3Zm93WE1MbVg5bjhlVDAxdXg2VHhUc21wVkIxbDFiV1FldjBReHZ6S0QxQW9hWVNnR1FERjlWNEtzejRwSGxydnJReUhqcFVQdUR6Q2xKbVNWNDhfdzBkZU04?oc=5>

## HEADWINDS

### Nvidia Stock Falls Anew After Disclosure Of Risks
- Summary: Nvidia Stock Falls Anew After Disclosure Of Risks
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQc3JmTWxuUHM0VkxqY0k3NUpSeHdYYXh5UjBoYkFzY0hvY0ZyWUxEY1FlSXpTMENHcDVYbU94Z3dVSlpyVjRORzFkSy1kMXNkVkhVTmdJLXE3NjEtN3F6ZXVabl8wX0NKQmc1SjFweDdFZkhxT3dBVzFBM2hDZW9QQ2Z5UlZHdkF1YXd2R2pldURPakF3LVJF?oc=5>

### Nvidia Stock Is Down 47% From Its High. History Suggests a $5,000 Investment Now Will Be Worth This Much by 2028.
- Summary: Nvidia Stock Is Down 47% From Its High. History Suggests a $5,000 Investment Now Will Be Worth This Much by 2028.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5gFBVV95cUxPQkFBOW90TmhrLUhTRDJ2VXB2N1JGWGlnUTRfVVM1VXBMazkwNU5NRjlDd2dSNlN1cjNVcUxRVHotd1ZMY3J4QWgtZHBiRnNvVE8zSkNWLTU5R3RzVTRpRnduamp6RFdoNXgxcHhBR1dYWFpXRU1vV3QzUjQ0OHRsVlRkeERyWEZZeFY2bUh4WWNuR2NqSUtIYl9LTC1ZOHRSX0NjemdTeWZyT3VqMFpSV1lQNmFMQkV6ckU0WXlaOTRaMWhYbjFyYU5lb0k3VlItQ3h6N3Y5TlY4TFpUYl9jbWJxYzFCZw?oc=5>

### Nvidia (NVDA) Stock Fair Value Edges Lower As Analyst Views Split On AI And Risk
- Summary: Nvidia (NVDA) Stock Fair Value Edges Lower As Analyst Views Split On AI And Risk
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOSExhUmZndGxkQjNzdnAyOUhQQjVITXd0WnRSNVFXbktELVdyZkVvdm9vWHZneXBIZXg0SU95eUQ0NWJqQ1hJVzd0eUprV2l1R1Jkek50OXNuNm1qR0tENjhyQ3QyVkduZ2dmSWtkV1JqYXA2S1RVeWlOSVA1elJZb3ZIOS1pUGZDbXNXNkVWX3RBM29TZDlvRg?oc=5>

### Nvidia Stock Is Down for 2026. Is It a Buy Heading Into 2027?
- Summary: Nvidia Stock Is Down for 2026. Is It a Buy Heading Into 2027?
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE5zSk9udTVwMjdKeEk3b1NLTUk5aGJkZ3ktQ2JXajNBY25GRlh4NXdlYkxYaVByY1pDMHJXTWQ5QzUxQzJHY01Hck1ydXp5RE1oNFI2Mm0xM0RtVEFGRXBJdzdpU3R5UTF3dmxTNGRTS1lvb25jQnZkV3hHRHN2dXM?oc=5>

### Nvidia stock sinks 5% as chips, neoclouds take a hit amid hawkish Fed, financing worries
- Summary: Nvidia stock sinks 5% as chips, neoclouds take a hit amid hawkish Fed, financing worries
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4AFBVV95cUxOUk5WSlIzOWtNUjI4YjNjR0VYMVc1VU93aG9MWEhWRXhSTXA3NFowTGxOWkE5SXREcjNpdlJaWTMzTnBpbXdta0g4eEpoUW5wc0puVEdXa3duVmNtWnRxUU44VnExcmtNQ3hFNTFod0xyX0JIRW9UMG93VWc3Z1ZVQmVRajB1Y3dvQmZzY2htSnltUVRSU19kN2JzajNVbHplaXk5ZU1GMkg5d0dRRG4xNTZZLWU4a3NtTl9HMldrYXc1cm43UFBOamV2Sm52MHhDS24xanpNVjdOeGFreGVyeg?oc=5>

### Nvidia Stock Is Down Near $130. Here's Why I'm Not Buying More Yet.
- Summary: Nvidia Stock Is Down Near $130. Here's Why I'm Not Buying More Yet.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNdmFySVpFdTRsSFU4czc0UVE1X3Q0UzM2ejJuTGtKTHExZWJwU3U1X0U2ZjdUYkw3Q0NGY3NNVWxhRXdNaVZsSk9qcmZsMVNCUG8yT205Si1Cc2l2RkQtakxkU0E0X2xRNGNiVHNoTnE2ZUtzeEdBbHk5bkJ3dThRSTBKdjlydk9aNFRUZjkxNl8zX0RKR085djF6ZHhKYnd3bFZWMjJXMWx3ODllWXgw?oc=5>

### Nvidia just put a giant warning label on its own stock
- Summary: Nvidia just put a giant warning label on its own stock
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOMlN5TW5rVlNNRE1qNFlRV0IwZ21SUkEtTXVQVHJTWUVhWUFHWTRXcExwTHpxaU9oSTUtUmVKRkFDb0hYUkhiem5SYnJuLUlGcXRiMjZ6enBSYUJQN1psUS15eWxoaWJqdnpoVFZEWGRYVi1SZEJWZXdXNUxHM0hUR29mcno0bF9CTEl6M2M2VWpFZ0ViMkxmSWE5ZFU0UUhEdFlSQmk1RTJCTmk0amVCaQ?oc=5>

## CATALYSTS

### Nvidia Stock (NVDA) Hits 52-Week Low After Jensen Huang’s Latest Appearance on Capitol Hill
- Summary: NVDA shares fell to a new 52‑week low following CEO Jensen Huang’s Capitol Hill testimony.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxONzVfcWpaYy1od2Rra3hFaUdmV2psdi1FMlBuOWVNS3VCdjJaR2RFa3Nhb3kzbnVmcVZGMW10TmU2b2Vfdmp4ZjBHbW1lTzBJbVZBN2NUZ1hZVUN6UzBTdDFQYlY2bFF4VFgwV3RBTGlOZU9henBGMUZ3Y0lwNnpSSUNMSmZINmdydTZiektXUl9YT2lCdkRFN3d5dXUxMnVmM1ZSMGpXX1lUTnlXUnhaY29YUmFCY1Fu?oc=5>

### Prediction: Nvidia Stock Could Be Worth as Much as $475 in 2030. Here's What Has to Happen.
- Summary: Projected NVDA price $475 by 2030 with conditions.
- Date: 2026-12-09 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNVDF6eW5HaVlQc0FFUDNtbFRsS1FPTlg3WGRVMW5jclQ4VG9KRVo3SXRka1l5NzdEV29UVldPQkRCX0ptRExWRnNnUzQ4UHpNaU1GM0JjLVRpT2Z2bGp4R3k3cDYyazF6d2gyWTl2R19TRVpPQjJram9yS3JzdzJGZGFTZXRtTlYtQjY3dEpkX01rSTkwZUJmakhoWkw1UF9CRHc?oc=5>

### Nvidia (NVDA) Stock Still Looks Discounted On Its 396% Five Year Run
- Summary: Analysis suggests Nvidia remains undervalued relative to its five-year performance, indicating potential upside.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOOTNNZTlNLThTbm5HUm5jQjlFaWNFek9FNWp3NzJrQ0tOMEwxbVVTS21QNkNfekVyVHdhMXNzU2ZINnRTMVo5UnByU3I4aGxKRTZNTG1hUUNBYmNCYTdhU1hrNmo1WFFNd0JQeGxqTTZ6c25FbkdFdzRQaE1haFNtcFM4TUxmQlVWREFoUGxjLTVfQm5pVFV5M2lR?oc=5>

## RISKS

### Nvidia’s Missing 10-Q: What’s Behind the Delay and What It Means for NVDA Stock
- Summary: NVDA delayed filing of its Q3 10-Q, raising concerns about compliance and potential regulatory scrutiny.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxNcGxic0p2VVBDNWVpQldtMnJmbWZZcExDQjFhY01FTVN3dTJ6eVg3cU1qV2JsaU5DUlF0SDF3V0N3QkpFZF9ZMWozR0gxY1ZhdnR4bnMtdThJQ1ZNMGZqRmh1LWZHRGxhWWpXTmlhaWg5ZExacTN1YmtJWWE3QmJCNUhINWhwVjVMMC1DU0gxMWlOTURpMHc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVDA** | **13.70** | **11.51** | **12.34** | **103.20** | **3,060,719,943,680.00 USD** | **-29.24** |
| AMD | 89.80 | 10.08 | 61.27 | 44.70 | 695,590,977,536.00 USD | 89.80 |
| AVGO | 44.52 | 16.80 | 26.69 | 96.70 | 1,674,589,372,416.00 USD | -13.03 |
| INTC | N/A | 2.53 | 15.85 | 20.90 | 290,464,759,808.00 USD | 38.32 |

Peers fetched as_of: 2026-12-12; NVDA reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-17
- Next expected earnings: 2027-02-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-12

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

- https://news.google.com/rss/articles/CBMisgFBVV95cUxOWWs5MEkyVVBOdU1DUVJxU3J5NGl1ZE9zMXJYcndRQVloeXZwRzB4cWJkQXhDMmFBZGZfTDhlNXdoUm5kWVJuY3MyY2hwVl9NZVY1bHNXSHl6cTh1RWdLZVAzREtjcXozcTRFQlVQY0c4UzQ1UmhyRTlqT3o4MnZ3aHpRcnYwYmF0REpGampOb0NOMGkzMklIVDAyS2hReVE3aTNRMl9xdFc0SXRvRVVHajRn?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNaG1QN0lldTZTQkJEbUdKS1JQemdLdERHMzFRXzg1QXlZZnMyRklzSVNVYmpDVnVvcElzSGZjYVUyNFEtcjFQYzFIX3ZTa3o5NlNKV3N2VC1sbVVPYjNaOWZuZ0pIRTBkSUx3WVdfbUxpRktXcUxxOEhzckdWMGJIdmQwOGQtb09lNzM2ekg4R0Jmb2hBNjhjbUJ6cnltMTNhUThwVFVNMk00c3REcFFzLU1uWjA1c1RxRGdlZ0lB?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQeXRQMlBnT2FCUVQxU3BuVzhFcnNhYkdhZTZjZk1TYnRVbXpnV3NvdGJBRllpaHlScU11U2J1eHVuOUt4eFJrOHJibC1COTZXQzcyU0h3U3hIN05qcWhMUlZMbWtNYWxrTVlLVEUxb01ubVNOcThQNmM1eTM2cVVSc0s4QkUyTWI0ajVWOV9la2Q1QkdOek1WZElPVmdTdDBTeDA3VHQ5eVdxUTBuZDd6QV83TXpCbzh0VXNn?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNMTFEdy1kY2dWRGd1RnhxcXlMNGp2elRLM3pZblpLS3NuSGZxbTdpYjR1NkVJTGJia3pBN2J0Q2RERUxUYk9kYkhGSXNvNEd3dnViYUJUblNfXzNSYTh5WktLbE81XzYzbVF5WUZuOUtjVWFDYWJQQTdtUE81MTRHcV9JTkxTeC1rOWNKOVJEOVZHcU5jRXBfdVNWOWFFTk1hUVVlZQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPdWltTW9fV201REpzYzB0SmQwSDFtVmNoQTZjZjF3MFB4emdZSTV4dFVlVmhoLXlydl9ucExTLTZjRnFSRmQwQkE4cXpNZThfS24zNEUtSmtfRmI3aWxZaDVLblhZR1pVUXU3Zm93WE1MbVg5bjhlVDAxdXg2VHhUc21wVkIxbDFiV1FldjBReHZ6S0QxQW9hWVNnR1FERjlWNEtzejRwSGxydnJReUhqcFVQdUR6Q2xKbVNWNDhfdzBkZU04?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQc3JmTWxuUHM0VkxqY0k3NUpSeHdYYXh5UjBoYkFzY0hvY0ZyWUxEY1FlSXpTMENHcDVYbU94Z3dVSlpyVjRORzFkSy1kMXNkVkhVTmdJLXE3NjEtN3F6ZXVabl8wX0NKQmc1SjFweDdFZkhxT3dBVzFBM2hDZW9QQ2Z5UlZHdkF1YXd2R2pldURPakF3LVJF?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxPQkFBOW90TmhrLUhTRDJ2VXB2N1JGWGlnUTRfVVM1VXBMazkwNU5NRjlDd2dSNlN1cjNVcUxRVHotd1ZMY3J4QWgtZHBiRnNvVE8zSkNWLTU5R3RzVTRpRnduamp6RFdoNXgxcHhBR1dYWFpXRU1vV3QzUjQ0OHRsVlRkeERyWEZZeFY2bUh4WWNuR2NqSUtIYl9LTC1ZOHRSX0NjemdTeWZyT3VqMFpSV1lQNmFMQkV6ckU0WXlaOTRaMWhYbjFyYU5lb0k3VlItQ3h6N3Y5TlY4TFpUYl9jbWJxYzFCZw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQU09LQWhqekl6RUdvTElUR01FNkJ2RGZOWEVRbUpGSlNSa19XUlR6eXlnSmtrQ093aFpvd2FHaWJfLVc0enNodThidk9ockZTdWdDRk55WlVtSHFYQ2RNRUZvQ3o5emdfMXhPMzNsaUtDa1N2bkRCaVlHMWx2ZlREeVA5ZXRrWEt2MkNuQXV4amhtTlB4?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOSExhUmZndGxkQjNzdnAyOUhQQjVITXd0WnRSNVFXbktELVdyZkVvdm9vWHZneXBIZXg0SU95eUQ0NWJqQ1hJVzd0eUprV2l1R1Jkek50OXNuNm1qR0tENjhyQ3QyVkduZ2dmSWtkV1JqYXA2S1RVeWlOSVA1elJZb3ZIOS1pUGZDbXNXNkVWX3RBM29TZDlvRg?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE5zSk9udTVwMjdKeEk3b1NLTUk5aGJkZ3ktQ2JXajNBY25GRlh4NXdlYkxYaVByY1pDMHJXTWQ5QzUxQzJHY01Hck1ydXp5RE1oNFI2Mm0xM0RtVEFGRXBJdzdpU3R5UTF3dmxTNGRTS1lvb25jQnZkV3hHRHN2dXM?oc=5
- https://news.google.com/rss/articles/CBMi4AFBVV95cUxOUk5WSlIzOWtNUjI4YjNjR0VYMVc1VU93aG9MWEhWRXhSTXA3NFowTGxOWkE5SXREcjNpdlJaWTMzTnBpbXdta0g4eEpoUW5wc0puVEdXa3duVmNtWnRxUU44VnExcmtNQ3hFNTFod0xyX0JIRW9UMG93VWc3Z1ZVQmVRajB1Y3dvQmZzY2htSnltUVRSU19kN2JzajNVbHplaXk5ZU1GMkg5d0dRRG4xNTZZLWU4a3NtTl9HMldrYXc1cm43UFBOamV2Sm52MHhDS24xanpNVjdOeGFreGVyeg?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNdmFySVpFdTRsSFU4czc0UVE1X3Q0UzM2ejJuTGtKTHExZWJwU3U1X0U2ZjdUYkw3Q0NGY3NNVWxhRXdNaVZsSk9qcmZsMVNCUG8yT205Si1Cc2l2RkQtakxkU0E0X2xRNGNiVHNoTnE2ZUtzeEdBbHk5bkJ3dThRSTBKdjlydk9aNFRUZjkxNl8zX0RKR085djF6ZHhKYnd3bFZWMjJXMWx3ODllWXgw?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOMlN5TW5rVlNNRE1qNFlRV0IwZ21SUkEtTXVQVHJTWUVhWUFHWTRXcExwTHpxaU9oSTUtUmVKRkFDb0hYUkhiem5SYnJuLUlGcXRiMjZ6enBSYUJQN1psUS15eWxoaWJqdnpoVFZEWGRYVi1SZEJWZXdXNUxHM0hUR29mcno0bF9CTEl6M2M2VWpFZ0ViMkxmSWE5ZFU0UUhEdFlSQmk1RTJCTmk0amVCaQ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxONzVfcWpaYy1od2Rra3hFaUdmV2psdi1FMlBuOWVNS3VCdjJaR2RFa3Nhb3kzbnVmcVZGMW10TmU2b2Vfdmp4ZjBHbW1lTzBJbVZBN2NUZ1hZVUN6UzBTdDFQYlY2bFF4VFgwV3RBTGlOZU9henBGMUZ3Y0lwNnpSSUNMSmZINmdydTZiektXUl9YT2lCdkRFN3d5dXUxMnVmM1ZSMGpXX1lUTnlXUnhaY29YUmFCY1Fu?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNVDF6eW5HaVlQc0FFUDNtbFRsS1FPTlg3WGRVMW5jclQ4VG9KRVo3SXRka1l5NzdEV29UVldPQkRCX0ptRExWRnNnUzQ4UHpNaU1GM0JjLVRpT2Z2bGp4R3k3cDYyazF6d2gyWTl2R19TRVpPQjJram9yS3JzdzJGZGFTZXRtTlYtQjY3dEpkX01rSTkwZUJmakhoWkw1UF9CRHc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOOTNNZTlNLThTbm5HUm5jQjlFaWNFek9FNWp3NzJrQ0tOMEwxbVVTS21QNkNfekVyVHdhMXNzU2ZINnRTMVo5UnByU3I4aGxKRTZNTG1hUUNBYmNCYTdhU1hrNmo1WFFNd0JQeGxqTTZ6c25FbkdFdzRQaE1haFNtcFM4TUxmQlVWREFoUGxjLTVfQm5pVFV5M2lR?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNcGxic0p2VVBDNWVpQldtMnJmbWZZcExDQjFhY01FTVN3dTJ6eVg3cU1qV2JsaU5DUlF0SDF3V0N3QkpFZF9ZMWozR0gxY1ZhdnR4bnMtdThJQ1ZNMGZqRmh1LWZHRGxhWWpXTmlhaWg5ZExacTN1YmtJWWE3QmJCNUhINWhwVjVMMC1DU0gxMWlOTURpMHc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
