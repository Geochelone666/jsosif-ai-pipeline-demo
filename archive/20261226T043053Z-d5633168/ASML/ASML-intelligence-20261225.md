# ASML Intelligence Report

- ticker: **ASML**
- Report as_of: **2026-12-25**
- Market data as_of: **2026-12-24**
- Quant sources: https://finance.yahoo.com/quote/ASML/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/ASML/key-statistics/
- AI analysis snapshot as_of: **2026-12-25**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-26T04:41:55.031797+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 3, 'ai': 18, 'unknown': 0, 'irrelevant': 3})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **17** exact headline/source/date matches; prior report **20261225T043327Z-982a3ef2/ASML** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'directional_claim_without_event_type': 2, 'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 20.83%; oldest publication 2026-12-21

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 1344.5400 |
| Return 1D (%) | -1.4996 |
| Return 1W (%) | -3.7000 |
| Return 1M (%) | 0.6347 |
| Return YTD (%) | 26.4447 |
| Return 1Y (%) | 26.9597 |
| Annualized volatility (%) | 50.8419 |
| Beta vs SPY | 2.1278 |
| Max drawdown (%) | -37.1547 |
| Sharpe (rf=0) | 0.7243 |
| Downside deviation (rf=0, %) | 34.1510 |
| Sortino (rf=0) | 1.0782 |
| Historical VaR 95% (1D, %) | 4.7703 |
| Historical ES 95% (1D, %) | 6.5918 |
| Correlation vs SPY | 0.6635 |
| Tracking error vs SPY (%) | 42.0317 |
| P/E (trailing) | 33.18 |
| P/B | 1154.49 |
| EV/EBITDA | 1767.85 |
| Revenue growth (%) | 55.20 |
| Forward P/E (estimate) | 21.00 |
| Gross margin (%) | 54.34 |
| Operating margin (%) | 38.55 |
| Return on equity (%) | 65.64 |
| Free cash flow yield (%) | N/A |
| MA50 | 1438.3159 |
| Close vs MA50 (%) | -6.5198 |
| MA200 | 1588.2884 |
| Close vs MA200 (%) | -15.3466 |
| RSI (14, Wilder) | 47.1640 |
| MACD (12,26) | -17.2237 |
| MACD signal (9) | -31.8330 |
| MACD histogram | 14.6093 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'ASML': 310, 'SPY': 310}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 1344.5400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.4996 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -3.7000 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 0.6347 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 26.4447 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 26.9597 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 50.8419 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 34.1510 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.0782 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 4.7703 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 6.5918 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.6635 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.0317 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 2.1278 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -37.1547 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.7243 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 21.0038 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 54.3370 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 38.5520 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 65.6360 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 33.1821 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 47.1640 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 14.6093 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -6.5198 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -15.3466 -> Clearly below the moving-average trend level.

## TAILWINDS

### ASML Stock Edges Higher; Customers in China Took 23% of Its System Sales
- Summary: ASML Stock Edges Higher; Customers in China Took 23% of Its System Sales
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQNGlJV0thTGFKRXVHSjhIcXJGTmEyUmdrZWRocFhCLUdtZmhDTGNjTzNaNXFzRlZSd2xjRXBVUHdWN1l1UDRWRWc3LW1lVTRNVWFBeGVyWjJFYVBFT0o4SE1LbldJTmRXN0p5dVc2OWNhVGJveHVpSVMwdmRFeERyNlFZZ1REWXZpa1Z4cnF0LXFPZC05X05iWUhqRTBBOXc0eFhWcWRYemtLcjNudWRvQjlwMlo4ckc0a0VSaEstcVZlNkhEbWpyenhB?oc=5>

## HEADWINDS

### ASML Stock Falls 2.7% as House Weighs Curbs on Its China DUV Sales
- Summary: ASML Stock Falls 2.7% as House Weighs Curbs on Its China DUV Sales
- Date: 2026-12-21 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTjYyRkFfOVhhUURIVFJwazNWSHUwbmxJd2ttTTdiTVRaYTdWeFNvSWVGb05zZ3h3UllYRlNnT2dPbXpDRVZoTXBjVnVoYUF3RjdNRmZtV0VzeGVRNElMUFBjNXVObkRrcDJQWF9JeUpIWGxhVExoVktIR3oyZnRXWGJqOFhINGd5X01NcXhNUU1BWUhnbTA4LWszZnF4czlJWHpDVXJsWFJsQU56WENnczMyWklRQWJ4eG5wS3FwdE1rQkk?oc=5>

