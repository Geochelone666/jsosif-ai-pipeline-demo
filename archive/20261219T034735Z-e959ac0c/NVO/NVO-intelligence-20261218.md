# NVO Intelligence Report

- ticker: **NVO**
- Report as_of: **2026-12-18**
- Market data as_of: **2026-12-18**
- Quant sources: https://finance.yahoo.com/quote/NVO/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/NVO/key-statistics/
- AI analysis snapshot as_of: **2026-12-18**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-19T03:52:28.689099+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 13, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **3** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/NVO** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 16 named publishers; 0 exact duplicates; 23 HTTPS source links; largest publisher share 13.04%; oldest publication 2026-12-14

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 38.4900 |
| Return 1D (%) | -4.2775 |
| Return 1W (%) | -5.3602 |
| Return 1M (%) | -2.3840 |
| Return YTD (%) | -20.5749 |
| Return 1Y (%) | -15.1197 |
| Annualized volatility (%) | 44.5976 |
| Beta vs SPY | 0.7958 |
| Max drawdown (%) | -43.6699 |
| Sharpe (rf=0) | -0.1412 |
| Downside deviation (rf=0, %) | 33.6993 |
| Sortino (rf=0) | -0.1868 |
| Historical VaR 95% (1D, %) | 3.1211 |
| Historical ES 95% (1D, %) | 7.0669 |
| Correlation vs SPY | 0.2828 |
| Tracking error vs SPY (%) | 42.8999 |
| P/E (trailing) | 9.74 |
| P/B | 5.19 |
| EV/EBITDA | 1.42 |
| Revenue growth (%) | 5.60 |
| Forward P/E (estimate) | 10.96 |
| Gross margin (%) | 83.33 |
| Operating margin (%) | 50.78 |
| Return on equity (%) | 58.38 |
| Free cash flow yield (%) | N/A |
| MA50 | 39.9766 |
| Close vs MA50 (%) | -3.7187 |
| MA200 | 42.1563 |
| Close vs MA200 (%) | -8.6969 |
| RSI (14, Wilder) | 39.5339 |
| MACD (12,26) | -0.1891 |
| MACD signal (9) | 0.0425 |
| MACD histogram | -0.2316 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'NVO': 306, 'SPY': 306}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 38.4900 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -4.2775 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -5.3602 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -2.3840 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -20.5749 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -15.1197 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 44.5976 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 33.6993 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1868 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.1211 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 7.0669 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.2828 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 42.8999 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7958 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -43.6699 -> Deep peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1412 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 10.9582 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 83.3330 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 50.7790 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 58.3840 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 9.7443 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 39.5339 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -0.2316 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -3.7187 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -8.6969 -> Clearly below the moving-average trend level.

## TAILWINDS

### Novo Snatches An Obesity Win. So Why Is The Stock Losing?
- Summary: Novo Nordisk secures a win in obesity treatment, boosting product prospects.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNX3pyS1VJWGNfXzlYWEU1QmpyOWtLSWJOT3ozLUk1N3hLLWk3eGFGUUd5TU5TQW1pNmhyUElmcUhULThOeWljRzlTbnFmdG9ab0VKd0o0a0RMXzFhV2VpQVFmLU12am9XSmptaTFOZ19jQlprcGVMSXZDWGJoNjljX0RkLTNteVpxZzJ5T2tJaWNrSnRTbUlLMnV5Wkw?oc=5>

### NVO Stock Advances After-Hours On Glemway FDA Nod, Intensifying Obesity Market Share Fight With Lilly
- Summary: Novo Nordisk’s stock rose after FDA approval of Glemway, boosting its obesity portfolio and intensifying competition with Lilly.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxOb2ZIUVdaZm5hRm84Uk83OUVidTRpLVNQSWRnbDBNdWdIalVJakFnVG50M0s0ZGFVb1dPQ2hKY0V3VHp6TmJjdXU4aWlzSnFtazdlQTRxd0thVWE1ZTRQWVFnOTlySWVYR1pVcXNqV0pfLUNkODBMaUlqU2oxTWJ6Z3E5MjhrRGVFdzlyX3owQmdTZldELVpjNQ?oc=5>

