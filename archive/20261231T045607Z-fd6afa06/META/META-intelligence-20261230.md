# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:06:56.012017+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 9, 'unknown': 0, 'irrelevant': 11})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **15** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 29.17%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 705.1900 |
| Return 1D (%) | -2.3377 |
| Return 1W (%) | -3.4277 |
| Return 1M (%) | 11.4069 |
| Return YTD (%) | 7.1893 |
| Return 1Y (%) | 6.2461 |
| Annualized volatility (%) | 43.6706 |
| Beta vs SPY | 1.3364 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.3553 |
| Downside deviation (rf=0, %) | 28.7560 |
| Sortino (rf=0) | 0.5395 |
| Historical VaR 95% (1D, %) | 3.9703 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4860 |
| Tracking error vs SPY (%) | 38.5383 |
| P/E (trailing) | 24.06 |
| P/B | 6.62 |
| EV/EBITDA | 15.79 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 19.83 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.93 |
| MA50 | 648.6312 |
| Close vs MA50 (%) | 8.7197 |
| MA200 | 630.1168 |
| Close vs MA200 (%) | 11.9142 |
| RSI (14, Wilder) | 57.0420 |
| MACD (12,26) | 23.3886 |
| MACD signal (9) | 20.4567 |
| MACD histogram | 2.9319 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 705.1900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -2.3377 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.4277 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.4069 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 7.1893 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.2461 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.6706 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.7560 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5395 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4860 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5383 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3364 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3553 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.8325 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9347 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.0597 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 57.0420 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.9319 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.7197 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.9142 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Has Gained About 30% Since Nov. 20. Here's the 1 Number That Could Change My Mind About It.
- Summary: Meta Stock Has Gained About 30% Since Nov. 20. Here's the 1 Number That Could Change My Mind About It.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdjdaMWVGeU5sMnY4NE5WRGlXX2dwNTVyUVZxak82d1B2VnFha0RzT3pIcjVCMUxjdDUyOTExNXBlbkNNdnVoRTJZbFlKQjlMVkhWVXZtQ3ZJdGRwMGVsdHBEenlTUjRPYnJSNi1jTDhLOEZiTHR5SzRlbEhqd3Ita2RkYVBRT2gxQmI5ZXpEV2hib0xTUXJ5SFVzTUVNWU4zdHpSZGhsMU5NcmNpdW5vN2xjUXE0cl95VkFiVk9PYkpRMkFSanpxUUdpT1VKMXgz?oc=5>

### Meta Is Up 13.3% in 2026 on Muse Hype. Evercore Sees $45 Billion a Year From It by 2030
- Summary: Meta’s Muse AI hype drives a 13.3% rise, with Evercore projecting $45B annual revenue by 2030.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNajNidDB1LVRVNk1hRkNkVkYySVB4b0tnZVBwZzJrdGhOcTFwbzJCbWN2dXNsTGFhYWl3a0tEZENMdndQc1NOVG8ycG1vVm5GNUhKbWRjYmtlMXFfQTNiYnBIdUczWk1fREk3Rkg0eGdQMnRMSmFKaWlTM00zVUVsR0RWYnFUNjBoY2YxMw?oc=5>

### Investor Sentiment Lifted Meta Platforms (META) Shares Following Rapid Adoption of Muse AI Agent
- Summary: Rapid Muse AI adoption boosts investor sentiment, lifting Meta shares.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcHFRZVZCTmFYcXdsZHljbUdkekhRYS1hR0llRk9fc05XRjFPNnJxN3lnU3N5MGM5RFRGNG4zRFJXZUM1RmlJc2xFLU9xT2VtVVVtSF9IMHlmWE1nM3hOMGZMUXlNdmxpRm1YUWpYNE1KbTVGa0tJYzRIenVzNWFwMjRWZTV4ckVyTFlXaThqSUIzS1VXSTFEMm9pV1E4RWJrTG4tRWpkdUw?oc=5>

## HEADWINDS

### Meta, IBD Stock Of The Day, Slips After AI Chief Disparages Humans
- Summary: Meta, IBD Stock Of The Day, Slips After AI Chief Disparages Humans
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNeENaa3Yxb3VtZ3h0WDZZLXpCdmthMlJqQ0lnQVZreHJVemhJTEdWMnNzRXRscThHVEw0Nkcza3hXeEpIU0tiREM1U2F3T2J4M0lOVWtPWlNjSWU5MVgwajdrMjUtVFhGTHNUa2VXMWtVVmZ1cEdfSGpHeE9NblhzakxsMnp5UmhrUnRobXhJNXVEcVRpRE93a1VR?oc=5>

