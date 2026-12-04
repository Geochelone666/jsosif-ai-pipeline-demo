# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:06:44.424064+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 10, 'unknown': 0, 'irrelevant': 8})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 14 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 627.5100 |
| Return 1D (%) | -2.9073 |
| Return 1W (%) | 2.8890 |
| Return 1M (%) | 1.0434 |
| Return YTD (%) | -4.6910 |
| Return 1Y (%) | -1.5574 |
| Annualized volatility (%) | 42.8060 |
| Beta vs SPY | 1.4012 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.1749 |
| Downside deviation (rf=0, %) | 28.4545 |
| Sortino (rf=0) | 0.2631 |
| Historical VaR 95% (1D, %) | 3.8949 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4915 |
| Tracking error vs SPY (%) | 37.7635 |
| P/E (trailing) | 20.70 |
| P/B | 5.89 |
| EV/EBITDA | 14.08 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 17.65 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.05 |
| MA50 | 664.7008 |
| Close vs MA50 (%) | -5.5951 |
| MA200 | 626.6167 |
| Close vs MA200 (%) | 0.1426 |
| RSI (14, Wilder) | 49.2352 |
| MACD (12,26) | -5.3021 |
| MACD signal (9) | -11.5645 |
| MACD histogram | 6.2625 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 627.5100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.9073 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.8890 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.0434 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.6910 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -1.5574 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.8060 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.4545 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.2631 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8949 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4915 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.7635 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.4012 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.1749 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.6475 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0504 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 20.7031 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 49.2352 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.2625 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.5951 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.1426 -> Slightly above the moving-average trend level.

## TAILWINDS

### 1 Stat That Makes Meta Platforms Hard to Ignore This December
- Summary: A key metric highlights Meta's resilience in December, boosting investor confidence.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxOblZ6MU9XVDJfemVVcERfbnZmdldrNnRkSmNpRVhkT0xISENLdDZTcmt4MkJvdktuNWdwQ3MtU3dqNVdMb01BVF9kMWdnQUJQNURON1ZKV2pNMGRpQXd4TW5BWHdXcDBvOGRBZ3F4ZmFrSDh0VWVWSVZraVZrSmlhNU9HT1lhcXM?oc=5>

## HEADWINDS

### Meta Stock Moves Lower: What's Going On?
- Summary: Meta Stock Moves Lower: What's Going On?
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5>

### Meta Platforms (NASDAQ:META) Stock Price Down 2.9% Following Insider Selling
- Summary: Meta Platforms (NASDAQ:META) Stock Price Down 2.9% Following Insider Selling
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxQZDVVcE9Vd1BPTHAxTno5NWNMTU9zd2Vsb09ESkJHcWhsWkV1VzVLWHF0MnlfbGxvU3JHSFFJLWVFVWxEYzhVWFdhU2k1STNXdDZ4X0drYVpwcW1Bbm5BUU1zRzc3QkdkY1dfLXpNWk1RLWN6QW9hdVZFNGFSOUsxTW1LSGtCZVR0Qm1Ibm5QQ2FSZXlrQlh5RG1Bb2dEdXk1NllGdzByTl9iNFNNdjFmZVRhbzFlbUFzMVlYUk9JekplRV9Oa1NQZWN5dTQ?oc=5>

### Meta Platforms (META) Stock Sinks As Market Gains: Here's Why
- Summary: Meta's shares fell despite broader market gains, indicating potential concerns.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5>

### Why is Meta Platforms stock sliding today?
- Summary: Investors question Meta's recent stock decline amid market volatility.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxNN2xlVjZxV0dwOXJCUDd4TVFkdnl0TFpyNW9tVDhJX0VVSVlaNTJlOERGWW5rOGIzcHJ0eGdDZTF6OElYUlc3RlBkc21keFNnTnNEcG4tWjE2QkJhU2RsRWo3bGpRclI0bVlHNWItMEc5UThUbWhsbWVDNHJQZUZqUHRNbG11NW1nMXBacVFacUhla21yaFpRcnk2ZWhOeXE4Y1drcDZ3?oc=5>

## CATALYSTS

### Meta Announces Quarterly Cash Dividend
- Summary: Meta Announces Quarterly Cash Dividend
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOMlJORk9udGJ0NWJERkREZWNwME1nNVBOdUtVZnNaYkJubDdfeTdRd3d5djZBbzBEeTA3UUtNVGtBdzVvVlRSd3lqS3RLcTVCT19WV3M4ekZPT0NOWDV1NHM4RTRXcVVSSkVaN2NNX3hMS3RYUk1GMmQ1aF9LR0lpWkJWYW5DMnp1ZVNzX01QYnNDeG5WejloQ1gwaVdPVjdfYjR4X01B?oc=5>

