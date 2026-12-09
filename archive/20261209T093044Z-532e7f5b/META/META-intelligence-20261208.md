# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-08**
- Market data as_of: **2026-12-08**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-08**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-09T09:48:47.344695+00:00**
- AI status: **Partial: 1 headline remains unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 22, 'rule': 2, 'ai': 14, 'unknown': 1, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261208T094336Z-3ec94665/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 22 unique headlines; 14 named publishers; 3 exact duplicates; 22 HTTPS source links; largest publisher share 27.27%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 660.6200 |
| Return 1D (%) | 1.5401 |
| Return 1W (%) | 1.9523 |
| Return 1M (%) | 8.2717 |
| Return YTD (%) | 0.3379 |
| Return 1Y (%) | -0.5907 |
| Annualized volatility (%) | 42.8328 |
| Beta vs SPY | 1.3649 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.1980 |
| Downside deviation (rf=0, %) | 28.4389 |
| Sortino (rf=0) | 0.2982 |
| Historical VaR 95% (1D, %) | 3.8949 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4820 |
| Tracking error vs SPY (%) | 37.9328 |
| P/E (trailing) | 21.80 |
| P/B | 6.20 |
| EV/EBITDA | 14.81 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 18.58 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.00 |
| MA50 | 658.5418 |
| Close vs MA50 (%) | 0.3156 |
| MA200 | 626.6377 |
| Close vs MA200 (%) | 5.4230 |
| RSI (14, Wilder) | 57.3975 |
| MACD (12,26) | 0.3397 |
| MACD signal (9) | -6.8509 |
| MACD histogram | 7.1906 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 298, 'SPY': 298}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 660.6200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.5401 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.9523 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 8.2717 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 0.3379 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -0.5907 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.8328 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.4389 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2982 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8949 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4820 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.9328 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3649 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1980 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.5787 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9977 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.7954 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.3975 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.1906 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.3156 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.4230 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Jumps: What's Going On?
- Summary: Meta Stock Jumps: What's Going On?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5>

### Meta Stock May Have Lost Its Muse Pop, but the AI Agent Hasn’t Lost Momentum
- Summary: AI agent momentum continues despite stock dip.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMibEFVX3lxTE9IS2FfbUIwT0FxZjV1MkxHbDFTclh6c19DcXJEYTJCUVJ2a2I5Z0xDUkdZMmpuWjlwSlB6SzFwY0JYdDJsa0FDODJrWVhyVHVJUFV4aWdTZ2tOTkxGaGZmT0RPREU2ejBEZDI0Uw?oc=5>

### Why is Meta Platforms stock rallying today?
- Summary: Meta stock rally indicates positive market sentiment.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxOTWNsZXNEOHNBTExtdERpVHQzaE14YUZ1MkE2QXltZGprV1BxYVVQd3ZfellMVEFvUElRSUNIb0xaUzhTcnFVT2l1SjNhV3ZodDh2bjRQWGFzTEZmWW0zaUlkRXIyMlltM29ZdjZoR2JNd2J5MnAtWjV6VWFnV08tblVYWHktaEY2MkJaMkpBbFZqVkZQWXAxSGNMb2w3WmNDQ0ZOaTdEWQ?oc=5>

### Why Meta’s stock is bucking the tech sector’s weakness and charming investors
- Summary: Meta outperforms tech sector, attracting investors.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5>

### Meta stock gains for second consecutive session: what is driving the surge?
- Summary: Meta shares rise, driven by market optimism and positive sentiment.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPTTRFczNpMFhrSUtFcWlHMm5kMkhKdU5xZ1MtLWt6b19tUmFyUThkeWtjOG13TUIzLTR4amVFSmk3TF9pcFhoNHJrQlBMcndHbFpQd0FzeVhpUE1sakw4WE40S2FaaUtTQ2ZUQ3laaWR5Mlp4dmxucGpWQUtRbWpvVnh1Z0RUTFRUcXNHaFA2U2YybE1TMzFiUzFkQm9Gb2hKQ3hBR00xTEJkUDRvRURGU0tjNjNJdFRhcm9tVUcwaktzOHYzVnpROFJB?oc=5>

