# BRK-B Intelligence Report

- ticker: **BRK-B**
- Report as_of: **2026-12-05**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/BRK-B/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/BRK-B/key-statistics/
- AI analysis snapshot as_of: **2026-12-05**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-06T05:51:12.272627+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 0, 'ai': 16, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261205T055441Z-f4bf76bd/BRK-B** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'directional_claim_without_event_type': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 15 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 36.0%; oldest publication 2026-12-02

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 581.9500 |
| Return 1D (%) | 1.3038 |
| Return 1W (%) | 0.1997 |
| Return 1M (%) | 0.4939 |
| Return YTD (%) | 15.7764 |
| Return 1Y (%) | 15.6429 |
| Annualized volatility (%) | 15.1835 |
| Beta vs SPY | 0.0624 |
| Max drawdown (%) | -8.4021 |
| Sharpe (rf=0) | 1.0370 |
| Downside deviation (rf=0, %) | 10.2342 |
| Sortino (rf=0) | 1.5384 |
| Historical VaR 95% (1D, %) | 1.4206 |
| Historical ES 95% (1D, %) | 2.0519 |
| Correlation vs SPY | 0.0620 |
| Tracking error vs SPY (%) | 20.7341 |
| P/E (trailing) | 16.29 |
| P/B | 0.00 |
| EV/EBITDA | -2.04 |
| Revenue growth (%) | 11.20 |
| Forward P/E (estimate) | 25.51 |
| Gross margin (%) | 26.60 |
| Operating margin (%) | 26.60 |
| Return on equity (%) | 10.57 |
| Free cash flow yield (%) | 4.24 |
| MA50 | 548.8954 |
| Close vs MA50 (%) | 6.0220 |
| MA200 | 506.0011 |
| Close vs MA200 (%) | 15.0096 |
| RSI (14, Wilder) | 62.1879 |
| MACD (12,26) | 6.8894 |
| MACD signal (9) | 9.1118 |
| MACD histogram | -2.2224 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'BRK-B': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 581.9500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.3038 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.1997 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.4939 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 15.7764 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 15.6429 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 15.1835 -> Low annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 10.2342 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5384 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.4206 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 2.0519 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.0620 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 20.7341 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.0624 -> Low market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -8.4021 -> Shallow peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0370 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 25.5055 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 26.6020 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 10.5740 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.2442 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.2874 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.1879 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.2224 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 6.0220 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.0096 -> Clearly above the moving-average trend level.

## TAILWINDS

### Lennar: Berkshire Hathaway Sees Opportunity in This Undervalued Stock. So Do We
- Summary: Berkshire identifies Lennar as undervalued, indicating potential investment opportunity.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOR1Z2bDM4U2puSnFGMVdjQ1ZkX0tsR0Rqa1FiUWhTLWlFYVhuYk1TZjRRTTRYY01HUTVuN3lLOTFhd1ltSmZnM2hpUkVUOFlqNXVuR1ZZcEE4OTIzdi00eXFKVGtYemRMNmRwQVI1aVRTRFU1d3F6OHJqdmM4aUpGVW5BNGpBb0JJT2tCZlo4a1pERUlhY3EyQTVhWUsxOVFDWnFPOA?oc=5>

### Berkshire’s Stock After Buffett
- Summary: Berkshire Hathaway shares surged following Buffett's retirement announcement, reflecting investor confidence.
- Date: 2026-12-05 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxOZUxMcG9xU29aQ1BfRnc3T3hZdEZsT2h1R2VfdHNwdVZPQkNvUGhVc1A0MW5zZF9EM2VRQ2EyNHAwNW1objg1VURXdmRzNFoyU2tpM2ZuOUR4dEVnREQxdFEwOGxCRmE0MVg2bGRwQktBUmhPb2hZbjNJTGtmN3h4eWEwODJaQQ?oc=5>

