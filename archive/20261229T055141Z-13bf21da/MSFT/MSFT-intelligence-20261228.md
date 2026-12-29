# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-28**
- Market data as_of: **2026-12-28**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-28**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-29T05:52:45.560811+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 21, 'rule': 1, 'ai': 14, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **9** exact headline/source/date matches; prior report **20261228T044133Z-a31ac896/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 21 unique headlines; 13 named publishers; 0 exact duplicates; 21 HTTPS source links; largest publisher share 28.57%; oldest publication 2026-12-22

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 463.7300 |
| Return 1D (%) | -0.6215 |
| Return 1W (%) | 1.0834 |
| Return 1M (%) | -5.9085 |
| Return YTD (%) | -3.3180 |
| Return 1Y (%) | -4.1288 |
| Annualized volatility (%) | 35.3322 |
| Beta vs SPY | 0.9761 |
| Max drawdown (%) | -27.2993 |
| Sharpe (rf=0) | 0.0567 |
| Downside deviation (rf=0, %) | 22.8903 |
| Sortino (rf=0) | 0.0875 |
| Historical VaR 95% (1D, %) | 3.1728 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4387 |
| Tracking error vs SPY (%) | 31.7521 |
| P/E (trailing) | 24.20 |
| P/B | 7.32 |
| EV/EBITDA | 17.08 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 19.10 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 493.6528 |
| Close vs MA50 (%) | -6.0615 |
| MA200 | 449.3971 |
| Close vs MA200 (%) | 3.1894 |
| RSI (14, Wilder) | 48.4539 |
| MACD (12,26) | -9.7831 |
| MACD signal (9) | -14.5901 |
| MACD histogram | 4.8070 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 311, 'SPY': 311}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 463.7300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.6215 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.0834 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -5.9085 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -3.3180 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -4.1288 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.3322 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8903 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0875 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1728 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4387 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.7521 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9761 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.2993 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0567 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.1026 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0869 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 24.2030 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 48.4539 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 4.8070 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.0615 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.1894 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock Climbs 9.0% On A 6-Day Winning Streak
- Summary: Microsoft Stock Climbs 9.0% On A 6-Day Winning Streak
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiswFBVV95cUxQWl9WNlJEaXBsZTMwdjBvWUttRmlrSmV3TmZzWGtQa3ZGMHBBXzBqaWhuUzJqNm5rMHBqWGFTRC1nbzBrZ3MzaW1RWmJSNTBzelI4M1JHa0lVNUdKbXh2azl6VEhkRnhrQnl3MEZ2elBndTNnZzd6ZnAzYjA5SW9uQ2ZXZTRhYW9tU3Bjak53YzZmZ01oVjFsaWdpRHc0bUdxZGFsYlNER2NWTVlQcVVKLTV3Zw?oc=5>

### Why Microsoft (MSFT) Outpaced the Stock Market Today
- Summary: Microsoft's stock outperformed the broader market, indicating strong investor confidence and positive market sentiment.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5>

### Microsoft Corporation (MSFT) Is Expanding Its AI Infrastructure as Azure Growth Accelerates
- Summary: Microsoft expands AI infrastructure, boosting Azure growth.
- Date: 2026-12-23 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQVFFsZFZLUXdPRTd3aVJNai1WdnlwMG1tYU9zSWlvMUVKbDZQdWdFelhPRzRQcWRsVG0wS0hXZEJxbk91V2I3VjNyY0tmWEZZekR6U1Z2cURXc2E2cXdQajdUQVFUemtlRDBjeEVDcUNNVnVoV0FHMFJDLXZGOVhsaFFpUE5HU2hYLUVKQWk3VnRoeEhCNTBVVlUxLXNibmFqSGV3Y3RR?oc=5>

### Why Is Microsoft Stock Up? MSFT Rises 1.4% as Tech Climbs (Dec 24)
- Summary: Microsoft shares rise 1.4% as broader tech sector gains, indicating positive market sentiment.
- Date: 2026-12-28 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxOZGhjS3lnWl9vUDlyZm1TZEZPdFdtME1jWmkzLUItelBqeXpSaURDUXpSbTVVdm1ES2N4ZkhjMGxzT0xRelBiU2hpY201a2xHZXdxRjFkc2pGaWV0S3Y0MldRUUx3V1FsWHRYNlN0Nm80eVZ4Tk40TEcyS2JOdU8tU1ZrbkM?oc=5>

