# JPM Intelligence Report

- ticker: **JPM**
- Report as_of: **2026-12-17**
- Market data as_of: **2026-12-17**
- Quant sources: https://finance.yahoo.com/quote/JPM/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/JPM/key-statistics/
- AI analysis snapshot as_of: **2026-12-17**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-18T04:14:54.952491+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 1, 'ai': 18, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **13** exact headline/source/date matches; prior report **20261217T043442Z-8127f757/JPM** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **4**; {'low_uncalibrated_model_confidence': 3, 'positive_sentiment_in_headwinds': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 14 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 16.67%; oldest publication 2026-12-10

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 300.9000 |
| Return 1D (%) | 3.0444 |
| Return 1W (%) | -0.7520 |
| Return 1M (%) | -8.8071 |
| Return YTD (%) | -4.8181 |
| Return 1Y (%) | -2.6302 |
| Annualized volatility (%) | 22.8259 |
| Beta vs SPY | 0.7800 |
| Max drawdown (%) | -20.0781 |
| Sharpe (rf=0) | -0.0033 |
| Downside deviation (rf=0, %) | 16.6886 |
| Sortino (rf=0) | -0.0045 |
| Historical VaR 95% (1D, %) | 2.5031 |
| Historical ES 95% (1D, %) | 3.2748 |
| Correlation vs SPY | 0.5398 |
| Tracking error vs SPY (%) | 19.5257 |
| P/E (trailing) | 12.62 |
| P/B | 2.27 |
| EV/EBITDA | N/A |
| Revenue growth (%) | 10.20 |
| Forward P/E (estimate) | 11.73 |
| Gross margin (%) | 0.00 |
| Operating margin (%) | 44.79 |
| Return on equity (%) | 18.01 |
| Free cash flow yield (%) | N/A |
| MA50 | 327.0166 |
| Close vs MA50 (%) | -7.9863 |
| MA200 | 323.7345 |
| Close vs MA200 (%) | -7.0535 |
| RSI (14, Wilder) | 37.1804 |
| MACD (12,26) | -9.4921 |
| MACD signal (9) | -7.7686 |
| MACD histogram | -1.7234 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'JPM': 305, 'SPY': 305}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 300.9000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 3.0444 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: -0.7520 -> Adjusted price fell over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: -8.8071 -> Adjusted price fell over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -4.8181 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: -2.6302 -> Adjusted price fell over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 22.8259 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 16.6886 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: -0.0045 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.5031 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.2748 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.5398 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 19.5257 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.7800 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -20.0781 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: -0.0033 -> Negative risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 11.7349 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 0.0000 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 44.7880 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 18.0130 -> Adjusted price rose over this period.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 12.6216 -> Low trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 37.1804 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: -1.7234 -> Negative momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -7.9863 -> Clearly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: -7.0535 -> Clearly below the moving-average trend level.

## TAILWINDS

### JPMorgan Chase: Preferred Yields Now Rival Common Stock Earnings Yields
- Summary: Preferred yields match common stock earnings, boosting investor appeal.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMisAFBVV95cUxOMkFLMXRxMVVub1lZQTRteVA2LTVUbTZFbHVEN05udU1vWXpkZG9feFJXSEdUdGlCaWNiZnhKbGFJZlhTRU5YR1Q4R2d0eHBpZ1AxSzRQN3N0am5rQzlyTzdUTDF3WFNJSGVPeDhtdlNKWEVoSHhhMHVScXhvQUJONS1NOXpvcTJZUDVJNHIwQXpUNkMwamFnZkpJNVZIbU1sZHZlM0R6WDNEcVNwcENtbA?oc=5>

### JP Morgan Chase & (JPM): 15-month S&P 500 buffered note with 125% upside cap
- Summary: Introduction of a 15‑month S&P 500 buffered note offering up to 125% upside.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxPZzh1U0paZzZuYk9Ta3l3dmtQRXRueFg1dWxiYjMzelM5dGZYUVFqZ3c2OFpWcnZMcDVkdzh3MDItSXFhNFRoWlB2Yl9HLUgzTThGZUtQamdfUVljODRVc0ZkWk5OUDZ2NTRKMVh1aVpWc01DRk5Dd0hmRDgzUFNKLVphMjhsRklBempV?oc=5>

