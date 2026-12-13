# T Intelligence Report

- ticker: **T**
- Report as_of: **2026-12-12**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/T/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/T/key-statistics/
- AI analysis snapshot as_of: **2026-12-12**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-13T11:45:51.640200+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 6, 'ai': 15, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261212T133627Z-f4c1c8fd/T** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 1, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 22.5300 |
| Return 1D (%) | 0.2670 |
| Return 1W (%) | -1.6157 |
| Return 1M (%) | 1.2129 |
| Return YTD (%) | -4.9719 |
| Return 1Y (%) | -2.8602 |
| Annualized volatility (%) | 28.8216 |
| Beta vs SPY | -0.3180 |
| Max drawdown (%) | -28.8854 |
| Sharpe (rf=0) | 0.0444 |
| Downside deviation (rf=0, %) | 21.9817 |
| Sortino (rf=0) | 0.0582 |
| Historical VaR 95% (1D, %) | 2.8546 |
| Historical ES 95% (1D, %) | 4.6484 |
| Correlation vs SPY | -0.1699 |
| Tracking error vs SPY (%) | 34.9106 |
| P/E (trailing) | 12.05 |
| P/B | 1.43 |
| EV/EBITDA | 7.39 |
| Revenue growth (%) | 5.30 |
| Forward P/E (estimate) | 8.70 |
| Gross margin (%) | 59.74 |
| Operating margin (%) | 22.59 |
| Return on equity (%) | 11.61 |
| Free cash flow yield (%) | 7.88 |
| MA50 | 22.4795 |
| Close vs MA50 (%) | 0.2248 |
| MA200 | 24.0034 |
| Close vs MA200 (%) | -6.1382 |
| RSI (14, Wilder) | 48.9784 |
| MACD (12,26) | 0.0688 |
| MACD signal (9) | 0.0887 |
| MACD histogram | -0.0199 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'T': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 22.5300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.2670 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -1.6157 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.2129 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.9719 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.8602 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 28.8216 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9817 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0582 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.8546 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.6484 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1699 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 34.9106 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.3180 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.8854 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0444 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 8.6998 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 59.7420 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 22.5930 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 11.6130 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.8814 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.0481 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.9784 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.0199 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 0.2248 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -6.1382 -> Clearly below the moving-average trend level.

## TAILWINDS

### AT&T’s CEO Just Sparked a Rally in Comcast and Charter Stock
- Summary: AT&T’s CEO Just Sparked a Rally in Comcast and Charter Stock
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPTjhzR09pYjZjX05uWnYxQThtSFEwZWxIRlhNSkdwcUpPaWU5SWpMcW5KQmlRamtIaThqTmthM253NkZoQVBWUjNWOUh2ZzNwcHd2UEhyNzVwT1JneDBkR1dnSHYycnBYMXFFSy1NRXhVbnZtZGJtbVo0b3BtRktLWmEtTWxUbWhzbTFCeUYyWjlMTDQ?oc=5>

### T Stock Falls 3% Overnight: AT&T Sees A Strong Q4 For Phone And Internet Additions, But One Fiber Metric Has Bears Watching
- Summary: AT&T projects strong Q4 phone and internet additions, though a fiber metric concerns investors.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAJBVV95cUxNLXZJLWJib1Z3MTlFTnQ3VDZ0SGZfNDNodmpCTURBY1J5NERRd0NVNzBVT2tyMzZneFZGZEpwQk5zV0lkRHFvRGZ0ck95THQyNEF0cGRjaTlldzZxOGVJWlNya0FoYk9ROGE4N001MXcteTZGT1pQaG11cnVZNHlNNkNMQjJVdlhpQzczbWxyZ09paTM3ZVVXejJua1k1TF9NNkkyM09pcGtKNnRIem5hTEJ3RVo4UWNZNThaWVVnM0t6NjRHUTNOTXY2YmpPTnpXTjdZdG5fQ3FhVG1DcTVVV0RYSlBhb3dKVDFrUklDWXQxa0YzZU1uZXRXNk9mTDRXWlMyaGpGOTdWajFJ?oc=5>

