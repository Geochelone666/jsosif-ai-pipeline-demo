# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-21**
- Market data as_of: **2026-12-21**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-21**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-22T05:37:33.922745+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 2, 'ai': 18, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261221T035307Z-c291ab13/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **7**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 3, 'short_term_price_move_in_structural_risks': 2}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 8 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 36.0%; oldest publication 2026-12-16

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
| Historical ES 95% (1D, %) | 10.8711 |
| Correlation vs SPY | 0.5771 |
| Tracking error vs SPY (%) | 80.9142 |
| P/E (trailing) | N/A |
| P/B | N/A |
| EV/EBITDA | N/A |
| Revenue growth (%) | N/A |
| Forward P/E (estimate) | N/A |
| Gross margin (%) | N/A |
| Operating margin (%) | N/A |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | N/A |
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
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8711 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5771 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9142 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2409 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.6449 -> Strong risk-adjusted return.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.0564 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 19.0981 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 1.6184 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.5489 -> Slightly below the moving-average trend level.

## TAILWINDS

### Micron beats on earnings as revenue more than quadruples. Stock still drops
- Summary: Micron reports earnings beat with revenue quadrupling, indicating strong performance.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTFB2UzVxZ2I0Znk5ZHVyR1ZMV3hHX1d4d3NWaWRLUVhZbEs2bVFhT0pFT1poMmJsenFwaUtHSjZCS0h1eDB2OXNITlZzZGpyQ2hTZUtEOFhLZzFaWnNneGdYTm92ZUJqUzBrVmhBejdzekpfcE54V0RNaUdB0gF_QVVfeXFMTTZzaG1qNlItenNsbjd6ZVBaU1dGRFBaNjViXzJwRlcyVTBjVjJRaUwtMkJzOXhYWVpyMERDaTdUa3Z3ajJMUkRoZG9pcURnTnE5X3hjMGZmRm5OMkpqSnJhSXFSR3I4Y0RLN2g4dzY0Q1ZCekExSmtlYjhjaDRvSQ?oc=5>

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

## HEADWINDS

### MU Stock Drops 5% After-Hours: Micron Posts Another Record Quarter, But $68B Revenue Outlook And Near-Term Demand Concerns Spook Wall Street
- Summary: MU Stock Drops 5% After-Hours: Micron Posts Another Record Quarter, But $68B Revenue Outlook And Near-Term Demand Concerns Spook Wall Street
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxONmhsb3c2cFRhSzhVRFBqeU16Y2pOU1NkaG9Oc1NFLUQ5cEgxaHBHYzZhZzdkS1pjZ3JFTXpjeXhac2FmNVU1N3hlTHp0Ym12ZlpiVUdLSGZhbGhvRnBaMnZQa0ZCMUx0SkJPUnNGWEdGVWtiZUZJaF9EWHpCWmlqTEJMREtuc3pLR3dlRDdTNlg?oc=5>

### Micron Stock Slips Despite Record Q1 Earnings, Revenue: Details
- Summary: Despite record Q1 earnings, Micron's stock slipped, indicating market skepticism.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5>

### Micron (MU) Stock Could Trade At A Discount On Cash Flow
- Summary: Micron shares may trade at discount relative to cash flow, indicating valuation risk.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNOC1Ua0NyYzFSWUpOM2diYzFhdEFHZGV1UzEwZTVEWGtBSWk2cjVhdkZuWG5lQklwQUZJQ0FpVnM4b2s3bG1OUW1EamhzUmM0a1ppb3JsWC1xM2RrVGoxUEN3V1VlbWtvLUIzWXRkNTFFMDkxbW93ZWJuQUVxTlBiSTNneVROUGQ1Rm1LVmlDTGFiUzFGRHBV?oc=5>

### Micron: The Beginning Of The End (NASDAQ:MU)
- Summary: Headline suggests potential negative outlook for Micron.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMifEFVX3lxTE5IR1c2WHZ5djVTeXBPUkRKVkJfWlREQUtLcmdJbmx0bWprSzRpeEd5QWRJS0Ixb3U5RzRKTTV6SjdhRFV4a0VuajhjaW1falcwTmZDb2poZ3pEQUp6YkFuVHNjOWZHVTd6bFFBaGQwbUstZWZuVUZRSUxDLTQ?oc=5>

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

