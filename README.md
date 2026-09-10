[← All work](https://github.com/J0UH) · [Exchange and market infrastructure](https://github.com/J0UH/exchange-market-infrastructure)

# Decentralised exchange platform

The product work around a decentralised exchange, from choosing an asset to understanding the submitted transaction.

<img src="assets/hero-v2.webp" alt="Decentralised exchange platform illustrated as a crafted architectural model, with exposed sketch and structural framing" width="100%" />

A swap looks like one action, but the user moves through several decisions. The product has to find assets, read liquidity, quote a route, request approval, and explain the state after submission.

The underlying market keeps changing during that journey. The interface has to make those changes understandable while keeping the interaction usable.

## Keeping the stages separate

This work adapts the Uniswap Interface and v2/v3 protocol foundations. The adaptation covers supported networks and tokens, approval and transaction handling, deployment, and verification.

A connected wallet, a valid quote, an approval, and a submitted transaction each mean something different. I keep those stages separate so the product can explain which step needs attention.

Slippage, price impact, and route information help the person understand the choice they are making. A deliberate requote gives them a new decision when the inputs change. The work is in making those details fit a clear journey without hiding the moving market underneath.

## Built on

The swap surface began from the [Uniswap Interface](https://github.com/Uniswap/interface) and Uniswap v2 and v3 protocol foundations, with additional product scaffolding from established open-source projects. The adaptation covers network and token configuration, the approval and transaction lifecycle, deployment, verification, and the way the product presents a moving market.

## What the work covers

- Swap and liquidity interfaces
- Protocol and contract integration
- Approval and transaction lifecycles
- Slippage, price impact, and route presentation
- Wallet, network, and token state

<details>
<summary>A closer look at the technical flow</summary>

```mermaid
flowchart TD
accTitle: Decentralised exchange platform
accDescr: Chain state produces a route shown in the interface. Approval gates submission to protocol contracts; updated chain state determines transaction status, with failed or stale outcomes returning to quoting.
    chain["Chain and pool state"] --> quote["Quote and route"]
    wallet["Wallet and network"] --> interface["Swap interface"]
    quote --> interface
    interface --> approval{"Approval required?"}
    approval -->|Yes| approve["Token approval"]
    approval -->|No| submit["Submit swap"]
    approve --> submit
    submit --> contracts["Protocol contracts"]
    contracts --> chain
    chain --> status{"Transaction status"]
    status -->|Failed or stale| quote
    status -->|Confirmed| complete["Completed swap"]
```

</details>

## Related work

- [Smart order routing](https://github.com/J0UH/smart-order-routing)
- [Market data and indexing](https://github.com/J0UH/market-data-indexing)
- [Wallet and integration SDK](https://github.com/J0UH/wallet-integration-sdk)

Working on a similar problem? [Tell me what you are building](mailto:ju@jomena.group?subject=Decentralised%20exchange%20platform).

*This is a public account of the work. Source code and private operating details are not included in this repository.*
