# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T04:10:54.024100+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 9, 'ai': 8, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261218T035148Z-37b580cf/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 15 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 264.3800 |
| Return 1D (%) | 1.9080 |
| Return 1W (%) | 4.7506 |
| Return 1M (%) | -1.2549 |
| Return YTD (%) | 14.5395 |
| Return 1Y (%) | 16.5902 |
| Annualized volatility (%) | 34.9794 |
| Beta vs SPY | 1.2197 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.6117 |
| Downside deviation (rf=0, %) | 21.5563 |
| Sortino (rf=0) | 0.9927 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5526 |
| Tracking error vs SPY (%) | 29.3614 |
| P/E (trailing) | 21.37 |
| P/B | 4.66 |
| EV/EBITDA | 16.60 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 24.19 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.21 |
| MA50 | 256.5926 |
| Close vs MA50 (%) | 3.0349 |
| MA200 | 249.7072 |
| Close vs MA200 (%) | 5.8760 |
| RSI (14, Wilder) | 57.0794 |
| MACD (12,26) | -0.0381 |
| MACD signal (9) | -0.5465 |
| MACD histogram | 0.5084 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 264.3800 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 1.9080 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.7506 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -1.2549 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 14.5395 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 16.5902 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.9794 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.5563 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.9927 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5526 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.3614 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2197 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.6117 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 24.1855 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2149 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.3727 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.0794 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.5084 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.0349 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 5.8760 -> Clearly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Just Flashed a Rare Signal That Typically Signals a Big Move Higher
- Summary: Amazon Stock Just Flashed a Rare Signal That Typically Signals a Big Move Higher
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxQdjFNSkxXYzFibGxFTTV3WlJwcmFlVDdEMlVvem00ZGowV2VKekhDd3JqdjJiWTZocjNSZkM3ZHExNnpidGgyZEoyZTI5ZTFrcHpGMHM5RnRKVjZCNEIxX0RhQ1FiU2dDSEpHTVdYTnduTGZ3MVBjQ2NjR0k4cDFVLW9IV3REUGs4UlZTTFo0cDdLLXdSTlpaVF9Law?oc=5>

### Amazon Stock (AMZN) Climbs Amid Sprout Home Robot Beginning to Take Root with Developers
- Summary: Amazon Stock (AMZN) Climbs Amid Sprout Home Robot Beginning to Take Root with Developers
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNWHJRZVVMemdmQUNVMEd6WTNlYkxSeTktQ0w5OEZhNXB1WW8zalRJWTFLVmVfRGNYaE1zRGVMajZsMGtzRTJtVXFoekFSQWF0Z0ZGZEtIYl8xSDhBSWlBRDVwaVc2UVlycElDQngxZGItaVREMXpVOTBoeWpDOUx5LXlRMnFXTXBsSW1VbWRkNkNOeWpTUUhVUUZNTGRZSmpKbTIyS1A3ZDU1Nk55d1pibQ?oc=5>

### Amazon (AMZN) Stock Rises as CEO Sees AWS Reaching $1 Trillion in Revenue
- Summary: Amazon (AMZN) Stock Rises as CEO Sees AWS Reaching $1 Trillion in Revenue
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxObDR1eXRpenNPR19yVlIybUg2RmF2dVNhbnhpS19YODhaQk1BcVpDWUw0M0J5QWFHWmVOSDVKTWU4a3JLcU1TUlg4Mm1PZWlkQ1RyVThCUGttZUc3MlJYNFF0aDJ5UDVqNGZNMl8xT1c2b0ExbWhJQkZ4Uk96SVFjRW1WRUk5VVFZTThBSVNMbGg2a01FQlFYN1h4RVdfTmdrX2NvbzZQV21OWnpqLUE?oc=5>

### Amazon stock forecast 2027: Why one Wall Street bank sees big gains as AWS AI growth accelerates
- Summary: Amazon stock forecast 2027: Why one Wall Street bank sees big gains as AWS AI growth accelerates
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi8AFBVV95cUxQSkFMRzl1QlNFeUc1RGxvZ1NlVkprc3RWYXA2THRjUmNXWXppRmpOaTJ6M1lfc3pnSGU4WjJaWlFteXlIQVBIX1ptdFlKeml6ek1lbFdPZl9McnNVZVVNTVdra1ZzRDFYeE1mYTBJcnI4STB3eENiUzR3X3ZpR2NfR3J5RFRHOWtjT2NFRWxFX2p6c3dzZE9iYXRoV1lwdldEOEhadWxMZ2FsVV9ObFYzQmtDeUdteWwzTGRMaU9YaU45SDhHM2FFOVA2d0NBaWVBU2YwYWxyZUsxa09ZS2lFZmFiempsLUExdVZET3k5bnc?oc=5>

