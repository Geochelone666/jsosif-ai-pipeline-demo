# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-19**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-19**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-20T03:47:44.908451+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 5, 'ai': 12, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261219T034735Z-e959ac0c/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 11 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 31.82%; oldest publication 2026-12-15

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 512.8400 |
| Return 1D (%) | 1.1160 |
| Return 1W (%) | 22.0234 |
| Return 1M (%) | -3.2633 |
| Return YTD (%) | 139.4658 |
| Return 1Y (%) | 155.0682 |
| Annualized volatility (%) | 78.2501 |
| Beta vs SPY | 3.2715 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.5938 |
| Downside deviation (rf=0, %) | 51.0852 |
| Sortino (rf=0) | 2.4413 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6625 |
| Tracking error vs SPY (%) | 68.7830 |
| P/E (trailing) | 109.58 |
| P/B | 12.30 |
| EV/EBITDA | 74.89 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 29.07 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.87 |
| MA50 | 494.0322 |
| Close vs MA50 (%) | 3.8070 |
| MA200 | 452.3473 |
| Close vs MA200 (%) | 13.3731 |
| RSI (14, Wilder) | 57.6404 |
| MACD (12,26) | -6.8972 |
| MACD signal (9) | -18.1078 |
| MACD histogram | 11.2106 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 512.8400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.1160 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 22.0234 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -3.2633 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 139.4658 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 155.0682 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.2501 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.0852 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.4413 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6625 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.7830 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2715 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5938 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 29.0715 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.8668 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 109.5812 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.6404 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 11.2106 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.8070 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 13.3731 -> Clearly above the moving-average trend level.

## TAILWINDS

### AMD Stock Pulls Back After 22% Two-Day Surge: What's Going On?
- Summary: AMD Stock Pulls Back After 22% Two-Day Surge: What's Going On?
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPQnFkX2VkdEUtTkxKRXZ5c28wTTZtYnpMZ0dvNlJIdzJDWXk0ZWlqSHdGdE1uZHBVOEl6NWVmeHNFVmlFU2plSEo2Q3c5UloydlV6bmlWY0N3dTdaTHJfTkJiekxlWlJOQ1RZR3dNOGlwdHRUWm5nOU1QUTVhVHktaU9iRlhBQ2dxLUIwVHNsVkhSMFlCM3lPQV9OZi13bUNyUnhmN2hzcnNYcEZiajR6eUNGbnJlSk5xcERN?oc=5>

### AMD Stock Jumped 22% Right After Lisa Su’s Planned Sale
- Summary: AMD Stock Jumped 22% Right After Lisa Su’s Planned Sale
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNdGVJcVF0YV9KTUt2eUFoQWQxNE0yZ0p3TmM5ek91RVZrdVdVVW8xTGN4MzV0LXRfUmxlbXVTd1NQcS1kUi1ObHpMUWNKSklUWmtFYkFTSVlMenRTaldpSm9SMm5vcF9taFc3dm00bFd4bVJGNFNJUlc4UGpCWU8xU2w0VllyUXA0ekpfWDA3ak5vTDZ2TTV6LVo4NEFMdw?oc=5>

### AMD Stock Rallies Nearly 10% amid a New Strategic Partnership with Deloitte
- Summary: AMD Stock Rallies Nearly 10% amid a New Strategic Partnership with Deloitte
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPVC0xVWcyZGl0SFlJY2ZIQjhXX1k0S1dfa3hiVzg0YmY1RmE2bmVEcFNvd0djb1hlZEZTUlBFUmtEOEsyN2lRWl9yeWJmMW9xZllOM2R0bFhBRHVtZTN0QzFWUzZ4WGZGOG4wc1F4d1FoOUxNNEQwNlhHUzk2bHJOQkdORm1ySG9uQkl5ak03REtNUTZZNnR4V1dpVVRRaW93V0VfdG1Zdw?oc=5>

### AMD Stock $513: Week Ahead After a 23% Three-Day Rally
- Summary: AMD Stock $513: Week Ahead After a 23% Three-Day Rally
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxNVlc3amJiS0pZbG9PcnBpMWRscmhwSWNKcVlOekdqT0VudHpGMnpUTFlxTzBjWm1PWkRlZFJLckRueDRzUXJpeHpDdElQemh5eTlqdHZGR2Q2VF9ydHR0ZnJrV19DeTNTdEEyT3ZpSkcyZHRCdWVvNlF1WVJVTXljaGp6a3dOQ2t0enZYa3U1SUhDZ0FlN3BWMXhNRTlWbjFyOGFKMm1qYWt2eloyYVNZ?oc=5>

