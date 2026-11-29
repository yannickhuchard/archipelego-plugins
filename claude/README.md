# Archipelego for Claude

[Archipelego](https://archipelego.app) is a live whiteboard for software architecture workshops. This plugin connects Claude to it, so Claude can draft an architecture on a board, review it with post-its, tell a feature story step by step and run the workshop timer, while everyone in the room watches the changes appear under Claude's name.

It works in Claude Code, Claude Cowork and claude.ai. It contains:
- the remote MCP server `https://archipelego.app/mcp` (14 tools, 4 prompts, an inline board map);
- the `archipelego` skill, which teaches Claude how to build a board in a few batched calls.

## Install

In Claude Code:

```
/plugin marketplace add yannickhuchard/archipelego-plugins
/plugin install archipelego@archipelego
```

Then ask, for example, "Draw the architecture of this repository on a new Archipelego board".

On claude.ai or Claude Desktop without the plugin, add a custom connector with the address `https://archipelego.app/mcp`.

## Sign-in and access

The first time a tool runs, Archipelego opens in your browser. You choose which boards Claude may use, read only or read and edit, and whether it may create boards. No account and no API key are needed. Disconnect Claude from a board at any time in the board's **Share** sheet.

## Privacy and support

- Privacy policy: https://archipelego.app/legal
- Documentation: https://archipelego.app/docs/en/user/ai-plugins.html
- Support: contact@archipelego.app