### Amazon Stock (AMZN) Rises 3.7% as Tech Stocks Rally (Dec 17)
- Summary: Amazon Stock (AMZN) Rises 3.7% as Tech Stocks Rally (Dec 17)
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOOEJrNUt5Vi1pbXRkZjhkeFpOVnNUWGxCcVVoWkpLSllNRTlubFFnV1ZxeGE5UDZvRjFTR3EzZkJldW1aSG00TTZoRFhwNURfYWRjUExER1RaaTMxSXBqWlkyb2x2VENfU3NtanZienA4eUhzM2xBUmFtMHltMUxiXw?oc=5>

### Amazon (AMZN) Stock Looks Reasonable After A 64% Three Year Gain
- Summary: Amazon (AMZN) Stock Looks Reasonable After A 64% Three Year Gain
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxObHdna1pUY0ZMbkxwczRjeHdWeWRKY2JoZ0YwbmYtWng5SGl4WWhEUUl2TjJaX0dRb2VGa2RPVUhrR0xoa1dWOS1YNFZrUW9lUDlLWmlDbE1Wdm5ucTdsMmtWY3B5MzREd3Q4Q2V4UFRVOGFuX3d3VzZUSHJtZnM2LUx1Q19wWld0aGQ4N3ZRYTVVYjllX0hSclZvRFhfQ0V1X2Mzc0xzN2Nyc01EbG8yQVJoc1dLc05RZENIR01RTmFOLURX0gHKAUFVX3lxTE9icFRkVC1rR3N4NG1HZmVQRlR3WWRVbW9GUkFqY2sxVXhvdkVZWHYyeEhfOHFHWENHUTlRVnZ1cE5lQktCY3M3UjJhbVFtd05TZGtsYW0zN3VuRk9hZzZxX0h2Z1B5S1JLeDZCYUdKMDBXLXlUNTh2VHZJdWNyNmxkZjRNb1hOVkhqTHpETnNYX0tMOXA5dVB0eWw2UDdydEFFelJPTlhnT3MwbHhDcmVLYk4zUEJ3TEY1SVR1Vnl2UHJBcUFxUjJUbUE?oc=5>

## HEADWINDS

### Amazon Stock Slides: What's Going On?
- Summary: Amazon Stock Slides: What's Going On?
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNMThveTZwZ3pGWnBod01FdF9qQ0gxajBiWmc0bGRoRTlwSU9udkN3R20yTEhWem9DaDVobERPWmFVMU9wM29ZMk9waFlSUW5ndHNRd09JQmF5VUxqV2N2VDRST0dvbHBEMTd3aDZpTC1UQm90SHFvaUJzS2Q4SlhSSmd0eUczRFZsWnpucGpLY0xXZkhCVnB1TFlEWQ?oc=5>

## CATALYSTS

### Amazon plans to work with Zipline on ultra-fast drone deliveries (AMZN)
- Summary: Amazon plans to work with Zipline on ultra-fast drone deliveries (AMZN)
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxOZmtlOU1wSWJKMEd1Wm5xeEZrT1NaZHlWcU9UT2JueHJNSXpfNmxVWDUtWUNvRHNxVGNUOWZRV1p4aFVFeGRBMmg5SE5MRXE1X0xBS2tJdlBONkpkMWN2X21kZ2E1Nk9aTENSclZoSDdPNU1HX0FvLVNkQVpDZU94UGVMQmRsZ3hPVGRiY3h3azhBM2RZdHpfcFJ2MWVZam5Pdnl2aQ?oc=5>

### Amazon.com, Inc. $AMZN Stock Bought by BNP Paribas
- Summary: Amazon.com, Inc. $AMZN Stock Bought by BNP Paribas
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxNMmNnX2s3aHkzOWt0S1poV3ExdG01aUFGdTVFdXNRdUV6NlJxZkl1aTA5MGo2V1BraUtySl9YZHdzOHJwUTlWSzRkNGFNbzdHbzF1MjJLYkhwbTgyaFlGNkgwaWJodzE0aFFoUHU5LTdhOUVBbUdzeXZKRzVhV0ljUzF0a2hTS21lMDdBejN3?oc=5>

