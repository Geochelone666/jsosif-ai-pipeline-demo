# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-09**
- Market data as_of: **2026-12-09**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-09**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-10T13:12:02.021775+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 5, 'ai': 14, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261209T093044Z-532e7f5b/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-03

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 22.3300 |
| Return 1D (%) | -2.4465 |
| Return 1W (%) | -3.1236 |
| Return 1M (%) | 2.4312 |
| Return YTD (%) | -5.8155 |
| Return 1Y (%) | -4.5474 |
| Annualized volatility (%) | 28.8201 |
| Beta vs SPY | -0.3236 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | -0.0167 |
| Downside deviation (rf=0, %) | 21.9903 |
| Sortino (rf=0) | -0.0218 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1698 |
| Tracking error vs SPY (%) | 34.7481 |
| P/E (trailing) | 12.27 |
| P/B | 1.41 |
| EV/EBITDA | 7.36 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.62 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.95 |
| MA50 | 22.5426 |
| Close vs MA50 (%) | -0.9430 |
| MA200 | 24.0455 |
| Close vs MA200 (%) | -7.1345 |
| RSI (14, Wilder) | 45.6117 |
| MACD (12,26) | 0.1153 |
| MACD signal (9) | 0.0954 |
| MACD histogram | 0.0199 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 299, 'SPY': 299}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 22.3300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.4465 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.1236 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.4312 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.8155 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.5474 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.8201 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9903 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0218 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1698 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.7481 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3236 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0167 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.6184 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.9519 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.2692 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.6117 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.0199 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.9430 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -7.1345 -> Clearly below the moving-average trend level.

## TAILWINDS

### AT&T’s CEO Just Sparked a Rally in Comcast and Charter Stock
- Summary: AT&T’s CEO Just Sparked a Rally in Comcast and Charter Stock
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPTXNuSm1rSkVXSjFObWc0Sy05ZDMwVHdLbFF3d1BzcHNCZVM4YU8ySm9jT01jdXRqdUVTNE9Sc3p1ZFRnWGVFNXBOVnhnQjZfWnB6Tk5weGEzb0ZhdktlaWdFWGZBek81ZGlXS2NvQ2Jud19BRHVnaDg3aEFkaVRGM0Rqb0VjdGR4aUpxMnNOWUNzbkRVR2JVZXBlWnBBWTJ6N3lvbQ?oc=5>

### Verizon, T-Mobile, and AT&T: telecom stock picks amid SpaceX competition fears
- Summary: Analyst picks highlight AT&T as a favorable investment amid SpaceX competition concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOSG1OQ0pybXFRNzA5Zld6V25iLVlUeXhtVlR4X1F0OWVFbHBaMU53d28yR3p6dkxRNklFX0V2U1VVNUFQZlN1SDZ5R1BqZm91SmxWcDZ5bFR3SE1hN256SnNQd29MMUtGdEVESjNZbHZNMzgwSXNWZXBKRndmV0x1aGZGSGZWekVzYV8tdjFMUHY1VHFCS3EzZHNLdThSbVc0S0dKZE5zcEQ0TnU3dWlwdmZROGJkandxdTQ3V1RyVVdRMDNSRzJRZHA5a2lDdnJP?oc=5>

### T Stock Falls 3% Overnight: AT&T Sees A Strong Q4 For Phone And Internet Additions, But One Fiber Metric Has Bears Watching
- Summary: AT&T projects strong Q4 phone and internet additions, though a fiber metric concerns investors.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAJBVV95cUxNLXZJLWJib1Z3MTlFTnQ3VDZ0SGZfNDNodmpCTURBY1J5NERRd0NVNzBVT2tyMzZneFZGZEpwQk5zV0lkRHFvRGZ0ck95THQyNEF0cGRjaTlldzZxOGVJWlNya0FoYk9ROGE4N001MXcteTZGT1pQaG11cnVZNHlNNkNMQjJVdlhpQzczbWxyZ09paTM3ZVVXejJua1k1TF9NNkkyM09pcGtKNnRIem5hTEJ3RVo4UWNZNThaWVVnM0t6NjRHUTNOTXY2YmpPTnpXTjdZdG5fQ3FhVG1DcTVVV0RYSlBhb3dKVDFrUklDWXQxa0YzZU1uZXRXNk9mTDRXWlMyaGpGOTdWajFJ?oc=5>

