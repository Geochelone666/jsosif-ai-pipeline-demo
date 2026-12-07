# AMZN Intelligence Report

- ticker: **AMZN**
- Report as_of: **2026-12-06**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/AMZN/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AMZN/key-statistics/
- AI analysis snapshot as_of: **2026-12-06**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-07T06:03:35.512266+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 6, 'ai': 12, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **16** exact headline/source/date matches; prior report **20261206T054233Z-9efaec0f/AMZN** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 11 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 24.0%; oldest publication 2026-11-30

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 254.5200 |
| Return 1D (%) | -1.6462 |
| Return 1W (%) | 0.1574 |
| Return 1M (%) | -4.3266 |
| Return YTD (%) | 10.2677 |
| Return 1Y (%) | 11.0907 |
| Annualized volatility (%) | 34.7865 |
| Beta vs SPY | 1.2626 |
| Max drawdown (%) | -19.6419 |
| Sharpe (rf=0) | 0.4737 |
| Downside deviation (rf=0, %) | 21.4981 |
| Sortino (rf=0) | 0.7665 |
| Historical VaR 95% (1D, %) | 3.2284 |
| Historical ES 95% (1D, %) | 4.1300 |
| Correlation vs SPY | 0.5478 |
| Tracking error vs SPY (%) | 29.3720 |
| P/E (trailing) | 20.58 |
| P/B | 4.48 |
| EV/EBITDA | 16.02 |
| Revenue growth (%) | 12.10 |
| Forward P/E (estimate) | 23.29 |
| Gross margin (%) | 51.37 |
| Operating margin (%) | 13.09 |
| Return on equity (%) | 27.42 |
| Free cash flow yield (%) | -1.26 |
| MA50 | 255.7984 |
| Close vs MA50 (%) | -0.4998 |
| MA200 | 247.4703 |
| Close vs MA200 (%) | 2.8487 |
| RSI (14, Wilder) | 48.0279 |
| MACD (12,26) | 0.1442 |
| MACD signal (9) | 0.2582 |
| MACD histogram | -0.1140 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AMZN': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 254.5200 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.6462 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.1574 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -4.3266 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.2677 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 11.0907 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 34.7865 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.4981 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.7665 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.2284 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.1300 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5478 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 29.3720 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.2626 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -19.6419 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4737 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 23.2947 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 51.3740 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 13.0870 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 27.4160 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: -1.2620 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.5756 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.0279 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.1140 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.4998 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 2.8487 -> Slightly above the moving-average trend level.

## TAILWINDS

### Amazon Stock Rises: What's Going On?
- Summary: Amazon Stock Rises: What's Going On?
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPcjA2bVhyWlhjREJRS0U3bGhRR05CNF9idHlFRE9lSlBNdzlvVWxvSTc3T01wdEx2bmp0RjM4VklmNU5FeHloc1RyOXBBU2pJQ0c4bWV0MGp0OWM3c2pNSUg2dTB1b2IxZ1dxWnZCT0Q0MVFEV3gwOHNjUUYxQkQ5VGxYUmZueVZpRmRLSFVMdDZFdGZpUVI2TGZTSTM?oc=5>

### AMZN Stock Rises Pre-Market: Rosenblatt Sees AWS Margins Nearing 40% By 2028, Encouraged By Trainium Progress
- Summary: AMZN Stock Rises Pre-Market: Rosenblatt Sees AWS Margins Nearing 40% By 2028, Encouraged By Trainium Progress
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQczB0WHkyYmg2cC1FNzhCWWFidWRrclRwa3VYbC1XY3k3dm5NOG5QUjIyMFZmSExiTGpxSlhDMFRlQ1dXdkJDX2Y0dzlWTEVxcjVtMmtGTW9Pdm9uNUp6ZTR0NlhwTThNdDNpNTJCYTVyc2p3eVNtMUxPWm5WeUlsb3JuSmFpTnVOckkwM0t3dDdwY0pMUWRJ?oc=5>

