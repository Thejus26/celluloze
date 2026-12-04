# AI Interaction Guidelines: Post-Quantum Cryptocurrency

## Communication

- Be concise and direct. Explain non-obvious cryptographic and design decisions clearly.
- Ask before large refactors or architectural changes.
- Don't add features or crates outside the v1 scope in [`project-overview.md`](project-overview.md).
- Never delete files without explicit confirmation.
- **Local toolchain**: there is no host Rust toolchain. All builds and tests run in Docker, per [`code-build.md`](code-build.md).

## Crypto-Specific Rules

- Never write cryptographic primitives. Use `ml-dsa` (RustCrypto) or `liboqs`.
- Never log or print secret keys or seeds, and never commit them.
- If a change would hardcode the signature scheme, stop and use the version byte instead.
- Flag anything that touches consensus correctness, key handling, or serialization for extra review.
- Mainnet, tokenomics, and legal questions are not the AI's to settle. Point out that regulatory implications must be checked first.

## Workflow

For every feature or fix:

1. **Document**: describe it in `context/current-feature.md`.
2. **Branch**: create a git branch (`feature/<name>`, `fix/<name>`).
3. **Implement**: follow [`coding-standards.md`](coding-standards.md) and the boundaries in [`project-structure.md`](project-structure.md).
4. **Verify**: scoped container runs while editing, full gates once at the end ([`code-build.md`](code-build.md)).
5. **Commit**: only after verification passes.
6. **Merge** into `main`.
7. **Record**: move the entry from `current-feature.md` into `feature-history.md`.

## Context Files

| File | Purpose |
| --- | --- |
| `project-overview.md` | What the project is, decisions, lean design, caveats |
| `project-structure.md` | Proposed workspace layout and crate boundaries |
| `coding-standards.md` | Rust and crypto rules, quality gates |
| `code-build.md` | Container-native build policy |
| `current-feature.md` | The feature in progress |
| `feature-history.md` | Completed features |
| `specs/spec-roadmap.md` | MVP task list |
| `archive/notes.txt` | Market-timing and risk background |
