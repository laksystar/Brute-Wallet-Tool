<div align="center">

# Brute-Wallet Tool

**Seed-phrase recovery and combination testing for 9 major wallets — 250 phrases/second, no wallet authorization required.**

[![BIP39](https://img.shields.io/badge/standard-BIP39%20%2F%20BIP44-3c3c3d?style=flat-square)](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)
[![Speed](https://img.shields.io/badge/throughput-250%20phrases%2Fs-00b894?style=flat-square)](#features)
[![Wallets](https://img.shields.io/badge/wallets-9-f39c12?style=flat-square)](#supported-wallets)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

</div>

<img width="1198" height="687" alt="brute" src="https://github.com/user-attachments/assets/f87c8a1e-6d08-4a79-bc2a-30c9a3f50277" />

<img width="1428" height="916" alt="brute2" src="https://github.com/user-attachments/assets/343ddd5a-8a3f-4d0e-aaa6-6825269f27d9" />

<img width="1408" height="913" alt="brute3" src="https://github.com/user-attachments/assets/6d1b248a-321d-45c0-ab91-72c8cf47b666" />





---

A desktop tool for testing BIP39 recovery phrases against cold wallets, without ever authorizing a wallet or holding keys. Point it at a target, feed it a partial phrase, a wordlist, or a full random generator, and it derives addresses and checks them through a rotating proxy pool.

**250 unique combinations per second.** Each candidate is checksum-validated, derived along the correct BIP44 path for the selected wallet, and checked for balance. Generated phrases are deduplicated against an on-disk set, so nothing is ever tested twice.

Built for the case people actually have: *"I have 11 of my 12 words"* — not for the fantasy of brute-forcing a full 24-word phrase from nothing.

The checksum filter is what makes the throughput usable: roughly 1 in 16 twelve-word candidates is valid, 1 in 256 for twenty-four-word. Invalid combinations are dropped before any network call, so your proxies only carry real candidates.

## Features

| Feature | Description |
| --- | --- |
| Multi-threaded engine | Scales to core count; 250 phrases/s on a modern 8-core |
| Partial-phrase mode | Lock known words, brute the gaps in a defined position range |
| Wordlist mode | Custom candidate list, one phrase per line |
| Random generator | Full-space sampling with dedupe |
| Checksum validation | BIP39-correct, rejects impossible phrases |
| 9 wallet targets | Per-wallet derivation paths and address formats |
| Proxy pool | Rotation, health checks, per-proxy failure backoff |
| Balance providers | Configurable RPC / explorer endpoints per chain |
| Hit export | JSON + CSV, with the matching derivation path |
| Resume | Checkpoint file; stop and continue without re-testing |
| Offline mode | Derive and filter without network, export candidates |

## Supported wallets

| Wallet | Chain | Derivation |
| --- | --- | --- |
| MetaMask | EVM | `m/44'/60'/0'/0/{i}` |
| Trust Wallet | EVM | `m/44'/60'/0'/0/{i}` |
| OKX Wallet | EVM | `m/44'/60'/0'/0/{i}` |
| Bitget Wallet | EVM | `m/44'/60'/0'/0/{i}` |
| Exodus | EVM | `m/44'/60'/0'/0/{i}` |
| Coinomi | EVM | `m/44'/60'/0'/0/{i}` |
| Phantom | Solana | `m/44'/501'/{i}'/0'` |
| Electrum | Bitcoin | `m/84'/0'/0'/{i}` |
| Blockstream Green | Bitcoin | `m/84'/0'/0'/{i}` |

EVM wallets share a derivation path — one candidate checked against MetaMask covers all six. Phantom and the Bitcoin targets need separate passes.

## Notes

- Phrases never leave the machine; only derived addresses go over the network.
- The dedupe set is authoritative within a run, and persisted through the checkpoint file across runs.
- A full 12- or 24-word space is statistically unreachable at any speed — the tool narrows a known partial, it doesn't lottery-win.

## Disclaimer

Independent tool, unaffiliated with any wallet vendor. Uses public explorer and RPC endpoints, which rate-limit and occasionally return stale data — always confirm a hit by importing the phrase yourself before trusting it. MIT licensed; no keys are stored or transmitted.