### JPMorgan Launches U.S. Analyst ETF With $250 Million Seed
- Summary: JPMorgan introduced a U.S. Analyst ETF, seeded with $250M, expanding its product offerings.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxPdU43QzBIMEJMNGRUY3hZdkUyVE5SSTNVLXdTbGswREtDdzl0RjI2T3dfblNfNHM1a3ZIMnpNbGN0MERKTHpjLUh5bFQyQ1dsZk11NWhSOWNmWHF1eXdFdGlKc18tZlY5bFRkRHRHQnJScld2RnlDa3Rjb0pva01WN29HUDZPV1JIVVRBOTB1VDNMbTlqeDVDaEtzanlqZU9CaFpNLXVaRVJxRGhYX21vRDJzU2hmc0JoZ203b0J3?oc=5>

## HEADWINDS

### Why is JPMorgan Chase stock sliding today?
- Summary: JPM stock is experiencing a slide today, raising concerns among investors.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxQenBVQ205bmVaNFk4T3MtQlB3a1QxQ0IzTVBnT2g5Ty01MTMxZ2E5Ym04WG1ya2NRdHdnVmhNMzUxYThiemJkWGl5RzBCTUJiNDJ2aHl2eWJQazBQelhVTEthbkhSam52bmRwbVJNd2FFRXIxUERhNXdzVF90MkQxeUdLblFBNFJOdkdDVGQyM054MFd3RmNlTnNBdW1GRkhpQmxjTWpB?oc=5>

### JPMorgan Chase (JPM) Up 3.0% and Still Undervalued
- Summary: Stock rose 3%, yet analysts view it as undervalued, indicating potential upside.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5>

## CATALYSTS

### JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Summary: JPMorgan Chase & Co. (JPM) Declares Series CC Preferred Stock Dividends
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5>

### JPMorganChase Declares Preferred Stock Dividends
- Summary: JPM declares preferred stock dividends, providing income to shareholders.
- Date: 2026-12-15 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5>

### JPMorgan, BofA to lend to NY semiconductor plants covered under US-Japan deal - Nikkei (JPM)
- Summary: JPM and BofA will provide loans to semiconductor plants under a US-Japan agreement.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiwAFBVV95cUxPd3VfTDFtOGRmb1VkQUlvZm9CZ0k0Nl9MUExVM1F0UFowWUdpMV9TSlgxNmgyOU5wY3VYVnZGMmppOWhtNVVDMUlXeDRRVGNYX2ZVRnRwMUxFN0tDLWRVdG9UMDBsWWJaSS01NndzQnp3RjJSR2NESlVGcjRpSHBCUDFDSU1KeUJSRTIxT1prV1BaUHpaU3FJX2pOY2NSLVJtV3VBMGJKY0JyZEJEdm1YTko3YjNrYURRWlV6SWhEVzg?oc=5>

### JP Morgan Chase & (JPM): Trigger PLUS notes tied to Broadcom stock, 2-year term
- Summary: JPM issues Trigger PLUS notes linked to Broadcom stock for a two‑year term.
- Date: 2026-12-16 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNjUwX0lQTmpYdGI2RGRWMHZZQ1NkeDBlTVVvWGFlUHpFWmhTNV95OTd1OW9PMWt6MnI3bEM3TllwU1MteEtGcVRLcWlJQWpUQ0VJOGFELUlNTnd3OGlBU3RHbDlCRlB1NVVhbHlaVVR1T1M1Y0F0eExiMktSTWQ1Umx6bzFLY0QzUTBN?oc=5>

