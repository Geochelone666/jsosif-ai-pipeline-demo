# EW Intelligence Report

- ticker: **EW**
- Report as_of: **2026-12-29**
- Market data as_of: **2026-12-29**
- Quant sources: https://finance.yahoo.com/quote/EW/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/EW/key-statistics/
- AI analysis snapshot as_of: **2026-12-29**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-30T05:05:45.148293+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 6, 'rule': 1, 'ai': 4, 'unknown': 0, 'irrelevant': 1})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **1** exact headline/source/date matches; prior report **20261229T055141Z-13bf21da/EW** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 6 unique headlines; 4 named publishers; 4 exact duplicates; 6 HTTPS source links; largest publisher share 50.0%; oldest publication 2026-12-24

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 105.3000 |
| Return 1D (%) | -0.0854 |
| Return 1W (%) | -0.4632 |
| Return 1M (%) | -0.6604 |
| Return YTD (%) | 23.5191 |
| Return 1Y (%) | 21.1180 |
| Annualized volatility (%) | 25.3908 |
| Beta vs SPY | 0.4544 |
| Max drawdown (%) | -13.1855 |
| Sharpe (rf=0) | 0.8840 |
| Downside deviation (rf=0, %) | 16.6466 |
| Sortino (rf=0) | 1.3484 |
| Historical VaR 95% (1D, %) | 2.5317 |
| Historical ES 95% (1D, %) | 3.1155 |
| Correlation vs SPY | 0.2837 |
| Tracking error vs SPY (%) | 25.8380 |
| P/E (trailing) | 61.22 |
| P/B | 5.58 |
| EV/EBITDA | 27.07 |
| Revenue growth (%) | 10.50 |
| Forward P/E (estimate) | 30.94 |
| Gross margin (%) | 78.02 |
| Operating margin (%) | 28.82 |
| Return on equity (%) | 9.33 |
| Free cash flow yield (%) | 1.89 |
| MA50 | 101.7984 |
| Close vs MA50 (%) | 3.4397 |
| MA200 | 89.9314 |
| Close vs MA200 (%) | 17.0893 |
| RSI (14, Wilder) | 53.2099 |
| MACD (12,26) | 0.9038 |
| MACD signal (9) | 1.3382 |
| MACD histogram | -0.4344 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'EW': 312, 'SPY': 312}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 105.3000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.0854 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.4632 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -0.6604 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 23.5191 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 21.1180 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.3908 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6466 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.3484 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5317 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.1155 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2837 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 25.8380 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.4544 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.1855 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.8840 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 30.9359 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 78.0180 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 28.8180 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 9.3330 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.8916 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 61.2209 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 53.2099 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.4344 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.4397 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 17.0893 -> Clearly above the moving-average trend level.

## TAILWINDS

No items in this run

## HEADWINDS

No items in this run

## CATALYSTS

### Edwards Lifesciences (NYSE:EW) Given a $125.00 Price Target at Argus
- Summary: Edwards Lifesciences (NYSE:EW) Given a $125.00 Price Target at Argus
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPQ1U5czM2eENTeVBrNmhBV0RiR2ZTODBDSVFKUWhCQ05aQkZtN1VraVNxem9xSnVOZkNCOXJ0VVBnXzRHT0dfYk40Z3Fkc2xoVlp0QzBwTHE0NjZ1N2FIMDF0R1h0S1RsYTMwQzBoTk5ieHMxaE5hcW1EcEFMZ1R4V21HbDZ0RUl6cnp2ZVcySDBRNDNURWt1TUNvMGQwLVBEUTV6T1M5VWotNjNmRlNBUS04U1g1U1pGa3RJZjdpUGhnTERj?oc=5>

### Edwards Lifesciences (EW) Stock May Be Fairly Valued Despite Raised Sales Guidance
- Summary: Analyst suggests EW stock may be fairly valued even with higher sales guidance.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinwFBVV95cUxQWUtfV0pJYS1sNlR3SjRaN1VVeWYzcHRLZTVLVzFBT1NTNDhrVEZGR0RMX3p1VUJSbmROM2R6Nl9WUGF1cmcwY3JnbEZKTXBZSU9DNktZSmJqekYtTnlPbjU2Z3drOHpvYmJrRWxnOVU3OHFVMEVJMlR0YVBud0gyZVR2aTVpU1lNQ2VBNHdlQzBnWFg5TTNpc0x2eXlxUTQ?oc=5>

### Edwards Lifesciences (EW) Looks 11% Undervalued, Is That Upside Already Priced In?
- Summary: Investors question if 11% undervaluation is already reflected in price.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxOM0I1ZGROMm90NFRySldnWmx0Z3RqSW1DaUhXOWJITERaS3RwYnVySVBjM05uLXNuMFVSNGx1QlpwaHZkSGk5aHZwSUxSWGlMakl0SFZRWXhwYmpoem9fZ0loOWljRW5vb0o5V3hsSlpfcTBWa3NkbGxSX0hIQzVla1M3M0Jod2FERVpsQUVBSVh3TGpSR3hQNWd3a1JTQQ?oc=5>