## HEADWINDS

### Meta Stock Moves Lower: What's Going On?
- Summary: Meta Stock Moves Lower: What's Going On?
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5>

### Meta Platforms (META) Stock Sinks As Market Gains: Here's Why
- Summary: Meta's shares fell despite broader market gains, indicating potential concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5>

## CATALYSTS

### Meta Stock Could Post Only Its 3rd Full-Year Loss as a Public Company. History Says What Came Next.
- Summary: Potential third full-year loss for Meta as a public company.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeHJxMzE4NkxRMEd4TjlMV1dnRDhhN2FSdURCS0RPb0Q5aHZLOFlmOWo1M1NhMWFrRFlHbHoydnBvTDNLc2hjZXJNbEVkUDBFU3pLTnpPamk1dGlic1hCYVpnRlFzSFg3ek0xRkxCcWlyTWY4YmxoYjNfODJESHo1YlQzTGdJZTBNYVNiaWpUcUhST2pYX0VzYmtnMGtIY0dRTEhjblZUNWFhX0VKMGJ3RDRtUjZ6N3VYMFFN?oc=5>

### Meta Platforms Just Unveiled Its Pocket-Sized AI Device. What It Means for META Stock.
- Summary: Meta launches a pocket-sized AI device, signaling product innovation and potential revenue growth.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPMUZfazdkSDFJTTBQYnFINzY0UHJFNVRxSU9UR1loNGNXM0pwc2pTYWxEb21oUk85WHJjcDZjN0RmLWJhMjgyVHZwTFVjTzRsdnNtZlhLQnhBdW5FX3hiRWpCSGhveW1jLThWTEY3WmFPRm9tVTVWdWFGZEFZLUpoRjhtdXFkazdfOG9ybWlQYy0tcnVxVVhPVzZmSkJLMEZzV0RXeFpnU0YzNmJmX3Z0NlhlZXVmY2lCdlBnSlp3ZmwyaUtBRDRZ?oc=5>

### Meta Platforms (META) Stock Jumped, What Is Behind The Latest Attention?
- Summary: Investors react to recent positive developments, driving Meta stock higher.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxNR1hoTm9yZlZGN0REQkdNZ19XeEVKWFc1b1RxTjJidlhNMmdwS0FRY2V0cFVnLTVleHd5dWF0ZmFfVHhfcHVKZms4NFRqSF9IRjlMRDM4R29iNWQxZUdhQUUtSF9HU3VGNG5aUkJyc1hrdTRpRU1JbDZBRDdTdlZNQldRVjdidjI0R19XakwyOURaaGoxTnBsWU10MDlueDRZbUxZWG9mZnNvcENXOEhEUmFUWHZTM0pXbk04WEl5cTF2VldYUTR0c2FR0gHPAUFVX3lxTE9NdzlheV85dG1UUUZxRFBuLWltbU9vUi1ZX2dJc05lUmJxdGxZN2xuWDlXUkFNSnJZVlJvN2FaZFhqdFgxdDhKalpsRjcwMEFLNkF3ZUZVdE9xNTVseFg1M0lzenlmNGh4NUU2MVBmYkFsWlVvQmt6UENiejVfTTR3VUgxWUFSOWkzZlpmSDVPYjRfdW0xWXZBaGlSSldTTzItRV9zY0RkcVZWTzMwSElWUjlxR25QMW5rUWFNT2MzajllSjVsbWpLS3J4blhzRQ?oc=5>

### What Is Going On With Meta Platforms Stock Tuesday?
- Summary: Market activity prompts questions about Meta stock performance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNaEQxUlNwdHN6MExTajJiODFUZFMwWUppZzJrdExzd1V4V1I3Zm5ULVV0cEZUMEVaeFBWTXZQb2ZNLVluY0ZBaGZQNmR5RzhHZi1CN3otRmdmbzhQMkVwMUQ0SXN6YWpHX1FRTzI3dVN6TzJCd0pFQXZ0RGJTX0FLa1E1TXZENGxvWW9zUVJXdktSandPSzJZOXd1dDV3dnljNmZic293?oc=5>

