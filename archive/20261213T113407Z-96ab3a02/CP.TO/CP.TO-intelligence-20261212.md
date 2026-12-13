# CP.TO Intelligence Report

- ticker: **CP.TO**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/CP.TO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/CP.TO/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:37:12.609267+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 4, 'ai': 13, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **10** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/CP.TO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 0 exact duplicates; 22 HTTPS source links; largest publisher share 22.73%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 129.4700 |
| Return 1D (%) | 0.2245 |
| Return 1W (%) | -5.2266 |
| Return 1M (%) | -3.0913 |
| Return YTD (%) | 28.9507 |
| Return 1Y (%) | 26.1201 |
| Annualized volatility (%) | 22.1300 |
| Beta vs SPY | 0.3527 |
| Max drawdown (%) | -11.9692 |
| Sharpe (rf=0) | 1.1634 |
| Downside deviation (rf=0, %) | 14.8652 |
| Sortino (rf=0) | 1.7320 |
| Historical VaR 95% (1D, %) | 1.8884 |
| Historical ES 95% (1D, %) | 3.0271 |
| Correlation vs SPY | 0.2449 |
| Tracking error vs SPY (%) | 23.8410 |
| P/E (trailing) | 29.90 |
| P/B | 2.46 |
| EV/EBITDA | 16.46 |
| Revenue growth (%) | 15.20 |
| Forward P/E (estimate) | 21.92 |
| Gross margin (%) | 52.76 |
| Operating margin (%) | 39.78 |
| Return on equity (%) | 8.27 |
| Free cash flow yield (%) | 2.43 |
| MA50 | 128.8926 |
| Close vs MA50 (%) | 0.4480 |
| MA200 | 122.8084 |
| Close vs MA200 (%) | 5.4244 |
| RSI (14, Wilder) | 43.2856 |
| MACD (12,26) | 0.5357 |
| MACD signal (9) | 1.3746 |
| MACD histogram | -0.8389 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'CP.TO': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 129.4700 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2245 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.2266 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.0913 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 28.9507 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.1201 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.1300 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 14.8652 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.7320 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 1.8884 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.0271 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2449 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 23.8410 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3527 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -11.9692 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.1634 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.9151 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 52.7640 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 39.7760 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 8.2680 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.4312 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 29.9007 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.2856 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8389 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.4480 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.4244 -> Clearly above the moving-average trend level.

## TAILWINDS

### Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Summary: Canadian Pacific Kansas City Limited Stock 12‑Month Price Target Raised to $100.88, Implies 9% Upside
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8gFBVV95cUxQQk5jYjIySGtYVEZ1TXplRHNfSHllQXR6QzA4X1U5TXJLWHk2Yzl0Mng2R1JEZmdJVlRoRWpyVkNrbThvM3FQUEloRFBjQVMzclpqWWM0cm4tYmtxMnBBb0gzS011VmdrT3JjN0tNaXpzNExFX3NpOVUxUVFjTmF2ZjRRSnFVRFFnYWNJWFhUYWU3eDRQMXBZYU15VVRac1JfZ3VvWnY4cjV3bmdoQy1iV1F5Nk9Tc1VsZ0l2YTNTYzF5N19qbjVJbDlTMmZQMmpKWUFzNUowS1hXemxmbUt0dFREc0FtVmZxV1FCdnN2MWpUUQ?oc=5>

### How New Union Deals At Canadian Pacific Kansas City Stock Have Changed Its Investment Story
- Summary: New union agreements may improve investment outlook.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOVndHQ3RsTV94RjJPblhadFpSQnBqRUVmUjY1aTNFOE5fR3R6Z0VzV21odTlXNXVyQTJBNTNhbzROaEdLa1Bkb0JsX0taaERlLW1PdzdsSTR2ci14NnNaemluVlIwLUxBaVpRaG05MVpYQzFFWUpkWGRrMHlZbTNwUS12Z0U3ZGlucDB0UWlrOVU0VW1lYVN6UGRxZ0Y5V1NyTVE?oc=5>

## HEADWINDS