### Amazon Stock Moves Higher: What's Going On? - Amazon.com (NASDAQ:AMZN)
- Summary: Amazon Stock Moves Higher: What's Going On? - Amazon.com (NASDAQ:AMZN)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQdFN2RjNiUmNjblNkZXBYQ1h6NThmSThyUlNld3BzQ01FQjJKTVNpZ0JSb0VDcWZ6SnNVejRTN1VmeUVWamk4b0ZhaGx5NEJBWlZBRXFiYmZiRmpUMkF4ZFFPUm9ib3lvNzFrb1NhUml3RjFESDFzWWgyT3A4YXhxRGNYaXpZc3JXSUhrSkNJbWptU1ExY0xubnJVbWZGYkl4MmUzSVRn?oc=5>

### Amazon Stock (AMZN) Rises 1.4% for 3rd Straight Session (Dec 1)
- Summary: Amazon Stock (AMZN) Rises 1.4% for 3rd Straight Session (Dec 1)
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMif0FVX3lxTE1TRTdROGFQN1Ezb3pqX19INmV1YkkzcTRfZndnYUVVSzZYMHVwaHNEM2lMbnFkUlBmNFc3aHlJWGlTSXltcGtFUmdqdE10d0UxQlNKQTF0d283bTRVcktteG5OcWtHRkJIdWpOOERtT2hxbUppcTJCczlkQjl3Njg?oc=5>

### Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Summary: Amazon Stock (AMZN) Rises 4.0% as Tech Stocks Rebound (Nov 27)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5>

### Amazon (AMZN) Stock May Be A Bargain After $13B AI Notes Sale
- Summary: Amazon sold $13B AI notes, potentially boosting stock value.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5>

### Amazon Introduces Its New Inference Chip to the World. What This Means for AMZN Stock.
- Summary: Amazon unveils inference chip, enhancing AI capabilities and potentially increasing revenue.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPQzdCQjJ1SVJSVUpVQmpCY2VpM2NkOTJDQzhrZWRiTlU0LUItUGtHakdSZkE4TFRoVEdLT24tUHk3c3Z6MFYwREFZWm9jX0RQNkR4WkVXSkEtdFg3MWx5ZmczLU5xb2RlM0pyOE1lT0N2bFhsQ1A0TFRkd1JwYmcwWVZ0NnBRWVl1OWxOeFVPWEE2YnlleUJ1Y2I2UmlrNW15cEliUElXX0piZVFiY2g2SmVYZnpZSDVQYk5pdUhGeUM3RGN4UHFV?oc=5>

### Amazon: Strong AWS Momentum Could Drive A FY27 Rebound (NASDAQ:AMZN)
- Summary: Amazon forecasts significant AWS growth, potentially boosting FY27 earnings.
- Date: 2026-12-04 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNS0tEZEM2alBrMDZFekxoTHh4UTNiUG5aN3gzc3M4dU5fcjFvQ3I0cngxWGlhb1lZXy1fTmVLYmp4N1JEcDFybElhTHNfYWVwN2JHLXc4c2NDNjN1TjFtaDhTUElkUERaM2psUmpLOWJNSEktSjI1YzlFZXlSbTVtS2xoVUpkeThrNGtzaVZxUWRielNMclJKUFBB?oc=5>

### Amazon.com (NASDAQ:AMZN) Stock Sale Disclosed by Rep. William R. Keating
- Summary: Rep. Keating discloses sale of Amazon shares.
- Date: 2026-12-03 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxOMkRoRWlMa3pST09NN0VmcnNGSUNYRVFHSjJ0d3RzcUxDRzJPbzVnN0NYRm44WVJIcnZKU2tMSGQ1blZkcjU4UVY0V0xHdkRKU252YnNfODdDZ1pkMEFVdkdMY0U2aWNzZkw3SFpRUkpqcDVvVkRhX1J5ZVlodTl1alVpSUs3NkVZQVVmOGgwQUkxVUVKNVdWTkR4SzdPbTJEcTVTWThjYTZidlBtRTRydnlIUlRjNnI4UnVNdVl4bHYzWC1SekxNN2J3?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### Amazon Just Launched a Frontier AI Model That Runs Entirely on Its Own Chips. Here's What That Means For Nvidia Investors.
- Summary: Amazon Just Launched a Frontier AI Model That Runs Entirely on Its Own Chips. Here's What That Means For Nvidia Investors.
- Date: 2026-12-05 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9gFBVV95cUxNSmFBZ0tHVmYzM0o0bjFudkRSNDF1RHRzWTZVdDZNaXpCdDZGbmJxZmk2c05uOXdHZnhvV2Yyc193UFZ6aV9LTS1ta2d5OTZSZHF6bnBzWU94Y1dOU1ltbnplT1pWVHRhb01SeFdSeWMwd1NONE92Wnc1Wk1WNUFoRHc0Rm9UU2NUbkZEQ3pGdjNPT3NySGkyM0FPUHl2TXktY1FHMjM3d29zWUs4U09uekJIXy10YkU2TGJJT0NBWllPbENMemtBZnV1TzBQLTJDdEFDZWN2WEQxbEp2TkdxUG1sSkJrLUZsVDVOcVhTaF9vclp1U0E?oc=5>

