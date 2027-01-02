# META Intelligence Report

- ticker: **META**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:58:34.966065+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 4, 'ai': 12, 'unknown': 0, 'irrelevant': 9})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **14** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 14 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 32.0%; oldest publication 2026-12-27

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 703.1300 |
| Return 1D (%) | -0.2921 |
| Return 1W (%) | -4.5814 |
| Return 1M (%) | 11.0814 |
| Return YTD (%) | 6.8762 |
| Return 1Y (%) | 6.8762 |
| Annualized volatility (%) | 43.6618 |
| Beta vs SPY | 1.3338 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.3689 |
| Downside deviation (rf=0, %) | 28.7439 |
| Sortino (rf=0) | 0.5603 |
| Historical VaR 95% (1D, %) | 3.9703 |
| Historical ES 95% (1D, %) | 5.8106 |
| Correlation vs SPY | 0.4853 |
| Tracking error vs SPY (%) | 38.5416 |
| P/E (trailing) | 23.99 |
| P/B | 6.60 |
| EV/EBITDA | 15.75 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 19.77 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.94 |
| MA50 | 648.8194 |
| Close vs MA50 (%) | 8.3707 |
| MA200 | 630.5268 |
| Close vs MA200 (%) | 11.5147 |
| RSI (14, Wilder) | 56.3356 |
| MACD (12,26) | 21.3862 |
| MACD signal (9) | 20.6426 |
| MACD histogram | 0.7436 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 703.1300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2921 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -4.5814 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 11.0814 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 6.8762 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 6.8762 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.6618 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.7439 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5603 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.9703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8106 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4853 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.5416 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3338 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3689 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.7745 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9374 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.9894 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 56.3356 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.7436 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 8.3707 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 11.5147 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Has Gained About 30% Since Nov. 20. Here's the 1 Number That Could Change My Mind About It.
- Summary: Meta Stock Has Gained About 30% Since Nov. 20. Here's the 1 Number That Could Change My Mind About It.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxQdjdaMWVGeU5sMnY4NE5WRGlXX2dwNTVyUVZxak82d1B2VnFha0RzT3pIcjVCMUxjdDUyOTExNXBlbkNNdnVoRTJZbFlKQjlMVkhWVXZtQ3ZJdGRwMGVsdHBEenlTUjRPYnJSNi1jTDhLOEZiTHR5SzRlbEhqd3Ita2RkYVBRT2gxQmI5ZXpEV2hib0xTUXJ5SFVzTUVNWU4zdHpSZGhsMU5NcmNpdW5vN2xjUXE0cl95VkFiVk9PYkpRMkFSanpxUUdpT1VKMXgz?oc=5>

### Beyond AI Capex: RGA Points to Meta Platforms’ (META) Muse as Application Value Emerges
- Summary: RGA highlights Meta’s Muse AI platform as a growing application value driver, suggesting future monetization potential.
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxOVlVyaF9aZFhvSGdnMnhzQjh2V3h2OXdCN3dBT041R3BGLTFzTm5aZkpXd0hIOEZENkFtMnhyOWtMZ3dLaWpWSFktbHBtSWNIQTZWenVMa1NSbVUtZmEzdWEyb3k5dFdUaUxqb2JXdUdteU5YN0hzYlozb1BrQ0ZRTURyVENkQmdnVlgtWk1oX3BobTBoa3c?oc=5>

### Meta Is Up 13.3% in 2026 on Muse Hype. Evercore Sees $45 Billion a Year From It by 2030
- Summary: Meta’s Muse AI hype drives a 13.3% rise, with Evercore projecting $45B annual revenue by 2030.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNajNidDB1LVRVNk1hRkNkVkYySVB4b0tnZVBwZzJrdGhOcTFwbzJCbWN2dXNsTGFhYWl3a0tEZENMdndQc1NOVG8ycG1vVm5GNUhKbWRjYmtlMXFfQTNiYnBIdUczWk1fREk3Rkg0eGdQMnRMSmFKaWlTM00zVUVsR0RWYnFUNjBoY2YxMw?oc=5>