### Meta Stock Slips for 3rd Straight Day: What's Going On?
- Summary: Meta Stock Slips for 3rd Straight Day: What's Going On?
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxORHZrNUY1X3FIZ1hyampYTXVhVG45eDhwTnYzM21uRThPd191M2pNeElEVm1iR2FZMHJPY3NmSzJLN0RjbHlzZ042Y3d2bi1scmZmcGVpY24xd0hMTW5GNzRqSThTM0p0U3VxNUhNTFljR3hTMHNqM0RGbFJqcU5GT2tXLUcyNG8tVS1MUjRSUDJoYzhiU21QMUwwX2hLQ2c5RlgtRmQ0U2tXb0lDeGlrUnFPVQ?oc=5>

### Meta Platforms (META) Registers a Bigger Fall Than the Market: Important Facts to Note
- Summary: Meta’s stock fell more than the market, indicating a significant downside risk for investors.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOcWRDSWNHNlhEdF9Fb042MUlfcHM4QUVyS2xOaFc0aVpHWnYtRkQ4cjM3ai11eEVUSHVNN0tTWlZjakN0Q0F0NElmeV92M215ZTY5eTl0VFNjNmpfNVFFQlo5NFpxQ0VtTTFSOWw3eV9GTHZIOWxlNUU5b05OdnlEM0xmaHlKS2NMdzluRjFxS0VyS3FvMjVDNktQaVpCWGdjRTF3?oc=5>

### Why Is Meta Stock Falling Today? Tech Weakness Weighs On Shares
- Summary: Meta shares fell due to broader tech weakness.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQQ2lNSnNvdHNocGY3ZXRLWFRPRVFzRmtLakZiVS1zZWlzeU1aZTE1RWdCRjQ5TlBoM1praURQVGdsbXhheG9fOVgwZmx3Zkl0Q0ZPV1paNl9qS3R6ZGRvcW5FekJFam05LVMweFVkYkxiMnAtY3d4YlhfN0J5eUJZUjVWZHZQR0laTXVtVmNqdnpTaFRoUjRKRkJQbVpvbnpmS1J0QWhaTEJESGp5NVc2bUhTbl9kT2xLaGFQeWQyNTU?oc=5>

### Meta Stock Faces a $45.8 Billion Legal Tally, 2.3 Times Its Reserve
- Summary: Meta faces a massive legal liability that exceeds its reserves, raising concerns about future financial stability.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxORm1tTFJFNlFLSTZUc2tNWFZLTEFZd0tNZE9TVmZlLUFNMUVOeGpWZERHbEJnaE5BUjNuOWZ0YnNkMzBocFowMDhWV0RQeXJ3SFlVUHlYZ19XSEhNZ3JaTjlTcDh1aFdXczlueUVMYTVyYWJwbmtDNmp1Vml4LWVEVEZFSk16dDkyS1FmRldUY1VjWjJqSDljVTdBNUZNSVpxa3JPcjJ1Y0VaWjFkU1pqSjFVc0ZZQ0xEdk9aWWxtN25WNWc?oc=5>

## CATALYSTS

### Meta Platforms (META) Shares Soared Following Launch of Consumer AI Agent Muse
- Summary: Meta Platforms (META) Shares Soared Following Launch of Consumer AI Agent Muse
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQQ0RCdC0xc0RxaGpFdHNSQzMzX01lY29aZkJ0LUZxaGlxYlpLcElPT21CLWJnLVpncUMzaTZYNkUzdFJRcTNLSy13Y0NoZjJNckNEcnJoWHZqRkZaODhldlM5cDkyS3YxZm9JWi1uenZhc1hxM3BKVGMwQ2tka19WR0Y2ZXpfTjRIOFcwUlpFNG9XU21Lb3RrLWtB?oc=5>

### Meta Platforms (META) Is Drawing Fresh Attention So What Is Behind It?
- Summary: Investors focus on Meta’s recent developments, seeking insight into future performance.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5>