### AMD Stock Is Gaining Thursday: What's Going On?
- Summary: AMD Stock Is Gaining Thursday: What's Going On?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQQV93RzdLZEE5T0V0Z0JveDdTSVJ3U3Z1bkdmZlNNcW1sWm9kRkZhcWx5NlozUWVaV1pjamtKdUwxczYxMzdNa3A0aDBfcUV0WTM2WDcwZG1hQnUzUHRxMkxDcTBnWTZKMkN0eVk2cURDZTJ1amhfWGVlNXFFLVROTGJva3FUWnlEemZyWXFTSnVHMUNET0dBSENobWdhUQ?oc=5>

### Advanced Micro Devices (AMD): Why BofA Kept Its Buy After a Cut
- Summary: BofA maintained a buy rating on AMD after a downgrade, citing strong fundamentals and growth prospects.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOdGhoaXFFOEZ5QjlBdWpNMmVPUjMwX1prQ1NoZGJyMjdVT1hNVlBDYmxKamQtSVpsMXY0ekgxVHZPVDBZU3R4eWprdUJNSndUSkpZUWkxdWZ3OEhVT2hBbEJ2NTE0YTB4UFB1R3RKRWp1YWpIZlhzRW1YTUlIWkY2aXBaVXJQUk5JX2hmeGtGc0VxYVQ1Uk9CQy1PSQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Why Is Advanced Micro Devices Stock Falling Today?
- Summary: Article discusses factors causing AMD stock decline today.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPUG4tdUo1Q1UyRFpqRk9pZV9OWTN5bE1DbkJCT3FXRVZxRmlLNWpONk9jRDZJTG13VkZUVFRzZFZiRVptay1aVkpEbTV3WVg1VS1FanRycXRpZTA4cjJILWwtdDZGQWxkTVBnTWJvUjRiMW91OHFPUUIyYXRhQWdkZXoxRjI4ZDQ4MG1WUFpVdXVzWFVITlp1S2djVWNwdw?oc=5>

### Wells Fargo rethinks AMD, Micron stocks ahead of 2027
- Summary: Wells Fargo signals a downgrade or reduced confidence in AMD’s prospects.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQSnFhM3g0WTlnYXVFY0RNcXFKeV9EaXZCRTd1amlPLW00X3gyQU9SaWJraHRva1BISlpET2ZrYnVHb2c4NHV1dFp4U3lUaTIyaERNOGtkRWt6WVNONEpiQ01icnlBREgxWmdWZllaajNfQ2RYczA5V3lOMjZyLU9yLVk3d0NPTy1DeWIzeHlaZw?oc=5>

### OpenAI’s IPO Plans Are Good News for AMD. Here’s the Number That Matters
- Summary: OpenAI’s IPO is expected to benefit AMD’s market position and revenue.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNZkV3MVl4WXJ4TEF6MzNsck9MRGdSQm9nNXlud1RRRFNBM2J1MzN6ZXVxSGtWNWlSS2tMbXFUSEotYlVONVZHaUo2bHU1WVpjNDBHVGxvYVB4ejJmdzVESldZc2M5dEhIc0drWmtTU2JwOFQ3bk5qZnNoa1o5X2dNbHVKdHVlX0xoVEtDbHpxYkcxTGQ5d2xLRWg1NA?oc=5>

### Trump Floats More Chip Exports to China: How to Play AMD Stock Here
- Summary: Potential policy shift could increase export opportunities for AMD, but also regulatory risk.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPRzNMZlpzUkVBRUxySE1LYUNBSEw1YU02RU5YLVhJR2Y0S25CalRxTzkyWlg1TjBiVWU0RkhfRHNpV09XSHlISDhJZkNZRXNySW9rcklyMU54bldaaTByMXFjN1E4ZGxRSWVYY3VFclRkVEdwakdPYkExb25fRWdyVWlFSDFQVUpuRzZZekxFUW5CeVVGRlVfN0hpTEJOWW9ycVZQV2pfejlMbU5pUl93?oc=5>

### Why Advanced Micro Devices Stock Is Up Today
- Summary: AMD shares rise today, driven by positive market sentiment and recent earnings beat.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5>