### Citi Sees 39% Upside In META Stock As Muse Reaches 36 Markets — Calls AI Agent Key Share Catalyst
- Summary: Analyst Citi projects significant upside, citing AI agent expansion.
- Date: 2026-12-08 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQQl9nNkNsMUtVbVpxT0VPTC10UGk3Y1pBSngxRHZ4WjJNdTJOVEJLbTE3clBLTXJURU5qZkU5N2NjcWx0Q285bzhYeURyalprQ010eDNrVF8tbkIzcTI3RGZPVjRsVEhIdFlfcEw3V1BGSEw2aE9hdGs4cEs1ZTlHcFgtMG1YQ3FNcVJ6blRrbTh4dw?oc=5>

### Why is Meta Platforms stock climbing today?
- Summary: Investors seek reasons for recent Meta stock rise.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPWlJlcFlHWHlRVVpJa3NoeE9ET3JLR1hBRVoxektEamNIYlFQZzFpRTl1YVcwLUNHRnFzTUg5S3g0RlMtVFhCakpDb0J6RERpT2FqTHFXQmhxVENaanZkTkJYVkswRjI2dW12NE42ckt0RDBVcVo0dFFObzM4ajQwb0tOOXh4enh2TkNFS1dOVlI1bDFvdjhadURPUHY3SmlsdUM4bUFSNA?oc=5>

### Meta Wants 10% of AMD. That Alone Is a Compelling Reason to Buy the Stock
- Summary: Meta seeks a 10% stake in AMD, signaling strategic partnership and potential upside for both companies.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPdEpJSEN3T3NhdzVNM2FDTVRKbVZBQWpma1A4SlI0dGFMNU9kLWliSzJ4RTVQVVc4anpYSXZMajBBbTVfOWRzY3JYckhmVzQ0SWE0TDBfeDAzUU84cjRrWHN6QjhTODZ3RnIyVl8wcUhWQXg1RFY2M1R2MWtoVHpFeDNzMjVvTEU1amg3Mjd4akJtUQ?oc=5>

### Meta Platforms: MTIA Just Got A $20 Billion Price Tag
- Summary: Meta's MTIA initiative receives a $20B valuation, indicating significant investment and growth prospects.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNRk8zcWViTVBYSlZkZE9EUGZUTUUtT1lfOTA4YXUxOEd3bUdmci15UDlIN2IwWEpodDdCX1IyZkMxUG5QOTVmZmxSNWdhZmJHUm51dUxmNDIyd25rQ0c1TnJlOW1sQlBiV0J4TnJzRWpVOU1EaDFGVE0zYVhQNkhhaXdNYnV2eEZIVzRJYmNDVGRpdWVqcElCejBucHc?oc=5>

### Meta Platforms Has Been Dead Money This Year. Here's Why You Should Buy the Dip.
- Summary: Despite poor performance, analysts recommend buying Meta shares, citing potential rebound and undervaluation.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQVkZ6SmJ3cXhvQlN1aUFGVVpSNVUzM0J1UllkMEJETnRHSDlKX245UFFxQjNMc3dUYmhGMXhuMTJMQW1RN2Fqd1VDYS1NTDlZd3hOdjBtaTNoMF93aGFscjhMNHlBUFZHMzlHbTZhSkxFOUxWNmpmYU9WRG5TU0hVOFVQR0t5UV9keU1GVnFuM2NlLWxaRFppRl9zN20?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **21.80** | **6.20** | **14.81** | **26.10** | **1,688,703,991,808.00 USD** | **-0.59** |
| GOOGL | 15.02 | 5.30 | 18.34 | 24.70 | 3,498,257,416,192.00 USD | -9.05 |
| SNAP | N/A | 4.09 | 55.57 | 14.30 | 9,168,122,880.00 USD | -33.87 |
| PINS | 84.13 | 3.72 | 38.18 | 11.90 | 11,579,123,712.00 USD | -25.64 |

