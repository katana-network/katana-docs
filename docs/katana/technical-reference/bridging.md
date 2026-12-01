---
title: "Katana Bridge: How to Bridge Assets to Katana"
description: "How to bridge assets to Katana Network (chain ID 747474): bridge with the Katana App, other supported bridges, and developer bridge contracts."
---

# Katana Bridge: How to Bridge Assets to Katana

The [Katana App](https://app.katana.network/) is the official bridge for transferring assets to the Katana network (chain ID 747474). It supports transfers from Ethereum and other supported blockchains.

## Bridge With the Katana App

The Katana App allows users to bridge assets and access Katana's DeFi ecosystem through a single interface. Before confirming a transfer, users can review the estimated fees and arrival time.

[Bridge in the Katana App](https://app.katana.network/){ .md-button .md-button--primary }

## Other Ways to Bridge

Third-party bridges also support Katana. They are run by independent teams, not by Katana, and each one sets its own fees, speed and supported assets. See the [list of bridges that support Katana](infra-partners.md#bridging).

Most tokens that are not native to Katana are canonically bridged from Ethereum mainnet. Liquidity-based bridges can support any token that has liquidity on Katana.

### Assets With Their Own Route

A few assets do not use the canonical bridge:

| Asset | Bridged with | Where |
| --- | --- | --- |
| jitoSOL | LayerZero | [Stargate](https://stargate.finance/bridge?srcChain=solana&srcToken=J1toso1uCk3RLmjorhTtrVwY9HJ7X8V9yYac6Y7kGCPn&dstChain=katana&dstToken=0x6C16E26013f2431e8B2e1Ba7067ECCcad0Db6C52) |
| LBTC | Chainlink CCIP | [Lombard](https://www.lombard.finance/app/bridge/) |
| uAssets (such as uSOL) | Minted on Universal (KYC required), or traded on Katana (no KYC) | [Universal](https://app.universal.xyz/) |

## How Much Does Bridging to Katana Cost?

Bridging costs depend on the route you choose and the chain you are bridging from, and they change with network conditions. The cost usually has three parts: gas on the chain you are bridging from, the bridge's own fee, and any swap or price impact if the route converts your asset.

Every route shows the total cost and the estimated arrival time before you confirm, so compare routes for your chain and asset before you bridge.

## Do Bridged Assets Earn Yield?

Core assets bridged to Katana go through Vault Bridge, which keeps the underlying assets earning yield on Ethereum while you use them on Katana. See [Vault Bridge](../core-concepts/vault-bridge.md).

## Bridging for Developers

If you're building a protocol that requires bridging, you have different alternatives.

### Agglayer (Katana's Canonical Bridge)

Learn about [building crosschain apps using Agglayer](https://build.agglayer.dev/), and check the [Agglayer Docs](https://docs.agglayer.dev/) for other information about bridging with the Agglayer.

| Bridge Contracts | Value                                        | Block Explorer                                                                        |
| ---------------- | -------------------------------------------- | ------------------------------------------------------------------------------------- |
| `Unified Bridge` | `0x2a3DD3EB832aF982ec71669E178424b10Dca2EDe` | [explorer](https://katanascan.com/address/0x2a3DD3EB832aF982ec71669E178424b10Dca2EDe) |
| `Bridge & Call`  | `0x64B20Eb25AEd030FD510EF93B9135278B152f6a6` | [explorer](https://katanascan.com/address/0x64B20Eb25AEd030FD510EF93B9135278B152f6a6) |

Note: The `networkId` (i.e. Agglayer Id) for Katana is `20`. For EthMainnet it's `0`.

### Cross-Chain Interoperability Protocol (aka Chainlink CCIP)

| Contract                  | Address                                      | Block Explorer                                                                        |
| ------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------- |
| Katana router             | `0x7c19b79D2a054114Ab36ad758A36e92376e267DA` | [explorer](https://katanascan.com/address/0x7c19b79D2a054114Ab36ad758A36e92376e267DA) |
| Ethereum router           | `0x80226fc0Ee2b096224EeAc085Bb9a8cba1146f7D` | [explorer](https://etherscan.io/address/0x80226fc0Ee2b096224EeAc085Bb9a8cba1146f7D)   |
| Katana → Ethereum offramp | `0xa8c12a859225531254dDef7079030f7DD6992A14` | [explorer](https://etherscan.io/address/0xa8c12a859225531254dDef7079030f7DD6992A14)   |
| Ethereum → Katana offramp | `0x2FA4962EbaeB7b1dC066FA3f8Fc07489Fd34DA63` | [explorer](https://katanascan.com/address/0x2FA4962EbaeB7b1dC066FA3f8Fc07489Fd34DA63) |

### LayerZero

| config            | value                                        |                                                                                       |
| ----------------- | -------------------------------------------- | ------------------------------------------------------------------------------------- |
| chainKey          | `katana`                                     |                                                                                       |
| stage             | `mainnet`                                    |                                                                                       |
| EID               | `30375`                                      |                                                                                       |
| endpointV2        | `0x6F475642a6e85809B1c36Fa62763669b1b48DD5B` | [explorer](https://katanascan.com/address/0x6F475642a6e85809B1c36Fa62763669b1b48DD5B) |
| sendUln302        | `0xC39161c743D0307EB9BCc9FEF03eeb9Dc4802de7` | [explorer](https://katanascan.com/address/0xC39161c743D0307EB9BCc9FEF03eeb9Dc4802de7) |
| receiveUln302     | `0xe1844c5D63a9543023008D332Bd3d2e6f1FE1043` | [explorer](https://katanascan.com/address/0xe1844c5D63a9543023008D332Bd3d2e6f1FE1043) |
| blockedMessageLib | `0xc1ce56b2099ca68720592583c7984cab4b6d7e7a` | [explorer](https://katanascan.com/address/0xc1ce56b2099ca68720592583c7984cab4b6d7e7a) |
| executor          | `0x4208D6E27538189bB48E603D6123A94b8Abe0A0b` | [explorer](https://katanascan.com/address/0x4208D6E27538189bB48E603D6123A94b8Abe0A0b) |
| deadDVN           | `0x6788f52439ACA6BFF597d3eeC2DC9a44B8FEE842` | [explorer](https://katanascan.com/address/0x6788f52439ACA6BFF597d3eeC2DC9a44B8FEE842) |
| shareOFT          | `0x807275727Dd3E640c5F2b5DE7d1eC72B4Dd293C0` | [explorer](https://katanascan.com/address/0x807275727dd3e640c5f2b5de7d1ec72b4dd293c0) |

An Example to bridge with Layer Zero can be found [here](../how-to/bridge-to-katana-with-layerzero.md)