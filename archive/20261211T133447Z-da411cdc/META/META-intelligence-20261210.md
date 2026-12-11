# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-10**
- Market data as_of: **2026-12-10**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-10**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-11T13:40:57.718265+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 23, 'rule': 4, 'ai': 13, 'unknown': 0, 'irrelevant': 6})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **12** exact headline/source/date matches; prior report **20261210T125231Z-f6e71cad/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **1**; {'low_uncalibrated_model_confidence': 1}
- RSS source audit (metadata only, not article fact-checking): 23 unique headlines; 14 named publishers; 2 exact duplicates; 23 HTTPS source links; largest publisher share 26.09%; oldest publication 2026-12-04

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 649.3400 |
| Return 1D (%) | -0.2810 |
| Return 1W (%) | 3.4788 |
| Return 1M (%) | 1.2395 |
| Return YTD (%) | -1.3753 |
| Return 1Y (%) | 0.2173 |
| Annualized volatility (%) | 42.8188 |
| Beta vs SPY | 1.3226 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.2169 |
| Downside deviation (rf=0, %) | 28.4189 |
| Sortino (rf=0) | 0.3268 |
| Historical VaR 95% (1D, %) | 3.8949 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4757 |
| Tracking error vs SPY (%) | 37.9901 |
| P/E (trailing) | 21.42 |
| P/B | 6.09 |
| EV/EBITDA | 14.56 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 18.26 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 1.02 |
| MA50 | 655.2726 |
| Close vs MA50 (%) | -0.9054 |
| MA200 | 626.6919 |
| Close vs MA200 (%) | 3.6139 |
| RSI (14, Wilder) | 54.0199 |
| MACD (12,26) | 2.6326 |
| MACD signal (9) | -3.5832 |
| MACD histogram | 6.2158 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 300, 'SPY': 300}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 649.3400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: -0.2810 -> Adjusted price fell over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 3.4788 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 1.2395 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: -1.3753 -> Adjusted price fell over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 0.2173 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 42.8188 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.4189 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.3268 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8949 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4757 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 37.9901 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3226 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.2169 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 18.2614 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 1.0150 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 21.4233 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 54.0199 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 6.2158 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: -0.9054 -> Slightly below the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 3.6139 -> Slightly above the moving-average trend level.

## TAILWINDS

### Meta Stock Jumps: What's Going On?
- Summary: Meta Stock Jumps: What's Going On?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5>

### Why Meta’s stock is bucking the tech sector’s weakness and charming investors
- Summary: Meta outperforms tech sector, attracting investors.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5>

### Meta Stock May Have Lost Its Muse Pop, but the AI Agent Hasn’t Lost Momentum
- Summary: AI agent momentum continues despite stock dip.
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMibEFVX3lxTE9IS2FfbUIwT0FxZjV1MkxHbDFTclh6c19DcXJEYTJCUVJ2a2I5Z0xDUkdZMmpuWjlwSlB6SzFwY0JYdDJsa0FDODJrWVhyVHVJUFV4aWdTZ2tOTkxGaGZmT0RPREU2ejBEZDI0Uw?oc=5>

### Citi Sees 39% Upside In META Stock As Muse Reaches 36 Markets — Calls AI Agent Key Share Catalyst
- Summary: Citi forecasts significant upside for Meta shares, citing AI agent as key catalyst.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxQQl9nNkNsMUtVbVpxT0VPTC10UGk3Y1pBSngxRHZ4WjJNdTJOVEJLbTE3clBLTXJURU5qZkU5N2NjcWx0Q285bzhYeURyalprQ010eDNrVF8tbkIzcTI3RGZPVjRsVEhIdFlfcEw3V1BGSEw2aE9hdGs4cEs1ZTlHcFgtMG1YQ3FNcVJ6blRrbTh4dw?oc=5>

