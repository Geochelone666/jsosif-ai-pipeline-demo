# MSFT Intelligence Report

- ticker: **MSFT**
- Report as_of: **2026-12-20**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/MSFT/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/MSFT/key-statistics/
- AI analysis snapshot as_of: **2026-12-20**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-21T04:09:03.332952+00:00**
- AI status: **Partial: 2 headlines remain unclassified and excluded from research conclusions**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 4, 'ai': 13, 'unknown': 2, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261220T033421Z-fda1d68b/MSFT** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 16 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 452.1500 |
| Return 1D (%) | 2.9485 |
| Return 1W (%) | 2.7824 |
| Return 1M (%) | -10.8730 |
| Return YTD (%) | -5.7323 |
| Return 1Y (%) | -5.8024 |
| Annualized volatility (%) | 35.2029 |
| Beta vs SPY | 0.9699 |
| Max drawdown (%) | -27.3798 |
| Sharpe (rf=0) | 0.0023 |
| Downside deviation (rf=0, %) | 22.8376 |
| Sortino (rf=0) | 0.0035 |
| Historical VaR 95% (1D, %) | 3.1721 |
| Historical ES 95% (1D, %) | 4.2637 |
| Correlation vs SPY | 0.4366 |
| Tracking error vs SPY (%) | 31.6741 |
| P/E (trailing) | 23.60 |
| P/B | 7.14 |
| EV/EBITDA | 16.66 |
| Revenue growth (%) | 18.80 |
| Forward P/E (estimate) | 18.66 |
| Gross margin (%) | 67.66 |
| Operating margin (%) | 47.10 |
| Return on equity (%) | 34.22 |
| Free cash flow yield (%) | 0.09 |
| MA50 | 501.2402 |
| Close vs MA50 (%) | -9.7937 |
| MA200 | 447.9498 |
| Close vs MA200 (%) | 0.9377 |
| RSI (14, Wilder) | 43.2305 |
| MACD (12,26) | -19.5177 |
| MACD signal (9) | -18.6956 |
| MACD histogram | -0.8221 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'MSFT': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 452.1500 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 2.9485 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 2.7824 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -10.8730 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -5.7323 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.8024 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 35.2029 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 22.8376 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.0035 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1721 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 4.2637 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4366 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 31.6741 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.9699 -> Broadly tracks market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -27.3798 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.0023 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.6624 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 67.6570 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 47.1040 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 34.2210 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.0892 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.5986 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 43.2305 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.8221 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -9.7937 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 0.9377 -> Slightly above the moving-average trend level.

## TAILWINDS

### Microsoft Stock Named Top Large-Cap Pick For 2027
- Summary: Microsoft Stock Named Top Large-Cap Pick For 2027
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOUzJUaXhsTXZpOFZISk50T2tELWRlZmp0UmhiRklzNUY3SzMzb3BjOW1iSnRvOWtkMUVwbndvNlpsbHlQYzRZY3JMdEw1aTVzQzVGYXdoUElyTlJ6M3lhS3hsUHlkZ01rTDZvQzJ2N2dTVXl6dnJhNjNVblJCV0FPSXAzTXdFajBMajJVd0NMQ21UbTVzOXJB?oc=5>

### Microsoft (MSFT) Stock Looks Reasonable After A 44% Cash Flow Gap
- Summary: Microsoft’s stock appears fair after a 44% cash flow shortfall, suggesting potential upside.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxPWlNBdTE4d3Z1d1FSRi0tVjVpTTROQ1YxLVRDQzVFQTRRUjFZOEFRcC0tSU1yRnVtZjNGVG92Wi1KdXhyeG45czNzQ25FLWNOTVpFbi1GNjMxZGQ1eUJiR3liR21tR1E3TDlUdTdZQlQ3ZjE2NmZsMUFXZ01kRVVWMkI0RXVBdFQ0TjZWRVZSbGtRZzRNdW8tTm1iS3hhNHdVVUtjWA?oc=5>

### Microsoft: Buy The 24% Price Dip (NASDAQ:MSFT)
- Summary: Recommends buying MSFT shares after a 24% price decline, indicating a buying opportunity.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxQTXdhSGRrX1U2RXFrcWhFVllLRDdKVUpHY1U2cldlRWdpUlFXQzZnd2M5ZF9IWU1Eem5fX3paMmN3YmFCVlphLWdBb2VDYzlManF4RFVOblIyaUtOa0JHZjJSb2RIMmtFbkY4QXMtdlBSUzFNVmI0V3poLWVPZ3dYVVpkVktEdw?oc=5>

