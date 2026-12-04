# Engineering Roadmap & Sprint Specifications: Post-Quantum Cryptocurrency

- **Project**: Post-Quantum Cryptocurrency (`celluloze`)
- **Document**: Technical Specification & Sprint Roadmap
- **Reference Documents**: [`project-overview.md`](../project-overview.md), [`project-structure.md`](../project-structure.md), [`code-build.md`](../code-build.md)
- **Target Architecture**: Rust Cargo multi-crate workspace (`pq-crypto`, `pq-types`, `pq-ledger`, `pq-consensus`, `pq-network`, `pq-node`, `pq-wallet`), ML-DSA-44 signatures, account model, small-validator-set BFT proof-of-stake, libp2p
- **Status**: Active Specification
- **Created**: 2026-12-04
- **Source**: MVP order in `README.md` and section 8 of [`project-overview.md`](../project-overview.md)

> Effort figures are initial planning estimates, not commitments. Revise them when a sprint's own spec is written.

---

## 1. Executive Roadmap Overview

The project is a greenfield cryptocurrency whose transaction signatures are post-quantum from block zero. **Core principle: change as little as possible.** Only the signature scheme is post-quantum; everything else stays conventional. Development is split into sequential, milestone-driven sprints. Sprints 0 to 6, including the design-spec Sprint 0.5, are v1 (derived from the MVP order). Independent review checkpoints follow Sprints 1 and 4, and the full audit follows Sprint 6. Sprints F1 to F10 are post-v1. F1 to F9 cover every item deferred from v1, and F10 adds light clients. v1 includes small design hooks so that F10 never needs a hard fork of the state commitment.

| Sprint | Milestone | Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| **Sprint 0** | **Project Scaffold** | Cargo workspace, container-native `Dockerfile` and `docker-compose.yml` (`build` and `test` services), manual-trigger CI workflow. | **Next** |
| **Sprint 0.5** | **Design Specs** | Threat model, economics and fees, size and state-growth limits, upgrade and hard-fork process, genesis, written protocol spec. Written before the code that depends on them. | **Planned** |
| **Sprint 1** | **Keys & Signatures** (`pq-crypto`) | ML-DSA-44 key generation, address = hash(public key), signing and verification, known-answer test vectors, secret-key zeroizing. **Review checkpoint 1: independent crypto review.** | **Planned** |
| **Sprint 2** | **Transaction Format** (`pq-types`) | Transaction with nonce and version byte, signature kept separate from the body, canonical serialization, limits taken from the design specs. | **Planned** |
| **Sprint 3** | **Single-Node Ledger** (`pq-ledger`) | Account-model state, persistent store, transaction validation, public-key reveal on first spend, **minimal offline wallet CLI** (`pq-wallet`). | **Planned** |
| **Sprint 4** | **Consensus** (`pq-consensus`) | Block production and small validator-set BFT proof-of-stake. **Review checkpoint 2: independent consensus and ledger review.** | **Planned** |
| **Sprint 5a** | **Networking, RPC & Wallet** (`pq-network`) | libp2p peer discovery, gossip and sync, **node RPC and online wallet CLI** so the testnet is usable. | **Planned** |
| **Sprint 5b** | **Operations & Release Readiness** | Metrics, structured logging and health endpoints, validator key safety with double-sign protection, release signing and SBOM, security disclosure. | **Planned** |
| **Sprint 6** | **Testnet & Audit** | Public testnet, then a full independent security audit (which re-checks both earlier review checkpoints) before anything holds real value. | **Planned** |
| **Sprint F1** | **Wallet & Hardware Support** | Hardware wallet support, own wallet and RPC libraries. | **Future / Needs spec** |
| **Sprint F2** | **Transport Encryption** | ML-KEM (FIPS 203) transport encryption via hybrid TLS/Noise. | **Future / Needs spec** |
| **Sprint F3** | **Hybrid Signatures** | Ed25519 + ML-DSA hybrid, built on the version byte. | **Future / Needs spec** |
| **Sprint F4** | **Hash-Based Signatures** | SLH-DSA (SPHINCS+) with aggregation or ZK compression. | **Future / Needs spec** |
| **Sprint F5** | **Multi-Scheme Accounts** | Multiple signature schemes, crypto-agility through the version byte. | **Future / Needs spec** |
| **Sprint F6** | **Privacy** | Privacy features and zero-knowledge proofs. | **Future / Needs spec** |
| **Sprint F7** | **Execution Layer** | Custom VM. | **Future / Needs spec** |
| **Sprint F8** | **Scaling** | Sharding, informed by real testnet throughput data. | **Future / Needs spec** |
| **Sprint F9** | **Interoperability** | Bridges, after audit of the core chain. | **Future / Needs spec** |
| **Sprint F10** | **Light Clients** | Verify headers, validator-set changes and account balances without running a full node, using Merkle state proofs and commit signatures. Built on hooks added in Sprints 0.5, 3 and 4. | **Future / Needs spec** |

### Dependency Flow

```
pq-crypto ──► pq-types ──► pq-ledger ──► pq-consensus ──► pq-node
                                  ▲                            ▲
                                  └──────── pq-network ────────┘
```

Dependencies flow one way. `pq-network` does not validate business rules. `pq-consensus` never hardcodes a signature scheme.

---

## 2. Sprint 0: Project Scaffold (Specification)

> [!IMPORTANT]
> **Sprint 0 Primary Objective**: Create an empty but fully buildable Rust workspace whose builds, formatting, linting and tests run only inside containers, with a manually triggered CI workflow. No protocol logic is written in this sprint.

```
+----------------------------------------------------------------------------+
|                        CONTAINER-NATIVE BUILD LOOP                         |
+----------------------------------------------------------------------------+
|  Host (Windows)                                                            |
|   └─ docker compose run --rm build   ─►  release binaries                  |
|   └─ docker compose run --rm test    ─►  fmt, clippy, tests                |
|  Volumes: target_cache, cargo_cache  (never pruned)                        |
+----------------------------------------------------------------------------+
|  GitHub Actions: ci.yml, workflow_dispatch only (no push / PR / nightly)   |
+----------------------------------------------------------------------------+
```

---

### Task 0.1: Cargo Workspace Layout
- **Goal**: Create the multi-crate workspace described in [`project-structure.md`](../project-structure.md), one crate per MVP stage, so each stage builds and tests alone.
- **Estimated Effort**: 3 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **0.1.1 Root Workspace Configuration**:
  - Create root `Cargo.toml` with a `[workspace]` table and `resolver = "2"`.
  - Members: `crates/pq-crypto`, `crates/pq-types`, `crates/pq-ledger`, `crates/pq-consensus`, `crates/pq-network`, `crates/pq-node`, `crates/pq-wallet`.
  - Centralize shared metadata in `[workspace.package]` and shared dependencies in `[workspace.dependencies]`.
- [ ] **0.1.2 Empty Crate Skeletons**:
  - Each crate gets a `Cargo.toml` and a `src/lib.rs` (`pq-node` and `pq-wallet` also get `src/main.rs`).
  - Encode the one-way dependency flow in the crate manifests. No crate depends "upward".
- [ ] **0.1.3 Toolchain & Lint Configuration**:
  - Pin the Rust toolchain in `rust-toolchain.toml` (components `rustfmt`, `clippy`).
  - Add `rustfmt.toml` and workspace-wide lint settings (`unsafe_code = "forbid"` unless a crate documents why not).

---

### Task 0.2: Container-Native Build Environment
- **Goal**: Provide the `build` and `test` Compose services required by [`code-build.md`](../code-build.md) so no host toolchain is ever needed.
- **Estimated Effort**: 4 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **0.2.1 Dockerfile**:
  - Multi-stage image: a builder stage with the pinned toolchain, and a minimal runtime stage for `pq-node`.
- [ ] **0.2.2 docker-compose.yml**:
  - `build` service: `docker compose run --rm build` produces release binaries.
  - `test` service: `docker compose run --rm test` runs the test suite and accepts an overriding command (for `cargo fmt`, `cargo clippy`, scoped `-p <crate>` runs).
  - Named volumes `target_cache` and `cargo_cache`. Keep `RUSTFLAGS` and the cargo profile identical across services.
- [ ] **0.2.3 Scoped-Run Verification**:
  - Confirm `cargo check -p <crate> --all-targets`, `cargo clippy -p <crate> --all-targets -- -D warnings` and `cargo test -p <crate>` all run through `docker compose run --rm test`.
- [ ] **0.2.4 Supply-Chain Gate**:
  - Add `deny.toml` and make `cargo deny check` runnable in the `test` container (licenses, advisories, duplicate versions).

---

### Task 0.3: CI Workflow (Manual Trigger)
- **Goal**: Provide a remote verification path that preserves GitHub Actions quota.
- **Estimated Effort**: 2 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **0.3.1 `.github/workflows/ci.yml`**:
  - Trigger on `workflow_dispatch` only. The nightly `schedule` stays commented out. No per-push or PR trigger.
  - Steps run the same `docker compose` commands as local development: format check, Clippy, tests, `cargo deny check`.
- [ ] **0.3.2 Workspace Smoke Test**:
  - Add a trivial test per crate so the first full `docker compose run --rm test` run exercises every crate.

---

### Task 0.4: Sprint 0 Verification & Documentation
- **Goal**: Prove the scaffold works end to end and document how to use it.
- **Estimated Effort**: 2 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **0.4.1 Full Gate Run** (once, at the end, on an unchanged tree):
  - `docker compose run --rm test cargo fmt --all -- --check`
  - `docker compose run --rm test cargo clippy --workspace --all-targets -- -D warnings`
  - `docker compose run --rm test`
  - `docker compose run --rm build`
- [ ] **0.4.2 Update Docs**:
  - Update `context/code-build.md` section 6 (Status) and `context/project-structure.md` (Status: no longer "Proposed") to match what landed.
  - Update `README.md` with build and test instructions.

---

## 3. Sprint 0 Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `Cargo.toml` | Workspace root with shared metadata and dependencies |
| `rust-toolchain.toml`, `rustfmt.toml` | Pinned toolchain and formatting rules |
| `deny.toml` | Dependency licence and advisory policy |
| `crates/pq-*/` | Seven empty crate skeletons matching `project-structure.md` |
| `Dockerfile` | Multi-stage container build |
| `docker-compose.yml` | `build` and `test` services, cache volumes |
| `.github/workflows/ci.yml` | Manual-trigger CI |

---

## 4. Sprint 0 Definition of Done (DoD) Checklist

