# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:41:30.980466+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 10, 'ai': 7, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 12 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 24.0%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 441.6000 |
| Return 1D (%) | -3.5576 |
| Return 1W (%) | -5.4612 |
| Return 1M (%) | -17.0131 |
| Return YTD (%) | -7.9318 |
| Return 1Y (%) | -6.9584 |
| Annualized volatility (%) | 34.7946 |
| Beta vs SPY | 0.9439 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | -0.0373 |
| Downside deviation (rf=0, %) | 22.6721 |
| Sortino (rf=0) | -0.0573 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4178 |
| Tracking error vs SPY (%) | 31.6239 |
| P/E (trailing) | 23.05 |
| P/B | 6.97 |
| EV/EBITDA | 16.28 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.23 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 511.7824 |
| Close vs MA50 (%) | -13.7133 |
| MA200 | 446.9219 |
| Close vs MA200 (%) | -1.1908 |
| RSI (14, Wilder) | 32.2880 |
| MACD (12,26) | -16.9302 |
| MACD signal (9) | -13.3969 |
| MACD histogram | -3.5333 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 441.6000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -3.5576 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.4612 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -17.0131 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -7.9318 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -6.9584 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.7946 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.6721 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0573 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4178 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6239 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9439 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0373 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.2270 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0913 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.0480 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 32.2880 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -3.5333 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -13.7133 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -1.1908 -> Slightly below the moving-average trend level.

## TAILWINDS

### Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Summary: Microsoft (MSFT) Stock Dips While Market Gains: Key Facts
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5>

### Microsoft Stock Jumps: What's Happening?
- Summary: Microsoft Stock Jumps: What's Happening?
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOaG9LRFo3THFDdlJRV2FDMmhjR05vMzZNNFB6RFp5UkpQN2J4emk2M2JSWUpPZVNuQUU5NW1uVmJIZTVTZncyczd1TTlJeXB1dlE2bXV2NWF0dmlVb1ppRWRzZUtPdUljc0ozQnZYR2RaQkNuYVg5cWcxaWlPbzVkLXZQOVNqc3ZaNFF4WWFHdnd5OGNMOGkwTEt1Z1ZsZWc?oc=5>

### Microsoft Stock Jumps After the US Open: A 5-Point Proposal from Brad Smith Says Why
- Summary: Microsoft Stock Jumps After the US Open: A 5-Point Proposal from Brad Smith Says Why
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOdzU3S3JpSDFyR1VyQ2Z2cXY2UlM2WG1UNFZyMUNqLXRTMExoMzV1djIwNktYazZwOWctU3hlX2tFaHlrdl8tZzhsaFYxUlc5QUdIS180VFF6VUVjUjN6blcyb3hFOElBdDNvWVRlenlmc05fTzNpX1RPb0JUUTRpUlR0c2U5MHUtMHpYVzdUSkgxWGw5YjdnSA?oc=5>

### Microsoft Stock (MSFT) Rises 4.0% After AI Safety Proposal (Dec 8)
- Summary: Microsoft Stock (MSFT) Rises 4.0% After AI Safety Proposal (Dec 8)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigwFBVV95cUxNdHRCeWpNdHNHRzFkSHNHX19QeDY1QmVCNmxENjBxQ1lDYmx1V3JiN25CZjludUNYRkNVZFBMbWpfUFR4WHFsNFJpTFNEOEl1Z1FjbWJTMjdLdWhSZ0lUSkd5cGRveHAtOEE0ZnFmMkJoSVJFS1ZUYS1JMEtsWGVFZkljdw?oc=5>

### December 23rd Options Now Available For Microsoft (MSFT)
- Summary: Options for MSFT become available starting December 23.
- Date: 2026-12-08 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5>

### Microsoft: Government should be able to block 'dangerous' AI models
- Summary: Microsoft advocates for government regulation of risky AI models, positioning itself as a responsible AI leader.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQNGFPSmVNVy1ta0pXc01GcXczdTIzMkFoN0tNam1UcXJydGN0d014Sm5IYWhuWkZMakJVVi1CdE5zekFYbEJwM1NhMmVOUG5fZFpha0VzYVB4dUhBeWVaTmZKZm5BUEVyLVdyYnpEMi12bHZTQ0ljd3NOZHF2Ry1RdWstOHczYnlUa0doOHg0QWFFbmhNS0hhU0swM3ZfUnE3dTB5djMwOWMxM3dZUTNBeGdtRXRoTUh4OVVRdnA5NXVwQQ?oc=5>

