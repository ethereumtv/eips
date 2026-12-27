# Hegotá: New keys for accounts, before quantum computers can break the old ones

Hegotá is planned as the upgrade after Glamsterdam. It is meant to let accounts move to signatures that a quantum computer could not forge, and to let validators prepare for the same step.

**In preparation.** It has no confirmed date. The Ethereum Foundation wants it in the first quarter of 2027. Some core developers expect it later. The first test network with both layers started on 14 December 2026.[^org][^pqai][^call250]
Checked on 27 December 2026. This may be out of date after 26 January 2027.

- [Read it on Ethereum TV](https://ethereumtv.co/upgrades/hegota), with every recording

## Why this upgrade

Today every ordinary Ethereum account is protected by the same type of signature. A sufficiently powerful quantum computer could forge it. Nobody has one yet. But progress in breaking codes, partly with the help of AI, has made the question more urgent, and the Ethereum Foundation has made it the first priority of all its teams.[^pqai]

Hegotá is meant to bring the part that concerns accounts. For validators it prepares the change, which is planned for a later upgrade.[^org]

## The main feature

[Frame transactions](../eips/eip-8141.md) split a transaction into steps: check the key, agree who pays, then act. Because the account itself does the checking, it can accept new types of keys. The same design lets apps pay fees and combines several actions into one.

> “The thing that it enables is [...] native gas sponsorships, batch transactions, key rotation, quantum-resistant signatures, and so on.”
>
> Parithosh Jayanthi, [Ethereum's Future: The Strawmap, Glamsterdam & Hegota | Paritosh (Berlin Ethereum Day, June 2026)](https://ethereumtv.co/talks/ethereums-future-strawmap-glamsterdam-hegota-jayanthi?t=515), 8:35

## Leaving the old key behind

A new key only helps if the old one stops working. [EIP-7851](../eips/eip-7851.md) lets an account switch it off. [EIP-8151](../eips/eip-8151.md) takes care of apps that check signatures on their own. It has a downside: some old contracts, such as wallets shared by several owners, could lock out an owner who has moved. A further draft, [EIP-8565](https://eips.ethereum.org/EIPS/eip-8565), is meant to soften that and is being added to the next test network.[^acdt108]

1. **Choose a new key.** Of a type that a quantum computer could not forge
2. **Give the account new rules.** Its code accepts the new key
3. **Test it.** Send something with a frame transaction
4. **Retire the old key.** EIP-7851 switches it off, EIP-8151 makes apps respect that

*How an account could move to a new key after Hegotá.*

## What validators can prepare

Validators use a different type of signature, which has the same weakness. They keep it for now. With [EIP-8483](../eips/eip-8483.md) they will be able to record a new key, so that a later upgrade can switch over. [EIP-8365](../eips/eip-8365.md) stops new validators that could not take part because they have no withdrawal address.

## Why it became smaller

From August 2026 Hegotá was planned with two main features. The other one was [FOCIL](../eips/eip-7805.md), which makes it harder to keep a transaction out of a block. In December its champions withdrew it.

> “Today we have decided to withdraw our support for FOCIL as a headliner for Hegotá.”
>
> Thomas Thiery, [All Core Devs - Execution #250](https://ethereumtv.co/talks/all-core-devs-execution-250?t=505), 8:25

Core developers then declined most of the other candidates, so that the upgrade can be ready sooner.[^call251] The developer test networks follow the same idea: the changes that matter for security come first. Stefan Starflinger of the testing team described the plan for the second one, devnet 1:

> “[For Hegotá] we're gonna try to make the big changes that are important for security now in it, while leaving out smaller changes that we don't necessarily need to ship, but would be nice to ship for the Hegotá devnet 2.”
>
> Stefan Starflinger, [All Core Devs - Execution (ACDE) #251](https://ethereumtv.co/talks/all-core-devs-execution-251?t=2056), 34:16

## When it comes

There is no date. The Ethereum Foundation would like to see Hegotá on mainnet in the first quarter of 2027.[^pqai] On the calls, before the list was cut, some developers called May or June more realistic.[^call250] [Glamsterdam](glamsterdam.md) comes first, on 26 January. The list above can still change during the tests. It follows the latest calls, and the official list may lag a few days behind.[^meta]

## What you need to do

- **If you hold ETH:** nothing is required yet, and there is no need to rush to a new kind of account. Hegotá will not protect your account by itself. You will have to move to a new key later, with a wallet that supports it.[^org] Do not trust anyone who offers this today by message.
- **If you run a validator:** make sure that you control your withdrawal address. If your credentials begin with `0x00`, name an address now. Never set up a new validator with `0x00`: after the upgrade the ETH of such a deposit would be lost.[^e8365]
- **If you build wallets or apps:** follow the public calls, and look for places where your contracts check signatures themselves.
- **If you still use `SELFDESTRUCT`:** core developers want to hear from you now.

## Where the name comes from

Bogotá hosted Devcon 6 and stands for the execution half. Heze is a star and stands for the consensus half.[^org]

## Every change in the upgrade

### The main feature

The change the upgrade is built around.

- [EIP-8141](../eips/eip-8141.md), Frame transaction: A transaction made of steps. Each account can decide which kind of key opens it.

### Leaving old keys behind

What makes a move to a new key complete.

- [EIP-7851](../eips/eip-7851.md), Code-controlled EOA delegation: An account can switch off its original key for good.
- [EIP-8151](../eips/eip-8151.md), Account code restricted ecRecover: Apps no longer accept signatures from a key that has been retired.

### For staking

Preparing validators, and tidying up.

- [EIP-8483](../eips/eip-8483.md), Post-quantum material registration: Validators and builders can register a new key for later.
- [EIP-8365](../eips/eip-8365.md), Disallow new 0x00 validators: New validators must name an address for their ETH.
- [EIP-8015](../eips/eip-8015.md), Remove deposit and eth1data fields: Clears out parts of the old deposit process that Pectra replaced.

### For contracts

Two changes to the instructions that contracts can use.

- [EIP-4758](https://eips.ethereum.org/EIPS/eip-4758), Deactivate SELFDESTRUCT: Contracts can no longer delete themselves at all.
- [EIP-8163](https://eips.ethereum.org/EIPS/eip-8163), Reserve EXTENSION opcode: Keeps one instruction free for other networks. Nothing changes on Ethereum itself.

## Watch it explained

- [Ethereum's Future: The Strawmap, Glamsterdam & Hegota | Paritosh (Berlin Ethereum Day, June 2026)](https://ethereumtv.co/talks/ethereums-future-strawmap-glamsterdam-hegota-jayanthi?t=300), 5:00. A short overview of the coming upgrades, from June 2026. FOCIL was still planned then.
- [PQAI Community Call #1: App and Wallet Impact](https://ethereumtv.co/talks/pqai-community-call-1-app-wallet-impact?t=60), 1:00. The first public call for wallets and apps: what will change and what to prepare.
- [All Core Devs - Execution #250](https://ethereumtv.co/talks/all-core-devs-execution-250?t=487), 8:07. The call on which FOCIL's champions withdrew it, and client teams began to cut the upgrade down.

## Timeline

- **27 August 2026: Frame transactions are scheduled.** They become a fixed part of the upgrade.[^fork8141]
- **8 December 2026: A new priority.** The Ethereum Foundation puts protection against quantum computers and AI-assisted attacks above everything else.[^pqai]
- **10 December 2026: FOCIL is taken out.** Core developers confirm that the anti-censorship feature has to wait.[^call193]
- **14 December 2026: First joint test network.** Clients for both halves of Ethereum try Hegotá together.[^org]
- **17 December 2026: The list gets shorter.** Two proposals about old keys are added, and most other candidates are declined.[^call251]
- **22 December 2026: SELFDESTRUCT is added.** Core developers schedule its removal, and ask affected projects to come forward.[^call194]

[^org]: [Hegotá](https://ethereum.org/roadmap/hegota/), ethereum.org
[^pqai]: [PQAI #2: Cryptographic War Mode](https://blog.ethereum.org/2026/12/08/pqai-2), Ethereum Foundation
[^meta]: [EIP-8081: Hardfork Meta - Hegotá](https://eips.ethereum.org/EIPS/eip-8081), Ethereum Improvement Proposals
[^fork8141]: [EIP-8141 on Forkcast](https://forkcast.org/eips/8141/), Forkcast
[^call193]: [All Core Devs Consensus call 193](https://forkcast.org/calls/acdc/193/), Forkcast
[^call194]: [All Core Devs Consensus call 194](https://forkcast.org/calls/acdc/194/), Forkcast
[^call250]: [All Core Devs Execution call 250](https://forkcast.org/calls/acde/250/), Forkcast
[^call251]: [All Core Devs Execution call 251](https://forkcast.org/calls/acde/251/), Forkcast
[^acdt108]: [All Core Devs Testing call 108](https://forkcast.org/calls/acdt/108/), Forkcast
[^e8365]: [EIP-8365: Disallow new 0x00 validators](https://eips.ethereum.org/EIPS/eip-8365), Ethereum Improvement Proposals
