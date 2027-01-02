# MCK Intelligence Report

- ticker: **MCK**
- Report as_of: **2027-01-01**
- Market data as_of: **2026-12-31**
- Quant sources: https://finance.yahoo.com/quote/MCK/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MCK/key-statistics/
- AI analysis snapshot as_of: **2027-01-01**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2027-01-02T04:58:06.409989+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 11, 'rule': 2, 'ai': 6, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **7** exact headline/source/date matches; prior report **20270101T051715Z-58433a06/MCK** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 11 unique headlines; 7 named publishers; 3 exact duplicates; 11 HTTPS source links; largest publisher share 45.45%; oldest publication 2026-12-25

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1093.0000 |
| Return 1D (%) | -1.1083 |
| Return 1W (%) | 0.0128 |
| Return 1M (%) | 1.6082 |
| Return YTD (%) | 33.7624 |
| Return 1Y (%) | 33.7624 |
| Annualized volatility (%) | 31.6756 |
| Beta vs SPY | -0.2044 |
| Max drawdown (%) | -27.1691 |
| Sharpe (rf=0) | 1.0759 |
| Downside deviation (rf=0, %) | 18.0616 |
| Sortino (rf=0) | 1.8869 |
| Historical VaR 95% (1D, %) | 2.5316 |
| Historical ES 95% (1D, %) | 3.5520 |
| Correlation vs SPY | -0.1025 |
| Tracking error vs SPY (%) | 36.8639 |
| P/E (trailing) | 28.48 |
| P/B | -31.79 |
| EV/EBITDA | 18.32 |
| Revenue growth (%) | 7.60 |
| Forward P/E (estimate) | 20.80 |
| Gross margin (%) | 3.65 |
| Operating margin (%) | 1.59 |
| Return on equity (%) | N/A |
| Free cash flow yield (%) | 5.87 |
| MA50 | 1056.7117 |
| Close vs MA50 (%) | 3.4341 |
| MA200 | 894.7190 |
| Close vs MA200 (%) | 22.1613 |
| RSI (14, Wilder) | 58.3810 |
| MACD (12,26) | 12.4166 |
| MACD signal (9) | 9.5260 |
| MACD histogram | 2.8906 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MCK': 314, 'SPY': 314}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1093.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.1083 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 0.0128 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.6082 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 33.7624 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 33.7624 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 31.6756 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 18.0616 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.8869 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5316 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.5520 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: -0.1025 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 36.8639 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: -0.2044 -> Inverse market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.1691 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0759 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 20.7974 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 3.6530 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 1.5900 -> No interpretation rule is available for this metric.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 5.8661 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 28.4784 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 58.3810 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 2.8906 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.4341 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 22.1613 -> Clearly above the moving-average trend level.

## TAILWINDS

### McKesson Stock Climbs Over 33% YTD: What's Driving the Rally?
- Summary: McKesson Stock Climbs Over 33% YTD: What's Driving the Rally?
- Date: 2026-12-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxQNERKUU5rdlRsYkVrVkVpbExsSEdZLTBnb2ZOQ0NQNUxHNTRjSlUzWjlka3d2TUUxYTVzckFtY04xOXZqdUhCMGRkQnFRX1VTRV8zVDU2eWxvZEZYX0doN0tvbDJjV2xPSTZHZVhkajJzM29qeVJkbmJWekJ6OUhENHBWSkVPSkY3dzMxbzBlVkd1NklzVUpqQzNvdl9hSGlJVERiZVcwV1lvLXN1ZlFZbGlodTdqbzd0Ukg3OVhacWNRaTA3YVVRV21OTUF3UkU?oc=5>

### McKesson Corporation (MCK) is Attracting Investor Attention: Here is What You Should Know
- Summary: McKesson draws investor interest, potentially boosting confidence and valuation.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNeWxlVmdhaklhazI5R3RJZUFvZDR2Z1dZenBlLXVDc0F3YUVmYW82aUhKZWo4RFBuRXJmT1hIV1BnYWJuOGhodW5DM3FLdFU5dWdaZy1TWFAtX0lpaHAyRnlob0ZBUVB4VDV3TmdwektDbWxSTHFVU0FrV2xJamFQSzVtSkpnYWtvMVlwYmxpcTFnVThrWDZUeFgxNTM5ekxhRndUcnBWQ0pSejdHZ1E?oc=5>

## HEADWINDS

