# Crypto portfolio tracker

A single static HTML page that reads balances for a list of wallet addresses, prices them, and shows totals in EUR or USD. No build step, no backend, no dependencies, no API keys. Intended to be hosted on GitHub Pages.

The page is `index.html`. Markup, styles and script are all in that one file.

## Status

Checked against the live APIs on 2026-12-18, with public addresses, from Chrome on `http://127.0.0.1` (a cross-origin page, like `github.io`):

- All APIs in the table below answer with `access-control-allow-origin: *` and the format the code expects. A full load in the page finished with no errors.
- Two Blockscout hosts had moved and were fixed: Gnosis is now `gnosisscan.io` (run by Blockscout, same API) and Optimism is `explorer.optimism.io`. The old names answer with a redirect that has no CORS header, so a browser refuses them.
- `arbitrum.blockscout.com`, `base.blockscout.com`, `polygon.blockscout.com` and `gnosisscan.io` show a Cloudflare check to curl (HTTP 403) but work in a browser. Test these from a browser, not from a script.
- `eth.blockscout.com` returned HTTP 500 on about one call in three that day. `getJSON` retries 429 and 5xx up to four times.
- Monad and the Bitcoin checkbox were tested the same way (a public Monad holder, Bitcoin on and off, settings saved by the old version).
- Not checked: loading from `file://`, and very large wallets (the `token-balances` call for an address with thousands of tokens on Ethereum timed out after 90 s).

## Data sources

| Purpose | API | Notes |
|---|---|---|
| EVM native balance | `https://{host}/api/v2/addresses/{addr}` (Blockscout) | `coin_balance` in wei. 404 is treated as zero (seen in practice: an unused address returns 200 with `coin_balance` "0"). |
| EVM token balances | `https://{host}/api/v2/addresses/{addr}/token-balances` (Blockscout) | Returns an array of `{ token: { address_hash, decimals, symbol, name, type, reputation, ... }, value }`. One call returns every token, including NFTs and spam. |
| EVM balance check | `https://{name}-rpc.publicnode.com` (JSON-RPC POST), the `check` field of a chain | After pricing, one batch per wallet and chain: `eth_getBalance` and `balanceOf` for every holding that has a price. Checked 2026-12-20: all six nodes answer a batch of 100 calls with `access-control-allow-origin: *`. The Polygon node is slow (4 to 11 s per request). |
| Monad balances | `https://rpc.monad.xyz` (JSON-RPC POST) | One `eth_getBalance` plus one `eth_call` `balanceOf` per listed token, sent in batches. The node refuses more than 100 calls per request (`RPC_BATCH`). |
| Monad token lists | `https://raw.githubusercontent.com/monad-crypto/token-list/main/tokenlist-mainnet.json`, `https://tokens.coingecko.com/monad/all.json` | Uniswap token-list format (`tokens[]` with `address`, `symbol`, `name`, `decimals`). About 280 tokens together. One list may fail; both failing is an error. |
| Bitcoin balance | `https://mempool.space/api/address/{addr}`, fallback `https://blockstream.info/api/address/{addr}` | Balance = funded minus spent, summed over `chain_stats` and `mempool_stats`, in sats. |
| Fuel balances | `https://mainnet.fuel.network/v1/graphql` (GraphQL POST) | `balances(filter: { owner }, first: 1000) { nodes { assetId amount } }`. An address is `0x` plus 64 hex digits. |
| Fuel asset list | `https://verified-assets.fuel.network/assets.json` | Symbol, name and decimals per asset id (entries with `type: fuel`, `chain: mainnet`). ETH on Fuel has 9 decimals. Prices use the DefiLlama key `fuel:{assetId}`. |
| Avail balance | `https://mainnet-rpc.avail.so/rpc` (JSON-RPC POST) | `state_getStorage` of `System.Account`. The record is 80 bytes: four `u32` counters, then `free`, `reserved`, `frozen`, `flags` as little-endian `u128`. Balance = free + reserved, 18 decimals. Price key `coingecko:avail`. `avail-rpc.publicnode.com` gives the same answers and could be a fallback. |
| Babylon balance | `https://babylon-rest.publicnode.com/cosmos/bank/v1beta1/balances/{addr}` | `balances[]` of `{ denom, amount }`; only `ubbn` is read (BABY, 6 decimals). Price key `coingecko:babylon`. An address with a wrong checksum gives HTTP 400. `babylon-api.polkachu.com` answers the same call and could be a fallback. |
| Prices (USD) | `https://coins.llama.fi/prices/current/{keys}` (DefiLlama) | Keys are `{chain}:{contract}` or `coingecko:{id}`, comma-separated, batched 80 per request. |
| EUR rate | `https://api.frankfurter.dev/v1/latest?base=EUR&symbols=USD` | ECB reference rate. Fallback: EURC market price from DefiLlama (`coingecko:euro-coin`). |