### Better-Than-Expected Earnings Reaffirm Growth Prospects in Microsoft Corp. (MSFT)
- Summary: Microsoft reported better-than-expected earnings, reinforcing growth outlook.
- Date: 2026-12-28 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5>

## HEADWINDS

### What's Going on With Microsoft Stock on Tuesday? - Microsoft (NASDAQ:MSFT)
- Summary: Uncertain short‑term stock movement.
- Date: 2026-12-22 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNcjBJS2s0TjFUZGhMZkZWNnFVT1JMVEhrLTR1SUtER3JyNU1Tb1BQVU0welE1VE5rRWlpNTNGOGMtbXFQV21jMzJNbDRyc0tSRkh1Y2hHX00wWUtqSTJzY2FvaUVOd3pCZXR4Vnd5bENFMnpyU01JVVQ2Q1k2ZDlXVkx1VkVfY285LVNqWW5CVWp3emtoWV8wRmo3d3lGYjN4dzlmRFJWSWd4cFh3Smc?oc=5>

### What Could Trump’s Offshoring Memo Mean For Microsoft (MSFT) Stock?
- Summary: Trump's offshoring memo could negatively affect Microsoft’s operations, creating uncertainty for investors.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPMldEQ3lBSU80d042QlJ3MHQ4aFFMWVdrWjduZVEwZTRWQkpYLS03YzNacXRWZ2dQOW1RcEYwbjU0b0tSV1laTkRTSmdtaDRyNWpiNDZHblk0dVI5b1dvVDNSc2tMMW9PRi1fNklYN1huUktNdmJvZi1kU2hzbl9YMGtiVUwteVpERVdkRzVSWktGaHJUM3ZLbG5RRE82QQ?oc=5>

### Microsoft Stock Dips Amid SpaceX Spending Forecast: What's Going On? - Microsoft (NASDAQ:MSFT)
- Summary: Microsoft shares dip following SpaceX's spending forecast, suggesting market concerns over related costs.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxQdDF2Rk81dFc2TGdlTS1CQmJ5Yk1fb1I4YUlyVkpTVlNpZmstQV9TSG90YWlVeHNpeTg4MXdTZUhmTE1Oa0dDd3ByczRnVC12MkY5aVdjbHVSNmRCUDBHWVI1ODlPakRUNHRjZkhpQTNDN0dXR21iWXB2ejJDdFZwRlNFaERtQjlNNkJLX19FT3RQcVYxd0JtVFFmdlhESHBsTUd0STV4NkFXMUZ0QlZLSWxsQ3FROF9WRHBnYkMtRUNHTjZO?oc=5>

### Nadella Publicly Doubts Basic AI Premise, Microsoft Stock (NASDAQ:MSFT) Slips
- Summary: CEO Nadella's skepticism about AI fundamentals leads to a stock decline, signaling potential strategic uncertainty.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPamlscmFsRVVmREwzaFNzc3ZDcWNURHc4cTVtUXpIN18zbzNiTHdNQkJTaFM4TTZtRUQ5QlZFbER4b0NSUy1sVy1Cc1JlZTV0Q1lweFc0MG13d0otOXlqWW5KN3JLUEMxOC10Nko0QTVPcHl5OHhsUlMxcDNWTU84VHhFVkFMVC1QNEZUd0hXNVgwQzFqYV9iZndCUFBPdzhoZGdOTmpn?oc=5>

### ETFs Are Net Sellers of Microsoft (MSFT) on Dec. 24
- Summary: ETFs sold Microsoft shares, indicating negative sentiment.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNNDYtSUhQdkw4NTdwWndVWUc1WGlhcVhzVGFXLTBVR1hMX0Q0WlBqSnpoVTVYLTgzbEkxQTVTcjdJS1cwbWF1dmhSYjEwX1lPeGNPaG1jUnZ3ZTdEcHRtMnRqYmFzd1FnTVVNMEh1azFQMXR1QzlVb2Y2SER2M1djU1BlV3N0OUp1MTdORXdBRWc?oc=5>