To mark **Sprint 0** complete and proceed to **Sprint 1 (Keys & Signatures)**, all criteria below must be satisfied:

- [ ] **Container Build**: `docker compose run --rm build` completes and produces release binaries.
- [ ] **Container Tests**: `docker compose run --rm test` passes with at least one test in every crate.
- [ ] **Formatting**: `docker compose run --rm test cargo fmt --all -- --check` shows zero diffs.
- [ ] **Linting**: `docker compose run --rm test cargo clippy --workspace --all-targets -- -D warnings` shows zero warnings.
- [ ] **Supply Chain**: `cargo deny check` passes inside the `test` container.
- [ ] **No Host Tooling**: No step requires host `cargo`, `rustc`, `cmake`, `make`, `gcc` or `clang`.
- [ ] **CI**: `ci.yml` exists, triggers on `workflow_dispatch` only, and one manual run passes.
- [ ] **Docs**: `code-build.md` and `project-structure.md` reflect the real scaffold.

---

## 5. Downstream Sprint Dependency Alignment

- **Enables Sprint 0.5 (Design Specs)**: the `docs/` folder and review workflow exist. The design specs need no build tooling, so this sprint can overlap the end of Sprint 0.
- **Enables Sprint 1 (Keys & Signatures)**: the `pq-crypto` crate exists and the scoped `docker compose run --rm test cargo test -p pq-crypto` loop works.
- **Enables Sprints 2 to 5**: every later crate already exists with the correct one-way dependencies.
- **Enables Sprint 6 (Testnet & Audit)**: the `build` service and CI path are the base for release images.

---

## 5A. Sprint 0.5: Design Specs (Specification)

> [!IMPORTANT]
> **Sprint 0.5 Primary Objective**: Write down the decisions that are cheap to make now and expensive to change later, before the code that depends on them: threat model, economics and fees, size and state-growth limits, upgrade process, genesis, and a normative protocol spec. This sprint produces documents, not code. Every later sprint cites these documents.

```
+----------------------------------------------------------------------------+
|  docs/threat-model.md ──┐                                                  |
|  docs/economics.md ─────┤                                                  |
|  docs/limits.md ────────┼──► docs/protocol-spec.md (normative, living)     |
|  docs/upgrade-process.md┤        │                                         |
|  docs/genesis.md ───────┘        ├─► Sprint 1  crypto choices              |
|                                  ├─► Sprint 2  size limits, wire format    |
|                                  ├─► Sprint 3  validation rules            |
|                                  ├─► Sprint 4  rewards, slashing, finality |
|                                  └─► Sprint 5a message limits, DoS rules   |
+----------------------------------------------------------------------------+
```

> Rule: a spec in this sprint may be revised later, but only by editing the document and recording why. Code must not silently diverge from it.

---

### Task 0.5.1: Threat Model
- **Goal**: State who the attackers are, what they want, and what is out of scope, so every design choice can be tested against it. Finalized later in Sprint 6, but a first full version exists now.
- **Estimated Effort**: 1 week
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **0.5.1.1 Assets & Trust Boundaries**:
  - List what must be protected: user funds, validator keys, ledger integrity, liveness, node availability.
- [ ] **0.5.1.2 Adversaries & Assumptions**:
  - Classical network attackers, a future quantum attacker (can forge classical signatures; assumed unable to break ML-DSA-44), malicious validators up to 1/3 of voting power, malicious peers, malicious users.
  - State assumptions explicitly (for example, the BFT fault threshold and the security of ML-DSA-44 and the chosen hash).
- [ ] **0.5.1.3 Abuse Cases**:
  - Verification-cost denial of service (large signatures are expensive to check), mempool flooding, state bloat, long-range and equivocation attacks, validator key theft, replay across forks or networks.
- [ ] **0.5.1.4 Out of Scope**:
  - Record what v1 deliberately does not defend against (for example privacy, hardware wallet attacks, bridge risk).

---

### Task 0.5.2: Economics & Fee Specification
- **Goal**: Define how coins are created, paid and punished, so consensus and ledger rules have numbers to implement. No token ever carries real value until the Sprint 6 audit and legal review.
- **Estimated Effort**: 1.5 weeks
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **0.5.2.1 Supply & Issuance**:
  - Unit, decimals, total or initial supply, issuance schedule (fixed, inflationary, or none), and who receives it.
- [ ] **0.5.2.2 Fee Model**:
  - Fee charged per byte (and per signature verification), because a transfer is about 2.5 KB and a first-spend transfer is about 3.7 KB (adds a 1,312 B public key). Minimum fee, fee burn or reward destination, and spam resistance.
- [ ] **0.5.2.3 Staking & Rewards**:
  - How validators bond stake, minimum stake, reward split between validators and delegators (if any), unbonding period.
- [ ] **0.5.2.4 Slashing Policy**:
  - Which faults are slashed (equivocation, prolonged downtime), by how much, and the evidence format. Sprint 4 implements exactly this.
- [ ] **0.5.2.5 Economic Attack Review**:
  - Check for stake concentration, reward-driven centralization, and fee-market manipulation. Record known weaknesses.

---

### Task 0.5.3: Size, Limits & State-Growth Budget
- **Goal**: Turn "tens of TPS" and "signatures are large" into concrete numbers the code enforces.
- **Estimated Effort**: 1 week
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **0.5.3.1 Per-Object Limits**:
  - Maximum transaction size, maximum block size, maximum transactions per block, maximum validator-set size.
- [ ] **0.5.3.2 Throughput & Bandwidth Budget**:
  - Target block time, target TPS (tens, not thousands), and the bandwidth and verification cost this implies per node.
- [ ] **0.5.3.3 Signature Pruning Policy**:
  - Which signatures nodes may discard (witnesses of old blocks) and what must be kept for sync and audit.
- [ ] **0.5.3.4 State-Growth Estimate**:
  - Expected account count growth, per-account state size, and how a node's disk use grows per year at the target load.

---

### Task 0.5.4: Upgrade & Hard-Fork Process
- **Goal**: Make crypto-agility real. The version byte is only useful if there is a defined way to use it.
- **Estimated Effort**: 3 days
- **Priority**: High (P1)

#### Subtasks
- [ ] **0.5.4.1 Version Semantics**:
  - How transaction, address and block version values are assigned, accepted and retired.
- [ ] **0.5.4.2 Activation Mechanism**:
  - Activation by height or by validator signalling, minimum notice period, and how nodes behave if they do not upgrade.
- [ ] **0.5.4.3 Decision Rights & Emergency Path**:
  - Who can propose and approve a protocol change, and the fast path if a scheme is found broken.

---

### Task 0.5.5: Genesis & Normative Protocol Spec
- **Goal**: Define the first block and write the rules precisely enough that a second implementation could be built from the document alone.
- **Estimated Effort**: 2 weeks (then maintained each sprint)
- **Priority**: High (P1)

#### Subtasks
- [ ] **0.5.5.1 Genesis Specification**:
  - Genesis file format, initial accounts and balances, initial validator set and stakes, chain id (prevents cross-network replay), and how the testnet genesis differs from any future mainnet genesis.
- [ ] **0.5.5.2 Protocol Spec Skeleton**:
  - `docs/protocol-spec.md` with sections for cryptography, addresses, transaction format, validation rules, block format, consensus rules, networking messages, and limits. Each cites the design doc that decided it.
- [ ] **0.5.5.3 Sprint Update Rule**:
  - Each later sprint adds its sections to the protocol spec as part of its Definition of Done.
- [ ] **0.5.5.4 Light-Client Compatibility Requirements** (a design hook for F10, no light client is built in v1):
  - Specify that a block header commits to the state root, the transaction root and the validator-set hash, so a later light client can verify headers, validator-set changes and account proofs without replaying state.
  - Specify that the state root must support account inclusion proofs (a Merkle structure, not a flat hash), because changing it later is a hard fork.
  - Estimate the cost: a header proof needs more than 2/3 of the validator set's commit signatures, and ML-DSA signatures are 2,420 B and cannot be aggregated, so record the expected proof size for the maximum validator-set size in `docs/limits.md`.

---

### Task 0.5.6: Spec Review & Sign-Off
- **Goal**: Catch mistakes in the decisions before any code encodes them.
- **Estimated Effort**: 3 days
- **Priority**: High (P1)

#### Subtasks
- [ ] **0.5.6.1 Internal Review**:
  - Walk every spec against the threat model. Each abuse case maps to a limit, fee, or rule that mitigates it, or is recorded as accepted risk.
- [ ] **0.5.6.2 External Read-Through**:
  - At least one reviewer who did not write the specs reads the threat model, economics and limits, and their comments are resolved or answered in writing.
- [ ] **0.5.6.3 Decision Log**:
  - Record open questions and their owners in `docs/decision-log.md`.

---

## 5B. Sprint 0.5 Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `docs/threat-model.md` | Assets, adversaries, assumptions, abuse cases, out of scope |
| `docs/economics.md` | Supply, fees, staking, rewards, slashing |
| `docs/limits.md` | Size limits, throughput and bandwidth budget, pruning, state growth |
| `docs/upgrade-process.md` | Version semantics, activation, emergency path |
| `docs/genesis.md` | Genesis format, chain id, initial validator set |
| `docs/protocol-spec.md` | Normative protocol rules, extended every sprint |
| `docs/decision-log.md` | Decisions and open questions |

---

## 5C. Sprint 0.5 Definition of Done (DoD) Checklist

To mark **Sprint 0.5** complete and proceed to **Sprint 1 (Keys & Signatures)**, all criteria below must be satisfied:

- [ ] **Threat Model**: Written, with every abuse case mapped to a mitigation or a recorded accepted risk.
- [ ] **Economics**: Supply, fee model, staking, rewards and slashing are specified with concrete values or formulas.
- [ ] **Limits**: Maximum transaction, block and validator-set sizes and the TPS and bandwidth budget are numbers, not adjectives.
- [ ] **Upgrade Process**: Version semantics, activation and emergency path are documented.
- [ ] **Genesis**: Format, chain id and initial validator set are specified.
- [ ] **Light-Client Hooks**: Header contents and a provable state root are specified, and the commit-proof size at the maximum validator-set size is estimated.
- [ ] **Protocol Spec Skeleton**: Exists, with each section citing its decision source.
- [ ] **Review**: Reviewed by someone other than the author, and comments resolved.
- [ ] **No Code Divergence Rule**: Agreed that code changes the spec first, not the reverse.

---

## 5D. Downstream Sprint Dependency Alignment