### Edwards Lifesciences Corporatio (EW) Stock Forecasts
- Summary: Analyst forecasts for EW stock presented.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxNZWlQWFF4T29Pc1QxTGNoN3N3VVQ3U3Fhc3ZUZXZ5S082SXVBTXUxbmcyRl9haUgwNVBJNnZRajJ1bUl4bVNiX0dodjNhVlhkbUhRZTE3Y29BcUFxTHlrZDB0U2FoNmw1dk15MG1SR2s1dnctZy1WTGpVaWxJWkFJUWJ5UzNpMzZfR3BldA?oc=5>

### Edwards Lifesciences Corporatio (EW) Stock forecasts
- Summary: Analyst forecasts for EW stock presented.
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxPZ2ZlUG9rX1RQekI1UXdRVDJlYnRYRjZzYk1peTVtd3Z0X2Z6TlliLVB5TWM4Sy1ldHRvam16X0I0amljQndvZFFUZ0xUdUZ0RW9EOEJwWWFmX3ByY3RqdlREOW5ydmxmaVVHc285dmo2VmxFQ1g5Yi1fMDh0OGxLSTNfMzkyNDc2cWVOdQ?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **EW** | **61.22** | **5.58** | **27.07** | **10.50** | **60,547,502,080.00 USD** | **21.12** |
| MDT | 18.09 | 2.42 | 13.07 | 4.50 | 114,496,274,432.00 USD | 0.36 |
| BSX | 19.41 | 2.60 | 14.05 | 1.40 | 66,690,265,088.00 USD | -51.95 |
| ABT | 39.92 | 3.63 | 18.59 | 14.50 | 185,283,117,056.00 USD | -11.99 |

Peers fetched as_of: 2026-12-29; EW reuses existing data (market data as_of: 2026-12-29); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-09 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-29

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 1,715,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- Net income (latest available single quarter): 307,500,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1099800/000109980026000054/ew-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMixAFBVV95cUxPQ1U5czM2eENTeVBrNmhBV0RiR2ZTODBDSVFKUWhCQ05aQkZtN1VraVNxem9xSnVOZkNCOXJ0VVBnXzRHT0dfYk40Z3Fkc2xoVlp0QzBwTHE0NjZ1N2FIMDF0R1h0S1RsYTMwQzBoTk5ieHMxaE5hcW1EcEFMZ1R4V21HbDZ0RUl6cnp2ZVcySDBRNDNURWt1TUNvMGQwLVBEUTV6T1M5VWotNjNmRlNBUS04U1g1U1pGa3RJZjdpUGhnTERj?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxQWUtfV0pJYS1sNlR3SjRaN1VVeWYzcHRLZTVLVzFBT1NTNDhrVEZGR0RMX3p1VUJSbmROM2R6Nl9WUGF1cmcwY3JnbEZKTXBZSU9DNktZSmJqekYtTnlPbjU2Z3drOHpvYmJrRWxnOVU3OHFVMEVJMlR0YVBud0gyZVR2aTVpU1lNQ2VBNHdlQzBnWFg5TTNpc0x2eXlxUTQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxOM0I1ZGROMm90NFRySldnWmx0Z3RqSW1DaUhXOWJITERaS3RwYnVySVBjM05uLXNuMFVSNGx1QlpwaHZkSGk5aHZwSUxSWGlMakl0SFZRWXhwYmpoem9fZ0loOWljRW5vb0o5V3hsSlpfcTBWa3NkbGxSX0hIQzVla1M3M0Jod2FERVpsQUVBSVh3TGpSR3hQNWd3a1JTQQ?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxNZWlQWFF4T29Pc1QxTGNoN3N3VVQ3U3Fhc3ZUZXZ5S082SXVBTXUxbmcyRl9haUgwNVBJNnZRajJ1bUl4bVNiX0dodjNhVlhkbUhRZTE3Y29BcUFxTHlrZDB0U2FoNmw1dk15MG1SR2s1dnctZy1WTGpVaWxJWkFJUWJ5UzNpMzZfR3BldA?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPQUNiSlBZRk5idGZJZGFKbmtQbjk1dGx4cDU0aDZnVWZPWk5kZUdxTjROTEltRENHQ1gyTjd2TElfRTNqcDVYdFhNRGpRMFM0M3BqVGlUeW1KZmVnY08zTDJLRlJBeXp4T3NGRDlHUTZYSVFhbnRBU244RmpYS1VzV0habUVaaEtiUXBzTndn?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxPZ2ZlUG9rX1RQekI1UXdRVDJlYnRYRjZzYk1peTVtd3Z0X2Z6TlliLVB5TWM4Sy1ldHRvam16X0I0amljQndvZFFUZ0xUdUZ0RW9EOEJwWWFmX3ByY3RqdlREOW5ydmxmaVVHc285dmo2VmxFQ1g5Yi1fMDh0OGxLSTNfMzkyNDc2cWVOdQ?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPZ2hrN2lFYVdQbDNzYXVubXIwZUhzZTVaYWZNRzJCS0V3aFFlYnNnNFFhYkljVk5rbllJdW5hWTVRVTZ1XzlDNGpoV2N6VkV2bnE3Z1kxWEpGUFhsZjVoVzZlUHNUQWQyaTNKNXl2UjNUMGVNNVVEYi1lbVF2cDF3ZDRlclV6b29XYzFLNzVn?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
