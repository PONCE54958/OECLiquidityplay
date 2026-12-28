# Third-party notices — OECLiquidity

This site is published from the OECLiquidity platform. The **product's own licence is the MIT License**
(see [`LICENSE`](LICENSE), Copyright (c) 2026 Karl).

## Original project

- **LiquidityMapperFast** — MIT License, Copyright (c) 2026 Karl.
  This platform is a derivative of that project. Its licence text is the same MIT licence as `LICENSE`.

## Runtime dependencies

- **vite** — MIT License, Copyright (c) 2019-present, VoidZero Inc. and Vite contributors.
  (<https://github.com/vitejs/vite>)
- **ws** — MIT License, Copyright (c) 2011 Einar Otto Stangvik, Copyright (c) 2013 Arnout Kazemier and
  contributors, Copyright (c) 2016 Luigi Pinca and contributors. (<https://github.com/websockets/ws>)

Only `vite` and `ws` are listed as dependencies in `package.json`. No GPL, LGPL or AGPL code is distributed
with this site.

## Coin icons

- **spothq/cryptocurrency-icons** — **CC0 1.0 Universal (public domain)**, as stated in the project's
  README and licence file (<https://github.com/spothq/cryptocurrency-icons>). The icon images are requested
  from jsDelivr (`cdn.jsdelivr.net/gh/spothq/cryptocurrency-icons@master/128/color/…`) only for tickers the
  set covers; every other ticker falls back to a locally drawn monogram or to the CoinGecko image below.

## Market data and coin metadata

- **CoinGecko** — market metadata, coin images and daily/weekly changes come from the public CoinGecko API
  and are cached in the site's `coins.json`. **Data from CoinGecko** (<https://www.coingecko.com>), used
  under CoinGecko's API terms (<https://www.coingecko.com/en/api_terms>) and website terms
  (<https://www.coingecko.com/en/terms>). Image URLs served from `coin-images.coingecko.com` /
  `coingecko.com` are hot-linked or mirrored as thumbnails for coin identification only.
- **Exchange public APIs** (Binance, Bybit, OKX, Hyperliquid, Bitget, Coinbase, Deribit, others) — candles,
  order books, trades, open interest and funding shown on the page are read directly from each venue's
  public endpoints, under each venue's own terms of use. Those data feeds are not code distributed with
  the site.

## Fonts

The page uses the operating system's UI and monospace font stacks; no font files are bundled or served.

## Build and development tooling (not part of the published runtime)

TypeScript (Apache-2.0), `@types/node` (MIT) and the project's test tooling. They are not shipped in the
published site.

## Licence summary

| Component | Licence |
| --- | --- |
| OECLiquidity platform (this site) | MIT, Copyright (c) 2026 Karl |
| LiquidityMapperFast (original project) | MIT, Copyright (c) 2026 Karl |
| vite | MIT |
| ws | MIT |
| spothq/cryptocurrency-icons | CC0-1.0 |
| CoinGecko data | CoinGecko API/website terms (data, not code) |
| Exchange public market data | each exchange's terms (data, not code) |
