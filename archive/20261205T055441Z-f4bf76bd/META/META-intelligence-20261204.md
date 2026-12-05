# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-04**
- Market data as_of: **2026-12-04**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-04**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-05T05:58:17.806730+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 3, 'ai': 8, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **11** exact headline/source/date matches; prior report **20261204T125203Z-1528874f/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 10 named publishers; 4 exact duplicates; 21 HTTPS source links; largest publisher share 23.81%; oldest publication 2026-12-01

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 625.7000 |
| Return 1D (%) | -0.2884 |
| Return 1W (%) | -0.5183 |
| Return 1M (%) | -0.6825 |
| Return YTD (%) | -4.9659 |
| Return 1Y (%) | -5.0954 |
| Annualized volatility (%) | 42.6703 |
| Beta vs SPY | 1.3881 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.0880 |
| Downside deviation (rf=0, %) | 28.4560 |
| Sortino (rf=0) | 0.1320 |
| Historical VaR 95% (1D, %) | 3.8950 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4910 |
| Tracking error vs SPY (%) | 37.6318 |
| P/E (trailing) | 21.35 |
| P/B | 5.87 |
| EV/EBITDA | 14.04 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 17.54 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.05 |
| MA50 | 661.6630 |
| Close vs MA50 (%) | -5.4352 |
| MA200 | 626.5295 |
| Close vs MA200 (%) | -0.1324 |
| RSI (14, Wilder) | 48.7654 |
| MACD (12,26) | -4.8120 |
| MACD signal (9) | -10.2140 |
| MACD histogram | 5.4020 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 296, 'SPY': 296}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 625.7000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2884 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.5183 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.6825 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.9659 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.0954 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.6703 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.4560 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.1320 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8950 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4910 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.6318 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3881 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0880 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 17.5388 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0534 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.3477 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.7654 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 5.4020 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -5.4352 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -0.1324 -> Slightly below the moving-average trend level.

## TAILWINDS

### Meta Stocks Rise 2.11% as Barclays Backs $880 Target on AI Revenue
- Summary: Meta Stocks Rise 2.11% as Barclays Backs $880 Target on AI Revenue
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxOX2R3cTVVWFBBN29GLXZGdnRNQmtTMS1HVnpjMmVCelNqLXQ1c1Z6TGRiTXlHMU8xZXNHQWU5Z0tJdXFFN29lUDQ5OUNGRFBlLXJQSnN1MUdMQWhkSzkxSVRoeHdFakY1dzQyclRJRzlrY1otbkpMV01EVk43dFdHOVZXVHgyVW9ERmlzOW1IOXRHRmZybldkV2EzbVhoT0tTY25JYTI3cFdENVR4Y202ZGJwU1B4TFZQYjR6Ukg3ZzhOZw?oc=5>

### 1 Stat That Makes Meta Platforms Hard to Ignore This December
- Summary: A key statistic highlights Meta's resilience and market presence, reinforcing investor confidence.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihwFBVV95cUxOblZ6MU9XVDJfemVVcERfbnZmdldrNnRkSmNpRVhkT0xISENLdDZTcmt4MkJvdktuNWdwQ3MtU3dqNVdMb01BVF9kMWdnQUJQNURON1ZKV2pNMGRpQXd4TW5BWHdXcDBvOGRBZ3F4ZmFrSDh0VWVWSVZraVZrSmlhNU9HT1lhcXM?oc=5>

## HEADWINDS

### Meta Stock Moves Lower: What's Going On?
- Summary: Meta Stock Moves Lower: What's Going On?
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5>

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

### Strong Ad Revenue Acceleration Reaffirms AI Monetization Strategy for Meta Platforms (META)
- Summary: Meta reports accelerated ad revenue, reinforcing its AI-driven monetization strategy.
- Date: 2026-12-03 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxNZ1NTWlpPOEFqS1Y0R3ZPZlFuNGl4U2NleE5wN3hrZUoxWmFiWHV5N2xlbUVZN1FfVDFxNkRGZDRaRUNTWFdYQTJzOVVLeHNiYUhpd19LaEk0Snloa0dxcnphOFNoX3F1QzVLWDZkSWRGb3B0UGYxcjNkTU5JR2YtanlUUWt0X0FtbnNINng2RDdPR2NtZHQ3cElQS0Z0VllfSTU4?oc=5>

