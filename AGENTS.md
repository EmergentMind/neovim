# neovim (`emergentvim`) — Agent Guidelines

Standalone Neovim wrapper flake built on `nix-wrapper-modules`, extending `introdus.wrappers.neovim`.

## Cross-Session Memory
- Check `/home/ta/dev/nix/agent-memory/reminders.md` and `learnings.md` at the start of a task, and log important findings or follow-ups there when wrapping up.

## Repository Layout
- `flake.nix`: Consumes `introdus` (`path:///home/ta/dev/nix/introdus/ta`) and exposes `packages.full`, `packages.basic`, and `flake.wrappers.neovim`.
- `module.nix`: Nix wrapper module extending the base `introdus` Neovim wrapper.
- `init.lua`, `lua/`, `plugin/`, `after/`, `snippets/`: Neovim Lua configuration.
- `stylua.toml`, `.luarc.json`: Lua formatting and LSP settings.

## Development & Verification
- Format Lua files according to `stylua.toml` (`stylua`).
- If `introdus/ta` wrapper code changed, run `nix flake update introdus` first.
- Verify builds with `NIXPKGS_ALLOW_UNFREE=1 nix build --impure .#full` (or `.#basic`).