- **Enables Sprint 1**: threat model and assumptions confirm the ML-DSA-44 and hash choices.
- **Enables Sprint 2**: `docs/limits.md` supplies the transaction size limits and integer widths.
- **Enables Sprint 3**: validation rules and fee handling come from the protocol spec and economics.
- **Enables Sprint 4**: rewards, slashing, finality and validator-set limits are already decided.
- **Enables Sprints 5a and 5b**: message size limits and DoS rules (5a) and the validator key and operations policy (5b) come from the limits, threat model and upgrade process.
- **Enables Sprint 6**: the threat model is the audit starting point and only needs updating.

---

## 6. Sprint 1: Keys & Signatures (Specification)

> [!IMPORTANT]
> **Sprint 1 Primary Objective**: Deliver `pq-crypto`: a thin, tested wrapper over a vetted ML-DSA-44 implementation, with address derivation and secret-key hygiene. **Never implement the primitives ourselves.**

```
+----------------------------------------------------------------------------+
|                               pq-crypto                                    |
+----------------------------------------------------------------------------+
|  KeyPair (ML-DSA-44)   public key 1,312 B  /  secret key (zeroized on drop) |
|        │                                                                   |
|        ├─► sign(msg)            ─► signature 2,420 B                        |
|        ├─► verify(pk,msg,sig)   ─► bool / typed error                       |
|        └─► Address = H(version || public key)   (H = SHA-256 or SHA3-256)    |
+----------------------------------------------------------------------------+
|  Backend: RustCrypto `ml-dsa`   Cross-check: `liboqs` (tests only)         |
+----------------------------------------------------------------------------+
```

---

### Task 1.1: ML-DSA-44 Wrapper
- **Goal**: Expose key generation, signing and verification behind a small API that the rest of the workspace depends on, so the backend can be swapped without touching other crates.
- **Estimated Effort**: 6 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **1.1.1 Backend Selection Record**:
  - Confirm the RustCrypto `ml-dsa` crate and pin its version. Record the decision and the `liboqs` cross-check plan in the sprint spec.
- [ ] **1.1.2 Key Types**:
  - `PublicKey` (1,312 B), `SecretKey` and `Signature` (2,420 B) with fixed-size byte representations.
  - `SecretKey` zeroizes on drop (`zeroize`), never implements `Debug` with contents, and is never serialized by default.
- [ ] **1.1.3 Sign & Verify API**:
  - `KeyPair::generate`, `sign`, `verify`. Verification returns a typed error, never panics on malformed input.
  - Domain-separation context string for transaction signatures.

---

### Task 1.2: Address Derivation
- **Goal**: Derive an address as a hash of the public key so the public key is revealed only when the account first spends.
- **Estimated Effort**: 3 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **1.2.1 Hash Function Decision**:
  - Choose SHA-256 or SHA3-256 (256-bit output) and record why. Use it everywhere hashing is needed (addresses, later blocks and Merkle trees).
- [ ] **1.2.2 Versioned Address**:
  - `Address = H(version_byte || public_key)` with the version byte identifying the scheme (v1 = ML-DSA-44).
  - Define a canonical text encoding with a checksum.
- [ ] **1.2.3 Address / Key Binding Check**:
  - Function that confirms a revealed public key hashes to a given address.

---

### Task 1.3: Test Vectors & Verification Suite
- **Goal**: Prove correctness against external references, not just against ourselves.
- **Estimated Effort**: 5 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **1.3.1 Known-Answer Tests**:
  - Run NIST ML-DSA-44 known-answer vectors against the wrapper.
- [ ] **1.3.2 Cross-Implementation Check**:
  - Sign with one backend and verify with the other (`ml-dsa` and `liboqs`) in a test-only dependency.
- [ ] **1.3.3 Negative & Property Tests**:
  - Reject: modified message, modified signature, wrong key, truncated or oversized inputs.
  - Property test: `verify(pk, m, sign(sk, m))` always holds; address derivation is deterministic.

---

### Task 1.4: Review Checkpoint 1: Independent Crypto Review
- **Goal**: Have the cryptographic foundation reviewed by someone other than its author before the rest of the chain is built on it. This is a focused review, smaller than the Sprint 6 full audit, and the full audit re-checks it.
- **Estimated Effort**: 3 days of preparation, plus reviewer time
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **1.4.1 Review Scope**:
  - `pq-crypto` only: backend usage, key and signature handling, address derivation, domain separation, zeroizing, constant-time concerns, error handling on malformed input, dependency choices and versions.
- [ ] **1.4.2 Review Package**:
  - Short document stating the design, the threat-model assumptions it relies on, test vector coverage, and known limitations.
- [ ] **1.4.3 Reviewer & Findings**:
  - Reviewer is an independent cryptography-literate engineer, not the author. Record findings, severity and resolution in `docs/audit-notes.md`.
- [ ] **1.4.4 Fix & Re-Check**:
  - Resolve all critical and high findings before Sprint 2 begins. The reviewer confirms the fixes.

---

## 7. Sprint 1 Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `crates/pq-crypto/src/keys.rs` | `PublicKey`, `SecretKey`, `Signature`, key generation |
| `crates/pq-crypto/src/sign.rs` | Signing and verification |
| `crates/pq-crypto/src/address.rs` | Versioned address derivation and encoding |
| `crates/pq-crypto/src/hash.rs` | Chosen 256-bit hash wrapper |
| `crates/pq-crypto/tests/kat.rs` | NIST known-answer test vectors |
| `crates/pq-crypto/tests/cross_check.rs` | Cross-implementation verification |
| `docs/audit-notes.md` | Review checkpoint 1 findings and resolutions (extended by later checkpoints) |

---

## 8. Sprint 1 Definition of Done (DoD) Checklist

- [ ] **Known-Answer Tests**: All NIST ML-DSA-44 vectors pass.
- [ ] **Cross-Check**: Signatures from each backend verify under the other.
- [ ] **Secret Hygiene**: Secret keys zeroize on drop and cannot be printed or serialized by accident.
- [ ] **Address Stability**: Address derivation is deterministic and covered by a fixed test vector.
- [ ] **No Custom Primitives**: No hand-written cryptographic primitive exists in the repository.
- [ ] **Review Checkpoint 1**: Independent crypto review complete, all critical and high findings fixed and re-checked, recorded in `docs/audit-notes.md`.
- [ ] **Protocol Spec**: The cryptography and address sections of `docs/protocol-spec.md` are updated to match the code.
- [ ] **Scoped Gates**: `cargo check`, `clippy -D warnings` and `cargo test` pass for `pq-crypto` via `docker compose run --rm test`.
- [ ] **Full Gate**: Workspace-wide gates pass once at the end, and again only if code changed afterwards.

---

## 9. Downstream Sprint Dependency Alignment

- **Enables Sprint 2 (Transaction Format)**: `Address`, `PublicKey` and `Signature` are the types transactions embed. The version byte is reused.
- **Enables Sprint 3 (Ledger)**: the binding check supports the public-key reveal on first spend.
- **Enables Sprint 4 (Consensus)**: validators sign votes with the same API.
- **Enables F3 to F5**: the version byte and wrapper boundary are the migration path to other schemes.

---

## 10. Sprint 2: Transaction Format (Specification)

> [!IMPORTANT]
> **Sprint 2 Primary Objective**: Define the wire format for transactions: a body carrying a nonce and version byte, a signature held separately (SegWit-style, so nodes can prune old signatures), and deterministic canonical serialization.

```
+----------------------------------------------------------------------------+
|  SignedTransaction                                                         |
|   ├─ body:      version (1 B) │ sender │ recipient │ amount │ fee │ nonce   |
|   ├─ witness:   public key (first spend only) │ signature (2,420 B)         |
|   └─ id = H(body)         (signature NOT part of the id)                    |
+----------------------------------------------------------------------------+
|  Signed message = domain tag || canonical(body)                            |
+----------------------------------------------------------------------------+
```

---

### Task 2.1: Transaction Body & Types
- **Goal**: Define transfer-only transactions with a nonce for replay protection and a version byte for scheme agility.
- **Estimated Effort**: 5 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **2.1.1 Body Definition**:
  - Fields: version byte, sender address, recipient address, amount, fee, nonce. Transfers only; no scripting or contract fields.
- [ ] **2.1.2 Witness Separation**:
  - Signature and optional public key live in a separate witness structure. The transaction id is the hash of the body only.
- [ ] **2.1.3 Size Limits**:
  - Implement the maximum encoded transaction size and the amount/fee integer width decided in `docs/limits.md` and `docs/economics.md` (Sprint 0.5). A transaction is about 2.5 KB, and a first-spend transaction about 3.7 KB. If the code needs a different value, change the spec first and record why.

---

### Task 2.2: Canonical Serialization
- **Goal**: Guarantee one and only one byte encoding per transaction, so ids and signatures are unambiguous.
- **Estimated Effort**: 5 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **2.2.1 Encoding Choice**:
  - Pick a deterministic binary encoding and pin it. Reject non-canonical encodings on decode (trailing bytes, non-minimal integers, unknown version).
- [ ] **2.2.2 Unknown Version Handling**:
  - Decoding an unsupported version byte returns a typed error and never panics.
- [ ] **2.2.3 Fuzz Targets**:
  - Fuzz the decoder with arbitrary bytes (this crate parses untrusted network input).

---

### Task 2.3: Signing Flow & Tests
- **Goal**: Connect `pq-crypto` to the transaction format.
- **Estimated Effort**: 4 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **2.3.1 Sign / Verify Helpers**:
  - Sign `domain_tag || canonical(body)`. Verify signature and, when present, the address/key binding.
- [ ] **2.3.2 Test Suite**:
  - Round-trip encode/decode, id stability, tamper detection on every body field, rejection of replayed nonce encodings, golden byte vectors checked into the repo.

---

## 11. Sprint 2 Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `crates/pq-types/src/transaction.rs` | Body, witness and signed transaction |
| `crates/pq-types/src/codec.rs` | Canonical serialization and strict decoding |
| `crates/pq-types/src/limits.rs` | Size and integer-width constants |
| `crates/pq-types/tests/golden.rs` | Golden byte vectors |
| `crates/pq-types/fuzz/` | Decoder fuzz targets |

---

## 12. Sprint 2 Definition of Done (DoD) Checklist