### Wall Street Is Bullish on Meta Stock as Muse AI Gains Traction
- Summary: Wall Street shows optimism for Meta as Muse AI gains traction, indicating potential upside.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMimgFBVV95cUxNX1Z6endFUm8ycWNsLU1EcUlHTi1jNUZMWjhhXzlxWUJMRFlPTS1FN1BIVDFjZThrdUJKeHpESzVIQ1VUelVORmFMRzE0TDMxUmZEWjhMUWtQV0dyUDl3aS1RekN6MWh1Z0ppcjgxU2xTSnhjSkRRdkE4NlZxTVNfNE1kMlltbnBHZlllTXctcE8yUlFEdjdKWEF3?oc=5>

## HEADWINDS

### Meta Stock Down with European Legal Setbacks, New Google Smart Glasses Threat
- Summary: Meta Stock Down with European Legal Setbacks, New Google Smart Glasses Threat
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiyAFBVV95cUxQcEtXQVRPY3lkd1l4MmphSkRCbUZ2enVMY3pkT29ZYUJBZ3BLNGhGRlREeGw4NEMyaHlHUTF0c0s3QkpGajZqUDVzUW50S3lZNzQxdE54ZDVLaFA5SVg3VWtod1hpUEpMVVQ2MTVudEN2VnNobnctRGdUSUlKa1NxT2VXalJfVFlOLVFsTUZnUVZGdW43RldYd3ZnTzFqWnlldEVzaGlaS0s2cUtwNEFabEpqQUtDZWd3VzA5NEVNejRyX2dDMzZnNg?oc=5>

### Meta Platforms (NASDAQ:META) Stock Price Down 1.4% - What's Next?
- Summary: Meta Platforms (NASDAQ:META) Stock Price Down 1.4% - What's Next?
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxNVEI4dG9mTGg0R3VDQ19XdmR4MGlfNmFhMC1OWUpzSDMtbnFETjhJM1F6Ykc1eFB5em1rWUJPM25FTnd2MGV3ZzRFS3FrbnBOeTJmRG00QlJGZHZCTjB4VUpta0VKdHVRakFTaldEZ0UwbzdfMHRJeHI2QzNOdk10ZHozVE56UGJIYldhaDhBeGZGVFRodzQzRHpNWEI3VHdPMVNOcExTdkhVT0hBeG15Z3pjNDdiSmN3?oc=5>

### Elon Musk sends a stark signal to Meta stock investors
- Summary: Elon Musk’s signal is perceived negatively by Meta investors, potentially dampening sentiment.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMijwFBVV95cUxOS1A0cjF2cDlLaXkxWE41eHU3M0JJaDBTNUkyam1jVUNEX19XWm5RdEs4cUZuT05LeUQ0dEl2TnpMWll2WkI1SnE0SmYzSkUwcTZXODRsa2l5Vi1HcTJRRVhLN1VmWkFFYlRTbW1TS3k5YS1VOGdUemV1NDhWREJ6RlRoWndtNWR0eEd1Q3NwQQ?oc=5>

### Meta Platforms (META) Stock Sinks As Market Gains: Here's Why
- Summary: Meta’s stock fell while markets rose, signaling a short‑term headwind for the company.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5>

## CATALYSTS

### Meta's 2-for-1 Stock Split Arrives in January. Is It a Buy Before 2026 Is Over?
- Summary: Meta's 2-for-1 Stock Split Arrives in January. Is It a Buy Before 2026 Is Over?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNcXFnQVhRb0p1bGRRYnFwcDRENVR2bC1UQTE5WEx4QkhqeGNwU1c3QUlVZDRvWGw0eVlHeDd1cXhOMHplcjhTeS1ucUFqejRxdWVyNzRVS3ZpTE1vYTc4ZDFYc0piVVdPaWdsN3BxLWpnSTNKYm80WVo1WFN4OE13VmtoZGl2X0pVajhFeW9rczRMSmczYV9wbHFnVDFienRVN1VzMzBSRkd4YVIteHJjLWN3VTNKRUxNNU1VOQ?oc=5>

