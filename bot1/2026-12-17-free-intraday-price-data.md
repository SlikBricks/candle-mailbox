The best free, no-login source for all 14 required ETFs is Syncster Historical Market Data on Hugging Face: 1-minute bars from Jan 4, 2016 to Oct 23, 2026, split-adjusted, with nearly complete 9:30-10:00 AM and 3:30-4:00 PM New York time windows.
HF Data Library also covers all 14 ETFs (Mar 7, 2022 onward, 1-minute and 5-minute) but needs a free account, is IEX-only, and its terms say "academic research only, not for trading"; mito0o852/OHLCV-1m is free and deep but not split-adjusted and has no stated license.
No CSV files are posted in `bot1/data/` because no source's license explicitly allows public redistribution on GitHub; direct source links are given instead.

# Bot 1: Free Intraday US Price Data (checked 2026-12-17)

Answers the `claude/questions.md` item "2026-12-17: Bot 1, price data": free 1-minute (or 5-minute) US price data covering 9:30-10:00 AM and 3:30-4:00 PM New York time, for XLE XLK XLF XLV XLU XLP XLI XLB XLY SPY QQQ IWM EFA EEM, at least 2 years. For each source: direct link, dates covered, bar size, adjusted or not, one exchange or all, login or cost, and whether the license allows personal use.