### What Does JPMorgan Chase (JPM) Face After Trump Added A Defamation Claim?
- Summary: JPM faces a lawsuit from former President Trump alleging defamation, potentially impacting legal costs and reputation.
- Date: 2026-12-16 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQUXJIbjcxSHQwOF9VdlBCWFRVa2NCRnRIWTh0NEdLSmxidzhKdlMtVUZhX0VtXzZuTXZiaV9YWF9tc2ZyRTZnbU42clZWYWJJRnhuRTloOHBMYm55V2otbjlWVjlxWVBIMmRMdnROZnYtcWlPZ1FRZnBETl8tMXVEVlRUbXpSdVpVTjM3bXM5R3FxbmlEVGF2SldHTW92cXRlQWkwZ1BJbTQ4M05HZVVlNDZVWXFFQ3lsTFdsMjgyMi1ubzhoQlHSAcsBQVVfeXFMUDBUbnc5WU9hSm5fTGtMY2U1TWkyVmlsVEdsNFZSVC1nQ0h1VDVZVTVrY1RGY0VWR1dPUjRXUHNzbjB2QXJnc0VSXzMza2J5MnFIZlhHcTd5YmtWVXN6YTdDV05WT3Vhc2JKVzA3VjhVNHROMk5SWE9lNG9lUWFXcjg3bkc4QTlHUEEtZHhqSll0Q2MxMEMtaFBiNDJuLWM2bkM5RUJqOG1WQXJxc1dyZnN2TmJYa01wUUo3YVlST1Q4czhscWZBME40MzQ?oc=5>

### JPMorgan Chase (JPM) Adds Paul Ryan To Board And Risk Committee
- Summary: JPMorgan expands its board and risk committee by adding former U.S. Representative Paul Ryan, signaling a strategic governance move.
- Date: 2026-12-14 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxNZk5fLVE0b1Q4bjUyeXNkMFFEay1Ga0JZNy14eHc1WVR1Mk9mcjJlU3hEOWhhOVFSd1Y3d3FUVzBEdUpveEJMblpDa1gydmZObmg1S0QweWpDZmVKWVpGbmR4V0pHb2YwcC1MRnY1dDl6WXVsakRRSlNwT1MzdWw4YkRMZDFQeHJSeFFMaTZicE54Ym9MSU9KWVdhbVU1SDhiTUVKV3ZmX3ppemJCdElaam5aY2tWeUEtQ19IVHdDdUt5MFZhZ2fSAcsBQVVfeXFMTXhmMzJpbnB5UXV1X1ZqV1EyMWNxeGxMQ3ltY0FDRk50N3hXZlJ0eElycTJ4Y2l6eUZrOE5MLTNSQUVhMTZGbE45V1oyTVpoVWVrNTROLUE5NnhWY0llcVBrTGlvaGprRWY0QlNxSkNTVVJrOHVMM2tsdWNHOWJsZE1LSWMxR0hUcmxVamJ1akdYUUc3NVdBN2F0YXZ3SzYtRjAxejIxV1N4MVBfdVN6SE9Db0VMMTFyLXpsaV9WWjBTN2Z6bVlQWktya1U?oc=5>

### JPMorgan Chase (JPM) Says There’s Still Time for a Santa Claus Rally
- Summary: Management believes a Santa Claus rally remains possible, suggesting bullish outlook.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOMGZ2eWhheVA1UzBMZ2pKcVJhcVRrZFRNOUhmcUgwUWc1NDZNa3ZaZ1lsMi1VZWJUU3NMMDROT1F1ZmNnREhObDZicy00eTVRVzlhT0ExQnZOLUhtT0cyWkkwTUo1cEZBYkxjUHZWSjA4cnVTMTNYY3BMZExzVzhJR2U4VDBUdEtPS241bWVLaWFTRVN2V1BFZHFCZw?oc=5>

### JPMorgan Chase (JPM) Could Be 21% Undervalued Following Recent Debt Issuance
- Summary: JPM may be undervalued after recent debt issuance, suggesting potential upside for investors.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixAFBVV95cUxPV0laSmJOa2NTVnlpY0RKWDVaWmx4bTB1U3FyUnF5dk1SU05LS0JxTjNucm1CRGlPaE03dC1sRF80dVRiMXhncUtLRzFsQVIwLUdoY3Q4UmRFSnROdGRUOHVpaG11ekszdGpIVFRZS1RQcWlMN1BWV0RiWjhtMldsMGtjUWhLSDlhRXhSQmxRQU5adGhlYncyWXVQTkp4eXNpOHhTYmdCaDRjb1Z4VXE2SHVfTTlOdXU5MndQS1BVY2ZKQUVY?oc=5>

