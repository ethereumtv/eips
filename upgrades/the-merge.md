# The Merge: From mining to staking, without stopping the network

With The Merge, Ethereum stopped using miners and let its validators take over. The network kept running, balances stayed the same, and energy use fell by about 99.95%.

**Live on mainnet.** Completed on 15 September 2022.[^orgmerge][^hist]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/the-merge), with every recording

## Why this upgrade

A blockchain needs a rule for who may add the next block. Until 2022, Ethereum used the same one as Bitcoin, *proof of work*. Computers all over the world competed to solve a puzzle, and the winner was allowed to add a block. It was secure, but it burned a lot of electricity on purpose.

*Proof of stake* replaces the electricity with a deposit. Validators lock up ETH and are chosen at random to propose blocks and vote on them. Whoever breaks the rules can lose part of the deposit.

|  | Before The Merge | After The Merge |
| --- | --- | --- |
| Who makes blocks | Miners, by computing work | Validators, chosen at random |
| A new block | About every 13 seconds, irregular | Every 12 seconds, if the validator is online |
| Attack needs | A majority of the computing power | A very large share of the staked ETH, part of which can be destroyed |

*What was different the next day.*

> “It has the ability to recover from 51[%] attacks thanks to slashing, the ability to identify and remove attackers if and when there is an attack.”
>
> Justin Drake, [Did the Merge Make Ethereum 'the Most Secure Blockchain in the World'? - Ep. 397](https://ethereumtv.co/talks/did-merge-make-ethereum-most-secure-blockchain-unchained?t=322), 5:22

Only some attacks are punished automatically, for example voting for two different blocks at once. Others, such as leaving out transactions on purpose, would need the community to step in.

## How the switch worked

The new system had been running since December 2020 as a separate chain, the *Beacon Chain*. It had validators and votes, but no transactions of users.[^orgmerge] The Merge joined the two. The old chain gave up its miners and took its instructions from the Beacon Chain from then on.

1. **December 2020.** The Beacon Chain starts next to Ethereum. Validators agree on blocks that carry no transactions yet.
2. **6 September 2022.** The Bellatrix upgrade prepares the Beacon Chain.
3. **A finish line for miners.** The switch is tied to an amount of total mining work, not to a date.
4. **15 September 2022.** The line is crossed. The next block comes from a validator.

*How the network changed over while it was running.*

Accounts, contracts and history were carried over unchanged. Nobody had to move anything.

> “We've rearranged the road map so that the merge is done in this very minimalistic and [...] simple way.”
>
> Vitalik Buterin, ['What Happens After the Merge' - Vitalik Buterin](https://ethereumtv.co/talks/what-happens-after-merge-vitalik-buterin?t=224), 3:44

To keep the risk low, other plans were left out, even the possibility to withdraw staked ETH.[^ef] That followed seven months later with [Shapella](shapella.md).

## What it changed

- **Energy:** the network's consumption fell by about 99.95%.[^orgmerge]
- **New ETH:** much less is created, because validators do not have to cover electricity bills. The [map about issuing ETH](https://ethereumtv.co/maps/issuance) follows the debate since then.
- **Nodes:** a full node now consists of two programs, one for transactions and one for the agreement between validators.[^ef]
- **Final blocks:** after two rounds of votes, usually about 13 minutes, a block counts as final. Reversing it would cost an attacker at least a third of all staked ETH.

## What it did not change

Transactions did not become cheaper or noticeably faster. Fees depend on how much room there is in the blocks, and The Merge barely changed that. Blocks arrive about 10% more often than before.[^orgmerge] The upgrades that made more room came later, starting with [Dencun](dencun.md).

## The people behind it

> “It took many, many, many years of research and dead ends and new specs to come up with not only a specification for the entire Beacon Chain and proof of [stake], but as well as the transition.”
>
> Tim Beiko, [The Heroes of The Merge](https://ethereumtv.co/talks/heroes-merge-beiko?t=137), 2:17

## What it means for you today

- **If you hold ETH:** nothing had to be done, and nothing has to be done now. "ETH2" is not a separate coin. Anyone who offers to convert your ETH is a scammer.
- **If you mined ETH:** that is no longer possible on Ethereum.
- **If you write contracts:** `block.difficulty` now returns a random number. In new code it is called `block.prevrandao`. The value for the current block is already known when your transaction runs, and validators can influence it a little. If money is at stake, close all bets well before the random value exists.[^e4399]

## Every change in the upgrade

### The change itself

Two proposals on the execution side. The consensus side was prepared by the Bellatrix upgrade nine days earlier.

- [EIP-3675](https://eips.ethereum.org/EIPS/eip-3675), Upgrade consensus to proof of stake: Blocks no longer come from miners. Nodes follow the Beacon Chain instead.
- [EIP-4399](https://eips.ethereum.org/EIPS/eip-4399), Supplant DIFFICULTY with PREVRANDAO: Contracts that used to read the mining difficulty now get a random number from the validators.

## Watch it explained

- [Merge Community Call #1](https://ethereumtv.co/talks/merge-community-call-1?t=128), 2:08. The plan, ten months before: how a node changes and what triggers the switch.
- [The Heroes of The Merge](https://ethereumtv.co/talks/heroes-merge-beiko?t=127), 2:07. A short talk about the many teams it took, from Devcon in October 2022.
- [Vitalik Buterin: Ethereum – State of Affairs After the Merge #467](https://ethereumtv.co/talks/vitalik-buterin-ethereum-state-affairs-after-merge-epicenter?t=60), 1:00. Vitalik Buterin one month later, on what the change opened up and which problems remain.

## Timeline

- **1 December 2020: The Beacon Chain starts.** Staking begins on a separate chain.[^hist]
- **24 August 2022: The date comes into view.** After all public test networks have switched, the Ethereum Foundation announces the plan for mainnet.[^ef]
- **6 September 2022: Bellatrix.** The Beacon Chain gets ready.[^hist]
- **15 September 2022: The Merge.** At 06:42 UTC Ethereum gets its first block without miners.[^hist]

[^orgmerge]: [The Merge](https://ethereum.org/roadmap/merge/), ethereum.org
[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^ef]: [Mainnet Merge Announcement](https://blog.ethereum.org/2022/08/24/mainnet-merge-announcement), Ethereum Foundation
[^e4399]: [EIP-4399: Supplant DIFFICULTY opcode with PREVRANDAO](https://eips.ethereum.org/EIPS/eip-4399), Ethereum Improvement Proposals
