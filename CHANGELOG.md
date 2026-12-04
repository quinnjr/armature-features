# Changelog — `armature-features`

All notable changes to this crate will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this crate adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Earlier changes are recorded in the workspace [`CHANGELOG.md`](../CHANGELOG.md).

## [Unreleased]

## [0.7.0] - 2026-12-04

### Changed

- `hex`, `rand` and `thiserror` are now optional, enabled only by the `launchdarkly` feature that uses them.
- Raised the MSRV to Rust 1.100 (`rust-version = "1.100"`); the CI MSRV job now checks on 1.100.0.

### Removed

- Dropped unused dependencies: `armature-core`, `async-trait`, `chrono`.

## [0.6.0] - 2026-10-29

### Changed

- Requires `armature-core` 0.12 (was `0.11`).

## [0.5.0] - 2026-10-17

### Security

- LaunchDarkly adapter: every evaluation attribute is now marked **private** (redacted from analytics events) unless allowlisted via `LaunchDarklyProvider::with_public_attributes`. Contexts with no `user_id` are sent as `anonymous` contexts keyed by a SHA-256 digest of `session_id` (or a fresh random key), instead of every anonymous user sharing the key `"anonymous"`; `session_id` itself is never sent.

### Changed

- **Breaking:** `launchdarkly::to_ld_context` takes a second `&HashSet<String>` argument (the public-attribute allowlist). Migration: pass `&HashSet::new()` for all-private, or use `LaunchDarklyProvider::evaluate`.

## [0.4.0] - 2026-09-15

### Changed

- **Breaking:** requires `armature-core` 0.10 (was `0.9`); its types appear in this crate's API, so the requirement change is breaking here and the minor moves. Part of the `armature-core` 0.10 release train.
- The `launchdarkly` feature uses `launchdarkly-server-sdk` 3.1 (was 2.6), which needs Rust 1.93 or later. Default features are off, so the TLS stack stays what 2.6 used: rustls with native roots, and aws-lc-rs for crypto. Event compression stays off. The adapter's API is unchanged.

## [0.3.0] - 2026-08-05

### Changed

- **Requires `armature-core` 0.9 (breaking).** The requirement moved `0.8` →
  `0.9`. `armature-core 0.9.0` itself moves `armature-h1` across a breaking
  0.x boundary; because `armature-core` types appear in this crate's own
  public API, the requirement change is breaking here too and the minor moves
  with it. Under Cargo's 0.x caret rules the 0.8 and 0.9 types are distinct
  and do not unify, so a consumer holding an `armature-core 0.8` type cannot
  pass it to this crate. Part of the `armature-core 0.9.0` release train; see
  `armature-core`'s CHANGELOG for the publish order.

## [0.2.2] - 2026-08-04

### Fixed

- Requirements on sibling armature crates name a minor instead of `0`. Under
  Cargo's 0.x rules `version = "0"` matches any release ever made, and edition
  2024 selects the MSRV-aware resolver, so a consumer declaring an older
  `rust-version` was handed the oldest version satisfying it — resolving
  `armature-core = "0"` on Rust 1.89 produced `armature-core 0.2.3` while an
  explicit `armature-core = "0.8"` elsewhere in the same graph pulled 0.8.2.
  Two copies of core, and a build failing on symbols the older one lacks. Each
  0.x minor in this family is a breaking change, so the requirement now names
  one. No API change.
