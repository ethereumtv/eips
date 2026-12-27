# Glamsterdam: Bigger blocks, checked in parallel, with fairer prices for storage

Glamsterdam is Ethereum's next network upgrade. It gives nodes more time to check each block, tells them in advance what a block will touch, and raises the price of storing data forever. Together these changes make room for much larger blocks.

**Scheduled.** Planned for mainnet on 26 January 2027 at 14:40 UTC. It has been live on the Sepolia test network since 6 October and on Hoodi since 15 December 2026.[^config][^call251][^meta]
Checked on 27 December 2026. This may be out of date after 26 January 2027.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/glamsterdam), with every recording

## Why this upgrade

Ethereum can handle more activity only if ordinary computers can still keep up. Three things hold it back. Validators have a few seconds to check each block. They have to work through its transactions without knowing which ones depend on each other. And every new account or contract adds data that every node must keep forever.

Glamsterdam deals with all three at once.[^org]

1. **More time.** ePBS gives nodes up to three quarters of a slot to check transactions, instead of a third.
2. **Less waiting.** Access lists let them read data and run transactions side by side.
3. **Slower growth.** Higher storage prices slow how fast larger blocks grow the database.
4. **Larger blocks.** With all three in place, the gas limit can rise from 60 million towards 200 million.

*Why the pieces belong together.*