### Meta Platforms (NASDAQ:META) Stock: Shares Ease While a New Class C Stock Dividend and Q4 Revenue Outlook Draw Focus
- Summary: Meta Platforms (NASDAQ:META) Stock: Shares Ease While a New Class C Stock Dividend and Q4 Revenue Outlook Draw Focus
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi5gFBVV95cUxQS2FVbDlWWFItR2pPVHA0NUJYSENKeEVhZTdZeU0wcXpVcDRiZ3JiREpLOW5Jc1ZURE5lc1NUb21WZnpYQzVCa3VQZmZJdmZGb1FWUVpmcXNacDNWeHRqekppSUFFSU1ZTTVZYnN2bkRlSzdZUmh4VFQtQ1pLaS1fME1VRTdXUTBFeVlPcGt6SFROdGVBNTNBMTY4NVhtZFhvdVdNVjVXbjFYTWVSVjA0RFJ6VXlBdkQ4RFBGT18weC10YUtZYmpMX0JhUVJ0SEJCMGN0VTRrQ1BvSUF2azFGdy1tWWlIZw?oc=5>

### Meta Stock And 2 AI Infrastructure Picks With Quality Growth Earnings
- Summary: Meta Stock And 2 AI Infrastructure Picks With Quality Growth Earnings
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTFA2Nm9fOTVOWWc2dElhbVJMcU1qc0h5MElNanFDdUh2UVhQWm1RTUZWZTNLb3BJQWVDTmpZRXVOdlFVUXY4bnZERk4yYi1qd3N0TEd1SzAybkk?oc=5>

### Launch of Agentic AI Tool ‘Muse’ Validates Meta Platforms’ (META) Heavy AI Infrastructure Investments
- Summary: Meta launches AI tool Muse, underscoring its heavy AI infrastructure investment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPbXcwak96bkxfc3BSU1J0Qk9uYVpRazlpWmZfQllVc2ZEbENUMWQyTGFmV2o0cl84ZUVuV2wxY1FqRWgyc1gzMDk4UlRzYnBHY3dnU3Z4dHdhLWItZlppMGs0M1oxZHJoUFF6SWFzdXF3SzMtcnRrRkE2SkdSVmxlRXJ3elBXaUh0X29xcFJHQWVfQmwwZmc?oc=5>

### Why Meta Platforms (META) Stock Is Down Today
- Summary: Meta’s stock fell today due to market concerns, reflecting short‑term volatility.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPUTNYZThZNEViMlRVM19hTC1BX3lXam9Ldzc4dTVSRkF1QXdlbDNhell5SW1KTEMwWDVxTUIyNC00YzdLQm10TUYwbWlBRFlqQW5qdDZYdWhxV3V6V21ISlZQNDVpNk5nNWdleFVXUHFSMlotbWVmUG1RTDZyT1Z0bmVJdE1zX0VpMmc?oc=5>

### Why Meta stock is rising nearly 3% on Tuesday?
- Summary: Meta’s shares gained nearly 3% on Tuesday, indicating positive investor sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPU1dYa2NnUTBGQm5GTTBZS2N0WjN2bW9mdWpFUkhGc2RFbFJBeHBiRmlmZm5kM1lRZENnbnJxSWxzMV82Y283WVVrVlhpU244YlM2LXgwRktEbzVKU3N6YXNIcjdCUmRsTVYwU3NMRTV0NjdXSGVOeURfQnJPT3JJMGtXUUlzY2J1b2xlQWxBbUt1SHQxTXp6NVRBU0ZsYzNMNl9paTd4NXp1SlFUSWhQTGJoTTRwcE9JcGJ6YQ?oc=5>

### Will Superintelligence Change Meta? Alexandr Wang’s AI Warning Explained for META Investors.
- Summary: AI warning suggests potential long‑term risks for Meta’s future operations.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxNOWRuUkFscVZPblNnS1l4ME9ZUVNIZ2k5NWNGZkxkQm9ET05CR0d0RlI5WEZ0SzdNaWNKZGx2SGRKVUV4Vll4azJNZzJKRTNWeFloNzdZVGhXTVF4OGdxdkE1SDlpdE9IcWFnb2RwZ0RFdjdzUW1scTlTRXI5bmphOUw4SjdiS2xyaHh3aUhZR0hQWG4wb2tGT3NtdlBaUmJpcmhiR2xPOFQ5cVk?oc=5>

