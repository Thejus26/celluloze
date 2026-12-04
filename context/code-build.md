# Container-Native Build & Verification

- **Document**: `context/code-build.md`
- **Policy source**: `.claude/rules/build.md` (authoritative; this file summarizes it)
- **Stack**: Rust workspace, built and tested only through Docker / Docker Compose

## 1. Rule

Never run host `cargo`, `rustc`, `cmake`, `make`, `gcc`, or `clang` on the development machine. Never search for or install them. All builds, formatting, linting, and tests run in containers.

## 2. Commands

| Purpose | Command |
| --- | --- |
| Build release binaries | `docker compose run --rm build` |
| Run the test suite | `docker compose run --rm test` |
| Format check | `docker compose run --rm test cargo fmt --all -- --check` |
| Clippy | `docker compose run --rm test cargo clippy --workspace --all-targets -- -D warnings` |

## 3. Scoped Runs While Editing

Verify only the crates the diff touches:

- Check: `docker compose run --rm test cargo check -p <crate> --all-targets`
- Lint: `docker compose run --rm test cargo clippy -p <crate> --all-targets -- -D warnings`
- Test a crate: `docker compose run --rm test cargo test -p <crate> [<name-filter>]`
- Test one integration file: `docker compose run --rm test cargo test -p <crate> --test <file>`

Run the full-workspace gates once, at the end, and again only if code changed afterwards. Scoped runs do not catch breakage in dependent crates, so the final full gate is what covers that.

## 4. Cache Hygiene

- Keep `RUSTFLAGS` and the cargo profile identical across runs.
- Never run `docker compose down -v` or prune the `target_cache` / `cargo_cache` volumes. Either forces a full rebuild.

## 5. CI

Remote CI (`.github/workflows/ci.yml`, GitHub Actions) runs on the manual `workflow_dispatch` trigger only. There is no per-push, PR, or nightly gate.

## 6. Status

The Docker and Compose files (`Dockerfile`, `docker-compose.yml` with `build` and `test` services) do not exist yet. Creating them is part of the scaffold task in [`specs/spec-roadmap.md`](specs/spec-roadmap.md).