- [ ] **Canonical Encoding**: Every transaction has exactly one valid encoding. Non-canonical input is rejected.
- [ ] **Separated Signature**: The transaction id does not depend on the signature or witness.
- [ ] **Version Byte**: Present on the transaction and address. Unknown versions fail cleanly.
- [ ] **Golden Vectors**: Byte-for-byte test vectors committed and passing.
- [ ] **Fuzzing**: The decoder survives a fixed fuzz budget with no panic.
- [ ] **No State or Network**: `pq-types` has no dependency on state or networking.
- [ ] **Scoped Gates**: `cargo check`, `clippy -D warnings` and `cargo test` pass for `pq-types` (and `pq-crypto`) via `docker compose run --rm test`.

---

## 13. Downstream Sprint Dependency Alignment

- **Enables Sprint 3 (Ledger)**: validated, decoded transactions are the ledger's input.
- **Enables Sprint 4 (Consensus)**: block types reuse the same codec and hash.
- **Enables Sprint 5a (Networking)**: the size limits bound gossip message sizes.

---

## 14. Sprint 3: Single-Node Ledger (Specification)

> [!IMPORTANT]
> **Sprint 3 Primary Objective**: Deliver `pq-ledger`: account-model state (balances and nonces), a persistent store, and full transaction validation, running on a single node with no consensus and no networking.

```
+----------------------------------------------------------------------------+
|  pq-ledger                                                                 |
|   SignedTransaction ─► validate ─► apply ─► StateDelta ─► persistent store  |
|                          │                                                  |
|    checks: version │ nonce == account nonce │ balance ≥ amount+fee │        |
|            signature │ address/key binding (public key reveal on 1st spend) |
+----------------------------------------------------------------------------+
|  pq-node (minimal): load config, open store, apply transactions from a file |
+----------------------------------------------------------------------------+
```

---

### Task 3.1: Account State Model
- **Goal**: Hold balances and nonces keyed by address, with deterministic state transitions.
- **Estimated Effort**: 6 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **3.1.1 Account Record**:
  - Balance, nonce, and the public key once revealed. Overflow-checked arithmetic everywhere.
- [ ] **3.1.2 State Transition Function**:
  - A pure function `(state, transaction) -> state'` or typed error. No I/O inside it.
- [ ] **3.1.3 State Root**:
  - Compute a deterministic state commitment for later use by consensus. Use a Merkle structure that supports account inclusion proofs (required by `docs/protocol-spec.md` for the F10 light-client hook). Do not use a flat hash of all state. Add a test that generates and verifies an account proof, even though no light client exists yet.

---

### Task 3.2: Transaction Validation
- **Goal**: Reject invalid transactions precisely and cheaply.
- **Estimated Effort**: 5 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **3.2.1 Stateless Checks**:
  - Version supported, size within limits, fields well formed, signature valid.
- [ ] **3.2.2 Stateful Checks**:
  - Nonce equals the account nonce, balance covers amount plus fee, public key reveal matches the sender address on first spend.
- [ ] **3.2.3 Typed Rejection Reasons**:
  - Each failure maps to a distinct error variant for testing and later RPC responses.

---

### Task 3.3: Persistent Store
- **Goal**: Persist state durably and survive crashes.
- **Estimated Effort**: 6 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **3.3.1 Store Selection Record**:
  - Choose an embedded key-value store and record why. Hide it behind a trait so it can be replaced.
- [ ] **3.3.2 Atomic Commits**:
  - A block or batch of transactions commits atomically. Never leave partial state.
- [ ] **3.3.3 Crash Recovery Test**:
  - Kill the process mid-commit in a test and confirm the state is either fully old or fully new.

---

### Task 3.4: Minimal Node Wiring & Verification
- **Goal**: Prove the ledger works end to end without consensus or networking.
- **Estimated Effort**: 4 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **3.4.1 `pq-node` Skeleton**:
  - Config loading, store opening, applying a batch of transactions from a file. Protocol logic stays in the crates, not in `pq-node`.
- [ ] **3.4.2 Scenario Tests**:
  - Transfer, double spend (same nonce), overspend, replay, wrong-key spend, state-root determinism across two runs.

---

### Task 3.5: Minimal Offline Wallet CLI (`pq-wallet`)
- **Goal**: Let a person create keys and produce valid signed transactions without touching raw key material, so the ledger can be exercised by something other than test code. This is the offline half of the wallet. The online half (talking to a node) lands in Sprint 5a.
- **Estimated Effort**: 6 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **3.5.1 Key Management Commands**:
  - `pq-wallet keygen`, `pq-wallet address`. Secret keys are stored in a passphrase-encrypted keystore file, zeroized in memory, and never printed.
- [ ] **3.5.2 Offline Transaction Signing**:
  - `pq-wallet sign` builds and signs a transaction from explicit inputs (recipient, amount, fee, nonce) and writes the encoded signed transaction. Includes the public key on first spend.
- [ ] **3.5.3 Verification & Inspection**:
  - `pq-wallet verify` and `pq-wallet decode` check and display a signed transaction.
- [ ] **3.5.4 Wallet Tests**:
  - A transaction produced by the CLI is accepted by `pq-ledger`. Wrong passphrase, corrupted keystore and missing public key on first spend are rejected cleanly.
- [ ] **3.5.5 Boundary Rule**:
  - Anything touching secret keys lives in `pq-crypto` or `pq-wallet`, per `project-structure.md`.

---

## 15. Sprint 3 Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `crates/pq-ledger/src/state.rs` | Account state and state-root computation |
| `crates/pq-ledger/src/validate.rs` | Stateless and stateful validation |
| `crates/pq-ledger/src/store.rs` | Store trait and embedded implementation |
| `crates/pq-ledger/tests/scenarios.rs` | End-to-end ledger scenarios |
| `crates/pq-node/src/main.rs` | Minimal node binary |
| `crates/pq-wallet/src/` | Encrypted keystore, offline signing, CLI commands |
| `crates/pq-wallet/tests/` | Wallet-to-ledger acceptance and rejection tests |

---

## 16. Sprint 3 Definition of Done (DoD) Checklist

- [ ] **Validation Complete**: Every rule in 3.2 has a passing positive and negative test.
- [ ] **No Double Spend**: Reusing a nonce or overspending is always rejected.
- [ ] **Determinism**: Two runs over the same input produce the same state root.
- [ ] **Durability**: The crash-recovery test passes.
- [ ] **No Consensus Knowledge**: `pq-ledger` has no dependency on consensus or networking.
- [ ] **Wallet CLI**: A transaction created and signed offline by `pq-wallet` is accepted by the ledger, and the keystore never exposes the secret key.
- [ ] **Protocol Spec**: Validation rules and state-transition sections of `docs/protocol-spec.md` match the code.
- [ ] **Scoped Gates**: `cargo check`, `clippy -D warnings` and `cargo test` pass for `pq-ledger`, `pq-node` and `pq-wallet` via `docker compose run --rm test`.

---

## 17. Downstream Sprint Dependency Alignment

- **Enables Sprint 4 (Consensus)**: validators agree on blocks of transactions the ledger can apply and on the resulting state root.
- **Enables Sprint 5a (Networking)**: nodes need only gossip transactions and blocks; validity stays in the ledger.
- **Enables F7 and F8**: the account state model is the base for a VM and for sharding.

---

## 18. Sprint 4: Consensus (Specification)

> [!IMPORTANT]
> **Sprint 4 Primary Objective**: Produce blocks and reach agreement among a **small** validator set using BFT proof-of-stake. Keep the set small because every vote carries a 2.4 KB signature. Do not hardcode a signature scheme in consensus.

```
+----------------------------------------------------------------------------+
|  Round:  propose ─► prevote ─► precommit ─► commit                          |
|   proposer = deterministic rotation weighted by stake                       |
|   commit needs > 2/3 of voting power (BFT threshold)                        |
|   block = header (prev hash, height, state root, tx root, proposer)         |
|           + transactions + commit votes (signatures separable / prunable)   |
+----------------------------------------------------------------------------+
```

---

### Task 4.1: Consensus Approach Decision
- **Goal**: Decide between embedding an existing BFT engine (CometBFT/Cosmos SDK or Substrate with a custom key type) and writing a minimal BFT loop, and record the reasoning.
- **Estimated Effort**: 6 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **4.1.1 Options Analysis**:
  - Compare effort, control, how a custom ML-DSA key type would be supported, and fit with "lean".
- [ ] **4.1.2 Decision Record**:
  - Write the decision and its consequences in `docs/`. The remaining tasks are specified after this decision.

---

### Task 4.2: Blocks & Validator Set
- **Goal**: Define block structure and validator-set management.
- **Estimated Effort**: 8 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **4.2.1 Block & Header Types** (in `pq-types`):
  - Previous hash, height, timestamp, state root, transaction root, validator-set hash, proposer. The validator-set hash lets a future light client follow validator-set changes (F10 hook).
- [ ] **4.2.2 Validator Set**:
  - Stake-weighted set with a hard maximum size. Genesis defines the initial set.
- [ ] **4.2.3 Proposer Selection**:
  - Deterministic, verifiable rotation. Document its bias and liveness properties.

---

### Task 4.3: BFT Voting & Finality
- **Goal**: Implement safe agreement with finality.
- **Estimated Effort**: 12 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **4.3.1 Vote Types & Signing**:
  - Votes signed through the `pq-crypto` API. Scheme chosen by the version byte, never assumed.
- [ ] **4.3.2 Round State Machine**:
  - Propose, prevote, precommit, commit, with timeouts and round advance. Locking rules documented.
- [ ] **4.3.3 Equivocation Evidence**:
  - Detect and record conflicting votes from the same validator. Implement the slashing and reward rules exactly as specified in `docs/economics.md` (Sprint 0.5). Do not enable slashing for any fault that spec does not define.

---

### Task 4.4: Consensus Verification
- **Goal**: Show the protocol is safe and live under faults, not only on the happy path.
- **Estimated Effort**: 8 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **4.4.1 In-Process Multi-Validator Simulation**:
  - Deterministic simulation of 4 to 7 validators with a controllable network.
- [ ] **4.4.2 Fault Scenarios**:
  - One crashed validator, one equivocating validator, message delay and reordering, a network partition that heals. Safety must hold in all of them.
- [ ] **4.4.3 Throughput Measurement**:
  - Measure blocks per second and transactions per second with realistic 2.5 KB transactions, and record against the "tens of TPS" expectation.

---

### Task 4.5: Review Checkpoint 2: Independent Consensus & Ledger Review
- **Goal**: Have the parts most likely to lose money or halt the chain reviewed by someone other than their author, while they are still cheap to change. The Sprint 6 full audit re-checks this.
- **Estimated Effort**: 1 week of preparation, plus reviewer time
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **4.5.1 Review Scope**:
  - `pq-ledger` (validation, nonce handling, public-key reveal, atomic commit, state root), `pq-consensus` (round state machine, locking, proposer selection, equivocation evidence, slashing and reward arithmetic), block and transaction decoders in `pq-types`, and the Sprint 1 fixes.
