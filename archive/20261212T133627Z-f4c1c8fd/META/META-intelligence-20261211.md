# META Intelligence Report

- ticker: **META**
- Report as_of: **2026-12-11**
- Market data as_of: **2026-12-11**
- Quant sources: https://finance.yahoo.com/quote/META/history/, https://finance.yahoo.com/quote/SPY/history/, https://finance.yahoo.com/quote/META/key-statistics/
- AI analysis snapshot as_of: **2026-12-11**
- Snapshot note: report rendering uses saved source snapshots with separate observation dates. The daily price bar may be provisional before the listing market closes. Check source dates and availability.
- Market data fetched_at (UTC): **2026-12-12T13:50:05.390824+00:00**
- AI status: **Available**
- AI model (configured): **openai/gpt-oss-20b** (RSS headlines; rule and AI item counts: {'unique_headlines': 24, 'rule': 8, 'ai': 11, 'unknown': 0, 'irrelevant': 5})
- AI model(s) actually used: **openai/gpt-oss-20b**
- Verified recent classification reuse: **6** exact headline/source/date matches; prior report **20261211T133447Z-da411cdc/META** (reused decisions are not new model calls).
- News classification review flags (heuristic, not confirmed errors): **3**; {'low_uncalibrated_model_confidence': 2, 'short_term_price_move_in_structural_risks': 1}
- RSS source audit (metadata only, not article fact-checking): 24 unique headlines; 12 named publishers; 1 exact duplicates; 24 HTTPS source links; largest publisher share 33.33%; oldest publication 2026-12-07

## QUANTITATIVE

| Metric | Value |
|---|---:|
| Close | 687.3400 |
| Return 1D (%) | 5.8521 |
| Return 1W (%) | 9.8514 |
| Return 1M (%) | 9.3150 |
| Return YTD (%) | 4.3963 |
| Return 1Y (%) | 5.6628 |
| Annualized volatility (%) | 43.2121 |
| Beta vs SPY | 1.3280 |
| Max drawdown (%) | -28.7332 |
| Sharpe (rf=0) | 0.3416 |
| Downside deviation (rf=0, %) | 28.4189 |
| Sortino (rf=0) | 0.5195 |
| Historical VaR 95% (1D, %) | 3.8949 |
| Historical ES 95% (1D, %) | 5.8049 |
| Correlation vs SPY | 0.4733 |
| Tracking error vs SPY (%) | 38.3989 |
| P/E (trailing) | 23.10 |
| P/B | 6.45 |
| EV/EBITDA | 14.56 |
| Revenue growth (%) | 26.10 |
| Forward P/E (estimate) | 19.33 |
| Gross margin (%) | 81.03 |
| Operating margin (%) | 37.78 |
| Return on equity (%) | 32.26 |
| Free cash flow yield (%) | 0.96 |
| MA50 | 654.5008 |
| Close vs MA50 (%) | 5.0174 |
| MA200 | 626.8520 |
| Close vs MA200 (%) | 9.6495 |
| RSI (14, Wilder) | 62.5288 |
| MACD (12,26) | 6.3503 |
| MACD signal (9) | -1.5965 |
| MACD histogram | 7.9468 |

Methodology: adjusted daily closes (yfinance auto_adjust=True; Stooq fallback if unavailable). 1Y return uses the last trading day on or before the one-year boundary.
Market data sample: {'META': 301, 'SPY': 301}.
Fundamental context (yfinance company info snapshot): forward P/E is an estimate; gross/operating margins and return on equity are provider-reported fractional ratios converted to percentages. Free cash flow yield is computed only when financial and listing currencies are explicitly equal. Vendor fundamentals can be stale and may use different fiscal periods.
Additional risk measures use a trailing calendar year of observed daily adjusted closes: downside deviation and Sortino use a zero target and sqrt(252) scaling (minimum 20 daily returns); historical one-day 95% VaR/ES use the empirical 5th percentile and tail average (minimum 100 daily returns); correlation and tracking error align asset/SPY return end dates (minimum 20 pairs). Values are historical, not forecasts. SPY comparisons are in each listing's native currency, without FX conversion.

