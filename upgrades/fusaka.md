# Fusaka: Room for layer 2 networks, without heavier nodes

Fusaka brought PeerDAS, which lets nodes check layer 2 data without downloading all of it. The space for that data has since grown in small steps. The upgrade also prepared Ethereum for larger blocks and for passkeys.

**Live on mainnet.** Active since 3 December 2025. Two small follow-up upgrades raised the number of blobs on 9 December 2025 and 7 January 2026.[^meta][^ef][^org]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/fusaka), with every recording

## Why this upgrade

Layer 2 networks publish their data on Ethereum in packages called blobs. Until Fusaka every node had to download every blob. More blobs would have meant that people with an ordinary internet connection could no longer keep up.

> “The one code change that you should know is of highest priority in Fusaka is that first one up there, [PeerDAS].”
>
> Christine Kim, [[ETH Seoul 2025] Figuring out fusaka](https://ethereumtv.co/talks/eth-seoul-2025-figuring-out-fusaka-kim?t=152), 2:32

[PeerDAS](../eips/eip-7594.md) cuts each blob into pieces and spreads them over the network. A node keeps a few pieces and asks others for a few more. If they are there, it can be almost certain that the whole blob is available, because any half of the pieces is enough to rebuild it.[^org]

> “All of a sudden, node operators are storing less data and achieving the same goal. That's a huge win.”
>
> Preston Van Loon, [Cheaper Fees and No More Free Lunch for Layer 2s? Inside Ethereum's Fusaka Upgrade](https://ethereumtv.co/talks/cheaper-fees-no-more-free-lunch-layer-2s-inside-unchained?t=478), 7:58

## Growing in small steps

The upgrade itself did not add any blobs. That came afterwards, in two tiny upgrades that changed nothing but the numbers.[^ef] [EIP-7892](../eips/eip-7892.md) made this possible, so that nobody has to wait for the next big upgrade.

1. **May 2025, Pectra.** Target 6, maximum 9
2. **3 December 2025, Fusaka.** Same numbers, but each node downloads less
3. **9 December 2025.** Target 10, maximum 15
4. **7 January 2026.** Target 14, maximum 21

*Blobs per block, before and after Fusaka.*

## What the tests showed

The calculation behind PeerDAS turned out to be a bottleneck. A proposer would have had too little time to prepare a block with many blobs. The solution was to let the sender of a blob do this work in advance.

> “It takes about 100 milliseconds to compute proofs for a blob. And this is fine if you have like six blobs, you can afford that. If you have 40 blobs or 72 blobs, [...] that doesn't work anymore.”
>
> Parithosh Jayanthi, [EthPandaOps Fusaka Testing Deep Dive](https://ethereumtv.co/talks/ethpandaops-fusaka-testing-deep-dive-busa-jayanthi?t=570), 9:30

## Preparing for larger blocks

At the same time all clients raised their default *gas limit*, the amount of work per block, from 45 to 60 million. Several other changes make sure that even a block built to cause harm can be checked in time: a [cap for each transaction](../eips/eip-7825.md), a [maximum size](../eips/eip-7934.md), and a fair price for a function that had been [too cheap](../eips/eip-7883.md).

## Signing with your phone

[EIP-7951](../eips/eip-7951.md) lets contracts check signatures from the secure chips in phones and computers. A smart wallet can then use Face ID or a fingerprint instead of a list of secret words.

## What was left out

EOF, a new format for contracts, had been planned for Fusaka and was removed in April 2025. Core developers were divided on whether to ship it at all, and in which version.[^check] The [map about EOF](https://ethereumtv.co/maps/eof) shows the arguments.

## What it means for you today

- **If you use a layer 2 network:** there is more room for its data, which helps to keep fees low.
- **If you run a validator:** the more ETH you stake on one node, the more of the data it has to keep. Watch your bandwidth if you stake a lot.
- **If you send very large transactions:** they may use at most 16,777,216 gas.

## Where the name comes from

Osaka hosted Devcon 5 and stands for the execution half. Fulu is a star in the constellation Cassiopeia and stands for the consensus half.

## Every change in the upgrade

### Room for layer 2 data

The headline feature and what belongs to it.

- [EIP-7594](../eips/eip-7594.md), Peer data availability sampling: Nodes check a few pieces of the data instead of downloading everything.
- [EIP-7892](../eips/eip-7892.md), Blob-parameter-only hardforks: The number of blobs can rise between big upgrades.
- [EIP-7918](../eips/eip-7918.md), Blob base fee bounded by execution cost: The lowest price of a blob now follows the price of ordinary gas.

### Getting ready for larger blocks

Limits that keep the worst case under control.

- [EIP-7935](../eips/eip-7935.md), Set default gas limit to 60 million: All client teams ship the same, higher default.
- [EIP-7825](../eips/eip-7825.md), Transaction gas limit cap: No single transaction can fill a block.
- [EIP-7934](../eips/eip-7934.md), RLP execution block size limit: Blocks get a maximum size in megabytes.
- [EIP-7823](../eips/eip-7823.md), Set upper bounds for MODEXP: A ceiling for a built-in function with very large numbers.
- [EIP-7883](../eips/eip-7883.md), ModExp gas cost increase: The same function costs what its work is worth.

### For users and developers

Things that wallets and contracts can use.

- [EIP-7951](../eips/eip-7951.md), Precompile for secp256r1: Contracts can check signatures from the secure chip in a phone.
- [EIP-7939](../eips/eip-7939.md), Count leading zeros opcode: A small helper that makes some calculations cheaper.
- [EIP-7917](../eips/eip-7917.md), Deterministic proposer lookahead: The list of the next block proposers is fixed earlier, so that others can rely on it.

### Under the hood

Changes for people who run nodes.

- [EIP-7642](https://eips.ethereum.org/EIPS/eip-7642), eth/69, history expiry and simpler receipts: Nodes tell each other how much history they keep, and send less data that nobody needs.
- [EIP-7910](https://eips.ethereum.org/EIPS/eip-7910), eth_config JSON-RPC method: Operators can check whether a node is set up for the next upgrade.

## Watch it explained

- [Cheaper Fees and No More Free Lunch for Layer 2s? Inside Ethereum's Fusaka Upgrade](https://ethereumtv.co/talks/cheaper-fees-no-more-free-lunch-layer-2s-inside-unchained?t=424), 7:04. A client developer explains PeerDAS and the blob steps in the week of the upgrade.
- [EthPandaOps Fusaka Testing Deep Dive](https://ethereumtv.co/talks/ethpandaops-fusaka-testing-deep-dive-busa-jayanthi?t=182), 3:02. The testing team on what broke in the test networks and how it was fixed.
- [What's Next for Ethereum After Fusaka?](https://ethereumtv.co/talks/whats-next-ethereum-after-fusaka?t=1188), 19:48. How Fusaka fits into the plan to make Ethereum larger.

## Timeline

- **28 April 2025: EOF is taken out.** Core developers are too divided over the largest change for contracts, and remove it.[^check]
- **3 December 2025: Live on mainnet.** At 21:49 UTC, epoch 411,392.[^ef]
- **9 December 2025: First extra step for blobs.** Target 10, maximum 15.[^org]
- **7 January 2026: Second extra step.** Target 14, maximum 21.[^org]

[^meta]: [EIP-7607: Hardfork Meta - Fusaka](https://eips.ethereum.org/EIPS/eip-7607), Ethereum Improvement Proposals
[^ef]: [Fusaka Mainnet Announcement](https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement), Ethereum Foundation
[^org]: [Fusaka](https://ethereum.org/roadmap/fusaka/), ethereum.org
[^check]: [Checkpoint #2: Apr 2025](https://blog.ethereum.org/2025/04/29/checkpoint-2), Ethereum Foundation