### Amazon, Google unlikely to dump Anthropic stock despite massive lockup expiration
- Summary: Amazon and Google plan to retain Anthropic shares post lockup.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0wFBVV95cUxPdGRwdE1WRmFsSUlmNFhoZTlYUzNRT1o5UTQzSm1kMkgyN1F6Q1V1aHhOZ3JYenhGYVlXa2ZocDBIRXVFSVRCQllxUGg2Qm5jTUl2b0lON0pNVnFZRTcyRTlMWGV5QkZtNkJYMnBEVHJIT1lNdUJGcVBydlhsM1dyMC13dzE0cEw4Y0huRVdVb0dkNmhTdjhpOEZraWFuaFkyNDVBdXJ1T1FMNjFUV3pGSzFCQkRWek1WR2xKUEphMTVnTjZScC1CVDBvdjRFQ1N5TmRz?oc=5>

### Amazon: AWS Surge Justifies Capex Spending (NASDAQ:AMZN)
- Summary: Amazon cites AWS growth to justify increased capital expenditures, signaling confidence in future expansion.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxNa0J2czZkaGpRSkpxZ0tLbEwwckVHVVMtV0JIZXZqYklSdE40bVFIVzNWZG5DT0xJcUs3TjVHOFZMTkNTSlhMTW03emdabC1uQzJQekw1aDR5R0doMTNPakRxSU1CZHVnVmlDUU1RWTh0eDkxYnhvZm1MYWliN1BaalE1dVNEU0hQdlE?oc=5>

### Amazon Stock (AMZN) Is Little Changed Friday as NYC Council Passes Delivery Protection Act
- Summary: Amazon stock remained flat Friday amid NYC council's Delivery Protection Act passage.
- Date: 2026-12-18 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxQQjdPWXVrcWVnVGI4TGNubGtYUVR4NVNZM1VSVl9mUzFQZ0hJNk1Dbm1TeDd1aEY5cS14Q2ZNZnJlOWd2aDNyemJpZVRtQjNHMjRGc2pRMHEzeW1lMlFjSDFMNk1GaVdONXlJS3BONS1hdDhPZzhxcGtDY09PRVpuenc2TzFoMWRnbFhEZS1HOU0?oc=5>

### Jim Cramer Says Amazon Stock Is "Due for a Breakout"
- Summary: Jim Cramer predicts a breakout for Amazon stock, citing growth prospects.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOWjB5LW9yQ2hrZ0tGemFTSFU2NWxOc1R1QV9qek5QcDNWdWxYRHkzY3AtVjl2c3oxQXBUeFRacm5UWUJsdERoMVRUckc1eDhZRkxnY0I3Q0oxTE5LcjVMcmhRek03ZVpZNUhkTlJ2eGN3MmNheWNUY0tVb09aaVUyOXdUMFRldjBob2NoRjF2cGFlQVRVandDYjJR?oc=5>

### Jim Cramer calls Amazon stock a buy, citing its AI model and chips
- Summary: Cramer recommends buying Amazon, highlighting AI and chip initiatives.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMickFVX3lxTE9PLVdPUnhhQUlXSkUxVEszUUxSMkdUU1EyOWtUcWpiUThMc2w2eUpFeXVXa1FSMlQ0cVd0UWRRcUFHWTRJTVJBZjRub01SbDBWOGc0TVc4NXdmVWhaMWxnV3l5RWlhODRzeTZaaUd6WEZ1Zw?oc=5>

### Amazon: Mamdani's New York Could Set A Costly Precedent (Rating Downgrade) (NASDAQ:AMZN)
- Summary: Downgrade of Amazon shares due to potential costly precedent in New York.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxNcGF5RjU3bm0zNUs0M01HMFgwRVBhUWZzdkg2QkxUTExaM01MSF9vbWRaNGVRVGhIakFIek5uaHQ5RGVPV2RaenZHRzFESTlEVTZVckstcDdkYUhQb0taTWVxSDVId1llbGVzRGJIRFJFcDkzRGVTMmpjaUZrZkVIeWFXMDYyOGw2R2hVcVFBMlBSREpwTFdTOGQyOWMyeUZmdWdfc2NGcWlZUUlj?oc=5>

