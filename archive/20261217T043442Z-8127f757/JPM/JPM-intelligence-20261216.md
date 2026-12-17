# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-16**
- Market data as_of: **2026-12-16**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-16**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-17T04:45:37.107867+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 16, 'unknown': 0, 'irrelevant': 7})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261216T105710Z-c45f4b06/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 292.0100 |
| Return 1D (%) | 0.5509 |
| Return 1W (%) | -6.6136 |
| Return 1M (%) | -13.6601 |
| Return YTD (%) | -7.6302 |
| Return 1Y (%) | -5.6777 |
| Annualized volatility (%) | 22.6201 |
| Beta vs SPY | 0.7699 |
| Max drawdown (%) | -20.0781 |
| Sharpe (rf=0) | -0.1465 |
| Downside deviation (rf=0, %) | 16.6896 |
| Sortino (rf=0) | -0.1985 |
| Historical VaR 95% (1D, %) | 2.5031 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5273 |
| Tracking error vs SPY (%) | 19.5479 |
| P/E (trailing) | 12.25 |
| P/B | 2.21 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 11.39 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 327.5902 |
| Close vs MA50 (%) | -10.8612 |
| MA200 | 323.7052 |
| Close vs MA200 (%) | -9.7914 |
| RSI (14, Wilder) | 26.0034 |
| MACD (12,26) | -9.8423 |
| MACD signal (9) | -7.3377 |
| MACD histogram | -2.5046 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 304, 'SPY': 304}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 292.0100 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 0.5509 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -6.6136 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -13.6601 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -7.6302 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -5.6777 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.6201 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6896 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.1985 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5273 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.5479 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7699 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.1465 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.3882 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.2487 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 26.0034 -> Oversold momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -2.5046 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -10.8612 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -9.7914 -> Clearly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase: Preferred Yields Now Rival Common Stock Earnings Yields
- Summary: Preferred yields match common stock earnings, boosting investor appeal.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOMkFLMXRxMVVub1lZQTRteVA2LTVUbTZFbHVEN05udU1vWXpkZG9feFJXSEdUdGlCaWNiZnhKbGFJZlhTRU5YR1Q4R2d0eHBpZ1AxSzRQN3N0am5rQzlyTzdUTDF3WFNJSGVPeDhtdlNKWEVoSHhhMHVScXhvQUJONS1NOXpvcTJZUDVJNHIwQXpUNkMwamFnZkpJNVZIbU1sZHZlM0R6WDNEcVNwcENtbA?oc=5>

### President Trump drops Jamie Dimon from lawsuit against JPMorgan - report (JPM)
- Summary: Trump removes Dimon from lawsuit, potentially easing legal pressure on JPM.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxOMVhZZUV1ek41aElHOHNaRzI2MkM0ZmRhQTgtMkVtRER3OTJPb1g4WTdERWxjTVVsNEpNMmlIREpESWQ0WHM4blJGN05DN0pjYTFWSGEwc2UwNGktMnlXUXRLczViekd1am82X0pjdVZlUVZIN09BYjYwZnNJUlVNX3Y3WHZHZTNYVDhMYnNER0YxRnpVcWU0MHp2Wkd6S1dFbFY3NWxLc2gxWlZfNWNv?oc=5>

### JP Morgan Chase & (JPM): 2-year structured note on iShares Bitcoin Trust ETF, 37.45% upside
- Summary: Launch of a 2‑year structured note linked to iShares Bitcoin Trust ETF with 37.45% upside potential.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxOdEVUVEJkZG0wejZEUXoyU0VrcllBSzRhRU9faElmZGxMTG9RMU1wUXlldWt0THpnX3RwWVVmZU9PcUJscnlYNGlEeXNvU2s5bjZWZ1ZfTHQxLUhYMWVRelBDSlNjT0lOaWI5WlZlMGhWZFQ4X3dudzJuYUdVdkc0bXJmOExnZTlyQXd3?oc=5>

### JP Morgan Chase & (JPM): 15-month S&P 500 buffered note with 125% upside cap
- Summary: Introduction of a 15‑month S&P 500 buffered note offering up to 125% upside.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPZzh1U0paZzZuYk9Ta3l3dmtQRXRueFg1dWxiYjMzelM5dGZYUVFqZ3c2OFpWcnZMcDVkdzh3MDItSXFhNFRoWlB2Yl9HLUgzTThGZUtQamdfUVljODRVc0ZkWk5OUDZ2NTRKMVh1aVpWc01DRk5Dd0hmRDgzUFNKLVphMjhsRklBempV?oc=5>