### Why Advanced Micro Devices Just Jumped Again
- Summary: AMD stock jumps again amid favorable analyst upgrades and strong product pipeline.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNZE5zRWNvX3JmOXNkZHdCUnlxQzgyZXBKWkpvV1E0LWZWY1FESk1XcnlMRTByeWlmZXROa3NXOHhaX3NOV0Fib0pST1cwczBXYTNKREpHdlRncnFpZXl3R25sOEhKWU9mdFNYblNjMXNrRUEydUdnUHh3Q2RycFBiSkt6bXFvay05bXppUF92OEI?oc=5>

### Should You Buy AMD Stock After China Said the U.S. Is Willing to Export More Chips?
- Summary: China's export willingness may boost AMD demand, prompting buy‑side interest.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPWTRPdGJETDd0MENPNmwwVnFQN0ZtQXNleTJhX1JUNkJnLTR4SkZwWTN2eTdFeVRjYVZvSm5RNXpKOUlvbzBjSmxmNDR1aGQ2UUxwQVVYTzBTT05PdGROZ1M4YlR5YUpIcVJmUGJxcDZUbjd2ckg2bzY3QTd1eWFjX2RXU1p5UHgtMkM4aWtsOVcxWUVGaEZXMm1ZWWstUUR5aHFaQw?oc=5>

### What's Going On With AMD Stock Wednesday?
- Summary: AMD shares fluctuate on Wednesday due to market volatility and sector rotation.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPc3Z0S3VlT0hUQ2lhSzUwRXhicFdNQ1ZhU09mU0ZTTE8xOC15eDFlOHRFZHlVMGwyRGVvR0lCUlpudk9kZjRIX3VwaTFvajA0Rm1SSFFBMG9nUDN4aWhGMWFMUGpKekE1RWtXdGdQR1BSSGtjS2lXZlY1c2t3U0xTYTFQTjB1Sm9CZFlUckhYVkswYnZJd2pHSWdMNA?oc=5>

### Advanced Micro Devices, Inc. (AMD) Stock Forecasts
- Summary: Analysts project AMD stock to rise based on earnings outlook and product launches.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQR2ZCblJ6N3lnM3EzU05OMDNESFVWUEFOTmIzTEJmWVJKWkkyR2VVcF9CQmlPNWN5clBLWUpwTUZkaWZ5T0FXZ3poNHd3bFZ0cE9aVW5aU0tJczJfZVZ6Zy1aanAzM2ZUWHZQSUtqZUVhZnNrQkFZS3BKNmo2MXlwOS1FazhoMGp0Y2VBcw?oc=5>

### Why Did AMD Stock Jump?
- Summary: AMD shares surged due to positive market sentiment and strong investor confidence.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNMFNmNU9VTndCSTZtMlRNNmZEODI3OWpTX3NUTUNzT0VubnV5MVFFX1JURDJJV2tublNoaElVVDlkczlteE5mYUdQMzc4ejZXZjhmSHFhQVRZZHBMaGgwQld2N0o5Ukk0cFlfRk9iallEbks5dmlZV1VaYTRZUXBJdnROV2Z6cjdILVZtdWp1YV8?oc=5>

## RISKS

### AMD: A $300 Billion AI Reckoning Is Coming (NASDAQ:AMD)
- Summary: Warns of significant AI-related challenges for AMD.
- Date: 2026-12-18 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxQZGZ1WWs2SjFNUjAwUkY3OHkySWVFQTRsQUdja1F1RS1aZ3JIR0VtdnQtdFZ2MHczSllzbHgwSkJ5b05FMjhRNHZCajM3V2tmWGhSNWpwUnJxT0NUTWY0VnU2cTMyRVBXWnR2a1hzN3hWYTYwLTJoSlp1RW9Oclg5amFJNG5OUnhN?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **109.58** | **12.30** | **74.89** | **44.70** | **848,783,867,904.00 USD** | **155.07** |
| NVDA | 14.80 | 12.74 | 13.78 | 103.20 | 3,389,279,961,088.00 USD | -18.58 |
| INTC | N/A | 2.72 | 17.00 | 20.90 | 312,521,981,952.00 USD | 62.07 |
| AVGO | 41.78 | 16.61 | 29.73 | 96.70 | 1,870,773,878,784.00 USD | 19.42 |