### ASML plans lobbying push against U.S. AI chip bill that targeted Nvidia
- Summary: ASML is lobbying against a U.S. AI chip bill that targeted Nvidia, potentially impacting its regulatory environment.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMidkFVX3lxTE1XUnpvNTZsRDZ1eVltaF9BeDlmcFlrZVdMaHpDbmlyelM0UXZZZ3pEN2d4VVBTT2k2REFBSUg1T2RhSktrdjFvZ1IxSDVLUE5OWExWTk1mUU5yclN2d2Mya1hOUHRqN3BvOGljM1pVTHFDMFo2UXfSAXtBVV95cUxQelpScFNGV00zX2xqX0pENXF5NEhmem1RNFlERDBXb1R2cHpSSEd0Y05pRGU2ZWVsWUlScUwySlRKRE5PZDRVcnN5Umt5N2FITU91a0tJdEJ0WnpXT0VwYmNTVWFyUWhlYURZMm9ZNzdpWjlReVdlQjNUazQ?oc=5>

### Why Is ASML Stock Falling Tuesday? - ASML Holding (NASDAQ:ASML)
- Summary: ASML shares decline due to market volatility and investor concerns about earnings outlook.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSk9Gd1BjZjZxRnFvVWlhQjRWay1JdFpvakVXUkQ0djJ5dXZnNzNYelcwUVpXZGNOdmNJWWtZVWwyeEh4Y2pYdFlOcHowWGpOWDJpQVhBMmpuQVZFQzJULTNmREF2a1RmX3lid3pzbkI0R0JZV204cHRtd19QOWtSM3AtTkRlTm9XWVk5OG1mSk9VWHNwak9jX2N1anpQSlhuNWpMZmJSdU91eWZPWUNvcXFtS3VOTG1rQjB1UEpYUzNhNkliaml4eXZvTUNEcUJTQlA0cA?oc=5>

### ASML Stock Alert: Why the Match Act Could Be Bad News for ASML and Its Peers
- Summary: The Match Act is viewed as negative for ASML and peers, posing regulatory challenges.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxQbVNJekZfcjVJN3Rvck54UFhvUVBmdHhLUl8ydjBNQk9pdVBWNFQ1NWZvLTZCRXpVVjF6azBHWFAtNTVQcHZNNnVJODBMaE51d29XNEMwUWc3ejdxSFI1R3hVekUxUG9EZFduNHFZTHkxelU4Y25oZk0wVFZHZ0pBNkpPczBfSDZUM1RyZWhSNldKTjJjaWRqeG1KRGs1VjZfeDY3emZFZVVPSFdmTmhneTMwbG9Dd0Q2cm84?oc=5>

### Why is ASML stock sliding today?
- Summary: ASML shares drop amid broader tech selloff and uncertainty over future demand.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxPODM5X2JpLUlwWTd0Q01IczBfYUhHTjUtWDFKb3FNUGliZ1ltcHVKWGZ3Z3J0WjR3SDQ0Mlg4MVFPek45NWpMWTFONVRkdjN6ZWc1YUh3ekRSbXNLY2gtMkJiM3ZyNUZXUjdiTlNjZlB3VlpJVk0tWncxeTJpbE4xQVdXMDdhTW9wdHNhbG5WelJmU0ZYVlI0MQ?oc=5>

## CATALYSTS

### ASML Holding (ASML) Sees Demand Outpacing Supply. Can Upgrades Help?
- Summary: ASML Holding (ASML) Sees Demand Outpacing Supply. Can Upgrades Help?
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUJjNmRLZ05Xb0lYTkMwZ2NTeHAwTDU5SkJzTjR3aS11QUJVRTJnQ0RKdnZMWF91TXJCakxWV2ZFZHVLYlRsNzhueUJka0dpaGJZT2xhUGpJSGluR25uV19zdlFwZ3dnMUFIOS1NeDQ1MGlsZ25TQmdlQWtIeE5CbXNIbkN6VHFlN1BxVDBwLUhhZDdiaDkwSXFB?oc=5>

