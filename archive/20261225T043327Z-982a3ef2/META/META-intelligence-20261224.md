# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-24**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-24**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-25T04:33:49.265780+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 13, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261223T044258Z-fd96427e/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **2**; {'low_uncalibrated_model_confidence': 2}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 11 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 37.5%; oldest publication 2026-12-19

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 736.8900 |
| Return 1D (%) | 0.9134 |
| Return 1W (%) | 4.7016 |
| Return 1M (%) | 25.0302 |
| Return YTD (%) | 12.0077 |
| Return 1Y (%) | 10.7560 |
| Annualized volatility (%) | 43.6014 |
| Beta vs SPY | 1.3302 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.4509 |
| Downside deviation (rf=0, %) | 28.6401 |
| Sortino (rf=0) | 0.6865 |
| Historical VaR 95% (1D, %) | 3.9703 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4836 |
| Tracking error vs SPY (%) | 38.5202 |
| P/E (trailing) | 25.14 |
| P/B | 6.91 |
| EV/EBITDA | 16.49 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 20.72 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.89 |
| MA50 | 648.5007 |
| Close vs MA50 (%) | 13.6298 |
| MA200 | 628.7030 |
| Close vs MA200 (%) | 17.2080 |
| RSI (14, Wilder) | 68.7488 |
| MACD (12,26) | 25.3761 |
| MACD signal (9) | 16.4159 |
| MACD histogram | 8.9603 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 736.8900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.9134 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 4.7016 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 25.0302 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 12.0077 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.7560 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.6014 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.6401 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6865 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4836 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5202 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3302 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4509 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.7236 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.8945 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 25.1412 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 68.7488 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 8.9603 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 13.6298 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 17.2080 -> Clearly above the moving-average trend level.

## TAILWINDS

### META Stock Rises Despite Netherlands’ Smart Glasses Ban
- Summary: META Stock Rises Despite Netherlands’ Smart Glasses Ban
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPbnh2YUttdmNBNFZKUHRQT2JNMVZveTJYSlpGeldPZGI4WG83dE1ObE9SejlQV3h3UVlWOTRaWEQ0NEIyWkpoWnF0R1lWdnYxRlJwVlFHN2wtQ3hJcEJNOWZaU0FJVjJYcU4xNGxnXy1aXzQtUllhQzFDYWFYempTd2NldU8xT3FQZmRCcw?oc=5>

### Meta Stock Continues to Climb Despite Dutch Smart Glasses Ruling
- Summary: Meta Stock Continues to Climb Despite Dutch Smart Glasses Ruling
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZWJJTEUya3VCSnl1SE9XMVEtaHZIUGZqcHBNUkdjRjRPMVhKem5WdGo4RzdqNzRPU1FsbUdkQVA0SzJ4d29GM0g3dGFpT3hjeVhDZDV4NmZxLURKVzc0U09EZTdRa3Y4NUhFWk5GczBUeFFMd0ZCU3k1Z2U4RDhpTTZ4aHduOGtteXFPYmd5ZVhNNFllZVU4aVZSWmtNekFVdnBkeVF2dGQyUF9jZFZ5d0ZRM19PU3lSSGtMYjFNTC1PeGM?oc=5>

### Meta Stock Is Having Its Best December Since 2013
- Summary: Meta shares hit a high, outperforming since 2013, indicating strong market performance.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxON3o5ejVPeXRENnM2dE92SzdrRDFEdkRtTUlENzNQVzVRWkhWTjlmU0g2bGhYNTlhd0k3YjNYYWRabDZWX1dZcmk2cGU2RU9GU0FpeHVYUS04d212eEZTYXIyVnpoUDNqT204M2VrVDM2YlhzWUQ5dW5CY25HMmpYc1pUNW44Wlp0MC1GXzRYNWY5YkFqc25oTHJyUWE?oc=5>