## HOW TO READ THE QUANTITATIVE SECTION

These rule-based bands are judgment choices for this research report, not investment advice.

- **Close**: The latest adjusted closing price is measured in the quoted currency. This value: 687.3400 -> Price level only; it does not by itself indicate valuation.
- **Return 1D (%)**: The adjusted closing price change over one trading day is measured as a percentage. This value: 5.8521 -> Adjusted price rose over this period.
- **Return 1W (%)**: The adjusted closing price change over one week is measured as a percentage. This value: 9.8514 -> Adjusted price rose over this period.
- **Return 1M (%)**: The adjusted closing price change over one month is measured as a percentage. This value: 9.3150 -> Adjusted price rose over this period.
- **Return YTD (%)**: The adjusted closing price change over the year to date is measured as a percentage. This value: 4.3963 -> Adjusted price rose over this period.
- **Return 1Y (%)**: The adjusted closing price change over one year is measured as a percentage. This value: 5.6628 -> Adjusted price rose over this period.
- **Annualized volatility (%)**: The variability of daily returns is scaled to one year as a percentage. This value: 43.2121 -> High annualized volatility.
- **Downside deviation (rf=0, %)**: Root-mean-square downside daily return below zero, annualized with 252 trading days; historical, not predictive. This value: 28.4189 -> No interpretation rule is available for this metric.
- **Sortino (rf=0)**: Mean daily return divided by zero-target downside deviation, scaled by sqrt(252); undefined when downside deviation is zero. This value: 0.5195 -> No interpretation rule is available for this metric.
- **Historical VaR 95% (1D, %)**: Observed daily loss at the empirical fifth-percentile return, floored at zero; not a maximum loss. This value: 3.8949 -> No interpretation rule is available for this metric.
- **Historical ES 95% (1D, %)**: Average observed loss in returns at or below the empirical fifth percentile, floored at zero. This value: 5.8049 -> No interpretation rule is available for this metric.
- **Correlation vs SPY**: Pearson correlation of date-aligned daily asset/SPY returns in the sample; native-currency returns are not converted. This value: 0.4733 -> No interpretation rule is available for this metric.
- **Tracking error vs SPY (%)**: Annualized sample standard deviation of date-aligned daily asset-minus-SPY returns, in percentage points. This value: 38.3989 -> No interpretation rule is available for this metric.
- **Beta vs SPY**: Beta estimates how sensitively returns move with the SPY market benchmark. This value: 1.3280 -> Amplified market sensitivity.
- **Max drawdown (%)**: The largest peak-to-trough price decline in the sampled history is measured as a percentage. This value: -28.7332 -> Moderate peak-to-trough loss magnitude.
- **Sharpe (rf=0)**: Sharpe measures annualized return per unit of volatility using a zero risk-free rate. This value: 0.3416 -> Modest risk-adjusted return.
- **Forward P/E (estimate)**: Vendor estimate of price relative to expected future earnings; estimates can change. This value: 19.3301 -> No interpretation rule is available for this metric.
- **Gross margin (%)**: Gross profit divided by revenue, using the vendor-provided ratio; periods may differ. This value: 81.0340 -> No interpretation rule is available for this metric.
- **Operating margin (%)**: Operating income divided by revenue, using the vendor-provided ratio. This value: 37.7770 -> No interpretation rule is available for this metric.
- **Return on equity (%)**: Vendor-reported profit relative to shareholder equity; leverage can affect the ratio. This value: 32.2640 -> Adjusted price rose over this period.
- **Free cash flow yield (%)**: Free cash flow divided by market capitalization, only when both reported currencies match. This value: 0.9589 -> No interpretation rule is available for this metric.
- **P/E (trailing)**: The share price is divided by trailing earnings per share. This value: 23.0961 -> Moderate trailing earnings multiple under the research bands.
- **RSI (14, Wilder)**: The 14-period relative strength index compares recent gains with losses on a 0 to 100 scale. This value: 62.5288 -> Neutral momentum reading.
- **MACD histogram**: The difference between MACD and its signal line measures their momentum gap in price units. This value: 7.9468 -> Positive momentum relative to the MACD signal line.
- **Close vs MA50 (%)**: The closing price distance from its 50-day moving average is measured as a percentage. This value: 5.0174 -> Clearly above the moving-average trend level.
- **Close vs MA200 (%)**: The closing price distance from its 200-day moving average is measured as a percentage. This value: 9.6495 -> Clearly above the moving-average trend level.

