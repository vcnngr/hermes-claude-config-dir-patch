# Claude Code context

Read `AGENTS.md` first.

This repository maintains a downstream Hermes patch for:

- multiple Claude Code accounts, each scoped to one `CLAUDE_CONFIG_DIR`;
- automatic Hermes credential-pool rotation;
- streaming inference and native tool execution through official `claude -p`.

Supported state (the installer matches the checkout's exact `HEAD`):

- Hermes: `v1.1.2`
- upstream: `d8778557d325ba4ad5c7da02ec9717c7e7b72e66`
- patch: `patches/v1.1.2/hermes-claude-config-dir-multipool.patch`
- SHA-256: `db6331e5ae4f6548a8f5c39ec6f616dc897ceed1cad0087c84f5e630cae7f2f2`
- status: 386 Hermes tests passed on Linux (31 macOS-only skipped); no live Claude inference verified

- Hermes: `v0.20.1 (2026.8.13)`
- upstream: `3d34b1916dac5bec5bbf9e9c0d3fd19e921728c0`
- patch: `patches/v0.20.1/hermes-claude-config-dir-multipool.patch`
- SHA-256: `1050ea650bc002cb00cb87e8c0a3fe32751b479e51800022180e2885a5d6bf35`
- status: all four TESTING.md suites green; no live turn served yet

- Hermes: `v0.19.0 (2026.7.20)`
- upstream: `3ef6bbd201263d354fd83ec55b3c306ded2eb72a`
- patch: `patches/v0.19.0/hermes-claude-config-dir-multipool.patch`
- SHA-256: `3bf6a0ee3df30b95c4c744bd9d831ba4b862fccbeff3d9e68b25666d9572d1dd`
- status: live-validated; superseded by v0.20.1, kept installable

- Hermes: `v0.18.2 (2026.7.7.2)`
- upstream: `226e8de827a669e8ffa7035b27d70c19e44b1208`
- patch: `patches/v0.18.2/hermes-claude-config-dir-multipool.patch`
- SHA-256: `497d641040a2b72a7cdd93b8108012f2aab4c73fafa1b075c3d9c290baf8da9c`
- status: live-validated; superseded locally by v0.19.0, kept installable

After an update, verify the exact checkout commit against the manifest before installing.

The patch also preserves durable gateway session identity across the external
runtime/MCP bridge so Kanban completions wake the exact originating session.

Security invariant: repository contains metadata examples only, never real
credentials or local account identifiers.
