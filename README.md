<p align="center">
  <img src="assets/hero.png" alt="Decentralised exchange platform system illustration" width="100%" />
</p>

# Decentralised exchange platform

A decentralised exchange is a chain of decisions presented as one interaction. The product has to discover assets, understand liquidity, quote a route, request approval, submit a transaction, and explain what happens next.

[Discuss a similar system](mailto:ju@jomena.group?subject=Discuss%20Decentralised%20exchange%20platform) | [Book a technical call](mailto:ju@jomena.group?subject=Book%20a%20technical%20call%20about%20Decentralised%20exchange%20platform)

## The engineering problem

Market state moves while the user is deciding. Network state moves while the transaction is pending. The interface has to expose enough of that reality to be trustworthy without turning every swap into a protocol lesson.

## What the system covers

- Swap and liquidity interfaces
- Protocol and contract integration
- Approval and transaction lifecycles
- Slippage, price impact, and route presentation
- Wallet, network, and token state

## System shape

```mermaid
flowchart LR
    n0["Wallet"]
    n1["Swap interface"]
    n2["Quote and route"]
    n3["Protocol contracts"]
    n4["Chain state"]
    n5["Transaction status"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
    n4 --> n5
```

## Build notes

- Requote deliberately when market inputs change.
- Keep wallet, quote, approval, and execution states separate.
- Adapt upstream protocols with clear attribution and licence discipline.

<sub>Built under the Aryze umbrella. The underlying source and company IP remain private and owned by Aryze. Delivery involved people across engineering, product, operations, compliance, and design. Open-source foundations retain their original attribution and licences.</sub>

## Talk through a similar problem

If you are trying to build, untangle, or ship a system in this area, [send me a note](mailto:ju@jomena.group?subject=I%20need%20help%20with%20Decentralised%20exchange%20platform). If the problem needs a deeper technical conversation, [book a call by email](mailto:ju@jomena.group?subject=Book%20a%20technical%20call%20about%20Decentralised%20exchange%20platform).