### Canadian Pacific Kansas City stock trades lower as seller pressure weighs and weak momentum persists
- Summary: Canadian Pacific Kansas City stock trades lower as seller pressure weighs and weak momentum persists
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQMm5yTDU5U2podG5WSFhCRXJUbjBYbEFOaFBjLWtNcXpjcDZ5VEtzRkVEZ1pkUnBiaEloT1kyZGNYTW11cjN2X3psOEVrbVVUU25oVDNwa0taMUFHY2JjOFlRZFpRM2dpV1E5d3VHVlNiYWxyYTluc1Z1dlQtN2dtZHg2Z09Ja3Z1RldDSnp3?oc=5>

### Canadian Pacific Kansas City stock forecast: Downward pressure likely to persist near key support
- Summary: Canadian Pacific Kansas City stock forecast: Downward pressure likely to persist near key support
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPQlNWenNpdW5USGd4enJ0c2tMdkZDN29QdFBTTUo3UTRVM2g1MGIzSFU1dVF4OERvYkdEUFR6NVVrblAyVTY3bGh2RjExemtaRzZPRy1malRUT20yenVsVW44UVRQb0wxMklQMjJ4U1JpWGhtMF8tM3lQZHFhdjRLTkktNWZDcXRPMGhpaUpCNA?oc=5>

### Canadian Pacific Kansas City stock trades flat while buyer support limits downside pressure
- Summary: Canadian Pacific Kansas City stock trades flat while buyer support limits downside pressure
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNVDJHZFdDaXZjd3ZlekVMR1h1UG4zdnJXMDRGU3UwNy0yb1pqQzh5X2Y2QlIta1dpUUtjOEpFLUFQbHlqcXZ2MUNHcng3Rjg4OWdlNlRSbUUyWUR5TDd6YjE4bE8ydV9NUTgwV0g5X2pKTS1VTDExM0U5cERELWdMd0NWOGZjODVJbEp5UHhIb3NoVXFB?oc=5>

### Jefferies Downgrades CPKC (CP:CA) to Hold, Cuts Target to C$142.50
- Summary: Jefferies downgrades CPKC to Hold, lowering target price, indicating negative outlook.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxOMzAxenFCRkFVNE50VVAtMWxqbG9NdVlnb2NYSXpPT3FyczNrQjJIa2dwWjRmd0dFMXpDZ1V1aWtoU2dud2JDNWd0eGVCQ1dKNDh4bG9pdGxEUlJBb1RnT2tRX3RQYjNNc244NHhTR2lnZHpDWlNoSUhORnpsc0dabl9WLTVvSmFBU19Cd0tTX0h5RzBGSGlKQjBudkRGTGlOWWtDNnFUUFNqZnkxS0NyOWZDaUUxWC00LUdwNWxmS3pWVThHbFF4LTIwRFF3amtEQzB0TXRQVG5qbEFlV1d3?oc=5>

### Jefferies downgrades Canadian Pacific Kansas City stock rating to Hold on valuation
- Summary: Jefferies lowered CP's rating to Hold, citing valuation concerns.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxPdlYyZTlwRmNvYVVGVTZCTGNHR0Q0bnpPNjN1OEFBQ1BZSDI3blFuLVQ1Y2ZLcGhpY1gwS3p2c3VzTW9MRF9tLTB4X1dBcmYwRnlSRGVCNjZaNUFELWx6X0YtUHlkVzliOFJtb1NNR1pSUjJabWNIZWU0R2pmVHpNUVRQQi1xVXVKOW1lZnl0blBqSXlNMDhRdUNQS1NiNElaUEFOSlI1d1FjcFFNQXhBaFBTMXBNMm9fcjhfeTkyZHZuT1hMVm5YWFhYM25QQTBwREpKTkYxRFJxWDQ?oc=5>

### Jefferies cuts CSX, Canadian Pacific Kansas City to Hold, upgrades Landstar
- Summary: Jefferies cut CP's rating to Hold, while upgrading competitor Landstar.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxNVFZtNGtnbjVEYXkyN0FiVzdPX1pQZVdVRjFlRnNOZUgxdS14RGxROTBjOGlSMEdyN2RkMzk5U010R2gwNHFraW50eFIwT05XTmVadU9UVkNaQXVuQl94ZXEwYXRPTC1xUlZ3R0RWSUxPMWlrTTJER1NxRk1fdkU0WmwzV25jeUFNcHk2cUV4VTFsNkhuUnNLV0RyY3ZjSWVRSk5sT3k2VGtXTk9vV1Y5eXhRakFFV1g2V0FzX2U1eE5ETFN3dnY0djhB?oc=5>

