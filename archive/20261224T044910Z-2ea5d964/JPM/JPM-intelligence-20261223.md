# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-23**
- Market data as_of: **2026-12-23**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-23**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-24T04:51:42.221104+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 18, 'rule': 1, 'ai': 15, 'unknown': 0, 'irrelevant': 2})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **5** exact headline/source/date matches; prior report **20261222T052816Z-39fa3f65/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 18 unique headlines; 9 named publishers; 3 exact duplicates; 18 HTTPS source links; largest publisher share 27.78%; oldest publication 2026-12-16

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 308.9900 |
| Return 1D (%) | 0.4845 |
| Return 1W (%) | 5.8149 |
| Return 1M (%) | -2.4222 |
| Return YTD (%) | -2.2590 |
| Return 1Y (%) | -3.3716 |
| Annualized volatility (%) | 22.7290 |
| Beta vs SPY | 0.7754 |
| Max drawdown (%) | -20.0781 |
| Sharpe (rf=0) | -0.0380 |
| Downside deviation (rf=0, %) | 16.6767 |
| Sortino (rf=0) | -0.0518 |
| Historical VaR 95% (1D, %) | 2.5031 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5404 |
| Tracking error vs SPY (%) | 19.4530 |
| P/E (trailing) | 13.02 |
| P/B | 2.34 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 12.07 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 324.9468 |
| Close vs MA50 (%) | -4.9106 |
| MA200 | 324.1434 |
| Close vs MA200 (%) | -4.6749 |
| RSI (14, Wilder) | 45.9290 |
| MACD (12,26) | -6.4695 |
| MACD signal (9) | -7.5861 |
| MACD histogram | 1.1166 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 309, 'SPY': 309}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 308.9900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.4845 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 5.8149 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.4222 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -2.2590 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -3.3716 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.7290 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6767 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0518 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5404 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.4530 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7754 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0380 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 12.0693 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 13.0211 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 45.9290 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 1.1166 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -4.9106 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -4.6749 -> Slightly below the moving-average trend level.

## TAILWINDS

### Jamie Dimon Reportedly Says JPMorgan Chase Is Targeting Post-Quantum Encryption By July 2027
- Summary: JPM plans post-quantum encryption rollout by July 2027, signaling future-proofing strategy.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNcmN0Q3UxSVZ6dGREMk1jZnUyYnJWMjFkejNCUUx0VGRfbENyZGt1X2l5alhxcUtiTW5NZjdqRF9zVVlsa2luOVIwWnRBVTgycF84VGRRdFB3c2MxSHo5VWk5UjNEcE9XdjM0LTZFTlhlek5oVmR3bk9HRVlzT1Bhd25USHFoa1Z4ZFNNWEFvR2VVQ3FXR01QV2tEemgtZGlKRVE?oc=5>

### JPMorgan Chase & Co. (JPM) is Attracting Investor Attention: Here is What You Should Know
- Summary: Investor focus on JPM signals confidence in its prospects.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQUU5mODE5YzJkTW1LVk5zUmJEcjV0bndiOElVUnVXQ1hpVFdGYlFnVlZKOE5qRWZBeDg1QUJCb0Y3Vk0wRzE2Q2ROV0ZtVTZuclVHYUNMZERfeF9NTjExblJjTDRsSm9WVmFzcVRxb3c5TGl0UE1aWk9MMlM5NFpyeFVUa0dabVF5S1k2U25sMnpsNFgxWkJ6TVFOTDVfQQ?oc=5>

### JPMorgan Chase's Preferred Stock Series EE Yield Pushes Past 7%
- Summary: Preferred stock yield surpasses 7%, boosting income appeal.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPU0h2QkhldHJ3SHlNZ0d1U0IwWGlHeWw2ZTl6QXpxZTZaNFdTTkNadUZ5SVFxX2liQ0VqMFJYSUtZOXFBX2paRU1uN1FfQWswTkYwdGtITFJWXzluVkZBZkFTSzFydVh3RmRIUU96SVN0aG1ER09PVi1RY0ZJLVVmR2kxcm1OZFU2dWpRR2hRY0E0dk1RdTB6ZA?oc=5>

