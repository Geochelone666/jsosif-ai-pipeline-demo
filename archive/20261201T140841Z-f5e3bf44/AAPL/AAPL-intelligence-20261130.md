# AAPL Intelligence Report

- ticker: **AAPL**
- Report as_of: **2026-11-30**
- Market data as_of: **2026-11-30**
- Quant sources: https://finance.yahoo.com/quote/AAPL/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/AAPL/key-statistics/
- AI analysis snapshot as_of: **2026-11-30**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-01T14:11:12.011423+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 25, 'rule': 12, 'ai': 13, 'unknown': 0})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **4** exact headline/source/date matches; prior report **20261129T052942Z-1a043edb/AAPL** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **0**; {}
- RSS source audit (metadata only, not article fact-checking): 25 unique headlines; 6 named publishers; 0 exact duplicates; 25 HTTPS source links; largest publisher share 56.0%; oldest publication 2026-11-26

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 354.0000 |
| Return 1D (%) | -1.2662 |
| Return 1W (%) | 1.4094 |
| Return 1M (%) | 2.7969 |
| Return YTD (%) | 30.6677 |
| Return 1Y (%) | 27.3922 |
| Annualized volatility (%) | 25.0048 |
| Beta vs SPY | 0.5701 |
| Max drawdown (%) | -13.7985 |
| Sharpe (rf=0) | 1.0403 |
| Downside deviation (rf=0, %) | 17.0648 |
| Sortino (rf=0) | 1.5244 |
| Historical VaR 95% (1D, %) | 2.0102 |
| Historical ES 95% (1D, %) | 3.4742 |
| Correlation vs SPY | 0.3426 |
| Tracking error vs SPY (%) | 24.3634 |
| P/E (trailing) | 38.90 |
| P/B | 45.90 |
| EV/EBITDA | 30.22 |
| Revenue growth (%) | 11.70 |
| Forward P/E (estimate) | 33.48 |
| Gross margin (%) | 48.79 |
| Operating margin (%) | 33.01 |
| Return on equity (%) | 142.26 |
| Free cash flow yield (%) | 2.05 |
| MA50 | 343.6366 |
| Close vs MA50 (%) | 3.0158 |
| MA200 | 304.8425 |
| Close vs MA200 (%) | 16.1256 |
| RSI (14, Wilder) | 55.3286 |
| MACD (12,26) | 3.3515 |
| MACD signal (9) | 3.2403 |
| MACD histogram | 0.1112 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'AAPL': 292, 'SPY': 292}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 354.0000 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -1.2662 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 1.4094 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 2.7969 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 30.6677 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 27.3922 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 25.0048 -> Moderate annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 17.0648 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 1.5244 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 2.0102 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 3.4742 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.3426 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 24.3634 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 0.5701 -> Moves with the market with reduced sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -13.7985 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 1.0403 -> Strong risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 33.4824 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 48.7860 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 33.0100 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 142.2570 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 2.0539 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 38.9011 -> High trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 55.3286 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 0.1112 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 3.0158 -> Slightly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 16.1256 -> Clearly above the moving-average trend level.

## TAILWINDS

### Apple Revenue Rose 12%, but the Stock Gained 32%. What Has to Go Right Next?
- Summary: Apple Revenue Rose 12%, but the Stock Gained 32%. What Has to Go Right Next?
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxPNTVRUi1uRUpDdXVLZEJ2NWxpbWFZRVg3SFVWXzlFczNueVFzOXpKWThaSnI3aHRJLWJ2Sk1aS1lSMWVNUUpudV83NjN5RDZ2c1pWMmZCZ1hjRXY2YkFLTFRzYzY0bnZPNnVhTU1ZNFRFcFMzejJiWVp3ZWMyTUNEdkZhZ2lNZjRMVUpDSzNQd2Z5YlBCV04w?oc=5>

## HEADWINDS

### Apple Inc. $AAPL Stock Holdings Lowered by Westhampton Capital LLC
- Summary: Apple Inc. $AAPL Stock Holdings Lowered by Westhampton Capital LLC
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNeWpnaUZfYlV6VF9HakdxMG1BaFphQWlZTVNzanlMMDhhVGx4OTBHWXdfMEhzRFMxYzgwamVIYTduWnZDVGtSYU5Tdk1wS21HMUdzVzRWTmQ5MlhuYzNBOVBHVkJRZWxScWYzdXZ3NnhfUVVnWVRzcHVHakdpcnBCckZPajVOa0JWSkhScVpMMHJXblNaMWJQMzdXYWl4WXY0TEM5VjdDVDZKX2ZqLVA3UWxaN0hzZldUSUhQR0dUeFBveVU?oc=5>