- [ ] **4.5.2 Review Package**:
  - Consensus decision record, protocol spec sections, the simulation fault scenarios and their results, and a list of known limitations.
- [ ] **4.5.3 Reviewer & Findings**:
  - Independent reviewer with distributed-systems or blockchain-security experience, not an author. Record findings, severity and resolution in `docs/audit-notes.md`.
- [ ] **4.5.4 Fix & Re-Check**:
  - Resolve all critical and high findings before Sprint 5a begins. Re-run the fault simulation after fixes.

---

## 19. Sprint 4 Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `docs/consensus-decision.md` | Approach decision record |
| `crates/pq-types/src/block.rs` | Block and header types |
| `crates/pq-consensus/src/validator.rs` | Validator set and proposer selection |
| `crates/pq-consensus/src/round.rs` | BFT round state machine |
| `crates/pq-consensus/src/evidence.rs` | Equivocation detection |
| `crates/pq-consensus/tests/sim.rs` | Multi-validator fault simulation |
| `docs/audit-notes.md` | Review checkpoint 2 findings and resolutions |

---

## 20. Sprint 4 Definition of Done (DoD) Checklist

- [ ] **Decision Recorded**: The consensus approach and its reasoning are written down.
- [ ] **Safety**: No two conflicting blocks finalize at the same height in any fault scenario.
- [ ] **Liveness**: With at most 1/3 faulty power, the chain keeps producing blocks after faults heal.
- [ ] **Scheme Agnostic**: Consensus selects verification by version byte and never hardcodes ML-DSA.
- [ ] **Small Set Enforced**: The maximum validator-set size is a documented constant.
- [ ] **Measured Throughput**: A TPS figure with realistic transaction size is recorded and compared with the budget in `docs/limits.md`.
- [ ] **Spec Conformance**: Rewards and slashing match `docs/economics.md`. Consensus rules are added to `docs/protocol-spec.md`.
- [ ] **Review Checkpoint 2**: Independent consensus and ledger review complete, all critical and high findings fixed and re-checked, recorded in `docs/audit-notes.md`.
- [ ] **Scoped Gates**: `cargo check`, `clippy -D warnings` and `cargo test` pass for `pq-consensus` and the crates it touches via `docker compose run --rm test`.

---

## 21. Downstream Sprint Dependency Alignment

- **Enables Sprint 5a (Networking)**: the proposal, vote and block messages are what the network must carry.
- **Enables Sprint 5b (Operations)**: the signing path built here is where the double-sign watermark is added.
- **Enables Sprint 6 (Testnet & Audit)**: a consensus implementation with a measured fault profile is the audit target.
- **Enables F3 to F5**: vote signing through the version byte is the hook for new schemes.

---

## 22. Sprint 5a: Networking, RPC & Wallet (Specification)

> [!IMPORTANT]
> **Sprint 5a Primary Objective**: Connect nodes with libp2p (peer discovery, transaction and block gossip, chain sync), then make the resulting network usable through a node RPC and the online wallet CLI. **Do not build custom networking.** The network layer must not validate business rules. Sprint 5b (operations) follows and covers metrics, validator key safety and release readiness. Task IDs in this sprint use the `5a.` prefix, and Sprint 5b uses `5b.`.

```
+----------------------------------------------------------------------------+
|  pq-network (rust-libp2p)                                                  |
|   discovery ─► peers ─► gossip topics: tx │ proposal │ vote │ block          |
|   sync: request/response for missing blocks by height range                 |
|   limits: max message size │ per-peer rate limit │ peer scoring / banning   |
+----------------------------------------------------------------------------+
|  pq-node: wires pq-network + pq-consensus + pq-ledger together             |
+----------------------------------------------------------------------------+
```

---

### Task 5a.1: libp2p Transport & Discovery
- **Goal**: Establish authenticated peer connections and find peers.
- **Estimated Effort**: 8 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **5a.1.1 Host Setup**:
  - Use `rust-libp2p` with the standard authenticated, encrypted transport. Transport encryption beyond that is F2.
- [ ] **5a.1.2 Peer Discovery & Bootstrap**:
  - Configurable bootstrap peers and peer discovery.

---

### Task 5a.2: Gossip & Message Hygiene
- **Goal**: Propagate transactions, proposals, votes and blocks without letting a peer exhaust a node.
- **Estimated Effort**: 8 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **5a.2.1 Topics & Message Limits**:
  - One topic per message class. Maximum message sizes derived from the Sprint 2 limits.
- [ ] **5a.2.2 Cheap Pre-Validation**:
  - Network layer drops oversized and undecodable messages before handing the rest to the ledger and consensus. It does not apply business rules.
- [ ] **5a.2.3 Rate Limiting & Peer Scoring**:
  - Per-peer limits and a scoring/ban mechanism. Large signatures make verification a denial-of-service lever.

---

### Task 5a.3: Chain Sync
- **Goal**: Let a new or lagging node catch up.
- **Estimated Effort**: 8 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **5a.3.1 Block Range Requests**:
  - Request and serve blocks by height range with bounds on response size.
- [ ] **5a.3.2 Verified Catch-Up**:
  - A syncing node validates every block through the ledger and commit signatures through consensus before accepting.

---

### Task 5a.4: Multi-Node Verification
- **Goal**: Prove several real nodes agree.
- **Estimated Effort**: 6 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **5a.4.1 Local Multi-Node Compose Stack**:
  - `docker compose` profile that starts a small validator set plus a non-validator node.
- [ ] **5a.4.2 End-to-End Scenarios**:
  - Submit transactions to one node and observe all nodes converge on the same state root. Stop a node, restart it, and confirm it syncs. Send malformed and oversized messages and confirm the node stays healthy.

---

### Task 5a.5: Node RPC & Online Wallet CLI
- **Goal**: Make the testnet usable by people outside the core team. Add the node's RPC surface and the wallet commands that use it.
- **Estimated Effort**: 10 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **5a.5.1 RPC Surface in `pq-node`**:
  - Submit a signed transaction, get an account's balance and nonce, get a block by height or hash, get a transaction status, get node and chain status. No protocol logic in the RPC layer.
- [ ] **5a.5.2 RPC Safety**:
  - Bind to localhost by default, request-size and rate limits, no endpoint that reveals or accepts secret keys, and every submitted transaction goes through the same validation as gossiped ones.
- [ ] **5a.5.3 Online Wallet Commands**:
  - `pq-wallet balance`, `pq-wallet send` (fetches the nonce, signs offline-style, submits), `pq-wallet status <txid>`.
- [ ] **5a.5.4 End-to-End Test**:
  - In the multi-node Compose stack: create an account with the CLI, fund it from genesis, send a transaction through one node, and confirm every node shows the same balance.
- [ ] **5a.5.5 RPC Reference**:
  - Document each endpoint, its limits and its error codes in `docs/rpc.md`. Add the RPC section to `docs/protocol-spec.md`.

---

## 23. Sprint 5a Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `crates/pq-network/src/host.rs` | libp2p host, transport and discovery |
| `crates/pq-network/src/gossip.rs` | Topics, limits, pre-validation |
| `crates/pq-network/src/sync.rs` | Block range request/response |
| `crates/pq-network/src/score.rs` | Rate limiting and peer scoring |
| `crates/pq-node/src/main.rs` | Full node wiring |
| `docker-compose.yml` (testnet profile) | Local multi-node stack |
| `crates/pq-node/src/rpc.rs` | Node RPC server |
| `crates/pq-wallet/src/online.rs` | Wallet commands that talk to a node |
| `docs/rpc.md` | RPC endpoint reference |

---

## 24. Sprint 5a Definition of Done (DoD) Checklist

To mark **Sprint 5a** complete and proceed to **Sprint 5b (Operations & Release Readiness)**, all criteria below must be satisfied:

- [ ] **Convergence**: Multiple nodes reach the same state root after the same transactions.
- [ ] **Sync**: A restarted or new node catches up with fully verified blocks.
- [ ] **Hostile Input**: Malformed, oversized and flooding peers do not crash or stall a node.
- [ ] **Layering**: `pq-network` contains no business-rule validation.
- [ ] **No Custom Networking**: Transport and gossip come from libp2p.
- [ ] **Usable Testnet**: A new user can create an account, receive funds, send a transaction and check its status using only `pq-wallet` and a node's RPC.
- [ ] **RPC Safety**: RPC binds to localhost by default, enforces size and rate limits, and uses the same validation path as gossip.
- [ ] **Limits Respected**: Message and block limits match `docs/limits.md`.
- [ ] **Protocol Spec**: Networking and RPC sections of `docs/protocol-spec.md` match the code.
- [ ] **Scoped Gates**: `cargo check`, `clippy -D warnings` and `cargo test` pass for `pq-network`, `pq-node` and `pq-wallet` via `docker compose run --rm test`.

---

## 25. Sprint 5a Downstream Sprint Dependency Alignment

- **Enables Sprint 5b (Operations)**: the running multi-node stack and the RPC server are what metrics, health endpoints and key-safety tests attach to.
- **Enables Sprint 6 (Testnet & Audit)**: the multi-node stack and usable wallet become the public testnet.
- **Enables F2 (Transport Encryption)**: the libp2p host is where hybrid TLS/Noise attaches.
- **Enables F8 (Sharding)**: measured network behaviour informs whether sharding is needed.

---

## 25A. Sprint 5b: Operations & Release Readiness (Specification)

> [!IMPORTANT]
> **Sprint 5b Primary Objective**: Make the node safe to run by people outside the core team and ready for the public testnet: observable behaviour, protected validator keys with double-sign protection, verifiable releases, and a way for researchers to report vulnerabilities. Starts once the Sprint 5a multi-node stack (Task 5a.4) exists. Task 5b.3 does not depend on the network and can run in parallel with Sprint 5a.

```
+----------------------------------------------------------------------------+
|  Sprint 5b: Operations & Release Readiness                                 |
|   5b.1 observability   metrics │ structured logs │ liveness / readiness    |
|   5b.2 validator keys  key policy │ signing watermark │ rotation procedure |
|   5b.3 release         pinned │ signed checksums │ SBOM │ SECURITY.md      |
+----------------------------------------------------------------------------+
|  Output: docs/operations.md, SECURITY.md, signed release artifacts         |
+----------------------------------------------------------------------------+
```