## HEADWINDS

### Microsoft shares fall as Cleveland Research highlights Microsoft 365, Copilot concerns (MSFT:NASDAQ)
- Summary: Microsoft shares fall as Cleveland Research highlights Microsoft 365, Copilot concerns (MSFT:NASDAQ)
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOOTZiUndhWk8wVWZLanQ4VllqTjVob2dYQ3E4V2dRUUlUamQxUGFkLTZpeHhrZk4ybkF5Ykl2Nkh0SVY3eVFGcmxMWGZfX3pCQzhjOXZ4LUxpZ19IaGJ6dU5NUFlJU0pzZXV3UHRVVE9udF9OdWUwcnhZQXRMNk00Uk53SmZINDZ3dGFwRlMycGl0eWFZYUtn?oc=5>

### Microsoft Stock Falls Wednesday: What's Going On?
- Summary: Microsoft Stock Falls Wednesday: What's Going On?
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNaDFuby1VVnFUdl9IVUpsLUI2LV9sQVRGN25kcmdZQmd2dG1uV3ZwdVdMNktEM1N3NHA0WUZ5ckQtRHpTV1d3bXM1ajFMZDhDM2pnNjVUWXhTZnZuS0M1NEJZU0ZCUXJMYmoxVWoxRVY2c1pUSUtLVzRtRzE5R2VtU1NuTTAtUEZLb3lleU0zRWJxZFdUTWNDS1FTcHRXcFBteGN5cEFOSnFhQ1U?oc=5>

### Microsoft Stock (NASDAQ:MSFT) Sinks as it Warns About New AI-Only Language: Neuralese
- Summary: Microsoft Stock (NASDAQ:MSFT) Sinks as it Warns About New AI-Only Language: Neuralese
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQMTRLTXQ2S1hTV3Z3WDBHd1dyR3pfWVBBVmxGek0xZ3pZR3RwcU4zRlQtRmhUUnJVSEZ2eWEzMjEzM3dQOHU2QmQzbXNjV09PZHJEWm1JSF9TNTc0dGFFRVpnVUZsM0xZNllwTEpoQjRMOVl3aDFRYXg4Q2sxTjE3Q2dCUE1vMi1nSkQ0aVlBejZvdmc2Z1Njak9POTBfV1JSbWlYanVqSFNsM0pselR6UA?oc=5>

### Microsoft Stock (NASDAQ:MSFT) Sinks Despite Fixes for Unintended Consequences of Security Updates
- Summary: Microsoft Stock (NASDAQ:MSFT) Sinks Despite Fixes for Unintended Consequences of Security Updates
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxNcjQ1YVYyV2Z4aUN2MFNJeHZFNm9xUmEydFVleDlsVDBUeXF4QjdXYWRXN1RMZUV0TGpsUkhtd1Brc1c5V3VaeEhTTWtsZXV3TmVwR1FRaURBd1k0T2lqRWRFM3RfWkpVaXhRdXdSemNiY3Z2dVVfSWVFNkZycEdwRk5JeDhSa0VZVGRjZEY4TEtsTWV2MEtTZ0JPVTByZ1Y5X2V1a21nYzlhZkFWMGtwaUlaeVdtRTA0RllLTEF5bF9UZw?oc=5>

### Microsoft Shares Fall as Copilot, Azure and Microsoft 365 Concerns Mount
- Summary: Microsoft Shares Fall as Copilot, Azure and Microsoft 365 Concerns Mount
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNM1ZmVktULWdZU2d4T3lqNTlLZlRSYndKa0NmcDJTRE5jR0JIUU81WlMwSGp1bEc5UC14aU5wMG9fRnZIM3FiVm93ekYtN0F5ajRSanZ4ZXZnTjdBOGpKQXBNaUxnQ3pMcDBZSTFPSFpjQnh4VWdQQThGN3ZtcUQ4UlVhNmlEWk9UdG96NURvYi0yYjU1UmpRZlZPTGs?oc=5>

## CATALYSTS