### Cramer gives his take on Berkshire's 5 biggest stocks — and the conglomerate's own shares
- Summary: Cramer analyzes Berkshire's top five holdings and its own shares, offering insights into portfolio strategy.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxNaWs3Mm15NVYwR3NnNEhZZS1iZXZfSXFTQmk5MDFJREhzR0VuanZ4dnZmOW9VcWFBeGdDRVB5UTdYZ2RnOVpSWDFVd2JQTl80WWZ6clltWWJMZ0J5NkZlNk8wU1lCeGZ3Z0hhcGZ5Z2RwTk9uclVBbmJHcUVtbW9oa0thbS13OUXSAYwBQVVfeXFMTnFWemh2UGRZS1RaMzRWaFRpRFFvTEZwQVpuYndWU3ltWXVQMkNOcU5kT19fRjNGRXhoNzNyWXJUcnpFNVBQOXBhRTVhTjRtU2c0LURmRkRTT0VXWGludVVIV3JwSlQyQWR3ZzlhTUh4Wmtsa2hobl9USHI2UzZhZ25xN1NJbDV4aTN4ZXM?oc=5>

## HEADWINDS

### What happens to Berkshire’s ‘enormous’ cash pile after Warren Buffett’s death? Perhaps something he long avoided.
- Summary: Buffett’s death raises questions about future cash management, potentially weakening cash position.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxQVkRJWm9YSlloTlhiNmZZQ0J1WEZHM1dkM1lXczZxRnFUZzI1SW00WGZLU0gwbGplWGRqblgxZUZkRjdzdVhqS1FOM3RxVTd0SVhGRG9pTnBMLWxMa202SVczYU12ZWtROWFXcWwzUWhQTHY3c3lqX2VWMm55R2IxOFFEUjNEby1WaERNNnNiUEJwUXZXYWVvT3ozaGF4Rjg4QkwxVy1mZHJHeTdDSGR5SnFTN2VpLVdwYWk5V3pJU01yUjE5WVZ2S2NxdzJLWVJsaWNXUU91VjZabmI4QVZvbHMwbmI?oc=5>

### Buffett Dies at 96. CFRA on Berkshire: “This Is Greg on His Own”
- Summary: Warren Buffett passes away at 96; CFRA comments on leadership transition.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNRU1wc1ppOF80cUhHLWdxZnFfNmZrLUI5Mlg1RG9KSVV3ZEd3dVBDY1lGQnpmYktsRHMzTUlxTUI1QmNqcGVjQzZpY1AxRkZ6X2NGbU1lQnhXdG1wUk52N2o5RXpnLWhjUEd1eWRYbDFuYlNOOFJnT2djWXV2T2ctc2xGLXhfRWhkUzN0NVVRcw?oc=5>

## CATALYSTS

### Dividends Incoming? How Greg Abel Could Break From Warren Buffett’s Berkshire Playbook
- Summary: Potential dividend announcement by Greg Abel, indicating a shift from Buffett’s traditional approach.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxNUFc0QlBvVEFrTEE1SlEtTmNrLUhjdGRsZ0IwYm9VQThpM3RGaXBndlQ5UXp1ZEsyVUpXbXByTUVMTlM4SFM3TXNwdU5tY3hWRmRLd1o4ZzBOU29CSTlwYWNLRjVaMEw5M2tzcHdnZWoxQ1NNYVlTbXdqcEZQY1dTR29mQUZ5c2puQjRVSUhJdEF2UkJtZUpUR3puWGZneWtJQld1MWJYMm01RmNaaW0wVmU1a3hvb2dTbDJDemdEME9yUGJSRUp4bkVjaDFvRVNtdTNB?oc=5>

### Is Berkshire Hathaway Stock a Buy, Sell, or Hold After Rising 15% in 2026 While the Nasdaq Fell Into a Correction?
- Summary: Analyst debate on Berkshire’s 15% rise amid Nasdaq correction, weighing buy, sell, or hold recommendations for investors.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNUEFRVXNaQ1E1V0FLUTczbHN0MzBFRnZGSDg0N1Z2amZqcUxJT2p5ZG9kdm9WV1ZWS2xEQ1FtYVg5SzFrc1hqNWFtdzdhVTVTdkVzQ3R6bmZzNEp2bmxlTnJZcG83ZlBJNjZCQWlCamxiNTBSZGRZbjFPdXRxRENjNENNZkEyUnZMUC0xNkdkZ1d4WDhmdEpIVHNFRFJnTkk?oc=5>