### Strong Ad Revenue Acceleration Reaffirms AI Monetization Strategy for Meta Platforms (META)
- Summary: Meta reports accelerated ad revenue, reinforcing its AI-driven monetization strategy.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNZ1NTWlpPOEFqS1Y0R3ZPZlFuNGl4U2NleE5wN3hrZUoxWmFiWHV5N2xlbUVZN1FfVDFxNkRGZDRaRUNTWFdYQTJzOVVLeHNiYUhpd19LaEk0Snloa0dxcnphOFNoX3F1QzVLWDZkSWRGb3B0UGYxcjNkTU5JR2YtanlUUWt0X0FtbnNINng2RDdPR2NtZHQ3cElQS0Z0VllfSTU4?oc=5>

## RISKS

### Do You Really Understand Meta Stock’s Risk?
- Summary: Highlights potential risks associated with Meta’s stock, prompting investors to reassess exposure.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5>

### Nvidia, Alphabet, Oracle, and Meta Platforms Are Rattling Wall Street With This $20 Billion Warning
- Summary: Meta’s warning signals significant market concerns, possibly affecting investor sentiment.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNSFJiYWZacGdmYkJCdlE0SllyeHEwMFNTRU1fR1VVM3NWU3dHZnRBOGpfYm1HTzF5aDA1Q3lYNVN3RWVaSURCa21MNm1HVkU0cy1GMi1PWllZUGNVT2NFLW5ocWtBUmpUT0J4Wk1DV2VES0RNOTZWZmtLdWdaT0p4ZkMzQm5zVjh3c3NtUzhrQmxGdEdvbE4tdExjSEpaZlRXclNrcHlBQ0FtbmxtZE5mdl9ycWZUQk1EX1NMdTQ0ektyVDdsWVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **20.70** | **5.89** | **14.08** | **26.10** | **1,604,066,869,248.00 USD** | **-1.56** |
| GOOGL | 15.23 | 5.44 | 18.81 | 24.70 | 3,586,282,487,808.00 USD | -8.50 |
| SNAP | N/A | 4.32 | 58.30 | 14.30 | 9,686,095,872.00 USD | -26.76 |
| PINS | 89.71 | 3.97 | 40.77 | 11.90 | 12,347,624,448.00 USD | -21.45 |

Peers fetched as_of: 2026-12-03; META reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-03

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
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

