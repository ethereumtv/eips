# Shapella: Staked ETH can come back out

Shapella made Ethereum's staking complete. For the first time, validators could take out their rewards and their deposit. It also brought four small improvements for contracts.

**Live on mainnet.** Active since 12 April 2023.[^hist][^ef]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/shapella), with every recording

## Why this upgrade

Since late 2020 people could deposit 32 ETH and run a validator. There was no way back. The Merge had deliberately left withdrawals out, to keep that change as small as possible. So those who had staked first waited more than two years.

> “What this upgrade primarily does is completes the circle.”
>
> Danny Ryan, [Shanghai/Capella Community Call #1](https://ethereumtv.co/talks/shanghai-capella-community-call-1?t=501), 8:21

## How withdrawals work

With [EIP-4895](../eips/eip-4895.md) the network goes through all validators one after another. It pays out whatever is due, up to 16 payouts per block. Nobody has to send a transaction, and there is no fee.[^wd]

|  | Partial withdrawal | Full withdrawal |
| --- | --- | --- |
| What comes out | Rewards above the validator's limit | The whole balance |
| The validator | Keeps running | Stops for good |
| You have to | Name an address once | Ask to exit, then wait in a queue |

*Two ways out for staked ETH.*

In early 2023, before the upgrade, Christine Kim explained it like this:

> “Every single validator will have their [...] rewards withdrawn automatically. This is not something that validators need to opt into.”
>
> Christine Kim, [Staked ETH Withdrawals: A Step-By-Step Overview](https://ethereumtv.co/talks/staked-eth-withdrawals-step-by-step-overview-kim?t=390), 6:30

Today there is a choice. Since [Pectra](pectra.md), a validator of the newest type keeps its rewards and earns on them, up to 2,048 ETH.[^wd]

The one condition is an Ethereum address to pay to. Those who had staked early with a different kind of key had to name one first.[^wd]

## What else was in it

The other changes are for developers. `PUSH0` makes contracts a little shorter. Paying the maker of a block directly became cheaper. A contract can choose to pay only if everything else has worked, so a failed attempt costs less.[^e3651] The code that creates a contract got a size limit, which protects nodes from expensive tricks.[^e3860] And developers were warned that `SELFDESTRUCT` would lose its power, which happened a year later in [Dencun](dencun.md) with [EIP-6780](../eips/eip-6780.md).

## What was left out

Blobs, the cheaper data space for layer 2 networks, were also considered for this upgrade. So was EOF, a new format for contract code. Core developers did not want to delay withdrawals for them. Blobs came with the next upgrade, and [EOF](../eips/eip-7692.md) never did.

## What it means for you today

- **If you stake at home:** check that your validator's withdrawal credentials name an address. If they begin with `0x00`, nothing is paid out. With `0x01`, rewards come out by themselves. With `0x02`, they stay in up to 2,048 ETH unless you ask for them.[^wd]
- **If you stake through a pool:** the pool uses the same mechanism. Its own rules decide how fast you get your ETH.
- **If you deploy contracts:** a contract with `PUSH0` fails on a network that does not support it. Choose an older target in your compiler for such networks.

## Where the name comes from

Shanghai hosted Devcon 2. Capella is a bright star. The first gives its name to the execution half, the second to the consensus half.[^ef]

## Every change in the upgrade

### The main feature

What everyone was waiting for.

- [EIP-4895](../eips/eip-4895.md), Beacon chain push withdrawals: Rewards and full balances move from validators to ordinary addresses, without a transaction.

### For developers

Four small changes for people who write contracts and tools.

- [EIP-3651](https://eips.ethereum.org/EIPS/eip-3651), Warm COINBASE: Contracts can pay the maker of the block directly for less gas.
- [EIP-3855](https://eips.ethereum.org/EIPS/eip-3855), PUSH0: An instruction for the number zero, which contracts use all the time.
- [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860), Limit and meter initcode: Puts a ceiling on the code that creates a contract, and a small price on its size.
- [EIP-6049](https://eips.ethereum.org/EIPS/eip-6049), Deprecate SELFDESTRUCT: A warning that the instruction will change. Dencun carried it out.

## Watch it explained

- [Staked ETH Withdrawals: A Step-By-Step Overview](https://ethereumtv.co/talks/staked-eth-withdrawals-step-by-step-overview-kim?t=177), 2:57. A clear walk through both kinds of withdrawal and the queues, from February 2023.
- [Shanghai-Capella: ETH Staking Withdrawals with Tim Beiko, Justin Drake, and Anthony Sassano](https://ethereumtv.co/talks/shanghai-capella-eth-staking-withdrawals-tim-beiko-bankless?t=599), 9:59. A long conversation on the day of the upgrade.
- [PEEPanEIP #97 - Shapella Testing & Tooling with Parithosh J. & Mario V.](https://ethereumtv.co/talks/peepaneip-97-shapella-testing-tooling-parithosh-j-mario-v?t=1685), 28:05. The people who tested it show how they rehearse an upgrade.

## Timeline

- **14 March 2023: Rehearsal on Goerli.** The last big public test network makes the change.[^goerli]
- **12 April 2023: Live on mainnet.** At 22:27 UTC, epoch 194,048.[^ef]

[^ef]: [Mainnet Shapella Announcement](https://blog.ethereum.org/2023/03/28/shapella-mainnet-announcement), Ethereum Foundation
[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^wd]: [Staking withdrawals](https://ethereum.org/staking/withdrawals/), ethereum.org
[^goerli]: [Goerli Shapella Announcement](https://blog.ethereum.org/2023/03/08/goerli-shapella-announcement), Ethereum Foundation
[^e3651]: [EIP-3651: Warm COINBASE](https://eips.ethereum.org/EIPS/eip-3651), Ethereum Improvement Proposals
[^e3860]: [EIP-3860: Limit and meter initcode](https://eips.ethereum.org/EIPS/eip-3860), Ethereum Improvement Proposals
