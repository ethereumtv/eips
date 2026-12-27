# Byzantium: The upgrade that brought zero-knowledge proofs

Byzantium taught Ethereum the mathematics behind private transactions and ZK rollups. It also made contracts safer and gave miners less new ETH.

**Live on mainnet.** Active since 16 October 2017.[^hist][^meta]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/byzantium), with every recording

## Why this upgrade

In 2017, Ethereum had a plan for its next major stage, *Metropolis*. It came in two steps: Byzantium and, later, [Constantinople](constantinople.md).[^ef]

## Proofs that reveal nothing

With a *zero-knowledge proof* you can show that something is true without saying why. For example: "I am entitled to this payment", without revealing who you are. Checking such a proof takes special calculations. As ordinary contract code, they would have cost far too much gas.

Byzantium built them in as ready-made functions.[^ef] At the time, people were thinking mainly of privacy.

> “The main theme of the Byzantium hard fork is adding in this kind of strong cryptography that makes powerful privacy-preserving applications possible.”
>
> Vitalik Buterin, [Ethereum in 25 Minutes, Version MMXVII](https://ethereumtv.co/talks/ethereum-25-minutes-version-mmxvii-buterin?t=1382), 23:02

The greater effect came years later. Many ZK rollups, layer 2 networks that prove thousands of transactions at once, use the same functions to this day.

## Contracts with better manners

Before this upgrade, a failed transaction used up all of its gas. The new instruction `REVERT` stops, undoes everything and returns the rest.[^e140]

|  | Before Byzantium | Since Byzantium |
| --- | --- | --- |
| Gas left over | All gone | You get it back |
| Reason | None given | The contract can state one |
| The receipt says | Nothing clear | Failed |

*A transaction fails, for example because a sale has already ended.*

Just as useful was a call that is not allowed to change anything (`STATICCALL`).[^e214] It protects against a contract doing something unexpected when it is only being asked a question.

## Less new ETH

Miners received 3 instead of 5 ETH per block. At the same time, the *difficulty bomb* was postponed by about a year and a half.[^e649] That is a mechanism that made mining harder and harder so that nobody could put off the planned move to staking forever. It had already begun to slow down the blocks.

## What you need to do

Nothing. All of this has been part of Ethereum since 2017. If you write contracts, you use `REVERT` every day, in Solidity as `require` and `revert`.

## Every change in the upgrade

### New mathematics

Built-in functions that would be far too expensive as ordinary code.

- [EIP-196](https://eips.ethereum.org/EIPS/eip-196), Elliptic curve addition and multiplication: One half of the tools for zero-knowledge proofs.
- [EIP-197](https://eips.ethereum.org/EIPS/eip-197), Pairing checks: The other half.
- [EIP-198](https://eips.ethereum.org/EIPS/eip-198), Big integer modular exponentiation: Makes it possible to check RSA signatures, for example.

### Better contracts

Errors and calls become easier to control.

- [EIP-140](https://eips.ethereum.org/EIPS/eip-140), REVERT instruction: A contract can stop and give back the gas that is left over.
- [EIP-211](https://eips.ethereum.org/EIPS/eip-211), RETURNDATASIZE and RETURNDATACOPY: Answers of any length can be read.
- [EIP-214](https://eips.ethereum.org/EIPS/eip-214), STATICCALL: A call that is guaranteed to change nothing.
- [EIP-658](https://eips.ethereum.org/EIPS/eip-658), Transaction status in receipts: The receipt says whether a transaction succeeded.

### Mining

Pace and reward.

- [EIP-100](https://eips.ethereum.org/EIPS/eip-100), Difficulty adjustment including uncles: Makes the creation of new ETH more predictable.
- [EIP-649](https://eips.ethereum.org/EIPS/eip-649), Difficulty bomb delay and reward reduction: 3 instead of 5 ETH per block.

## Watch it explained

- [Ethereum in 25 Minutes, Version MMXVII](https://ethereumtv.co/talks/ethereum-25-minutes-version-mmxvii-buterin?t=1273), 21:13. Vitalik Buterin explains the new features two weeks after the upgrade.
- [All Core Devs - Execution #25](https://ethereumtv.co/talks/all-core-devs-execution-25?t=1430), 23:50. The core developers look for a date, in September 2017.
- [All Core Devs - Execution #28](https://ethereumtv.co/talks/all-core-devs-execution-28?t=591), 9:51. Looking back: what should be done better next time?

## Timeline

- **19 September 2017: On the test network.** Byzantium is activated on Ropsten.[^ef]
- **16 October 2017: Byzantium.** Mainnet changes over at block 4,370,000.[^hist]

[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^meta]: [EIP-609: Hardfork Meta: Byzantium](https://eips.ethereum.org/EIPS/eip-609), Ethereum Improvement Proposals
[^ef]: [Byzantium HF Announcement](https://blog.ethereum.org/2017/10/12/byzantium-hf-announcement), Ethereum Foundation
[^e140]: [EIP-140: REVERT instruction](https://eips.ethereum.org/EIPS/eip-140), Ethereum Improvement Proposals
[^e214]: [EIP-214: New opcode STATICCALL](https://eips.ethereum.org/EIPS/eip-214), Ethereum Improvement Proposals
[^e649]: [EIP-649: Metropolis Difficulty Bomb Delay and Block Reward Reduction](https://eips.ethereum.org/EIPS/eip-649), Ethereum Improvement Proposals
