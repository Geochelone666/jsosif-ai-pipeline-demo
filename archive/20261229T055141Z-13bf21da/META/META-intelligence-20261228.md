# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:52:14.149167+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 5, 'ai': 9, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 30.43%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 729.1100 |
| Return 1D (%) | -1.0558 |
| Return 1W (%) | 0.9163 |
| Return 1M (%) | 16.0117 |
| Return YTD (%) | 10.8252 |
| Return 1Y (%) | 10.2905 |
| Annualized volatility (%) | 43.6910 |
| Beta vs SPY | 1.3305 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.4582 |
| Downside deviation (rf=0, %) | 28.7013 |
| Sortino (rf=0) | 0.6975 |
| Historical VaR 95% (1D, %) | 3.9718 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4836 |
| Tracking error vs SPY (%) | 38.5997 |
| P/E (trailing) | 24.88 |
| P/B | 6.84 |
| EV/EBITDA | 16.32 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 20.50 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.90 |
| MA50 | 648.3597 |
| Close vs MA50 (%) | 12.4545 |
| MA200 | 629.1683 |
| Close vs MA200 (%) | 15.8847 |
| RSI (14, Wilder) | 65.7442 |
| MACD (12,26) | 25.8666 |
| MACD signal (9) | 18.3060 |
| MACD histogram | 7.5606 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 729.1100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.0558 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.9163 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 16.0117 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 10.8252 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 10.2905 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.6910 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.7013 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.6975 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9718 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4836 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5997 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3305 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.4582 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.5048 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9040 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.8758 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 65.7442 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.5606 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 12.4545 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 15.8847 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Has Gained About 30% Since Nov. 20. Here's the 1 Number That Could Change My Mind About It.
- Summary: Meta Stock Has Gained About 30% Since Nov. 20. Here's the 1 Number That Could Change My Mind About It.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdjdaMWVGeU5sMnY4NE5WRGlXX2dwNTVyUVZxak82d1B2VnFha0RzT3pIcjVCMUxjdDUyOTExNXBlbkNNdnVoRTJZbFlKQjlMVkhWVXZtQ3ZJdGRwMGVsdHBEenlTUjRPYnJSNi1jTDhLOEZiTHR5SzRlbEhqd3Ita2RkYVBRT2gxQmI5ZXpEV2hib0xTUXJ5SFVzTUVNWU4zdHpSZGhsMU5NcmNpdW5vN2xjUXE0cl95VkFiVk9PYkpRMkFSanpxUUdpT1VKMXgz?oc=5>

### Meta Stock Continues to Climb Despite Dutch Smart Glasses Ruling
- Summary: Meta Stock Continues to Climb Despite Dutch Smart Glasses Ruling
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZWJJTEUya3VCSnl1SE9XMVEtaHZIUGZqcHBNUkdjRjRPMVhKem5WdGo4RzdqNzRPU1FsbUdkQVA0SzJ4d29GM0g3dGFpT3hjeVhDZDV4NmZxLURKVzc0U09EZTdRa3Y4NUhFWk5GczBUeFFMd0ZCU3k1Z2U4RDhpTTZ4aHduOGtteXFPYmd5ZVhNNFllZVU4aVZSWmtNekFVdnBkeVF2dGQyUF9jZFZ5d0ZRM19PU3lSSGtMYjFNTC1PeGM?oc=5>

### Meta Stock Has Jumped 11% in 7 Trading Days as Regulators Target Its Big AI Bet. Should You Buy Now or Wait?
- Summary: Meta Stock Has Jumped 11% in 7 Trading Days as Regulators Target Its Big AI Bet. Should You Buy Now or Wait?
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxPYjdIVWQyN1JtenA3V3JkQWd6ekpsVlNPYTA3ek5YUjl4Q1UyWnB6YjQ1bHJsc1h0MVlId1RtOVQ5M2hhdHdRZlZyNFN5LVpKS0tRdFpZalN3eEFEdmczOEt2djloLWhFZmppNmt2LUF6SjhlejFyVjJTWjZMVHY2V1h4QVF3Z2VzbEVLcmNCcVFLajlWZFpscDFUTWtUd1J3SlZkRHJaUFNnVGRnUlhPMVplS1FBRHdQeDdR?oc=5>

### Meta Stock Is Having Its Best December Since 2013
- Summary: Meta shares hit a high, outperforming since 2013, indicating strong market performance.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxON3o5ejVPeXRENnM2dE92SzdrRDFEdkRtTUlENzNQVzVRWkhWTjlmU0g2bGhYNTlhd0k3YjNYYWRabDZWX1dZcmk2cGU2RU9GU0FpeHVYUS04d212eEZTYXIyVnpoUDNqT204M2VrVDM2YlhzWUQ5dW5CY25HMmpYc1pUNW44Wlp0MC1GXzRYNWY5YkFqc25oTHJyUWE?oc=5>