### JP Morgan Chase & (JPM): Russell 2000 buffered note: 15% buffer, up to 122.75% upside
- Summary: Release of a Russell 2000 buffered note with 15% buffer and 122.75% upside cap.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPMUpvbzVXYUFNWTdDUW0telhUeHJPT3NaOTFnX0Q5OXBab0lBNWhSc2E1VEN5SUhGWGV2NmVkRlphYlM0MDRJZ3UzNHcteTh0aHlrWldma2cydFpXRm1wNHZRenRhVVQ2aWdPOExCUVZKLU11akpkOF85emJVQTZXQzNHN19pbWhjYnY4?oc=5>

## HEADWINDS

### Why is JPMorgan Chase stock sliding today?
- Summary: JPM stock is experiencing a slide today, raising concerns among investors.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQenBVQ205bmVaNFk4T3MtQlB3a1QxQ0IzTVBnT2g5Ty01MTMxZ2E5Ym04WG1ya2NRdHdnVmhNMzUxYThiemJkWGl5RzBCTUJiNDJ2aHl2eWJQazBQelhVTEthbkhSam52bmRwbVJNd2FFRXIxUERhNXdzVF90MkQxeUdLblFBNFJOdkdDVGQyM054MFd3RmNlTnNBdW1GRkhpQmxjTWpB?oc=5>

### JPMorgan Chase (JPM) Faces New Defamation Claim Over Trump Account Closures
- Summary: JPM faces a defamation lawsuit regarding Trump account closures, potentially impacting reputation and legal costs.
- Date: 2026-12-15 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiogFBVV95cUxNS05Zd1JEVkhodnRtdmRpekV0RjA1UHpMVk0tdUIxSGxSUmEzWFlIUHhVWVdMMmVSUTl1TnVVbjdEbzZ2Y1diV0hoLThrS0Zvb3RkUkdjZzdocHhRcGRjenYzdzIzR0l0Z2h0cnFhQlFhclA2aGJvZDBiaE41dU44eklkZVdpc29uSjhzTEJBS3Q2bkdEWW9lZ0Q2TXg2WTlRd1E?oc=5>

## CATALYSTS

### JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Summary: JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5>

### JPMorganChase Declares Preferred Stock Dividends
- Summary: JPM declares preferred stock dividends, providing income to shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5>

### JPMorgan Chase (JPM) Adds Paul Ryan To Board And Risk Committee
- Summary: JPMorgan expands its board and risk committee by adding former U.S. Representative Paul Ryan, signaling a strategic governance move.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNZk5fLVE0b1Q4bjUyeXNkMFFEay1Ga0JZNy14eHc1WVR1Mk9mcjJlU3hEOWhhOVFSd1Y3d3FUVzBEdUpveEJMblpDa1gydmZObmg1S0QweWpDZmVKWVpGbmR4V0pHb2YwcC1MRnY1dDl6WXVsakRRSlNwT1MzdWw4YkRMZDFQeHJSeFFMaTZicE54Ym9MSU9KWVdhbVU1SDhiTUVKV3ZmX3ppemJCdElaam5aY2tWeUEtQ19IVHdDdUt5MFZhZ2fSAcsBQVVfeXFMTXhmMzJpbnB5UXV1X1ZqV1EyMWNxeGxMQ3ltY0FDRk50N3hXZlJ0eElycTJ4Y2l6eUZrOE5MLTNSQUVhMTZGbE45V1oyTVpoVWVrNTROLUE5NnhWY0llcVBrTGlvaGprRWY0QlNxSkNTVVJrOHVMM2tsdWNHOWJsZE1LSWMxR0hUcmxVamJ1akdYUUc3NVdBN2F0YXZ3SzYtRjAxejIxV1N4MVBfdVN6SE9Db0VMMTFyLXpsaV9WWjBTN2Z6bVlQWktya1U?oc=5>