### Why Meta Platforms (META) Stock Is Down Today
- Summary: Meta’s stock fell today due to market concerns, reflecting short‑term volatility.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxPUTNYZThZNEViMlRVM19hTC1BX3lXam9Ldzc4dTVSRkF1QXdlbDNhell5SW1KTEMwWDVxTUIyNC00YzdLQm10TUYwbWlBRFlqQW5qdDZYdWhxV3V6V21ISlZQNDVpNk5nNWdleFVXUHFSMlotbWVmUG1RTDZyT1Z0bmVJdE1zX0VpMmc?oc=5>

### Why Meta stock is rising nearly 3% on Tuesday?
- Summary: Meta’s shares gained nearly 3% on Tuesday, indicating positive investor sentiment.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPU1dYa2NnUTBGQm5GTTBZS2N0WjN2bW9mdWpFUkhGc2RFbFJBeHBiRmlmZm5kM1lRZENnbnJxSWxzMV82Y283WVVrVlhpU244YlM2LXgwRktEbzVKU3N6YXNIcjdCUmRsTVYwU3NMRTV0NjdXSGVOeURfQnJPT3JJMGtXUUlzY2J1b2xlQWxBbUt1SHQxTXp6NVRBU0ZsYzNMNl9paTd4NXp1SlFUSWhQTGJoTTRwcE9JcGJ6YQ?oc=5>

### Meta Platforms stock price target held at $880 by Barclays on AI revenue outlook
- Summary: Barclays maintains a $880 price target for Meta, citing strong AI revenue prospects.
- Date: 2026-12-04 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1gFBVV95cUxOWlRjdkdlR1lzby1LR1NJRFZfdm13SHpZZHJGU2E4Zkh2ZkNyS1dmNHYtUXo1ZkExb1h6aUNPX01RS19sbVY5Ylg3ZzZLbVVheHM3UHhhdFNUUEU2UzdFYmd3RkFUeG91Sjhfa2l0MkliVmhkZDVFSVJoVWFwX096WFhCdk9YWVBtQ01JZDhpZDhiR2I1S0VMUC13cm5EV3FxeUIxQ1ZIdWREVC04QW9JZ25FbHo5eE9ERFFVTjhUdTZ2MXBjY01wTGlGMEFiWWdDd3Q4TXlR?oc=5>

## RISKS

### Do You Really Understand Meta Stock’s Risk?
- Summary: Highlights potential risks associated with Meta’s stock, prompting investors to reassess exposure.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **21.35** | **5.87** | **14.04** | **26.10** | **1,599,440,158,720.00 USD** | **-5.10** |
| GOOGL | 14.80 | 5.32 | 18.39 | 24.70 | 3,508,584,841,216.00 USD | -9.91 |
| SNAP | N/A | 4.13 | 56.12 | 14.30 | 9,271,716,864.00 USD | -30.80 |
| PINS | 90.61 | 3.84 | 39.44 | 11.90 | 11,951,903,744.00 USD | -23.47 |

Peers fetched as_of: 2026-12-04; META reuses existing data (market data as_of: 2026-12-04); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-04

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