### MSFT Stock In 2027: Is A Rebound To $625 Realistic?
- Summary: Questions if MSFT can reach $625 by 2027, implying a bullish outlook.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxNaUZQOUtEalZDT05RZkpVdDFycGZESzNaUWF6cTdYMUcyODZpcHJFSmxHU0tVTzU1NTJuM2pFNG1fZ2JsWGUybG5lV25MaGdkcVNTOXY1dUpsYk1GWWlIZk1kcGV5ZUxtZFdQVk5VMG13dWdiR1hDZUtteWRyU2wzdmhWQzl5MURsSERLbVdjVTZLRFloNUEyMXpUdjhSRWp4TUNlTHdjbUNySG1USmc?oc=5>

### Prediction: Microsoft’s AI Business Could Become a Major Earnings Driver by 2027
- Summary: Forecasts Microsoft’s AI segment becoming a key earnings source by 2027.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNZkFheWVsanp1NDdHUFBWRlpwWGtJUDY5MGk0SUlkZGI5Y29XMnB2dDFVemJQY0RBWXY3X2FKdjNoQllzeDljVVQ0ZXhyNjJEcUgtZTZyR0tNbDROdFk3VWZyNHl0OWgyZTFXUldTdktPb2ljYVRZeVdiLThiSkhYRUoxcnh0QXRUNTdtSGc5b1h2S1JRd2Z4NUtoeEIwRFhDdXQ4Q3FoVVk0eUpUTEJnUWhneDMwS1VGU1NfaGthYw?oc=5>

### Buy Microsoft Stock (MSFT) for Long-Term Growth, Says Citigroup
- Summary: Citigroup recommends buying MSFT for long-term growth.
- Date: 2026-12-18 | Impact: medium | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxNRVRtYmltWWI2SzA1X2JkeFNvRERmc0pwVnoxdUFXVnBOakFhZzBPU1BLZGV0VEdxRVRZcmlmX2ZrdUkta3BRSGpPZVFkN2RocVBJOTRsekpFUjNVMWwzRU1zeWJIUEdfeUVjVG9VSThJVTYzR3EwcEJmZk5IODRxem5aV3FZd0NYWWhlRi1PYk1ZVjRj?oc=5>

## HEADWINDS

### MSFT Stock Down 19%: Citi $650, OpenAI & $33B News
- Summary: MSFT Stock Down 19%: Citi $650, OpenAI & $33B News
- Date: 2026-12-20 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9CTDNBQVlRWmVTbmJqcnpZVHVrTEdMRm1Kc0FwV3g1U3JXcWZ0N1JWZk1NZGVVTVBwYnNSMG44d1VkYUd5M0pwVGN1eHpFOEhSR2lkRnliemZ5SXRhaW9vNUxyUGVkazg?oc=5>

### Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Summary: Microsoft Stock Has Finished Lower in Only 10 Calendar Years. With 2026 Set to Be the 11th, History Says What Usually Came Next.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi_AFBVV95cUxPWkhSNHJjYTZzQ21kdXp6ejBVS3JTY3RxckJMRmp6MEVoaTdPUEIwUzhESHY4ZmdIWkRJQUdhMzB5TkhHWW5LbjlVUUU2bFJPdmtMZXV1MVJEZmwzNVdlQnZpXy1uQURyRnhTd0x6NGNjU0RrN3BNVm1LX0NJSlpIUzZtVU5yU0ZUZVk5cS14RzF5ZjFGQmpfV3dicEhxTkwydFU4eUtjV01pY3cxbGdBYURjc3dyMllVUVFxTHpWZlFaV0tfSmxpdEJPeC1mVm5XZHVXZFpVeENKWXVzNXhLVXNnV3lDN0hMa2FQbUpOTnhjXzY2LTV0QmFpc1Y?oc=5>

