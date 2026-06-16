# 📊 opencode-token-ledger

OpenCode TUI sidebar plugin — collapsible session token totals with a per-model breakdown.

<img src="assets/screenshot.png" alt="token-ledger screenshot" width="400" />

Renders in the OpenCode sidebar showing:
- **Session total** — all tokens spent in the current session
- **Per-model breakdown** — expandable list sorted by usage
- **Collapsible** — click to expand/collapse the breakdown

## Install

This is a **file-based TUI plugin** — it doesn't appear in <kbd>Ctrl</kbd>+<kbd>P</kbd> or `opencode plugin install`. You add it directly to your TUI config.

### 1. Clone & install deps

```sh
git clone git@github.com:jbpraxxys/opencode-token-ledger.git ~/opencode-token-ledger
cd ~/opencode-token-ledger && npm install
```

### 2. Add to tui.json

Edit `~/.config/opencode/tui.json` and add the absolute path under `"plugin"`:

```json
{
  "plugin": [
    "/Users/YOU/opencode-token-ledger/token-ledger.tsx"
  ]
}
```

### 3. Restart OpenCode

The ledger appears in the right sidebar. No `Ctrl+P` needed — it loads on startup.

## Requirements

- OpenCode ≥ 1.17.0
- Node.js ≥ 20

## License

MIT
