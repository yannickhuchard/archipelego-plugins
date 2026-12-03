# Archipelego for Google Antigravity

[Archipelego](https://archipelego.app) is a live whiteboard for software architecture workshops. With this plugin, your Antigravity agent can draw the architecture of a project on a board, connect the blocks, review it with post-its and narrate a feature step by step, while the people in the room see every change live, on your behalf.

The plugin contains:
- the remote MCP server `https://archipelego.app/mcp` (18 tools, 4 prompts and a board map that the Antigravity App renders inline), including `plan_build`, which turns a board into a build pack for AI coding agents, and `export_architecture` / `import_architecture`, which keep the architecture in Git as FINOS CALM (with C4 and ArchiMate exports);
- the `archipelego` skill, which teaches the agent how to build a board in a few batched calls.

## Install

```
git clone https://github.com/yannickhuchard/archipelego-plugins
cd archipelego-plugins
agy plugin install ./antigravity
```

Or add the server to `~/.gemini/config/mcp_config.json` (or `.agents/mcp_config.json` in a workspace):

```json
{ "mcpServers": { "archipelego": { "serverUrl": "https://archipelego.app/mcp" } } }
```

## Sign-in and access

Open **Customizations → Installed → MCP Servers** and choose **Authenticate** next to Archipelego. Archipelego opens in your browser: choose the boards the agent may use and whether it may edit them, then copy the authorization code Antigravity shows and paste it back. No account and no API key are needed. Disconnect the agent from a board in the board's **Share** sheet.

## Privacy and support

- Privacy policy: https://archipelego.app/legal
- Documentation: https://archipelego.app/docs/en/user/ai-plugins.html
- Support: contact@archipelego.app