### Microsoft (MSFT) Stock May Be 44% Undervalued On Cyberattack Fallout
- Summary: MSFT may be undervalued due to cyberattack fallout.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOS0pzVFFkU1JjdFNOZVZHb1E2MHBySjdNZ2w0ZnhFUnVkcVVoSlppcmJZczhDeHJZRmVSaXdMdEU4NG0tS3JPNk5pd0V0bGFVZlRyS0c3RzV4Y1ByX2cyallzS0N3RjZCVnR3emlHMFJHVXNpeGpyVm5jcUQ1MkhLaWc3ellFYVVMUW83Y0N1Q2x6VHFsZi1KRVlNcTJvcmtFVFZQV0xReTVzYlprTzhVOWF0Rzh4TUlucEI4NnlCVEZGY3ZQelJF0gHMAUFVX3lxTE9fc1ZtR0pyRlBzXzEwQk83RFlVUDZCbzNFLUhuRXNaNWxxYjdVU0NvSngtT1R4YkxpTWdKUW9OeUFJRnBMXzhpMkQ1bi1USzNFenhGc19xQjFxN3N1S2lTTEpQWDhRdklDeWJZdE52eEJueW4yb21hdjVwZWNrN2t3TVEwZ09uUEM2X0xITGVncExqMGtrb0Y1MDJUREJlTnJFdlFwc09zQlRfTzV0ZXplVVRUd0RjdjFJeDVhRjcyRDFnSWN4amtnWTJrXw?oc=5>

## CATALYSTS

### MSFT Stock: JPMorgan Adds Microsoft to Analyst Focus List With $625 Price Target
- Summary: MSFT Stock: JPMorgan Adds Microsoft to Analyst Focus List With $625 Price Target
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQdXhYXzZnOFhyWlRPY0Q2NExNN00xZ2dPUGJMdm82UVlUY2tTc3ZnSWo2blczRWNwYkh2MGlMSzNuZGw1eDVSbVdzVC13aHFrTUVxZXNoVTdYcW8xcnVZYjBOWTlZZDR4N3p1SHV3OXJQX3NKMFc4T0NucUxzdjhPazEyMEtHaWQzaVV2UXVHZVM1QmRvczhodzJGYUVPUzlMUGROaFJERFMwZmZpMjM0MWZXVjUzenhrc0HSAb8BQVVfeXFMT1dtUk54enVfTThWX2FKemxOS3NqN2g5TmdHc19vdlc1QzY5MjM2M2JTSkVEbGFFYVcyY2ljQUxGOUtqSjRzdE5UWU1yMkEzS1FTR2Nfc05va0RPVXU0WVNySEhPRkthZmJMY0lsUDhzdlVHWXQ3cEphSFBUMzJnN3BnQnA4MUtBUlM3MXZuTWRZWjB5N09wOW11OXI0djctQUdOT3YxS3RtQlBGODRQYUNtWVlUNkdfYUdmQ0tYZ2s?oc=5>

### Microsoft (MSFT) Stock Moves -1.30%: What You Should Know
- Summary: Microsoft shares fell 1.3% amid market volatility.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5>

### Microsoft: A Strong Buy With A Particularly Attractive Risk-Reward Profile (Rating Upgrade)
- Summary: Analyst upgrades Microsoft to strong buy.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitAFBVV95cUxQN3NyejRJMnZFWnBnWm1PdDd0dGRRN19TdTB6U1JlMHczVklmME1DcE93SUVaSm96MXJ3UUZhQm1SVDF5WjhRWVJsRmJ2eDRtMlJEMTFnZFdmTUZQeDUzRkQ5ckxEcnkyYWdsOW5IeTliTVRKRThzZFlQYndGU3h0QktvaVZJak1uVWFFSERlMUIzVEtGaHdmTGpJOVh3MDNWQlI1eDdIMHoweWFpWldkVmtFM0o?oc=5>

### Microsoft faces near-term risk on M365 growth, but well-positioned for long term: Citi
- Summary: Citi highlights near-term M365 growth risk.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxOaW1HMHZOWHhNalAyRjdvM2w5d0w2UUFuUXBlZnZpSUJvLUhHYml0My1iLUU4VG9yXzhnMUJHN1l3VFp5TFA2SlNseE5McEEweUFHbjlKNG9HZmNaNWR3cXQ1bVViblNTSkdnQmlDZ1B0Umo3RW9IR01GSnFvbkJMTks1dEJfWXlQSzk0UEplajdnTGlCWmM0eXhBMkNMdW5kMGJWdXlPVk95aUU2eHJwVF9SdDFUSmh4WFdjY1gtaw?oc=5>