### Analysts Offer Insights on Financial Companies: BitGo Holdings, Inc. Class A (BTGO) and JPMorgan Chase (JPM)
- Summary: Analysts discuss JPM's financial outlook and strategy.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwJBVV95cUxNWi1UYVRWa1NpUm8tMmtuTFRRajRwRzdISlhIV3AtTG9NMXhYc1B4N0paX3dhNkpuenAxLXEzUkJlVGg3UWFoQWc3c1ZYS0NPYndaSFJuSVlpU2EySllEM2ZPOHBaWFF5dzZBakdWRzJ4UVdIVk01MnFrR1F5ZnF6bFR1NFd3Q25vM0R1VWNBQk5CdFVJblVadTZTakpsd1dnWkJJTXZEdVRUTDkxVkNDZS1wTVMtcGZkakZCSlMwb3JxeG5scFpSSkhuZ0dzdHhSQmVtV3F0Q1dvVi1IX1kzTkE5UVBrNUlaaGUtRlB1LTBpNEJSQWQ2clp0eEdSc2dSQjgxbThGSXVHZzdGV2NPTlFqNA?oc=5>

### JPMorgan, BofA to lend to NY semiconductor plants covered under US-Japan deal - Nikkei (JPM)
- Summary: JPM and BofA will provide loans to semiconductor plants under a US-Japan agreement.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPd3VfTDFtOGRmb1VkQUlvZm9CZ0k0Nl9MUExVM1F0UFowWUdpMV9TSlgxNmgyOU5wY3VYVnZGMmppOWhtNVVDMUlXeDRRVGNYX2ZVRnRwMUxFN0tDLWRVdG9UMDBsWWJaSS01NndzQnp3RjJSR2NESlVGcjRpSHBCUDFDSU1KeUJSRTIxT1prV1BaUHpaU3FJX2pOY2NSLVJtV3VBMGJKY0JyZEJEdm1YTko3YjNrYURRWlV6SWhEVzg?oc=5>

### JP Morgan Chase & (JPM): Trigger PLUS notes tied to Broadcom stock, 2-year term
- Summary: JPM issues Trigger PLUS notes linked to Broadcom stock for a two‑year term.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNjUwX0lQTmpYdGI2RGRWMHZZQ1NkeDBlTVVvWGFlUHpFWmhTNV95OTd1OW9PMWt6MnI3bEM3TllwU1MteEtGcVRLcWlJQWpUQ0VJOGFELUlNTnd3OGlBU3RHbDlCRlB1NVVhbHlaVVR1T1M1Y0F0eExiMktSTWQ1Umx6bzFLY0QzUTBN?oc=5>

### JPMorgan Stock Nears a Bear Market After Plunging 19% From Its August High
- Summary: JPM stock has fallen 19% from its August peak, approaching bear‑market territory.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxORHVyNXozczZic2dvVi1ISEdId1ZUbDBxUG1sV2F3cnUzSWstMXJmRVlyQUFPWnFOYzZWWmdrR1FjYVp4VWIta3dWRi0xZ1dHcTctckxrTUpYZER0QVRfbzBHemVOem5CeFRfdXhXajZDMHp6YnJNMzl6cEF3RUI4V3BfdHd4c2VuZkFrVjZtdzZESmFUUnhwM3M4ZUFQdw?oc=5>

### What Does JPMorgan Chase (JPM) Face After Trump Added A Defamation Claim?
- Summary: JPM faces a lawsuit from former President Trump alleging defamation, potentially impacting legal costs and reputation.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQUXJIbjcxSHQwOF9VdlBCWFRVa2NCRnRIWTh0NEdLSmxidzhKdlMtVUZhX0VtXzZuTXZiaV9YWF9tc2ZyRTZnbU42clZWYWJJRnhuRTloOHBMYm55V2otbjlWVjlxWVBIMmRMdnROZnYtcWlPZ1FRZnBETl8tMXVEVlRUbXpSdVpVTjM3bXM5R3FxbmlEVGF2SldHTW92cXRlQWkwZ1BJbTQ4M05HZVVlNDZVWXFFQ3lsTFdsMjgyMi1ubzhoQlHSAcsBQVVfeXFMUDBUbnc5WU9hSm5fTGtMY2U1TWkyVmlsVEdsNFZSVC1nQ0h1VDVZVTVrY1RGY0VWR1dPUjRXUHNzbjB2QXJnc0VSXzMza2J5MnFIZlhHcTd5YmtWVXN6YTdDV05WT3Vhc2JKVzA3VjhVNHROMk5SWE9lNG9lUWFXcjg3bkc4QTlHUEEtZHhqSll0Q2MxMEMtaFBiNDJuLWM2bkM5RUJqOG1WQXJxc1dyZnN2TmJYa01wUUo3YVlST1Q4czhscWZBME40MzQ?oc=5>