### ASML Holding (NasdaqGS:ASML) After Congress Passed China AI Chip Export Curbs
- Summary: Export curbs may limit ASML's access to Chinese customers.
- Date: 2026-12-24 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEdvUVlFYURIS3pXdV9DaVFEMTlOdktFODZPbEluTGhCR2dLUnRLTUlrSWU1aU1za0s1am91SmdmcHFQMElEcUltaGxLMVBhU0dpQVRnVkQtaDZBZldRNHdfblBxZnFFbC1ycU02djY2OGxzSnZad0xBYXVndTV2WVVFU0FTN3FNY3plc1BOU0tocHc5VThrNV9Vby1FeDZ1?oc=5>

### The Price at Which ASML Stock Looks Like a Buy to Me After Its Drop of About a Third
- Summary: Analyst recommends buying ASML after a significant drop.
- Date: 2026-12-24 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxOcG9qTml6cmZhOHRNa3lvVm5ZY3NyZFNaQXRhV0E5YlBSZFNGTGx6ek1DM1ZfNGE0cVBRRWtHbkpGSWRLN1ZyV3V6VmRpZ2s0ZXQzekZrcUFYS2xPZlBTT2dzREdkcjhXS0Z3eWQ5cjFZS1BxOTRZWERBdUgzanBDQTVrX3h6cENGcTBOSWtVU1duaHNiVi01eVBua0s0Q19WdDFad0tpbmN3NDFxQW1MV1N3eTFDaVNrdEZkOF9RRHF5eHF0VUE?oc=5>

### What Could Metrology Growth Mean For ASML Holding (ENXTAM:ASML)?
- Summary: Explores potential growth from metrology advancements for ASML.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOOE1JVktuQ1RRUkNXWTJsMy1lZTRrZmxkRXAyY29sRWYzczV4SnZ1S0lsZTZZNFk5VGVqempnQzFwQ1FZT1dtWVVlS3JxbEF0djZRSmNuaHRtUFdOVllQQ2lhM2V5cU5LN09KWnBSNVRDUGFLclh5Q3VLd2lLUXoxLUFfU0pqa1QtVEpwZ0NoMDJDcnI2d09mdA?oc=5>

### ASML Bears Have Cramer’s Ear, Yet I’m Still Buying the Pullback
- Summary: Investor remains bullish on ASML despite bearish signals.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNR1prRE5RZFQzTjdiRzl2UDI1R2lKNExlTnBjSlBPSDVzcHdnWEJ0c3Ffb2lub1I5YVJ6M2dPX29DdjVoa2hLWnlnbW51RWZkWDVCbnRvVDJjck13blc2VTVhUVRONGd3WnVyNnItRjVkMGxxcENHdFNTdjBmTk9ZUU5EUHY1d0wtNmgwdWV0Wmt2Z2Vqa210Qm9VazV0MWlzVWdDc3FLcw?oc=5>

### Von der Leyen Pushes Back as Match Act Sends ASML Stock Down 4.5%
- Summary: EU regulation delays push ASML shares down 4.5%, reflecting regulatory risk.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiwgFBVV95cUxQLTJ6Sl9xcHdmcWRTbUNXZjRXRW5vZjdMSnRXc01rV2dJQ2lTcmlpYXVKY0tRc09Cd0xrdk9VajVMb3FNR1BoQ1BVc1hCQi15OUM0NTBDSUwyYzdadHhOaVlwUEpkZm9uQ09SMUVjWENuVE1SRThqNElWYXRwdTNfRWptdmI4dUFIcnZoU1ZCdklFV0FLS3o4T2QyNERwbU9hWldTdEw5M3VhNkpEejJXQlRRN0FHazBtU2tKbTJIVUxRUQ?oc=5>

### Why ASML Holding Stock Slumped Today
- Summary: ASML stock fell today, causing a slump in its share price.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5>