### AT&T: Improving Growth Prospects And An Attractive Valuation (NYSE:T)
- Summary: AT&T’s growth outlook and valuation are deemed attractive by analysts.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPNWJVUXUtTFNaM3JXZ1ZJTy1GZ0pmTWNmclNoWktVTkgzVFpTZDQxMWpUZ01GOHlmWDBfZHdRZ1hqZlJScm9KMGF3SV9GYkVkMnNoemt5ZzRZVDhhalFiRGpkdkNxd0ViQmx1UFBvb2Z6YWw5eWFyV2ZFNE1ua25tNVdCbklzM3JiVTk3MHZ4T0x0UWRfMnl1R1pYRFVCYllfTXR3Y0hmWQ?oc=5>

## HEADWINDS

### AT&T Stock Is Down, Charter Is Up. Cable Isn’t as ‘Broken’ as Feared.
- Summary: AT&T Stock Is Down, Charter Is Up. Cable Isn’t as ‘Broken’ as Feared.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOQkJyNE80MmtHN0R5a2dsQUhFX0kwTnlaSlFxWV84TnFQQlNJd0dVdWg1eDBFN25kRktUSnJPVGpWYjlDY09DVEZPTzN2UGU4anA0ckcweGNvMXRiUGt5ZlFNQy1MZW9WT3NPUzk1M0Nxa04tNnZROTBSb0tkOUVyMlVHQVpONlB4cGRrTG5OUEJNd05xLUYwRDNsd1BtZ2hH?oc=5>

### AT&T stock sinks despite improved outlook and shareholder return plan
- Summary: AT&T stock sinks despite improved outlook and shareholder return plan
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQcDZaOHhlaC1aNlhib1Fud0RFSmQ1R3dSd29WUWY4VWtKUUdORU9jeGlUNE5ldFQzRU5aZmhkZFpxbnVOS1JyaHlaMEg0U3BiUVRWb1hUUmw0d1p6cF94UG1jT3RwSm50V0Jna2dWUEh3ZlZGNXhIYURjZVpZa2cwWUFDNkJSNDBtOEFNZFdmbzM3UnFka19ua29QdW5jLWtuSWE2ejdkbEQycUx0dHFRVm9ZaGlERndMR2F4LUF3TGh3cWhp?oc=5>

### AT&T CEO Acknowledges Weaker Q4 Fiber Growth, Expects Better Volumes After Pricing Changes — T Stock Slides
- Summary: AT&T CEO Acknowledges Weaker Q4 Fiber Growth, Expects Better Volumes After Pricing Changes — T Stock Slides
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQMU5Hb2oyNy11aV9lbzhteEZaNEowY1Q3enhhSGVzdmRma0VpRjhOZ1VLRS1YSjVWMTUtamtscEEzclc0VXhzNGJ5U3VNTFQ1QnQwdElISFF0Z21oZEVYNUF0cGladXYycFJrZnZxaUdidTRxWjlKWGhUY1RmOVhMaGJaaF9SMllfbF9pOWZWVzBZWWNOamR5NA?oc=5>

### AT&T Stock Falls as Fiber Slowdown Overshadows Higher Profit Outlook
- Summary: Fiber slowdown dampens profit outlook, causing stock decline.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPc2Y5YURabnFCd2k0NU5VTlN4MWRfVHM2SHRtVVFFWExEWWdVX1RwNzRMWTc2SlN6R21zV3BhUFlGTU1ibnA4Ni1SR2tnUkVGMkNOUzVFLThvekduaWZwbldYSFNVeWNhNEVyREdPcmk2N0RZakpwSDEwVW9FTGtWTGJUVmFEY3k1SWxIcFRBYVdkZUsycGlNdEZ0VWlsQUgyLU9pbTV5NUpIcEt4N1hZckJIZHNFcl90TzUzVExxT1p2VXRMNU9F?oc=5>