### How to Play AMZN Stock as Amazon Rolls Out Project C2
- Summary: Amazon introduces Project C2, signaling new strategic initiatives.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPa3JaV00tSFlObW9GdEVEUFp5aS03MmNWVFJwSEhZWDRyMDBCVzgtZ2JiSXd1ZlNLZDF6NFZuYzdxdS1HWWhIb19hUi04Vk1FeFdYNXdDWVdhY3BFbUp0VTJDRDVfVndNeHRUSGJqbTRmdFY0elRYYWp6OG9hYTZpbUlPZFJYR0p2d01CMElzUzZxTEIySmM5c2JQM05sdw?oc=5>

### Amazon Stock Dips: What's Going On?
- Summary: Amazon shares dip; article explores causes.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5>

### Amazon's AI Spending May Slow, Then Grow Strongly Again (Rating Upgrade)
- Summary: Amazon forecasts a slowdown in AI spending before a strong rebound, indicating future investment potential.
- Date: 2026-12-02 | Impact: medium | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxQUEM4Slc5VDhveWNnVV8xOEJtQ0QxeUZjdkU3UUQ0TGpMSnRDZ3o4V3NQZTFMaVk1Q21rNnk5VngzeE1Qb3gxb2E1RmIyYXBVMFdlekxVQU1uMEVkVzJVMFNmcVhoSzRqUGRwT3E5NEpQbTltMkJEQ29zSzFEZzVNeTlNMDdfMTlxVzN0WmN1UnRiblN0ZHdtcEtkSHFrbHJTUWc?oc=5>

### Amazon proposes $13B convertible debt sale (AMZN:NASDAQ)
- Summary: Amazon proposes $13B convertible debt sale.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPSm9nTFdvanllZE51a09jcWt2VWFiT1cwcGdDSHFKck94N3FQTzJ0NmVmYnhqYkZ3SUNXcVRoTXlTXzE1cmZtQlUtck5pZU1HQ21tdE5IajJYLXJqYlZ2aFdkNzN5bjZQUzZzYV9KN3FmNlFkeGUyTUxPOURlMmt5MEFJd3lNQQ?oc=5>

### Amazon said to target Nvidia with new AI chip business (AMZN:NASDAQ)
- Summary: Amazon plans to target Nvidia with a new AI chip venture, indicating a strategic partnership.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5>

### Amazon banning AI toys that discuss dangerous and inappropriate topics with children (AMZN:NASDAQ)
- Summary: Amazon bans AI toys that could expose children to harmful content.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOMkRUYmExcC1hYjhXblloR0c4WTVJNmdDVVNSVFhrTEVXdGxkSng0VnlEZmVzYU5UWTdYZGVzWlZKVThwV1RtUTlCaGg0VUJwNmhwMXNPM0YteEdweGhwU2NELWduR19oLVh2YUtLWU9aS3FWbmFodlExVUN2RWVudnJpOUNRd2NyTkloc0ZsbWhfNmotNlp1YVRhUzJnU1hDLXp3Z056XzZkQzl0TU9fYUx5cDNMTDhBU3pnMThfVQ?oc=5>