### What Do Canadian Pacific Kansas City's (TSX:CP) 25 New Union Deals Mean?
- Summary: CP announced 25 new union agreements, impacting workforce dynamics.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPaXl4YmVwbzUtTUtDb09PUXhKcUpUUC1WcTJKbHktUDUzVDkxQ3lMbTA1SW5pUlY4VmhQeWMxUzRzLXFsTGg1cXZ3Y3NEZHVxZFVXakVQZDRSOUtBSGFCdXI3YTdMS0VNT05QM09SbnFUbnhJQlY4bjllVHdfTmpkeUxnR3FKSUxtdXNBZGV3MDNXT2NKLWhBZThDWUhfMlE?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Stock Forecast & Analyst Predictions
- Summary: Analysts provide CP stock forecasts and predictions.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5>

## CATALYSTS

### Canadian Pacific Kansas City (CP) Stock Forecast and Price Target 2026 $CP
- Summary: Analyst forecast sets 2026 price target, reflecting expectations for CP's future performance.
- Date: 2026-12-08 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiYEFVX3lxTE0xbk84NjVMX1ZDWENSeDZoYzVYb0xkRHh1bHppV2l6STBLMFNkeTlHR1gwdUY3NUIwcFFsVUxhZUtZbnZkLWRiWnBSb0RkNjNycTRMTGprN0NfdnRGOW1jSA?oc=5>

### Canadian Pacific Kansas City stock outlook: Sellers remain in control below resistance
- Summary: Analysts note sellers dominate CP.TO shares, keeping price below resistance levels.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNdWVZXzBjQ00zOVc2LW5QQy1xcWhEakJNenpIMURGUm5nYVlQa3hiaVlkbGpGd01XTEd0UVk0OERlUk5maXZWOGlTM0s5c0pHUmNxVTRWNXIyR1R4ckV3bWJoRGF6cVhnNm8wOHRQS1Bjbnh2M1BxOVZFM3h2S1ZhQl9BM2p2d2E3UEE?oc=5>

### Backlog and Capital Spending Put Canadian Pacific Kansas City Limited in Focus (TSX:CP)
- Summary: Highlights strong backlog and capital spending, indicating potential growth opportunities for CP.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPNlZVNk9FVXEyVktlQmZmdVBiSDlTNVdkUm4zaHdLYXJlX2hXQzQzUkFVV3NZQmI3dC1oTWVmcXhTQUVKUHQwTVhjMFprcTBHRXgyUndxdmtVY0k3SXBhU2dCNEJveFlYVjJMX0laQkt0bjQ4Z1JqR0luT0hOMUJIdFhVRThDbWJJSUdKSGxBaDdpR2NCZDV4R0N0bzlMamRheURRYzdabk4yNG1xWmhqVlZYTHdMMGJQMHlEZg?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Advances Labour Relations Across Its Network
- Summary: Improved labor relations across network.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQNU83bFdOUTQ5emN2RVVqdFpkbFlvNjF3SVE2RS1FeDBIUmM4VFFwYXB2R3NqbEJTT3JfcTBaQ0FoT3NVQUdUamswZG5YVkw5RUtxV01EV0FIMGdrelVFWjBzcGkxMjljX3dWOExjWlh4a01IZ0MyT05Kc21DZVBJV2NPV2J0dURSbDQ1RnVSQUlKZjFZbTV4dHlrdHFaVHBkVUFCNkNvNUhzWWRxRDJ5WGRKT1lQRVUtbFlsQVNGd0M?oc=5>