### Meta Platforms Is Up by 23% in 1 Month. Is It Still a Buy?
- Summary: Meta shares surged 23% in a month, prompting investors to reassess its valuation.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxOcGxFQkJSU0dFclVuMjBzWFhtMDZjdjBBVnFIdFpHeDdWYWVlazRveERZdnFmV0w5cnFVcDh6aW5HY3VOemtMX0t4TjV5eWZUbFN1a1IyOFhmbm5teGp5N0NQSXI2UEdkdmNzTlFFc1N4WWtHNXRlbmlEVi1zNk9vUWFpbVFjM0x2bEpxWDRwaU1ZN0V6UjFvakdiN2FMR09mekE?oc=5>

### Meta Is Up 13.3% in 2026 on Muse Hype. Evercore Sees $45 Billion a Year From It by 2030
- Summary: Meta’s Muse AI hype drives a 13.3% rise, with Evercore projecting $45B annual revenue by 2030.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNajNidDB1LVRVNk1hRkNkVkYySVB4b0tnZVBwZzJrdGhOcTFwbzJCbWN2dXNsTGFhYWl3a0tEZENMdndQc1NOVG8ycG1vVm5GNUhKbWRjYmtlMXFfQTNiYnBIdUczWk1fREk3Rkg0eGdQMnRMSmFKaWlTM00zVUVsR0RWYnFUNjBoY2YxMw?oc=5>

### Investor Sentiment Lifted Meta Platforms (META) Shares Following Rapid Adoption of Muse AI Agent
- Summary: Rapid Muse AI adoption boosts investor sentiment, lifting Meta shares.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcHFRZVZCTmFYcXdsZHljbUdkekhRYS1hR0llRk9fc05XRjFPNnJxN3lnU3N5MGM5RFRGNG4zRFJXZUM1RmlJc2xFLU9xT2VtVVVtSF9IMHlmWE1nM3hOMGZMUXlNdmxpRm1YUWpYNE1KbTVGa0tJYzRIenVzNWFwMjRWZTV4ckVyTFlXaThqSUIzS1VXSTFEMm9pV1E4RWJrTG4tRWpkdUw?oc=5>

## HEADWINDS

### Meta Smart Glasses Sales Banned In Netherlands Over Privacy Concerns
- Summary: Netherlands bans Meta smart glasses sales due to privacy concerns, harming product rollout.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRjhBdDY1djkydFZybXZheUpVYWtUckt5Z3ZtM0F3SV8zNGxLV1ZuNE8zMG5EZXlhenVnQU9IVGNCRFlRcG1XM1E0Ym5wcUNfSHJ5VnNlb1hmQ0RrS1FkcjRBNEx0WnNpSHNaNnBKdWx3bkpfLVUyclplMHUtaFEzZEJmQWdLYXVSaHdj?oc=5>

### What Does Meta Platforms (META) Dutch Smart Glasses Ban Mean For AI?
- Summary: Dutch ban on smart glasses limits Meta’s AI hardware plans.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxOcjd5WFN1dkNpMm96NUpGWllKZjUtaERSWFYzdUNHMDZpYjF2aTJvdHNqb2dNLUVlYlNiSkQ2TkhJV09Td2JMaEpId2t4VGI1cGcwMzUtc0VBQlc4NVdHWUNwRndnaU1UdFEtSFRGTlZCZHAxUzljWXh3RE5HaVd3YmV1WjBYWG14dEU5LUtwbGE4c0FTTEN6Zi1n?oc=5>

### Why Is Meta Stock Falling Today? Tech Weakness Weighs On Shares
- Summary: Meta shares fell due to broader tech weakness.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQQ2lNSnNvdHNocGY3ZXRLWFRPRVFzRmtLakZiVS1zZWlzeU1aZTE1RWdCRjQ5TlBoM1praURQVGdsbXhheG9fOVgwZmx3Zkl0Q0ZPV1paNl9qS3R6ZGRvcW5FekJFam05LVMweFVkYkxiMnAtY3d4YlhfN0J5eUJZUjVWZHZQR0laTXVtVmNqdnpTaFRoUjRKRkJQbVpvbnpmS1J0QWhaTEJESGp5NVc2bUhTbl9kT2xLaGFQeWQyNTU?oc=5>

## CATALYSTS

### Meta Platforms (META) Shares Soared Following Launch of Consumer AI Agent Muse
- Summary: Meta Platforms (META) Shares Soared Following Launch of Consumer AI Agent Muse
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQQ0RCdC0xc0RxaGpFdHNSQzMzX01lY29aZkJ0LUZxaGlxYlpLcElPT21CLWJnLVpncUMzaTZYNkUzdFJRcTNLSy13Y0NoZjJNckNEcnJoWHZqRkZaODhldlM5cDkyS3YxZm9JWi1uenZhc1hxM3BKVGMwQ2tka19WR0Y2ZXpfTjRIOFcwUlpFNG9XU21Lb3RrLWtB?oc=5>

### Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Summary: Meta Stock Rides Winning Streak. Why Analyst Says Rising Muse Costs Could Be Good Thing.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5>

### Meta Platforms (META) Is Drawing Fresh Attention So What Is Behind It?
- Summary: Investors focus on Meta’s recent developments, seeking insight into future performance.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5>

## RISKS

### Will Smart Glasses Ban Change Meta Stock Narrative
- Summary: Regulatory ban on smart glasses could negatively affect Meta's hardware prospects.
- Date: 2026-12-27 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQXzFFZVBCV3k5Y2Z4M0NFQjctZnFuSGM5NVVZaVNXVGRYZjFiS09WTFphLS1oZTUxQ2dvUllmYkhsYmJIdjRlYkZVZ0F4UHdXWTA4dElVamR0aTdxYUZ1N3VlUjhQXzNsQlZwblBHbm05ejExMURUaHM0a1hWN2c3VzZaOXFkajVyZ2ZDVFBuQkoxbFY1YmxXRUlB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **24.88** | **6.84** | **16.32** | **26.10** | **1,863,780,925,440.00 USD** | **10.29** |
| GOOGL | 15.17 | 5.41 | 18.71 | 24.70 | 3,567,226,978,304.00 USD | -7.20 |
| SNAP | N/A | 4.36 | 58.76 | 14.30 | 9,772,424,192.00 USD | -27.99 |
| PINS | 85.46 | 3.78 | 38.80 | 11.90 | 11,762,646,016.00 USD | -21.54 |

