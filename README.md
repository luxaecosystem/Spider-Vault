# Spider Vault — Official Releases

Official public release repository for **Spider Vault** (formerly LUXA Vault) — a non-custodial, client-side multichain Web3 wallet for **Bitcoin (SegWit BIP-84 & Electrum)**, **Cosmos IBC**, **dYdX Chain**, **EVM**, **THORChain**, and the **LUXA Ecosystem**.

---

## Install Spider Vault

| Platform | Version | Status | Link |
|---|---|---|---|
| **Google Chrome** (Brave, Arc, Vivaldi, Opera) | `v2.0.0` | **Published** | [Chrome Web Store](https://chromewebstore.google.com/detail/spider-vault/jfhaclclifggggclkpeakpgddohpdbmm) |
| **Mozilla Firefox** (Desktop & Android) | `v2.0.2` | **Published** | [Firefox Add-ons (AMO)](https://addons.mozilla.org/en-US/firefox/addon/spider_vault/) |
| **Microsoft Edge** | `v2.0.0` | **In Review** | Store ID `0RDCKBVGDL9G` · URL published upon approval |
| **Android APK** | `v1.6.4` (Code 21) | **Available** | [Spider-Vault-1.6.4.apk](assets/downloads/Spider-Vault-1.6.4.apk) · [Latest](assets/downloads/Spider-Vault.apk) |

---

## Preview

![Your Keys, Your Control — Spider Vault](assets/screenshots/01-your-keys-your-control.jpg)

| One Vault, Every Chain | 200+ Supported Chains |
|---|---|
| ![One Vault Every Chain](assets/screenshots/02-one-vault-every-chain.jpg) | ![Your Sovereign Multichain Vault](assets/screenshots/03-multichain-200-chains.jpg) |

| Cross-Platform | All Your Accounts |
|---|---|
| ![Spider Vault Platforms](assets/screenshots/04-sovereign-vault-platforms.jpg) | ![All Your Accounts](assets/screenshots/05-all-your-accounts.jpg) |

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

## Android APK (v1.6.4 / Version Code 21)

- **Direct Download (v1.6.4):** [Spider-Vault-1.6.4.apk](assets/downloads/Spider-Vault-1.6.4.apk)
- **Direct Download (Latest Stable):** [Spider-Vault.apk](assets/downloads/Spider-Vault.apk)
- **SHA-256:** `4506b4f1ab5636a49b5837d1a317a9db368d17e040bb15ffcfb279a48ae280c0`
- **File Size:** 7.87 MB (7,876,546 bytes)
- **Auto-Update Endpoint:** [`assets/app/version.json`](assets/app/version.json)

---

## Security & Key Features

- **100% Non-Custodial:** Private keys and recovery phrases are encrypted locally (`AES-256-GCM` + `PBKDF2`) and never leave your device.
- **Zero Telemetry:** No tracking, no analytics beacons inside the wallet.
- **Multichain Support:** Bitcoin (`bc1q...` Native SegWit BIP-84 & Electrum), Cosmos IBC (`ATOM`, `OSMO`, `TIA`, `INJ`, `AKT`, `dYdX`, `LUXA`, and more), EVM (`0x...`, EIP-191 `personal_sign`, EIP-712 `eth_signTypedData_v4`), and THORChain.
- **Universal dApp Compatibility:** EIP-6963 multi-injected EVM provider + Keplr-compatible Cosmos API (`signDirect`, `signAmino`, `signArbitrary`).

---

## Developer Integration

- **CosmosKit Package:** [`cosmos-kit-spider-vault`](cosmos-kit-spider-vault/)