## TAILWINDS

### Meta Stock Jumps As JPMorgan Names It Among Top Internet Picks For 2027, Muse Tops EU App Store Charts
- Summary: Meta Stock Jumps As JPMorgan Names It Among Top Internet Picks For 2027, Muse Tops EU App Store Charts
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxNMGxWbDQtcFJtd1JVbE1JQTdsM0I1c29iOHFZeDJlTUxGaDR3RmxST3lyOFpEZzQ1WDF1Q3VES1l4TmRSdkdaRlNKSVJxbXEyaEVQZTNMczQzZTdHTUt4Qmc2X0NEN2JIbnNGWmM0NUJLdExLX011ZVNLajRnelBTUFpKV0pfS3owWHR1M1VRSF9ETjRya0w4YUJSNHc?oc=5>

### Meta Soars 5% on JPMorgan’s Top 2027 Pick: Analyst Expects 2027 to Mark “Peak Burn”
- Summary: Meta Soars 5% on JPMorgan’s Top 2027 Pick: Analyst Expects 2027 to Mark “Peak Burn”
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMipwFBVV95cUxPRWZocFg1cVFkcXM1UGg3endUUHRncERXV0ZiYkZPV01BOHhRQ01JMUhfS2FmZFFVX0FMblJXSlBrXzF6aVphZmQzSTNXMmJMTldRd0k5d0doamowYWhGeExYWFZoa3V3dXlDRGRzVHR4MDBySXRmY2xfU1RxY1RXLUlDTmdKQmtHRjc4SmRqVG9KY3pGTWtIcmxGandDcXJDYUZ5ZUZxcw?oc=5>

### Meta Stock Jumps: What's Going On?
- Summary: Meta Stock Jumps: What's Going On?
- Date: 2026-12-07 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5>

### Meta Stock Jumps More Than 9% in a Down Week as Muse and JPMorgan Lift Sentiment
- Summary: Meta Stock Jumps More Than 9% in a Down Week as Muse and JPMorgan Lift Sentiment
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMiqgFBVV95cUxQSlF5WHkxT09ZTHJCVkVPQmJhcXFabmlZZE1yRW56Q2FmQlVxYUppb3NzRU5FQ1U1NE5nT0lKWVk5bFpYcVZBZkJtQm9QNlNaWW5xTjZzYTZndXJsQTFuVFV2cG9CUkVTcmwtZVdHY2JidDd4OFRraEdmeU0xcVhPdC1JMkVxMGNqOURCN0JDQzVyOEthZ3ZQXzRiRko3VUdNZ1ctb2ZiZl80UQ?oc=5>

### Why Meta’s stock is bucking the tech sector’s weakness and charming investors
- Summary: Meta outperforms tech sector, attracting investors.
- Date: 2026-12-07 | Impact: high | Horizon: short | Confidence: 0.85
- Sources: <https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5>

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

## CATALYSTS

### Meta's 2-for-1 Stock Split Arrives in January. Is It a Buy Before 2026 Is Over?
- Summary: Meta's 2-for-1 Stock Split Arrives in January. Is It a Buy Before 2026 Is Over?
- Date: 2026-12-10 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMivAFBVV95cUxNcXFnQVhRb0p1bGRRYnFwcDRENVR2bC1UQTE5WEx4QkhqeGNwU1c3QUlVZDRvWGw0eVlHeDd1cXhOMHplcjhTeS1ucUFqejRxdWVyNzRVS3ZpTE1vYTc4ZDFYc0piVVdPaWdsN3BxLWpnSTNKYm80WVo1WFN4OE13VmtoZGl2X0pVajhFeW9rczRMSmczYV9wbHFnVDFienRVN1VzMzBSRkd4YVIteHJjLWN3VTNKRUxNNU1VOQ?oc=5>

