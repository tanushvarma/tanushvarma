# Tanush Varma

Biomedical Engineering and Molecular Biosciences student at Arizona State University. I build software at the edge of biology and AI: image analysis for 3D-bioprinted tissue in the Weaver Lab, LLM agents grounded in biomedical databases, and the developer tooling I use to run several AI coding agents at once.

## Biomedical software

- **[bio-agent-dossier](https://github.com/tanushvarma/bio-agent-dossier)**: a bounded LLM agent that builds drug-target dossiers from Open Targets, NCBI and Europe PMC, with structured tool-calling, deterministic citation guardrails and a 50-pair evaluation benchmark.
- **[weaver-histo](https://github.com/tanushvarma/weaver-histo)**: histology image analysis for H&E and Masson's trichrome sections of bioprinted hydrogel constructs.

## AI agent tooling

- **[orchestrator](https://github.com/tanushvarma/orchestrator)**: a local-first hub that runs Claude Code, Codex, Cursor and Gemini agents across repos, with isolated worktree workers, cross-model reviews and context-budget handoffs.
- **[command-deck](https://github.com/tanushvarma/command-deck)**: a mobile-first PWA and local daemon for monitoring and steering coding agents over Tailscale.
- **[diffgate](https://github.com/tanushvarma/diffgate)**: a pre-edit review gate that lets you approve, deny or amend AI agents' file edits from a tmux TUI before they reach disk.
- **[agent-terminal](https://github.com/tanushvarma/agent-terminal)**: the tmux + WezTerm + Neovim workstation that ties it together, with per-pane context-budget meters for each running agent, cross-tab notifications and a one-key 7-window agent workspace.

**Stack:** Python, TypeScript, Lua, Streamlit, Textual, React, tmux, Neovim