### Warren Buffett Said He Didn't Understand Tech. Here's How Apple Became Berkshire Hathaway's Biggest Winner of All Time.
- Summary: Apple's performance turned Berkshire's biggest winner, highlighting Buffett's investment success despite earlier tech skepticism.
- Date: 2026-12-05 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxQNklISEhoaWM1TVEtd3NTM2VxTXNnMVFiVXVWVG11ZnN3akM0U0hFN21paDJkMlV3eVhlTXlxUThxdWdWNjVjMnItQXZVekVBRUNPQmRxZEdOb3I2Y3N6MzZRNzNNZUVjQ2lmZEJoNjg4eWVwWTN3dThiLV9yZWl1T3BqWkxvQWdrT3dBVnBmMUVwQmNGczIyZ1dkakxzRzRIazNn?oc=5>

### Warren Buffett Never Let Activists Tell Berkshire Hathaway What to Do. Now Greg Abel and the Board Are Br
- Summary: Greg Abel joins Berkshire Hathaway board, signaling leadership change.
- Date: 2026-12-04 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgJBVV95cUxNQ0VsZ3o3cVI3T2ZfOFA1cnJ6U01CYVpHbUVOblB2aW5OaER1U0JIZVR6dHhfeG9yU0tSWFNUcmJWaUp0MHh6REpKclNZR3IwUjhNVVZGUzhLSjBnc052WWdFSHhBc2hJdGV3c2pZREk2YjFhNzByZVdRbVFtc25ZMDRRaXRJNm5naUk5LUdXZHdYUXFEX0FUZG9lYjFOYS1xX0RnMWVfWGcxWHdlUjVwMHF3dXpFVDI0a1diYjdEUHVvbUVnUE1YYmZxcjluQTZxVkE1YWRPMzhTbWdaZTM1TFZMM0RVSnV0blUzM3g3Z05NdUNremdUSEs2elNhaFRsZkt4N2h6WGtfUkJoZTJTXzJDV0xfTDRkYnUxc1FmZHlGdlAyYXpYSS1aWmlVYzh2Q3c?oc=5>

### Why Warren Buffett thought Berkshire Hathaway’s stock would rise when he died
- Summary: Analyst predicts stock rise post-Buffett death.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOVFZabnotTkxrY3hYRVluVTdWZDdQN1ptUGU1cWxXVEVTTC1uUnYtRjJBRFVJaTRqTEsxZ2RMdm9jOHRtMkplTHpFRXFIalRoYXNVSEk4WEhHTUVHSC1wX1VPeXVGdWtLbWRCbkplWXUxa3dzeDV4ZF9vMmd1MzdvYnlXa0lHZTdvNElTRW1sU2FpV24zdlhDNDY3WjdDN0pfZWRkNUJ0QjJBTGxQdlM1ZlgwQ19fUXhaY2NjRFMtXzRJTXNYcWYyVTNTN1Z5MUFp?oc=5>

### In 1967, Berkshire Paid A 10 Cents a Share Dividend. Buffett Later Called It “A Bad Dream” and Refused To Ever Do It Again. 59 Years Later, His 38.4% Voting Bloc Is Being Given Away and an Analyst Sees an Opening for Berkshire To Start Paying Dividends
- Summary: Analyst sees potential for Berkshire to resume dividends after historic 1967 payout, amid voting bloc changes.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxONTBjLWNPS0VmU0J5bmExM2NQM2M4TjFBWUhGXy0wQlBMWjctZWQydUtHd1VoRHcyM01jMFdwMkVkV2V6d2lpZkIyejlBVTZsX2x5V282TnJSNGQ5S1g1TlhUWDNOTGk1SWlqcGxmMUwwZE4wQVZQVDBXZWpKazY1VjlnUXFXM2NqY09lOEV4RjNOajFpa0dKSw?oc=5>

## RISKS

### Exclusive | Buffett Kept Activists at Bay. Now Berkshire’s Board Is Bracing for New Threats.
- Summary: Board preparing for potential activist threats.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQb2ZpbTNUemxWd1NMUFo5OU5QNDFkMHQ4eHp5Y2IxanZrVlRSaEFZc2pFeVBvS1pwUWdYNGM4TllNdHA4MzZEc0FzV3l1N29Kb3RvbmhsS1VzbjNqTE9ZeWhJTEwzRHBndkRSYzVFMVBFX3psNHB0bVZDVWJlbkFjVWVhYll2R2JBNW9ZaHA5TEY?oc=5>

