# CLAUDE.md — n8n Workflow Skill

This is a **Claude Skill** for the [Claude Skills system](https://docs.claude.ai/skills). It teaches Claude how to generate valid, importable n8n workflow JSON — fixing common mistakes Claude makes without this reference (wrong node type strings, broken connection schemas, outdated expression syntax, etc.).

---

## Repo Structure

```
n8n-workflow-skill/
├── CLAUDE.md                        ← you are here
├── README.md                        ← GitHub-facing docs + install instructions
├── n8n-workflow.skill               ← packaged skill (zip of n8n-workflow/)
└── n8n-workflow/
    ├── SKILL.md                     ← primary skill file (loaded into Claude's context)
    └── references/
        ├── nodes.md                 ← full parameters for 18+ common nodes
        └── patterns.md              ← 6 complete importable workflow JSON patterns
```

### File Roles

| File | Purpose | When Claude reads it |
|---|---|---|
| `SKILL.md` | Root schema, connections format, expressions, node type table, best practices, generation checklist | Always — on every n8n-related request |
| `references/nodes.md` | Full `parameters` objects per node, all config options | When generating or debugging a specific node |
| `references/patterns.md` | 6 complete workflow JSONs as starting templates | When building a full workflow from scratch |

---

## What's Done / What Needs Work

### ✅ Completed
- `SKILL.md` — full root schema, connections, expressions, node type table (40+ nodes), credentials map, best practices, generation checklist
- `references/nodes.md` — full parameters for: Manual Trigger, Error Trigger, HTTP Request, Set, Code, IF, Switch, Webhook, Respond to Webhook, Schedule Trigger, Merge, Google Sheets, Gmail, Slack, Postgres, Supabase, AI Agent, OpenAI Chat Model, Anthropic Chat Model, Window Buffer Memory
- `references/patterns.md` — 6 workflow patterns: Webhook→Process→Respond, Scheduled ETL→Google Sheets, AI Chat Agent with Memory, HTTP Polling with Error Handling, Multi-branch Switch Router, Error Handler Workflow

### 🔲 TODO — Missing Node Coverage in `references/nodes.md`

These nodes are in the type table in `SKILL.md` but don't have full parameter examples in `nodes.md` yet. Add a section for each:

**Core nodes:**
- [ ] `n8n-nodes-base.splitInBatches` (typeVersion: 3) — batch processing loop
- [ ] `n8n-nodes-base.wait` (typeVersion: 1) — pause execution / resume on webhook
- [ ] `n8n-nodes-base.stopAndError` (typeVersion: 1) — throw custom error
- [ ] `n8n-nodes-base.htmlExtract` (typeVersion: 1) — CSS selector scraping
- [ ] `n8n-nodes-base.splitOut` (typeVersion: 1) — already used in patterns but missing dedicated section
- [ ] `n8n-nodes-base.aggregate` (typeVersion: 1) — group items
- [ ] `n8n-nodes-base.removeDuplicates` (typeVersion: 1)
- [ ] `n8n-nodes-base.sort` (typeVersion: 1)
- [ ] `n8n-nodes-base.limit` (typeVersion: 1)

**Integration nodes:**
- [ ] `n8n-nodes-base.googleDrive` (typeVersion: 3) — upload, download, list files
- [ ] `n8n-nodes-base.airtable` (typeVersion: 2) — read, create, update records
- [ ] `n8n-nodes-base.mongoDb` (typeVersion: 1) — find, insert, update
- [ ] `n8n-nodes-base.redis` (typeVersion: 1) — get, set, publish
- [ ] `n8n-nodes-base.mySql` (typeVersion: 2) — query, insert
- [ ] `n8n-nodes-base.sendGrid` (typeVersion: 1) — send email
- [ ] `n8n-nodes-base.telegram` (typeVersion: 1) — send message, send photo

**AI / LangChain nodes:**
- [ ] `@n8n/n8n-nodes-langchain.toolHttpRequest` (typeVersion: 1) — HTTP tool for AI agents
- [ ] `@n8n/n8n-nodes-langchain.toolCode` (typeVersion: 1) — Code tool for AI agents
- [ ] `@n8n/n8n-nodes-langchain.toolWorkflow` (typeVersion: 1) — sub-workflow tool for AI agents
- [ ] `@n8n/n8n-nodes-langchain.outputParserStructured` (typeVersion: 1) — structured JSON output
- [ ] `@n8n/n8n-nodes-langchain.lmChatAnthropic` — confirm model name strings for Claude 4.x

### 🔲 TODO — Missing Patterns in `references/patterns.md`

- [ ] **AI Agent + Tool calling** — agent with `toolHttpRequest` and `toolCode` sub-nodes wired up
- [ ] **Webhook with auth** — webhook that validates a Bearer token before processing
- [ ] **Batch processing loop** — `splitInBatches` pattern for processing large datasets in chunks
- [ ] **Database sync** — read from Postgres, upsert to Supabase
- [ ] **File processing** — Google Drive trigger → extract → process → store result
- [ ] **Notification fanout** — single trigger → Slack + Gmail + Telegram in parallel

### 🔲 TODO — README.md

File does not exist yet. Create `README.md` in repo root with:
- What this skill does (1 paragraph)
- Why it exists (the problem — Claude gets n8n JSON wrong without it)
- Install instructions:
  1. Download `n8n-workflow.skill`
  2. Go to Claude.ai → Settings → Skills
  3. Upload the `.skill` file
- Repo structure overview
- How to contribute (fork → edit `n8n-workflow/` files → repackage → PR)
- License badge (MIT)

### 🔲 TODO — Repackage after edits

After any edits to files inside `n8n-workflow/`, regenerate the `.skill` file:

```bash
# From repo root
zip -r n8n-workflow.skill n8n-workflow/
```

The `.skill` file is just a zip — always regenerate it after content changes so the packaged file stays in sync with the source.

---

## Node Entry Format

When adding a new node to `references/nodes.md`, follow this exact format:

````markdown
## Node Display Name

`type: exact.type.string` | `typeVersion: N`

Brief one-line description of what this node does.

### Operation name (if applicable)
```json
{
  "parameters": {
    ...exact parameter object...
  },
  "credentials": {          ← only if node needs auth
    "credentialTypeName": { "id": "YOUR_CRED_ID", "name": "Display Name" }
  }
}
```

**Key options:**
- `field`: description of values
````

Rules:
- Use `YOUR_CRED_ID` as placeholder, never real IDs
- Include the most common operation first
- Show 2-3 operations if the node has very different modes (e.g. read vs write)
- Parameter values should use expressions like `"={{ $json.fieldName }}"` where dynamic values are expected
- Keep it concise — this is a reference, not a tutorial

---

## Pattern Entry Format

When adding a new pattern to `references/patterns.md`, follow this format:

````markdown
## N. Pattern Name

One sentence describing the use case.

```json
{
  "name": "...",
  "nodes": [...],
  "connections": {...},
  "active": false,
  "settings": { "executionOrder": "v1" },
  "pinData": {}
}
```
````

Rules:
- All node `id` values must be unique strings (use `"node-001"` format for readability)
- All workflow JSON must be valid and importable into n8n
- Use `"YOUR_CREDENTIAL_ID"` and `"YOUR_SPREADSHEET_ID"` etc. as placeholders
- Position nodes with 220px horizontal spacing starting at `[240, 300]`
- Include a sticky note node if the workflow is complex (>5 nodes)
- Test the connection structure: every node referenced in `connections` must exist in `nodes`

---

## Key Facts to Know

- **`@n8n/n8n-nodes-langchain.*`** is the prefix for ALL AI/LangChain nodes. `n8n-nodes-base.openai` does not exist.
- **Connection type for AI sub-nodes** is NOT `"main"` — use `"ai_languageModel"`, `"ai_memory"`, `"ai_tool"` etc.
- **`typeVersion`** matters — using the wrong version can cause nodes to fail on import. When unsure, use the version in the SKILL.md table.
- **Expressions** in parameter string values require `=` prefix: `"url": "=https://example.com/{{ $json.id }}"` — without `=`, n8n treats the whole string as literal text.
- **`settings.executionOrder`** should always be `"v1"` in generated workflows (this is the modern default).
- **Node names in connections** must be exact case-sensitive matches to the `name` field on the node object.

---

## Testing a Workflow JSON

To verify a generated workflow is valid before committing it to `patterns.md`:

1. Copy the JSON
2. Open your n8n instance
3. Click the top-right `⋯` menu → **Import from File** (paste as file or use clipboard import)
4. If n8n imports without errors and all nodes appear on canvas — it's valid
5. Check that all connections rendered correctly (no disconnected nodes)

If you don't have n8n running locally, you can spin one up with:
```bash
docker run -it --rm -p 5678:5678 n8nio/n8n
```
Then open `http://localhost:5678`.