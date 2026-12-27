# Berlin: Higher prices for reading, and room for new transactions

Berlin made it more expensive to read data for the first time, to protect the network from attacks. It also laid the groundwork for every new kind of transaction since.

**Live on mainnet.** Active since 15 April 2021.[^hist][^ef]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/berlin), with every recording

## Why this upgrade

The attacks of 2016 had shown what happens when reading is too cheap ([Spurious Dragon](spurious-dragon.md)). Prices had been raised twice since then. But the amount of data kept growing, and calculations showed that an attacker could still build blocks that would keep nodes busy for a long time.[^e2929]

## Cold and warm

Berlin makes a distinction that did not exist before. The *first* access to an account or a value is really laborious, because the node has to look on the disk. After that, it has the value in memory.

Since [EIP-2929](https://eips.ethereum.org/EIPS/eip-2929), the first access has been called *cold* and costs 2,100 gas for a value or 2,600 for an account. Every further one in the same transaction is *warm* and costs 100.[^e2929]

**Before Berlin**

|  |  |
| --- | --- |
| First time | 800 gas |
| Second time | 800 gas |
| Third time | 800 gas |
| Total | 2,400 gas |

**Since Berlin**

|  |  |
| --- | --- |
| First time (cold) | 2,100 gas |
| Second time (warm) | 100 gas |
| Third time (warm) | 100 gas |
| Total | 2,300 gas |

*A contract reads the same stored value three times.*

A simple contract that reads many different values became more expensive. One that comes back to the same ones became cheaper. In order not to block old contracts for good, a transaction can also pay for accesses in advance ([EIP-2930](../eips/eip-2930.md)).

## The invisible groundwork

The most far-reaching change was the least noticeable. [EIP-2718](../eips/eip-2718.md) gives every new kind of transaction a number. Four months later, [London](london.md) already used it for the new fee system. Later came transactions with blobs and with code for ordinary accounts.

## Tested until it broke

For Berlin, developers set up test networks that were only meant to last a short time. They were called YOLO.

> “We want to break it in something that we're never going to use again before we break into something that's going to stand up long term.”
>
> Danno Ferrin, [Ethereum Hard Forks](https://ethereumtv.co/talks/ethereum-hard-forks-ferrin?t=983), 16:23

The same principle applies today under the name *devnet*. The way to an upgrade leads through a series of short-lived networks before the public ones follow.

## What you need to do

Nothing. If you write contracts: read a value once and remember it, instead of asking for it again. And bear in mind that [Glamsterdam](glamsterdam.md) changes prices again: the first access to an account and writing become more expensive, while reading a stored value stays as it is ([EIP-8038](../eips/eip-8038.md)).

## Every change in the upgrade

### Transactions

A form into which new kinds fit.

- [EIP-2718](../eips/eip-2718.md), Typed Transaction Envelope: A number in front says what kind of transaction it is.
- [EIP-2930](../eips/eip-2930.md), Optional access lists: A transaction can say in advance what it will read.

### Prices

Closer to the actual work.

- [EIP-2929](https://eips.ethereum.org/EIPS/eip-2929), Gas cost increases for state access opcodes: The first access costs much more, every further one less.
- [EIP-2565](https://eips.ethereum.org/EIPS/eip-2565), ModExp Gas Cost: Calculations with very large numbers become cheaper.

## Watch it explained

- [Ethereum Hard Forks](https://ethereumtv.co/talks/ethereum-hard-forks-ferrin?t=971), 16:11. How Berlin was tested on networks with the name YOLO, "you only live once".
- [All Core Devs - Execution #98](https://ethereumtv.co/talks/all-core-devs-execution-98?t=4526), 1:15:26. Why higher prices and access lists belong together.
- [All Core Devs - Execution #101](https://ethereumtv.co/talks/all-core-devs-execution-101?t=630), 10:30. The core developers weigh what should go in.

## Timeline

- **10 March 2021: First public test network.** Ropsten changes over.[^ef]
- **15 April 2021: Berlin.** Mainnet follows at block 12,244,000.[^hist]

[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^ef]: [Ethereum Berlin Upgrade Announcement](https://blog.ethereum.org/2021/03/08/ethereum-berlin-upgrade-announcement), Ethereum Foundation
[^e2929]: [EIP-2929: Gas cost increases for state access opcodes](https://eips.ethereum.org/EIPS/eip-2929), Ethereum Improvement Proposals
