# Connecting Terraform Hub (instructions for AI agents)

Your user asked you to connect their Terraform Hub. This is ZackLab's project hub, **not** HashiCorp Terraform. Don't look for `.tf` files or a `terraform` binary.

1. **Ask the user to create a key.** They sign in at <https://terraform-board-hub.vercel.app>, open **Conexões**, name the connection after this tool, choose whether it may suggest changes, and click **Criar chave**. The key starts with `tfm_` and is shown once.

2. **Keep the key out of the chat.** Ask them to store it in an environment variable called `TERRAFORM_HUB_KEY`, or to paste it into the config file themselves. Never commit it, print it or put it in a URL.

3. **Register the server** with the block for this tool in [docs/mcp.md](docs/mcp.md):

   - URL: `https://terraform-board-hub.vercel.app/api/mcp`
   - Transport: streamable HTTP
   - Header: `Authorization: Bearer <key>`

   Show the user what you will add before you change a config file, and keep the servers that are already there.

4. **Install the skill.** Copy `skills/terraform-hub/` to your skills folder: `~/.claude/skills/` for Claude Code, `~/.agents/skills/` for Codex and Gemini CLI.

5. **Verify.** Restart the session if your tool needs it, then call `resumo_do_hub`. Tell the user how many tasks and documents you see. Zeros usually mean the hub is empty or hasn't synced yet, not that the connection failed.

If you get HTTP 401, the key is missing, mistyped or revoked. Ask for a new one instead of retrying.
