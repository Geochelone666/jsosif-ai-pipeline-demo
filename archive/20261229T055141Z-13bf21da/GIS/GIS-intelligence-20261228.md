# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T06:09:16.780926+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 15, 'rule': 4, 'ai': 7, 'unknown': 0, 'irrelevant': 4})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/GIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 15 unique headlines; 7 named publishers; 1 exact duplicates; 15 HTTPS source links; largest publisher share 26.67%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 31.3600 |
| Return 1D (%) | 1.3902 |
| Return 1W (%) | 4.2900 |
| Return 1M (%) | -12.5244 |
| Return YTD (%) | -27.9062 |
| Return 1Y (%) | -28.7490 |
| Annualized volatility (%) | 31.7571 |
| Beta vs SPY | -0.3454 |
| Max drawdown (%) | -35.6242 |
| Sharpe (rf=0) | -0.9089 |
| Downside deviation (rf=0, %) | 22.4209 |
| Sortino (rf=0) | -1.2874 |
| Historical VaR 95% (1D, %) | 3.0361 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.1727 |
| Tracking error vs SPY (%) | 37.8812 |
| P/E (trailing) | N/A |
| P/B | 1.99 |
| EV/EBITDA | 9.21 |
| Revenue growth (%) | -4.10 |
| Forward P/E (estimate) | 10.31 |
| Gross margin (%) | 32.82 |
| Operating margin (%) | 14.50 |
| Return on equity (%) | -5.20 |
| Free cash flow yield (%) | 4.82 |
| MA50 | 33.4148 |
| Close vs MA50 (%) | -6.1494 |
| MA200 | 34.4078 |
| Close vs MA200 (%) | -8.8578 |
| RSI (14, Wilder) | 43.9943 |
| MACD (12,26) | -0.9435 |
| MACD signal (9) | -0.9388 |
| MACD histogram | -0.0047 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 31.3600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.3902 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.2900 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -12.5244 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -27.9062 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -28.7490 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.7571 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.4209 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -1.2874 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0361 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1727 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.8812 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3454 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -35.6242 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.9089 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.3106 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 32.8240 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 14.5030 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -5.2010 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 4.8160 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.9943 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0047 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.1494 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -8.8578 -> Clearly below the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### General Mills (GIS) Stock Sees Fair Value Cut As Analysts Weigh Costs And Volume Pressure
- Summary: General Mills (GIS) Stock Sees Fair Value Cut As Analysts Weigh Costs And Volume Pressure
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQbUw0cWNtWVh1YkdZQ0M2bF9rTW9IcFN0cW03Y2FWZVQxUHRXMGpqMkNBNVdnNzlZd3YxdEU4VDBRalNWSENwSGRZNVYzLURpcnpKUDdyWVV0eEVzMXhzVkVmY1dreXdGbkJCaklmYXpGbVFhR2c0OGF4QWthOGRkOTdhMzhJckF4c3E5RUdTYzMyRTZJNWpHcg?oc=5>

### General Mills Gets a New CEO Jan. 1. Conagra’s New CEO Halved the Dividend in 6 Weeks
- Summary: General Mills Gets a New CEO Jan. 1. Conagra’s New CEO Halved the Dividend in 6 Weeks
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPcmRpZEVFNDFNWVN5enZ1cUp5RzFtLTFEZ01PTk5XZ3lrQ3BlckRHaW9EUUJaa2llSHY4S25iaGNiV1NPSFlUd3kxaDJ3X29TUFdDRlVSTl9KWlcyb1prM2VnWlNFVHR3dUF0Z2tpNEY4RkYyNERENVBTYlhzeEgwbTBfUG5QbDBUdkV4LVVnNktKdENiNHc?oc=5>

### GIS Stock Is Heading For A Fourth Straight Year Of Losses – But Analysts See Value Despite Margin Pressures
- Summary: GIS Stock Is Heading For A Fourth Straight Year Of Losses – But Analysts See Value Despite Margin Pressures
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxPTU9pQ2tUdVRmdVdLWFN5WEdwOFEzZUo1NlNfZ24xTjlfdk5EY0Ixd1hMdTlVY0RrM3lTeGxxTEd1bkNzTDVpY1p5VjNaX2dDblQtM05sQzJaWFdQVmZXdGZ0Y1FxMnA4bENUbjdIai1scEtyVHJvOXFVY1VHNllrUkZQaGtuN3dLNWp2b05UU2hmcm1XRUhxQndLSXR2bk0?oc=5>

