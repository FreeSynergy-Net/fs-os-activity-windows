# Checklist: fs-os-activity-windows

Idea: one adapter per operating system behind the shared activity source interface; this one covers Windows.

These are the open items for this repo.

- [ ] Candidate crate: `windows-sys` 0.101.0 (MIT or Apache-2.0) for the last-input time; no ready crate for the presentation / focus-assist state was found, so check the system API directly.
- [ ] RB-2: adapter using the last-input time of the system and the presentation / focus-assist state (check for an existing crate first); implements the activity source interface of fs-kernel-interfaces (RB-1) and runs its conformance kit; the answer carries only active / idle since / presenting flags.
- [ ] Linux job: this package is Windows-only. Keep the Linux check green by making the crate compile on Linux too (platform-specific code behind `cfg(windows)`, an unavailable-source answer elsewhere).
- [ ] RB-0: survey of the Windows signals and crates.
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.

Prepared with the help of an AI assistant (Claude).
