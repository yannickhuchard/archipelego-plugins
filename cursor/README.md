# Archipelego for Cursor

[Archipelego](https://archipelego.app) is a live whiteboard for software architecture workshops. With this plugin, Cursor's agent can map the architecture of the code you are working on onto a board, connect the blocks, pin review comments as post-its and tell a feature story step by step, while your team watches the board update live.

The plugin contains:
- the remote MCP server `https://archipelego.app/mcp` (18 tools, 4 prompts, an inline board map), including `plan_build`, which turns a board into a build pack for AI coding agents, and `export_architecture` / `import_architecture`, which keep the architecture in Git as FINOS CALM (with C4 and ArchiMate exports);
- the `archipelego` skill, which teaches the agent how to build a board in a few batched calls.

## Install

- **One click:** open `cursor://anysphere.cursor-deeplink/mcp/install?name=archipelego&config=eyJ1cmwiOiJodHRwczovL2FyY2hpcGVsZWdvLmFwcC9tY3AifQ%3D%3D` (the MCP server only).
- **By hand:** add this to `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{ "mcpServers": { "archipelego": { "url": "https://archipelego.app/mcp" } } }
```

- **Plugin, local:** copy this folder to `~/.cursor/plugins/local/archipelego/` and run **Developer: Reload Window**.

## Sign-in and access

When the agent first uses a tool, Cursor shows **Needs login**. Archipelego then opens in your browser, where you choose the boards the agent may use and whether it may edit them. No account and no API key are needed. Disconnect it from a board in the board's **Share** sheet.

## Privacy and support

- Privacy policy: https://archipelego.app/legal
- Documentation: https://archipelego.app/docs/en/user/ai-plugins.html
- Support: contact@archipelego.app