---

### Task 5b.1: Observability (Metrics, Logging, Health)
- **Goal**: Make a running node's behaviour visible, so the testnet in Sprint 6 produces evidence and operators can tell a healthy node from a stuck one.
- **Estimated Effort**: 8 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **5b.1.1 Metrics**:
  - Expose a metrics endpoint (separate from the RPC, bound to localhost by default) with at least: block height, time since last block, finality time, connected peers, mempool size, transactions accepted and rejected (by rejection reason), signature verification latency, sync lag, and validator participation.
- [ ] **5b.1.2 Structured Logging**:
  - Structured logs with levels. Never log secret keys, keystore passphrases or full signed transactions at default levels. Add a test that scans log output of a signing flow for key material.
- [ ] **5b.1.3 Health & Readiness Endpoints**:
  - Liveness (process is running) and readiness (synced, has peers) endpoints, so a container orchestrator can tell the difference.
- [ ] **5b.1.4 Alert Thresholds**:
  - Document recommended alert conditions in `docs/operations.md`: no new block for N seconds, peer count below threshold, sync lag growing, rejection rate spike, disk nearly full.
- [ ] **5b.1.5 Optional Monitoring Profile**:
  - A `docker compose` profile that adds a metrics collector and dashboard to the multi-node stack. Optional, and not part of the build or test gates.

---

### Task 5b.2: Validator Key Safety
- **Goal**: Protect the keys that can sign votes. A stolen or misused validator key, or a restart that causes a double vote, can slash stake or fork the chain.
- **Estimated Effort**: 10 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **5b.2.1 Key Separation & Storage Policy**:
  - The validator consensus key is separate from any wallet key. Encrypted at rest, zeroized in memory, never in config files, logs, RPC responses or metrics. Document the policy in `docs/operations.md`.
- [ ] **5b.2.2 Double-Sign Protection**:
  - Persist a signing watermark (last signed height, round and step) durably before a vote is released. After a crash or restart the node refuses to sign anything at or below the watermark. This guards against self-inflicted equivocation, which `docs/economics.md` punishes.
- [ ] **5b.2.3 Double-Sign Tests**:
  - Kill the node between recording and sending a vote, restart, and confirm it does not sign a conflicting vote. Run the same test with a restored-from-backup state directory and document the warning that restoring old state can reset the watermark.
- [ ] **5b.2.4 Key Rotation & Compromise Procedure**:
  - Documented steps to rotate a validator key and to respond to a suspected compromise, matching the activation rules in `docs/upgrade-process.md`.
- [ ] **5b.2.5 Deferred Items Recorded**:
  - Remote signers and hardware-backed validator keys are not in v1. Record them in `docs/decision-log.md` and as a candidate under F1.

---

### Task 5b.3: Release Integrity & Security Disclosure
- **Goal**: Let operators verify that what they run is what was built, and give security researchers a clear way to report problems before the public testnet.
- **Estimated Effort**: 8 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **5b.3.1 Reproducible, Pinned Builds**:
  - Release binaries and images come only from `docker compose run --rm build`, with pinned toolchain, pinned base images and a committed `Cargo.lock`. `cargo deny check` passes on the release tree.
- [ ] **5b.3.2 Release Signing & Checksums**:
  - Every release artifact has a published checksum and a signature, and the signing procedure and signer-key custody are documented. Note that release signatures are classical and are not part of the chain's post-quantum guarantees. Record that as a known limitation.
- [ ] **5b.3.3 Software Bill of Materials**:
  - Produce a list of dependencies and versions with each release.
- [ ] **5b.3.4 Security Policy & Disclosure**:
  - Add `SECURITY.md` with a reporting channel, what is in scope, expected response times and safe-harbour wording. Agree who triages reports.
- [ ] **5b.3.5 Bug Bounty Plan**:
  - Decide the scope, rules and budget for a testnet-phase bounty, or record an explicit decision to defer it. Settle this before the Sprint 6 public testnet opens. Rewards must not imply that testnet tokens have value.

---

## 25B. Sprint 5b Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `crates/pq-node/src/metrics.rs` | Metrics, health and readiness endpoints |
| `crates/pq-consensus/src/watermark.rs` | Persistent signing watermark (double-sign protection) |
| `docs/operations.md` | Alert thresholds, validator key policy, rotation and compromise procedure |
| `SECURITY.md` | Vulnerability reporting and disclosure policy |
| Release checksums, signatures and SBOM | Release integrity artifacts produced by the release process |

---

## 25C. Sprint 5b Definition of Done (DoD) Checklist

To mark **Sprint 5b** complete and proceed to **Sprint 6 (Testnet & Audit)**, all criteria below must be satisfied:

- [ ] **Observability**: Metrics, structured logs and liveness/readiness endpoints work, and a test confirms no key material appears in logs.
- [ ] **No Double Signing**: The signing watermark survives a crash and restart, and the double-sign test passes.
- [ ] **Validator Key Policy**: Key storage, rotation and compromise procedures are documented in `docs/operations.md`, and no key can be read through config, logs, RPC or metrics.
- [ ] **Release Integrity**: A release is built only through the container `build` service, with checksums, signature and SBOM, and `cargo deny check` passes on that tree.
- [ ] **Disclosure Ready**: `SECURITY.md` exists, a triage owner is named, and the bug-bounty decision (run it or defer it) is recorded before the public testnet.
- [ ] **Scoped Gates**: `cargo check`, `clippy -D warnings` and `cargo test` pass for `pq-node` and `pq-consensus` via `docker compose run --rm test`.
- [ ] **Full Gate**: Workspace-wide gates (`cargo test --workspace`, `clippy --workspace -D warnings`, `cargo fmt --check`, `cargo deny check`) pass once on the final tree of Sprint 5b, and again only if code changed afterwards.

---

## 25D. Sprint 5b Downstream Sprint Dependency Alignment

- **Enables Sprint 6 (Testnet & Audit)**: the metrics feed the testnet observation task, key-safety and release-integrity work is in place before outsiders run nodes, and `SECURITY.md` exists before the audit and testnet open.
- **Enables F1 (Wallet & Hardware Support)**: remote signers and hardware-backed validator keys, recorded as deferred in Task 5b.2.5, become F1 candidates.
- **Enables the Sprint 6 audit scope**: `docs/operations.md` and the watermark design are part of what the auditor reviews.

---

## 26. Sprint 6: Testnet & Audit (Specification)

> [!IMPORTANT]
> **Sprint 6 Primary Objective**: Run a public testnet, learn from real behaviour, and obtain an independent security audit **before anything holds real value**. Complete the legal and regulatory review before any real token launch.

```
+----------------------------------------------------------------------------+
|  release images ─► public testnet ─► observe & fix ─► independent audit     |
|                                              │                │             |
|                                      throughput data    findings fixed      |
|                                                                │            |
|                                              legal & regulatory review ─► go/no-go
+----------------------------------------------------------------------------+
```

---

### Task 6.1: Testnet Release & Operation
- **Goal**: Run a public testnet that outside participants can join.
- **Estimated Effort**: 16 hours
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **6.1.1 Release Images**:
  - Reproducible release build through `docker compose run --rm build`, and a published node image.
- [ ] **6.1.2 Genesis & Bootstrap**:
  - Genesis file, initial validator set, bootstrap peers, and a faucet policy (testnet tokens have no value).
- [ ] **6.1.3 Operator Guide**:
  - How to run a node, back up keys, and upgrade.

---

### Task 6.2: Testnet Observation
- **Goal**: Turn testnet runtime into engineering evidence.
- **Estimated Effort**: 12 hours
- **Priority**: High (P1)

#### Subtasks
- [ ] **6.2.1 Metrics & Logs**:
  - Collect and review the metrics built in Sprint 5b (block time, finality time, peer counts, mempool size, verification latency), and add any that the testnet shows are missing.
- [ ] **6.2.2 Throughput Record**:
  - Record achieved TPS and compare with the "tens of TPS" expectation. Feeds the F8 decision.
- [ ] **6.2.3 Incident Log**:
  - Record every halt, fork or crash with root cause.

---

### Task 6.3: Independent Security Audit
- **Goal**: Have the whole system independently audited: cryptographic usage, consensus, networking, RPC, wallet, state handling and key management. The audit re-checks the fixes from review checkpoints 1 (Sprint 1) and 2 (Sprint 4), so earlier reviews reduce risk but never replace this audit.
- **Estimated Effort**: External engagement
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **6.3.1 Audit Scope & Threat Model**:
  - Update `docs/threat-model.md` (first written in Sprint 0.5) with what the testnet taught, and fix the audit scope (crypto usage, consensus, networking, RPC, wallet, state handling, key management). Include `docs/audit-notes.md` from checkpoints 1 and 2.
- [ ] **6.3.2 Auditor Engagement & Findings**:
  - Engage an independent auditor. Track every finding to closure in `docs/audit-notes.md`.
- [ ] **6.3.3 Re-Test**:
  - Auditor confirms critical and high findings are resolved.

---

### Task 6.4: Legal & Regulatory Review
- **Goal**: Know the legal implications of launching a real token before doing it.
- **Estimated Effort**: External engagement
- **Priority**: Critical (P0)

#### Subtasks
- [ ] **6.4.1 Checklist**:
  - Complete `docs/legal-regulatory-checklist.md` with qualified counsel.
- [ ] **6.4.2 Go / No-Go Record**:
  - Record the decision and its conditions.

---

## 27. Sprint 6 Deliverables & Expected File Inventory

| Deliverable Path | Purpose |
| :--- | :--- |
| `docs/threat-model.md` | Threat model and audit scope |
| `docs/audit-notes.md` | Findings and their resolution |
| `docs/legal-regulatory-checklist.md` | Legal and regulatory review |
| `docs/operator-guide.md` | Running and upgrading a node |
| `genesis.json` | Testnet genesis |
| Published node image | Release artifact from the `build` service |

---

## 28. Sprint 6 Definition of Done (DoD) Checklist

- [ ] **Public Testnet**: Running with participants outside the core team.
- [ ] **Stability Evidence**: Incident log shows no unresolved halt or fork.
- [ ] **Throughput Recorded**: Measured TPS documented against expectations.
- [ ] **Audit Complete**: Independent audit finished, all critical and high findings fixed and re-tested.
- [ ] **Legal Review**: Checklist complete with a recorded go/no-go.
- [ ] **No Real Value Earlier**: No real-value token existed before the audit and legal review.

---

## 29. Downstream Sprint Dependency Alignment

