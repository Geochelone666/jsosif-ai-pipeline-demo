# NFLX Intelligence Report

- ticker: **NFLX**
- Report as_of: **2026-12-14**
- Market data as_of: **2026-12-14**
- Quant sources: https://finance.yahoo.com/quote/NFLX/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NFLX/key-statistics/
- AI analysis snapshot as_of: **2026-12-14**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-15T18:32:10.575412+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 5, 'ai': 12, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261214T122013Z-e17bea85/NFLX** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 12 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 31.82%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 59.4100 |
| Return 1D (%) | -4.0071 |
| Return 1W (%) | 0.7291 |
| Return 1M (%) | -4.4087 |
| Return YTD (%) | -36.6361 |
| Return 1Y (%) | -37.5880 |
| Annualized volatility (%) | 35.6251 |
| Beta vs SPY | 0.3769 |
| Max drawdown (%) | -47.3699 |
| Sharpe (rf=0) | -1.1136 |
| Downside deviation (rf=0, %) | 25.6318 |
| Sortino (rf=0) | -1.5478 |
| Historical VaR 95% (1D, %) | 3.2553 |
| Historical ES 95% (1D, %) | 4.9209 |
| Correlation vs SPY | 0.1633 |
| Tracking error vs SPY (%) | 36.4387 |
| P/E (trailing) | 16.86 |
| P/B | 8.18 |
| EV/EBITDA | 15.87 |
| Revenue growth (%) | 11.80 |
| Forward P/E (estimate) | 15.53 |
| Gross margin (%) | 50.69 |
| Operating margin (%) | 31.30 |
| Return on equity (%) | 53.46 |
| Free cash flow yield (%) | 10.63 |
| MA50 | 63.6450 |
| Close vs MA50 (%) | -6.6541 |
| MA200 | 78.3942 |
| Close vs MA200 (%) | -24.2164 |
| RSI (14, Wilder) | 43.9599 |
| MACD (12,26) | -0.9809 |
| MACD signal (9) | -1.3623 |
| MACD histogram | 0.3814 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NFLX': 302, 'SPY': 302}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 59.4100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.0071 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.7291 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.4087 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -36.6361 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -37.5880 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.6251 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 25.6318 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.5478 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2553 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.9209 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.1633 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.4387 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.3769 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -47.3699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -1.1136 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 15.5277 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 50.6850 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 31.2960 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 53.4630 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 10.6334 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 16.8627 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.9599 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.3814 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.6541 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -24.2164 -> Clearly below the moving-average trend level.

## TAILWINDS

### NFLX Stock Jumps 4%: Netflix Reportedly Wins Streaming Rights For FIFA World Cup For Two Years, Outbidding Fox, Amazon
- Summary: NFLX Stock Jumps 4%: Netflix Reportedly Wins Streaming Rights For FIFA World Cup For Two Years, Outbidding Fox, Amazon
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQNUFZZEpPMzJlVW9zaTBnZUl0dzN6b3BxTzFuS1MwazhNZjlyX3dOQkpUY050NldDS0RaZEhyWXhOSHo2YzBOX09hbEdkVHlDdVlwbzJGZVd4cHlKVFBvMnUtM3hCS1h2TGk1eE9yeGl5dmJBbllNZXpzX2hDZ1l4Q2dqZHBtMzJBN2U4d1NCN1dYNGV2ek1nQk53?oc=5>

### Stock Market Today, Dec. 11: Netflix Rises After Winning World Cup Streaming Rights
- Summary: Netflix shares rose after announcing World Cup streaming rights, reflecting investor optimism.
- Date: 2026-12-11 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2AFBVV95cUxOVzlaNDhfWk1VdjcwODhkLWcyRVhUTVBGcjhGck93UllEcGhGUVctZkkzai0wQWI0Q2hiUmlPMTJmY05sN09oNnBPOTU3bUV2RkFydmxhSkFleXByeGJ1bVpRM01JdURvUGp4aFhUN3M1VlN4R0JBU1pyd3FXUGpwLXJkcWFOcl94VjJNS0lBdTJnNWFRQjZCT1Bud2dnX2thTTluYU53VXlaY0RWcHJOUVBNeGgweDRlcHV4c2JRdThKV3FyTkxvY0w4YWJ5dzB1OElGeFJ5cEM?oc=5>