### Apple Stock Has Run Too Far
- Summary: Apple shares appear overvalued, raising concerns about a potential correction.
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxPLWg2c0dlU29XLWRXa0tDNUd4MzFGNE55ZXp3cUptSk5mbTBlel9LZDFhcnNwSkpXX1NwWXVJRnFaSWN2Q011cDVjSnkySDlrUG5xc2hKaFlrOXhJSFdLTVZzOGdNZ2dVTXJYT2V1dDFQR2R0TFltSW5tRnhyX2pEVDZHdGkxek5vLUZCOGtHX2hzdw?oc=5>

## CATALYSTS

### Apple iPhone Duo lead time increases, JPMorgan finds (AAPL:NASDAQ)
- Summary: Apple iPhone Duo lead time increases, JPMorgan finds (AAPL:NASDAQ)
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxQcDFhTl9tOHN1LWxfSXc1c3U0a3FpWENnanFFNDFld3Q1ME43MlFwZUY3Y1BCeEEyMTZmc3JBSWxhZUFXTnhLN29CdmJvenF2WnpvYU1FaVc2RXhZbEJDT2VCaUNwMXBzQWNfUWVkckxWaUFyUFNER2VpM3RDdmFBOF9KalJsQ0ZBb256ZUJNTV9JRE0?oc=5>

### Apple (AAPL) Has Found a New AI Opportunity That Has Little to Do With the iPhone
- Summary: Apple (AAPL) Has Found a New AI Opportunity That Has Little to Do With the iPhone
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxOSWhUc0xMVndoX0IxZEo1QWk3MzRxQzhpYkx4Q3ZaVDF6SEpWNkFZNEVnZ2ZUN1ItR3hXa3pUVjFWeDhjSVVMSWxuOHBYdkJ2Y2hjaC0tbktheDh5WTdzQmlTcmh0YndKN19JdW1xcWhLNnVTY1dmNVpReTMyV3dobXo0cTVqSDZTNUpIUExTanQwNFVQV1B4YXJxVQ?oc=5>

### Apple Inc. $AAPL Stock Sold by B&D White Capital Company LLC
- Summary: Apple Inc. $AAPL Stock Sold by B&D White Capital Company LLC
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxOWUFfT2lfSFYzazhWWFVRa0xpSGFLeFlUQ1lNeVlEY002X0EtZWpUcDc0OXhQcGpnUnNXeWVpMFJaakd1SW9xQ19YYnVLY0ZOY2hESi04OTNhc0VKcjRFeHljZnNDSGZnc3l4bDdScDZRNDk3V3pRblBjRl9TclJPSnhCa21KZ1ZaeUVMVlE1MVlqc01BOG0yaEJidjFzWHRWNmcxekVHZzdYdGFJY2F6SFdjXzdVQjlFOFE?oc=5>

### Apple Inc. $AAPL Stock Sold by Northeast Investment Management
- Summary: Apple Inc. $AAPL Stock Sold by Northeast Investment Management
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivgFBVV95cUxNYjJoVTNNVndwd1ZOd2lPNksxWmtIWDJjZzN1d3FLY1k4NV9zbUpPZk5WWldRRkEwNlN6X2RXcjU1SHpiZFB1ZzUyWTY2WFRna01GV3dkQXh2d0FIbWZtM3JuUkFfSGhzMmdobDFiTzNaZkJrOTdMTFZNbzRuSTYwNUVBYUZqMTRTOVZoQjFMd2hkdFotam9yV1JGdlJMWDlsbFRYcDdPZ2pZOTVkWjNxUGZVME1xQUZIWTRKZ3pn?oc=5>

### Apple Inc. $AAPL Stock: Commonwealth Equity Services LLC Cuts Stake
- Summary: Apple Inc. $AAPL Stock: Commonwealth Equity Services LLC Cuts Stake
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiwwFBVV95cUxNdWJNNXZHR2syYWQtQmU4VUF5MTYyTDdnWEJ4TnE5RGw3NUhoVmVBYTdCYmg2SkM1cDBGczd6eWY0Zld0cDkybnh2NHJqNE41clJXekx0RjFCTlBHVEZsZWl1eWFVYnFIYWlCNVBkeS1rb1RSRzFLSndrVGR1WlNyaVlxM3ZhMnd0WnFJOVhHa0RxTkh2YnRsN0lTYUNDR0s3Vnl3cUZySjJ5aE8xQ0VfZFZVOFZ6NVg0eDRRc3JEWmNic2c?oc=5>

