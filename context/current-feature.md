# Current Feature: None

## Status
Not started

## Goals
No feature is active. The work order is set by [`specs/spec-roadmap.md`](specs/spec-roadmap.md):

1. **Sprint 0: Project scaffold.** Cargo workspace, `Dockerfile`, `docker-compose.yml` with `build` and `test` services, manual-trigger CI workflow. Next up.
2. **Sprint 0.5: Design specs.** Threat model, economics and fees, size and state-growth limits, upgrade process, genesis, and the protocol spec. Documents only, written before the code that depends on them. Can overlap the end of Sprint 0.
3. **Sprint 1: Keys and signatures.** Key generation, address derivation, signing and verification, with test vectors (ML-DSA-44). Followed by review checkpoint 1.

After those, in order:

4. **Sprint 2: Transaction format.** Nonce, version byte, signature kept separate from the body, canonical serialization, limits from `docs/limits.md`.
5. **Sprint 3: Single-node ledger.** Account-model state, persistent store, validation, Merkle state root, and the minimal offline wallet CLI.
6. **Sprint 4: Consensus.** Block production and small validator-set BFT proof-of-stake. Followed by review checkpoint 2.
7. **Sprint 5a: Networking, RPC and wallet.** libp2p discovery, gossip and sync, multi-node verification, node RPC and the online wallet CLI (Tasks 5a.1 to 5a.5). Makes the testnet usable.
8. **Sprint 5b: Operations and release readiness.** Metrics and health endpoints, validator key safety with double-sign protection, release integrity, security disclosure (Tasks 5b.1 to 5b.3). Starts once the 5a multi-node stack exists. Task 5b.3 can run in parallel with 5a.
9. **Sprint 6: Testnet and audit.** Public testnet, full independent audit, legal and regulatory review.

## Notes
- Sprint 0.5 comes before any protocol code. Sprints 1 to 5b cite its documents (`docs/limits.md`, `docs/economics.md`, `docs/protocol-spec.md`), so do not start Sprint 1 until Sprint 0.5 meets its Definition of Done.
- Sprint 5b must be finished before Sprint 6 opens the public testnet, because outside operators need the key-safety policy, signed releases and `SECURITY.md`.
- Independent review checkpoints follow Sprint 1 and Sprint 4. Identify reviewers before Sprint 1 ends.
- All builds and tests run in containers. See [`code-build.md`](code-build.md).
- Layout and crate boundaries are in [`project-structure.md`](project-structure.md).

## History
(none yet)
