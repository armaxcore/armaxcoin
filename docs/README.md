# Armaxcoin Documentation

This documentation directory contains official user guides, operator manuals, specifications, and verification runbooks for **Armaxcore** (`armax-coin`).

## 1. Getting Started & User Guides

- [Project Overview & Quickstart](../README.md): High-level introduction, key features, and architecture.
- [Public Testnet Guide](TESTNET.md): Comprehensive node setup, 1-click Desktop GUI v2 (`armgui`), building from source, wallet management, transactions, and mining.
- [Mining Guide](MINING_GUIDE.md): Solo CPU mining, thread tuning, Stratum TCP/TLS setup, and Armax-ASERT-AW difficulty details.
- [Build and Compilation Guide](BUILD.md): Step-by-step toolchain and cross-compilation instructions.
- [Development Support](../SUPPORT.md): Official developer contact and voluntary contribution channels.

## 2. Technical Specifications & Architecture

- [Consensus, Cryptography & Network Specification](CONSENSUS_AND_NETWORK.md): Armax-ASERT-AW & LWMA-1 difficulty adjustment, NIST FIPS 204 ML-DSA-65 signatures, `TxBinaryV1` binary block sizing, and ArmaxHash v2 PoW specification.
- [Consensus Improvement Proposals (C1–C6)](security/consensus-proposals.md): Design history, implementation status, and Block `#20,000` Proposal C6 specification.
- [Architecture Overview](architecture/README.md): Engineering boundaries, consensus invariants, and repository taxonomy.
- [Performance & Wire Size Benchmarks](PERF.md): Wire size metrics, `TxBinaryV1` binary block accounting (`375` user ML-DSA-65 txs / 2 MB block at `#20,000`), post-quantum signature size analysis, and mempool throughput.
- [Security Disclosure Policy](../SECURITY.md): Vulnerability reporting channels, threat boundaries, and security review process.