## HEADWINDS

### Meta, IBD Stock Of The Day, Slips After AI Chief Disparages Humans
- Summary: Meta, IBD Stock Of The Day, Slips After AI Chief Disparages Humans
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNeENaa3Yxb3VtZ3h0WDZZLXpCdmthMlJqQ0lnQVZreHJVemhJTEdWMnNzRXRscThHVEw0Nkcza3hXeEpIU0tiREM1U2F3T2J4M0lOVWtPWlNjSWU5MVgwajdrMjUtVFhGTHNUa2VXMWtVVmZ1cEdfSGpHeE9NblhzakxsMnp5UmhrUnRobXhJNXVEcVRpRE93a1VR?oc=5>

### Meta Stock Slips for 3rd Straight Day: What's Going On?
- Summary: Meta Stock Slips for 3rd Straight Day: What's Going On?
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxORHZrNUY1X3FIZ1hyampYTXVhVG45eDhwTnYzM21uRThPd191M2pNeElEVm1iR2FZMHJPY3NmSzJLN0RjbHlzZ042Y3d2bi1scmZmcGVpY24xd0hMTW5GNzRqSThTM0p0U3VxNUhNTFljR3hTMHNqM0RGbFJqcU5GT2tXLUcyNG8tVS1MUjRSUDJoYzhiU21QMUwwX2hLQ2c5RlgtRmQ0U2tXb0lDeGlrUnFPVQ?oc=5>

### Meta Stock Faces a $45.8 Billion Legal Tally, 2.3 Times Its Reserve
- Summary: Meta faces a massive legal liability that exceeds its reserves, raising concerns about future financial stability.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxORm1tTFJFNlFLSTZUc2tNWFZLTEFZd0tNZE9TVmZlLUFNMUVOeGpWZERHbEJnaE5BUjNuOWZ0YnNkMzBocFowMDhWV0RQeXJ3SFlVUHlYZ19XSEhNZ3JaTjlTcDh1aFdXczlueUVMYTVyYWJwbmtDNmp1Vml4LWVEVEZFSk16dDkyS1FmRldUY1VjWjJqSDljVTdBNUZNSVpxa3JPcjJ1Y0VaWjFkU1pqSjFVc0ZZQ0xEdk9aWWxtN25WNWc?oc=5>

### Meta Platforms (META) Registers a Bigger Fall Than the Market: Important Facts to Note
- Summary: Meta’s stock fell more than the market, indicating a significant downside risk for investors.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxOcWRDSWNHNlhEdF9Fb042MUlfcHM4QUVyS2xOaFc0aVpHWnYtRkQ4cjM3ai11eEVUSHVNN0tTWlZjakN0Q0F0NElmeV92M215ZTY5eTl0VFNjNmpfNVFFQlo5NFpxQ0VtTTFSOWw3eV9GTHZIOWxlNUU5b05OdnlEM0xmaHlKS2NMdzluRjFxS0VyS3FvMjVDNktQaVpCWGdjRTF3?oc=5>

### Meta: Too Much CapEx, Too Little Monetization (Downgrade) (NASDAQ:META)
- Summary: Analyst downgrade citing high capital expenditures and weak monetization prospects.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxPSWQzV2JFNXUzNFpNWU5KUUhSVzdBWE9kYTM4U3FJbDhkLUxhMkhna2lBY0lGX0pYU0dNYU5FM2dUOW9aYzBULW5mS0NNcnNhNXRqZk41UkhRTFQ3NmpRVENiRG5NXzF6aDI0SUtJdUhOM0tBd3lpeVBoQ3ZRRHk2SEszVnpjWnBrYUtoYzFYaGhhdnV2am52aU1n?oc=5>