### McKesson (NYSE:MCK) Stock Slips Premarket on Last Trading Day of 2026 as Futures Fall
- Summary: McKesson (NYSE:MCK) Stock Slips Premarket on Last Trading Day of 2026 as Futures Fall
- Date: 2026-12-31 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxObjhKTTNIanVVTXljbHhRWXk2aW9GazV0R2s0a05IMFhDZF9vQlZnQ052eUJmQlVVWi1hWi1OZEloTVQtWlV0Vi1Qa0w3UjhidjJuWHQzWVBKVVZvZGlsYUxfcnptTWduaXZiWGdkZ3FZRFZ5RVJEclZOTDZocWtyWFFxbm9OTVJWRm9ZUkltTXNOU1ZIUEVDaXhyTWpDeFRtYS1pa1hqYTkxQzhsWndEMWVrQk1jVnFWc1E?oc=5>

### McKesson (MCK) Down 1.1%: GF Value $900.03 vs $1093.00
- Summary: McKesson shares fell 1.1%, indicating short-term market pressure.
- Date: 2027-01-01 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijAFBVV95cUxOX1N0QmU1N1lnVjV1YmdJTUotd1hlVzdONjJKY2dFT3MzMjNDXzdsUDJGVnRWeU9xb1VxeUZxclFnSnhyd3ktNjlYMHg5LXlGdjVFa2NrMF82cHJDVXM1MjdMY05PWWR5NTQ3TVhkbVRtby1wSmtPeU93R3BiWjRfZnJLNmxLaThCcmMwQg?oc=5>

## CATALYSTS

### McKesson (MCK) Stock May Be 43% Undervalued Despite Pharmacy Reimbursement News
- Summary: Analysts suggest McKesson stock may be undervalued amid pharmacy reimbursement updates.
- Date: 2026-12-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPZTFscXJ5WFJLQ0dyZkh4bkJ5TW5SS3hNaldsR2RHcGtVaGliRVpRcDUxTHJyYURCUU51YWdPR0Z6QU5uUk56emRDR1RqY2NwTWVtQ0laZWVRaWFMR2QwbEYzVWhKOTNLNDR5THdiLXo1VE9LM3dVRG9NRFFoOUtULTR5YXJBc0ttZ2ZFWGtmMENZRWNE?oc=5>

### McKesson (MCK) After 2027 Guidance, Does The Valuation Still Look Reasonable
- Summary: McKesson released 2027 guidance, prompting valuation reassessment. Analysts weigh growth prospects against market conditions.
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
| **MCK** | **28.48** | **-31.79** | **18.32** | **7.60** | **126,194,130,944.00 USD** | **33.76** |
| COR | 20.27 | 19.91 | 13.61 | 5.50 | 69,267,775,488.00 USD | 8.57 |
| CAH | 36.35 | -21.55 | 15.64 | 5.50 | 64,940,154,880.00 USD | 38.01 |
| CNC | 22.11 | 1.43 | 5.10 | 0.20 | 31,852,673,024.00 USD | 56.35 |