### Investor Sentiment Lifted Meta Platforms (META) Shares Following Rapid Adoption of Muse AI Agent
- Summary: Rapid adoption of Muse AI Agent boosts investor sentiment, lifting Meta shares.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcHFRZVZCTmFYcXdsZHljbUdkekhRYS1hR0llRk9fc05XRjFPNnJxN3lnU3N5MGM5RFRGNG4zRFJXZUM1RmlJc2xFLU9xT2VtVVVtSF9IMHlmWE1nM3hOMGZMUXlNdmxpRm1YUWpYNE1KbTVGa0tJYzRIenVzNWFwMjRWZTV4ckVyTFlXaThqSUIzS1VXSTFEMm9pV1E4RWJrTG4tRWpkdUw?oc=5>

## HEADWINDS

### Meta Smart Glasses Sales Banned In Netherlands Over Privacy Concerns
- Summary: Netherlands bans Meta smart glasses sales due to privacy concerns, harming product rollout.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRjhBdDY1djkydFZybXZheUpVYWtUckt5Z3ZtM0F3SV8zNGxLV1ZuNE8zMG5EZXlhenVnQU9IVGNCRFlRcG1XM1E0Ym5wcUNfSHJ5VnNlb1hmQ0RrS1FkcjRBNEx0WnNpSHNaNnBKdWx3bkpfLVUyclplMHUtaFEzZEJmQWdLYXVSaHdj?oc=5>

### Why Meta’s Smart Glasses Sales Ban Is a Warning Shot for the Stock
- Summary: Ban on smart glasses signals regulatory risk, warning investors about potential stock impact.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiekFVX3lxTE5OUm0wcWtHbmxRNTl0QVRlSWY3VXB0Qmx5emRJbm1qanlfMU42Z1NhZFBwSUc2ZThrUlNBSFRjbGkzNE9DNV9UX2pEcnJoVXFXb3NuTlJHMDBTRFEwV3hydDl6NllXbFd0ZFp4OGhuVXVLMXlqVmRESThB?oc=5>

## CATALYSTS

### Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Summary: Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5>

### Meta Platforms (META) Shares Soared Following Launch of Consumer AI Agent Muse
- Summary: Meta Platforms (META) Shares Soared Following Launch of Consumer AI Agent Muse
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQQ0RCdC0xc0RxaGpFdHNSQzMzX01lY29aZkJ0LUZxaGlxYlpLcElPT21CLWJnLVpncUMzaTZYNkUzdFJRcTNLSy13Y0NoZjJNckNEcnJoWHZqRkZaODhldlM5cDkyS3YxZm9JWi1uenZhc1hxM3BKVGMwQ2tka19WR0Y2ZXpfTjRIOFcwUlpFNG9XU21Lb3RrLWtB?oc=5>

### What's Going On With Meta Platforms Stock Monday?
- Summary: Discussion of Meta's stock performance on a specific day.
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5>

### 500 Million Reasons to Buy Meta Platforms Stock Today
- Summary: Promotes Meta stock as a buy opportunity.
- Date: 2026-12-19 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxORFI0dUlhZkZ1SjV2UERiXzVlcUNPM1lLUmhNUGpDbmxCVnlOd3djMmxYWlNTdmNfbGlDcXhzYUhsbWw5SWR0cnRBd2JpOWo3WC1Nb1EzelJaQjM5c05SVW1FNzF6UDBiTXFfYk54dU44amliYW1hd0dORnhFR011bWVtX2tUdnpPSXA0M0VxT25DOVhkUVdXQw?oc=5>

### Meta Platforms, Inc. (META) Is a Trending Stock: Facts to Know Before Betting on It
- Summary: Overview of Meta's current market status.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOU3g4VXpQdkV1YVI5OTN2dkhFWEh5Y0RFQnlUY2RyUjVpdHJfTmhfSHFBMFpfeUxXeHU2dXo1TTh3Qks2UHJna3g3RG1lSHJGOHlrSkpuNF9aeVdQc3l6VTJycnZiN3lLSVY2U0ZzWjFJdW82VEFlVjV2bzZQX2lpc1JpcVp2d0ZiMlJGQUVCMmU3VUJBNWpzeTJvWE12dw?oc=5>

