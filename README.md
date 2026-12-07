# Base-Learn

**A hands-on Solidity curriculum for building and deploying smart contracts on Base Sepolia.**

Learn Solidity from the ground up with small, focused contracts: storage, mappings, structs, inheritance, errors, imports, ERC-20, ERC-721, and deployment. Every lesson is a standalone file you can open in Remix, compile, and deploy without a local toolchain.

[![Solidity](https://img.shields.io/badge/Solidity-0.8.30-363636?logo=solidity)](https://soliditylang.org/)
[![Network](https://img.shields.io/badge/Network-Base%20Sepolia-0052FF)](https://docs.base.org/)
[![IDE](https://img.shields.io/badge/IDE-Remix-5B5BFF)](https://remix.ethereum.org/)

---

## Table of contents

- [What you will learn](#what-you-will-learn)
- [Quick start](#quick-start)
- [Lessons](#lessons)
- [Repository layout](#repository-layout)
- [Remix workflow](#remix-workflow)
- [Base Sepolia faucets](#base-sepolia-faucets)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)
- [Support](#support)

---

## What you will learn

- Solidity syntax, types, functions, and visibility
- Storage vs. memory and gas-aware design
- Mappings, arrays, structs, and custom errors
- Inheritance, abstract contracts, and imports
- Contract-to-contract interaction with `new`
- ERC-20 and ERC-721 fundamentals
- Deploying and testing contracts on Base Sepolia with Remix

> **Educational purpose only.** These contracts are teaching examples, not audited production code. Do not deploy them with real funds.

---

## Quick start

1. Open [Remix IDE](https://remix.ethereum.org).
2. Pick a lesson below and open its source file.
3. Create a file in Remix with the same name, paste the code, and compile with **Solidity 0.8.30**.
4. In **Deploy & Run Transactions**, select **Injected Provider - MetaMask** and switch MetaMask to **Base Sepolia**.
5. Deploy, then call the contract functions from the Remix panel.

No installation, no Hardhat, no Node.js required.

---

## Lessons

Work through the lessons in order. Each file is at the repository root.

| # | Lesson | File | What it covers |
|---:|---|---|---|
| 01 | Address book | [`AddressBook.sol`](AddressBook.sol) | `Ownable`, mappings, access control |
| 02 | Control structures | [`Control Structures`](Control%20Structures) | `if`/`else`, loops, custom errors |
| 03 | Arrays | [`Arrays`](Arrays) | Fixed and dynamic arrays, `push`/`pop` |
| 04 | Storage | [`Storage in Solidity`](Storage%20in%20Solidity) | Storage vs. memory, packing, gas |
| 05 | Mappings | [`The Mapping Type`](The%20Mapping%20Type) | Nested mappings and lookups |
| 06 | Inheritance | [`Inheritance`](Inheritance) | Abstract contracts, `override`, `super` |
| 07 | Structs | [`Structs`](Structs) | Struct definitions and arrays of structs |
| 08 | Errors | [`Error`](Error) | `require`, `revert`, custom errors |
| 09 | Contract factories | [`The New Keyword Other Contract`](The%20New%20Keyword%20Other%20Contract) | Creating contracts with `new` |
| 10 | Imports | [`Import`](Import) | Local imports and libraries |
| 11 | ERC-20 | [`ERC20`](ERC20) | Fungible tokens and weighted voting |
| 12 | ERC-721 | [`ERC721`](ERC721) | NFT minting and interfaces |
| 13 | Minimal token | [`Minimal`](Minimal) | Smallest useful token contract |
| 14 | Testnet deployment | [`Deploying to a Testnet`](Deploying%20to%20a%20Testnet) | Safe math and deployment flow |

### Notes on file names

Some lesson files intentionally have **no `.sol` extension**, and some names contain spaces. When copying into Remix, create a file with a matching name such as `ControlStructures.sol` — the exact name in Remix does not affect compilation.

The `Import` lesson depends on [`SillyStringUtils.sol`](SillyStringUtils.sol). Add both files to Remix and keep them in the same folder so the relative import resolves.

---

## Repository layout

```text
Base-Learn/
├── AddressBook.sol
├── Arrays
├── Control Structures
├── Deploying to a Testnet
├── ERC20
├── ERC721
├── Error
├── Import
├── Inheritance
├── Minimal
├── README.md
├── SillyStringUtils.sol
├── Storage in Solidity
├── Structs
├── The Mapping Type
└── The New Keyword Other Contract
```

---

## Remix workflow

1. Open [remix.ethereum.org](https://remix.ethereum.org).
2. In **File Explorer**, create a new file with the lesson name.
3. Paste the lesson source and save.
4. Open the **Solidity Compiler** plugin and select compiler **0.8.30** (or the version required by the file's `pragma`).
5. Compile the contract.
6. Open **Deploy & Run Transactions**.
7. Choose **Injected Provider - MetaMask**.
8. In MetaMask, select **Base Sepolia**. If it is missing, add the network manually using the current RPC details from the [Base docs](https://docs.base.org/).
9. Deploy and interact with the contract in the Remix panel.

For lessons with imports, create every imported file in Remix before compiling.

---

## Base Sepolia faucets

You need test ETH to deploy on Base Sepolia.

- [Alchemy Base Sepolia faucet](https://www.alchemy.com/faucets/base-sepolia)
- [Chainstack faucet](https://faucet.chainstack.com/)
- [Optimism Superchain faucet](https://console.optimism.io/faucet)

Base Sepolia chain ID: **84532**.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Source file requires different compiler version` | Match Remix's compiler to the file's `pragma` (usually `0.8.30`). |
| `File not found` / unresolved import | Add the imported file to Remix at the same relative path. |
| MetaMask does not list Base Sepolia | Add the network manually using the current RPC settings from the Base docs. |
| Transaction stuck or fails | Confirm you are on Base Sepolia, have test ETH, and are not sending value by mistake. |
| Contract deploys but calls revert | Check the function's access control and read the custom error message in the Remix console. |

---

## Next steps

- Combine lessons: build an ERC-20 that charges a fee to mint an ERC-721.
- Move from Remix to a local workflow with **Foundry** or **Hardhat**.
- Write tests before deploying: unit tests, fuzz tests, and fork tests.
- Study common Solidity pitfalls: reentrancy, access control, integer issues, and oracle manipulation.

---

## Support

If this repository helped you learn, you can support future educational content:

```text
0x5629AEA7C12097bB4aF9920577Dcd5fC33D3f77e (cruzl.eth)
```

---

<p align="center">
  Built for learning. Keep shipping.
</p>