Peers fetched as_of: 2026-12-28; META reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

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
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdjdaMWVGeU5sMnY4NE5WRGlXX2dwNTVyUVZxak82d1B2VnFha0RzT3pIcjVCMUxjdDUyOTExNXBlbkNNdnVoRTJZbFlKQjlMVkhWVXZtQ3ZJdGRwMGVsdHBEenlTUjRPYnJSNi1jTDhLOEZiTHR5SzRlbEhqd3Ita2RkYVBRT2gxQmI5ZXpEV2hib0xTUXJ5SFVzTUVNWU4zdHpSZGhsMU5NcmNpdW5vN2xjUXE0cl95VkFiVk9PYkpRMkFSanpxUUdpT1VKMXgz?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxNNEtxcmQ3bmhPSThJWGlXeldvWUsxek43dkNmUmdvRkZ0SFhfckh2UTBtclhyaEx3WE5URy1hYnNONUNHY0RBWUlLTWdJVkw4eDljNGEwRXdPakNWVklIOWdJdlVyWUVscmNpVlE2VDFhQWVvQkF3NHlIWThQWDVUNlZWaUlva0RqSExyOHg4RXNNWk9icHc?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNZWJJTEUya3VCSnl1SE9XMVEtaHZIUGZqcHBNUkdjRjRPMVhKem5WdGo4RzdqNzRPU1FsbUdkQVA0SzJ4d29GM0g3dGFpT3hjeVhDZDV4NmZxLURKVzc0U09EZTdRa3Y4NUhFWk5GczBUeFFMd0ZCU3k1Z2U4RDhpTTZ4aHduOGtteXFPYmd5ZVhNNFllZVU4aVZSWmtNekFVdnBkeVF2dGQyUF9jZFZ5d0ZRM19PU3lSSGtMYjFNTC1PeGM?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxPYjdIVWQyN1JtenA3V3JkQWd6ekpsVlNPYTA3ek5YUjl4Q1UyWnB6YjQ1bHJsc1h0MVlId1RtOVQ5M2hhdHdRZlZyNFN5LVpKS0tRdFpZalN3eEFEdmczOEt2djloLWhFZmppNmt2LUF6SjhlejFyVjJTWjZMVHY2V1h4QVF3Z2VzbEVLcmNCcVFLajlWZFpscDFUTWtUd1J3SlZkRHJaUFNnVGRnUlhPMVplS1FBRHdQeDdR?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxON3o5ejVPeXRENnM2dE92SzdrRDFEdkRtTUlENzNQVzVRWkhWTjlmU0g2bGhYNTlhd0k3YjNYYWRabDZWX1dZcmk2cGU2RU9GU0FpeHVYUS04d212eEZTYXIyVnpoUDNqT204M2VrVDM2YlhzWUQ5dW5CY25HMmpYc1pUNW44Wlp0MC1GXzRYNWY5YkFqc25oTHJyUWE?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxOcGxFQkJSU0dFclVuMjBzWFhtMDZjdjBBVnFIdFpHeDdWYWVlazRveERZdnFmV0w5cnFVcDh6aW5HY3VOemtMX0t4TjV5eWZUbFN1a1IyOFhmbm5teGp5N0NQSXI2UEdkdmNzTlFFc1N4WWtHNXRlbmlEVi1zNk9vUWFpbVFjM0x2bEpxWDRwaU1ZN0V6UjFvakdiN2FMR09mekE?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxOWWYxUWI5ZEx5SC1tM3BCNS1hYkRmOWxSNjdvN1dxbi15WGJRZlRRWk5RT1NZckdsRHNWOW1GTlh2NGlWaEY0cnZqZHpwOGVYZ1hXVGlpU1BWdWd1UFpJMGlrT1kyWlY3aTlVSmJCQWtBZzh0d1VTdkJDcXJSMmtKSmQyNzlzRHh6b3JBaXBmOGltVTdY?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNajNidDB1LVRVNk1hRkNkVkYySVB4b0tnZVBwZzJrdGhOcTFwbzJCbWN2dXNsTGFhYWl3a0tEZENMdndQc1NOVG8ycG1vVm5GNUhKbWRjYmtlMXFfQTNiYnBIdUczWk1fREk3Rkg0eGdQMnRMSmFKaWlTM00zVUVsR0RWYnFUNjBoY2YxMw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcHFRZVZCTmFYcXdsZHljbUdkekhRYS1hR0llRk9fc05XRjFPNnJxN3lnU3N5MGM5RFRGNG4zRFJXZUM1RmlJc2xFLU9xT2VtVVVtSF9IMHlmWE1nM3hOMGZMUXlNdmxpRm1YUWpYNE1KbTVGa0tJYzRIenVzNWFwMjRWZTV4ckVyTFlXaThqSUIzS1VXSTFEMm9pV1E4RWJrTG4tRWpkdUw?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPRjhBdDY1djkydFZybXZheUpVYWtUckt5Z3ZtM0F3SV8zNGxLV1ZuNE8zMG5EZXlhenVnQU9IVGNCRFlRcG1XM1E0Ym5wcUNfSHJ5VnNlb1hmQ0RrS1FkcjRBNEx0WnNpSHNaNnBKdWx3bkpfLVUyclplMHUtaFEzZEJmQWdLYXVSaHdj?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxOcjd5WFN1dkNpMm96NUpGWllKZjUtaERSWFYzdUNHMDZpYjF2aTJvdHNqb2dNLUVlYlNiSkQ2TkhJV09Td2JMaEpId2t4VGI1cGcwMzUtc0VBQlc4NVdHWUNwRndnaU1UdFEtSFRGTlZCZHAxUzljWXh3RE5HaVd3YmV1WjBYWG14dEU5LUtwbGE4c0FTTEN6Zi1n?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQQ2lNSnNvdHNocGY3ZXRLWFRPRVFzRmtLakZiVS1zZWlzeU1aZTE1RWdCRjQ5TlBoM1praURQVGdsbXhheG9fOVgwZmx3Zkl0Q0ZPV1paNl9qS3R6ZGRvcW5FekJFam05LVMweFVkYkxiMnAtY3d4YlhfN0J5eUJZUjVWZHZQR0laTXVtVmNqdnpTaFRoUjRKRkJQbVpvbnpmS1J0QWhaTEJESGp5NVc2bUhTbl9kT2xLaGFQeWQyNTU?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQQ0RCdC0xc0RxaGpFdHNSQzMzX01lY29aZkJ0LUZxaGlxYlpLcElPT21CLWJnLVpncUMzaTZYNkUzdFJRcTNLSy13Y0NoZjJNckNEcnJoWHZqRkZaODhldlM5cDkyS3YxZm9JWi1uenZhc1hxM3BKVGMwQ2tka19WR0Y2ZXpfTjRIOFcwUlpFNG9XU21Lb3RrLWtB?oc=5
- https://news.google.com/rss/articles/CBMiggFBVV95cUxOZ1QzbXA2bURsb1BmV0tKbkYtWUhuV0ZSRWZWZkR1NTJWS0JKblJWZndtY0U5dVlSLXZ0eDFUSVZfZ01sNFA0cVR6a0otWldwaXZBU0hJdFFDU0Q3S3FsdUxhQ2ZlblpjalhDb2lFZ0RKbEZSS1pRSE5GMk1EQXQ1M0pR?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQXzFFZVBCV3k5Y2Z4M0NFQjctZnFuSGM5NVVZaVNXVGRYZjFiS09WTFphLS1oZTUxQ2dvUllmYkhsYmJIdjRlYkZVZ0F4UHdXWTA4dElVamR0aTdxYUZ1N3VlUjhQXzNsQlZwblBHbm05ejExMURUaHM0a1hWN2c3VzZaOXFkajVyZ2ZDVFBuQkoxbFY1YmxXRUlB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