### Is Netflix Stock a Buy After Reportedly Landing the Next 2 Men's World Cups?
- Summary: Landing rights for two World Cups could boost content appeal and subscriber growth.
- Date: 2026-12-12 | Impact: medium | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNdThSenFleUJQZi1xNXItTDFqX24tYTllc2N1TVdzdkFXWk9RTnktUFNHRVhJaVM2ZWd2RkN1c3UzLVAxdkdVXzVLdjhfeWNEMHlUWnhERTRUNXFaMkh2XzFGT1IwNXpKRzF4dnl5NVJwZkRKM2NRUVhFV0pWd0xZS3dsZWQzSE9IT0sweGRVU28wRjhURmhUUHB5Yk1HLWVtdjJB?oc=5>

## HEADWINDS

### Netflix Stock Downgraded As Viewer Engagement Wanes
- Summary: Netflix Stock Downgraded As Viewer Engagement Wanes
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOWmpHM01SZEs0bzZpQ3BWUGVCR3p4bkxiQmxjRFpPbV9NSVZJdzlQdmo3SkZBTmo3dnotazJWMDZzUG5UXzBRR3dPZzFKUF9DVVIwWVRJMDJhbG5LOTg0cWV1UnlLQXlsNnE1eS1rY3RRNklpbUhjSllFd0JaYmdZRmx1OWtvbjdwX01EaGRqdlNQbGRYYXc?oc=5>

### Netflix: Too Much Pessimism Reflected In Multiple (NASDAQ:NFLX)
- Summary: Analyst commentary highlighting negative market sentiment toward Netflix.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNd1M4NGxZRm9va1N6OE0zV2czMm4zRHU1ak5MRjRLRkJ0RXkwQlVpbHBYcHpwcVJha0JGbHBPOXBVVTluN1RpNndqdnZOVE1NRW5kTmRWTklPOXJkV3g4ZDBPUjVwV2QzaG1XaWhUNTM4X09WU3lKOUtOX0tJb3g2bGR6eVZEemtqOXFFSUdhNUVLOXM?oc=5>

### Stock Market Today, Dec. 14: Netflix Falls on Analyst Price Target Cut and Heavy Sports Rights Spending
- Summary: Analyst cuts and high sports spending pressured Netflix shares.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi8wFBVV95cUxPdE03Z0hHa1FHOUtJb0EyRXh3RTVNaHRqUGl1dEFCZVc1OFg1V0tUOTJPeWRWUFNJTTkxclQxTS1IbWhDOVZzQ2RtcF9GUm5uWWN2Y0NUTk96NkJmZmp6VU1kUnpfLWI1RGhkLTY5enJ0R1RpbXFTV3VNMmF3Yl9xQ0pObnV1cTRQUmhzNVl1Y2pJNTROLV8xV2hIUmFGejJmUVRRV1VJcC0yYzhqOTROU3gxYW93MV9hWk9QTzBVUUo5SEozbkoyNXFTdU5OQ1lzdzRiMkpfUVZBczI4amNvVkQyd1FFVElCa2hkd1RPNzJCVlE?oc=5>

