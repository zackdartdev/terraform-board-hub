# Architecture

The app is closed source, but how it works shouldn't be a mystery to the people who put their projects in it.

```
 Website          Windows app          Android app
 (browser)        (Tauri, hub)         (Tauri, offline Mind + hub)
     │                 │                    │
     │   local model servers (optional)     │
     │   LM Studio, Ollama                  │
     └────────┬────────┴────────────────────┘
              │ HTTPS
        Next.js on Vercel ──▶ AI provider, with your key
              │
        Postgres (Neon, São Paulo)
              ▲
              │ /api/mcp
     Claude Code, Codex, Cursor...
```

## Local first, account second

The hub works on data held on the device and syncs in the background. Screens open without waiting for a server, and Mind on Android keeps working on a plane.

Notes, spreadsheets, document text and images travel as separate records, so a new note doesn't resend the whole hub. Each change carries the version it was based on. If two devices edited the same record, the server notices instead of silently overwriting one of them.

## Rules first, model second

Parsing a date is not a job for a language model. Splitting notes, reading deadlines and amounts, planning the day and finding bottlenecks are plain code. They give the same answer every time, cost nothing and can be tested.

Models handle language: open conversation, research, writing and design. Their output comes back in a fixed format and is validated before it can become a suggestion. Invalid output never turns into a change.

## One change format

Built-in agents and MCP clients describe changes with the same schema. One validator, one approval card, one set of tests. A tool you connect tomorrow gets no more power than the agents have today.

## One hub, thin apps

The desktop and mobile apps use [Tauri](https://tauri.app) and the system's web view, which keeps the Windows installer under 20 MB. The hub in them is the same one as on the website, so a fix reaches everyone at once. Native code is limited to what needs it: sign-in, files, the tray, notifications and local model access. Each native command has to be explicitly allowed for the hub before the hub can call it.

## Trade-offs we accepted

- **Offline is partial.** On Windows the hub needs a connection. Only Mind on Android is built for offline use.
- **No end-to-end encryption.** Search and MCP run on the server and need to read the content.
- **AI keys don't roam.** You reconnect a provider on each device. That is a nuisance, and safer than storing keys in a database.