### Meta Platforms (NASDAQ:META) Stock Purchase Revealed by Rep.
- Summary: Meta disclosed a share repurchase program, indicating confidence in its valuation.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNYmFCY3RiUzItc29UTUk0Q2ptRWJIbTc2NDNzTGxnVzdydTZhZjN2UFIxcUFSNDNzY3RnTE10bDI4WHBjNG50NTNhZTR2Y0JPLTJBdHU5NUNTdXdiVmR1bXNNZ1RwM1JIeUFCNUZrMkFGSlFQd0dwamV6N2dWQ3VkcUdZcWR1N1B1T1VzWFBVbjJrUFQzenlxdTlKRVdOTGpVQ3RoSUhGVWk5NWduNjRBcEwzZ0xQLXVVTXV3bQ?oc=5>

### Meta Stock Flattens: What's Going On?
- Summary: Meta shares remain flat amid market uncertainty, prompting analysis of potential catalysts.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPd1lXZXdnVHkwT2NWWEU2NHRxSU50dGI3bVlHdVd4VEh3NGQzOHdNRWRmcExVUEZibEwwcEg1NmF3Rk0wSG9ka3lIQWEzVnpFVXl1WFpvaVg2TUxpYTBBakVSRlRnX1FqaWc4SEoyTERILWRHMnYyeXMwRnpvVWRFalE0c1NnUlRvelBteVRzN3BjQVVmWnJUbm41SQ?oc=5>

### Meta Platforms (META) Is Drawing Fresh Attention So What Is Behind It?
- Summary: Investors focus on Meta’s recent developments, seeking insight into future performance.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5>

### Meta Just Made Another AI Monetization Move. What Does It Means for META Stock.
- Summary: Meta introduces new AI monetization strategy, potentially boosting revenue streams.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNMXBUX1VsZjdaaF9HN01hdlh0NVduN0lpRE1xX08yMUxiWFdpTTJ6c3hIb20wbUowNGNlUkRMdWJVcWs2TTJDWFlTbEVoS2tHTjlzbkhIUG9mbVVubG9wWjNQMFJXLXgzVGk3STNQR0l1VWIzRXZYcUItTjV3anlJXzVHX0VkM1phRWMtMGdmTUExTWM?oc=5>

### Meta’s 10-Year Run Has Been Massive. Can AI Keep It Going?
- Summary: Examines Meta’s decade-long growth and AI’s role in sustaining momentum.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPalR2YTFHNm1RR0hNRGFUTGRTa3B6MFpmbWZpTU56SDFnbWZKNm1OdjZ1TGN3UWxjTk05YTJYdkJRN0dhNFNxYnZXSFpFNHRuNEpyMURpcFotUU54ZXNCQmRJc1R4VTBHTVpxX1RxazU2dlI1aklmMWVlZUNQS2pKY1F0Vy1FOExVakRiUTJaVkp5RHZIVkRvUmVTMlVWNTdJ?oc=5>

### RBC Names Meta a 2027 Best Idea as Meta Stock Rises 3%
- Summary: RBC analyst labels Meta a top 2027 investment, driving a 3% stock increase.
- Date: 2026-12-21 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPNnk5bEh6RkswdC1rSXFXT1A3dVRtNGg3VGtmbHpKbDM0eDN5VUFPc1hzclI3RVk2LUEzeGVsVHNoOU9Lc0dSTHhzVHNrMDQ1OXF6MXpNQjI5aGNuUWpGa0hmSUh5SVFJUWZIYWRXWXlTMUFVcW9LRUxQY01ORDhGUFpQOVYtQ0FfSW9SdXhSWm04S0E?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **25.14** | **6.91** | **16.49** | **26.10** | **1,883,668,611,072.00 USD** | **10.76** |
| GOOGL | 15.15 | 5.46 | 18.89 | 24.70 | 3,601,035,427,840.00 USD | -6.49 |
| SNAP | N/A | 4.50 | 60.49 | 14.30 | 10,100,473,856.00 USD | -25.48 |
| PINS | 85.88 | 3.80 | 38.99 | 11.90 | 11,819,997,184.00 USD | -21.13 |

