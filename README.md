# LongTail Scout

A read-only Solana pool research tool built December 14, 2026 for the Long Tail AI Agents track. It runs on demand, with no wallet, automated trades or paid API. This is the new lightweight version, separate from the earlier autonomous agent.

Download [the source bundle](3-LongTail-Scout-approved-release-bundle.zip), unzip it, then run the setup below. [Watch the demo](https://youtube.com/shorts/j2B99lkCdTE?feature=share).

## Try it

Requires Node.js 22+ and, for the browser view, Python 3. No dependencies or keys are required. Start in the package directory:

```sh
node --test
node brief.mjs --mode balanced --json
node brief.mjs --live --mode cautious
python -m http.server 8766 --bind 127.0.0.1 --directory public
```

Open http://127.0.0.1:8766/ and choose **Fetch current data**. The startup example is synthetic. It has no live source links or market prices. A live fetch is user-initiated and timestamped; a failed refresh keeps only the current in-memory result and labels it as retained. The tool makes no scheduled requests or automatic retries, and it ships no cached vendor data. The `--live` CLI mode prints a source-linked research brief suitable for a human or another tool; `--json` gives structured output. No LLM runs at runtime. The optional browser check uses Chrome and the Python `websocket-client` package, writes screenshots to the local `review/` directory, and reads only public vendor endpoints when testing live mode.

## How CoinGecko API is used

CoinGecko's documented keyless Simple Price endpoint provides the SOL market reference. Its market-wide change provides separate context for the pool-level movement, not an explanation of why a token moved. CoinGecko's keyless GeckoTerminal endpoint supplies the actual pool market-cap, liquidity and volume evidence that drives the filter. Attribution and a pool-level source link appear in the browser and CLI output. See [keyless API](https://docs.coingecko.com/docs/keyless-public-api), [attribution](https://cg-brand.framer.website/resources/attribution-guide) and [API terms](https://www.coingecko.com/en/api_terms).

## How Solana is used

The pool sample comes from the explicitly scoped `solana` network endpoint. Solana pool and base-token addresses allow source evidence links and deduplication; if multiple entries have the same known base token, the app retains the one with the highest reported pool reserve. No wallet or transaction. No chain-wide coverage is implied: the source is a trending-pools sample.

## Reading the brief

The screen applies human-readable market-cap, liquidity and 24-hour volume thresholds. Missing or invalid values stay unknown. FDV is displayed separately and never substituted for market cap. A candidate is a research lead, not investment advice or a trade signal.

## Screenshots

Two screenshots in the source bundle use the bundled synthetic example: `screenshots/01-startup-example.png` and `screenshots/02-missing-market-cap-example.png`.

## Third-party marks

CoinGecko and GeckoTerminal logos are unmodified attribution marks from the CoinGecko brand guidelines and GeckoTerminal official site. They are owned by their respective rights holders and are excluded from any project source-code license. They are not endorsements. See [attribution guide](https://cg-brand.framer.website/resources/attribution-guide). No market-data capture is included in the repository. The MIT notice in the bundle applies to original source code only; logos, screenshots and data are excluded.