### Netflix Stock’s Correction Deepens as Piper Sandler Turns Neutral
- Summary: Piper Sandler’s neutral stance deepened share correction.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPdEhiYWNlVUxsZVI2MGdKT2ZacXN0QjMxa0R0a3NOOHRjTjdaMHE0YXdxXzM5MkxjYWxOOUZzMkRNUVVfWFZXTGVBTVVvR1ROZjAyYmktMG5FZ2lLQVNPYVo0cTRRYXIxYWREa0NrdlgxVTVZdUxYWEFJZV91cTdvRVFYSmNKUXFsclBZVkdFaHRQODFIZFNTZ1NKS1E0V3BZM0liblF4b3F3N2pS?oc=5>

### Why Netflix (NFLX) Stock Is Down Today
- Summary: Shares fell due to market concerns and weaker-than-expected earnings guidance.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxQeVBMcy1pVUVmTnhienlSd1FYX0czLVFhUVhNNV92d3VsVG10U3NCZnRpMERGc0dTcW11X2F5TEhQXzJMdU5TUENSbFlQSXlQeHRSTzd4a2JwVWJNRUY3a1piTUljVEc0UDk1dWlpX3BwRmNBOHUwTzZEN3RfQzRNdg?oc=5>

### Why Netflix Stock Got Rocked Today
- Summary: Stock dropped amid investor worries over subscriber growth and competitive pressure.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOZXNzcHdKdVVVRDk3eUF0Y2pxQ0RwNHhQSkNxOWFZaFFXVUNnTjRyeGhXX2tIaDJXaTlxbUlKN0MzLVlaa0xQT2tkQWstWU83OG0tREJPOGxURm1VRGtmQWkydlUtX2gwVGFrdmRIdVd0ems1TDIyVmd2TVdDUF80N3ZWMDZ2RkFEcUNTX0tGUFVNR0ZJcENvaQ?oc=5>

## CATALYSTS

### Netflix (NFLX) Stock Sees Modest Fair Value Cut As Analysts Debate Engagement And Ad Growth
- Summary: Netflix (NFLX) Stock Sees Modest Fair Value Cut As Analysts Debate Engagement And Ad Growth
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNSHR3REMzdExaaDVWcTBrY3BJSGhPN1RwbmtqcmJqdTA0cjhGZ3NjZ2tnYVcwZFU5MTh2Z2E0M2RKd1hBX1UzZndGQ2hMVDRrTkJiMnVzcmhKSTJncVRZbDBVRE1WZFFmYllmRTF0MkRGNFdZdGVNUm45S0ROX2JSRXd3SE9GZzBURTdWSW5OeVZwS3hFd3NmbWE0dw?oc=5>

### Netflix (NFLX) Lands $3.5 Billion U.S. World Cup Rights Deal
- Summary: Netflix (NFLX) Lands $3.5 Billion U.S. World Cup Rights Deal
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOdVREYUEyRmNjUlFlX09hcWdLdU1BekVGRGhFVDR2MHlCUVIwb0RxMF8xcXQwMVRKeUFRSGhqcmpjNUZvWmZmT29vTmlCVHN3dVZoUTZfeUZ1MFBRX1hfNk04NTVGdmNCYWlvV0I5TTBITlF4ZVN1MjNfR0ZMWl9TZWQ2Y3dvMUhqZFFaalFRMnRGMGdG?oc=5>

### NFLX Stock Eyes Worst Day In Over A Month On Jefferies Price Target Cut: Analyst Sees Trouble For Internet Companies
- Summary: NFLX Stock Eyes Worst Day In Over A Month On Jefferies Price Target Cut: Analyst Sees Trouble For Internet Companies
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxOTU9uWmg0VFNRdEZuVlhheDZFOG5JSWVBSFVaVEl1X0V3MHFEblJnZktINzZkdmctSVlMUTJuNmRybGNSVEtUWFp0OTlkcHUtbmdIaExLc2hvZ3dERjFOdnJoSEtfYXdraWRaZ0ZzNTZGQXdfU2tjZWZRWllRWVR0cXJMRnpwRUdUUUl5YXJlRDVCVmM5?oc=5>

