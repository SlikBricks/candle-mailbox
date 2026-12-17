The best free, no-login intraday US price data source found is Syncster Historical Market Data on Hugging Face, which has 1-minute Parquet files for all 29 requested tickers from Jan 4, 2016 to Oct 23, 2026 (385 MB total), split-adjusted.
No free, no-login source was found that is also updated daily; Massive (formerly Polygon) Stocks Basic is the cleanest free-key API option to top up recent dates.
No CSV files were uploaded to `bot3/data/` because none of the top datasets carry a license that clearly permits public redistribution on GitHub; direct source links are provided below instead.

# Free Intraday US Price Data Research (Verified 2026-12-17)

**Target tickers checked**
- **Must-have (14 ETFs):** `XLE`, `XLK`, `XLF`, `XLV`, `XLU`, `XLP`, `XLI`, `XLB`, `XLY`, `SPY`, `QQQ`, `IWM`, `EFA`, `EEM`
- **Nice-to-have (15 ADRs/stocks):** `TSM`, `ASML`, `SAP`, `NVO`, `BABA`, `TM`, `SHEL`, `AZN`, `HSBC`, `RY`, `SHOP`, `SONY`, `BHP`, `RIO`, `MELI`
- **Key windows:** 9:30–10:00 AM and 3:30–4:00 PM New York time (ET).

---

## 1. Initial Leads Checked

