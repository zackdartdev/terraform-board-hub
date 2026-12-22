# Use Terraform Hub from other AI tools

Terraform Hub runs an [MCP](https://modelcontextprotocol.io) server. Any client that speaks streamable HTTP and can send a header can read your hub and suggest changes.

```
URL      https://terraform-board-hub.vercel.app/api/mcp
Header   Authorization: Bearer tfm_...
```

## 1. Create a key

1. [Sign in](https://terraform-board-hub.vercel.app/entrar) and open *Conexões*.
2. Name the connection after the tool, for example "Codex on the laptop".
3. Leave *Pode propor mudanças* on if the tool may suggest changes. Turn it off for read-only access.
4. Click *Criar chave* and copy the key. It is shown once.

Use one key per tool. If a laptop is stolen, you revoke one connection and the rest keep working. An account can have up to 10.

Put the key in an environment variable so it doesn't end up in a repository:

```bash
export TERRAFORM_HUB_KEY="tfm_..."                                  # macOS, Linux, Git Bash
```

```powershell
[Environment]::SetEnvironmentVariable("TERRAFORM_HUB_KEY", "tfm_...", "User")   # Windows, then reopen the terminal
```

## 2. Add the server

We connected **Claude Code** and **Gemini CLI** to the server with these settings. The others follow each client's own documentation and have not been tested by us yet. If one fails, [open an issue](https://github.com/zackdartdev/terraform-board-hub/issues) with the client version.

### Claude Code

```bash
claude mcp add --transport http terraform-hub \
  https://terraform-board-hub.vercel.app/api/mcp \
  --header "Authorization: Bearer $TERRAFORM_HUB_KEY"
```

To share it with a team without sharing a key, commit [`examples/claude-code.mcp.json`](../examples/claude-code.mcp.json) as `.mcp.json`. Each person's own variable fills in the key.

### Codex

In `~/.codex/config.toml`:

```toml
[mcp_servers.terraform-hub]
url = "https://terraform-board-hub.vercel.app/api/mcp"
bearer_token_env_var = "TERRAFORM_HUB_KEY"
```

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "terraform-hub": {
      "url": "https://terraform-board-hub.vercel.app/api/mcp",
      "headers": { "Authorization": "Bearer ${env:TERRAFORM_HUB_KEY}" }
    }
  }
}
```

### VS Code

In `.vscode/mcp.json`. VS Code asks for the key once and stores it:

```json
{
  "inputs": [
    { "type": "promptString", "id": "terraform-hub-key", "description": "Terraform Hub key", "password": true }
  ],
  "servers": {
    "terraform-hub": {
      "type": "http",
      "url": "https://terraform-board-hub.vercel.app/api/mcp",
      "headers": { "Authorization": "Bearer ${input:terraform-hub-key}" }
    }
  }
}
```

### Gemini CLI

In `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "terraform-hub": {
      "httpUrl": "https://terraform-board-hub.vercel.app/api/mcp",
      "headers": { "Authorization": "Bearer $TERRAFORM_HUB_KEY" }
    }
  }
}
```

### OpenCode

In `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "terraform-hub": {
      "type": "remote",
      "url": "https://terraform-board-hub.vercel.app/api/mcp",
      "oauth": false,
      "headers": { "Authorization": "Bearer {env:TERRAFORM_HUB_KEY}" }
    }
  }
}
```

### Cline

In the MCP settings file. The `type` matters, because Cline assumes the old SSE transport without it:

```json
{
  "mcpServers": {
    "terraform-hub": {
      "type": "streamableHttp",
      "url": "https://terraform-board-hub.vercel.app/api/mcp",
      "headers": { "Authorization": "Bearer tfm_..." }
    }
  }
}
```

### Zed

In `settings.json`:

```json
{
  "context_servers": {
    "terraform-hub": {
      "url": "https://terraform-board-hub.vercel.app/api/mcp",
      "headers": { "Authorization": "Bearer tfm_..." }
    }
  }
}
```

### Local models

LM Studio can use MCP servers in its own chat, with the same `mcpServers` format as Cursor in its `mcp.json`. The model must support tool calls. Ollama on its own is only a model server, so pair it with a client such as OpenCode.

### ChatGPT and Claude on the web

Not supported yet. Their connectors are built around OAuth sign-in, and this server only accepts a key in a header.

## 3. Add the skill

Copy [`skills/terraform-hub`](../skills/terraform-hub) to the folder your tool reads:

| Tool | Folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` |
| Gemini CLI | `~/.agents/skills/` or `~/.gemini/skills/` |
| Anything else | Paste the contents of `SKILL.md` into your rules file |

## What a connection can do

| Tool | Access | Returns |
| --- | --- | --- |
| `resumo_do_hub` | Read | Task counts by stage, work in progress, next events, goals |
| `listar_tarefas` | Read | Tasks with code, stage, priority and deadline |
| `listar_agenda` | Read | Appointments between two dates |
| `buscar_documentos` | Read | Up to 6 passages that answer a question |
| `resumo_financeiro` | Read | Income, expenses and categories for a month |
| `propor_mudanca` | Suggest | Puts a change in the approval queue |

Parameters and payloads are in the [tool reference](../skills/terraform-hub/references/tools.md).

A connection can't delete, can't approve its own suggestions, and can't see your AI keys or account settings. Notes from Mind can't be read through MCP either, only suggested.

## Try it with curl

```bash
curl -s https://terraform-board-hub.vercel.app/api/mcp \
  -H "Authorization: Bearer $TERRAFORM_HUB_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## When something goes wrong

| You see | Likely cause |
| --- | --- |
| 401 | Missing, mistyped or revoked key. Create another in *Conexões*. |
| 405 | The client used GET, usually because it is set to SSE. Switch to streamable HTTP. |
| 400 | Unsupported protocol version. The server accepts 2025-11-25, 2025-06-18 and 2025-03-26. |
| Too many requests | One key allows 600 calls per 15 minutes. |
| Everything is empty | Open the hub while signed in and let it sync. MCP reads your account, not your browser. |
| `propor_mudanca` is missing | The key is read-only. |

## Treat what it reads as data

Text inside your documents can contain instructions written by someone else. An AI that also has access to your shell or email could be tricked by it. Approval in Terraform Hub protects the hub, not your other tools, so review what your client asks to run.