## CATALYSTS

### AT&T (T) Renews U.S. Soccer Deal On A Narrative That Sees Shares Below Fair Value
- Summary: AT&T (T) Renews U.S. Soccer Deal On A Narrative That Sees Shares Below Fair Value
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxQQVZtQ0RpX3VqWmI3SEhWU2lXYTUya1l0LTNVcWFTdTdCOENrYUV2RVVScXZlWVZGdTBjblRlc0NUX2hnVzgzQjZVQkJ0blVBX3JFSHU2WFFXV2t5MkM3WGRaaE1kbk5DLUpmakhlZ2lvcFh2Q3c1NjkzUEk2LVRpYnRnUW91bk44ZnVLOQ?oc=5>

### What Could Go Wrong For AT&T Stock?
- Summary: Analysis of potential risks to AT&T’s stock performance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNcUNCLV81djEwU1R2T0RKTTBJcVBvbjVrZHlZamhkc3B0RWh0S2xseTJSSm04c1FNSHBDaDBUVEsySk1aYW1KWjZITlIxTzBzcmdmUDY3MVUwcTAxX3JoaThMVG5fYjNOSVF0SVF6dmYwYXRVVDJ1X05ESHRvN1kxZURZY2UwQmdIQWMzcWVQRmxPaVl5SHFFUmVB?oc=5>

### Why Is AT&T Stock Trading Lower Today? - AT&T (NYSE:T)
- Summary: AT&T shares dip today, reflecting market concerns.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPcHlQcTZGTWZtcXFaTlMyZHZ6TVYyZ2dRXzlrLVBnN3NjSUNiNzBmNmo3aF9LMU9qcjdCb0MxblpqVWtyeGlOV2V3MWwtT0Z2bkEzRndESkRQamxveDd5MjRJZndBTUpKLWZkNXdvbV9lWU1WbnVSVDRHNEw4YlhpV3ZMM2p0dkpHWWdEcnRoSllENXEtOHU2S3RpaXFCS2d1RXhBTllSVXVIT1BvQmc?oc=5>

### Stock Market Today, Dec. 8: AT&T Holds Steady After Raising 2026 Adjusted EBITDA Growth Outlook
- Summary: AT&T raises 2026 EBITDA outlook, keeping stock steady.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxQMEhpdzZyUHgtX3R1bEhGYVZDTHdjZURsNTVWMUEwWGVhZ28yZWtGamZWNXdCT3pWelNXYVZNUnFlSTZlY2pwc2NON2hSRmxYdlAxNERyQk0yam1ENkxBZFRtVVZrekxWdHJKbko2UmdlaTlpRWliMmxHcHJ0NjVGTmpRR3BWM0p0dFE4alJhdkhiV25uT1FyVVFYM0NfSERCbzRGeDRpU1hRRWRuMS1Nc3BNeE9PYURsbzFOcUVLaFFEUjFSNEF0dFV0YkEya3ZxcHZjRnFIaDJGMDczUlNTS3V1NkZrbkU?oc=5>

### Why AT&T (T) Stock Is Down Today
- Summary: AT&T stock falls today amid market volatility.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMie0FVX3lxTE91Qnh6akZUQVdhSnpHTi0tWWtQWXRSdTBOLU1EU1I2d09wMjFWOWNPX2U1VUhYbUVyV0U5MFJzalN3ZGFFYjVOVzIxWGhUTFczdGo4TVVrZXYzZ05mLUlXV1FwdFFpaTJiTXVQNTVPaEg3MGFoTkxyY3ROdw?oc=5>