Peers fetched as_of: 2027-01-01; MCK reuses existing data (market data as_of: 2026-12-31); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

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
- Filing date: 2026-11-04
- Revenue (latest available single quarter): 29,980,000,000.00 USD; period 2011-04-01/2011-06-30; fiscal year/reporting period 2011/Q1
- Net income (latest available single quarter): 1,218,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2027/Q2
- SEC link: https://www.sec.gov/Archives/edgar/data/927653/000092765326000281/mck-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMizwFBVV95cUxQNERKUU5rdlRsYkVrVkVpbExsSEdZLTBnb2ZOQ0NQNUxHNTRjSlUzWjlka3d2TUUxYTVzckFtY04xOXZqdUhCMGRkQnFRX1VTRV8zVDU2eWxvZEZYX0doN0tvbDJjV2xPSTZHZVhkajJzM29qeVJkbmJWekJ6OUhENHBWSkVPSkY3dzMxbzBlVkd1NklzVUpqQzNvdl9hSGlJVERiZVcwV1lvLXN1ZlFZbGlodTdqbzd0Ukg3OVhacWNRaTA3YVVRV21OTUF3UkU?oc=5
- https://news.google.com/rss/articles/CBMinwFBVV95cUxPZkVhaWdkOTVaUHF1dndiVjU4UzFnbmprTkQwRWR3MVlyeGp3TGVGWlZra0lGNmI4OXV4amgtVS1lalBraVRtQ2Y5Q2RrTUQ1MXlrY3phcGZqd09aSUNXX3ZoemdCMUFwVUtGdGwtZzVmbjMyNG9ZLXh0Q1RLeGdCc3NpazVBUW5qVnVVYWpScVYtY0g0N1ZBNEx5bU1wVHM?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNeWxlVmdhaklhazI5R3RJZUFvZDR2Z1dZenBlLXVDc0F3YUVmYW82aUhKZWo4RFBuRXJmT1hIV1BnYWJuOGhodW5DM3FLdFU5dWdaZy1TWFAtX0lpaHAyRnlob0ZBUVB4VDV3TmdwektDbWxSTHFVU0FrV2xJamFQSzVtSkpnYWtvMVlwYmxpcTFnVThrWDZUeFgxNTM5ekxhRndUcnBWQ0pSejdHZ1E?oc=5
- https://news.google.com/rss/articles/CBMi9AFBVV95cUxQX1FFdXNoNVFWVW1hcXk2cVhPNmNTcUFKN2ZWa1NIdTgtN1JfWFc5cE0xTDhfN2Q2ejR3TjZuaktoVnJ4djFHU2R5ZVB0TnZFZUJIanlZZl9tV3BETm80eDBlMnc4Ym52ekVtdmRXSjlRdkxvWFA1bXJPaG9qT2gwMFNlSUVtR0o0QVhyQ1Y3LWx4cHJLWGRsdjFvckNfTEltQ2Vtd3VSSzJsT181VldTNGVCMjdlWV9jcW90ODdQV0hjZmFrVEpkcmVRMlVIMVFTejl3UWVLZEo0QlRrbk54N1VKcHBrYlJMM0U1MHVUUjRjQUp1?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxObjhKTTNIanVVTXljbHhRWXk2aW9GazV0R2s0a05IMFhDZF9vQlZnQ052eUJmQlVVWi1hWi1OZEloTVQtWlV0Vi1Qa0w3UjhidjJuWHQzWVBKVVZvZGlsYUxfcnptTWduaXZiWGdkZ3FZRFZ5RVJEclZOTDZocWtyWFFxbm9OTVJWRm9ZUkltTXNOU1ZIUEVDaXhyTWpDeFRtYS1pa1hqYTkxQzhsWndEMWVrQk1jVnFWc1E?oc=5
- https://news.google.com/rss/articles/CBMijAFBVV95cUxOX1N0QmU1N1lnVjV1YmdJTUotd1hlVzdONjJKY2dFT3MzMjNDXzdsUDJGVnRWeU9xb1VxeUZxclFnSnhyd3ktNjlYMHg5LXlGdjVFa2NrMF82cHJDVXM1MjdMY05PWWR5NTQ3TVhkbVRtby1wSmtPeU93R3BiWjRfZnJLNmxLaThCcmMwQg?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPZTFscXJ5WFJLQ0dyZkh4bkJ5TW5SS3hNaldsR2RHcGtVaGliRVpRcDUxTHJyYURCUU51YWdPR0Z6QU5uUk56emRDR1RqY2NwTWVtQ0laZWVRaWFMR2QwbEYzVWhKOTNLNDR5THdiLXo1VE9LM3dVRG9NRFFoOUtULTR5YXJBc0ttZ2ZFWGtmMENZRWNE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOdXlBdUh0ZlFGWTlaYkdMSEduRzBzUFdLemhPeVZ0bkpEanVadkVrcjNCTjhoODZOTWpJUzYzN3JRX1JKRkNGbndiN25zUVp1SnRsZ05pWmhvM1NMYWNqT2FhT1hqVzFkbnZCR25qN3hqeWpQM1pZcjVoRUFBejhmT3BHc1JCbFNfMTBoejhUYzVSME9zWWNkMUxxVU4?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxQNGJZSzFuS282VC02R1ZGUWQ5SDRQQTZnZEZtanYweE5acHJVSnRGTjhCSVFjbU1wQ0xnaXRKMTlzaE1OUWFfc1paNHF0R0NBa0lXUll2ODZpTndzdkRsUDdaaFZDOEMwTm52UWVsNDJuTm1LaTI3TEVaQXFyRHJFeThkMllYTDNud05fMlRBRUc2MzU1SzVaag?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxOT1c2NU9NV0ZkVUttblV1VVB3eDhhV0oyanJZaVJvYThkNU5QcGt6SWNBRWFSblNzaWtVNk4tUG96VXd0Skl0R3FsQldyTHVHNHZKM2UtbTZNUC0wRTg4UjgtTXVnX0dzXzFZdlpYOVFmV3lieGZJQ2lJeXJBckIwTUFpeWJpdVNqbXgyQnhYbXpkeVk2ZjJWRWFSRVctcVpkWWRLMDhCYVBxd1N4anZyZFd3d3JBWHQ3cnFEMW1KTGd6RWRD0gHKAUFVX3lxTE9rS3JldWpRUGtCRUNmTF9PYTA3MjdxS1YxRVphSUl6WFdKb1RRSUZWU0MxeThTeXY4Tm5qSTFFbTJ0a3RmZXdFMGJYbGVMMDdrSU1CTFdzUldramdmS3ZYRmJ1STE1REVPSUdMd18ySGJuUkJmalU5RF9adC12ZVV4eUxBOWVUby1YS29LRm5pWWdUblNDOHVHZ1hRUlVfQVJlZDFIOUNNMmNMZEVpTjNESTU1V3A3STBuRHRlYU5YYlNxejlsclJkTWc?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