### Microsoft Stock At $422: Can Your Money Wait Years?
- Summary: Discussion on holding Microsoft shares at $422.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirgFBVV95cUxOcEg0NHlhSERTYVJSLVE5V19BZnFmR0RTaXZXRGFoTHB3aHQ4azNtVHkyQnZUVXZlTVZ5VzBILUJIWlhPX2l4cXlPWGE1cGE0RFVyZnVRSFVnRnR3QTB4dDNxRmpUbHZtNDdHUEtpWEtXYWhfalZVV1ppUVVMM1hsbzdtSXlwRkRIeFR4cWsxcEk4czdheXJGOF9jbm1jU0g5MzZwUHRuY1JOS3Y3d3c?oc=5>

### Microsoft (MSFT) Stock Price Target 2026 & Analyst Forecast
- Summary: Analyst forecast for 2026 price target.
- Date: 2026-12-19 | Impact: low | Horizon: long | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiXkFVX3lxTE9xOS1QUGhibmlsdHNZdzlKUnVLb3MzLU5aZWVwOFltczhRcGRlWDZnMF9QS2RSLV9ZU05FTTVhUUJISU43MnBic19WTHlKV1pPR29NM0tIeTdOU0d2d1E?oc=5>

## RISKS

### Microsoft Stock Called Oversold After Service Outages
- Summary: Service outages led to oversold sentiment on MSFT stock.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5>

### Microsoft Stock Just Fell 20% From Its Record High for the 15th Time Since 1986. History Says What Came Next.
- Summary: Recent 20% drop from record high indicates market volatility.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQc19IaE9pNkwydDc1NHF2UDBvakppVGdlYk1XZGFHa2xyazk3V3N5NlVUbmFBa0JHdUc3VGpUdVM3U0hlMzVBMEg1WnJ3dV9JeHE1cHdfRFJfczU1b3RPb1BYR2puWnNRdEJMbWlrZ0Z0X2R2R3A1RmFYeUNFRXp3eWN2V0tIRDg3c2RUZF9qWnhaS1A3MjNNOXBSWUVCaThYQ3hkMi1HODZZM3lNZnlKZy1QY1BCdlNxcXdF?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **MSFT** | **23.60** | **7.14** | **16.66** | **18.80** | **3,357,753,737,216.00 USD** | **-5.80** |
| ORCL | 20.49 | 4.96 | 13.54 | 37.60 | 378,177,781,760.00 USD | -32.19 |
| GOOGL | 14.61 | 5.27 | 18.20 | 24.70 | 3,472,931,946,496.00 USD | -6.35 |
| AMZN | 21.37 | 4.66 | 16.60 | 12.10 | 2,858,777,575,424.00 USD | 16.59 |

Peers fetched as_of: 2026-12-20; MSFT reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-28
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-20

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

