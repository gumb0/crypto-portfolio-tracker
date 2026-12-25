# Crypto portfolio tracker

One HTML page that reads the balances of your wallet addresses, prices them, and shows the total in EUR or USD.

Open it here: https://gumb0.github.io/crypto-portfolio-tracker/

There is no server, no account and no API key. Your addresses, settings and the last loaded balances are saved only in your browser (`localStorage`). They are not in this repository.

## How to use it

1. Open the page and click **Settings**.
2. Add a row for each wallet: a label and an address. To add many at once, paste several lines into an address field, one address per line with an optional label after it.
3. Tick the chains you want and click **Save**.

Untick a wallet to leave it out of the totals without deleting it.

The page reads balances and prices only when you click **Refresh**, or when you save a wallet or chain that has no balances loaded yet. When you open it again, it shows the last result and the date and time it was loaded.

With **Group by token** ticked, a token held in several wallets or chains is one row. Click the row to see each place.

There are three charts: by chain, by wallet and by token. Click a slice of a chart, or a row of its legend, to show only that chain, wallet or token in the table. Click it again to show everything.

Tick rows of the holdings table to see their sum under the table. The box in the table header ticks every row. The selection is not saved.

The × on a row hides that holding and removes it from the total. Use it for airdropped tokens that have a price but cannot be sold.

## What it reads

| Chain | Source |
|---|---|
| Ethereum, Gnosis, Arbitrum, Optimism, Base, Polygon | [Blockscout](https://www.blockscout.com/) explorers. Balances that have a price are then read again from the chain through the public [publicnode.com](https://www.publicnode.com/) nodes, because an explorer can show an old number. If the Base explorer is down, Base is read from the node, with the CoinGecko token list |
| Monad | the public node `rpc.monad.xyz`, with the [Monad](https://github.com/monad-crypto/token-list) and CoinGecko token lists |
| Bitcoin | [mempool.space](https://mempool.space/), or blockstream.info if that fails |
| Fuel | the public node `mainnet.fuel.network`, with Fuel's [verified asset list](https://github.com/FuelLabs/verified-assets) |
| Avail | the public node `mainnet-rpc.avail.so` |
| Babylon | the public node `babylon-rest.publicnode.com` |

Prices come from [DefiLlama](https://defillama.com/). The EUR rate is the ECB reference rate from [frankfurter.dev](https://frankfurter.dev/).

Your browser calls these services directly, so they see your addresses and your IP address.

## Limits

- Only tokens with a DefiLlama price count toward the total. The rest are in a closed list at the bottom of the page. This also keeps most spam tokens out.
- On Monad, only MON and the tokens on the two token lists are found.
- When Base is read without its explorer, only ETH and the tokens on the CoinGecko list are found. The page says when this happens.
- DeFi positions (staking, lending, liquidity pools) show up only if their receipt token has a price. Debts are not subtracted.
- Bitcoin takes single addresses, not an xpub.
- On Fuel, only assets on the verified list are shown. A Fuel address is `0x` followed by 64 hex digits.
- On Avail, only the AVAIL coin is read. Coins in a nomination pool are not counted.
- On Babylon, only BABY that is not staked is read.
- No NFTs, no exchange balances, no price history, no profit and loss.

## Run it locally

```
python3 -m http.server 8817 --bind 127.0.0.1
```

Then open http://127.0.0.1:8817/. Settings are saved per web address of the page, so the local copy and the GitHub Pages copy each keep their own list.

`CLAUDE.md` has the notes on the design and on how each API was checked.

## License

Apache License 2.0. See [LICENSE](LICENSE).
