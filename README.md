<img src="route.jpg" alt="Neroway: one route from Signed to Paid" width="100%">

# Neroway

Send ETH, dollar tokens or stock tokens through Monero wallets your browser makes, and receive them at fresh
addresses on Robinhood Chain, Arbitrum or Base, now or on a schedule. The route belongs to you: its keys are made in
the page and never leave it.

```text
route  Robinhood Chain → 3 fresh addresses                         Neroway

  ✓  Signed           route key derived from your 24-word seed, in this browser
  ✓  Exchange in      ETH into W1; the deposit address is checked on a second host first
  ✓  W1 confirmed     W1, a Monero wallet only this browser holds, reaches its confirmations
  ✓  Split sent       W1 splits into W2a · W2b · W2c after the delay you chose
  ✓  W2 confirmed
  ◌  Exchange out     each W2 swaps out on its own: ETH, a dollar token, NVDA
  ◌  Paid / Scheduled now, on a date, every day or every week
```

No transaction on chain runs from the wallet that paid to the wallets that receive. Before you sign, the linkability
score reads the route for the five methods chain analysts use (timing, reused addresses, unusual amounts, a payout that
equals the deposit, payouts that add up to it) and names the one change that lowers it most.

## Where each step lives

**Signed** · the keystore and both Monero wallets run in Web Workers of the page; one seed, one key per route
(HKDF-SHA256), and the published vectors in [`app/vectors`](https://github.com/neroway/app/tree/main/vectors) rebuild
every key from the mnemonic alone. → [app/web](https://github.com/neroway/app/tree/main/web)

**Exchange in and out** · a stateless proxy in front of ChangeNOW, Exolix and the 1Click hop, on two separate hosts; a
deposit address is used only when both return the same one, and neither host writes a request, an address or an order
id anywhere. → [app/proxy](https://github.com/neroway/app/tree/main/proxy)

**Scheduled and stock payouts** · RouteEscrow runs an order only when the route key signed it (EIP-712, `"Neroway"`
version 1), each order once, inside its own time window; stock buys go through StockVenue at no more than 10% slippage
against a Chainlink price no older than 26 hours. → [contracts](https://github.com/neroway/contracts)

**Checked every day** · read-only checks of every address, its wiring and its limits on all three chains, run by anyone
with `npm run verify`, with a dated report every day. → [verify](https://github.com/neroway/verify) ·
ABIs and a runnable example → [interfaces](https://github.com/neroway/interfaces)

## On chain

RouteEscrow [`0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab`](https://robinhoodchain.blockscout.com/address/0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab)
and its Receiver [`0x015Dc9d245AC5D3F19D36E5056c52Dc1369d17eB`](https://robinhoodchain.blockscout.com/address/0x015Dc9d245AC5D3F19D36E5056c52Dc1369d17eB)
share one address on Robinhood Chain ([4663](https://robinhoodchain.blockscout.com/address/0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab)),
Arbitrum ([42161](https://arbiscan.io/address/0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab)) and Base
([8453](https://basescan.org/address/0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab)), so a route deposits to the same Receiver
on every chain. On Robinhood Chain they work with
StockVenue [`0x8A35…EF0a`](https://robinhoodchain.blockscout.com/address/0x8A35c7E66d4bD011D71CCF4Da2C6e055b27dEF0a),
FeedRegistry [`0x362D…4373`](https://robinhoodchain.blockscout.com/address/0x362D8985B08E59B28Ac93b66BBa6F4A3F1424373) and
BuybackVault [`0x5E9e…E9D7`](https://robinhoodchain.blockscout.com/address/0x5E9eC87b5Ce47B8D07ea95Fcc45c4A878367E9D7).
Every one is an exact match on Sourcify.

Fees sit inside the exchange rates: up to 0.5% on the way in and up to 0.4% on the way out. Each week 90% of them goes
to the BuybackVault, which buys the Neroway token every hour and sends it to `0x…dEaD`.

```bash
git clone https://github.com/neroway/verify && cd verify && npm install && npm run verify
```