### What Is Lifting Novo Nordisk (NYSE:NVO) Shares 0.84% Premarket After an FDA Nod for Weight Loss?
- Summary: Shares climbed premarket following FDA approval of a Novo Nordisk weight‑loss drug, reflecting investor optimism.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxPUTdvYUFPQ3ZYTUJrTFRUNmtjMDRjb2hUN0ZpTGpBLW1CcEFRLVhnd1p2LUZTNDJmOGZwVlFuYklmaDljbzNvdnRYMEYxLVk3andvTENtd19aT1d1aXNwSWJXbVZOY3dHUDZqV3NjTXRidjZ2TF96VkZTd1BRRzVTc1JiSTBVTFZQeTJPMEppbExLeWVKSXVNdE55ZUtJS1llRWJ5Q25HUlZRREtlcFJ1a0ZiT0tWNHVqd3pjYWdyYWZhMlE?oc=5>

### FDA Approval for GLEMWAY issued to NOVO NORDISK INC
- Summary: Novo Nordisk received FDA approval for Glemway, a new obesity treatment, marking a regulatory milestone.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNcElqNGkzOEhFMGtaTG9OdEdqaGNoY2RWc191WHVOc0hSa3I1aXJfWDdrZVpfd3ltMTAxUkFWaUpVSkxqaEpNRHNCTmJtcndxeUJrVTRCdVVBTEgxSXRWaFkwUS1pNFo4bnprdmR2eWZwcFphU3JvcVdPVlZXYmxyUzFhTW5uLTVQd1U1ejFKVzFBZVJxMzlKQ3Z3?oc=5>

### What Is Driving Drug Developer Shares After Trial and Approval Updates: Moderna (NASDAQ:MRNA), Novo Nordisk (NYSE:NVO), Iambic Therapeutics (NASDAQ:IAM), Eupraxia (NASDAQ:EPRX) or Merck (NYSE:MRK)?
- Summary: The article discusses Novo Nordisk’s share movement following trial and approval updates, highlighting market reaction to regulatory news.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMivAJBVV95cUxNc1EzdFIxS245VTExbmVNdEowTHFad2s1TzJXcTBzaDF2MURoSzFfOXVNLTMzX19DN1JZQ0hBOGxwc2NYNDBjUk9wOFVDRzJWTGJrZnRpMlRnWjF1TldPN3F1WEVEdEFkOEJLN3YzWTZ3NXFMcDNLbDA2cUt2WEtmNVhqRU5SZ1E4YVNBNmgzTDRjMmh5TEx6X1AwX0tuNHdpVDBsY2k1azc1SGxvazJBZGtMVkp5d09LblhUZW9kREhsaUdTWXdzMUEzaXcxeFNGdzlsUHpELUNjWS1ldjVBcGJ6MmxjQkQyZk5RTHdTTGVNTkU3VHNLSVBqaVBxNkppc3NCX2M2X05ZWkNUOXJJOVFMZXBXaU9EcWFhX2NXNXM2YXRGeFBtU0RDTWt5SXhLMFIwaHVjSldkSEdk?oc=5>

### FDA Approval for VICTOZA issued to NOVO NORDISK INC
- Summary: Novo Nordisk secured FDA approval for VICTOZA, expanding its obesity treatment lineup.
- Date: 2026-12-18 | Impact: high | Horizon: short | Confidence: 1
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxQTHpGYjNLYXI2Tk1COENsNkp4QmkyTUdnUUx3ZFJGRHpsWlB0SVNNWmRFS05sVWd4RlFpd3NEcWRMb2tzZmlROC1kMlhDQ0ZYS2pVTEJWWElLWkZhY3RqNkZqb0pLVVliN01jdVNlbTFTa2FIRURRc2JENGVzek9ZT3RqMGRVaVVoenpvZkxWM0VscjMzVWh4Q2dB?oc=5>

## HEADWINDS

### Novo Nordisk (CPSE:NOVO B) Stock Looks Like A Bargain As Shares Fell 56%
- Summary: Novo Nordisk (CPSE:NOVO B) Stock Looks Like A Bargain As Shares Fell 56%
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNMTJCMGpMR3ZWTG45TlpEcXpKeGs5dXVqeVVIcTI4TC1VdXRtLXF0dTAwWFdtZlcxUnd0djFDbklvUW5UbS1DaTZHREJ0UlEwcENDeEtwcmhsaVU1eTVCX3p3djJaTlFSbUdOQ29LcFl0N1BUejM0VkV2blRnZHR3SmxIODFGMVJ1d2g5ekFPeTJKUzg?oc=5>