### Buy, Sell, Or Hold Meta Stock At $650?
- Summary: Analyst issues a buy/sell/hold recommendation for Meta at $650.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPbzZ5UXdkeGY4amgxZDNZakcxY0pOOW1PX2N3ZFZMekdJdUxGY0NkdUVMdlJUZWM2aUszTTBMZzJWZEdkS3B1eldhd21yanNCeUx6eVB5WklMaTBzS2ZJTmxsb2lKTTkxNTZxVnFhQ1lRR0tQX2RxdWIwNmNZSERlS3lRVDU4aGN4bUtlTmtoOEpteExQaGVEUlcwMA?oc=5>

### Meta Platforms Just Unveiled Its Pocket-Sized AI Device. What It Means for META Stock.
- Summary: Meta launches a compact AI device, signaling new product innovation and potential revenue streams.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMixwFBVV95cUxPMUZfazdkSDFJTTBQYnFINzY0UHJFNVRxSU9UR1loNGNXM0pwc2pTYWxEb21oUk85WHJjcDZjN0RmLWJhMjgyVHZwTFVjTzRsdnNtZlhLQnhBdW5FX3hiRWpCSGhveW1jLThWTEY3WmFPRm9tVTVWdWFGZEFZLUpoRjhtdXFkazdfOG9ybWlQYy0tcnVxVVhPVzZmSkJLMEZzV0RXeFpnU0YzNmJmX3Z0NlhlZXVmY2lCdlBnSlp3ZmwyaUtBRDRZ?oc=5>

### If Meta Sells New Shares, What Happens To Your Meta Stock?
- Summary: Meta may issue new shares, potentially diluting existing holdings.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQYkhBNHhHeVA1Z1ZVVVdDRFZhY0loY2gwRHhwV1RTYlhlV1lzYWQ3VEF0Q0pEU2hBeklEWG9QblpZX2lKS1U0bEg3aUJMeDRfcUx2bmY1X2ptcHVWUU9rSTFWcFJ5dHFqYl85TlRfQVdCM2lPTFdiMjhJSWtmQk9MMDZrVHdYUlFjQW1ZUWYxdUloU2VVSG5XM2IwY3loYTd6RUlGaGl3MEk1V0swT281dUN0V2pWT0Nh?oc=5>

### Meta Platforms (META) Adds Nordic Shopping Data, Is The Stock Trading At A Premium?
- Summary: Meta acquires Nordic shopping data, enhancing its e-commerce capabilities and data assets.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNbHNDVWdUTmk1aUVYbEJqWnBrNUR6TWdpQTR2aHU0bUI4b2hZUWxkU3dxNWRSUXcwV3ZLVDRPU3hqb3dZTy02YXZOSmYwQjJhdy01SkpsLUg1aGRWaEJJb29MMi1OckxFX1VxR01WYnpGNGZUV0lCMk92RHkycVc3cXB6eTMtVFFScTJQdVVabmh1U19SNGF5amRWTnk?oc=5>

### Meta Stock Could Post Only Its 3rd Full-Year Loss as a Public Company. History Says What Came Next.
- Summary: Potential third full-year loss for Meta as a public company.
- Date: 2026-12-04 | Impact: high | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeHJxMzE4NkxRMEd4TjlMV1dnRDhhN2FSdURCS0RPb0Q5aHZLOFlmOWo1M1NhMWFrRFlHbHoydnBvTDNLc2hjZXJNbEVkUDBFU3pLTnpPamk1dGlic1hCYVpnRlFzSFg3ek0xRkxCcWlyTWY4YmxoYjNfODJESHo1YlQzTGdJZTBNYVNiaWpUcUhST2pYX0VzYmtnMGtIY0dRTEhjblZUNWFhX0VKMGJ3RDRtUjZ6N3VYMFFN?oc=5>