### AT&T CEO predicts one or two more major telecom deals, sees further industry consolidation
- Summary: CEO foresees additional telecom deals, boosting consolidation outlook.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQZlNsM1ZwZVRoSXdtTjU0b0JiOXZMNEY1YjlCY1JpRVpkSjA4Qmk1OTRRWWZZVUs4azhCYzBQM3FWOTZvWF9CLU15Wko1REZqZGdQbmY2eXk1T0ZtTGdmZE8tYmR5SDB0QUlGZW9KNVA1SVBrbkF6a3psSGktUWNxU0JDUHBxRjYzUTNvdV9LZExlclJTVmRGZXRhSVdQOEtKRnhLc1VLcjFhNXdCUlozc0t1RTdkdDFGd0doaTgzNDRWeWJSY3JlQm5JYw?oc=5>

### AT&T (T) Stock Drops Despite Market Gains: Important Facts to Note
- Summary: AT&T shares fell despite broader market gains, indicating potential concerns among investors.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOUmpvQmkyYlprWWo1THlPZzFVOFdjcnZkMnR2Q09hMHpxR1IxT204LXpWdlZIMnBpTkFhRUk1TGlwbVJ0eDVyOVJTUnFuOGVQWVdZZXkwd3dOM3FrV1JXZjVCdjRrTmUtMXJMQ29Zb05QdDdkSTZ0TVZraG4zZ0pxTnlGcldyTFU4Y3NnNWV0UTNqQQ?oc=5>

### Free Cash Flow Outlook Could Be A Game Changer For AT&T Stock (T)
- Summary: AT&T's free cash flow outlook may significantly influence future stock performance.
- Date: 2026-12-05 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcGMzczhVN09GSk9qTWFrRlBmMzhUWHBOS1ZSN1JCS0l2a0xyZDVSMjh5dEFLQWEwdUtwVjdkUExVb0NROEdmR1hIRmhIMUJUSXVXQlN6YllKdVp6Qm9Venp5SnJpcFlzMDRULTA2ZmVsVklpR2hUbDVFOUVrVDNMWmZOaU9sUXdQUmhXcWdiVk1PUEk2OTdUWA?oc=5>

### Here is What to Know Beyond Why AT&T Inc. (T) is a Trending Stock
- Summary: Overview of factors contributing to AT&T's current popularity among investors.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQMnBramY2TG5YNi1GX2MxdTVFUW9qaVZ3ZWtyNVAwNFU3U2dGejViY3dmaFFjT0xkTUc2UWQ4Qml2UjNUZ1JpNnJhbzNmdERqOGpiN0RqSXAwR2hfZDBjQnF3emZFcDhETnRFMXFoTnRJVlJGRXFUalczdnhHZnM0X3R6SW5BYkJWV3JFUG15UQ?oc=5>

### T: AT&T Inc. filed SEC Form 8-K: Leadership Update, Financial Statements and Exhibits
- Summary: AT&T filed an 8-K reporting leadership changes and financial statements.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxQWnQ2Q2pSUkdrUExoZk81QkpXZVRORXROLTNkcFM2SExOazJjYXoyRGR3M21na28wMjA1WlBHaFZpSlVvVFEwUVliNVBDYnI1UUt1OWQ3ck0tNDRtRlZqYUFERUtOQjU1MGtEWnB4Z1NPWFF1TURIbnAxOHpwWVo4TU1LSGJYQnpGYWNydWtsaFZJeHBzS21sbTBzazdCR20yN0NhUk9CRmNFOUww?oc=5>

## RISKS

