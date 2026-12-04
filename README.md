# Post-Quantum Cryptocurrency: Timing & Design Considerations

## Summary

**Strategically, yes.** From a narrative and market-demand standpoint, right now is an ideal window, as quantum security is dominating crypto and cybersecurity headlines.

**Technically, it is harder.** Building a PQC cryptocurrency today comes with steep performance penalties and newly emerging cryptographic uncertainties that require careful architectural choices.

---

## Why It Is a Strong Time (Market & Narrative Timing)

- **Peak market urgency:** Quantum risk has shifted from a distant theoretical debate to an active market catalyst. Following urgent advisories from the U.S. NSA and UK NCSC accelerating PQC transitions, major legacy chains like Bitcoin and Ethereum have faced sharp market scrutiny. Their current elliptic-curve signatures (ECDSA/Ed25519) are vulnerable to future quantum attacks.
- **Legacy chains move slowly:** Retrofitting established blockchains without breaking backwards compatibility, or forcing users to migrate billions of dollars in unspent funds, is notoriously slow. Bitcoin's formal post-quantum signature proposals aren't expected until 2027. A greenfield blockchain built "quantum-native" from block zero avoids legacy migration friction entirely.
- **Institutional & enterprise alignment:** Governments and financial institutions are actively mandating PQC readiness. A network compliant with NIST PQC standards from day one is well positioned for institutional custody, enterprise tokenization, and regulated financial use cases.

---

## Why It Is Tricky Right Now (Technical & Cryptographic Hurdles)

### Severe signature & key bloat

Unlike encrypted messaging (where PQC is only needed once during a handshake), a blockchain must store and broadcast a digital signature for *every single transaction* forever. Post-quantum signatures are 20x to 70x larger than classical ones.

| Algorithm | Public Key Size | Signature Size | Blockchain Impact |
| --- | --- | --- | --- |
| **ECDSA / Ed25519** *(current standard)* | ~32–33 bytes | ~64–72 bytes | Baseline |
| **FN-DSA-1024** *(Falcon, draft)* | 1,793 bytes | 1,280 bytes | ~20x larger; complex floating-point math |
| **ML-DSA-87** *(Dilithium)* | 2,592 bytes | 4,627 bytes | ~70x larger; heavy ledger bloat & bandwidth |
| **SLH-DSA** *(SPHINCS+)* | 32–64 bytes | ~8,000–49,000 bytes | Tiny keys, massive signatures; slow signing |

### New AI-driven cryptanalysis risks

AI models are now accelerating mathematical research into cryptography. Anthropic disclosed research showing a theoretical quantum attack method targeting structured lattice algorithms like **ML-KEM** and **ML-DSA**. Independent cryptographers confirmed the attack is "galactic" (it requires impractical computing resources far beyond real-world settings). It still served as a wake-up call: hardcoding a single PQC algorithm into your consensus layer today could leave you exposed if mathematical shortcuts improve.

### Tooling & hardware wallet gaps

Almost no mainstream hardware wallets (Ledger, Trezor) or standard Web3 browser extensions natively support PQC signing yet. You would have to build and audit your own wallet infrastructure, RPC libraries, and zero-knowledge/rollup verifiers from scratch.

---

## Best Practices If You Build Now

Three architectural rules will protect the project from early obsolescence:

1. **Enforce crypto-agility.** Never hardcode one signature scheme into the protocol. Use account abstraction so user accounts can dynamically verify different signature types, and swap algorithms cleanly via governance if a math flaw emerges.
2. **Consider hash-based signatures.** Hash functions rely on conservative, battle-tested math rather than newer lattice assumptions. Both Ethereum and Bitcoin researchers increasingly favor hash-based schemes (like SLH-DSA variants) for long-term blockchain security, using aggregation or zero-knowledge proofs to compress their large sizes.
3. **Use hybrid signatures.** Combine a fast classical signature (like Ed25519) with a post-quantum signature (like ML-DSA or SLH-DSA). An attacker must then break *both* systems to forge a transaction.

---

## Keeping It Lean

**Core principle: change as little as possible.** Only the signature scheme needs to be post-quantum. Everything else can stay conventional.

### What actually needs to be post-quantum