### Will Buffett’s $157 Billion Gift Weigh On Berkshire Stock?
- Summary: Speculation that Buffett’s gift could negatively affect Berkshire’s stock price.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNLVEtN2JBRGVObklLYXQ3Vnh5V0RQRGZfMW95UzljN0FXRnBqUUNYQ0ZHMlhuNHl5RVkzS2VpMjVNS2ZKRmlHemxwMGRUMURBVWhybjl4SDRrUWRZa3ZucTlVc0FSMUhEQmdKWjl1Q0dzRlVKY21WbnlSc0JiRExkcE0xZnh4c3hmN1VhVm1NaDFGWFZfVWpEM2gyX0FBM01WUkhXbjVtVWgxMGhudVo4NVhIRXhDcHgxWHc?oc=5>

### On the Day He Died, Warren Buffett Still Had About $156 Billion of His Fortune in Berkshire Hathaway Stock
- Summary: Buffett’s death raises concerns about succession and wealth distribution.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPWE5WR1pnSkpoVmVreVl1QWFUV1ZpbXhLVDNsSjljTTVSeXhWVHRvRm9GZE1HQmlaN2RycHRfSGxRZGtWNU1Ld2FEUm5LdkI4c1pkMXhJLUY2ZG5kbVpQOFk5NG9zUlItOGxSQ25Pc0dmd0laNGFLV1VWbW1ObmVWaWc5b2ZTeEJWbTlZa3dhUW5oWFJ2Z1M4SVd3?oc=5>

### Warren Buffett Dead at 96: Will the Berkshire Hathaway Premium Now Fade?
- Summary: Premium erosion could affect stock valuation.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPcURnR3pjUWYwUEhxYThEbjRLdFhTcWVqdnljS0p0N05zcm9DWi1hVFBsZVZ5aUUtQU1TSDkwb1BXTTVKeVRMX3M5akp0blNSZHdncWFlMDVxZE5zdXdObk1aSXdYZ3hvbEVnVU94NFBRZU1WX0hWaU5nMU5ETGdpeHNUSUtiUkJ3Q2N6Q0hYSndmZzNEaDVUeExlMnEwQQ?oc=5>

### Warren Buffett Passes Just 74 Days After Stepping Down From Berkshire
- Summary: Death of key leader may impact company stability.
- Date: 2026-12-02 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPMldNbmU4aWZPLVIzd0JjdGVTcGdVcEl1R2lZdG5lMkF3SWk1enYtaUVyLUUxdEVMQXI0anZ2U1ZyZmNHQWVJTjhvVWZEMGRGYUN0WW54cURBTHRMLTdDb05yNmpPb2tBbk1ic3lUTURycTd0RGdRRkZHemxzbmtZWWY2TzE1N3RKN0d2YXlzWjFNV1RyaXF6Zm13?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **BRK-B** | **16.29** | **0.00** | **-2.04** | **11.20** | **1,236,364,034,048.00 USD** | **15.64** |
| MKL | 13.63 | 1.27 | 7.82 | -11.20 | 23,417,153,536.00 USD | -6.29 |
| FFH.TO | 10.22 | 1.46 | 8.92 | 1.90 | 57,443,037,184.00 CAD | 17.14 |
| L | 15.10 | 1.21 | 8.58 | 1.90 | 22,076,928,000.00 USD | 4.72 |