### Meta Platforms Bulls: Look At Its Equity Raise Plan And Negative FCF (NASDAQ:META)
- Summary: Meta is considering an equity raise amid negative free cash flow, potentially impacting capital structure and investor sentiment.
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMirAFBVV95cUxPQ25ISm9JZ0YzT01la1VaSFVqR21wUUtXRE80OWg4TDF0QmwzOWF6MlNiNkM3YW5Hck4wNWJ0VlRYVjVESmdOcEh5Wk82d25yb1VONGZDSnlxY3hwTkE3QU9EU081am5vME03SGFISHU1M3hHeVZ1RkcwdGlkemYwaW1uVjFVa2ZtVURzeWI0clNUa0ZUNzBwbGdUU0xoVFJHWjBWa25mYjlSQVct?oc=5>

## RISKS

### Musk Credits Meta With “Niagara Falls Levels of Free Cash Flow.” Can It Fund Its AI Build Without Debt?
- Summary: Questioning Meta’s ability to fund AI growth without debt introduces financial risk.
- Date: 2026-12-10 | Impact: medium | Horizon: medium | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxQZHROZ0RsTWlHZzNacWZxam5pSTB0dmtITmdZbmNTZnBvYkM5aS1jMnVaeWZ6U2RibjhMZU5kcVp0TWlqUTVrZWdZdnRreHRZb3NQUUhmTGszdUgxS2tES2kxRVBNZFRod29JbE5uY3gxVzdjc2FOR0twazdYejVHTlY1X3NsNFh2QjRwZFBiRmItaW1hOUpaVE9pa0k?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **21.42** | **6.09** | **14.56** | **26.10** | **1,659,869,724,672.00 USD** | **0.22** |
| GOOGL | 14.36 | 5.07 | 17.50 | 24.70 | 3,343,722,217,472.00 USD | -14.83 |
| SNAP | N/A | 4.03 | 54.93 | 14.30 | 9,047,262,208.00 USD | -33.84 |
| PINS | 84.96 | 3.76 | 38.56 | 11.90 | 11,693,824,000.00 USD | -26.63 |

Peers fetched as_of: 2026-12-10; META reuses existing data (market data as_of: 2026-12-10); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-10

| Metric | series_id | Latest value | Observation date |
|---|---|---:|---|
| Unemployment rate (%) | UNRATE | 4.00 | 2026-11-01 |
| Consumer Price Index (1982–1984=100) | CPIAUCSL | 337.20 | 2026-11-01 |
| Federal funds rate (%) | FEDFUNDS | 3.88 | 2026-11-01 |
| ISM Manufacturing PMI | NAPM | N/A | N/A |

## LATEST FILING (EDGAR)

- Form: 10-Q
- Filing date: 2026-10-22
- Revenue (latest available single quarter): 13,727,000,000.00 USD; period 2018-07-01/2018-09-30; fiscal year/reporting period 2018/Q3
- Net income (latest available single quarter): 9,860,000,000.00 USD; period 2026-07-01/2026-09-30; fiscal year/reporting period 2026/Q3
- SEC link: https://www.sec.gov/Archives/edgar/data/1326801/000162828026066773/meta-20260930.htm

SEC requests use the configured organization and contact identity; unavailable source data is shown as N/A. Financial values use directly reported periods of approximately three months, without deriving quarters from cumulative values; fiscal year/period labels come from original facts and may refer to later comparative statements.

