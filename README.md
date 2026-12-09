# Reproduction for renovatebot/renovate#48779

Shows how Renovate updates a crate with a vulnerability when the fixed version is younger than the `min-publish-age` of Cargo.

## Setup

- `Cargo.toml` depends on `smallvec = "1.6"`, and `Cargo.lock` locks the vulnerable `smallvec` 1.6.0 ([RUSTSEC-2021-0003](https://rustsec.org/advisories/RUSTSEC-2021-0003.html), fixed in 1.6.1).
- `.cargo/config.toml` sets `registry.global-min-publish-age = "520 weeks"`, so Cargo treats every version published in the last 10 years as too new, including `smallvec` 1.6.1.
- `rust-toolchain.toml` pins Rust 1.100.1, the first Cargo version which checks the publish age.
- `renovate.json` turns on `osvVulnerabilityAlerts` and `toolSettings.minimumReleaseAgeExcludeSecurityUpdates`.

## Current behavior (Renovate `main`)

Renovate proposes the security update to `smallvec` 1.6.1, but `cargo update --package smallvec@1.6.0 --precise 1.6.1` fails, because 1.6.1 is younger than `min-publish-age`:

```
error: failed to select a version for the requirement `smallvec = "^1.6"`
  version 1.6.1 is too new (published 2161 days ago, minimum age 520 weeks)
help: to use too-new packages anyways, re-resolve with `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`
```

The security update shows an artifact error and does not update `Cargo.lock`.

## Expected behavior (with #48779)

With `toolSettings.minimumReleaseAgeExcludeSecurityUpdates: true`, Renovate passes `--config 'resolver.incompatible-publish-age="allow"'` only to the `cargo update` command of the security update, and `Cargo.lock` gets `smallvec` 1.6.1:

```
cargo update --config net.git-fetch-with-cli=true --config 'resolver.incompatible-publish-age="allow"' --manifest-path Cargo.toml --package smallvec@1.6.0 --precise 1.6.1
    Updating smallvec v1.6.0 -> v1.6.1 (published 2161 days ago, minimum age 520 weeks)
```

Both results come from `renovate --dry-run=full --binary-source=global` with Rust 1.100.1.
For the current behavior, the global config sets `toolSettings.minimumReleaseAgeExcludeSecurityUpdates: false`, which overrides the repository config like Renovate without #48779.

Updates which are not security updates still follow `min-publish-age`.
