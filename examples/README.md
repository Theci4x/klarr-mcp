# Configuration examples

Client configuration files for the remote Klarr MCP server (`https://www.klarr.net/mcp`).
None of these files contains a key or a secret: sign-in happens through OAuth in the browser.

| File | Client | Where it goes |
|---|---|---|
| `cursor.mcp.json` | Cursor | `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project) |
| `claude-code.mcp.json` | Claude Code | `.mcp.json` at the project root |
| `vscode.mcp.json` | VS Code (GitHub Copilot) | `.vscode/mcp.json` |
| `stdio-bridge.mcp.json` | Clients that only support local stdio servers, via [`mcp-remote`](https://github.com/punkpeye/mcp-remote) | The client's own MCP config file |

Claude, ChatGPT, Grok, Manus and Mistral's Le Chat are configured in their own settings screens, not with a file: paste `https://www.klarr.net/mcp` as a custom connector. See the [help page](https://www.klarr.net/aide/en/connecteur-ia).