### JPMorgan Chase Closes $3 Billion Subordinated Notes Offering
- Summary: JPMorgan Chase completed a $3 billion subordinated notes issuance to raise capital.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxNSVJvQW9yZ05UVFY1QlEwTzVoWUVMdWo5Mkd6dUp6SFd2UV9EbjZkQy1UbjFsam1acG5ualY0eFdwSHlQcGtuWl9iRl9XRkhNYWhMWUkzdURpdlJycDNLbVd3Q1dkZzNvNjNodTUycWVNSWxfYjBhcVVNNGkzNkcybG5iMEkzLWJVUHJES0R2MU8xbGpMejlDc2E5NS1Uc184aW1IYjNHU0wwRTkwWjhUWQ?oc=5>

## RISKS

### JPMorgan Chase (JPM) Says Fed Likely to Hike Rates Only Once in 2027
- Summary: Fed rate hike forecast may influence long-term strategy.
- Date: 2026-12-11 | Impact: low | Horizon: long | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxPajRDZVdydmhtUDdCaEZ3NDd0QnY1Q2JTTWhTTVZkMG5ISDZVd08xOXEzV0x4RlhreUMwZGtzWHJMX284TXR6dkNhRy02X3hJd3c3b3BIeWdiNEpUNHlUN21QdFJFY3h3NXplMWVRR2t2VXBhamxXLVNYN0hTZFZzZV9oOXhPSHdwTVhuazM1U1NfYmdVeEpYV2kyNko?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.25** | **2.21** | **N/A** | **10.20** | **775,464,615,936.00 USD** | **-5.68** |
| BAC | 10.69 | 1.14 | N/A | 3.40 | 308,991,361,024.00 USD | -16.43 |
| C | 10.28 | 0.91 | N/A | 8.00 | 174,557,855,744.00 USD | -3.27 |
| WFC | 10.41 | 1.40 | N/A | 0.40 | 222,857,363,456.00 USD | -17.66 |

Peers fetched as_of: 2026-12-16; JPM reuses existing data (market data as_of: 2026-12-16); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-16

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

