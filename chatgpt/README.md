# Archipelego for ChatGPT

[Archipelego](https://archipelego.app) is a live whiteboard for software architecture workshops. This folder is the ChatGPT plugin package: once installed, ChatGPT can draft an architecture on a board, show the board as an inline map, review it with post-its, tell a feature story step by step, turn the board into a build pack for AI coding agents such as Codex (`plan_build`), and keep the architecture in Git as FINOS CALM, read back onto a board (`export_architecture`, `import_architecture`), while the people in the room see each change live.

Contents of the package (built into `plugins/dist/archipelego-chatgpt-<version>.zip` by `node plugins/tools/build.mjs`):
- `plugin.json`: the listing, the review test cases and the release notes;
- `mcp.json`: the remote MCP server `https://archipelego.app/mcp`, OAuth with a Client ID Metadata Document;
- `skills/archipelego`: how to build a board in a few batched calls;
- `assets/`: the logo and the composer icon.

## Try it before it is listed

In ChatGPT, open **Plugins**, choose **+** then **Add custom MCP server**, enter the address `https://archipelego.app/mcp` with OAuth, then **Create as a plugin**. Mention it with `@Archipelego` in a chat.

## Sign-in and access

Archipelego opens in your browser: choose the boards ChatGPT may use and whether it may edit them. No account and no API key are needed. Disconnect ChatGPT from a board in the board's **Share** sheet.

## Privacy and support

- Privacy policy: https://archipelego.app/legal
- Documentation: https://archipelego.app/docs/en/user/ai-plugins.html
- Support: contact@archipelego.app
