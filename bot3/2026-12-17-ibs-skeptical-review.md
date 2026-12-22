## 3-Line Summary
1. The Internal Bar Strength (`IBS = (close - low) / (high - low)`) next-day bounce still appears in post-2014 data, but the edge has shrunk by more than half and mostly disappears at realistic costs of 4–6 bps per side or when fills cannot be executed at the exact close.
2. The short side (shorting high-IBS days) has largely vanished post-2013, and single-instrument rules on SPY (t = 1.63 in 2013–2026) and MSFT (t = 0.47 vs SPY) are not statistically significant.
3. Strong non-US results come almost entirely from US-listed country ETFs traded while their home markets are closed; home-listed non-US ETFs and stocks show little, no, or reversed effects.

---

# Skeptical Research Review: Internal Bar Strength (IBS) Effect

- Date: 2026-12-17
- Scope: Post-2014 empirical tests, failures and decay, improved rule variants, non-US markets, and microstructure explanations.
- Missing figures are written as `not stated`. Unconfirmed claims, paywalled rules, and social-media anecdotes are marked `not verified`.

---

## 1. Post-2014 Tests: Before and After Costs

### Real Tests (Academic, Independent, Open-Source)

| Source | Kind | Markets & Dates | Rule | Before Costs | After Costs | Verdict |
|---|---|---|---|---|---|---|
| [Fx2Owl](https://fx2owl.com/research/ibs-close-near-low) | Independent (rules fixed pre-test; no paid product found) | SPY, QQQ, IWM; Jan 2000 – Nov 20, 2026 (split 2000–2012 vs 2013–2026) | IBS < 0.2: buy at close, sell next close | SPY +0.155%/trade full period; 2013–2026 gross: not stated | 0.04% round trip: 2013–2026 SPY +0.086%/trade (vs +0.141% before), t = 1.63 (not significant); QQQ +0.200% (vs +0.210%); IWM +0.077% (vs +0.214%); average day +0.037% | Real but shrinking on SPY and IWM; QQQ held up. SPY rule made 3.47%/yr vs 13.75% buy-and-hold (2013–2026); break-even ~0.06%/side on SPY since 2013. |
| [Pandey & Joshi (arXiv 2306.12434)](https://arxiv.org/html/2306.12434) | Academic preprint (NYU Stern) | 15 US-listed country ETFs; Jan 1, 2009 – Dec 31, 2019 (no 2014 split) | Basket: buy lowest-IBS ETF, short highest-IBS ETF, close to close | Sharpe 2.91 (all 15); 3.90 (best ex-post basket) | Short borrow 0.01%/day included; commissions not included. Sharpe drops to ~0 at 0.15–0.30%/day borrow. | Works on paper close-to-close, but best baskets were selected after the fact and open-to-open Sharpe collapses to -0.27 to 0.36. |
| [QuantConnect global IBS backtest](https://www.quantconnect.com/terminal/cache/embedded_backtest_9c3dfc224eda079ca9be55d894e438a6.html) ([forum](https://www.quantconnect.com/forum/discussion/5675/mean-reversion-effect-in-etf-price-series/)) | Open source | 32 tickers (31 unique; EWM listed 3x), mostly international ETFs; start Jan 1, 2018 (end: not stated) | Buy 2 lowest-IBS ETFs, short 2 highest | CAGR -5.055%, worst drop 9.7%, Sharpe -0.789 (2,939 trades) | Fees set to $0 | Failed. Uses daily data with default execution (exact fill timing not verified). |
| [QuantConnect "D1 Dip Day-Types"](https://www.quantconnect.com/terminal/cache/embedded_backtest_68a442a7afd6162e9b7c9cfb0b9c5b24.html) | Open source (MIT) | 12 hand-picked US large caps; Jan 1, 2010 – Dec 31, 2025 | IBS < 0.10 + 12-month momentum filter, buy next open, 2x ATR stop, 6-day hold | not stated | IB fee model ($17,957 fees): CAGR 9.174%, worst drop 8.0%, Sharpe 0.665 (probabilistic Sharpe 3.9%) | Modest; upward-biased by hand-picked universe. |

### Commercial / Selling Something

| Source | What They Sell | Markets & Dates | Rule | Before Costs | After Costs | Verdict |
|---|---|---|---|---|---|---|
| [quantstr.at Pagonidis replication](https://quantstr.at/quant-strategies/mean-reversion/) | No-code backtester & Alpaca investing | 31 of Pagonidis's 33 ETFs (mostly US-listed country funds; GXG & RSX delisted/dropped); Dec 6, 2013 – Nov 17, 2026 | Single-fund: buy close if IBS <= 0.2, short if >= 0.8, 1-day hold. Decile: daily long bottom 3 / short top 3. | Single-fund: 9.2%/yr avg (down from 30.8% pre-2013); low-minus-high gap fell from 0.49 to 0.19 pct pts. Decile: 38.6% CAGR, Sharpe 2.29, worst drop -14.9%. | Single-fund: 5.4%/yr at 2 bps, -0.1% at 5 bps, -8.6% at 10 bps. Decile: 16.4% at 2 bps (drop -22.1%), -10.4% at 5 bps (drop -76.9%); break-even ~3.9 bps. | Faded sharply; remaining edge is roughly equal to trading costs. |
| [StatOasis 200 futures backtests](https://statoasis.com/overfit/research/how-the-ibs-strategy-made-45k-in-2024-even-in-a-down-market) | AlgoChef software, masterclass, newsletter | NQ & ES 2000 – Aug 20, 2026; QQQ from 1999; SPY from 1993 (split in half) | IBS < 0.25, buy next open; sell next open if profitable, else one day later | Second halves: NQ (2013–2026) $318,980; ES $197,288; QQQ (2012–2026) $47,547; SPY (2009–2026) $28,596 | ES full window after costs: $187,218. Claims all 25 settings (0.10–0.30) stayed profitable after costs on ES, QQQ, SPY (not verified); NQ after-cost dollar figure: not stated. | Worked even with next-open entry, but NQ lost $50,460 in 2022 and had 7 losing years out of 26. |
| [CE Market Solutions](https://cemarketsolutions.com/research/strategies/internal-bar-strength-ibs) | Vendor site (product scope not verified) | NQ Oct 8, 2024 – Oct 7, 2026; ES Aug 28, 2024 – Aug 27, 2026 | Long bottom 20% IBS, short top 20%, exit on opposite signal, next-open fills | NQ: 70 trades, PF 1.183, +2,667.5 pts, worst drop 6,428 pts (longs +2,781.5 pts; shorts -114 pts). ES: +464 pts, worst drop 740.25 pts. | not stated (gross only) | Longs made money, shorts lost; only 2 years of data. |
| [Quantitativo robustness study](https://www.quantitativo.com/p/robustness-of-the-211-sharpe-mean) | Paid newsletter / implementation help | QQQ & US stocks; ~1998/99 – 2024 (exact end: not stated) | Lower band + IBS < 0.3 (exact rules in Section 3) | QQQ: avg of 1,875 settings 11.8%/yr vs 10.0% buy-and-hold; trailed buy-and-hold in 7 of last 10 years | Multi-stock version: 1 bp slippage; commissions: not stated | Mixed; lagged QQQ buy-and-hold most of the last decade. |
| [Strateva MSFT study](https://strateva.ai/en/research/buying-microsoft-near-the-daily-low) | Strategy review services | MSFT; Apr 2018 – Dec 2024 | Close in bottom 5% of range + momentum filter, buy next open | not stated | 0.10% commission: $10k to $26,713 vs $22,215 SPY; t = 0.47 vs SPY (not significant); Sharpe 0.84 (95% CI 0.17–1.53) | Statistically indistinguishable from SPY. |

---

## 2. Where IBS Failed or Faded, and Reasons Given

| Failure / Decay | Source | Reason Given |
|---|---|---|
| Post-2013 edge cut by >50%; vanishes at 5 bps/trade; short side gone (50.3% up-day rate after high IBS); low-IBS skew flipped negative (-0.16) | [quantstr.at](https://quantstr.at/quant-strategies/mean-reversion/) | Untested hypotheses (not verified): post-publication crowding, tighter spreads / larger closing auctions, calmer bull-market sample. |
| SPY 2013–2026 not significant (t = 1.63); IWM edge down ~2/3; 200-day trend filter worsened SPY (+0.045%/trade, t = 1.33) | [Fx2Owl](https://fx2owl.com/research/ibs-close-near-low) | Daytime bounce vanished; remaining edge shifted overnight (SPY overnight share rose 31% -> 59% -> 76% in 2018–2026). Market-on-close deadline unmodeled. |
| NQ lost $11,393 (2000–2013), lost $50,460 in 2022, 7 losing years of 26; headline "$45k in 2024, 14/14 wins" could not be reproduced; short mirror lost $11,497 on SPY | [StatOasis](https://statoasis.com/overfit/research/how-the-ibs-strategy-made-45k-in-2024-even-in-a-down-market) | Single-year overfitting; breaks down in falling markets. |
| Global IBS long/short: CAGR -5.1% from 2018 | [QuantConnect global backtest](https://www.quantconnect.com/terminal/cache/embedded_backtest_9c3dfc224eda079ca9be55d894e438a6.html) | not stated |
| Open-to-open entry destroys edge (Sharpe -0.27 to 0.36 vs 2.7–3.7 close-to-close) | [Pandey & Joshi](https://arxiv.org/html/2306.12434) | Signal depends on the closing price, which cannot be traded at that exact close. |
| Short side lost money (NQ -114 pts) | [CE Market Solutions](https://cemarketsolutions.com/research/strategies/internal-bar-strength-ibs) | not stated |
| High-IBS shorts: 0/24 passed; 0/68 European, UK, and Japanese large caps passed (code comments, no table: not verified) | [QuantConnect D1 comments](https://www.quantconnect.com/terminal/cache/embedded_backtest_68a442a7afd6162e9b7c9cfb0b9c5b24.html) | Calls effect "US-equity-native"; also flagged an OHLC data bug that doubled apparent results. |
| Home-listed non-US ETFs show no effect (German DAX ETF reversed); US ETFs lose edge on low-volume days; no short edge in low volatility | [Pagonidis 2013](https://www.naaim.org/wp-content/uploads/2014/04/00V_Alexander_Pagonidis_The-IBS-Effect-Mean-Reversion-in-Equity-ETFs-1.pdf) | US-listed country ETF arbitrage while home markets are closed; commissions severely cut returns and raise drawdowns. |
| Trailed QQQ buy-and-hold 7 of last 10 years; multi-stock version had 63% max drawdown | [Quantitativo](https://www.quantitativo.com/p/robustness-of-the-211-sharpe-mean) | Low market exposure (single ETF) and volatility (multi-stock). |
| QuantConnect replication came in "way below" author results and below benchmark (not verified; numbers not stated) | [QuantConnect forum #17868](https://www.quantconnect.com/forum/discussion/17868/strategy-mean-reversion/) | Unresolved; numbers not stated. |
| IBS alone: "I have not had success"; commenter saw no value in forex (not verified) | [Alvarez Quant Trading](https://alvarezquanttrading.com/blog/internal-bar-strength-for-mean-reversion/) | Captures only a one-day reversal. |
| MSFT rule not significant vs SPY (t = 0.47) | [Strateva](https://strateva.ai/en/research/buying-microsoft-near-the-daily-low) | Filter was not scale-invariant (47 of 1,697 signals flipped when prices were doubled). |
| Poor in gold, commodities, Norway, and Australia (no numbers given: not verified) | [QuantifiedStrategies](https://quantifiedstrategies.substack.com/p/the-ibs-indicator-the-powerful-indicator) | Market "ecology"; no numbers given. |

---

## 3. Improved Versions with Exact Rules

| Variant | Source & Kind | Entry | Exit | Markets | Dates | Costs | Yearly Return (CAGR) | Worst Drop (Max DD) | Other |
|---|---|---|---|---|---|---|---|---|---|
| Stricter trigger | [Fx2Owl](https://fx2owl.com/research/ibs-close-near-low) (real) | IBS < 0.1, buy at close | Next close | SPY | 2000 – Nov 2026 | 4 bps round trip | not stated | not stated | +0.176%/trade, 722 trades |
| Prior-high exit | [Fx2Owl](https://fx2owl.com/research/ibs-close-near-low) (real) | IBS < 0.2, buy at close | First close > prior day's high, max 5 days | SPY | 2000 – Nov 2026 | 4 bps round trip | not stated | not stated | +0.322%/trade (~3 days); only variant stronger after 2013 than before |
| 200-day trend filter (downgrade) | [Fx2Owl](https://fx2owl.com/research/ibs-close-near-low) (real) | IBS < 0.2 and close > 200-day SMA | Next close | SPY | 2000 – Nov 2026 | 4 bps round trip | not stated | not stated | +0.045%/trade, t = 1.33 (failed) |
| Next-open + profit exit | [StatOasis](https://statoasis.com/overfit/research/how-the-ibs-strategy-made-45k-in-2024-even-in-a-down-market) (commercial) | IBS < 0.25 at close -> buy next open | Sell next open if entry day closed > entry price, else sell open 2 bars after entry | NQ, ES, QQQ, SPY | 2000 (QQQ 1999, SPY 1993) – Aug 20, 2026 | None in headline figures | not stated (B&H: NQ 10.20%, SPY 8.88%) | NQ $74,350; ES $31,512; QQQ $10,172; SPY $9,845 | Win rates 64.4 / 66.4 / 62.2 / 59.8%; ~25% exposure |
| Band + IBS (single ETF) | [Quantitativo](https://www.quantitativo.com/p/robustness-of-the-211-sharpe-mean) (commercial) | Lower band = 10-day highest high - 2.5 * 25-day avg(H - L); buy when close < band and IBS < 0.3 | Close > prior day's high, or close < 300-day SMA | QQQ (originally SPY) | ~1999–2024 | not stated | 11.8% avg across 1,875 settings | not stated | Trailed B&H 7 of last 10 years; expected Sharpe 1.95–1.99 |
| Band + IBS (multi-stock) | [Quantitativo](https://www.quantitativo.com/p/robustness-of-the-211-sharpe-mean) (commercial) | Same band + IBS < 0.3, price > $10 and > 200-day SMA, buy next open, rank by volatility, max 3 positions | Close > prior high -> sell next open; or close < 200-day SMA | Historical S&P 500 constituents (survivorship-free) | 1998 – ~2024 | 1 bp slippage; commissions: not stated | 26.4% | 46% (<30% in last decade) | Sharpe 0.98, 149 trades/yr |
| RSI(3) + IBS filter | [Pagonidis 2013](https://www.naaim.org/wp-content/uploads/2014/04/00V_Alexander_Pagonidis_The-IBS-Effect-Mean-Reversion-in-Equity-ETFs-1.pdf) / [quantstr.at](https://quantstr.at/quant-strategies/mean-reversion/) | Buy close if Cutler RSI(3) < 10 and IBS <= 0.5 | Hold while RSI(3) <= 40 and IBS <= 0.5 | 31 ETFs | Dec 6, 2013 – Nov 17, 2026 | none | not stated (36% compounded vs 20% unfiltered over ~13 yrs) | not stated | Ahead in 18/31 ETFs post-2013 |
| Basket long/short | [Pandey & Joshi](https://arxiv.org/html/2306.12434) (real) | Buy lowest-IBS ETF, short highest-IBS ETF at close | Next close | 15 US-listed country ETFs | 2009–2019 | 0.01%/day borrow; no commissions | not stated | not stated | Sharpe 2.91 (all 15); 3.90 (best ex-post basket) |
| Decile long/short | [quantstr.at](https://quantstr.at/quant-strategies/mean-reversion/) (commercial) | Buy bottom 3, short top 3 of 31 ETFs by IBS | Next day | 31 ETFs | Post-2013 | 0 / 2 / 5 / 10 bps | 38.6% / 16.4% / -10.4% / -42.1% | -14.9% / -22.1% / -76.9% / -99.9% | ~3.5x daily turnover |
| D1 IBS | [QuantConnect D1](https://www.quantconnect.com/terminal/cache/embedded_backtest_68a442a7afd6162e9b7c9cfb0b9c5b24.html) (real) | IBS < 0.10 + positive 12m momentum, buy next open, 0.5% risk/trade, max 6 positions | 2x ATR stop or 6-day hold | 12 US large caps | 2010–2025 | IB fees | 9.174% | 8.0% | Sharpe 0.665 |
| Paywalled variants (#1, #3, #7, #8) | [QuantifiedStrategies](https://quantifiedstrategies.substack.com/p/10-internal-bar-strength-ibs-trading) (commercial; exact rules paywalled, not verified) | Paywalled (summaries: QQQ IBS <= 0.10 + trend; SPY range band + IBS; Nasdaq RSI + low IBS + trend; FXI narrow range + low IBS) | Paywalled (QQQ: IBS >= 0.90) | QQQ, SPY, Nasdaq stocks (Norgate), FXI | not stated | 0.03% on Nasdaq (#7); others: not stated | QQQ 12.5%, Nasdaq 11%, SPY 5.5%, FXI 2.6% | Nasdaq 17%, SPY 15%, FXI 4%, QQQ: not stated | 153–1,321 trades |

---

## 4. Non-US Funds and Stocks

| Source | Universe Tested | Result |
|---|---|---|
| [Pagonidis 2013](https://www.naaim.org/wp-content/uploads/2014/04/00V_Alexander_Pagonidis_The-IBS-Effect-Mean-Reversion-in-Equity-ETFs-1.pdf) (real) | Home-listed ETFs in France, Austria, Germany, Spain, Switzerland, Taiwan, UK | No effect or far smaller; German DAX ETF reversed. Calls it "a U.S.-centric phenomenon." Post-2008 international results depended on SPY's IBS. |
| [quantstr.at](https://quantstr.at/quant-strategies/mean-reversion/) (commercial) | US-listed country ETFs, 2013–2026, gross L/S | EWU 1.7%/yr, EWG 3.0%, EFA 4.0%, EWC -4.5%, ECH -4.0%, EWJ 7.5%, EEM 12.3%, FXI 19.3%, EWZ 18.8%, EPI 19.0%. Weaker ETFs drop to <= 0% at 5 bps. |
| [Pandey & Joshi](https://arxiv.org/html/2306.12434) (real) | 15 US-listed country ETFs, 2009–2019 | Single-fund Sharpe: PIN 2.17, EWJ 1.59, EWU 0.29, IVV 0.20, EWW -0.19, EWC -0.45. |
| [QuantConnect global](https://www.quantconnect.com/terminal/cache/embedded_backtest_9c3dfc224eda079ca9be55d894e438a6.html) (real) | 31 unique mostly international ETFs, from 2018 | CAGR -5.1% |
| [QuantConnect D1 comments](https://www.quantconnect.com/terminal/cache/embedded_backtest_68a442a7afd6162e9b7c9cfb0b9c5b24.html) (real) | 68 European, UK, and Japanese large caps | "ZERO deploys" (code comment, no table: not verified). |
| [Baltussen, van Bekkum & Da (JFE 2019)](https://www3.nd.edu/~zda/Indexing.pdf) (real, broader context) | 20 indexes in 15 countries | Daily index serial correlation flipped negative since the 2000s, linked to indexing and ETF arbitrage. |
| [Portnaya (arXiv 2606.29591)](https://arxiv.org/html/2606.29591v1) (real preprint, broader context) | 21 instruments | Short-horizon mean reversion only in exchange-traded equities and government bonds; credit, commodities, FX, and crypto behave like random walks. |

---

## 5. Why It Would Exist, and What Would Make It Stop

**Best-supported explanations:**
- **Closing-auction price pressure:** [Bogousslavsky & Muravyev](https://web.archive.org/web/20240616095613id_/https:/www.cbs.dk/files/cbs.dk/call_to_action/paper_vincent_bougousslavsky.pdf) show closing prices frequently deviate from quoted midpoints and revert overnight, consistent with [Fx2Owl](https://fx2owl.com/research/ibs-close-near-low) finding SPY's remaining IBS edge moved largely overnight (76% in 2018–2026).
- **Indexing and ETF arbitrage:** [Baltussen et al.](https://www3.nd.edu/~zda/Indexing.pdf) tie negative daily index serial correlation to index products and arbitrage flows.
- **Liquidity provision and limits to arbitrage:** [Pagonidis 2013](https://www.naaim.org/wp-content/uploads/2014/04/00V_Alexander_Pagonidis_The-IBS-Effect-Mean-Reversion-in-Equity-ETFs-1.pdf) points to price impact in the tight closing window, reluctance to catch falling knives, and risk limits (strongest in high volatility, wide-range days, bear markets, Mondays).
- **US-listed country ETFs overreacting to S&P 500 moves** while home markets are closed ([Pagonidis 2013](https://www.naaim.org/wp-content/uploads/2014/04/00V_Alexander_Pagonidis_The-IBS-Effect-Mean-Reversion-in-Equity-ETFs-1.pdf)).
- **Microstructure noise:** [Portnaya](https://arxiv.org/html/2606.29591v1) finds SPY's day-to-day reversal comes from shrinking move magnitude rather than clean directional flipping.

**What would make it stop:**
- Trading costs above ~3.9–6 bps per side ([quantstr.at](https://quantstr.at/quant-strategies/mean-reversion/), [Fx2Owl](https://fx2owl.com/research/ibs-close-near-low)).
- Inability to fill near the close (open-to-open Sharpe near zero in [Pandey & Joshi](https://arxiv.org/html/2306.12434)).
- Post-publication crowding, prolonged low-volatility bull regimes, deeper closing-auction liquidity, or extended/24-hour trading compressing overnight gaps (last item: not verified / inference).

---

## 6. Opinions on X & Forums (All Not Verified)

- [@3ruletrading](https://x.com/3ruletrading/status/2131169887808836039) ([rules](https://x.com/3ruletrading/status/2131086589111742908)): claims SPY bottom-20% IBS to close > prior high earned +0.27%/trade (2016–2020) and +0.44% (2021+, 171 trades, t = 3.7); costs not stated; not verified.
- [@stratevaai](https://x.com/stratevaai/status/2122673987570524366): notes MSFT gain was not statistically significant; links to [Strateva study](https://strateva.ai/en/research/buying-microsoft-near-the-daily-low).
- [@AlgoRoverQuant](https://x.com/AlgoRoverQuant/status/2131305259544809766): notes "buy at close when IBS <= 0.15" assumes an untradable fill; opinion / not verified.
- [@BacktestLadder](https://x.com/BacktestLadder/status/2132757808672284815): questions QQQ IBS weekday edge; states own intraday QQQ fade lost $1,189 after costs; not verified.
- [@quantitativo1](https://x.com/quantitativo1/status/1821282561936781602), [@QuantifiedStrat](https://x.com/QuantifiedStrat/status/2130940582298087428), [@ConcretumR](https://x.com/ConcretumR/status/1834290917425250714): promotional / pointer posts; not verified.
- [r/BarStrength](https://www.reddit.com/r/BarStrength/comments/1lbsg6i/18x_returns_over_buyandhold_the_ibs_strategy): claims "18x returns" / $600k portfolio with no verifiable backtest; not verified.

## Gaps
- Micaletti (2023) ([SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4339128) blocked, [CXO](https://www.cxoadvisory.com/technical-trading/best-short-term-equity-etf-reversal-indicator/) paywalled; [PapersWithBacktest](https://paperswithbacktest.com/strategies/a-comparison-of-short-term-mean-reversion-indicators-for-global-equities) gives overall Sharpe 0.96 only; IBS-specific numbers not verified).
- No GitHub repo found with verifiable post-2014 IBS backtest results ([CazSyd/IBS-Strategy](https://github.com/CazSyd/IBS-Strategy) has no results posted).
