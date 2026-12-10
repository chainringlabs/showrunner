# Arrow: build-ship

How the one container image is built reproducibly, kept small and unprivileged, gated before merge, scanned and updated, published with signatures and attestations, and pruned.

## Status

**AUDITED** — last audited 2026-10-10 (git SHA `4da220e`). All 21 specs implemented and annotated; a publish now requires the CI gates, and branch protection requires them on pull requests. The LLD's remaining Deferred items stay open.

## References

### HLD
- docs/high-level-design.md (System Design → build-ship)

### LLD
- docs/intent/build-ship/build-ship-design.md

### EARS
- docs/intent/build-ship/build-ship-specs.md (19 specs: 19 implemented, 0 deferred, 0 active gaps)

### Tests
- The gate steps are their own checks (HLD → Annotation Conventions). `SHIP-IMAGE-002` to `006` describe the built image and have no check; `SHIP-SUPPLY-004` lives in JSON and cannot be cited.
- .github/workflows/ci.yml — job `backend`: steps `Check formatting`, `Lint with Clippy`, `Run tests with coverage`, `Upload backend coverage report`; job `frontend`: steps `Install dependencies`, `Type check`, `Lint and check formatting`, `Run tests with coverage`, `Upload frontend coverage report`; job `supply-chain` (schedule-only call of supply-chain.yml, absolute mode).
- The shared scan (`chainringlabs/ci` → supply-chain.yml, job `Scan`; check `Supply chain / Scan`), called from docker-publish.yml and ci.yml: steps `Install npm deps (no scripts)`, `Verify npm package signatures`, `Socket Security scan`, `Fetch base-branch lockfiles (PR diff mode)`, `OSV scan base lockfiles (PR diff mode)`, `OSV scan PR lockfiles (PR diff mode)`, `Check that both scans completed (PR diff mode)`, `Report vulnerabilities introduced by this PR`, `OSV scan (absolute)`, `cargo-deny` (licences, bans and sources on every event; advisories on absolute runs only).
- .github/workflows/docker-publish.yml — job `supply-chain` (call of the shared scan); job `image` (call of `chainringlabs/ci` → docker-publish.yml, job `Build`; check `image / Build`): steps `Extract metadata (tags, labels)`, `Build and push Docker image` (the only check that exercises `SHIP-IMAGE-001`; builds without pushing on pull requests), `Install cosign`, `Sign image with cosign (keyless)`, `Generate SBOM (SPDX)`, `Attest SBOM`, `Attest build provenance`.
- .github/workflows/ghcr-retention.yml — job `prune` (call of `chainringlabs/ci` → ghcr-retention.yml, job `Prune old GHCR versions`).
- backend/tests/supply_chain.rs — `every_osv_ignore_has_a_reason_and_an_expiry`, `every_cargo_deny_ignore_is_also_an_osv_entry`, `the_parsers_see_entries_and_reject_a_missing_expiry` (`SHIP-SUPPLY-005`); `every_renovate_version_hold_is_named_and_explained`, `a_version_hold_without_packages_or_a_tracking_link_is_reported` (`SHIP-SUPPLY-006`).
- Image verification by an operator is documented in README.md → Verifying the image (`cosign verify`, `gh attestation verify`).

### Code
- Dockerfile — stages `frontend-build` and `backend-build` (`SHIP-IMAGE-001`), the Chainguard runtime stage (`SHIP-IMAGE-002`), `ENV STATIC_DIR` / `EXPOSE` / `ENTRYPOINT` (`SHIP-IMAGE-003`), `HEALTHCHECK` (`SHIP-IMAGE-006`).
- docker-compose.yml — service `app` (`SHIP-IMAGE-004`; shared with `APP-CONFIG-004`, `APP-CONFIG-005`).
- .dockerignore — the whole file (`SHIP-IMAGE-005`).
- backend/Cargo.toml — the `reqwest` dependency with `rustls` in place of native-tls (`SHIP-IMAGE-002`).
- frontend/vitest.config.ts — `coverage.thresholds` (`SHIP-CI-001`).
- .github/workflows/ci.yml — `on` triggers (`SHIP-CI-001`, `SHIP-CI-004`), `permissions` (`SHIP-CI-003`), jobs `backend` and `frontend` (`SHIP-CI-001`), their upload steps (`SHIP-CI-002`), job `supply-chain` (`SHIP-CI-004`, `SHIP-SUPPLY-003`).
- .github/workflows/docker-publish.yml and ci.yml — job `supply-chain`, the call of the shared scan (`SHIP-SUPPLY-001`, `SHIP-SUPPLY-002`, `SHIP-SUPPLY-003`), and its `permissions` (`SHIP-CI-003`).
- .github/workflows/docker-publish.yml — workflow and job `permissions` (`SHIP-CI-003`), job `ci` (`SHIP-CI-001`, `SHIP-RELEASE-001`), job `supply-chain` (`SHIP-SUPPLY-003`), job `image` (`SHIP-RELEASE-001`), whose metadata step (`SHIP-RELEASE-001`), build step (`SHIP-IMAGE-001`) and cosign / SBOM / attestation steps (`SHIP-RELEASE-002`) live in the shared workflow in `chainringlabs/ci` that it calls.
- .github/workflows/ghcr-retention.yml — `permissions` (`SHIP-CI-003`), job `prune` (`SHIP-RELEASE-003`).
- backend/osv-scanner.toml, backend/deny.toml — the backend advisory ignore lists (`SHIP-SUPPLY-003`, `SHIP-SUPPLY-005`) and the licence, ban and source policy (`SHIP-SUPPLY-007`).
- renovate.json — `SHIP-SUPPLY-004`, `SHIP-SUPPLY-006` (JSON cannot carry a `@spec` comment; `SHIP-SUPPLY-006` is cited by its tests in backend/tests/supply_chain.rs).
- Related, unannotated: .gitignore; env.example; frontend/osv-scanner.toml (per-lockfile OSV ignore list read by the scan); README.md (Quick start, Verifying the image, Updating, Backup & restore); SECURITY.md (Supply chain); CONTRIBUTING.md (Before you push); .github/pull_request_template.md.
- Consumed from other segments: `app` — the binary's `--healthcheck` mode (`main`, `api::health::probe_from_env`) that the image's `HEALTHCHECK` runs, and the `STATIC_DIR` setting the runtime stage and compose file supply.
- Consumers: `app` (`STATIC_DIR`, environment passthrough, health endpoint).

