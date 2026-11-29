# Releasing emosh

Releases are built by [cargo-dist](https://opensource.axo.dev/cargo-dist/) (`dist-workspace.toml`,
`.github/workflows/release.yml`). Pushing a version tag builds every platform and publishes a
GitHub Release with the archives and the two installers. Nothing is published to crates.io.

## What a release contains

- **Installers:** `emosh-installer.sh` (`curl | sh`) and `emosh-installer.ps1` (`irm | iex`).
- **Archives** for:
  - Linux: x86_64, aarch64 (Raspberry Pi 3/4/5, 64-bit), armv7 (Pi 2/3/4, 32-bit), armv6 (Pi Zero, Pi 1)
  - macOS: Apple Silicon and Intel
  - Windows: x86_64

## Cutting a release

```bash
# 1. Bump the version in Cargo.toml (Cargo.lock follows on the next build)
cargo build
git commit -am "chore: bump version to 0.1.11"
git push origin master

# 2. Tag it and push the tag
git tag v0.1.11
git push origin v0.1.11
```

`version-check.yml` fails the run if the tag and `Cargo.toml` disagree. The builds take 10–15
minutes; the release appears under GitHub Releases when they finish. Then check it:

```bash
curl -fsSL https://github.com/significance/emosh/releases/latest/download/emosh-installer.sh | sh
emosh --version
```

Versions follow [Semantic Versioning](https://semver.org/): a fix bumps the patch, a feature the
minor.

## If it fails

- Read the failing job in the Actions tab.
- The tag must match `Cargo.toml` exactly (`v0.1.11` ↔ `version = "0.1.11"`).
- Run what CI runs first: `just check` (or `cargo test`, `cargo clippy -- -D warnings`,
  `cargo fmt --check`).
- A macOS job waiting forever usually means a retired runner label: the pinned runners are in
  `[dist.github-custom-runners]` in `dist-workspace.toml`.

## Adding more installers (optional)

**Homebrew:** create a public `significance/homebrew-emosh`, add a PAT with `repo` and
`workflow` as the `HOMEBREW_TAP_TOKEN` secret, uncomment `tap` under `[package.metadata.dist]` in
`Cargo.toml`, add `"homebrew"` to `installers` and `publish-jobs` in `dist-workspace.toml`, and
run `dist generate`. Then: `brew install significance/emosh/emosh`.

**npm:** add an npm granular access token as the `NPM_TOKEN` secret, add `"npm"` to
`installers` and `publish-jobs`, and run `dist generate`.
