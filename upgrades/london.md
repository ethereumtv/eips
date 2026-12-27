# London: The upgrade that burns ETH

London changed how you pay for a transaction. The network sets the base price, and this part of the fee is destroyed instead of going to miners.

**Live on mainnet.** Active since 5 August 2021.[^hist][^ef]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/london), with every recording

## Why this upgrade

Until 2021 you had to guess what a transaction would cost. Everybody made a bid, and miners took the highest ones. If you bid too low, you waited. If you bid too high, you paid for nothing.

[EIP-1559](../eips/eip-1559.md) replaced this auction with a price that the network calculates itself from how full the last block was. Its page explains how that works in detail.

**Before London**

|  |  |
| --- | --- |
| You bid | A single price, by guesswork |
| Bid too high | You pay it in full |
| The fee goes to | The miner |

**Since London**

|  |  |
| --- | --- |
| The network says | What the next block costs at least |
| You add | A tip and an upper limit |
| The fee | The base price is burned, the tip goes to the block producer |

*You want your transaction in the next block.*

The base price is not paid to anybody. It is *burned*. That was the controversial part, because it took income away from the miners, on whom the network still depended. Since then, the more people compete for space in the blocks, the more ETH disappears. The [map about issuing ETH](https://ethereumtv.co/maps/issuance) shows what this means for the money supply.

## The end of gas tokens

Anybody who deleted data used to get gas back. That was meant as an incentive to tidy up. Instead, people filled the state with rubbish while gas was cheap, in order to delete it later and save on expensive transactions. These were known as *gas tokens*.

[EIP-3529](https://eips.ethereum.org/EIPS/eip-3529) reduced the refund so much that this was no longer worthwhile.[^e3529]

> “The vast majority of gas refunds will disappear as of London.”
>
> Tim Beiko, [Ethereum Roadmap Overview - Tim Beiko - [Toronto Ethereum Developers Meetup]](https://ethereumtv.co/talks/ethereum-roadmap-overview-tim-beiko-toronto-ethereum?t=560), 9:20

## The bomb once more

As several times before, the *difficulty bomb* was postponed, this time until December 2021.[^ef] It was meant to force the move to staking. Two further small upgrades did nothing but postpone it again, until [The Merge](the-merge.md) made it superfluous in September 2022.

## A test that did its job

Two weeks before the start, an error came to light on a test network. Some clients accepted a transaction that others rejected. On mainnet, that could have split the chain. New versions were ready within two days, and the date was kept.[^ef]

## What you need to do

Nothing. Your wallet has shown the new kind of fee for years. If you see an old transaction with only one gas price: that is still allowed, and it works.

## Every change in the upgrade

### The new fee

How transactions are paid for.

- [EIP-1559](../eips/eip-1559.md), Fee market change: A base price that the network sets and burns, plus a tip.
- [EIP-3198](https://eips.ethereum.org/EIPS/eip-3198), BASEFEE opcode: Contracts can ask for this price.

### Clearing the way

Three changes that hardly anybody noticed.

- [EIP-3529](https://eips.ethereum.org/EIPS/eip-3529), Reduction in refunds: Less gas back for deleting data.
- [EIP-3541](https://eips.ethereum.org/EIPS/eip-3541), Reject new code starting with 0xEF: Keeps a prefix free for a new format of contracts.
- [EIP-3554](https://eips.ethereum.org/EIPS/eip-3554), Difficulty bomb delay: Postponed until December 2021.

## Watch it explained

- [Ethereum Roadmap Overview - Tim Beiko - [Toronto Ethereum Developers Meetup]](https://ethereumtv.co/talks/ethereum-roadmap-overview-tim-beiko-toronto-ethereum?t=415), 6:55. Tim Beiko goes through the whole upgrade a week before.
- [London Hardfork LIVESTREAM 🔥🔥🔥  EIP1559 GOES LIVE](https://ethereumtv.co/talks/london-hardfork-livestream-eip1559-goes-live-bankless?t=3266), 54:26. The live broadcast of the moment it happened.
- [All Core Devs - Execution #111](https://ethereumtv.co/talks/all-core-devs-execution-111?t=588), 9:48. The core developers decide what is in and what is left out.

## Timeline

- **21 July 2021: An error comes to light in time.** On the Ropsten test network, clients disagree about a transaction. New versions follow within two days.[^ef]
- **5 August 2021: London.** Mainnet changes over at block 12,965,000.[^hist]

[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^ef]: [London Mainnet Announcement](https://blog.ethereum.org/2021/07/15/london-mainnet-announcement), Ethereum Foundation
[^e3529]: [EIP-3529: Reduction in refunds](https://eips.ethereum.org/EIPS/eip-3529), Ethereum Improvement Proposals
