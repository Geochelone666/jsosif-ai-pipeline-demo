# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2026-12-30**
- Market data as_of: **2026-12-30**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2026-12-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-31T05:06:27.504574+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 13, 'rule': 2, 'ai': 5, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261230T045225Z-df65c834/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 13 unique headlines; 9 named publishers; 2 exact duplicates; 13 HTTPS source links; largest publisher share 23.08%; oldest publication 2026-12-23

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1105.2500 |
| Return 1D (%) | -0.1418 |
| Return 1W (%) | 1.7276 |
| Return 1M (%) | 2.7470 |
| Return YTD (%) | 35.2616 |
| Return 1Y (%) | 34.1106 |
| Annualized volatility (%) | 31.6665 |
| Beta vs SPY | -0.2059 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 1.0844 |
| Downside deviation (rf=0, %) | 18.0476 |
| Sortino (rf=0) | 1.9027 |
| Historical VaR 95% (1D, %) | 2.5316 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1033 |
| Tracking error vs SPY (%) | 36.8627 |
| P/E (trailing) | 28.80 |
| P/B | -32.15 |
| EV/EBITDA | 18.52 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 21.03 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.80 |
| MA50 | 1055.4361 |
| Close vs MA50 (%) | 4.7197 |
| MA200 | 893.9492 |
| Close vs MA200 (%) | 23.6368 |
| RSI (14, Wilder) | 63.9111 |
| MACD (12,26) | 12.5231 |
| MACD signal (9) | 8.8033 |
| MACD histogram | 3.7198 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 313, 'SPY': 313}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1105.2500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.1418 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.7276 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.7470 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 35.2616 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 34.1106 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6665 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.0476 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.9027 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5316 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1033 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.8627 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2059 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0844 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.0305 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.8010 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 28.7976 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 63.9111 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 3.7198 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 4.7197 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 23.6368 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson Stock Climbs Over 33% YTD: What's Driving the Rally?
- Summary: McKesson Stock Climbs Over 33% YTD: What's Driving the Rally?
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi2gFBVV95cUxPa05TTnJzSGhnblpTSjMwMHhHdW1JZTh6Q0xoSzNmME1JdkR3Y0xpNUVNbDlZNTFHMWNkU3BiLVZDaU56M0lablpNOFM3XzNJbGRTeDBDbnFDMm5RcW9GWmZaYW5mWmxFdEpKSENqWnVjc1lTampTbjdoQXRHRTh1andQYW9HV2ZhTDh1aGtoQk5MWThwb3RpQ1VEaFZGd3IydTVWbDBHZ1J4V3o4V2xlbTQ4dlFpU1FjVUdiQjNDbEVRdGh2MkxaVzFsU3V2MHlhUWh0N0tsQUxXUQ?oc=5>

## HEADWINDS

No items in this run

## CATALYSTS

### McKesson Sets Fiscal Q3 2027 Earnings Release for Feb. 3
- Summary: McKesson Sets Fiscal Q3 2027 Earnings Release for Feb. 3
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNVVNyaXRHVWt3T01LNTBHZzVsSmlycWxiNDIteXJtWlkzQktiWUJncGZ0LVJTbC1uOHI4MzBzdHh0Z2lDSmdEV1JwaC1OcXVnUV9mLWc3RURGeXpQUmJFUXBvUnlDZW5rY0dFS1BBbUJWNUdZQklOQUtrY1RnS1Y4dkp2NlZKRlJDYk9ibGtGZGtOdUFDXzBMRHFuM01UZFpQZ0JCeGI5akNqWVZTSnp0TEJ3dExDdngxMVY0SA?oc=5>

### McKesson (MCK) Stock May Be 43% Undervalued Despite Pharmacy Reimbursement News
- Summary: Analysts suggest McKesson stock may be undervalued amid pharmacy reimbursement updates.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPZTFscXJ5WFJLQ0dyZkh4bkJ5TW5SS3hNaldsR2RHcGtVaGliRVpRcDUxTHJyYURCUU51YWdPR0Z6QU5uUk56emRDR1RqY2NwTWVtQ0laZWVRaWFMR2QwbEYzVWhKOTNLNDR5THdiLXo1VE9LM3dVRG9NRFFoOUtULTR5YXJBc0ttZ2ZFWGtmMENZRWNE?oc=5>

### McKesson Corporation (MCK) is Attracting Investor Attention: Here is What You Should Know
- Summary: Investor focus on McKesson highlighted with key company insights.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi9AFBVV95cUxQX1FFdXNoNVFWVW1hcXk2cVhPNmNTcUFKN2ZWa1NIdTgtN1JfWFc5cE0xTDhfN2Q2ejR3TjZuaktoVnJ4djFHU2R5ZVB0TnZFZUJIanlZZl9tV3BETm80eDBlMnc4Ym52ekVtdmRXSjlRdkxvWFA1bXJPaG9qT2gwMFNlSUVtR0o0QVhyQ1Y3LWx4cHJLWGRsdjFvckNfTEltQ2Vtd3VSSzJsT181VldTNGVCMjdlWV9jcW90ODdQV0hjZmFrVEpkcmVRMlVIMVFTejl3UWVLZEo0QlRrbk54N1VKcHBrYlJMM0U1MHVUUjRjQUp1?oc=5>

