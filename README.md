# Archipelego plugins

Plugins that bring [Archipelego](https://archipelego.app), the live architecture whiteboard, into AI tools. Every plugin wraps the same remote MCP server, `https://archipelego.app/mcp`, and the same skill; only the packaging differs.

| Folder | Platform | Format | Where it gets listed |
| --- | --- | --- | --- |
| `claude/` | Claude Code, Cowork, claude.ai | `.claude-plugin/plugin.json` + `.mcp.json` | Claude directory (connector and plugin) |
| `chatgpt/` | ChatGPT and Codex | `plugin.json` + `mcp.json`, uploaded as a ZIP | ChatGPT plugin directory |
| `cursor/` | Cursor | `.cursor-plugin/plugin.json` + `mcp.json` | Cursor Marketplace, cursor.directory |
| `antigravity/` | Google Antigravity | `.antigravity-plugin/plugin.json` + `mcp_config.json` | Antigravity Marketplace |

Each folder has a `README.md`, shown on its marketplace page.

This repository, `yannickhuchard/archipelego-plugins`, is a marketplace too: `.claude-plugin/marketplace.json` and `.cursor-plugin/marketplace.json` point at the plugin folders, so `/plugin marketplace add yannickhuchard/archipelego-plugins` and Cursor's repository import work from it.

## Install

| Tool | How |
| --- | --- |
| Claude Code | `/plugin marketplace add yannickhuchard/archipelego-plugins`, then `/plugin install archipelego@archipelego` |
| claude.ai, Claude Desktop | Settings → Connectors → Archipelego (or add a custom connector with `https://archipelego.app/mcp`) |
| ChatGPT | Plugins → Archipelego (or add a custom MCP server with `https://archipelego.app/mcp`) |
| Cursor | [One-click install](cursor://anysphere.cursor-deeplink/mcp/install?name=archipelego&config=eyJ1cmwiOiJodHRwczovL2FyY2hpcGVsZWdvLmFwcC9tY3AifQ%3D%3D), or copy `cursor/` to `~/.cursor/plugins/local/archipelego/` |
| Google Antigravity | `agy plugin install https://github.com/yannickhuchard/archipelego-plugins` |

Full guide: https://archipelego.app/docs/en/user/ai-plugins.html

## Shared sources

- `shared/skills/archipelego/SKILL.md`: the skill, copied into every plugin.
- `assets/`: the logos, drawn from the Archipelego favicon.

The packages are built and checked in the Archipelego repository (`plugins/tools/`: `npm run plugins`, `npm run test:plugins`), where the design notes live too (`docs/architecture/plugins.md`). This repository is the published copy.

## Privacy, support, license

- Privacy policy: https://archipelego.app/legal
- Support: contact@archipelego.app
- License: MIT (these packages only; Archipelego itself is a separate product).