### Netflix: Wall Street Is Counting Views - I'm Counting Cash (NASDAQ:NFLX)
- Summary: Commentary on revenue vs cash focus.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOWnQ3UDBCWDNJcWJpaTl4cFFzX3k2RFZMZkRJNmV6eHRGMkVIYW4xTGo0TTBPOC1jamFxV0U2cFlyb3BFWkxwbUI2ZTFYdVVsbHU3REdzNUdNT0hNQUFXLXlPZ05JSjVHdUNPNlVVTnVwcVc4N1NwcldoOERva1U4MDFaUXZtcTctbi1oSEV2bGhicmQ5YnozQTd3WQ?oc=5>

### Piper Sandler downgrades Netflix to Neutral, cuts PT to $70 (NFLX:NASDAQ)
- Summary: Analyst downgrade cuts price target to $70, signaling weaker outlook.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOWW84WkN1MTNTbEFkbENDQ19UZUhwN3U3RjRMMUEzT3U2dlhCX292Vmw2am0wcHk0WGJOMUljTHUwX1FPY2JsUzJHSmVvWUF4RlVYektrWmc1ckNDQTBRTXhZbVhwS0tFbmhscGtmN2lsTXNhdHVYRDQtRGVUaWlXRGp5aVhRY21OSE53elZzb3hRWjgtWmxfV2F4dw?oc=5>

### Bill Ackman Recently Bought Netflix (NFLX) Stock. Should You?
- Summary: Investor Bill Ackman purchased Netflix shares, potentially influencing market perception.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQaUNnUkFnVjFNaUxwclVlM0pvN244bExfcEdSUmh4MVZvNnc4Z2FFYzhoYloxaTNMZmI0UXBPREU3bFdsY2I5Z2c3WjlXUjZBcFpLblNKMjdTTEtYcEFKT2d4MjE2clJ0ZEpXTFJ1NGVpUnZGLVRZTTN2Nlhzc2hUdXkzMUszUjA1RkVSRUJKdVd3bWs?oc=5>

### Netflix (NFLX) Gets a Buy from Morgan Stanley
- Summary: Morgan Stanley recommends buying Netflix shares, boosting investor confidence.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNdTFkM2Zlalo5QmdJZVZScE9zdzVvOTJoOG1ieFJndWFDc0QyY2F2dGhSRVVab1hydnZUU3ZHX3FlR2ZpTVVQYkJadmdPaHRMQVMwTDdLRzVaWkhTV0hNZjFpbkxudXdfYnlldEg2Mm11ODBzR2FueXFzN0VVeWNvaVdqRDdvZWV5MllhWUhQMEhZbVY1SlNZTW9SOGdlb1NUNGNUOG9KcTBTZVNldmwzaXZoRmNOWV9VeFJ3UEdOVHpyVExYVV9j?oc=5>

### Netflix Reportedly Paid $3.5 Billion for the World Cup. Can It Turn The Stock Around?
- Summary: Netflix's $3.5B World Cup rights acquisition could expand content library, but costs may pressure earnings.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPYW1oR0hhMmVqUDlSenhySHRTYklZaTlqLUNSejk1OU9zS0VOTUg4dWsyTFFCZ09xSGp3YjZic1RpWVphM1BiVDFRZS1OWHYzRGx2cHcyVlVtRk5NWm1jUlNXTnZwQ1BiTng5VUVVaWl3WHFYVHRzWGVzaktPUnlYdGJYVzR3UFRuUWRKVjFYLTBCNkVGejhrbVlIOUttOFQ0SUNlVWRZRHNzT2dOUEdPRXU5MTQ3Y1FMQUxTNmphNUdIZUhG?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NFLX** | **16.86** | **8.18** | **15.87** | **11.80** | **239,583,592,448.00 USD** | **-37.59** |
| DIS | 23.27 | 2.04 | 12.15 | 15.50 | 223,803,129,856.00 USD | 20.18 |
| WBD | N/A | 2.36 | 13.79 | -11.20 | 77,595,885,568.00 USD | N/A |
| CMCSA | 8.17 | 0.99 | 5.15 | -6.10 | 91,722,489,856.00 USD | 7.79 |