### JPMorgan Chase (JPM) Stock Still Looks Reasonable Despite Its 119% Run
- Summary: Valuation remains reasonable despite strong share rally.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxNUW5TdDhDMWo2UmVNT3BEU3JNaFBjQmlCUzlWLXhITUQ5bWJuc0w0Y0l1cFlvVEZ3cDJvMEx4NnFXNWQ2LWRwMWhYanZPU1ZrUGZpeFlZRGItSWZBa3VON2cxbHNtRGhlZUxaMmhkQUVQYm9Da2pqNHdvVWNNN0FDX3kzQXRkeTZNT2w5bXd4NllxVWdkSW9VeGVLRQ?oc=5>

### Is Quantum Encryption Push Altering The Investment Case For JPMorgan Chase (JPM)?
- Summary: Quantum encryption could enhance JPM's security offerings, potentially boosting investor confidence.
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiWEFVX3lxTE9MX3ZZSXJKeXNKc1RuaXdqMUE5TXJzeWwwRFRlam5UbFdkeGZza0N4RUFjNVBIdXZXSHcwRGNQaW1TX2dWSmtpdlFLWnNueUV0MjhfV3M0ajk?oc=5>

### JPMorgan Chase Series GG Preferreds: Attractive Income From A Strong Credit Profile
- Summary: Preferreds offer steady income, reflecting JPM's robust credit standing.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxNekdPMDEwLThCVTJ4amZTazBXQ3ZYdi1wSFVweDFMYm5PT3lHSHF2ZG9WZ0p1T3JfWEUyQ2NhVzZCVG9NbjBEOFlBRVAyTVFsMUJMMkd2cTN1dWZqNVBuUXdLNnUzRjh5UlpqMzJsZXI3clFCZ201TFNOb3M2SjRKUzNZbFBoTEFIWk1Oa1d5Tm1idXF6NWhhTk1ONThKZFNteFJkR2lXWmVlVHNBQWM4ZGJoTUtFbzNYeUk3TVVVR2c?oc=5>

## HEADWINDS

### JPMorgan Chase (JPM) Up 3.0% and Still Undervalued
- Summary: Stock rose 3%, yet analysts view it as undervalued, indicating potential upside.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5>

### JPMorgan's death cross arrives just as shares bounce (JPM)
- Summary: Technical death cross signals potential downside.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.75
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxPV2REVWpjUU9LSjFuYzRBRDc4YkxxTGwyVGpiR2twUHZ3dlc1LTRuSlpVdklWUm1jVVVBTm12SkMwc0xxbG5RVHZnbkpaQjQ0ejVmOEFhYzlaU2xRV3NQenJicS14bldtQUNINUZlTjE2ZzJjWW1WWGZHdy11ZzUxUzQwLWpsV19ydVpmQ2ozTy1JWlk?oc=5>

### JPMorgan Chase (JPM) Keeps 4.5% Capital Surcharge For 2027 Under Fed Cap
- Summary: Regulatory surcharge increases JPM's cost base for 2027.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNd183YTFGZUtscnNRVTk3d1c3NnVaNDZsVlJoc0Z2VGFmMzcwMjdlZ0pZekk3VXdKem5aREhMWHFZQUFLcmQ2eHFqZjE4c2xROU80Rmc1UlZFNXhFU1dZOUwybzJyRUtJY1JxSXZybUJ0ak02ei1WTHQtdkdLX1BBNVVJakc0NGpSNk9NRlFTVzVabmpUTVNGQlhxb0hBLUhtcnNLMFNiM0h4cXphU2FJTzgzXzJiSER4bWFqdm5yVzdqaUlYR0HSAcsBQVVfeXFMUDZZUGNmM3JVc3d3WG9vOUU3N1VvNG1jVG1WY2Z3cDhPLXNhd252YjAyMVlWSklfV014cUhuYVJDM2VjdTNiNkptSU5Tc0E3TUJ4UmpnUE9yLWM3MnR2Q1hsNVNSY2FkeGhNaDNaejZRektjdG5MYXpWS05FTm1xTGlyUUdpRmJfLTU3WFUweUVyTGlmMXFrbTJVUlR4cmdGWU1DSWJPVENkQ25nNUI3aHNUazFiRzMzbkhqY1ExcFF4RUhxd2FSWmN6MVU?oc=5>