## RISKS

### AMZN Stock: Amazon Gets 364 Days to Pay Nvidia for AI Chips as Investor Concerns Over Spending Grow
- Summary: Amazon faces a 364‑day payment deadline to Nvidia for AI chips, raising investor concerns about spending.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3AFBVV95cUxNUjZVZ181UHpDQ05aTURkZC1KU0I1dER5dEJLSzlEWlExTktDWkl6ZTM4VFFVN2J5bkFCa09laGFSVm5QU2hjS3I4MmlzdmhBWG1KZ0R2bGNVeHZZV3J0Si1PMlZvaHRBaXZMNnZkdWQtZTVGekJIenhoTmt4WnU0QWVyVm4tcGYwVUxUQmFxSE93WGhfYUlVVjBCc2dLbzRzSUIzQTZmUVlDcGpuMkh4N25QYlNUWkE3WTYzSnd0al9LOEhnckxkeWhEYVJKN1JoTWRiZmd2Y2Y2Y3hG?oc=5>

### Bumpy road ahead for Amazon as NYC votes on delivery bill (AMZN)
- Summary: NYC vote on delivery bill signals potential regulatory challenges for Amazon's logistics.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPZTZma2w1WGw2aDFYa0s5YS1UeUdpRkxkMGJsYjVGNTFXOE1TVjZma015OWU3MnRrLWlxc1N5Z3Vhb1JHdlQ4alJfSXByUWxnVi1ZWVJLYldVX0FOV1AwZlhPdVczOEduWmtvaFUwaXVoa3lIQmRNTXJ4WHBUdFB6aFNiQjd1LXJTQmRURGxjeXNROFZoeW5iMFBrQQ?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **21.37** | **4.66** | **16.60** | **12.10** | **2,858,777,575,424.00 USD** | **16.59** |
| WMT | 44.12 | 9.85 | 22.68 | 5.20 | 964,311,252,992.00 USD | 6.94 |
| MSFT | 23.60 | 7.14 | 16.66 | 18.80 | 3,357,753,737,216.00 USD | -5.80 |
| GOOGL | 14.75 | 5.27 | 18.20 | 24.70 | 3,472,931,946,496.00 USD | -6.35 |