### Microsoft Pays Its Next Dividend on Dec. 10. Here's What $10,000 in the Stock Pays a Year.
- Summary: Microsoft Pays Its Next Dividend on Dec. 10. Here's What $10,000 in the Stock Pays a Year.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxOV2ZLeXJUSmlNeVZPY0RwQTVZWGpidDk0R2hCOUJzWTFJbUFnNnZiWEh5bkRpcVRHUWI1YklaMXU4UzRaN3RxYlpZREt1YTNLYkI3dFJEZUROVXh6eDZCMWkwQjNvSFQyb2dfVUVWTTVSa2lfOUY3MS10RllFelJ1TjEzV05lVU5ubE1kY1FYb3h6eURRTG9lUktqZ2FvUUtGU3kyLUJZNEhHS1VCaVdyR2tvNk5SN2ZHU3VHOVhSaDRJYWpNQzRVQXZJVVY?oc=5>

### Microsoft (MSFT) Stock Sinks As Market Gains: What You Should Know
- Summary: MSFT shares fell while the broader market rose, indicating a short‑term sell‑off.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5>

### Microsoft Jumps On AI Cloud Safety Roadmap; Is Microsoft A Buy Now?
- Summary: Microsoft announces AI cloud safety roadmap, boosting investor confidence.
- Date: 2026-12-09 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5>

### Microsoft (MSFT) Slides to $457.89 on EU Gatekeeper and China Cloud Probe; 48% Azure Growth Puts $490 in Reach
- Summary: EU regulator probe and China cloud scrutiny push MSFT share price down, despite strong Azure growth, raising concerns about regulatory impact on revenue.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZU91d0J3YlJNZDdOSElMWkRMNjdZOW1TRU1sREJfS181NXk4OXBlQUdId0tQLUJrZzE5aEpnNC1aUG1hVmluS0tQbUFyN1JPZi1Yc3E1aWlKaHMzYzJEeDFncGUtaFl3MmFFUzlnTndYSnRCeXBHdUcybGlIdGJTNVVUZDRWRy16YnlvQTZ3cFJ4Q1I2YnBDRjJkVzRSRDltdlo4OU5waC1raXQ1MWpHRWk3dC1PdGx4ckZxaEtOZ1hkVTE3TzZPTnBBdkxueDFCYzZmN3Q2dFVaSW15VjVQbkZOOA?oc=5>

## RISKS

### Why Is Microsoft (NASDAQ:MSFT) Stock Falling Today? Shares Drop Over 4% Amid China AI Access Concerns
- Summary: MSFT shares fell 4% due to China AI access worries.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFAyYmY5TTExaVVycXAyWlBla0FWYk1qbXBDN0p6QW54eDFwU29SSXlhUkFrNHd2LVI2VWFWczZ6WWNhT1N0Y3JxSVdjVVRJSEVoa1BrNHRxbTU4bkoySFFMaGl2eEs3LUtOX09BNFVuc3Z3N0RhT0FyOThzNnAxUQ?oc=5>

### Microsoft: The Market Is Dumping An OpenAI Proxy That No Longer Exists
- Summary: Investors sell off shares after OpenAI proxy disappears, signaling market uncertainty and potential valuation pressure on MSFT.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxNOWE2ZGEta1BfWW9jMXB2cHAyWUVWOVNHTnRzN1FDakRPSDZqS0FLblB0WU1taEdzOEVYWV9JTFQ5QTUwMTB5ZlN5NFZSUXpwYWM2MEU2a0NELXROSXRVRFgzMjFHcUJIYlJ6SXVxVWMySW5IYWd1MWpYcVVrMmN3MUhKRDZoQ0U1aXNHeWt4OHpHaFlnMFYxTktXWlV1RGJhWFZHcHNZSVljZw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **23.05** | **6.97** | **16.28** | **18.80** | **3,279,407,546,368.00 USD** | **-6.96** |
| ORCL | 15.17 | 4.73 | 12.49 | 29.60 | 301,669,449,728.00 USD | -56.03 |
| GOOGL | 14.36 | 5.07 | 17.50 | 24.70 | 3,343,722,217,472.00 USD | -14.83 |
| AMZN | 19.88 | 4.40 | 15.74 | 12.10 | 2,702,095,155,200.00 USD | 7.81 |