### Micron: The Market Is Wrong About These 2 Worries (NASDAQ:MU)
- Summary: Commentary on market concerns regarding MU.
- Date: 2026-12-21 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNNDdsVDAtMzA3WmNYWlFLejkyUDhtcmpKWXV3VkZKMm1oUDZUdUJEWURDZG8xZ1dRb25GekNHQlJXYWlFcFp2ZDFJa1B2VmYwVHo1ZUt5SHpuVEFDa0MwNW1mY3NJLW5zNzdvRnJISEhyVnh4X3EzMmNsbTVNVl81dEd4N01jUHVjTl9IM0YtS1ktOFE?oc=5>

### Micron ‘Needed A Much Bigger Number, Buyback’, Jim Cramer Says As MU Stock Slides After Q1 Report And Drags NVDA, SNDK, DELL
- Summary: Analyst suggests MU needs larger buyback to support stock.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPMVY4ajVianRNbF9ERlduX19Lb3VpaWFLektfbk1XajhhNzR1djJPS0xXY2FvU2NDRG9UWTFLSlVnM2k1TGx4SzNHWEs5MkVwS1VQOUtaaXNncXFYcF9WV3VSdmpyMDh5Q3RyazNkUDlXU3owTVVzVGszVGo5ZEc4RUhBM2NJY3FBakI1SmQtNjNYZHVTbkE5T290dnNpdw?oc=5>

### Micron: Flat Margins Don't Mean Peak Earnings (NASDAQ:MU)
- Summary: Analysis of MU earnings showing flat margins yet strong profits.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNTnVsaFFWVzd2Z0tJdEJfZnk5SFZNcWRVN1ZOQnJtQzREOE9ONmdtd1Y2c3pSVUpHMl8yRVQ1bHhxdll1blNZenBGS3YtTDRidFVhNnZ3RTM4UWpEQkcwYTQ1MWVXczh5ZDI4R2x0RFdKM0VBR1lab0dzLUE1WlpGdzZKQjJRMDJUZ0ZvVg?oc=5>

### Micron Technology, Inc. (MU) Stock Forecasts
- Summary: Analyst stock forecasts for Micron.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQamkzSmxZQ1ctaWdlcjFIb2NQbW9HVmFqQzN0cUFDeGVlcGhBTUVfUHIzLWhzcGtUTHFZOC15aExrREZ0TUxtaXpkek15MHlhMFNDeVZVWVZSS0lNdHhzcVo0dDFsVFBOTkFraGhUVEJBOVBYSVpkSGpCejA2TUtGRWJqMkw2Vmx5OHhCVy1pWXY?oc=5>

### Micron’s Revenue More Than Quadrupled. Here’s Where The Stock is Headed
- Summary: Micron reports revenue quadrupling, suggesting strong performance and potential upside for the stock.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOUDlJVW96Z05lSHJHWUs0QzdhMmkwM3huOFlHNGRra0NETWV5RGl2TFh5OTA1d2V6UER4aXctdURzcC1sR05CWE1NcS1IUW9fTmpobFBvVU9WZE5OaGhLZllQcmd3VmZDWk91N09hQXAzNHZkb01MVEo1cmsyc1pWbC1qRG1oMlJrdGFlV3JYX1I5Q1NjcmNIa2E4NDZFTHo2cklv?oc=5>

### Micron: The Bears Have A Point - They're Still Wrong (NASDAQ:MU)
- Summary: Analysts argue bearish views are incorrect, indicating confidence in Micron's prospects.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPWDdlNzRkaVZsXzJkcTJSdmdzNVJlTFdKSVVBbTZnNnJnV3ZsSzNmUVhXMDdhRUFmVE5uSkJ3VHBvbWRTRENvaTNtMzFxOWx5d0h4YmlDODZyNmtiMDgyN0szWFIyNWhqVGIxN1pwM1FuOGFpVzdNLWhIZnE5UkxaM1h3MXA4c1pHd2gwaXdVaW5vdHM?oc=5>

## RISKS

