# AMD Intelligence Report

- ticker: **AMD**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/AMD/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMD/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:12:15.055900+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 3, 'ai': 12, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/AMD** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'directional_claim_without_event_type': 1, 'low_uncalibrated_model_confidence': 3}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 11 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 36.36%; oldest publication 2026-12-11

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 507.1800 |
| Return 1D (%) | 11.6030 |
| Return 1W (%) | 24.4766 |
| Return 1M (%) | 0.7489 |
| Return YTD (%) | 136.8229 |
| Return 1Y (%) | 156.0093 |
| Annualized volatility (%) | 78.2540 |
| Beta vs SPY | 3.2914 |
| Max drawdown (%) | -37.7290 |
| Sharpe (rf=0) | 1.5985 |
| Downside deviation (rf=0, %) | 51.0852 |
| Sortino (rf=0) | 2.4487 |
| Historical VaR 95% (1D, %) | 7.3972 |
| Historical ES 95% (1D, %) | 10.3214 |
| Correlation vs SPY | 0.6644 |
| Tracking error vs SPY (%) | 68.7787 |
| P/E (trailing) | 108.37 |
| P/B | 12.16 |
| EV/EBITDA | 74.06 |
| Revenue growth (%) | 44.70 |
| Forward P/E (estimate) | 28.81 |
| Gross margin (%) | 56.00 |
| Operating margin (%) | 17.82 |
| Return on equity (%) | 11.96 |
| Free cash flow yield (%) | 0.88 |
| MA50 | 496.1890 |
| Close vs MA50 (%) | 2.2151 |
| MA200 | 450.7804 |
| Close vs MA200 (%) | 12.5116 |
| RSI (14, Wilder) | 56.9299 |
| MACD (12,26) | -13.2044 |
| MACD signal (9) | -20.9104 |
| MACD histogram | 7.7060 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMD': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 507.1800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 11.6030 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 24.4766 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.7489 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 136.8229 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 156.0093 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 78.2540 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 51.0852 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.4487 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.3972 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.3214 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6644 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 68.7787 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2914 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.7290 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.5985 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 28.8070 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 56.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 17.8210 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.9600 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.8765 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 108.3718 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.9299 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.7060 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 2.2151 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 12.5116 -> Clearly above the moving-average trend level.

## TAILWINDS

### AMD Stock $471: Adds to 9% Jump Before the Lutnick Hearing
- Summary: AMD Stock $471: Adds to 9% Jump Before the Lutnick Hearing
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOMjM5d09UekZ0SjFwOXpEbzJueEpZQ0lGZlh6R3NuM2VqWFJRZHZuRnZob2NEUGNUX0prZ0tzdHR1ME1yZFZKMVlWS3M1UkxhYm0tSmlicmQ1VVJxcDNKalk0RjkxcTFkblFnbzhvRHQxMTE5U2twZFZGX0FBc0lCd2FiQTJKM3FpclRsQnRZcUV3WGU4RHB5U3VMaElSV2dvMEdCeXViaWpRNnNiRHV2N2lR?oc=5>

### AMD Stock Is Gaining Thursday: What's Going On?
- Summary: AMD Stock Is Gaining Thursday: What's Going On?
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQQV93RzdLZEE5T0V0Z0JveDdTSVJ3U3Z1bkdmZlNNcW1sWm9kRkZhcWx5NlozUWVaV1pjamtKdUwxczYxMzdNa3A0aDBfcUV0WTM2WDcwZG1hQnUzUHRxMkxDcTBnWTZKMkN0eVk2cURDZTJ1amhfWGVlNXFFLVROTGJva3FUWnlEemZyWXFTSnVHMUNET0dBSENobWdhUQ?oc=5>

### Advanced Micro Devices Shares Gain in Overnight Trading - Advanced Micro Devices (NASDAQ:AMD), Bank of Am
- Summary: Advanced Micro Devices Shares Gain in Overnight Trading - Advanced Micro Devices (NASDAQ:AMD), Bank of Am
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxOSHo0WkRKbmZPVmt5R1FCdEJIYWwtc0tVRUZtQUhVMnlvQWpLN3lHdU85SnJRSW5HakY0ZGtnTVdZUUZsQl9YZ2Rsb203bnVYdFl3YkdtZXFkSjdWMHFIWFBvU1BPeUNqQmt3MHpacmxpY2E4c1lIVGpPYVd2RlRWRHZCNlJ0dHJKRmFMWU5TSDBxR3hwT29vY0pCVnU3V3RBN091cmFEQlhzLTBnRzZjMVV3?oc=5>