### Verizon, T-Mobile, and AT&T: telecom stock picks amid SpaceX competition fears
- Summary: Analyst picks highlight AT&T as a favorable investment amid SpaceX competition concerns.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOSG1OQ0pybXFRNzA5Zld6V25iLVlUeXhtVlR4X1F0OWVFbHBaMU53d28yR3p6dkxRNklFX0V2U1VVNUFQZlN1SDZ5R1BqZm91SmxWcDZ5bFR3SE1hN256SnNQd29MMUtGdEVESjNZbHZNMzgwSXNWZXBKRndmV0x1aGZGSGZWekVzYV8tdjFMUHY1VHFCS3EzZHNLdThSbVc0S0dKZE5zcEQ0TnU3dWlwdmZROGJkandxdTQ3V1RyVVdRMDNSRzJRZHA5a2lDdnJP?oc=5>

### Citi Trims AT&T Price Target After ‘Too Aggressive’ Pricing; CEO Stankey Calls SpaceX Just Another Competitor
- Summary: Citi lowers AT&T price target citing aggressive pricing; CEO labels SpaceX competitor.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwJBVV95cUxOVW1FbUh0TXYzMDNTMmVpUmNLaFBrVzZQeHhWVWJObVI1aF82Sm5UbjlTMWxLVkhaRUNJZE8zWFNMd3JPRGRXTVlsSzRUTzA2bjlQRDdoQWJ5UWZ2ZjRtNXdHRTF1S1FDek51Q0d2OE1HUkxnNWFLd0dEZjM5RGlEV083dDE4MVp5R0REU2FvRTBBWHkyZWNQREJQZnN4MlN2RWFoWWM0dDJzdmprUWhFNEhVSk5NQ0M1U2poQUd0dlBUWk9Rb1h4bGh0cGpXam5YbFFiYk52bVZSLVV6U3h0S0tjTjREVTdXSW92ZGNSYmtHV21xbGlqY2VMZmpMUFhnRjNHMVg2XzU4d1RZZkRGSGdlNA?oc=5>

## HEADWINDS

### AT&T stock sinks despite improved outlook and shareholder return plan
- Summary: AT&T stock sinks despite improved outlook and shareholder return plan
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQcDZaOHhlaC1aNlhib1Fud0RFSmQ1R3dSd29WUWY4VWtKUUdORU9jeGlUNE5ldFQzRU5aZmhkZFpxbnVOS1JyaHlaMEg0U3BiUVRWb1hUUmw0d1p6cF94UG1jT3RwSm50V0Jna2dWUEh3ZlZGNXhIYURjZVpZa2cwWUFDNkJSNDBtOEFNZFdmbzM3UnFka19ua29QdW5jLWtuSWE2ejdkbEQycUx0dHFRVm9ZaGlERndMR2F4LUF3TGh3cWhp?oc=5>

### AT&T Stock Is Down, Charter Is Up. Cable Isn’t as ‘Broken’ as Feared.
- Summary: AT&T Stock Is Down, Charter Is Up. Cable Isn’t as ‘Broken’ as Feared.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOQkJyNE80MmtHN0R5a2dsQUhFX0kwTnlaSlFxWV84TnFQQlNJd0dVdWg1eDBFN25kRktUSnJPVGpWYjlDY09DVEZPTzN2UGU4anA0ckcweGNvMXRiUGt5ZlFNQy1MZW9WT3NPUzk1M0Nxa04tNnZROTBSb0tkOUVyMlVHQVpONlB4cGRrTG5OUEJNd05xLUYwRDNsd1BtZ2hH?oc=5>

### AT&T shares fall over 3% as fibre revenue per customer set to decline again
- Summary: AT&T shares fall over 3% as fibre revenue per customer set to decline again
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxNaGVrM25iTXN5OHVMRHowZ0VveGNOVkd4Mmd5NjVpWVZ0Vi1wX0Zjb1l0MjVZZDFjX21VbmxnUWlQYTkxdnZNMWtSakFOaVp2V2xVQUtTZDlIX0gtSDlzWVVpaFdEQzkzMzAtUWtCNk93QlJVcnRIZDFaYm5aY1lyUzA1WDNHcFRo?oc=5>