### Apple Inc. $AAPL Stock: Schmidt P J Investment Management Inc. Lowers Holdings
- Summary: Apple Inc. $AAPL Stock: Schmidt P J Investment Management Inc. Lowers Holdings
- Date: 2026-11-29 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi0AFBVV95cUxOMkhGY2NnZVljX2hJYUtTYThoMXlxYmNfYTNUOVM2blZ6SzlIZzdrR1B1cGU0ZENudTFDSFE1TW05bFJPTUxNVkR3VkNSZnhrNl95eW5BdTBmdGVzQk14dzlveUI1X3gtemlrWmdfQXR1Nk12cDd4X3ZwTS10elFaSmtVcmlZZWhZUkNWNTM3V2otQkdxSG0yNDJlUnUtdDA2RDVtbF9yenotVThUZG9fN1ozNTZ0S3JybThWd1pUeDFYZVd0eWZuX3NQdk9GRTRG?oc=5>

### Apple Inc. $AAPL Stock Sold by Platform Technology Partners
- Summary: Apple Inc. $AAPL Stock Sold by Platform Technology Partners
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPbjhmVW50TjM4bG1PZUdSUm12U0hnY25Oc0cxcmJadkRhbTlfSG1zaEFlMXdfN0d4NkZVZmc4cjE4eklCTzJlUURocWxKYnUxeVZJanJWSzFEdW1Makd2WFJXdFVLWVNPTF9nNmpCM0R6TkdWbi1Ccmg2RURlYWl2SVQwczJMWFdqN01RUy1vRmM0SDh1YkFKN29NOGhfemFDT1R6ZmVpZ1BwZGZwbjEyTjFFaWY4SlBaeXc?oc=5>

### Apple Inc. $AAPL Stock Sold by Trace Wealth Advisors LLC
- Summary: Apple Inc. $AAPL Stock Sold by Trace Wealth Advisors LLC
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxPWk5IVFREWE9lTDF4MmJSS2RPbUtTZi1UeUNwMTUzNnRjNEJHYkN2NGlHeGpTOU9ZaENPS0FDRDJXb0tBUUU1OVU2cG83NG5faDRPV2xzamFCTW1IaVFlZUdCMjBHOTdReUNIcnlNbzE5ZHgyTW5aTmlGODM2bnRrclNlNnRfd3ZZVXBSSUZlQUhxLWJSUW81dHFPWGxnVGdCN1plY0x5MElfN0s1Zmhtc1VXcmhNdw?oc=5>

### Apple Inc. $AAPL Stock Sold by Legacy CG LLC
- Summary: Apple Inc. $AAPL Stock Sold by Legacy CG LLC
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipgFBVV95cUxPTGltVXo3Qk5HMkNkTmlxWlNKbXQ4Z3V6dXBRajdvYnRZSXJTQmdVZ1pPZVhvdVQ2emVkNUJvRS1CWG52UVBuNG14WVJXZ2NIcjg3SzJ4TWIwOW9reUhpNHRValZYMU9DZ1g2cWtrTFVaMkpLa29LejlucGhVN1V4VERtQ1pJSjRwcktuaW5hZDJCNjNtSkZfbXBBcHBrc3R2cE9LNnhR?oc=5>

### Apple Inc. $AAPL Stock Sold by BancFirst Trust & Investment Management
- Summary: Apple Inc. $AAPL Stock Sold by BancFirst Trust & Investment Management
- Date: 2026-11-27 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQNW5uQS0zU1dsSW16c1ZRNG9CYW8ya0JGbGVwaGtycTlGOVFTeUx2em83OTR5U1g1bHdEUmxENHhVb3hJd1BuS0pYeHNBSnV4NVlCTmpQalM5MDZFdFdsbkZmeFJzNDhVLUhNZlQtZ3pKSXBIcWVwbVJfNHFUZm16bnZIbTYteTBoVGRpdzllc19nZzJPcVRKbjlQWUk2dF9abGVmeUxXT2FwU090M3VtTTNyUFJrZDQwM0h1amo1ZS1GM2FMTVE?oc=5>

### Apple (AAPL) Stock Hits New 52-Week High
- Summary: Apple shares reach a new 52‑week high.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijgFBVV95cUxQYkRFSGxoVklobldqLWxRaWVxR01EcmRDcF8ydldmTlVxZ0M0b2dSOVRGREYwUEV3ZldFdlNOWFA3eUZSWXJfTUNFR29qNVZGZThzX0dLZTJJNUhCY05XOV8wVnpwZVJUbnEyQzRlSVd1RkRnN05HTFpKa1JrdXNhQm8zUVZoc3B0TnVVbDFn?oc=5>

### Apple’s COO Has Now Filed to Sell $39 Million of Stock in 3 Days
- Summary: Apple COO sells $39M of shares.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxOcFNoc2twV1pkNXpJNnFfWFNXcjU3MkRYZ3pjbHhqaTNxb0tnS2R4Mk1zYUJGQjhYakJ0SjZ6TWloNDJJQkhwQlJic2ZxS3hTTkFuMFQ1SlZLQU5zblJvNEpsRjQ3QXVRejJiZVpheVp3eVd6RlFEdDFabVNnY1FRV3gwbGxkRmxlM1JfWUNab21Xc1BZdjFRQlB6WVJTcm44WW91bkdGcFVYUQ?oc=5>