### JPMorgan Stock Forecast 2027: Could AI Agents Drive the Bank's Next Wave of Growth?
- Summary: Analysts forecast AI agents could boost JPM's growth by 2027, indicating future earnings potential.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMirwFBVV95cUxPNTRKY1pNTFAwSTRQWVJ3aGdWTUMxYzgzcHc0dkJiQmtpTUswTEV1UHFPZkQ5QTdzRnNvNlZvS3dhb3pHbmpyS2FLMzl3NVV5b1Q3SFk3MG5kUmMwQzJxZkd1cWw1Nk5iN0hKUHBBZFVIcGFYU2p4Q3Rtb05GaFVnc1pkY0tqSWs1b2RoRXZYazcwSTZuTVZIdjF4RVZIcHVDekhrTjJFSEpISzFreW1z?oc=5>

### J.P. Morgan Releases 2026 Healthcare Investment Survey
- Summary: JPM released a 2026 healthcare investment survey, providing insights into sector trends.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxOczA1eGN1S19fSEs5Q25oTjBSaTFVNjhJbzNhN0VtTFpsUGNWbnRGSG5CY09fUU1KWW9STUI1Nk9HZmVveTA1SXd4bWhOSGNoT1gwb0lBRHE3NExMWGNTbjZpUlYxMTVkR1YtVVpDeXU2SE5FS0lydGpDYzRhZkJINFJYdEZhRTE4ZDR3OGFMXzVCRXlPLVp3ZDFNeTNFSW1MVHNJUThxbHFzOW15X1FiM3pmZmVCeDVucmFtWA?oc=5>

### J.P. Morgan Survey Underscores Not-for-Profit Healthcare Investment...
- Summary: Survey highlights not-for-profit healthcare investment opportunities, offering strategic guidance for stakeholders.
- Date: 2026-12-17 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaGZBV3FydS1jdjdXTzEyUGdUcmhBSUhjUXJKVVZQbUEzbDkwT2xHQTFRNUZSRHBkN2ZyQ0hfSEFmRTRZaE5XSTRkTDZtMWxQVm5COVhaRk4zZUc2Vk1Bc2U0bGtBemdPd1NhNGd6RGxqZjNHS0VnVmx4SUtwYjVHTFhTYUxkaE5sbi1EeVR5STJ0b2J0ZEE0YTFZTS14ZTgtLV85eUNmREd4Z09reUhWaWlObzYtUWo4SkttUmV0WFBzVVhWWHdPaA?oc=5>

### JPMorgan Chase (NYSE:JPM) Shakes Off a Soft Midday Patch to Finish Higher
- Summary: JPM shares recovered from a midday dip, closing higher on the day.
- Date: 2026-12-17 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxNVTJrSzhHMVlBVWQxUGREX25jQl9XTkhmNTI4UHFhNElRaERsT242RnpoX0huSXhXdDZYV1NXTHoxZldiclAwNGxXVXZNS205dS1fZ2d4NnZRdXJ0bllwUWlqU296dVR2ZmdmTm1ObVpkMWoxZndVcFNqeFcwdmE0cmNnM2wyeXhpN3JkekVyZlJ5YzJXQi14YzVPdXR6UmUwT1hlRDJFcw?oc=5>

### JPMorgan Forecasts $140 Billion Of Stock Buying Into Year’s End
- Summary: JPMorgan projects $140B in stock purchases by year-end, signaling confidence in its valuation and a bullish stance on future earnings.
- Date: 2026-12-17 | Impact: medium | Horizon: medium | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5>

### JPMorgan Stock Nears a Bear Market After Plunging 19% From Its August High
- Summary: JPMorgan shares fell 19% from August highs, approaching bear market territory, reflecting investor concerns over earnings and market conditions.
- Date: 2026-12-14 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxORHVyNXozczZic2dvVi1ISEdId1ZUbDBxUG1sV2F3cnUzSWstMXJmRVlyQUFPWnFOYzZWWmdrR1FjYVp4VWIta3dWRi0xZ1dHcTctckxrTUpYZER0QVRfbzBHemVOem5CeFRfdXhXajZDMHp6YnJNMzl6cEF3RUI4V3BfdHd4c2VuZkFrVjZtdzZESmFUUnhwM3M4ZUFQdw?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **JPM** | **12.62** | **2.27** | **N/A** | **10.20** | **799,072,911,360.00 USD** | **-2.63** |
| BAC | 11.00 | 1.17 | N/A | 3.40 | 318,168,662,016.00 USD | -13.53 |
| C | 10.55 | 0.94 | N/A | 8.00 | 179,208,978,432.00 USD | -0.85 |
| WFC | 10.79 | 1.46 | N/A | 0.40 | 230,992,379,904.00 USD | -15.02 |

