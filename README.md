# qbash

qbash is a place to build and run small software: hosted Python Tasks with AI prompts inside, that your AI tools and your team can call from anywhere.

You describe the job in ChatGPT, Claude, Cursor or Codex, and it builds the Task over the qbash MCP server. The Task then runs on demand, on a schedule or from a webhook, with no chat open, and anyone you share it with can call it from their own client.

## Add the qbash MCP server

The server is `https://mcp.qbash.com/mcp`. You sign in with your qbash account, so there's no key to paste.

- **Claude Code:** `/plugin marketplace add qbashdev/qbash-plugin`, then `/plugin install qbash@qbash`
- **Codex:** `codex mcp add qbash --url https://mcp.qbash.com/mcp`
- **Cursor, VS Code, ChatGPT, Claude and others:** [setup for each client](https://qbash.com/docs/clients/overview)

## Repositories

- [qbash-plugin](https://github.com/qbashdev/qbash-plugin): the qbash plugin for Claude, ChatGPT and Codex

[qbash.com](https://qbash.com) · [Docs](https://qbash.com/docs) · [X](https://x.com/qbashdev) · [YouTube](https://www.youtube.com/@qbashdev)