### 1a. Syncster on Hugging Face
- **Gated lead:** [syncster-data/us-market-1m-data](https://huggingface.co/datasets/syncster-data/us-market-1m-data) — gated behind login and personal-details form; direct file downloads return HTTP 401 without login. Contents: **not verified**.
- **Ungated companion (verified by downloading and inspecting all 29 Parquet files):** [syncster-data/historical-market-data](https://huggingface.co/datasets/syncster-data/historical-market-data) (direct file pattern: `https://huggingface.co/datasets/syncster-data/historical-market-data/resolve/main/data/stocks/1m/<FIRST_LETTER>/<TICKER>.parquet`)
  - **Must-have tickers:** All 14 of 14.
  - **Nice-to-have tickers:** All 15 of 15.
  - **First and last date:** Jan 4, 2016 to Oct 23, 2026 for 27 tickers; `BHP` runs Oct 4, 2021 to Oct 2, 2026; `SHEL` starts Feb 1, 2022 (no `RDS` file for earlier history). Not updated daily (last commit Oct 30, 2026 per [dataset commits](https://huggingface.co/datasets/syncster-data/historical-market-data/commits/main)).
  - **Bar size & windows:** 1-minute OHLCV (`ts`, `symbol`, `open`, `high`, `low`, `close`, `volume`), UTC timestamps, extended hours included. ETFs average 29–30 of 30 minutes per day in both 9:30–10:00 AM and 3:30–4:00 PM ET; thinner ADRs have gaps (`TM` ~21 bars open / ~26 close; `MELI` ~25.5 open / ~27 close).
  - **Adjustments:** Split-adjusted (verified across `SHOP` 10-for-1 split in Jun 2022 and `XLE` 2-for-1 split in Dec 2025). Dividend adjustment: **not verified**.
  - **Exchange coverage:** **not verified** (not stated on the [dataset card](https://huggingface.co/datasets/syncster-data/historical-market-data); `SPY` and `TSM` prices/volumes match Finnhub-sourced `mito0o852/OHLCV-1m` minute-for-minute, suggesting consolidated tape, but unconfirmed).
  - **File size:** 385 MB for all 29 tickers (39.3 GB full stocks/ETFs archive).
  - **Login / key / cost:** No login, no key, free.
  - **Personal use & redistribution:** Card lists license as "other" and states "For research and education only." Public redistribution on GitHub is **not verified**, so raw CSVs are not uploaded here.

### 1b. HF Data Library
- **Direct link:** [hfdatalibrary.com/pages/download](https://hfdatalibrary.com/pages/download) (the [elkassabgi/hfdatalibrary](https://huggingface.co/datasets/elkassabgi/hfdatalibrary) Hugging Face repo contains documentation only, no data files).
- **Must-have tickers:** All 14 of 14 (per site's public ticker list and public symbols API at [hfdatalibrary.com](https://hfdatalibrary.com/pages/download)).
- **Nice-to-have tickers:** 8 of 15 (`TSM`, `ASML`, `BABA`, `TM`, `AZN`, `SHOP`, `RIO`, `MELI`). Missing: `SAP`, `NVO`, `SHEL`, `HSBC`, `RY`, `SONY`, `BHP`.
- **First and last date:** Mar 7, 2022 to present per the site, which states daily updates. Public metadata for these tickers showed last modification on Dec 4, 2026; updates after Dec 4, 2026 are **not verified**.
- **Bar size & windows:** 1-minute and 5-minute OHLCV (plus `source`), regular hours 09:30–16:00 ET, covering both key windows.
- **Adjustments:** Splits only, not dividends (per [hfdatalibrary.com](https://hfdatalibrary.com/pages/download)).
- **Exchange coverage:** IEX only (~2–3% of US market volume; minutes with no IEX trade have no bar).
- **File size:** 159 MB for the 22 covered tickers (1-minute files, per public symbols API).
- **Login / key / cost:** Free account required (unauthenticated download returns HTTP 401). Free.
- **Personal use & redistribution:** License listed as CC BY 4.0, but Terms of Use (Oct 10, 2026) state "for academic research only. Not for trading."

### 1c. piekstra/market-data on GitHub (Does Not Fit)
- **Direct link:** [github.com/piekstra/market-data](https://github.com/piekstra/market-data)
- **Tickers:** 0 of 29 requested tickers (contains 18 leveraged ETFs such as `TQQQ`, `SOXL`, `FAS`).
- **First and last date:** Mostly Jul 27, 2020 to Feb 13, 2026; not updated daily.
- **Bar size:** 5-minute OHLCV, UTC timestamps (confirmed by inspecting `TQQQ`).
- **Adjustments:** **not verified**.
- **Exchange coverage:** Sourced mainly from Alpaca; IEX vs. consolidated tape: **not verified**.
- **File size / login / cost / license:** ~25 MB, no login, free, AGPL-3.0 (per [repo](https://github.com/piekstra/market-data)).

---

## 2. Additional Sources Checked

### 2a. mito0o852/OHLCV-1m on Hugging Face
- **Direct link:** [huggingface.co/datasets/mito0o852/OHLCV-1m](https://huggingface.co/datasets/mito0o852/OHLCV-1m) (identical files mirrored at [Ashutosh53/OHLCV-1m](https://huggingface.co/datasets/Ashutosh53/OHLCV-1m); partial mirror ending Jan 2026 at [DissidentAI/OHLCV-1m-PARQUET_1992_2026_MARKET_DATA](https://huggingface.co/datasets/DissidentAI/OHLCV-1m-PARQUET_1992_2026_MARKET_DATA)).
- **Tickers:** All 29 present in the March 2026 file; `SONY` and `SHEL` are missing from 2016 and 2020 files (`SHEL` earlier history appears under `RDS.B`; both present by March 2023).
- **First and last date:** 1992-01 through 2026-03. Not updated daily (last modified May 3, 2026).
- **Bar size & windows:** 1-minute OHLCV + `ticker`, UTC timestamps, extended hours 4:00 AM–8:00 PM ET (`SPY` has all 30 bars in both key windows).
- **Adjustments:** **Not split-adjusted** (`SHOP` in 2016 is 10x Syncster; `XLE` is 2x Syncster). Dividend adjustment: **not verified**.
- **Exchange coverage:** Sourced from Finnhub; consolidated vs. single-exchange coverage: **not verified**.
- **File size:** 87.7 GB total (~39.6 GB from 2016 onward), packaged as one monthly Parquet file across all tickers.
- **Login / key / cost:** No login, no key, free.
- **Personal use & redistribution:** No license stated; personal use and redistribution are **not verified**.

### 2b. Stooq Bulk 5-Minute US Data
- **Direct link:** [stooq.com/db/h/](https://stooq.com/db/h/)
- **Status:** Page lists US 5-minute ASCII data at 752 MB, updated Dec 17, 2026, **and states the database will stop being available from Jan 1, 2027**.
- **Details:** File listings and downloads sit behind an image captcha (not bypassed). Tickers, dates, adjustments, exchange coverage, and license: **not verified**.

### 2c. Free APIs (Require Free API Key)
- **Massive (formerly Polygon) Stocks Basic:** [massive.com](https://massive.com) / Polygon Stocks Basic tier — free API key required, 2 years of minute bars, states "100% Market Coverage", 5 calls/minute, personal license. Split/dividend adjustments on free endpoint: **not verified**.
- **Alpaca Basic:** [alpaca.markets](https://alpaca.markets) — free API key required, history since 2016. Plan table states real-time feed is IEX-only; whether free historical bars include full SIP or IEX-only is **not verified**.
- **Alpha Vantage:** [alphavantage.co](https://www.alphavantage.co) — intraday endpoint marked premium (not free).
- **Tiingo:** [tiingo.com](https://www.tiingo.com) — pages require JavaScript; free intraday coverage **not verified**.

### 2d. Ruled Out (Short Window, Missing Tickers, or Paid)
- [Kaggle borismarjanovic](https://www.kaggle.com/datasets/borismarjanovic/daily-and-intraday-stock-price-data): CC0, no-login 873 MB zip, but 5-minute files cover only ~13 trading days (Nov 17–Dec 6, 2017).
- [FirstRate Data free samples](https://firstratedata.com/free-intraday-data): no signup, all 14 ETFs + `ASML`/`MELI`, 1m/5m split-adjusted ET, but only ~2 weeks (Nov 27–Dec 11, 2026); full history is paid.
- [Marilux](https://marilux.dev/en/data): only any 31-day window free (SIP, split & dividend adjusted); full history is paid.

---

## 3. Top 3 Sources (Best First)

1. **[Syncster Historical Market Data (ungated)](https://huggingface.co/datasets/syncster-data/historical-market-data)** — Best overall: all 29 tickers, ~10 years of 1-minute Parquet bars (Jan 2016–Oct 2026), split-adjusted, compact 385 MB total, free with no login. Trade-offs: stops Oct 23, 2026 (not updated daily) and exchange coverage is not formally stated.
2. **[mito0o852/OHLCV-1m](https://huggingface.co/datasets/mito0o852/OHLCV-1m)** — Runner-up for deep history: free, no login, 1-minute extended-hours Parquet back to 1992 with all 29 tickers in recent months. Trade-offs: huge monthly all-ticker files (~40 GB from 2016+), unadjusted for splits, ends March 2026, and no stated license.
3. **[HF Data Library](https://hfdatalibrary.com/pages/download)** — Covers all 14 must-have ETFs from Mar 2022 in 1m/5m and aims to update daily. Trade-offs: requires a free account, IEX-only, missing 7 of 15 nice-to-have tickers, and terms restrict use to academic research only (not for trading).