### Why Is Meta Stock Falling Today? Tech Weakness Weighs On Shares
- Summary: Meta shares fell due to broader tech weakness.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxQQ2lNSnNvdHNocGY3ZXRLWFRPRVFzRmtLakZiVS1zZWlzeU1aZTE1RWdCRjQ5TlBoM1praURQVGdsbXhheG9fOVgwZmx3Zkl0Q0ZPV1paNl9qS3R6ZGRvcW5FekJFam05LVMweFVkYkxiMnAtY3d4YlhfN0J5eUJZUjVWZHZQR0laTXVtVmNqdnpTaFRoUjRKRkJQbVpvbnpmS1J0QWhaTEJESGp5NVc2bUhTbl9kT2xLaGFQeWQyNTU?oc=5>

### Meta Platforms (META) Dropped, So What Is Behind The Latest Attention?
- Summary: Meta’s stock fell, raising concerns about recent performance and market sentiment.
- Date: 2026-12-31 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxPWVJlVV95UFIxNmthb3VPVWFtejNCSVNCU2l1SEJBdm9xNHl4ek5HYTRKVkhMamtJR0hiNGtmQjU2b3dhNDhjano3anFaX3FiMEIxQU9Hdm1fb1RwQl9ZMy1ib050UHpoX0RRTjdUeDBSb25abUVqR2RtU3o2OUFPVEl1dGRsNEZXeE84V09SVjU5T3FFQklPVWoxc1kxaWsyaVg1UTR0VUdQY1ZvT042dWk1ZERTRm9lUWJuUzM0WEk4dks2aWM5YUp30gHPAUFVX3lxTE1QemFmTXFScHBXWVFURXIzRUxNbUhWVU1LOE0za3V2MjZSUGpTOTBJbDR5WWg2dUVBSHF2SWVUZ0MzRHVxYnQwZ1Fwc2YyUVJZaDBzZ1dmVW1BM2JzcktFVXhzTS1EVko4QlRTMjloZkt6UDlDbTY3a2htNnphdkFhanoybngzNUxNc3pYYmItaHFrTVpNZDVvcUZIWUlZLUpPRVh4emdWa1h0REJTdVExNjNfeUI2N2Y1dFBlOWlmbmhVeU1uejNERjdyRVFGaw?oc=5>

## CATALYSTS

### Meta (META) Stock Looks Like A Bargain On Earnings
- Summary: Meta (META) Stock Looks Like A Bargain On Earnings
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNcXNiYTRaVE9LaXpzbUhiT2dKREJnc0MxMEN2ekZ4WXBSbHNMRjNEZ0V2UExKdjl6b0NBV0FVRnBVeUNLNjlMWFdXS25aaWN0TnJIRnNqcGxYaFdwZ2VqNzFabDBuNFN5ejVvbVZZU09PdVlQcFhnUkxNVGlXZVRxMi1CQVpQaVJNdFdROUJ5YlBJNVdhNFlOVmt3?oc=5>

### Meta Stock Price Forecast — META ($703.13) $745 Upside Target on 26% Revenue Growth and 2-for-1 Class C Split
- Summary: Forecast cites 2-for-1 Class C split and revenue growth, suggesting potential upside.
- Date: 2027-01-01 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPSEhIOUhpMlNSNnJGR2RMZWRSQThTTHlGR1JibzJvanJPVVZsLUtJUmtWaGl3dkEyMTZOUU5leTRsdUhSYVZsTVlsQW1xOXNOeVJ4YXc5MGR5SGQwZW0tX3ZuaGVUeGVLSVpoaWdLVWV1VHNJUzJGVUV3Y0lTYTFWLXdSUFZKUlpPQW4yQUtrTUhBS2VhdE1iNS1nSmVacUREZUxYbFdlTkJXdTBNbWxidTNqNWZ0ajdBOEw2Sk1JOFE?oc=5>

## RISKS

### Will Smart Glasses Ban Change Meta Stock Narrative
- Summary: Regulatory ban on smart glasses could negatively affect Meta's hardware prospects.
- Date: 2026-12-27 | Impact: high | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQXzFFZVBCV3k5Y2Z4M0NFQjctZnFuSGM5NVVZaVNXVGRYZjFiS09WTFphLS1oZTUxQ2dvUllmYkhsYmJIdjRlYkZVZ0F4UHdXWTA4dElVamR0aTdxYUZ1N3VlUjhQXzNsQlZwblBHbm05ejExMURUaHM0a1hWN2c3VzZaOXFkajVyZ2ZDVFBuQkoxbFY1YmxXRUlB?oc=5>

