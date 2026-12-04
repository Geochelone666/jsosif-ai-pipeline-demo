# GIS Intelligence Report

- ticker: **GIS**
- Report as_of: **2026-12-03**
- Market data as_of: **2026-12-03**
- Quant sources: https://finance.yahoo.com/quote/GIS/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/GIS/key-statistics/
- AI analysis snapshot as_of: **2026-12-03**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-04T13:02:58.350725+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 12, 'rule': 2, 'ai': 8, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261203T233837Z-aa635912/GIS** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 12 unique headlines; 8 named publishers; 0 exact duplicates; 12 HTTPS source links; largest publisher share 25.0%; oldest publication 2026-11-28

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 33.3300 |
| Return 1D (%) | -1.1859 |
| Return 1W (%) | -8.0552 |
| Return 1M (%) | -2.2007 |
| Return YTD (%) | -23.3774 |
| Return 1Y (%) | -22.8798 |
| Annualized volatility (%) | 31.5156 |
| Beta vs SPY | -0.4391 |
| Max drawdown (%) | -33.2524 |
| Sharpe (rf=0) | -0.6710 |
| Downside deviation (rf=0, %) | 21.9991 |
| Sortino (rf=0) | -0.9612 |
| Historical VaR 95% (1D, %) | 3.0349 |
| Historical ES 95% (1D, %) | 3.9673 |
| Correlation vs SPY | -0.2092 |
| Tracking error vs SPY (%) | 37.6374 |
| P/E (trailing) | N/A |
| P/B | 2.39 |
| EV/EBITDA | 9.08 |
| Revenue growth (%) | -2.80 |
| Forward P/E (estimate) | 10.65 |
| Gross margin (%) | 33.73 |
| Operating margin (%) | 15.62 |
| Return on equity (%) | -10.49 |
| Free cash flow yield (%) | 7.31 |
| MA50 | 33.6719 |
| Close vs MA50 (%) | -1.0153 |
| MA200 | 35.2313 |
| Close vs MA200 (%) | -5.3967 |
| RSI (14, Wilder) | 43.0281 |
| MACD (12,26) | -0.0077 |
| MACD signal (9) | 0.2211 |
| MACD histogram | -0.2288 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'GIS': 295, 'SPY': 295}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 33.3300 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1859 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -8.0552 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.2007 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -23.3774 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -22.8798 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.5156 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 21.9991 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.9612 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.0349 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.9673 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.2092 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.6374 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.4391 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -33.2524 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.6710 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.6456 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 33.7280 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 15.6240 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: -10.4950 -> Adjusted price fell over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 7.3094 -> No interpretation rule is available for this metric.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.0281 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2288 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -1.0153 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -5.3967 -> Clearly below the moving-average trend level.

## TAILWINDS

### A Honey Nut Cheerios shake is coming to Walmart, with 15 grams of protein and 5 grams of sugar.
- Summary: General Mills introduces a new protein‑rich Cheerios shake for Walmart, adding a fresh product to its lineup.
- Date: 2026-12-02 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQZHVCWkh3c0hxNmdRS0dwYlFVd2dQYlJYSEFreUhubFF5Ymd6aVlRRnBBdkQ2NnRrOUVMYkN5enV5ajM1blpZdzUyZzl0QmNHbVZlUzI1ZVBwcndsR1h3Y1kyTnFreDlpTWRjeFZNXzVxbHFXWGJWUDJqSkdvNGhYR3BMeXJkaXNIUkljSnFQbW9CNkw0aHhMX3NkVFN3RF85R2VMX3F3TVV6Xy1oeWhrVmhVRWFPX2kxQnc?oc=5>

## HEADWINDS

### General Mills Slides as Dividend Concerns and Analyst Downgrade Weigh on Shares
- Summary: General Mills Slides as Dividend Concerns and Analyst Downgrade Weigh on Shares
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisgFBVV95cUxQRy1KLS1ZUTZfQ1lUbTJGbUxvdkV6dU9XVExpX0xGQzFJeF91OWZxSTFsTDltVE96RDM4NEtWQ2ZDLVVGbGlTQkpoeUIwNjB2YUNUWnQzbTZpVzB5SzhlbWhnVS1NT0NQcFJ0eGNTZFV0cWJXbFBPLU1VdTJ1MlVuU2tla2ViamJhZ1dNSnFxS1JMeG40dVJTNkEyMmhQQ0djak9ockwwM2pHTjNoMHkwZlB3?oc=5>