Peers fetched as_of: 2026-12-24; META reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-24

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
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

- https://news.google.com/rss/articles/CBMijAFBVV95cUxPbnh2YUttdmNBNFZKUHRQT2JNMVZveTJYSlpGeldPZGI4WG83dE1ObE9SejlQV3h3UVlWOTRaWEQ0NEIyWkpoWnF0R1lWdnYxRlJwVlFHN2wtQ3hJcEJNOWZaU0FJVjJYcU4xNGxnXy1aXzQtUllhQzFDYWFYempTd2NldU8xT3FQZmRCcw?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZWJJTEUya3VCSnl1SE9XMVEtaHZIUGZqcHBNUkdjRjRPMVhKem5WdGo4RzdqNzRPU1FsbUdkQVA0SzJ4d29GM0g3dGFpT3hjeVhDZDV4NmZxLURKVzc0U09EZTdRa3Y4NUhFWk5GczBUeFFMd0ZCU3k1Z2U4RDhpTTZ4aHduOGtteXFPYmd5ZVhNNFllZVU4aVZSWmtNekFVdnBkeVF2dGQyUF9jZFZ5d0ZRM19PU3lSSGtMYjFNTC1PeGM?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxON3o5ejVPeXRENnM2dE92SzdrRDFEdkRtTUlENzNQVzVRWkhWTjlmU0g2bGhYNTlhd0k3YjNYYWRabDZWX1dZcmk2cGU2RU9GU0FpeHVYUS04d212eEZTYXIyVnpoUDNqT204M2VrVDM2YlhzWUQ5dW5CY25HMmpYc1pUNW44Wlp0MC1GXzRYNWY5YkFqc25oTHJyUWE?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcHFRZVZCTmFYcXdsZHljbUdkekhRYS1hR0llRk9fc05XRjFPNnJxN3lnU3N5MGM5RFRGNG4zRFJXZUM1RmlJc2xFLU9xT2VtVVVtSF9IMHlmWE1nM3hOMGZMUXlNdmxpRm1YUWpYNE1KbTVGa0tJYzRIenVzNWFwMjRWZTV4ckVyTFlXaThqSUIzS1VXSTFEMm9pV1E4RWJrTG4tRWpkdUw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRjhBdDY1djkydFZybXZheUpVYWtUckt5Z3ZtM0F3SV8zNGxLV1ZuNE8zMG5EZXlhenVnQU9IVGNCRFlRcG1XM1E0Ym5wcUNfSHJ5VnNlb1hmQ0RrS1FkcjRBNEx0WnNpSHNaNnBKdWx3bkpfLVUyclplMHUtaFEzZEJmQWdLYXVSaHdj?oc=5
- https://news.google.com/rss/articles/CBMiekFVX3lxTE5OUm0wcWtHbmxRNTl0QVRlSWY3VXB0Qmx5emRJbm1qanlfMU42Z1NhZFBwSUc2ZThrUlNBSFRjbGkzNE9DNV9UX2pEcnJoVXFXb3NuTlJHMDBTRFEwV3hydDl6NllXbFd0ZFp4OGhuVXVLMXlqVmRESThB?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQQ0RCdC0xc0RxaGpFdHNSQzMzX01lY29aZkJ0LUZxaGlxYlpLcElPT21CLWJnLVpncUMzaTZYNkUzdFJRcTNLSy13Y0NoZjJNckNEcnJoWHZqRkZaODhldlM5cDkyS3YxZm9JWi1uenZhc1hxM3BKVGMwQ2tka19WR0Y2ZXpfTjRIOFcwUlpFNG9XU21Lb3RrLWtB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQOUhILUZDeDlTazV6Wm42MjhyWGlmVGZkUWFObF9OcTA1b0haWlU2cE1uc0Nqd0VfcWJDQzFpTXBmOWxyd20wdzBtVHdOdVNhbEJqQlBSY296VG1pWVlzdjJKVy1oaHhLSktyYThvRkFVcHptdnBGeDhBbDctZXFHWks4akxoclppeWtkejZNWi16RThVamZKcUJMYTQyQ3AtSDN4bA?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxORFI0dUlhZkZ1SjV2UERiXzVlcUNPM1lLUmhNUGpDbmxCVnlOd3djMmxYWlNTdmNfbGlDcXhzYUhsbWw5SWR0cnRBd2JpOWo3WC1Nb1EzelJaQjM5c05SVW1FNzF6UDBiTXFfYk54dU44amliYW1hd0dORnhFR011bWVtX2tUdnpPSXA0M0VxT25DOVhkUVdXQw?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOU3g4VXpQdkV1YVI5OTN2dkhFWEh5Y0RFQnlUY2RyUjVpdHJfTmhfSHFBMFpfeUxXeHU2dXo1TTh3Qks2UHJna3g3RG1lSHJGOHlrSkpuNF9aeVdQc3l6VTJycnZiN3lLSVY2U0ZzWjFJdW82VEFlVjV2bzZQX2lpc1JpcVp2d0ZiMlJGQUVCMmU3VUJBNWpzeTJvWE12dw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNYmFCY3RiUzItc29UTUk0Q2ptRWJIbTc2NDNzTGxnVzdydTZhZjN2UFIxcUFSNDNzY3RnTE10bDI4WHBjNG50NTNhZTR2Y0JPLTJBdHU5NUNTdXdiVmR1bXNNZ1RwM1JIeUFCNUZrMkFGSlFQd0dwamV6N2dWQ3VkcUdZcWR1N1B1T1VzWFBVbjJrUFQzenlxdTlKRVdOTGpVQ3RoSUhGVWk5NWduNjRBcEwzZ0xQLXVVTXV3bQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPd1lXZXdnVHkwT2NWWEU2NHRxSU50dGI3bVlHdVd4VEh3NGQzOHdNRWRmcExVUEZibEwwcEg1NmF3Rk0wSG9ka3lIQWEzVnpFVXl1WFpvaVg2TUxpYTBBakVSRlRnX1FqaWc4SEoyTERILWRHMnYyeXMwRnpvVWRFalE0c1NnUlRvelBteVRzN3BjQVVmWnJUbm41SQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNMXBUX1VsZjdaaF9HN01hdlh0NVduN0lpRE1xX08yMUxiWFdpTTJ6c3hIb20wbUowNGNlUkRMdWJVcWs2TTJDWFlTbEVoS2tHTjlzbkhIUG9mbVVubG9wWjNQMFJXLXgzVGk3STNQR0l1VWIzRXZYcUItTjV3anlJXzVHX0VkM1phRWMtMGdmTUExTWM?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPalR2YTFHNm1RR0hNRGFUTGRTa3B6MFpmbWZpTU56SDFnbWZKNm1OdjZ1TGN3UWxjTk05YTJYdkJRN0dhNFNxYnZXSFpFNHRuNEpyMURpcFotUU54ZXNCQmRJc1R4VTBHTVpxX1RxazU2dlI1aklmMWVlZUNQS2pKY1F0Vy1FOExVakRiUTJaVkp5RHZIVkRvUmVTMlVWNTdJ?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPNnk5bEh6RkswdC1rSXFXT1A3dVRtNGg3VGtmbHpKbDM0eDN5VUFPc1hzclI3RVk2LUEzeGVsVHNoOU9Lc0dSTHhzVHNrMDQ1OXF6MXpNQjI5aGNuUWpGa0hmSUh5SVFJUWZIYWRXWXlTMUFVcW9LRUxQY01ORDhGUFpQOVYtQ0FfSW9SdXhSWm04S0E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