### Meta Platforms (META) Has A $36 Billion AI Chip Accounting Risk
- Summary: Meta faces a $36B accounting risk related to AI chip expenses.
- Date: 2026-12-29 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQZnFMMldpRUQxd1N6OTdnWHY2OEFEMVlwbndlZWpzeDZPV1BOWmJRejE2VzdHNVIyLWs3dDNFR1lsY1BEbXhjeVNqeWQzT3B6VzE4NWlrUG5qRFFfN010STJBY29LTGJ6MHA5OXlrOWdGV1Z6V3gtd2xtOWFtVDBaZlNFZGxjVzZVS25UU2VVSFMyVEpLRmo3RU9R?oc=5>

### Meta's Alexandr Wang apologizes after leaked remarks say AI will surpass humans at business
- Summary: Apology over remarks may raise reputational concerns.
- Date: 2026-12-30 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxNTHBoRFZ3TU9vNzhpTml1OHhaRUY0YjVYSHkxSFlvd25iMHhoc3liZTRQdml6Q01WcTBDTVptWUZPWEFESWJVTlNGeVVPakZWQ3MxUDYwMlpJY2FQbVRjVnRzMjdLdVF6dG5waXRoLVRsNU5NcFBZazJMRkVhTjM1WDI1ek5iQTdQSmVtSHFteS1wb2x2V28zTlh1WjQ0TzFaYy1aRFl2NXlLOVpucUd3UmdWMHN6TkZqbWZJU2ZpbmNKUVhXUVN3?oc=5>

### Meta’s 2026 Legal Bill Could Reach $45.8 Billion
- Summary: Meta faces a potential $45.8B legal bill in 2026, indicating significant future liability.
- Date: 2026-12-29 | Impact: high | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQa19CU3hGbDBSQ2d1Ql91QkVUa2tVVlE4NDJENVJFdmhxZEJtUGlBRWJBQVNsM2o4eHQ2NEhHcFBOaE9USDBWamNnLXFQX1pVWUdMRG5NeVd3NnhKN3Q2dU5GMlVFUzdKcE93eGozYmpLOWhyX0lmUW1FeGpzVUNxTVlzTHhNVVFsZDNCclZ5bHRxMlNW?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **23.99** | **6.60** | **15.75** | **26.10** | **1,797,369,888,768.00 USD** | **6.88** |
| GOOGL | 14.69 | 5.24 | 18.12 | 24.70 | 3,457,687,486,464.00 USD | -9.90 |
| SNAP | N/A | 4.36 | 58.76 | 14.30 | 9,772,424,192.00 USD | -29.86 |
| PINS | 81.58 | 3.61 | 37.00 | 11.90 | 11,229,283,328.00 USD | -24.37 |