### OpenAI Countersues Apple, Accusing It of "Coercing and Threatening" Suppliers
- Summary: OpenAI countersues Apple over supplier allegations.
- Date: 2026-11-28 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxPQUpfSnBiS0ptOWFOeFBFM2E0THJiRnpMMm5ydktKbnR3R1lVXzZUNGxiaVpyM2FUbkJPNENqaFRPMnk3dzFsVXZHeTlTYUN1bEpNS05EeDJOSF95SFNMOHAwQWZZLVpFQmJfNS1MQ1Rrcl9sZm1KTGNjcEpzajByNTM2TmlydkRlYm5BdTNnbUt0Q1o4QTZ4WWRyRHExQlFEVERvWTNiTnZLS292WU1nd0F1M1NiOC1ROVE?oc=5>

### Will Rising AI Capex Alter the Free Cash Flow Outlook for Apple Stock?
- Summary: Apple's increased AI spending may affect future free cash flow projections.
- Date: 2026-11-27 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxPOGpYSlZnQmQ3ckVHZ3BOckxIRnRGUVo4dEhLdDA0TXBzMHJsa29CeVRuWlE1ZTg0Zmd3al9BcXR1b19FWXNheXhtbVg4UkZTM191U3RrZXRreVlJX2pxRG9jNnBTMUpxTlQ0OFozaWlpdFIxYXJJTFh1WG0ycUpFZWtXRERPejFwY09NdHM4RVVuemJ0?oc=5>

### Apple Enters the AI Agent Race as It Takes on OpenAI, Anthropic, and Meta. What That Means for AAPL Stock.
- Summary: Apple launches AI agents competing with major rivals.
- Date: 2026-11-26 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilAFBVV95cUxQQTBzOVZwVmduRG8yZEdiOU5HdWdEdFlUUlhGX3ZkcWY2bGJLTDdlNkt4WUVEMC1EQTJDc2xtV0R1VnE3OGhWRmY3SlNaSDBlc01WSHpxaEJzVVVncVZ6U2dzWG9sanJHWHB1OUtwNnNyWUZnb1pCdkNYaFlOS2xlM0w4U0tkNzRlRVBhTjNtR0ZDN09Q?oc=5>

### How Apple Avoided the Stock Market Crash With 31% Gains
- Summary: Apple's stock rose 31% during the crash, outperforming the market.
- Date: 2026-11-27 | Impact: high | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMikwFBVV95cUxNNjJZeG01cGxTWVNLNDlqY0QtclQ4QmdQMGlqdFRFRmt1V2VOVHQtSHdkeG9yaE9RaFFVOXdiNmZPb0c0SGN0TE8zekYzZWQ0R2EtLXdGR2lkQi1ZQnZuLXNoZjRDcW1NYU9HV19vVzZRMmFZMnpNYkpqVm1vMWQ4T25Jazcyc1pUeGpaLUFueEo2QVE?oc=5>

### Apple Inc. $AAPL Stock: Principle Wealth Partners LLC Boosts Position
- Summary: Principle Wealth Partners LLC increased its Apple holdings, signaling confidence in the company.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMixgFBVV95cUxQWlRNczBidm1YbUV5NkZKWFkzaUhqX3dzZ193NDV0UTFxV1JKR01WVURGMmotMERMM21vYS1CeXNpQWVWcGtaWHFJcmtUU2c5Z3RxUjQzd28ycEdFeW5fckZ6YURHc0RnVXQ3UFdIOVN3SFBta3NxQ2gzMnhmOWd6MkI3UWl0YTBYOGp1SXEtVVFIbGliN0pVa2Jvci04T2JTc3hXaHFwN2t5TDRSMUdOTVFzTWVIQUpsbmMybjRtblRTbFI5dkE?oc=5>

### Apple Inc. $AAPL Stock Position Lifted by Ullmann Wealth Partners Group LLC
- Summary: Ullmann Wealth Partners Group LLC raised its Apple stake, indicating bullish outlook.
- Date: 2026-11-30 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMizwFBVV95cUxOeU1HTGEzS3VIRW11RmNWNGc0Tkx6QUg4ZS02U21tRkVGRFRMa083eTZSREpEQ2RMZVQ1akE2SFh4Q3hrMUJhR1B3NDRGODZYMVdONmFPMUx5R24zNmhlNF9xTTZyelN1bFZWLVRKUXAwV1NpSUNCb3hVQl81WTAwQk9xQW1PV0N4elNqZWtfZEpsTDBsSmVGd3h3Z0dheUpPY1JzQ09WRDBVZFM4S3R0TzRMYnpvZlFXdHN3LXJvQkM1YWx4Ql9pbVV2MHlCRUU?oc=5>