### Fed maintains 2027 GSIB surcharges for JPMorgan, BofA at 2026 levels (JPM)
- Summary: Surcharge retention adds to JPM's regulatory expenses.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQT0FkamFBOUNMdTJ1QkVnaHdqTXFGU2t0RmF0RXNxMC0xeGs1djVRbVBGVEVyYlpXYkVaOUt0Zk1MSkdNUC0tRElwWkJqRTRuTGRwY0JHMlhRc3Zzcm11N3dWQ1ZPZWtSM3VWZUU0T00wTXRCQjJQd1B5c2ZmNHpnX01ERTR3TEkwSXNYQktUbkxfOHc5SzVseXFrV1hOZ203NHJBOTVJdmY?oc=5>

### JPMorgan Stock Down 4.6% YTD: Is It Worth Buying for 2027?
- Summary: Stock decline signals potential valuation concerns for investors.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxQRDRkT1huaVh6dGlydUhTTG9aZzZpdnpvWmRsM2hMeVI1SUhiVG5MalRmalVCUTlEU3NEVGNULU84ZGdNM0dUcjRVaHEyVnNsUWRlUDNLa2VTOUY3S0ljX3BrV2FPeWMwNHAxbnF0YTJlLUFtMlZ1eDFPbjdOemhzYl82Y2pZbG9iRFhEdmtXaVlWQTNBTnlNb2NfUHJPQ3Bjc0NOT2ZwRzlCQzdtcjAwSw?oc=5>

## CATALYSTS

### JPMorgan Chase Confirms 2026 Earnings Call for Jan. 14
- Summary: JPMorgan Chase Confirms 2026 Earnings Call for Jan. 14
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxPSzhFdkdDVm1VQksySTRHTGVhYU81bmNQM0UyMDdfX2MtQ05IS2hQMjVJNlJ0SlgxRHVvTHlwejhPNmpuVGo0OE9tMmI5eEtINjJ5YWZ5dUJLb09HUENidEFxZ2VrMkE2NWl1cnZwcTZNaXAzdXMzSWxrMDFrVS1RWldCWE5HMFY3YmF3SzdYM1FjYUtQOFNRbUNDNDdTVVdVT2ZtWEphMXZJTnhibFNTYkJJanFrN3RobWRIUA?oc=5>

### JPMorgan Forecasts $140 Billion Of Stock Buying Into Year’s End
- Summary: JPMorgan projects $140B in stock purchases by year-end, signaling confidence in its valuation and a bullish stance on future earnings.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5>

### JPM & BAC Get Capital Relief: Can Shareholder Returns Improve?
- Summary: JPM and BAC receive capital relief, potentially boosting shareholder returns.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxPZzhTWjdsU3BJMENYQmhkLU5hUFNtZ1FVS2t3TXBJckZEN1BsZWhDX1Jqb29tQzNXYmcza3hjWjhkWDBpMmEyNEkzSlh0R3RkYi03OW5neHJEOTJXNW5JcXhrMTRDNzhNdU5pZ1E1WlBEb0ZmLVI0SlhrZVFrUUhWSFBJUk1DNk5Fc2hYREFwWGZWbFdwdnpQd0dqVG5SMFpKd2pHdkNiR2k2ZVZRdGNzczVldGk?oc=5>