- https://news.google.com/rss/articles/CBMihwFBVV95cUxOblZ6MU9XVDJfemVVcERfbnZmdldrNnRkSmNpRVhkT0xISENLdDZTcmt4MkJvdktuNWdwQ3MtU3dqNVdMb01BVF9kMWdnQUJQNURON1ZKV2pNMGRpQXd4TW5BWHdXcDBvOGRBZ3F4ZmFrSDh0VWVWSVZraVZrSmlhNU9HT1lhcXM?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQQ2xCZXFGR1IzRVdqY1JPQ1lzTEgwSFZhU0dWakhfMFQ0cHFEN0RYbTVsaDIxLXhiYnBLUWVadzdiMTBxR0RFV1d4aWx6VVZFbHJQUGgyMmw4ODJ0X081Y3g0ZU5lZHllb3E4TGtqMXVyeGJRa3pnQTRQZkg4UGEzc01WQkl3eHZLTk1tdkw0bHVrNmZrM084dnoxSQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxQZDVVcE9Vd1BPTHAxTno5NWNMTU9zd2Vsb09ESkJHcWhsWkV1VzVLWHF0MnlfbGxvU3JHSFFJLWVFVWxEYzhVWFdhU2k1STNXdDZ4X0drYVpwcW1Bbm5BUU1zRzc3QkdkY1dfLXpNWk1RLWN6QW9hdVZFNGFSOUsxTW1LSGtCZVR0Qm1Ibm5QQ2FSZXlrQlh5RG1Bb2dEdXk1NllGdzByTl9iNFNNdjFmZVRhbzFlbUFzMVlYUk9JekplRV9Oa1NQZWN5dTQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNN2xlVjZxV0dwOXJCUDd4TVFkdnl0TFpyNW9tVDhJX0VVSVlaNTJlOERGWW5rOGIzcHJ0eGdDZTF6OElYUlc3RlBkc21keFNnTnNEcG4tWjE2QkJhU2RsRWo3bGpRclI0bVlHNWItMEc5UThUbWhsbWVDNHJQZUZqUHRNbG11NW1nMXBacVFacUhla21yaFpRcnk2ZWhOeXE4Y1drcDZ3?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOMlJORk9udGJ0NWJERkREZWNwME1nNVBOdUtVZnNaYkJubDdfeTdRd3d5djZBbzBEeTA3UUtNVGtBdzVvVlRSd3lqS3RLcTVCT19WV3M4ekZPT0NOWDV1NHM4RTRXcVVSSkVaN2NNX3hMS3RYUk1GMmQ1aF9LR0lpWkJWYW5DMnp1ZVNzX01QYnNDeG5WejloQ1gwaVdPVjdfYjR4X01B?oc=5
- https://news.google.com/rss/articles/CBMi5gFBVV95cUxQS2FVbDlWWFItR2pPVHA0NUJYSENKeEVhZTdZeU0wcXpVcDRiZ3JiREpLOW5Jc1ZURE5lc1NUb21WZnpYQzVCa3VQZmZJdmZGb1FWUVpmcXNacDNWeHRqekppSUFFSU1ZTTVZYnN2bkRlSzdZUmh4VFQtQ1pLaS1fME1VRTdXUTBFeVlPcGt6SFROdGVBNTNBMTY4NVhtZFhvdVdNVjVXbjFYTWVSVjA0RFJ6VXlBdkQ4RFBGT18weC10YUtZYmpMX0JhUVJ0SEJCMGN0VTRrQ1BvSUF2azFGdy1tWWlIZw?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTFA2Nm9fOTVOWWc2dElhbVJMcU1qc0h5MElNanFDdUh2UVhQWm1RTUZWZTNLb3BJQWVDTmpZRXVOdlFVUXY4bnZERk4yYi1qd3N0TEd1SzAybkk?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPbXcwak96bkxfc3BSU1J0Qk9uYVpRazlpWmZfQllVc2ZEbENUMWQyTGFmV2o0cl84ZUVuV2wxY1FqRWgyc1gzMDk4UlRzYnBHY3dnU3Z4dHdhLWItZlppMGs0M1oxZHJoUFF6SWFzdXF3SzMtcnRrRkE2SkdSVmxlRXJ3elBXaUh0X29xcFJHQWVfQmwwZmc?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPUTNYZThZNEViMlRVM19hTC1BX3lXam9Ldzc4dTVSRkF1QXdlbDNhell5SW1KTEMwWDVxTUIyNC00YzdLQm10TUYwbWlBRFlqQW5qdDZYdWhxV3V6V21ISlZQNDVpNk5nNWdleFVXUHFSMlotbWVmUG1RTDZyT1Z0bmVJdE1zX0VpMmc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPU1dYa2NnUTBGQm5GTTBZS2N0WjN2bW9mdWpFUkhGc2RFbFJBeHBiRmlmZm5kM1lRZENnbnJxSWxzMV82Y283WVVrVlhpU244YlM2LXgwRktEbzVKU3N6YXNIcjdCUmRsTVYwU3NMRTV0NjdXSGVOeURfQnJPT3JJMGtXUUlzY2J1b2xlQWxBbUt1SHQxTXp6NVRBU0ZsYzNMNl9paTd4NXp1SlFUSWhQTGJoTTRwcE9JcGJ6YQ?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxNOWRuUkFscVZPblNnS1l4ME9ZUVNIZ2k5NWNGZkxkQm9ET05CR0d0RlI5WEZ0SzdNaWNKZGx2SGRKVUV4Vll4azJNZzJKRTNWeFloNzdZVGhXTVF4OGdxdkE1SDlpdE9IcWFnb2RwZ0RFdjdzUW1scTlTRXI5bmphOUw4SjdiS2xyaHh3aUhZR0hQWG4wb2tGT3NtdlBaUmJpcmhiR2xPOFQ5cVk?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNZ1NTWlpPOEFqS1Y0R3ZPZlFuNGl4U2NleE5wN3hrZUoxWmFiWHV5N2xlbUVZN1FfVDFxNkRGZDRaRUNTWFdYQTJzOVVLeHNiYUhpd19LaEk0Snloa0dxcnphOFNoX3F1QzVLWDZkSWRGb3B0UGYxcjNkTU5JR2YtanlUUWt0X0FtbnNINng2RDdPR2NtZHQ3cElQS0Z0VllfSTU4?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNSFJiYWZacGdmYkJCdlE0SllyeHEwMFNTRU1fR1VVM3NWU3dHZnRBOGpfYm1HTzF5aDA1Q3lYNVN3RWVaSURCa21MNm1HVkU0cy1GMi1PWllZUGNVT2NFLW5ocWtBUmpUT0J4Wk1DV2VES0RNOTZWZmtLdWdaT0p4ZkMzQm5zVjh3c3NtUzhrQmxGdEdvbE4tdExjSEpaZlRXclNrcHlBQ0FtbmxtZE5mdl9ycWZUQk1EX1NMdTQ0ektyVDdsWVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