### BMO sets 14-month note linked to Meta stock, 3-to-1 upside capped
- Summary: BMO launches a 14‑month structured note tied to Meta stock with a capped upside of 3‑to‑1, offering investors a new way to gain exposure to Meta’s equity.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxPdmZCWlEtVmROLUFHdThPUEJGMU1iZEc4dXQ5eWdZZmZmM01VekUtV3Z6SWxSYmdrUVVWMzYxNm11RE82eUdzdEZkSDFhZTFhQ3ZYSDBnSTBhYjR3djNyOV9ydG5KaXdzZDJCRTg3QmVpMHpNanZPc3ZNYTFaYzVia0dsMWhPWk5u?oc=5>

## RISKS

### Will Smart Glasses Ban Change Meta Stock Narrative
- Summary: Regulatory ban on smart glasses could negatively affect Meta's hardware prospects.
- Date: 2026-12-27 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQXzFFZVBCV3k5Y2Z4M0NFQjctZnFuSGM5NVVZaVNXVGRYZjFiS09WTFphLS1oZTUxQ2dvUllmYkhsYmJIdjRlYkZVZ0F4UHdXWTA4dElVamR0aTdxYUZ1N3VlUjhQXzNsQlZwblBHbm05ejExMURUaHM0a1hWN2c3VzZaOXFkajVyZ2ZDVFBuQkoxbFY1YmxXRUlB?oc=5>

### Meta Platforms (META) Has A $36 Billion AI Chip Accounting Risk
- Summary: Meta faces a $36B accounting risk related to AI chip expenses.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQZnFMMldpRUQxd1N6OTdnWHY2OEFEMVlwbndlZWpzeDZPV1BOWmJRejE2VzdHNVIyLWs3dDNFR1lsY1BEbXhjeVNqeWQzT3B6VzE4NWlrUG5qRFFfN010STJBY29LTGJ6MHA5OXlrOWdGV1Z6V3gtd2xtOWFtVDBaZlNFZGxjVzZVS25UU2VVSFMyVEpLRmo3RU9R?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **24.06** | **6.62** | **15.79** | **26.10** | **1,802,635,706,368.00 USD** | **6.25** |
| GOOGL | 14.73 | 5.26 | 18.17 | 24.70 | 3,467,522,342,912.00 USD | -9.89 |
| SNAP | N/A | 4.54 | 60.95 | 14.30 | 10,186,803,200.00 USD | -26.89 |
| PINS | 82.00 | 3.63 | 37.19 | 11.90 | 11,286,634,496.00 USD | -24.39 |

