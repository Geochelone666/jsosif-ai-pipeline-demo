# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:44:19.949456+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 0, 'ai': 11, 'unknown': 0, 'irrelevant': 13})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261224T044910Z-2ea5d964/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'low_uncalibrated_model_confidence': 4}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 8 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-12-17

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 760.1900 |
| Return 1D (%) | -1.4059 |
| Return 1W (%) | -11.5863 |
| Return 1M (%) | 20.7053 |
| Return YTD (%) | 166.5450 |
| Return 1Y (%) | 165.4714 |
| Annualized volatility (%) | 88.8913 |
| Beta vs SPY | 3.2223 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.5426 |
| Downside deviation (rf=0, %) | 55.3906 |
| Sortino (rf=0) | 2.4755 |
| Historical VaR 95% (1D, %) | 7.6794 |
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5747 |
| Tracking error vs SPY (%) | 80.8289 |
| P/E (trailing) | 6.86 |
| P/B | 4.68 |
| EV/EBITDA | 5.07 |
| Revenue growth (%) | 366.30 |
| Forward P/E (estimate) | 3.69 |
| Gross margin (%) | 84.64 |
| Operating margin (%) | 79.70 |
| Return on equity (%) | 104.48 |
| Free cash flow yield (%) | 5.51 |
| MA50 | 776.2410 |
| Close vs MA50 (%) | -2.0678 |
| MA200 | 809.8902 |
| Close vs MA200 (%) | -6.1367 |
| RSI (14, Wilder) | 49.9346 |
| MACD (12,26) | 7.4088 |
| MACD signal (9) | -0.8976 |
| MACD histogram | 8.3064 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 760.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4059 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -11.5863 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 20.7053 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 166.5450 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 165.4714 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 88.8913 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.3906 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.4755 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6794 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5747 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.8289 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2223 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5426 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.6949 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 84.6390 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 79.6950 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 104.4760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.5064 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 6.8572 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.9346 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 8.3064 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -2.0678 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.1367 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron Technology (MU) Rebounds As The Market Weighs Its Undervalued AI Memory Story
- Summary: Market reacts positively to Micron’s undervalued AI memory narrative, boosting its stock.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPcEo3a1NHSmtxQ1hPLUpTS0RqUVhMVzZnQWZmNjRTSVlLNVJ0RHowVXo1WlBucUhHUk9CRzdQXzJnUDgyN296ZGlIUU1fRTNTdkJCRFVNUjhaeG5GcjQzazltWXE1WWJsSDdxcFBxOHFRVnNWSmVmMXoxSjVNb1Jnd1hhdG9sTWloM3oxNVJPblJHTmNhV2dBWU5HVEVGVGV2aGtN?oc=5>

### Micron: Priced For A Memory Cycle Peak While Earnings Remain Locked In (NASDAQ:MU)
- Summary: Micron is priced for a peak in the memory cycle, indicating strong demand and potential upside.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxQRHlEbnYtZmlIMGNVYjNXUl93Yzk3VURjWkxEUzBkY0FJWFU5ZDh5NGt4V0JReGxickV2am41bi11QnNFMDkzaXJrZzcySXliRXBnM0otc1A1bzdONUtybG03Y0MxTUpZN0xEVFIzdTlteGVwRjRHSG1vbXVQekRqLURIeENZYUgzWGIxQzlNS1BUcEp5aGNaSDJqaXgyWmNPcUlqQWtLeTRiOFNLSUg0?oc=5>

## HEADWINDS

### Micron Stock Slips Despite Record Q1 Earnings, Revenue: Details - Micron Technology (NASDAQ:MU)
- Summary: Stock fell after Q1 earnings beat, indicating short‑term market skepticism.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5>

