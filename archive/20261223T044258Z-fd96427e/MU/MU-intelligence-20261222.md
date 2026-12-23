# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-22**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-22**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-23T04:46:46.548104+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 1, 'ai': 16, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **6**; {'directional_claim_without_event_type': 2, 'negative_sentiment_in_tailwinds': 1, 'short_term_price_move_in_structural_risks': 3}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 11 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 24.0%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 800.0000 |
| Return 1D (%) | -0.7900 |
| Return 1W (%) | 8.1593 |
| Return 1M (%) | 34.5646 |
| Return YTD (%) | 180.5035 |
| Return 1Y (%) | 201.1840 |
| Annualized volatility (%) | 89.0206 |
| Beta vs SPY | 3.2409 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.6449 |
| Downside deviation (rf=0, %) | 55.3856 |
| Sortino (rf=0) | 2.6439 |
| Historical VaR 95% (1D, %) | 7.6856 |
| Historical ES 95% (1D, %) | 10.8712 |
| Correlation vs SPY | 0.5771 |
| Tracking error vs SPY (%) | 80.9142 |
| P/E (trailing) | 6.98 |
| P/B | 4.77 |
| EV/EBITDA | 5.16 |
| Revenue growth (%) | 366.30 |
| Forward P/E (estimate) | 3.75 |
| Gross margin (%) | 84.64 |
| Operating margin (%) | 79.70 |
| Return on equity (%) | 104.48 |
| Free cash flow yield (%) | 5.41 |
| MA50 | 787.2593 |
| Close vs MA50 (%) | 1.6184 |
| MA200 | 804.4157 |
| Close vs MA200 (%) | -0.5489 |
| RSI (14, Wilder) | 54.0564 |
| MACD (12,26) | 9.4101 |
| MACD signal (9) | -9.6880 |
| MACD histogram | 19.0981 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 307, 'SPY': 307}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 800.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.7900 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 8.1593 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 34.5646 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 180.5035 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 201.1840 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.0206 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.3856 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.6439 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6856 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8712 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5771 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9142 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2409 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6449 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.7512 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 84.6390 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 79.6950 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 104.4760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.4088 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 6.9810 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.0564 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 19.0981 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.6184 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.5489 -> Slightly below the moving-average trend level.

## TAILWINDS

### 3 Reasons Micron Stock Hasn’t Peaked Yet
- Summary: Highlights potential upside factors for Micron stock.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMifkFVX3lxTFBwNkhFUTBtTWJQYjRNVlZuMjlHekhJSWRXdV9fdVJGN0VNNWR1ck1BTUVqZk80UUxVSDBVR3cwRnl4Ui12bUlVQUllV0JMZW1tbVNoUDhqaDFrYUt2UmI4anZ1Ny1BTDhQMjR4MWdvSURHSEhyMUktWkVkaTdaQQ?oc=5>

### Micron: Investors Are Selling For The Wrong Reasons, Making It An Even Stronger Buy (MU)
- Summary: Suggests buying opportunity amid selling.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxPbTY3ZHo0Y1U2Y09pendEVktBdTBxMFFRc29Rbzd5TnU2b0JEVjQzM1JIRENIYWdIOVlXYWtzUVFEeFpqM0NoU2R5SUlDUG5MbEVYMDlzdHhZWUhfX1BsLUtGN0dGUEhBaVlDcVd6TDVyenZwbWJVLTJTbUVpRGhRU1ZlWFNlc0tjOEhJLXp4OXVQS3JJTUhnQnY3SjN3aVo4VXpKOGNvdnlablBsNTU4S0xRd0E1YjRrSUR4UG05SQ?oc=5>

### Micron Stock Is in Focus as $25 Billion HBM Site Heads to New York
- Summary: New $25B HBM site expansion in New York signals growth potential.
- Date: 2026-12-21 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPRXJYSm4xaWJjWENVVFFjT3hISmhjMS1jVUhiQndpZGN1elF2QWNHeUtLRnhfUENnQzhMeEtyOGxvYjdSdk9ZYWdfRDlZMHItX0ZpeDYydjNzR0dVc2daWU1aWTZqM2lCOU0yVHFmd3ZYY1VuS0NXa0d3MFZJbVpMM0FXNFhWZEM4UjJNWldiZXQ4Yi1jSGtDOTdR?oc=5>