### Prediction: This Will Be AMD's Stock Price by the End of 2027
- Summary: Speculative forecast of AMD's future stock price.
- Date: 2026-12-11 | Impact: low | Horizon: long | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZkpBeEdnWV94eTRKZGo4eXNGaERNdkFNT1MyUWNMVk0zOXpIMVRESXlKVFBVdnVqV0ZnS0VKRTFoUEcyTEhGYThQQmxfTFNGOExuZ2RNM2JuSzkwRjA1QVpkUnBhbTZsX3lPUS1RNkRlSHVYUmcxd195NTA2NlYzR09B?oc=5>

### Advanced Micro Devices (AMD): Why BofA Kept Its Buy After a Cut
- Summary: BofA maintained a buy rating on AMD after a downgrade, citing strong fundamentals and growth prospects.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOdGhoaXFFOEZ5QjlBdWpNMmVPUjMwX1prQ1NoZGJyMjdVT1hNVlBDYmxKamQtSVpsMXY0ekgxVHZPVDBZU3R4eWprdUJNSndUSkpZUWkxdWZ3OEhVT2hBbEJ2NTE0YTB4UFB1R3RKRWp1YWpIZlhzRW1YTUlIWkY2aXBaVXJQUk5JX2hmeGtGc0VxYVQ1Uk9CQy1PSQ?oc=5>

### Advanced Micro Devices (AMD) Pushes Brain Interface Hardware And Joins AI Rules Fight
- Summary: AMD's expansion into brain interface tech and AI regulation.
- Date: 2026-12-14 | Impact: medium | Horizon: medium | Confidence: 0.5
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPSmlNcWtKalFGdGdtQ2hWMDlxaUZIS2VSZDlPYkE2el9vcUxGY0FleS1HYTBYdWRaYkRMbDkyaVFfMXJjZEkxYUZqQWpadWhkdk9neHVkT3Z5ZGhwemJUMHRxU1pISEZaZUtleWRmT3A1ZXAtbnRaYzlkZ3FHSEltSFc4al90VmFXWUdmNWlWZDRCWlRqR1dtajQ4T1ljdw?oc=5>

### Why Advanced Micro Devices Just Jumped Again
- Summary: AMD stock surged, indicating positive market momentum.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNRDVtc1ltMUdpVm1fYXR1ZkZlMXZKdkV5Y0VBT1Q3eEplVTRBOThSak5rLVg3dnZ6LWxqamU2TnBTVUkydFVhdjNkWGNMbFVqaGtSUDZnbXFVaGNUczl4QlhGeU5NNkU0SlhwbEcxVnR5VzUtNDhibnpmMDBTOTZpN09IbFhFM0RwTHBKYzdvc2hYSVFHLTlXdzFiS3k?oc=5>

### AMD Extends Rally On U.S.-China Chip Buzz
- Summary: AMD shares continue to climb amid positive U.S.-China chip market sentiment.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNVVN6cmM0Y2lVY1FkYzJkT0NTZGVNckdHME1ZREg4dndZRkY3Mk1pY1NPYkVpUkpCNEY5NzNOQnhJdjVpS0toajRSZ1JmUzJlVzlWcTB4bTJGekRlajJOZjZ4VjZDZlAtd0pFNDJkNGJVbnRhSHFnaVlxWGxyU1A1cWxaNjhBZlBsN0p5WDc0aEF3MjlYeXJJM180Tm5waWVXb2s3dzZjOA?oc=5>

### Advanced Micro Devices (AMD) Jumps 11.6%, GF Score 88/100
- Summary: AMD stock surges 11.6% following a strong GF score announcement.
- Date: 2026-12-17 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQaGhoUjVRX0hRNU1BT3VEcXVtY2JoZGlDUXVteUJOR3ZUY3VVWTlqc0NzaUhKVDdvRFF1dzZNT2h4bDNwb0RJbXAyakJnWjFmTkNFRk9LV3JEZ2xNeE5SRHdFbnh5eFRLSENjQTg0TzdKUzYtalhHU0NUaXlha1h6eUFlQW5uX3JaMTF6NFdqLXFtNzJI?oc=5>