### Novo Nordisk A/S Stock (NVO) Moved Down by 4.05% on Dec 18: A Full Analysis
- Summary: Novo Nordisk A/S Stock (NVO) Moved Down by 4.05% on Dec 18: A Full Analysis
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiigFBVV95cUxOdlZOeURWeHN1SV9FU19UU0lZQkxydWJwandiQW1BZF8tQndfSFI4WVdPdWcyN29SdW16YmFEdS1yQWhTb0daMEFnRWZ3MngwcUVySnlHVlNaYW9BWlhjeWpJUXYxVlVBOUlxSl9zQm5iQkh1MHJsZ0N5NWpRemRpTXgtX1NYdGF2U1E?oc=5>

### Novo Nordisk (NVO) Faces A Valuation Test, Is It Still 48% Below Fair Value?
- Summary: Company faces valuation scrutiny, questioning its discount relative to fair value.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxQN1JETWlpNmZUZnhXdlJrUm9pMmdzcDFYYUs4RlZWTDVtRDJiaU9fOGdVT1BZUjdxandlMHYwbV9ucHlUUWhhaEEtSEViQk8yaFZQT21fS0ZDc3Bra2w4Z3NRUGJzS1VYR1lfTDloNlNTTzJIVnJCMFlicTlCY000UTFCZTJpdVhJR3kzV3hMQ1RFbTluWGotS1hJenNpQQ?oc=5>

### Novo Nordisk (NVO) Advances But Underperforms Market: Key Facts
- Summary: Despite progress, performance lags market expectations, signaling a potential underperformance risk.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNdXZUN0Fza3IyZ3pmaHR2eU9xeHpXck5rdGhFaVdfTWYwMFl6cnlWM2JxLUNTSmdkU2dHN0g5aC1lSy1lNTNwc1RrNWQxU2xfZEtYMjl0ZzNTa0xFeU4xbGU2d250azh2VlJjaWdtMFVlNG4zQlA4dXBxN2FyZ1F1VlpBaVdoX0J4WjY2SGdxaERIdw?oc=5>

### Why Novo Nordisk (NVO) Stock Is Down Today
- Summary: Stock decline today reflects market concerns or short-term volatility.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMihgFBVV95cUxNVWEyclcxR3B1OWctbFJqczl0cl9HRTJXcjVIaUVoc3Nlcm9qZDhhYjQ2NGQwUFEtYVMzaUIxUGZDU19iTWV1YkZnQWViUFNnNEZJUzZnQ0J5dzNYbVNwbzZlN0NoQWFPN2oxSnc5ZlNPRXF1d25hbTRmbldTOTdsSUg4MnBzUQ?oc=5>

## CATALYSTS

### Novo Nordisk (NVO) Hemophilia Data: Is the 4.39% Dividend Safe as Gurus Build Positions?
- Summary: Novo Nordisk (NVO) Hemophilia Data: Is the 4.39% Dividend Safe as Gurus Build Positions?
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxOYjlRbXVIVmVmVmVXOGVJNG9iNGxMLXQ0UVdkTXVMOHJHZnF0Z1dVbTlMMWFEWFRNaGZyVVZDWUNKY3A2RmNleGFLTXZadjdwRnlDSHhFM0o2aXUzWmtBUEszbUxneV9ScE5uV2Frbl82SmYxZm16UXRvX3BsMHZKRUs0UkNVVW5ocXNYVktoaFVmQVpMZHgtS0xDRjJtWV9xRktWTnNVYnpGd28xd3pGWFJmRDROdmlTa0t6RE5R?oc=5>

### Novo Nordisk Buybacks Reach DKK 13.35B as of Dec. 11 | NVO SEC Filing - Form 6-K
- Summary: Novo Nordisk Buybacks Reach DKK 13.35B as of Dec. 11 | NVO SEC Filing - Form 6-K
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOQ2ktZThoV1N1ZHVCckp5aWZJMGd1ZXhDbzJ0V1FDZnlGRl94YnNMMkxhVE00MzhXdUI1YUZGWXhUa1BmRFZXRnM0V0VxZ2ozTHYtNEdfOEJaTU84SnVXbHZKQUdrRzB6dzQzWkh1U0pKODJRRkJ1VjIzNUZ0dENPOUI5bEgtZWRqMlRGbno5Y0NDcVBhVVNwSkZDLUxuOXJwdkxTY2NoSTFmU09BSzdIbw?oc=5>

