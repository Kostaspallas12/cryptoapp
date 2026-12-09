# CryptoIntel

**Live crypto market analysis**: real-time prices, technical analysis with buy/sell ratings, a portfolio tracker and price alerts, in Greek and English.

**Live:** [cryptointel1.firebaseapp.com](https://cryptointel1.firebaseapp.com/)

![CryptoIntel market overview](docs/screenshot.png)

---

## What it does

- **Live prices** for the top coins over the Binance WebSocket stream. The connection reconnects on its own, with growing waits between attempts.
- **Coin pages with candlestick charts** and technical indicators calculated in the app: SMA, EMA, RSI, MACD, Bollinger Bands, Stochastic, CCI and ATR.
- **Buy/sell rating** built from the indicators, with trend, volatility-based risk level and support/resistance levels, each with a plain-language explanation.
- **Portfolio** with transactions, holdings, profit/loss, value history and CSV export.
- **Watchlist** and a **journal** where you note your view on a coin and later see whether it played out.
- **Price alerts** with browser notifications.
- **News** from eight crypto outlets, tagged with the coins each article mentions.
- **Learn** section that explains the indicators in plain words.
- **Google sign-in** so the watchlist, portfolio, alerts and journal sync across devices.

## Tech

- **React 18** and **TypeScript**, built with **Vite**
- **Zustand** for app state, **TanStack Query** for data fetching and caching
- **lightweight-charts** for candlestick charts
- **Firebase**: Authentication (Google) and Firestore, deployed on Firebase Hosting
- Data: **Binance** (live prices, candles), **CoinGecko** (market data), **alternative.me** (Fear & Greed index)

## How the data stays fast and within API limits

CoinGecko limits how often one client can call it. Instead of every visitor calling it directly, a **GitHub Actions** job fetches a snapshot of the top 250 coins every 10 minutes and publishes it as a JSON file that the site reads. A second job collects the news feeds every 30 minutes the same way. Both scripts are in [`scripts/`](scripts) and the jobs in [`.github/workflows/`](.github/workflows).

## Security

- **Firestore rules**: each signed-in user can read and write only their own document. Writes are checked for shape and size.
- **Content-Security-Policy** and other security headers, set in [`firebase.json`](firebase.json).

## Structure

```
src/api/         Binance, CoinGecko, Fear & Greed and news clients
src/components/  charts, tables, alerts engine, forms, layout
src/pages/       market, coin, watchlist, portfolio, alerts, news, journal, learn
src/lib/         indicators, rating, portfolio math, CSV export, Firebase
src/store/       app state (live prices, user data, settings)
src/i18n/        Greek and English text
scripts/         market and news snapshot scripts for GitHub Actions
```

## Run locally

```bash
npm install
npm run dev
```

No API keys are needed in the browser. The GitHub Actions market job can use an optional `COINGECKO_API_KEY` repository secret for higher limits.
