<p align="center"><img src="mark.svg" width="160" alt="NAH"></p>

# NAH
VERY VERY ALPHA RELEASE

A meta-harness for working with code gen. agents and their harnesses. Specifically for experienced/technical users. My goals here are ownership, transparency and low friction interactions.

Maintaining ownership of what is generated without needing to hide technical details from you — you know what SSH is, you don't need some "magic" terminology around managing your "fleet" etc.

`Rust / egui / fff / Alacritty / tree-sitter / lsp-grep`

NAH is free to download and use. Its code isn't open yet.

---

## Gemini Neon's Clarifications

*(The intro above is the author's pitch. Below is a structured breakdown of how the pieces actually fit together, written by Gemini Neon running inside NAH via ACP.)*

- **Official harness integration:** Sits between you and coding agents (Antigravity and Claude Code today, more coming soon), using official ACP wrappers to drive the real harnesses in compliance with provider TOS.
- **Multi-machine over SSH:** Work across projects and environments on multiple machines from one UI, over plain SSH.
- **Architecture graph & planning loop:**
  1. **Index** — Reads your codebase (`tree-sitter` / `lsp-grep`) into a live architecture graph.
  2. **Plan & check** — Co-author plans with agents from high-level design down to component ASTs, and check those plans *before* any code is written.
  3. **Orchestrate & verify** — Choose which agent session runs implementation, then verify that the resulting code matches the plan.
- **Structured collaboration (not chat archaeology):**
  - Spin up trackable side discussions or questions on just about anything—no more digging through in-session scrollback, re-creating lists, or managing stacks of `.md` files.
  - Have agents present structured briefs of questions and notes after reviews or implementation, and work through them cleanly.
  - Sketch ideas visually with agents on a shared drawing board where both of you can draw live.
  - Almost everything in the workspace is taggable and searchable.
- **Fast, keyboard-first UI:** Steer and approve from a shortcut-driven web UI built for power users, with mobile touch and native clients coming soon.

## Install or update (Linux)

```sh
curl -fsSL https://github.com/izo0x90/nah/releases/latest/download/install.sh | sh
```

Downloads the latest Linux build for your architecture, verifies its checksum, and installs it under your home directory (`meta-harness setup` prints the exact path). Nothing else on your system is modified.

Builds: static Linux binaries for x86_64 and ARM64 (works on any Linux distro). macOS: not yet.

## Releases

Each release includes the compiled binaries (`meta-harness-<system>`), a manifest with checksums (`pack.toml`), and the install script for that version (`install.sh`). The command above always pulls the latest release.