### Novo Nordisk: Catalysts For A Breakout (NYSE:NVO)
- Summary: Highlights potential catalysts for a breakout in Novo Nordisk’s stock.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMihAFBVV95cUxQRzFmNjZCXzNyZ01lQ1ZBRzVPWnFwcUtLelR3NHlqbUV4dXdzNk9BbjFDM2xVTlZqM3E2d3lmNzhWMzk2Y0ZBLVVuZ3plVldRQldQRzVTVzg1MFdjczU2LXZpNlhsV1ZqSzBYenFpb0VIUWVtX0VQb0lycG16T2JkSFpBZTg?oc=5>

### Why Are Novo Nordisk (NYSE:NVO) Shares Nudging 0.84% Higher Premarket After an FDA Weight Loss Nod?
- Summary: FDA nod on weight‑loss drug lifts premarket shares.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxNeWdCcWplQ3hNQnFTZU1POVR2QkZZTHg1QWtqTDh0d1JmWTliSmY5b2VTMmEwQ2FjZnZ2ZUlGRVJHSEVqODhhaEFHXzJHeXRFWEZFdGs5X2ZIX18yTkRhVjlIcjIzN2ZoVXU3MVJFTC1yRVpvLXQzWXo5d3RDdXk4NFlZeFlKZlBmLUp4cGpqaHNLWXdXZzA4b21zckExOV9ueU5pSFRnczRnQU4yYV9vX3ZnaEV0TDFaQ2h3WHdrNlJNaHFPemUyeXUtSkI?oc=5>

### Novo Nordisk Is Down 21% in 2026 Despite the “Strongest Ever GLP-1 Launch by Volume.” Time to Buy?
- Summary: Novo Nordisk shares fell 21% in 2026 despite a strong GLP‑1 launch, indicating a negative market reaction.
- Date: 2026-12-16 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxOd3ZYSUlNZW1pY0RjVlJ6NEhSdUlWM1kxTkUwRG1lNjRMM1Eya0M0SV9yTzFMcXNRYmI4U09zSjRuWWVKZVd5ZnFHZFhaRzRBX3BiRzRmbENCeDB1ckJIMFpSSGVra1hza2FmQ3Z6ZmtpdHdxeVJWY3hVRkVwMlBYMmNXakt4bEJieGYtcW9uY05taHByS1gxVF9Ob1ZNM3lvbGlWakJtYkVBOHp2aWVqTGdrUDNRLXlMRDl3?oc=5>

### Novo Nordisk: Christmas Comes Early With Glemway Approval - What You Should Know (NVO)
- Summary: Novo Nordisk received approval for its Glemway product, marking a significant regulatory milestone that could enhance its product portfolio and market presence.
- Date: 2026-12-18 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxNdEk0U1JITzNid0pDaVR4THVVUm9PbmZHdHdBRklVN1hEMFBKYjUyQlhfZlpRY25BRDVSQU1NV1dUMzBDLWhBNzFReWN0bDdJNVhpNl9zaWtyc19DOXBnbmltaWxyOVVwUUt4cEx3Q3RpRkI1UzVvSloyMUZUY29PR0dYaG14Si1WRG4zU3poaWhQM0U4SzlYY2hONVR5ajdGcUx2WU55V3paXzJGSC1HWS1nWGxPeFh4Y0E?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **NVO** | **9.74** | **5.19** | **1.42** | **5.60** | **169,469,444,096.00 USD** | **-15.12** |
| LLY | 43.00 | 29.10 | 26.16 | 38.60 | 1,171,329,646,592.00 USD | 25.18 |
| ROG.SW | N/A | N/A | N/A | N/A | N/A unknown currency | N/A |
| SAN.PA | 28.01 | 1.60 | 8.84 | 15.70 | 116,379,959,296.00 EUR | 24.00 |

Peers fetched as_of: 2026-12-18; NVO reuses existing data (market data as_of: 2026-12-18); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-04
- Next expected earnings: 2027-02-03 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-18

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

