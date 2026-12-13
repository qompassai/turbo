# CLAUDE.md — turbo

Read `AGENTS.md` first: it is the primary instruction file for this
repo and already exists here. Do not assume another instruction
file was auto-loaded. If anything here conflicts with `AGENTS.md`,
surface the conflict instead of silently weakening the repo rules
in `AGENTS.md`.

## Claude Code notes

- Skills discovery: `.claude/skills/` if present; the evidence pack
  lists no skills entries for this repo.
- Memory: `.agents/memory/current.md` is present in this repo. It
  states this is a language/framework mirror repository (qompassai
  hygiene program): mirror of upstream, not actively developed,
  synced periodically; see qompassai/Python for the license
  normalization pilot pattern.
- Standing rules from that memory file: licence Apache-2.0 (SPDX),
  with the `LICENSE` file byte-identical to the canonical text
  except the filled copyright line; do not push code changes
  without Matt's explicit direction — mirrors track upstream.
- Layout note from the evidence: root `Cargo.toml` is a workspace
  (resolver 3) with member `qinvaders`; `flake.nix` and `shell.nix`
  are present. Do not treat this mirror as an actively developed
  codebase.