### Micron Death Cross Flashes, Analyst Warns of Deep Correction - Micron Technology (NASDAQ:MU)
- Summary: Technical death cross signals potential deep correction.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQanlBR1ZZbWFsTG1ncm9HZURKaVVVZnVzQ0ZYVVRWZ0tHNTBVM2NncVdUR250dklIMDVHX0pIRU14amJTWkp4TlBxc1JlNjFTVU1ScktTYU9PTFc3LUpCTFdXTlR4a3pnNmZ3REswRFJrcjh2Wm90YXo4MXNoVy00aHNmSTVCSXViX3B4TmptWm8zQTQzS1lTemNXVm1pc09YdnNPX3RxZGNwQkxOYWtxWGw0cDR4d3JNZ0psOHY5M2FQVXhEQUE?oc=5>

### Micron Is Priced For Disaster (NASDAQ:MU)
- Summary: Market fears a downturn for Micron, labeling its valuation as overblown.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE10bktoU1czR2ROUFBTNmFzYTFQSUczZTdVaHpkX0JTNUZndlFtTFUyai00R1dSWlgzQUlhVmhVS3hpbC01bkNJVUpVMGE3OFU0bjFhMTNRQU9DTjlEVUItS0x3OVcyYjMyRnBSeC1mN0N2OGdjUE5jU0tn?oc=5>

### Why Micron Stock Is Down Today
- Summary: Micron shares decline today due to market concerns or recent news.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMia0FVX3lxTE9fckJOQktRUkRoVVc0a1ZLSUJYQVcyaS1ibFYxZ0xQa0dzUzF6NmRhdWMzWmY5bThLRl94eDZiYkhlZ0tJcTgtTzZSb2RHTC1rdE1UbE1GOVpaMXlpTGpXSEdRWXRXVDBfcFFv?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **N/A** | **N/A** | **N/A** | **N/A** | **N/A unknown currency** | **201.18** |
| WDC | N/A | N/A | N/A | N/A | N/A unknown currency | 102.69 |
| STX | N/A | N/A | N/A | N/A | N/A unknown currency | 107.61 |
| NXPI | N/A | N/A | N/A | N/A | N/A unknown currency | 22.43 |

Peers fetched as_of: 2026-12-21; MU reuses existing data (market data as_of: 2026-12-21); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-21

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