### Canadian Pacific Kansas City (TSX:CP) Advances Labour Relations Discussions
- Summary: CP moves forward in labour negotiations, potentially improving workforce stability.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxQYWRlU1dYbnBOd0dCbVV6bHRLM0F3QWxzRlBHdGsyTVdUOFpyVUN5Qm9IMC1qNTV3MUYwTGlORnhoc3cyUW5WR1A4Y1h4QXc4cjBNbENyZ1cyWk1ZZFU1NkdrYnZlVG1MVHpwT01fLVVNM2FUcGRGcDVoU3J4S1VtZzBvWHk1aXhzSXdSVzdOc0xJQllQZWZoZWNFd1VFQmpReFRiLTlfQ1ZIMFdjaWFHNjI4Wk1TVk0?oc=5>

### Canadian Pacific price target lowered to C$147 from C$150 at JPMorgan
- Summary: JPMorgan reduced its price target for CP.TO to C$147, indicating a more cautious outlook.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxOSW5kR2d3TU11aXliLVV0eHp4cFBMcmswRjh2T3RrOEVoNVd0SmlEZFZRYW1KNUFFNkJzU3ZpX0tycnJmamtwUVhFQXhoQmdsYW92SDBEbEgtVThkQy0zM2pGZmtrUnZvUU5uYWZ2SjlxM2E4TVctMmotbFBCTTNKaEdZSGRXdTBYZngtZkg0WTNVNzR2LURRMU9SNDY0YUtUek5QSkh3X25rcUM2QXMxRjBWZXlZR1ZG?oc=5>

### Canadian Pacific price target raised to C$150 from C$135 at Morgan Stanley
- Summary: Morgan Stanley increased its price target for CP.TO to C$150, reflecting a more optimistic view.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxQX3dMenE0UE9TRUUwQUFrZHpJYno0cVRwRk94RkJCM1RwSUpUOHNhd3Nya2RkT3JmcWp1WHh4dU5kbDIwWUlhc2tnVXJZZkwtQnNOeks5U0pCa3lzNmRsV2JnTXFRcmJNTWdDY21uRENkWnpkRFpxZGs1OWtPX2ZhRTRIeEFxd05ENkpfUE5CU3BVU2RUS1EzMjhDZFJibDh0bzBhQ0JYa2dYWFMzZ2kwdDFTVl8wbHdRQ1Z3cEt5Zw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **CP.TO** | **29.90** | **2.46** | **16.46** | **15.20** | **112,687,906,816.00 CAD** | **26.12** |
| CNR.TO | 22.12 | 4.80 | 13.66 | 14.60 | 105,193,373,696.00 CAD | 32.95 |
| UNP | 22.36 | 7.73 | 14.93 | 15.30 | 170,312,171,520.00 USD | 23.80 |
| NSC | 26.87 | 4.30 | 15.12 | 13.60 | 72,005,369,856.00 USD | 10.86 |