Peers fetched as_of: 2026-12-08; META reuses existing data (market data as_of: 2026-12-08); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-08

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQS1lmZVpLQTJRV1l6b2J3RHVISHRXVTRoRHRPYk1jT2J0WXZ6dHJQZ1Azb1lnUWJxdUtieHpRbkNVM3AxaF9xZktDdm1LUlVodkY5WHhyQzNYZGpoclNIdEp4bEJ6MU9EbXNDNGZEeTNuUWp6RTVyMXZxTnJrZk8ydmFBdlljZlpSSklYcDhibWhlVGVhV2c?oc=5
- https://news.google.com/rss/articles/CBMibEFVX3lxTE9IS2FfbUIwT0FxZjV1MkxHbDFTclh6c19DcXJEYTJCUVJ2a2I5Z0xDUkdZMmpuWjlwSlB6SzFwY0JYdDJsa0FDODJrWVhyVHVJUFV4aWdTZ2tOTkxGaGZmT0RPREU2ejBEZDI0Uw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOTWNsZXNEOHNBTExtdERpVHQzaE14YUZ1MkE2QXltZGprV1BxYVVQd3ZfellMVEFvUElRSUNIb0xaUzhTcnFVT2l1SjNhV3ZodDh2bjRQWGFzTEZmWW0zaUlkRXIyMlltM29ZdjZoR2JNd2J5MnAtWjV6VWFnV08tblVYWHktaEY2MkJaMkpBbFZqVkZQWXAxSGNMb2w3WmNDQ0ZOaTdEWQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPTTRFczNpMFhrSUtFcWlHMm5kMkhKdU5xZ1MtLWt6b19tUmFyUThkeWtjOG13TUIzLTR4amVFSmk3TF9pcFhoNHJrQlBMcndHbFpQd0FzeVhpUE1sakw4WE40S2FaaUtTQ2ZUQ3laaWR5Mlp4dmxucGpWQUtRbWpvVnh1Z0RUTFRUcXNHaFA2U2YybE1TMzFiUzFkQm9Gb2hKQ3hBR00xTEJkUDRvRURGU0tjNjNJdFRhcm9tVUcwaktzOHYzVnpROFJB?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeHJxMzE4NkxRMEd4TjlMV1dnRDhhN2FSdURCS0RPb0Q5aHZLOFlmOWo1M1NhMWFrRFlHbHoydnBvTDNLc2hjZXJNbEVkUDBFU3pLTnpPamk1dGlic1hCYVpnRlFzSFg3ek0xRkxCcWlyTWY4YmxoYjNfODJESHo1YlQzTGdJZTBNYVNiaWpUcUhST2pYX0VzYmtnMGtIY0dRTEhjblZUNWFhX0VKMGJ3RDRtUjZ6N3VYMFFN?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPMUZfazdkSDFJTTBQYnFINzY0UHJFNVRxSU9UR1loNGNXM0pwc2pTYWxEb21oUk85WHJjcDZjN0RmLWJhMjgyVHZwTFVjTzRsdnNtZlhLQnhBdW5FX3hiRWpCSGhveW1jLThWTEY3WmFPRm9tVTVWdWFGZEFZLUpoRjhtdXFkazdfOG9ybWlQYy0tcnVxVVhPVzZmSkJLMEZzV0RXeFpnU0YzNmJmX3Z0NlhlZXVmY2lCdlBnSlp3ZmwyaUtBRDRZ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxNR1hoTm9yZlZGN0REQkdNZ19XeEVKWFc1b1RxTjJidlhNMmdwS0FRY2V0cFVnLTVleHd5dWF0ZmFfVHhfcHVKZms4NFRqSF9IRjlMRDM4R29iNWQxZUdhQUUtSF9HU3VGNG5aUkJyc1hrdTRpRU1JbDZBRDdTdlZNQldRVjdidjI0R19XakwyOURaaGoxTnBsWU10MDlueDRZbUxZWG9mZnNvcENXOEhEUmFUWHZTM0pXbk04WEl5cTF2VldYUTR0c2FR0gHPAUFVX3lxTE9NdzlheV85dG1UUUZxRFBuLWltbU9vUi1ZX2dJc05lUmJxdGxZN2xuWDlXUkFNSnJZVlJvN2FaZFhqdFgxdDhKalpsRjcwMEFLNkF3ZUZVdE9xNTVseFg1M0lzenlmNGh4NUU2MVBmYkFsWlVvQmt6UENiejVfTTR3VUgxWUFSOWkzZlpmSDVPYjRfdW0xWXZBaGlSSldTTzItRV9zY0RkcVZWTzMwSElWUjlxR25QMW5rUWFNT2MzajllSjVsbWpLS3J4blhzRQ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNaEQxUlNwdHN6MExTajJiODFUZFMwWUppZzJrdExzd1V4V1I3Zm5ULVV0cEZUMEVaeFBWTXZQb2ZNLVluY0ZBaGZQNmR5RzhHZi1CN3otRmdmbzhQMkVwMUQ0SXN6YWpHX1FRTzI3dVN6TzJCd0pFQXZ0RGJTX0FLa1E1TXZENGxvWW9zUVJXdktSandPSzJZOXd1dDV3dnljNmZic293?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPSUtWQ0tldk4tOTZtWHpOekNEQnZ0SzREV3ZXT05YOENLMmdybW9HbU5VaDhRU2I0M1RCT0pFZ0ZqZzRyZU8wak15VzZrc3JzTTNwUDUwbFFoc2gydDZVNFJ3anZBcDdveEJ1aTRLd2tSeWZUbW8wNXBfWV9HNWIxVWMxNExVbmJ4c0hzZ00zWHlxSjFRblhadmJXSUxaa3BlVUZ1R2Z5TUpGU2ZpY3c?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQQl9nNkNsMUtVbVpxT0VPTC10UGk3Y1pBSngxRHZ4WjJNdTJOVEJLbTE3clBLTXJURU5qZkU5N2NjcWx0Q285bzhYeURyalprQ010eDNrVF8tbkIzcTI3RGZPVjRsVEhIdFlfcEw3V1BGSEw2aE9hdGs4cEs1ZTlHcFgtMG1YQ3FNcVJ6blRrbTh4dw?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPWlJlcFlHWHlRVVpJa3NoeE9ET3JLR1hBRVoxektEamNIYlFQZzFpRTl1YVcwLUNHRnFzTUg5S3g0RlMtVFhCakpDb0J6RERpT2FqTHFXQmhxVENaanZkTkJYVkswRjI2dW12NE42ckt0RDBVcVo0dFFObzM4ajQwb0tOOXh4enh2TkNFS1dOVlI1bDFvdjhadURPUHY3SmlsdUM4bUFSNA?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPdEpJSEN3T3NhdzVNM2FDTVRKbVZBQWpma1A4SlI0dGFMNU9kLWliSzJ4RTVQVVc4anpYSXZMajBBbTVfOWRzY3JYckhmVzQ0SWE0TDBfeDAzUU84cjRrWHN6QjhTODZ3RnIyVl8wcUhWQXg1RFY2M1R2MWtoVHpFeDNzMjVvTEU1amg3Mjd4akJtUQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNRk8zcWViTVBYSlZkZE9EUGZUTUUtT1lfOTA4YXUxOEd3bUdmci15UDlIN2IwWEpodDdCX1IyZkMxUG5QOTVmZmxSNWdhZmJHUm51dUxmNDIyd25rQ0c1TnJlOW1sQlBiV0J4TnJzRWpVOU1EaDFGVE0zYVhQNkhhaXdNYnV2eEZIVzRJYmNDVGRpdWVqcElCejBucHc?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQVkZ6SmJ3cXhvQlN1aUFGVVpSNVUzM0J1UllkMEJETnRHSDlKX245UFFxQjNMc3dUYmhGMXhuMTJMQW1RN2Fqd1VDYS1NTDlZd3hOdjBtaTNoMF93aGFscjhMNHlBUFZHMzlHbTZhSkxFOUxWNmpmYU9WRG5TU0hVOFVQR0t5UV9keU1GVnFuM2NlLWxaRFppRl9zN20?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