## Architecture

**Purpose:** Produce a signed, scanned, reproducible image and keep untested or vulnerable changes off `main`.

**Key Components:**
1. Three-stage Dockerfile — lockfile-exact builds on glibc, distroless non-root runtime with a self-probing `HEALTHCHECK`.
2. `ci.yml` — formatting, lint, typecheck, tests with coverage floors; weekly absolute supply-chain scan of `main`.
3. The shared scan from `chainringlabs/ci` — signatures, Socket, OSV diff on PRs; OSV absolute plus cargo-deny advisories on `main` and the weekly schedule, each honouring a dated per-lockfile ignore list.
4. `docker-publish.yml` and `ghcr-retention.yml` — scan-gated push, keyless signing, SBOM and provenance, weekly prune.
5. `renovate.json` — digest pinning and grouped, soaked auto-merges.

## Spec Coverage

| Category | Spec IDs | Implemented | Deferred | Gaps |
|----------|----------|-------------|----------|------|
| Image | SHIP-IMAGE-001 to 006 | 6 | 0 | 0 |
| CI | SHIP-CI-001 to 005 | 5 | 0 | 0 |
| Supply | SHIP-SUPPLY-001 to 007 | 7 | 0 | 0 |
| Release | SHIP-RELEASE-001 to 003 | 3 | 0 | 0 |

**Summary:** 21 of 21 active specs implemented; 0 deferred. (Specs with no test citation: SHIP-IMAGE-002, SHIP-IMAGE-003, SHIP-IMAGE-004, SHIP-IMAGE-005, SHIP-IMAGE-006 — image properties with no separate check; SHIP-SUPPLY-004 — uncitable JSON.)

## Key Findings

All nine are recorded as Deferred items in the LLD (Open Questions & Future Decisions → Deferred) and are still true at `4da220e`:

1. **`npm ci` hardening is inconsistent** — ci.yml:`frontend` step `Install dependencies` runs lifecycle scripts; Dockerfile:`frontend-build` and the shared scan's `Install npm deps (no scripts)` do not (LLD Deferred 3).
2. **No `concurrency:` groups** on ci.yml or docker-publish.yml; only the shared retention workflow that ghcr-retention.yml:`prune` calls declares one (LLD Deferred 4).
3. **Semver tags will be pruned** — the shared publish workflow's `Extract metadata` step adds a `sha-*` tag on every `main` push and ghcr-retention.yml:`prune` keeps five, while README.md → Updating suggests pinning `showrunner:0.1` (LLD Deferred 5).
4. **README backup instructions cannot work** — README.md → Backup & restore runs `docker compose exec app sqlite3 …` against the shell-less Dockerfile runtime stage (LLD Deferred 6).
5. **Variable passthrough disagrees with docs** — README.md → Configuration lists `DB_MAX_CONNECTIONS`, which docker-compose.yml:`app` does not pass; compose hard-codes `STATIC_DIR`, which the README does not document; `SERVER_PORT` is tunable but the `3001:3001` mapping is fixed (LLD Deferred 7).
6. **Floating `stable` Rust in CI vs pinned 1.98 in the image** — ci.yml:`backend` uses `dtolnay/rust-toolchain` with `toolchain: stable`; Dockerfile:`backend-build` pins `rust:1.98-slim-trixie` (LLD Deferred 8).
7. **Renovate residue** — renovate.json: overlapping Docker automerge rules (`automergeType: branch` vs the grouped PR), a stable-image list naming postgres/mariadb/nginx/redis/traefik, and `:enablePreCommit` without a pre-commit config (LLD Deferred 9).
8. **Ignore files negate a dot-prefixed example file** — .gitignore and .dockerignore both carry `!.env.example` while the committed template is `env.example` (LLD Deferred 10).

## Work Required

### Must Fix
*(none)*

### Should Fix
1. Add `--ignore-scripts` to ci.yml's `Install dependencies` step (Finding 2).
2. Fix the README backup procedure and the variable documentation (Findings 5, 6; cascade to `app` for `STATIC_DIR` / `DB_MAX_CONNECTIONS`).
3. Add `concurrency:` groups to CI and publish (Finding 3).

### Nice to Have
4. Clean up the Renovate rules and the ignore-file example name (Findings 8, 9).
5. Decide whether CI should pin the Rust toolchain to the image's version (Finding 7).