Peers fetched as_of: 2026-12-14; NFLX reuses existing data (market data as_of: 2026-12-14); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-20
- Next expected earnings: 2027-01-21 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-14

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 12,874,176,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 3,663,927,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1065280/000106528026000291/nflx-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimgFBVV95cUxQNUFZZEpPMzJlVW9zaTBnZUl0dzN6b3BxTzFuS1MwazhNZjlyX3dOQkpUY050NldDS0RaZEhyWXhOSHo2YzBOX09hbEdkVHlDdVlwbzJGZVd4cHlKVFBvMnUtM3hCS1h2TGk1eE9yeGl5dmJBbllNZXpzX2hDZ1l4Q2dqZHBtMzJBN2U4d1NCN1dYNGV2ek1nQk53?oc=5
- https://news.google.com/rss/articles/CBMinwJBVV95cUxNa251RDRUZ2ZlWXE0ZjhZSGhWXzE1Q3VUT3RIVTlFNTlwcGx6WW9LX3VIbGNpczlvZUw4TzlIXzEzdVctNE9OVmNqZXcydEJTSzhNRjBuRXVtWm9JT2xhVGNaRVA3MXJQQk40aXphYlpoQ2VaaHQ2WGxJSXJTX3lQUG5mS0NEd2ZqRmQwVVpfR0ZkZTVpalZVTEJ1WE85T1JGQW5RQmNuRmVpWVVfSXlPMnFZdGVEb3JwTVpZQlFJQlRNM2FkdURHaHRmakFaVkxZV2J3ejdqNVFkeDJrc3BCbnBGQURVajdTU2Q4d3J1Vm5IbGNpVjRwZDRZZGtwZkgybkg2SWNYMHRZQUtocF8yZUV4amhudnU1a0haREhZbw?oc=5
- https://news.google.com/rss/articles/CBMi2AFBVV95cUxOVzlaNDhfWk1VdjcwODhkLWcyRVhUTVBGcjhGck93UllEcGhGUVctZkkzai0wQWI0Q2hiUmlPMTJmY05sN09oNnBPOTU3bUV2RkFydmxhSkFleXByeGJ1bVpRM01JdURvUGp4aFhUN3M1VlN4R0JBU1pyd3FXUGpwLXJkcWFOcl94VjJNS0lBdTJnNWFRQjZCT1Bud2dnX2thTTluYU53VXlaY0RWcHJOUVBNeGgweDRlcHV4c2JRdThKV3FyTkxvY0w4YWJ5dzB1OElGeFJ5cEM?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNdThSenFleUJQZi1xNXItTDFqX24tYTllc2N1TVdzdkFXWk9RTnktUFNHRVhJaVM2ZWd2RkN1c3UzLVAxdkdVXzVLdjhfeWNEMHlUWnhERTRUNXFaMkh2XzFGT1IwNXpKRzF4dnl5NVJwZkRKM2NRUVhFV0pWd0xZS3dsZWQzSE9IT0sweGRVU28wRjhURmhUUHB5Yk1HLWVtdjJB?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOWmpHM01SZEs0bzZpQ3BWUGVCR3p4bkxiQmxjRFpPbV9NSVZJdzlQdmo3SkZBTmo3dnotazJWMDZzUG5UXzBRR3dPZzFKUF9DVVIwWVRJMDJhbG5LOTg0cWV1UnlLQXlsNnE1eS1rY3RRNklpbUhjSllFd0JaYmdZRmx1OWtvbjdwX01EaGRqdlNQbGRYYXc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNd1M4NGxZRm9va1N6OE0zV2czMm4zRHU1ak5MRjRLRkJ0RXkwQlVpbHBYcHpwcVJha0JGbHBPOXBVVTluN1RpNndqdnZOVE1NRW5kTmRWTklPOXJkV3g4ZDBPUjVwV2QzaG1XaWhUNTM4X09WU3lKOUtOX0tJb3g2bGR6eVZEemtqOXFFSUdhNUVLOXM?oc=5
- https://news.google.com/rss/articles/CBMi8wFBVV95cUxPdE03Z0hHa1FHOUtJb0EyRXh3RTVNaHRqUGl1dEFCZVc1OFg1V0tUOTJPeWRWUFNJTTkxclQxTS1IbWhDOVZzQ2RtcF9GUm5uWWN2Y0NUTk96NkJmZmp6VU1kUnpfLWI1RGhkLTY5enJ0R1RpbXFTV3VNMmF3Yl9xQ0pObnV1cTRQUmhzNVl1Y2pJNTROLV8xV2hIUmFGejJmUVRRV1VJcC0yYzhqOTROU3gxYW93MV9hWk9QTzBVUUo5SEozbkoyNXFTdU5OQ1lzdzRiMkpfUVZBczI4amNvVkQyd1FFVElCa2hkd1RPNzJCVlE?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPdEhiYWNlVUxsZVI2MGdKT2ZacXN0QjMxa0R0a3NOOHRjTjdaMHE0YXdxXzM5MkxjYWxOOUZzMkRNUVVfWFZXTGVBTVVvR1ROZjAyYmktMG5FZ2lLQVNPYVo0cTRRYXIxYWREa0NrdlgxVTVZdUxYWEFJZV91cTdvRVFYSmNKUXFsclBZVkdFaHRQODFIZFNTZ1NKS1E0V3BZM0liblF4b3F3N2pS?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxQeVBMcy1pVUVmTnhienlSd1FYX0czLVFhUVhNNV92d3VsVG10U3NCZnRpMERGc0dTcW11X2F5TEhQXzJMdU5TUENSbFlQSXlQeHRSTzd4a2JwVWJNRUY3a1piTUljVEc0UDk1dWlpX3BwRmNBOHUwTzZEN3RfQzRNdg?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOZXNzcHdKdVVVRDk3eUF0Y2pxQ0RwNHhQSkNxOWFZaFFXVUNnTjRyeGhXX2tIaDJXaTlxbUlKN0MzLVlaa0xQT2tkQWstWU83OG0tREJPOGxURm1VRGtmQWkydlUtX2gwVGFrdmRIdVd0ems1TDIyVmd2TVdDUF80N3ZWMDZ2RkFEcUNTX0tGUFVNR0ZJcENvaQ?oc=5
- https://news.google.com/rss/articles/CBMigwFBVV95cUxPSXdaem1XM3lNUVF1azJYSkQteGlsd24zNnRlMjBQWHNxVjdETXBJbTFHeDdpZm1NdlpHNXhVZjRwWmhjWjhiX21XdzBHWGpVZWp6TzdoZnpJcV9Sa0lNcWZqcjJKMWxPSXFYckpVUGlSdWtFZmJQOGtlQnRCVHVZTDExZw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNSHR3REMzdExaaDVWcTBrY3BJSGhPN1RwbmtqcmJqdTA0cjhGZ3NjZ2tnYVcwZFU5MTh2Z2E0M2RKd1hBX1UzZndGQ2hMVDRrTkJiMnVzcmhKSTJncVRZbDBVRE1WZFFmYllmRTF0MkRGNFdZdGVNUm45S0ROX2JSRXd3SE9GZzBURTdWSW5OeVZwS3hFd3NmbWE0dw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOdVREYUEyRmNjUlFlX09hcWdLdU1BekVGRGhFVDR2MHlCUVIwb0RxMF8xcXQwMVRKeUFRSGhqcmpjNUZvWmZmT29vTmlCVHN3dVZoUTZfeUZ1MFBRX1hfNk04NTVGdmNCYWlvV0I5TTBITlF4ZVN1MjNfR0ZMWl9TZWQ2Y3dvMUhqZFFaalFRMnRGMGdG?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOTU9uWmg0VFNRdEZuVlhheDZFOG5JSWVBSFVaVEl1X0V3MHFEblJnZktINzZkdmctSVlMUTJuNmRybGNSVEtUWFp0OTlkcHUtbmdIaExLc2hvZ3dERjFOdnJoSEtfYXdraWRaZ0ZzNTZGQXdfU2tjZWZRWllRWVR0cXJMRnpwRUdUUUl5YXJlRDVCVmM5?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOWnQ3UDBCWDNJcWJpaTl4cFFzX3k2RFZMZkRJNmV6eHRGMkVIYW4xTGo0TTBPOC1jamFxV0U2cFlyb3BFWkxwbUI2ZTFYdVVsbHU3REdzNUdNT0hNQUFXLXlPZ05JSjVHdUNPNlVVTnVwcVc4N1NwcldoOERva1U4MDFaUXZtcTctbi1oSEV2bGhicmQ5YnozQTd3WQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOWW84WkN1MTNTbEFkbENDQ19UZUhwN3U3RjRMMUEzT3U2dlhCX292Vmw2am0wcHk0WGJOMUljTHUwX1FPY2JsUzJHSmVvWUF4RlVYektrWmc1ckNDQTBRTXhZbVhwS0tFbmhscGtmN2lsTXNhdHVYRDQtRGVUaWlXRGp5aVhRY21OSE53elZzb3hRWjgtWmxfV2F4dw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQaUNnUkFnVjFNaUxwclVlM0pvN244bExfcEdSUmh4MVZvNnc4Z2FFYzhoYloxaTNMZmI0UXBPREU3bFdsY2I5Z2c3WjlXUjZBcFpLblNKMjdTTEtYcEFKT2d4MjE2clJ0ZEpXTFJ1NGVpUnZGLVRZTTN2Nlhzc2hUdXkzMUszUjA1RkVSRUJKdVd3bWs?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNc3gtb0ZCcTgwblNHaVFQSEVFVVowV2VzbXhKdnRodHlPTFd0ZDhyWUNTbW0yb3ZoVmxCSG1ZczNIbTFqbWF2MTdQWko2SWgweEY1cS02NEx5LU4yaFcwSFJTY2dmYTZEendTSHdJX1l6cWtGNThhSXRlZ2EtZlVJYkozc1hqXzh5dGlld1d3MXJJaTNOSEJYbXFkeWtNMjNGMlE?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNdTFkM2Zlalo5QmdJZVZScE9zdzVvOTJoOG1ieFJndWFDc0QyY2F2dGhSRVVab1hydnZUU3ZHX3FlR2ZpTVVQYkJadmdPaHRMQVMwTDdLRzVaWkhTV0hNZjFpbkxudXdfYnlldEg2Mm11ODBzR2FueXFzN0VVeWNvaVdqRDdvZWV5MllhWUhQMEhZbVY1SlNZTW9SOGdlb1NUNGNUOG9KcTBTZVNldmwzaXZoRmNOWV9VeFJ3UEdOVHpyVExYVV9j?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPYW1oR0hhMmVqUDlSenhySHRTYklZaTlqLUNSejk1OU9zS0VOTUg4dWsyTFFCZ09xSGp3YjZic1RpWVphM1BiVDFRZS1OWHYzRGx2cHcyVlVtRk5NWm1jUlNXTnZwQ1BiTng5VUVVaWl3WHFYVHRzWGVzaktPUnlYdGJYVzR3UFRuUWRKVjFYLTBCNkVGejhrbVlIOUttOFQ0SUNlVWRZRHNzT2dOUEdPRXU5MTQ3Y1FMQUxTNmphNUdIZUhG?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
