# ERC-20: One shape for every token

ERC-20 is the short list of functions that a token contract offers, so that any wallet, exchange or app can handle a token it has never seen before. Stablecoins, governance tokens and most other tokens on Ethereum follow it.

**Final.** The standard is finished and its rules no longer change. Most tokens on Ethereum follow it.[^spec][^org]
Checked on 27 December 2026.

- Official title: Token Standard
- Proposed: 19 November 2015
- Authors: Fabian Vogelsteller, Vitalik Buterin
- [Read it on Ethereum TV](https://ethereumtv.co/eips/eip-20), with every recording

## What it does

A token on Ethereum is a program that keeps a list of who owns how much. Anyone can write one. If each had its own way of answering "what is this person's balance?", every wallet and every exchange would need special code for every token.

ERC-20 settles the questions and the answers in advance. A token contract offers six functions: the total supply, the balance of an address, sending tokens, letting someone else spend some of them, checking how much they may still spend, and spending on somebody's behalf. It also writes a record, called an *event*, whenever tokens move.[^spec] A name, a symbol and the number of decimals are optional.[^spec]

Because every token answers the same way, a wallet can show a token that did not exist when the wallet was written.

> “I created the issue [...] and I formatted this whole discussion that we had there like a current version in a proper specification because I felt number one we need to involve the community”
>
> Fabian Vogelsteller, [Fabian Vogelsteller on Mist, ERC-20 and building LUKSO](https://ethereumtv.co/talks/fabian-vogelsteller-mist-erc-20-building-early-days-ethereum?t=2391), 39:51

The number has a simple origin. The proposal was issue number 20 in the repository where Ethereum's proposals were discussed.

## How an app takes your tokens

Your tokens never sit in your wallet. The token contract holds the list. Under the standard, others can move your tokens only if you have allowed it, although some tokens give their issuer extra powers. An app that needs to collect tokens has to be allowed to do so first. That is the *approval* you are often asked to sign before a swap.

1. **Approve.** You tell the token contract that the app's contract may take up to a certain amount
2. **Use the app.** You ask the app to do something, such as a swap
3. **The app collects.** The app's contract calls transferFrom and takes what it needs, up to that amount
4. **What stays.** Anything you approved and the app did not take can still be taken later

*Paying with a token in an app takes two steps, because the token contract, not the app, holds your balance.*

Many apps ask for an unlimited approval, so that you only have to do this once. It is convenient, but if that contract is later found to have a flaw, or was malicious from the start, everything you hold of that token is at risk. You can look up and [withdraw old approvals](https://ethereum.org/guides/how-to-revoke-token-access/), which costs a small fee for each one.[^revoke]

## What the standard leaves out

- **The receiver is not told.** If you send tokens to a contract that was not built to handle them, they are stuck there. By June 2024 at least $83 million in tokens had been lost that way.[^org]
- **Changing an approval has a gap.** If you lower an approval, the other side can quickly spend the old amount and then the new one too. The standard advises wallets to set it to zero first.[^spec]
- **Not every token follows the rules.** Some take a fee from each transfer, some change balances by themselves, and some do not answer in the way the standard asks.

> “The tokens that you know and love aren't actually implementing ERC20 correctly. You know USDT? USDT [...] does all of these weird things that you need to be aware of if you're a DeFi developer.”
>
> duncancmt, [You don't understand ERC20](https://ethereumtv.co/talks/you-dont-understand-erc20-duncancmt?t=271), 4:31

Newer standards deal with some of these gaps. None has replaced ERC-20, because its value lies in the fact that everything already supports it.

## What you need to do

- **If you hold tokens:** never send a token to the address of its own contract. Give an app only as much approval as it needs, and withdraw approvals you no longer use.
- **If you build a token:** start from a well-tested library instead of writing your own.
- **If you build an app that accepts any token:** check how much actually arrived. Do not assume that it is the amount that was sent.

## Watch it explained

- [Fabian Vogelsteller on Mist, ERC-20 and building LUKSO](https://ethereumtv.co/talks/fabian-vogelsteller-mist-erc-20-building-early-days-ethereum?t=2185), 36:25. The author tells how a wiki page, a panel in London and a GitHub issue became the standard.
- [You don't understand ERC20](https://ethereumtv.co/talks/you-dont-understand-erc20-duncancmt?t=205), 3:25. The rules of the standard, and the many ways in which real tokens break them.
- [Unlimited ERC20 allowances considered harmful](https://ethereumtv.co/talks/rosco-kalis-unlimited-erc20-allowances-considered-harmful?t=460), 7:40. Why unlimited approvals are dangerous, and what users and developers can do.

## Timeline

- **19 November 2015: ERC-20 is written.** The proposal gets its number and its first draft.[^spec]

## Related

- [ERC-721](eip-721.md): The same idea for things that are each unique.
- [ERC-1155](eip-1155.md): Many tokens of both kinds in one contract.
- [ERC-2612](eip-2612.md): Approve with a signature instead of a transaction.
- [ERC-777](eip-777.md): A later attempt to improve on ERC-20 that is no longer recommended.
- [ERC-4626](eip-4626.md): Shares in a pool of an ERC-20 token.
- [EIP-7708](eip-7708.md): From the Glamsterdam upgrade on, gives transfers of ETH the kind of record that tokens have.

[^org]: [ERC-20 Token Standard](https://ethereum.org/developers/docs/standards/tokens/erc-20/), ethereum.org
[^revoke]: [How to revoke smart contract access to your crypto funds](https://ethereum.org/guides/how-to-revoke-token-access/), ethereum.org
[^spec]: [ERC-20: Token Standard](https://eips.ethereum.org/EIPS/eip-20), Ethereum Improvement Proposals