### McKesson (MCK) After 2027 Guidance, Does The Valuation Still Look Reasonable
- Summary: Reevaluation of McKesson valuation following 2027 guidance release.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOdXlBdUh0ZlFGWTlaYkdMSEduRzBzUFdLemhPeVZ0bkpEanVadkVrcjNCTjhoODZOTWpJUzYzN3JRX1JKRkNGbndiN25zUVp1SnRsZ05pWmhvM1NMYWNqT2FhT1hqVzFkbnZCR25qN3hqeWpQM1pZcjVoRUFBejhmT3BHc1JCbFNfMTBoejhUYzVSME9zWWNkMUxxVU4?oc=5>

### Learn Why The Bull Case For McKesson Stock Could Change Following Fiscal 2027 Outlook
- Summary: Potential shift in bullish outlook after fiscal 2027 guidance.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxQNGJZSzFuS282VC02R1ZGUWQ5SDRQQTZnZEZtanYweE5acHJVSnRGTjhCSVFjbU1wQ0xnaXRKMTlzaE1OUWFfc1paNHF0R0NBa0lXUll2ODZpTndzdkRsUDdaaFZDOEMwTm52UWVsNDJuTm1LaTI3TEVaQXFyRHJFeThkMllYTDNud05fMlRBRUc2MzU1SzVaag?oc=5>

## RISKS

### Antitrust Lawsuit Might Change The Case For Investing In McKesson Stock (MCK)
- Summary: An antitrust lawsuit could alter investment prospects for McKesson, potentially affecting its market position and shareholder value.
- Date: 2026-12-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxOT1c2NU9NV0ZkVUttblV1VVB3eDhhV0oyanJZaVJvYThkNU5QcGt6SWNBRWFSblNzaWtVNk4tUG96VXd0Skl0R3FsQldyTHVHNHZKM2UtbTZNUC0wRTg4UjgtTXVnX0dzXzFZdlpYOVFmV3lieGZJQ2lJeXJBckIwTUFpeWJpdVNqbXgyQnhYbXpkeVk2ZjJWRWFSRVctcVpkWWRLMDhCYVBxd1N4anZyZFd3d3JBWHQ3cnFEMW1KTGd6RWRD0gHKAUFVX3lxTE9rS3JldWpRUGtCRUNmTF9PYTA3MjdxS1YxRVphSUl6WFdKb1RRSUZWU0MxeThTeXY4Tm5qSTFFbTJ0a3RmZXdFMGJYbGVMMDdrSU1CTFdzUldramdmS3ZYRmJ1STE1REVPSUdMd18ySGJuUkJmalU5RF9adC12ZVV4eUxBOWVUby1YS29LRm5pWWdUblNDOHVHZ1hRUlVfQVJlZDFIOUNNMmNMZEVpTjNESTU1V3A3STBuRHRlYU5YYlNxejlsclJkTWc?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MCK** | **28.80** | **-32.15** | **18.52** | **7.60** | **127,608,479,744.00 USD** | **34.11** |
| COR | 20.38 | 20.02 | 13.67 | 5.50 | 69,631,401,984.00 USD | 8.41 |
| CAH | 36.60 | -21.70 | 15.75 | 5.50 | 65,397,805,056.00 USD | 37.84 |
| CNC | 22.07 | 1.43 | 5.08 | 0.20 | 31,793,266,688.00 USD | 55.84 |