Chains are defined in the `CHAINS` array at the top of the script: Ethereum, Gnosis, Arbitrum, Optimism, Base, Polygon, Monad. Each entry has the Blockscout host (or, for Monad, `rpc` and `tokenLists`), the DefiLlama chain name (Gnosis is `xdai`) and the CoinGecko id of the native coin. Bitcoin, Fuel, Avail and Babylon are separate objects with a `kind` (`btc`, `fuel`, `avail`, `babylon`) and their own loader in `LOADERS`; `addrKind()` tells the kind of an address, and a wallet is read only on chains of its kind. Each has a checkbox (`btc`, `fuel`, `avail`, `bbn` in `cfg.chains`). All are on by default. The current host of each chain is listed at `https://chains.blockscout.com/api/chains/{chainId}`.

## Decisions and their reasons

- **Blockscout instead of Etherscan.** Etherscan's endpoint that lists an address's token holdings (`addresstokenbalance`) is paid, and its free tier does not cover Gnosis, Optimism or Base. Blockscout needs no key and returns all balances in one call. Do not add an Etherscan dependency without a reason that outweighs this.
- **Monad through an RPC node and token lists.** Blockscout has no Monad explorer (checked 2026-12-18: chain 143 is not in their registry). Routescan does not support the chain, and MonadVision and SocialScan block cross-origin calls. An RPC node cannot list the tokens of an address, so the page asks for the balance of each token on two public lists. A token that is on neither list is not found. Move Monad to a `host` entry if a keyless explorer API with CORS appears.
- **Blockscout balances are confirmed on chain.** Blockscout reads a token balance again only after a `Transfer` event, so it can show an old number when a contract changes balances without one. Seen on 2026-12-20: it reported 4.08 SAI for an address whose `balanceOf` is 0. `confirmOnChain()` reads every priced balance again from the chain's `check` node and uses that amount; a holding that is zero on chain is dropped. Tokens without a price are not checked, since they do not count. If the node fails, the explorer's numbers stay and a line under the header says so. Other keyless nodes were tested and rejected because they limit a batch to 3 to 25 calls (drpc, Cloudflare, the official Optimism, Base and Arbitrum nodes) or ask for a key.
- **Base has a fallback without the explorer.** On 2026-12-25 `base.blockscout.com` answered HTTP 503 to every call. The 503 page has no CORS header, so the browser reports only "Failed to fetch". A chain with both `host` and `tokenLists` (only Base now) is then read from its `check` node by `loadWalletRpc()`, and `data.notes` puts a line under the header. Only tokens on the CoinGecko list are found (2748 that day). `multicallBalances()` reads 1000 tokens per call through Multicall3, because the publicnode.com limit counts each call of a batch and refused after about 1400. To give another chain the fallback, add its `tokenLists` (`https://tokens.coingecko.com/{platform}/all.json`) and test the batch size on its node.
- **Progress.** `loadAll(step)` reports each stage ("Reading balances, 5 of 22", "Reading prices", "Confirming balances on chain, 2 of 8") with a part from 0 to 1: balances take 0 to 0.6, prices 0.6 to 0.75, the check the rest. `refresh()` shows the text in `#status` and the part in the `#bar` progress bar. The bar keeps its place when idle so the page does not jump.
- **Avail needs BLAKE2b, written out in the page.** The storage key of an account and the checksum of an SS58 address both use BLAKE2b, which browsers do not offer, and a library would be a dependency. `blake2b()` follows RFC 7693 and was compared with Python's `hashlib` on four inputs. `ss58Key()` accepts any SS58 address with a one-byte prefix (Avail uses 42, addresses start with `5`), since the same key works on Avail.
- **Fuel shows only verified assets.** The node returns every asset id of an address, but decimals and symbols come from Fuel's verified list, so other assets are left out. The old `fuel1…` address form is not accepted.
- **No API keys in the page.** The page is public on GitHub Pages, so anything in it is public.
- **Addresses are not in the repo.** Addresses, labels, wallet on/off (`off: true` on an address entry), chain selection, currency, threshold, hidden rows and the table grouping (`group`) live in `localStorage` under the key `cryptoPortfolio.v1` (config field `v: 5`; v3 added `mon` and `btc` to `chains`, v4 added `fuel` and `avail`, v5 added `bbn`, and older settings get the new ones switched on). Keep the key, and migrate old saved settings if the shape changes.
- **Loads only on demand.** Opening or reloading the page makes no network call. It shows the last result, saved in `localStorage` under `cryptoPortfolio.data.v1`, with the date and time it was loaded. Only "Refresh" and "Save and load" read balances and prices. Chains are saved by id; a saved holding whose chain no longer exists is dropped. If the result does not fit in `localStorage`, it is not saved.
- **Wallets and chains that are off are filtered when drawing, not deleted.** `loadAll()` reads only the pairs from `wantedPairs()` (wallet on, chain ticked) and records them in `data.loaded`. `render()` leaves out saved holdings whose wallet or chain is off, so switching something off needs no network call. "Save" calls `refresh()` only when `needsLoad()` says a wanted pair is not in `data.loaded`.
- **Group by token** (on by default) joins holdings with the same symbol whose price is within 2% of the group's largest holding. The price test keeps a token that copies a known symbol out of the group. Different symbols are never joined (ETH and WETH stay apart). The threshold applies to the group's total.
- **Only DefiLlama-priced tokens count toward totals.** Tokens with no price, or with DefiLlama `confidence` below 0.5, go into a collapsed "without a price" list. This is the main spam filter, together with dropping tokens whose Blockscout `reputation` is not `ok` and anything that is not `ERC-20`.
- **Row selection.** Each holdings row has a tick box, and `#selBar` under the table shows the sum of the ticked rows and their share of the total. The bar is `position: sticky` at the bottom, so it stays in view in a long table. `selected` holds `hkey()` keys in memory only; it is not saved. The box of a grouped row ticks all places of the token and shows a dash when only some are ticked. Only ticked holdings that have a row now are summed (rows below the threshold, hidden rows and rows outside a chart filter are not), but they stay ticked.
- **Per-row hide.** The × on a row excludes that holding from totals, for airdropped tokens that carry a price but cannot be sold. Stored as `chainId:wallet:contract` keys in `cfg.hidden`.
- **Token names and symbols are untrusted.** They come from arbitrary contracts. Rendering uses `textContent` and DOM construction only. Never put API strings into `innerHTML`.
- **Amounts** are converted from integer strings by string slicing (`units()`), not by dividing a `Number`, to avoid precision loss on the integer part.