### General Mills: Cheap Enough To Hold, Not Cheap Enough To Buy (NYSE:GIS)
- Summary: Analyst suggests holding GIS shares, not buying.
- Date: 2026-12-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxOY1VoNEhFVWNjeVhubklUX0JhYURvNVZJMWdUMTdWLXBuN194Z1JPVGFzdjhrZGJ0bGtxVk5FdXZnYUp5SGxqbnZhYzhVOENDdVBNN043akJ1MWtwUnJCc0V4dnNqc1J0QjlPRTF0LVlESFhvUG4wV1BRSkl0QVk0dXg2N3k2cUpZdXliTktpbWQ0ekVkM2FBcWJfbEQ3X2Zr?oc=5>

## CATALYSTS

### General Mills (GIS) Stands Out As The Safest Dividend Pick Among Industry Rivals
- Summary: General Mills (GIS) Stands Out As The Safest Dividend Pick Among Industry Rivals
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNTENsUG9JYThqREV6YzkzWUZnRE1OdnBHT3R4VzY3TGd3cVpGeUxFbGo5LXBSc3AyTUFCeTFzQU9taHowZW1kbmRMOFZYQVlUS2FOVk9XeG1BN19wVVcwWlhpdDVza1R3dTgzZ0VCVVc5ZlpiODYzRG5nUm9GSGpCcEtPWEFDbG13Zl9CVUxPeUdub1JhU0pzYWpWVWg?oc=5>

### Volume Spotlight on General Mills (NYSE:GIS) Stock: First Quarter Fiscal 2027 Results, Big Squares Launch and Pet Segment
- Summary: General Mills releases Q1 FY2027 results, announces Big Squares launch and pet segment expansion.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi5AFBVV95cUxNQ2RUQVNLYmFTTG5leGxOeU1KZ0NQS1RFc0h2QjFyQWdXb2RLc2dKbnp5RXVZTmpnYlozRzZEVGptN1BrTXd0NE1FU0NGMVg2X2VpaHBHb2RWenVoUEtRYzZGeVdLVkRJeXdEUlBJMVNJWmtOR2s5WHhsWVVvNVY3SVh4cmlBX3V5MTRiMi1tTXdPNVFJQUtidmVVM1R2Y1lINVRDRkgwNkRDaS1fR3F1S2VpVXk2anIycV8yX3JaS3JDUU1vTm5TRlVxWDJSUmRzd0xveWNnQ0xKXzlLb3l1NndQbkw?oc=5>

### UBS Group Issues Pessimistic Forecast for General Mills (NYSE:GIS) Stock Price
- Summary: UBS issues a negative outlook for GIS stock, highlighting potential downside risks.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNalNMX0ozZmFjdlJfSVctUDRMbmd3T0lES0xpNzJNR3MtdnBweXRrdDk0d1c2SzF2ZGE3X09VMGs2Y1JacXJBZDBabXlrU0t5UjRBWTNMaTFoX21SNVk5Q19pd244d2RvYU5jRGkzMnR1dGI4RlRzanh3VnRSbGF5dE9YMW9VLVI0WnNDTk80dWxHSlZoSnNvN0hyTHoxMDVIUFFzdlZydU1LMXk3ck5LQzd4TUhyYnJwVGlwRFRpenBtNTYzSjRqVjRORG1RMGx1ZUFUdQ?oc=5>

### General Mills stock forecast: Downside risk remains with $33.55 support in focus
- Summary: Analyst forecast points to continued downside risk for GIS, with $33.55 as key support level.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPbDNvRDJfR0VXSURieGthamdJbmdzeDRxdDBCenN1ZDNWSUo3V05XT0tBRHFOeUdtcXp5c2wyRlZDa2E5RzVOcy14X0JpaXpNZjlSY1dmd3hNYWpSVm5EOFI0SVNIcHA2dmgxMHFUQzBIb0I4U1BEWXczQkx3U0VFNWFHdlVjcXhCMVFOZ3JR?oc=5>