- **Enables mainnet consideration** once the Master Definition of Done (section 41) is satisfied.
- **Enables F1 to F9**: testnet usage and audit findings decide which future sprint is most valuable and which need a redesign first.
- **Enables F8 (Sharding)**: real throughput data is the entry criterion.

---

## 30. Post-v1 Sprints: Overview

Every item deferred from v1 becomes a sprint. The order is a proposal. Each sprint needs its own full specification before work starts, and any sprint touching consensus or signatures needs a security review.

| Deferred Item | Sprint | Why Deferred |
| :--- | :--- | :--- |
| Hardware wallet support | F1 | Mainstream hardware wallets do not support PQC signing yet. |
| ML-KEM transport encryption (hybrid TLS/Noise) | F2 | Optional at first. Transport confidentiality is not the quantum-forgery risk. |
| Hybrid signatures | F3 | Doubles verification work and adds bytes. Adopt only if the threat model demands it. |
| Hash-based (SLH-DSA) signatures | F4 | Signatures are ~8 KB or more. Needs aggregation or ZK compression. |
| Multiple signature schemes | F5 | Multiplies work and attack surface. The version byte is the lean v1 form. |
| Privacy and zero-knowledge proofs | F6 | Large attack surface. Needs a design spec and audit first. |
| Custom VM | F7 | Each feature multiplies work and attack surface. |
| Sharding | F8 | Needs real throughput data first. |
| Bridges | F9 | Highest risk. Only after the core chain is audited. |
| Light clients (not a v1 deferral, added later) | F10 | Needs proven state proofs and a stable validator set. Large non-aggregatable signatures make proofs heavy. v1 only reserves the hooks. |

---

## 31. Sprint F1: Wallet & Hardware Support (Planned Specification)

> [!IMPORTANT]
> **Sprint F1 Primary Objective**: Make the chain usable by ordinary holders. v1 already ships a minimal wallet CLI (Sprint 3 offline, Sprint 5a online) and a node RPC. F1 extends them into a hardened wallet library with proper backup and recovery, and adds hardware-wallet integration once devices or secure elements can sign with PQC.

### Task F1.1: Wallet Library Hardening & Recovery
- **Goal**: Turn the v1 CLI into reusable key management, transaction building and RPC client libraries with seed backup and recovery, built and audited in-house because no mainstream wallet supports PQC.
- **Estimated Effort**: 3 weeks
- **Priority**: High (P1)

#### Subtasks
- [ ] **F1.1.1 Encrypted Key Storage**: Passphrase-encrypted keystore with zeroizing in memory.
- [ ] **F1.1.2 Transaction Builder & RPC Client**: Build, sign and submit transactions with nonce management.
- [ ] **F1.1.3 Address Book & Backup**: Seed/backup format and recovery tests.

### Task F1.2: Hardware Wallet Integration
- **Goal**: Support signing on dedicated hardware.
- **Estimated Effort**: Depends on device support
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F1.2.1 Feasibility Survey**: Which devices or secure elements can run ML-DSA-44 signing, and at what speed and memory cost.
- [ ] **F1.2.2 Signer Interface**: A `Signer` trait so software and hardware signers are interchangeable.
- [ ] **F1.2.3 Device Prototype & Audit**: Reference integration and review of the signing path.

#### Definition of Done
- [ ] A user can create, back up, restore and use an account without touching raw key material.
- [ ] A hardware signer (or a documented simulator) passes the same signing tests as the software signer.
- [ ] Wallet code passes a dedicated security review.

**Enables**: F3 and F5 (new schemes must also work in the wallet).

---

## 32. Sprint F2: Transport Encryption (Planned Specification)

> [!IMPORTANT]
> **Sprint F2 Primary Objective**: Add post-quantum key exchange to peer links with ML-KEM (FIPS 203) via hybrid TLS or Noise, so recorded traffic cannot be decrypted by a future quantum computer.

### Task F2.1: Hybrid Key Exchange in the libp2p Host
- **Goal**: Combine a classical key exchange with ML-KEM so breaking either alone is insufficient.
- **Estimated Effort**: 2 weeks
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F2.1.1 Library & Protocol Choice**: Pick a vetted ML-KEM implementation and the handshake framework (TLS or Noise). Do not invent a handshake.
- [ ] **F2.1.2 Negotiation & Downgrade Protection**: Peers negotiate the hybrid suite and cannot be forced back to classical-only silently.
- [ ] **F2.1.3 Interoperability & Performance Tests**: Mixed old/new peers during rollout, handshake latency and bandwidth cost.

#### Definition of Done
- [ ] Links between upgraded peers use the hybrid exchange and a downgrade attempt is detected.
- [ ] Mixed networks keep working through the rollout.
- [ ] Handshake overhead is measured and documented.

**Enables**: Longer-term confidentiality for validators and operators.

---

## 33. Sprint F3: Hybrid Signatures (Planned Specification)

> [!IMPORTANT]
> **Sprint F3 Primary Objective**: Allow a transaction to carry a classical signature (Ed25519) together with ML-DSA so an attacker must break both. Adopt only if the threat model demands it, since this doubles verification work and adds bytes.

### Task F3.1: Threat-Model Decision
- **Goal**: Decide whether the added cost is justified.
- **Estimated Effort**: 1 week
- **Priority**: High (P1)

#### Subtasks
- [ ] **F3.1.1 Cost Analysis**: Measure extra bytes, verification time and block-size impact using testnet data.
- [ ] **F3.1.2 Decision Record**: Write the go/no-go in `docs/`.

### Task F3.2: Hybrid Scheme Implementation
- **Goal**: Introduce a new version-byte value for the hybrid scheme.
- **Estimated Effort**: 3 weeks
- **Priority**: High (P1)

#### Subtasks
- [ ] **F3.2.1 New Scheme ID & Address Rule**: Reserve a version byte. Define how a hybrid address derives from both public keys.
- [ ] **F3.2.2 Dual Verification**: Both signatures must verify, with no short-circuit side channels.
- [ ] **F3.2.3 Migration Path**: Let an existing account move from ML-DSA-44 to hybrid, and test it.

#### Definition of Done
- [ ] Hybrid transactions validate only if both signatures are valid.
- [ ] Existing ML-DSA-44 accounts and transactions remain valid.
- [ ] Security review of consensus and ledger changes complete.

**Enables**: F5.

---

## 34. Sprint F4: Hash-Based Signatures (Planned Specification)

> [!IMPORTANT]
> **Sprint F4 Primary Objective**: Add SLH-DSA (SPHINCS+) for long-term security based on conservative, battle-tested hash assumptions, using aggregation or zero-knowledge compression to tame its ~8 KB or larger signatures.

### Task F4.1: SLH-DSA Support
- **Goal**: Add a vetted SLH-DSA implementation behind the `pq-crypto` boundary.
- **Estimated Effort**: 3 weeks
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F4.1.1 Parameter Set Selection**: Choose a parameter set with a recorded size/speed trade-off.
- [ ] **F4.1.2 Version Byte & KATs**: New scheme ID and NIST known-answer tests.

### Task F4.2: Size Mitigation
- **Goal**: Keep SLH-DSA usable on chain.
- **Estimated Effort**: Research-dependent
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F4.2.1 Aggregation / Compression Study**: Evaluate signature aggregation and ZK compression, and what each costs in complexity.
- [ ] **F4.2.2 Fee & Limit Adjustment**: Size-aware fees and block limits for the larger signatures.

#### Definition of Done
- [ ] SLH-DSA accounts can transact within block-size limits.
- [ ] Known-answer tests pass and size/speed numbers are documented.

**Enables**: F5.

---

## 35. Sprint F5: Multi-Scheme Accounts (Planned Specification)

> [!IMPORTANT]
> **Sprint F5 Primary Objective**: Generalize crypto-agility from the v1 version byte into a framework where multiple signature schemes coexist and algorithms can be retired or swapped if a mathematical flaw emerges. Depends on F3 and F4.

### Task F5.1: Scheme Registry & Governance
- **Goal**: One registry maps version bytes to verification logic and lifecycle state (active, deprecated, disabled).
- **Estimated Effort**: 3 weeks
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F5.1.1 Registry Design**: Scheme IDs, lifecycle states and activation heights.
- [ ] **F5.1.2 Algorithm Swap Procedure**: Governed process to disable a broken scheme and migrate accounts.
- [ ] **F5.1.3 Emergency Path**: Documented fast path if a scheme is broken.

#### Definition of Done
- [ ] A scheme can be added, deprecated and disabled through the documented process.
- [ ] Consensus and ledger select verification only through the registry.
- [ ] A rehearsed migration drill on a testnet succeeds.

**Enables**: Long-term protection from early obsolescence.

---

## 36. Sprint F6: Privacy (Planned Specification)

> [!IMPORTANT]
> **Sprint F6 Primary Objective**: Add optional privacy using zero-knowledge proofs, only after a design spec and an audit plan exist. This is the largest attack-surface addition in the roadmap.

### Task F6.1: Design & Feasibility
- **Goal**: Decide whether and how privacy fits a post-quantum chain.
- **Estimated Effort**: 4 weeks
- **Priority**: Low (P3)

#### Subtasks
- [ ] **F6.1.1 Requirements & Threat Model**: What is hidden (amounts, parties), from whom, and the regulatory implications.
- [ ] **F6.1.2 Proof System Survey**: Post-quantum-safe proof systems and their proof sizes and costs.
- [ ] **F6.1.3 Design Spec & Audit Plan**: Written before any implementation starts.

#### Definition of Done
- [ ] An approved design spec and audit plan exist.
- [ ] Legal review of privacy features is complete.
- [ ] Any implementation sprint is specified separately.

**Enables**: F4 compression work if the proof system is shared.

---

## 37. Sprint F7: Execution Layer (Planned Specification)

> [!IMPORTANT]
> **Sprint F7 Primary Objective**: Add programmability with a custom VM on top of the account model, with strict resource metering and determinism.

### Task F7.1: VM Design & Metering
- **Goal**: Define the instruction set, determinism rules and gas metering.
- **Estimated Effort**: 6 weeks
- **Priority**: Low (P3)

#### Subtasks
- [ ] **F7.1.1 Build vs Adopt Decision**: Compare a custom VM with embedding an existing one (for example a WebAssembly runtime).
- [ ] **F7.1.2 Determinism & Metering Spec**: No floating point or host nondeterminism, bounded execution, memory and storage costs.
- [ ] **F7.1.3 State Integration**: How contract state fits the account model and state root.