### Micron beats on earnings as revenue more than quadruples. Stock still drops
- Summary: Despite earnings beat and revenue quadruple, stock declined, reflecting short‑term headwinds.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTFB2UzVxZ2I0Znk5ZHVyR1ZMV3hHX1d4d3NWaWRLUVhZbEs2bVFhT0pFT1poMmJsenFwaUtHSjZCS0h1eDB2OXNITlZzZGpyQ2hTZUtEOFhLZzFaWnNneGdYTm92ZUJqUzBrVmhBejdzekpfcE54V0RNaUdB0gF_QVVfeXFMTTZzaG1qNlItenNsbjd6ZVBaU1dGRFBaNjViXzJwRlcyVTBjVjJRaUwtMkJzOXhYWVpyMERDaTdUa3Z3ajJMUkRoZG9pcURnTnE5X3hjMGZmRm5OMkpqSnJhSXFSR3I4Y0RLN2g4dzY0Q1ZCekExSmtlYjhjaDRvSQ?oc=5>

### Micron Has Soared 171% This Year, but Memory Fears Linger. What Will It Take to Get MU Stock Back to $800?
- Summary: Despite gains, lingering memory concerns temper investor optimism for Micron.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxOMDJTRE5sdGowcE1nSzRfTFpMcUNzNVJkWTF1LURVY211WVZPamQ3dnZpNnJzZjFvbG0zY2pTb244ckZOVVVyRUVzbFo5akpsRHFZQlpETThpVlY2VjlyMHhSUjZQUUFpeVZURVZucnlwT2lVanlxRXVGcDR2VG5xZi04UFVzcXhkWVNrMWdCSzhTX2VUTkdhLVBlbzVrVzhpY1lQSVFydHlsS2V4TGhRcU5veVl2dnBKTTZJRUlfTWVMcGRnekJ4VWtqVjQyeE1YV29WcmF6M0dvaWlyaGc?oc=5>

## CATALYSTS

### Micron Just Demolished Earnings, but the Stock Is Still Plunging. The Reason Is Obvious.
- Summary: Earnings miss leading to stock decline.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNWHY5QjNyTWhod0N6ZUJTN2tZZ3VGb2p5TTVjZy12eFpIenphTjlqQk1HNEdWcjNldktLcW5pZURTNFUxNjNJckhHMzlqdkg0RzkyWlFtVW1ZcjJ0SE9aamxYY3kzcUNmVnAtXzBsZ0dwNzFBeC1VTDRMaDFPenlCVmp6cDFleER3RmNfcUIyTFQ1T2xoRm5vamctZFNoVkNkREhsXzE5MHVqNFFoQ1hTYmZnY1diMGhZVl9hYjFDOHhkRUY5N1Aw?oc=5>

### Prediction: This Will Be Micron's Stock Price by Year-End 2027 (Hint: It Implies Big Gains)
- Summary: Forecasts significant price increase by 2027.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOZVN2Zkp0T283WU0wQ1VoX1ZfN3F2U0FodEh3ak1DV244WWY3YXNPU285ZjczTWcyRDE1UEMxYlRTWDdSNTdmTUN5clU0d3M5V29LX3JWWjJoSHg5WmVZQkxDNTBTdFFtSFQ4MEs3Nk5QY0RXQ2lIOGF3QXlvNGZZSXhLbUZDc0FjdDNPZktvRFFucUcyZXo3Ng?oc=5>

### Why History Is the Enemy of Micron Stock Investors
- Summary: Highlights historical challenges for investors.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE5zTExGWlowY2RFUU5VTmREdmlKa1h2UlZoVDdxOGZmZktOcDZscjBiblVDSFJRMkVpSUtxRGcwZXp5dFk4UmQ0OEdLQnBrNzVFUXpjbEZjMVBaaUpLWTh0d2lnaS1STEJhVUhfMGdnaC04OUE3M2JtTk9mNHQ?oc=5>

### Micron Stock: The Market Is Pricing In An Earnings Collapse (NASDAQ:MU)
- Summary: Market expects earnings decline.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPWjJMc2xlb2lhVW1kc0w0NVp3SGRXTlpJU3UxWHU1cF91T3g3QjJqNDF3bUxxMEkzMnpCRTBtN3FiS20yWmFfeGV4OC14cTZfbVM5aktfSTloRlVwYll5MWhfSlRFQXRnM1ZvMHBjZlR1M2E3SEpuMHU5VGc2S1d2dHJEWXNYYlNwNktSRExQY3ZCbDZfa25GWEJuMjNOVkk2?oc=5>

