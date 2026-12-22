# Tool reference

Dates are `YYYY-MM-DD`, times are `HH:MM`, months are `YYYY-MM`. Enum values are in Portuguese and must be sent exactly as written.

**Stages:** `backlog`, `afazer` (to do), `andamento` (in progress), `revisao` (review), `concluido` (done)

**Priorities:** `baixa`, `media`, `alta`, `urgente`

## Reading

### `resumo_do_hub`

No arguments. Returns task counts by stage, up to 20 tasks in progress, the next 8 events, goal titles and the number of documents.

### `listar_tarefas`

| Argument | Required | Meaning |
| --- | --- | --- |
| `etapa` | No | One stage |
| `texto` | No | Matches code, title and notes |

Returns `total` and up to 100 `tarefas` with `codigo`, `titulo`, `etapa`, `prioridade`, `projeto` and `prazo`. If `total` is over 100, narrow the search.

### `listar_agenda`

| Argument | Required | Meaning |
| --- | --- | --- |
| `de` | No | First day. Default: today |
| `ate` | No | Last day. Default: no limit |

Returns up to 100 `compromissos`.

### `buscar_documentos`

`pergunta` (required, 2 to 400 characters). Returns up to 6 `resultados` with `titulo`, `tipo`, `pasta` and `trecho`. You get passages, not whole files. Quote the document title when you use one.

### `resumo_financeiro`

`mes` (optional, default: current month). Returns `entradas`, `saidas`, `investido` and totals by category.

## Suggesting: `propor_mudanca`

One argument, `mudanca`, holding one object. `type` selects the format.

### `tickets`: new tasks (1 to 30)

```json
{ "mudanca": { "type": "tickets", "items": [
  { "title": "Validar o cadastro no servidor", "group": "Backend", "project": "hub", "priority": "alta", "due": "2027-01-15" }
] } }
```

Only `title` is required. Defaults: `group` "Geral", `project` "hub", `priority` "media".

### `move`: change stage (1 to 30)

```json
{ "mudanca": { "type": "move", "items": [{ "code": "DS-31", "to": "revisao" }] } }
```

`code` must come from `listar_tarefas`.

### `events`: calendar (1 to 30)

```json
{ "mudanca": { "type": "events", "items": [{ "title": "Revisão com o cliente", "date": "2027-01-18", "time": "14:30" }] } }
```

`time` is optional.

### `goals`: goals with key results (1 to 8)

```json
{ "mudanca": { "type": "goals", "items": [{ "title": "Lançar a versão paga", "results": ["10 clientes ativos", "Suporte em até 24 horas"] }] } }
```

### `notes`: Markdown notes (1 to 8)

```json
{ "mudanca": { "type": "notes", "items": [{ "title": "Reunião de segunda", "folder": "Reuniões", "text": "Decidimos adiar o lançamento. Ver [[Plano de lançamento]]." }] } }
```

`text` holds up to 8,000 characters. `folder` defaults to "Entrada". Existing notes can't be read or edited.

### `tx`: finance entries (1 to 30)

```json
{ "mudanca": { "type": "tx", "items": [{ "title": "Hospedagem", "amount": 120.5, "kind": "despesa", "category": "Infra", "date": "2027-01-05" }] } }
```

`kind` is `receita` (income), `despesa` (expense) or `investimento`. `amount` is always positive.

### `architecture`: a diagram (1 to 24 nodes, up to 48 edges)

```json
{ "mudanca": { "type": "architecture", "title": "Loja online",
  "nodes": [
    { "id": "web", "label": "Site", "kind": "client", "note": "Next.js" },
    { "id": "api", "label": "API", "kind": "service" },
    { "id": "db", "label": "Pedidos", "kind": "data", "note": "Postgres" }
  ],
  "edges": [{ "from": "web", "to": "api", "label": "HTTPS" }, { "from": "api", "to": "db" }]
} }
```

`kind` is `client`, `gateway`, `service`, `data`, `queue`, `ai` or `external`.

### Reply

```json
{ "situacao": "aguardando aprovação", "aviso": "Nada mudou ainda. A pessoa precisa aprovar em Conexões, no Terraform Hub." }
```

It means the suggestion is queued. It doesn't mean it was accepted.