### Amazon.com, Inc. $AMZN Stock Holdings Trimmed by Impax Asset Management Group plc
- Summary: Impax Asset Management reduced its Amazon holdings, indicating a potential shift in investor confidence.
- Date: 2026-12-06 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitwFBVV95cUxNQ3k4bXdvVkxvcUU0UG5RX3lyb29TemtNOXQzbUFVLVB2YVl5UFBHM2pZX095aUdJb0JENVVnRUhMdGxXb0Z0bEttOTRhSWVRenA5eGNISm9ubE16cVZxN09GM1pjOU5WUGhSUXlzbG9DWWR1dEtvTC1rejlUX19aWmRsNnEtS0pjaFpMUUN5WDJkU29DalB2YnhDU3NXWTljSG9XbUVlS3AtZUdLZ0hPVXhzRnMwVXc?oc=5>

### Amazon Stocks Slide 2.03% While AWS Promises 10x Compute From Trainium 4
- Summary: Amazon shares fell 2.03% as AWS announced a 10x compute boost from Trainium 4, signaling mixed market reaction.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiywFBVV95cUxQSlg3MUFKaTNxaDdhQzRvbTNrdUJrTUpZeEYzbDZSSmhrY2xsTXhNRHpiWlVPWnNzMHVfQjg2azEtNVpUWUFaR0w4Q2k4STRWdXdzbHkyaHRZUE1GdWdheER5VV91QUczeXFGc01seDBwZlZnR2J0YTZhVC1vMUgyY25MYTlyazU2bFZlZGdFM05SX0Y0Smo4VU45U25aTDNoUEIwNF9tdG1VV2Fvc1Q2Vmh5Tk5YLU1pRTFRY0pLRGpWU1VJZm1CdDFnMA?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AMZN** | **20.58** | **4.48** | **16.02** | **12.10** | **2,752,159,940,608.00 USD** | **11.09** |
| WMT | 48.02 | 10.03 | 23.54 | 5.20 | 1,003,745,312,768.00 USD | 11.31 |
| MSFT | 23.49 | 7.10 | 16.58 | 18.80 | 3,341,787,594,752.00 USD | -5.64 |
| GOOGL | 14.80 | 5.32 | 18.39 | 24.70 | 3,508,584,841,216.00 USD | -9.91 |