### Why Micron Stock Dropped on Tuesday
- Summary: Explains factors behind recent Micron share decline, highlighting market sentiment and potential short-term volatility.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPRWdta3RFNU1jRDF5WEVrY21BQ0Y3em5lakpVSVZaMERhNUk5YXY3RkdIVFFVekJrUV9EUDg0d2IzMWo5bXVQZW15aklxVzA0bHk0dnEyQS1NTzdzYkdpZjY2T01qc19LY1REd3paNV9fdTMxZmgzU3NqMzVFV1VMOFVBNzNrZ2xmS2ZGUTUwQVBTUlIwY0RITmVmNm9ucjJPRjdmeTJBTmlsbDdTT1p0bnpIZmlzdmdsNnc?oc=5>

### Micron: The Cycle Will Hold Your Hand And Walk You Off A Cliff (NASDAQ:MU)
- Summary: Micron’s outlook suggests a cautious yet optimistic view of the memory cycle, emphasizing resilience amid market swings.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPWkNqZFRUVm5NTXFUcnNpVDkwM09vM3l1dDNHaHpocloyekxRWGVxNjB6aFZ6REVaUWxiT3VYRWtxVldNNVc2WTJSd1ZFMVJILURCZ2l2Vl9NUEtkNElvTHZDaDZKdmZBbF9IQ3RYajBvMC1zMkZCOFl3czgzLWFXQS1XWk1IU2VfZmhCcmRuM1l6VWxseUxhM3FaNlZjSXBRdGNxNA?oc=5>

### Micron: Why I'm Still Buying Despite Peak Margins (NASDAQ:MU)
- Summary: Investor perspective on continued buying interest in Micron despite high margins, indicating confidence in future growth.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPSkhlM0ppLVRsRVgzQm9Rdi05NjRieW5jeDdyMGpzUThHNE5ieEZDNlNOWjYzYVF0LWZQMFowVnY1Z0JhTkJsWDhDWlFwd08taWl0Zi12SWt1TjJpZnVobkdoXzRvcTJUYkl6akVFdWt5SGFLbi02eVpYS1VoSjVSZlZMejFRWFQxQXRubGVXV3dxQQ?oc=5>

### Micron Technology, Inc. (MU) Stock Forecasts
- Summary: Provides projected performance metrics for Micron, offering insight into expected earnings and valuation trends.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.87
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxPV2RRNWtGN05jbUhfN0tyVkx4RDZLNkpIWFd2ZUNVZVlHaHg4Yy0teEFlcVFsVDU1dVBwTmFDSUlxZHU4TU9sX2N6c21BclJ3OHJzM2xERV9pYkxNczV5SHc3dG1hZlBocHBlV1ZnQVVON2tFSUh4MkVWTkI5N05jX3BDdmVWRHViMkdJTkFqZFo?oc=5>

### Micron Raised Its 2028 DRAM Demand View - That Pushes The Cycle Turn Further Out (MU)
- Summary: Micron increases 2028 DRAM demand forecast, extending the memory cycle’s upside and supporting long-term growth expectations.
- Date: 2026-12-22 | Impact: high | Horizon: long | Confidence: 0.92
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQT0RqYjRnVGxSeG5vSlc1amFYRnR4RE94Ui1NUEdNSVRkVXRtLVpxdkZ5WXpXZXdEOGE5bkoxUnRsMVJReUc1WWI0V0VFS2Jma1RHaXdxQVpjazRleHlULTM2bU9hb2YtalU0M2Y1U2xReWdJTUNmR3NkME5YLU5zMHJrcjQwd2NhcG1oNk5wZ3c4aEJmVTFaQTdGTkN0amJMVXNDMFVsR1pFSGtyMUgycDRUeC1lYWoxSUZ3?oc=5>

## HEADWINDS

### Micron Stock Slips Despite Record Q1 Earnings, Revenue: Details
- Summary: Despite record Q1 earnings, Micron's stock slipped, indicating market skepticism.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5>

## CATALYSTS

### Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Summary: Micron Technology (MU) Stock Gets Fair Value Trim As Analysts Split On AI Memory Demand
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5>

### Micron Just Demolished Earnings, but the Stock Is Still Plunging. The Reason Is Obvious.
- Summary: Earnings miss leading to stock decline.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNWHY5QjNyTWhod0N6ZUJTN2tZZ3VGb2p5TTVjZy12eFpIenphTjlqQk1HNEdWcjNldktLcW5pZURTNFUxNjNJckhHMzlqdkg0RzkyWlFtVW1ZcjJ0SE9aamxYY3kzcUNmVnAtXzBsZ0dwNzFBeC1VTDRMaDFPenlCVmp6cDFleER3RmNfcUIyTFQ1T2xoRm5vamctZFNoVkNkREhsXzE5MHVqNFFoQ1hTYmZnY1diMGhZVl9hYjFDOHhkRUY5N1Aw?oc=5>

