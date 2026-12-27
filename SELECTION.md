# What we chose, and why

Ethereum has more than a thousand numbered proposals. Most people will never need most of them. This list shows which ones got a page here, which ones did not, and why. It is partly counting and partly our judgement, so you may well disagree. [Tell us](https://github.com/ethereumtv/eips/issues).

## How we chose

1. **Every upgrade has a page.** That means every mainnet upgrade from the end of 2016 on, and the next ones as soon as their contents are known. Two kinds are missing: upgrades that only postponed the difficulty bomb, and Altair, which changed only the beacon chain in 2021.
2. **The main changes in the upgrades since the Merge in 2022 have their own page.** Older or smaller changes are explained on the page of their upgrade.
3. **For everything else, we looked at how often it comes up:** in the titles and descriptions of the recordings on Ethereum TV, in what is said in them, and on the core developers' calls.
4. **Then we judged.** A proposal gets a page if a reader is likely to meet it, and if there is a talk or a call that explains it. A proposal that was replaced is explained on the page of what replaced it.

## What the numbers mean

- **Titles and descriptions:** recordings that name the proposal there.
- **Spoken:** recordings in which it is mentioned, according to the captions. This is approximate. Captions mishear numbers, and some numbers also mean something else.
- **Developer calls:** core developer calls that discussed it, according to [Forkcast](https://forkcast.org).

Counted on 27 December 2026. [selection.csv](selection.csv) has the same list for a spreadsheet, with the proposals that have a page. We counted only those that did not have a page yet on that day, so the counts are empty for the others.

## Explained on another page

|  | Title | Status | Titles and descriptions | Spoken | Developer calls | Where |
| --- | --- | --- | --- | --- | --- | --- |
| [EIP-86](https://eips.ethereum.org/EIPS/eip-86) | Abstraction of transaction origin and signature | Stagnant | 9 | 36 | 0 | [EIP-2938](eips/eip-2938.md) |
| [EIP-4758](https://eips.ethereum.org/EIPS/eip-4758) | Deactivate SELFDESTRUCT | Draft | 4 | 11 | 12 | [EIP-6780](eips/eip-6780.md) |
| [EIP-3675](https://eips.ethereum.org/EIPS/eip-3675) | Upgrade consensus to Proof-of-Stake | Final | 11 | 20 | 0 | [The Merge](upgrades/the-merge.md) |
| [ERC-7715](https://eips.ethereum.org/EIPS/eip-7715) | Request Permissions from Wallets | Draft | 9 | 20 | 1 | [ERC-7710](eips/eip-7710.md) |
| [EIP-2929](https://eips.ethereum.org/EIPS/eip-2929) | Gas cost increases for state access opcodes | Final | 9 | 18 | 2 | [Berlin](upgrades/berlin.md) |
| [EIP-4488](https://eips.ethereum.org/EIPS/eip-4488) | Transaction calldata gas cost reduction with total calldata limit | Stagnant | 7 | 22 | 1 | [EIP-7623](eips/eip-7623.md) |
| [EIP-1193](https://eips.ethereum.org/EIPS/eip-1193) | Ethereum Provider JavaScript API | Final | 9 | 17 | 0 | [EIP-6963](eips/eip-6963.md) |
| [EIP-663](https://eips.ethereum.org/EIPS/eip-663) | SWAPN, DUPN and EXCHANGE instructions | Stagnant | 5 | 22 | 0 | [EIP-8024](eips/eip-8024.md) |
| [EIP-7547](https://eips.ethereum.org/EIPS/eip-7547) | Inclusion lists | Stagnant | 6 | 19 | 0 | [EIP-7805](eips/eip-7805.md) |
| [EIP-7742](https://eips.ethereum.org/EIPS/eip-7742) | Uncouple blob count between CL and EL | Stagnant | 7 | 16 | 0 | [EIP-7892](eips/eip-7892.md) |
| [ERC-223](https://eips.ethereum.org/EIPS/eip-223) | Token with transaction handling model | Final | 6 | 18 | 0 | [ERC-777](eips/eip-777.md) |
| [EIP-3540](https://eips.ethereum.org/EIPS/eip-3540) | EOF - EVM Object Format v1 | Stagnant | 4 | 21 | 0 | [EIP-7692](eips/eip-7692.md) |
| [EIP-2565](https://eips.ethereum.org/EIPS/eip-2565) | ModExp Gas Cost | Final | 6 | 11 | 0 | [Berlin](upgrades/berlin.md) |
| [ERC-7828](https://eips.ethereum.org/EIPS/eip-7828) | Interoperable Names | Review | 5 | 11 | 0 | [ERC-7930](eips/eip-7930.md) |
| [EIP-3860](https://eips.ethereum.org/EIPS/eip-3860) | Limit and meter initcode | Final | 4 | 11 | 1 | [Shapella](upgrades/shapella.md) |
| [EIP-158](https://eips.ethereum.org/EIPS/eip-158) | State clearing | Final | 3 | 14 | 0 | [Spurious Dragon](upgrades/spurious-dragon.md), under EIP-161, which took its place |
| [EIP-145](https://eips.ethereum.org/EIPS/eip-145) | Bitwise shifting instructions in EVM | Final | 5 | 10 | 0 | [Constantinople](upgrades/constantinople.md) |
| [ERC-7540](https://eips.ethereum.org/EIPS/eip-7540) | Asynchronous ERC-4626 Tokenized Vaults | Final | 5 | 9 | 0 | [ERC-4626](eips/eip-4626.md) |
| [EIP-2200](https://eips.ethereum.org/EIPS/eip-2200) | Structured Definitions for Net Gas Metering | Final | 4 | 10 | 0 | [Istanbul](upgrades/istanbul.md) |
| [EIP-1884](https://eips.ethereum.org/EIPS/eip-1884) | Repricing for trie-size-dependent opcodes | Final | 3 | 9 | 1 | [Istanbul](upgrades/istanbul.md) |
| [EIP-1283](https://eips.ethereum.org/EIPS/eip-1283) | Net gas metering for SSTORE without dirty maps | Final | 3 | 11 | 0 | [Constantinople](upgrades/constantinople.md) |
| [EIP-3541](https://eips.ethereum.org/EIPS/eip-3541) | Reject new contract code starting with the 0xEF byte | Final | 3 | 9 | 0 | [London](upgrades/london.md) |
| [EIP-160](https://eips.ethereum.org/EIPS/eip-160) | EXP cost increase | Final | 0 | 14 | 0 | [Spurious Dragon](upgrades/spurious-dragon.md) |
| [EIP-2028](https://eips.ethereum.org/EIPS/eip-2028) | Transaction data gas cost reduction | Final | 0 | 13 | 0 | [Istanbul](upgrades/istanbul.md) |
| [EIP-4399](https://eips.ethereum.org/EIPS/eip-4399) | Supplant DIFFICULTY opcode with PREVRANDAO | Final | 2 | 7 | 0 | [The Merge](upgrades/the-merge.md) |
| [EIP-3670](https://eips.ethereum.org/EIPS/eip-3670) | EOF - Code Validation | Stagnant | 0 | 11 | 0 | [EIP-7692](eips/eip-7692.md), as a part of EOF |
| [EIP-1344](https://eips.ethereum.org/EIPS/eip-1344) | ChainID opcode | Final | 3 | 5 | 0 | [Istanbul](upgrades/istanbul.md) |
| [EIP-198](https://eips.ethereum.org/EIPS/eip-198) | Big integer modular exponentiation | Final | 0 | 11 | 0 | [Byzantium](upgrades/byzantium.md) |
| [EIP-170](https://eips.ethereum.org/EIPS/eip-170) | Contract code size limit | Final | 0 | 11 | 0 | [Spurious Dragon](upgrades/spurious-dragon.md) |
| [EIP-161](https://eips.ethereum.org/EIPS/eip-161) | State trie clearing (invariant-preserving alternative) | Final | 0 | 8 | 1 | [Spurious Dragon](upgrades/spurious-dragon.md) |
| [EIP-4200](https://eips.ethereum.org/EIPS/eip-4200) | EOF - Static relative jumps | Stagnant | 0 | 9 | 0 | [EIP-7692](eips/eip-7692.md), as a part of EOF |
| [EIP-1108](https://eips.ethereum.org/EIPS/eip-1108) | Reduce alt_bn128 precompile gas costs | Final | 0 | 8 | 0 | [Istanbul](upgrades/istanbul.md) |
| [EIP-1014](https://eips.ethereum.org/EIPS/eip-1014) | Skinny CREATE2 | Final | 0 | 6 | 0 | [Constantinople](upgrades/constantinople.md) |
| [EIP-3651](https://eips.ethereum.org/EIPS/eip-3651) | Warm COINBASE | Final | 2 | 0 | 0 | [Shapella](upgrades/shapella.md) |
| [EIP-3198](https://eips.ethereum.org/EIPS/eip-3198) | BASEFEE opcode | Final | 2 | 0 | 0 | [London](upgrades/london.md) |
| [EIP-3529](https://eips.ethereum.org/EIPS/eip-3529) | Reduction in refunds | Final | 0 | 0 | 1 | [London](upgrades/london.md) |
| [EIP-152](https://eips.ethereum.org/EIPS/eip-152) | Add BLAKE2 compression function `F` precompile | Final | 0 | 0 | 1 | [Istanbul](upgrades/istanbul.md) |
| [EIP-140](https://eips.ethereum.org/EIPS/eip-140) | REVERT instruction | Final | 0 | 0 | 1 | [Byzantium](upgrades/byzantium.md) |

## Left out

|  | Title | Status | Titles and descriptions | Spoken | Developer calls | Why |
| --- | --- | --- | --- | --- | --- | --- |
| [ERC-165](https://eips.ethereum.org/EIPS/eip-165) | Standard Interface Detection | Final | 5 | 48 | 1 | Final, but few talks explain it |
| [EIP-8148](https://eips.ethereum.org/EIPS/eip-8148) | Custom sweep threshold for validators | Draft | 8 | 8 | 15 | Not final yet. We will look again |
| [EIP-8411](https://eips.ethereum.org/EIPS/eip-8411) | Fast Execution Payload Broadcast | Draft | 3 | 5 | 16 | Not final yet. We will look again |
| [EIP-2315](https://eips.ethereum.org/EIPS/eip-2315) | Simple Subroutines for the EVM | Withdrawn | 10 | 20 | 1 | No longer pursued |
| [EIP-8253](https://eips.ethereum.org/EIPS/eip-8253) | Bump nonce of zero-nonce storage accounts | Draft | 3 | 7 | 13 | Not final yet. We will look again |
| [EIP-7610](https://eips.ethereum.org/EIPS/eip-7610) | Revert creation in case of non-empty storage | Last Call | 6 | 14 | 6 | Not final yet. We will look again |
| [EIP-8298](https://eips.ethereum.org/EIPS/eip-8298) | SETCODEFROM Code Reuse Instruction | Draft | 0 | 0 | 16 | Not final yet. We will look again |
| [EIP-7870](https://eips.ethereum.org/EIPS/eip-7870) | Hardware and Bandwidth Recommendations | Living | 3 | 6 | 10 | About how Ethereum is run or tracked, not a change to it |
| [EIP-8205](https://eips.ethereum.org/EIPS/eip-8205) | Withdrawal credentials preregistration | Draft | 4 | 3 | 10 | Not final yet. We will look again |
| [EIP-1962](https://eips.ethereum.org/EIPS/eip-1962) | EC arithmetic and pairings with runtime definitions | Stagnant | 8 | 15 | 0 | No longer pursued |
| [EIP-4762](https://eips.ethereum.org/EIPS/eip-4762) | Statelessness gas cost changes | Draft | 5 | 18 | 0 | Not final yet. We will look again |
| [EIP-8360](https://eips.ethereum.org/EIPS/eip-8360) | TCREATE Opcode | Draft | 0 | 0 | 12 | Not final yet. We will look again |
| [ERC-2771](https://eips.ethereum.org/EIPS/eip-2771) | Secure Protocol for Native Meta Transactions | Final | 7 | 10 | 0 | Final, but few talks explain it |
| [ERC-191](https://eips.ethereum.org/EIPS/eip-191) | Signed Data Standard | Final | 3 | 18 | 0 | Final, but few talks explain it |
| [EIP-7716](https://eips.ethereum.org/EIPS/eip-7716) | Anti-Correlation Attestation Penalties | Draft | 3 | 7 | 5 | Not final yet. We will look again |
| [EIP-7701](https://eips.ethereum.org/EIPS/eip-7701) | Native Account Abstraction | Withdrawn | 6 | 11 | 0 | No longer pursued |
| [EIP-5757](https://eips.ethereum.org/EIPS/eip-5757) | Process for Approving External Resources | Final | 4 | 15 | 0 | About how Ethereum is run or tracked, not a change to it |
| [EIP-615](https://eips.ethereum.org/EIPS/eip-615) | Subroutines and Static Jumps for the EVM | Stagnant | 4 | 13 | 1 | No longer pursued |
| [EIP-8198](https://eips.ethereum.org/EIPS/eip-8198) | Quick Slots | Draft | 0 | 0 | 11 | Not final yet. We will look again |
| [EIP-3607](https://eips.ethereum.org/EIPS/eip-3607) | Reject transactions from senders with deployed code | Final | 3 | 8 | 4 | Final, but few talks explain it |
| [EIP-8105](https://eips.ethereum.org/EIPS/eip-8105) | Universal Enshrined Encrypted Mempool | Draft | 5 | 11 | 0 | Not final yet. We will look again |
| [EIP-7723](https://eips.ethereum.org/EIPS/eip-7723) | Network Upgrade Inclusion Stages | Last Call | 0 | 13 | 4 | About how Ethereum is run or tracked, not a change to it |
| [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562) | Account Abstraction Validation Scope Rules | Review | 6 | 7 | 1 | Not final yet. We will look again |
| [EIP-2046](https://eips.ethereum.org/EIPS/eip-2046) | Reduced gas cost for static calls made to precompiles | Stagnant | 3 | 15 | 0 | No longer pursued |
| [ERC-681](https://eips.ethereum.org/EIPS/eip-681) | URL Format for Transaction Requests | Final | 5 | 11 | 0 | Final, but few talks explain it |
| [EIP-5920](https://eips.ethereum.org/EIPS/eip-5920) | PAY opcode | Draft | 0 | 8 | 6 | Not final yet. We will look again |
| [EIP-7709](https://eips.ethereum.org/EIPS/eip-7709) | Read BLOCKHASH from Storage and Update Cost | Draft | 0 | 8 | 5 | Not final yet. We will look again |
| [ERC-6059](https://eips.ethereum.org/EIPS/eip-6059) | Parent-Governed Nestable Non-Fungible Tokens | Final | 3 | 12 | 0 | Final, but few talks explain it |
| [ERC-7007](https://eips.ethereum.org/EIPS/eip-7007) | Verifiable AI-Generated Content Token | Final | 5 | 7 | 0 | Final, but few talks explain it |
| [EIP-5806](https://eips.ethereum.org/EIPS/eip-5806) | Delegate transaction | Stagnant | 4 | 9 | 0 | No longer pursued |
| [EIP-210](https://eips.ethereum.org/EIPS/eip-210) | Blockhash refactoring | Stagnant | 3 | 11 | 0 | No longer pursued |
| [EIP-8250](https://eips.ethereum.org/EIPS/eip-8250) | Keyed Nonces for Frame Transactions | Draft | 0 | 0 | 8 | Not final yet. We will look again |
| [EIP-8304](https://eips.ethereum.org/EIPS/eip-8304) | Trustless log and transaction index | Draft | 0 | 7 | 4 | Not final yet. We will look again |
| [ERC-7786](https://eips.ethereum.org/EIPS/eip-7786) | Cross-Chain Messaging Gateway | Final | 5 | 5 | 0 | Final, but few talks explain it |
| [EIP-7736](https://eips.ethereum.org/EIPS/eip-7736) | Leaf-level state expiry in verkle trees | Stagnant | 4 | 7 | 0 | No longer pursued |
| [ERC-5773](https://eips.ethereum.org/EIPS/eip-5773) | Context-Dependent Multi-Asset Tokens | Final | 4 | 7 | 0 | Final, but few talks explain it |
| [EIP-1702](https://eips.ethereum.org/EIPS/eip-1702) | Generalized Account Versioning Scheme | Stagnant | 3 | 9 | 0 | No longer pursued |
| [EIP-8383](https://eips.ethereum.org/EIPS/eip-8383) | Reduce CL Block Retention Window | Draft | 0 | 0 | 7 | Not final yet. We will look again |
| [EIP-8369](https://eips.ethereum.org/EIPS/eip-8369) | VOPS Profiles for FOCIL Eligibility | Draft | 0 | 0 | 7 | Not final yet. We will look again |
| [EIP-8279](https://eips.ethereum.org/EIPS/eip-8279) | Block Access List Byte Floor | Draft | 0 | 0 | 7 | Not final yet. We will look again |
| [EIP-8272](https://eips.ethereum.org/EIPS/eip-8272) | Recent Roots for Frame Transactions | Draft | 0 | 0 | 7 | Not final yet. We will look again |
| [EIP-4881](https://eips.ethereum.org/EIPS/eip-4881) | Deposit Contract Snapshot Interface | Final | 4 | 6 | 0 | Final, but few talks explain it |
| [ERC-1167](https://eips.ethereum.org/EIPS/eip-1167) | Minimal Proxy Contract | Final | 2 | 10 | 0 | Final, but few talks explain it |
| [EIP-8070](https://eips.ethereum.org/EIPS/eip-8070) | eth/72 - Sparse Blobpool | Last Call | 0 | 5 | 4 | Not final yet. We will look again |
| [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) | uRWA - Universal Real World Asset Interface | Final | 4 | 5 | 0 | Final, but few talks explain it |
| [ERC-7677](https://eips.ethereum.org/EIPS/eip-7677) | Paymaster Web Service Capability | Review | 4 | 5 | 0 | Not final yet. We will look again |
| [EIP-8131](https://eips.ethereum.org/EIPS/eip-8131) | Unified Transaction Content Floor | Draft | 0 | 0 | 6 | Not final yet. We will look again |
| [EIP-8077](https://eips.ethereum.org/EIPS/eip-8077) | eth/XX - announce transactions with nonce | Draft | 0 | 0 | 6 | Not final yet. We will look again |
| [EIP-7745](https://eips.ethereum.org/EIPS/eip-7745) | Trustless log and transaction index | Draft | 3 | 0 | 3 | Not final yet. We will look again |
| [EIP-7668](https://eips.ethereum.org/EIPS/eip-7668) | Remove bloom filters | Stagnant | 0 | 0 | 6 | No longer pursued |
| [EIP-2926](https://eips.ethereum.org/EIPS/eip-2926) | Chunk-Based Code Merkleization | Draft | 0 | 12 | 0 | Not final yet. We will look again |
| [ERC-1363](https://eips.ethereum.org/EIPS/eip-1363) | Payable Token | Final | 3 | 6 | 0 | Final, but few talks explain it |
| [EIP-1011](https://eips.ethereum.org/EIPS/eip-1011) | Hybrid Casper FFG | Stagnant | 0 | 12 | 0 | No longer pursued |
| [EIP-7819](https://eips.ethereum.org/EIPS/eip-7819) | SETDELEGATE instruction | Draft | 0 | 5 | 3 | Not final yet. We will look again |
| [ERC-7201](https://eips.ethereum.org/EIPS/eip-7201) | Namespaced Storage Layout | Final | 2 | 7 | 0 | Final, but few talks explain it |
| [ERC-6220](https://eips.ethereum.org/EIPS/eip-6220) | Composable NFTs utilizing Equippable Parts | Final | 3 | 5 | 0 | Final, but few talks explain it |
| [EIP-4345](https://eips.ethereum.org/EIPS/eip-4345) | Difficulty Bomb Delay to June 2022 | Final | 3 | 5 | 0 | Final, but few talks explain it |
| [ERC-3156](https://eips.ethereum.org/EIPS/eip-3156) | Flash Loans | Final | 3 | 5 | 0 | Final, but few talks explain it |
| [EIP-2124](https://eips.ethereum.org/EIPS/eip-2124) | Fork identifier for chain compatibility checks | Final | 0 | 11 | 0 | Final, but few talks explain it |
| [ERC-137](https://eips.ethereum.org/EIPS/eip-137) | Ethereum Domain Name Service - Specification | Final | 2 | 7 | 0 | Final, but few talks explain it |
| [EIP-8372](https://eips.ethereum.org/EIPS/eip-8372) | Normalized state gas limit | Draft | 0 | 0 | 5 | Not final yet. We will look again |
| [EIP-8368](https://eips.ethereum.org/EIPS/eip-8368) | CPSB Recalibration for New Gas Limit | Draft | 0 | 0 | 5 | Not final yet. We will look again |
| [EIP-8252](https://eips.ethereum.org/EIPS/eip-8252) | Execution-Layer Reorg State Retention Window | Draft | 0 | 0 | 5 | Not final yet. We will look again |
| [EIP-8237](https://eips.ethereum.org/EIPS/eip-8237) | Independent CL/EL Sync | Draft | 0 | 0 | 5 | Not final yet. We will look again |
| [EIP-8182](https://eips.ethereum.org/EIPS/eip-8182) | Private ETH and ERC-20 Transfers | Draft | 3 | 0 | 2 | Not final yet. We will look again |
| [EIP-8163](https://eips.ethereum.org/EIPS/eip-8163) | Reserve `EXTENSION (0xae)` opcode | Review | 0 | 0 | 5 | Not final yet. We will look again |
| [ERC-7811](https://eips.ethereum.org/EIPS/eip-7811) | Wallet Asset Discovery | Draft | 5 | 0 | 0 | Not final yet. We will look again |
| [ERC-3009](https://eips.ethereum.org/EIPS/eip-3009) | Transfer With Authorization | Draft | 0 | 6 | 2 | Not final yet. We will look again |
| [ERC-2098](https://eips.ethereum.org/EIPS/eip-2098) | Compact Signature Representation | Final | 0 | 10 | 0 | Final, but few talks explain it |
| [ERC-173](https://eips.ethereum.org/EIPS/eip-173) | Contract Ownership Standard | Final | 0 | 10 | 0 | Final, but few talks explain it |
| [ERC-7785](https://eips.ethereum.org/EIPS/eip-7785) | Onchain registration of chain identifiers | Draft | 0 | 9 | 0 | Not final yet. We will look again |
| [EIP-7329](https://eips.ethereum.org/EIPS/eip-7329) | ERC/EIP Repository split | Final | 0 | 9 | 0 | About how Ethereum is run or tracked, not a change to it |
| [ERC-4907](https://eips.ethereum.org/EIPS/eip-4907) | Rental NFT, an Extension of EIP-721 | Final | 2 | 5 | 0 | Final, but few talks explain it |
| [ERC-3770](https://eips.ethereum.org/EIPS/eip-3770) | Chain-specific addresses | Draft | 0 | 9 | 0 | Not final yet. We will look again |
| [ERC-1202](https://eips.ethereum.org/EIPS/eip-1202) | Voting Interface | Review | 0 | 9 | 0 | Not final yet. We will look again |
| [EIP-8560](https://eips.ethereum.org/EIPS/eip-8560) | Temporarily Disable Attester Slashings | Last Call | 0 | 0 | 4 | Not final yet. We will look again |
| [EIP-8355](https://eips.ethereum.org/EIPS/eip-8355) | Precompiles for ML-DSA Verification | Draft | 0 | 0 | 4 | Not final yet. We will look again |
| [EIP-8333](https://eips.ethereum.org/EIPS/eip-8333) | Align Checkpoint with Epoch Boundary Block | Withdrawn | 0 | 0 | 4 | No longer pursued |
| [EIP-8188](https://eips.ethereum.org/EIPS/eip-8188) | Last-Written Block for Accounts and Slots | Draft | 3 | 0 | 1 | Not final yet. We will look again |
| [EIP-7979](https://eips.ethereum.org/EIPS/eip-7979) | Call and Return Opcodes for the EVM | Review | 0 | 0 | 4 | Not final yet. We will look again |
| [ERC-7857](https://eips.ethereum.org/EIPS/eip-7857) | AI Agents NFT with Private Metadata | Final | 4 | 0 | 0 | Final, but few talks explain it |
| [EIP-7773](https://eips.ethereum.org/EIPS/eip-7773) | Hardfork Meta - Glamsterdam | Last Call | 0 | 0 | 4 | About how Ethereum is run or tracked, not a change to it |
| [EIP-3298](https://eips.ethereum.org/EIPS/eip-3298) | Remove storage-clear refund and refund cap | Draft | 0 | 0 | 4 | Not final yet. We will look again |
| [EIP-2982](https://eips.ethereum.org/EIPS/eip-2982) | Serenity Phase 0 | Final | 0 | 8 | 0 | Final, but few talks explain it |
| [ERC-2400](https://eips.ethereum.org/EIPS/eip-2400) | Transaction Receipt URI | Stagnant | 4 | 0 | 0 | No longer pursued |
| [ERC-2335](https://eips.ethereum.org/EIPS/eip-2335) | BLS12-381 Keystore | Review | 2 | 0 | 2 | Not final yet. We will look again |
| [EIP-1767](https://eips.ethereum.org/EIPS/eip-1767) | GraphQL interface to Ethereum node data | Stagnant | 4 | 0 | 0 | No longer pursued |
| [ERC-7802](https://eips.ethereum.org/EIPS/eip-7802) | Token With Mint/Burn Access Across Chains | Draft | 0 | 7 | 0 | Not final yet. We will look again |
| [EIP-3085](https://eips.ethereum.org/EIPS/eip-3085) | wallet_addEthereumChain RPC Method | Stagnant | 1 | 5 | 0 | No longer pursued |
| [EIP-2681](https://eips.ethereum.org/EIPS/eip-2681) | Limit account nonce to 2^64-1 | Final | 0 | 7 | 0 | Final, but few talks explain it |
| [EIP-1474](https://eips.ethereum.org/EIPS/eip-1474) | Remote procedure call specification | Stagnant | 0 | 7 | 0 | No longer pursued |
| [EIP-1057](https://eips.ethereum.org/EIPS/eip-1057) | ProgPoW, a Programmatic Proof-of-Work | Stagnant | 0 | 7 | 0 | No longer pursued |
| [EIP-8530](https://eips.ethereum.org/EIPS/eip-8530) | Post-Quantum Consensus Signatures | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-8371](https://eips.ethereum.org/EIPS/eip-8371) | RowDAS - Distributed Blob Reconstruction | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-8261](https://eips.ethereum.org/EIPS/eip-8261) | Gas Limit Schedule | Last Call | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-8184](https://eips.ethereum.org/EIPS/eip-8184) | LUCID encrypted mempool | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-8173](https://eips.ethereum.org/EIPS/eip-8173) | Foundations of EVM Control Flow | Review | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-8142](https://eips.ethereum.org/EIPS/eip-8142) | Block-in-Blobs (BiB) | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-8116](https://eips.ethereum.org/EIPS/eip-8116) | Replace cumulative receipt fields | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-8081](https://eips.ethereum.org/EIPS/eip-8081) | Hardfork Meta - Hegotá | Draft | 0 | 0 | 3 | About how Ethereum is run or tracked, not a change to it |
| [EIP-8058](https://eips.ethereum.org/EIPS/eip-8058) | Contract Bytecode Deduplication Discount | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-7999](https://eips.ethereum.org/EIPS/eip-7999) | Unified multidimensional fee market | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-7885](https://eips.ethereum.org/EIPS/eip-7885) | Precompile for NTT operations | Draft | 3 | 0 | 0 | Not final yet. We will look again |
| [EIP-7807](https://eips.ethereum.org/EIPS/eip-7807) | SSZ execution blocks | Draft | 0 | 0 | 3 | Not final yet. We will look again |
| [EIP-7748](https://eips.ethereum.org/EIPS/eip-7748) | State conversion to Verkle Tree | Draft | 3 | 0 | 0 | Not final yet. We will look again |
| [ERC-5496](https://eips.ethereum.org/EIPS/eip-5496) | Multi-privilege Management NFT Extension | Last Call | 3 | 0 | 0 | Not final yet. We will look again |
| [ERC-5139](https://eips.ethereum.org/EIPS/eip-5139) | Remote Procedure Call Provider Lists | Stagnant | 3 | 0 | 0 | No longer pursued |
| [EIP-5069](https://eips.ethereum.org/EIPS/eip-5069) | EIP Editor Handbook | Living | 3 | 0 | 0 | About how Ethereum is run or tracked, not a change to it |
| [EIP-4750](https://eips.ethereum.org/EIPS/eip-4750) | EOF - Functions | Stagnant | 0 | 6 | 0 | No longer pursued |
| [ERC-3475](https://eips.ethereum.org/EIPS/eip-3475) | Abstract Storage Bonds | Final | 3 | 0 | 0 | Final, but few talks explain it |
| [EIP-3403](https://eips.ethereum.org/EIPS/eip-3403) | Partial removal of refunds | Stagnant | 3 | 0 | 0 | No longer pursued |
| [ERC-1820](https://eips.ethereum.org/EIPS/eip-1820) | Pseudo-introspection Registry Contract | Final | 0 | 6 | 0 | Final, but few talks explain it |
| [EIP-1706](https://eips.ethereum.org/EIPS/eip-1706) | Disable SSTORE with gasleft lower than call stipend | Withdrawn | 0 | 6 | 0 | No longer pursued |
| [EIP-684](https://eips.ethereum.org/EIPS/eip-684) | Revert creation in case of collision | Final | 0 | 0 | 3 | Final, but few talks explain it |
| [EIP-7706](https://eips.ethereum.org/EIPS/eip-7706) | Separate gas type for calldata | Stagnant | 0 | 5 | 0 | No longer pursued |
| [EIP-7377](https://eips.ethereum.org/EIPS/eip-7377) | Migration Transaction | Stagnant | 0 | 5 | 0 | No longer pursued |
| [ERC-5267](https://eips.ethereum.org/EIPS/eip-5267) | Retrieval of EIP-712 domain | Final | 0 | 5 | 0 | Final, but few talks explain it |