### AT&T CEO Acknowledges Weaker Q4 Fiber Growth, Expects Better Volumes After Pricing Changes — T Stock Slides
- Summary: AT&T CEO Acknowledges Weaker Q4 Fiber Growth, Expects Better Volumes After Pricing Changes — T Stock Slides
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQMU5Hb2oyNy11aV9lbzhteEZaNEowY1Q3enhhSGVzdmRma0VpRjhOZ1VLRS1YSjVWMTUtamtscEEzclc0VXhzNGJ5U3VNTFQ1QnQwdElISFF0Z21oZEVYNUF0cGladXYycFJrZnZxaUdidTRxWjlKWGhUY1RmOVhMaGJaaF9SMllfbF9pOWZWVzBZWWNOamR5NA?oc=5>

### AT&T Stock Falls as Fiber Slowdown Overshadows Higher Profit Outlook
- Summary: Fiber slowdown dampens profit outlook, causing stock decline.
- Date: 2026-12-08 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPc2Y5YURabnFCd2k0NU5VTlN4MWRfVHM2SHRtVVFFWExEWWdVX1RwNzRMWTc2SlN6R21zV3BhUFlGTU1ibnA4Ni1SR2tnUkVGMkNOUzVFLThvekduaWZwbldYSFNVeWNhNEVyREdPcmk2N0RZakpwSDEwVW9FTGtWTGJUVmFEY3k1SWxIcFRBYVdkZUsycGlNdEZ0VWlsQUgyLU9pbTV5NUpIcEt4N1hZckJIZHNFcl90TzUzVExxT1p2VXRMNU9F?oc=5>

## CATALYSTS

### AT&T or Constellation Brands: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Summary: AT&T or Constellation Brands: I Can Only Pick One Dividend Stock for the Next 10 Years. Here’s Mine
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPZE9MQXFfMUJnT1NPYW52V01NRUF4dUxGY1k3WHNWa1FDMVdXZ3pEcUpSMzNEeXJ1MmVTMnMwNi1COG9KQ2JjY1FCUEZQaFdCOXFPeTBfT3BIRkREakhhRVM3SzVyeGVsRzBfZmhrNGN2ck5kTGQtZEVrT1BJQlUyQzE0NWtSQkZzaUp4TTdwSEx2ZW5IN1R3M0gwUzVoSU5lX3A4LUZVTWhnZE1yMldjYTRpTWtFQ2hhcEVwLXJ3?oc=5>

### AT&T (T) Stock Still Looks Undervalued As Its 80% Run Continues
- Summary: Analyst notes continued undervaluation, suggesting potential upside.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxPQjVHOW1hYnZtQ2hwMWFOTktPRnE1bm56QWxqSzJtbUhJbWVNczh5bFg3dFg3ZEhDMmZBNHRJY0x4U081cXdhcWZQbGk0WTRkR1RaUVoxOENoSHkyUUVhZVltaUN1c0xYM0dZaG8zX1lVNDlXRUJxSDBHeUQ0Ymk5amtZdktsS3ZyQ1gwRHlhVQ?oc=5>

### What Could Go Wrong For AT&T Stock?
- Summary: Analysis of potential risks to AT&T’s stock performance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNcUNCLV81djEwU1R2T0RKTTBJcVBvbjVrZHlZamhkc3B0RWh0S2xseTJSSm04c1FNSHBDaDBUVEsySk1aYW1KWjZITlIxTzBzcmdmUDY3MVUwcTAxX3JoaThMVG5fYjNOSVF0SVF6dmYwYXRVVDJ1X05ESHRvN1kxZURZY2UwQmdIQWMzcWVQRmxPaVl5SHFFUmVB?oc=5>