### After Micron's Latest Earnings, Here's My Prediction for the Stock Price by the End of 2027
- Summary: Analyst predicts MU stock price trajectory through 2027.
- Date: 2026-12-21 | Impact: medium | Horizon: long | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxOYXJieE52QXYzQjcySzhNb21lanlhb3RQSXJ4X1gxZnJxZnpwWFZJbzdlN041dXBDSk5lVHJMV0VIOURsc25Pb0RDa2VwbDNzWEk4NVc1QkNHbDMtYXN0UGtENmstUXpFeV83dmgyQ2dHeHBTeXE4SGh4MS0yWXlSQjVBYUp5T2Y4LUdJY2s5bkw4TnZITW1IMWJHYVFiRUNwem1FVE5wZTU?oc=5>

### Micron: The Cycle Is Different Enough This Time (MU)
- Summary: Analyst commentary on Micron’s cycle differences.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQTHcwVEdGaktMckYyMlI3dmMzRTNOZ2ZrUWE5azZoWEdvemlFdzdBZ3pXQ19wWlNISDhZNlZ5NEtJUU9HaXpobjZkVTZkTVAzRE12d0x1azVQM25xWE01THpuREdUZEZzSkdJaVR1SkhqaXQwWFJXTndGQWQwU2ZOWFhaOGNGYzBYLXZscXA3V3U?oc=5>

## RISKS

### Micron Death Cross Flashes, Analyst Warns of Deep Correction - Micron Technology (NASDAQ:MU)
- Summary: Technical death cross signals potential deep correction.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQanlBR1ZZbWFsTG1ncm9HZURKaVVVZnVzQ0ZYVVRWZ0tHNTBVM2NncVdUR250dklIMDVHX0pIRU14amJTWkp4TlBxc1JlNjFTVU1ScktTYU9PTFc3LUpCTFdXTlR4a3pnNmZ3REswRFJrcjh2Wm90YXo4MXNoVy00aHNmSTVCSXViX3B4TmptWm8zQTQzS1lTemNXVm1pc09YdnNPX3RxZGNwQkxOYWtxWGw0cDR4d3JNZ0psOHY5M2FQVXhEQUE?oc=5>

### 'I Think AMD Does Fine and MU Does, Too,' Says Jim Cramer. Micron Just Dropped 6% as China Threatens to Hit Back Over U.S. Chip Bill
- Summary: Jim Cramer notes Micron’s 6% drop amid China’s threat.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi_gFBVV95cUxNX2RRNjBtN0RQeVFOTC13NU5kb0w0RmZGQ3NVcEZTZFR2SDJmbHRMUG5nSHZVeXR1WE0xWk9YTHAwMEtEMy1JV2FuXzBJZEw1aVQ2TTlNT2UycUxRb25kTEhnTm9wSVgtSVJlc01pcFJXdkoyZ0xiYTJmUFprWUlwQU0tNlozUklfVHgzZHVRQ3JYT2h2SUZxYkxhVFctbkV6NndYalJUNEUtT20yYTZaQWlJa3JvZzJFVkc0ZWlhTTFzY3ZMT2dPREVhbm9KOHVMVFYyVVVHbURjdkJNT1hWd0stcC1BN3dSM21vdnZ0eVE4azRoOGloUVBiR0JtZw?oc=5>

### Micron Technology (MU) Down 3.3%, Now Undervalued?
- Summary: Micron shares fell 3.3%, questioning valuation.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOc3p1d2VCV1BOY3hnN3E0WS05M29rdmExbEpENlFrQWl0Y2RfZERacGdpYUx0NC1JSDVsTHo1MjEwVXdjREs3SlBocG50cElkeEtwVmtKZDYwVjU2TzFCRmZDc0IyUXRxUG9hdENlcDhUNlpnSm1TZG1yeDc4OFd3eFJjclVLM0NlYVJn?oc=5>

