# 📊 opencode-token-ledger

OpenCode TUI sidebar plugin — collapsible session token totals with a per-model breakdown.

<img src="assets/screenshot.png" alt="token-ledger screenshot" width="400" />

Renders in the OpenCode sidebar showing:
- **Session total** — all tokens spent in the current session
- **Per-model breakdown** — expandable list sorted by usage
- **Collapsible** — click to expand/collapse the breakdown

## Install

### From OpenCode

Press <kbd>ctrl</kbd>+<kbd>p</kbd> → "Install Plugin" → `opencode-token-ledger`

### From CLI

```sh
opencode plugin --global opencode-token-ledger
```

### From tui.json (local file)

```json
{
  "plugin": ["/path/to/opencode-token-ledger/token-ledger.tsx"]
}
```

## Requirements

- OpenCode ≥ 1.17.0
- Node.js ≥ 20

## License

MIT
