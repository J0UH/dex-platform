[← All systems](https://github.com/J0UH) · [Exchange and market infrastructure](https://github.com/J0UH/exchange-market-infrastructure)

<p align="center">
  <img src="assets/hero.webp" alt="Two reservoirs are joined by a curved transfer channel and one central valve" width="100%" />
</p>

# Decentralised exchange platform

A decentralised exchange is a chain of decisions presented as one interaction. The product has to discover assets, understand liquidity, quote a route, request approval, submit a transaction, and explain what happens next.

## The engineering problem

Market state moves while the user is deciding. Network state moves while the transaction is pending. The interface has to expose enough of that reality to be trustworthy without turning every swap into a protocol lesson.


## Foundation and adaptation

The swap surface began from the [Uniswap Interface](https://github.com/Uniswap/interface) and Uniswap v2 and v3 protocol foundations, with additional product scaffolding from established open-source projects. The adaptation covers network and token configuration, the approval and transaction lifecycle, deployment, verification, and the way the product presents a moving market.

## What the system covers

- Swap and liquidity interfaces
- Protocol and contract integration
- Approval and transaction lifecycles
- Slippage, price impact, and route presentation
- Wallet, network, and token state

## System shape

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

## Build notes

- Requote deliberately when market inputs change.
- Keep wallet, quote, approval, and execution states separate.
- Adapt upstream protocols with clear attribution and licence discipline.

<sub>Public overview only. Source code, customer data, credentials, and private operating details are not included.</sub>

## Talk through a similar problem

Working on something similar? [Tell me about it](mailto:ju@jomena.group?subject=Decentralised%20exchange%20platform).