### Why Advanced Micro Devices Stock Is Up Today
- Summary: AMD shares rise today due to favorable market conditions.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5>

### What's Going On With AMD Stock Wednesday?
- Summary: AMD stock shows upward movement on Wednesday, driven by market optimism.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPc3Z0S3VlT0hUQ2lhSzUwRXhicFdNQ1ZhU09mU0ZTTE8xOC15eDFlOHRFZHlVMGwyRGVvR0lCUlpudk9kZjRIX3VwaTFvajA0Rm1SSFFBMG9nUDN4aWhGMWFMUGpKekE1RWtXdGdQR1BSSGtjS2lXZlY1c2t3U0xTYTFQTjB1Sm9CZFlUckhYVkswYnZJd2pHSWdMNA?oc=5>

### Why Did AMD Stock Jump?
- Summary: AMD shares jump as investors react to positive market signals.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNMFNmNU9VTndCSTZtMlRNNmZEODI3OWpTX3NUTUNzT0VubnV5MVFFX1JURDJJV2tublNoaElVVDlkczlteE5mYUdQMzc4ejZXZjhmSHFhQVRZZHBMaGgwQld2N0o5Ukk0cFlfRk9iallEbks5dmlZV1VaYTRZUXBJdnROV2Z6cjdILVZtdWp1YV8?oc=5>

## HEADWINDS

### What's Going On With AMD Stock Monday?
- Summary: Market commentary indicates potential volatility for AMD shares.
- Date: 2026-12-14 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQWlhLWERHcWdiRndPY1c5QUJEUmFNZXhUYmhQemU5S0RONHJZbWVsb2VCMFZVeFl4TzVrMWxibHZzU21XTEowUVlhTEtycHJqc3ZkUG9iTGpQSlVuODVXUW5lOXowYWJDakdYUVFqUFoyTkV2WnVwRDdfTGR1Z1dfbmJGemNMMFZ6MzVGb2pJUnRJMmZEX1BN?oc=5>

## CATALYSTS

No items in this run

## RISKS

### Broadcom CEO Hock Tan Just Shared Bad News for Nvidia and AMD Shareholders
- Summary: Statement may negatively affect AMD shareholders.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxPWS1IdVUwaExTbUNmdEJwZkVZWkFhZnBRNGJ4T1hXR3hYSWRZR0g5Smc0MVdFb0pzX05VbkVFM256M0tNZkk5Nk5fX09CMHpOUlY5Si1CRDVEeXBtQ1N5MVlDUzBMYk9KUFJaZHFYWWM0aWFKc3lOSm03M1QwQ2FsTzVlMmNVVE9adkI3R3NYSE5yNzktcmg1UXJRUU1xREo2bm5yaVpubFVNaTVDS0xCd29mUG81SVFK?oc=5>

### Insider Selling: Advanced Micro Devices (NASDAQ:AMD) CEO Sells 40,000 Shares of Stock
- Summary: CEO sold shares, potentially signaling negative outlook.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMi2wFBVV95cUxNMEozN0NWTDk5ZG1QZHhraW8yV3ktVXhzTnBtV1ZQNHRaeGc4VHZFUElEZHJ6Q3p3Ykhjem5iWVZPa0szYm9DWTluRzRQa2NhUEtvbTh2cGdZcExUX2hWeUJqcUxhSjYyTnlDdFZhU0pGU19pM19uMnk1OXNRckFWLWR0TzNlSjhEWGVXS2s5dzF4dkI4ZEthRkZpeTN4Tk1SN3dLT2RnSUVkYTIwMHpiT2tGbTBuTVE4NHFsOU56YjBpdlpfOTBoVTRFWkcxS0FVd1BNdXNSVGRxVVk?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMD** | **108.37** | **12.16** | **74.06** | **44.70** | **839,416,152,064.00 USD** | **156.01** |
| NVDA | 13.25 | 12.43 | 13.44 | 103.20 | 3,306,480,205,824.00 USD | -19.09 |
| INTC | N/A | 2.71 | 16.94 | 20.90 | 311,405,838,336.00 USD | 62.52 |
| AVGO | 41.57 | 16.53 | 29.55 | 96.70 | 1,857,180,663,808.00 USD | 20.22 |

Peers fetched as_of: 2026-12-17; AMD reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-03
- Next expected earnings: 2027-02-02 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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