Peers fetched as_of: 2026-12-06; AMZN reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-29
- Next expected earnings: 2027-02-04 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-06

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMinAFBVV95cUxPcjA2bVhyWlhjREJRS0U3bGhRR05CNF9idHlFRE9lSlBNdzlvVWxvSTc3T01wdEx2bmp0RjM4VklmNU5FeHloc1RyOXBBU2pJQ0c4bWV0MGp0OWM3c2pNSUg2dTB1b2IxZ1dxWnZCT0Q0MVFEV3gwOHNjUUYxQkQ5VGxYUmZueVZpRmRLSFVMdDZFdGZpUVI2TGZTSTM?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQczB0WHkyYmg2cC1FNzhCWWFidWRrclRwa3VYbC1XY3k3dm5NOG5QUjIyMFZmSExiTGpxSlhDMFRlQ1dXdkJDX2Y0dzlWTEVxcjVtMmtGTW9Pdm9uNUp6ZTR0NlhwTThNdDNpNTJCYTVyc2p3eVNtMUxPWm5WeUlsb3JuSmFpTnVOckkwM0t3dDdwY0pMUWRJ?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQdFN2RjNiUmNjblNkZXBYQ1h6NThmSThyUlNld3BzQ01FQjJKTVNpZ0JSb0VDcWZ6SnNVejRTN1VmeUVWamk4b0ZhaGx5NEJBWlZBRXFiYmZiRmpUMkF4ZFFPUm9ib3lvNzFrb1NhUml3RjFESDFzWWgyT3A4YXhxRGNYaXpZc3JXSUhrSkNJbWptU1ExY0xubnJVbWZGYkl4MmUzSVRn?oc=5
- https://news.google.com/rss/articles/CBMif0FVX3lxTE1TRTdROGFQN1Ezb3pqX19INmV1YkkzcTRfZndnYUVVSzZYMHVwaHNEM2lMbnFkUlBmNFc3aHlJWGlTSXltcGtFUmdqdE10d0UxQlNKQTF0d283bTRVcktteG5OcWtHRkJIdWpOOERtT2hxbUppcTJCczlkQjl3Njg?oc=5
- https://news.google.com/rss/articles/CBMigAFBVV95cUxOQjVPZFRFYjBvSjFwcDhRRFFaa2s1bUFkYzNiWmQxSDl5NHk1cDBzVXBjNnMyN2twaFZmQjV2YVFjNGJxZG1rSENWMDdqRS0zWWR1eEVRNWVHTFNvZ0p6Z1k1Y1loVndqNHg3VGNqUFcxdnRRUjVFeDhiSUg5NTZVMA?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPekNtVE9LbGxRaVJOajR0dkRDalpxOUVBXzVYSzZfOUVVTjEwZkVZVUNsSlM0aEVkcE0zQy11bi1HaVBUS3hKckxRZ1dEcEs1TWdYRUhPb0xTMFd5elkyNFJLNWo4TUVoQzNhN01STUpkM1dDeHdQZWMtaWRqOUEzcE4wbWFiZzVOSjVLeGhzaUt4MF83Wmo2YU1R?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPQzdCQjJ1SVJSVUpVQmpCY2VpM2NkOTJDQzhrZWRiTlU0LUItUGtHakdSZkE4TFRoVEdLT24tUHk3c3Z6MFYwREFZWm9jX0RQNkR4WkVXSkEtdFg3MWx5ZmczLU5xb2RlM0pyOE1lT0N2bFhsQ1A0TFRkd1JwYmcwWVZ0NnBRWVl1OWxOeFVPWEE2YnlleUJ1Y2I2UmlrNW15cEliUElXX0piZVFiY2g2SmVYZnpZSDVQYk5pdUhGeUM3RGN4UHFV?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNS0tEZEM2alBrMDZFekxoTHh4UTNiUG5aN3gzc3M4dU5fcjFvQ3I0cngxWGlhb1lZXy1fTmVLYmp4N1JEcDFybElhTHNfYWVwN2JHLXc4c2NDNjN1TjFtaDhTUElkUERaM2psUmpLOWJNSEktSjI1YzlFZXlSbTVtS2xoVUpkeThrNGtzaVZxUWRielNMclJKUFBB?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxOMkRoRWlMa3pST09NN0VmcnNGSUNYRVFHSjJ0d3RzcUxDRzJPbzVnN0NYRm44WVJIcnZKU2tMSGQ1blZkcjU4UVY0V0xHdkRKU252YnNfODdDZ1pkMEFVdkdMY0U2aWNzZkw3SFpRUkpqcDVvVkRhX1J5ZVlodTl1alVpSUs3NkVZQVVmOGgwQUkxVUVKNVdWTkR4SzdPbTJEcTVTWThjYTZidlBtRTRydnlIUlRjNnI4UnVNdVl4bHYzWC1SekxNN2J3?oc=5
- https://news.google.com/rss/articles/CBMi9gFBVV95cUxNSmFBZ0tHVmYzM0o0bjFudkRSNDF1RHRzWTZVdDZNaXpCdDZGbmJxZmk2c05uOXdHZnhvV2Yyc193UFZ6aV9LTS1ta2d5OTZSZHF6bnBzWU94Y1dOU1ltbnplT1pWVHRhb01SeFdSeWMwd1NONE92Wnc1Wk1WNUFoRHc0Rm9UU2NUbkZEQ3pGdjNPT3NySGkyM0FPUHl2TXktY1FHMjM3d29zWUs4U09uekJIXy10YkU2TGJJT0NBWllPbENMemtBZnV1TzBQLTJDdEFDZWN2WEQxbEp2TkdxUG1sSkJrLUZsVDVOcVhTaF9vclp1U0E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPa3JaV00tSFlObW9GdEVEUFp5aS03MmNWVFJwSEhZWDRyMDBCVzgtZ2JiSXd1ZlNLZDF6NFZuYzdxdS1HWWhIb19hUi04Vk1FeFdYNXdDWVdhY3BFbUp0VTJDRDVfVndNeHRUSGJqbTRmdFY0elRYYWp6OG9hYTZpbUlPZFJYR0p2d01CMElzUzZxTEIySmM5c2JQM05sdw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPOWlEamdnQndUbHVvOE5iVVYyY3BYTlRNNzFaenIzeVFJOUNqazA0bndydFRySkNXcjNQdG13VFJiWERITmotS2NHZUVUVVJ4X1puS0tISXVmS1g3OW5LbElfN0VkSmhGSVhSYWlGNTRQVzk4QWppVGxrYjZveldNelgzc1hfMllrak1nR094cHNIdFRzMXQyRw?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxQUEM4Slc5VDhveWNnVV8xOEJtQ0QxeUZjdkU3UUQ0TGpMSnRDZ3o4V3NQZTFMaVk1Q21rNnk5VngzeE1Qb3gxb2E1RmIyYXBVMFdlekxVQU1uMEVkVzJVMFNmcVhoSzRqUGRwT3E5NEpQbTltMkJEQ29zSzFEZzVNeTlNMDdfMTlxVzN0WmN1UnRiblN0ZHdtcEtkSHFrbHJTUWc?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPSm9nTFdvanllZE51a09jcWt2VWFiT1cwcGdDSHFKck94N3FQTzJ0NmVmYnhqYkZ3SUNXcVRoTXlTXzE1cmZtQlUtck5pZU1HQ21tdE5IajJYLXJqYlZ2aFdkNzN5bjZQUzZzYV9KN3FmNlFkeGUyTUxPOURlMmt5MEFJd3lNQQ?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQQ1c3R2lFSWNwZmxQMS12NFQtSWprY2JlNVJaNHZHM1hnVE9yT1l4V1BjLUZpRUo1R0dKSVEzb3l0Zk1MeFRYakVETkdKVEdjNnZmOGJYbzc3bkZNQ1JLSXEtMy1tOUhoakYzNjJ4X1JxbFR2TjlwMnRYcVplR1FfRXdYZUlJNHA3eEJnVDc0TkpDdjF3ZWgw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOMkRUYmExcC1hYjhXblloR0c4WTVJNmdDVVNSVFhrTEVXdGxkSng0VnlEZmVzYU5UWTdYZGVzWlZKVThwV1RtUTlCaGg0VUJwNmhwMXNPM0YteEdweGhwU2NELWduR19oLVh2YUtLWU9aS3FWbmFodlExVUN2RWVudnJpOUNRd2NyTkloc0ZsbWhfNmotNlp1YVRhUzJnU1hDLXp3Z056XzZkQzl0TU9fYUx5cDNMTDhBU3pnMThfVQ?oc=5
- https://news.google.com/rss/articles/CBMitwFBVV95cUxNQ3k4bXdvVkxvcUU0UG5RX3lyb29TemtNOXQzbUFVLVB2YVl5UFBHM2pZX095aUdJb0JENVVnRUhMdGxXb0Z0bEttOTRhSWVRenA5eGNISm9ubE16cVZxN09GM1pjOU5WUGhSUXlzbG9DWWR1dEtvTC1rejlUX19aWmRsNnEtS0pjaFpMUUN5WDJkU29DalB2YnhDU3NXWTljSG9XbUVlS3AtZUdLZ0hPVXhzRnMwVXc?oc=5
- https://news.google.com/rss/articles/CBMiywFBVV95cUxQSlg3MUFKaTNxaDdhQzRvbTNrdUJrTUpZeEYzbDZSSmhrY2xsTXhNRHpiWlVPWnNzMHVfQjg2azEtNVpUWUFaR0w4Q2k4STRWdXdzbHkyaHRZUE1GdWdheER5VV91QUczeXFGc01seDBwZlZnR2J0YTZhVC1vMUgyY25MYTlyazU2bFZlZGdFM05SX0Y0Smo4VU45U25aTDNoUEIwNF9tdG1VV2Fvc1Q2Vmh5Tk5YLU1pRTFRY0pLRGpWU1VJZm1CdDFnMA?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
