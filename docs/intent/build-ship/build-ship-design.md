---
parent: high-level-design
prefix: SHIP
---

# Build and ship

## Context and Design Philosophy

Showrunner ships as one container image. This segment owns how that image is built reproducibly from committed lockfiles, how small and unprivileged its runtime is, which checks gate a merge, how dependencies are scanned and kept current, and how a published image is signed and attested so a homelab operator can verify what they pull. The guiding posture is supply-chain conservatism: install exactly what was audited, run nothing at install time, pin every base image and action by digest, and let Renovate move the pins.

## Image

`Dockerfile` has three stages:

1. **`frontend-build`** on `node:<major>-trixie-slim` (digest-pinned), the major `mise.toml` pins. Copies `package.json`, `package-lock.json` and `.npmrc` (which sets `ignore-scripts=true` and `min-release-age=7` for every npm install, so npm resolves no version published in the last seven days), runs `npm ci --ignore-scripts --no-audit --no-fund`, then `npm run build`. glibc Debian rather than Alpine so the lockfile resolves to the same tree CI audited (the comment above the `frontend-build` stage's `FROM`); `--ignore-scripts` because the toolchain ships platform binaries, not install hooks (the comment above its `RUN npm ci`).
2. **`backend-build`** on `rust:<major.minor>-slim-trixie` (digest-pinned), the release `rust-toolchain.toml` pins. Copies `Cargo.toml` and `Cargo.lock` without a glob so a missing lockfile fails the build (`COPY backend/Cargo.toml backend/Cargo.lock`), warms a dependency layer with a placeholder `main.rs`, then `cargo build --release --locked`. It also pre-creates `/rootfs/data` owned by uid 65532, because the runtime has no shell to `mkdir` or `chown` (the `backend-build` stage's `RUN mkdir -p /rootfs/data` instruction).
3. **Runtime** on `ghcr.io/chainringlabs/base/glibc-dynamic:aged` (digest-pinned): the copy of `cgr.dev/chainguard/glibc-dynamic` that `chainringlabs/base-images` signature-verifies daily and releases under `aged` three days later, because `cgr.dev` gives Renovate no release date to apply the 7-day age to. No shell, no package manager, no libssl; TLS is rustls using the image's CA bundle (the comment above the runtime stage's `FROM`). It receives only the binary, the built `dist/` as `/app/static`, and `/data`, all owned by 65532, and runs as that uid by image default. `ENV STATIC_DIR=/app/static`, `EXPOSE 3001`, entrypoint is the binary. `HEALTHCHECK` runs the binary's own `--healthcheck` mode (`app`) every 30 s with a 5 s timeout, a 10 s start period, and 3 retries, so the container reports `unhealthy` once the database probe has failed three times in a row.

`docker-compose.yml` builds locally, restarts unless stopped, publishes `3001:3001`, mounts the named volume `showrunner_data` at `/data`, and passes `SERVER_HOST`, `SERVER_PORT`, `DATABASE_URL`, `TMDB_API_KEY` (required: compose refuses to start when it is unset or empty, before the container exists), `RESYNC_CRON`, `TIMEZONE`, `CORS_ALLOWED_ORIGIN`, and `RUST_LOG` with defaults, plus a hard-coded `STATIC_DIR`. `DB_MAX_CONNECTIONS` is not passed. The compose file declares no `healthcheck` of its own and inherits the image's; `docker compose ps` shows the state. Docker does not restart a container for being unhealthy, so the status is for operators and orchestrators to act on. `.dockerignore` keeps `.git`, dotenv files, build outputs, `node_modules`, `dist`, Markdown, `.claude/`, `data/`, and `*.db` out of the context.

`backend/.cargo/config.toml` sets `registry.global-min-publish-age = "7 days"`, the Cargo counterpart of the `.npmrc` setting: any cargo command that resolves versions (`cargo update`, `cargo add`, a build without `--locked`) considers no crate version published in the last seven days, from Cargo 1.100. The image build itself never resolves, because it builds with `--locked`.

## Merge gates (`ci.yml`)

On pull requests directly, and as a workflow called from `docker-publish.yml` on every push to `main` or `v*` tag, two jobs under `permissions: contents: read`. Branch protection on `main` lists both as required checks, so a pull request cannot merge while either is red:

| Job | Steps |
|---|---|
| Backend (Rust) | the Rust release in `rust-toolchain.toml`, with clippy, rustfmt and llvm-tools; `cargo fmt --check`; `cargo clippy --all-targets -- -D warnings`; `cargo llvm-cov --lcov --fail-under-lines 85`; upload `lcov.info` |
| Frontend | the Node version in `mise.toml`; `npm ci`; `npx tsc --noEmit`; `npx biome ci .`; `npm run test:coverage` (vitest thresholds 85/85/85/80 from `vitest.config.ts`); upload `lcov.info` |

Two files at the repository root name the exact versions a contributor's shell and CI use: `mise.toml` for Node (read by `setup-node` and the shared scan) and `rust-toolchain.toml` for Rust (read by rustup). The Dockerfile cannot read them, so its build images name the same Node major and Rust minor, and the shared workflow lint fails when they differ. A new release therefore reaches CI only through a pull request.

A third job runs only on the Monday 13:00 UTC schedule and calls the supply-chain workflow in absolute mode, so an advisory that lands against already-merged dependencies surfaces weekly (the `schedule` trigger and the `supply-chain` job). Every action is SHA-pinned with a version comment, maintained by Renovate's `helpers:pinGitHubActionDigests`.

## Supply-chain scan

The scan is the organization's shared workflow in `chainringlabs/ci`, called at a pinned commit from `docker-publish.yml` (pushes, tags, pull requests) and from `ci.yml` (the weekly schedule). This repository tells it where the two lockfiles are (`frontend/`, `backend/`), and keeps the ignore lists; the scan reads the Node version from `mise.toml`; a change to the scan itself reaches this repository only when the pin is raised. The `SOCKET_SECURITY_API_KEY` secret is optional there, so bot-authored PRs, which cannot read secrets, still run the rest. Steps: `npm ci --ignore-scripts`; `npm audit signatures` (registry signature verification, not a vulnerability audit); a Socket Security scan of `frontend/` when the key is present, using an exact-pinned CLI version because `@latest` would execute arbitrary code in a job holding the key; OSV scanning in two modes; `cargo-deny` against `backend/deny.toml`.

OSV runs in **diff mode** on pull requests: the base branch's lockfiles are fetched, both old and new lockfile sets are scanned, the job refuses to compare if either scan wrote no results, and the reporter fails only on vulnerabilities the PR introduces. On pushes to `main` and on the schedule it runs in **absolute mode** over both lockfiles and fails on any known vulnerability that is not on an ignore list.

`cargo-deny` reads `backend/deny.toml`. Its licence, ban and source checks run on every event, so a pull request that brings in a crate under a licence outside the allow-list, a wildcard requirement, or a crate from outside crates.io fails before it merges. Its advisory check runs only alongside the absolute OSV pass, never on pull requests: `Cargo.lock` is already covered there by OSV diff mode, which carries the RustSec advisories, so the Rust side keeps the same rule as the npm side and fails only on what the PR introduces. The absolute runs keep `cargo-deny` as a second reader of the same advisories, so a RustSec advisory still fails `main` and the weekly scan even if OSV lags on an ingest; it also denies unmaintained crates there. A yanked release is only reported: with the 7-day publish age in `backend/.cargo/config.toml`, cargo cannot take the replacement of a freshly yanked version for a week, and a denial would stop every image publish until then, as it did on 2026-12-02. A yank made for a security reason comes with an advisory, which still fails.

**Ignore lists.** A failing absolute scan blocks every publish, so an advisory with no usable fix needs a way to be accepted without leaving `main` red. Each lockfile has an `osv-scanner.toml` beside it (`frontend/osv-scanner.toml`, `backend/osv-scanner.toml`) that OSV reads in both modes; an entry names the advisory, a `reason`, and an `effectiveUntil` date, and OSV reports the advisory again once that date passes. `cargo-deny` reads the `ignore` list in `backend/deny.toml`, which has no expiry of its own, so every id there must also be an entry in `backend/osv-scanner.toml`: the OSV entry carries the reason and the date, and its expiry fails the absolute scan even while `cargo-deny` still passes. `backend/tests/supply_chain.rs` reads both files and enforces that pairing, along with a reason and date on every OSV entry. An entry is for an advisory that cannot be fixed by an upgrade available today and whose exposure in this deployment has been judged; the reason records both. The date is a forced re-evaluation, not a prediction of when the fix ships.

## Publish (`docker-publish.yml`)

On push to `main`, on `v*` tags, and on pull requests, with no workflow-level permissions (`permissions: {}`), each job granted only its own and the publish job alone holding the wide ones (packages, id-token, attestations, artifact-metadata): the supply-chain scan and, on pushes and tags, the CI gates (`ci.yml` as a called workflow) run first, then `image`, which requires both. `image` is a call of the organization's shared publish workflow (`chainringlabs/ci`, pinned by commit), so the steps that follow are that workflow's and this repository cannot alter them; the signature names the shared workflow as signer and this repository as source. Pull requests build only. Pushes log in to GHCR with the workflow token, derive tags (`latest` on the default branch, semver `X.Y.Z` and `X.Y` from `v*` tags, `sha-<short>` always), build with GitHub Actions cache, push, then `cosign sign --yes` keyless against the digest, generate an SPDX SBOM from the pushed digest, and attach SBOM and SLSA build-provenance attestations to the registry. The build is single-platform (the runner's `linux/amd64`). The publish job depends on the scan but not on `ci.yml`.

## AI review (`codex-review.yml`)

`codex-review.yml` calls the organization's shared Codex review workflow (`chainringlabs/ci`, pinned by commit) when a pull request is opened, reopened, marked ready or pushed to. It gives each pull request a second opinion from a model of a different vendor than the agent that writes most of the code, posted as a new comment for each reviewed commit, with the earlier ones collapsed as outdated. It is advisory: its checks (`review / Review` and `review / Comment`) are not required, and a failed or mistaken review blocks nothing. The shared workflow treats the pull request as untrusted text. Its `Review` job can only read the repository and runs OpenAI's Codex action with no network, sending its requests to OpenRouter under the organization's `OPENROUTER_API_KEY` secret, which the caller passes by name. Its `Comment` job, the only one whose token can write to the pull request, runs no code from it. Draft pull requests, bot-authored ones and ones from forks are skipped, and a new commit cancels the review of the one before it.

## Retention and dependency updates

`ghcr-retention.yml` runs Mondays 06:00 UTC and on demand, with `packages: write`, keeping `latest` plus the five most recent tagged versions and deleting untagged manifests; the pruning is done by the organization's shared retention workflow (`chainringlabs/ci`, called at a pinned commit), which relies on the cleanup action being referrer-aware so signatures and attestations of kept images survive. Because every `main` push adds a `sha-*` tag, older semver tags fall out of the five.

`renovate.json` extends the shared preset `github>chainringlabs/renovate-config`, which sets the policy. It will: digest-pin Docker images and GitHub Actions; propose a new Node major or Rust minor for the pin file and its build image in the same PR, since the workflow lint fails while they differ; group minor and patch updates into one PR with a 7-day release age; digest updates at any time; majors are never auto-merged and get a `major-update` label; vulnerability fixes are labelled `security`, open immediately and auto-merge once 7 days old; lockfile maintenance runs weekly under the same 7-day age and is not auto-merged. A dependency that cannot take a newer version yet is held by a package rule with `allowedVersions`, naming the packages and describing what holds them and where that is tracked, so Renovate stops proposing an update that cannot build and the rule says when to delete it. Runs on a night-and-weekend schedule in America/New_York with `platformAutomerge`, which depends on branch protection requiring the gates above.

## Decisions & Alternatives

| Decision | Chosen | Alternatives Considered | Rationale |
|----------|--------|------------------------|-----------|
| Builder base | Debian-slim glibc images | Alpine/musl | The committed lockfile is resolved against glibc in CI; building on the same libc installs exactly the audited tree (Dockerfile, the comment above the `frontend-build` stage's `FROM`). |
| Install discipline | `npm ci --ignore-scripts`; `cargo build --locked` with the lockfile required | `npm install`; tolerate a missing lockfile | Install only what was audited; run no lifecycle scripts; fail rather than resolve fresh (Dockerfile, the comment above `frontend-build`'s `RUN npm ci`, and `COPY backend/Cargo.toml backend/Cargo.lock`). |
| Runtime base | Chainguard `glibc-dynamic` from the 3-day-delayed `base/glibc-dynamic:aged` copy, uid 65532, rustls | Debian slim; Alpine; scratch; `cgr.dev` directly (no cooldown) | No shell or package manager to abuse, no libssl to patch; the image's CA bundle serves rustls (Dockerfile, the comment above the runtime stage's `FROM`; SECURITY.md, "What the app does protect"). |
| Pinning | Every image and action by digest, moved by Renovate | Floating tags | Reproducible builds; updates arrive as reviewed PRs (renovate.json, the `helpers:pinGitHubActionDigests` preset and the `matchCategories: ["docker"]` rule's `pinDigests`). |
| Build-image updates | A version change shares a PR with its pin in `mise.toml` or `rust-toolchain.toml`; digest updates come on their own | All Docker images in one PR | Grouping images apart from the pins splits a Node major or Rust minor into two PRs that each fail the workflow lint. The Rust image's tag names its Debian release, so its glibc version changes only with that release; a release change needs a check that the runtime's glibc is at least as new. |
| Dependency that cannot be updated yet | An `allowedVersions` rule in renovate.json with the reason and a tracking link in its `description` | Leave the failing update PR open; close the PR so Renovate ignores that version; `ignoreDeps` | An open PR holds one of three concurrent PR slots and re-runs a failing build on every rebase. A closed PR records no reason and nothing prompts revisiting it. `ignoreDeps` also stops the compatible minor and patch updates (SHIP-SUPPLY-006). |
| What gates a merge | fmt, clippy `-D warnings`, 85% backend line coverage, tsc, Biome, vitest thresholds | Lint only | CONTRIBUTING.md, "Before you push"; the PR template restates the same commands. |
| What gates a publish | The supply-chain scan and the CI gates, and branch protection requires the CI checks on pull requests | Scan only, relying on branch protection | Protection alone left two holes: a direct push to `main` and a merge with red checks (protection required no checks until SHIP-CI-005). Calling `ci.yml` from the publish run closes both without running the gates twice. |
| OSV on PRs | Diff mode, fail only on introduced vulnerabilities | Absolute on every PR | An advisory against a dependency already on `main` must not block unrelated PRs` steps). |
| `cargo-deny` advisories on PRs | Skipped; the advisory check runs only in the absolute pass (push to `main`, schedule) | Absolute on every PR; a per-advisory ignore list | OSV diff mode already scans `Cargo.lock` against RustSec, so a second, absolute advisory check on pull requests only reintroduces the stall the OSV decision removes: every open PR goes red the day an advisory lands against a crate on `main`. An ignore list needs a hand edit per advisory and leaves the stall in place until someone makes it. |
| Rust dependency policy tool | `cargo-deny` (advisories, licences, bans, sources) | `cargo audit` (advisories only) | Both read the RustSec database, so advisory coverage is the same; `cargo-deny` adds a licence allow-list and source restrictions, and it is the one tool every Rust repository in the organization uses. |
| Advisory with no available fix | A per-lockfile ignore entry with a reason and an `effectiveUntil` date; `cargo-deny` ignores mirror OSV entries | Leave `main` red until upstream ships; drop the scan from the publish gate; an undated ignore; pin the dependency to an unreleased upstream commit | A red scan blocks every publish, including unrelated fixes, for as long as upstream takes. Ungating the scan removes the check that keeps a vulnerable image from shipping. An undated ignore is never revisited. A git pin ships code no release has vetted. A dated entry keeps publishing and makes the scan fail again on a known day (SHIP-SUPPLY-005). |
| Socket secret | Optional; step self-skips | Required | Bot PRs run without secrets and would hard-fail the call (the shared scan declares the secret `required: false`). |
| Where the scan logic lives | The organization's shared workflow (`chainringlabs/ci`), pinned by commit | A copy in this repository | One reviewed scan for every repository; a change reaches this one only when its pin is raised. The ignore lists and the lockfile locations stay here. |
| Image trust | Keyless cosign signature, SPDX SBOM attestation, SLSA provenance | Unsigned; key-based signing | Verifiable with the workflow identity and no key to protect (SECURITY.md, "Supply chain"; README.md, "Verifying the image"). |
| Retention | `latest` + 5 tagged, untagged pruned, weekly | Keep everything | Bounded registry use with rollback headroom (ghcr-retention.yml, job `prune`, a call of the shared workflow in `chainringlabs/ci`). |
| Standing of the AI review | An advisory comment; its checks are not required | A required check; a review that requests changes | Its accuracy on this codebase is unmeasured. As a gate, a model's mistake or a provider outage would block merges, Renovate's auto-merge among them. |
| Platforms | `linux/amd64` only | Multi-arch | Matches the homelab host. |
| Health check | `HEALTHCHECK` in the image invoking the binary's `--healthcheck` mode | No check; curl in the image; a compose `healthcheck` command | A dead database with a live process should fail the container's health, not hide behind a 200. The distroless image has no shell or curl, and a compose `healthcheck` also executes inside the container, so the binary's own probe is the only command that can run there; declaring it in the image means every consumer of the image gets it, not only this compose file. |
| Health check cadence | 30 s interval, 5 s timeout, 10 s start period, 3 retries | Docker defaults (30 s / 30 s / 0 s / 3) | The probe's own 3 s limit fits inside 5 s; the start period covers migrations on first boot; three failures filter a single slow `SELECT 1`. |

## Open Questions & Future Decisions

### Resolved
*(none yet)*

### Deferred
1. **Unhealthy does not restart.** `restart: unless-stopped` acts on exit, not on health; recovering from a wedged database needs an operator or an external watcher.
2. **Inconsistent `npm ci` hardening.** `ci.yml`'s `frontend` job (step `Install dependencies`) runs lifecycle scripts; the Dockerfile and the scan do not.
3. **No `concurrency:` groups** on CI or publish; rapid pushes can race to tag `latest`.
4. **Semver tags are pruned** by the keep-5 rule once enough `sha-*` tags accrue, while README.md ("Updating") suggests pinning `0.1`.
5. **README backup procedure** (`docker compose exec app sqlite3 …`, README.md, "Backup & restore") cannot run in a shell-less image.
6. **Compose and docs disagree on variables.** `DB_MAX_CONNECTIONS` is documented but not passed; `STATIC_DIR` is passed but undocumented; overriding `SERVER_PORT` breaks the hard-coded `3001:3001` mapping.
7. **Ignore-file naming.** Both ignore files negate a dot-prefixed example file; the committed template is `env.example` without the dot.
8. **OSV SARIF** is written but never uploaded to code scanning; annotations are the only surfacing.
9. **Socket org** is hard-coded to `grecolabs`.

## References

- Dockerfile; docker-compose.yml; .dockerignore; .gitignore; env.example
- .github/workflows/ci.yml, codex-review.yml, docker-publish.yml, ghcr-retention.yml
- renovate.json; frontend/osv-scanner.toml; backend/osv-scanner.toml; backend/deny.toml; backend/tests/supply_chain.rs; frontend/vitest.config.ts (coverage thresholds)
- README.md ("Quick start (Docker)", "Verifying the image", "Updating", "Backup & restore"); SECURITY.md ("Supply chain"); CONTRIBUTING.md ("Before you push"); .github/pull_request_template.md
- Consumers: `app` (`STATIC_DIR`, env passthrough, health endpoint)