Peers fetched as_of: 2026-12-30; META reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-30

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
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNajNidDB1LVRVNk1hRkNkVkYySVB4b0tnZVBwZzJrdGhOcTFwbzJCbWN2dXNsTGFhYWl3a0tEZENMdndQc1NOVG8ycG1vVm5GNUhKbWRjYmtlMXFfQTNiYnBIdUczWk1fREk3Rkg0eGdQMnRMSmFKaWlTM00zVUVsR0RWYnFUNjBoY2YxMw?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxPcHFRZVZCTmFYcXdsZHljbUdkekhRYS1hR0llRk9fc05XRjFPNnJxN3lnU3N5MGM5RFRGNG4zRFJXZUM1RmlJc2xFLU9xT2VtVVVtSF9IMHlmWE1nM3hOMGZMUXlNdmxpRm1YUWpYNE1KbTVGa0tJYzRIenVzNWFwMjRWZTV4ckVyTFlXaThqSUIzS1VXSTFEMm9pV1E4RWJrTG4tRWpkdUw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNeENaa3Yxb3VtZ3h0WDZZLXpCdmthMlJqQ0lnQVZreHJVemhJTEdWMnNzRXRscThHVEw0Nkcza3hXeEpIU0tiREM1U2F3T2J4M0lOVWtPWlNjSWU5MVgwajdrMjUtVFhGTHNUa2VXMWtVVmZ1cEdfSGpHeE9NblhzakxsMnp5UmhrUnRobXhJNXVEcVRpRE93a1VR?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxORHZrNUY1X3FIZ1hyampYTXVhVG45eDhwTnYzM21uRThPd191M2pNeElEVm1iR2FZMHJPY3NmSzJLN0RjbHlzZ042Y3d2bi1scmZmcGVpY24xd0hMTW5GNzRqSThTM0p0U3VxNUhNTFljR3hTMHNqM0RGbFJqcU5GT2tXLUcyNG8tVS1MUjRSUDJoYzhiU21QMUwwX2hLQ2c5RlgtRmQ0U2tXb0lDeGlrUnFPVQ?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOcWRDSWNHNlhEdF9Fb042MUlfcHM4QUVyS2xOaFc0aVpHWnYtRkQ4cjM3ai11eEVUSHVNN0tTWlZjakN0Q0F0NElmeV92M215ZTY5eTl0VFNjNmpfNVFFQlo5NFpxQ0VtTTFSOWw3eV9GTHZIOWxlNUU5b05OdnlEM0xmaHlKS2NMdzluRjFxS0VyS3FvMjVDNktQaVpCWGdjRTF3?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQQ2lNSnNvdHNocGY3ZXRLWFRPRVFzRmtLakZiVS1zZWlzeU1aZTE1RWdCRjQ5TlBoM1praURQVGdsbXhheG9fOVgwZmx3Zkl0Q0ZPV1paNl9qS3R6ZGRvcW5FekJFam05LVMweFVkYkxiMnAtY3d4YlhfN0J5eUJZUjVWZHZQR0laTXVtVmNqdnpTaFRoUjRKRkJQbVpvbnpmS1J0QWhaTEJESGp5NVc2bUhTbl9kT2xLaGFQeWQyNTU?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxORm1tTFJFNlFLSTZUc2tNWFZLTEFZd0tNZE9TVmZlLUFNMUVOeGpWZERHbEJnaE5BUjNuOWZ0YnNkMzBocFowMDhWV0RQeXJ3SFlVUHlYZ19XSEhNZ3JaTjlTcDh1aFdXczlueUVMYTVyYWJwbmtDNmp1Vml4LWVEVEZFSk16dDkyS1FmRldUY1VjWjJqSDljVTdBNUZNSVpxa3JPcjJ1Y0VaWjFkU1pqSjFVc0ZZQ0xEdk9aWWxtN25WNWc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQQ0RCdC0xc0RxaGpFdHNSQzMzX01lY29aZkJ0LUZxaGlxYlpLcElPT21CLWJnLVpncUMzaTZYNkUzdFJRcTNLSy13Y0NoZjJNckNEcnJoWHZqRkZaODhldlM5cDkyS3YxZm9JWi1uenZhc1hxM3BKVGMwQ2tka19WR0Y2ZXpfTjRIOFcwUlpFNG9XU21Lb3RrLWtB?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOQTVaaHZna1F4RkpDc01YeFJhMGJDY3Uxd1BFQ2lNLWFlWTVpMTkwQU4tcGJldWg1d25vRDNraWtRdHZqQ2hFZTVfLTNkc3duOHp2eUVzRGxuUGVOZ0VkS2w3M2VrNFpDUWY1SFZXSjNJcFNTajA4YUJLMHg2cHdHWWxLYXJubFVxa3NQcnlVZWVGczdTSHRFZzZzVmN3eHc?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxPdmZCWlEtVmROLUFHdThPUEJGMU1iZEc4dXQ5eWdZZmZmM01VekUtV3Z6SWxSYmdrUVVWMzYxNm11RE82eUdzdEZkSDFhZTFhQ3ZYSDBnSTBhYjR3djNyOV9ydG5KaXdzZDJCRTg3QmVpMHpNanZPc3ZNYTFaYzVia0dsMWhPWk5u?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQXzFFZVBCV3k5Y2Z4M0NFQjctZnFuSGM5NVVZaVNXVGRYZjFiS09WTFphLS1oZTUxQ2dvUllmYkhsYmJIdjRlYkZVZ0F4UHdXWTA4dElVamR0aTdxYUZ1N3VlUjhQXzNsQlZwblBHbm05ejExMURUaHM0a1hWN2c3VzZaOXFkajVyZ2ZDVFBuQkoxbFY1YmxXRUlB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQZnFMMldpRUQxd1N6OTdnWHY2OEFEMVlwbndlZWpzeDZPV1BOWmJRejE2VzdHNVIyLWs3dDNFR1lsY1BEbXhjeVNqeWQzT3B6VzE4NWlrUG5qRFFfN010STJBY29LTGJ6MHA5OXlrOWdGV1Z6V3gtd2xtOWFtVDBaZlNFZGxjVzZVS25UU2VVSFMyVEpLRmo3RU9R?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