Peers fetched as_of: 2026-12-18; AMZN reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-30
- Revenue (latest available single quarter): 201,944,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 20,685,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMimwFBVV95cUxQdjFNSkxXYzFibGxFTTV3WlJwcmFlVDdEMlVvem00ZGowV2VKekhDd3JqdjJiWTZocjNSZkM3ZHExNnpidGgyZEoyZTI5ZTFrcHpGMHM5RnRKVjZCNEIxX0RhQ1FiU2dDSEpHTVdYTnduTGZ3MVBjQ2NjR0k4cDFVLW9IV3REUGs4UlZTTFo0cDdLLXdSTlpaVF9Law?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNWHJRZVVMemdmQUNVMEd6WTNlYkxSeTktQ0w5OEZhNXB1WW8zalRJWTFLVmVfRGNYaE1zRGVMajZsMGtzRTJtVXFoekFSQWF0Z0ZGZEtIYl8xSDhBSWlBRDVwaVc2UVlycElDQngxZGItaVREMXpVOTBoeWpDOUx5LXlRMnFXTXBsSW1VbWRkNkNOeWpTUUhVUUZNTGRZSmpKbTIyS1A3ZDU1Nk55d1pibQ?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxObDR1eXRpenNPR19yVlIybUg2RmF2dVNhbnhpS19YODhaQk1BcVpDWUw0M0J5QWFHWmVOSDVKTWU4a3JLcU1TUlg4Mm1PZWlkQ1RyVThCUGttZUc3MlJYNFF0aDJ5UDVqNGZNMl8xT1c2b0ExbWhJQkZ4Uk96SVFjRW1WRUk5VVFZTThBSVNMbGg2a01FQlFYN1h4RVdfTmdrX2NvbzZQV21OWnpqLUE?oc=5
- https://news.google.com/rss/articles/CBMi8AFBVV95cUxQSkFMRzl1QlNFeUc1RGxvZ1NlVkprc3RWYXA2THRjUmNXWXppRmpOaTJ6M1lfc3pnSGU4WjJaWlFteXlIQVBIX1ptdFlKeml6ek1lbFdPZl9McnNVZVVNTVdra1ZzRDFYeE1mYTBJcnI4STB3eENiUzR3X3ZpR2NfR3J5RFRHOWtjT2NFRWxFX2p6c3dzZE9iYXRoV1lwdldEOEhadWxMZ2FsVV9ObFYzQmtDeUdteWwzTGRMaU9YaU45SDhHM2FFOVA2d0NBaWVBU2YwYWxyZUsxa09ZS2lFZmFiempsLUExdVZET3k5bnc?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOOEJrNUt5Vi1pbXRkZjhkeFpOVnNUWGxCcVVoWkpLSllNRTlubFFnV1ZxeGE5UDZvRjFTR3EzZkJldW1aSG00TTZoRFhwNURfYWRjUExER1RaaTMxSXBqWlkyb2x2VENfU3NtanZienA4eUhzM2xBUmFtMHltMUxiXw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxObHdna1pUY0ZMbkxwczRjeHdWeWRKY2JoZ0YwbmYtWng5SGl4WWhEUUl2TjJaX0dRb2VGa2RPVUhrR0xoa1dWOS1YNFZrUW9lUDlLWmlDbE1Wdm5ucTdsMmtWY3B5MzREd3Q4Q2V4UFRVOGFuX3d3VzZUSHJtZnM2LUx1Q19wWld0aGQ4N3ZRYTVVYjllX0hSclZvRFhfQ0V1X2Mzc0xzN2Nyc01EbG8yQVJoc1dLc05RZENIR01RTmFOLURX0gHKAUFVX3lxTE9icFRkVC1rR3N4NG1HZmVQRlR3WWRVbW9GUkFqY2sxVXhvdkVZWHYyeEhfOHFHWENHUTlRVnZ1cE5lQktCY3M3UjJhbVFtd05TZGtsYW0zN3VuRk9hZzZxX0h2Z1B5S1JLeDZCYUdKMDBXLXlUNTh2VHZJdWNyNmxkZjRNb1hOVkhqTHpETnNYX0tMOXA5dVB0eWw2UDdydEFFelJPTlhnT3MwbHhDcmVLYk4zUEJ3TEY1SVR1Vnl2UHJBcUFxUjJUbUE?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNMThveTZwZ3pGWnBod01FdF9qQ0gxajBiWmc0bGRoRTlwSU9udkN3R20yTEhWem9DaDVobERPWmFVMU9wM29ZMk9waFlSUW5ndHNRd09JQmF5VUxqV2N2VDRST0dvbHBEMTd3aDZpTC1UQm90SHFvaUJzS2Q4SlhSSmd0eUczRFZsWnpucGpLY0xXZkhCVnB1TFlEWQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPMG5EVEU2WHo1bmRLaG00Vi0xTmtOSFpsTEZ5NkJGNFp3bmprbG9YZ3JIaXE5RVBKV09paUJ1MktNc3FRZ1VjNFh6R3FZS3c0TWFyT0RFWHBobnExWWhLdS1nOU5UeHZtaVg4ZWVjNm9HN0E2Nm5CSUV6LXY5cUpQMGZudkRsS0JmcWZxc0VDZmRkbVJiTTBIVUlB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxOZmtlOU1wSWJKMEd1Wm5xeEZrT1NaZHlWcU9UT2JueHJNSXpfNmxVWDUtWUNvRHNxVGNUOWZRV1p4aFVFeGRBMmg5SE5MRXE1X0xBS2tJdlBONkpkMWN2X21kZ2E1Nk9aTENSclZoSDdPNU1HX0FvLVNkQVpDZU94UGVMQmRsZ3hPVGRiY3h3azhBM2RZdHpfcFJ2MWVZam5Pdnl2aQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxNMmNnX2s3aHkzOWt0S1poV3ExdG01aUFGdTVFdXNRdUV6NlJxZkl1aTA5MGo2V1BraUtySl9YZHdzOHJwUTlWSzRkNGFNbzdHbzF1MjJLYkhwbTgyaFlGNkgwaWJodzE0aFFoUHU5LTdhOUVBbUdzeXZKRzVhV0ljUzF0a2hTS21lMDdBejN3?oc=5
- https://news.google.com/rss/articles/CBMi0wFBVV95cUxPdGRwdE1WRmFsSUlmNFhoZTlYUzNRT1o5UTQzSm1kMkgyN1F6Q1V1aHhOZ3JYenhGYVlXa2ZocDBIRXVFSVRCQllxUGg2Qm5jTUl2b0lON0pNVnFZRTcyRTlMWGV5QkZtNkJYMnBEVHJIT1lNdUJGcVBydlhsM1dyMC13dzE0cEw4Y0huRVdVb0dkNmhTdjhpOEZraWFuaFkyNDVBdXJ1T1FMNjFUV3pGSzFCQkRWek1WR2xKUEphMTVnTjZScC1CVDBvdjRFQ1N5TmRz?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxNa0J2czZkaGpRSkpxZ0tLbEwwckVHVVMtV0JIZXZqYklSdE40bVFIVzNWZG5DT0xJcUs3TjVHOFZMTkNTSlhMTW03emdabC1uQzJQekw1aDR5R0doMTNPakRxSU1CZHVnVmlDUU1RWTh0eDkxYnhvZm1MYWliN1BaalE1dVNEU0hQdlE?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxQQjdPWXVrcWVnVGI4TGNubGtYUVR4NVNZM1VSVl9mUzFQZ0hJNk1Dbm1TeDd1aEY5cS14Q2ZNZnJlOWd2aDNyemJpZVRtQjNHMjRGc2pRMHEzeW1lMlFjSDFMNk1GaVdONXlJS3BONS1hdDhPZzhxcGtDY09PRVpuenc2TzFoMWRnbFhEZS1HOU0?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOWjB5LW9yQ2hrZ0tGemFTSFU2NWxOc1R1QV9qek5QcDNWdWxYRHkzY3AtVjl2c3oxQXBUeFRacm5UWUJsdERoMVRUckc1eDhZRkxnY0I3Q0oxTE5LcjVMcmhRek03ZVpZNUhkTlJ2eGN3MmNheWNUY0tVb09aaVUyOXdUMFRldjBob2NoRjF2cGFlQVRVandDYjJR?oc=5
- https://news.google.com/rss/articles/CBMickFVX3lxTE9PLVdPUnhhQUlXSkUxVEszUUxSMkdUU1EyOWtUcWpiUThMc2w2eUpFeXVXa1FSMlQ0cVd0UWRRcUFHWTRJTVJBZjRub01SbDBWOGc0TVc4NXdmVWhaMWxnV3l5RWlhODRzeTZaaUd6WEZ1Zw?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxNcGF5RjU3bm0zNUs0M01HMFgwRVBhUWZzdkg2QkxUTExaM01MSF9vbWRaNGVRVGhIakFIek5uaHQ5RGVPV2RaenZHRzFESTlEVTZVckstcDdkYUhQb0taTWVxSDVId1llbGVzRGJIRFJFcDkzRGVTMmpjaUZrZkVIeWFXMDYyOGw2R2hVcVFBMlBSREpwTFdTOGQyOWMyeUZmdWdfc2NGcWlZUUlj?oc=5
- https://news.google.com/rss/articles/CBMi3AFBVV95cUxNUjZVZ181UHpDQ05aTURkZC1KU0I1dER5dEJLSzlEWlExTktDWkl6ZTM4VFFVN2J5bkFCa09laGFSVm5QU2hjS3I4MmlzdmhBWG1KZ0R2bGNVeHZZV3J0Si1PMlZvaHRBaXZMNnZkdWQtZTVGekJIenhoTmt4WnU0QWVyVm4tcGYwVUxUQmFxSE93WGhfYUlVVjBCc2dLbzRzSUIzQTZmUVlDcGpuMkh4N25QYlNUWkE3WTYzSnd0al9LOEhnckxkeWhEYVJKN1JoTWRiZmd2Y2Y2Y3hG?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPZTZma2w1WGw2aDFYa0s5YS1UeUdpRkxkMGJsYjVGNTFXOE1TVjZma015OWU3MnRrLWlxc1N5Z3Vhb1JHdlQ4alJfSXByUWxnVi1ZWVJLYldVX0FOV1AwZlhPdVczOEduWmtvaFUwaXVoa3lIQmRNTXJ4WHBUdFB6aFNiQjd1LXJTQmRURGxjeXNROFZoeW5iMFBrQQ?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