Peers fetched as_of: 2026-12-05; BRK-B reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-07
- Next expected earnings: 2027-03-01 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-05

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-09
- Revenue (latest available single quarter): 105,647,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 22,112,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1067983/000119312526452412/brka-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxOR1Z2bDM4U2puSnFGMVdjQ1ZkX0tsR0Rqa1FiUWhTLWlFYVhuYk1TZjRRTTRYY01HUTVuN3lLOTFhd1ltSmZnM2hpUkVUOFlqNXVuR1ZZcEE4OTIzdi00eXFKVGtYemRMNmRwQVI1aVRTRFU1d3F6OHJqdmM4aUpGVW5BNGpBb0JJT2tCZlo4a1pERUlhY3EyQTVhWUsxOVFDWnFPOA?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxOZUxMcG9xU29aQ1BfRnc3T3hZdEZsT2h1R2VfdHNwdVZPQkNvUGhVc1A0MW5zZF9EM2VRQ2EyNHAwNW1objg1VURXdmRzNFoyU2tpM2ZuOUR4dEVnREQxdFEwOGxCRmE0MVg2bGRwQktBUmhPb2hZbjNJTGtmN3h4eWEwODJaQQ?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxNaWs3Mm15NVYwR3NnNEhZZS1iZXZfSXFTQmk5MDFJREhzR0VuanZ4dnZmOW9VcWFBeGdDRVB5UTdYZ2RnOVpSWDFVd2JQTl80WWZ6clltWWJMZ0J5NkZlNk8wU1lCeGZ3Z0hhcGZ5Z2RwTk9uclVBbmJHcUVtbW9oa0thbS13OUXSAYwBQVVfeXFMTnFWemh2UGRZS1RaMzRWaFRpRFFvTEZwQVpuYndWU3ltWXVQMkNOcU5kT19fRjNGRXhoNzNyWXJUcnpFNVBQOXBhRTVhTjRtU2c0LURmRkRTT0VXWGludVVIV3JwSlQyQWR3ZzlhTUh4Wmtsa2hobl9USHI2UzZhZ25xN1NJbDV4aTN4ZXM?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxQVkRJWm9YSlloTlhiNmZZQ0J1WEZHM1dkM1lXczZxRnFUZzI1SW00WGZLU0gwbGplWGRqblgxZUZkRjdzdVhqS1FOM3RxVTd0SVhGRG9pTnBMLWxMa202SVczYU12ZWtROWFXcWwzUWhQTHY3c3lqX2VWMm55R2IxOFFEUjNEby1WaERNNnNiUEJwUXZXYWVvT3ozaGF4Rjg4QkwxVy1mZHJHeTdDSGR5SnFTN2VpLVdwYWk5V3pJU01yUjE5WVZ2S2NxdzJLWVJsaWNXUU91VjZabmI4QVZvbHMwbmI?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNRU1wc1ppOF80cUhHLWdxZnFfNmZrLUI5Mlg1RG9KSVV3ZEd3dVBDY1lGQnpmYktsRHMzTUlxTUI1QmNqcGVjQzZpY1AxRkZ6X2NGbU1lQnhXdG1wUk52N2o5RXpnLWhjUEd1eWRYbDFuYlNOOFJnT2djWXV2T2ctc2xGLXhfRWhkUzN0NVVRcw?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxNUFc0QlBvVEFrTEE1SlEtTmNrLUhjdGRsZ0IwYm9VQThpM3RGaXBndlQ5UXp1ZEsyVUpXbXByTUVMTlM4SFM3TXNwdU5tY3hWRmRLd1o4ZzBOU29CSTlwYWNLRjVaMEw5M2tzcHdnZWoxQ1NNYVlTbXdqcEZQY1dTR29mQUZ5c2puQjRVSUhJdEF2UkJtZUpUR3puWGZneWtJQld1MWJYMm01RmNaaW0wVmU1a3hvb2dTbDJDemdEME9yUGJSRUp4bkVjaDFvRVNtdTNB?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNUEFRVXNaQ1E1V0FLUTczbHN0MzBFRnZGSDg0N1Z2amZqcUxJT2p5ZG9kdm9WV1ZWS2xEQ1FtYVg5SzFrc1hqNWFtdzdhVTVTdkVzQ3R6bmZzNEp2bmxlTnJZcG83ZlBJNjZCQWlCamxiNTBSZGRZbjFPdXRxRENjNENNZkEyUnZMUC0xNkdkZ1d4WDhmdEpIVHNFRFJnTkk?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxQNklISEhoaWM1TVEtd3NTM2VxTXNnMVFiVXVWVG11ZnN3akM0U0hFN21paDJkMlV3eVhlTXlxUThxdWdWNjVjMnItQXZVekVBRUNPQmRxZEdOb3I2Y3N6MzZRNzNNZUVjQ2lmZEJoNjg4eWVwWTN3dThiLV9yZWl1T3BqWkxvQWdrT3dBVnBmMUVwQmNGczIyZ1dkakxzRzRIazNn?oc=5
- https://news.google.com/rss/articles/CBMisgJBVV95cUxNQ0VsZ3o3cVI3T2ZfOFA1cnJ6U01CYVpHbUVOblB2aW5OaER1U0JIZVR6dHhfeG9yU0tSWFNUcmJWaUp0MHh6REpKclNZR3IwUjhNVVZGUzhLSjBnc052WWdFSHhBc2hJdGV3c2pZREk2YjFhNzByZVdRbVFtc25ZMDRRaXRJNm5naUk5LUdXZHdYUXFEX0FUZG9lYjFOYS1xX0RnMWVfWGcxWHdlUjVwMHF3dXpFVDI0a1diYjdEUHVvbUVnUE1YYmZxcjluQTZxVkE1YWRPMzhTbWdaZTM1TFZMM0RVSnV0blUzM3g3Z05NdUNremdUSEs2elNhaFRsZkt4N2h6WGtfUkJoZTJTXzJDV0xfTDRkYnUxc1FmZHlGdlAyYXpYSS1aWmlVYzh2Q3c?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOVFZabnotTkxrY3hYRVluVTdWZDdQN1ptUGU1cWxXVEVTTC1uUnYtRjJBRFVJaTRqTEsxZ2RMdm9jOHRtMkplTHpFRXFIalRoYXNVSEk4WEhHTUVHSC1wX1VPeXVGdWtLbWRCbkplWXUxa3dzeDV4ZF9vMmd1MzdvYnlXa0lHZTdvNElTRW1sU2FpV24zdlhDNDY3WjdDN0pfZWRkNUJ0QjJBTGxQdlM1ZlgwQ19fUXhaY2NjRFMtXzRJTXNYcWYyVTNTN1Z5MUFp?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxONTBjLWNPS0VmU0J5bmExM2NQM2M4TjFBWUhGXy0wQlBMWjctZWQydUtHd1VoRHcyM01jMFdwMkVkV2V6d2lpZkIyejlBVTZsX2x5V282TnJSNGQ5S1g1TlhUWDNOTGk1SWlqcGxmMUwwZE4wQVZQVDBXZWpKazY1VjlnUXFXM2NqY09lOEV4RjNOajFpa0dKSw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQb2ZpbTNUemxWd1NMUFo5OU5QNDFkMHQ4eHp5Y2IxanZrVlRSaEFZc2pFeVBvS1pwUWdYNGM4TllNdHA4MzZEc0FzV3l1N29Kb3RvbmhsS1VzbjNqTE9ZeWhJTEwzRHBndkRSYzVFMVBFX3psNHB0bVZDVWJlbkFjVWVhYll2R2JBNW9ZaHA5TEY?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNLVEtN2JBRGVObklLYXQ3Vnh5V0RQRGZfMW95UzljN0FXRnBqUUNYQ0ZHMlhuNHl5RVkzS2VpMjVNS2ZKRmlHemxwMGRUMURBVWhybjl4SDRrUWRZa3ZucTlVc0FSMUhEQmdKWjl1Q0dzRlVKY21WbnlSc0JiRExkcE0xZnh4c3hmN1VhVm1NaDFGWFZfVWpEM2gyX0FBM01WUkhXbjVtVWgxMGhudVo4NVhIRXhDcHgxWHc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPWE5WR1pnSkpoVmVreVl1QWFUV1ZpbXhLVDNsSjljTTVSeXhWVHRvRm9GZE1HQmlaN2RycHRfSGxRZGtWNU1Ld2FEUm5LdkI4c1pkMXhJLUY2ZG5kbVpQOFk5NG9zUlItOGxSQ25Pc0dmd0laNGFLV1VWbW1ObmVWaWc5b2ZTeEJWbTlZa3dhUW5oWFJ2Z1M4SVd3?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPcURnR3pjUWYwUEhxYThEbjRLdFhTcWVqdnljS0p0N05zcm9DWi1hVFBsZVZ5aUUtQU1TSDkwb1BXTTVKeVRMX3M5akp0blNSZHdncWFlMDVxZE5zdXdObk1aSXdYZ3hvbEVnVU94NFBRZU1WX0hWaU5nMU5ETGdpeHNUSUtiUkJ3Q2N6Q0hYSndmZzNEaDVUeExlMnEwQQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPMldNbmU4aWZPLVIzd0JjdGVTcGdVcEl1R2lZdG5lMkF3SWk1enYtaUVyLUUxdEVMQXI0anZ2U1ZyZmNHQWVJTjhvVWZEMGRGYUN0WW54cURBTHRMLTdDb05yNmpPb2tBbk1ic3lUTURycTd0RGdRRkZHemxzbmtZWWY2TzE1N3RKN0d2YXlzWjFNV1RyaXF6Zm13?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
