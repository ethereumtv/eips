# Spurious Dragon: The repair after the attacks of 2016

In September 2016 somebody began to paralyse Ethereum by abusing prices that were too low. Two upgrades in five weeks stopped it: Tangerine Whistle, then Spurious Dragon.

**Live on mainnet.** Active since 22 November 2016. Tangerine Whistle came five weeks earlier, on 18 October.[^hist][^meta]
Checked on 27 December 2026.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/spurious-dragon), with every recording

## Why this upgrade

Every instruction on Ethereum has a price, so that nobody can burden the network for nothing. In 2016 some of these prices were wrong. The attacker found instructions that cost very little but gave the nodes a lot of work.

One of them asked how large a contract is. For the answer, a node had to look on the disk. The attacker had this done about 50,000 times per block.[^dos] Nodes could hardly keep up, and transactions had to wait a long time.

At that moment, the developers were in Shanghai for the annual conference Devcon. That is why these events are often called the *Shanghai attacks*.

1. **18 September 2016.** The attack begins. A cheap instruction makes nodes read from disk over and over again
2. **October.** The attacker changes tactics and creates millions of empty accounts
3. **18 October.** Tangerine Whistle raises the prices
4. **22 November.** Spurious Dragon allows the empty accounts to be removed

*Attack and repair.*

## The two answers

**Tangerine Whistle** came first and contained only what was urgent. [EIP-150](https://eips.ethereum.org/EIPS/eip-150) made reading from disk more expensive.

**Spurious Dragon** cleaned up. The attacker had also created millions of accounts with nothing in them. Each one took up space in every node.

> “Even though there was nothing in those accounts, the state kept up with them.”
>
> Hudson Jameson, [The 2016 Shanghai Attacks: History and Technical Deep Dive](https://ethereumtv.co/talks/2016-shanghai-attacks-history-technical-deep-dive-jameson?t=957), 15:57

Since [EIP-161](https://eips.ethereum.org/EIPS/eip-161), such an account disappears as soon as a transaction touches it. After the upgrade, people did this deliberately to clear them away. The last ones were removed in early 2022.[^e7523]

> “The process of writing, testing and coordinating these EIPs was done actually fairly quickly under the circumstances.”
>
> Hudson Jameson, [The 2016 Shanghai Attacks: History and Technical Deep Dive](https://ethereumtv.co/talks/2016-shanghai-attacks-history-technical-deep-dive-jameson?t=1082), 18:02

## What still applies today

- **Prices are measured.** Developers have checked and corrected them again and again since then. The [Glamsterdam](glamsterdam.md) upgrade does the same on a large scale.
- **Contracts have a maximum size.** The 24 kilobytes from this upgrade still apply.[^ef] Glamsterdam is set to raise the limit ([EIP-7954](../eips/eip-7954.md)).
- **Transactions can be tied to one network.** This protection has nothing to do with the attack. It was needed because Ethereum Classic had split off in July ([EIP-155](../eips/eip-155.md)).

## What you need to do

Nothing. It is worth knowing because many rules that seem arbitrary today have their reason here.

## Every change in the upgrade

### Tangerine Whistle, 18 October 2016

The urgent part: raise the prices the attacker was abusing.

- [EIP-150](https://eips.ethereum.org/EIPS/eip-150), Gas cost changes for IO-heavy operations: Reading from disk becomes several times more expensive.

### Spurious Dragon, 22 November 2016

The clean-up, and protection against further tricks.

- [EIP-155](../eips/eip-155.md), Simple replay attack protection: A transaction counts on one network only.
- [EIP-160](https://eips.ethereum.org/EIPS/eip-160), EXP cost increase: Calculating powers costs what it takes.
- [EIP-161](https://eips.ethereum.org/EIPS/eip-161), State trie clearing: Empty accounts disappear when somebody touches them.
- [EIP-170](https://eips.ethereum.org/EIPS/eip-170), Contract code size limit: A contract may have at most 24 KB of code.

## Watch it explained

- [The 2016 Shanghai Attacks: History and Technical Deep Dive](https://ethereumtv.co/talks/2016-shanghai-attacks-history-technical-deep-dive-jameson?t=2), 0:02. The whole story, told by somebody who coordinated the response.
- [Protecting The Baselayer - from Shanghai to Osaka](https://ethereumtv.co/talks/protecting-baselayer-shanghai-osaka-swende?t=941), 15:41. A security expert on the attacks and on the chain split that followed from the repair.
- [Remember When Ethereum Almost Ended? w/ Hudson Jameson](https://ethereumtv.co/talks/remember-when-ethereum-almost-ended-w-hudson-strange-water?t=2431), 40:31. What those weeks were like for the people involved.

## Timeline

- **18 September 2016: The attack begins.** Blocks take much longer to process.[^faq]
- **18 October 2016: Tangerine Whistle.** The higher prices apply from block 2,463,000.[^hist]
- **22 November 2016: Spurious Dragon.** The second part is activated at block 2,675,000.[^hist]

[^hist]: [Timeline of all Ethereum forks](https://ethereum.org/ethereum-forks/), ethereum.org
[^meta]: [EIP-607: Hardfork Meta: Spurious Dragon](https://eips.ethereum.org/EIPS/eip-607), Ethereum Improvement Proposals
[^ef]: [Hard Fork No. 4: Spurious Dragon](https://blog.ethereum.org/2016/11/18/hard-fork-no-4-spurious-dragon), Ethereum Foundation
[^faq]: [FAQ: Upcoming Ethereum Hard Fork](https://blog.ethereum.org/2016/10/18/faq-upcoming-ethereum-hard-fork), Ethereum Foundation
[^dos]: [The Ethereum network is currently undergoing a DoS attack](https://blog.ethereum.org/2016/09/22/ethereum-network-currently-undergoing-dos-attack), Ethereum Foundation
[^e7523]: [EIP-7523: Empty accounts deprecation](https://eips.ethereum.org/EIPS/eip-7523), Ethereum Improvement Proposals