### Memory Buyers Are Reportedly Signing 7-Year Deals, and Micron Stock Is Still 36% Off Its High
- Summary: Long-term deals but stock undervalued.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.55
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdXd0ektkc1FhNFdmQk9pUjIyOHY3NkpFWDJRRG1PYmZZX1d4RjktcGNReHRZSXYxRTFMU3JZdW4xVWFNSjJZS1k2Z29CNUs5ZjBHMmtvbmNvQ19HQlVzSkdod3UxQlBjaWhhcEtVQ3luNEpfcGlhU0c4VGNRRk0xMnVDaGo3NkFtU2RteTNCMTZpX3h5RUhJYUNIRkZWM2p3bUFTdjZFWkFSR0cwVDJQYkp6NUlZV2d2aXhBWkZDb0U2c1ZlenpNSjUyYktzRnJX?oc=5>

### Micron, Sandisk, or SK Hynix? Here's the 1 Memory Stock I'd Buy for 2027.
- Summary: Recommends a memory stock for 2027.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNd1FIb3MyWXFNblZ5QW9KbkgwMEdsWklkVkQ0ejZLRU9XZU05aUFxMGRDVG9IaElSenIwLUxSMXRadWh6eWluaGZLVW9mRDRvS1M3a3FETHFHY2hvb09LU1RrSXU1QW5WbUFXVlEyZC0tNGpHdXZ5T3NYTHEzZmtyOGNoSVFiLWRtRjBMNkkzVlhoTFYyMXF3TnZ3?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **6.86** | **4.68** | **5.07** | **366.30** | **859,512,700,928.00 USD** | **165.47** |
| WDC | 12.65 | 14.39 | 21.27 | 55.50 | 134,670,278,656.00 USD | 100.68 |
| STX | 31.52 | 39.98 | 23.76 | 61.00 | 137,973,121,024.00 USD | 111.65 |
| NXPI | 20.95 | 5.58 | 13.89 | 19.30 | 67,429,212,160.00 USD | 20.80 |

Peers fetched as_of: 2026-12-24; MU reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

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