### Cramer Hates the Setup, Washington Wants Rules, and I’m Still Buying ASML on Red Days
- Summary: Analyst Cramer remains bullish on ASML despite regulatory concerns.
- Date: 2026-12-25 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxNLWZtdUY0VTdZTVpXSVJodXAyek5EOXJ3Ym12ck5XcnVqTTdneTBEZHl1d0x3aHl4bTV6dTY1YV9JT0laMjlGZS1fckI1YXhnZGd6ODV2b0RvVXBleW0xNlk2Ynd4SE5ENEUxM1NjTVZ6aHNSOGNoRHJTc296Qy14SDhXblNHMWw5Q293VTRRYnBJcEJBRTJuMHBtb3pBM28yNWt3dmRlOWpyazVOYk1EUzBSR2FQNGd0YVRNWlVJOFUzRDB5?oc=5>

### ASML vs. Marvell Technology: Which Stock Is a Better Buy for 2027?
- Summary: Comparison of ASML and Marvell for 2027 investment prospects.
- Date: 2026-12-23 | Impact: low | Horizon: long | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxNM2Jlc3EtMWxSRDRLZmxTTkpLRlVLZTJvQ2puV1hpYTMwV0VJTlNYa2ZOaTRWYTJsRk95VkFXU2x2aGk0UkdraDZ2bVE4SVh3OHp3WTk5ZjNqUW0tUUVqdGZqZzAxbTJvUlRzb0NVUC1zdm11RFFpSHp6MUxMMFFfLWtOQXVCUWo3bVozNE55SQ?oc=5>

### ASML Says U.S. Chip Bill Could Disrupt China Servicing as Stock Falls 5%
- Summary: ASML warns U.S. chip bill may disrupt China servicing, impacting its stock.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiygFBVV95cUxQRGowR05mbTNfbDJ6cXVmTV9BN3ZNRHpQcnk0WG41MDhQdUs0UEJuc1RMcW5XNlNFTHc0Ti04V21ob2RDenRQLVlHR1htbWtjT2lPTlV2SjJWUDJoSmYyYTQ5QzU0V0xHOEZHam5IbVRDTGVtWjc3djZjLVNnMUZLSFoyYzQxaWVoX19TaGhMYUtyYkY0SGJLQ21jcXNtNUdlYVRRNm1ZTmlscFNZajNBWTA5cHpsUXluMG9MT2JodGRLNkNLR0ZHeHFR?oc=5>

## RISKS

### Nvidia and ASML Stock Fall After Congress Passes the Match Act. Why Beijing May Hold Its Fire.
- Summary: Congress passed the Match Act, causing ASML shares to drop due to potential export restrictions.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMipAFBVV95cUxQbUMyQXQ3SEVEVl9RWXFJQ2lHWWtySkNjS0x6eDJLUTU0M1VRTHVPTFFwbTFabVZVcmFrRTRZZnZsMDJnX01keTZRbUV6MC1TQ05GTVhzdWEwNzFVY0l0THNPQjl2LVhZUi0tVkhacHpoeFRYd3FRdlQ1eU1xamtmOS11bnVQSGRNMzFMaXpBeVBuaW5iMi1Wa1hyYUFPeDBPZktLNA?oc=5>

### ASML pushes back against bundled US chip export bill: report
- Summary: ASML opposes a U.S. export bill bundling its equipment, citing potential restrictions on sales to China and other markets.
- Date: 2026-12-23 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxNaEZwOXVBeDVqWHdIeGFLbVNCS3dMSnF0NWdqU1JHa0RqS2s4cTNMVHlGS25HMDBlWWVVQ3R5cGREd3Z0cmtKRlZkbVdVWlJoZE1JVlVZWTVtOUlEYUZtX25Ea2FmaEItTTRFakRZQVZvRlNSTmxrTjlsZlNVTEIyY1V6RHFpR3F1V0lNSXlVVEJKd01lOE9rN2tNYW95QQ?oc=5>