Peers fetched as_of: 2026-12-30; MCK reuses existing data (market data as_of: 2026-12-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 29,980,000,000.00 USD; period 2011-04-01/2011-06-30; fiscal year/reporting period 2011/Q1
- Net income (latest available single quarter): 1,218,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/927653/000092765326000281/mck-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMi2gFBVV95cUxPa05TTnJzSGhnblpTSjMwMHhHdW1JZTh6Q0xoSzNmME1JdkR3Y0xpNUVNbDlZNTFHMWNkU3BiLVZDaU56M0lablpNOFM3XzNJbGRTeDBDbnFDMm5RcW9GWmZaYW5mWmxFdEpKSENqWnVjc1lTampTbjdoQXRHRTh1andQYW9HV2ZhTDh1aGtoQk5MWThwb3RpQ1VEaFZGd3IydTVWbDBHZ1J4V3o4V2xlbTQ4dlFpU1FjVUdiQjNDbEVRdGh2MkxaVzFsU3V2MHlhUWh0N0tsQUxXUQ?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPZkVhaWdkOTVaUHF1dndiVjU4UzFnbmprTkQwRWR3MVlyeGp3TGVGWlZra0lGNmI4OXV4amgtVS1lalBraVRtQ2Y5Q2RrTUQ1MXlrY3phcGZqd09aSUNXX3ZoemdCMUFwVUtGdGwtZzVmbjMyNG9ZLXh0Q1RLeGdCc3NpazVBUW5qVnVVYWpScVYtY0g0N1ZBNEx5bU1wVHM?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNVVNyaXRHVWt3T01LNTBHZzVsSmlycWxiNDIteXJtWlkzQktiWUJncGZ0LVJTbC1uOHI4MzBzdHh0Z2lDSmdEV1JwaC1OcXVnUV9mLWc3RURGeXpQUmJFUXBvUnlDZW5rY0dFS1BBbUJWNUdZQklOQUtrY1RnS1Y4dkp2NlZKRlJDYk9ibGtGZGtOdUFDXzBMRHFuM01UZFpQZ0JCeGI5akNqWVZTSnp0TEJ3dExDdngxMVY0SA?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPZTFscXJ5WFJLQ0dyZkh4bkJ5TW5SS3hNaldsR2RHcGtVaGliRVpRcDUxTHJyYURCUU51YWdPR0Z6QU5uUk56emRDR1RqY2NwTWVtQ0laZWVRaWFMR2QwbEYzVWhKOTNLNDR5THdiLXo1VE9LM3dVRG9NRFFoOUtULTR5YXJBc0ttZ2ZFWGtmMENZRWNE?oc=5
- https://news.google.com/rss/articles/CBMi9AFBVV95cUxQX1FFdXNoNVFWVW1hcXk2cVhPNmNTcUFKN2ZWa1NIdTgtN1JfWFc5cE0xTDhfN2Q2ejR3TjZuaktoVnJ4djFHU2R5ZVB0TnZFZUJIanlZZl9tV3BETm80eDBlMnc4Ym52ekVtdmRXSjlRdkxvWFA1bXJPaG9qT2gwMFNlSUVtR0o0QVhyQ1Y3LWx4cHJLWGRsdjFvckNfTEltQ2Vtd3VSSzJsT181VldTNGVCMjdlWV9jcW90ODdQV0hjZmFrVEpkcmVRMlVIMVFTejl3UWVLZEo0QlRrbk54N1VKcHBrYlJMM0U1MHVUUjRjQUp1?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNeWxlVmdhaklhazI5R3RJZUFvZDR2Z1dZenBlLXVDc0F3YUVmYW82aUhKZWo4RFBuRXJmT1hIV1BnYWJuOGhodW5DM3FLdFU5dWdaZy1TWFAtX0lpaHAyRnlob0ZBUVB4VDV3TmdwektDbWxSTHFVU0FrV2xJamFQSzVtSkpnYWtvMVlwYmxpcTFnVThrWDZUeFgxNTM5ekxhRndUcnBWQ0pSejdHZ1E?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOdXlBdUh0ZlFGWTlaYkdMSEduRzBzUFdLemhPeVZ0bkpEanVadkVrcjNCTjhoODZOTWpJUzYzN3JRX1JKRkNGbndiN25zUVp1SnRsZ05pWmhvM1NMYWNqT2FhT1hqVzFkbnZCR25qN3hqeWpQM1pZcjVoRUFBejhmT3BHc1JCbFNfMTBoejhUYzVSME9zWWNkMUxxVU4?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQNGJZSzFuS282VC02R1ZGUWQ5SDRQQTZnZEZtanYweE5acHJVSnRGTjhCSVFjbU1wQ0xnaXRKMTlzaE1OUWFfc1paNHF0R0NBa0lXUll2ODZpTndzdkRsUDdaaFZDOEMwTm52UWVsNDJuTm1LaTI3TEVaQXFyRHJFeThkMllYTDNud05fMlRBRUc2MzU1SzVaag?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOT1c2NU9NV0ZkVUttblV1VVB3eDhhV0oyanJZaVJvYThkNU5QcGt6SWNBRWFSblNzaWtVNk4tUG96VXd0Skl0R3FsQldyTHVHNHZKM2UtbTZNUC0wRTg4UjgtTXVnX0dzXzFZdlpYOVFmV3lieGZJQ2lJeXJBckIwTUFpeWJpdVNqbXgyQnhYbXpkeVk2ZjJWRWFSRVctcVpkWWRLMDhCYVBxd1N4anZyZFd3d3JBWHQ3cnFEMW1KTGd6RWRD0gHKAUFVX3lxTE9rS3JldWpRUGtCRUNmTF9PYTA3MjdxS1YxRVphSUl6WFdKb1RRSUZWU0MxeThTeXY4Tm5qSTFFbTJ0a3RmZXdFMGJYbGVMMDdrSU1CTFdzUldramdmS3ZYRmJ1STE1REVPSUdMd18ySGJuUkJmalU5RF9adC12ZVV4eUxBOWVUby1YS29LRm5pWWdUblNDOHVHZ1hRUlVfQVJlZDFIOUNNMmNMZEVpTjNESTU1V3A3STBuRHRlYU5YYlNxejlsclJkTWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