### Apple Inc. $AAPL Stock Holdings Reduced by AIA Group Ltd
- Summary: AIA Group Ltd reduced its Apple holdings, indicating a potential shift in investment strategy.
- Date: 2026-11-28 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMitgFBVV95cUxOM1lRVHRCRnkzcW1OWXBhX19ySnZ6YVhQN21uQ1BNTEdkcEZWRVJSQnRXWWRMYURHV3JVamktQTlkaGtqUUthdXNnNTFlNUE2bzBHMUJZT1ZLazZ6aU5VdlhKUEtDMHNzVGQ3YUZNdk9OM1EzZVh6UDFLcEFEYTU5N1Nnb0tOeG96X3B5Y2tJdzh4YV9wY0x5SHM2blZwLUxyTnVpWTNtZEhkR2duemJUMXhUa1A1Zw?oc=5>

### An Apple (AAPL) officer’s trust plans another share sale after grossing $19.2M on Nov. 25.
- Summary: An Apple officer's trust intends to sell more shares after a recent profit, reflecting personal portfolio adjustments.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOMzN5QV9wOGttd1BWV1N1WUVHbzVDZWwtdWFsMjZkc2RCUTVSQmxmVDRHZmRmNjM2TzFPRGtlMDlfeDdVYWtpODRXY3B5U0kwVk5zLXNwMmJJaVBocG9lNEFTMWhudWh4TTJyUkJWcUdqakdManItWl82c3JGeHZYRmFvMlg3RFZ1MTMybTRCNA?oc=5>

### Apple Inc. $AAPL Stock: Legacy Wealth Management LLC MS Decreases Holdings
- Summary: Legacy Wealth Management LLC reduced its Apple holdings, possibly reallocating assets.
- Date: 2026-11-27 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMizAFBVV95cUxPSjA4NG9mSGI1a3JVN29RR1ExNVRqa0MxbjF4NUZCODJVN1ZLZHVhUllURFVjNXpjN0Z1c1FXU3VLTXlxR2ZIZ2VVbFl0M1IxUUYyRTNKR2dvLUotMWFiQUE4UmtPNEVSTjVObm5YTWRjc3FaNHYzZjZRa0hKam5Mb0JiUXJrQzNCMkRNX0JHZ010NmcwMlEyVTZyRzhUMVhpMlotSVZpaHJ0Mkx6RXpoWVhqb1htMUwxUmRBYVA3VThZQW5PeDRMbHdhTUg?oc=5>

### Apple Inc. $AAPL Stock: Bfsg LLC Grows Holdings
- Summary: Bfsg LLC increased its Apple holdings, suggesting confidence in the company.
- Date: 2026-11-29 | Impact: low | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMiqAFBVV95cUxQbzl5VE9Rc05obl80RFFDV2FBZlRhTDZtVXhKYXdIaXpPcndfMDVpeEJTYlRnQWs4OGxUeDU0WEh3VG8wZVg5MHRXY3c1T0ZDbXQ4SXFsVzhib2ZZNkVvYVBHaUFWMzZUaENhMkNHdW1TZEpJWlg3aHdvSkw2ZE9FZS1JdWFkTEozRmtla3N5TnpGVkdWbENBNURfQmZGUUFYcXNPeEhHbGg?oc=5>

## RISKS

No items in this run

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **AAPL** | **38.90** | **45.90** | **30.22** | **11.70** | **5,144,392,499,200.00 USD** | **27.39** |
| MSFT | 25.43 | 7.69 | 17.93 | 18.80 | 3,618,042,019,840.00 USD | -0.16 |
| GOOGL | 15.41 | 5.50 | 19.04 | 24.70 | 3,628,696,862,720.00 USD | -7.57 |
| SONY | 20.75 | 3.00 | 0.30 | 10.30 | 162,083,733,504.00 USD | -5.25 |