### ASML warns new U.S. export curbs could deepen chip shortages
- Summary: ASML cautions that U.S. export curbs could worsen chip shortages.
- Date: 2026-12-22 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOVUhjZEJyTXJoaGJvSkdZQ0swN2tncDZ0OG5QSWRKbThsdllPRktDYVY5b05uT2N4ckRUVDIwQnN2QUVCWEtFdklGYmJPc1lzUWhtSDdWWG5rUXRtU25DbWxLZWdoTGJDaTRzZ0pTZ1ZfSjVmWDlFOE9iMk96UTlQNEFSNlQ4SnZsc0N4c1R6WjFlbDF6elNqT3pqSk8?oc=5>

### ASML Says MATCH Act Could Disrupt Chip Supply Chains As Shares Fall After House Vote
- Summary: ASML warns the Match Act may disrupt supply chains, leading to share decline.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTmR5MmhiVGpTYkpjRVhmMXN5RjBvWVVHYV80engtdmNYLU02d3Y0UmFZMFcyWFQyVmJOXy1SVHQ4YTFmb2FDbnJmeXZ6WHkxUEt4SW9KX2s0WEkwc3VUaDlpa2JkQWNKUGNZeWJ4a3BVY3ZHSlQtbXFKVGxnc1pwSmx3VVA0NnpUQVJSdlAyLXFXR1M4ZmxVQm1hTC13MkhIWGlLUGVTVVBmeGZ5bXhJT1FoV0dTRDZzZEJ5Qnd3dm85azJSSHZ0ZzZlWW92YVdlN3RycWxJb0REdmdRNWc?oc=5>

### Congress Just Put $4.8 Billion of ASML's Annual Revenue at Risk. The Long-Term Damage Could Be Even Worse.
- Summary: Congress threatens $4.8B of ASML’s annual revenue, potentially causing significant financial harm.
- Date: 2026-12-22 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxOeVhpd3dDYXVwOTg3VUlWZWdYZXVXdzNiaWZ2Mmt2bVJYVmhqYlduN2txTDJBeGp4LUdLOGJDWEdkQ0I1SEV1S3BuUnc3T3JYNE5IdUF0YzVPU2RJMHdQSGJ1WXRGbWxGdG15RkYxMW9ZNGxPNmZERmdmVEkzemlndW56TDZkV283bVhFVmthamxObTlNVnd3cDFWN2tuV25wTzhfczlLbk5mbVJkYVd4MmpUejIwUzY5Q2t3cERaZFlQZC1pdzlHbFVRazIwYmFNbzVFeGVSVlZnUFlOTlQ4?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **ASML** | **33.18** | **1,154.49** | **1,767.85** | **55.20** | **518,209,568,768.00 USD** | **26.96** |
| AMAT | 23.58 | 9.00 | 19.48 | 53.10 | 234,186,178,560.00 USD | 14.67 |
| LRCX | 26.68 | 16.08 | 21.74 | 54.40 | 223,664,062,464.00 USD | 1.43 |
| KLAC | 34.39 | 27.69 | 27.64 | 28.90 | 180,590,608,384.00 USD | 9.10 |

