# Sixty-third pass — Flatpak runtime bump (v0.5.58)

Verification addendum: #129.

Packaging only, released by Seth 2026-12-20 21:33 EST
("yeah can we just bump it instead of installing old
stuff"). Fracker would not start on Seth's Bazzite
machine:

    $ flatpak run io.github.sethkinast.Fracker
    error: runtime/org.freedesktop.Platform/x86_64/24.08 not installed

The 24.08 Freedesktop runtime had been dropped from his
system while the bundle still depended on it. Rather
than reinstall the old runtime, the manifest moves to
the current one. Target verified 2026-12-20: current
Freedesktop Platform is 26.08 (Flathub appstream
freedesktop-sdk-26.08.6), and the CI container tag
`ghcr.io/flathub-infra/flatpak-github-actions:freedesktop-26.08`
exists. 26.08, not 25.08 — latest maximizes the time
before this recurs. Explicitly NOT in this pass: the
p75 acquisition-budget value model (needs Seth's
confirm), Maroo mission-completion detection (mechanism
choice pending), the profile long-TTL direction (held),
the invalid-payload latch follow-up (pending), the chime
volume tweak (parked), and the pass-38 template gate
(owed).

## The bump

Two one-line changes, plus the version bump:

- `io.github.sethkinast.Fracker.yml`:
  `runtime-version: '24.08'` -> `'26.08'`. The SDK
  (`org.freedesktop.Sdk`) and the
  `org.freedesktop.Sdk.Extension.rust-stable` extension
  stay unpinned: flatpak-builder resolves an unpinned
  SDK to the runtime version and an unpinned extension
  to the SDK version, so both follow the bump without
  explicit pins.
- `.github/workflows/flatpak.yml`: CI container
  `freedesktop-24.08` -> `freedesktop-26.08`, so the
  bundle is built with the matching SDK.
- Version 0.5.57 -> 0.5.58 in `Cargo.toml` plus the
  fracker entry in `Cargo.lock` (lock diff = version
  line only).

No app behaviour changes: no `src/` edits, no data
edits, no test changes.

## Verification

Local gates, measured on the pass-63 tree:

- `cargo build --release --locked --offline` green
  (6m 43s; only the 2 pre-existing lib warnings).
- `cargo test --locked --offline`: **535 passed,
  0 failed** (lib 505, ab_pass61 1, golden 15,
  packaging 7, resident 6, tray_quit 1) — identical
  to v0.5.57, as expected for a packaging-only pass.
- Lock diff = version line only.
- Flathub refs confirmed present before the bump:
  `runtime/org.freedesktop.Platform/x86_64/26.08` and
  `runtime/org.freedesktop.Sdk.Extension.rust-stable/x86_64/26.08`,
  so the unpinned SDK and extension resolve at 26.08.
- The CI bundle build on the `v0.5.58` tag is the
  packaging gate: leptonica 1.85.0 and tesseract
  5.4.1 compile against the 26.08 SDK and the Rust
  binary builds with the 26.08 rust-stable extension.
  The release publishes only if that build succeeds.

Live verification owed: Seth installs the new bundle
(`flatpak install --user fracker.flatpak`), the 26.08
runtime resolves from Flathub, and
`flatpak run io.github.sethkinast.Fracker` starts.