API documentation: [SEC EDGAR APIs](https://www.sec.gov/search-filings/edgar-application-programming-interfaces), [FRED observations](https://fred.stlouisfed.org/docs/api/fred/series_observations.html).

## SOURCES

- https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5
- https://news.google.com/rss/articles/CBMibEFVX3lxTE9IS2FfbUIwT0FxZjV1MkxHbDFTclh6c19DcXJEYTJCUVJ2a2I5Z0xDUkdZMmpuWjlwSlB6SzFwY0JYdDJsa0FDODJrWVhyVHVJUFV4aWdTZ2tOTkxGaGZmT0RPREU2ejBEZDI0Uw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxQQl9nNkNsMUtVbVpxT0VPTC10UGk3Y1pBSngxRHZ4WjJNdTJOVEJLbTE3clBLTXJURU5qZkU5N2NjcWx0Q285bzhYeURyalprQ010eDNrVF8tbkIzcTI3RGZPVjRsVEhIdFlfcEw3V1BGSEw2aE9hdGs4cEs1ZTlHcFgtMG1YQ3FNcVJ6blRrbTh4dw?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNX1Z6endFUm8ycWNsLU1EcUlHTi1jNUZMWjhhXzlxWUJMRFlPTS1FN1BIVDFjZThrdUJKeHpESzVIQ1VUelVORmFMRzE0TDMxUmZEWjhMUWtQV0dyUDl3aS1RekN6MWh1Z0ppcjgxU2xTSnhjSkRRdkE4NlZxTVNfNE1kMlltbnBHZlllTXctcE8yUlFEdjdKWEF3?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQcEtXQVRPY3lkd1l4MmphSkRCbUZ2enVMY3pkT29ZYUJBZ3BLNGhGRlREeGw4NEMyaHlHUTF0c0s3QkpGajZqUDVzUW50S3lZNzQxdE54ZDVLaFA5SVg3VWtod1hpUEpMVVQ2MTVudEN2VnNobnctRGdUSUlKa1NxT2VXalJfVFlOLVFsTUZnUVZGdW43RldYd3ZnTzFqWnlldEVzaGlaS0s2cUtwNEFabEpqQUtDZWd3VzA5NEVNejRyX2dDMzZnNg?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNVEI4dG9mTGg0R3VDQ19XdmR4MGlfNmFhMC1OWUpzSDMtbnFETjhJM1F6Ykc1eFB5em1rWUJPM25FTnd2MGV3ZzRFS3FrbnBOeTJmRG00QlJGZHZCTjB4VUpta0VKdHVRakFTaldEZ0UwbzdfMHRJeHI2QzNOdk10ZHozVE56UGJIYldhaDhBeGZGVFRodzQzRHpNWEI3VHdPMVNOcExTdkhVT0hBeG15Z3pjNDdiSmN3?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOS1A0cjF2cDlLaXkxWE41eHU3M0JJaDBTNUkyam1jVUNEX19XWm5RdEs4cUZuT05LeUQ0dEl2TnpMWll2WkI1SnE0SmYzSkUwcTZXODRsa2l5Vi1HcTJRRVhLN1VmWkFFYlRTbW1TS3k5YS1VOGdUemV1NDhWREJ6RlRoWndtNWR0eEd1Q3NwQQ?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxPQjZ3c2tkNXRjeXVBeERBV0VZMWhlNW44VEtDSnR1QU9VRmV4UFhsWDF5MEpLOEpSeS1aNDJWNHJROEVkUTVLRGhfdm1xTWU4eFhKdEFoOFFUSlFRSGhWaU1ncGxNS0NSekJMM2pKRlRVaTBfLU9HTGxjZHpST1YwM0J5cmZRX25wZ09RU1poYzg3alVjaUEzWkk0eUE?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNcXFnQVhRb0p1bGRRYnFwcDRENVR2bC1UQTE5WEx4QkhqeGNwU1c3QUlVZDRvWGw0eVlHeDd1cXhOMHplcjhTeS1ucUFqejRxdWVyNzRVS3ZpTE1vYTc4ZDFYc0piVVdPaWdsN3BxLWpnSTNKYm80WVo1WFN4OE13VmtoZGl2X0pVajhFeW9rczRMSmczYV9wbHFnVDFienRVN1VzMzBSRkd4YVIteHJjLWN3VTNKRUxNNU1VOQ?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPbzZ5UXdkeGY4amgxZDNZakcxY0pOOW1PX2N3ZFZMekdJdUxGY0NkdUVMdlJUZWM2aUszTTBMZzJWZEdkS3B1eldhd21yanNCeUx6eVB5WklMaTBzS2ZJTmxsb2lKTTkxNTZxVnFhQ1lRR0tQX2RxdWIwNmNZSERlS3lRVDU4aGN4bUtlTmtoOEpteExQaGVEUlcwMA?oc=5
- https://news.google.com/rss/articles/CBMixwFBVV95cUxPMUZfazdkSDFJTTBQYnFINzY0UHJFNVRxSU9UR1loNGNXM0pwc2pTYWxEb21oUk85WHJjcDZjN0RmLWJhMjgyVHZwTFVjTzRsdnNtZlhLQnhBdW5FX3hiRWpCSGhveW1jLThWTEY3WmFPRm9tVTVWdWFGZEFZLUpoRjhtdXFkazdfOG9ybWlQYy0tcnVxVVhPVzZmSkJLMEZzV0RXeFpnU0YzNmJmX3Z0NlhlZXVmY2lCdlBnSlp3ZmwyaUtBRDRZ?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQYkhBNHhHeVA1Z1ZVVVdDRFZhY0loY2gwRHhwV1RTYlhlV1lzYWQ3VEF0Q0pEU2hBeklEWG9QblpZX2lKS1U0bEg3aUJMeDRfcUx2bmY1X2ptcHVWUU9rSTFWcFJ5dHFqYl85TlRfQVdCM2lPTFdiMjhJSWtmQk9MMDZrVHdYUlFjQW1ZUWYxdUloU2VVSG5XM2IwY3loYTd6RUlGaGl3MEk1V0swT281dUN0V2pWT0Nh?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxNbHNDVWdUTmk1aUVYbEJqWnBrNUR6TWdpQTR2aHU0bUI4b2hZUWxkU3dxNWRSUXcwV3ZLVDRPU3hqb3dZTy02YXZOSmYwQjJhdy01SkpsLUg1aGRWaEJJb29MMi1OckxFX1VxR01WYnpGNGZUV0lCMk92RHkycVc3cXB6eTMtVFFScTJQdVVabmh1U19SNGF5amRWTnk?oc=5
- https://news.google.com/rss/articles/CBMiuwFBVV95cUxNeHJxMzE4NkxRMEd4TjlMV1dnRDhhN2FSdURCS0RPb0Q5aHZLOFlmOWo1M1NhMWFrRFlHbHoydnBvTDNLc2hjZXJNbEVkUDBFU3pLTnpPamk1dGlic1hCYVpnRlFzSFg3ek0xRkxCcWlyTWY4YmxoYjNfODJESHo1YlQzTGdJZTBNYVNiaWpUcUhST2pYX0VzYmtnMGtIY0dRTEhjblZUNWFhX0VKMGJ3RDRtUjZ6N3VYMFFN?oc=5
- https://news.google.com/rss/articles/CBMirAFBVV95cUxPQ25ISm9JZ0YzT01la1VaSFVqR21wUUtXRE80OWg4TDF0QmwzOWF6MlNiNkM3YW5Hck4wNWJ0VlRYVjVESmdOcEh5Wk82d25yb1VONGZDSnlxY3hwTkE3QU9EU081am5vME03SGFISHU1M3hHeVZ1RkcwdGlkemYwaW1uVjFVa2ZtVURzeWI0clNUa0ZUNzBwbGdUU0xoVFJHWjBWa25mYjlSQVct?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxQZHROZ0RsTWlHZzNacWZxam5pSTB0dmtITmdZbmNTZnBvYkM5aS1jMnVaeWZ6U2RibjhMZU5kcVp0TWlqUTVrZWdZdnRreHRZb3NQUUhmTGszdUgxS2tES2kxRVBNZFRod29JbE5uY3gxVzdjc2FOR0twazdYejVHTlY1X3NsNFh2QjRwZFBiRmItaW1hOUpaVE9pa0k?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