| Component | Quantum-safe? | What to use |
| --- | --- | --- |
| Hashing (blocks, Merkle trees, addresses) | Already fine (Grover only halves effective bits) | SHA-256 or SHA3-256 (256-bit output) |
| Transaction signatures | **Broken by Shor's algorithm** | ML-DSA (FIPS 204) |
| P2P transport encryption | Optional at first | ML-KEM (FIPS 203) via hybrid TLS/Noise, added later |

Never implement the crypto yourself. Use `liboqs`, or the RustCrypto `ml-dsa` crate if working in Rust.

### Decision: ML-DSA-44

**v1 uses ML-DSA-44 (FIPS 204) as the only signature scheme.**

| Parameter | Size |
| --- | --- |
| Public key | 1,312 B |
| Signature | 2,420 B |

Rationale: fast, simple, standardized, and the leanest safe choice. Versioned addresses and transactions keep a migration path open (see below). Hybrid signatures are deferred.

### Decision: Rust

**The node, wallet core, and tooling are written in Rust.**

- **Crypto libraries:** RustCrypto's `ml-dsa` crate implements FIPS 204 in pure Rust. `liboqs` bindings are the fallback or cross-check.
- **Memory safety:** A node parses untrusted network input. Rust avoids the memory-corruption bugs that make C/C++ nodes risky, and `zeroize` plus constant-time helpers make secret-key handling easier.
- **Ecosystem:** `rust-libp2p` is the most mature libp2p implementation, and Substrate, Solana, and Near provide reference codebases.
- **Performance:** Verifying many 2.4 KB signatures is CPU- and bandwidth-bound, and Rust has no garbage-collector pauses.

Alternatives considered: Go with Cosmos SDK/CometBFT (faster path to a testnet, but inherits a lot of framework code, which cuts against "lean"), C/C++ (higher memory-safety risk, no real upside), and Python/TypeScript (prototyping and wallet tooling only).

### Signature scheme options considered

- **ML-DSA-44:** public key 1,312 B, signature 2,420 B. Fast, simple, and the leanest safe choice.
- **Falcon / FN-DSA:** smaller signatures (~666 B), but needs constant-time floating-point arithmetic, which is a known implementation risk. Skip for an MVP.
- **SLH-DSA (SPHINCS+):** hash-only assumptions, but signatures are ~8 KB or more. Too heavy without aggregation or ZK compression.

Signature size is what makes a PQ chain heavy: a transaction is ~2.5 KB instead of ~200 B. Design around that.

### Design choices that keep it lean

1. **Account model, not UTXO.** Simpler state, one signature per transfer.
2. **No scripting or smart contracts** in v1. Transfers only.
3. **Small BFT proof-of-stake validator set, not proof-of-work.** PoW wastes energy and offers no benefit here. Keep the set small because each vote carries a large signature.
4. **Address = hash(public key).** Reveal the public key only when the account first spends.
5. **Version byte on addresses and transactions.** This is the lean form of crypto-agility: you can migrate schemes later without building full account abstraction up front.
6. **Keep signatures separate from the transaction body** (SegWit-style) so nodes can prune old signatures.
7. **Don't build your own networking or consensus.** Use libp2p for networking, and CometBFT/Cosmos SDK or Substrate with a custom key type for consensus. Write a minimal BFT loop only if you want full control.
8. **Hybrid signatures are optional.** They double the verification work and add bytes. Start with ML-DSA alone plus the version byte, and add a hybrid scheme only if the threat model demands it.

### Leave out of v1

Privacy features and zero-knowledge proofs, multiple signature schemes, sharding, bridges, and a custom VM. Each multiplies the work and the attack surface.

### MVP order

1. Key generation, address derivation, signing and verification, with test vectors.
2. Transaction format with a nonce and a version byte.
3. Single-node ledger with account state and a persistent store.
4. Block production and small validator-set BFT consensus.
5. P2P gossip and sync.
6. Public testnet, then an independent security audit before anything holds real value.

### Caveats

- The hard parts are consensus correctness, economics, and adoption, not the cryptography.
- PQ signatures reduce throughput and increase bandwidth. Expect tens of transactions per second, not thousands.
- Launching a real token has legal and regulatory implications. Check them before mainnet.
