# Project Overview: Post-Quantum Cryptocurrency

## 1. Summary

A greenfield cryptocurrency whose transaction signatures are post-quantum from block zero. Legacy chains (Bitcoin, Ethereum) rely on ECDSA/Ed25519, which a future quantum computer can break with Shor's algorithm. Retrofitting them is slow and forces fund migration. A "quantum-native" chain avoids that.

**Core principle: change as little as possible.** Only the signature scheme needs to be post-quantum. Everything else stays conventional.

- **Strategically**, now is a strong window: PQC dominates crypto and cybersecurity headlines, and institutions are mandating PQC readiness.
- **Technically**, it is harder: signatures are 20x to 70x larger than classical ones, and some cryptographic assumptions are still being tested.

See [`archive/notes.txt`](archive/notes.txt) for the market-timing and risk analysis behind these decisions.

---

## 2. What Needs to Be Post-Quantum

| Component | Quantum-safe? | What to use |
| --- | --- | --- |
| Hashing (blocks, Merkle trees, addresses) | Already fine (Grover only halves effective bits) | SHA-256 or SHA3-256 (256-bit output) |
| Transaction signatures | **Broken by Shor's algorithm** | ML-DSA (FIPS 204) |
| P2P transport encryption | Optional at first | ML-KEM (FIPS 203) via hybrid TLS/Noise, added later |

**Never implement the crypto yourself.** Use `liboqs`, or the RustCrypto `ml-dsa` crate.

---

## 3. Decisions

### Decision: ML-DSA-44

**v1 uses ML-DSA-44 (FIPS 204) as the only signature scheme.**

| Parameter | Size |
| --- | --- |
| Public key | 1,312 B |
| Signature | 2,420 B |

Rationale: fast, simple, standardized, and the leanest safe choice. Versioned addresses and transactions keep a migration path open. Hybrid signatures are deferred.

### Decision: Rust

**The node, wallet core, and tooling are written in Rust.**

- **Crypto libraries:** RustCrypto's `ml-dsa` crate implements FIPS 204 in pure Rust. `liboqs` bindings are the fallback or cross-check.
- **Memory safety:** A node parses untrusted network input. Rust avoids the memory-corruption bugs that make C/C++ nodes risky, and `zeroize` plus constant-time helpers make secret-key handling easier.
- **Ecosystem:** `rust-libp2p` is the most mature libp2p implementation, and Substrate, Solana, and Near provide reference codebases.
- **Performance:** Verifying many 2.4 KB signatures is CPU- and bandwidth-bound, and Rust has no garbage-collector pauses.

Alternatives considered: Go with Cosmos SDK/CometBFT (faster path to a testnet, but inherits a lot of framework code, which cuts against "lean"), C/C++ (higher memory-safety risk, no real upside), and Python/TypeScript (prototyping and wallet tooling only).

### Signature scheme options considered

- **ML-DSA-44:** public key 1,312 B, signature 2,420 B. Fast, simple, and the leanest safe choice. **Chosen.**
- **Falcon / FN-DSA:** smaller signatures (~666 B), but needs constant-time floating-point arithmetic, which is a known implementation risk. Skip for an MVP.
- **SLH-DSA (SPHINCS+):** hash-only assumptions, but signatures are ~8 KB or more. Too heavy without aggregation or ZK compression.

Signature size is what makes a PQ chain heavy: a transaction is ~2.5 KB instead of ~200 B. Design around that.

---

## 4. Design Choices That Keep It Lean

1. **Account model, not UTXO.** Simpler state, one signature per transfer.
2. **No scripting or smart contracts** in v1. Transfers only.
3. **Small BFT proof-of-stake validator set, not proof-of-work.** PoW wastes energy and offers no benefit here. Keep the set small because each vote carries a large signature.
4. **Address = hash(public key).** Reveal the public key only when the account first spends.
5. **Version byte on addresses and transactions.** This is the lean form of crypto-agility: you can migrate schemes later without building full account abstraction up front.
6. **Keep signatures separate from the transaction body** (SegWit-style) so nodes can prune old signatures.
7. **Don't build your own networking or consensus.** Use libp2p for networking, and CometBFT/Cosmos SDK or Substrate with a custom key type for consensus. Write a minimal BFT loop only if you want full control.
8. **Hybrid signatures are optional.** They double the verification work and add bytes. Start with ML-DSA alone plus the version byte, and add a hybrid scheme only if the threat model demands it.

---

## 5. Architectural Rules (Protection From Early Obsolescence)

1. **Enforce crypto-agility.** Never hardcode one signature scheme into the protocol. In v1 this means the version byte on addresses and transactions. Account abstraction and governance-driven algorithm swaps are the longer-term form.
2. **Consider hash-based signatures** for long-term security. They rely on conservative, battle-tested math. Use aggregation or zero-knowledge proofs to compress their large sizes. Not in v1.
3. **Use hybrid signatures** (Ed25519 + ML-DSA or SLH-DSA) only if the threat model demands it. Deferred.

---

## 6. Leave Out of v1

Privacy features and zero-knowledge proofs, multiple signature schemes, sharding, bridges, and a custom VM. Each multiplies the work and the attack surface.

---

## 7. Caveats

- The hard parts are consensus correctness, economics, and adoption, not the cryptography.
- PQ signatures reduce throughput and increase bandwidth. Expect tens of transactions per second, not thousands.
- Almost no mainstream hardware wallets or Web3 browser extensions support PQC signing yet. Wallet infrastructure, RPC libraries, and verifiers must be built and audited from scratch.
- Launching a real token has legal and regulatory implications. Check them before mainnet.
- Get an independent security audit before anything holds real value.

---

## 8. MVP Order

1. Key generation, address derivation, signing and verification, with test vectors.
2. Transaction format with a nonce and a version byte.
3. Single-node ledger with account state and a persistent store.
4. Block production and small validator-set BFT consensus.
5. P2P gossip and sync.
6. Public testnet, then an independent security audit before anything holds real value.

The detailed task list lives in [`specs/spec-roadmap.md`](specs/spec-roadmap.md).