### Will General Mills (GIS) Beat Estimates Again in Its Next Earnings Report?
- Summary: Speculation on whether GIS will surpass earnings expectations in the upcoming report.
- Date: 2026-12-01 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPNGpSNnNoSnZBbENjU1psMDBkOE42Z2t4SXJReGJEaVhpQTRPa2JXcTNOaXF1MnY1TUIwdnYtT2E2VFp0cnJCd2tEVUFnOWhRazl0ellLRm1zSm1xbl85TDNwOWVMdjdyZExhN0lxamJXVXZZTklQX1RrbEJPc3pvdWhqU1FrMnNERG5nOXFhcnhMdDJJQW5rTzlEQVFNQQ?oc=5>

### General Mills, Inc. (GIS) Stock Forecasts
- Summary: General overview of analyst forecasts for GIS stock performance.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiiAFBVV95cUxPN2lCcExuNFVnZm53eDNVeUpTYlQyVUlNUFBTN2VDMGpyRUhOd0s0eG9xQ1VJVURXbWlhLTJwUE84X1B1Z1NWa21QbmtnWTVSWXdFN00wV2c3akdKVTAzcDRpZ056S2tydC1vMDNWdVUyZERkcXluaHdNVXVaYVhaUnVINTBLbG9v?oc=5>

### Why General Mills (NYSE:GIS) Rose as Consumer Staples Rallied
- Summary: GIS shares gained as the consumer staples sector rallied, reflecting positive market sentiment.
- Date: 2026-12-03 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxQazJNYzVuanhYWmx5UnJ4cDBETU55Y0xBVnZRX0xkY19KN1d5QlQzSEExZ3FjbFY4dlFQYzJoNUs2V29jTGkzUjd2elEzeklONGYzdkxsUHlmVGJyaUZtclc2d1ZGUzNERVVnXzQxSkUtYmx1blpVQXJ4U2tkd3FUYVZrYVUwUDMxMVItZ0dOcEhrZUFjMzhv?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **GIS** | **N/A** | **2.39** | **9.08** | **-2.80** | **17,821,122,560.00 USD** | **-22.88** |
| KHC | N/A | 0.84 | 8.58 | -2.00 | 30,128,449,536.00 USD | 6.94 |
| CPB | 18.03 | 1.83 | 8.89 | -7.90 | 7,061,351,424.00 USD | -15.78 |
| SJM | 61.95 | 2.46 | 9.68 | -2.00 | 14,179,610,624.00 USD | 37.34 |