- https://news.google.com/rss/articles/CBMiwgFBVV95cUxOX2R3cTVVWFBBN29GLXZGdnRNQmtTMS1HVnpjMmVCelNqLXQ1c1Z6TGRiTXlHMU8xZXNHQWU5Z0tJdXFFN29lUDQ5OUNGRFBlLXJQSnN1MUdMQWhkSzkxSVRoeHdFakY1dzQyclRJRzlrY1otbkpMV01EVk43dFdHOVZXVHgyVW9ERmlzOW1IOXRHRmZybldkV2EzbVhoT0tTY25JYTI3cFdENVR4Y202ZGJwU1B4TFZQYjR6Ukg3ZzhOZw?oc=5
- https://news.google.com/rss/articles/CBMihwFBVV95cUxOblZ6MU9XVDJfemVVcERfbnZmdldrNnRkSmNpRVhkT0xISENLdDZTcmt4MkJvdktuNWdwQ3MtU3dqNVdMb01BVF9kMWdnQUJQNURON1ZKV2pNMGRpQXd4TW5BWHdXcDBvOGRBZ3F4ZmFrSDh0VWVWSVZraVZrSmlhNU9HT1lhcXM?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxQQ2xCZXFGR1IzRVdqY1JPQ1lzTEgwSFZhU0dWakhfMFQ0cHFEN0RYbTVsaDIxLXhiYnBLUWVadzdiMTBxR0RFV1d4aWx6VVZFbHJQUGgyMmw4ODJ0X081Y3g0ZU5lZHllb3E4TGtqMXVyeGJRa3pnQTRQZkg4UGEzc01WQkl3eHZLTk1tdkw0bHVrNmZrM084dnoxSQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOMGQxdHBJdVE3XzFoRDB2d1d2aHVMUkxYWjZjSnNrWkd2b2Z5OHJJZFlKVktsNUR4UWVOOWhaY3oxdF9ZaFpVSzVwc0RpeE5MR1EzUURJbUE1eVRVTGdHNjZtTF91UkhzTFoyd0pQRUQ2X3lYOEtoekFpWGdLOER6eF9QRE5JQi1FLU5xQ3BkTG5vZEJKWHhUZ0RQYTBuUEU?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxNN2xlVjZxV0dwOXJCUDd4TVFkdnl0TFpyNW9tVDhJX0VVSVlaNTJlOERGWW5rOGIzcHJ0eGdDZTF6OElYUlc3RlBkc21keFNnTnNEcG4tWjE2QkJhU2RsRWo3bGpRclI0bVlHNWItMEc5UThUbWhsbWVDNHJQZUZqUHRNbG11NW1nMXBacVFacUhla21yaFpRcnk2ZWhOeXE4Y1drcDZ3?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOMlJORk9udGJ0NWJERkREZWNwME1nNVBOdUtVZnNaYkJubDdfeTdRd3d5djZBbzBEeTA3UUtNVGtBdzVvVlRSd3lqS3RLcTVCT19WV3M4ekZPT0NOWDV1NHM4RTRXcVVSSkVaN2NNX3hMS3RYUk1GMmQ1aF9LR0lpWkJWYW5DMnp1ZVNzX01QYnNDeG5WejloQ1gwaVdPVjdfYjR4X01B?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxNZ1NTWlpPOEFqS1Y0R3ZPZlFuNGl4U2NleE5wN3hrZUoxWmFiWHV5N2xlbUVZN1FfVDFxNkRGZDRaRUNTWFdYQTJzOVVLeHNiYUhpd19LaEk0Snloa0dxcnphOFNoX3F1QzVLWDZkSWRGb3B0UGYxcjNkTU5JR2YtanlUUWt0X0FtbnNINng2RDdPR2NtZHQ3cElQS0Z0VllfSTU4?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxPUTNYZThZNEViMlRVM19hTC1BX3lXam9Ldzc4dTVSRkF1QXdlbDNhell5SW1KTEMwWDVxTUIyNC00YzdLQm10TUYwbWlBRFlqQW5qdDZYdWhxV3V6V21ISlZQNDVpNk5nNWdleFVXUHFSMlotbWVmUG1RTDZyT1Z0bmVJdE1zX0VpMmc?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPU1dYa2NnUTBGQm5GTTBZS2N0WjN2bW9mdWpFUkhGc2RFbFJBeHBiRmlmZm5kM1lRZENnbnJxSWxzMV82Y283WVVrVlhpU244YlM2LXgwRktEbzVKU3N6YXNIcjdCUmRsTVYwU3NMRTV0NjdXSGVOeURfQnJPT3JJMGtXUUlzY2J1b2xlQWxBbUt1SHQxTXp6NVRBU0ZsYzNMNl9paTd4NXp1SlFUSWhQTGJoTTRwcE9JcGJ6YQ?oc=5
- https://news.google.com/rss/articles/CBMi1gFBVV95cUxOWlRjdkdlR1lzby1LR1NJRFZfdm13SHpZZHJGU2E4Zkh2ZkNyS1dmNHYtUXo1ZkExb1h6aUNPX01RS19sbVY5Ylg3ZzZLbVVheHM3UHhhdFNUUEU2UzdFYmd3RkFUeG91Sjhfa2l0MkliVmhkZDVFSVJoVWFwX096WFhCdk9YWVBtQ01JZDhpZDhiR2I1S0VMUC13cm5EV3FxeUIxQ1ZIdWREVC04QW9JZ25FbHo5eE9ERFFVTjhUdTZ2MXBjY01wTGlGMEFiWWdDd3Q4TXlR?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxNbHd6ck5QMXNUS2R2ZldzaHBLOU1Ubng2R01wQmV2Tm5hdjkyRkdXcnZOQzFtZ1RJNDk5Vlo5NEJmMlVqMmp1YkYtSkpIdVpmdUt6YzZrOEdIU2h6RW1KTHAwVm4tbDVQel9lMmFSaU1hSWFFRGZtWklDbXFzeWt3ejM0cDg3c3JpRFFmRV9nT1BROHhzSTlQOWZqbjhwdTNQNkhRXw?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
