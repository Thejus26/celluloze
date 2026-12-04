# Project Structure: Post-Quantum Cryptocurrency

- **Document**: `context/project-structure.md`
- **Reference**: [`project-overview.md`](project-overview.md), [`specs/spec-roadmap.md`](specs/spec-roadmap.md)
- **Status**: Proposed. The README fixes the language (Rust) and the MVP order, not the exact layout. Adjust this file when the scaffold lands (Sprint 0) and again when the design specs land (Sprint 0.5).

## 1. Principles

- Rust workspace. The node, wallet core, and tooling are all Rust.
- One crate per MVP stage, so each stage can be built and tested alone.
- Dependencies flow one way: `crypto` -> `types` -> `ledger` -> `consensus` -> `node`.
- Signatures are separate from the transaction body (SegWit-style), so nodes can prune old signatures.
- No custom networking or consensus framework. Use libp2p. Write a minimal BFT loop only if full control is needed.

## 2. Proposed Layout

```
celluloze/
├── README.md
├── SECURITY.md               # Sprint 5b: vulnerability reporting and disclosure policy
├── context/                  # project notes and specs (this folder)
├── crates/
│   ├── pq-crypto/            # MVP 1: ML-DSA-44 keygen, sign, verify; address = hash(pubkey); test vectors
│   ├── pq-types/             # MVP 2: transaction (nonce, version byte), block, address types; serialization
│   ├── pq-ledger/            # MVP 3: account-model state, persistent store, tx validation
│   ├── pq-consensus/         # MVP 4: block production, small validator-set BFT
│   ├── pq-network/           # MVP 5: libp2p gossip and sync
│   ├── pq-node/              # binary: wires the crates above together; config, startup, RPC (Sprint 5a), metrics and health (Sprint 5b)
│   └── pq-wallet/            # wallet core and CLI: offline signing (Sprint 3), online commands (Sprint 5a); no hardware wallet support yet
└── docs/                     # design specs and review records (see below)
    ├── threat-model.md       # Sprint 0.5; updated in Sprint 6
    ├── economics.md          # Sprint 0.5: supply, fees, staking, rewards, slashing
    ├── limits.md             # Sprint 0.5: size limits, throughput budget, pruning, state growth
    ├── upgrade-process.md    # Sprint 0.5: version semantics, activation, emergency path
    ├── genesis.md            # Sprint 0.5: genesis format, chain id, initial validator set
    ├── protocol-spec.md      # Sprint 0.5 skeleton; every sprint adds its sections
    ├── decision-log.md       # Sprint 0.5: decisions and open questions
    ├── consensus-decision.md # Sprint 4: consensus approach decision record
    ├── rpc.md                # Sprint 5a: RPC endpoint reference
    ├── operations.md         # Sprint 5b: alert thresholds, validator key policy, rotation and compromise procedure
    ├── audit-notes.md        # review checkpoints (Sprints 1 and 4) and the Sprint 6 audit
    ├── operator-guide.md     # Sprint 6
    └── legal-regulatory-checklist.md  # Sprint 6
```

The roadmap's Sprint 0.5 is design only: it adds documents under `docs/`, not crates. The numbered `MVP n` labels in the crate comments above refer to the original MVP order and map to Sprints 1 to 5 of the roadmap.

## 3. Crate Boundaries

| Crate | Owns | Must not |
| --- | --- | --- |
| `pq-crypto` | Wrapper over RustCrypto `ml-dsa` (cross-check: `liboqs`), hashing (SHA-256 or SHA3-256), secret-key zeroizing | Implement primitives itself |
| `pq-types` | Wire formats, version byte, nonce | Touch state or the network |
| `pq-ledger` | Balances, nonces, address-to-pubkey reveal on first spend | Know about consensus |
| `pq-consensus` | Block proposal and voting for a small validator set, persistent signing watermark (double-sign protection) | Hardcode a signature scheme |
| `pq-network` | Peer discovery, gossip, sync | Validate business rules |
| `pq-node` | Config, startup, RPC | Contain protocol logic |
| `pq-wallet` | Encrypted keystore, transaction building and signing, CLI, RPC client | Contain protocol logic, or expose secret keys |

## 4. Placement Rules

- Design specs in `docs/` (Sprint 0.5) come first. If code needs a different value or rule, change the spec first and record why in `docs/decision-log.md`. Code must not silently diverge from `docs/protocol-spec.md`.
- Limits (sizes, validator-set maximum, fees) are constants taken from `docs/limits.md` and `docs/economics.md`, not values invented in a crate.
- Anything touching secret keys lives in `pq-crypto` or `pq-wallet`.
- Scheme-specific code is selected by the version byte, never assumed. This keeps the migration path open.
- Out of scope for v1, so no crate or module for them: scripting or smart contracts, privacy and zero-knowledge, multiple signature schemes, sharding, bridges, a custom VM, a light-client library (`pq-light`, planned in roadmap Sprint F10).
- v1 must still leave the light-client hooks in place: block headers commit to the state root, transaction root and validator-set hash, and the ledger state root is a Merkle structure that supports account proofs.