### 2027 Telecom Dividends: AT&T Offers Stronger Cushion Than Verizon (NYSE:T) (NYSE:VZ)
- Summary: AT&T signals stronger dividend cushion for 2027.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOMlE2VVlEbnJTZkt2bllEQkRfNnJ6MjctYmhObEI3SWVXb3g0dWJSVlJDMDZodDJPYXl4cHdPbEtqWkNxS3hkSVFSeHJ6ckZDcEh0N1BWUnN2d3FXeXVRTzZKbTRXSUxwRGg3WnY5SGk5RWJEaUx0NWlrMndQNWdPVzdLcENFQzA2NlVwSlItaHlvQTd0N2hrZ0ZLaGVCblFONEp0eFZUb0V1Nmg1WFE?oc=5>

### AT&T (T) Stock Drops Despite Market Gains: Important Facts to Note
- Summary: AT&T shares fell despite broader market gains, indicating potential concerns among investors.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxOUmpvQmkyYlprWWo1THlPZzFVOFdjcnZkMnR2Q09hMHpxR1IxT204LXpWdlZIMnBpTkFhRUk1TGlwbVJ0eDVyOVJTUnFuOGVQWVdZZXkwd3dOM3FrV1JXZjVCdjRrTmUtMXJMQ29Zb05QdDdkSTZ0TVZraG4zZ0pxTnlGcldyTFU4Y3NnNWV0UTNqQQ?oc=5>

### Why Is AT&T Stock Trading Lower Today? - AT&T (NYSE:T)
- Summary: AT&T shares dip today, reflecting market concerns.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxPcHlQcTZGTWZtcXFaTlMyZHZ6TVYyZ2dRXzlrLVBnN3NjSUNiNzBmNmo3aF9LMU9qcjdCb0MxblpqVWtyeGlOV2V3MWwtT0Z2bkEzRndESkRQamxveDd5MjRJZndBTUpKLWZkNXdvbV9lWU1WbnVSVDRHNEw4YlhpV3ZMM2p0dkpHWWdEcnRoSllENXEtOHU2S3RpaXFCS2d1RXhBTllSVXVIT1BvQmc?oc=5>

### Here is What to Know Beyond Why AT&T Inc. (T) is a Trending Stock
- Summary: Overview of factors contributing to AT&T's current popularity among investors.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxQMnBramY2TG5YNi1GX2MxdTVFUW9qaVZ3ZWtyNVAwNFU3U2dGejViY3dmaFFjT0xkTUc2UWQ4Qml2UjNUZ1JpNnJhbzNmdERqOGpiN0RqSXAwR2hfZDBjQnF3emZFcDhETnRFMXFoTnRJVlJGRXFUalczdnhHZnM0X3R6SW5BYkJWV3JFUG15UQ?oc=5>

### SpaceX vs. AT&T: Which Connectivity Stock Is the Better Buy Today?
- Summary: Analyst comparison of connectivity stocks, neutral stance.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNakR0RFZpZ3JPRFpld0NKdG5FRGR4dVBLdkxGVjNFd0JyWGxXZHg1T0d5dk4xWXlOcDN1c21aNEZ0NTJDelNsS1pqbkV4Q0lQTmx4TGYzdUJNLTNKTjhMMWtGb2wyU01raDVNeG45X2tMZlh2YUdKRkd4eVZjU3E3QlVOemFLdE1XSUcwMWdyQTZOT0I4U2xpOERBOA?oc=5>

### Stock Market Today, Dec. 8: AT&T Holds Steady After Raising 2026 Adjusted EBITDA Growth Outlook
- Summary: AT&T raises 2026 EBITDA outlook, keeping stock steady.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5wFBVV95cUxQMEhpdzZyUHgtX3R1bEhGYVZDTHdjZURsNTVWMUEwWGVhZ28yZWtGamZWNXdCT3pWelNXYVZNUnFlSTZlY2pwc2NON2hSRmxYdlAxNERyQk0yam1ENkxBZFRtVVZrekxWdHJKbko2UmdlaTlpRWliMmxHcHJ0NjVGTmpRR3BWM0p0dFE4alJhdkhiV25uT1FyVVFYM0NfSERCbzRGeDRpU1hRRWRuMS1Nc3BNeE9PYURsbzFOcUVLaFFEUjFSNEF0dFV0YkEya3ZxcHZjRnFIaDJGMDczUlNTS3V1NkZrbkU?oc=5>