### Meta Stocks Climb 3.98% as Muse AI Agent Launches Across the European Union
- Summary: Meta Stocks Climb 3.98% as Muse AI Agent Launches Across the European Union
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikAFBVV95cUxNU2Q1WG1aT2JTdFRPdE82N1p2LXRQUXVCYjVoQ19EUXpVVFZtcjlMN3F6MjVndnZQRzBnRVBFZjRvZnVmdlFaYjhfOTNGLVJkRjhRSkJmNFRVVUlUWXk1djAtb2poSl9zcEd6NVBTeGxCNkhwMGJwZ0JnQUZQS0dMLVZReVduSko4NWowdmFJcS0?oc=5>

### If Meta Sells New Shares, What Happens To Your Meta Stock?
- Summary: Meta may issue new shares, potentially diluting existing holdings.
- Date: 2026-12-09 | Impact: low | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMiuAFBVV95cUxQYkhBNHhHeVA1Z1ZVVVdDRFZhY0loY2gwRHhwV1RTYlhlV1lzYWQ3VEF0Q0pEU2hBeklEWG9QblpZX2lKS1U0bEg3aUJMeDRfcUx2bmY1X2ptcHVWUU9rSTFWcFJ5dHFqYl85TlRfQVdCM2lPTFdiMjhJSWtmQk9MMDZrVHdYUlFjQW1ZUWYxdUloU2VVSG5XM2IwY3loYTd6RUlGaGl3MEk1V0swT281dUN0V2pWT0Nh?oc=5>

### Buy, Sell, Or Hold Meta Stock At $650?
- Summary: Analyst issues a buy/sell/hold recommendation for Meta at $650.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMimwFBVV95cUxPbzZ5UXdkeGY4amgxZDNZakcxY0pOOW1PX2N3ZFZMekdJdUxGY0NkdUVMdlJUZWM2aUszTTBMZzJWZEdkS3B1eldhd21yanNCeUx6eVB5WklMaTBzS2ZJTmxsb2lKTTkxNTZxVnFhQ1lRR0tQX2RxdWIwNmNZSERlS3lRVDU4aGN4bUtlTmtoOEpteExQaGVEUlcwMA?oc=5>

### Meta Stock Hits October High Despite Europe Scrutiny, Musk's AI Debt Jab: What's Going On?
- Summary: Meta shares reach October peak amid regulatory scrutiny and Musk’s comments.
- Date: 2026-12-11 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMi3wFBVV95cUxNQzh6UlN1ZkNiT1hESHZZTkRJU1FrMlpWSUt3UmgtQXlaYWR5b19KaVlKR1JVWE1DNEtVcGdHdmpMeXp3VEhDS0RIdGJhU1FQNExvU2xCWkRESW0yUEQ1QlFnSEFXc0FCdkJITkN2WlRMclB0Qk5wejYxNGpMOFk2Vk5oUWRWeFFFaEdBc08yRFlyOFVhaS1KVV9teHZELVZBMHFvd0FlSjd3Mi14d244ZklKeHpNV1RaLW4yLWNfU1ZlMDhIRUs2R1BXQWh5X1NCZkpyS25GVkMwLWVhU3NB?oc=5>

### Could Meta Actually Climb 16%? Or Is Stifel Totally Wrong?
- Summary: Analyst forecast may lift Meta’s valuation, potentially boosting investor sentiment.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.7
- Sources: <https://news.google.com/rss/articles/CBMimAFBVV95cUxNc045T21qbWc5YWJMZ3V5QUpWQ1EybWpSaFlkdFR5TkZWY1pGNzROYUNraVNzckl6eWFCb012eWxqck5qMVVCVjNmemo4bWVZd3Bqc1lNcklOT3E3X1ZxZUdRU0hxQl9YOEV1Ym52cGdsX1JDaVJtbDM2c2JZRG14US1oSGt1cjJWdzdkZXBVc2V4Y0ZHWVRIVg?oc=5>