Peers fetched as_of: 2027-01-01; META reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2027-01-01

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
- https://news.google.com/rss/articles/CBMilgFBVV95cUxOVlVyaF9aZFhvSGdnMnhzQjh2V3h2OXdCN3dBT041R3BGLTFzTm5aZkpXd0hIOEZENkFtMnhyOWtMZ3dLaWpWSFktbHBtSWNIQTZWenVMa1NSbVUtZmEzdWEyb3k5dFdUaUxqb2JXdUdteU5YN0hzYlozb1BrQ0ZRTURyVENkQmdnVlgtWk1oX3BobTBoa3c?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNajNidDB1LVRVNk1hRkNkVkYySVB4b0tnZVBwZzJrdGhOcTFwbzJCbWN2dXNsTGFhYWl3a0tEZENMdndQc1NOVG8ycG1vVm5GNUhKbWRjYmtlMXFfQTNiYnBIdUczWk1fREk3Rkg0eGdQMnRMSmFKaWlTM00zVUVsR0RWYnFUNjBoY2YxMw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNeENaa3Yxb3VtZ3h0WDZZLXpCdmthMlJqQ0lnQVZreHJVemhJTEdWMnNzRXRscThHVEw0Nkcza3hXeEpIU0tiREM1U2F3T2J4M0lOVWtPWlNjSWU5MVgwajdrMjUtVFhGTHNUa2VXMWtVVmZ1cEdfSGpHeE9NblhzakxsMnp5UmhrUnRobXhJNXVEcVRpRE93a1VR?oc=5
- https://news.google.com/rss/articles/CBMiswFBVV95cUxORHZrNUY1X3FIZ1hyampYTXVhVG45eDhwTnYzM21uRThPd191M2pNeElEVm1iR2FZMHJPY3NmSzJLN0RjbHlzZ042Y3d2bi1scmZmcGVpY24xd0hMTW5GNzRqSThTM0p0U3VxNUhNTFljR3hTMHNqM0RGbFJqcU5GT2tXLUcyNG8tVS1MUjRSUDJoYzhiU21QMUwwX2hLQ2c5RlgtRmQ0U2tXb0lDeGlrUnFPVQ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxORm1tTFJFNlFLSTZUc2tNWFZLTEFZd0tNZE9TVmZlLUFNMUVOeGpWZERHbEJnaE5BUjNuOWZ0YnNkMzBocFowMDhWV0RQeXJ3SFlVUHlYZ19XSEhNZ3JaTjlTcDh1aFdXczlueUVMYTVyYWJwbmtDNmp1Vml4LWVEVEZFSk16dDkyS1FmRldUY1VjWjJqSDljVTdBNUZNSVpxa3JPcjJ1Y0VaWjFkU1pqSjFVc0ZZQ0xEdk9aWWxtN25WNWc?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxOcWRDSWNHNlhEdF9Fb042MUlfcHM4QUVyS2xOaFc0aVpHWnYtRkQ4cjM3ai11eEVUSHVNN0tTWlZjakN0Q0F0NElmeV92M215ZTY5eTl0VFNjNmpfNVFFQlo5NFpxQ0VtTTFSOWw3eV9GTHZIOWxlNUU5b05OdnlEM0xmaHlKS2NMdzluRjFxS0VyS3FvMjVDNktQaVpCWGdjRTF3?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxPSWQzV2JFNXUzNFpNWU5KUUhSVzdBWE9kYTM4U3FJbDhkLUxhMkhna2lBY0lGX0pYU0dNYU5FM2dUOW9aYzBULW5mS0NNcnNhNXRqZk41UkhRTFQ3NmpRVENiRG5NXzF6aDI0SUtJdUhOM0tBd3lpeVBoQ3ZRRHk2SEszVnpjWnBrYUtoYzFYaGhhdnV2am52aU1n?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxQQ2lNSnNvdHNocGY3ZXRLWFRPRVFzRmtLakZiVS1zZWlzeU1aZTE1RWdCRjQ5TlBoM1praURQVGdsbXhheG9fOVgwZmx3Zkl0Q0ZPV1paNl9qS3R6ZGRvcW5FekJFam05LVMweFVkYkxiMnAtY3d4YlhfN0J5eUJZUjVWZHZQR0laTXVtVmNqdnpTaFRoUjRKRkJQbVpvbnpmS1J0QWhaTEJESGp5NVc2bUhTbl9kT2xLaGFQeWQyNTU?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxPWVJlVV95UFIxNmthb3VPVWFtejNCSVNCU2l1SEJBdm9xNHl4ek5HYTRKVkhMamtJR0hiNGtmQjU2b3dhNDhjano3anFaX3FiMEIxQU9Hdm1fb1RwQl9ZMy1ib050UHpoX0RRTjdUeDBSb25abUVqR2RtU3o2OUFPVEl1dGRsNEZXeE84V09SVjU5T3FFQklPVWoxc1kxaWsyaVg1UTR0VUdQY1ZvT042dWk1ZERTRm9lUWJuUzM0WEk4dks2aWM5YUp30gHPAUFVX3lxTE1QemFmTXFScHBXWVFURXIzRUxNbUhWVU1LOE0za3V2MjZSUGpTOTBJbDR5WWg2dUVBSHF2SWVUZ0MzRHVxYnQwZ1Fwc2YyUVJZaDBzZ1dmVW1BM2JzcktFVXhzTS1EVko4QlRTMjloZkt6UDlDbTY3a2htNnphdkFhanoybngzNUxNc3pYYmItaHFrTVpNZDVvcUZIWUlZLUpPRVh4emdWa1h0REJTdVExNjNfeUI2N2Y1dFBlOWlmbmhVeU1uejNERjdyRVFGaw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNcXNiYTRaVE9LaXpzbUhiT2dKREJnc0MxMEN2ekZ4WXBSbHNMRjNEZ0V2UExKdjl6b0NBV0FVRnBVeUNLNjlMWFdXS25aaWN0TnJIRnNqcGxYaFdwZ2VqNzFabDBuNFN5ejVvbVZZU09PdVlQcFhnUkxNVGlXZVRxMi1CQVpQaVJNdFdROUJ5YlBJNVdhNFlOVmt3?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPSEhIOUhpMlNSNnJGR2RMZWRSQThTTHlGR1JibzJvanJPVVZsLUtJUmtWaGl3dkEyMTZOUU5leTRsdUhSYVZsTVlsQW1xOXNOeVJ4YXc5MGR5SGQwZW0tX3ZuaGVUeGVLSVpoaWdLVWV1VHNJUzJGVUV3Y0lTYTFWLXdSUFZKUlpPQW4yQUtrTUhBS2VhdE1iNS1nSmVacUREZUxYbFdlTkJXdTBNbWxidTNqNWZ0ajdBOEw2Sk1JOFE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQXzFFZVBCV3k5Y2Z4M0NFQjctZnFuSGM5NVVZaVNXVGRYZjFiS09WTFphLS1oZTUxQ2dvUllmYkhsYmJIdjRlYkZVZ0F4UHdXWTA4dElVamR0aTdxYUZ1N3VlUjhQXzNsQlZwblBHbm05ejExMURUaHM0a1hWN2c3VzZaOXFkajVyZ2ZDVFBuQkoxbFY1YmxXRUlB?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQZnFMMldpRUQxd1N6OTdnWHY2OEFEMVlwbndlZWpzeDZPV1BOWmJRejE2VzdHNVIyLWs3dDNFR1lsY1BEbXhjeVNqeWQzT3B6VzE4NWlrUG5qRFFfN010STJBY29LTGJ6MHA5OXlrOWdGV1Z6V3gtd2xtOWFtVDBaZlNFZGxjVzZVS25UU2VVSFMyVEpLRmo3RU9R?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxNTHBoRFZ3TU9vNzhpTml1OHhaRUY0YjVYSHkxSFlvd25iMHhoc3liZTRQdml6Q01WcTBDTVptWUZPWEFESWJVTlNGeVVPakZWQ3MxUDYwMlpJY2FQbVRjVnRzMjdLdVF6dG5waXRoLVRsNU5NcFBZazJMRkVhTjM1WDI1ek5iQTdQSmVtSHFteS1wb2x2V28zTlh1WjQ0TzFaYy1aRFl2NXlLOVpucUd3UmdWMHN6TkZqbWZJU2ZpbmNKUVhXUVN3?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQa19CU3hGbDBSQ2d1Ql91QkVUa2tVVlE4NDJENVJFdmhxZEJtUGlBRWJBQVNsM2o4eHQ2NEhHcFBOaE9USDBWamNnLXFQX1pVWUdMRG5NeVd3NnhKN3Q2dU5GMlVFUzdKcE93eGozYmpLOWhyX0lmUW1FeGpzVUNxTVlzTHhNVVFsZDNCclZ5bHRxMlNW?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