- https://news.google.com/rss/articles/CBMiekFVX3lxTFB2UzVxZ2I0Znk5ZHVyR1ZMV3hHX1d4d3NWaWRLUVhZbEs2bVFhT0pFT1poMmJsenFwaUtHSjZCS0h1eDB2OXNITlZzZGpyQ2hTZUtEOFhLZzFaWnNneGdYTm92ZUJqUzBrVmhBejdzekpfcE54V0RNaUdB0gF_QVVfeXFMTTZzaG1qNlItenNsbjd6ZVBaU1dGRFBaNjViXzJwRlcyVTBjVjJRaUwtMkJzOXhYWVpyMERDaTdUa3Z3ajJMUkRoZG9pcURnTnE5X3hjMGZmRm5OMkpqSnJhSXFSR3I4Y0RLN2g4dzY0Q1ZCekExSmtlYjhjaDRvSQ?oc=5
- https://news.google.com/rss/articles/CBMifkFVX3lxTFBwNkhFUTBtTWJQYjRNVlZuMjlHekhJSWRXdV9fdVJGN0VNNWR1ck1BTUVqZk80UUxVSDBVR3cwRnl4Ui12bUlVQUllV0JMZW1tbVNoUDhqaDFrYUt2UmI4anZ1Ny1BTDhQMjR4MWdvSURHSEhyMUktWkVkaTdaQQ?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxPbTY3ZHo0Y1U2Y09pendEVktBdTBxMFFRc29Rbzd5TnU2b0JEVjQzM1JIRENIYWdIOVlXYWtzUVFEeFpqM0NoU2R5SUlDUG5MbEVYMDlzdHhZWUhfX1BsLUtGN0dGUEhBaVlDcVd6TDVyenZwbWJVLTJTbUVpRGhRU1ZlWFNlc0tjOEhJLXp4OXVQS3JJTUhnQnY3SjN3aVo4VXpKOGNvdnlablBsNTU4S0xRd0E1YjRrSUR4UG05SQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPRXJYSm4xaWJjWENVVFFjT3hISmhjMS1jVUhiQndpZGN1elF2QWNHeUtLRnhfUENnQzhMeEtyOGxvYjdSdk9ZYWdfRDlZMHItX0ZpeDYydjNzR0dVc2daWU1aWTZqM2lCOU0yVHFmd3ZYY1VuS0NXa0d3MFZJbVpMM0FXNFhWZEM4UjJNWldiZXQ4Yi1jSGtDOTdR?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxONmhsb3c2cFRhSzhVRFBqeU16Y2pOU1NkaG9Oc1NFLUQ5cEgxaHBHYzZhZzdkS1pjZ3JFTXpjeXhac2FmNVU1N3hlTHp0Ym12ZlpiVUdLSGZhbGhvRnBaMnZQa0ZCMUx0SkJPUnNGWEdGVWtiZUZJaF9EWHpCWmlqTEJMREtuc3pLR3dlRDdTNlg?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOQ2k0RE1qQTZZUjNac21ObFpKMmpFR2I2LXVLYUtsckl0UmhPWmRDWEJsNlJFWi1wcFAtZURDMGNvVWdrQWVXbElIOHIyMU95N3RCWnZja1AyOS1QVnFLLXFOb09VLUZzNmN0SmhWTF9jZHY3Yjg3OFk1MEpBd2M2dG1Ua1o1RzBBclE?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNOC1Ua0NyYzFSWUpOM2diYzFhdEFHZGV1UzEwZTVEWGtBSWk2cjVhdkZuWG5lQklwQUZJQ0FpVnM4b2s3bG1OUW1EamhzUmM0a1ppb3JsWC1xM2RrVGoxUEN3V1VlbWtvLUIzWXRkNTFFMDkxbW93ZWJuQUVxTlBiSTNneVROUGQ1Rm1LVmlDTGFiUzFGRHBV?oc=5
- https://news.google.com/rss/articles/CBMifEFVX3lxTE5IR1c2WHZ5djVTeXBPUkRKVkJfWlREQUtLcmdJbmx0bWprSzRpeEd5QWRJS0Ixb3U5RzRKTTV6SjdhRFV4a0VuajhjaW1falcwTmZDb2poZ3pEQUp6YkFuVHNjOWZHVTd6bFFBaGQwbUstZWZuVUZRSUxDLTQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQ0JqR21BYmtSbUwydnVYa3dvWkQ5d0NlMnJBY2UxcWFLXzdMVFhGZ2hVNGhqR3hOazV2UjRYaU5xYXJpdjM4cFhOekFlZXZROWltT2QxSko3VUxucnZlRUlaVTE4dlEwck1ULWtoV1Q0My0waDJrWUtFeGwwMEUxMy1OeXA1cGdUMEw4bnUyNEJ0bGpQQ0RHeS01OHg?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNWHY5QjNyTWhod0N6ZUJTN2tZZ3VGb2p5TTVjZy12eFpIenphTjlqQk1HNEdWcjNldktLcW5pZURTNFUxNjNJckhHMzlqdkg0RzkyWlFtVW1ZcjJ0SE9aamxYY3kzcUNmVnAtXzBsZ0dwNzFBeC1VTDRMaDFPenlCVmp6cDFleER3RmNfcUIyTFQ1T2xoRm5vamctZFNoVkNkREhsXzE5MHVqNFFoQ1hTYmZnY1diMGhZVl9hYjFDOHhkRUY5N1Aw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxOYXJieE52QXYzQjcySzhNb21lanlhb3RQSXJ4X1gxZnJxZnpwWFZJbzdlN041dXBDSk5lVHJMV0VIOURsc25Pb0RDa2VwbDNzWEk4NVc1QkNHbDMtYXN0UGtENmstUXpFeV83dmgyQ2dHeHBTeXE4SGh4MS0yWXlSQjVBYUp5T2Y4LUdJY2s5bkw4TnZITW1IMWJHYVFiRUNwem1FVE5wZTU?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNNDdsVDAtMzA3WmNYWlFLejkyUDhtcmpKWXV3VkZKMm1oUDZUdUJEWURDZG8xZ1dRb25GekNHQlJXYWlFcFp2ZDFJa1B2VmYwVHo1ZUt5SHpuVEFDa0MwNW1mY3NJLW5zNzdvRnJISEhyVnh4X3EzMmNsbTVNVl81dEd4N01jUHVjTl9IM0YtS1ktOFE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPMVY4ajVianRNbF9ERlduX19Lb3VpaWFLektfbk1XajhhNzR1djJPS0xXY2FvU2NDRG9UWTFLSlVnM2k1TGx4SzNHWEs5MkVwS1VQOUtaaXNncXFYcF9WV3VSdmpyMDh5Q3RyazNkUDlXU3owTVVzVGszVGo5ZEc4RUhBM2NJY3FBakI1SmQtNjNYZHVTbkE5T290dnNpdw?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNTnVsaFFWVzd2Z0tJdEJfZnk5SFZNcWRVN1ZOQnJtQzREOE9ONmdtd1Y2c3pSVUpHMl8yRVQ1bHhxdll1blNZenBGS3YtTDRidFVhNnZ3RTM4UWpEQkcwYTQ1MWVXczh5ZDI4R2x0RFdKM0VBR1lab0dzLUE1WlpGdzZKQjJRMDJUZ0ZvVg?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQamkzSmxZQ1ctaWdlcjFIb2NQbW9HVmFqQzN0cUFDeGVlcGhBTUVfUHIzLWhzcGtUTHFZOC15aExrREZ0TUxtaXpkek15MHlhMFNDeVZVWVZSS0lNdHhzcVo0dDFsVFBOTkFraGhUVEJBOVBYSVpkSGpCejA2TUtGRWJqMkw2Vmx5OHhCVy1pWXY?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOUDlJVW96Z05lSHJHWUs0QzdhMmkwM3huOFlHNGRra0NETWV5RGl2TFh5OTA1d2V6UER4aXctdURzcC1sR05CWE1NcS1IUW9fTmpobFBvVU9WZE5OaGhLZllQcmd3VmZDWk91N09hQXAzNHZkb01MVEo1cmsyc1pWbC1qRG1oMlJrdGFlV3JYX1I5Q1NjcmNIa2E4NDZFTHo2cklv?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPWDdlNzRkaVZsXzJkcTJSdmdzNVJlTFdKSVVBbTZnNnJnV3ZsSzNmUVhXMDdhRUFmVE5uSkJ3VHBvbWRTRENvaTNtMzFxOWx5d0h4YmlDODZyNmtiMDgyN0szWFIyNWhqVGIxN1pwM1FuOGFpVzdNLWhIZnE5UkxaM1h3MXA4c1pHd2gwaXdVaW5vdHM?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQanlBR1ZZbWFsTG1ncm9HZURKaVVVZnVzQ0ZYVVRWZ0tHNTBVM2NncVdUR250dklIMDVHX0pIRU14amJTWkp4TlBxc1JlNjFTVU1ScktTYU9PTFc3LUpCTFdXTlR4a3pnNmZ3REswRFJrcjh2Wm90YXo4MXNoVy00aHNmSTVCSXViX3B4TmptWm8zQTQzS1lTemNXVm1pc09YdnNPX3RxZGNwQkxOYWtxWGw0cDR4d3JNZ0psOHY5M2FQVXhEQUE?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE10bktoU1czR2ROUFBTNmFzYTFQSUczZTdVaHpkX0JTNUZndlFtTFUyai00R1dSWlgzQUlhVmhVS3hpbC01bkNJVUpVMGE3OFU0bjFhMTNRQU9DTjlEVUItS0x3OVcyYjMyRnBSeC1mN0N2OGdjUE5jU0tn?oc=5
- https://news.google.com/rss/articles/CBMia0FVX3lxTE9fckJOQktRUkRoVVc0a1ZLSUJYQVcyaS1ibFYxZ0xQa0dzUzF6NmRhdWMzWmY5bThLRl94eDZiYkhlZ0tJcTgtTzZSb2RHTC1rdE1UbE1GOVpaMXlpTGpXSEdRWXRXVDBfcFFv?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
