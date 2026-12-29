# MU Intelligence Report

- ticker: **MU**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/MU/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MU/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:53:30.740399+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 0, 'ai': 13, 'unknown': 0, 'irrelevant': 10})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **8** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/MU** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **11**; {'directional_claim_without_event_type': 6, 'low_uncalibrated_model_confidence': 4, 'negative_sentiment_in_tailwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 12 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 21.74%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 746.2600 |
| Return 1D (%) | -1.8131 |
| Return 1W (%) | -6.6991 |
| Return 1M (%) | 15.3732 |
| Return YTD (%) | 161.7124 |
| Return 1Y (%) | 162.3880 |
| Annualized volatility (%) | 89.0461 |
| Beta vs SPY | 3.2302 |
| Max drawdown (%) | -50.9958 |
| Sharpe (rf=0) | 1.4944 |
| Downside deviation (rf=0, %) | 55.5272 |
| Sortino (rf=0) | 2.3966 |
| Historical VaR 95% (1D, %) | 7.6856 |
| Historical ES 95% (1D, %) | 10.8712 |
| Correlation vs SPY | 0.5761 |
| Tracking error vs SPY (%) | 80.9435 |
| P/E (trailing) | 6.61 |
| P/B | 4.60 |
| EV/EBITDA | 4.96 |
| Revenue growth (%) | 366.30 |
| Forward P/E (estimate) | 3.63 |
| Gross margin (%) | 84.64 |
| Operating margin (%) | 79.70 |
| Return on equity (%) | 104.48 |
| Free cash flow yield (%) | 5.61 |
| MA50 | 772.3919 |
| Close vs MA50 (%) | -3.3832 |
| MA200 | 811.4369 |
| Close vs MA200 (%) | -8.0323 |
| RSI (14, Wilder) | 48.4131 |
| MACD (12,26) | 5.1743 |
| MACD signal (9) | 0.3169 |
| MACD histogram | 4.8574 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MU': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 746.2600 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.8131 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.6991 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 15.3732 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 161.7124 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 162.3880 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 89.0461 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 55.5272 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 2.3966 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 7.6856 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 10.8712 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5761 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 80.9435 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 3.2302 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -50.9958 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.4944 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 3.6272 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 84.6390 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 79.6950 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 104.4760 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.6092 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 6.6082 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.4131 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.8574 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.3832 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -8.0323 -> Clearly below the moving-average trend level.

## TAILWINDS

### Micron: My Main Bet Is On Physical AI By 2030 (NASDAQ:MU)
- Summary: Shares bullish view on Micron’s physical AI prospects by 2030.
- Date: 2026-12-27 | Impact: high | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxOWHY4N1JUT1pxQkdPcXpqLWNkZHpUdHVBQXptb05tTVhnUENXQUtxMVg0bXppWFJhTWpWcVJIWHZvTmNWWkItQXkxYVBTUzdia0l0YkhldDN6b3BibnpjRVZhMjBPYXlfR2NIR1NMTkR4dmhUWnJGaTNvQ0NobTJLUnQ1M2lmalZ3TmRjdXln?oc=5>

### Micron Also Traded at 4 Times Forward Earnings in 2018, and Here’s What Happened
- Summary: Highlights past valuation and potential upside for Micron, suggesting future growth prospects.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNWDVFbFJhUjV1QTdZb1Z0U0FrQS1OcUtwdURIV2VCYnc5dkswM3FwLWZQc3pycTIxN2hPdm9ZYXdMUjE3VUtDSng4aGFUQ1RSUjZ4MVFXT0lGM1prXzZVU2dzN0pyWHhoMUlTeGNGZzYxR1NGajdjUDFlOWJ5Ry1JbTBKLUNDQWZYTWJ0UVhrbm11U0R4dTFaS3Zn?oc=5>

### Micron: This Is The Perfect Time To Sell (Rating Downgrade)
- Summary: Indicates a potential sell signal, implying negative sentiment toward Micron's near-term prospects.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxORTd1STB1MEZvZThoUUxxTGhRVGdsVFA5dUVXQ2xZdDc2U1FhYkQ5R1NHUUs2RVh4eFc1X3hLRDRxczNxbGRac0lkVzhtV3ZpMm4tTm5IOTd5cmozcDRDWEV3OWNLUVFzQXJXMWVDb0tHTWlRMTBlazRrcTlEMml2bDdITUZ5OTJyWFBzd1JzZ2YwMlZS?oc=5>

### Micron Is Falling Today. Is the Artificial Intelligence (AI) Stock a Buy for 2027?
- Summary: Questions Micron's current decline and AI-related future potential, reflecting uncertainty.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMi7gFBVV95cUxNWjdoMXJwelQ4MDhCdUFQcmgyeTJIbDVLbURaLXoxSFhTVlBrT19pYWZsZUJ6R0RPS3JpRlJDamlUakU5MHdwQlk4VWlKeWgtaEl0NDFnMVlPdWFod1o1Y3VBdGVvM2lxdVU0MlRrSW9ERG1HRU1DT2JUVUpLakh3dFR6eHd5MWxCNGdBTzFJX2R0TU5WdTdqa19EZ0dKVFhLVW1Ecl8xVmVLWWRyRm1kMU9zT1FSUnozLVZfRWQ0c2JoYmtaY3hIekxVQ2Q4UjNuakZCalhuSnlHM01LVEhJMlNOdzYwUHVrRUxIcWRR?oc=5>

### Micron Just Landed Apple—Why 2027 Earnings Power Still Re-Rates It
- Summary: Suggests a positive outlook due to Apple partnership, indicating potential earnings growth.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPcDVaZVpUWnJCSmlEQi11QmpQTE1KYmpucnBKRllRUEpIMWZsb0w4Q200ek1MSDVpRkxsVHFiMGZkX2dFMERPcGJlRWFsZmhQOUVaRjJzaWk4YVVMZ3lyN292eWFmRmhselpzNTBsN0tPSW0weng1bWI5RmtDZWxQejhaWWItTTJjektxSHJ5czVPZlNmZXdudg?oc=5>

### Why Micron Stock Could Soar in 2027
- Summary: Speculates significant upside for Micron in 2027, implying bullish sentiment.
- Date: 2026-12-27 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxNR2xQTnVoczBHVUNyTHMzTkxxZlZDQ3hhRVVFR0hGY0tMYVJjZVhRVEp5ZEhYeXhrdTBCTkpyN25DRFUwWF93VnpackdFVms0RGl0R3pMS0dvWW84TVZwam4xbTBOTXNZcmMyUldiWnZZSUpLNlRMVWQtY0tlOXozSlotQXJJeW5sODltdVh2VW9jbE0yMVg0?oc=5>

### Micron's Biggest AI Windfall May Come From Conventional DRAM (NASDAQ:MU)
- Summary: Micron could benefit from AI demand via conventional DRAM, boosting revenue prospects.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPRVp0cmVGbGxqVnhDcXNaa0h6SUJIbDg5bGJXaWxkMXI1Nmp6dzM0Z1ZuTGxJaG9waS1MaWxSOG5WbzNuMldYVnI3ZGMxT1dhcVdQeXRZNzZBRlF5U1prd3N6c0VQWFFaRGJRNG5tSUkzS1BEdWtYVkdKVlRXLVp3eFRqVDVXMWhKbV9KLS1Eck1FUTR3ZlZtUTN0blh6aHB2?oc=5>

## HEADWINDS

### Micron Stock Drops As China's CXMT Is Removed From Pentagon Restricted List
- Summary: Stock fell after Pentagon removed China’s CXMT, signaling potential supply chain risks.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxQUGlYM2RyWllQZ3FRU2NacnI5NEoxVFZqQ05uS09waHBKUllacGpibWR1WjJfX3RBbmpXWllzSllGU19ETVRDOFlIdjdFZkZZbG5uaTk0VEUwSENKWENGbUxOSVBGQVo2QUx5UTg3ZjNtcjJRZUpWc05KZDVqUW1Mb1o2S2NoVXRmdXBuXzYtcnpZWmxSM2c?oc=5>

### Why Is Micron Technology Stock Falling Monday?
- Summary: Investors concerned about recent market moves affecting Micron’s share price.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxPeGY2ZHdjTkc2RzRrS1lLZGJHMnZxX3ZRQXpGME96YWtmNzBuV2dJZDQzVHZnX0RtMHR1OWFmNklyUldVd0ctOTBxSXdrdWd1blFjU25zRHVKbk9lTmZ4RWJUM05ySVpiZF9UcVZ1NXdmdlIwb2F5VmFfdi1Fa3ZfU3NLSDMyVHhnZXNrWmlPb3FJX1RUcjQzaHpOVHBLdHAxNlE?oc=5>

### A 67-Year-Old Who Bought 1,000 Micron Shares at $286 Just Watched a Pentagon Reversal on China’s CXMT Send It Down 3%. Here’s What’s Left of Her $474,000 Gain
- Summary: Pentagon reversal led to a 3% drop, impacting long-term holdings.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0gJBVV95cUxQUEVDN3NMU3VmQ3pfM1RMdEMyS1QyUldkcWNTQUIwZjZXTHZRYWVjNDZYbjRWR3UtYVR3ZUhoNUFaV0Q4UU9FMDNxVlhuVFZhZno3R3B2TzlZSzBYbV9VeWVIT3VtMFlxOTY1MWJwQ1lZamhweG1oamhVd3BrMmlmRF9GNVBKbVJPRXFfeFRBbWlJcVhDRE9iODZQcWgtSU1tTjZEV0FiVEI2QklMN3pWb0ZSNjFteVN2T3MzZFNEeEpZX044bjBNa1o4V2RLSFNEVnczNENodFZJeUVoV3ZQMTFKQlRHRlg5c1VHVldZR3JodTBTd3RWNFNpdWluSERfVGVJLWZoaGo5VThUM0d1a0pLZThHTXRSX3RxMlNLOEtZa0hOTGFEZWFyQl8zY2s1SkN6WjFLOTZGd3hvem83ZjV0elNpWGMxa0tabFl0QmVYQQ?oc=5>

### What to Know About the Pentagon Changes Sending Micron Stock Falling Today
- Summary: Pentagon changes triggered a decline in Micron’s stock price today.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiowFBVV95cUxPanR5OVpLU2lZRXFrUzR3M3dHaDBTNlppbmo5Y3N2aVhIa29xejBfMWFham9lSXNZLUxyUEpaTXhnaWdITXpVc3dLVHNqQVBUT0RYbl9DcVFhOG1XbWF3c2ZMdFhtVWFDWG1NNGM0UnNmQ0pPMTR3d0xLbFVPYnltemNacmdYQlg4SjlLYWxXa3B5ZnpEZjF2bnJmQU45a0NFSjhn?oc=5>

## CATALYSTS

### Micron Technology (MU) Commits $3 Billion To Secure Rare Earth Supplies
- Summary: Micron pledges $3B to secure rare earth supply chain, strengthening material sourcing and reducing future risk.
- Date: 2026-12-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilgFBVV95cUxPNU1MRFFNNDJLY0ZLcXhVdGNJdE05bldJRFo3cWNpUjdNQWc3UGR1ZXl4ejRFV2hFSTBUcEJUV0IwbGtfMEhDWkRYaDlfM0Viay1sa3JQTEJleUVCWW1fb00zQ0NpN0t5LTZPUTNyNUwzLXozQmJOR3E2TVJNYzVhaUZLZzNlNmZjZEk3UG9CdjdHRlh5T2c?oc=5>

### Micron Technology (MU) Stock Price Target 2026 & Analyst Forecast
- Summary: Analysts project MU’s stock price for 2026, indicating potential upside.
- Date: 2026-12-24 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiW0FVX3lxTE9hWlY3aEVkT29FNXBJbWp0UndZT254c3JCb0pTSFJ6aDNpODlaMzJPN24wOS1BU1RCLXJTTV83Y0VwTENBQkZSMm42Zzkta0NfcXI3NEpJOGhCVzg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MU** | **6.61** | **4.60** | **4.96** | **366.30** | **843,762,696,192.00 USD** | **162.39** |
| WDC | 12.61 | 14.34 | 21.20 | 55.50 | 134,183,657,472.00 USD | 97.78 |
| STX | 31.80 | 40.35 | 23.97 | 61.00 | 139,231,100,928.00 USD | 112.87 |
| NXPI | 21.40 | 5.67 | 14.10 | 19.30 | 68,545,814,528.00 USD | 24.12 |

Peers fetched as_of: 2026-12-28; MU reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-12-17
- Next expected earnings: 2027-03-24 (yfinance; expected dates may change)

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
- Filing date: 2026-12-18
- Revenue (latest available single quarter): 8,440,000,000.00 USD; period 2018-06-01/2018-08-30; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 47,211,000,000.00 USD; period 2026-09-04/2026-12-03; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/723125/000072312526000044/mu-20261203.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMijgFBVV95cUxOWHY4N1JUT1pxQkdPcXpqLWNkZHpUdHVBQXptb05tTVhnUENXQUtxMVg0bXppWFJhTWpWcVJIWHZvTmNWWkItQXkxYVBTUzdia0l0YkhldDN6b3BibnpjRVZhMjBPYXlfR2NIR1NMTkR4dmhUWnJGaTNvQ0NobTJLUnQ1M2lmalZ3TmRjdXln?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNWDVFbFJhUjV1QTdZb1Z0U0FrQS1OcUtwdURIV2VCYnc5dkswM3FwLWZQc3pycTIxN2hPdm9ZYXdMUjE3VUtDSng4aGFUQ1RSUjZ4MVFXT0lGM1prXzZVU2dzN0pyWHhoMUlTeGNGZzYxR1NGajdjUDFlOWJ5Ry1JbTBKLUNDQWZYTWJ0UVhrbm11U0R4dTFaS3Zn?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxORTd1STB1MEZvZThoUUxxTGhRVGdsVFA5dUVXQ2xZdDc2U1FhYkQ5R1NHUUs2RVh4eFc1X3hLRDRxczNxbGRac0lkVzhtV3ZpMm4tTm5IOTd5cmozcDRDWEV3OWNLUVFzQXJXMWVDb0tHTWlRMTBlazRrcTlEMml2bDdITUZ5OTJyWFBzd1JzZ2YwMlZS?oc=5
- https://news.google.com/rss/articles/CBMi7gFBVV95cUxNWjdoMXJwelQ4MDhCdUFQcmgyeTJIbDVLbURaLXoxSFhTVlBrT19pYWZsZUJ6R0RPS3JpRlJDamlUakU5MHdwQlk4VWlKeWgtaEl0NDFnMVlPdWFod1o1Y3VBdGVvM2lxdVU0MlRrSW9ERG1HRU1DT2JUVUpLakh3dFR6eHd5MWxCNGdBTzFJX2R0TU5WdTdqa19EZ0dKVFhLVW1Ecl8xVmVLWWRyRm1kMU9zT1FSUnozLVZfRWQ0c2JoYmtaY3hIekxVQ2Q4UjNuakZCalhuSnlHM01LVEhJMlNOdzYwUHVrRUxIcWRR?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPcDVaZVpUWnJCSmlEQi11QmpQTE1KYmpucnBKRllRUEpIMWZsb0w4Q200ek1MSDVpRkxsVHFiMGZkX2dFMERPcGJlRWFsZmhQOUVaRjJzaWk4YVVMZ3lyN292eWFmRmhselpzNTBsN0tPSW0weng1bWI5RmtDZWxQejhaWWItTTJjektxSHJ5czVPZlNmZXdudg?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxNR2xQTnVoczBHVUNyTHMzTkxxZlZDQ3hhRVVFR0hGY0tMYVJjZVhRVEp5ZEhYeXhrdTBCTkpyN25DRFUwWF93VnpackdFVms0RGl0R3pMS0dvWW84TVZwam4xbTBOTXNZcmMyUldiWnZZSUpLNlRMVWQtY0tlOXozSlotQXJJeW5sODltdVh2VW9jbE0yMVg0?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPRVp0cmVGbGxqVnhDcXNaa0h6SUJIbDg5bGJXaWxkMXI1Nmp6dzM0Z1ZuTGxJaG9waS1MaWxSOG5WbzNuMldYVnI3ZGMxT1dhcVdQeXRZNzZBRlF5U1prd3N6c0VQWFFaRGJRNG5tSUkzS1BEdWtYVkdKVlRXLVp3eFRqVDVXMWhKbV9KLS1Eck1FUTR3ZlZtUTN0blh6aHB2?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxQUGlYM2RyWllQZ3FRU2NacnI5NEoxVFZqQ05uS09waHBKUllacGpibWR1WjJfX3RBbmpXWllzSllGU19ETVRDOFlIdjdFZkZZbG5uaTk0VEUwSENKWENGbUxOSVBGQVo2QUx5UTg3ZjNtcjJRZUpWc05KZDVqUW1Mb1o2S2NoVXRmdXBuXzYtcnpZWmxSM2c?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxPeGY2ZHdjTkc2RzRrS1lLZGJHMnZxX3ZRQXpGME96YWtmNzBuV2dJZDQzVHZnX0RtMHR1OWFmNklyUldVd0ctOTBxSXdrdWd1blFjU25zRHVKbk9lTmZ4RWJUM05ySVpiZF9UcVZ1NXdmdlIwb2F5VmFfdi1Fa3ZfU3NLSDMyVHhnZXNrWmlPb3FJX1RUcjQzaHpOVHBLdHAxNlE?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxOa2t4Z1hFRi1BWTdBNUtCUUoxQ1Jjb1paY2dqUmJySHpzd3VmV0xlR0JwS2R5RjU1d1JCYl94VXFkRklwVU5fMm5QQzVFM0p1b3ExbkJNSVREOHIxd1RUT0xIMjZpc1lXUGp2dGF1UlJiMkpHQmpKQ3M1cGZPdmlkeGR6VW9jeF9TRHM5RUk3b3JPTU13NlFKa2NaRVJrWE9nNV84V2hscw?oc=5
- https://news.google.com/rss/articles/CBMi0gJBVV95cUxQUEVDN3NMU3VmQ3pfM1RMdEMyS1QyUldkcWNTQUIwZjZXTHZRYWVjNDZYbjRWR3UtYVR3ZUhoNUFaV0Q4UU9FMDNxVlhuVFZhZno3R3B2TzlZSzBYbV9VeWVIT3VtMFlxOTY1MWJwQ1lZamhweG1oamhVd3BrMmlmRF9GNVBKbVJPRXFfeFRBbWlJcVhDRE9iODZQcWgtSU1tTjZEV0FiVEI2QklMN3pWb0ZSNjFteVN2T3MzZFNEeEpZX044bjBNa1o4V2RLSFNEVnczNENodFZJeUVoV3ZQMTFKQlRHRlg5c1VHVldZR3JodTBTd3RWNFNpdWluSERfVGVJLWZoaGo5VThUM0d1a0pLZThHTXRSX3RxMlNLOEtZa0hOTGFEZWFyQl8zY2s1SkN6WjFLOTZGd3hvem83ZjV0elNpWGMxa0tabFl0QmVYQQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNTFZkSjgtcG01NEtkU1NOR1ZZNVVQQ0xhMjh1OVhBakQxa1pfMWQwb3h4WHdwX0lLSUJTbk1lRU16ZkFkVGxsLVYxSVVsdHlUOHZOcVluazZfeGhJQkJjWmp4cFYyYm5DZ0d3dllPa2ZqY0dKejNLMEZtU1ZXcHRVLXlhMFMySVhlbFR1Ng?oc=5
- https://news.google.com/rss/articles/CBMiowFBVV95cUxPanR5OVpLU2lZRXFrUzR3M3dHaDBTNlppbmo5Y3N2aVhIa29xejBfMWFham9lSXNZLUxyUEpaTXhnaWdITXpVc3dLVHNqQVBUT0RYbl9DcVFhOG1XbWF3c2ZMdFhtVWFDWG1NNGM0UnNmQ0pPMTR3d0xLbFVPYnltemNacmdYQlg4SjlLYWxXa3B5ZnpEZjF2bnJmQU45a0NFSjhn?oc=5
- https://news.google.com/rss/articles/CBMilgFBVV95cUxPNU1MRFFNNDJLY0ZLcXhVdGNJdE05bldJRFo3cWNpUjdNQWc3UGR1ZXl4ejRFV2hFSTBUcEJUV0IwbGtfMEhDWkRYaDlfM0Viay1sa3JQTEJleUVCWW1fb00zQ0NpN0t5LTZPUTNyNUwzLXozQmJOR3E2TVJNYzVhaUZLZzNlNmZjZEk3UG9CdjdHRlh5T2c?oc=5
- https://news.google.com/rss/articles/CBMiW0FVX3lxTE9hWlY3aEVkT29FNXBJbWp0UndZT254c3JCb0pTSFJ6aDNpODlaMzJPN24wOS1BU1RCLXJTTV83Y0VwTENBQkZSMm42Zzkta0NfcXI3NEpJOGhCVzg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