### AT&T Chief Executive Stankey Predicts Industry M&A. Could Comcast Be In Play?
- Summary: CEO hints at possible M&A activity, raising uncertainty.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPRWN2TWNzcVpKbWp2bS12eDBjaGM1UVV4NTBmd0dGVmQzVTVaRHFMM1Fhc2dJbVBmZzhsLWNuZUotWFFRb2YzU3Utc2VobGp4dTdjWUVjM3Y0MGt1ZUk3elpKTnc1cW5jcGFMX2Y2NVhkM2dTZkt1NzhrUkw2SlQ0cmFDN01LbkpINXpmTnpLS0daRkx4VjhMYkxrTTJPVC14ZHc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.27** | **1.41** | **7.36** | **5.30** | **150,425,452,544.00 USD** | **-4.55** |
| VZ | 12.28 | 1.89 | 7.54 | 1.50 | 200,598,568,960.00 USD | 28.60 |
| TMUS | 15.95 | 3.08 | 8.09 | 7.40 | 172,820,316,160.00 USD | -17.09 |
| BCE | 11.57 | 1.34 | 7.36 | 2.20 | 19,956,051,968.00 USD | -2.60 |

Peers fetched as_of: 2026-12-09; T reuses existing data (market data as_of: 2026-12-09); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-09

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMipAFBVV95cUxPTXNuSm1rSkVXSjFObWc0Sy05ZDMwVHdLbFF3d1BzcHNCZVM4YU8ySm9jT01jdXRqdUVTNE9Sc3p1ZFRnWGVFNXBOVnhnQjZfWnB6Tk5weGEzb0ZhdktlaWdFWGZBek81ZGlXS2NvQ2Jud19BRHVnaDg3aEFkaVRGM0Rqb0VjdGR4aUpxMnNOWUNzbkRVR2JVZXBlWnBBWTJ6N3lvbQ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPTjhzR09pYjZjX05uWnYxQThtSFEwZWxIRlhNSkdwcUpPaWU5SWpMcW5KQmlRamtIaThqTmthM253NkZoQVBWUjNWOUh2ZzNwcHd2UEhyNzVwT1JneDBkR1dnSHYycnBYMXFFSy1NRXhVbnZtZGJtbVo0b3BtRktLWmEtTWxUbWhzbTFCeUYyWjlMTDQ?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOSG1OQ0pybXFRNzA5Zld6V25iLVlUeXhtVlR4X1F0OWVFbHBaMU53d28yR3p6dkxRNklFX0V2U1VVNUFQZlN1SDZ5R1BqZm91SmxWcDZ5bFR3SE1hN256SnNQd29MMUtGdEVESjNZbHZNMzgwSXNWZXBKRndmV0x1aGZGSGZWekVzYV8tdjFMUHY1VHFCS3EzZHNLdThSbVc0S0dKZE5zcEQ0TnU3dWlwdmZROGJkandxdTQ3V1RyVVdRMDNSRzJRZHA5a2lDdnJP?oc=5
- https://news.google.com/rss/articles/CBMijAJBVV95cUxNLXZJLWJib1Z3MTlFTnQ3VDZ0SGZfNDNodmpCTURBY1J5NERRd0NVNzBVT2tyMzZneFZGZEpwQk5zV0lkRHFvRGZ0ck95THQyNEF0cGRjaTlldzZxOGVJWlNya0FoYk9ROGE4N001MXcteTZGT1pQaG11cnVZNHlNNkNMQjJVdlhpQzczbWxyZ09paTM3ZVVXejJua1k1TF9NNkkyM09pcGtKNnRIem5hTEJ3RVo4UWNZNThaWVVnM0t6NjRHUTNOTXY2YmpPTnpXTjdZdG5fQ3FhVG1DcTVVV0RYSlBhb3dKVDFrUklDWXQxa0YzZU1uZXRXNk9mTDRXWlMyaGpGOTdWajFJ?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPNWJVUXUtTFNaM3JXZ1ZJTy1GZ0pmTWNmclNoWktVTkgzVFpTZDQxMWpUZ01GOHlmWDBfZHdRZ1hqZlJScm9KMGF3SV9GYkVkMnNoemt5ZzRZVDhhalFiRGpkdkNxd0ViQmx1UFBvb2Z6YWw5eWFyV2ZFNE1ua25tNVdCbklzM3JiVTk3MHZ4T0x0UWRfMnl1R1pYRFVCYllfTXR3Y0hmWQ?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOQkJyNE80MmtHN0R5a2dsQUhFX0kwTnlaSlFxWV84TnFQQlNJd0dVdWg1eDBFN25kRktUSnJPVGpWYjlDY09DVEZPTzN2UGU4anA0ckcweGNvMXRiUGt5ZlFNQy1MZW9WT3NPUzk1M0Nxa04tNnZROTBSb0tkOUVyMlVHQVpONlB4cGRrTG5OUEJNd05xLUYwRDNsd1BtZ2hH?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQcDZaOHhlaC1aNlhib1Fud0RFSmQ1R3dSd29WUWY4VWtKUUdORU9jeGlUNE5ldFQzRU5aZmhkZFpxbnVOS1JyaHlaMEg0U3BiUVRWb1hUUmw0d1p6cF94UG1jT3RwSm50V0Jna2dWUEh3ZlZGNXhIYURjZVpZa2cwWUFDNkJSNDBtOEFNZFdmbzM3UnFka19ua29QdW5jLWtuSWE2ejdkbEQycUx0dHFRVm9ZaGlERndMR2F4LUF3TGh3cWhp?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQMU5Hb2oyNy11aV9lbzhteEZaNEowY1Q3enhhSGVzdmRma0VpRjhOZ1VLRS1YSjVWMTUtamtscEEzclc0VXhzNGJ5U3VNTFQ1QnQwdElISFF0Z21oZEVYNUF0cGladXYycFJrZnZxaUdidTRxWjlKWGhUY1RmOVhMaGJaaF9SMllfbF9pOWZWVzBZWWNOamR5NA?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPc2Y5YURabnFCd2k0NU5VTlN4MWRfVHM2SHRtVVFFWExEWWdVX1RwNzRMWTc2SlN6R21zV3BhUFlGTU1ibnA4Ni1SR2tnUkVGMkNOUzVFLThvekduaWZwbldYSFNVeWNhNEVyREdPcmk2N0RZakpwSDEwVW9FTGtWTGJUVmFEY3k1SWxIcFRBYVdkZUsycGlNdEZ0VWlsQUgyLU9pbTV5NUpIcEt4N1hZckJIZHNFcl90TzUzVExxT1p2VXRMNU9F?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxQQVZtQ0RpX3VqWmI3SEhWU2lXYTUya1l0LTNVcWFTdTdCOENrYUV2RVVScXZlWVZGdTBjblRlc0NUX2hnVzgzQjZVQkJ0blVBX3JFSHU2WFFXV2t5MkM3WGRaaE1kbk5DLUpmakhlZ2lvcFh2Q3c1NjkzUEk2LVRpYnRnUW91bk44ZnVLOQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNcUNCLV81djEwU1R2T0RKTTBJcVBvbjVrZHlZamhkc3B0RWh0S2xseTJSSm04c1FNSHBDaDBUVEsySk1aYW1KWjZITlIxTzBzcmdmUDY3MVUwcTAxX3JoaThMVG5fYjNOSVF0SVF6dmYwYXRVVDJ1X05ESHRvN1kxZURZY2UwQmdIQWMzcWVQRmxPaVl5SHFFUmVB?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPcHlQcTZGTWZtcXFaTlMyZHZ6TVYyZ2dRXzlrLVBnN3NjSUNiNzBmNmo3aF9LMU9qcjdCb0MxblpqVWtyeGlOV2V3MWwtT0Z2bkEzRndESkRQamxveDd5MjRJZndBTUpKLWZkNXdvbV9lWU1WbnVSVDRHNEw4YlhpV3ZMM2p0dkpHWWdEcnRoSllENXEtOHU2S3RpaXFCS2d1RXhBTllSVXVIT1BvQmc?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxQMEhpdzZyUHgtX3R1bEhGYVZDTHdjZURsNTVWMUEwWGVhZ28yZWtGamZWNXdCT3pWelNXYVZNUnFlSTZlY2pwc2NON2hSRmxYdlAxNERyQk0yam1ENkxBZFRtVVZrekxWdHJKbko2UmdlaTlpRWliMmxHcHJ0NjVGTmpRR3BWM0p0dFE4alJhdkhiV25uT1FyVVFYM0NfSERCbzRGeDRpU1hRRWRuMS1Nc3BNeE9PYURsbzFOcUVLaFFEUjFSNEF0dFV0YkEya3ZxcHZjRnFIaDJGMDczUlNTS3V1NkZrbkU?oc=5
- https://news.google.com/rss/articles/CBMie0FVX3lxTE91Qnh6akZUQVdhSnpHTi0tWWtQWXRSdTBOLU1EU1I2d09wMjFWOWNPX2U1VUhYbUVyV0U5MFJzalN3ZGFFYjVOVzIxWGhUTFczdGo4TVVrZXYzZ05mLUlXV1FwdFFpaTJiTXVQNTVPaEg3MGFoTkxyY3ROdw?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQZlNsM1ZwZVRoSXdtTjU0b0JiOXZMNEY1YjlCY1JpRVpkSjA4Qmk1OTRRWWZZVUs4azhCYzBQM3FWOTZvWF9CLU15Wko1REZqZGdQbmY2eXk1T0ZtTGdmZE8tYmR5SDB0QUlGZW9KNVA1SVBrbkF6a3psSGktUWNxU0JDUHBxRjYzUTNvdV9LZExlclJTVmRGZXRhSVdQOEtKRnhLc1VLcjFhNXdCUlozc0t1RTdkdDFGd0doaTgzNDRWeWJSY3JlQm5JYw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOUmpvQmkyYlprWWo1THlPZzFVOFdjcnZkMnR2Q09hMHpxR1IxT204LXpWdlZIMnBpTkFhRUk1TGlwbVJ0eDVyOVJTUnFuOGVQWVdZZXkwd3dOM3FrV1JXZjVCdjRrTmUtMXJMQ29Zb05QdDdkSTZ0TVZraG4zZ0pxTnlGcldyTFU4Y3NnNWV0UTNqQQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcGMzczhVN09GSk9qTWFrRlBmMzhUWHBOS1ZSN1JCS0l2a0xyZDVSMjh5dEFLQWEwdUtwVjdkUExVb0NROEdmR1hIRmhIMUJUSXVXQlN6YllKdVp6Qm9Venp5SnJpcFlzMDRULTA2ZmVsVklpR2hUbDVFOUVrVDNMWmZOaU9sUXdQUmhXcWdiVk1PUEk2OTdUWA?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQMnBramY2TG5YNi1GX2MxdTVFUW9qaVZ3ZWtyNVAwNFU3U2dGejViY3dmaFFjT0xkTUc2UWQ4Qml2UjNUZ1JpNnJhbzNmdERqOGpiN0RqSXAwR2hfZDBjQnF3emZFcDhETnRFMXFoTnRJVlJGRXFUalczdnhHZnM0X3R6SW5BYkJWV3JFUG15UQ?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxQWnQ2Q2pSUkdrUExoZk81QkpXZVRORXROLTNkcFM2SExOazJjYXoyRGR3M21na28wMjA1WlBHaFZpSlVvVFEwUVliNVBDYnI1UUt1OWQ3ck0tNDRtRlZqYUFERUtOQjU1MGtEWnB4Z1NPWFF1TURIbnAxOHpwWVo4TU1LSGJYQnpGYWNydWtsaFZJeHBzS21sbTBzazdCR20yN0NhUk9CRmNFOUww?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPRWN2TWNzcVpKbWp2bS12eDBjaGM1UVV4NTBmd0dGVmQzVTVaRHFMM1Fhc2dJbVBmZzhsLWNuZUotWFFRb2YzU3Utc2VobGp4dTdjWUVjM3Y0MGt1ZUk3elpKTnc1cW5jcGFMX2Y2NVhkM2dTZkt1NzhrUkw2SlQ0cmFDN01LbkpINXpmTnpLS0daRkx4VjhMYkxrTTJPVC14ZHc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