### Task F7.2: Implementation & Hardening
- **Goal**: Implement and harden the VM.
- **Estimated Effort**: 8 weeks
- **Priority**: Low (P3)

#### Subtasks
- [ ] **F7.2.1 Interpreter & Host API**: Minimal, audited host interface.
- [ ] **F7.2.2 Fuzzing & Differential Testing**: Against a reference implementation where one exists.
- [ ] **F7.2.3 Dedicated Audit**: Separate from the core audit.

#### Definition of Done
- [ ] Execution is deterministic across nodes and bounded by metering.
- [ ] VM passes fuzzing and its own independent audit.
- [ ] State root includes contract state.

---

## 38. Sprint F8: Scaling (Planned Specification)

> [!IMPORTANT]
> **Sprint F8 Primary Objective**: Decide, from real testnet and mainnet data, whether sharding is needed, and if so design it. Revisit only after real throughput data exists.

### Task F8.1: Evidence & Decision
- **Goal**: Avoid sharding unless measurements demand it.
- **Estimated Effort**: 2 weeks
- **Priority**: Low (P3)

#### Subtasks
- [ ] **F8.1.1 Bottleneck Analysis**: Identify whether signature verification, bandwidth, state or consensus is the limit.
- [ ] **F8.1.2 Cheaper Alternatives First**: Evaluate signature pruning, batching, aggregation and parameter tuning before sharding.
- [ ] **F8.1.3 Decision Record**: Go/no-go with data.

### Task F8.2: Sharding Design (only if approved)
- **Goal**: Specify shard assignment, cross-shard transactions and validator security.
- **Estimated Effort**: 8 weeks
- **Priority**: Low (P3)

#### Subtasks
- [ ] **F8.2.1 Shard Model & Security Argument**: Assignment, rotation, and honest-majority assumptions per shard.
- [ ] **F8.2.2 Cross-Shard Protocol**: Atomicity and failure handling.

#### Definition of Done
- [ ] The decision is backed by recorded measurements.
- [ ] If approved, the design has a security argument and an audit plan.

---

## 39. Sprint F9: Interoperability (Planned Specification)

> [!IMPORTANT]
> **Sprint F9 Primary Objective**: Connect to other chains with bridges only after the core chain is audited. Bridges are the highest-risk item in the roadmap.

### Task F9.1: Bridge Threat Model & Design
- **Goal**: Understand trust assumptions before writing code.
- **Estimated Effort**: 4 weeks
- **Priority**: Low (P3)

#### Subtasks
- [ ] **F9.1.1 Trust Model**: Who verifies what, and what a failure costs. Prefer light-client verification over trusted multisigs where possible.
- [ ] **F9.1.2 Limits & Circuit Breakers**: Rate limits, caps and an emergency pause.
- [ ] **F9.1.3 Design Spec & Audit Plan**.

### Task F9.2: Implementation & Staged Rollout
- **Goal**: Ship cautiously.
- **Estimated Effort**: 8 weeks
- **Priority**: Low (P3)

#### Subtasks
- [ ] **F9.2.1 Testnet-Only Bridge**: No real value.
- [ ] **F9.2.2 Dedicated Audit**: Independent of the core audit.
- [ ] **F9.2.3 Capped Mainnet Launch**: Low caps first, raised only with evidence.

#### Definition of Done
- [ ] Dedicated bridge audit complete with all critical and high findings fixed.
- [ ] Caps and pause mechanism tested.
- [ ] Core chain audit was completed first.

---

## 39A. Sprint F10: Light Clients (Planned Specification)

> [!IMPORTANT]
> **Sprint F10 Primary Objective**: Let wallets and applications verify headers, validator-set changes and account balances without running a full node and without simply trusting a node's RPC. The main PQ-specific difficulty is proof size: ML-DSA signatures are 2,420 B each and cannot be aggregated, so a header proof is large.

```
+----------------------------------------------------------------------------+
|  trusted checkpoint (height, header hash, validator set)                   |
|        │                                                                   |
|        ▼                                                                   |
|  header N ──► check > 2/3 commit signatures from the known validator set    |
|        │      ─► follow validator-set hash changes                          |
|        ▼                                                                   |
|  account proof (Merkle path to header.state_root) ─► verified balance/nonce |
+----------------------------------------------------------------------------+
|  Full node serves: headers + commit proofs + account proofs (RPC)           |
+----------------------------------------------------------------------------+
```

### Task F10.1: Full-Node Proof Serving
- **Goal**: Make full nodes able to serve what a light client needs, using the hooks reserved in v1.
- **Estimated Effort**: 2 weeks
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F10.1.1 Hook Audit**: Confirm the header contents and the Merkle state root specified in Sprints 0.5, 3 and 4 are sufficient. If they are not, a hard fork is needed, so decide this before implementing anything.
- [ ] **F10.1.2 Proof RPC**: Endpoints to fetch a header with its commit signatures, validator-set changes between two heights, and an account inclusion or non-inclusion proof. Same size and rate limits as other RPC.
- [ ] **F10.1.3 Proof Size Measurement**: Measure real proof sizes at the maximum validator-set size and compare with the estimate in `docs/limits.md`.

### Task F10.2: Light-Client Library (`pq-light`)
- **Goal**: A library that verifies chain data from an untrusted node.
- **Estimated Effort**: 4 weeks
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F10.2.1 Header Verification**: Verify more than 2/3 of voting power signed the header, using the validator set known from the trusted checkpoint.
- [ ] **F10.2.2 Validator-Set Tracking**: Follow validator-set changes through the validator-set hash, and reject a header whose set change is not itself properly committed.
- [ ] **F10.2.3 Skipping Verification**: Jump forward by verifying a header far ahead when the validator set has changed little, to avoid downloading every header. Define the safety condition and prove or test it.
- [ ] **F10.2.4 Account Proof Verification**: Verify balance and nonce against `header.state_root`. Include a non-inclusion proof for an account that does not exist.
- [ ] **F10.2.5 Trusted Checkpoints**: Define how a client gets its initial trusted checkpoint and how often it must refresh (weak subjectivity). Document the trust assumption in `docs/threat-model.md`.

### Task F10.3: Security Review & Wallet Integration
- **Goal**: Make sure the light client is no weaker than the assumptions it states, and use it where it matters.
- **Estimated Effort**: 3 weeks
- **Priority**: Medium (P2)

#### Subtasks
- [ ] **F10.3.1 Attack Review**: Long-range attacks, eclipse attacks (all peers malicious), stale checkpoints, and a malicious node withholding proofs. Record mitigations or accepted risks.
- [ ] **F10.3.2 Wallet Integration**: `pq-wallet` can verify balances and transaction inclusion through `pq-light` instead of trusting one node's RPC.
- [ ] **F10.3.3 Fuzzing & Independent Review**: Fuzz the proof and header decoders. Include `pq-light` in an independent security review.

#### Definition of Done
- [ ] A light client verifies the header chain, validator-set changes and an account balance against a trusted checkpoint, with a node it does not trust.
- [ ] A forged header, a wrong validator set, a bad proof and a stale checkpoint are each rejected in tests.
- [ ] Measured proof sizes and verification cost are documented, and the wallet uses the light client.
- [ ] The trust assumptions and attack review are written into the threat model, and independent review is complete.

**Enables**: F1 (wallet hardening can rely on verified data), F9 (bridges commonly need light-client verification).

---

## 40. Before Mainnet

The following must be complete before any real value is held:

- [ ] Independent security audit (Sprint 6, Task 6.3).
- [ ] Legal and regulatory review of launching a real token (Sprint 6, Task 6.4).
- [ ] Realistic throughput expectation communicated: **tens of transactions per second, not thousands**.

---

## 41. Master Project Definition of Done (v1)

v1 is complete when every item below is true:

- [ ] **Scaffold**: Container-native build, test, lint and format gates all pass (Sprint 0).
- [ ] **Design Specs**: Threat model, economics, limits, upgrade process, genesis and the protocol spec exist, were reviewed by someone other than the author, and match the shipped code (Sprint 0.5, kept current by every sprint).
- [ ] **Crypto**: ML-DSA-44 signing and verification pass NIST known-answer tests and a cross-check, and review checkpoint 1 is closed (Sprint 1).
- [ ] **Format**: Transactions have a canonical encoding, a nonce, a version byte and a separate signature (Sprint 2).
- [ ] **Ledger & Wallet**: A single node validates and persists account-model state correctly and durably, and `pq-wallet` can produce valid signed transactions offline (Sprint 3).
- [ ] **Consensus**: A small validator set finalizes blocks safely under faults, and review checkpoint 2 is closed (Sprint 4).
- [ ] **Network, RPC & Wallet**: Multiple nodes converge via libp2p gossip and sync, survive hostile input, and a new user can transact using only `pq-wallet` and RPC (Sprint 5a).
- [ ] **Operations**: Metrics and health endpoints, a persistent double-sign watermark, a validator key policy, signed releases with an SBOM, and a published security policy are in place (Sprint 5b).
- [ ] **Testnet**: A public testnet has run without unresolved halts or forks (Sprint 6).
- [ ] **Audit**: Independent security audit finished with critical and high findings fixed (Sprint 6).
- [ ] **Legal**: Legal and regulatory review complete (Sprint 6).
- [ ] **Full Workspace Gates**: `cargo test --workspace`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo fmt --all -- --check` and `cargo deny check` pass inside Docker Compose on the final tree.
- [ ] **Docs**: `README.md`, `code-build.md`, `project-structure.md` and `docs/` match the shipped system.

---

## 42. Open Items

Resolved by the latest revision: the design specs now have an owner sprint (0.5), a minimal wallet CLI and node RPC are in v1 (Sprints 3 and 5a), and independent reviews now follow Sprints 1 and 4 instead of only a final audit.

Still open:

- **Operations (now Sprint 5b)**: metrics, logging, validator key safety, release signing and security disclosure are their own sprint (Tasks 5b.1 to 5b.3). Remote signers and hardware-backed validator keys remain deferred.
- **Light clients (now planned)**: scheduled as post-v1 Sprint F10, with v1 hooks in Sprints 0.5, 3 and 4 (header contents, provable Merkle state root, validator-set hash). Open question: whether the public testnet needs light-client support earlier, which would pull part of F10 into v1.
- **Reviewer availability**: the checkpoints assume an independent reviewer exists. Identify candidates before Sprint 1 ends, because lead times can be long.
- **Supporting docs outside this file**: `context/project-structure.md` and `context/current-feature.md` still describe the earlier order (scaffold, then MVP 1). Update them to include Sprint 0.5 when you start Sprint 0.