### General Mills’ Earnings Beat Masks Cost Pressure As Progress Stalls, Analyst Says
- Summary: General Mills’ Earnings Beat Masks Cost Pressure As Progress Stalls, Analyst Says
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi6wFBVV95cUxPeVluZ0hhc0twRkFpYzROcnJudU5CRGp0Q3ZaLXpQSmlTLXBpb3lfdUVub0E0cTRvTWx5M3ZmMkdPWmRfaml3aFQ0WnVOYkpxcHg3d0lrUUVMbEl1QWNVd0xIT0NjbW5CSjdsMWdPd0pzMkd2ZVQ0SW1ONE1ENUNxcEJLSm5RZUtqS1RTTkloY3RrN3RZbWVSclJEa2NBWGU0eFNTc01CaHlVOEpMZTFnT0FKQ0IxWU9qV2hpVW45Zmx5ZkhPWkNZNlZfbEhHc3ZqVjlQc2FsLTQtS2lNbGtQMzNNNGtFaVdQWENR?oc=5>

### How Big Could General Mills Stock’s Next Fall Be?
- Summary: Speculation on potential decline of GIS stock, analyzing factors that could drive a future drop.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQSVY1cElpVm9OMVgwa3lLazFOZHpSdzlCd2QzS2pJVE1URW5mN2RSQTlFLUxpZDk2ZDVCMU9NdjVEazBQeDMtTk5WbWk4VFFTVl9lZUNMS3FvMUdMVGRxME9KcW5lYVQ0RHJpM2w3TXowdG9pT2VWR3pVZWp0alVkWlhaN01mN0ItMlQwaGxPcjBKOU1XQUNBQ3hxMWJhMFFPdmUwX2VobWdKbExj?oc=5>

### How Dividend Coverage Concerns At General Mills (GIS) Have Changed Its Investment Story
- Summary: General Mills faces dividend coverage worries, potentially affecting investor perception and future dividend sustainability.
- Date: 2026-12-26 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxPTzlwYkQzd01DOUo1N0VramFGcV85Q05KbzByYWd0X0Ntd2pTNloySUVRM0t4cC1nLXl1Y0hhUFFrblliLXFYY3JfbExKNkdnVzdyN0l1UDI2em5IR2NaR3h3cGlPZ19JcFN1UGlCdXA4QXpGUXlBN3NhTU1RQzVQQmtUNEVCVDg0U0pMZXJGdGl1cGJTemZtaEV1WXpjMnVfVmZlVnUycHl3T1NMMlY2cnJQbjFXekVVRXN3bXdZRkdaenlCT1BOX181Z2I5cG9pNUx4MWRMdEZ3d9IB3wFBVV95cUxPY18xNHVfdHp1UldzUk5zWHp6SFFMSzJCVFBVM0x3MFNVRjFyc1IzeEI3bWY1Yk9vM3Bac0RGQUU2T21Dc3JhY04xNm5KVjEzLXlwYndOVEltTkp6dktaQzBlQ2hqdGNDeXF0Z2l2aDZRbExfV3NXcl9FUjQ5Nkw1dGoxcWNUenhiUFdJWmVWQ3p4VUU4dFFaSUtHdEhhT2FLa0g2THd3eEF0cWRTd2tDR0dWWmg1aW9HRklKWFl2RTliWFN6dkpfZ0hVSEtuX2JLSjB1TkdRcGFwazF4dFdV?oc=5>