- https://news.google.com/rss/articles/CBMisgFBVV95cUxOMjM5d09UekZ0SjFwOXpEbzJueEpZQ0lGZlh6R3NuM2VqWFJRZHZuRnZob2NEUGNUX0prZ0tzdHR1ME1yZFZKMVlWS3M1UkxhYm0tSmlicmQ1VVJxcDNKalk0RjkxcTFkblFnbzhvRHQxMTE5U2twZFZGX0FBc0lCd2FiQTJKM3FpclRsQnRZcUV3WGU4RHB5U3VMaElSV2dvMEdCeXViaWpRNnNiRHV2N2lR?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQQV93RzdLZEE5T0V0Z0JveDdTSVJ3U3Z1bkdmZlNNcW1sWm9kRkZhcWx5NlozUWVaV1pjamtKdUwxczYxMzdNa3A0aDBfcUV0WTM2WDcwZG1hQnUzUHRxMkxDcTBnWTZKMkN0eVk2cURDZTJ1amhfWGVlNXFFLVROTGJva3FUWnlEemZyWXFTSnVHMUNET0dBSENobWdhUQ?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxOSHo0WkRKbmZPVmt5R1FCdEJIYWwtc0tVRUZtQUhVMnlvQWpLN3lHdU85SnJRSW5HakY0ZGtnTVdZUUZsQl9YZ2Rsb203bnVYdFl3YkdtZXFkSjdWMHFIWFBvU1BPeUNqQmt3MHpacmxpY2E4c1lIVGpPYVd2RlRWRHZCNlJ0dHJKRmFMWU5TSDBxR3hwT29vY0pCVnU3V3RBN091cmFEQlhzLTBnRzZjMVV3?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZkpBeEdnWV94eTRKZGo4eXNGaERNdkFNT1MyUWNMVk0zOXpIMVRESXlKVFBVdnVqV0ZnS0VKRTFoUEcyTEhGYThQQmxfTFNGOExuZ2RNM2JuSzkwRjA1QVpkUnBhbTZsX3lPUS1RNkRlSHVYUmcxd195NTA2NlYzR09B?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOdGhoaXFFOEZ5QjlBdWpNMmVPUjMwX1prQ1NoZGJyMjdVT1hNVlBDYmxKamQtSVpsMXY0ekgxVHZPVDBZU3R4eWprdUJNSndUSkpZUWkxdWZ3OEhVT2hBbEJ2NTE0YTB4UFB1R3RKRWp1YWpIZlhzRW1YTUlIWkY2aXBaVXJQUk5JX2hmeGtGc0VxYVQ1Uk9CQy1PSQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPSmlNcWtKalFGdGdtQ2hWMDlxaUZIS2VSZDlPYkE2el9vcUxGY0FleS1HYTBYdWRaYkRMbDkyaVFfMXJjZEkxYUZqQWpadWhkdk9neHVkT3Z5ZGhwemJUMHRxU1pISEZaZUtleWRmT3A1ZXAtbnRaYzlkZ3FHSEltSFc4al90VmFXWUdmNWlWZDRCWlRqR1dtajQ4T1ljdw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNRDVtc1ltMUdpVm1fYXR1ZkZlMXZKdkV5Y0VBT1Q3eEplVTRBOThSak5rLVg3dnZ6LWxqamU2TnBTVUkydFVhdjNkWGNMbFVqaGtSUDZnbXFVaGNUczl4QlhGeU5NNkU0SlhwbEcxVnR5VzUtNDhibnpmMDBTOTZpN09IbFhFM0RwTHBKYzdvc2hYSVFHLTlXdzFiS3k?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNZE5zRWNvX3JmOXNkZHdCUnlxQzgyZXBKWkpvV1E0LWZWY1FESk1XcnlMRTByeWlmZXROa3NXOHhaX3NOV0Fib0pST1cwczBXYTNKREpHdlRncnFpZXl3R25sOEhKWU9mdFNYblNjMXNrRUEydUdnUHh3Q2RycFBiSkt6bXFvay05bXppUF92OEI?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNVVN6cmM0Y2lVY1FkYzJkT0NTZGVNckdHME1ZREg4dndZRkY3Mk1pY1NPYkVpUkpCNEY5NzNOQnhJdjVpS0toajRSZ1JmUzJlVzlWcTB4bTJGekRlajJOZjZ4VjZDZlAtd0pFNDJkNGJVbnRhSHFnaVlxWGxyU1A1cWxaNjhBZlBsN0p5WDc0aEF3MjlYeXJJM180Tm5waWVXb2s3dzZjOA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQaGhoUjVRX0hRNU1BT3VEcXVtY2JoZGlDUXVteUJOR3ZUY3VVWTlqc0NzaUhKVDdvRFF1dzZNT2h4bDNwb0RJbXAyakJnWjFmTkNFRk9LV3JEZ2xNeE5SRHdFbnh5eFRLSENjQTg0TzdKUzYtalhHU0NUaXlha1h6eUFlQW5uX3JaMTF6NFdqLXFtNzJI?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE11ZU11TmdLNTVUc296Y0RTbVplTHZOYTkzUkVzdlVwTmkzWWpzVjlOd3NQWk02X2MzWURWWFhhZWx4SGd3c1M2M1VtdDlPaVlpVjYwZC1KTDRiZy02c3FVa2pOM1lFcFZWMVVIbHNITUFrdC04ZWF5cVN3?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQS3Y1b2FuYThDenRPUnlBSU52RWNNRktOdTJHWi1GMktWcjhZaUtKNDA4WkhzR0pGYWthZC1vSnlocHJ5OEJNcjVUc1dzZVpVaXZYQ2FJbVk1Q25XaXg3MHllcXlMT2ZkNEMtQ3R5aG45NEdMQnNwcFR3TTZ4bVhseXI5dWZNUk1oYVRmSE9rTUN4cTlUQjhTYzV3d0wyZw?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPc3Z0S3VlT0hUQ2lhSzUwRXhicFdNQ1ZhU09mU0ZTTE8xOC15eDFlOHRFZHlVMGwyRGVvR0lCUlpudk9kZjRIX3VwaTFvajA0Rm1SSFFBMG9nUDN4aWhGMWFMUGpKekE1RWtXdGdQR1BSSGtjS2lXZlY1c2t3U0xTYTFQTjB1Sm9CZFlUckhYVkswYnZJd2pHSWdMNA?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNMFNmNU9VTndCSTZtMlRNNmZEODI3OWpTX3NUTUNzT0VubnV5MVFFX1JURDJJV2tublNoaElVVDlkczlteE5mYUdQMzc4ejZXZjhmSHFhQVRZZHBMaGgwQld2N0o5Ukk0cFlfRk9iallEbks5dmlZV1VaYTRZUXBJdnROV2Z6cjdILVZtdWp1YV8?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQWlhLWERHcWdiRndPY1c5QUJEUmFNZXhUYmhQemU5S0RONHJZbWVsb2VCMFZVeFl4TzVrMWxibHZzU21XTEowUVlhTEtycHJqc3ZkUG9iTGpQSlVuODVXUW5lOXowYWJDakdYUVFqUFoyTkV2WnVwRDdfTGR1Z1dfbmJGemNMMFZ6MzVGb2pJUnRJMmZEX1BN?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxPWS1IdVUwaExTbUNmdEJwZkVZWkFhZnBRNGJ4T1hXR3hYSWRZR0g5Smc0MVdFb0pzX05VbkVFM256M0tNZkk5Nk5fX09CMHpOUlY5Si1CRDVEeXBtQ1N5MVlDUzBMYk9KUFJaZHFYWWM0aWFKc3lOSm03M1QwQ2FsTzVlMmNVVE9adkI3R3NYSE5yNzktcmg1UXJRUU1xREo2bm5yaVpubFVNaTVDS0xCd29mUG81SVFK?oc=5
- https://news.google.com/rss/articles/CBMi2wFBVV95cUxNMEozN0NWTDk5ZG1QZHhraW8yV3ktVXhzTnBtV1ZQNHRaeGc4VHZFUElEZHJ6Q3p3Ykhjem5iWVZPa0szYm9DWTluRzRQa2NhUEtvbTh2cGdZcExUX2hWeUJqcUxhSjYyTnlDdFZhU0pGU19pM19uMnk1OXNRckFWLWR0TzNlSjhEWGVXS2s5dzF4dkI4ZEthRkZpeTN4Tk1SN3dLT2RnSUVkYTIwMHpiT2tGbTBuTVE4NHFsOU56YjBpdlpfOTBoVTRFWkcxS0FVd1BNdXNSVGRxVVk?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