### JPMorgan Chase (JPM) Opens Kinexys To Japanese Banks For 24 7 Payments
- Summary: JPM launches Kinexys platform for 24/7 payments to Japanese banks.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNRnpqay0xYUpZT1FKcDVsclJMN1c0bjRsYkY3N1R1TUxRWGNYdW5yTjZYdGZJR3Atdmh4R3d4LXhKYXpYVjg1MG9ld0Nrdl8yNEY2QzdUS1ZybTJwUGdyMFRVNXRlcnRyY3JvU3R2Zi1UNDZjWDRTV0FfM0RCVDhZVXZmSFdrN0tzQVhENWRKdnQ2ZWUwdUNqamVVd1daYWJBTjZLQTRTMGlRRVFmd3A3Q0xLRUF5UG5ZanZNbXJuT1dWUUZY0gHKAUFVX3lxTE1hUEhfRXBKN3FzUEw1Zzd4Sms5bi1KZGx0ejViSnhlenZNQ2RURVBXUzNTTV8xNzN3ZVBQYjVHWkRTb0lnaExoX3RrR0xLWlNIYlc3bFYzMm9jWDJaZV9ERVRQa0ZES1lkcDNHblBYeUpjZjZQdXBIVFZ1b2t1NlJ6UGctSzFKMmhZaUJidUxzRTY5X0g5SnV1amJqX0x3cF85UmVjci1zY0JwNWQzSHBPNGM1dTZJNy11U0x6RGlZRmtQNl9fcWdoVnc?oc=5>

## RISKS

### How Cybersecurity Risks At JPMorgan Chase (JPM) Have Changed Its Investment Story
- Summary: Elevated cyber risks may increase operational costs and affect investment strategy.
- Date: 2026-12-16 | Impact: high | Horizon: medium | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPUXlPVEZYblgzdncwT0dvRDlya1I0cXFQN05LRWtpZ1lmdVNRblJ1b3dBS2FyaEZtaUxMX0s3ckZxVzF5Q3NNbjhJSnNlTVdIeHg3V19QaFA1LTRZZ1pWa0RLN1Z1WVVJSnN5UWx0ZDZZajVLZEZOSWlXd0ZOWklGazl2ei1hWXIxUER1RzRiNGFaSjhtMVk1UzBzOVdBd09rVXpjWG53?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **13.02** | **2.34** | **N/A** | **10.20** | **820,556,791,808.00 USD** | **-3.37** |
| BAC | 11.19 | 1.19 | N/A | 3.40 | 323,550,806,016.00 USD | -14.30 |
| C | 10.87 | 0.96 | N/A | 8.00 | 184,522,194,944.00 USD | -4.70 |
| WFC | 11.14 | 1.50 | N/A | 0.40 | 238,376,943,616.00 USD | -14.05 |