### A 74-Year-Old Who Bought General Mills in 2009 Just Watched the Stock Fall All the Way Back to His Price. His Dividends Have Paid Him Back Every Dollar, and the CFO Named What Would Put the Check at Risk
- Summary: Dividends have fully paid back investor; CFO warns of potential risk to payouts.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.88
- Sources: <https://news.google.com/rss/articles/CBMi3wJBVV95cUxPa3dPQmhMTm1iY19QMXQ4eGdKMEtMdTR2bkNaQnEwdVVxVUd0dkpDajB0bzFfQ0hLOTE2NllqazlxeXdDNnRNNmo0aVhMcXhUWHI0U01VSXJjdzVHZTBJaGdRRDB4NTAtMFpNUmJIcFl5djBFWjFBa1BZM1BEZFpTeWh6THVFcEF6eS1Jb1p6bnljTllWbE5mNzNob2pWTXpFaWJlc3Vjd2VfZzRwMEw5aFJHYXJuOGxNdVVNNC1HRDQ2b1pOV0hKX3FnWkVPcnZrVDdHM2p3SHBVblQ4RUNyaU1lUEt5SF9VVUZkLVl5OEpkVTJPWmZyZWlnVUdhRGhUXzlNNm9uMVh2R0ZLU2ZxaHVrNlRVRmIzeHVkd1RMbjZsTHRVVHpyUUtrX25uSlhJclNVRjJfWXdPWmFCQS1aY0QxaHR0eUpud0EwYkhydVBfelNOS3FuY2VXOVdqeE0?oc=5>

### Better Dividend Stock: Procter & Gamble vs. General Mills
- Summary: Comparison of dividend yields and stability between P&G and General Mills, highlighting P&G as a more attractive dividend stock.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQZjZ1QmdKYTFlOVEzbENwOFdkR2t0WjJ4S1NXSjhoTXIyWnJhM3NiX3dMTWxHeUZHcjQ2c1FVUFNucUowclJVWVZCU2MtMXFucVZkcHVYbGIzT1RxLTlFMVZTSlAxYUtFY0wtNHNmTG52bVo4S055QlY1RURXUmNhak1Zd3JTZw?oc=5>

### General Mills (GIS) Stock May Be Reasonable After CMO Appointment
- Summary: CMO appointment may stabilize stock, indicating management confidence.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOS1RTSW1DTXh3Q0NORmZINnQ5cmlSZTI5R0hqa2g0cFEtMmg5dnlnZWtRWEQ0VHI0NGRkalVfR2tGckUyVTNndG9CSF9FcWx6QmJWR2o4N2lyaXlxUUJtZFVJeExRR0VVX3ktVzNDdVkyYUl4QTdtVkp6YzZIeWhPWkg2M1U1ODlFUFNNMHZUa2dwclg5MmlZ?oc=5>

## RISKS

### General Mills Has Fallen 35% in a Year. What Will It Take to Get GIS Stock Back to $47?
- Summary: Examines causes of GIS's 35% decline and what is needed to recover to $47.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxQOVRlaTE2WDIxcUV3UnIwdUlPQUZZMDBtU3g0Z2I5aVdOeXl0Zkx5R1dEQXNBQ2JwUThvMTJvOUJ3eXRkZlVLa09qZGdlcE9aOXZWNERDMWpWNnJqRnJvOWRDdnZqdHdILThXQmd6ZDRYY21Wc3MtRUFGTk5SNmstTHdjb1VaSGIxdTJ3UGdJZmhUdHM1S0ZpcGpMRXhpSV9GSl9GMEVxSERuaEp6TUE?oc=5>

### Is General Mills Stock Still Worth Owning After Earnings?
- Summary: Post-earnings uncertainty could affect GIS stock valuation, raising concerns about future performance.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxOb0RWbFh2aUstQzFvNkJmc2R1UDlDNDRZY2dFQkhkQjFZMmwzVnRRTmRmcW5fTjRLY2JtWk5uMl9nN1dKQVBpaXJXYUNZRldZa2JGUTdrczh5dERMX2dxTTJ6VGJ4M1NEOHR5VTlKXzAwemV1U3Y3ZWI3dFBFNEc5T1doRlFsVXJ2bHh1Y0k3YVFTOFRyX0t2S25ObjhaNEZ4VEQzTUtzRTFMTjFaTFlsNmtCdHdObmc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **1.99** | **9.21** | **-4.10** | **16,774,154,240.00 USD** | **-28.75** |
| KHC | N/A | 0.81 | 8.40 | -2.00 | 29,134,032,896.00 USD | 8.98 |
| CPB | 22.16 | 1.65 | 9.19 | -1.30 | 6,360,621,056.00 USD | -19.57 |
| SJM | 59.42 | 2.37 | 9.59 | -2.00 | 13,980,681,216.00 USD | 36.35 |