Peers fetched as_of: 2026-12-25; ASML reuses existing data (market data as_of: 2026-12-24); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-14
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-25

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: N/A
- Filing date: N/A
- Revenue (latest available single quarter): N/A
- Net income (latest available single quarter): N/A
- SEC link: N/A

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMiygFBVV95cUxQNGlJV0thTGFKRXVHSjhIcXJGTmEyUmdrZWRocFhCLUdtZmhDTGNjTzNaNXFzRlZSd2xjRXBVUHdWN1l1UDRWRWc3LW1lVTRNVWFBeGVyWjJFYVBFT0o4SE1LbldJTmRXN0p5dVc2OWNhVGJveHVpSVMwdmRFeERyNlFZZ1REWXZpa1Z4cnF0LXFPZC05X05iWUhqRTBBOXc0eFhWcWRYemtLcjNudWRvQjlwMlo4ckc0a0VSaEstcVZlNkhEbWpyenhB?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxOTjYyRkFfOVhhUURIVFJwazNWSHUwbmxJd2ttTTdiTVRaYTdWeFNvSWVGb05zZ3h3UllYRlNnT2dPbXpDRVZoTXBjVnVoYUF3RjdNRmZtV0VzeGVRNElMUFBjNXVObkRrcDJQWF9JeUpIWGxhVExoVktIR3oyZnRXWGJqOFhINGd5X01NcXhNUU1BWUhnbTA4LWszZnF4czlJWHpDVXJsWFJsQU56WENnczMyWklRQWJ4eG5wS3FwdE1rQkk?oc=5
- https://news.google.com/rss/articles/CBMidkFVX3lxTE1XUnpvNTZsRDZ1eVltaF9BeDlmcFlrZVdMaHpDbmlyelM0UXZZZ3pEN2d4VVBTT2k2REFBSUg1T2RhSktrdjFvZ1IxSDVLUE5OWExWTk1mUU5yclN2d2Mya1hOUHRqN3BvOGljM1pVTHFDMFo2UXfSAXtBVV95cUxQelpScFNGV00zX2xqX0pENXF5NEhmem1RNFlERDBXb1R2cHpSSEd0Y05pRGU2ZWVsWUlScUwySlRKRE5PZDRVcnN5Umt5N2FITU91a0tJdEJ0WnpXT0VwYmNTVWFyUWhlYURZMm9ZNzdpWjlReVdlQjNUazQ?oc=5
- https://news.google.com/rss/articles/CBMi1AFBVV95cUxNSk9Gd1BjZjZxRnFvVWlhQjRWay1JdFpvakVXUkQ0djJ5dXZnNzNYelcwUVpXZGNOdmNJWWtZVWwyeEh4Y2pYdFlOcHowWGpOWDJpQVhBMmpuQVZFQzJULTNmREF2a1RmX3lid3pzbkI0R0JZV204cHRtd19QOWtSM3AtTkRlTm9XWVk5OG1mSk9VWHNwak9jX2N1anpQSlhuNWpMZmJSdU91eWZPWUNvcXFtS3VOTG1rQjB1UEpYUzNhNkliaml4eXZvTUNEcUJTQlA0cA?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxQbVNJekZfcjVJN3Rvck54UFhvUVBmdHhLUl8ydjBNQk9pdVBWNFQ1NWZvLTZCRXpVVjF6azBHWFAtNTVQcHZNNnVJODBMaE51d29XNEMwUWc3ejdxSFI1R3hVekUxUG9EZFduNHFZTHkxelU4Y25oZk0wVFZHZ0pBNkpPczBfSDZUM1RyZWhSNldKTjJjaWRqeG1KRGs1VjZfeDY3emZFZVVPSFdmTmhneTMwbG9Dd0Q2cm84?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxPODM5X2JpLUlwWTd0Q01IczBfYUhHTjUtWDFKb3FNUGliZ1ltcHVKWGZ3Z3J0WjR3SDQ0Mlg4MVFPek45NWpMWTFONVRkdjN6ZWc1YUh3ekRSbXNLY2gtMkJiM3ZyNUZXUjdiTlNjZlB3VlpJVk0tWncxeTJpbE4xQVdXMDdhTW9wdHNhbG5WelJmU0ZYVlI0MQ?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNQUJjNmRLZ05Xb0lYTkMwZ2NTeHAwTDU5SkJzTjR3aS11QUJVRTJnQ0RKdnZMWF91TXJCakxWV2ZFZHVLYlRsNzhueUJka0dpaGJZT2xhUGpJSGluR25uV19zdlFwZ3dnMUFIOS1NeDQ1MGlsZ25TQmdlQWtIeE5CbXNIbkN6VHFlN1BxVDBwLUhhZDdiaDkwSXFB?oc=5
- https://news.google.com/rss/articles/CBMioAFBVV95cUxPdEdvUVlFYURIS3pXdV9DaVFEMTlOdktFODZPbEluTGhCR2dLUnRLTUlrSWU1aU1za0s1am91SmdmcHFQMElEcUltaGxLMVBhU0dpQVRnVkQtaDZBZldRNHdfblBxZnFFbC1ycU02djY2OGxzSnZad0xBYXVndTV2WVVFU0FTN3FNY3plc1BOU0tocHc5VThrNV9Vby1FeDZ1?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxOcG9qTml6cmZhOHRNa3lvVm5ZY3NyZFNaQXRhV0E5YlBSZFNGTGx6ek1DM1ZfNGE0cVBRRWtHbkpGSWRLN1ZyV3V6VmRpZ2s0ZXQzekZrcUFYS2xPZlBTT2dzREdkcjhXS0Z3eWQ5cjFZS1BxOTRZWERBdUgzanBDQTVrX3h6cENGcTBOSWtVU1duaHNiVi01eVBua0s0Q19WdDFad0tpbmN3NDFxQW1MV1N3eTFDaVNrdEZkOF9RRHF5eHF0VUE?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOOE1JVktuQ1RRUkNXWTJsMy1lZTRrZmxkRXAyY29sRWYzczV4SnZ1S0lsZTZZNFk5VGVqempnQzFwQ1FZT1dtWVVlS3JxbEF0djZRSmNuaHRtUFdOVllQQ2lhM2V5cU5LN09KWnBSNVRDUGFLclh5Q3VLd2lLUXoxLUFfU0pqa1QtVEpwZ0NoMDJDcnI2d09mdA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNR1prRE5RZFQzTjdiRzl2UDI1R2lKNExlTnBjSlBPSDVzcHdnWEJ0c3Ffb2lub1I5YVJ6M2dPX29DdjVoa2hLWnlnbW51RWZkWDVCbnRvVDJjck13blc2VTVhUVRONGd3WnVyNnItRjVkMGxxcENHdFNTdjBmTk9ZUU5EUHY1d0wtNmgwdWV0Wmt2Z2Vqa210Qm9VazV0MWlzVWdDc3FLcw?oc=5
- https://news.google.com/rss/articles/CBMiwgFBVV95cUxQLTJ6Sl9xcHdmcWRTbUNXZjRXRW5vZjdMSnRXc01rV2dJQ2lTcmlpYXVKY0tRc09Cd0xrdk9VajVMb3FNR1BoQ1BVc1hCQi15OUM0NTBDSUwyYzdadHhOaVlwUEpkZm9uQ09SMUVjWENuVE1SRThqNElWYXRwdTNfRWptdmI4dUFIcnZoU1ZCdklFV0FLS3o4T2QyNERwbU9hWldTdEw5M3VhNkpEejJXQlRRN0FHazBtU2tKbTJIVUxRUQ?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxPdHRkQXRMTk53UHM0QmZSMzZ0bzBhaE5TejBLWF9yUWFtSzRUTkdpemZuRFg2cHFhaGh0UDhWRHdDLThoUFp6ZnB6czZvUGhwS1ROUVlVUHZieG1YVlJUUlV6TEtSZnVNQ0dOWUNscnFfYzlvOGZUbnVDVjZNRGZBcGtjSHZaQQ?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxNMHJzSXd5TkhISnhZN3FSNFdXcVZzX3dSY3FHZFIwVG5JRTRUM1VJV2M1RFdlTml1YTRiWjQzQ2NpSkc1RjZaaWRxSEhUQWZqRDkybTBHMzhUaDA1SnFUZHd0WHlhZkw3eVZYczJKRHNDTjgxMDJWcXZTSGFrbWtGeVlXb3UwZDM3Q0NsekYtWkd4RHB4eWR4UDJtSy1FLUo3SVpPLXJsdHlfUzRTRnZtMDl5VV9ycEM1czdHTUl0aWU?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxNLWZtdUY0VTdZTVpXSVJodXAyek5EOXJ3Ym12ck5XcnVqTTdneTBEZHl1d0x3aHl4bTV6dTY1YV9JT0laMjlGZS1fckI1YXhnZGd6ODV2b0RvVXBleW0xNlk2Ynd4SE5ENEUxM1NjTVZ6aHNSOGNoRHJTc296Qy14SDhXblNHMWw5Q293VTRRYnBJcEJBRTJuMHBtb3pBM28yNWt3dmRlOWpyazVOYk1EUzBSR2FQNGd0YVRNWlVJOFUzRDB5?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxNM2Jlc3EtMWxSRDRLZmxTTkpLRlVLZTJvQ2puV1hpYTMwV0VJTlNYa2ZOaTRWYTJsRk95VkFXU2x2aGk0UkdraDZ2bVE4SVh3OHp3WTk5ZjNqUW0tUUVqdGZqZzAxbTJvUlRzb0NVUC1zdm11RFFpSHp6MUxMMFFfLWtOQXVCUWo3bVozNE55SQ?oc=5
- https://news.google.com/rss/articles/CBMiygFBVV95cUxQRGowR05mbTNfbDJ6cXVmTV9BN3ZNRHpQcnk0WG41MDhQdUs0UEJuc1RMcW5XNlNFTHc0Ti04V21ob2RDenRQLVlHR1htbWtjT2lPTlV2SjJWUDJoSmYyYTQ5QzU0V0xHOEZHam5IbVRDTGVtWjc3djZjLVNnMUZLSFoyYzQxaWVoX19TaGhMYUtyYkY0SGJLQ21jcXNtNUdlYVRRNm1ZTmlscFNZajNBWTA5cHpsUXluMG9MT2JodGRLNkNLR0ZHeHFR?oc=5
- https://news.google.com/rss/articles/CBMipAFBVV95cUxQbUMyQXQ3SEVEVl9RWXFJQ2lHWWtySkNjS0x6eDJLUTU0M1VRTHVPTFFwbTFabVZVcmFrRTRZZnZsMDJnX01keTZRbUV6MC1TQ05GTVhzdWEwNzFVY0l0THNPQjl2LVhZUi0tVkhacHpoeFRYd3FRdlQ1eU1xamtmOS11bnVQSGRNMzFMaXpBeVBuaW5iMi1Wa1hyYUFPeDBPZktLNA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxNaEZwOXVBeDVqWHdIeGFLbVNCS3dMSnF0NWdqU1JHa0RqS2s4cTNMVHlGS25HMDBlWWVVQ3R5cGREd3Z0cmtKRlZkbVdVWlJoZE1JVlVZWTVtOUlEYUZtX25Ea2FmaEItTTRFakRZQVZvRlNSTmxrTjlsZlNVTEIyY1V6RHFpR3F1V0lNSXlVVEJKd01lOE9rN2tNYW95QQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOVUhjZEJyTXJoaGJvSkdZQ0swN2tncDZ0OG5QSWRKbThsdllPRktDYVY5b05uT2N4ckRUVDIwQnN2QUVCWEtFdklGYmJPc1lzUWhtSDdWWG5rUXRtU25DbWxLZWdoTGJDaTRzZ0pTZ1ZfSjVmWDlFOE9iMk96UTlQNEFSNlQ4SnZsc0N4c1R6WjFlbDF6elNqT3pqSk8?oc=5
- https://news.google.com/rss/articles/CBMi3gFBVV95cUxQTmR5MmhiVGpTYkpjRVhmMXN5RjBvWVVHYV80engtdmNYLU02d3Y0UmFZMFcyWFQyVmJOXy1SVHQ4YTFmb2FDbnJmeXZ6WHkxUEt4SW9KX2s0WEkwc3VUaDlpa2JkQWNKUGNZeWJ4a3BVY3ZHSlQtbXFKVGxnc1pwSmx3VVA0NnpUQVJSdlAyLXFXR1M4ZmxVQm1hTC13MkhIWGlLUGVTVVBmeGZ5bXhJT1FoV0dTRDZzZEJ5Qnd3dm85azJSSHZ0ZzZlWW92YVdlN3RycWxJb0REdmdRNWc?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxOeVhpd3dDYXVwOTg3VUlWZWdYZXVXdzNiaWZ2Mmt2bVJYVmhqYlduN2txTDJBeGp4LUdLOGJDWEdkQ0I1SEV1S3BuUnc3T3JYNE5IdUF0YzVPU2RJMHdQSGJ1WXRGbWxGdG15RkYxMW9ZNGxPNmZERmdmVEkzemlndW56TDZkV283bVhFVmthamxObTlNVnd3cDFWN2tuV25wTzhfczlLbk5mbVJkYVd4MmpUejIwUzY5Q2t3cERaZFlQZC1pdzlHbFVRazIwYmFNbzVFeGVSVlZnUFlOTlQ4?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