- https://news.google.com/rss/articles/CBMilwFBVV95cUxOUzJUaXhsTXZpOFZISk50T2tELWRlZmp0UmhiRklzNUY3SzMzb3BjOW1iSnRvOWtkMUVwbndvNlpsbHlQYzRZY3JMdEw1aTVzQzVGYXdoUElyTlJ6M3lhS3hsUHlkZ01rTDZvQzJ2N2dTVXl6dnJhNjNVblJCV0FPSXAzTXdFajBMajJVd0NMQ21UbTVzOXJB?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxPWlNBdTE4d3Z1d1FSRi0tVjVpTTROQ1YxLVRDQzVFQTRRUjFZOEFRcC0tSU1yRnVtZjNGVG92Wi1KdXhyeG45czNzQ25FLWNOTVpFbi1GNjMxZGQ1eUJiR3liR21tR1E3TDlUdTdZQlQ3ZjE2NmZsMUFXZ01kRVVWMkI0RXVBdFQ0TjZWRVZSbGtRZzRNdW8tTm1iS3hhNHdVVUtjWA?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxQTXdhSGRrX1U2RXFrcWhFVllLRDdKVUpHY1U2cldlRWdpUlFXQzZnd2M5ZF9IWU1Eem5fX3paMmN3YmFCVlphLWdBb2VDYzlManF4RFVOblIyaUtOa0JHZjJSb2RIMmtFbkY4QXMtdlBSUzFNVmI0V3poLWVPZ3dYVVpkVktEdw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxNaUZQOUtEalZDT05RZkpVdDFycGZESzNaUWF6cTdYMUcyODZpcHJFSmxHU0tVTzU1NTJuM2pFNG1fZ2JsWGUybG5lV25MaGdkcVNTOXY1dUpsYk1GWWlIZk1kcGV5ZUxtZFdQVk5VMG13dWdiR1hDZUtteWRyU2wzdmhWQzl5MURsSERLbVdjVTZLRFloNUEyMXpUdjhSRWp4TUNlTHdjbUNySG1USmc?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNZkFheWVsanp1NDdHUFBWRlpwWGtJUDY5MGk0SUlkZGI5Y29XMnB2dDFVemJQY0RBWXY3X2FKdjNoQllzeDljVVQ0ZXhyNjJEcUgtZTZyR0tNbDROdFk3VWZyNHl0OWgyZTFXUldTdktPb2ljYVRZeVdiLThiSkhYRUoxcnh0QXRUNTdtSGc5b1h2S1JRd2Z4NUtoeEIwRFhDdXQ4Q3FoVVk0eUpUTEJnUWhneDMwS1VGU1NfaGthYw?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxNRVRtYmltWWI2SzA1X2JkeFNvRERmc0pwVnoxdUFXVnBOakFhZzBPU1BLZGV0VEdxRVRZcmlmX2ZrdUkta3BRSGpPZVFkN2RocVBJOTRsekpFUjNVMWwzRU1zeWJIUEdfeUVjVG9VSThJVTYzR3EwcEJmZk5IODRxem5aV3FZd0NYWWhlRi1PYk1ZVjRj?oc=5
- https://news.google.com/rss/articles/CBMiZ0FVX3lxTE9CTDNBQVlRWmVTbmJqcnpZVHVrTEdMRm1Kc0FwV3g1U3JXcWZ0N1JWZk1NZGVVTVBwYnNSMG44d1VkYUd5M0pwVGN1eHpFOEhSR2lkRnliemZ5SXRhaW9vNUxyUGVkazg?oc=5
- https://news.google.com/rss/articles/CBMi_AFBVV95cUxPWkhSNHJjYTZzQ21kdXp6ejBVS3JTY3RxckJMRmp6MEVoaTdPUEIwUzhESHY4ZmdIWkRJQUdhMzB5TkhHWW5LbjlVUUU2bFJPdmtMZXV1MVJEZmwzNVdlQnZpXy1uQURyRnhTd0x6NGNjU0RrN3BNVm1LX0NJSlpIUzZtVU5yU0ZUZVk5cS14RzF5ZjFGQmpfV3dicEhxTkwydFU4eUtjV01pY3cxbGdBYURjc3dyMllVUVFxTHpWZlFaV0tfSmxpdEJPeC1mVm5XZHVXZFpVeENKWXVzNXhLVXNnV3lDN0hMa2FQbUpOTnhjXzY2LTV0QmFpc1Y?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOS0pzVFFkU1JjdFNOZVZHb1E2MHBySjdNZ2w0ZnhFUnVkcVVoSlppcmJZczhDeHJZRmVSaXdMdEU4NG0tS3JPNk5pd0V0bGFVZlRyS0c3RzV4Y1ByX2cyallzS0N3RjZCVnR3emlHMFJHVXNpeGpyVm5jcUQ1MkhLaWc3ellFYVVMUW83Y0N1Q2x6VHFsZi1KRVlNcTJvcmtFVFZQV0xReTVzYlprTzhVOWF0Rzh4TUlucEI4NnlCVEZGY3ZQelJF0gHMAUFVX3lxTE9fc1ZtR0pyRlBzXzEwQk83RFlVUDZCbzNFLUhuRXNaNWxxYjdVU0NvSngtT1R4YkxpTWdKUW9OeUFJRnBMXzhpMkQ1bi1USzNFenhGc19xQjFxN3N1S2lTTEpQWDhRdklDeWJZdE52eEJueW4yb21hdjVwZWNrN2t3TVEwZ09uUEM2X0xITGVncExqMGtrb0Y1MDJUREJlTnJFdlFwc09zQlRfTzV0ZXplVVRUd0RjdjFJeDVhRjcyRDFnSWN4amtnWTJrXw?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQdXhYXzZnOFhyWlRPY0Q2NExNN00xZ2dPUGJMdm82UVlUY2tTc3ZnSWo2blczRWNwYkh2MGlMSzNuZGw1eDVSbVdzVC13aHFrTUVxZXNoVTdYcW8xcnVZYjBOWTlZZDR4N3p1SHV3OXJQX3NKMFc4T0NucUxzdjhPazEyMEtHaWQzaVV2UXVHZVM1QmRvczhodzJGYUVPUzlMUGROaFJERFMwZmZpMjM0MWZXVjUzenhrc0HSAb8BQVVfeXFMT1dtUk54enVfTThWX2FKemxOS3NqN2g5TmdHc19vdlc1QzY5MjM2M2JTSkVEbGFFYVcyY2ljQUxGOUtqSjRzdE5UWU1yMkEzS1FTR2Nfc05va0RPVXU0WVNySEhPRkthZmJMY0lsUDhzdlVHWXQ3cEphSFBUMzJnN3BnQnA4MUtBUlM3MXZuTWRZWjB5N09wOW11OXI0djctQUdOT3YxS3RtQlBGODRQYUNtWVlUNkdfYUdmQ0tYZ2s?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQa1ZEY1hhSXFONVJWQWNkWS1xdV9adE1uRU44b21uZXEwU2dXaGQ0WUlwNlR5d2Fmd0xpUGV5RTNNaTM1NnNudjVaODBGUC1VU0Rwa0FFeU5WS3RlV0ZKTmEzX21EZGpUQlNHaS0zVHRaS1Qyb2ZRWDhzRVNzd3Bha0tlUHQ4MmpkX1k4?oc=5
- https://news.google.com/rss/articles/CBMitAFBVV95cUxQN3NyejRJMnZFWnBnWm1PdDd0dGRRN19TdTB6U1JlMHczVklmME1DcE93SUVaSm96MXJ3UUZhQm1SVDF5WjhRWVJsRmJ2eDRtMlJEMTFnZFdmTUZQeDUzRkQ5ckxEcnkyYWdsOW5IeTliTVRKRThzZFlQYndGU3h0QktvaVZJak1uVWFFSERlMUIzVEtGaHdmTGpJOVh3MDNWQlI1eDdIMHoweWFpWldkVmtFM0o?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxOaW1HMHZOWHhNalAyRjdvM2w5d0w2UUFuUXBlZnZpSUJvLUhHYml0My1iLUU4VG9yXzhnMUJHN1l3VFp5TFA2SlNseE5McEEweUFHbjlKNG9HZmNaNWR3cXQ1bVViblNTSkdnQmlDZ1B0Umo3RW9IR01GSnFvbkJMTks1dEJfWXlQSzk0UEplajdnTGlCWmM0eXhBMkNMdW5kMGJWdXlPVk95aUU2eHJwVF9SdDFUSmh4WFdjY1gtaw?oc=5
- https://news.google.com/rss/articles/CBMirgFBVV95cUxOcEg0NHlhSERTYVJSLVE5V19BZnFmR0RTaXZXRGFoTHB3aHQ4azNtVHkyQnZUVXZlTVZ5VzBILUJIWlhPX2l4cXlPWGE1cGE0RFVyZnVRSFVnRnR3QTB4dDNxRmpUbHZtNDdHUEtpWEtXYWhfalZVV1ppUVVMM1hsbzdtSXlwRkRIeFR4cWsxcEk4czdheXJGOF9jbm1jU0g5MzZwUHRuY1JOS3Y3d3c?oc=5
- https://news.google.com/rss/articles/CBMiXkFVX3lxTE9xOS1QUGhibmlsdHNZdzlKUnVLb3MzLU5aZWVwOFltczhRcGRlWDZnMF9QS2RSLV9ZU05FTTVhUUJISU43MnBic19WTHlKV1pPR29NM0tIeTdOU0d2d1E?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPODdRWi1nd3VHMV9WM1JsckFuWVRjNkFnMjQ1N2ZVVE5nUXFpb2RqM05hWDU4TjdzT3VZaF9Hb3RLeFp3ekJITlR5MTBnQ1VSWDFHZ3lfUk5aQ25vVHdnYkJfM1gxNjl2RGFPMTQzS01iZmUtak43cENFTnQ1amlvcWo2THJObGd5NlBDdl90NkJPcmI3ZWdtcXVpSWQ?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQc19IaE9pNkwydDc1NHF2UDBvakppVGdlYk1XZGFHa2xyazk3V3N5NlVUbmFBa0JHdUc3VGpUdVM3U0hlMzVBMEg1WnJ3dV9JeHE1cHdfRFJfczU1b3RPb1BYR2puWnNRdEJMbWlrZ0Z0X2R2R3A1RmFYeUNFRXp3eWN2V0tIRDg3c2RUZF9qWnhaS1A3MjNNOXBSWUVCaThYQ3hkMi1HODZZM3lNZnlKZy1QY1BCdlNxcXdF?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