Peers fetched as_of: 2026-12-23; JPM reuses existing data (market data as_of: 2026-12-23); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-23

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 24,246,000,000.00 USD; period 2014-07-01/2014-09-30; fiscal year/reporting period 2014/Q3
- Net income (latest available single quarter): 15,305,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/19617/000162828026069523/jpm-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiogFBVV95cUxNcmN0Q3UxSVZ6dGREMk1jZnUyYnJWMjFkejNCUUx0VGRfbENyZGt1X2l5alhxcUtiTW5NZjdqRF9zVVlsa2luOVIwWnRBVTgycF84VGRRdFB3c2MxSHo5VWk5UjNEcE9XdjM0LTZFTlhlek5oVmR3bk9HRVlzT1Bhd25USHFoa1Z4ZFNNWEFvR2VVQ3FXR01QV2tEemgtZGlKRVE?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQUU5mODE5YzJkTW1LVk5zUmJEcjV0bndiOElVUnVXQ1hpVFdGYlFnVlZKOE5qRWZBeDg1QUJCb0Y3Vk0wRzE2Q2ROV0ZtVTZuclVHYUNMZERfeF9NTjExblJjTDRsSm9WVmFzcVRxb3c5TGl0UE1aWk9MMlM5NFpyeFVUa0dabVF5S1k2U25sMnpsNFgxWkJ6TVFOTDVfQQ?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPU0h2QkhldHJ3SHlNZ0d1U0IwWGlHeWw2ZTl6QXpxZTZaNFdTTkNadUZ5SVFxX2liQ0VqMFJYSUtZOXFBX2paRU1uN1FfQWswTkYwdGtITFJWXzluVkZBZkFTSzFydVh3RmRIUU96SVN0aG1ER09PVi1RY0ZJLVVmR2kxcm1OZFU2dWpRR2hRY0E0dk1RdTB6ZA?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxNUW5TdDhDMWo2UmVNT3BEU3JNaFBjQmlCUzlWLXhITUQ5bWJuc0w0Y0l1cFlvVEZ3cDJvMEx4NnFXNWQ2LWRwMWhYanZPU1ZrUGZpeFlZRGItSWZBa3VON2cxbHNtRGhlZUxaMmhkQUVQYm9Da2pqNHdvVWNNN0FDX3kzQXRkeTZNT2w5bXd4NllxVWdkSW9VeGVLRQ?oc=5
- https://news.google.com/rss/articles/CBMiWEFVX3lxTE9MX3ZZSXJKeXNKc1RuaXdqMUE5TXJzeWwwRFRlam5UbFdkeGZza0N4RUFjNVBIdXZXSHcwRGNQaW1TX2dWSmtpdlFLWnNueUV0MjhfV3M0ajk?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNekdPMDEwLThCVTJ4amZTazBXQ3ZYdi1wSFVweDFMYm5PT3lHSHF2ZG9WZ0p1T3JfWEUyQ2NhVzZCVG9NbjBEOFlBRVAyTVFsMUJMMkd2cTN1dWZqNVBuUXdLNnUzRjh5UlpqMzJsZXI3clFCZ201TFNOb3M2SjRKUzNZbFBoTEFIWk1Oa1d5Tm1idXF6NWhhTk1ONThKZFNteFJkR2lXWmVlVHNBQWM4ZGJoTUtFbzNYeUk3TVVVR2c?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxPV2REVWpjUU9LSjFuYzRBRDc4YkxxTGwyVGpiR2twUHZ3dlc1LTRuSlpVdklWUm1jVVVBTm12SkMwc0xxbG5RVHZnbkpaQjQ0ejVmOEFhYzlaU2xRV3NQenJicS14bldtQUNINUZlTjE2ZzJjWW1WWGZHdy11ZzUxUzQwLWpsV19ydVpmQ2ozTy1JWlk?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNd183YTFGZUtscnNRVTk3d1c3NnVaNDZsVlJoc0Z2VGFmMzcwMjdlZ0pZekk3VXdKem5aREhMWHFZQUFLcmQ2eHFqZjE4c2xROU80Rmc1UlZFNXhFU1dZOUwybzJyRUtJY1JxSXZybUJ0ak02ei1WTHQtdkdLX1BBNVVJakc0NGpSNk9NRlFTVzVabmpUTVNGQlhxb0hBLUhtcnNLMFNiM0h4cXphU2FJTzgzXzJiSER4bWFqdm5yVzdqaUlYR0HSAcsBQVVfeXFMUDZZUGNmM3JVc3d3WG9vOUU3N1VvNG1jVG1WY2Z3cDhPLXNhd252YjAyMVlWSklfV014cUhuYVJDM2VjdTNiNkptSU5Tc0E3TUJ4UmpnUE9yLWM3MnR2Q1hsNVNSY2FkeGhNaDNaejZRektjdG5MYXpWS05FTm1xTGlyUUdpRmJfLTU3WFUweUVyTGlmMXFrbTJVUlR4cmdGWU1DSWJPVENkQ25nNUI3aHNUazFiRzMzbkhqY1ExcFF4RUhxd2FSWmN6MVU?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQT0FkamFBOUNMdTJ1QkVnaHdqTXFGU2t0RmF0RXNxMC0xeGs1djVRbVBGVEVyYlpXYkVaOUt0Zk1MSkdNUC0tRElwWkJqRTRuTGRwY0JHMlhRc3Zzcm11N3dWQ1ZPZWtSM3VWZUU0T00wTXRCQjJQd1B5c2ZmNHpnX01ERTR3TEkwSXNYQktUbkxfOHc5SzVseXFrV1hOZ203NHJBOTVJdmY?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxQRDRkT1huaVh6dGlydUhTTG9aZzZpdnpvWmRsM2hMeVI1SUhiVG5MalRmalVCUTlEU3NEVGNULU84ZGdNM0dUcjRVaHEyVnNsUWRlUDNLa2VTOUY3S0ljX3BrV2FPeWMwNHAxbnF0YTJlLUFtMlZ1eDFPbjdOemhzYl82Y2pZbG9iRFhEdmtXaVlWQTNBTnlNb2NfUHJPQ3Bjc0NOT2ZwRzlCQzdtcjAwSw?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxPSzhFdkdDVm1VQksySTRHTGVhYU81bmNQM0UyMDdfX2MtQ05IS2hQMjVJNlJ0SlgxRHVvTHlwejhPNmpuVGo0OE9tMmI5eEtINjJ5YWZ5dUJLb09HUENidEFxZ2VrMkE2NWl1cnZwcTZNaXAzdXMzSWxrMDFrVS1RWldCWE5HMFY3YmF3SzdYM1FjYUtQOFNRbUNDNDdTVVdVT2ZtWEphMXZJTnhibFNTYkJJanFrN3RobWRIUA?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxPZzhTWjdsU3BJMENYQmhkLU5hUFNtZ1FVS2t3TXBJckZEN1BsZWhDX1Jqb29tQzNXYmcza3hjWjhkWDBpMmEyNEkzSlh0R3RkYi03OW5neHJEOTJXNW5JcXhrMTRDNzhNdU5pZ1E1WlBEb0ZmLVI0SlhrZVFrUUhWSFBJUk1DNk5Fc2hYREFwWGZWbFdwdnpQd0dqVG5SMFpKd2pHdkNiR2k2ZVZRdGNzczVldGk?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNRnpqay0xYUpZT1FKcDVsclJMN1c0bjRsYkY3N1R1TUxRWGNYdW5yTjZYdGZJR3Atdmh4R3d4LXhKYXpYVjg1MG9ld0Nrdl8yNEY2QzdUS1ZybTJwUGdyMFRVNXRlcnRyY3JvU3R2Zi1UNDZjWDRTV0FfM0RCVDhZVXZmSFdrN0tzQVhENWRKdnQ2ZWUwdUNqamVVd1daYWJBTjZLQTRTMGlRRVFmd3A3Q0xLRUF5UG5ZanZNbXJuT1dWUUZY0gHKAUFVX3lxTE1hUEhfRXBKN3FzUEw1Zzd4Sms5bi1KZGx0ejViSnhlenZNQ2RURVBXUzNTTV8xNzN3ZVBQYjVHWkRTb0lnaExoX3RrR0xLWlNIYlc3bFYzMm9jWDJaZV9ERVRQa0ZES1lkcDNHblBYeUpjZjZQdXBIVFZ1b2t1NlJ6UGctSzFKMmhZaUJidUxzRTY5X0g5SnV1amJqX0x3cF85UmVjci1zY0JwNWQzSHBPNGM1dTZJNy11U0x6RGlZRmtQNl9fcWdoVnc?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPUXlPVEZYblgzdncwT0dvRDlya1I0cXFQN05LRWtpZ1lmdVNRblJ1b3dBS2FyaEZtaUxMX0s3ckZxVzF5Q3NNbjhJSnNlTVdIeHg3V19QaFA1LTRZZ1pWa0RLN1Z1WVVJSnN5UWx0ZDZZajVLZEZOSWlXd0ZOWklGazl2ei1hWXIxUER1RzRiNGFaSjhtMVk1UzBzOVdBd09rVXpjWG53?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
