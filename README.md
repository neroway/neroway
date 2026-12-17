# Neroway

Private sends and stock buys from Robinhood Chain, Arbitrum and Base, routed through two layers of Monero wallets that
your browser makes and keeps.

- **Two Monero layers.** An exchange swaps your ETH into W1, a Monero wallet your browser derived; W1 splits into one to
  four W2 wallets; each W2 swaps out to its destination. No transaction on chain runs from your wallet to theirs.
- **Keys stay in the browser.** One 24-word seed, one key per route (HKDF-SHA256). Restore the seed anywhere and every
  route key comes back.
- **Sends on your schedule.** Pay out now, on a date, every day or every week, to several addresses on any of the three
  chains.
- **Stock buys.** Buy NVDA, AAPL and SPY stock tokens on Robinhood Chain at fresh addresses, each with a signed minimum
  checked against a Chainlink feed.
- **Linkability score.** A number from 0 to 100, computed in the browser from five methods chain analysts use, with
  the one change that lowers it most.
- **Two-host check.** Every exchange deposit address is confirmed on a second proxy host before money moves.
- **Buyback and burn.** Each week 90% of what Neroway earns goes to the BuybackVault, which buys the Neroway token every
  hour and burns it.

| Repo | Content |
| :--- | :--- |
| [contracts](https://github.com/neroway/contracts) | RouteEscrow, Receiver, StockVenue, FeedRegistry, BuybackVault as deployed, with tests |
| [interfaces](https://github.com/neroway/interfaces) | ABIs, addresses per chain and a runnable example |
| [verify](https://github.com/neroway/verify) | Read-only checks of the live deployment anyone can run |
| [app](https://github.com/neroway/app) | The browser app and the two-host provider proxy |

Every deployed contract is an exact match on Sourcify. RouteEscrow:
[`0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab`](https://robinhoodchain.blockscout.com/address/0x5f400b0e0A3D8Aa6d5f4C89A917b7701729d33ab)
on Robinhood Chain, Arbitrum and Base.