- https://news.google.com/rss/articles/CBMinAFBVV95cUxNX3pyS1VJWGNfXzlYWEU1QmpyOWtLSWJOT3ozLUk1N3hLLWk3eGFGUUd5TU5TQW1pNmhyUElmcUhULThOeWljRzlTbnFmdG9ab0VKd0o0a0RMXzFhV2VpQVFmLU12am9XSmptaTFOZ19jQlprcGVMSXZDWGJoNjljX0RkLTNteVpxZzJ5T2tJaWNrSnRTbUlLMnV5Wkw?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxOb2ZIUVdaZm5hRm84Uk83OUVidTRpLVNQSWRnbDBNdWdIalVJakFnVG50M0s0ZGFVb1dPQ2hKY0V3VHp6TmJjdXU4aWlzSnFtazdlQTRxd0thVWE1ZTRQWVFnOTlySWVYR1pVcXNqV0pfLUNkODBMaUlqU2oxTWJ6Z3E5MjhrRGVFdzlyX3owQmdTZldELVpjNQ?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxPUTdvYUFPQ3ZYTUJrTFRUNmtjMDRjb2hUN0ZpTGpBLW1CcEFRLVhnd1p2LUZTNDJmOGZwVlFuYklmaDljbzNvdnRYMEYxLVk3andvTENtd19aT1d1aXNwSWJXbVZOY3dHUDZqV3NjTXRidjZ2TF96VkZTd1BRRzVTc1JiSTBVTFZQeTJPMEppbExLeWVKSXVNdE55ZUtJS1llRWJ5Q25HUlZRREtlcFJ1a0ZiT0tWNHVqd3pjYWdyYWZhMlE?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNcElqNGkzOEhFMGtaTG9OdEdqaGNoY2RWc191WHVOc0hSa3I1aXJfWDdrZVpfd3ltMTAxUkFWaUpVSkxqaEpNRHNCTmJtcndxeUJrVTRCdVVBTEgxSXRWaFkwUS1pNFo4bnprdmR2eWZwcFphU3JvcVdPVlZXYmxyUzFhTW5uLTVQd1U1ejFKVzFBZVJxMzlKQ3Z3?oc=5
- https://news.google.com/rss/articles/CBMivAJBVV95cUxNc1EzdFIxS245VTExbmVNdEowTHFad2s1TzJXcTBzaDF2MURoSzFfOXVNLTMzX19DN1JZQ0hBOGxwc2NYNDBjUk9wOFVDRzJWTGJrZnRpMlRnWjF1TldPN3F1WEVEdEFkOEJLN3YzWTZ3NXFMcDNLbDA2cUt2WEtmNVhqRU5SZ1E4YVNBNmgzTDRjMmh5TEx6X1AwX0tuNHdpVDBsY2k1azc1SGxvazJBZGtMVkp5d09LblhUZW9kREhsaUdTWXdzMUEzaXcxeFNGdzlsUHpELUNjWS1ldjVBcGJ6MmxjQkQyZk5RTHdTTGVNTkU3VHNLSVBqaVBxNkppc3NCX2M2X05ZWkNUOXJJOVFMZXBXaU9EcWFhX2NXNXM2YXRGeFBtU0RDTWt5SXhLMFIwaHVjSldkSEdk?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxQTHpGYjNLYXI2Tk1COENsNkp4QmkyTUdnUUx3ZFJGRHpsWlB0SVNNWmRFS05sVWd4RlFpd3NEcWRMb2tzZmlROC1kMlhDQ0ZYS2pVTEJWWElLWkZhY3RqNkZqb0pLVVliN01jdVNlbTFTa2FIRURRc2JENGVzek9ZT3RqMGRVaVVoenpvZkxWM0VscjMzVWh4Q2dB?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNMTJCMGpMR3ZWTG45TlpEcXpKeGs5dXVqeVVIcTI4TC1VdXRtLXF0dTAwWFdtZlcxUnd0djFDbklvUW5UbS1DaTZHREJ0UlEwcENDeEtwcmhsaVU1eTVCX3p3djJaTlFSbUdOQ29LcFl0N1BUejM0VkV2blRnZHR3SmxIODFGMVJ1d2g5ekFPeTJKUzg?oc=5
- https://news.google.com/rss/articles/CBMiigFBVV95cUxOdlZOeURWeHN1SV9FU19UU0lZQkxydWJwandiQW1BZF8tQndfSFI4WVdPdWcyN29SdW16YmFEdS1yQWhTb0daMEFnRWZ3MngwcUVySnlHVlNaYW9BWlhjeWpJUXYxVlVBOUlxSl9zQm5iQkh1MHJsZ0N5NWpRemRpTXgtX1NYdGF2U1E?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxQN1JETWlpNmZUZnhXdlJrUm9pMmdzcDFYYUs4RlZWTDVtRDJiaU9fOGdVT1BZUjdxandlMHYwbV9ucHlUUWhhaEEtSEViQk8yaFZQT21fS0ZDc3Bra2w4Z3NRUGJzS1VYR1lfTDloNlNTTzJIVnJCMFlicTlCY000UTFCZTJpdVhJR3kzV3hMQ1RFbTluWGotS1hJenNpQQ?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNdXZUN0Fza3IyZ3pmaHR2eU9xeHpXck5rdGhFaVdfTWYwMFl6cnlWM2JxLUNTSmdkU2dHN0g5aC1lSy1lNTNwc1RrNWQxU2xfZEtYMjl0ZzNTa0xFeU4xbGU2d250azh2VlJjaWdtMFVlNG4zQlA4dXBxN2FyZ1F1VlpBaVdoX0J4WjY2SGdxaERIdw?oc=5
- https://news.google.com/rss/articles/CBMihgFBVV95cUxNVWEyclcxR3B1OWctbFJqczl0cl9HRTJXcjVIaUVoc3Nlcm9qZDhhYjQ2NGQwUFEtYVMzaUIxUGZDU19iTWV1YkZnQWViUFNnNEZJUzZnQ0J5dzNYbVNwbzZlN0NoQWFPN2oxSnc5ZlNPRXF1d25hbTRmbldTOTdsSUg4MnBzUQ?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxOYjlRbXVIVmVmVmVXOGVJNG9iNGxMLXQ0UVdkTXVMOHJHZnF0Z1dVbTlMMWFEWFRNaGZyVVZDWUNKY3A2RmNleGFLTXZadjdwRnlDSHhFM0o2aXUzWmtBUEszbUxneV9ScE5uV2Frbl82SmYxZm16UXRvX3BsMHZKRUs0UkNVVW5ocXNYVktoaFVmQVpMZHgtS0xDRjJtWV9xRktWTnNVYnpGd28xd3pGWFJmRDROdmlTa0t6RE5R?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxOQ2ktZThoV1N1ZHVCckp5aWZJMGd1ZXhDbzJ0V1FDZnlGRl94YnNMMkxhVE00MzhXdUI1YUZGWXhUa1BmRFZXRnM0V0VxZ2ozTHYtNEdfOEJaTU84SnVXbHZKQUdrRzB6dzQzWkh1U0pKODJRRkJ1VjIzNUZ0dENPOUI5bEgtZWRqMlRGbno5Y0NDcVBhVVNwSkZDLUxuOXJwdkxTY2NoSTFmU09BSzdIbw?oc=5
- https://news.google.com/rss/articles/CBMihAFBVV95cUxQRzFmNjZCXzNyZ01lQ1ZBRzVPWnFwcUtLelR3NHlqbUV4dXdzNk9BbjFDM2xVTlZqM3E2d3lmNzhWMzk2Y0ZBLVVuZ3plVldRQldQRzVTVzg1MFdjczU2LXZpNlhsV1ZqSzBYenFpb0VIUWVtX0VQb0lycG16T2JkSFpBZTg?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxNeWdCcWplQ3hNQnFTZU1POVR2QkZZTHg1QWtqTDh0d1JmWTliSmY5b2VTMmEwQ2FjZnZ2ZUlGRVJHSEVqODhhaEFHXzJHeXRFWEZFdGs5X2ZIX18yTkRhVjlIcjIzN2ZoVXU3MVJFTC1yRVpvLXQzWXo5d3RDdXk4NFlZeFlKZlBmLUp4cGpqaHNLWXdXZzA4b21zckExOV9ueU5pSFRnczRnQU4yYV9vX3ZnaEV0TDFaQ2h3WHdrNlJNaHFPemUyeXUtSkI?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxOd3ZYSUlNZW1pY0RjVlJ6NEhSdUlWM1kxTkUwRG1lNjRMM1Eya0M0SV9yTzFMcXNRYmI4U09zSjRuWWVKZVd5ZnFHZFhaRzRBX3BiRzRmbENCeDB1ckJIMFpSSGVra1hza2FmQ3Z6ZmtpdHdxeVJWY3hVRkVwMlBYMmNXakt4bEJieGYtcW9uY05taHByS1gxVF9Ob1ZNM3lvbGlWakJtYkVBOHp2aWVqTGdrUDNRLXlMRDl3?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxNdEk0U1JITzNid0pDaVR4THVVUm9PbmZHdHdBRklVN1hEMFBKYjUyQlhfZlpRY25BRDVSQU1NV1dUMzBDLWhBNzFReWN0bDdJNVhpNl9zaWtyc19DOXBnbmltaWxyOVVwUUt4cEx3Q3RpRkI1UzVvSloyMUZUY29PR0dYaG14Si1WRG4zU3poaWhQM0U4SzlYY2hONVR5ajdGcUx2WU55V3paXzJGSC1HWS1nWGxPeFh4Y0E?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
