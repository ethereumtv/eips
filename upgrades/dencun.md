# Dencun: A cheap place for layer 2 data

Dencun added blobs, a separate space where layer 2 networks publish their data for a fraction of the earlier cost. It also gave contracts temporary storage and a view of the staking side.

**Live on mainnet.** Active since 13 March 2024.[^meta][^ef]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/dencun), with every recording

## Why this upgrade

Many people use Ethereum through layer 2 networks. These process transactions on their own and publish a record of them on Ethereum. Before Dencun, that record travelled inside ordinary transactions and had to be kept by every node forever. That was expensive.[^blobs]

[EIP-4844](../eips/eip-4844.md) gave the record its own place. A *blob* is available long enough for everyone to check it, then it is deleted.

> “Because the data [is] not stored forever, then obviously [it] ends up being cheaper, and therefore [...] those cost savings get passed on to Layer Two users.”
>
> Tim Beiko, [The Ethereum Dencun Upgrade Is Here](https://ethereumtv.co/talks/the-ethereum-dencun-upgrade-is-here-the-protocol?t=221), 3:41

## A foundation for later

The first version had room for three blobs per block on average. That is not much. The hard part, the move to blobs, only had to be done once. The increases since then have asked much less of layer 2 networks. Vitalik Buterin put it this way two weeks after the launch:

> “It doesn't give you that much scaling, but it lays the foundation that makes it much easier for us to continue building.”
>
> Vitalik Buterin, [Dencun: Where We Go from Here](https://ethereumtv.co/talks/dencun-where-we-go-here-buterin?t=453), 7:33

1. **Dencun, 2024.** Blobs exist. Every node downloads all of them, so there are only a few.
2. **Pectra, 2025.** The target doubles from three to six per block. Nodes still download everything.
3. **Fusaka, 2025.** Nodes check only parts of them, so the number can keep rising.

*One idea, carried on by three upgrades.*

## What changed for contracts

[Transient storage](../eips/eip-1153.md) made safety locks and complicated trades cheaper. [EIP-4788](../eips/eip-4788.md) lets staking pools check facts about validators instead of relying only on reporters. And [EIP-6780](../eips/eip-6780.md) ended a feature that had caused trouble for years: contracts that delete themselves.

## What changed for staking

The number of validators was growing quickly, and with it the number of messages every node has to handle. [EIP-7514](../eips/eip-7514.md) put a limit on how many could join.[^e7514] Pectra later changed that rule to count ETH instead of validators.

## What it means for you today

- **If you use a layer 2 network:** this is a large part of why it is cheap.
- **If you run a node:** it keeps its share of the recent blobs and deletes them by itself.
- **If you write contracts:** check that the networks you deploy to support these instructions, and do not rely on `SELFDESTRUCT`.

## Where the name comes from

Cancún hosted Devcon 3 and stands for the execution half. Deneb, a star in the constellation of the swan, stands for the consensus half.[^ef]

## Every change in the upgrade

### The main feature

The reason for the upgrade.

- [EIP-4844](../eips/eip-4844.md), Shard blob transactions: A separate, cheaper space for the data of layer 2 networks, kept for about 18 days.
- [EIP-7516](../eips/eip-7516.md), BLOBBASEFEE instruction: Lets a contract read the current price of that space.

### For contracts

New abilities, and one that was taken away.

- [EIP-1153](../eips/eip-1153.md), Transient storage: A notepad that clears itself at the end of the transaction.
- [EIP-5656](../eips/eip-5656.md), MCOPY: Copies data within a contract in one step.
- [EIP-4788](../eips/eip-4788.md), Beacon block root in the EVM: Contracts can check facts about validators themselves.
- [EIP-6780](../eips/eip-6780.md), SELFDESTRUCT only in same transaction: Contracts can no longer delete themselves, with one exception.

### For staking

Rules for validators.

- [EIP-7044](../eips/eip-7044.md), Perpetually valid signed voluntary exits: A signed request to leave stays valid after later upgrades.
- [EIP-7045](../eips/eip-7045.md), Increase max attestation inclusion slot: Late votes count for longer, which strengthens the rules for choosing blocks.
- [EIP-7514](../eips/eip-7514.md), Add max epoch churn limit: At most eight new validators could join per epoch, so that the set would not grow too fast.

## Watch it explained

- [The Ethereum Dencun Upgrade Is Here](https://ethereumtv.co/talks/the-ethereum-dencun-upgrade-is-here-the-protocol?t=178), 2:58. Tim Beiko explains the upgrade to journalists, without jargon.
- [Dencun: Where We Go from Here](https://ethereumtv.co/talks/dencun-where-we-go-here-buterin?t=140), 2:20. Vitalik Buterin two weeks after the launch: what blobs cost, and what comes next.
- [Dencun is now LIVE on Ethereum](https://ethereumtv.co/talks/dencun-now-live-ethereum-bankless?t=513), 8:33. A conversation about every part of the upgrade, not only the blobs.

## Timeline

- **17 January 2024: Rehearsal on Goerli.** The first of three public test networks makes the change.[^goerli]
- **13 March 2024: Live on mainnet.** At 13:55 UTC, epoch 269,568.[^ef]

[^meta]: [EIP-7569: Hardfork Meta - Dencun](https://eips.ethereum.org/EIPS/eip-7569), Ethereum Improvement Proposals
[^ef]: [Dencun Mainnet Announcement](https://blog.ethereum.org/2024/02/27/dencun-mainnet-announcement), Ethereum Foundation
[^goerli]: [Goerli Dencun Announcement](https://blog.ethereum.org/2024/01/10/goerli-dencun-announcement), Ethereum Foundation
[^blobs]: [Danksharding](https://ethereum.org/roadmap/danksharding/), ethereum.org
[^e7514]: [EIP-7514: Add Max Epoch Churn Limit](https://eips.ethereum.org/EIPS/eip-7514), Ethereum Improvement Proposals
