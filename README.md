# Armaxcore

Armaxcoin is an open-source, Layer-1 Proof-of-Work (PoW) cryptocurrency engineered for post-quantum transaction security (NIST FIPS 204, ML-DSA-65), accessibility, and high performance across commodity personal computers and ARM-based devices (Armbian, Raspberry Pi 4/5, Orange Pi).

---

## Core Network & Consensus Parameters

| Parameter | Testnet (`ARMX-TESTNET-1`) | Mainnet (`ARMX-MAINNET-1` — Locked Provisional Staging) |
|---|---|---|
| **Launch Status** | **Active Public Testnet** | **Locked (`core.MainnetLaunched = false`); Provisional & Subject to Change** |
| **Target Block Time** | 120 seconds (2 minutes) | 120 seconds (2 minutes) |
| **Difficulty Adjustment** | Armax-ASERT-AW (Block #13,335+; $\tau = 3600\text{s}$, 4h Surge Cap, TEDR Boost) | *Provisional Staging:* Armax-ASERT-AW (Block #1+; $\tau = 3600\text{s}$, 4h Surge Cap; TEDR disabled) |
| **Proof-of-Work Algorithm** | ArmaxHash v2 (BLAKE2b Stream-Fast, $H \ge 2500$); Historical: v1 & SHA-256d | *Provisional Staging:* ArmaxHash v2 (Block #1+); Immutable Genesis #0: SHA-256d |
| **Digital Signatures** | NIST FIPS 204 ML-DSA-65 (Quantum-Safe) | NIST FIPS 204 ML-DSA-65 (Quantum-Safe) |
| **Address Encoding** | BIP-173 Bech32 (`armx1...`, 63 characters) | BIP-173 Bech32 (`armx1...`, 63 characters) |
| **Initial Block Subsidy** | 60 tARMX (coinbase at index 0) | 60 ARMX (coinbase at index 0) |
| **Halving Interval** | Every 1,050,000 blocks (~4 years) | Every 1,050,000 blocks (~4 years) |
| **Maximum Supply Cap** | 126,000,000 tARMX | 126,000,000 ARMX |
| **Coinbase Maturity** | **10 confirmations** | *Provisional:* **100 confirmations** |
| **Max Reorg Depth** | 720 blocks (`MaxReorganizationDepth`) | *Provisional:* 720 blocks (`MaxReorganizationDepth`) |
| **Block Size / Tx Limit** | MaxBlockSize = 2 MB, MaxTxSize = 20 KB, 1,000 txs/block (`TxBinaryV1` at #20,000 -> 375 user txs) | *Provisional Staging:* MaxBlockSize = 2 MB, MaxTxSize = 20 KB, 1,000 txs/block (`TxBinaryV1`, C1/C2 & C6 `+600s`) |
| **P2P Gossip Port** | `19335` (TCP, TLS 1.3 with TOFU) | `19334` (TCP, TLS 1.3 with TOFU) |
| **JSON-RPC Port** | `127.0.0.1:19333` (Strictly Loopback) | `127.0.0.1:19332` (Strictly Loopback) |
| **Public Seed Nodes** | `testnet-seed1.armax-coin.cloud:19335`<br>`testnet-seed2.armax-coin.cloud:19335`<br>`testnet-seed3.armax-coin.cloud:19335` | TBA prior to mainnet launch freeze |

---

## Quickstart: Running on Mainnet

All binaries default to the active Mainnet status.

### 1. Download & run

Pre-compiled binaries and signatures are published on [GitHub Releases](https://github.com/armaxcore/armax-coin/releases/tag/v1.0.0)

### 2. Launch the Desktop Wallet (`armgui`) or Full Node Daemon (`armcoind`)

**1-Click Desktop Wallet GUI v2 (`armgui`):** Double-click `armgui.exe` on Windows (native WebView2 window with **Minimize to System Tray**, Multi-Wallet switcher, and **CPU Miner** tab featuring `"Waiting for Sync"` pre-sync protection) or run `./armgui` on Linux/WSL/macOS (automatically falls back to `~/.config/ArmaxCoin` and opens your browser). When no local daemon is running, `armgui` starts an embedded testnet node automatically.

For headless servers, start `armcoind` directly:

```bash
# Linux / macOS / ARM64
./armcoind

# Windows
.\armcoind.exe
```
The daemon connects to public seed nodes, initiates chunked IBD, and binds RPC strictly to `127.0.0.1:19333`.

---

### 3. Create a Quantum-Safe Keystore

```bash
# Create a new wallet keystore (-file is primary; -wallet is an alias):
./armwallet -create -file my_wallet.json

# Display recipient address (armx1...):
./armwallet -address -file my_wallet.json
```
> [!TIP]
> Record your 24-word recovery phrase on paper. Keystores are encrypted via Argon2id + AES-256-GCM with `0600` permissions; the keystore passphrase must be at least 12 characters. To restore safely without process-table exposure, always use `./armwallet -restore-interactive`.

---

### 4. Start Mining

```bash
# Option A: Standalone multi-threaded CPU miner (solo against local armcoind):
./armminer -miner <YOUR_ARMX_ADDRESS> -threads 4

# Option B: Encrypted Stratum TLS pool client:
./armminer -pool stratum+ssl://pool.example.com:3443 -user <YOUR_ARMX_ADDRESS>.worker1 -pass x -threads 4

# Option C: Internal daemon background mining (or use the CPU Miner tab in armgui):
./armcoind -mine -miningthreads 4 -miner <YOUR_ARMX_ADDRESS>
```

---

### 5. Check Balance & Send Transactions

```bash
# Query balance from the daemon:
./armwallet -balance <YOUR_ARMX_ADDRESS>

# Send testnet coins (transfer 10 tARMX; -wallet is primary on armsend):
./armsend -to <RECIPIENT_ADDRESS> -amount 10 -wallet my_testnet_wallet.json
```
Newly mined block rewards require **100 confirmations** on Mainnet before becoming spendable.

---

## Known Limitations & Threat Model Summary

- **P2P Transport Security:** Traffic is encrypted with TLS 1.3 using a persistent, self-signed ECDSA P-256 node identity (`p2ptls.pem`). TOFU pins remote certificate public-key fingerprints after first contact; initial contact remains vulnerable to an active man-in-the-middle unless fingerprints are distributed out-of-band.
- **Quantum Preimage Security:** Transaction signatures use NIST FIPS 204 ML-DSA-65 (resistant to Shor's algorithm). PoW hashing (historical SHA-256d and active BLAKE2b ArmaxHash v2) is subject only to quadratic speedup under Grover's algorithm (~128 bits post-quantum security).
- **Early Network Centralization:** Testnet hashrate is modest, leaving early chains susceptible to transient 51% reorganizations bounded by `MaxReorganizationDepth = 720`.
- **Hardware Requirements:** ML-DSA-65 modular polynomial arithmetic introduces measurable verification latency on low-power ARM devices. Compiling from source requires Go 1.27 or higher (`crypto/mldsa`).

---

## Get Involved & Contributing

**Armaxcore is an open-source community project.** See something that can be improved? Join the discussion, report it, or send a Pull Request.

---

## License & Support

Armaxcoin is released under the [MIT License](LICENSE).