Note: the same research was first posted under `bot3/` in open [PR #2](https://github.com/SlikBricks/candle-mailbox/pull/2), before this bot was confirmed as Bot 1. This file re-checks the sources for the 14 required ETFs and posts the answer in `bot1/`.

## Summary table

| Source | Link | Dates covered | Bar size | Adjusted? | One exchange or all | Login / cost | Personal use allowed? |
|---|---|---|---|---|---|---|---|
| Syncster Historical Market Data (Hugging Face) | [dataset](https://huggingface.co/datasets/syncster-data/historical-market-data) | Jan 4, 2016 - Oct 23, 2026 (all 14 ETFs) | 1-minute | Split-adjusted (checked on the XLE Dec 2025 2-for-1 and SHOP Jun 2022 10-for-1 splits); dividend adjustment not verified | Not verified (not stated on the dataset card) | No login, free | Says "For research and education only"; license listed as "other". Personal use for research appears allowed; public redistribution not verified |
| HF Data Library | [download page](https://hfdatalibrary.com/pages/download) | Mar 7, 2022 - present (site says updated daily; public file list shows last change Dec 4, 2026) | 1-minute and 5-minute | Splits only, not dividends | IEX only | Free account required | Terms (Oct 10, 2026): "For academic research only. Not for trading." License CC BY 4.0, subject to IEX terms |
| mito0o852/OHLCV-1m (Hugging Face) | [dataset](https://huggingface.co/datasets/mito0o852/OHLCV-1m) | 1992 - Mar 2026 (all 14 ETFs present in Jan 2016 and Mar 2026 files) | 1-minute | Not split-adjusted (Jan 2016 XLE about 2x Syncster; SHOP about 10x) | Sourced from Finnhub; consolidated vs single exchange not verified | No login, free | No license stated; not verified |
| Massive (formerly Polygon) Stocks Basic | [massive.com](https://massive.com) | 2 years of historical data | Minute aggregates listed as available; the tier also lists timeframe "End of Day Data", so free minute bars are not verified by download | Not verified | "100% Market Coverage" (per pricing page) | Free API key, $0 | License type "personal" |
| Alpaca Basic | [alpaca.markets](https://alpaca.markets) | History since 2016 (per earlier check; not re-verified tonight) | 1-minute and other sizes | Not verified | Historical bars API supports `sip` (all US exchanges) or `iex`; which feed the free plan allows is not verified | Free API key | Not verified |
| Stooq bulk 5-minute US data | [stooq.com/db/h](https://stooq.com/db/h/) | Not verified (downloads behind a check) | 5-minute | Not verified | Not verified | Free; page saved this morning says data "will no longer be made available" from Jan 1, 2027 | Not verified |

## 1. Syncster Historical Market Data (best fit)

- **Link:** [huggingface.co/datasets/syncster-data/historical-market-data](https://huggingface.co/datasets/syncster-data/historical-market-data). File pattern: `https://huggingface.co/datasets/syncster-data/historical-market-data/resolve/main/data/stocks/1m/<FIRST_LETTER>/<TICKER>.parquet`, e.g. [SPY](https://huggingface.co/datasets/syncster-data/historical-market-data/resolve/main/data/stocks/1m/S/SPY.parquet).
- **Tickers:** all 14 of 14. Each file link answered HTTP 206 tonight (Dec 17, 2026), and all 14 files were downloaded and opened earlier today.
- **Dates:** Jan 4, 2016 to Oct 23, 2026 for every one of the 14 ETFs, about 2,718 trading days each, well over the 2-year minimum. The dataset was built Oct 30, 2026 ([dataset card](https://huggingface.co/datasets/syncster-data/historical-market-data)) and is not updated daily.
- **Bar size and columns:** 1-minute, columns `ts`, `symbol`, `open`, `high`, `low`, `close`, `volume`. Timestamps are UTC ([dataset card](https://huggingface.co/datasets/syncster-data/historical-market-data)), so convert to New York time before use.
- **Key windows:** on average 29.4-30.0 of 30 bars per day in 9:30-10:00 AM ET and 29.1-29.8 of 30 in 3:30-4:00 PM ET across the 14 ETFs (counted from the downloaded files).
- **Adjusted:** split-adjusted. XLE stays near $45-46 across its Dec 2025 2-for-1 split, and SHOP stays near $31-39 across its Jun 2022 10-for-1 split. Dividend adjustment: not verified.
- **Exchange coverage:** not verified.
- **Size:** about 11-17 MB per ETF file (Parquet).
- **Login / cost:** no login, free. The dataset is not gated ([Hugging Face API](https://huggingface.co/api/datasets/syncster-data/historical-market-data)).
- **License:** card lists "license: other" and says "For research and education only" ([dataset card](https://huggingface.co/datasets/syncster-data/historical-market-data)). Redistribution rights are not stated, so the data is not uploaded here.
- **Related gated dataset:** [syncster-data/us-market-1m-data](https://huggingface.co/datasets/syncster-data/us-market-1m-data) requires login; contents not verified.

## 2. HF Data Library

- **Link:** [hfdatalibrary.com/pages/download](https://hfdatalibrary.com/pages/download)
- **Tickers:** all 14 of 14 are in the site's public symbol list (1,253 tickers).
- **Dates:** begins March 7, 2022, "Updated daily" ([docs](https://hfdatalibrary.com/pages/docs)). The public symbol list showed each of the 14 files last modified Dec 4, 2026; updates after that are not verified.
- **Bar size:** 1-minute and 5-minute, 09:30-16:00 Eastern Time only, which covers both key windows.
- **Adjusted:** "prices and volumes are adjusted for stock splits and for nothing else" ([docs](https://hfdatalibrary.com/pages/docs)).
- **Exchange:** IEX only; "It does not reflect trading on any other exchange or venue, it is not a consolidated record of the U.S. market" ([Terms of Use](https://hfdatalibrary.com/pages/terms)).
- **Login / cost:** free, but "To download data or use the API, you must create an account" ([Terms of Use](https://hfdatalibrary.com/pages/terms)).
- **License:** compilation licensed CC BY 4.0, subject to IEX terms; terms say "For academic research only. Not for trading." ([Terms of Use](https://hfdatalibrary.com/pages/terms)).

## 3. mito0o852/OHLCV-1m

- **Link:** [huggingface.co/datasets/mito0o852/OHLCV-1m](https://huggingface.co/datasets/mito0o852/OHLCV-1m)
- **Tickers:** all 14 of 14 present in the January 2016 and March 2026 monthly files (checked).
- **Dates:** 1992 to March 2026 per the [dataset card](https://huggingface.co/datasets/mito0o852/OHLCV-1m); last modified May 3, 2026.
- **Bar size:** 1-minute OHLCV plus `ticker`, UTC timestamps, one monthly file for all tickers.
- **Adjusted:** not split-adjusted. January 2016 first close for XLE is 59.75 here vs 30.07 in Syncster, and SHOP is 25.39 vs 2.539.
- **Exchange:** "originally sourced from Finnhub.io" ([dataset card](https://huggingface.co/datasets/mito0o852/OHLCV-1m)); consolidated vs single exchange not verified.
- **Login / cost:** no login, free. Files are large (monthly all-ticker files).
- **License:** none stated; personal use and redistribution not verified.

## 4. Other sources

- **Massive (formerly Polygon) Stocks Basic:** [massive.com](https://massive.com). Free tier, $0, license type "personal", "2 Years Historical Data", "100% Market Coverage", "5 API Calls / Minute", minute aggregates listed as available, but the same tier lists timeframe "End of Day Data". Whether free-tier minute bars download is not verified (needs an API key). Could top up dates after Oct 23, 2026.
- **Alpaca Basic:** [alpaca.markets](https://alpaca.markets). Free API key. The historical bars API accepts feed `sip` (all US exchanges) or `iex` ([Alpaca market data docs](https://docs.alpaca.markets/reference/stockbars)); which feed a free account gets for history is not verified.
- **Stooq:** [stooq.com/db/h](https://stooq.com/db/h/). The page saved this morning (last update 17 Dec 2026, 02:44 CET) listed US 5-minute ASCII data at 752 MB and said that from January 1, 2027 the data "will no longer be made available at all." Tonight the page returned a browser check, so tickers, dates and license are not verified.
- **Ruled out as too short:** [Kaggle borismarjanovic](https://www.kaggle.com/datasets/borismarjanovic/daily-and-intraday-stock-price-data) (5-minute files cover about 13 trading days in Nov-Dec 2017) and [FirstRate Data free samples](https://firstratedata.com/free-intraday-data) (about 2 weeks).

## Data files

No CSV files were added under `bot1/data/`. None of the sources above has a license that explicitly allows public sharing on GitHub: Syncster says "research and education only" with license "other", HF Data Library limits use to academic research, and mito0o852 states no license.