### Meta Stock Jumped 4% on a Day the Nasdaq Sank. Here’s Why
- Summary: Positive market reaction to Meta’s performance amid broader market decline.
- Date: 2026-12-08 | Impact: medium | Horizon: short | Confidence: 0.8
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNdE9Na1NvOGptLUppaU1JOEVMM0VQMVkxMklhVWx4WWtxVldhM25SZWFVNUJpLTZMejhWVHJDNTN0VkwwV2p4MlFoLTBIYTVBWV80aEtTOE5IUDN2MUN2WXdvNWFFRFp1VjRLbnVZRHZPMWFicWQ3UjlnU1h0UldiMDFtcVg2RFFBUkdEM0ZsUHRWZw?oc=5>

### Can Meta Bring Back The Buzz In Muse AI? Zuckerberg Eyes Expansion
- Summary: Potential product expansion could enhance Meta’s AI offerings and user engagement.
- Date: 2026-12-11 | Impact: medium | Horizon: medium | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMikgFBVV95cUxNRmRLLU5kZTU2RlV3ek92cUVaeG16TGF3YmJnRnNOWnFFXzRWcklkTHMweHBiNkp1WU85MlZIWkRVb1pYZlVMd3JSb0xQVGlPNlM3dXgxN1NmZE1ONnlwQ212OUI4S285Q3JGMXZZbjdYMzB1SXdYSXBYbGJfa3R3ZTRjeWpweGxhczE1aGl5d1ZaUQ?oc=5>

### Meta Platforms (META) is Amongst the Most Promising Names Within the Trillion Dollar Club
- Summary: Meta Platforms highlighted as a promising company within the trillion-dollar club.
- Date: 2026-12-11 | Impact: low | Horizon: short | Confidence: 0.6
- Sources: <https://news.google.com/rss/articles/CBMingFBVV95cUxPVG9SMTJQVjhRRHpEYWRQZTNNTi0wUjhKOTM3U0lVUnRsd1MxRUN1X1pyalU1MWtLLW9NZGFKQ3NGYTBYWk9wMXJYalQ0OWN0b24xV1VRVG5vRUlYVFpkOGhNaDJCbFdGVU96M3EtSHpGRU03Zzg4LXRUUmIzQWVoaTJEUVZDRlJiTmtZWGdVOGVwdDEtamQtTzhfN2Zldw?oc=5>

## RISKS

### Meta Platforms (META) Stock Sinks As Market Gains: Here's Why
- Summary: Meta shares fall while broader market gains.
- Date: 2026-12-09 | Impact: medium | Horizon: short | Confidence: 0.9
- Sources: <https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5>

## PEER COMPARABLES

| ticker | P/E | P/B | EV/EBITDA | Revenue growth (%) | Market cap (listing currency) | 1Y return (%) |
|---|---:|---:|---:|---:|---:|---:|
| **META** | **23.10** | **6.45** | **14.56** | **26.10** | **1,757,006,921,728.00 USD** | **5.66** |
| GOOGL | 14.19 | 5.01 | 17.50 | 24.70 | 3,305,241,837,568.00 USD | -13.71 |
| SNAP | N/A | 4.16 | 54.93 | 14.30 | 9,340,780,544.00 USD | -29.19 |
| PINS | 85.42 | 3.78 | 38.56 | 11.90 | 11,756,910,592.00 USD | -23.74 |

Peers fetched as_of: 2026-12-11; META reuses existing data (market data as_of: 2026-12-11); fundamentals are yfinance info snapshots. 1Y return uses adjusted daily closes relative to the nearest trading day on or before one year earlier; missing values are not interpolated.

## EARNINGS CALENDAR

- Last reported earnings: 2026-10-21
- Next expected earnings: 2027-01-27 (yfinance; expected dates may change)

## MACRO (FRED)

Fetched as_of: 2026-12-11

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