Peers fetched as_of: 2026-12-03; GIS reuses existing data (market data as_of: 2026-12-03); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-09-23
- Next expected earnings: 2026-12-17 (yfinance; expected dates may change)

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
- Filing date: 2026-09-23
- Revenue (latest available single quarter): 4,389,500,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- Net income (latest available single quarter): 397,000,000.00 USD; period 2026-06-01/2026-08-30; fiscal year/reporting period 2027/Q1
- SEC link: https://www.sec.gov/Archives/edgar/data/40704/000162828026063201/gis-20260830.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiugFBVV95cUxQZHVCWkh3c0hxNmdRS0dwYlFVd2dQYlJYSEFreUhubFF5Ymd6aVlRRnBBdkQ2NnRrOUVMYkN5enV5ajM1blpZdzUyZzl0QmNHbVZlUzI1ZVBwcndsR1h3Y1kyTnFreDlpTWRjeFZNXzVxbHFXWGJWUDJqSkdvNGhYR3BMeXJkaXNIUkljSnFQbW9CNkw0aHhMX3NkVFN3RF85R2VMX3F3TVV6Xy1oeWhrVmhVRWFPX2kxQnc?oc=5
- https://news.google.com/rss/articles/CBMisgFBVV95cUxQRy1KLS1ZUTZfQ1lUbTJGbUxvdkV6dU9XVExpX0xGQzFJeF91OWZxSTFsTDltVE96RDM4NEtWQ2ZDLVVGbGlTQkpoeUIwNjB2YUNUWnQzbTZpVzB5SzhlbWhnVS1NT0NQcFJ0eGNTZFV0cWJXbFBPLU1VdTJ1MlVuU2tla2ViamJhZ1dNSnFxS1JMeG40dVJTNkEyMmhQQ0djak9ockwwM2pHTjNoMHkwZlB3?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxOY1VoNEhFVWNjeVhubklUX0JhYURvNVZJMWdUMTdWLXBuN194Z1JPVGFzdjhrZGJ0bGtxVk5FdXZnYUp5SGxqbnZhYzhVOENDdVBNN043akJ1MWtwUnJCc0V4dnNqc1J0QjlPRTF0LVlESFhvUG4wV1BRSkl0QVk0dXg2N3k2cUpZdXliTktpbWQ0ekVkM2FBcWJfbEQ3X2Zr?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNTENsUG9JYThqREV6YzkzWUZnRE1OdnBHT3R4VzY3TGd3cVpGeUxFbGo5LXBSc3AyTUFCeTFzQU9taHowZW1kbmRMOFZYQVlUS2FOVk9XeG1BN19wVVcwWlhpdDVza1R3dTgzZ0VCVVc5ZlpiODYzRG5nUm9GSGpCcEtPWEFDbG13Zl9CVUxPeUdub1JhU0pzYWpWVWg?oc=5
- https://news.google.com/rss/articles/CBMi5AFBVV95cUxNQ2RUQVNLYmFTTG5leGxOeU1KZ0NQS1RFc0h2QjFyQWdXb2RLc2dKbnp5RXVZTmpnYlozRzZEVGptN1BrTXd0NE1FU0NGMVg2X2VpaHBHb2RWenVoUEtRYzZGeVdLVkRJeXdEUlBJMVNJWmtOR2s5WHhsWVVvNVY3SVh4cmlBX3V5MTRiMi1tTXdPNVFJQUtidmVVM1R2Y1lINVRDRkgwNkRDaS1fR3F1S2VpVXk2anIycV8yX3JaS3JDUU1vTm5TRlVxWDJSUmRzd0xveWNnQ0xKXzlLb3l1NndQbkw?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNalNMX0ozZmFjdlJfSVctUDRMbmd3T0lES0xpNzJNR3MtdnBweXRrdDk0d1c2SzF2ZGE3X09VMGs2Y1JacXJBZDBabXlrU0t5UjRBWTNMaTFoX21SNVk5Q19pd244d2RvYU5jRGkzMnR1dGI4RlRzanh3VnRSbGF5dE9YMW9VLVI0WnNDTk80dWxHSlZoSnNvN0hyTHoxMDVIUFFzdlZydU1LMXk3ck5LQzd4TUhyYnJwVGlwRFRpenBtNTYzSjRqVjRORG1RMGx1ZUFUdQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPbDNvRDJfR0VXSURieGthamdJbmdzeDRxdDBCenN1ZDNWSUo3V05XT0tBRHFOeUdtcXp5c2wyRlZDa2E5RzVOcy14X0JpaXpNZjlSY1dmd3hNYWpSVm5EOFI0SVNIcHA2dmgxMHFUQzBIb0I4U1BEWXczQkx3U0VFNWFHdlVjcXhCMVFOZ3JR?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPNGpSNnNoSnZBbENjU1psMDBkOE42Z2t4SXJReGJEaVhpQTRPa2JXcTNOaXF1MnY1TUIwdnYtT2E2VFp0cnJCd2tEVUFnOWhRazl0ellLRm1zSm1xbl85TDNwOWVMdjdyZExhN0lxamJXVXZZTklQX1RrbEJPc3pvdWhqU1FrMnNERG5nOXFhcnhMdDJJQW5rTzlEQVFNQQ?oc=5
- https://news.google.com/rss/articles/CBMiiAFBVV95cUxPN2lCcExuNFVnZm53eDNVeUpTYlQyVUlNUFBTN2VDMGpyRUhOd0s0eG9xQ1VJVURXbWlhLTJwUE84X1B1Z1NWa21QbmtnWTVSWXdFN00wV2c3akdKVTAzcDRpZ056S2tydC1vMDNWdVUyZERkcXluaHdNVXVaYVhaUnVINTBLbG9v?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxQazJNYzVuanhYWmx5UnJ4cDBETU55Y0xBVnZRX0xkY19KN1d5QlQzSEExZ3FjbFY4dlFQYzJoNUs2V29jTGkzUjd2elEzeklONGYzdkxsUHlmVGJyaUZtclc2d1ZGUzNERVVnXzQxSkUtYmx1blpVQXJ4U2tkd3FUYVZrYVUwUDMxMVItZ0dOcEhrZUFjMzhv?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