> “Today, we have two seconds for both propagation and execution. If we increase the gas limit, we're still going to be working on the same two seconds for propagation plus execution.”
>
> Potuz, [All Core Devs - Testing #83](https://ethereumtv.co/talks/all-core-devs-testing-83?t=1550), 25:50

## The two headline features

**[Enshrined proposer-builder separation](../eips/eip-7732.md)**, or ePBS, splits a block into a small part that validators vote on and a large part that holds the transactions. The large part can be checked over most of the slot instead of the first few seconds.[^epbs]

**[Block-level access lists](../eips/eip-7928.md)** add a table of contents to every block. It lists each account and storage slot the block uses, with the new value of anything that changed, so a node can fetch data and check transactions in parallel.[^bal]

> “This means we've set both, ePBS and Block Access List as the two headliners for Amsterdam.”
>
> Tim Beiko, [All Core Devs - Execution #218](https://ethereumtv.co/talks/all-core-devs-execution-218?t=3114), 51:54

> “Block-level access lists basically mean that every node except for the original node that created a block is able to process the block in parallel.”
>
> Vitalik Buterin, [Ethereum (Roadmap) in 30min by Vitalik Buterin](https://ethereumtv.co/talks/ethereum-roadmap-30min-by-vitalik-buterin?t=1387), 23:07

## New prices for storage

Creating something permanent on Ethereum will cost more. The new price aims for the network's stored data to grow by about 120 GiB a year at a gas limit of 150 million, or 160 GiB at 200 million.[^state] In practice:

- An ordinary ETH payment to an existing account still uses 21,000 gas.
- A payment to an address that has never been used costs about ten times as much, because it creates a new account. If the sender allows too little gas, the payment fails and the fee is still lost.[^org]
- Deploying contracts and writing new storage cost more. Contracts that assume old gas prices may stop working as intended.[^impact]

A higher gas figure does not automatically mean a higher fee. The fee also depends on the gas price, which may fall if blocks have more room. That depends on demand.

The new prices are also what delayed the upgrade. In October 2026, researchers found that the new rules could break safety assumptions in some contracts that are already live. Core developers postponed the Hoodi test, reviewed the risk and contacted projects that might be affected,[^invariants] then decided to continue without changing the gas rules.[^ef] Not every contract could be checked, so the Ethereum Foundation has asked all teams to review their own.[^invariants]

## How big will blocks get?

Core developers agreed on a gas limit of 200 million for Glamsterdam, up from 60 million.[^call243] The limit is not part of the upgrade's rules. Validators choose it. Their software is meant to suggest the new value once the upgrade is active, but not every client did so on the Sepolia test network, and the limit climbs gradually from block to block.[^limit][^testnets]

## What was left out

FOCIL, a rule that would make it harder to keep a transaction out of a block, was debated at length and left out.[^call170] A speaker from Lido, a large staking protocol, could accept ePBS without it for now, but wanted FOCIL in the very next upgrade.

> “So, for me, it's kind of concerning to have ePBS without [FOCIL]. It's fine to have it in two separate forks, but in two adjacent forks.”
>
> Dima Gusakov, [All Core Devs - Consensus #170](https://ethereumtv.co/talks/all-core-devs-consensus-170?t=1339), 22:19

In December 2026 core developers also declined FOCIL for Hegotá, the upgrade after this one.[^call193] The [Glamsterdam argument map](https://ethereumtv.co/maps/glamsterdam) follows the debate around ePBS.

## What you need to do

- **If you hold or use ETH:** nothing. There is no new token and nothing to convert. Anyone who asks you to upgrade your ETH is trying to steal it.[^org]
- **If you run a node or a validator:** update both your execution client and your consensus client before 26 January. A temporary safety rule for validators starts earlier, on 7 January, so install the consensus client release that includes it before then.[^slashings] Check your gas limit setting and any builder software too.[^ef]
- **If you build contracts or wallets:** search your code for fixed gas amounts, test on Sepolia or Hoodi,[^ef] and look your contracts up in the Ethereum Foundation's impact tool.[^impact] Then check them against its list of eight assumptions that will no longer hold, because the tool may not catch every case.[^invariants]

## Where the name comes from

Each upgrade has two halves with two names. The execution half takes the name of a city that hosted Devcon or Devconnect, here Amsterdam. The consensus half takes the name of a star, here Gloas. Put together, they make Glamsterdam.[^ef]

## Every change in the upgrade

### Headline features

The two changes the upgrade is built around.

- [EIP-7732](../eips/eip-7732.md), Enshrined proposer-builder separation: Splits each block in two, so nodes have most of the slot to check its transactions.
- [EIP-7928](../eips/eip-7928.md), Block-level access lists: Every block says which accounts and storage it touches, so nodes can work on it in parallel.

### What things cost

New gas prices that follow the real work a node does.

- [EIP-8037](../eips/eip-8037.md), State creation gas cost increase: New accounts, storage and contracts cost more, because every node keeps them forever.
- [EIP-8038](../eips/eip-8038.md), State-access gas cost update: Looking up accounts and changing stored data cost more, in line with how slow that has become.
- [EIP-2780](../eips/eip-2780.md), Resource-based intrinsic transaction gas: A plain ETH payment stays at 21,000 gas. Paying a brand new address costs about ten times that.
- [EIP-7976](../eips/eip-7976.md), Increase calldata floor cost: Raises the lowest price for transaction data, to limit how large a block can get.
- [EIP-7981](../eips/eip-7981.md), Increase access list cost: Closes a cheaper way to push the same data into a block.
- [EIP-7778](../eips/eip-7778.md), Block gas accounting without refunds: Refunds no longer let a block do more work than its limit.

### For developers

Long-standing requests from people who write contracts.

- [EIP-7954](../eips/eip-7954.md), Increase maximum contract size: The limit rises from 24 KiB to 64 KiB.
- [EIP-8024](../eips/eip-8024.md), SWAPN, DUPN and EXCHANGE: Lets compilers reach values deeper than the 16 or 17 they can use today.
- [EIP-7708](../eips/eip-7708.md), ETH transfers emit a log: Sending ETH leaves the same kind of record as sending a token.
- [EIP-7997](../eips/eip-7997.md), Deterministic factory contract: Makes it easier to deploy a contract at the same address on every chain.
- [EIP-7843](../eips/eip-7843.md), SLOTNUM opcode: Contracts can read the slot number instead of assuming 12-second blocks.
- [EIP-8246](../eips/eip-8246.md), Remove SELFDESTRUCT burn: Closes the last case where destroying a contract also destroys ETH.

### For staking

Changes to how validators and builders join, leave and are chosen.

- [EIP-8061](../eips/eip-8061.md), Increase exit and consolidation churn: Lets several times more ETH leave per day, so queues to leave get shorter.
- [EIP-8045](../eips/eip-8045.md), Exclude slashed validators from proposing: A slashed validator is left out of future schedules, instead of missing its turn because its block is rejected.
- [EIP-8282](../eips/eip-8282.md), Builder execution requests: Gives block builders their own way to stake and to leave.
- [EIP-7688](../eips/eip-7688.md), Forward compatible consensus data structures: Together with EIP-7495 and EIP-7916, keeps proofs about the consensus layer working when its data changes in later upgrades. Existing proof checkers need one update now.

## Watch it explained

- [Glamsterdam for App Developers: What Ethereum's Next Fork Changes for You](https://ethereumtv.co/talks/glamsterdam-app-developers-what-ethereums-next-fork-kothari?t=282), 4:42. The most useful talk if you build apps: what gets better, what breaks and what to check.
- [From MEV-Boost to ePBS: The Protocolization of Proposer-Builder Separation](https://ethereumtv.co/talks/mev-boost-epbs-protocolization-proposer-builder-tsao?t=206), 3:26. How a slot works today and how ePBS changes it, drawn step by step.
- [All Core Devs - Execution #248](https://ethereumtv.co/talks/all-core-devs-execution-248?t=561), 9:21. A security team uses a simplified example to show how the new gas rules could make some live contracts exploitable. On this call the Hoodi test was postponed.

## Timeline

- **14 August 2025: Headline features chosen.** Block-level access lists join ePBS, which had been picked a week earlier.[^call218]
- **27 November 2025: FOCIL is left out.** Core developers decide not to include the anti-censorship proposal in this upgrade.[^call170]
- **6 October 2026: Live on Sepolia.** The first long-lived public test network upgrades.[^meta]
- **22 October 2026: Hoodi is postponed.** Researchers show that the new gas rules could expose some existing contracts. Core developers stop to investigate.[^call248]
- **26 November 2026: Going ahead unchanged.** After the review, the upgrade continues without any change to the new gas rules.[^call192]
- **15 December 2026: Live on Hoodi.** The second long-lived public test network upgrades.[^ef]
- **7 January 2027: A safety rule starts early.** Nodes with up-to-date software stop accepting attester slashings, one kind of validator penalty, until a later upgrade.[^slashings]
- **26 January 2027: Planned for mainnet.** Epoch 505,600, at 14:40 UTC.[^config]

[^call248]: [All Core Devs Execution call 248](https://forkcast.org/calls/acde/248/), Forkcast
[^call251]: [All Core Devs Execution call 251](https://forkcast.org/calls/acde/251/), Forkcast
[^invariants]: [EIP-8037/EIP-8038 Glamsterdam](https://blog.ethereum.org/2026/11/06/glamsterdam-8037-8038), Ethereum Foundation
[^testnets]: [Glamsterdam Testnet Announcement](https://blog.ethereum.org/2026/09/17/glamsterdam-testnet-announcement), Ethereum Foundation
[^slashings]: [EIP-8560: Temporarily Disable Attester Slashings](https://eips.ethereum.org/EIPS/eip-8560), Ethereum Improvement Proposals
[^call192]: [All Core Devs Consensus call 192](https://forkcast.org/calls/acdc/192/), Forkcast
[^call193]: [All Core Devs Consensus call 193](https://forkcast.org/calls/acdc/193/), Forkcast
[^meta]: [EIP-7773: Glamsterdam network upgrade](https://eips.ethereum.org/EIPS/eip-7773), Ethereum Improvement Proposals
[^config]: [Mainnet configuration, version 1.7.0](https://github.com/ethereum/consensus-specs/blob/v1.7.0/configs/mainnet.yaml), ethereum/consensus-specs
[^ef]: [Glamsterdam Hoodi Testnet Reschedule](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule), Ethereum Foundation
[^impact]: [Glamsterdam Repricing Impact for Smart Contract Developers](https://blog.ethereum.org/2026/08/24/glamsterdam-repricing-testing), Ethereum Foundation
[^org]: [Glamsterdam](https://ethereum.org/roadmap/glamsterdam/), ethereum.org
[^epbs]: [EIP-7732: Enshrined Proposer-Builder Separation](https://eips.ethereum.org/EIPS/eip-7732), Ethereum Improvement Proposals
[^bal]: [EIP-7928: Block-Level Access Lists](https://eips.ethereum.org/EIPS/eip-7928), Ethereum Improvement Proposals
[^state]: [EIP-8037: State Creation Gas Cost Increase](https://eips.ethereum.org/EIPS/eip-8037), Ethereum Improvement Proposals
[^limit]: [EIP-8261: Gas Limit Schedule](https://eips.ethereum.org/EIPS/eip-8261), Ethereum Improvement Proposals
[^call218]: [All Core Devs Execution call 218](https://forkcast.org/calls/acde/218/), Forkcast
[^call170]: [All Core Devs Consensus call 170](https://forkcast.org/calls/acdc/170/), Forkcast
[^call243]: [All Core Devs Execution call 243](https://forkcast.org/calls/acde/243/), Forkcast
