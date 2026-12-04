# Coding Standards: Post-Quantum Cryptocurrency (Rust)

## 1. Core Rules

1. **Never implement the crypto yourself.** Use RustCrypto `ml-dsa` (FIPS 204). `liboqs` bindings are the fallback or cross-check.
2. **Secrets are handled carefully.** Zeroize secret keys (`zeroize`) and use constant-time helpers for comparisons involving secrets.
3. **Untrusted input is everywhere.** A node parses network input. No panics on malformed data: no `.unwrap()` or `.expect()` in library code, return typed errors.
4. **No `unsafe`.** Use `#![forbid(unsafe_code)]` in every crate unless a documented exception is approved.
5. **Don't hardcode the signature scheme.** Dispatch on the version byte of the address or transaction so a later migration stays possible.
6. **Keep it lean.** Don't add features, crates, or dependencies outside the v1 scope in `project-overview.md` (no scripting, privacy/ZK, multiple schemes, sharding, bridges, or custom VM).

## 2. Hashing and Sizes

- Use SHA-256 or SHA3-256 (256-bit output) for blocks, Merkle trees, and addresses.
- Address = hash(public key). The public key is revealed only when the account first spends.
- ML-DSA-44 sizes: public key 1,312 B, signature 2,420 B. Treat them as constants and test the lengths.

## 3. Testing

- Every crypto path has test vectors (known-answer tests).
- Negative tests: tampered message, tampered signature, wrong key, wrong version byte, wrong length.
- Property tests for serialization round-trips.
- Consensus code needs adversarial tests (faulty or silent validators), because correctness there is the hard part.

## 4. Error Handling and Logging

- Library crates: typed error enums (`thiserror`). The node binary may use `anyhow`.
- Never drop errors silently.
- Never log secret keys, seeds, or raw signatures.

## 5. Quality Gates

All must pass before a feature is complete. They run in containers, per [`code-build.md`](code-build.md).

- `cargo fmt --all -- --check`
- `cargo clippy --workspace --all-targets -- -D warnings`
- `cargo test --workspace`
- Before anything holds real value: an independent security audit.
