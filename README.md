# n8n Workflow Skill for Claude

A Claude Skill that teaches Claude how to generate valid, importable n8n workflow JSON — fixing the common mistakes Claude makes without this reference.

## Why this exists

Without this skill, Claude frequently produces n8n workflow JSON that looks correct but fails to import. Common mistakes include:

- Wrong node `type` strings (e.g. `n8n-nodes-base.openai` — which doesn't exist)
- Malformed `connections` structure
- Wrong expression syntax (`{{ }}` without the required `=` prefix)
- Missing required node fields
- Using deprecated node types or wrong `typeVersion` values
- Wrong connection types for AI sub-nodes (`main` instead of `ai_languageModel`, `ai_tool`, etc.)

This skill provides exact type strings, correct JSON schema, valid expression syntax, and 11 complete importable workflow patterns — so Claude gets it right the first time.

## What's included

```
n8n-workflow/
├── SKILL.md                  ← Root schema, connections format, node type table, expressions
└── references/
    ├── nodes.md              ← Full parameters for 35+ common nodes
    └── patterns.md           ← 11 complete importable workflow JSON patterns
```

**Nodes covered:** Manual Trigger, Error Trigger, Webhook, Respond to Webhook, Schedule Trigger, HTTP Request, Set/Edit Fields, Code, IF, Switch, Merge, Split In Batches, Wait, Stop and Error, Split Out, Aggregate, Sort, Remove Duplicates, Limit, HTML Extract, Google Sheets, Gmail, Google Drive, Slack, Airtable, Postgres, MySQL, MongoDB, Redis, Supabase, SendGrid, Telegram, AI Agent, OpenAI Chat Model, Anthropic Chat Model, Window Buffer Memory, Tool: HTTP Request, Tool: Code, Tool: Workflow, Structured Output Parser

**Workflow patterns:** Webhook→Process→Respond, Scheduled ETL→Google Sheets, AI Chat Agent with Memory, HTTP Polling with Error Handling, Multi-branch Switch Router, Error Handler Workflow, AI Agent with Tool Calling, Webhook with Bearer Auth, Batch Processing Loop, Database Sync (Postgres→Supabase), Notification Fanout (Slack+Gmail+Telegram)

## Install

1. Download `n8n-workflow.skill` from this repo
2. Go to [claude.ai](https://claude.ai) → Settings → Skills
3. Upload the `.skill` file

Once installed, Claude will automatically apply this skill whenever you ask it to build, debug, or explain n8n workflows.

## Usage

Just describe what you want:

> "Build me an n8n workflow that receives a webhook, validates the payload, and sends a Slack alert"

> "Add error handling to this workflow JSON: ..."

> "How do I connect an AI Agent to a memory node in n8n?"

## Contributing

1. Fork this repo
2. Edit files inside `n8n-workflow/` (SKILL.md or references/*.md)
3. Repackage the skill file from the repo root:
   ```bash
   zip -r n8n-workflow.skill n8n-workflow/
   ```
4. Open a PR

When adding a new node to `references/nodes.md`, follow the existing format: type string, typeVersion, and at least one complete `parameters` JSON example. See [CLAUDE.md](CLAUDE.md) for the full contributor guide.

## License

MIT