### Microsoft (NASDAQ: MSFT) CEO Nadella Warns AI Era Could Mirror Renaissance's Dark Side As Stock Slides Toward First Annual Loss Since 2022
- Summary: CEO warns AI risks, stock trending toward first annual loss.
- Date: 2026-12-28 | Impact: high | Horizon: medium | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikAJBVV95cUxNYUZqeUFRR3lONEgta3ltOU91SThnNmtiREJ0LW1hdkpIN0ZsbzZScHFjdlhQcS1wdGozTk1PbzVMYWlfbkFySm5oWlQtQ2QyM2stODJNOGhkMGVwWFJQVE82cEM0LWJQRHUyWUdwY19jNDZkblRZNThHbHpmOXd3SVBfQUJnRXVsQ1psbkJkMHNZekdGY1d3Ym9sZWRkWlBoeUZPZ01xUTduYjVFbDBNY0JtNkZLUjN5YzN2Rlh5RHJPVkwyQzZ0TmpsN1BKMnFYLVptaXJHdm9aWHVRdG5RbmlLZ05aNnFHWWxTdGtGY284ZXFfU1J2NVVjQXRqUnZtLVBVZ3FFQWZ2WDhsdktPQw?oc=5>

## CATALYSTS

### 7 Green Days In A Row: Microsoft Stock Is Up 11%
- Summary: Microsoft stock rose 11% over seven days, indicating strong short‑term momentum.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5>

### Microsoft's Nadella calls for multinational cooperation on AI risks
- Summary: CEO urges global AI risk collaboration, signaling regulatory engagement.
- Date: 2026-12-27 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxOczFVaVZUSE9hQUR5ekNLcFREbW9QQ285MWgwVUNyb0hRYWNZQ0d6bkRTRUE3LV9qSHdINEZ2T0xRUVg3T3hpQmNtNktRUnRaV1ZCRVA1M0gxM0tCVFc4ckVnYl8wcDN6X09fY2ozUFJqR2FZOWtUTXNnQ01wX0xCYWRKM3BwMkJ1MHRoX0xhRFVDVk1tUkdFbF9WNmhRQkE?oc=5>

### Microsoft (MSFT) Stock May Be 39% Discounted Following Quantum Safe Security Push
- Summary: Stock may be 39% discounted after quantum safe security push.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5>

## RISKS

### Italian Regulators Take Aim at Microsoft; Microsoft Stock (NASDAQ:MSFT) Gains
- Summary: Italian regulators are scrutinizing Microsoft, potentially leading to regulatory actions that could affect the company’s operations and stock performance.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxOenp1SEdENUpreXVLSGJSbDViYVBVbDhzY241TW1GVXFLX2tWbEFWbERNTWdJMFhrcTRORGdDR3F3X041d1Fwalhuc2Q3cmJqU2k0Q0p4V2M3ek1oZnpkNkhDUzBBWllsNHV6RDZVaHQ2cml4TzEzQVJaZGtPYzhYRlk3dmwwa1AxZFVpNmxSbEprTTBiN0h1MUdDeF9HXzlQZDU1bHJB?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **24.20** | **7.32** | **17.08** | **18.80** | **3,443,749,289,984.00 USD** | **-4.13** |
| ORCL | 19.68 | 4.84 | 13.32 | 37.60 | 369,544,298,496.00 USD | -39.75 |
| GOOGL | 15.17 | 5.41 | 18.71 | 24.70 | 3,567,226,978,304.00 USD | -7.20 |
| AMZN | 22.15 | 4.83 | 17.17 | 12.10 | 2,963,232,522,240.00 USD | 17.86 |