- https://news.google.com/rss/articles/CBMinAFBVV95cUxNMGxWbDQtcFJtd1JVbE1JQTdsM0I1c29iOHFZeDJlTUxGaDR3RmxST3lyOFpEZzQ1WDF1Q3VES1l4TmRSdkdaRlNKSVJxbXEyaEVQZTNMczQzZTdHTUt4Qmc2X0NEN2JIbnNGWmM0NUJLdExLX011ZVNLajRnelBTUFpKV0pfS3owWHR1M1VRSF9ETjRya0w4YUJSNHc?oc=5
- https://news.google.com/rss/articles/CBMipwFBVV95cUxPRWZocFg1cVFkcXM1UGg3endUUHRncERXV0ZiYkZPV01BOHhRQ01JMUhfS2FmZFFVX0FMblJXSlBrXzF6aVphZmQzSTNXMmJMTldRd0k5d0doamowYWhGeExYWFZoa3V3dXlDRGRzVHR4MDBySXRmY2xfU1RxY1RXLUlDTmdKQmtHRjc4SmRqVG9KY3pGTWtIcmxGandDcXJDYUZ5ZUZxcw?oc=5
- https://news.google.com/rss/articles/CBMilwFBVV95cUxOWE9oSW5uQXY4UkpsUndiZjRKWVFPRHV5TlVlWk80a3RwcWpQd3JFYjlaLTFqOTVnbmNfb1RNMGhKbXdSdlh1QUZRaTFFdHFPZkROQXlKREV6dkcwY0R6eFNRVU1LVXQ2cEM0cXM0bUw2QmkxSkU5UzkwcWhjRjNUcnpFNHFOSGlRZXpENzFidHQtTGF1bmo4?oc=5
- https://news.google.com/rss/articles/CBMiqgFBVV95cUxQSlF5WHkxT09ZTHJCVkVPQmJhcXFabmlZZE1yRW56Q2FmQlVxYUppb3NzRU5FQ1U1NE5nT0lKWVk5bFpYcVZBZkJtQm9QNlNaWW5xTjZzYTZndXJsQTFuVFV2cG9CUkVTcmwtZVdHY2JidDd4OFRraEdmeU0xcVhPdC1JMkVxMGNqOURCN0JDQzVyOEthZ3ZQXzRiRko3VUdNZ1ctb2ZiZl80UQ?oc=5
- https://news.google.com/rss/articles/CBMiugFBVV95cUxQSlBDNkRSZmxsOVV2UnYzV050enpsZWZWRU5mQ1p3RGhwZlJGM2t5YjZIWmtMY3BFN3dvT042Nl9oVm5tekFleEgwTkNNNGpxZnduaVFmMkp6VzNDWkRyM09VMEZlazR4UVRjWHdhLWtLM3A5WFpZaVhWZmNGRTllNU1nX2YwemtQdGxybXRzaDlGdkl3MjJndUROUFh1YVl0cTJ4YXE2NnpGUUlPcEZxU0l0WHJrY1FVcXc?oc=5
- https://news.google.com/rss/articles/CBMimgFBVV95cUxNX1Z6endFUm8ycWNsLU1EcUlHTi1jNUZMWjhhXzlxWUJMRFlPTS1FN1BIVDFjZThrdUJKeHpESzVIQ1VUelVORmFMRzE0TDMxUmZEWjhMUWtQV0dyUDl3aS1RekN6MWh1Z0ppcjgxU2xTSnhjSkRRdkE4NlZxTVNfNE1kMlltbnBHZlllTXctcE8yUlFEdjdKWEF3?oc=5
- https://news.google.com/rss/articles/CBMiyAFBVV95cUxQcEtXQVRPY3lkd1l4MmphSkRCbUZ2enVMY3pkT29ZYUJBZ3BLNGhGRlREeGw4NEMyaHlHUTF0c0s3QkpGajZqUDVzUW50S3lZNzQxdE54ZDVLaFA5SVg3VWtod1hpUEpMVVQ2MTVudEN2VnNobnctRGdUSUlKa1NxT2VXalJfVFlOLVFsTUZnUVZGdW43RldYd3ZnTzFqWnlldEVzaGlaS0s2cUtwNEFabEpqQUtDZWd3VzA5NEVNejRyX2dDMzZnNg?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxNVEI4dG9mTGg0R3VDQ19XdmR4MGlfNmFhMC1OWUpzSDMtbnFETjhJM1F6Ykc1eFB5em1rWUJPM25FTnd2MGV3ZzRFS3FrbnBOeTJmRG00QlJGZHZCTjB4VUpta0VKdHVRakFTaldEZ0UwbzdfMHRJeHI2QzNOdk10ZHozVE56UGJIYldhaDhBeGZGVFRodzQzRHpNWEI3VHdPMVNOcExTdkhVT0hBeG15Z3pjNDdiSmN3?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOS1A0cjF2cDlLaXkxWE41eHU3M0JJaDBTNUkyam1jVUNEX19XWm5RdEs4cUZuT05LeUQ0dEl2TnpMWll2WkI1SnE0SmYzSkUwcTZXODRsa2l5Vi1HcTJRRVhLN1VmWkFFYlRTbW1TS3k5YS1VOGdUemV1NDhWREJ6RlRoWndtNWR0eEd1Q3NwQQ?oc=5
- https://news.google.com/rss/articles/CBMivAFBVV95cUxNcXFnQVhRb0p1bGRRYnFwcDRENVR2bC1UQTE5WEx4QkhqeGNwU1c3QUlVZDRvWGw0eVlHeDd1cXhOMHplcjhTeS1ucUFqejRxdWVyNzRVS3ZpTE1vYTc4ZDFYc0piVVdPaWdsN3BxLWpnSTNKYm80WVo1WFN4OE13VmtoZGl2X0pVajhFeW9rczRMSmczYV9wbHFnVDFienRVN1VzMzBSRkd4YVIteHJjLWN3VTNKRUxNNU1VOQ?oc=5
- https://news.google.com/rss/articles/CBMijwFBVV95cUxOWHpWc0pjNVZ2VGFKUkxVc1RnSlpMT1RRaFhDdGlHcVpSRlBfY2luUkRVcjFuQnV3YnpXRFJqaWNVNlVjaUxuQjMycGIwREFKQ3ZVWUduUEtRMmlocDJsaGJVWnJtN19abExUb1VsdkVBNGxuWWt6WjVrZWVyanhYZ21CT3N4dlEwYUU4SU9sNA?oc=5
- https://news.google.com/rss/articles/CBMikAFBVV95cUxNU2Q1WG1aT2JTdFRPdE82N1p2LXRQUXVCYjVoQ19EUXpVVFZtcjlMN3F6MjVndnZQRzBnRVBFZjRvZnVmdlFaYjhfOTNGLVJkRjhRSkJmNFRVVUlUWXk1djAtb2poSl9zcEd6NVBTeGxCNkhwMGJwZ0JnQUZQS0dMLVZReVduSko4NWowdmFJcS0?oc=5
- https://news.google.com/rss/articles/CBMiuAFBVV95cUxQYkhBNHhHeVA1Z1ZVVVdDRFZhY0loY2gwRHhwV1RTYlhlV1lzYWQ3VEF0Q0pEU2hBeklEWG9QblpZX2lKS1U0bEg3aUJMeDRfcUx2bmY1X2ptcHVWUU9rSTFWcFJ5dHFqYl85TlRfQVdCM2lPTFdiMjhJSWtmQk9MMDZrVHdYUlFjQW1ZUWYxdUloU2VVSG5XM2IwY3loYTd6RUlGaGl3MEk1V0swT281dUN0V2pWT0Nh?oc=5
- https://news.google.com/rss/articles/CBMimwFBVV95cUxPbzZ5UXdkeGY4amgxZDNZakcxY0pOOW1PX2N3ZFZMekdJdUxGY0NkdUVMdlJUZWM2aUszTTBMZzJWZEdkS3B1eldhd21yanNCeUx6eVB5WklMaTBzS2ZJTmxsb2lKTTkxNTZxVnFhQ1lRR0tQX2RxdWIwNmNZSERlS3lRVDU4aGN4bUtlTmtoOEpteExQaGVEUlcwMA?oc=5
- https://news.google.com/rss/articles/CBMi3wFBVV95cUxNQzh6UlN1ZkNiT1hESHZZTkRJU1FrMlpWSUt3UmgtQXlaYWR5b19KaVlKR1JVWE1DNEtVcGdHdmpMeXp3VEhDS0RIdGJhU1FQNExvU2xCWkRESW0yUEQ1QlFnSEFXc0FCdkJITkN2WlRMclB0Qk5wejYxNGpMOFk2Vk5oUWRWeFFFaEdBc08yRFlyOFVhaS1KVV9teHZELVZBMHFvd0FlSjd3Mi14d244ZklKeHpNV1RaLW4yLWNfU1ZlMDhIRUs2R1BXQWh5X1NCZkpyS25GVkMwLWVhU3NB?oc=5
- https://news.google.com/rss/articles/CBMimAFBVV95cUxNc045T21qbWc5YWJMZ3V5QUpWQ1EybWpSaFlkdFR5TkZWY1pGNzROYUNraVNzckl6eWFCb012eWxqck5qMVVCVjNmemo4bWVZd3Bqc1lNcklOT3E3X1ZxZUdRU0hxQl9YOEV1Ym52cGdsX1JDaVJtbDM2c2JZRG14US1oSGt1cjJWdzdkZXBVc2V4Y0ZHWVRIVg?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNdE9Na1NvOGptLUppaU1JOEVMM0VQMVkxMklhVWx4WWtxVldhM25SZWFVNUJpLTZMejhWVHJDNTN0VkwwV2p4MlFoLTBIYTVBWV80aEtTOE5IUDN2MUN2WXdvNWFFRFp1VjRLbnVZRHZPMWFicWQ3UjlnU1h0UldiMDFtcVg2RFFBUkdEM0ZsUHRWZw?oc=5
- https://news.google.com/rss/articles/CBMikgFBVV95cUxNRmRLLU5kZTU2RlV3ek92cUVaeG16TGF3YmJnRnNOWnFFXzRWcklkTHMweHBiNkp1WU85MlZIWkRVb1pYZlVMd3JSb0xQVGlPNlM3dXgxN1NmZE1ONnlwQ212OUI4S285Q3JGMXZZbjdYMzB1SXdYSXBYbGJfa3R3ZTRjeWpweGxhczE1aGl5d1ZaUQ?oc=5
- https://news.google.com/rss/articles/CBMingFBVV95cUxPVG9SMTJQVjhRRHpEYWRQZTNNTi0wUjhKOTM3U0lVUnRsd1MxRUN1X1pyalU1MWtLLW9NZGFKQ3NGYTBYWk9wMXJYalQ0OWN0b24xV1VRVG5vRUlYVFpkOGhNaDJCbFdGVU96M3EtSHpGRU03Zzg4LXRUUmIzQWVoaTJEUVZDRlJiTmtZWGdVOGVwdDEtamQtTzhfN2Zldw?oc=5
- https://news.google.com/rss/articles/CBMinAFBVV95cUxOQkYxNlV0aFM1Z3V3NFdDUXpQUUViNG1mdHptQ1hJT0sxRks4VTYzZllnNUt6b1I1V3QyWWcxVWlNQVpRNWFSbTU4VENXMGxnTFdDRGVhRlQtRTVBWDczQjRaNUNKZ2VjY2E1R05DcG5heWJyMDA3M254VTUzeEdYemtJZWpRTmJraU5LdGV5MzhiaFdhTVVPdFBQQVE?oc=5

## Research notes and limitations

- Daily multi-source research; AI items require human spot checks; RSS coverage is not guaranteed.
- News classifications use source headlines, with rule-based extraction and the configured AI provider when its daily budget is available.
- Missing market data or fundamentals are marked N/A; no numbers are fabricated. This report is not investment advice.