### Micron Stock Is Down 34% From Its Record. Time to Buy the Dip?
- Summary: Micron shares down 34% from record, buying opportunity suggested.
- Date: 2026-12-20 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNUmFNamdFMklKSXNjakN4OWh6cHd4RGxBcjJHdHZWLWRzUjVMT19RdjRRa1FNbUpZY1JTaEprTjY0MFdBQTc4dEk0eExfek9IYUdLWmQzcTM0anJIOTMyUmlkVTdfeFMybm5pUl9HZkVZNGtucmtaSlI2VFF3UGhPbkdhbTB4aG5SVkpXVjRFaVZqbTFWTWM4?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **6.98** | **4.77** | **5.16** | **366.30** | **875,030,904,832.00 USD** | **201.18** |
| WDC | 12.89 | 14.06 | 20.78 | 55.50 | 131,574,628,352.00 USD | 102.69 |
| STX | 30.88 | 39.18 | 23.29 | 61.00 | 135,200,014,336.00 USD | 107.61 |
| NXPI | 20.85 | 5.53 | 13.78 | 19.30 | 66,804,125,696.00 USD | 22.43 |

Peers fetched as_of: 2026-12-22; MU reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-22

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

- https://news.google.com/rss/articles/CBMifkFVX3lxTFBwNkhFUTBtTWJQYjRNVlZuMjlHekhJSWRXdV9fdVJGN0VNNWR1ck1BTUVqZk80UUxVSDBVR3cwRnl4Ui12bUlVQUllV0JMZW1tbVNoUDhqaDFrYUt2UmI4anZ1Ny1BTDhQMjR4MWdvSURHSEhyMUktWkVkaTdaQQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPbTY3ZHo0Y1U2Y09pendEVktBdTBxMFFRc29Rbzd5TnU2b0JEVjQzM1JIRENIYWdIOVlXYWtzUVFEeFpqM0NoU2R5SUlDUG5MbEVYMDlzdHhZWUhfX1BsLUtGN0dGUEhBaVlDcVd6TDVyenZwbWJVLTJTbUVpRGhRU1ZlWFNlc0tjOEhJLXp4OXVQS3JJTUhnQnY3SjN3aVo4VXpKOGNvdnlablBsNTU4S0xRd0E1YjRrSUR4UG05SQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPRXJYSm4xaWJjWENVVFFjT3hISmhjMS1jVUhiQndpZGN1elF2QWNHeUtLRnhfUENnQzhMeEtyOGxvYjdSdk9ZYWdfRDlZMHItX0ZpeDYydjNzR0dVc2daWU1aWTZqM2lCOU0yVHFmd3ZYY1VuS0NXa0d3MFZJbVpMM0FXNFhWZEM4UjJNWldiZXQ4Yi1jSGtDOTdR?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPRWdta3RFNU1jRDF5WEVrY21BQ0Y3em5lakpVSVZaMERhNUk5YXY3RkdIVFFVekJrUV9EUDg0d2IzMWo5bXVQZW15aklxVzA0bHk0dnEyQS1NTzdzYkdpZjY2T01qc19LY1REd3paNV9fdTMxZmgzU3NqMzVFV1VMOFVBNzNrZ2xmS2ZGUTUwQVBTUlIwY0RITmVmNm9ucjJPRjdmeTJBTmlsbDdTT1p0bnpIZmlzdmdsNnc?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPWkNqZFRUVm5NTXFUcnNpVDkwM09vM3l1dDNHaHpocloyekxRWGVxNjB6aFZ6REVaUWxiT3VYRWtxVldNNVc2WTJSd1ZFMVJILURCZ2l2Vl9NUEtkNElvTHZDaDZKdmZBbF9IQ3RYajBvMC1zMkZCOFl3czgzLWFXQS1XWk1IU2VfZmhCcmRuM1l6VWxseUxhM3FaNlZjSXBRdGNxNA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPSkhlM0ppLVRsRVgzQm9Rdi05NjRieW5jeDdyMGpzUThHNE5ieEZDNlNOWjYzYVF0LWZQMFowVnY1Z0JhTkJsWDhDWlFwd08taWl0Zi12SWt1TjJpZnVobkdoXzRvcTJUYkl6akVFdWt5SGFLbi02eVpYS1VoSjVSZlZMejFRWFQxQXRubGVXV3dxQQ?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxPV2RRNWtGN05jbUhfN0tyVkx4RDZLNkpIWFd2ZUNVZVlHaHg4Yy0teEFlcVFsVDU1dVBwTmFDSUlxZHU4TU9sX2N6c21BclJ3OHJzM2xERV9pYkxNczV5SHc3dG1hZlBocHBlV1ZnQVVON2tFSUh4MkVWTkI5N05jX3BDdmVWRHViMkdJTkFqZFo?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQT0RqYjRnVGxSeG5vSlc1amFYRnR4RE94Ui1NUEdNSVRkVXRtLVpxdkZ5WXpXZXdEOGE5bkoxUnRsMVJReUc1WWI0V0VFS2Jma1RHaXdxQVpjazRleHlULTM2bU9hb2YtalU0M2Y1U2xReWdJTUNmR3NkME5YLU5zMHJrcjQwd2NhcG1oNk5wZ3c4aEJmVTFaQTdGTkN0amJMVXNDMFVsR1pFSGtyMUgycDRUeC1lYWoxSUZ3?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNWHY5QjNyTWhod0N6ZUJTN2tZZ3VGb2p5TTVjZy12eFpIenphTjlqQk1HNEdWcjNldktLcW5pZURTNFUxNjNJckhHMzlqdkg0RzkyWlFtVW1ZcjJ0SE9aamxYY3kzcUNmVnAtXzBsZ0dwNzFBeC1VTDRMaDFPenlCVmp6cDFleER3RmNfcUIyTFQ1T2xoRm5vamctZFNoVkNkREhsXzE5MHVqNFFoQ1hTYmZnY1diMGhZVl9hYjFDOHhkRUY5N1Aw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOYXJieE52QXYzQjcySzhNb21lanlhb3RQSXJ4X1gxZnJxZnpwWFZJbzdlN041dXBDSk5lVHJMV0VIOURsc25Pb0RDa2VwbDNzWEk4NVc1QkNHbDMtYXN0UGtENmstUXpFeV83dmgyQ2dHeHBTeXE4SGh4MS0yWXlSQjVBYUp5T2Y4LUdJY2s5bkw4TnZITW1IMWJHYVFiRUNwem1FVE5wZTU?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQTHcwVEdGaktMckYyMlI3dmMzRTNOZ2ZrUWE5azZoWEdvemlFdzdBZ3pXQ19wWlNISDhZNlZ5NEtJUU9HaXpobjZkVTZkTVAzRE12d0x1azVQM25xWE01THpuREdUZEZzSkdJaVR1SkhqaXQwWFJXTndGQWQwU2ZOWFhaOGNGYzBYLXZscXA3V3U?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQanlBR1ZZbWFsTG1ncm9HZURKaVVVZnVzQ0ZYVVRWZ0tHNTBVM2NncVdUR250dklIMDVHX0pIRU14amJTWkp4TlBxc1JlNjFTVU1ScktTYU9PTFc3LUpCTFdXTlR4a3pnNmZ3REswRFJrcjh2Wm90YXo4MXNoVy00aHNmSTVCSXViX3B4TmptWm8zQTQzS1lTemNXVm1pc09YdnNPX3RxZGNwQkxOYWtxWGw0cDR4d3JNZ0psOHY5M2FQVXhEQUE?oc=5
- https://news.google.com/rss/articles/CBMi_gFBVV95cUxNX2RRNjBtN0RQeVFOTC13NU5kb0w0RmZGQ3NVcEZTZFR2SDJmbHRMUG5nSHZVeXR1WE0xWk9YTHAwMEtEMy1JV2FuXzBJZEw1aVQ2TTlNT2UycUxRb25kTEhnTm9wSVgtSVJlc01pcFJXdkoyZ0xiYTJmUFprWUlwQU0tNlozUklfVHgzZHVRQ3JYT2h2SUZxYkxhVFctbkV6NndYalJUNEUtT20yYTZaQWlJa3JvZzJFVkc0ZWlhTTFzY3ZMT2dPREVhbm9KOHVMVFYyVVVHbURjdkJNT1hWd0stcC1BN3dSM21vdnZ0eVE4azRoOGloUVBiR0JtZw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOc3p1d2VCV1BOY3hnN3E0WS05M29rdmExbEpENlFrQWl0Y2RfZERacGdpYUx0NC1JSDVsTHo1MjEwVXdjREs3SlBocG50cElkeEtwVmtKZDYwVjU2TzFCRmZDc0IyUXRxUG9hdENlcDhUNlpnSm1TZG1yeDc4OFd3eFJjclVLM0NlYVJn?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNUmFNamdFMklKSXNjakN4OWh6cHd4RGxBcjJHdHZWLWRzUjVMT19RdjRRa1FNbUpZY1JTaEprTjY0MFdBQTc4dEk0eExfek9IYUdLWmQzcTM0anJIOTMyUmlkVTdfeFMybm5pUl9HZkVZNGtucmtaSlI2VFF3UGhPbkdhbTB4aG5SVkpXVjRFaVZqbTFWTWM4?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