- https://news.google.com/rss/articles/CBMisAFBVV95cUxOMkFLMXRxMVVub1lZQTRteVA2LTVUbTZFbHVEN05udU1vWXpkZG9feFJXSEdUdGlCaWNiZnhKbGFJZlhTRU5YR1Q4R2d0eHBpZ1AxSzRQN3N0am5rQzlyTzdUTDF3WFNJSGVPeDhtdlNKWEVoSHhhMHVScXhvQUJONS1NOXpvcTJZUDVJNHIwQXpUNkMwamFnZkpJNVZIbU1sZHZlM0R6WDNEcVNwcENtbA?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxOMVhZZUV1ek41aElHOHNaRzI2MkM0ZmRhQTgtMkVtRER3OTJPb1g4WTdERWxjTVVsNEpNMmlIREpESWQ0WHM4blJGN05DN0pjYTFWSGEwc2UwNGktMnlXUXRLczViekd1am82X0pjdVZlUVZIN09BYjYwZnNJUlVNX3Y3WHZHZTNYVDhMYnNER0YxRnpVcWU0MHp2Wkd6S1dFbFY3NWxLc2gxWlZfNWNv?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxOdEVUVEJkZG0wejZEUXoyU0VrcllBSzRhRU9faElmZGxMTG9RMU1wUXlldWt0THpnX3RwWVVmZU9PcUJscnlYNGlEeXNvU2s5bjZWZ1ZfTHQxLUhYMWVRelBDSlNjT0lOaWI5WlZlMGhWZFQ4X3dudzJuYUdVdkc0bXJmOExnZTlyQXd3?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPZzh1U0paZzZuYk9Ta3l3dmtQRXRueFg1dWxiYjMzelM5dGZYUVFqZ3c2OFpWcnZMcDVkdzh3MDItSXFhNFRoWlB2Yl9HLUgzTThGZUtQamdfUVljODRVc0ZkWk5OUDZ2NTRKMVh1aVpWc01DRk5Dd0hmRDgzUFNKLVphMjhsRklBempV?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPMUpvbzVXYUFNWTdDUW0telhUeHJPT3NaOTFnX0Q5OXBab0lBNWhSc2E1VEN5SUhGWGV2NmVkRlphYlM0MDRJZ3UzNHcteTh0aHlrWldma2cydFpXRm1wNHZRenRhVVQ2aWdPOExCUVZKLU11akpkOF85emJVQTZXQzNHN19pbWhjYnY4?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQenBVQ205bmVaNFk4T3MtQlB3a1QxQ0IzTVBnT2g5Ty01MTMxZ2E5Ym04WG1ya2NRdHdnVmhNMzUxYThiemJkWGl5RzBCTUJiNDJ2aHl2eWJQazBQelhVTEthbkhSam52bmRwbVJNd2FFRXIxUERhNXdzVF90MkQxeUdLblFBNFJOdkdDVGQyM054MFd3RmNlTnNBdW1GRkhpQmxjTWpB?oc=5
- https://news.google.com/rss/articles/CBMiogFBVV95cUxNS05Zd1JEVkhodnRtdmRpekV0RjA1UHpMVk0tdUIxSGxSUmEzWFlIUHhVWVdMMmVSUTl1TnVVbjdEbzZ2Y1diV0hoLThrS0Zvb3RkUkdjZzdocHhRcGRjenYzdzIzR0l0Z2h0cnFhQlFhclA2aGJvZDBiaE41dU44eklkZVdpc29uSjhzTEJBS3Q2bkdEWW9lZ0Q2TXg2WTlRd1E?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNZk5fLVE0b1Q4bjUyeXNkMFFEay1Ga0JZNy14eHc1WVR1Mk9mcjJlU3hEOWhhOVFSd1Y3d3FUVzBEdUpveEJMblpDa1gydmZObmg1S0QweWpDZmVKWVpGbmR4V0pHb2YwcC1MRnY1dDl6WXVsakRRSlNwT1MzdWw4YkRMZDFQeHJSeFFMaTZicE54Ym9MSU9KWVdhbVU1SDhiTUVKV3ZmX3ppemJCdElaam5aY2tWeUEtQ19IVHdDdUt5MFZhZ2fSAcsBQVVfeXFMTXhmMzJpbnB5UXV1X1ZqV1EyMWNxeGxMQ3ltY0FDRk50N3hXZlJ0eElycTJ4Y2l6eUZrOE5MLTNSQUVhMTZGbE45V1oyTVpoVWVrNTROLUE5NnhWY0llcVBrTGlvaGprRWY0QlNxSkNTVVJrOHVMM2tsdWNHOWJsZE1LSWMxR0hUcmxVamJ1akdYUUc3NVdBN2F0YXZ3SzYtRjAxejIxV1N4MVBfdVN6SE9Db0VMMTFyLXpsaV9WWjBTN2Z6bVlQWktya1U?oc=5
- https://news.google.com/rss/articles/CBMikwJBVV95cUxNWi1UYVRWa1NpUm8tMmtuTFRRajRwRzdISlhIV3AtTG9NMXhYc1B4N0paX3dhNkpuenAxLXEzUkJlVGg3UWFoQWc3c1ZYS0NPYndaSFJuSVlpU2EySllEM2ZPOHBaWFF5dzZBakdWRzJ4UVdIVk01MnFrR1F5ZnF6bFR1NFd3Q25vM0R1VWNBQk5CdFVJblVadTZTakpsd1dnWkJJTXZEdVRUTDkxVkNDZS1wTVMtcGZkakZCSlMwb3JxeG5scFpSSkhuZ0dzdHhSQmVtV3F0Q1dvVi1IX1kzTkE5UVBrNUlaaGUtRlB1LTBpNEJSQWQ2clp0eEdSc2dSQjgxbThGSXVHZzdGV2NPTlFqNA?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPd3VfTDFtOGRmb1VkQUlvZm9CZ0k0Nl9MUExVM1F0UFowWUdpMV9TSlgxNmgyOU5wY3VYVnZGMmppOWhtNVVDMUlXeDRRVGNYX2ZVRnRwMUxFN0tDLWRVdG9UMDBsWWJaSS01NndzQnp3RjJSR2NESlVGcjRpSHBCUDFDSU1KeUJSRTIxT1prV1BaUHpaU3FJX2pOY2NSLVJtV3VBMGJKY0JyZEJEdm1YTko3YjNrYURRWlV6SWhEVzg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNjUwX0lQTmpYdGI2RGRWMHZZQ1NkeDBlTVVvWGFlUHpFWmhTNV95OTd1OW9PMWt6MnI3bEM3TllwU1MteEtGcVRLcWlJQWpUQ0VJOGFELUlNTnd3OGlBU3RHbDlCRlB1NVVhbHlaVVR1T1M1Y0F0eExiMktSTWQ1Umx6bzFLY0QzUTBN?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxORHVyNXozczZic2dvVi1ISEdId1ZUbDBxUG1sV2F3cnUzSWstMXJmRVlyQUFPWnFOYzZWWmdrR1FjYVp4VWIta3dWRi0xZ1dHcTctckxrTUpYZER0QVRfbzBHemVOem5CeFRfdXhXajZDMHp6YnJNMzl6cEF3RUI4V3BfdHd4c2VuZkFrVjZtdzZESmFUUnhwM3M4ZUFQdw?oc=5
- https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBSUVl2Yi04RzNuZ0FBZXE4eF9IdFBhSDcyUzlnQmpGbFl5aTRTaVpLRkxkeDN4ZlZEenJBVGNQRnhwOEZuSXkzLXNGVnMtckxyX1ZGNEJEbEVjZjk1MzV4VnIweU9sVWs?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQUXJIbjcxSHQwOF9VdlBCWFRVa2NCRnRIWTh0NEdLSmxidzhKdlMtVUZhX0VtXzZuTXZiaV9YWF9tc2ZyRTZnbU42clZWYWJJRnhuRTloOHBMYm55V2otbjlWVjlxWVBIMmRMdnROZnYtcWlPZ1FRZnBETl8tMXVEVlRUbXpSdVpVTjM3bXM5R3FxbmlEVGF2SldHTW92cXRlQWkwZ1BJbTQ4M05HZVVlNDZVWXFFQ3lsTFdsMjgyMi1ubzhoQlHSAcsBQVVfeXFMUDBUbnc5WU9hSm5fTGtMY2U1TWkyVmlsVEdsNFZSVC1nQ0h1VDVZVTVrY1RGY0VWR1dPUjRXUHNzbjB2QXJnc0VSXzMza2J5MnFIZlhHcTd5YmtWVXN6YTdDV05WT3Vhc2JKVzA3VjhVNHROMk5SWE9lNG9lUWFXcjg3bkc4QTlHUEEtZHhqSll0Q2MxMEMtaFBiNDJuLWM2bkM5RUJqOG1WQXJxc1dyZnN2TmJYa01wUUo3YVlST1Q4czhscWZBME40MzQ?oc=5
- https://news.google.com/rss/articles/CBMisAFBVV95cUxNSVJvQW9yZ05UVFY1QlEwTzVoWUVMdWo5Mkd6dUp6SFd2UV9EbjZkQy1UbjFsam1acG5ualY0eFdwSHlQcGtuWl9iRl9XRkhNYWhMWUkzdURpdlJycDNLbVd3Q1dkZzNvNjNodTUycWVNSWxfYjBhcVVNNGkzNkcybG5iMEkzLWJVUHJES0R2MU8xbGpMejlDc2E5NS1Uc184aW1IYjNHU0wwRTkwWjhUWQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPajRDZVdydmhtUDdCaEZ3NDd0QnY1Q2JTTWhTTVZkMG5ISDZVd08xOXEzV0x4RlhreUMwZGtzWHJMX284TXR6dkNhRy02X3hJd3c3b3BIeWdiNEpUNHlUN21QdFJFY3h3NXplMWVRR2t2VXBhamxXLVNYN0hTZFZzZV9oOXhPSHdwTVhuazM1U1NfYmdVeEpYV2kyNko?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