### AI Agents Drive “5x the Amount of Bandwidth,” Says AT&T’s CEO. That’s AT&T’s Answer to Starlink
- Summary: AT&T CEO announces AI agents quadruple bandwidth, positioning company against satellite rivals.
- Date: 2026-12-12 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi6AFBVV95cUxPbGpVbzJ4a1lDSHpqNFd3YlRHVkR5NG1OcFpudjF1SW9sMWhqcGdMOGUtVTg4eV9QVnlfVWdFNkFhaGpEZmFpR3FNQzZ4YmR4Uk53Q0hPSWREVGFvWm5CelpiVUxWQmw5bl9pQVRqcDh4WFpSaEpOeWJjSUMxb1RwbVlqVEZmSkt3RkJsS0FmMXBuYk95cDlxMGJDbVVtcWtuRHdvdjYzb0NhOGtlYnNnVW4weEV3RG5CUmlpa3FiZ0h0aGNEdkJEX085bnZFelJUZTVOcjQtamJtYVkyU0JPV1lmRXhTNTNC?oc=5>

### AT&T, AST SpaceMobile test voice calls switching between satellite, ground networks (T:NYSE)
- Summary: AT&T and SpaceMobile pilot seamless voice switching between satellite and ground networks.
- Date: 2026-12-10 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUVFTRW1CTC1OVjI5YUJfXzRhOFlOVGFwbXZfbS1GTU1tZk12T1RPdHZua1JfX0puZHlvUWNydm91Ti1KS0NhSG9Wa1dfNG04QW14NHdEZnZSYUNZR2o0NHYtSGY4aGdocDJZQWJpZWZWUnN3b3pnVGw2NGdlZW51eHRqVGdCUERkREM0SmNTZnVTclFnRjVSZEJUYzhfYmhYV1ZRdTRYRllGQS1kMS16anEwejlmM0N4NVNJeXU5bWE?oc=5>

## RISKS

### AT&T Chief Executive Stankey Predicts Industry M&A. Could Comcast Be In Play?
- Summary: CEO hints at possible M&A activity, raising uncertainty.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPRWN2TWNzcVpKbWp2bS12eDBjaGM1UVV4NTBmd0dGVmQzVTVaRHFMM1Fhc2dJbVBmZzhsLWNuZUotWFFRb2YzU3Utc2VobGp4dTdjWUVjM3Y0MGt1ZUk3elpKTnc1cW5jcGFMX2Y2NVhkM2dTZkt1NzhrUkw2SlQ0cmFDN01LbkpINXpmTnpLS0daRkx4VjhMYkxrTTJPVC14ZHc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **T** | **12.05** | **1.43** | **7.39** | **5.30** | **151,772,758,016.00 USD** | **-2.86** |
| VZ | 12.16 | 1.87 | 7.50 | 1.50 | 198,650,593,280.00 USD | 27.10 |
| TMUS | 15.47 | 2.99 | 7.95 | 7.40 | 167,651,082,240.00 USD | -17.09 |
| BCE | 11.49 | 1.33 | 7.34 | 2.20 | 19,816,173,568.00 USD | -4.32 |

