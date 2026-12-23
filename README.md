<p align="center">
  <img src="docs/logo.png" alt="zkλ logo" width="150">
</p>

# zk-Lokomotive core

<p align="center">
  <a href="https://www.drips.network/app/projects/github/zk-Lokomotive/zk-lokomotive-core"><img src="https://www.drips.network/api/embed/project/https%3A%2F%2Fgithub.com%2Fzk-Lokomotive%2Fzk-lokomotive-core/support.png?background=blue&style=drips&text=project&stat=none" alt="Support zk-lokomotive-core on drips.network" height="32"></a>
</p>

zk-Lokomotive (zkλ) is a research prototype for sending an encrypted file to a wallet address, even when the sender and the recipient use different chains. The sender's device encrypts the file, Arweave stores it, and a Wormhole message carries the file hash to the recipient's chain.

This is the main repository. The first one was [virjilakrum/zk-lokomotive](https://github.com/virjilakrum/zk-lokomotive).

**Status:** prototype. Some modules work on their own, but no app joins them into one flow. It ran on test networks only, and no audit report comes with the code. Do not use it for real files or real funds.

- [Website](https://zk-lokomotive.xyz) and [documentation](https://docs.zk-lokomotive.xyz)
- Demo videos: [Avalanche to Sui](https://www.youtube.com/watch?v=WpamMm3GP8U), [Solana to Solana](https://www.youtube.com/watch?v=zspxfSJNXbs)
- [Pitch video](https://www.youtube.com/watch?v=gQBXbDs-7BI) and [pitch deck](<pitch-deck/zk-lokomotive Pitch.pdf>)

## Architecture

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.svg">
  <img src="docs/architecture-light.svg" alt="Map of three lines between the sender's device and the recipient's device. Line 1 is the public key, line 2 the encrypted file, line 3 the file hash. Solid parts are in the code, dashed parts are designed or unfinished.">
</picture>
</p>

1. **Key.** The recipient creates a key pair from 18 words and registers the public key for their wallet address. The sender looks the key up there.
2. **File.** The sender encrypts the file with that public key. Arweave stores the encrypted file, and only the recipient's private key opens it.
3. **Message.** A contract on the source chain posts the file hash. The Wormhole Guardians sign it, and an inbox on the target chain keeps it for the recipient.

Solid track is in the code. Dashed track is designed or unfinished. The full design is in [`zkl-docs-main`](zkl-docs-main).

## What is in the repository

| Folder | What it does | State |
| --- | --- | --- |
| [`zkl-crypto-main`](zkl-crypto-main) | Encrypts and decrypts files for a public key: ECIES on secp256k1 with AES-256-GCM. On npm as `@zklx/crypto`. | Works |
| [`zkl-kds-main`](zkl-kds-main) | Creates an 18-word phrase and derives a key pair from it. On npm as `@zklx/kds`. | Works, but the keys are weak, see below |
| [`zkl-ccir-main`](zkl-ccir-main) | Registry that links wallet addresses to public keys. Express and MongoDB, off-chain. | Prototype, the login check is not safe |
| [`zkl-roadhog-main`](zkl-roadhog-main) | Wallet login page that creates a key pair and registers it. | Does not build |
| [`zkl-contracts`](zkl-contracts) | `WormholeMessenger.sol`, which posts a file hash to the Wormhole core bridge. | Compiles, sending side only |
| [`zkl-eswm-ES6-main`](zkl-eswm-ES6-main) | TypeScript library for Ethereum to Solana messages over Wormhole. | Builds, but matches no contract here |
| [`zkl-aus-main`](zkl-aus-main) | Page that uploads a file and its metadata to Arweave. | Uploads without encryption |
| [`pages`](pages), [`components`](components), [`zkl-demo-p2p-webrtc`](zkl-demo-p2p-webrtc), [`zkl-server`](zkl-server) | First demo: sends a file between two wallet addresses through a socket.io relay. | Does not build |
| [`zk-lok-enc-nonet-master`](zk-lok-enc-nonet-master) | Earlier version of that demo, for MetaMask. | Builds, but receiving fails |
| [`ui`](ui) | Solana wallet and NFT mint page. | Does not build |
| [`anchor-cli`](anchor-cli), [`zkl-move`](zkl-move), [`zkl-old-move-contracts`](zkl-old-move-contracts), [`zkl-old-arweave`](zkl-old-arweave) | Early sketches. | Kept for reference |
| [`build/circuits`](build/circuits) | Output of the snarkjs tutorial circuit. | No app uses it |
| [`wormhole`](wormhole), [`zkl-messenger`](zkl-messenger), [`zkl-evm-tokenbridge`](zkl-evm-tokenbridge), [`zkl-wormhole-local-validator`](zkl-wormhole-local-validator) | Wormhole examples and a local test setup. | Third-party code |
| [`zkl-docs-main`](zkl-docs-main) | Design documents and diagrams. | Describes the design, not the code |

Other repositories of the project:

- [zk-lokomotive-move](https://github.com/zklambda/zk-lokomotive-move): drafts for Move chains
- [ethereum-solana-wormhole-messaging](https://github.com/zklambda/ethereum-solana-wormhole-messaging): encrypted messages from Ethereum to Solana
- [zkl-wm-sol-eth](https://github.com/virjilakrum/zkl-wm-sol-eth): second design, from Solana to Ethereum
- [zkl-celestia-succinct-solana](https://github.com/zklambda/zkl-celestia-succinct-solana): demo with IPFS and Celestia
- [zkl-full-local-ipfs-gateway](https://github.com/zklambda/zkl-full-local-ipfs-gateway): demo with a local IPFS node

## Known limits

- **No app creates or checks a zero-knowledge proof.** The "zk" in the name is the goal, not the current state.
- **The first demo sends the original file.** It encrypts the file, then sends the unencrypted bytes (`components/core/core.js`).
- **Keys from `@zklx/kds` are weaker than 18 words suggest.** The derivation uses about 72 bits of the seed. About one private key in 256 also comes out one byte short and cannot decrypt.
- **The registry accepts a signature from any Ethereum wallet for any address** (`zkl-ccir-main/routes`). Run it on your own machine only.
- **`zkl-aus-main` hands its Arweave wallet key to the browser.** Do not deploy it with a funded wallet.
- **The key files in the tree are public test keys** from the Wormhole examples and local test networks. Never send funds to them. Create your own with `solana-keygen new` and keep them out of git.

## Awards and grants

| Date | Award |
| --- | --- |
| Mar 2024 | 1st place, Solana Mini Hackathon |
| Mar 2024 | 2nd place, Solana Demoday |
| Apr 2024 | 1st place, Multichain track, Solana Renaissance Hackathon ([track page](https://superteam.fun/earn/listing/build-multichain-apps-using-wormhole/)) |
| May 2024 | 1st place, local track, Sui Overflow |
| May 2024 | Finalist, EDCON Japan |
| Jun 2024 | Grant, Wormhole xGrant |
| Jun 2024 | Grant, Superteam Solana Grant |
| Oct 2024 | 3rd place, Best Integration, Encode Wormhole Hackathon |
| Oct 2024 | Finalist, Movement Battle of Olympus |
| Nov 2024 | 5th place, Best Existing Project, Wormhole Sigma Hackathon |
| Dec 2024 | Grant, Wormhole Sigma Accelerator |

## Team

- [Baturalp Güvenç](https://github.com/virjilakrum), founder
- [Ferit Yiğit Balaban](https://github.com/fybx), system architecture
- Salih Eryılmaz, product
- [Yunus Emre Yoldaş](https://github.com/gAtrium), backend

Everyone who sent code is on the [contributors page](../../graphs/contributors).

## Licenses

This repository is under the [MIT license](LICENSE), except for these folders:

| Folder | License | Source |
| --- | --- | --- |
| `zkl-crypto-main`, `zkl-kds-main` | LGPL-2.1 | This project |
| `zkl-ccir-main` | AGPL-3.0 | This project |
| `zkl-eswm-ES6-main` | GPL-2.0 | This project |
| `wormhole`, `zkl-messenger`, `zkl-evm-tokenbridge`, `zkl-wormhole-local-validator`, parts of `anchor-cli` | [Apache-2.0](licenses/wormhole-xdapp-book-Apache-2.0.txt) | [Wormhole xDapp Book](https://github.com/wormhole-foundation/xdapp-book) |
| `ui` | [MIT](licenses/create-dapp-solana-nextjs-MIT.txt) | [create-dapp-solana-nextjs](https://github.com/thuglabs/create-dapp-solana-nextjs) |
| `pages`, `components`, `zkl-server`, parts of `zk-lok-enc-nonet-master` | None stated | [fileshare](https://github.com/Limekiller/fileshare) by Bryce Yoder |
| `zkl-old-arweave` | None stated | [arweave-crypto-storage](https://github.com/dr-data/arweave-crypto-storage) |
