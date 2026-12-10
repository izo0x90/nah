<p align="center"><img src="mark.svg" width="160" alt="NAH"></p>

# NAH
VERY VERY ALPHA RELEASE

A meta harnesses for working with code gen. agents and their harnesses. Specifically for experienced/ technical users. My goals here are ownership, transparency and low friction interactions.

Maintaining ownership of what is generated and without needing to hide technical details from them, you know what SSH is you don't need some "magic" terminology around managing your "fleet" etc.

Key ideas here are: 
- Provide common place to manage these interactions
- Manage project and environments across machines
- Along with the tools to for planning, maintaining ownership, faithful implementation
- Short cut driven UI nav. for power users, while proving touch for mobile

Slightly more detail:
- NAH sits between you and coding agents (Antigravity and Claude Code, more coming soon).
    - Critically it uses the official ACP wrapper to drive the actual harnesses in compliance with provider TOS
- Work across machines and project from one common UI, all across SSH
- It reads your code into an architecture graph
- Lets an agent plan changes against it
    - Plan starting at high level down to a component AST along with the agents
    - Start side discussion or ask questions for just about anything in a structured track-able way, not as mess of in session message and list that need recreating or stacks of .md files
    - Have agent present briefs of questions, notes etc. after reviews, implementation and manage these interactions in structured ways
- Visually interact with the agents through the drawing tool where both both can sketch ideas etc.
- Checks those plans before any code is written
- Orchestrate in what agent session impl. work runs, and verifies that the code matches the plan
- Just about everything is taggable and searchable
- You steer and approve from a keyboard-driven/ touch(coming soon) web UI/ Native(coming soon)
- Rust/egui/fff/Alacritty/tree-sitter/lsp-grep

NAH is free to download and use. Its code isn't open yet.

## Install or update (Linux)

```sh
curl -fsSL https://github.com/izo0x90/nah/releases/latest/download/install.sh | sh
```

The command downloads the build for your system from the latest release, checks it against the checksum the release lists, and puts it in place under your home (`meta-harness setup`, which says where). It changes nothing else of yours.

Builds: Linux on Intel and ARM (static: any Linux). macOS: not yet.

## Releases

Each release holds NAH's build for each system (`meta-harness-<system>`), its description with each build's checksum (`pack.toml`), and the install command for that version (`install.sh`). The command above always takes the latest release's.