Peers fetched as_of: 2026-12-17; JPM reuses existing data (market data as_of: 2026-12-17); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-13
- Next expected earnings: 2027-01-14 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-17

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
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxPZzh1U0paZzZuYk9Ta3l3dmtQRXRueFg1dWxiYjMzelM5dGZYUVFqZ3c2OFpWcnZMcDVkdzh3MDItSXFhNFRoWlB2Yl9HLUgzTThGZUtQamdfUVljODRVc0ZkWk5OUDZ2NTRKMVh1aVpWc01DRk5Dd0hmRDgzUFNKLVphMjhsRklBempV?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxPdU43QzBIMEJMNGRUY3hZdkUyVE5SSTNVLXdTbGswREtDdzl0RjI2T3dfblNfNHM1a3ZIMnpNbGN0MERKTHpjLUh5bFQyQ1dsZk11NWhSOWNmWHF1eXdFdGlKc18tZlY5bFRkRHRHQnJScld2RnlDa3Rjb0pva01WN29HUDZPV1JIVVRBOTB1VDNMbTlqeDVDaEtzanlqZU9CaFpNLXVaRVJxRGhYX21vRDJzU2hmc0JoZ203b0J3?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxQenBVQ205bmVaNFk4T3MtQlB3a1QxQ0IzTVBnT2g5Ty01MTMxZ2E5Ym04WG1ya2NRdHdnVmhNMzUxYThiemJkWGl5RzBCTUJiNDJ2aHl2eWJQazBQelhVTEthbkhSam52bmRwbVJNd2FFRXIxUERhNXdzVF90MkQxeUdLblFBNFJOdkdDVGQyM054MFd3RmNlTnNBdW1GRkhpQmxjTWpB?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxPVUdFcU5NYkNNWGJNSWJydVlZRWtXd3lSZ19KODd0TmtvdFpYdlIxQTB0S2NyZ25nM3FsRFpsejVpcnQyejJEVDhIdEhTcGt5OGs3RmFjZDNkU1JsRDBST2drYjEyUkRDRXdXbW91dGhZeDdSd3pyQ2pLczlKLVIyMXJVZnJ0WVprNnk4SVJn?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxOQWJxQmZxUHFLY2gxVFRJRi1QR3UxUUdyT3JKZzlaTFlLd1Q1cTIxaGltRTRDN3owOVZSV0pOdVF4R1F3M2QxdThibUFWaXRVcmNMWk12LVRLVDJHck9HSzdpX1dhcjlVb0tYakd5WmRfd0o4ZUdZV3JkMDhFVlVrLWQ3cUtSRmdNTEFLOUlqSzkzbDhOQjBLSlhsbFFueGlLWTJxUS0yTmVOZzRUVXhlTV9YOXFXcmo2V3N1ZURBamh1QmZIVi1n?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQU2pCYVgtZG9udmpMbmlHdFk1ZmlqQTRqaTBEc2psSTdvbU5yUE8xMVZiU3Q4c05JT0dpVmNPeG1rVU1vYU1WQkpBdjVaTVdyTUZ5UnlvVVVhaXB2ZlY0cllvSnJsd0V0cHYxNVpwcG9OVVV5Z0hEa2lraGItamloeEhUaENaTWd4R3pNZWpnNWZvWHdVTlNVX2d6MjkwV3dKc2lQUmZIMUU?oc=5
- https://news.google.com/rss/articles/CBMiwAFBVV95cUxPd3VfTDFtOGRmb1VkQUlvZm9CZ0k0Nl9MUExVM1F0UFowWUdpMV9TSlgxNmgyOU5wY3VYVnZGMmppOWhtNVVDMUlXeDRRVGNYX2ZVRnRwMUxFN0tDLWRVdG9UMDBsWWJaSS01NndzQnp3RjJSR2NESlVGcjRpSHBCUDFDSU1KeUJSRTIxT1prV1BaUHpaU3FJX2pOY2NSLVJtV3VBMGJKY0JyZEJEdm1YTko3YjNrYURRWlV6SWhEVzg?oc=5
- https://news.google.com/rss/articles/CBMiiwFBVV95cUxQNjUwX0lQTmpYdGI2RGRWMHZZQ1NkeDBlTVVvWGFlUHpFWmhTNV95OTd1OW9PMWt6MnI3bEM3TllwU1MteEtGcVRLcWlJQWpUQ0VJOGFELUlNTnd3OGlBU3RHbDlCRlB1NVVhbHlaVVR1T1M1Y0F0eExiMktSTWQ1Umx6bzFLY0QzUTBN?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQUXJIbjcxSHQwOF9VdlBCWFRVa2NCRnRIWTh0NEdLSmxidzhKdlMtVUZhX0VtXzZuTXZiaV9YWF9tc2ZyRTZnbU42clZWYWJJRnhuRTloOHBMYm55V2otbjlWVjlxWVBIMmRMdnROZnYtcWlPZ1FRZnBETl8tMXVEVlRUbXpSdVpVTjM3bXM5R3FxbmlEVGF2SldHTW92cXRlQWkwZ1BJbTQ4M05HZVVlNDZVWXFFQ3lsTFdsMjgyMi1ubzhoQlHSAcsBQVVfeXFMUDBUbnc5WU9hSm5fTGtMY2U1TWkyVmlsVEdsNFZSVC1nQ0h1VDVZVTVrY1RGY0VWR1dPUjRXUHNzbjB2QXJnc0VSXzMza2J5MnFIZlhHcTd5YmtWVXN6YTdDV05WT3Vhc2JKVzA3VjhVNHROMk5SWE9lNG9lUWFXcjg3bkc4QTlHUEEtZHhqSll0Q2MxMEMtaFBiNDJuLWM2bkM5RUJqOG1WQXJxc1dyZnN2TmJYa01wUUo3YVlST1Q4czhscWZBME40MzQ?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxNZk5fLVE0b1Q4bjUyeXNkMFFEay1Ga0JZNy14eHc1WVR1Mk9mcjJlU3hEOWhhOVFSd1Y3d3FUVzBEdUpveEJMblpDa1gydmZObmg1S0QweWpDZmVKWVpGbmR4V0pHb2YwcC1MRnY1dDl6WXVsakRRSlNwT1MzdWw4YkRMZDFQeHJSeFFMaTZicE54Ym9MSU9KWVdhbVU1SDhiTUVKV3ZmX3ppemJCdElaam5aY2tWeUEtQ19IVHdDdUt5MFZhZ2fSAcsBQVVfeXFMTXhmMzJpbnB5UXV1X1ZqV1EyMWNxeGxMQ3ltY0FDRk50N3hXZlJ0eElycTJ4Y2l6eUZrOE5MLTNSQUVhMTZGbE45V1oyTVpoVWVrNTROLUE5NnhWY0llcVBrTGlvaGprRWY0QlNxSkNTVVJrOHVMM2tsdWNHOWJsZE1LSWMxR0hUcmxVamJ1akdYUUc3NVdBN2F0YXZ3SzYtRjAxejIxV1N4MVBfdVN6SE9Db0VMMTFyLXpsaV9WWjBTN2Z6bVlQWktya1U?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOMGZ2eWhheVA1UzBMZ2pKcVJhcVRrZFRNOUhmcUgwUWc1NDZNa3ZaZ1lsMi1VZWJUU3NMMDROT1F1ZmNnREhObDZicy00eTVRVzlhT0ExQnZOLUhtT0cyWkkwTUo1cEZBYkxjUHZWSjA4cnVTMTNYY3BMZExzVzhJR2U4VDBUdEtPS241bWVLaWFTRVN2V1BFZHFCZw?oc=5
- https://news.google.com/rss/articles/CBMixAFBVV95cUxPV0laSmJOa2NTVnlpY0RKWDVaWmx4bTB1U3FyUnF5dk1SU05LS0JxTjNucm1CRGlPaE03dC1sRF80dVRiMXhncUtLRzFsQVIwLUdoY3Q4UmRFSnROdGRUOHVpaG11ekszdGpIVFRZS1RQcWlMN1BWV0RiWjhtMldsMGtjUWhLSDlhRXhSQmxRQU5adGhlYncyWXVQTkp4eXNpOHhTYmdCaDRjb1Z4VXE2SHVfTTlOdXU5MndQS1BVY2ZKQUVY?oc=5
- https://news.google.com/rss/articles/CBMirwFBVV95cUxPNTRKY1pNTFAwSTRQWVJ3aGdWTUMxYzgzcHc0dkJiQmtpTUswTEV1UHFPZkQ5QTdzRnNvNlZvS3dhb3pHbmpyS2FLMzl3NVV5b1Q3SFk3MG5kUmMwQzJxZkd1cWw1Nk5iN0hKUHBBZFVIcGFYU2p4Q3Rtb05GaFVnc1pkY0tqSWs1b2RoRXZYazcwSTZuTVZIdjF4RVZIcHVDekhrTjJFSEpISzFreW1z?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxOczA1eGN1S19fSEs5Q25oTjBSaTFVNjhJbzNhN0VtTFpsUGNWbnRGSG5CY09fUU1KWW9STUI1Nk9HZmVveTA1SXd4bWhOSGNoT1gwb0lBRHE3NExMWGNTbjZpUlYxMTVkR1YtVVpDeXU2SE5FS0lydGpDYzRhZkJINFJYdEZhRTE4ZDR3OGFMXzVCRXlPLVp3ZDFNeTNFSW1MVHNJUThxbHFzOW15X1FiM3pmZmVCeDVucmFtWA?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQaGZBV3FydS1jdjdXTzEyUGdUcmhBSUhjUXJKVVZQbUEzbDkwT2xHQTFRNUZSRHBkN2ZyQ0hfSEFmRTRZaE5XSTRkTDZtMWxQVm5COVhaRk4zZUc2Vk1Bc2U0bGtBemdPd1NhNGd6RGxqZjNHS0VnVmx4SUtwYjVHTFhTYUxkaE5sbi1EeVR5STJ0b2J0ZEE0YTFZTS14ZTgtLV85eUNmREd4Z09reUhWaWlObzYtUWo4SkttUmV0WFBzVVhWWHdPaA?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxNVTJrSzhHMVlBVWQxUGREX25jQl9XTkhmNTI4UHFhNElRaERsT242RnpoX0huSXhXdDZYV1NXTHoxZldiclAwNGxXVXZNS205dS1fZ2d4NnZRdXJ0bllwUWlqU296dVR2ZmdmTm1ObVpkMWoxZndVcFNqeFcwdmE0cmNnM2wyeXhpN3JkekVyZlJ5YzJXQi14YzVPdXR6UmUwT1hlRDJFcw?oc=5
- https://news.google.com/rss/articles/CBMivwFBVV95cUxNMGtLWGxjU0ZBWTF2RlY3bjloQXBFN3NwMDVocGtHc3N3R3VIcTlhQlJudlRnQU80MGVyYWNHeWRmRkE4TzdHalpsSmF5ME1VNWxSZ3BHWnllR0xSRnVBTFItQ2F3MU1zVHhjVG1wNnhMY1d0YWh6Um1YTVByanhoYjk3Q0o1TUs5UWJRQ3N0SkluZEdmRWZTQUZxQlFpR3lqYnZaMV82ZVBLNEpjbUFSZ1U4d0Nsek54T2ZMZXZGMA?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxORHVyNXozczZic2dvVi1ISEdId1ZUbDBxUG1sV2F3cnUzSWstMXJmRVlyQUFPWnFOYzZWWmdrR1FjYVp4VWIta3dWRi0xZ1dHcTctckxrTUpYZER0QVRfbzBHemVOem5CeFRfdXhXajZDMHp6YnJNMzl6cEF3RUI4V3BfdHd4c2VuZkFrVjZtdzZESmFUUnhwM3M4ZUFQdw?oc=5
- https://news.google.com/rss/articles/CBMiZ0FVX3lxTFBSUVl2Yi04RzNuZ0FBZXE4eF9IdFBhSDcyUzlnQmpGbFl5aTRTaVpLRkxkeDN4ZlZEenJBVGNQRnhwOEZuSXkzLXNGVnMtckxyX1ZGNEJEbEVjZjk1MzV4VnIweU9sVWs?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
