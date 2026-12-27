# Istanbul: New prices, and cheaper data for layer 2

Istanbul adjusted the prices of several operations to what they really cost. Some became more expensive, and zero-knowledge proofs and data became much cheaper.

**Live on mainnet.** Active since 8 December 2019 (UTC).[^hist][^meta]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/istanbul), with every recording

## Why this upgrade

Ethereum had grown. Since 2015, much more data had been added that nodes had to search through. Reading a value took longer, but cost the same. On the other hand, computers and programs had become better at other things.

Istanbul brought the prices into line with this.

## Cheaper data, and what it led to

Data that you send along with a transaction cost 68 gas per byte that is not zero. Measurements showed that the network could cope with more. [EIP-2028](https://eips.ethereum.org/EIPS/eip-2028) lowered this to 16.[^e2028] Since 2025, transactions that carry mostly data have paid at least 40 again ([EIP-7623](../eips/eip-7623.md)), because rollups now have a better place for it.

|  | Before Istanbul | After Istanbul, 2019 |
| --- | --- | --- |
| Per non-zero byte | 68 gas | 16 gas |
| In total | 6.8 million gas | 1.6 million gas |

*A layer 2 network publishes 100,000 non-zero bytes on Ethereum.*

At that time, this was meant for a technology that hardly anybody used yet: *rollups*, which carry out transactions elsewhere and only publish the data on Ethereum. In the following years, they became the most important way for Ethereum to grow. In 2024 they received their own, even cheaper place for data with [EIP-4844](../eips/eip-4844.md). Checking zero-knowledge proofs also became much cheaper.[^e1108]

## The other side: broken contracts

Reading a stored value went from 200 to 800 gas ([EIP-1884](https://eips.ethereum.org/EIPS/eip-1884)).[^e1884] For most contracts, that only meant higher costs. But some received ETH in a function that was only given 2,300 gas, and had calculated exactly. They no longer worked.

The authors had known this beforehand and discussed it openly. It was the price of protecting the network from attacks. For people who write contracts, the conclusion was: never assume that a price in gas will remain as it is.

## A lesson in planning

Istanbul was to come in October 2019. It was December.

> “We actually got our final list of EIPs for Istanbul around mid-July, which is when we should have been having the clients' implementation done.”
>
> Tim Beiko, [Trains, Planes and Network Upgrades](https://ethereumtv.co/talks/trains-planes-network-upgrades-beiko-ferrin?t=172), 2:52

After that, developers looked for better ways to plan upgrades. Today a proposal moves through several stages as it is built and tested.

## What you need to do

Nothing. If you still use a contract from before December 2019, and it cannot receive ETH from other contracts, the price change may be the reason.

## Every change in the upgrade

### Cheaper

Above all, this helped layer 2 networks and private transactions.

- [EIP-2028](https://eips.ethereum.org/EIPS/eip-2028), Transaction data gas cost reduction: 16 instead of 68 gas per byte of data.
- [EIP-1108](https://eips.ethereum.org/EIPS/eip-1108), Reduce alt_bn128 precompile gas costs: Zero-knowledge proofs become cheaper to check.
- [EIP-2200](https://eips.ethereum.org/EIPS/eip-2200), Net gas metering: Writing the same value several times costs less, this time safely.

### More expensive

Adjusted to the work the nodes have to do.

- [EIP-1884](https://eips.ethereum.org/EIPS/eip-1884), Repricing for trie-size-dependent opcodes: Reading from the state costs more.

### New

Two additions for contracts.

- [EIP-152](https://eips.ethereum.org/EIPS/eip-152), BLAKE2 compression function: Helps to exchange data with Zcash, for example.
- [EIP-1344](https://eips.ethereum.org/EIPS/eip-1344), ChainID opcode: A contract can ask which network it is on.

## Watch it explained

- [Trains, Planes and Network Upgrades](https://ethereumtv.co/talks/trains-planes-network-upgrades-beiko-ferrin?t=173), 2:53. Why Istanbul came late, and ideas for doing it better.
- [All Core Devs - Execution #68](https://ethereumtv.co/talks/all-core-devs-execution-68?t=600), 10:00. The core developers decide what is ready and what has to wait.
- [Ethereum 1.x Roadmap and Q&A](https://ethereumtv.co/talks/ethereum-1-x-roadmap-q-rettig?t=936), 15:36. The larger plan of 2019, of which Istanbul might have been the first step.

## Timeline

- **8 December 2019: Istanbul.** Mainnet changes over at block 9,069,000, shortly after midnight UTC.[^hist]
- **2 January 2020: Muir Glacier.** A small upgrade four weeks later only postpones the difficulty bomb.[^hist]

[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^meta]: [EIP-1679: Hardfork Meta: Istanbul](https://eips.ethereum.org/EIPS/eip-1679), Ethereum Improvement Proposals
[^e1884]: [EIP-1884: Repricing for trie-size-dependent opcodes](https://eips.ethereum.org/EIPS/eip-1884), Ethereum Improvement Proposals
[^e1108]: [EIP-1108: Reduce alt_bn128 precompile gas costs](https://eips.ethereum.org/EIPS/eip-1108), Ethereum Improvement Proposals
[^e2028]: [EIP-2028: Transaction data gas cost reduction](https://eips.ethereum.org/EIPS/eip-2028), Ethereum Improvement Proposals