Peers fetched as_of: 2026-12-12; CP.TO reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-29
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: https://www.sec.gov/Archives/edgar/data/16875/000001687526000033/cp-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi8gFBVV95cUxQQk5jYjIySGtYVEZ1TXplRHNfSHllQXR6QzA4X1U5TXJLWHk2Yzl0Mng2R1JEZmdJVlRoRWpyVkNrbThvM3FQUEloRFBjQVMzclpqWWM0cm4tYmtxMnBBb0gzS011VmdrT3JjN0tNaXpzNExFX3NpOVUxUVFjTmF2ZjRRSnFVRFFnYWNJWFhUYWU3eDRQMXBZYU15VVRac1JfZ3VvWnY4cjV3bmdoQy1iV1F5Nk9Tc1VsZ0l2YTNTYzF5N19qbjVJbDlTMmZQMmpKWUFzNUowS1hXemxmbUt0dFREc0FtVmZxV1FCdnN2MWpUUQ?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOVndHQ3RsTV94RjJPblhadFpSQnBqRUVmUjY1aTNFOE5fR3R6Z0VzV21odTlXNXVyQTJBNTNhbzROaEdLa1Bkb0JsX0taaERlLW1PdzdsSTR2ci14NnNaemluVlIwLUxBaVpRaG05MVpYQzFFWUpkWGRrMHlZbTNwUS12Z0U3ZGlucDB0UWlrOVU0VW1lYVN6UGRxZ0Y5V1NyTVE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQMm5yTDU5U2podG5WSFhCRXJUbjBYbEFOaFBjLWtNcXpjcDZ5VEtzRkVEZ1pkUnBiaEloT1kyZGNYTW11cjN2X3psOEVrbVVUU25oVDNwa0taMUFHY2JjOFlRZFpRM2dpV1E5d3VHVlNiYWxyYTluc1Z1dlQtN2dtZHg2Z09Ja3Z1RldDSnp3?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPQlNWenNpdW5USGd4enJ0c2tMdkZDN29QdFBTTUo3UTRVM2g1MGIzSFU1dVF4OERvYkdEUFR6NVVrblAyVTY3bGh2RjExemtaRzZPRy1malRUT20yenVsVW44UVRQb0wxMklQMjJ4U1JpWGhtMF8tM3lQZHFhdjRLTkktNWZDcXRPMGhpaUpCNA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNVDJHZFdDaXZjd3ZlekVMR1h1UG4zdnJXMDRGU3UwNy0yb1pqQzh5X2Y2QlIta1dpUUtjOEpFLUFQbHlqcXZ2MUNHcng3Rjg4OWdlNlRSbUUyWUR5TDd6YjE4bE8ydV9NUTgwV0g5X2pKTS1VTDExM0U5cERELWdMd0NWOGZjODVJbEp5UHhIb3NoVXFB?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxOMzAxenFCRkFVNE50VVAtMWxqbG9NdVlnb2NYSXpPT3FyczNrQjJIa2dwWjRmd0dFMXpDZ1V1aWtoU2dud2JDNWd0eGVCQ1dKNDh4bG9pdGxEUlJBb1RnT2tRX3RQYjNNc244NHhTR2lnZHpDWlNoSUhORnpsc0dabl9WLTVvSmFBU19Cd0tTX0h5RzBGSGlKQjBudkRGTGlOWWtDNnFUUFNqZnkxS0NyOWZDaUUxWC00LUdwNWxmS3pWVThHbFF4LTIwRFF3amtEQzB0TXRQVG5qbEFlV1d3?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxPdlYyZTlwRmNvYVVGVTZCTGNHR0Q0bnpPNjN1OEFBQ1BZSDI3blFuLVQ1Y2ZLcGhpY1gwS3p2c3VzTW9MRF9tLTB4X1dBcmYwRnlSRGVCNjZaNUFELWx6X0YtUHlkVzliOFJtb1NNR1pSUjJabWNIZWU0R2pmVHpNUVRQQi1xVXVKOW1lZnl0blBqSXlNMDhRdUNQS1NiNElaUEFOSlI1d1FjcFFNQXhBaFBTMXBNMm9fcjhfeTkyZHZuT1hMVm5YWFhYM25QQTBwREpKTkYxRFJxWDQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxNVFZtNGtnbjVEYXkyN0FiVzdPX1pQZVdVRjFlRnNOZUgxdS14RGxROTBjOGlSMEdyN2RkMzk5U010R2gwNHFraW50eFIwT05XTmVadU9UVkNaQXVuQl94ZXEwYXRPTC1xUlZ3R0RWSUxPMWlrTTJER1NxRk1fdkU0WmwzV25jeUFNcHk2cUV4VTFsNkhuUnNLV0RyY3ZjSWVRSk5sT3k2VGtXTk9vV1Y5eXhRakFFV1g2V0FzX2U1eE5ETFN3dnY0djhB?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPaXl4YmVwbzUtTUtDb09PUXhKcUpUUC1WcTJKbHktUDUzVDkxQ3lMbTA1SW5pUlY4VmhQeWMxUzRzLXFsTGg1cXZ3Y3NEZHVxZFVXakVQZDRSOUtBSGFCdXI3YTdMS0VNT05QM09SbnFUbnhJQlY4bjllVHdfTmpkeUxnR3FKSUxtdXNBZGV3MDNXT2NKLWhBZThDWUhfMlE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNNXBsU3BYZzNKem5sOHY2WGNkUnRlb2RvX0ZNQWNGamZQQ0JEcVZSYTJPa3R3QkQ0SmFNV2JmUkFaQllRMzFvRDUyckVzQzFJaXlKNGpnQmxZak1pcHVuN2swcEl4NzlPSk9iU21YMXdEaENEUmM3dFoxam9UVm11eWNiUjNpcDFqd19Zd3NmNGt2MG9hMUpGTzRaeTc?oc=5
- https://news.google.com/rss/articles/CBMiYEFVX3lxTE0xbk84NjVMX1ZDWENSeDZoYzVYb0xkRHh1bHppV2l6STBLMFNkeTlHR1gwdUY3NUIwcFFsVUxhZUtZbnZkLWRiWnBSb0RkNjNycTRMTGprN0NfdnRGOW1jSA?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNdWVZXzBjQ00zOVc2LW5QQy1xcWhEakJNenpIMURGUm5nYVlQa3hiaVlkbGpGd01XTEd0UVk0OERlUk5maXZWOGlTM0s5c0pHUmNxVTRWNXIyR1R4ckV3bWJoRGF6cVhnNm8wOHRQS1Bjbnh2M1BxOVZFM3h2S1ZhQl9BM2p2d2E3UEE?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPNlZVNk9FVXEyVktlQmZmdVBiSDlTNVdkUm4zaHdLYXJlX2hXQzQzUkFVV3NZQmI3dC1oTWVmcXhTQUVKUHQwTVhjMFprcTBHRXgyUndxdmtVY0k3SXBhU2dCNEJveFlYVjJMX0laQkt0bjQ4Z1JqR0luT0hOMUJIdFhVRThDbWJJSUdKSGxBaDdpR2NCZDV4R0N0bzlMamRheURRYzdabk4yNG1xWmhqVlZYTHdMMGJQMHlEZg?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQNU83bFdOUTQ5emN2RVVqdFpkbFlvNjF3SVE2RS1FeDBIUmM4VFFwYXB2R3NqbEJTT3JfcTBaQ0FoT3NVQUdUamswZG5YVkw5RUtxV01EV0FIMGdrelVFWjBzcGkxMjljX3dWOExjWlh4a01IZ0MyT05Kc21DZVBJV2NPV2J0dURSbDQ1RnVSQUlKZjFZbTV4dHlrdHFaVHBkVUFCNkNvNUhzWWRxRDJ5WGRKT1lQRVUtbFlsQVNGd0M?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxQYWRlU1dYbnBOd0dCbVV6bHRLM0F3QWxzRlBHdGsyTVdUOFpyVUN5Qm9IMC1qNTV3MUYwTGlORnhoc3cyUW5WR1A4Y1h4QXc4cjBNbENyZ1cyWk1ZZFU1NkdrYnZlVG1MVHpwT01fLVVNM2FUcGRGcDVoU3J4S1VtZzBvWHk1aXhzSXdSVzdOc0xJQllQZWZoZWNFd1VFQmpReFRiLTlfQ1ZIMFdjaWFHNjI4Wk1TVk0?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxOSW5kR2d3TU11aXliLVV0eHp4cFBMcmswRjh2T3RrOEVoNVd0SmlEZFZRYW1KNUFFNkJzU3ZpX0tycnJmamtwUVhFQXhoQmdsYW92SDBEbEgtVThkQy0zM2pGZmtrUnZvUU5uYWZ2SjlxM2E4TVctMmotbFBCTTNKaEdZSGRXdTBYZngtZkg0WTNVNzR2LURRMU9SNDY0YUtUek5QSkh3X25rcUM2QXMxRjBWZXlZR1ZG?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxQX3dMenE0UE9TRUUwQUFrZHpJYno0cVRwRk94RkJCM1RwSUpUOHNhd3Nya2RkT3JmcWp1WHh4dU5kbDIwWUlhc2tnVXJZZkwtQnNOeks5U0pCa3lzNmRsV2JnTXFRcmJNTWdDY21uRENkWnpkRFpxZGs1OWtPX2ZhRTRIeEFxd05ENkpfUE5CU3BVU2RUS1EzMjhDZFJibDh0bzBhQ0JYa2dYWFMzZ2kwdDFTVl8wbHdRQ1Z3cEt5Zw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
