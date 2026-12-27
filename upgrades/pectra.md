# Pectra: Smarter accounts, larger validators, more blobs

Pectra let ordinary accounts use smart contract code, raised the most a validator can earn on from 32 to 2,048 ETH, and doubled the space for layer 2 data. It changed something for users, stakers and developers.

**Live on mainnet.** Active since 7 May 2025.[^meta][^ef]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/pectra), with every recording

## Why this upgrade

Pectra had no single main topic. It collected many changes that were ready, more than any upgrade before it.[^org] Three groups noticed it most: people with a wallet, people who stake, and layer 2 networks.

1. **You use a wallet.** It can combine approve and swap into one step, or let an app pay the fee.
2. **You stake at home.** If you switch to the new type, rewards stay in the validator and earn as well.
3. **You run many validators.** You can merge them into a few.
4. **You use a layer 2 network.** It has twice as much room to publish its data.

*What Pectra meant for different people.*

## Accounts that can do more

With [EIP-7702](../eips/eip-7702.md) an ordinary account can follow the rules of a contract. Wallets use this to put several steps into one, or to let someone else pay the fee. The address stays the same, and so does the private key.

It also creates a new danger. A single wrong signature can hand the account over to a thief.

> “It comes at a cost of shifting the security burden from the, you know, immutable protocol, [...] the reliable and secure blockchain, to the wallet layer, the [dapps] and the users.”
>
> Sebastian Banescu, [Security Risk Implications of the Pectra Upgrade](https://ethereumtv.co/talks/security-risk-implications-pectra-upgrade-banescu?t=1197), 19:57

## A tidier staking system

Before Pectra at most 32 ETH counted for each validator. Large operators had to run thousands of them, and each one sends messages to the whole network. [EIP-7251](../eips/eip-7251.md) lets them merge validators. People who stake at home can let their rewards earn, too, if they switch to the new type.

[EIP-7002](../eips/eip-7002.md) gives the owner of the staked ETH more control, and [EIP-6110](../eips/eip-6110.md) makes deposits faster.

> “We've added a number of functionalities [...] to basically let these validators be controlled from the execution layer.”
>
> Alex Stokes, [How Ethereum's Sprawling Pectra Upgrade Will Help It Compete](https://ethereumtv.co/talks/how-ethereums-sprawling-pectra-upgrade-will-help-unchained?t=614), 10:14

## More room for layer 2 networks

[EIP-7691](../eips/eip-7691.md) doubled the target for blobs, the data packages of layer 2 networks. It was meant to bridge the time until [PeerDAS](../eips/eip-7594.md) arrived in the next upgrade.[^org]

> “Scaling the blobs is super, super important to provide more scale for this L2 economy, for reducing their cost, and just allowing more users to transact there.”
>
> Barnabe Monnot, [How Ethereum's Sprawling Pectra Upgrade Will Help It Compete](https://ethereumtv.co/talks/how-ethereums-sprawling-pectra-upgrade-will-help-unchained?t=655), 10:55

## What went wrong on the way

In February 2025 the test on the Holesky network failed. Several clients had the wrong address for the contract that takes deposits there. The network split and needed weeks to agree again. The Sepolia test network had a similar problem, which was solved quickly.[^hoodi] After that, so many validators were waiting to leave Holesky that it could no longer be used to test a validator's whole life in a reasonable time. So a new test network, Hoodi, was created for one more rehearsal.[^hoodi]

## What was left out

Pectra was first planned to be even larger. PeerDAS and [EOF](../eips/eip-7692.md), a new format for contracts, were moved to the following upgrade.[^check] PeerDAS went live there. EOF was dropped later.

## What it means for you today

- **If you use a wallet:** only switch on a "smart account" inside the wallet itself. Never sign a request of this kind that a website sends you.
- **If you run a validator:** changing to the new type, `0x02`, is optional and cannot be reversed. Read up on it first.
- **If you write contracts:** an address with code can now also be a person's account. Old checks that tell the two apart no longer work.

## Where the name comes from

Prague hosted Devcon 4 and stands for the execution half. Electra, a star in the Pleiades, stands for the consensus half.

## Every change in the upgrade

### For users

One change that wallets can build on.

- [EIP-7702](../eips/eip-7702.md), Set code for EOAs: An ordinary account can use the code of a contract and keep its address.

### For staking

Fewer validators for the same ETH, and more control for its owner.

- [EIP-7251](../eips/eip-7251.md), Increase the max effective balance: One validator can earn on up to 2,048 ETH instead of 32.
- [EIP-7002](../eips/eip-7002.md), Execution layer triggerable withdrawals: The owner of the ETH can start an exit without the validator's key.
- [EIP-6110](../eips/eip-6110.md), Supply validator deposits on chain: New deposits are recognised in minutes instead of many hours.
- [EIP-7549](../eips/eip-7549.md), Move committee index outside attestation: Votes that say the same thing can be combined across groups.
- [EIP-7685](../eips/eip-7685.md), General purpose execution layer requests: A common mailbox for messages from contracts to the staking side.

### For layer 2 networks

More room, and a reason to use it.

- [EIP-7691](../eips/eip-7691.md), Blob throughput increase: A target of 6 blobs per block instead of 3, and a maximum of 9.
- [EIP-7623](../eips/eip-7623.md), Increase calldata cost: Makes blocks that are full of raw data expensive, so that they cannot get too large.
- [EIP-7840](https://eips.ethereum.org/EIPS/eip-7840), Add blob schedule to client configuration: A tidier way to set the blob numbers in each client.

### For developers

Two tools for contracts.

- [EIP-2537](../eips/eip-2537.md), Precompile for BLS12-381: Contracts can check the kind of signature that validators use.
- [EIP-2935](../eips/eip-2935.md), Serve historical block hashes from state: Contracts can look back about a day instead of less than an hour.

## Watch it explained

- [How Ethereum's Sprawling Pectra Upgrade Will Help It Compete](https://ethereumtv.co/talks/how-ethereums-sprawling-pectra-upgrade-will-help-unchained?t=416), 6:56. Two researchers go through the whole upgrade six weeks before it went live.
- [What’s Going Into the Pectra Upgrade?](https://ethereumtv.co/talks/whats-going-into-pectra-upgrade-by-christine-kim-devcon-sea-2025?t=909), 15:09. An observer of the core developer calls on what is in, what is out and why.
- [Security Risk Implications of the Pectra Upgrade](https://ethereumtv.co/talks/security-risk-implications-pectra-upgrade-banescu?t=805), 13:25. A security auditor on the new ways to trick wallet users.

## Timeline

- **24 February 2025: Trouble on Holesky.** Several clients use a wrong setting for this test network, and it splits. It takes weeks to recover.[^hoodi]
- **17 March 2025: A new test network.** Hoodi is created so that stakers can test the whole path once more.[^hoodi]
- **7 May 2025: Live on mainnet.** At 10:05 UTC, epoch 364,032.[^ef]

[^meta]: [EIP-7600: Hardfork Meta - Pectra](https://eips.ethereum.org/EIPS/eip-7600), Ethereum Improvement Proposals
[^ef]: [Pectra Mainnet Announcement](https://blog.ethereum.org/2025/04/23/pectra-mainnet), Ethereum Foundation
[^hoodi]: [Holesky and Hoodi Testnet Updates](https://blog.ethereum.org/2025/03/18/hoodi-holesky), Ethereum Foundation
[^org]: [Pectra](https://ethereum.org/roadmap/pectra/), ethereum.org
[^check]: [Checkpoint #2: Apr 2025](https://blog.ethereum.org/2025/04/29/checkpoint-2), Ethereum Foundation