Peers fetched as_of: 2026-12-12; T reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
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
- Filing date: 2026-10-21
- Revenue (latest available single quarter): 32,322,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 891,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/732717/000073271726000372/t-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMikwFBVV95cUxPTjhzR09pYjZjX05uWnYxQThtSFEwZWxIRlhNSkdwcUpPaWU5SWpMcW5KQmlRamtIaThqTmthM253NkZoQVBWUjNWOUh2ZzNwcHd2UEhyNzVwT1JneDBkR1dnSHYycnBYMXFFSy1NRXhVbnZtZGJtbVo0b3BtRktLWmEtTWxUbWhzbTFCeUYyWjlMTDQ?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPTXNuSm1rSkVXSjFObWc0Sy05ZDMwVHdLbFF3d1BzcHNCZVM4YU8ySm9jT01jdXRqdUVTNE9Sc3p1ZFRnWGVFNXBOVnhnQjZfWnB6Tk5weGEzb0ZhdktlaWdFWGZBek81ZGlXS2NvQ2Jud19BRHVnaDg3aEFkaVRGM0Rqb0VjdGR4aUpxMnNOWUNzbkRVR2JVZXBlWnBBWTJ6N3lvbQ?oc=5
- https://news.google.com/rss/articles/CBMijAJBVV95cUxNLXZJLWJib1Z3MTlFTnQ3VDZ0SGZfNDNodmpCTURBY1J5NERRd0NVNzBVT2tyMzZneFZGZEpwQk5zV0lkRHFvRGZ0ck95THQyNEF0cGRjaTlldzZxOGVJWlNya0FoYk9ROGE4N001MXcteTZGT1pQaG11cnVZNHlNNkNMQjJVdlhpQzczbWxyZ09paTM3ZVVXejJua1k1TF9NNkkyM09pcGtKNnRIem5hTEJ3RVo4UWNZNThaWVVnM0t6NjRHUTNOTXY2YmpPTnpXTjdZdG5fQ3FhVG1DcTVVV0RYSlBhb3dKVDFrUklDWXQxa0YzZU1uZXRXNk9mTDRXWlMyaGpGOTdWajFJ?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOSG1OQ0pybXFRNzA5Zld6V25iLVlUeXhtVlR4X1F0OWVFbHBaMU53d28yR3p6dkxRNklFX0V2U1VVNUFQZlN1SDZ5R1BqZm91SmxWcDZ5bFR3SE1hN256SnNQd29MMUtGdEVESjNZbHZNMzgwSXNWZXBKRndmV0x1aGZGSGZWekVzYV8tdjFMUHY1VHFCS3EzZHNLdThSbVc0S0dKZE5zcEQ0TnU3dWlwdmZROGJkandxdTQ3V1RyVVdRMDNSRzJRZHA5a2lDdnJP?oc=5
- https://news.google.com/rss/articles/CBMikwJBVV95cUxOVW1FbUh0TXYzMDNTMmVpUmNLaFBrVzZQeHhWVWJObVI1aF82Sm5UbjlTMWxLVkhaRUNJZE8zWFNMd3JPRGRXTVlsSzRUTzA2bjlQRDdoQWJ5UWZ2ZjRtNXdHRTF1S1FDek51Q0d2OE1HUkxnNWFLd0dEZjM5RGlEV083dDE4MVp5R0REU2FvRTBBWHkyZWNQREJQZnN4MlN2RWFoWWM0dDJzdmprUWhFNEhVSk5NQ0M1U2poQUd0dlBUWk9Rb1h4bGh0cGpXam5YbFFiYk52bVZSLVV6U3h0S0tjTjREVTdXSW92ZGNSYmtHV21xbGlqY2VMZmpMUFhnRjNHMVg2XzU4d1RZZkRGSGdlNA?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQcDZaOHhlaC1aNlhib1Fud0RFSmQ1R3dSd29WUWY4VWtKUUdORU9jeGlUNE5ldFQzRU5aZmhkZFpxbnVOS1JyaHlaMEg0U3BiUVRWb1hUUmw0d1p6cF94UG1jT3RwSm50V0Jna2dWUEh3ZlZGNXhIYURjZVpZa2cwWUFDNkJSNDBtOEFNZFdmbzM3UnFka19ua29QdW5jLWtuSWE2ejdkbEQycUx0dHFRVm9ZaGlERndMR2F4LUF3TGh3cWhp?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOQkJyNE80MmtHN0R5a2dsQUhFX0kwTnlaSlFxWV84TnFQQlNJd0dVdWg1eDBFN25kRktUSnJPVGpWYjlDY09DVEZPTzN2UGU4anA0ckcweGNvMXRiUGt5ZlFNQy1MZW9WT3NPUzk1M0Nxa04tNnZROTBSb0tkOUVyMlVHQVpONlB4cGRrTG5OUEJNd05xLUYwRDNsd1BtZ2hH?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxNaGVrM25iTXN5OHVMRHowZ0VveGNOVkd4Mmd5NjVpWVZ0Vi1wX0Zjb1l0MjVZZDFjX21VbmxnUWlQYTkxdnZNMWtSakFOaVp2V2xVQUtTZDlIX0gtSDlzWVVpaFdEQzkzMzAtUWtCNk93QlJVcnRIZDFaYm5aY1lyUzA1WDNHcFRo?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQMU5Hb2oyNy11aV9lbzhteEZaNEowY1Q3enhhSGVzdmRma0VpRjhOZ1VLRS1YSjVWMTUtamtscEEzclc0VXhzNGJ5U3VNTFQ1QnQwdElISFF0Z21oZEVYNUF0cGladXYycFJrZnZxaUdidTRxWjlKWGhUY1RmOVhMaGJaaF9SMllfbF9pOWZWVzBZWWNOamR5NA?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPc2Y5YURabnFCd2k0NU5VTlN4MWRfVHM2SHRtVVFFWExEWWdVX1RwNzRMWTc2SlN6R21zV3BhUFlGTU1ibnA4Ni1SR2tnUkVGMkNOUzVFLThvekduaWZwbldYSFNVeWNhNEVyREdPcmk2N0RZakpwSDEwVW9FTGtWTGJUVmFEY3k1SWxIcFRBYVdkZUsycGlNdEZ0VWlsQUgyLU9pbTV5NUpIcEt4N1hZckJIZHNFcl90TzUzVExxT1p2VXRMNU9F?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPZE9MQXFfMUJnT1NPYW52V01NRUF4dUxGY1k3WHNWa1FDMVdXZ3pEcUpSMzNEeXJ1MmVTMnMwNi1COG9KQ2JjY1FCUEZQaFdCOXFPeTBfT3BIRkREakhhRVM3SzVyeGVsRzBfZmhrNGN2ck5kTGQtZEVrT1BJQlUyQzE0NWtSQkZzaUp4TTdwSEx2ZW5IN1R3M0gwUzVoSU5lX3A4LUZVTWhnZE1yMldjYTRpTWtFQ2hhcEVwLXJ3?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxPQjVHOW1hYnZtQ2hwMWFOTktPRnE1bm56QWxqSzJtbUhJbWVNczh5bFg3dFg3ZEhDMmZBNHRJY0x4U081cXdhcWZQbGk0WTRkR1RaUVoxOENoSHkyUUVhZVltaUN1c0xYM0dZaG8zX1lVNDlXRUJxSDBHeUQ0Ymk5amtZdktsS3ZyQ1gwRHlhVQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNcUNCLV81djEwU1R2T0RKTTBJcVBvbjVrZHlZamhkc3B0RWh0S2xseTJSSm04c1FNSHBDaDBUVEsySk1aYW1KWjZITlIxTzBzcmdmUDY3MVUwcTAxX3JoaThMVG5fYjNOSVF0SVF6dmYwYXRVVDJ1X05ESHRvN1kxZURZY2UwQmdIQWMzcWVQRmxPaVl5SHFFUmVB?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOMlE2VVlEbnJTZkt2bllEQkRfNnJ6MjctYmhObEI3SWVXb3g0dWJSVlJDMDZodDJPYXl4cHdPbEtqWkNxS3hkSVFSeHJ6ckZDcEh0N1BWUnN2d3FXeXVRTzZKbTRXSUxwRGg3WnY5SGk5RWJEaUx0NWlrMndQNWdPVzdLcENFQzA2NlVwSlItaHlvQTd0N2hrZ0ZLaGVCblFONEp0eFZUb0V1Nmg1WFE?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxOUmpvQmkyYlprWWo1THlPZzFVOFdjcnZkMnR2Q09hMHpxR1IxT204LXpWdlZIMnBpTkFhRUk1TGlwbVJ0eDVyOVJTUnFuOGVQWVdZZXkwd3dOM3FrV1JXZjVCdjRrTmUtMXJMQ29Zb05QdDdkSTZ0TVZraG4zZ0pxTnlGcldyTFU4Y3NnNWV0UTNqQQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxPcHlQcTZGTWZtcXFaTlMyZHZ6TVYyZ2dRXzlrLVBnN3NjSUNiNzBmNmo3aF9LMU9qcjdCb0MxblpqVWtyeGlOV2V3MWwtT0Z2bkEzRndESkRQamxveDd5MjRJZndBTUpKLWZkNXdvbV9lWU1WbnVSVDRHNEw4YlhpV3ZMM2p0dkpHWWdEcnRoSllENXEtOHU2S3RpaXFCS2d1RXhBTllSVXVIT1BvQmc?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxQMnBramY2TG5YNi1GX2MxdTVFUW9qaVZ3ZWtyNVAwNFU3U2dGejViY3dmaFFjT0xkTUc2UWQ4Qml2UjNUZ1JpNnJhbzNmdERqOGpiN0RqSXAwR2hfZDBjQnF3emZFcDhETnRFMXFoTnRJVlJGRXFUalczdnhHZnM0X3R6SW5BYkJWV3JFUG15UQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNakR0RFZpZ3JPRFpld0NKdG5FRGR4dVBLdkxGVjNFd0JyWGxXZHg1T0d5dk4xWXlOcDN1c21aNEZ0NTJDelNsS1pqbkV4Q0lQTmx4TGYzdUJNLTNKTjhMMWtGb2wyU01raDVNeG45X2tMZlh2YUdKRkd4eVZjU3E3QlVOemFLdE1XSUcwMWdyQTZOT0I4U2xpOERBOA?oc=5
- https://news.google.com/rss/articles/CBMi5wFBVV95cUxQMEhpdzZyUHgtX3R1bEhGYVZDTHdjZURsNTVWMUEwWGVhZ28yZWtGamZWNXdCT3pWelNXYVZNUnFlSTZlY2pwc2NON2hSRmxYdlAxNERyQk0yam1ENkxBZFRtVVZrekxWdHJKbko2UmdlaTlpRWliMmxHcHJ0NjVGTmpRR3BWM0p0dFE4alJhdkhiV25uT1FyVVFYM0NfSERCbzRGeDRpU1hRRWRuMS1Nc3BNeE9PYURsbzFOcUVLaFFEUjFSNEF0dFV0YkEya3ZxcHZjRnFIaDJGMDczUlNTS3V1NkZrbkU?oc=5
- https://news.google.com/rss/articles/CBMi6AFBVV95cUxPbGpVbzJ4a1lDSHpqNFd3YlRHVkR5NG1OcFpudjF1SW9sMWhqcGdMOGUtVTg4eV9QVnlfVWdFNkFhaGpEZmFpR3FNQzZ4YmR4Uk53Q0hPSWREVGFvWm5CelpiVUxWQmw5bl9pQVRqcDh4WFpSaEpOeWJjSUMxb1RwbVlqVEZmSkt3RkJsS0FmMXBuYk95cDlxMGJDbVVtcWtuRHdvdjYzb0NhOGtlYnNnVW4weEV3RG5CUmlpa3FiZ0h0aGNEdkJEX085bnZFelJUZTVOcjQtamJtYVkyU0JPV1lmRXhTNTNC?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQUVFTRW1CTC1OVjI5YUJfXzRhOFlOVGFwbXZfbS1GTU1tZk12T1RPdHZua1JfX0puZHlvUWNydm91Ti1KS0NhSG9Wa1dfNG04QW14NHdEZnZSYUNZR2o0NHYtSGY4aGdocDJZQWJpZWZWUnN3b3pnVGw2NGdlZW51eHRqVGdCUERkREM0SmNTZnVTclFnRjVSZEJUYzhfYmhYV1ZRdTRYRllGQS1kMS16anEwejlmM0N4NVNJeXU5bWE?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPRWN2TWNzcVpKbWp2bS12eDBjaGM1UVV4NTBmd0dGVmQzVTVaRHFMM1Fhc2dJbVBmZzhsLWNuZUotWFFRb2YzU3Utc2VobGp4dTdjWUVjM3Y0MGt1ZUk3elpKTnc1cW5jcGFMX2Y2NVhkM2dTZkt1NzhrUkw2SlQ0cmFDN01LbkpINXpmTnpLS0daRkx4VjhMYkxrTTJPVC14ZHc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