Peers fetched as_of: 2026-11-30; AAPL reuses existing data (market data as_of: 2026-11-30); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-11-02
- Next expected earnings: 2027-01-28 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-11-30

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.10 | 2026-10-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.48 | 2026-10-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-10-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-K
- Filing date: 2026-11-03
- Revenue (latest available single quarter): 62,900,000,000.00 USD; period 2018-07-01/2018-09-29; fiscal year/reporting period 2018/FY
- Net income (latest available single quarter): 29,789,000,000.00 USD; period 2026-03-29/2026-06-27; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/320193/000032019326000026/aapl-20260926.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxPNTVRUi1uRUpDdXVLZEJ2NWxpbWFZRVg3SFVWXzlFczNueVFzOXpKWThaSnI3aHRJLWJ2Sk1aS1lSMWVNUUpudV83NjN5RDZ2c1pWMmZCZ1hjRXY2YkFLTFRzYzY0bnZPNnVhTU1ZNFRFcFMzejJiWVp3ZWMyTUNEdkZhZ2lNZjRMVUpDSzNQd2Z5YlBCV04w?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNeWpnaUZfYlV6VF9HakdxMG1BaFphQWlZTVNzanlMMDhhVGx4OTBHWXdfMEhzRFMxYzgwamVIYTduWnZDVGtSYU5Tdk1wS21HMUdzVzRWTmQ5MlhuYzNBOVBHVkJRZWxScWYzdXZ3NnhfUVVnWVRzcHVHakdpcnBCckZPajVOa0JWSkhScVpMMHJXblNaMWJQMzdXYWl4WXY0TEM5VjdDVDZKX2ZqLVA3UWxaN0hzZldUSUhQR0dUeFBveVU?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxPLWg2c0dlU29XLWRXa0tDNUd4MzFGNE55ZXp3cUptSk5mbTBlel9LZDFhcnNwSkpXX1NwWXVJRnFaSWN2Q011cDVjSnkySDlrUG5xc2hKaFlrOXhJSFdLTVZzOGdNZ2dVTXJYT2V1dDFQR2R0TFltSW5tRnhyX2pEVDZHdGkxek5vLUZCOGtHX2hzdw?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxQcDFhTl9tOHN1LWxfSXc1c3U0a3FpWENnanFFNDFld3Q1ME43MlFwZUY3Y1BCeEEyMTZmc3JBSWxhZUFXTnhLN29CdmJvenF2WnpvYU1FaVc2RXhZbEJDT2VCaUNwMXBzQWNfUWVkckxWaUFyUFNER2VpM3RDdmFBOF9KalJsQ0ZBb256ZUJNTV9JRE0?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxOSWhUc0xMVndoX0IxZEo1QWk3MzRxQzhpYkx4Q3ZaVDF6SEpWNkFZNEVnZ2ZUN1ItR3hXa3pUVjFWeDhjSVVMSWxuOHBYdkJ2Y2hjaC0tbktheDh5WTdzQmlTcmh0YndKN19JdW1xcWhLNnVTY1dmNVpReTMyV3dobXo0cTVqSDZTNUpIUExTanQwNFVQV1B4YXJxVQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxOWUFfT2lfSFYzazhWWFVRa0xpSGFLeFlUQ1lNeVlEY002X0EtZWpUcDc0OXhQcGpnUnNXeWVpMFJaakd1SW9xQ19YYnVLY0ZOY2hESi04OTNhc0VKcjRFeHljZnNDSGZnc3l4bDdScDZRNDk3V3pRblBjRl9TclJPSnhCa21KZ1ZaeUVMVlE1MVlqc01BOG0yaEJidjFzWHRWNmcxekVHZzdYdGFJY2F6SFdjXzdVQjlFOFE?oc=5
- https://news.google.com/rss/articles/CBMivgFBVV95cUxNYjJoVTNNVndwd1ZOd2lPNksxWmtIWDJjZzN1d3FLY1k4NV9zbUpPZk5WWldRRkEwNlN6X2RXcjU1SHpiZFB1ZzUyWTY2WFRna01GV3dkQXh2d0FIbWZtM3JuUkFfSGhzMmdobDFiTzNaZkJrOTdMTFZNbzRuSTYwNUVBYUZqMTRTOVZoQjFMd2hkdFotam9yV1JGdlJMWDlsbFRYcDdPZ2pZOTVkWjNxUGZVME1xQUZIWTRKZ3pn?oc=5
- https://news.google.com/rss/articles/CBMiwwFBVV95cUxNdWJNNXZHR2syYWQtQmU4VUF5MTYyTDdnWEJ4TnE5RGw3NUhoVmVBYTdCYmg2SkM1cDBGczd6eWY0Zld0cDkybnh2NHJqNE41clJXekx0RjFCTlBHVEZsZWl1eWFVYnFIYWlCNVBkeS1rb1RSRzFLSndrVGR1WlNyaVlxM3ZhMnd0WnFJOVhHa0RxTkh2YnRsN0lTYUNDR0s3Vnl3cUZySjJ5aE8xQ0VfZFZVOFZ6NVg0eDRRc3JEWmNic2c?oc=5
- https://news.google.com/rss/articles/CBMi0AFBVV95cUxOMkhGY2NnZVljX2hJYUtTYThoMXlxYmNfYTNUOVM2blZ6SzlIZzdrR1B1cGU0ZENudTFDSFE1TW05bFJPTUxNVkR3VkNSZnhrNl95eW5BdTBmdGVzQk14dzlveUI1X3gtemlrWmdfQXR1Nk12cDd4X3ZwTS10elFaSmtVcmlZZWhZUkNWNTM3V2otQkdxSG0yNDJlUnUtdDA2RDVtbF9yenotVThUZG9fN1ozNTZ0S3JybThWd1pUeDFYZVd0eWZuX3NQdk9GRTRG?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPbjhmVW50TjM4bG1PZUdSUm12U0hnY25Oc0cxcmJadkRhbTlfSG1zaEFlMXdfN0d4NkZVZmc4cjE4eklCTzJlUURocWxKYnUxeVZJanJWSzFEdW1Makd2WFJXdFVLWVNPTF9nNmpCM0R6TkdWbi1Ccmg2RURlYWl2SVQwczJMWFdqN01RUy1vRmM0SDh1YkFKN29NOGhfemFDT1R6ZmVpZ1BwZGZwbjEyTjFFaWY4SlBaeXc?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxPWk5IVFREWE9lTDF4MmJSS2RPbUtTZi1UeUNwMTUzNnRjNEJHYkN2NGlHeGpTOU9ZaENPS0FDRDJXb0tBUUU1OVU2cG83NG5faDRPV2xzamFCTW1IaVFlZUdCMjBHOTdReUNIcnlNbzE5ZHgyTW5aTmlGODM2bnRrclNlNnRfd3ZZVXBSSUZlQUhxLWJSUW81dHFPWGxnVGdCN1plY0x5MElfN0s1Zmhtc1VXcmhNdw?oc=5
- https://news.google.com/rss/articles/CBMipgFBVV95cUxPTGltVXo3Qk5HMkNkTmlxWlNKbXQ4Z3V6dXBRajdvYnRZSXJTQmdVZ1pPZVhvdVQ2emVkNUJvRS1CWG52UVBuNG14WVJXZ2NIcjg3SzJ4TWIwOW9reUhpNHRValZYMU9DZ1g2cWtrTFVaMkpLa29LejlucGhVN1V4VERtQ1pJSjRwcktuaW5hZDJCNjNtSkZfbXBBcHBrc3R2cE9LNnhR?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQNW5uQS0zU1dsSW16c1ZRNG9CYW8ya0JGbGVwaGtycTlGOVFTeUx2em83OTR5U1g1bHdEUmxENHhVb3hJd1BuS0pYeHNBSnV4NVlCTmpQalM5MDZFdFdsbkZmeFJzNDhVLUhNZlQtZ3pKSXBIcWVwbVJfNHFUZm16bnZIbTYteTBoVGRpdzllc19nZzJPcVRKbjlQWUk2dF9abGVmeUxXT2FwU090M3VtTTNyUFJrZDQwM0h1amo1ZS1GM2FMTVE?oc=5
- https://news.google.com/rss/articles/CBMijgFBVV95cUxQYkRFSGxoVklobldqLWxRaWVxR01EcmRDcF8ydldmTlVxZ0M0b2dSOVRGREYwUEV3ZldFdlNOWFA3eUZSWXJfTUNFR29qNVZGZThzX0dLZTJJNUhCY05XOV8wVnpwZVJUbnEyQzRlSVd1RkRnN05HTFpKa1JrdXNhQm8zUVZoc3B0TnVVbDFn?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxOcFNoc2twV1pkNXpJNnFfWFNXcjU3MkRYZ3pjbHhqaTNxb0tnS2R4Mk1zYUJGQjhYakJ0SjZ6TWloNDJJQkhwQlJic2ZxS3hTTkFuMFQ1SlZLQU5zblJvNEpsRjQ3QXVRejJiZVpheVp3eVd6RlFEdDFabVNnY1FRV3gwbGxkRmxlM1JfWUNab21Xc1BZdjFRQlB6WVJTcm44WW91bkdGcFVYUQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxPQUpfSnBiS0ptOWFOeFBFM2E0THJiRnpMMm5ydktKbnR3R1lVXzZUNGxiaVpyM2FUbkJPNENqaFRPMnk3dzFsVXZHeTlTYUN1bEpNS05EeDJOSF95SFNMOHAwQWZZLVpFQmJfNS1MQ1Rrcl9sZm1KTGNjcEpzajByNTM2TmlydkRlYm5BdTNnbUt0Q1o4QTZ4WWRyRHExQlFEVERvWTNiTnZLS292WU1nd0F1M1NiOC1ROVE?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxPOGpYSlZnQmQ3ckVHZ3BOckxIRnRGUVo4dEhLdDA0TXBzMHJsa29CeVRuWlE1ZTg0Zmd3al9BcXR1b19FWXNheXhtbVg4UkZTM191U3RrZXRreVlJX2pxRG9jNnBTMUpxTlQ0OFozaWlpdFIxYXJJTFh1WG0ycUpFZWtXRERPejFwY09NdHM4RVVuemJ0?oc=5
- https://news.google.com/rss/articles/CBMilAFBVV95cUxQQTBzOVZwVmduRG8yZEdiOU5HdWdEdFlUUlhGX3ZkcWY2bGJLTDdlNkt4WUVEMC1EQTJDc2xtV0R1VnE3OGhWRmY3SlNaSDBlc01WSHpxaEJzVVVncVZ6U2dzWG9sanJHWHB1OUtwNnNyWUZnb1pCdkNYaFlOS2xlM0w4U0tkNzRlRVBhTjNtR0ZDN09Q?oc=5
- https://news.google.com/rss/articles/CBMikwFBVV95cUxNNjJZeG01cGxTWVNLNDlqY0QtclQ4QmdQMGlqdFRFRmt1V2VOVHQtSHdkeG9yaE9RaFFVOXdiNmZPb0c0SGN0TE8zekYzZWQ0R2EtLXdGR2lkQi1ZQnZuLXNoZjRDcW1NYU9HV19vVzZRMmFZMnpNYkpqVm1vMWQ4T25Jazcyc1pUeGpaLUFueEo2QVE?oc=5
- https://news.google.com/rss/articles/CBMixgFBVV95cUxQWlRNczBidm1YbUV5NkZKWFkzaUhqX3dzZ193NDV0UTFxV1JKR01WVURGMmotMERMM21vYS1CeXNpQWVWcGtaWHFJcmtUU2c5Z3RxUjQzd28ycEdFeW5fckZ6YURHc0RnVXQ3UFdIOVN3SFBta3NxQ2gzMnhmOWd6MkI3UWl0YTBYOGp1SXEtVVFIbGliN0pVa2Jvci04T2JTc3hXaHFwN2t5TDRSMUdOTVFzTWVIQUpsbmMybjRtblRTbFI5dkE?oc=5
- https://news.google.com/rss/articles/CBMizwFBVV95cUxOeU1HTGEzS3VIRW11RmNWNGc0Tkx6QUg4ZS02U21tRkVGRFRMa083eTZSREpEQ2RMZVQ1akE2SFh4Q3hrMUJhR1B3NDRGODZYMVdONmFPMUx5R24zNmhlNF9xTTZyelN1bFZWLVRKUXAwV1NpSUNCb3hVQl81WTAwQk9xQW1PV0N4elNqZWtfZEpsTDBsSmVGd3h3Z0dheUpPY1JzQ09WRDBVZFM4S3R0TzRMYnpvZlFXdHN3LXJvQkM1YWx4Ql9pbVV2MHlCRUU?oc=5
- https://news.google.com/rss/articles/CBMitgFBVV95cUxOM1lRVHRCRnkzcW1OWXBhX19ySnZ6YVhQN21uQ1BNTEdkcEZWRVJSQnRXWWRMYURHV3JVamktQTlkaGtqUUthdXNnNTFlNUE2bzBHMUJZT1ZLazZ6aU5VdlhKUEtDMHNzVGQ3YUZNdk9OM1EzZVh6UDFLcEFEYTU5N1Nnb0tOeG96X3B5Y2tJdzh4YV9wY0x5SHM2blZwLUxyTnVpWTNtZEhkR2duemJUMXhUa1A1Zw?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOMzN5QV9wOGttd1BWV1N1WUVHbzVDZWwtdWFsMjZkc2RCUTVSQmxmVDRHZmRmNjM2TzFPRGtlMDlfeDdVYWtpODRXY3B5U0kwVk5zLXNwMmJJaVBocG9lNEFTMWhudWh4TTJyUkJWcUdqakdManItWl82c3JGeHZYRmFvMlg3RFZ1MTMybTRCNA?oc=5
- https://news.google.com/rss/articles/CBMizAFBVV95cUxPSjA4NG9mSGI1a3JVN29RR1ExNVRqa0MxbjF4NUZCODJVN1ZLZHVhUllURFVjNXpjN0Z1c1FXU3VLTXlxR2ZIZ2VVbFl0M1IxUUYyRTNKR2dvLUotMWFiQUE4UmtPNEVSTjVObm5YTWRjc3FaNHYzZjZRa0hKam5Mb0JiUXJrQzNCMkRNX0JHZ010NmcwMlEyVTZyRzhUMVhpMlotSVZpaHJ0Mkx6RXpoWVhqb1htMUwxUmRBYVA3VThZQW5PeDRMbHdhTUg?oc=5
- https://news.google.com/rss/articles/CBMiqAFBVV95cUxQbzl5VE9Rc05obl80RFFDV2FBZlRhTDZtVXhKYXdIaXpPcndfMDVpeEJTYlRnQWs4OGxUeDU0WEh3VG8wZVg5MHRXY3c1T0ZDbXQ4SXFsVzhib2ZZNkVvYVBHaUFWMzZUaENhMkNHdW1TZEpJWlg3aHdvSkw2ZE9FZS1JdWFkTEozRmtla3N5TnpGVkdWbENBNURfQmZGUUFYcXNPeEhHbGg?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
