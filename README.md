<p align="center">
  <a href="https://terraform-board-hub.vercel.app/apresentacao"><img alt="Terraform Hub landing page: the headline says drop the mess, get a plan, above five samurai mascots" src="docs/images/landing.png" width="860"></a>
</p>

# Terraform Hub

> A project hub that turns loose notes into tasks, deadlines and decisions.
> Bring the AI you already pay for, run one on your own machine, or use none at all.

**Website: [terraform-board-hub.vercel.app](https://terraform-board-hub.vercel.app/apresentacao)** · [Open the app](https://terraform-board-hub.vercel.app/entrar) · [Downloads](https://github.com/zackdartdev/terraform-board-hub/releases) · [Docs](docs/README.md)

[![Website](https://img.shields.io/badge/website-live-e7000b)](https://terraform-board-hub.vercel.app/apresentacao)
[![Release](https://img.shields.io/github/v/release/zackdartdev/terraform-board-hub?include_prereleases&color=e7000b)](https://github.com/zackdartdev/terraform-board-hub/releases)
[![App license](https://img.shields.io/badge/app-proprietary-333)](LICENSE)
[![Skill and docs license](https://img.shields.io/badge/skill%20%26%20docs-Apache--2.0-blue)](LICENSES/Apache-2.0.txt)

**Not HashiCorp Terraform.** This is a ZackLab project hub. It does not manage infrastructure, does not read `.tf` files, and has no affiliation with HashiCorp or IBM.

The interface is in Brazilian Portuguese. These docs are in English.

## Why it exists

Project tools want you to be organized before you open them. You pick a board, a column, a label and a due date, and by then the idea is gone. AI chats have the opposite problem: you can dump anything in, but nothing stays. Tomorrow you explain the project again.

Terraform Hub sits between the two. You write the way you think. The hub sorts it into tasks, calendar, notes and decisions, and asks before it changes anything.

Three choices shape the rest:

- **AI is optional.** Splitting notes into tasks, finding dates and amounts in a contract, spotting the bottleneck in a spreadsheet: those are rules, and rules are fast, free and predictable. The model comes in when the question needs one.
- **The model proposes, you approve.** An agent can suggest twenty tasks. None of them exists until you say yes. This holds for the built-in agents and for any outside AI you connect.
- **You bring the model.** Seven providers, plus LM Studio and Ollama on your own computer. We don't resell tokens or lock you to a vendor.

## What you get

| Area | What it does |
| --- | --- |
| Board and day plan | Tasks with priority, deadline and limits per stage. The day plan fits focus blocks around your appointments. |
| Mind | Linked Markdown notes with a 3D map. Imports an Obsidian vault and exports back to Markdown. |
| Documents | Reads PDF, Word, Excel, CSV and text. Finds deadlines and amounts, then answers with the passage. |
| Data | Tables and spreadsheets, with late rows, queues and bottlenecks pointed out. |
| Agents | Five specialists: research, architecture, strategy, execution and creative work. |
| Architecture | Solution diagrams and decision records. |
| Pages | A landing page editor that hands you a file ready to publish. |
| Finance, marketing, health | Simple records and charts, next to the projects they affect. |
| Terra Drop | Sends files between devices on the same network without uploading them. |
| Connections | Lets Claude Code, Codex, Cursor, Gemini CLI and other MCP clients read the hub and suggest changes. |

Details are in [docs/features.md](docs/features.md).

## Install

You can start in the browser with nothing to install: [create an account](https://terraform-board-hub.vercel.app/entrar).

| Platform | File | Notes |
| --- | --- | --- |
| Windows 10/11, 64-bit | `Terraform-Hub-Setup-0.3.0.exe` | Installs for your user. No administrator prompt. |
| Android 8 or newer, arm64 | `Terraform-Hub-0.3.0.apk` | Opens on Mind, which works offline. |
| macOS, Linux, iPhone | none | Use the website. |

Get both from [Releases](https://github.com/zackdartdev/terraform-board-hub/releases). They are **previews**. The Windows installer has no code-signing certificate, so SmartScreen will warn you. The APK carries a test signature, so moving to the final version will require a reinstall. Check the SHA-256 before opening either one: [docs/install.md](docs/install.md) shows how.

## Connect your AI

There are two directions, and they are easy to mix up.

**A model inside Terraform Hub.** Paste a key under *Modelos* and the agents use it. Anthropic, OpenAI, Google, OpenRouter, DeepSeek, xAI and Mistral are supported, and so are LM Studio and Ollama without a key. See [docs/models.md](docs/models.md).

**Terraform Hub inside your AI tool.** Create a key under *Conexões*, and your editor or CLI reads the hub over MCP:

```bash
export TERRAFORM_HUB_KEY="tfm_..."
claude mcp add --transport http terraform-hub \
  https://terraform-board-hub.vercel.app/api/mcp \
  --header "Authorization: Bearer $TERRAFORM_HUB_KEY"
```

```
your AI tool ──▶ /api/mcp ──▶ reads tasks, calendar, documents, finance
                     │
                     └──▶ suggests a change ──▶ waits in Conexões ──▶ you approve
```

Setup for Codex, Cursor, VS Code, Gemini CLI, OpenCode, Cline and Zed is in [docs/mcp.md](docs/mcp.md).

## The skill

MCP gives an AI the tools. The [skill](skills/terraform-hub/SKILL.md) teaches it how to use them well: read before suggesting, don't duplicate tasks, and never say "done" while a suggestion is still waiting for you.

```bash
git clone https://github.com/zackdartdev/terraform-board-hub
mkdir -p ~/.claude/skills ~/.agents/skills
cp -r terraform-board-hub/skills/terraform-hub ~/.claude/skills/   # Claude Code
cp -r terraform-board-hub/skills/terraform-hub ~/.agents/skills/   # Codex, Gemini CLI
```

Or point your agent at [INSTALL_FOR_AGENTS.md](INSTALL_FOR_AGENTS.md) and let it do the work.

## Your data

- Your account carries projects, notes, spreadsheets, images and document text to the web, Windows and Android.
- AI keys never go to your account. On the web, each one stays in an encrypted cookie that page scripts can't read.
- Original document files stay on the device where you added them. Keep your own copies.
- Local models talk straight to your computer. That text doesn't pass through our server.

It is not end-to-end encrypted: the server can read what you sync, because it has to answer searches and MCP calls. If that rules it out for some of your data, keep that data out of it. More in [docs/security.md](docs/security.md) and [docs/privacy.md](docs/privacy.md).

## What it doesn't do yet

- No shared workspaces. One account is one person.
- No signed Windows installer and no Play Store listing.
- No OAuth on the MCP server, so apps that only accept OAuth connectors can't use it.
- Scanned PDFs without a text layer are refused, because there is no OCR.
- Terra Drop needs both devices on the same network and the app open.

## License

Two licenses, on purpose:

- **The app** (the hosted service, the Windows and Android builds, the name and the artwork) is proprietary. You can use it, including at work. You can't resell it, repackage it or offer it as your own service. See [LICENSE](LICENSE).
- **The skill, the examples and these docs** are [Apache-2.0](LICENSES/Apache-2.0.txt). Copy them, change them, ship them in your own tools.

The source code of the app is not in this repository. Open source components keep their own licenses, listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

## Help

Bugs and ideas go in [Issues](https://github.com/zackdartdev/terraform-board-hub/issues). Security problems don't: follow [SECURITY.md](SECURITY.md).

Made by [ZackLab](https://zacklab.vercel.app).
