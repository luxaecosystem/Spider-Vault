# Spider Vault — Official Releases

**Spider Vault** is a non-custodial, client-side, zero-telemetry multichain Web3 wallet built for **Bitcoin**, **Cosmos IBC (200+ chains)**, **dYdX Chain**, **EVM**, **THORChain**, and the **LUXA Ecosystem**.

Every private key and recovery phrase is generated, encrypted, and signed **strictly on your device** using **AES-256-GCM** and **PBKDF2-SHA256 (210,000 iterations)**.

---

## Install Spider Vault

| Platform | Version | Status | Link |
|---|---|---|---|
| **Google Chrome** (Brave, Arc, Vivaldi, Opera) | `v2.0.0` | **Published** | [Chrome Web Store](https://chromewebstore.google.com/detail/spider-vault/jfhaclclifggggclkpeakpgddohpdbmm) |
| **Mozilla Firefox** (Desktop & Android) | `v2.0.2` | **Published** | [Firefox Add-ons (EN)](https://addons.mozilla.org/en-US/firefox/addon/spider_vault/) · [FR](https://addons.mozilla.org/fr/firefox/addon/spider_vault/) |
| **Microsoft Edge** | `v2.0.0` | **In Review** | Store ID `0RDCKBVGDL9G` · URL published upon approval |
| **Android APK** | `v2.0.1` (Code 22) | **Beta (Direct APK)** | [Spider-Vault-2.0.1.apk](assets/downloads/Spider-Vault-2.0.1.apk) · Google Play link coming soon |

---

## Preview

![Your Keys, Your Control — Spider Vault](assets/screenshots/01-your-keys-your-control.jpg)

| One Vault, Every Chain | 200+ Supported Chains |
|---|---|
| ![One Vault Every Chain](assets/screenshots/02-one-vault-every-chain.jpg) | ![Your Sovereign Multichain Vault](assets/screenshots/03-multichain-200-chains.jpg) |

| Cross-Platform | All Your Accounts |
|---|---|
| ![Spider Vault Platforms](assets/screenshots/04-sovereign-vault-platforms.jpg) | ![All Your Accounts](assets/screenshots/05-all-your-accounts.jpg) |

### Full-Page Desktop Onboarding (`register.html`)

| Multichain Gateway | Create or Google Drive Backup | Import (12 / 24 Words & Private Key) |
|---|---|---|
| ![Your Multichain Gateway](assets/screenshots/06-onboarding-gateway.jpg) | ![Welcome to Spider Vault — Create or Google](assets/screenshots/07-onboarding-create-google.jpg) | ![Import Existing Wallet](assets/screenshots/08-onboarding-import-phrase.jpg) |

---

## Supported Networks & Tokens

- **Bitcoin (`bc1q...`):** Native SegWit **BIP-84** derivation, live balances & transaction history (`mempool.space` with `blockstream.info` fallback), **BIP-143 P2WPKH** transaction signing (with optional `OP_RETURN` memo), and **Electrum v2 Native SegWit (`0x100`)** seed import (`m/0'/0/0`).
- **Ethereum & EVM (`0x...`):** BIP-44 (`m/44'/60'/0'/0/0`), **EIP-1559 Type-2**, ERC-20 `approve`, **EIP-191 `personal_sign`**, **EIP-712 `eth_signTypedData_v4` / `v3`**, and **EIP-6963** multi-injected provider across Ethereum, Base, Arbitrum, Optimism, Polygon, BNB Chain, and Avalanche.
- **Cosmos IBC Ecosystem (200+ Chains):** Automatic Bech32 derivation across SLIP-44 coin types (`118`, `459`, `529`, `330`, `60`, `931`), custom chain manager, and live IBC discovery — including **ATOM**, **OSMO**, **TIA**, **INJ**, **AKT**, **NTRN**, **KAVA**, **SCRT**, **AXL**, **ATONE**, **BABY**, **USDC (Noble)**, **LUXA**, and **SHARD**.
- **dYdX Chain v4 (`dydx1...`):** Automatic `dYdX Chain` address card on every wallet, dedicated `dydx1...` subtitle for wallets named `dydx`, and full EIP-712 onboarding compatibility (`dydx.trade`) plus direct **Spider Hub (`/dydx`)** `signDirect` ordering (`MsgPlaceOrder`).
- **THORChain (`thor1...`):** Native address derivation and cross-chain swap route integration for BTC, ETH, and Cosmos assets.
- **Universal On-Chain Tokens & NFTs:** Custom **CW20** token import and dynamic loading for **Cosmos `x/nft`**, **CW721**, and **ICS-721 (IBC NFT)** without hardcoded local registries.

---

## What Spider Vault Can Do

- **Multi-Wallet Management:** Create, import (12/24-word BIP-39, Electrum v2 SegWit, or raw private key), rename, drag-and-drop reorder, color-code, switch, and delete wallets.
- **Hardware Wallet Support:** Standalone full-page onboarding (`register.html`) with **Ledger** and **Keystone** setup flows and custom derivation paths.
- **Cross-Chain Swaps (Skip Go):** In-wallet swaps with **Hold to Swap**, custom slippage (`0.1%`, `0.5%`, `1.0%`, custom), and gas tiers (`Low`, `Average`, `High`, `Auto`).
- **Noble USDN Earn Overview:** Live `noble-1` USDN balance and holder stats with on-chain `Claim` (`MsgClaimYield`) and `Withdraw` (`MsgUnlock`) signing.
- **Send, Cross-Chain Send, Deposit & Buy Crypto:** Built-in QR scanner, explorer confirmation links, multi-chain Deposit modal with favorites, and on-ramp links (ChangeNOW, Swapped.com, Moonpay, Transak).
- **Encrypted Cloud Backup (Optional):** Zero-knowledge Google Drive backup stored strictly in the private `appDataFolder` (never readable by anyone without your password).
- **Signature Activity Log:** Auto-hiding bell icon with full history of signed, rejected, and missed dApp requests, plus individual and bulk delete.
- **6 Languages & Modern UX:** Full parity across **EN, IT, FR, ES, KO, ZH**, **Dark / Light / Automatic** themes, **Side Panel Mode**, balance privacy toggle (`****`), and local fiat currency conversion.
- **Zero-Collision dApp Compatibility:** Implements `window.luxa` / `window.spiderVault` + EIP-6963 without hijacking `window.keplr`, so Spider Vault and Keplr can run side-by-side cleanly.

---

## Spider Vault vs Keplr — Key Strengths

| Capability | Spider Vault | Keplr |
|---|---|---|
| **Native Bitcoin SegWit (`bc1q...`, BIP-84 & BIP-143)** | Built-in + full history & P2WPKH signing | Not built-in |
| **Electrum v2 Native SegWit (`0x100`) Seed Import** | Built-in (`m/0'/0/0`) | Not built-in |
| **THORChain (`thor1...`) Cross-Chain Integration** | Built-in | Not built-in |
| **EVM (`0x...`) + EIP-191 + EIP-712 + EIP-6963** | Built-in on Chrome, Edge & Firefox | Partial / Beta |
| **Encrypted Google Drive Backup (`appDataFolder`)** | Built-in (AES-256-GCM + PBKDF2 210k) | Not built-in |
| **Auto-hiding Signature Activity Log** | Built-in with per-item & bulk clear | Not built-in |
| **Coexists with Keplr (Zero `window.keplr` Hijack)** | Yes — runs side-by-side | — |
| **Browser Platforms** | Chrome, Firefox (Desktop & Android), Edge (in review), Android APK | Chrome, Firefox, Edge, Mobile |

*Both wallets support Cosmos IBC, CosmWasm, staking, and hardware wallets. Spider Vault focuses on adding true **Bitcoin + Electrum + THORChain + full EVM + encrypted backup + zero telemetry** inside a single lightweight extension.*

---

## Security Architecture

- **Encryption:** `AES-256-GCM` with `PBKDF2-SHA256` (`210,000` iterations; automatic legacy fallback for older `100,000`-iteration vaults).
- **Zero Telemetry:** No tracking pixels, no behavioral analytics, no remote key storage.
- **Explicit Approval Flow:** Every dApp connection, CosmWasm execute, ADR-036 message, EIP-191 `personal_sign`, and EIP-712 `eth_signTypedData_v4` request requires local review and PIN approval.
- **Fallback Banner Protection:** Connection approval banners only appear as a fallback when no wallet popup window is already open, preventing duplicate prompts.

---

## Browser Extension Details

### Google Chrome Extension
- **Chrome Web Store:** https://chromewebstore.google.com/detail/spider-vault/jfhaclclifggggclkpeakpgddohpdbmm
- **Extension ID:** `jfhaclclifggggclkpeakpgddohpdbmm`
- **Archive Package (in repo):** [`assets/downloads/Spider-Vault-v1.6.5-ChromeWebStore.zip`](assets/downloads/Spider-Vault-v1.6.5-ChromeWebStore.zip)

### Mozilla Firefox Extension
- **Firefox Add-ons (EN):** https://addons.mozilla.org/en-US/firefox/addon/spider_vault/
- **Firefox Add-ons (FR):** https://addons.mozilla.org/fr/firefox/addon/spider_vault/
- **Gecko ID:** `vault@luxaecosystem.xyz`
- **Current Version:** `v2.0.2` (`public`)

### Microsoft Edge Extension (Submission in Review)
- **Category:** Developer Tools
- **Visibility:** Public
- **Language:** English (United States)
- **Status:** `v2.0.0` — **In review** (Microsoft typically responds within 7 business days)
- **Product ID:** `e51d4488-f813-4b83-9de9-4aae6d07f216`
- **Store ID:** `0RDCKBVGDL9G`
- **CRX ID:** `hdgmcjfjfdngcgbejbpbefmmjldclngf`
- **Direct URL:** Will be linked here as soon as Microsoft approves the listing.

<details>
<summary>Microsoft Edge Public Key</summary>

```text
MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAm3WsnA6J5FGUTp3G5lER
KY/4nV0JLvD4Y5zrW/xkXa1Q2M15dAoNrmrHwRYRspzvSLC5GVJp8DfNb6/70JIT
NPG+kCC1BXl0izg6zUTke1Iso/Es0yHKDNKOg8rqHTF1/9skIWs3ebQTIaGxELKv
pbZvOX7Iqe0dqx+UKqYgNfYVB8dB4Fe2h/bq4Khl7xfMYBN1x3fpvzEniszvc1fr
pcDe9TAwLSBev4YyS4Oamkl8fNlyYnfTGmfdCG7lspcyJCE/efI1SrhH54w+epgD
ekogH1iPVOKKDcvQRK56yUccgq25h6jM3FpJGzD+6oQmBROZXd0Sx+mtHjVVzSNI
PQIDAQAB
```

</details>

---

## Android APK — Beta (`v2.0.1` / Version Code 22)

> **Note:** Direct Android APK build (**not yet available on Google Play Store**). The official Google Play Store link will be published here once the final listing is live. Signed with the same official release keystore, so it updates cleanly over `v1.6.4` without losing data.

- **Direct Download (v2.0.1):** [Spider-Vault-2.0.1.apk](assets/downloads/Spider-Vault-2.0.1.apk)
- **Direct Download (Latest):** [Spider-Vault.apk](assets/downloads/Spider-Vault.apk)
- **SHA-256:** `b279e2a99b82ed981450c94383ab1354c0d9af6761c44447781585ca927551c4`
- **File Size:** 9.42 MB (9,874,868 bytes)
- **Auto-Update Endpoint:** [`assets/app/version.json`](assets/app/version.json)
- **Previous Beta (v1.6.4):** [Spider-Vault-1.6.4.apk](assets/downloads/Spider-Vault-1.6.4.apk)
- **Google Play Store:** *Final link will be added once published.*

---

## Developer Integration

- **CosmosKit Package:** [`cosmos-kit-spider-vault`](cosmos-kit-spider-vault/)
