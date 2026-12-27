# Constantinople: Cancelled a day before the start, then delivered

Shortly before Constantinople was to go live, a security firm found a danger to existing contracts. The upgrade was stopped, repaired and activated six weeks later.

**Live on mainnet.** Active since 28 February 2019, together with Petersburg.[^hist][^meta]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/constantinople), with every recording

## The day of the cancellation

One of the planned changes, [EIP-1283](https://eips.ethereum.org/EIPS/eip-1283), made it cheaper to change a stored value several times in the same transaction. That seemed harmless.

On 15 January 2019, the security firm ChainSecurity pointed out a side effect. Many contracts send ETH with only a very small amount of gas, 2,300 units. They relied on the fact that nobody could do any harm with so little. With the lower price, that was no longer true. A receiver could have written something and thereby confused the sender's books.[^alert]

No contract was known to be affected. But nobody could rule it out, and there was hardly more than a day left. The developers stopped the upgrade.[^alert]

1. **15 January.** ChainSecurity reports the danger. The start is only about a day away
2. **The same day.** Developers decide to stop. New versions of the clients come out, and node operators install them
3. **18 January.** On the next call, they agree on a second upgrade that switches the change off again
4. **28 February.** Constantinople and Petersburg start in the same block

*Six weeks at the beginning of 2019.*

> “Just because something has advanced to a certain point does not mean it's inevitable. Things can change.”
>
> Danno Ferrin, [Ethereum Hard Forks](https://ethereumtv.co/talks/ethereum-hard-forks-ferrin?t=1233), 20:33

## Why there are two names

On test networks, Constantinople was already running, including the dangerous change. It could not simply be removed there. So a second upgrade was created that does nothing but switch it off: *Petersburg*. On mainnet, both start in the same block. The dangerous rule was never in force there.[^ef]

The idea itself came back in a safer form with [Istanbul](istanbul.md).

## What remained

**An address before the contract.** With `CREATE2`, you can calculate at which address a contract will be created.[^e1014] Smart accounts live off this: they can show you an address and receive money before they exist.

**Less new ETH.** The reward per block fell from 3 to 2 ETH, and the difficulty bomb was postponed again.[^e1234]

## The lesson

A cheaper price can be just as dangerous as a higher one. Since then, developers have paid close attention to old contracts that rely on what an operation costs.

## What you need to do

Nothing. If you write contracts: do not rely on a small amount of gas to protect you. Update your own records first, then send.

## Every change in the upgrade

### What came

Four changes.

- [EIP-145](https://eips.ethereum.org/EIPS/eip-145), Bitwise shifting instructions: Frequent calculations become much cheaper.
- [EIP-1014](https://eips.ethereum.org/EIPS/eip-1014), Skinny CREATE2: The address of a contract can be known before it exists.
- [EIP-1052](https://eips.ethereum.org/EIPS/eip-1052), EXTCODEHASH: A contract can quickly check which code another one has.
- [EIP-1234](https://eips.ethereum.org/EIPS/eip-1234), Difficulty bomb delay and reward reduction: 2 instead of 3 ETH per block.

### What was taken out

The reason for the delay.

- [EIP-1283](https://eips.ethereum.org/EIPS/eip-1283), Net gas metering: Made repeated writing cheaper, too cheap for some old contracts.

## Watch it explained

- [Ethereum Hard Forks](https://ethereumtv.co/talks/ethereum-hard-forks-ferrin?t=1219), 20:19. How a hard fork is cancelled within 24 hours.
- [All Core Devs - Execution #53](https://ethereumtv.co/talks/all-core-devs-execution-53?t=1900), 31:40. The call three days later: how do you repair an upgrade that is already running on test networks?

## Timeline

- **15 January 2019: Stopped.** The Ethereum Foundation announces the postponement.[^alert]
- **28 February 2019: Constantinople and Petersburg.** Both are activated at block 7,280,000.[^hist]

[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^meta]: [EIP-1716: Hardfork Meta: Petersburg](https://eips.ethereum.org/EIPS/eip-1716), Ethereum Improvement Proposals
[^alert]: [Security Alert: Ethereum Constantinople Postponement](https://blog.ethereum.org/2019/01/15/security-alert-ethereum-constantinople-postponement), Ethereum Foundation
[^ef]: [Ethereum Constantinople/St. Petersburg Upgrade Announcement](https://blog.ethereum.org/2019/02/22/ethereum-constantinople-st-petersburg-upgrade-announcement), Ethereum Foundation
[^e1014]: [EIP-1014: Skinny CREATE2](https://eips.ethereum.org/EIPS/eip-1014), Ethereum Improvement Proposals
[^e1234]: [EIP-1234: Constantinople Difficulty Bomb Delay and Block Reward Adjustment](https://eips.ethereum.org/EIPS/eip-1234), Ethereum Improvement Proposals
