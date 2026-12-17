<div align="center">

<img src="banner.jpg" alt="Neroway" width="100%">

**The route belongs to you.**

Private sends and stock buys from Robinhood Chain, Arbitrum and Base, through two Monero layers your browser makes and keeps.

<p>
  <img src="https://img.shields.io/badge/Robinhood_Chain-4663-ff5f1f?style=flat-square&labelColor=08080a" alt="Robinhood Chain 4663">
  <img src="https://img.shields.io/badge/Arbitrum-42161-ff5f1f?style=flat-square&labelColor=08080a" alt="Arbitrum 42161">
  <img src="https://img.shields.io/badge/Base-8453-ff5f1f?style=flat-square&labelColor=08080a" alt="Base 8453">
  <a href="https://github.com/neroway/contracts"><img src="https://img.shields.io/badge/Sourcify-exact_match-ff5f1f?style=flat-square&labelColor=08080a&logo=ethereum&logoColor=white" alt="Sourcify exact match"></a>
  <a href="https://github.com/neroway/verify"><img src="https://img.shields.io/badge/verify-daily_report-ff5f1f?style=flat-square&labelColor=08080a" alt="Daily verify report"></a>
  <img src="https://img.shields.io/badge/license-MIT-ff5f1f?style=flat-square&labelColor=08080a" alt="MIT">
</p>

</div>

---

A payment on a public chain leaves a line from the wallet that sent it to the wallet that received it. Neroway breaks
that line with Monero. Your browser makes a 24-word seed and keeps it encrypted; every route takes its own key from it.
An exchange swaps your ETH into a Monero wallet derived in the browser, that wallet splits into up to four more, and each
one swaps out to a fresh address on Robinhood Chain, Arbitrum or Base, now or on the schedule you choose. No transaction
on chain runs from your wallet to theirs, and no key ever leaves the page.

## How a route works

<div align="center"><img src="flow.png" alt="Your wallet, W1 in this browser, one to four W2 wallets, fresh addresses" width="100%"></div>

You build the route in the page: the source, the destinations, the split and the timing. The linkability score reads it
for the five methods chain analysts use (timing, reused addresses, unusual amounts, a payout that equals the deposit,
payouts that add up to it) and names the one change that lowers it most. Payouts that wait sit in RouteEscrow, which
runs an order only when the route's own key signed it.

## What the contracts enforce

| Rule | How |
| --- | --- |
| Only your orders run | Every escrow order is EIP-712 signed by the route key, domain `"Neroway"` version 1, bound to the chain and the escrow |
| Each order runs once | Every order has an index that can be used once; unused indices can be cancelled with a signed invalidation |
| Your time window | `notBefore` and `expiry` in each order; nothing runs outside them |
| Stock buys at a fair price | At most 10% slippage, a signed minimum, and a Chainlink price no older than 26 hours |
| Deposits reach their route | Each route deposits to its own Receiver, which moves funds only when the escrow calls it |
| One address on every chain | RouteEscrow and the Receiver implementation share one address on all three chains, so a route's Receiver does too |

## Fees

| What | Fee |
| --- | --- |
| Exchange in | Up to 0.5%, inside the exchange rate |
| Exchange out | Up to 0.4%, inside the exchange rate |
| Escrow orders | A relayer fee fixed in each order you sign, paid to whoever submits it |
| Where fees go | Each week 90% goes to the BuybackVault, which buys the Neroway token every hour and burns it; 10% to operations |

## Repositories

| Repository | What it holds |
| --- | --- |
| [contracts](https://github.com/neroway/contracts) | RouteEscrow, Receiver, StockVenue, FeedRegistry and BuybackVault exactly as deployed, with unit, invariant, adversarial and fork tests |
| [interfaces](https://github.com/neroway/interfaces) | ABIs and addresses per chain, with a runnable example that reads a route's Receiver on all three chains |
| [verify](https://github.com/neroway/verify) | Read-only checks of the live deployment you can run yourself, and a dated report every day |
| [app](https://github.com/neroway/app) | The browser app (keystore and Monero wallets in Web Workers) and the two-host provider proxy |

## Contracts

| Contract | Chains | Address |
| --- | --- | --- |
| RouteEscrow | Robinhood Chain, Arbitrum, Base | [`0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab`](https://robinhoodchain.blockscout.com/address/0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab) |
| Receiver | Robinhood Chain, Arbitrum, Base | [`0x015Dc9d245AC5D3F19D36E5056c52Dc1369d17eB`](https://robinhoodchain.blockscout.com/address/0x015Dc9d245AC5D3F19D36E5056c52Dc1369d17eB) |
| StockVenue | Robinhood Chain | [`0x8A35c7E66d4bD011D71CCF4Da2C6e055b27dEF0a`](https://robinhoodchain.blockscout.com/address/0x8A35c7E66d4bD011D71CCF4Da2C6e055b27dEF0a) |
| FeedRegistry | Robinhood Chain | [`0x362D8985B08E59B28Ac93b66BBa6F4A3F1424373`](https://robinhoodchain.blockscout.com/address/0x362D8985B08E59B28Ac93b66BBa6F4A3F1424373) |
| BuybackVault | Robinhood Chain | [`0x5E9eC87b5Ce47B8D07ea95Fcc45c4A878367E9D7`](https://robinhoodchain.blockscout.com/address/0x5E9eC87b5Ce47B8D07ea95Fcc45c4A878367E9D7) |

Every contract is an exact match on [Sourcify](https://repo.sourcify.dev/4663/0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab) on each chain it runs on. [All addresses](https://github.com/neroway/interfaces/tree/main/deployments) · `git clone https://github.com/neroway/verify && cd verify && npm install && npm run verify` checks them against the chain.