- https://news.google.com/rss/articles/CBMiowFBVV95cUxPcEo3a1NHSmtxQ1hPLUpTS0RqUVhMVzZnQWZmNjRTSVlLNVJ0RHowVXo1WlBucUhHUk9CRzdQXzJnUDgyN296ZGlIUU1fRTNTdkJCRFVNUjhaeG5GcjQzazltWXE1WWJsSDdxcFBxOHFRVnNWSmVmMXoxSjVNb1Jnd1hhdG9sTWloM3oxNVJPblJHTmNhV2dBWU5HVEVGVGV2aGtN?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxQRHlEbnYtZmlIMGNVYjNXUl93Yzk3VURjWkxEUzBkY0FJWFU5ZDh5NGt4V0JReGxickV2am41bi11QnNFMDkzaXJrZzcySXliRXBnM0otc1A1bzdONUtybG03Y0MxTUpZN0xEVFIzdTlteGVwRjRHSG1vbXVQekRqLURIeENZYUgzWGIxQzlNS1BUcEp5aGNaSDJqaXgyWmNPcUlqQWtLeTRiOFNLSUg0?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTFB2UzVxZ2I0Znk5ZHVyR1ZMV3hHX1d4d3NWaWRLUVhZbEs2bVFhT0pFT1poMmJsenFwaUtHSjZCS0h1eDB2OXNITlZzZGpyQ2hTZUtEOFhLZzFaWnNneGdYTm92ZUJqUzBrVmhBejdzekpfcE54V0RNaUdB0gF_QVVfeXFMTTZzaG1qNlItenNsbjd6ZVBaU1dGRFBaNjViXzJwRlcyVTBjVjJRaUwtMkJzOXhYWVpyMERDaTdUa3Z3ajJMUkRoZG9pcURnTnE5X3hjMGZmRm5OMkpqSnJhSXFSR3I4Y0RLN2g4dzY0Q1ZCekExSmtlYjhjaDRvSQ?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxOMDJTRE5sdGowcE1nSzRfTFpMcUNzNVJkWTF1LURVY211WVZPamQ3dnZpNnJzZjFvbG0zY2pTb244ckZOVVVyRUVzbFo5akpsRHFZQlpETThpVlY2VjlyMHhSUjZQUUFpeVZURVZucnlwT2lVanlxRXVGcDR2VG5xZi04UFVzcXhkWVNrMWdCSzhTX2VUTkdhLVBlbzVrVzhpY1lQSVFydHlsS2V4TGhRcU5veVl2dnBKTTZJRUlfTWVMcGRnekJ4VWtqVjQyeE1YV29WcmF6M0dvaWlyaGc?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNWHY5QjNyTWhod0N6ZUJTN2tZZ3VGb2p5TTVjZy12eFpIenphTjlqQk1HNEdWcjNldktLcW5pZURTNFUxNjNJckhHMzlqdkg0RzkyWlFtVW1ZcjJ0SE9aamxYY3kzcUNmVnAtXzBsZ0dwNzFBeC1VTDRMaDFPenlCVmp6cDFleER3RmNfcUIyTFQ1T2xoRm5vamctZFNoVkNkREhsXzE5MHVqNFFoQ1hTYmZnY1diMGhZVl9hYjFDOHhkRUY5N1Aw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOZVN2Zkp0T283WU0wQ1VoX1ZfN3F2U0FodEh3ak1DV244WWY3YXNPU285ZjczTWcyRDE1UEMxYlRTWDdSNTdmTUN5clU0d3M5V29LX3JWWjJoSHg5WmVZQkxDNTBTdFFtSFQ4MEs3Nk5QY0RXQ2lIOGF3QXlvNGZZSXhLbUZDc0FjdDNPZktvRFFucUcyZXo3Ng?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE5zTExGWlowY2RFUU5VTmREdmlKa1h2UlZoVDdxOGZmZktOcDZscjBiblVDSFJRMkVpSUtxRGcwZXp5dFk4UmQ0OEdLQnBrNzVFUXpjbEZjMVBaaUpLWTh0d2lnaS1STEJhVUhfMGdnaC04OUE3M2JtTk9mNHQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPWjJMc2xlb2lhVW1kc0w0NVp3SGRXTlpJU3UxWHU1cF91T3g3QjJqNDF3bUxxMEkzMnpCRTBtN3FiS20yWmFfeGV4OC14cTZfbVM5aktfSTloRlVwYll5MWhfSlRFQXRnM1ZvMHBjZlR1M2E3SEpuMHU5VGc2S1d2dHJEWXNYYlNwNktSRExQY3ZCbDZfa25GWEJuMjNOVkk2?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdXd0ektkc1FhNFdmQk9pUjIyOHY3NkpFWDJRRG1PYmZZX1d4RjktcGNReHRZSXYxRTFMU3JZdW4xVWFNSjJZS1k2Z29CNUs5ZjBHMmtvbmNvQ19HQlVzSkdod3UxQlBjaWhhcEtVQ3luNEpfcGlhU0c4VGNRRk0xMnVDaGo3NkFtU2RteTNCMTZpX3h5RUhJYUNIRkZWM2p3bUFTdjZFWkFSR0cwVDJQYkp6NUlZV2d2aXhBWkZDb0U2c1ZlenpNSjUyYktzRnJX?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNd1FIb3MyWXFNblZ5QW9KbkgwMEdsWklkVkQ0ejZLRU9XZU05aUFxMGRDVG9IaElSenIwLUxSMXRadWh6eWluaGZLVW9mRDRvS1M3a3FETHFHY2hvb09LU1RrSXU1QW5WbUFXVlEyZC0tNGpHdXZ5T3NYTHEzZmtyOGNoSVFiLWRtRjBMNkkzVlhoTFYyMXF3TnZ3?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