## Look and charts

- **Fonts are a system stack, not a web font.** Headings and the large numbers use Charter (`Charter` on Apple systems, `Bitstream Charter` on Linux, then Sitka, Cambria, Georgia). Body text uses `system-ui`. A web font would be a second file or a call to a font host, and both break a rule above.
- **Colours** are CSS variables at the top of the style block: a green ledger-paper set for light and a dark set under `prefers-color-scheme: dark`.
- **Favicon** is an SVG in a `data:` URL in the `<head>`, so the page stays one file: the donut chart with one slice moved out, in `--accent` and `--s2`. The colours are copied there by hand; change them together.
- **Charts.** "By chain", "By wallet" and "By token" are donut charts drawn as SVG by `drawChart()`. A click on a slice or on a legend row filters the holdings table (`filter.chain`, `filter.wallet`, `filter.token`); a second click removes the filter. The token chart and the grouped table use the same grouping (`tokenOf` in `render()`). The legend shows every value as text, so nothing is readable by colour alone.
- **Chart colours** are `--s1` to `--s8`. The order was checked for colour-blind safety on both card colours; do not reorder them or add a ninth. A colour does not follow the rank: the groups shown are placed in a fixed order (chains as in `ALL_CHAINS`, wallets as in the address list, tokens by the alphabet). With more than eight chains, wallets or tokens that hold value, the smallest ones become one grey slice. There are eleven chains since Fuel, Avail and Babylon were added, so the chain chart follows this rule too.

## Known gaps

- DeFi positions (staking, lending, LP, vaults) appear only if the receipt token has a DefiLlama price. Debts are never subtracted.
- Bitcoin takes single addresses, not an xpub.
- No NFTs, no exchange balances. The only non-EVM chains are Bitcoin, Fuel, Avail and Babylon.
- On Babylon, only BABY that is not staked is read (the owner's choice, 2026-12-20). Staked BABY, rewards and IBC tokens are left out. A `bbn1…` address is checked by its form only, not by its checksum.
- On Avail, only the AVAIL coin of the account is read. Coins staked directly stay in the account and are counted; coins put into a nomination pool are held by the pool's account and are not.
- On Fuel, assets outside the verified list are not shown.
- On Monad, only MON and tokens on the two token lists are found.
- No history, cost basis, or profit and loss. Current values only.
- Wallets with more than 800 tokens on one chain have the list cut at 800 before pricing (`MAX_TOKENS_PER_WALLET_CHAIN`).

## Working on it

- Keep it a single file with plain, unminified JavaScript and no framework.
- To check behavior without a browser, load the file in jsdom with `runScripts: 'dangerously'` and a stubbed `window.fetch`. Use an `http://` URL for the document, since jsdom refuses `localStorage` on `file://`.
- The owner is in Germany; EUR is the default display currency.
- "Other minor things" beyond Bitcoin may be added later. Nothing specific is planned yet.