Peers fetched as_of: 2026-12-19; AMD reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,584,000,000.00 USD; period 2017-07-02/2017-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 2,428,000,000.00 USD; period 2026-06-28/2026-09-26; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/2488/000000248826000191/amd-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPQnFkX2VkdEUtTkxKRXZ5c28wTTZtYnpMZ0dvNlJIdzJDWXk0ZWlqSHdGdE1uZHBVOEl6NWVmeHNFVmlFU2plSEo2Q3c5UloydlV6bmlWY0N3dTdaTHJfTkJiekxlWlJOQ1RZR3dNOGlwdHRUWm5nOU1QUTVhVHktaU9iRlhBQ2dxLUIwVHNsVkhSMFlCM3lPQV9OZi13bUNyUnhmN2hzcnNYcEZiajR6eUNGbnJlSk5xcERN?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNdGVJcVF0YV9KTUt2eUFoQWQxNE0yZ0p3TmM5ek91RVZrdVdVVW8xTGN4MzV0LXRfUmxlbXVTd1NQcS1kUi1ObHpMUWNKSklUWmtFYkFTSVlMenRTaldpSm9SMm5vcF9taFc3dm00bFd4bVJGNFNJUlc4UGpCWU8xU2w0VllyUXA0ekpfWDA3ak5vTDZ2TTV6LVo4NEFMdw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPVC0xVWcyZGl0SFlJY2ZIQjhXX1k0S1dfa3hiVzg0YmY1RmE2bmVEcFNvd0djb1hlZEZTUlBFUmtEOEsyN2lRWl9yeWJmMW9xZllOM2R0bFhBRHVtZTN0QzFWUzZ4WGZGOG4wc1F4d1FoOUxNNEQwNlhHUzk2bHJOQkdORm1ySG9uQkl5ak03REtNUTZZNnR4V1dpVVRRaW93V0VfdG1Zdw?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxNVlc3amJiS0pZbG9PcnBpMWRscmhwSWNKcVlOekdqT0VudHpGMnpUTFlxTzBjWm1PWkRlZFJLckRueDRzUXJpeHpDdElQemh5eTlqdHZGR2Q2VF9ydHR0ZnJrV19DeTNTdEEyT3ZpSkcyZHRCdWVvNlF1WVJVTXljaGp6a3dOQ2t0enZYa3U1SUhDZ0FlN3BWMXhNRTlWbjFyOGFKMm1qYWt2eloyYVNZ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQQV93RzdLZEE5T0V0Z0JveDdTSVJ3U3Z1bkdmZlNNcW1sWm9kRkZhcWx5NlozUWVaV1pjamtKdUwxczYxMzdNa3A0aDBfcUV0WTM2WDcwZG1hQnUzUHRxMkxDcTBnWTZKMkN0eVk2cURDZTJ1amhfWGVlNXFFLVROTGJva3FUWnlEemZyWXFTSnVHMUNET0dBSENobWdhUQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOdGhoaXFFOEZ5QjlBdWpNMmVPUjMwX1prQ1NoZGJyMjdVT1hNVlBDYmxKamQtSVpsMXY0ekgxVHZPVDBZU3R4eWprdUJNSndUSkpZUWkxdWZ3OEhVT2hBbEJ2NTE0YTB4UFB1R3RKRWp1YWpIZlhzRW1YTUlIWkY2aXBaVXJQUk5JX2hmeGtGc0VxYVQ1Uk9CQy1PSQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPUG4tdUo1Q1UyRFpqRk9pZV9OWTN5bE1DbkJCT3FXRVZxRmlLNWpONk9jRDZJTG13VkZUVFRzZFZiRVptay1aVkpEbTV3WVg1VS1FanRycXRpZTA4cjJILWwtdDZGQWxkTVBnTWJvUjRiMW91OHFPUUIyYXRhQWdkZXoxRjI4ZDQ4MG1WUFpVdXVzWFVITlp1S2djVWNwdw?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQSnFhM3g0WTlnYXVFY0RNcXFKeV9EaXZCRTd1amlPLW00X3gyQU9SaWJraHRva1BISlpET2ZrYnVHb2c4NHV1dFp4U3lUaTIyaERNOGtkRWt6WVNONEpiQ01icnlBREgxWmdWZllaajNfQ2RYczA5V3lOMjZyLU9yLVk3d0NPTy1DeWIzeHlaZw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNZkV3MVl4WXJ4TEF6MzNsck9MRGdSQm9nNXlud1RRRFNBM2J1MzN6ZXVxSGtWNWlSS2tMbXFUSEotYlVONVZHaUo2bHU1WVpjNDBHVGxvYVB4ejJmdzVESldZc2M5dEhIc0drWmtTU2JwOFQ3bk5qZnNoa1o5X2dNbHVKdHVlX0xoVEtDbHpxYkcxTGQ5d2xLRWg1NA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPRzNMZlpzUkVBRUxySE1LYUNBSEw1YU02RU5YLVhJR2Y0S25CalRxTzkyWlg1TjBiVWU0RkhfRHNpV09XSHlISDhJZkNZRXNySW9rcklyMU54bldaaTByMXFjN1E4ZGxRSWVYY3VFclRkVEdwakdPYkExb25fRWdyVWlFSDFQVUpuRzZZekxFUW5CeVVGRlVfN0hpTEJOWW9ycVZQV2pfejlMbU5pUl93?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE01US12TlV1cWZEa1FqVlFTdVQ2Nk5IbndscVVPenhJcXl5RE1sbDFOT1NkRm8zV2JHTjdUVG5KS2dzakZRMV9WR0loNHJvYXU0b1BhRVhpa2I?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZE5zRWNvX3JmOXNkZHdCUnlxQzgyZXBKWkpvV1E0LWZWY1FESk1XcnlMRTByeWlmZXROa3NXOHhaX3NOV0Fib0pST1cwczBXYTNKREpHdlRncnFpZXl3R25sOEhKWU9mdFNYblNjMXNrRUEydUdnUHh3Q2RycFBiSkt6bXFvay05bXppUF92OEI?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxPd3NKT2FZUEZoeF9EY0p5bEZxU0NSdTRyNUcyWnFJMjV6VWtoLXNMd05fWnZ0ZGtrdmd6d0tVek11UFlUNVNDTVQ4MFlLazdSbi00OUdsWnZSVjdCbmpPamNYVF9tc2RDMnJvOWtUcXNNQlc0NkJ3dEhVVmlILXU3Z1pB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPWTRPdGJETDd0MENPNmwwVnFQN0ZtQXNleTJhX1JUNkJnLTR4SkZwWTN2eTdFeVRjYVZvSm5RNXpKOUlvbzBjSmxmNDR1aGQ2UUxwQVVYTzBTT05PdGROZ1M4YlR5YUpIcVJmUGJxcDZUbjd2ckg2bzY3QTd1eWFjX2RXU1p5UHgtMkM4aWtsOVcxWUVGaEZXMm1ZWWstUUR5aHFaQw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPc3Z0S3VlT0hUQ2lhSzUwRXhicFdNQ1ZhU09mU0ZTTE8xOC15eDFlOHRFZHlVMGwyRGVvR0lCUlpudk9kZjRIX3VwaTFvajA0Rm1SSFFBMG9nUDN4aWhGMWFMUGpKekE1RWtXdGdQR1BSSGtjS2lXZlY1c2t3U0xTYTFQTjB1Sm9CZFlUckhYVkswYnZJd2pHSWdMNA?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQR2ZCblJ6N3lnM3EzU05OMDNESFVWUEFOTmIzTEJmWVJKWkkyR2VVcF9CQmlPNWN5clBLWUpwTUZkaWZ5T0FXZ3poNHd3bFZ0cE9aVW5aU0tJczJfZVZ6Zy1aanAzM2ZUWHZQSUtqZUVhZnNrQkFZS3BKNmo2MXlwOS1FazhoMGp0Y2VBcw?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNMFNmNU9VTndCSTZtMlRNNmZEODI3OWpTX3NUTUNzT0VubnV5MVFFX1JURDJJV2tublNoaElVVDlkczlteE5mYUdQMzc4ejZXZjhmSHFhQVRZZHBMaGgwQld2N0o5Ukk0cFlfRk9iallEbks5dmlZV1VaYTRZUXBJdnROV2Z6cjdILVZtdWp1YV8?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxQZGZ1WWs2SjFNUjAwUkY3OHkySWVFQTRsQUdja1F1RS1aZ3JIR0VtdnQtdFZ2MHczSllzbHgwSkJ5b05FMjhRNHZCajM3V2tmWGhSNWpwUnJxT0NUTWY0VnU2cTMyRVBXWnR2a1hzN3hWYTYwLTJoSlp1RW9Oclg5amFJNG5OUnhN?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