Peers fetched as_of: 2026-12-28; MSFT reuses existing data (market data as_of: 2026-12-28); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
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
- Filing date: 2026-10-28
- Revenue (latest available single quarter): 19,953,000,000.00 USD; period 2010-10-01/2010-12-31; fiscal year/reporting period 2011/Q2
- Net income (latest available single quarter): 36,629,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/789019/000119312526436133/msft-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiswFBVV95cUxQWl9WNlJEaXBsZTMwdjBvWUttRmlrSmV3TmZzWGtQa3ZGMHBBXzBqaWhuUzJqNm5rMHBqWGFTRC1nbzBrZ3MzaW1RWmJSNTBzelI4M1JHa0lVNUdKbXh2azl6VEhkRnhrQnl3MEZ2elBndTNnZzd6ZnAzYjA5SW9uQ2ZXZTRhYW9tU3Bjak53YzZmZ01oVjFsaWdpRHc0bUdxZGFsYlNER2NWTVlQcVVKLTV3Zw?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxNR2FiNDZNa2xhaDR3TUNYZ05LSkc2VjVpNlRpTGwwMjIyUVBPX2FzeFg0dkgteHdWOUZqOXhWaE5RNTdmZUpmZmxaRE9fMlNEMnJRTldFRzhRMWtXQjI4dkoxLVFFTl9Ham4yV2JUd01WMFloVmFrOURDcVppVjRBZm5FTjlDeUVhOUxKUXQweVRnVFZ2SWpjaDhtMEhaNkk?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQVFFsZFZLUXdPRTd3aVJNai1WdnlwMG1tYU9zSWlvMUVKbDZQdWdFelhPRzRQcWRsVG0wS0hXZEJxbk91V2I3VjNyY0tmWEZZekR6U1Z2cURXc2E2cXdQajdUQVFUemtlRDBjeEVDcUNNVnVoV0FHMFJDLXZGOVhsaFFpUE5HU2hYLUVKQWk3VnRoeEhCNTBVVlUxLXNibmFqSGV3Y3RR?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxOZGhjS3lnWl9vUDlyZm1TZEZPdFdtME1jWmkzLUItelBqeXpSaURDUXpSbTVVdm1ES2N4ZkhjMGxzT0xRelBiU2hpY201a2xHZXdxRjFkc2pGaWV0S3Y0MldRUUx3V1FsWHRYNlN0Nm80eVZ4Tk40TEcyS2JOdU8tU1ZrbkM?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxNdFNSd0JPUnUtbEs3LTd3SlpQNVZ4MUNHNjdZdWNmNElEWXVndDlWNk1vSnNpYWkzMERkdm84bUM5bVlhWlNFcGx6bUtwWFpWMGNaMlU2Ynp5dVI4aF9DWEdvTU1JRmlhblJsTXNWT0o5NG9jNEdwaTQ3SWRHenZJT0JMT0hhSWJwU3huZWVnWlMtZlBXYjhHZmhESTZmS1VrWTZGQ0ZCOVY?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNcjBJS2s0TjFUZGhMZkZWNnFVT1JMVEhrLTR1SUtER3JyNU1Tb1BQVU0welE1VE5rRWlpNTNGOGMtbXFQV21jMzJNbDRyc0tSRkh1Y2hHX00wWUtqSTJzY2FvaUVOd3pCZXR4Vnd5bENFMnpyU01JVVQ2Q1k2ZDlXVkx1VkVfY285LVNqWW5CVWp3emtoWV8wRmo3d3lGYjN4dzlmRFJWSWd4cFh3Smc?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPMldEQ3lBSU80d042QlJ3MHQ4aFFMWVdrWjduZVEwZTRWQkpYLS03YzNacXRWZ2dQOW1RcEYwbjU0b0tSV1laTkRTSmdtaDRyNWpiNDZHblk0dVI5b1dvVDNSc2tMMW9PRi1fNklYN1huUktNdmJvZi1kU2hzbl9YMGtiVUwteVpERVdkRzVSWktGaHJUM3ZLbG5RRE82QQ?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxQdDF2Rk81dFc2TGdlTS1CQmJ5Yk1fb1I4YUlyVkpTVlNpZmstQV9TSG90YWlVeHNpeTg4MXdTZUhmTE1Oa0dDd3ByczRnVC12MkY5aVdjbHVSNmRCUDBHWVI1ODlPakRUNHRjZkhpQTNDN0dXR21iWXB2ejJDdFZwRlNFaERtQjlNNkJLX19FT3RQcVYxd0JtVFFmdlhESHBsTUd0STV4NkFXMUZ0QlZLSWxsQ3FROF9WRHBnYkMtRUNHTjZO?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPamlscmFsRVVmREwzaFNzc3ZDcWNURHc4cTVtUXpIN18zbzNiTHdNQkJTaFM4TTZtRUQ5QlZFbER4b0NSUy1sVy1Cc1JlZTV0Q1lweFc0MG13d0otOXlqWW5KN3JLUEMxOC10Nko0QTVPcHl5OHhsUlMxcDNWTU84VHhFVkFMVC1QNEZUd0hXNVgwQzFqYV9iZndCUFBPdzhoZGdOTmpn?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNNDYtSUhQdkw4NTdwWndVWUc1WGlhcVhzVGFXLTBVR1hMX0Q0WlBqSnpoVTVYLTgzbEkxQTVTcjdJS1cwbWF1dmhSYjEwX1lPeGNPaG1jUnZ3ZTdEcHRtMnRqYmFzd1FnTVVNMEh1azFQMXR1QzlVb2Y2SER2M1djU1BlV3N0OUp1MTdORXdBRWc?oc=5
- https://news.google.com/rss/articles/CBMikAJBVV95cUxNYUZqeUFRR3lONEgta3ltOU91SThnNmtiREJ0LW1hdkpIN0ZsbzZScHFjdlhQcS1wdGozTk1PbzVMYWlfbkFySm5oWlQtQ2QyM2stODJNOGhkMGVwWFJQVE82cEM0LWJQRHUyWUdwY19jNDZkblRZNThHbHpmOXd3SVBfQUJnRXVsQ1psbkJkMHNZekdGY1d3Ym9sZWRkWlBoeUZPZ01xUTduYjVFbDBNY0JtNkZLUjN5YzN2Rlh5RHJPVkwyQzZ0TmpsN1BKMnFYLVptaXJHdm9aWHVRdG5RbmlLZ05aNnFHWWxTdGtGY284ZXFfU1J2NVVjQXRqUnZtLVBVZ3FFQWZ2WDhsdktPQw?oc=5
- https://news.google.com/rss/articles/CBMiqwFBVV95cUxORDFtU0N4ajE0dXJNQzdtX3RMenBGaS1ELVVuaWcxbXRDaFlBYnlPNTZnUTkxUFE0cFZoaVRUbzFJVFdtRlRNc1dIZ0k2WDR0c0pwTTd3dUJMZHM0R29nNlJPMVJHQ0FuY1hRa2NSbGg0V0kxRWZjSG5KZ0FGb0hBVnBRZTlLM3MxRER2bFNaSmJlMkdidkdZajQ1RDN1TlhsN3FXVUo2VzM1M2c?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxOczFVaVZUSE9hQUR5ekNLcFREbW9QQ285MWgwVUNyb0hRYWNZQ0d6bkRTRUE3LV9qSHdINEZ2T0xRUVg3T3hpQmNtNktRUnRaV1ZCRVA1M0gxM0tCVFc4ckVnYl8wcDN6X09fY2ozUFJqR2FZOWtUTXNnQ01wX0xCYWRKM3BwMkJ1MHRoX0xhRFVDVk1tUkdFbF9WNmhRQkE?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQcFU1OFJYNWJuUnU1blo0NXhsM1hTQmdSdWkyNHFJMFB1NXFodEYza2ExNl9fR3FBb0YxQlRUNlVxSXZmMXZuUld6X2x1YzRTYXdSX3NDU2I0NTRza1VTN1pPYmk4UGh6bk1ycGhfWm5DMWJwOVQ4MFdRYVZRVjZjOFhmcS1seWZNOHQyNk1EckwyT0lOX091RkFkYW1Bb1ZBTVRVbG1QdGJvdzZtSkFsSzlzcDhpaDVpdzh4c1dOcVRWNEhBMkHSAcsBQVVfeXFMT3JMcV9wZXQtdEZLNVRrYVY5Zy0tVndMY3hUYjFaYU1hMWJwTzhDT2s3UF96M1ZKRmE3Y3gwcTR1QjJYNmFZcF93VXJxaUwzMFF0dlZNWGQ1OFpLODFreG5ROHE4UjE4Tnk5OGlRaDFLNHNMVm1ZY3RpbVBVWTZhUHFRaEhhZjRZb1J3OEV0UktJLWt5SzdMQWZjcWdkMy1aOGFiVjB4akZ0V2xrdVlZOUtSaTNMTlAxM19UMHpldGtLVmJpbU10WGg1N0U?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxOenp1SEdENUpreXVLSGJSbDViYVBVbDhzY241TW1GVXFLX2tWbEFWbERNTWdJMFhrcTRORGdDR3F3X041d1Fwalhuc2Q3cmJqU2k0Q0p4V2M3ek1oZnpkNkhDUzBBWllsNHV6RDZVaHQ2cml4TzEzQVJaZGtPYzhYRlk3dmwwa1AxZFVpNmxSbEprTTBiN0h1MUdDeF9HXzlQZDU1bHJB?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