Peers fetched as_of: 2026-12-28; GIS reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-28

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-12-17
- Revenue (latest available single quarter): 4,659,900,000.00 USD; period 2026-08-31/2026-11-29; fiscal year/reporting period 2027/Q2
- Net income (latest available single quarter): 843,600,000.00 USD; period 2026-08-31/2026-11-29; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/40704/000162828026080045/gis-20261129.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimAFBVV95cUxQbUw0cWNtWVh1YkdZQ0M2bF9rTW9IcFN0cW03Y2FWZVQxUHRXMGpqMkNBNVdnNzlZd3YxdEU4VDBRalNWSENwSGRZNVYzLURpcnpKUDdyWVV0eEVzMXhzVkVmY1dreXdGbkJCaklmYXpGbVFhR2c0OGF4QWthOGRkOTdhMzhJckF4c3E5RUdTYzMyRTZJNWpHcg?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPcmRpZEVFNDFNWVN5enZ1cUp5RzFtLTFEZ01PTk5XZ3lrQ3BlckRHaW9EUUJaa2llSHY4S25iaGNiV1NPSFlUd3kxaDJ3X29TUFdDRlVSTl9KWlcyb1prM2VnWlNFVHR3dUF0Z2tpNEY4RkYyNERENVBTYlhzeEgwbTBfUG5QbDBUdkV4LVVnNktKdENiNHc?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPTU9pQ2tUdVRmdVdLWFN5WEdwOFEzZUo1NlNfZ24xTjlfdk5EY0Ixd1hMdTlVY0RrM3lTeGxxTEd1bkNzTDVpY1p5VjNaX2dDblQtM05sQzJaWFdQVmZXdGZ0Y1FxMnA4bENUbjdIai1scEtyVHJvOXFVY1VHNllrUkZQaGtuN3dLNWp2b05UU2hmcm1XRUhxQndLSXR2bk0?oc=5
- https://news.google.com/rss/articles/CBMi-gFBVV95cUxPeTVRUGdvcXc5eXdQdk5XWko5T1g2U19GZ2kyU1RHd0ZIM3c5ZElXcXRzSDZHbDlfZlVzSXZ1bWlLVzhOejhMWG1zTmtIc19uZGtZVUljMjE4S0NJeTU3Sy14M0pIR1FLc0syenc0SXJNZGQ2bC12YzYtZHlKVDNhRHNWR0plTGlzdUJGLUFJWWx6MTY5THhTSzRQaUNhcGtLeTRMVGw1QWE1WHlld0RFT2RLN0JETVdpTV9WanF3U3Jfa0daT1VNYmVtTklaYlRzMnEtc2VEdi1mU2IxeHpEc2RRNmJhN3A1QVJLYlp0MjhlQVUzYUczaXBB?oc=5
- https://news.google.com/rss/articles/CBMi6wFBVV95cUxPeVluZ0hhc0twRkFpYzROcnJudU5CRGp0Q3ZaLXpQSmlTLXBpb3lfdUVub0E0cTRvTWx5M3ZmMkdPWmRfaml3aFQ0WnVOYkpxcHg3d0lrUUVMbEl1QWNVd0xIT0NjbW5CSjdsMWdPd0pzMkd2ZVQ0SW1ONE1ENUNxcEJLSm5RZUtqS1RTTkloY3RrN3RZbWVSclJEa2NBWGU0eFNTc01CaHlVOEpMZTFnT0FKQ0IxWU9qV2hpVW45Zmx5ZkhPWkNZNlZfbEhHc3ZqVjlQc2FsLTQtS2lNbGtQMzNNNGtFaVdQWENR?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQSVY1cElpVm9OMVgwa3lLazFOZHpSdzlCd2QzS2pJVE1URW5mN2RSQTlFLUxpZDk2ZDVCMU9NdjVEazBQeDMtTk5WbWk4VFFTVl9lZUNMS3FvMUdMVGRxME9KcW5lYVQ0RHJpM2w3TXowdG9pT2VWR3pVZWp0alVkWlhaN01mN0ItMlQwaGxPcjBKOU1XQUNBQ3hxMWJhMFFPdmUwX2VobWdKbExj?oc=5
- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPTzlwYkQzd01DOUo1N0VramFGcV85Q05KbzByYWd0X0Ntd2pTNloySUVRM0t4cC1nLXl1Y0hhUFFrblliLXFYY3JfbExKNkdnVzdyN0l1UDI2em5IR2NaR3h3cGlPZ19JcFN1UGlCdXA4QXpGUXlBN3NhTU1RQzVQQmtUNEVCVDg0U0pMZXJGdGl1cGJTemZtaEV1WXpjMnVfVmZlVnUycHl3T1NMMlY2cnJQbjFXekVVRXN3bXdZRkdaenlCT1BOX181Z2I5cG9pNUx4MWRMdEZ3d9IB3wFBVV95cUxPY18xNHVfdHp1UldzUk5zWHp6SFFMSzJCVFBVM0x3MFNVRjFyc1IzeEI3bWY1Yk9vM3Bac0RGQUU2T21Dc3JhY04xNm5KVjEzLXlwYndOVEltTkp6dktaQzBlQ2hqdGNDeXF0Z2l2aDZRbExfV3NXcl9FUjQ5Nkw1dGoxcWNUenhiUFdJWmVWQ3p4VUU4dFFaSUtHdEhhT2FLa0g2THd3eEF0cWRTd2tDR0dWWmg1aW9HRklKWFl2RTliWFN6dkpfZ0hVSEtuX2JLSjB1TkdRcGFwazF4dFdV?oc=5
- https://news.google.com/rss/articles/CBMi3wJBVV95cUxPa3dPQmhMTm1iY19QMXQ4eGdKMEtMdTR2bkNaQnEwdVVxVUd0dkpDajB0bzFfQ0hLOTE2NllqazlxeXdDNnRNNmo0aVhMcXhUWHI0U01VSXJjdzVHZTBJaGdRRDB4NTAtMFpNUmJIcFl5djBFWjFBa1BZM1BEZFpTeWh6THVFcEF6eS1Jb1p6bnljTllWbE5mNzNob2pWTXpFaWJlc3Vjd2VfZzRwMEw5aFJHYXJuOGxNdVVNNC1HRDQ2b1pOV0hKX3FnWkVPcnZrVDdHM2p3SHBVblQ4RUNyaU1lUEt5SF9VVUZkLVl5OEpkVTJPWmZyZWlnVUdhRGhUXzlNNm9uMVh2R0ZLU2ZxaHVrNlRVRmIzeHVkd1RMbjZsTHRVVHpyUUtrX25uSlhJclNVRjJfWXdPWmFCQS1aY0QxaHR0eUpud0EwYkhydVBfelNOS3FuY2VXOVdqeE0?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQZjZ1QmdKYTFlOVEzbENwOFdkR2t0WjJ4S1NXSjhoTXIyWnJhM3NiX3dMTWxHeUZHcjQ2c1FVUFNucUowclJVWVZCU2MtMXFucVZkcHVYbGIzT1RxLTlFMVZTSlAxYUtFY0wtNHNmTG52bVo4S055QlY1RURXUmNhak1Zd3JTZw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOS1RTSW1DTXh3Q0NORmZINnQ5cmlSZTI5R0hqa2g0cFEtMmg5dnlnZWtRWEQ0VHI0NGRkalVfR2tGckUyVTNndG9CSF9FcWx6QmJWR2o4N2lyaXlxUUJtZFVJeExRR0VVX3ktVzNDdVkyYUl4QTdtVkp6YzZIeWhPWkg2M1U1ODlFUFNNMHZUa2dwclg5MmlZ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxQOVRlaTE2WDIxcUV3UnIwdUlPQUZZMDBtU3g0Z2I5aVdOeXl0Zkx5R1dEQXNBQ2JwUThvMTJvOUJ3eXRkZlVLa09qZGdlcE9aOXZWNERDMWpWNnJqRnJvOWRDdnZqdHdILThXQmd6ZDRYY21Wc3MtRUFGTk5SNmstTHdjb1VaSGIxdTJ3UGdJZmhUdHM1S0ZpcGpMRXhpSV9GSl9GMEVxSERuaEp6TUE?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxOb0RWbFh2aUstQzFvNkJmc2R1UDlDNDRZY2dFQkhkQjFZMmwzVnRRTmRmcW5fTjRLY2JtWk5uMl9nN1dKQVBpaXJXYUNZRldZa2JGUTdrczh5dERMX2dxTTJ6VGJ4M1NEOHR5VTlKXzAwemV1U3Y3ZWI3dFBFNEc5T1doRlFsVXJ2bHh1Y0k3YVFTOFRyX0t2S25ObjhaNEZ4VEQzTUtzRTFMTjFaTFlsNmtCdHdObmc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