Peers fetched as_of: 2026-12-10; MSFT reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMinAFBVV95cUxQWkFMUURWU1NkRHQtT3lpM0N5bF9jQWs4QkxiS2hyRUVoU21RdFEtS1lCQkdXUnNrUlVYRkhhbFVPMV9OREduSUQ3UGF3RWdOYzlTczBteGl1U3NPTXhMOEtXeWhXdmVxQS1lQTZZN1I4c2l3WUVRdW9hNGdMTTBGck5DaUV5a0UtR2tucWFyelpINmtLZG9qMG5DRFM?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOaG9LRFo3THFDdlJRV2FDMmhjR05vMzZNNFB6RFp5UkpQN2J4emk2M2JSWUpPZVNuQUU5NW1uVmJIZTVTZncyczd1TTlJeXB1dlE2bXV2NWF0dmlVb1ppRWRzZUtPdUljc0ozQnZYR2RaQkNuYVg5cWcxaWlPbzVkLXZQOVNqc3ZaNFF4WWFHdnd5OGNMOGkwTEt1Z1ZsZWc?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOdzU3S3JpSDFyR1VyQ2Z2cXY2UlM2WG1UNFZyMUNqLXRTMExoMzV1djIwNktYazZwOWctU3hlX2tFaHlrdl8tZzhsaFYxUlc5QUdIS180VFF6VUVjUjN6blcyb3hFOElBdDNvWVRlenlmc05fTzNpX1RPb0JUUTRpUlR0c2U5MHUtMHpYVzdUSkgxWGw5YjdnSA?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxNdHRCeWpNdHNHRzFkSHNHX19QeDY1QmVCNmxENjBxQ1lDYmx1V3JiN25CZjludUNYRkNVZFBMbWpfUFR4WHFsNFJpTFNEOEl1Z1FjbWJTMjdLdWhSZ0lUSkd5cGRveHAtOEE0ZnFmMkJoSVJFS1ZUYS1JMEtsWGVFZkljdw?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPTGhlaFg5anNlSktFa2FOQkF4TzJUcVlfRDB3R0NEMmEya3NKblczengxdFZtcm93d3gzZEJWRFVWVk1ONzRNbUtzS2ZnM0VqMWNYVUFLbmJiRkVhUXBTUWo3TlpuR1ZEbDJ0d2x3NHl3dW5VU0FjSzFOWkpCNnhUVjlFOXA5cTE4MVE?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQNGFPSmVNVy1ta0pXc01GcXczdTIzMkFoN0tNam1UcXJydGN0d014Sm5IYWhuWkZMakJVVi1CdE5zekFYbEJwM1NhMmVOUG5fZFpha0VzYVB4dUhBeWVaTmZKZm5BUEVyLVdyYnpEMi12bHZTQ0ljd3NOZHF2Ry1RdWstOHczYnlUa0doOHg0QWFFbmhNS0hhU0swM3ZfUnE3dTB5djMwOWMxM3dZUTNBeGdtRXRoTUh4OVVRdnA5NXVwQQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOOTZiUndhWk8wVWZLanQ4VllqTjVob2dYQ3E4V2dRUUlUamQxUGFkLTZpeHhrZk4ybkF5Ykl2Nkh0SVY3eVFGcmxMWGZfX3pCQzhjOXZ4LUxpZ19IaGJ6dU5NUFlJU0pzZXV3UHRVVE9udF9OdWUwcnhZQXRMNk00Uk53SmZINDZ3dGFwRlMycGl0eWFZYUtn?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNaDFuby1VVnFUdl9IVUpsLUI2LV9sQVRGN25kcmdZQmd2dG1uV3ZwdVdMNktEM1N3NHA0WUZ5ckQtRHpTV1d3bXM1ajFMZDhDM2pnNjVUWXhTZnZuS0M1NEJZU0ZCUXJMYmoxVWoxRVY2c1pUSUtLVzRtRzE5R2VtU1NuTTAtUEZLb3lleU0zRWJxZFdUTWNDS1FTcHRXcFBteGN5cEFOSnFhQ1U?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQMTRLTXQ2S1hTV3Z3WDBHd1dyR3pfWVBBVmxGek0xZ3pZR3RwcU4zRlQtRmhUUnJVSEZ2eWEzMjEzM3dQOHU2QmQzbXNjV09PZHJEWm1JSF9TNTc0dGFFRVpnVUZsM0xZNllwTEpoQjRMOVl3aDFRYXg4Q2sxTjE3Q2dCUE1vMi1nSkQ0aVlBejZvdmc2Z1Njak9POTBfV1JSbWlYanVqSFNsM0pselR6UA?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxNcjQ1YVYyV2Z4aUN2MFNJeHZFNm9xUmEydFVleDlsVDBUeXF4QjdXYWRXN1RMZUV0TGpsUkhtd1Brc1c5V3VaeEhTTWtsZXV3TmVwR1FRaURBd1k0T2lqRWRFM3RfWkpVaXhRdXdSemNiY3Z2dVVfSWVFNkZycEdwRk5JeDhSa0VZVGRjZEY4TEtsTWV2MEtTZ0JPVTByZ1Y5X2V1a21nYzlhZkFWMGtwaUlaeVdtRTA0RllLTEF5bF9UZw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNM1ZmVktULWdZU2d4T3lqNTlLZlRSYndKa0NmcDJTRE5jR0JIUU81WlMwSGp1bEc5UC14aU5wMG9fRnZIM3FiVm93ekYtN0F5ajRSanZ4ZXZnTjdBOGpKQXBNaUxnQ3pMcDBZSTFPSFpjQnh4VWdQQThGN3ZtcUQ4UlVhNmlEWk9UdG96NURvYi0yYjU1UmpRZlZPTGs?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxOV2ZLeXJUSmlNeVZPY0RwQTVZWGpidDk0R2hCOUJzWTFJbUFnNnZiWEh5bkRpcVRHUWI1YklaMXU4UzRaN3RxYlpZREt1YTNLYkI3dFJEZUROVXh6eDZCMWkwQjNvSFQyb2dfVUVWTTVSa2lfOUY3MS10RllFelJ1TjEzV05lVU5ubE1kY1FYb3h6eURRTG9lUktqZ2FvUUtGU3kyLUJZNEhHS1VCaVdyR2tvNk5SN2ZHU3VHOVhSaDRJYWpNQzRVQXZJVVY?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOUmJYN2dpOVhseV8tb1puWHpzUlRkN3hsUUMxZ1FxbkZjcHluVER1Rjh0d2NwTXpVdFZYNGpyVzBQUWhYckRkSGtVTUFsa2ZFdlllWFZVT2tKcjFISDAyMUF1MVg1aU9zNjRqQk0yaktWNGxlUUFxdmtwVDF0eWl1TlRJS25GSmhsTVZkcTYwSldKRDhuRjM1NTBSbXJ6cnc?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxOYVVZWUVxcDIxZkRSN2JWS2FvanUxOWI1RHRNNjZhcTVNVERuUlJIZGlvTmU3WURKcW9JekRsZUtNcU5vbUNYSHgtclFyRnNqQWV5WGlsdC04NmhHTzM4UFVvRllKeTdzV2sxUXNOR2UxRE1pZnlFcThmRGt6WEdyUGJNeTFuRHc?oc=5
- https://news.google.com/rss/articles/CBMi4wFBVV95cUxOZU91d0J3YlJNZDdOSElMWkRMNjdZOW1TRU1sREJfS181NXk4OXBlQUdId0tQLUJrZzE5aEpnNC1aUG1hVmluS0tQbUFyN1JPZi1Yc3E1aWlKaHMzYzJEeDFncGUtaFl3MmFFUzlnTndYSnRCeXBHdUcybGlIdGJTNVVUZDRWRy16YnlvQTZ3cFJ4Q1I2YnBDRjJkVzRSRDltdlo4OU5waC1raXQ1MWpHRWk3dC1PdGx4ckZxaEtOZ1hkVTE3TzZPTnBBdkxueDFCYzZmN3Q2dFVaSW15VjVQbkZOOA?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFAyYmY5TTExaVVycXAyWlBla0FWYk1qbXBDN0p6QW54eDFwU29SSXlhUkFrNHd2LVI2VWFWczZ6WWNhT1N0Y3JxSVdjVVRJSEVoa1BrNHRxbTU4bkoySFFMaGl2eEs3LUtOX09BNFVuc3Z3N0RhT0FyOThzNnAxUQ?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxNOWE2ZGEta1BfWW9jMXB2cHAyWUVWOVNHTnRzN1FDakRPSDZqS0FLblB0WU1taEdzOEVYWV9JTFQ5QTUwMTB5ZlN5NFZSUXpwYWM2MEU2a0NELXROSXRVRFgzMjFHcUJIYlJ6SXVxVWMySW5IYWd1MWpYcVVrMmN3MUhKRDZoQ0U1aXNHeWt4OHpHaFlnMFYxTktXWlV1RGJhWFZHcHNZSVljZw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
